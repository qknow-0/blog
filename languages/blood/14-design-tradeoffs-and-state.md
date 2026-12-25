# （十四）设计取舍、现状与学习路线：Blood 适合谁，不适合谁

> 本文基于 anomalyco/blood 仓库快照 f722a84（2026-12-24）与 Blood 0.0.22 官方发行包，以及本系列前 13 篇在 macOS 27.3 / Apple Silicon 上的实测。
> 系列：Blood 系列（14/14）· 收尾与判断。

前面 13 篇拆了语法、所有权、效果系统、测试、并发、标准库、编译期生成、编译器架构、增量存储、包生态、性能和安全。最后一篇换个视角：**不按功能目录，而按「如果我是语言设计者，为什么会这样取舍」来收拢**——每个选择得到了什么、付出了什么、我们在实验里看到了什么证据。然后谈仓库的工程文化、版本现状，以及最实际的问题：谁该看、谁该用、谁该再等等。

## 目录

- [语言设计的取舍清单](#语言设计的取舍清单)
- [仓库的工程文化](#仓库的工程文化)
- [现在是什么状态](#现在是什么状态)
- [和 Rust、Zig、Go 的对照](#和-rustziggo-的对照)
- [什么时候值得看，什么时候别用](#什么时候值得看什么时候别用)
- [上手路线](#上手路线)
- [系列回顾](#系列回顾)
- [一张图总结](#一张图总结)

## 语言设计的取舍清单

| 设计选择 | 得到什么 | 付出什么 | 本系列看到的证据 |
|---|---|---|---|
| **不写生命周期参数**，检查器推断视图来源 | 签名干净；上下文敏感的借用（只锁被借的字段；只改 `g.score` 的函数不冲突 `g.name` 的视图） | 改函数体可能让调用方失败（同一次运行里会重查调用方）；错误消息需要解释「来源」 | `live_view`、`view_escapes` 等诊断：第（三）篇；`ownership-spec.md` 16 条规则 |
| **零引用计数缓冲区**（24 字节 `str`/`Vec`，≤23 字节内联；无 GC） | 内存布局可预测；`str`、`Vec`、`Option<str>` 都是 24 字节；没有隐藏的 copy-on-write | 需要自律地用 `clone` / `to_owned` / `move`；克隆错误会变成真实拷贝（`profile` 的 `buf-copies` 能看见） | `size_of` 实测：第（三）篇；克隆阶梯：`blood guide ownership` |
| **服务 + 层 + `needs`/`fails`** 写在签名里 | 依赖注入、错误处理、测试替身是同一套语法；纯函数在签名上可见；测试不需要 mock 框架 | 签名更长；层和 `caps`/`grants` 有学习曲线；trait impl 上不能偷偷加 `needs` | `GreeterLive`/`GreeterShout`、`MemFs`、`unhandled_failure` / `service_wiring`：第（四）篇 |
| **`@derive` 编译期展开**，无运行时反射 | JSON、CLI、SQL、HTTP 样板无需手写；生成的代码可读、可检查；展开受预算限制 | 派生 API 随版本改名（0.0.22 的 `App` → HEAD 的 `Http.App`）；复杂派生是几百行展开代码 | `Point` 展开、CLI `--help`、HTTP loopback：第（八）篇 |
| **没有 import**：完整路径 + `@prelude` | 文件语义极简单；没有循环 import 语法；`blood map`/`show` 直接按名字查 | 名字更长；不能本地起别名；跨包公开名字必须唯一 | 第（二）篇；`duplicate_definition` |
| **闭包是二等的**：捕获变量的闭包必须直接传给调用 | 闭包不产生隐藏的存储/生命周期问题；调用点就是闭包生命周期的边界 | 不能把带捕获的回调存进 `Vec`/字段做事件系统；要用 `enum`、服务或 `fn` 指针改造 | 第（二）篇、规则 15 |
| **没有 `dyn Trait` / 关联类型 / 泛型 trait 方法** | 编译器与类型系统先做扎实；多态用 `enum`、泛型约束、服务层 | 异构集合、插件式扩展要绕；文档明确 `dyn` 解析出来但 `unsupported_type` | 语言参考 362–396 行；`ast.blood` 里的 `Any` 类型注释 |
| **没有 `as`、算术不可重载、只有 `Eq`/`Ord` 可重载** | 转换显式；运算符语义固定，读代码不被重载迷惑 | 数值类型转换啰嗦（`.to_u64()` 等）；自定义数值类型不能写 `+` | 第（二）、（三）篇 |
| **整数溢出默认 trap**，`@overflow(wrap)` 逐函数放开 | 默认安全；Wasm 基准里显式标注了哪些 helper 用 wrap | 算法需要自己标 wrap；和 Rust 对手比较时要确认两边都开 overflow checks | 第（十二）篇 |
| **Map/Set 默认不随机化哈希** | 快、顺序可复现、编译期可用 | 不可信键会 HashDoS，必须换 `SecureMap` 或 `BTreeMap`；`pkg/http` 干脆不把请求头放 map | 第（七）、（十三）篇 |
| **pre-alpha 零向后兼容** | 可以删旧路径、不背兼容层（`AGENTS.md` 强制同一提交扫完调用方） | 每个版本都可能破坏 API；文档和发行包会漂移；不能上生产 | 0.0.22 发布说明一长串 breaking changes：第（一）、（八）篇 |
| **自举编译器 + 同语言的 std/pkg/apps** | 语言好不好用由作者自己每天吃狗粮；工具、库、编译器共享同一种风格 | 初始需要种子编译器；仓库非常大（410 万行 `.blood`）；后端仍依赖 LLVM/Clang；宿主绑定仍需原生代码 | 第（九）篇；24 个 `apps/` 工具 |

一句话概括：**Blood 愿意在「局部写起来啰嗦一点」上妥协，换「全局语义简单、可检查、可增量」。** 没有生命周期、没有 import、没有隐式转换、没有隐藏引用计数、没有运行时反射——这些「没有」都在减少系统里的隐式魔法。

## 仓库的工程文化

这个仓库最值得学的可能不是语法，而是它把「大型自举项目的工程约束」写成了可以检查的规则：

### 数字

- 仓库 6,100 个 `.blood` 文件、4,171,935 行；`compiler/` + `std/` + `pkg/` + `apps/` + `examples/` 5,817 个文件、4,097,256 行，其中生产代码 1,988,555 行、测试文件 2,108,446 行（其余 255 行在 `*_spec.blood`）。
- `compiler/` 2,236 个文件、1,628,976 行（生产 683,732 行，测试 944,989 行）。
- 38,571 个 `test` 块；13,761 处 `@derive(...)`。
- `pkg/` 90 个一级目录；`apps/` 24 个自研工具目录。

### 可检查的规范

`docs/invariants.md` + `AGENTS.md` 的组合前面几篇反复出现，这里汇总几条最值得借鉴的：

- **单一所有者**：每个概念只有一个实现位置（语法、resolve、check、own、布局、查询、摘要、存储、路径、errno、链接策略……表格列在 `docs/invariants.md`）；缺功能就扩展所有者或停下报告，**不要复制一份到本地**——哪怕是为了绕过缓存版本升级。
- **纯查询 + 内容寻址缓存**：`Stage<R>` 只能通过 `Reads` 观察；缓存键完整 256 位、长度分帧、带变体 tag、保留顺序、排除 `stat`/本地序号；新域命名 `blood.*` 并注册到 `blood cache prune`；禁止在所有者之外新增缓存或裸 BLAKE3 调用。
- **Zero `unsafe`**：`.blood` 里没有 `unsafe`；`std.Unsafe` 的边界是显式的。
- **测量优先**：`blood profile` 先量，只在实际热点升 `@budget` 检查，不加猜测性启发式。
- **三轮评审止损**：同一个 PR 如果过三轮还在长或反复撞同类边界，停下来简化或换方案，而不是继续贴补丁。
- **Eval 门控 DX**：诊断、格式化、语法/开发体验改动要在 agent eval 上测，按「实测摩擦 vs 编译器成本」决定硬拒还是警告归一化。
- **零向后兼容的纪律**：不加 `@deprecated`、兼容层、旧包装；删旧路径和扫调用方在同一次提交完成；例外必须写清理截止日期（`compat: expires: YYYY-MM-DD (#N)`）和债务 issue。
- **记录摩擦**：遇到 Blood 本身的摩擦或重复，先开带 `pain` 标签的 GitHub issue，再考虑绕过；系统性缺口不能靠局部补丁掩盖。

### 为编码 Agent 写的工程界面

这是 2026 年的仓库里越来越常见、但 Blood 做得相当系统的一块：

- `skills/blood/SKILL.md` 是一份给编码 Agent 的「怎么写 Blood」说明：`Write this | Not` 对照表、`Everyday std signatures` 生成块、`Already Exists` 包列表、`CLI` 对照表、`Pitfalls`；头部写明匹配的版本快照。
- `blood guide` 把 15 项指南内置进二进制，离线可用：`overview`、`std`、`language`、`ownership`、`effects`、`bytes`、`packages`、`concurrency`、`testing`、`ui`、`perf`、`ffi`、`style`、`naming`、`traps`。
- `blood map` / `blood show` / `blood guide std` 让 Agent 不必猜签名；`AGENTS.md` 明确要求「通过 `blood map` / `blood show` 查实时符号和文档，不要把清单抄进 markdown」。
- `SKILL.md` 里那份巨大的 `std` 签名块是生成的（`blood.drive.sync_skill_std_doc_main`），并有 `compiler/drive/skill_drift_tests.blood` 防漂移——文档和代码的同步被当成测试来管。
- README 给非程序员用户的快速开始是一段提示词：`Set up Blood from https://github.com/anomalyco/blood and read its skill.`

好处很直接：我们写这个系列时，几乎所有代码片段都先查 `blood show --sig` 和 `blood guide`，少走了很多「以为 Rust 能这么写」的弯路（比如 `Result` 不支持 `??`、`assert 1 + 1` 需要类型、HTTP 客户端不能直接链式调用结构体字面量）。

## 现在是什么状态

截至本文使用的快照与发行版：

- **发行版**：`v0.0.22`（归档由 `0d07ddcf89721ce27cff19f8a346029fc0f28937` 构建；`seed.json` 固定 v0.0.22 的三平台 SHA-256）。
- **0.0.22 带来的变化**（`releases/v0.0.22.md` 摘要）：
  - 跨用户包的 `priv` 字段读取现在会被拒（`sealed_field_read`），`std`/编译器桥保留；
  - `std.sys.Stat` 增加 `nlink`；`pkg/bsqlite` 拒绝硬链接的可变 sidecar（`-shm`，以及写入者的 `-wal`/`-journal`）；`pkg/kv` 校验可写文件身份；`pkg/git` 按文件身份去重 pack 索引；
  - `pkg/tls`、`quic`、`pg`、`redis`、`http` 拒绝歧义的数字 IPv4 拼写；HTTP/2 限制入站 HPACK 动态名工作；
  - `pkg/arrow` 强制记录级物化与元数据预算并拒绝重叠缓冲；`pkg/vt` 限制 Kitty 图像回收；POSIX/Windows 安装器从同一个快照校验并解压；
  - 破坏性变更清单包括：`PatternInfo` 增加必填字段、`dbg_site`/`expect_at` 收紧、`pkg/quic` 增加 `.Fs` 能力、`Stat.nlink`、`HpackError.WorkLimit`、缓存格式 `CACHE_FORMAT` 33 → 34、`SIG_HASH_DOMAIN` v15 → v16。
- **文档漂移是常态**：0.0.22 的 `pkg/http` 用 `Notes.App`/`Notes.Client`，仓库 HEAD 的 README 已改成 `Notes.Http.App`/`Notes.Http.Client`；`blood show` 的 `dyn` 类型解析出来了但报 `unsupported_type`。好消息是 `SKILL.md` 写了匹配快照、`blood guide` 内置于二进制、仓库有 `skill_drift_tests.blood` 和 `editor_drift_tests.blood` 之类的漂移测试——**用发行包时以发行包为准，读 HEAD 时以 HEAD 为准**。
- **平台**：macOS arm64、Linux x86-64/arm64 有发行包；Windows x86-64 实验性（CI 冷启动自举验证）；Wasm 需要 `wasm-ld`；Apple 的 iOS/Catalyst/tvOS/visionOS/watchOS 目标支持 `staticlib`/`ir`，Android arm64 支持交叉编译。macOS 最低 15.0（默认），x86-64 默认要 AVX2（`x86-64-v3`）。
- **可用性边界**：pre-alpha、不收外部 PR、无中心包仓库、密码学与 TLS 未审计、所有权检查器有已知缺口、Windows 实验性。

## 和 Rust、Zig、Go 的对照

| 维度 | Blood | Rust | Zig | Go |
|---|---|---|---|---|
| 内存 | 编译期所有权，无 GC、无生命周期参数；24B 缓冲区；线性类型 | 所有权 + 生命周期参数 + `unsafe` | 手动分配器；无隐藏分配；comptime | 垃圾回收；goroutine 栈动态增长 |
| 错误处理 | `fails { E }` 在签名；`?`/`??`/`try`/`catch`；错误类型须 `Discard` | `Result<T, E>` + `?` | 错误值显式返回，无 `?` 语法糖 | `error` 返回值 + `errors.Is`/`errors.As` |
| 依赖/效果 | `needs { 服务 }` + `service`/`layer`/`provide`，测试替身内建 | 无语言级效果；靠 trait/依赖注入 crate | 参数传递；由标准库与调用方组合 | 接口；手动传依赖 |
| 编译期 | `@derive` 建在 BIR VM 上，`const` 同一 VM，`@budget` 限额 | 声明宏 + 过程宏（任意 Rust 代码） | comptime 运行任意 Zig | 基本没有（`go generate` 属于外部工具） |
| 编译/增量 | 内容寻址 store + 纯查询；本机小项目冷 0.45s / 热 0.01s | `rustc` 单 crate 编译；增量靠 `rustc`/`salsa` 生态 | 缓存与增量构建（较新） | 极快编译；缓存按包 |
| 并发 | 结构化：`scope`/`race`/`all`/`with_timeout`，任务线性，取消会 join | 线程、async、rayon 等由生态提供 | 线程 + 较新的标准库并发设施 | goroutine + channel，取消靠 `context` |
| 标准库/生态 | 很宽（SQLite/HTTP/UI/压缩/正则都在仓库）；无中心仓库，早期 | 标准库小；crates.io 成熟 | 标准库小；包管理在成长 | 标准库中等；模块代理成熟 |
| 成熟度 | 0.0.22 pre-alpha，无向后兼容承诺 | 工业级 | 成长中 | 工业级 |

**什么时候会选 Blood 而不是另外三门？** 如果你想要的是一套**把「可测试性、显式效果、增量编译、内置丰富库」放在首位的实验性系统语言**，Blood 提供了一个很不寻常的组合。如果你要的是「稳定、生态、招人容易」，它现在不是候选。

## 什么时候值得看，什么时候别用

### 值得看、值得试的人

- **学语言/编译器设计**：所有权无生命周期参数是什么体验、效果系统怎么写进签名、纯查询缓存和内容寻址存储怎么让编译器增量——这三点在别的生产语言里很难同时看到这么完整的实现。
- **想写内部小工具、实验、教学项目**：单二进制、零依赖、自带 CLI/JSON/SQLite/HTTP 派生，原型速度很快；用 0.0.22 发行包并固定版本。
- **关注 AI 编码 Agent 工作流**：`SKILL.md` + `blood guide` + `blood map/show` 的「给 Agent 的文档即工具」设计，值得借鉴。
- **Wasm 体积敏感的项目做调研**：六个真实工作负载、11 道门禁的基准是很好的方法样板（数据要自己按机器复测）。
- **做供应链受限的内部环境**：没有中心仓库、锁文件固定 commit + blake3、能力默认拒绝——比 npm 式生态更可控（但别忘了原生代码全权运行的风险）。

### 现在别用的人

- **要上生产**：README、SKILL、SECURITY 三处都写禁止；没有向后兼容承诺，0.0.22 还有一长串破坏性变更。
- **需要密码学或 TLS**：未审计清单覆盖了 `std.crypto`、BLAKE3、`tls`、`jwt`、`bls`、`kzg`、`merkle`、`secp256k1`、`http/tls`；生产要用就在前面放审计过的反向代理或原生库。
- **需要成熟的第三方生态**：90 个第一方包覆盖不少，但没有中心仓库、第三方包生态还很早期；需要大量现成 crate 的项目会难受。
- **需要长期 API 稳定性的团队**：pre-alpha 的零兼容策略意味着每次升级都可能要改代码（而且文档和发行包可能不一致）。
- **Windows 生产环境**：实验性支持。
- **依赖 `dyn Trait`、存储闭包、关联类型、泛型 trait 方法**：这些目前没有或不完整。

## 上手路线

### 三条阅读路线

1. **语言线（想写代码）**：01 → 02 → 03 → 04 → 07；
2. **工具线（想建项目）**：01 → 05 → 06 → 08 → 11；
3. **编译器线（想读源码）**：01 → 03 → 04 → 09 → 10。

### 最短的动手路径

```sh
# 1. 安装 0.0.22 发行包（校验 SHA-256），确认版本
blood --version        # blood 0.0.22 (#609f4152, store vintage #97d9c993)

# 2. 新建并跑通 hello
blood new hello && cd hello
blood test            # ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
blood run             # hello from hello

# 3. 查内置指南和符号，而不是上网搜
blood guide
blood guide language
blood guide ownership
blood guide std
blood show --sig std.sys.Fs.read_text

# 4. 体验测试缩小
#    把第（五）篇的 page_count 例子放进 *_tests.blood，跑：
blood test --show-output

# 5. 加一个包，感受能力审批
blood pkg add csv
blood pkg add sql
blood pkg add sql.sqlite --caps Clock,Fs,Stdio
blood test

# 6. 看 profile 和 bench
blood profile hello.main --static
blood bench -k sum
```

### 仓库里值得先读的文件

| 文件 | 为什么读 |
|---|---|
| `README.zh.md` / `README.md` | 七个卖点、仓库结构、快速开始 |
| `skills/blood/SKILL.md` | 语法与惯用法对照表、std 签名、陷阱，匹配 v0.0.22 |
| `docs/guide/*.md` | 13 份专题短指南（加 `overview` 与 `std` 就是 `blood guide` 的 15 项） |
| `docs/features/ownership-spec.md` | 16 条所有权规则与正反例 |
| `docs/invariants.md` + `docs/style.md` + `docs/blood-defaults.md` | 架构不变量、命名、默认值 |
| `compiler/README.md` | 编译阶段地图 |
| `.github/SECURITY.md` | 信任边界与未审计清单 |
| `releases/v0.0.22.md` | 最新变更与破坏性变更 |
| `pkg/README.md` | 90 个包的索引 |

### 遇到问题时

- 不知道某个 API 签名：`blood show --sig 名字` 或 `blood guide std`；
- 诊断看不懂：`blood guide traps`；`--all-errors` 一次看全；
- 行为不对劲：`blood test --trace 测试名`（VM 用例）或 `--seed`；
- 编译器/标准库本身的坑：仓库要求先开带 `pain` 标签的 issue，再考虑绕过（你只是使用者的话，直接记在自己的笔记里也行）；
- 想跟进变更：`releases/` 目录、`blood update --check`。

## 系列回顾

| # | 篇目 | 一句话带走 |
|---|---|---|
| 1 | [Blood 是什么](01-what-is-blood.md) | pre-alpha 自举系统语言；测试与生产代码几乎 1:1；卖点都要带限定词读 |
| 2 | [基础语法与类型](02-basics-syntax-and-types.md) | 无 import；`let` 默认可变；`pub`/`priv`；match 穷尽；方法 `T.f` |
| 3 | [所有权与内存](03-ownership-and-memory.md) | 借/改/搬写在调用点；视图止于最后使用；24 字节缓冲区；线性类型必须消费 |
| 4 | [效果、错误与依赖注入](04-effects-errors-and-services.md) | `needs`/`fails`/`provide` 是一套东西；测试替身免费；合同不是证明 |
| 5 | [测试与工具链](05-testing-and-tooling.md) | `test "..."` 是语法；属性测试自动缩小并给 `--replay`；模型检查有 `Bounded`/`Sampled` 边界 |
| 6 | [结构化并发](06-structured-concurrency.md) | 任务属于作用域；`Task` 线性；取消会 join；`?` 不能离开并发分支 |
| 7 | [标准库](07-stdlib-data-and-text.md) | `str` 管文本、`Bytes` 管字节；`Map.remove` 换序、`shift_remove` 保序；不可信键用 `SecureMap` |
| 8 | [编译期代码生成](08-compile-time-derives.md) | `@derive` 在 BIR VM 展开成普通 Blood；用 `blood show --expanded` 检查 |
| 9 | [自举编译器](09-self-hosted-compiler.md) | 68 万行生产代码、六组阶段、BIR 线格式 31、LLVM 主后端 + 原生测试后端、单一所有者规范 |
| 10 | [增量检查与存储](10-incremental-query-and-store.md) | 纯查询 + 排序后的 cache key；`Evidence` 只是数据；WAL 只认 `HEAD`；冷 0.45s / 热 0.01s（小项目） |
| 11 | [包生态](11-batteries-included-packages.md) | 90 个第一方包；能力默认拒绝、`grants` 逐条授权；`sql` 接口与 `sql.sqlite` 适配器分开 |
| 12 | [性能与 WebAssembly](12-performance-and-wasm.md) | 先量再改；默认值都有代价表；Wasm 尺寸表有严格限定词，速度数字仓库自己没放 |
| 13 | [安全与信任边界](13-security-and-trust-boundaries.md) | ownership 检查器还在早期；密码学/TLS 未审计；`caps` 不限制调用方传入的服务 |
| 14 | [设计取舍与学习路线](14-design-tradeoffs-and-state.md) | 用局部啰嗦换全局简单；先当学习对象和内部工具，别上生产 |

### 哪些是实测，哪些是读源码

为了不把「读到的」和「跑过的」混在一起，这里列出本系列的分工：

- **本机实跑（Blood 0.0.22 / macOS arm64）**：`hello` 的 check/test/run/build 与体积、`size_of` 实测、四条所有权诊断、两条效果诊断、服务/层与测试替身测试、属性测试缩小与重放、模型检查 `CounterModel`、并发四个示例与两条线性/`?` 拒绝、`stdlib_demo` 输出、`SecureMap`、CLI 派生、JSON/SQL/`sql"..."`/HTTP 派生、`@derive` 展开、`blood bench` 0.27 ns、`blood profile` 与 `--static`、`blood check` 冷/热与 `--self-profile`、`--json` 增量计数、测试缓存 `cached=`、`caps: []` 的 `service_wiring` 拒绝、包管理等。
- **仓库文字与源码阅读（未在本机执行）**：编译器各阶段行数、Wasm 对决的门禁与尺寸表、UI 检查清单应用（64 行，需要图形栈未跑）、`bench/everyday` 三个应用、`examples/easyracer` 与 `llm-gateway`、Apple/Android/Windows 目标、TLS 与密码学细节、发布流程。
- **明确未复现**：Wasm 构建与对决（本机无 `wasm-ld`）、UI 窗口、任何“生产级”性能或稳定性结论。

## 一张图总结

```mermaid
flowchart TD
    A["我在考虑 Blood"] --> B{"要上生产吗"}
    B -->|"是"| X["先别用：pre-alpha、无兼容承诺、密码学/TLS 未审计"]
    B -->|"否"| C{"需要成熟生态或长期 API 稳定吗"}
    C -->|"是"| Y["选 Rust / Go 等；Blood 当作设计参考"]
    C -->|"否"| D{"我想做什么"}
    D -->|"学语言/编译器设计"| E["值得读：无生命周期所有权、效果系统、增量查询与存储"]
    D -->|"写内部工具或实验"| F["可以试：固定 0.0.22 发行包，避开 TLS 与敏感密钥"]
    D -->|"Wasm 体积实验"| G["装 wasm-ld，按 bench/wasm 步骤复跑六工作负载"]
    E --> H["从 01 开始读，动手跑 hello 与 page_count 缩小"]
    F --> H
    G --> H
```

Blood 给人的整体印象，用一句话收尾：**它像一间把「编译器本身」当成头号产品的实验室**——所有设计（服务、预算、查询、存储、文档）都围着「从编辑到可信结论」这件事转，也因此特别诚实：哪里还没做好、哪里未审计、哪里只是运行时检查，都写在仓库最显眼的地方。

这个系列到这里结束。回到目录页可以按学习路径重读：[Blood 系列目录](index.md)。
