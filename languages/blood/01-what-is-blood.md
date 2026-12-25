# （一）Blood 是什么：一门自举的系统语言，把「编辑到结论」当卖点

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包（commit 609f4152，2026-12-24 构建）与 anomalyco/blood 仓库快照 f722a84（2026-12-24）。示例在本机 macOS 27.3 / Apple Silicon 上实跑。
> 系列：Blood 系列（1/14）· 认识 Blood。

看一门新语言，先别看语法。先看它的招牌菜：它到底在为什么较劲。

Rust 较劲的是「不靠 GC 也要内存安全」，所以有了所有权和生命周期；Zig 较劲的是「不做隐藏的控制流和分配」，所以有了 comptime 和显式 allocator；Go 较劲的是「工程上的简单」，所以有了 GC、goroutine 和一套固执的工具链。

Blood 的 README 第一句话是：**「一门快得离谱、能构建一切的语言。」** 展开来，它的四条主线是：

1. **编辑到结论要快**——增量检查、增量测试；
2. **测试要好写**——函数把依赖的服务写进签名，测试直接换掉；
3. **内存安全但不要 GC，也不要生命周期参数**——编译期所有权检查；
4. **自带一整套库**——从 SQLite、HTTP 到原生 GPU UI，都在同一个仓库里。

这篇文章先把 Blood 是什么、仓库里有什么、装起来长什么样说清楚；具体的语言细节从第二篇开始逐层拆。

## 目录

- [它是什么](#它是什么)
- [七个卖点，逐条看](#七个卖点逐条看)
- [仓库地图](#仓库地图)
- [装起来，跑第一个程序](#装起来跑第一个程序)
- [和别的系统语言放在一起](#和别的系统语言放在一起)
- [它现在还不是什么](#它现在还不是什么)
- [这个系列怎么读](#这个系列怎么读)
- [系列文章](#系列文章)

## 它是什么

- 仓库：[anomalyco/blood](https://github.com/anomalyco/blood)，MIT 许可证。
- 定位：系统编程语言，编译到原生代码和 WebAssembly。
- 实现：**自举**——编译器本身是用 Blood 写的，只有宿主绑定（主机 I/O、系统调用等）还需要原生代码。
- 状态：README 和 `skills/blood/SKILL.md` 都把警告放在最前面——**早期 pre-alpha，1.0 之前不保证向后兼容，不要用于生产环境；密码学与 TLS 未审计。**

先看仓库规模。以下数字来自对快照 `f722a84` 的统计（`wc -l` 与文件计数）：

| 统计项 | 数值 |
|---|---:|
| 仓库内 `.blood` 文件（全文口径） | 6,100 个 / 4,171,935 行 |
| `compiler/` `std/` `pkg/` `apps/` `examples/` 下 `.blood` 文件 | 5,817 个 / 4,097,256 行 |
| 其中生产代码（不含 `*_tests.blood`、`*_spec.blood`） | 1,988,555 行 |
| 其中测试文件（`*_tests.blood`） | 2,108,446 行 |
| `compiler/` 下 `.blood` 文件 | 2,236 个 |
| `compiler/` 生产代码行数（不含测试） | 675,379 行 |
| `std/` 下 `.blood` 文件 | 639 个 |
| `pkg/` 一级目录 | 90 个 |
| `apps/` 一级目录（自研命令行工具） | 24 个 |
| 测试块 `test "..."` | 38,571 个 |
| `@derive(...)` 出现次数 | 13,761 次 |

（`*_tests.blood` 之外的 255 行在 `*_spec.blood` 文件里，所以生产 + 测试不等于总数。）

两个信号很显眼：**测试行数和生产行数几乎一样多**（2.11M vs 1.99M），以及编译器接近 68 万行 Blood 生产代码。这不是一门「语法设计完、没多少东西可跑」的玩具语言，而是一个把编译器和标准库当真实产品在维护的仓库。

也正因为盘子大，它的文档里反复出现一条写给编码 Agent 的指令：不确定某个符号或签名，先跑 `blood map` / `blood show`，不要凭记忆抄。`skills/blood/SKILL.md` 和 `AGENTS.md` 是仓库的一等公民。这一点在本系列里会经常看到。

## 七个卖点，逐条看

README 的七个卖点，我们用 0.0.22 发行包在本机做了最小验证。表中的「验证」都是后文会给出完整代码和输出的实验，不是转述 README。

| 卖点 | README 的说法 | 我们在实验室里看到的 | 详见 |
|---|---|---|---|
| 增量检查 | `blood check` 复用之前的结果，`blood test` 跳过结果不可能变化的测试；360 万行代码里改一处编译器函数约 0.2 秒 | 小项目 `hello`：空库首次 `blood check` 0.45 秒，热检查 0.01 秒；改函数体后 `--json` 显示 `generation 2 → 3`、`rechecked 1`；重复 `blood test` 出现 `cached=8` | [（十）](10-incremental-query-and-store.md) |
| 易于测试 | 函数声明自己用到的服务，测试里可以替换成内存实现；支持属性测试和模型检查 | 属性测试把失败输入从 535 缩到 1（14/192 probes）；模型检查 `CounterModel` 穷举出 3 个状态、5 条边；`MemFs` / `Clock.Fixed` / `Stdio.Capture` 全部通过 | [（四）](04-effects-errors-and-services.md)、[（五）](05-testing-and-tooling.md) |
| 内存安全 | 编译期检查所有权，没有 GC，也没有生命周期参数 | 故意写错 `use_after_move`、`live_view`、`moved_read_param`、`region_escape_return`，四条都给出可读的诊断和修复提示；`size_of<str>() == 24`、`size_of<Vec<u64>>() == 24` | [（三）](03-ownership-and-memory.md) |
| 结构化并发 | 任务可以竞速、并行或设置时间限制；作用域等待所有任务结束再返回 | `race`、`with_timeout`、`par_map`、`Mutex`、`Atomic`、`Channel` 测试全部通过；`blood test --list` 会标出每个用例走 `vm` 还是 `native` | [（六）](06-structured-concurrency.md) |
| 编译期代码生成 | `@derive` 生成 JSON、命令行和 HTTP 代码 | `@derive(cli.Command)` 生成的 `--help`、参数错误提示和退出码都可用；`@derive(http.Api)` 的客户端/服务端不打开套接字就完成一次调用 | [（八）](08-compile-time-derives.md) |
| 开箱即用 | 仓库自带原生 UI、SQL、HTTP 等更多库 | 仓库有 90 个 `pkg/` 一级目录；`sql.sqlite.Memory` 与派生 HTTP 测试都跑通 | [（十一）](11-batteries-included-packages.md) |
| 小巧的 WebAssembly | 基准模块 gzip 后比 Rust 版本小 25%～27% | 本机没有 `wasm-ld`，未复跑；核对了仓库里 11 道门禁与尺寸表 | [（十二）](12-performance-and-wasm.md) |

几点必须说清楚：

- **0.2 秒那个数字**是 README 在 Blood 自己 360 万行代码上的说法；我们的 0.45 秒 / 0.01 秒是在几万行的玩具项目上测的，只能说明「冷热两条路径确实不同」，不能外推成大仓库的性能结论。第（十）篇会拆存储和查询模型，解释它为什么有可能做到。
- **内存安全**是有前缀的：SECURITY.md 明说所有权检查器仍在早期，会接受一些不安全程序。「编译器能把你的错误拦下来」不等于「已经形式化验证」。
- **Wasm 体积**是项目自己 2026-12-22 用 Blood 0.0.18 和 Rust 1.100.1 测的六工作负载尺寸表；README 里速度数字则明确写着「重新测量之前不放」——这份克制本身值得记一笔。

## 仓库地图

```mermaid
mindmap
  root((blood 仓库))
    语言本体
      compiler 675379 行生产代码
      std 639 个文件
      skills/blood 给编码 Agent 的说明书
    包与应用
      pkg 90 个包目录
      apps 24 个命令行工具
      examples 示例与 Wasm 基准
    工程保障
      docs 指南 规范 发布说明
      bench 性能基准与对手程序
      releases 各版本变更记录
```

| 目录 | 内容 | 系列里在哪里讲 |
|---|---|---|
| `compiler/` | 自举编译器：语法、解析、类型检查、所有权、BIR、LLVM、链接、Driver、查询与存储 | [（九）](09-self-hosted-compiler.md)、[（十）](10-incremental-query-and-store.md) |
| `std/` | 标准库：`Vec`、`Map`、`str`、`Bytes`、JSON、任务、测试、压缩、加密（未审计） | [（七）](07-stdlib-data-and-text.md) |
| `pkg/` | 90 个第一方包：SQLite、HTTP、UI、正则、验证库、图像、PDF…… | [（十一）](11-batteries-included-packages.md) |
| `apps/` | 24 个自己用 Blood 写的工具：`bgrep`、`bjq`、`bsqlite`、`bmd` 等 | [（十一）](11-batteries-included-packages.md) |
| `bench/` | `wasm/`、`1brc/`、`scheduler-eval/` 等性能基准 | [（十二）](12-performance-and-wasm.md) |
| `docs/` | 指南、风格约定、架构不变量、发布流程 | 全系列 |
| `skills/blood/` | 给编码 Agent 的 `SKILL.md` 与示例；语法参考与陷阱清单 | [（二）](02-basics-syntax-and-types.md)、[（十四）](14-design-tradeoffs-and-state.md) |

`apps/` 的 24 个目录是：`bawk2`、`bbat`、`bbench`、`bcsv`、`bdev`、`bdiff`、`bdu`、`bfd`、`bfzf`、`bgrep`、`bhash`、`bjq`、`blood-loc`、`blood-sd`、`blood-tools`、`bmd`、`bpm`、`bproto`、`bsed`、`bsort`、`bsqlite`、`bterm`、`btoml`、`bwc`。从 `grep`、`jq`、`sed`、`sqlite` 到终端和包管理，它自己吃什么狗粮一目了然。

## 装起来，跑第一个程序

官方发行包覆盖 macOS arm64、Linux x86-64、Linux arm64，以及实验性的 Windows x86-64。本机是 Apple Silicon，装的是 `v0.0.22` 的 `macos-arm64` 包。安装步骤就是把归档、校验文件下载下来，`shasum -a 256` 校验，再解压到同一个目录（`blood` 和 `std-store/` 必须放在一起）：

```bash
ver=0.0.22
base="https://github.com/anomalyco/blood/releases/download/v$ver"
curl -fsSL "$base/blood-$ver-macos-arm64.tar.gz" -o blood-$ver-macos-arm64.tar.gz
curl -fsSL "$base/SHA256SUMS.txt" -o SHA256SUMS.txt
grep "  blood-$ver-macos-arm64.tar.gz\$" SHA256SUMS.txt > archive.sha256
shasum -a 256 -c archive.sha256
mkdir -p install && tar -xzf blood-$ver-macos-arm64.tar.gz -C install
./install/blood --version
```

实际输出：

```text
blood-0.0.22-macos-arm64.tar.gz: OK
blood 0.0.22 (#609f4152, store vintage #97d9c993)
```

然后新建一个项目：

```bash
blood new hello
```

生成的 `hello` 目录里有 `package.blood`、`main.blood`、`AGENTS.md` 和忽略 `.blood/` 的 `.gitignore`。`main.blood` 是：

```blood
namespace hello

pub fn greet() -> str {
    "hello from hello\n"
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    std.sys.Stdio.write_out(greet())?
}

test "greets" {
    assert greet() == "hello from hello\n"
}
```

四条命令，四个真实结果：

```text
$ blood check
ok: check

$ blood test
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0

$ blood run
hello from hello

$ blood build -o hello-bin
ok: built hello.main -> /tmp/blood-lab/hello-bin
```

顺手看一下三种构建的体积差别（同一台机器）：

| 构建方式 | 产物大小 |
|---|---:|
| `blood build --dev` | 4.7 MB |
| `blood build`（默认 release） | 132.7 KB |
| `blood build --opt z` | 99.6 KB |

默认 release 只有 132.7 KB，是因为这个小程序没有把整个标准库拖进去——依赖按可达性裁剪。这一点在第（十二）篇讲构建与 profile 时会再遇到。

## 和别的系统语言放在一起

下面是一张「粗略定位」表，不是性能评测；每门语言都可以举出反例。

| 维度 | Blood | Rust | Zig | Go |
|---|---|---|---|---|
| 内存管理 | 无 GC，编译期所有权；无生命周期参数 | 无 GC，所有权 + 生命周期参数 | 手动分配器，无隐藏分配 | 垃圾回收 |
| 共享/多态 | `service` + `layer`、泛型、`enum`；当前没有 trait object | trait + `dyn`、泛型 | comptime、接口为结构 | interface、泛型 |
| 错误与副作用 | `fails { E }`、`needs { S }` 写在签名里，`?` 传播 | `Result<T, E>`，无 effect 行 | 错误值显式返回 | `error` 返回值 |
| 并发 | 结构化并发：`scope`、`race`、`all`、取消 | 线程、async、rayon 等由生态提供 | 线程，标准库较薄 | goroutine + channel |
| 编译期能力 | `@derive` 展开、`const` 在 BIR VM 求值、`@budget` 限额 | 过程宏 / 声明宏 | comptime 执行任意 Zig | 基本没有 |
| 自带库 | 很大：SQLite、HTTP、UI、压缩、正则 | 标准库小，靠 crates | 标准库小，靠包管理 | 标准库中等 |
| 生态与成熟度 | 早期 pre-alpha，无中心包仓库 | 成熟工业生态 | 成长中的生态 | 成熟工程生态 |

Blood 最有辨识度的三点：

1. **服务即依赖**：`needs { std.sys.Fs }` 不是注释，是类型检查的一部分；测试替换服务不需要 mock 框架（第（四）篇）。
2. **没有生命周期参数**：借用的来源由检查器推断，调用方按函数摘要重新检查（第（三）篇）。
3. **编译器本身是一个增量查询数据库**：`blood check`、`blood show`、`blood lint` 共享一个内容寻址的 store（第（九）、（十）篇）。

## 它现在还不是什么

读 README 容易只看「快得离谱」，同样要看的是「现在别拿它干什么」：

- **不要用于生产环境**：README、`SKILL.md`、`SECURITY.md` 三处都写了。1.0 之前不保证向后兼容，0.0.21 → 0.0.22 的发布说明里就有多项破坏性变更（例如跨包读 `priv` 字段被拒、`ShmMap` 封闭、缓存格式 33 → 34）。
- **密码学与 TLS 未经审计**：`std.crypto`、`std.hash` 的 BLAKE3、`pkg/bls`、`pkg/jwt`、`pkg/kzg`、`pkg/merkle`、`pkg/secp256k1`、`pkg/tls`、`pkg/http/tls` 都在名单上。生产环境要 TLS，应该在前面放 Caddy / nginx / HAProxy / Cloudflare，或者链接经过审计的原生库。
- **所有权检查器还有已知缺口**：SECURITY.md 原话是「早期 pre-alpha，仍接受一些不安全程序」。
- **没有中心包仓库**：发布包的方式是给 Git 仓库打 tag，由使用方用 `blood pkg add github:owner/repo@v1.0.0` 添加。
- **语言特性还有缺口**：没有 `dyn` / trait object、关联类型、泛型 trait 方法；没有 import（只有 `@prelude` 可以裸写）；没有 `as` 转换；算术运算符不可重载；闭包是二等的（捕获变量的闭包必须直接传给调用，不能存起来）。
- **文档与发行版有漂移**：0.0.22 的 `pkg/http` 里是 `Notes.App` / `Notes.Client`，仓库 HEAD 的 README 已经写成 `Notes.Http.App` / `Notes.Http.Client`。本系列凡涉及可运行代码，都以 0.0.22 发行包实测为准；读 HEAD 源码时单独标注。
- **不接受外部 PR**：README 写明目前只收 issue，不收 pull request。
- **Windows 只是实验性支持**；WebAssembly 构建需要 `wasm-ld`（macOS 上 Apple 的 CLT 不带 `wasm32`，要另装 LLVM/LLD）。
- **不要信任随仓库带来的 `.blood/` 构建缓存**：SECURITY.md 建议不信任来源的仓库先删掉 `.blood/` 再让 Blood 重建。

## 这个系列怎么读

14 篇，分四部分：

| 路线 | 篇目 | 目标 |
|---|---|---|
| 语言线 | 01 → 02 → 03 → 04 | 会写：语法、类型、所有权、错误与服务 |
| 工具线 | 01 → 05 → 06 → 07 → 08 | 会用：测试与 CLI、结构化并发、标准库、编译期生成 |
| 编译器线 | 09 → 10 | 看懂：自举编译器的阶段划分与增量查询/存储 |
| 生态与判断 | 11 → 12 → 13 → 14 | 判断：包生态、性能与 Wasm、安全边界、设计取舍 |

时间紧的话，最少读 **02、03、04、05、09**：基础语法、所有权、效果系统、测试、自举编译器架构——这五篇覆盖 Blood 最有辨识度的设计。

系列有三个约定：

- **真实输出**：所有代码、诊断、测试、profile、bench 输出都来自本机的 `blood 0.0.22` 实测；为篇幅会截断长输出并标注。
- **版本分层**：可运行代码针对 0.0.22 发行包；仓库架构与源码分析针对快照 `f722a84`；两者不一致时（比如 `App` 改名）明确写出。
- **不替它吹**：README 没测的话（比如 Wasm 速度）就写「未测」；我们没跑的实验（比如 Wasm 对决）就写「未复现」。

## 系列文章

### 第一部分：语言

- [（一）Blood 是什么：一门自举的系统语言，把「编辑到结论」当卖点](01-what-is-blood.md) — 2026-12-25
  - 七个卖点逐条核对、仓库地图、安装与 hello、和其他系统语言的定位、已知边界。
- [（二）基础语法与类型：没有 import、没有 lifetime，先把数据装对盒子](02-basics-syntax-and-types.md) — 2026-12-25
  - `namespace`、`let`、`pub`/`priv`、结构体默认值、枚举与模式匹配、循环、泛型、trait、闭包、字符串、实跑测试与诊断。
- [（三）所有权与内存：不写 lifetime，让 24 字节把话说清楚](03-ownership-and-memory.md) — 2026-12-25
  - 借用、`mut`、`move`、视图和来源、零引用计数缓冲区、线性类型、克隆阶梯、Arena，以及四条真实拒绝诊断。
- [（四）效果、错误与依赖注入：needs / fails / provide 是一套东西](04-effects-errors-and-services.md) — 2026-12-25
  - 签名里的 `needs`/`fails`、`provide` 与 `layer`、`?`/`??`/`try`/`catch`、`defer`/`errdefer`、`MemFs` 等测试替身。

### 第二部分：工具与并发

- [（五）测试与工具链：属性测试会自己把失败缩小](05-testing-and-tooling.md) — 2026-12-25
  - `blood test` 的全部开关、种子测试与 `Tape` 缩小、`--replay`、模型检查 `verify.Model`、`map`/`show`/`lint`/`profile`/`bench`、增量测试缓存。
- [（六）结构化并发：任务有作用域，取消会等人](06-structured-concurrency.md) — 2026-12-25
  - `scope`/`fork`/`Task`、`all`/`race`/`race_ok`/`with_timeout`、`PoolTasks` 与 `Deterministic`、通道、互斥锁、原子、取消规则。
- [（七）标准库：str 管文本，Bytes 管字节，Map 默认不安全](07-stdlib-data-and-text.md) — 2026-12-25
  - `str` 的 24 字节与 UTF-8、`Bytes`/`[u8]`、`Vec`、`Map` 的插入顺序与 `remove` 行为、`SecureMap`、JSON、`split_views`。
- [（八）编译期代码生成：@derive 把 JSON、CLI、HTTP 的样板都写掉](08-compile-time-derives.md) — 2026-12-25
  - `@derive` 清单、`blood show --expanded`、CLI 派生实跑、JSON/SQL/HTTP 派生、v0.0.22 与 HEAD 的命名差异、`@budget`/`@overflow`。

### 第三部分：编译器内部

- [（九）自举编译器：68 万行 Blood 写成的编译器，从 AST 到 LLVM IR](09-self-hosted-compiler.md) — 2026-12-25
  - 各阶段目录与行数、BIR 线格式、LLVM 与原生开发后端、目标平台、`--emit ir` 实测、仓库的「单一所有者」规范。
- [（十）增量检查与存储：一次改一行，为什么不用重算全库](10-incremental-query-and-store.md) — 2026-12-25
  - `Stage<R>`/`Reads`/`CacheKey`/`Proposal`、缓存键的健全性规则、`store_v2` 的 WAL 与 `HEAD`、实测冷/热检查与 `rechecked` 计数。

### 第四部分：生态与判断

- [（十一）开箱即用的包生态：90 个包，SQLite、HTTP 和 GPU 窗口都在仓库里](11-batteries-included-packages.md) — 2026-12-25
  - 包清单、能力（caps）与授权（grants）、Git 发布与锁文件、SQLite/HTTP/UI 实测、24 个自研工具。
- [（十二）性能与 WebAssembly：先量再改，六个工作负载的诚实对决](12-performance-and-wasm.md) — 2026-12-25
  - `blood profile`/`bench` 实测、运行时默认值与内存开关、Wasm 对决的 11 道门禁、尺寸表及其适用边界。
- [（十三）安全模型与信任边界：ownership 检查器还在早期，密码学未经审计](13-security-and-trust-boundaries.md) — 2026-12-25
  - `std.Unsafe`、`caps`/`grants` 实测、下载包与 FFI 的信任边界、未审计清单、`SecureMap`、运行时合同与模型检查的边界。
- [（十四）设计取舍、现状与学习路线：Blood 适合谁，不适合谁](14-design-tradeoffs-and-state.md) — 2026-12-25
  - 语言取舍、仓库工程文化、版本状态、与 Rust/Zig/Go 的对照、上手指南与判断清单。

从第一篇开始：先把它装起来。下一篇进入语法——[（二）基础语法与类型](02-basics-syntax-and-types.md)。
