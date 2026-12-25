# （十二）性能与 WebAssembly：先量再改，六个工作负载的诚实对决

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包与 anomalyco/blood 仓库快照 f722a84（2026-12-24）。本机实测在 macOS 27.3 / Apple Silicon 上完成；Wasm 对决的数字引用自仓库 `bench/wasm/README.md`（2026-12-22 测量），本机没有 `wasm-ld`，未复跑。
> 系列：Blood 系列（12/14）· 性能与 WebAssembly。

「快得离谱」是 README 的招牌话，但在系统语言里，「快」是最容易被营销弄模糊的词：编译快、运行快、体积小是三种不同的快，测试方法稍有偏差结果就能反过来。

Blood 仓库的态度比较少见：`AGENTS.md` 把「Measure first」写成硬规矩——**先用 `blood profile` 采样，只在实际测出的热点上动优化，不加猜测性的启发式**；Wasm 基准的 README 里，速度一栏干脆写着「重新测量之前不放」。这一篇分三块：本机实测工具链、运行时默认值、以及与 Rust 的 Wasm 尺寸对决。

## 目录

- [先量再改](#先量再改)
- [本机实测](#本机实测)
- [工具：profile 与 bench](#工具profile-与-bench)
- [预算、溢出与内联](#预算溢出与内联)
- [运行时默认值](#运行时默认值)
- [Wasm 对决：六个工作负载](#wasm-对决六个工作负载)
- [尺寸表与它的边界](#尺寸表与它的边界)
- [我们没复现的部分](#我们没复现的部分)
- [一张图总结](#一张图总结)

## 先量再改

`AGENTS.md` 的原话：

> **Measure first:** profile with `blood profile` before optimizing, climb explicit checks (`@budget`) only at measured hotspots, and add no speculative heuristics. Keep `--against` for a rival command (`profile`-only today) and `--compare` for a saved baseline (`bench` offers `--compare`, `--save`, `--twin`; see `VERB_SPECS` in `compiler/drive/cli_parse.blood`).

`docs/guide/perf.md` 又补了一条：**同一台机器、一次只改一处、新旧运行交替执行**（interleaved）。因为系统噪声、温度、调度都会让「改之前跑一次、改之后跑一次」的数字产生假差异。

## 本机实测

### 二进制大小

同一个 `hello` 程序（第（一）篇那个，只有一个 `greet`、`main` 和测试）：

| 构建 | 大小（字节） | 说明 |
|---|---:|---|
| `blood build --dev -o hello-dev` | 4,917,606（4.7 MB） | 不优化，快 |
| `blood build -o hello-rel`（默认 release） | 135,862（132.7 KB） | 依赖按可达性裁剪，不带没用到的运行时 |
| `blood build --opt z -o hello-z` | 101,956（99.6 KB） | 以体积为目标 |

`--dev` 和 release 差了 36 倍——这提示看体积基准时必须问清楚用的是哪一档。

### `blood bench`

写一个最小基准：

```blood
pub fn bench_sum(mut b: std.perf.Bencher) -> u64 {
    let acc: u64 = 0u64
    while b.step() {
        acc = acc.wrapping_add(1u64)
    }
    acc
}
```

```text
$ blood bench -k sum
name                       median ns/iter  p95 ns/iter  peak RSS
----------------------------------------------------------------
hello.benchdemo.bench_sum            0.27         0.28   1.5 MiB
bench: 1 benchmark (-O3)
```

这个数字本身没有信息量（循环太简单），但它展示了输出格式：中位数、p95、峰值 RSS，默认 `-O3`。基准要跟对手比时，`blood profile --against CMD --runs 6` 会成对交替运行两个命令并校验 stdout 一致（`--no-checksum` 可关）；`blood bench` 提供 `--save` / `--compare` / `--twin` 做统计回归对比（见 `VERB_SPECS`），而 `blood profile --save TAG` 后 `--compare TAG` 会在指令、分配或拷贝上升时以退出码 2 拒绝。

### `blood profile`

对 `sizes.blood`（第（三）篇打印 `size_of` 的程序）跑一次完整 profile：

```text
$ blood profile hello.sizes.main
profile hello.sizes.main  cpu=apple-arm64  mode=hybrid  def=7b61c859  std=default (ok)  ck=0xcf539a7648a7ce5
run (med of 6 +1w): wall 6.07ms  rss 1.4MiB  text 93.3KiB  stripped 147.5KiB  load 6.59/8
pmu: insns 11.21M  cycles 7.08M  ipc 1.58  br-miss n/a  l1d n/a  dtlb n/a  llc n/a
stalls & mem: fe n/a  be n/a  stlf n/a  allocs 3  buf-copies 0  regime=MIXED

STATIC FUNCTIONS (top 5 of 15, objdump=/Library/Developer/CommandLineTools/usr/bin/llvm-objdump)
  1004B  vec=1B  frame=112B  spills=0  traps=15  std.rt.arena_grow
  1216B  vec=1B  frame=64B  spills=0  traps=10  std.rt.rt_lossy_decode
  768B  vec=1B  frame=64B  spills=0  traps=10  std.rt.ffi_cstr_retire_slot
  576B  vec=1B  frame=48B  spills=0  traps=5  std.rt.guard_free_in
  452B  vec=1B  frame=48B  spills=0  traps=5  std.rt.slab_release_segment

FINDINGS (15 total, 33 objects)
 1. LoopTrap l___blood_trap_common count=21: surviving trap/bounds_check call in machine code (21)
    fix: slice src[start..end] once before loop or add requires bound
 2. LoopTrap std.rt.arena_grow (std/rt/arena.blood) count=15: __blood_trap_integer_overflow (bir_checked=0)
    fix: slice src[start..end] once before loop or add requires bound
 ...
 10. LoopTrap std.rt.prof_w_sanitized (std/rt/buf.blood) count=4: __blood_trap_integer_overflow (bir_checked=2)
     fix: slice src[start..end] once before loop or add requires bound
  ... (+5 more; pass --json for full list)
```

以及只看静态分析的 `--static`：

```text
$ blood profile hello.sizes.main --static
profile hello.sizes.main  cpu=apple-arm64  mode=static  def=7b61c859  std=default (ok)
static: 33/33 objects scanned (aarch64-apple-darwin, 0 runs)

STATIC CENSUS (33/33 disassembled, tool=llvm-objdump, arch=aarch64, L1I=128 KiB (est, apple-arm64 E; 192 KiB P))
  code: 475 fns, 137.9KiB total, 38481 insns, 2510 calls, 5641 branches
  trap-calls: 292/2510 (11.6%)  brk #1: 17
  acquire/lock: 549
  empty/static-buf (heuristic): 182 calls (10 guarded)
  tls/tlv: 348  mulh/magic-div: 20 (hw div: 19; crypto also uses umulh)
  top fns vs L1I (est) (top 15 of 475):
    5.3KiB (4.2% of L1I)  1362 insns  traps=0  l___blood_unwind_write_body
    ...
```

怎么读这些输出：

- `pmu` 里的 `br-miss`、`l1d`、`dtlb`、`llc` 在本机（macOS 没有开放这些计数器）是 `n/a`，但指令数、周期、IPC、分配、字节拷贝仍然有。
- `FINDINGS` 里的 15 条全在 `std.rt` 运行时里（`arena_grow`、`rt_lossy_decode` 等），例如 `l___blood_trap_common` 里还有 21 个存活的 trap/越界调用——这是**默认开启溢出和边界检查的代价**，也告诉我们如果要优化：先看能不能用 `requires`/切片前置让证明器消掉它们，而不是先加 `@overflow(wrap)`。
- 分配只有 3 次、字节拷贝 0 次：这个程序基本就是启动运行时 + 写 stdout。
- `--static` 不运行程序，直接反汇编所有对象做普查：475 个函数、138 KiB 代码、292/2510 个调用是 trap 调用（11.6%）、哪些函数占 L1I 最多。这些都能作为「优化前 vs 优化后」的对比指标。

## 工具：profile 与 bench

`docs/guide/perf.md` 的完整工具箱：

| 问题 | 命令 |
|---|---|
| 哪个编译器阶段慢/重？ | `blood check --self-profile`（第（十）篇用过）、`--self-profile-json`、`--self-profile-trace FILE` |
| 程序时间花在哪？ | `blood profile ENTRY --lines`；`--callers SUBSTR` 看谁调用 |
| 某个函数编译成什么？ | `blood profile ENTRY --fn SUBSTR --asm` |
| 谁在分配？退出时什么还活着？ | `--alloc`、`--heap-live` |
| 还剩哪些 trap/spill？ | `--static`；`--prove` 统计 LLVM 之前的检查数 |
| PGO 里谁跑得最多？ | `--profdata PATH`（数次数，不测时间） |
| 是不是变慢了？ | `--save TAG` 后 `--compare TAG`（指令、分配或拷贝上升则退出 2） |
| 和另一个程序谁快？ | `--against CMD`（成对交替，`--runs` 必须是偶数且 ≥6） |

代码里能直接取数的 API：`std.perf.now_ns()`；每线程的 `heap_allocs()`、`heap_bytes()`、`buffer_copies()`。要让一个数或 bool 不被优化掉，用 `x.black_box()`。

基准的写法与规则：

- 函数签名固定：`pub fn bench_* (mut b: std.perf.Bencher) -> u64`，不能有 `needs`、`fails`、`requires` 或类型参数；只要有一个匹配的基准声明了 `needs`，`blood bench` 会在跑任何基准之前以 `unsupported_service_needs` 退出。
- **release 构建保留溢出检查**。要和 Rust 比，对手也要用 `-C overflow-checks=yes` 才对等。
- `blood build` 的 `--lto thin`（Linux 目标需要 `ld.lld`）、`--opt 3`、`--pgo generate` → `--pgo use=merged.profdata`；改完重新 profile。
- `BLOOD_THREADS`（`1..=4096`，0/非法/超过回退到 CPU 数）控制 `PoolTasks` 宽度；`BLOOD_JOBS` 控制编译器并行；`BLOOD_OBJ_CACHE=0` 关对象缓存。
- 本机 CPU 由 `BLOOD_CPU` 选：`native`、`generic` 或 Clang 认识的名字（如 `apple-m4`）。

## 预算、溢出与内联

- **`@budget(max_steps:, max_heap_allocs:, max_buffer_copies:)`**：在 `const`/编译期是错误；在 `fn` 是运行时 trap（`step_budget_exceeded`、`heap_budget_exceeded`、`buffer_copy_budget_exceeded`），trap 落在越界的那次分配或拷贝上。`provide { std.mem.Arena }` 的内存不计进预算。预算会阻止内联——放到私有的测试 wrapper 上，不要放到热叶子函数。
- **`@overflow(wrap)`**：逐函数开启回绕语义（`+`、`-`、`*`、一元 `-` 回绕，移位计数按位掩码）；`MIN / -1` 和 `MIN % -1` 仍 trap。默认是 `@overflow(trap)`——这也是 Wasm 基准里 Blood 与 Rust 对等的关键：两边都保留溢出检查，只对显式的 `@overflow(wrap)` 辅助函数放开（对齐 Rust 的 `wrapping_add`/`wrapping_mul`）。
- **内联**：`@inline` 是提示，`@inline(always)` 强制，`@inline(never)` 让热辅助函数留在外面；把小的 `@inline` 快路径和 `@cold` 慢路径分开，不要同一个函数上同时放两个。
- **SIMD**：`std.simd.*.load_slice` / `store_slice`；x86-64-v3 上优先两个 `u8x32` 配 `boolx32.bitmask()` 而不是 `u8x64`；没有运行时检测别用 `pdep`/`pext`（AMD Zen 1/2 上很慢）。
- **并行**：`par_for_chunks_mut`、`par_map_dynamic`；不同线程写的原子用 `@align(128)` 或 `std.sync.CachePadded<T>` 隔开。
- **派生与布局**：`@derive(Eq, Ord)` 先比 tag；`@derive(std.SoA)` 把每个字段放在自己的 `Vec` 里（结构体数组变数组结构体）。
- **隐藏拷贝**：第（三）篇那张克隆阶梯表在这里直接适用——`v[i]` / `get_view` 代替 `get`，`Map` 用 `keys_view` / `for_each`，循环复用 `v.clear()` 保留容量，热输出用 `Bytes` 的 `push_bytes` 而不是逐字节 push，`s.byte(i)` 先取 `let b: [u8] = s`。
- **文件与套接字**：`std.sys.Poll` 在 Linux 是 epoll、macOS 是 kqueue、Windows 是 WSAPoll；Linux 上 `std.sys.Uring.open` 被拦时返回 `.None`，回退到 `Poll`；`Net.connect_start` 非阻塞连接；`std.os.SyncMode.Stable` 要最强刷盘，`.Ordered` 在 macOS/Linux 更快但 macOS 上只保证写顺序；`Fs.mmap_ro_os` / `mmap_ro_fd` 只给没人写的文件，别的进程可能改的共享内存用 `mmap_shm_ro_fd`；`std.sys.caps_snapshot()`（需要 `std.sys.Caps`，不在 `Host` 里）报告内核特性到底能不能用——**别按版本号猜**。

## 运行时默认值

`docs/blood-defaults.md` 是一份「不写就按这个来，代价是什么，怎么改」的清单：

| 领域 | 默认 | 代价 | 怎么改 |
|---|---|---|---|
| Map | 快速哈希，无随机种子 | 能选键的人能让查找变慢 | `std.SecureMap` |
| 内存 | 每线程保留一些已释放内存 | 突发后进程占用不马上降 | `BLOOD_RT_NOCACHE=1`（调试） |
| CPU | x86-64 用 AVX2，Apple Silicon 用 `apple-m1` | 老 CPU 上跑不起来 | `BLOOD_CPU=generic` |
| macOS 版本 | 15.0+ | 老系统跑不起来 | `MACOSX_DEPLOYMENT_TARGET=14.4` / `14.5.1` / `16`（低于 14.4 无效） |
| 预算 | 编译期 5000 万步 / 100 万次分配 | 长计算被拒 | `@budget` 上调，编译期上限 5 亿步 / 1000 万次 |
| 包权限 | 拉来的包无能力、无 C 调用 | 手动授权 | `Dep { caps, allow_ffi }`、`Grant` |
| TLS | 仅 TLS 1.3，不查吊销 | 不能用于生产 | 前面放反向代理或链接审计过的库 |
| 标准库 | 随 `blood` 附带预编译 std-store | 无（跳过重建 std） | `BLOOD_STD_STORE` |

### 内存分配器

- 线程把刚释放的小块留下复用：
  - **≤4 KiB 的块**进 free list，每线程最多约 202 KiB；
  - **32/64 字节块**来自 16 KiB slab；一次突发后，普通线程保留峰值的最多四分之一，范围 4～64 MiB；线程池 worker 在批次间保留 512 KiB、空闲时 128 KiB；
  - **更大的块**直接走系统分配器；线程退出时全部归还。
- 三个调试开关（都保留 `BLOOD_RT_` 前缀）：

| 开关 | 效果 |
|---|---|
| `BLOOD_RT_SCRUB=1` | 释放时用 `0xDD` 填充并在复用前检查（抓 use-after-free） |
| `BLOOD_RT_NOCACHE=1` | 每次分配都走系统分配器，方便 `leaks` / Instruments；`--asan` 在 Linux/macOS 上自动启用 |
| `BLOOD_RT_GUARD=1` | 分配旁边放 guard page |

### CPU 目标

| 目标 | 默认编译为 |
|---|---|
| x86-64 | `x86-64-v3`（AVX2，Intel Haswell / AMD Zen 或更新） |
| Linux arm64 | `armv8.2-a` + dot product + LSE 原子 |
| Windows arm64 | `armv8-a` + LSE 原子 + crypto |
| Apple Silicon / 模拟器 | `apple-m1` |
| iPhone 等 Apple 设备 | Clang 对该设备的默认值 |
| WebAssembly | 128 位 SIMD、bulk memory、mutable globals、sign extension、saturating conversions |

`BLOOD_CPU=generic` 在所有目标上省略可选 CPU flag（WebAssembly 上也去掉 `-msimd128`，SIMD 仍会降级实现）；`BLOOD_CPU=no-simd128` 还会给 LLVM 传 `-mno-simd128`；`BLOOD_CPU=x86-64-v4` 开 AVX-512；以 `-` 开头的值（如 `-march=armv8-a+crypto`）直接传给 Clang。跨架构构建忽略 `BLOOD_CPU`，除 `generic` 和 WebAssembly 特性（`no-simd128`）外。

有些代码（SHA-256、AES-GCM、CRC-32）会运行时检测 CPU 指令：x86-64 上 `BLOOD_CPU=-mno-sha`、`-mno-aes`、`-mno-pclmul` 会去掉对应 helper；`-mno-*` 会替换 `-march=x86-64-v3`（例如 `-mno-sha` 选标量 SHA-256，而 AVX2 无 SHA 的 CPU 用 `native` 会走直接 AVX2）。

## Wasm 对决：六个工作负载

`bench/wasm/` 是一套「诚实对决」的基准：六个真实工作负载，**一套 ABI，两边都编译成 freestanding `wasm32-unknown-unknown`**，在同一个 JS 引擎里跑（README 记录的是 Bun 1.4.4 / JSC 和 Node 26.14.0 / V8）。

### 两边怎么编

- **Blood**：零 `unsafe`、零 host imports、**默认开启编译器溢出 trap**（除了显式 `@overflow(wrap)` 的 helper）。
- **Rust**：按生产用户的方式构建——`-C opt-level=3 -C lto=fat -C codegen-units=1 -C panic=abort -C strip=symbols -C target-feature=+simd128`。
- 两边都用 `--stack-first -zstack-size=1048576`（1 MiB 栈）；Rust 有 3 个 `unsafe` 块，全在 kernel 之外（`std::alloc` 和把宿主 `(ptr, len)` 变 slice 的 `from_raw_parts`），每个 kernel 本身都是安全 Rust。
- **速度数字不在 README 里**：项目明确写着「Speed numbers are left out until they are measured again」。所以这一篇不会给你「Blood 比 Rust 快 X%」的结论——仓库自己也没给。

### 六个工作负载

| # | 工作负载 | 测试数据 | Blood 侧 | Rust 侧 |
|---|---|---|---|---|
| 1 | `csv_parse` | `csv_18k.csv`：881,124 B，18,001 条记录，90,005 个字段，带引号逗号、双引号转义、CRLF | `csv.fold_all(data, Options.rfc4180(), SpanFold{})` | 手写 RFC 4180 span 遍历（`csv` crate 会复制字段，不算同构） |
| 2 | `csv_count` | 同上 | 一遍 `csv.scan_all(…, NoopSink{})`（SIMD 64 字节 mask） | 同一遍历的计数版，一遍，不生成 span |
| 3 | `regex_teddy` | `regex_corpus.txt`：4,670,098 B，50,609 行，每 37 行出现 16 个 needle | `regex.Teddy.from_strs(16 needles)` + `find_longest_at` 循环 | `aho-corasick` 的 `LeftmostLongest` `find_iter` |
| 4 | `json_ndjson` | `ndjson_64k.ndjson`：6,143,230 B，64,000 条记录 | `std.json.Framer` + `std.json.decode_bytes<Rec>`（`@derive(std.Json)`） | `serde_json::from_slice::<Rec>`（借用 `&str` 字段） |
| 5 | `blake3_4mb` | `rand_4mb.bin`：4,194,304 B，xorshift64* 固定种子 | `std.hash.blake3(data)` | `blake3` crate（`+simd128` 下开 `wasm32_simd`） |
| 6 | `sha256_4mb` | 同上 | `std.crypto.sha256(data)` | `sha2` crate（wasm32 上标量） |

两边都用相同的 FNV-1a 64 折叠函数算校验和（`mix(h, v) = (h ^ v) * P`，外层每轮混入 `seed` 和 `i`），`iters = 1, seed = 0` 的返回值就是 payload 校验和，钉在 `expected.tsv` 里。每个计时样本都用 JS 重算折叠并核对——**kernel 没法靠缓存或提前算好答案作弊**。

### 11 道硬门禁

`run.mjs` 在任何数字打印之前强制检查（失败就不出表）：

1. 每个 fixture 的 SHA-256 和字节数匹配钉死的值；
2. 两个模块的 `WebAssembly.Module.imports(mod).length === 0`；
3. 两边都去掉 `name` 自定义段；
4. 两个模块都导出 `memory` 和六个 kernel；fixture 在循环外只拷贝一次；
5. 两个模块的 SHA-256 必须不同（防止拿自己和自己比）；
6. 两边 payload 校验和相等，且等于 `expected.tsv`；
7. 每个预热/计时样本都匹配重算的折叠值；
8. ABBA 交替（blood, rust, rust, blood），21 个 ≥25 ms 的样本，5 次预热之后；
9. **活性检查**：每个模块单独满足 `T(10 × iters) / T(iters) ∈ [8.5, 11.5]`——排除被短路/被提前折叠的 kernel；
10. 尺寸用实际执行的字节量，两边用同一个钉死的 `gzip -9 -n`，对决里不用 `wasm-opt`（单独尺寸表里标注 `wasm-opt` 行）；
11. 没有基准专用编译路径：Blood kernel 调用的是随包发布的 `pkg/csv`、`pkg/regex`、`std/json`、`std/hash.blood`、`std/crypto`，无 `unsafe`、无未检查边界。

### 什么算公平，什么不算

README 的「What this measures, and what it does not」把不对称之处主动写了出来：

- **`regex_teddy` 是算法不对称的一行**：`aho-corasick` 没有 wasm SIMD 预过滤，跑标量自动机；`pkg/regex` 的 Teddy 是 `v128` nybble-swizzle 预过滤。`run.mjs` 在 JSON 里标 `excluded_from_wins: true`，必须单独报告，不能算成 Blood 的胜利，也不能折进聚合。
- **`blake3_4mb` 是同 SIMD 行**：Rust 侧也开 `wasm32_simd`，两边都是最快的 Wasm SIMD128 压缩器，没有人被留在标量路径。
- **LTO 形态不同**：Rust 用跨 crate 的 `lto=fat`；Blood 按分片发 `-flto=thin`，由 `wasm-ld --lto-O3` 链接。
- **没有 `wasm-opt`、没有 `wasm-bindgen`、没有线程、没有 `HashMap`、没有时钟**：两边都是 `new WebAssembly.Instance(mod, {})`。
- 堆分配的 ABI 差异在计时区外：Blood 导出 `blood_alloc(len, align)` / `blood_free(ptr, len)`，Rust 导出 `bench_alloc(len)` / `bench_free(ptr, len)`。

## 尺寸表与它的边界

这是 README 里唯一给出的数字（2026-12-22，Blood 0.0.18，Rust 1.100.1；单位：字节）：

| 构建 | Blood raw | Rust raw | Blood gzip | Rust gzip |
|---|---:|---:|---:|---:|
| 为速度（默认 `opt-level=3`） | **228,558** | 255,238 | **70,195** | 95,585 |
| 为体积（`--opt z` / `opt-level="z"`） | **154,361** | 200,803 | **56,040** | 74,777 |
| 为体积后 `wasm-opt -Oz` | **140,377** | 175,300 | **52,093** | 71,464 |

按 gzip 列算，Blood 比 Rust 小：

- 速度构建：`1 - 70,195 / 95,585 ≈ 26.6%`
- 体积构建：`1 - 56,040 / 74,777 ≈ 25.1%`
- 再过 wasm-opt：`1 - 52,093 / 71,464 ≈ 27.1%`

所以 README 的「压缩后小 25% 到 27%」就是这三行算出来的。它的限定条件同样重要：

- 只比较**这六个工作负载**，不是所有程序；
- Rust 用的是原装标准库 + `lto="fat"`、`codegen-units=1`、`panic="abort"`、strip；**针对体积重编 Rust 标准库可能进一步缩小差距**（README 自己提醒了）；
- 尺寸是在实际执行过的字节上量的（原始大小和 `gzip -9 -n`），`wasm-opt` 那行用 Binaryen 132，并且两边都过；
- 复现命令（来自 README）：

```sh
# 重新量体积行
blood build bench.wasm.root --opt z --cdylib --target wasm32-unknown-unknown -o bench/wasm/out/blood_bench.wasm
CARGO_PROFILE_RELEASE_OPT_LEVEL=z cargo build --release --target wasm32-unknown-unknown
wasm-opt -Oz --enable-simd --enable-bulk-memory --enable-nontrapping-float-to-int \
    --enable-sign-ext --enable-mutable-globals --enable-multivalue --enable-reference-types \
    in.wasm -o out.wasm
gzip -9 -n -c out.wasm | wc -c     # Apple gzip 487.0.1
```

还有一个和体积/正确性相关的回归：旧的默认 wasm 栈是 64 KiB，而解析器（parse→resolve）调用链约 71 KiB，会在 `num_suffix_code` 里 trap。现在构建显式用 1 MiB 栈；`resolver-probe/run.mjs` 用 7 个案例（数字字面量与非数字字面量）回归这条路径，要求全部解析成功且无 host imports，并用隔离 store、`BLOOD_OBJ_CACHE=0`。

## 我们没复现的部分

诚实交代本文的实测边界：

- 本机是 macOS 27.3 / Apple Silicon，**没有 `wasm-ld`**（Apple 的 CLT 不带 `wasm32` 目标），所以没有复跑 Wasm 对决、没有验尺寸表；上面的 Wasm 数字是仓库 README 在 Blood 0.0.18 上测的，而我们用的编译器是 0.0.22——版本差异不可忽略。
- 本机的 `blood profile` 输出里 PMU 的 `br-miss`、`l1d`、`dtlb`、`llc` 是 `n/a`；不同机器这些字段可能有值。
- `blood bench` 的小基准和 `blood profile` 的 `hello.sizes` 都是玩具程序，只用来说明工具的读法，不代表任何性能结论。
- 真正想复现 Wasm 对决：在 macOS 上装 Homebrew LLVM/LLD（`brew install llvm lld`）或设置 `BLOOD_CC` / `BLOOD_WASM_LD`，按 `bench/wasm/README.md` 的 Reproduce 步骤构建两半，然后 `node bench/wasm/run.mjs` 和 `bun bench/wasm/run.mjs` 各跑一次。

## 一张图总结

```mermaid
flowchart TD
    A["怀疑某处慢"] --> B["blood profile ENTRY"]
    B --> C["--lines / --callers / --fn --asm 定位热点"]
    B --> D["--alloc / --heap-live 看分配"]
    B --> E["--static / --prove 看 trap 与检查"]
    B --> F["--save TAG 保存基线"]
    F --> G["只改一处，再 --compare TAG"]
    H["blood bench --save / --compare"] --> G
    I["--against 对手命令，ABBA 交替"] --> G
    G --> J{"指令、分配或字节拷贝下降且校验一致?"}
    J -->|"否"| K["回退或换方案"]
    J -->|"是"| L["保留改动，再考虑 --lto / --pgo 复测"]
```

带走三句话：

- **先量再改**：`blood profile` 给时间、分配、检查数、静态 census；`blood bench` 给统计和回归门禁；`--against` 做交替对比。
- **默认值都有代价表**：不随机化的 `Map`、线程缓存分配器、AVX2/`apple-m1` 的 CPU 下限、溢出 trap、预算——知道代价再决定改不改。
- **看基准先看门禁**：Wasm 对决的 11 条门禁、`excluded_from_wins` 的 Teddy 行、没公布的速度数字、只覆盖六个工作负载——这些限定词和数字本身一样重要。

下一篇讲安全：ownership 检查器还接受什么、`caps`/`grants` 保护到哪、哪些密码学组件未审计——[（十三）安全模型与信任边界](13-security-and-trust-boundaries.md)。
