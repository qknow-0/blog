# Blood 系列：一门自举系统语言的语法、编译器与边界

> 基于 anomalyco/blood 仓库快照 f722a84（2026-12-24）与 Blood 0.0.22 官方 macOS arm64 发行包（commit 609f4152）。
> 14 篇：01 认识 Blood，02–04 语言基础，05–08 工具与并发，09–10 编译器与增量存储，11–14 生态、性能、安全与判断；可运行代码均在本机 `blood test` / `blood run` 实跑。

- 适用版本：Blood 0.0.22（pre-alpha）；运行环境 macOS 27.3 / Apple Silicon，Apple clang 21.0.0
- 仓库规模（快照统计）：6,100 个 `.blood` 文件、4,171,935 行；`compiler/` 2,236 个文件、683,732 行生产代码；`std/` 639 个文件；`pkg/` 90 个一级目录；38,571 个 `test` 块
- 许可证：MIT；状态：早期 pre-alpha，1.0 前不保证向后兼容，密码学与 TLS 未审计

## 目录

- [系列说明](#系列说明)
- [系列文章](#系列文章)
- [适合谁](#适合谁)
- [学习路径](#学习路径)
- [运行环境](#运行环境)
- [三个约定](#三个约定)
- [与已有文章的关系](#与已有文章的关系)

## 系列说明

Blood 是 anomalyco 做的一门自举系统编程语言：编译器用 Blood 写，标准库、第一方包和 24 个命令行工具都在同一个仓库里；主打增量检查、可替换服务的测试、无 GC 无生命周期参数的所有权、结构化并发、编译期 `@derive`，以及较小的 WebAssembly 体积。

这个系列不按 README 顺序翻译，也不是语法手册。它想回答四个问题：

1. **它是什么、想解决什么**：为什么又做一门系统语言？「编辑到结论」的增量检查、服务化测试、零引用计数缓冲区分别意味着什么，现在还缺什么；
2. **怎么写、怎么测、怎么并发**：`namespace`、`let`、枚举与模式匹配、无生命周期参数的所有权、`needs`/`fails`/`provide`、`blood test` 的缩小与重放、`scope`/`race`/`with_timeout`、`str`/`Bytes`/`Map`/JSON、`@derive`；
3. **编译器怎么造出来**：68 万行 Blood 写成的自举编译器分哪些阶段，BIR 与 LLVM 后端、原生测试后端怎么配合，内容寻址存储与纯查询缓存怎么让「改一行不用全量重算」；
4. **值不值得用**：90 个包里有什么、能力授权怎么拦包、性能与 Wasm 基准怎么测、哪些组件未审计、和 Rust/Zig/Go 的取舍差异，以及什么时候该看、什么时候别用。

每条结论尽量落到可复现的实验或仓库原文上。**能跑的**（语法、诊断、测试、profile、bench、SQLite/HTTP 派生、包管理）都给出真实输出；**只能读的**（Wasm 尺寸表、UI 示例、目标平台、密码学审计状态）明确标注为读源码/读文档，不假装复现过。

## 系列文章

### 第一部分：语言

- [（一）Blood 是什么：一门自举的系统语言，把「编辑到结论」当卖点](01-what-is-blood.md) — 2026-12-25
  - 七个卖点逐条核对、仓库地图与规模统计、安装与 hello、和其他系统语言的定位、已知边界与文档漂移。
- [（二）基础语法与类型：没有 import、没有 lifetime，先把数据装对盒子](02-basics-syntax-and-types.md) — 2026-12-25
  - `namespace` 与 `@prelude`、`let`、类型清单、结构体默认值与更新语法、枚举构造与穷尽 `match`、循环、函数/方法/泛型、trait、闭包、字符串、可见性；完整示例 4 个测试实跑。
- [（三）所有权与内存：不写 lifetime，让 24 字节把话说清楚](03-ownership-and-memory.md) — 2026-12-25
  - 借用/`mut`/`move`、视图与 origins、16 条规则速览、`size_of` 实测（24 字节的 `str`/`Vec`/`Option<str>`）、线性类型、克隆阶梯、Arena、四条真实拒绝诊断。
- [（四）效果、错误与依赖注入：needs / fails / provide 是一套东西](04-effects-errors-and-services.md) — 2026-12-25
  - `needs`/`fails` 签名、`service`/`layer`/包装层/`provide`、`?`/`??`/`try`/`catch`、两条真实诊断、`defer`/`errdefer`、`MemFs`/`Clock.Fixed` 等测试替身、运行时合同不是证明。

### 第二部分：工具与并发

- [（五）测试与工具链：属性测试会自己把失败缩小](05-testing-and-tooling.md) — 2026-12-25
  - `test` 块与属性、测试选择与 `cached=` 计数、种子与 `Tape` 属性测试、失败缩小（535 → 1）与 `--replay`、`pkg/verify` 模型检查（3 状态 5 边）、`map`/`show`/`lint`/`profile`/`bench`/`guide`。
- [（六）结构化并发：任务有作用域，取消会等人](06-structured-concurrency.md) — 2026-12-25
  - `Tasks` 服务与 `PoolTasks`/`Deterministic`、`scope`/`fork`/线性 `Task`、`all`/`race`/`race_ok`/`with_timeout`、`par_map`、`Mutex`/`Atomic`/`Shared`/`Channel`、取消规则、实跑示例与两条线性检查踩坑。
- [（七）标准库：str 管文本，Bytes 管字节，Map 默认不安全](07-stdlib-data-and-text.md) — 2026-12-25
  - 标准库版图、`str` 的 24 字节与 UTF-8 切片、`[u8]`/`Vec<u8>`/`Bytes`、`Vec` 访问方式、`Map` 的插入顺序与 `remove`/`shift_remove` 差异实测、`SecureMap`、JSON 与 `stdlib_demo` 输出。
- [（八）编译期代码生成：@derive 把 JSON、CLI、HTTP 的样板都写掉](08-compile-time-derives.md) — 2026-12-25
  - 编译期 BIR VM 与 `@budget`、`@derive` 清单、`blood show --expanded`、CLI 派生实跑、JSON/SQL（`sql"..."` 绑定参数）/HTTP（`Users.App`/`Users.Client`）派生、v0.0.22 与 HEAD 的命名漂移、`@overflow(wrap)` 边界。

### 第三部分：编译器内部

- [（九）自举编译器：68 万行 Blood 写成的编译器，从 AST 到 LLVM IR](09-self-hosted-compiler.md) — 2026-12-25
  - 种子编译器与发布流程、六组阶段与 33 个目录行数表、AST 的 tag 顺序约束、BIR 线格式 31、布局与 niche、LLVM 分片与 `--emit ir` 实测、原生测试后端、目标平台、`docs/invariants.md` 的单一所有者规范。
- [（十）增量检查与存储：一次改一行，为什么不用重算全库](10-incremental-query-and-store.md) — 2026-12-25
  - `Phase`/`Facet`/`Product`/`Reads`/`Stage<R>`/`CacheKey`/`Proposal` 查询模型、缓存键健全性规则、`store_v2` 的 WAL 帧与 `HEAD` 提交点、冷/热检查与 `--self-profile` 实测、`--json` 的 `generation`/`rechecked` 计数、`cached=` 测试缓存。

### 第四部分：生态与判断

- [（十一）开箱即用的包生态：90 个包，SQLite、HTTP 和 GPU 窗口都在仓库里](11-batteries-included-packages.md) — 2026-12-25
  - 包/工作区/依赖来源、`caps` 与 `grants` 逐条审批的实测输出、`package.lock` 的 commit + blake3、90 个包与规模、`sql`+`sql.sqlite` 实测、`@derive(http.Api)` 实测、64 行 UI 示例、24 个自研工具、限制。
- [（十二）性能与 WebAssembly：先量再改，六个工作负载的诚实对决](12-performance-and-wasm.md) — 2026-12-25
  - 本机二进制大小（dev 4.7 MB / release 132.7 KB / `--opt z` 99.6 KB）、`blood bench` 与 `blood profile`/`--static` 实测、运行时默认值表、预算/溢出/内联/SIMD、Wasm 六工作负载与 11 道门禁、尺寸表（gzip 小 25%–27%）及其边界、未复现说明。
- [（十三）安全模型与信任边界：ownership 检查器还在早期，密码学未经审计](13-security-and-trust-boundaries.md) — 2026-12-25
  - SECURITY.md 的保护与不保护清单、`caps: []` 实测（`service_wiring` 拦截与「不限调用方传入服务」的细节）、拉取包/FFI 信任边界、`SecureMap` 实测、未审计密码学/TLS 名单与 CI 缺口、合同与模型检查边界、构建缓存与发布流程安全属性。
- [（十四）设计取舍、现状与学习路线：Blood 适合谁，不适合谁](14-design-tradeoffs-and-state.md) — 2026-12-25
  - 12 项语言取舍的得失与证据、仓库工程文化与为编码 Agent 写的文档界面、0.0.22 状态与破坏性变更、和 Rust/Zig/Go 对照、谁该看/谁别用、三条学习路线与最短动手路径、系列回顾与实测/读源码分工。

## 适合谁

- 会 Rust / C++ / Go 之类系统语言，想看看「没有生命周期参数的所有权」「写进签名的效果与依赖」「增量查询编译」实际长什么样；
- 正在评估新语言或写内部工具，想知道 Blood 的包生态、能力授权、测试框架能不能用，以及坑在哪；
- 对编译器架构感兴趣，想读一个 68 万行 Blood 自举编译器的阶段划分与存储设计；
- 做 WebAssembly 体积/性能实验，想参考一个有 11 道门禁的基准方法；
- 关注 AI 编码 Agent 的工作流设计（`SKILL.md`、`blood guide`、`blood map`/`show`）。

不假设读者写过 Blood，但最好会用至少一门系统语言或 Rust 风格的语言（所有权、枚举、trait 的概念在文中有对照）。

## 学习路径

三条路线，按需要选：

| 路线 | 篇目 | 目标 |
|---|---|---|
| 语言线 | 01 → 02 → 03 → 04 → 07 | 会写：语法、所有权、效果系统、标准库 |
| 工具线 | 01 → 05 → 06 → 08 → 11 | 会用：测试、并发、编译期派生、包管理 |
| 编译器线 | 01 → 03 → 04 → 09 → 10 | 看懂：阶段划分、BIR/LLVM、增量查询与存储 |

时间紧的话，最少读 **02、03、04、05、09** 五篇：基础语法、所有权、效果与错误、测试与工具链、自举编译器——覆盖 Blood 最有辨识度的设计。只想快速判断要不要用，读 **01、13、14**。

## 运行环境

本系列基于 **Blood 0.0.22** 官方 `macos-arm64` 发行包（`blood 0.0.22 (#609f4152, store vintage #97d9c993)`），在 macOS 27.3 / Apple Silicon 上运行；C 编译器是 Apple clang 21.0.0。`blood --version` 的输出里带编译器 commit 和 store vintage。

安装（官方归档 + SHA-256 校验）：

```bash
ver=0.0.22
base="https://github.com/anomalyco/blood/releases/download/v$ver"
curl -fsSL "$base/blood-$ver-macos-arm64.tar.gz" -o blood-$ver-macos-arm64.tar.gz
curl -fsSL "$base/SHA256SUMS.txt" -o SHA256SUMS.txt
grep "  blood-$ver-macos-arm64.tar.gz\$" SHA256SUMS.txt > archive.sha256
shasum -a 256 -c archive.sha256
mkdir -p install && tar -xzf blood-$ver-macos-arm64.tar.gz -C install
export PATH="$(pwd)/install:$PATH"
blood --version
```

实验用两个临时项目（不在仓库里）：

- `hello`：验证语法、所有权诊断、效果、测试、并发、标准库、派生、profile/bench、增量检查；
- `pkgdemo`：通过 `blood pkg add` 加了 `bsqlite`、`sql`、`sql.sqlite`、`http`、`verify`，验证 SQL/HTTP 派生、模型检查、能力审批与锁文件。

注意：

- **Wasm 对决未复跑**：本机没有 `wasm-ld`（Apple CLT 不带 `wasm32`），第（十二）篇的尺寸表引用仓库 `bench/wasm/README.md` 的原文数字（Blood 0.0.18、Rust 1.100.1，2026-12-22），并明确说明版本差异。
- **UI 未运行**：`pkg/ui` 需要图形栈，第（十一）篇的 64 行清单示例只核对源码与行数。
- 文档与发行版可能漂移（例如 HTTP 派生名 `Users.App` 与 HEAD 的 `Users.Http.App`），系列内凡涉及代码均以 0.0.22 实测为准，并标注差异。

## 三个约定

- **真实输出**：代码、诊断、测试、`blood profile`/`bench`、`blood check --json` 的输出都来自上面的环境，不手写；长输出截断时注明。
- **版本分层**：可运行代码对 0.0.22 发行包负责；源码与架构分析对快照 `f722a84` 负责；两者不一致时说明。
- **不替它吹**：README 没测的（Wasm 速度）就写未测；我们没跑的（Wasm 对决、UI）就写未复现；pre-alpha、未审计、检查器缺口都照实写。

## 与已有文章的关系

- [Rattle 系列](../rattle/index.md) 是另一门新语言（Rust 形状 + 证明的里子）；两门都自举、都有很强的工程约束，对照读很有意思：Rattle 押注证明与验证，Blood 押注增量、效果与内置库。
- [Rust 系列](../rust/index.md) 的所有权、trait、async/await、生命周期是读 Blood 第（二）、（三）、（六）篇的好背景；注意 Blood 没有生命周期参数、没有 `dyn Trait`、异步不是语言关键字。
- [GraphQL 系列](../graphql/index.md) 第（六）、（七）篇讲的执行与批处理，和 Blood HTTP 派生的 `@derive(http.Api)` 属于不同的抽象层；本系列只写 Blood 的派生与 loopback 测试，不重讲 HTTP 协议。
- [SQL 系列](../sql/index.md) 的索引、事务、参数化在 Blood 的 `sql"..."` 与 `sql.sqlite` 里同样适用；第（八）、（十一）篇只写 Blood 侧的类型与绑定参数，不重讲 SQL 原理。

从第一篇开始：[（一）Blood 是什么：一门自举的系统语言，把「编辑到结论」当卖点](01-what-is-blood.md)。
