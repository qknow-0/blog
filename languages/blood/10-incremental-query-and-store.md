# （十）增量检查与存储：一次改一行，为什么不用重算全库

> 本文基于 anomalyco/blood 仓库快照 f722a84（2026-12-24）的 `pkg/core/query.blood`、`compiler/store_v2/wal.blood`、`compiler/query/wave.blood`、`docs/invariants.md` 等源码与文档，以及 Blood 0.0.22 官方发行包在本机的实测（macOS 27.3 / Apple Silicon，实验室项目 `hello`）。
> 系列：Blood 系列（10/14）· 增量查询与存储。

改一页稿子，印刷厂不会重新排整本书——只重排改动页，以及目录里引用它的那几行。编译器也一样：改一个函数体，理想情况是只重算这个函数相关的类型检查、测试和代码生成，其余复用上一次的结果。

难点在于**怎么知道“其余不受影响”**：输入变了没有？「不存在」算不算一种输入？上次的缓存结论能不能信？Blood 的答案是一套比较完整的纯函数查询模型 + 一个内容寻址的追加日志存储。这一篇对照源码讲它怎么设计，再用真实的检查输出看它跑起来是什么样。

## 目录

- [为什么要增量](#为什么要增量)
- [查询模型](#查询模型)
- [缓存键的健全性规则](#缓存键的健全性规则)
- [存储与提交点](#存储与提交点)
- [实测冷与热](#实测冷与热)
- [测试缓存](#测试缓存)
- [查询驱动的动词](#查询驱动的动词)
- [一张图总结](#一张图总结)

## 为什么要增量

README 把「增量检查」列为第一条卖点：

- `blood check` 会复用之前的结果；
- `blood test` 会跳过结果不可能发生变化的测试；
- 在 Blood 自身 360 万行代码里，检查一处编译器函数的单行改动约 **0.2 秒**。

这不是靠「文件时间戳没变就跳过」的粗粒度判断——那样改一个头文件就全量重算了。它把编译过程切成很多小查询，每个查询的键是**它实际读过的所有输入**。这需要编译器代码按纯函数组织的纪律：

- `docs/invariants.md` 规定：「生产者实现 `Stage<R>`（`R: Reads`），不能有环境文件系统、环境变量或缓存。每次读取（包括**不存在**）都进入按规范排序的 `blood_core.CacheKey`。」
- 查询/存储相关目录在编译器生产代码里占了很大比例：`query/` 48,742 行、`drive/` 99,222 行、`drive_core/` 36,475 行、`store_v2/` 10,425 行、`codec/` 7,145 行。

## 查询模型

核心类型都在 `pkg/core/query.blood`（`namespace blood_core`）里。它不是某个特定阶段专用的，而是**编译器所有可缓存阶段的通用协议**。

### 阶段与切面

```blood
/// Wire tags, not a scheduling order.
@derive(Eq, Ord, Hash, bind.Pack, Copy)
pub enum Phase { Expand, Members, Contract, Access, Check, Emit, Behavior, Link, Test, Bake, Instance, Verify, Unit, CountedUnit }

@derive(Eq, Hash, bind.Pack, Copy)
pub struct Product { pub subject: Subject, pub phase: Phase, pub specialization: Option<ContentDigest> = .None }

@derive(Eq, Ord, Hash, bind.Pack, Copy)
pub enum Facet {
    Generated, Members, Signature, Effects, Abi, TypedCore, ControlFlowLoan, CheckedUnit,
    EmbeddedBody, BakedValue, Behavior, Object, LinkInputs, Executable, Verdict, Diagnostics,
    Calls, Parameters, Failure, StepEdges, Body, DevRow, DevInput, TestCones, Fields, TestManifest
}
```

- **`Product`** 是「对某个主体（`subject`）在某个阶段（`phase`）的一个专业化（`specialization`，比如泛型实例化摘要）」——查询的基本单位。`Phase` 的注释特意提醒：它是**线格式的 tag，不是调度顺序**，所以变体顺序不能随手重排。
- **`Facet`** 是这个产品的一个切面：生成代码、成员、签名、效果、ABI、类型核心、检查过的单元、对象、链接输入、可执行文件、裁决、诊断、调用、参数、失败、测试锥、字段、测试清单等。同一主体同一阶段可以有多个 facet 输出。
- **`OutputKey { provider: Product, facet: Facet }`** 标识一个输出；**`Selector`** 要么选外部输入（`Input(InputKey)`），要么选某个上游输出（`Output(OutputKey)`）。
- **`Presence { Absent, Present(ContentDigest) }`**：读取「不存在」和读取「存在且内容摘要为 X」是两种可区分的观察——这是增量正确性的关键：如果一个文件/定义消失，依赖它的查询会看到 `Absent`，而不是误以为没变化。
- **`Read { selector, seen: Presence }`**：一次读取的完整记录。
- **`Answer { Ready(Vec<u8>), Rejected(Vec<u8>), Passed(Vec<u8>), Failed(Vec<u8>), Blocked(Vec<u8>) }`**：一个输出的五种答案——就绪、拒绝（如检查报错）、通过、失败、被阻塞。
- **`Output { facet, answer }`**、**`Gap { Unsealed, UnknownReach }`**、**`ReadFault { Need(Product), Unavailable, Inconsistent }`**。

### 生产者只能看见 `Reads`

```blood
/// The producer sees this capability alone. A peer records an ordered call site,
/// not an observation of a prior peer value. Gaps are sticky across the wave.
pub trait Reads {
    fn observe(mut ctx: Self, selector: Selector) -> Option<Answer> from {} fails { ReadFault }
    fn peer(mut ctx: Self, target: OutputKey)
    fn untracked(mut ctx: Self, reason: Gap)
}

/// Implement generically for R: Reads. No source, cache or filesystem in scope.
pub trait Stage<R> {
    fn produce(stage: Self, mut ctx: R, product: Product) -> Vec<Output> from {} fails { ReadFault }
}
```

这两句注释很值钱：

1. **生产者只拿到 `Reads`**——没有源码、没有缓存、没有文件系统。想要数据，只能 `observe(selector)`；`observe` 会自动把它读到的 `Selector` + `Presence` 记进当前查询的读取列表。它想引用另一个「peer」的产物，只能记「按顺序的调用位置」（`peer`），不能直接读取对方的「先前值」（避免绕过依赖）。
2. **Gap 是粘性的**：只要这次运行的任何部分没有封存（unsealed），之后评估的任何东西都不能声称拥有受追踪的证据（`untracked`）。

`wave.blood` 的开头把调度策略也写清楚了：

> 需求驱动的 worklist。生产者只有在它请求的精确输入、参数或提供者被供给之后才会重试；第一次之后的每次尝试都会丢弃 recorder 收集的部分读取和输出，所以没有推测性证据能离开这个 wave。

也就是说：

- 一个 `Stage` 可以被重试；
- 每次重试会丢掉之前收集的读取/输出；
- 只有所有读取都「已供给」（来自已发布状态或同 wave 中已结算的结果）之后，这次生成的 `CacheKey` 和输出才算数。

### CacheKey、Proposal 与发布

```blood
@derive(Eq, Copy)
pub struct Probe { pub domain: DomainDigest, pub product: Product }

@derive(Eq, bind.Pack)
pub struct CacheKey { pub probe: Probe, pub reads: Vec<Read> }

@derive(Eq, bind.Pack, Copy)
pub struct Projection { pub facet: Facet, pub digest: ContentDigest }

@derive(Eq, bind.Pack)
pub struct CacheEntry { pub key: CacheKey, pub outputs: Vec<Projection>, pub peers: Vec<OutputKey> }

pub enum Evidence { Tracked(CacheEntry), RunOnly(Gap) }

pub struct Proposal { pub fence: PublishFence, pub outputs: Vec<Output>, pub evidence: Evidence }

pub trait Query<S, T> {
    fn evaluate(mut engine: Self, source: S, stage: T, probe: Probe) -> Proposal from {} fails { SourceFault, ReadFault }
}
```

- **`CacheKey`** = `Probe`（域摘要 + 产品）+ **它实际读过的所有 `Read`**。`CacheKey` 的 `bind.Pack` 实现还带一个规范形式检查：

  ```blood
  let reads: Vec<Read> = bind.Pack.unpack(bytes, mut r)?
  if !reads_canonical(reads.view_of()) { fail Malformed { at: start } }
  ```

  注释说明：读取列表必须非空、按打包后的 selector **严格升序**——因此空、未排序、重复或互相矛盾的键都无法解码。这就是「按规范排序」在类型和编解码层级的落地。
- **`CacheEntry`** 把 `CacheKey` 映射到 `outputs`（每个 facet 的摘要）和 `peers`（peer 调用点）。
- **`Evidence`**：`Tracked(CacheEntry)` 表示这次运行有完整的读取证据；`RunOnly(Gap)` 表示只在本次运行有效、不能用来服务未来的命中。注释有一句非常关键的话：

  > **Evidence is data, never a permission to serve a hit.**

  证据是数据，不是「可以拿缓存命中来糊弄」的许可证。引擎还要用 `Probe` 再验证证据适用。
- **`Proposal`** 带着 `PublishFence`（发布栅栏）。注释：**通过 `S` 在引擎内部固定；调用方不能替换自己的变更列表。只有同时持有两个栅栏的宿主才能发布根的 proposal。**
- **`Query<S, T>`** 的 `evaluate(source, stage, probe) -> Proposal` 是整个执行入口；失败分 `SourceFault` 和 `ReadFault`。

## 缓存键的健全性规则

上面这些类型保证了「键里有什么」；`docs/invariants.md` 还规定「键怎么造」：

- **不新增私有缓存或手写键**：除了 digest 和 store 所有者之外，不能新增持久缓存、sidecar、`*_DOMAIN` 常量、裸 `std.hash.Blake3.derive_key` / `blake3_derive_key` / 无 key BLAKE3 调用，也不能用自定义的 key 分帧辅助函数。统一走已关闭的 domain 注册表、派生的 key 编码器和单一路径的查询后缓存。
- **缓存键健全性**：
  - 用完整 **256 位摘要**，**绝不截断**；
  - 字段要**长度分帧、带变体标记**（不能裸拼接；不能 `if x is .Some { pack }` 而没有 `else` tag）；
  - 除非证明顺序无关，否则**保留顺序**；
  - 排除零摘要哨兵、`stat` 元数据（只做加速器）、store 本地序号；
  - 新域按 `blood.*` 命名（不是 `b2.*` / `k2.*`），输入变化要 bump 版本，持久缓存要注册进 `blood cache prune`；
  - key 对象以 **IR 字节 + 解析后的工具链身份**为准；跳过 IR 的键在 workspace 本地保持，直到重算并比对通过；**绝不在多个 incrementally patched dev 二进制间共享**。
- **纯查询**：`Stage` 里不能有隐藏的 FS / env / cache 访问；环境变量读取集中在 `compiler/drive_core/host.blood` 的 `env_text` / `env_is_one`，并登记进 `compiler/drive/test_run/verdicts.blood`，由 `verdict_env_drift_tests.blood` 守护（有 drift 测试检查环境变量是否漏登记）。
- **无未追踪的旁路开关**：避免新增 `BLOOD_*` 绕过/调试变量；任何影响编译、输出或缓存的环境变量必须走上面的统一入口。
- **禁止重复规则**：语法、命名、风格规则放在 `compiler/lint/` 或 `compiler/rewrite/`，格式化放 `compiler/print/`，不能在 `apps/bdev/` 或 shell 脚本里再写一套正则。

这套规范的目标只有一个：**任何两个环境、两个时间、两个二进制之间，只要输入内容和工具链身份相同，缓存必须给出相同结论；只要有一处不同，键就必须不同。** 否则增量缓存就会变成「有时对、有时错」的玄学。

## 存储与提交点

`compiler/store_v2/wal.blood` 的头部注释把存储语义写成了契约：

```blood
/// Append-only packed objects and checksummed, predecessor-linked frames. HEAD is the only
/// commit point. Bytes beyond its two extents are staging, even if they happen to encode a
/// complete, checksummed transaction.
namespace blood.store_v2

pub const WAL_FORMAT: u64 = 0x4b325704
pub const BLOCK_WIDTH: u64 = 128
pub const MAX_OBJECT: u64 = 134_217_728   // 128 MiB
pub const MAX_FRAME: u64 = 16_777_216     // 16 MiB
pub const ENVELOPE_OVERHEAD: u64 = 40
```

- **只追加**（append-only）的紧凑对象 + 带校验和、前缀链接（predecessor-linked）的帧。
- **HEAD 是唯一提交点**。HEAD 的两个 extent 之外的字节都是暂存——即使它们碰巧编码出一个完整、带校验和的事务，也不算数。
- 常量：128 字节块宽、单个对象上限 128 MiB、单帧上限 16 MiB、信封开销 40 字节、格式号 `0x4b325704`。
- 帧结构：

  ```blood
  pub struct Frame {
      format: u64
      serial: u64
      previous: blood_core.ContentDigest
      expected: Option<blood_core.PublishFence>
      fence: blood_core.PublishFence
      writer: u64
      issued: u64
      start: u64
      end: u64
      directory: Vec<Block>
      added: Vec<blood_core.Snapshot>
  }
  ```

  `previous` 是前一帧的内容摘要，形成哈希链；`expected` / `fence` 是发布栅栏（乐观并发控制：期望的先前栅栏 + 本次发布的栅栏）；`start` / `end` 是 extent；`directory` 是块定位器；`added` 是新增快照。还有 `Anchor`（记录 `journal`、`extent`、`checksum` 等字段）和读统计 `Reads { pages, bytes, index, objects, delta_nodes }`。
- 一次发布 = 写新帧 + 更新 HEAD（原子提交点）。崩溃在中间留下的半截字节不会生效。

在 `hello` 实验室项目里，`.blood/store-main/` 是实际的 store（`k2/` 是核心目录）：

```text
.blood/store-main/k2/HEAD        205B
.blood/store-main/k2/backing     17.4M
.blood/store-main/k2/backing.idx 1.8M
.blood/store-main/k2/journal     2.5K
.blood/store-main/k2/objects     815.7K
```

`.blood/` 整个目录实测 103 MB，其中测试相关的大头是 `k2-tests` 49 MB、`k2-objects` 14 MB、`k2-cache` 11 MB、`run` 10 MB——编译产物、测试缓存、运行产物按分类放在 `store-main/` 下。注意 SECURITY.md：**不要信任随仓库带来的 `.blood/`，不信任来源就删掉让它重建**（第（十三）篇）。

## 实测冷与热

下面所有数字都来自实验室 `hello` 项目（约 20 个测试、几个示例文件的小项目），在 macOS 27.3 Apple Silicon 上用 0.0.22 发行包测量。它们**不能**外推到大仓库的绝对耗时，但能清楚展示增量机制在做什么。

### 冷启动 vs 热检查

| 场景 | 实测 |
|---|---|
| 全新空 store 第一次 `blood check --db /tmp/.../freshdb` | `ok: check`，0.45 秒（`real 0.45`，`user 0.39`，`sys 0.14`） |
| 之后热 `blood check`（连续三次） | `real 0.01` / `0.00` / `0.00` 秒 |
| 再一次热 `blood check --self-profile` | `profile: wall 2.015 ms, stages 1.939 ms, 22 calls in 11 stages`，`asks: 1 hit, 0 fresh, 0 stale` |

`--self-profile` 的 11 个阶段（热检查，部分）：

```text
stage                   ms      %    calls     avg ms     max ms   hits/misses       MiB
select               0.889   44.1        1      0.889      0.889             -         -
discover             0.543   26.9        3      0.181      0.302             -         -
open_store           0.275   13.6        1      0.275      0.275             -         -
stage                0.119    5.9        1      0.119      0.119             -         -
read                 0.052    2.6        1      0.052      0.052             -         -
checkout_publish     0.040    2.0        1      0.040      0.040             -         -
...
ok: check
```

`asks: 1 hit, 0 fresh, 0 stale` 的意思是：这次检查问了 1 个问题，全部命中缓存，没有新算，也没有过期重算。`select`、`discover`、`open_store` 这些是驱动和 store 打开的开销，`stage` 只有 0.119 ms。

### 改一个函数体

把 `basics.blood` 里 `sum_to` 的 `acc + i` 改成 `acc + i + 0`（语义不变，但字节变了），再跑 `blood check --json`：

```text
before: generation=2  seal_hit=True   rechecked=0  producers=0  k2_pages_read=12   k2_bytes_read=32676
after:  generation=3  seal_hit=False  rechecked=1  producers=3  k2_pages_read=105  k2_bytes_read=153205
```

- `generation` 从 2 变 3：新发布了一帧；
- `seal_hit` 从 `True` 变 `False`：工作区封存不再命中旧结论；
- `rechecked: 1`：只重检查了 1 个定义（被改的那个）；
- `producers: 3`：触发了 3 个生产者；
- `k2_pages_read` 从 12 涨到 105、`k2_bytes_read` 从 32,676 涨到 153,205：多读了输入和依赖链。

`--json` 返回的字段很多（节选）：`route: "query-v2"`、`stage: "check"`、`packages: ["hello"]`、`bindings`、`cold: false`、`ok: true`、`head`、`generation`、`evaluated`、`roots`、`diagnostics`、`causes`、`answers`、`defs: 47`、`seal_hit`，以及一大块 `work`（`k2_pages_read`、`k2_bytes_read`、`decoded_units`、`verified_units`、`close_passes`、`close_reads`、`close_miss_signature`、`observations`、`high_reads` 等）。测试脚本里可以直接用这些计数断言「这次改动只重检查了 N 个定义」——**增量行为本身是可观测、可回归的**。

### 只加注释呢

在 `basics.blood` 末尾追加一行注释再检查：

```text
{'cold': False, 'ok': True, 'generation': 2, 'defs': 47, 'rechecked': 0, 'producers': 0, 'rebuilds': 0, 'seal_hit': True}
{'k2_pages_read': 94, 'k2_bytes_read': 130922, ...}
```

`rechecked` 还是 0，`seal_hit` 还是 `True`——注释不影响语义结果，定义层面的检查结论直接复用（虽然文件读取/重新封存仍读了几十页）。这正是查询键按「实际观察到的输入」构造的好处：文件字节变了，但下游查询观察到的是相同的语义输入，结论可以复用。

## 测试缓存

`blood test` 复用同一套存储与查询基础设施，最直接的证据是输出里的 `cached=` 计数。实验室项目里：

```text
$ blood test
ok listed=0 picked=23 executed=19 passed=22 failed=1 skipped=0 refused=0 cached=4

$ blood test
ok listed=0 picked=23 executed=15 passed=22 failed=1 skipped=0 refused=0 cached=8

$ blood test -k 'enum variants'
ok listed=0 picked=1 executed=0 passed=1 failed=0 skipped=0 refused=0 cached=1
```

（那 1 个 `failed` 是故意写的 `page_count` 属性测试，第（五）篇讲过。）

- 第一次跑：19 个用例真正执行，4 个命中缓存；
- 第二次跑：只有 15 个执行，8 个命中（`picked=23` 和 `failed=1` 不变，说明跳过的都是结论可复用、且没有变成假通过的用例）；
- 按名字过滤到 1 个用例：`executed=0 cached=1 passed=1`——直接复用上次结论。

测试缓存的目录就在 `.blood/store-main/` 下：`k2-tests/`（49 MB）、`test-runs/`、`test-witnesses/`、`test-witnesses.lock`。按仓库文档，运行器跳过的是「结果不可能变化」的测试；键包含测试名、输入定义等观察到的输入，失败或带未封存证据的用例是否属于缓存范围，要看查询模型的裁决——上面的计数只是现象，不是完整契约。

那条最重要的安全提醒再说一次：`store` 是**本地缓存**，不是可信来源。SECURITY.md 说，不信任来源的仓库不要用自带的 `.blood/`，删掉让它重建——缓存命中路径如果信错数据，比多算几秒危险得多。

## 查询驱动的动词

并不是所有 CLI 动词都走这套查询 v2 路径。`compiler/drive/query_v2.blood` 的 `query_v2_validate` 把每个 `Command` 变体逐个写明：

- **走查询 v2**：`Check`、`Load`、`Build`、`Show`、`Query.Defs`、`Query.Map`、`Lint`、`Bench`、`Profile`；
- **另有处理**（不在这个函数里）：`Test` 由 `dispatch_test_plan_k2` 负责；`New`、`BuildStdStore`、`Run`、`Pkg`、`Guide`、`Cache`、`Toolchain`、`Update`、`Daemon`、`Lsp`、`Rewrite` 由各自的路径处理；**如果新增动词忘了改这个匹配，它会保持被拒**（`Unsupported`），不会悄悄走到未知路径。

`load` 的注释说明了两档：

- 普通的 `blood load .` 会绑定并检查整个 checkout；
- `blood load --stage-only .` 只绑定并发布一个冷 head（或确认未变化的 head），**不跑检查 wave、不写 workspace seal、不发布已接受目录**——这就是仓库文档推荐的「进入 checkout 第一件事」：先快速绑定，把检查留给后面的 `blood check`/`blood test`。

`--store-branch NAME` 可以把 K2 的存储分支隔开；`--db DIR` 可以把 store 放到别处（我们在测冷启动时就是 `--db /tmp/blood-lab/freshdb`）。

## 一张图总结

```mermaid
flowchart LR
    Q["blood check 请求"] --> P["Probe = 域摘要 + Product"]
    P --> S["Stage.produce"]
    S -->|"Reads.observe(selector)"| R["读输入或上游输出：Absent / Present(摘要)"]
    R --> K["CacheKey = Probe + 排序后的 Read 列表"]
    K --> C{"缓存命中?"}
    C -->|"命中"| A["复用 Answer"]
    C -->|"未命中"| E["运行生产，收集 Output 与 Evidence"]
    E --> PR["Proposal = PublishFence + outputs + evidence"]
    PR --> W["store_v2 写帧：previous 摘要链 + 校验和"]
    W --> H["更新 HEAD（唯一提交点）"]
    A --> V["诊断 / 测试 / 构建结果"]
```

把这一篇压成五句话：

1. 编译阶段是**纯查询**：`Stage<R>.produce` 只能通过 `Reads` 观察输入，包括「不存在」。
2. 缓存键是 `Probe + 实际读过的 Read 列表`，按规范排序、长度分帧、完整 256 位摘要、变长带变体标记。
3. `Evidence` 只是数据，不直接决定命中；`Proposal` 要带发布栅栏，只有持有栅栏的宿主才能发布。
4. 存储是只追加的对象 + 前驱链接的校验帧，`HEAD` 是唯一提交点；半截事务只是暂存。
5. 增量可观测：`--self-profile` 的 `hit/fresh/stale`、`--json` 的 `generation` / `rechecked` / `k2_pages_read`、`blood test` 的 `cached=`，都能拿来写断言。

下一篇离开编译器内部，看看仓库里那 90 个第一方包：包清单、能力与授权、`blood pkg add` 的真实拦截和放行，以及 SQLite/HTTP/UI 的例子——[（十一）开箱即用的包生态](11-batteries-included-packages.md)。
