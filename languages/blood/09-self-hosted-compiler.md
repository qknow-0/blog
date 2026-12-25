# （九）自举编译器：68 万行 Blood 写成的编译器，从 AST 到 LLVM IR

> 本文基于 anomalyco/blood 仓库快照 f722a84（2026-12-24）的源码统计与文档，以及 Blood 0.0.22 官方发行包在本机的实测（macOS 27.3 / Apple Silicon）。
> 系列：Blood 系列（9/14）· 自举编译器。

把编译器想成一座工厂：左边进原料（`.blood` 源文本），中间经过裁剪、配型、质检、打包，右边出成品（可执行文件、库、Wasm）。大多数语言的工厂是拿另一门语言盖的——Rust 写的 rustc、C++ 写的 clang、Go 写的 gc。Blood 的工厂是**用 Blood 自己盖的**，只在最底下借了一点宿主绑定（宿主 I/O、系统调用这些不得不借的东西）。

这座工厂有多大？在快照 `f722a84` 上：

| 统计 | 数值 |
|---|---:|
| `compiler/` 下 `.blood` 文件 | 2,236 个 |
| 总行数（含测试） | 1,628,976 行 |
| 生产代码行数（不含 `*_tests.blood` / `*_spec.blood`） | 683,732 行 |
| 测试文件 | 1,126 个 / 944,989 行 |

工厂的地图写在 `compiler/README.md` 和 `compiler/package.blood` 里。这一篇按「阶段 → 目录 → 关键数据结构 → 真实产物」来读它。

## 目录

- [它从哪里来](#它从哪里来)
- [阶段地图](#阶段地图)
- [前端](#前端)
- [类型、derive 与编译期求值](#类型derive-与编译期求值)
- [所有权、控制流与 BIR](#所有权控制流与-bir)
- [后端：LLVM、原生与链接](#后端llvm原生与链接)
- [存储与查询](#存储与查询)
- [驱动与工具](#驱动与工具)
- [一次构建的真实产物](#一次构建的真实产物)
- [规范：单一所有者](#规范单一所有者)
- [一张图总结](#一张图总结)

## 它从哪里来

### 自举的种子

**编译器是用 Blood 写的**，但总要有第一个能跑的二进制。仓库的做法是「种子编译器」：

- `.github/release/seed.json` 固定了 `v0.0.22` 以及三个平台的 SHA-256（`linux-arm64`、`linux-x86_64`、`macos-arm64`）；
- 版本号的唯一来源在 `compiler/ir/version.blood`：`BLOOD_VERSION_MAJOR = 0`、`MINOR = 0`、`PATCH = 22`；
- `docs/releasing.md` 说明发布流程：改版本 → `sh tools/release-diff.sh` 生成 API 差异 → 写 `releases/pending/v<version>.md` → 跑 `compiler-release.yml` 工作流 → 合并它开的 `ci/seed-v<version>` PR（更新种子、SKILL 里的版本号、把发布说明归档到 `releases/`）；
- 发布说明里提到 Windows x86-64 的归档是通过 3 阶段冷启动自举（`B2 == B3`）构建并验证的——即「用上一版编译器编译当前编译器，再编译一次，两次产物一致」。

在本地，要从源码构建一个开发版编译器：

```sh
blood build --dev blood.drive.main -o /tmp/blood-dev
```

`compiler/package.blood` 是编译器自己的包定义：入口 `blood.drive.main`，能力列表是 `[.Fs, .Net, .Process, .Env, .Stdio, .Tty, .Clock, .Random, .Db, .Scheduler]`，并把所有源文件按**加载顺序**列成一批批 `Batch`：

- 生产批先加载：`bir → codegen → asm → llvm`（注释明确 `bir` 不依赖 `llvm`）；
- 测试批（如 `asm-tests`、`derive-ir`、`link-pipeline-tests`、`rewrite-tests`、`find-tests`、`resolve-group-tests`、`codec-tests`、`compiler-std-tests`、`tests`）标记为 `[.Test, .Leaf]`，普通加载会整批跳过；
- 规则是硬性的：**新文件必须同时在同一个提交里加进对应批**，否则它不会被加载。

还有一个自举的味道很浓的约束（`docs/compiler-workflow.md`）：**新语法要等一个发布**——`std/` 和 `compiler/` 必须能用 `.github/release/seed.json` 里固定的旧编译器编译，今天加的新语法要等下一个版本被固定之后才能在这两处使用。

### 编译期代码在哪里跑

`docs/compiler-workflow.md` 原话：编译期代码运行在 **BIR VM** 上，包括 `const` 初始化器和 `@derive` 展开。默认预算 5000 万步 / 100 万次分配；跑飞了会被预算拒绝，不会把编译器卡死。

## 阶段地图

`compiler/README.md` 的 pipeline map 把编译器分成六组：

| 组 | 目录 | 职责 |
|---|---|---|
| 前端 | `syntax/`、`ingest/`、`resolve/`、`rewrite/` | 词法/语法、AST、源码单元摄取、名字与隐私、重写 |
| 类型、derive、编译期求值 | `check/`、`derive/`、`eval/`、`comptime/` | 类型检查、密封、derive 展开、BIR VM、编译期折叠 |
| 所有权、CFG、BIR 验证 | `cfg/`、`own/`、`prove/`、`bir/`、`ir/` | 控制流图、所有权与借用、证明、BIR 线格式 |
| 代码生成、链接与后端 | `codegen/`、`emit/`、`llvm/`、`asm/`、`link/`、`dev/`、`dev_arm64/`、`dev_x64/` | 布局与 ABI、LLVM IR、原生降级、对象与链接 |
| 存储、查询与序列化 | `store_v2/`、`query/`、`codec/` | 内容寻址存储、查询/缓存键、二进制编解码 |
| 驱动、诊断与工具 | `drive/`、`drive_core/`、`diag/`、`print/`、`lint/`、`find/`、`lsp/`、`runner/` | CLI、工作区、诊断、格式化打印、lint、查找、LSP、测试运行器 |

生产代码行数（不含测试与 `*_spec`），从大到小：

| 目录 | 行数 | 目录 | 行数 |
|---|---:|---|---:|
| `drive/` | 99,222 | `link/` | 15,142 |
| `llvm/` | 63,550 | `resolve/` | 13,192 |
| `emit/` | 61,825 | `asm/` | 12,371 |
| `check/` | 58,584 | `syntax/` | 12,150 |
| `query/` | 48,742 | `store_v2/` | 10,425 |
| `own/` | 42,981 | `find/` | 8,552 |
| `drive_core/` | 36,475 | `diag/` | 8,548 |
| `eval/` | 34,929 | `bir/` | 7,506 |
| `prove/` | 29,631 | `codec/` | 7,145 |
| `lint/` | 24,491 | `dev_x64/` | 6,188 |
| `ingest/` | 17,076 | `ir/` | 5,873 |
| `cfg/` | 16,428 | `runner/` | 5,408 |
| `codegen/` | 15,264 | `print/` | 4,065 |
| `lsp/` | 3,932 | `comptime/` | 3,815 |
| `dev/` | 3,092 | `dev_arm64/` | 3,060 |
| `derive/` | 1,813 | `rewrite/` | 1,151 |
| `host/` | 259 | 顶层 `compiler/*.blood` | 847 |

（`compiler/std_tests/` 只有测试文件，生产行数计为 0。）可以看到 `drive/`（99k）比整个类型检查器（58k）还大——驱动、CLI 解析、构建计划、缓存会话这些「胶水」占了很大比重；`llvm/` + `emit/` 接近 12.5 万行，说明后端不是薄薄一层。

## 前端

- **`syntax/`**（12,150 行）：词法/语法、AST。`compiler/syntax/ast.blood` 开头的注释很能说明设计：

  > Blood's AST, written in Blood: `Type` and its parts, and `Expr`, `ExprKind`, `Pattern` and theirs. ... Variants are listed in canonical tag order and fields in wire order: a variant's tag is its position, so a new variant goes last, and reordering either moves every stored `DefHash`.

  也就是说 AST 的枚举变体顺序就是线性的 tag 顺序，**新变体只能追加**，重排会让每个存储的 `DefHash` 发生变化——这是给缓存和增量存储服务的约束（第（十）篇）。`Type` 里能看到 `Unit`、`Bool`、`Scalar`、`Str`、`Def`、`Slice`、`Array`、`Tuple`、`Variant`、`Closure`、`Param`、`Buf`、`Any`（`dyn Shape` 的表示，目前报 `unsupported_type`）、`Fn`、`Simd`、`View` 等。

- **`ingest/`**（17,076 行）：把源码文件/编辑转换成「抓取单元」（`SourceUnit`、`IngestDelta`，带 `path`、`batch`、`text`、`default_ns`），并维护 import 站点与谱系。它是常驻/增量模式的基础：外面只交逻辑 `EditOp`，语义身份里不混入文件路径或旧盐（`compiler/drive/query_v2.blood` 开头对此有长注释）。
- **`resolve/`**（13,192 行）：名字解析与隐私。`@prelude`、命名空间、`priv`、重复定义（`duplicate_definition`）都在这里；规范里点名它是「resolve/privacy」的单一所有者。
- **`rewrite/`**（1,151 行）：`blood rewrite --pass NAME` 的重写通道。

前端的产出是「带名字和隐私结论的声明集合」，交给类型检查。

## 类型、derive 与编译期求值

- **`check/`**（58,584 行）：编译器最大的语义阶段。目录下的子目录暴露了它的细活儿：`call/`（方法解析、点调用 `dot_build_entries`）、`check/`（检查器本体）、`fails/`（失败集合）、`foreign/`（FFI 检查）、`pattern/`（模式匹配穷尽性）、`provide/`（服务接线）、`service/`（服务与层）、`sig/`（签名摘要）、`stage/`（分阶段检查与封存 `SealPatch`）、`types/`、`vals/` 等。`llvm/AGENTS.md` 也提醒：布局只在 `codegen/layout.blood` 决定一次，ABI 决策在 `codegen/abi.blood` 的 `FnAbi`。
- **`derive/`**（1,813 行）：`@derive` 的名字解析、映射和排序。真正的展开动作交给 `eval/` 的 BIR VM。
- **`eval/`**（34,929 行）：BIR 解释器。50 个生产文件里包括 `vm_fibers/`（VM 纤维——`blood test --engine vm` 和确定性并发用的就是它）、`interp_seq` 等。编译期 `const` 初始化、`@derive` 展开、`@budget` 计数都在这里执行。
- **`comptime/`**（3,815 行）：编译期折叠（`fold/`、`fold_aux/`、`lane_fold`、`nondet`、`seed_roots`）。它和 `eval/` 一起构成「编译期运行时」。

## 所有权、控制流与 BIR

- **`cfg/`**（16,428 行）：构建控制流图、CFG 遍（`cfg_passes`）、BIR 生成与展开。这是从「带类型的 AST」到「控制流显式化」的桥。
- **`own/`**（42,981 行）：所有权检查器。目录名就是它的职责划分：`check/`、`crossing/`（跨 fork/跨线程？）、`flow/`（数据流）、`live/`（活跃性）、`mode/`（借用模式）、`plan/`（借用计划与验证）、`sig/`（函数摘要）、`types/`。文档 `docs/features/ownership-spec.md` 的 16 条规则最终落到这些文件；测试文件名也很有信息量：`flow_origin_cow_tests`、`sig_widen_tests`、`split_at_mut_tests`、`thread_crossing_tests`、`view_paths_tests`……
- **`prove/`**（29,631 行）：边界证明器。最大的一组文件是 `verify_bir_own` / `verify_bir_domain_xfer` / `verify_bir_tests` 等：它证明 BIR 上的边界/所有权事实，结果可以喂给 LLVM 优化器消掉冗余检查（`blood profile --prove` 统计优化前剩余多少检查）。
- **`bir/`**（7,506 行）：BIR 的线格式与验证。`compiler/bir/bir.blood` 里 `WIRE_VERSION = 31`，`MAX_WIRE_BYTES = 536_870_912`（512 MiB）；`.blood` 的注释说明记录成本、帧读取器和边界检查都是手写并与派生解码器对账的。`BirModule` 用统一的 `@derive(bind.Pack)` BIR 线格式，布局在 `codegen/layout.blood` 里一次定好（类型大小、对齐、字段偏移、枚举 niche 编码）。
- **`ir/`**（5,873 行）：BIR 的类型与操作数等中间表示定义、`version.blood`、诊断 ID、`digest.blood` 等。

一个具体的布局细节来自 `codegen/layout.blood`（第（三）篇也提过）：拥有所有权的 `str`/`buf<T>` 容量字在偏移 16，合法容量 `< 1 << 48`，`STR_NICHE_FIRST = 0xC000_0000_0000_0000` 之上的值留给 `Option<str>.None`；`CAP_LIMIT = 281474976710656`。这解释了为什么 `Option<str>` 不需要额外 tag，仍然只有 24 字节。

## 后端：LLVM、原生与链接

### LLVM 主后端

- **`codegen/`**（15,264 行）：共享的 BIR 模块查询、布局（`layout.blood` 106 KB 的规模！）、ABI、导出、帧布局、堆分配、sanitizer、运行时单元。`compiler/README.md` 明确指出：布局是「唯一的字节偏移来源」，所有后端（LLVM、原生、运行时）都读它。
- **`emit/`**（61,825 行）：发射阶段。子目录很多：`cc/`（调用 clang 编译 C 源与探针）、`direct/`（直接降级的分桶/叶子/收据）、`emit_ir/`（`--emit ir` 的暂存与原生标志）、`libllvm/`（进程内 LLVM 库）、`native/`（C 源编译缓存）、`shard/`、`unit/`、`glue/`、`runtime/`、`simd/`、`inline_opt/`、`quick_opt/`、`byte_load_opt/` 等。`compiler/emit/native.blood` 开头说明 C/ObjC 编译按内容寻址成 `c<blake3>.o` 对象，普通热构建**不启动 clang**，只有命中失败才重新探测头文件。
- **`llvm/`**（63,550 行）：**把 BIR 发射成 LLVM IR**。`compiler/llvm/ir.blood` 里是「带类型的 LLVM IR 记录」：`IrLinkage`（`Internal` / `Hidden` / `AvailableExternally`）、`IrAlloca`、`ENTRY_ANCHOR`；每个定义的头信息只渲染一次，函数体以文本流式输出。注释原话：「没有 writer 会读回已发射的 IR 来查符号、链接属性或 cell」。`llvm/AGENTS.md` 还规定 BIR 模块用统一的 `@derive(bind.Pack)` 线格式，`BirRef` 有类型，读一个 def 的角色要走 `EmitMemo.syms` 等查询——**谁也不能从名字字符串里猜角色**。

### 原生直接后端

`compiler/emit/native/dev.blood` 定义了 `DevBackend { Arm64, Llvm, X64 }`：

- `BLOOD_DEV_BACKEND` 可选 `llvm`（默认）、`arm64`、`x64`；拼错会明确报错，不会悄悄回退；
- **macOS arm64 上，K2 选中的测试默认优先用 `dev_arm64` 直接后端**（进程内 `MAP_JIT`，避免 Mach-O 首次加载的 `syspolicyd` 延迟）；Linux/Windows 或没有可用直接后端时默认 LLVM；
- 直接降级由 `compiler/dev_arm64/`、`compiler/dev_x64/`（6,188 + 3,060 行）和 `compiler/asm/`（12,371 行，arm64/x64 降级、ELF64/Mach-O 对象写入）完成。

这解释了一个容易误解的地方：**生产构建的主路径是 LLVM，原生降级主要用于测试/开发路径**，不是「LLVM 是兜底」。

### 链接与目标

- **`link/`**（15,142 行）：模块、BIR 帧、合并环境、链接计划与策略。
- **`dev/`**（3,092 行）：开发/测试 worker 协议、私有目录（`0700`）校验、信号和进程组管理。
- 目标支持（`docs/targets.md`，节选）：

| 短名 | LLVM triple | 产物 | 状态 |
|---|---|---|---|
| `macos-arm64` | `aarch64-apple-darwin` | exe, cdylib, staticlib, dylib, ir | CI 测试，发行二进制；macOS 15.0 下限 |
| `macos-x64` | `x86_64-apple-darwin` | exe, cdylib, dylib, ir | 仅交叉编译，无 CI |
| `linux-x64` | `x86_64-unknown-linux-gnu` | exe, cdylib, staticlib, dylib, ir | CI 测试，发行二进制 |
| `linux-arm64` | `aarch64-unknown-linux-gnu` | exe, cdylib, staticlib, dylib, ir | 发行 CI 交叉构建 + QEMU 冒烟 |
| `windows-x64` | `x86_64-pc-windows-msvc` | exe, cdylib, dylib, ir | 实验性，CI 测试 |
| `wasm32-unknown` | `wasm32-unknown-unknown` | exe, cdylib, ir | CI 测试；需要 `wasm-ld` |
| `wasm32-wasi` | `wasm32-wasip1` | exe, cdylib, ir | 交叉编译，不链接 syscall |
| Apple 应用目标 | iOS / Catalyst / tvOS / visionOS / watchOS | staticlib, ir | 仅 macOS 上交叉编译 |

补充：`x86_64`/`aarch64` 的 musl triple、`android-arm64`（NDK API 28+）也支持；`staticlib` 只支持 arm64 Apple 和 Linux ELF；`dylib` 是热重载镜像，要和同版本 Blood 构建的 `--export-rt` 宿主配对；macOS 上 Apple CLT 不带 `wasm32`，要 `brew install llvm lld` 或设置 `BLOOD_CC` / `BLOOD_WASM_LD`（本机就是因为没装 `wasm-ld`，第（十二）篇的 Wasm 对决只读了门禁和尺寸表，没有复跑）。

## 存储与查询

- **`store_v2/`**（10,425 行）：内容寻址存储。`wal.blood` 定义 `WAL_FORMAT = 0x4b325704`、`BLOCK_WIDTH = 128`、`MAX_OBJECT = 134_217_728`（128 MiB）、`MAX_FRAME = 16_777_216`（16 MiB）、`ENVELOPE_OVERHEAD = 40`；帧 `Frame` 有 `format`、`serial`、`previous`（前驱摘要）、`expected: Option<PublishFence>`、`fence`、`writer`、`issued`、`start`、`end`、`directory`、`added`；`Anchor` 记录 `journal`、`extent`、`checksum`。文件开头注释写得很清楚：**HEAD 是唯一提交点；HEAD 的两个 extent 之外的字节都只是暂存，即使它们凑巧构成一个完整、带校验的事务。**（第（十）篇细讲。）
- **`query/`**（48,742 行）：增量查询引擎。`pkg/core/query.blood` 定义共享类型（`Stage<R>`、`Reads`、`CacheKey`、`Proposal`、`Phase`、`Facet`）；`compiler/query/` 里是 `dag`、`wave`（`wave.blood` 267 KB！）、`recorder`、`intern`、`graph`、`close`、`stage/`、`cache/`、`reach/` 等。`wave.blood` 开头的注释：「生产者只有在它请求的精确输入、参数或提供者被供给后才会重试；第一次之后的每次尝试都会丢弃 recorder 收集的部分读取和输出，所以推理证据不会离开 wave。**gap 是粘性的**：一旦运行的任何部分未封存，之后评估的任何东西都不能声称有受追踪的证据。」
- **`codec/`**（7,145 行）：编译器内部用的二进制编解码。

## 驱动与工具

- **`drive/`**（99,222 行）：所有动词的落地：`cli.blood`、`cli_parse.blood`（138 KB 的 CLI 解析 + `VERB_SPECS`）、`build/`（构建计划、目标、产物）、`test_run/`（测试计划与运行）、`session/`、`read/`、`cache/`、`admit/`、`daemon/`、`lsp/`、`lint/`、`packages/`、`pkg_git/`、`profile/`、`qv2/`（查询 v2 驱动）、`query_v2.blood` 等。`query_v2.blood` 的 `query_v2_validate` 把每个 `Command` 变体逐个列出：哪些走查询 v2（`check`、`load`、`build`、`show`、`map`、`lint`、`bench`、`profile`），哪些另有处理（`test`、`new`、`run`、`pkg`、`guide`、`cache`、`toolchain`、`update`、`daemon`、`lsp`、`rewrite`）——**新动词如果不显式匹配就会保持被拒**，而不是悄悄落到错误路径。
- **`drive_core/`**（36,475 行）：跨子命令共享的核心：路径、宿主与环境（`env_text`/`env_is_one`）、目标、工具链、工作区、链接策略、记账前缀、磁盘与 jobserver、`why_summary` 等。
- **`diag/`**（8,548 行）：诊断定义与错误路由（`error_route.blood`、`diag`、`diag_hint`、`assert_fmt` 等）。第（三）、（四）篇里那些带两个位置和修复建议的诊断，都是在这里格式化出来的。
- **`print/`**（4,065 行）：格式化/打印 Blood 源码。
- **`lint/`**（24,491 行）：健全性、命名、风格、死代码检查（`--fix`、`--dead`），由 `compiler/lint/` 和 `compiler/rewrite/` 统一实现，AGENTS.md 禁止在脚本里重复写规则。
- **`find/`**（8,552 行）：编译器内部用于查找符号、定义和引用的模块。
- **`lsp/`**（3,932 行）：内置语言服务器，`editors/` 里是对应的编辑器集成。
- **`runner/`**（5,408 行）：`blood run` 之类的运行支撑。

## 一次构建的真实产物

在实验室 `hello` 项目上：`blood check` 通过后，用 `--emit ir` 看看中间产物：

```text
$ blood build --emit ir -o /tmp/blood-lab/ir/hello
emit-ir: 32 shards -> /tmp/blood-lab/ir/hello
```

目录里是 32 个 LLVM IR 分片（文件大小是实测输出）：

```text
0000-const_shard_0.ll   12.6K
0001-const_shard_1.ll    9.9K
0002-const_shard_2.ll   10.3K
0003-const_shard_3.ll   14.6K
0004-entry.ll          100.5K
0005-glue_shard_0.ll     1023B
...
0023-shard_std_0.ll
```

`0004-entry.ll` 的开头：

```llvm
source_filename = "blood"
target datalayout = "e-m:o-i64:64-i128:128-n32:64-S128"
target triple = "aarch64-apple-darwin"
@__blood_buf_empty = external hidden global [8 x i8], align 64
%ArenaDropNode = type { ptr, i64, ptr, i64, ptr }
...
attributes #0 = { nounwind "frame-pointer"="non-leaf" ... "target-cpu"="apple-m1" }
```

可以读出的信息：

- 目标 triple 是 `aarch64-apple-darwin`，`target-cpu` 是 `apple-m1`（第（十二）篇会讲 `BLOOD_CPU` 的覆盖规则）；
- IR 按「分片（shard）」组织：`const_shard`、`entry`、`glue_shard`、`shard_std_*` 等；`codegen/module.blood` 里的 `shard_index(sym_name, shard_count)` 用四字节一组的滚动哈希把符号分片，每个分片可以独立发射/缓存；
- 大量运行时声明（`__blood_buf_empty`、`ArenaDropNode`、blame 表符号 `hello:hello.greet#cef8e6114714` 等）和用户代码一起在 entry 分片里——这也是「默认 release 的 hello 二进制只有 132.7 KB」的原因：没有用到的运行时/标准库函数不会全部链接进来。

再看默认 release 构建：

```text
$ blood build -o /tmp/blood-lab/hello-bin
ok: built hello.main -> /tmp/blood-lab/hello-bin
# 132.7 KB
$ /tmp/blood-lab/hello-bin
hello from hello
```

## 规范：单一所有者

这个 68 万行仓库能维持可读性，靠的不只是代码风格，而是 `docs/invariants.md` 和 `AGENTS.md` 里那些**可检查的架构不变量**。几条最关键的：

- **停止，而不是打补丁**：永远不要复制、镜像另一模块的分析/解析器/表/解析器/不变量；修根因，或者停下来报告缺口。
- **扩展所有者，不要在本地镜像**：如果 `compiler/resolve/`、`compiler/check/`、`compiler/own/` 等所有者缺少答案或辅助函数，扩展它或停下——不要留本地副本（哪怕是为了避开缓存或 wire 版本升级）。
- **拒绝表面膨胀**：保持概念分开；不要把 `std` 加宽到放 trivial 的 codec-local `const` 表；不要把 `priv` 类型放宽成 `pub` 给跨文件辅助函数用（优先自由 `priv fn`）。
- **纯的、可追踪的查询**：生产者实现 `Stage<R>`（`R: Reads`），不能有环境文件系统、环境变量或缓存；每次读取（包括「不存在」）进入按规范排序的 `blood_core.CacheKey`。
- **不新增私有缓存/手写键**：编译缓存只能用 `Stage<R>`、`store_v2` 或现有已剪枝缓存；禁止在 digest/store 所有者之外新增持久缓存、sidecar、`*_DOMAIN` 常量或裸 `std.hash.Blake3.derive_key` / 无 key BLAKE3 调用。
- **缓存键健全性**：完整 256 位摘要、长度分帧 + 变体标记、顺序保持（除非证明无关）、排除零摘要哨兵/`stat` 元数据/store 本地序号、新域命名 `blood.*`、输入变化要 bump 版本、持久缓存注册到 `blood cache prune`。
- **无未追踪的旁路开关**：环境变量通过 `compiler/drive_core/host.blood` 读，并登记进 `verdicts.blood`，受 drift 测试守护。
- **Zero `unsafe`**：`.blood` 里没有 `unsafe`；显式 `.clone()` 堆所有者；系统性缺口开 GitHub `pain` issue。
- **Pre-alpha，零向后兼容**（1.0 前移除）：不加 `@deprecated`、兼容层、遗留包装、死枚举；删旧路径、改测试、扫调用方在同一次提交完成；例外必须是外部 OS/协议/RFC/UCD 对齐或真实 seed/cutover 阻塞，并带 `compat: expires: YYYY-MM-DD` + 债务 issue。
- **测量优先**：先用 `blood profile` 采样，在实测热点上才升 `@budget` 检查；不加猜测性启发式。
- **三轮评审止损**：同一个 PR 如果过了第三轮还在长或反复撞同类边界，停下来简化或换方案，别继续打补丁。
- **Eval 门控 DX**：格式化、诊断、语法/DX 的改动要在 agent eval 上测，按「实测摩擦 vs 编译器成本」决定硬拒还是警告归一化。

`AGENTS.md` 还把语言边界写死了：编译器、标准库、包、应用、仓库工具和配置都用 Blood 写；Rust 只允许在 `bench/wasm/rust/`、`bench/1brc/rust_1brc.rs`、`bench/scheduler-eval/rust/`，Go 只在 `bench/scheduler-eval/go/`；**Python 禁止出现在 `tools/kaizen-check --strict` 之外**；不新增 `.sh`、`.ps1`、`.py` 或重型 `.yml`。这就是为什么一个系统语言仓库的 CI 脚本和工具几乎全是 Blood。

规范的所有者表（节选）：语法/解析归 `compiler/syntax/`；resolve/privacy 归 `compiler/resolve/`；类型检查与密封归 `compiler/check/stage.blood`、`seal.blood`；所有权归 `compiler/own/`；布局/ABI 归 `compiler/codegen/`；查询与缓存键归 `pkg/core/query.blood` + `compiler/query/`；摘要、缓存格式归 `pkg/core/identity.blood`、`compiler/ir/hash.blood`、`std/hash.blood`；存储/WAL 归 `compiler/store_v2/`；环境变量读取与 drift 表归 `compiler/drive_core/host.blood`；未受信任键的 map 归 `std/btree/`、`pkg/map/secure.blood`。

## 一张图总结

```mermaid
flowchart TD
    SRC["源码 .blood"] --> SYN["syntax / ingest<br/>解析 AST / 源码单元"]
    SYN --> RES["resolve<br/>名字 隐私"]
    DER["derive + eval + comptime<br/>BIR VM 编译期展开"] --> CHK["check<br/>类型 服务 密封"]
    RES --> CHK
    CHK --> OWN["cfg + own + prove<br/>控制流 所有权 证明"]
    OWN --> BIR["bir + ir<br/>BIR 线格式（WIRE 31）与布局"]
    BIR --> LLVM["llvm + emit<br/>LLVM IR 分片 + glue"]
    BIR --> NAT["asm + dev_x64 / dev_arm64<br/>直接降级（测试路径）"]
    LLVM --> LINK["link<br/>clang / wasm-ld"]
    NAT --> LINK
    LINK --> OUT["可执行文件 / 库 / wasm"]
    STORE["store_v2 + query + codec<br/>内容寻址存储与增量查询"] -.->|"缓存各阶段结果"| CHK
    STORE -.-> OWN
    STORE -.-> LLVM
    DRIVE["drive + drive_core<br/>CLI / 会话 / 构建计划"] --> SRC
    DRIVE --> STORE
    DIAG["diag + print + lint + lsp"] -.-> CHK
    DIAG -.-> OWN
```

读这个仓库的顺序，我建议三条线任选一条：

- **想改语法/诊断**：`syntax/ast.blood` → `compiler/syntax/parse*` → `resolve` → `diag`；测试从 `parse_expr_tests.blood` 和 `editor_drift_tests.blood` 入手；
- **想懂类型/所有权**：`docs/features/ownership-spec.md` → `compiler/own/`（先 `blood map compiler/own --docs`）→ `check/`；
- **想懂后端与缓存**：`compiler/codegen/layout.blood` → `compiler/llvm/ir.blood` → `emit/` → `store_v2/wal.blood` → `pkg/core/query.blood`。

下一篇专门拆第（九）篇里只点了一下的部分：查询与存储——为什么改一行不用重算全库，`CacheKey` 和 `WAL` 是怎么设计的——[（十）增量检查与存储](10-incremental-query-and-store.md)。
