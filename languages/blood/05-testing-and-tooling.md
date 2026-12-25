# （五）测试与工具链：属性测试会自己把失败缩小

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。所有命令输出、缩小日志和模型检查结果均在 macOS 27.3 / Apple Silicon 实跑。
> 系列：Blood 系列（5/14）· 测试与工具链。

测试最烦的两件事：一是跑得慢、不知道改了这行要不要全跑；二是测糊了，失败输入是一坨不知道从哪来的数据，还得人肉删字段。

Blood 把测试当成语言的一部分来做：`test "..." { }` 是语法，`blood test` 按定义依赖挑测试、跳过不可能变化的用例；带种子的测试失败后会自动**缩小**输入，并打印一条 `--replay` 令牌让你原样重放。仓库里一共有 38,571 个 `test` 块——和它接近 200 万行的生产代码相比，测试行数 211 万，几乎一比一。

这篇把测试写法、运行器行为、缩小与重放、模型检查，以及一圈常用 CLI 工具串起来。

## 目录

- [测试块与测试文件](#测试块与测试文件)
- [测试是怎么被选中的](#测试是怎么被选中的)
- [种子与属性测试](#种子与属性测试)
- [失败缩小与重放](#失败缩小与重放)
- [模型检查](#模型检查)
- [命令行工具](#命令行工具)
- [常用命令速查](#常用命令速查)
- [一个测试骨架](#一个测试骨架)
- [一张图总结](#一张图总结)

## 测试块与测试文件

最小写法：

```blood
test "greets" {
    assert greet("blood") == "hello, blood"
}
```

- 测试块可以直接写在源文件里，也可以放在同目录的 `foo_tests.blood`（还支持 `*_spec.blood`、`tests.blood`）。非测试文件 `blood test foo.blood` 时，运行器会找**同目录兄弟 `*_tests.blood` 以及一层调用方**；找不到又没有被拒绝的，会扩大范围。
- 测试名是字符串字面量；输出里会加上命名空间前缀，例如 `hello.basics.struct defaults and update syntax`。
- 测试里可以直接用 `?`；不需要给测试写 `fails` 行——失败就算测试失败。
- 测试里可以写 `provide`（第（四）篇）。
- `assert` 用内建检查；要自定义行为，可以引入 `std.test.Asserts` 服务层。
- 辅助函数：`std.test.assert_eq(label, got, want)`、`std.test.fail_msg(label)`、`std.dbg_site()` / `std.test.expect_at`。

测试可以带属性：

```blood
@tag("unit")
@timeout(ms: 500)
test "a tagged test" {
    assert 1u64 + 1 == 2
}

@skip("parked until next release")
test "skipped test" {
    assert false
}
```

实跑：

```text
$ blood test attr_tests.blood --show-output
query-v2 test scope=reaching
hello.attrs.a tagged test (depth 0, Direct) native
  pass cases=1
()

skipped hello.attrs.skipped test: parked until next release
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=1 refused=0

$ blood test attr_tests.blood --tag unit
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0

$ blood test attr_tests.blood --list
query-v2 test scope=reaching
hello.attrs.a tagged test (depth 0, Direct) native
skipped hello.attrs.skipped test: parked until next release
ok listed=1 picked=1 executed=0 passed=0 failed=0 skipped=1 refused=0
```

可用属性（来自 `blood guide testing`）：

| 属性 | 作用 |
|---|---|
| `@tag("slow")` | 打标签；`--tag A,B` 选、`--skip-tag A` 排除 |
| `@skip("why")` | 跳过并打印原因 |
| `@timeout(ms: 500)` | 单测试超时（毫秒） |
| `@target(os: "macos")` | 只在指定平台跑（`linux`、`windows`、`wasm`） |

`test "..."` 块本身不接受 `@budget`；要给热函数加预算，包一个私有测试 wrapper（第（八）篇）。

## 测试是怎么被选中的

`blood test` 的输出计数不是随手写的，每个字段都有含义：

```text
ok listed=0 picked=23 executed=19 passed=22 failed=1 skipped=0 refused=0 cached=4
```

这一行来自 `hello` 实验室项目的完整测试套件（其中 1 个是故意失败的属性测试，后文「失败缩小与重放」会讲）。逐字段看：

| 字段 | 含义 |
|---|---|
| `listed` | `--list` 时列出的数量 |
| `picked` | 被选中的测试 / 用例数 |
| `executed` | 实际执行的用例数 |
| `passed` / `failed` | 通过 / 失败用例数 |
| `skipped` | 被 `@skip` 或标签过滤掉的 |
| `refused` | 编译或检查阶段就被拒的定义数（测试不算执行） |
| `cached` | 命中缓存、跳过的用例数 |

**缓存是真的在跳过测试**：同样内容再跑一次 `blood test`，输出变成 `picked=23 executed=15 ... cached=8`；单独 `blood test -k 'enum variants'` 第二次是 `picked=1 executed=0 passed=1 cached=1`。测试名前面的 `(depth 0, Direct)` 和行尾的 `native` / `vm` 是测试计划与执行引擎的信息（`vm` 表示走 VM/纤维执行，见下一节）。

测试选择规则的要点：

- `blood test TARGET`：目标是**非测试文件**时，运行同目录的 `*_tests.blood` 与一跳调用方；目标是测试文件时直接跑它。
- 默认拒绝「裸名字选中超过 500 个测试」或「扩大范围超过 500 个」，需要 `--all-reaching`（或环境变量 `BLOOD_TEST_ALL_REACHING=1`）。
- 内部循环只需要 `-k 名字片段` 或具体文件；`blood test --help` / `--help-all` 列出全部开关。
- 没有匹配的测试退出码是 **2**（不是 0）。

### 常用开关

| 开关 | 作用 |
|---|---|
| `--list` | 只列出，不执行 |
| `-k TEXT` | 名字过滤 |
| `--tag A,B` / `--skip-tag A` | 按标签选 / 排除 |
| `--seed S` / `--seeds START:COUNT` | 跑一个种子 / 一段种子（`--seeds COUNT` 等于 `0:COUNT`） |
| `--fuzz N` 或 `--fuzz 30s` | 按次数或时间搜索失败输入 |
| `--replay TOKEN` | 重放 `bt1_` 令牌 |
| `--engine vm\|native` | 选执行引擎（Tape 参数、纤维必须用 `vm`） |
| `--dev` / `--release` | `-O0`（默认）或 `-O3` |
| `--guard`、`--asan`、`--tsan`、`--ubsan` | 溢出 guard 或某个 sanitizer（`--ubsan` 只查 C 和 Objective-C，Blood 自己的溢出和越界自己查） |
| `--trace TEST\|TOKEN` | 在一个 VM 用例上打印框架和最后 256 个事件 |
| `--show-output` | 显示测试的打印输出 |
| `--slowest N` / `--last` / `--failed` | 最慢的 N 个 / 打印上次报告 / 只重跑上次失败 |
| `--update` | 唯一可能改动源码的模式 |

## 种子与属性测试

### 固定种子测试

测试参数写成 `(seed: u64)`，运行器默认跑 **0 到 7** 八个种子：

```blood
test "rt" (seed: u64) {
    let n = seed * 37 + 1
    assert n >= 1
}
```

`--seed 5` 只跑 5；`--seeds 0:64` 跑 64 个种子；失败时打印 `bt1_` 令牌，配合 `--replay` 复现。修好后可以用 `std.tape.decode_token` 和 `std.Tape.replaying_strict` 把令牌留作回归测试。

### 从 Tape 取输入的属性测试

参数写成 `(seed: u64, mut t: std.Tape)` 时，运行器通过 Tape 生成输入，失败后尝试缩小：

```blood
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

这是 README 的功能样例（把 `page_count` 写成向下取整，最后一页不满时会出错）。Tape 的常用方法（`blood guide testing`）：

- `t.pick(n)`：取 `0..n` 的整数；
- `t.draw<T>()`：取一个 `T`；
- `t.uint_span(lo, hi)`：取范围内的整数；
- `t.vec(max, elem)`：生成元素序列；
- `std.tape.ShrinkCursor`：缩小游标；`std.tape.replay_token` / `decode_token`：令牌编解码。

## 失败缩小与重放

运行上面那个属性测试：

```text
$ blood test props_tests.blood --show-output
query-v2 test scope=reaching
hello.props.all rows fit on the pages (depth 0, Direct) vm
  fail cases=1 seed=0: assertion_failed: 525 < 535
  original: bt1_37_hello.props.all rows fit on the pages_0_535
  shrink: 14/192 probes
  reduced: bt1_37_hello.props.all rows fit on the pages_0_1
  rerun: blood test --replay 'bt1_37_hello.props.all rows fit on the pages_0_1' --engine vm
  stack:
  hello:hello.props.all rows fit on the pages
    local0 = 0
    local1 = {14 fields}
    local2 = 535
  entry.report
    idx = 0
    w0 = 0
    case0 a1 = {0 fields}
listed=0 picked=1 executed=1 passed=0 failed=1 skipped=0 refused=0
```

逐行读：

- `assertion_failed: 525 < 535`：随机取到 `rows = 535`。`page_count(535) = 535 / 25 = 21`，`21 * 25 = 525 < 535`，断言失败。
- `original: bt1_..._0_535`：原始失败输入的令牌（`bt1_` 是编码格式，含 suite 长度、种子、抽取序列）。
- `shrink: 14/192 probes`：缩小器只发起了 14 次探测（预算 192 次）就把输入缩到最小。
- `reduced: bt1_..._0_1`：最小反例是 `rows = 1`——`page_count(1) = 0`，`0 * 25 = 0 < 1`。
- `rerun` 给出精确的重放命令。

照着重放：

```text
$ blood test --replay 'bt1_37_hello.props.all rows fit on the pages_0_1' --engine vm
  original: bt1_37_hello.props.all rows fit on the pages_0_1
  rerun: blood test --replay 'bt1_37_hello.props.all rows fit on the pages_0_1' --engine vm
  stack:
  hello:hello.props.all rows fit on the pages
    local0 = 0
    local1 = {14 fields}
    local2 = 1
  ...
listed=0 picked=1 executed=1 passed=0 failed=1 skipped=0 refused=0
```

（为篇幅截掉了重复的 stack 行。）`local2 = 1` 说明重放拿到的确实是缩小后的 `rows = 1`，断言以 `0 < 1` 失败。

`--fuzz` 只在 VM 上跑候选搜索（`--fuzz 30s` 是限时）；`--trace NAME` 或 `--trace TOKEN` 可以打印失败前最后 256 个事件与局部变量，适合调缩小器本身或者看「为什么是这个值」。

## 模型检查

属性测试是抽样；`pkg/verify` 能做的是**对有限模型穷举**。它不是标准库的一部分，用 `blood pkg add verify --test` 加进测试依赖即可（我们那个 `pkgdemo` 项目里实测）。

一个两动作的计数器模型：

```blood
@derive(Copy, std.Eq, std.Hash)
enum Act { Inc, Reset }

@derive(Copy)
struct CounterModel {}

impl verify.Model<u64, Act> for CounterModel {
    fn init(_m: Self, mut out: Vec<u64>) { out.push(0) }
    fn actions(_m: Self, s: u64, mut out: Vec<Act>) {
        if s < 2 { out.push(Act.Inc) }
        out.push(Act.Reset)
    }
    fn step(_m: Self, s: u64, a: Act) -> Option<u64> {
        match a {
            .Inc => Option.Some(s + 1),
            .Reset => Option.Some(0),
        }
    }
}

impl verify.Named<Act> for CounterModel {
    fn action_name(_m: Self, a: Act) -> str {
        match a {
            .Inc => "inc",
            .Reset => "reset",
        }
    }
}

test "counter model is explored exhaustively" {
    let m = verify.spec<CounterModel, u64, Act>(CounterModel {})
    let space = m.explore(.{ name: "counter" })
    assert space.states_len() == 3
    assert space.generated_edges() == 5
    assert space.is_exhausted()
}
```

实跑：

```text
$ blood test model_tests.blood --show-output
query-v2 test scope=reaching
pkgdemo.counter model is explored exhaustively (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

模型的状态空间是 0 → 1 → 2，加上回到 0 的 `Reset`：3 个状态、5 条边（0→1、1→2、0→0、1→0、2→0）。`explore` 是**断言版**驱动：如果发现违反不变量（`check` 返回的 `FailureId`）、死锁或非法动作，会直接让测试失败并给出见证。

`pkg/verify` 的词汇表（来自 `pkg/verify/README.md`）：

- **`Model<S, A>`**：`init`（所有初始状态）、`actions`（状态内合法动作）、`step`（动作后的状态，`Option<S>` 表示不合法）、`check`（安全不变量，追加到 `mut Vec<FailureId>`，默认空）。
- **`Spec<M, S, A, C>`**：`verify.spec<M, S, A>(m)` 绑定一次；之后调用驱动不需要重复类型参数。
- **`Symmetric<S>` + `.fold()`**：对称状态折叠；`Folded` 模式只保证有代表性的商空间，不伪装成普通 `Proved` 全集。
- **驱动**：`explore`（广度优先穷举）、`liveness`（公平性下的时序性质）、`conform` / `refine`（真实实现 `Sut` 与模型的一致性）、`linearizable`（Wing–Gong 线性化检查）、`campaign` / `sweep` / `walk`（随机或定向探索）；还有单闭包的 `verify.property` / `verify.check`（Tape 属性测试）、`verify.compare`（快慢实现差分并缩小）。
- **`Proof<A>`** 五种裁决：`Proved`（穷举证明，`Graph { states, edges, depth, folded, sccs, fair }` 或 `Linear { calls, configs, keys }`）、`Bounded`（触到 `MaxStates` / `MaxDepth`，**永远不是证明**）、`Sampled`（随机试验通过，只是证据）、`Violated`（带 `FailureId` 和 `Witness`）、`Unknown`（无试验、预算超限、回放漂移等）。
- **变异门禁**：`verify.breaks(mutant, proof, .{})` / `verify.assert_all_break`，验证「故意注入的 bug 会不会被模型抓住」，防止模型写得空洞而永远通过。
- **可达性追踪**：`ReachTracker`（Antithesis 风格的 `Always` / `Sometimes` / `Reachable` 预期）防止「因为根本没走到那段代码而通过」。
- `@derive(verify.Statechart)` 可以把状态机渲染成 Mermaid 的 `stateDiagram-v2`。

用哪层：**有限状态协议、缓存一致性、并发对象用 `Model` 穷举；纯函数用 Tape 属性测试或差分测试；不要拿 `Sampled` 或 `Bounded` 自称「证明了」。** SECURITY.md 对合同文档的提醒同样适用：这些是测试工具，不是全程序正确性的证明。

## 命令行工具

`blood --help` 列出的 18 个动词里，和日常开发最相关的是这些：

### `blood map`：看结构

`blood map basics.blood --sig` 列出文件里的公开签名和 derive 生成的实现：

```text
basics.blood:
  pub trait Described
  impl Described for hello.basics.Shape
  impl Eq for hello.basics.Point
  impl Eq for hello.basics.Shape
  pub struct Point
  pub fn Point.moved(p: Point, dx: i64) -> Point
  pub enum Shape
  impl Show for hello.basics.Point
  impl Show for hello.basics.Shape
  pub fn area(s: Shape) -> u64
  pub fn biggest<T: std.Ord + std.Copy>(move a: T, move b: T) -> T
  ...
```

`blood map .` 给每个目录（包括 `std` 的各子目录）一行摘要：

```text
. defs=24 pub=24 exprs=361 depth=15.0 wrappers=4/24 test_only=17 max_cc=5 hello.basics.classify fan_in=0 fan_out=46 hubs=hello.basics.Shape, hello.basics.Point
std defs=4087 pub=2635 exprs=124715 depth=47.3 wrappers=731/4087 test_only=1480 max_cc=105 std.sort_stack_direct_u8 fan_in=24218 fan_out=1420 hubs=std.Vec, std.Option
```

（为篇幅只保留第一行和 `std` 行；完整输出会列出所有 `std/*` 目录。）常用选项：`--docs`、`--deps`、`--outline`、`--hotspots`、`--smells`、`--kind fn|type|trait|impl|test`、`--limit N`。

### `blood show`：看定义、调用方和展开结果

```text
$ blood show hello.basics.classify --callers
callers of hello.basics.classify (2 direct):
  hello.basics.Described_for_Shape  basics.blood:62
  hello.basics.enum variants and exhaustive match  basics_tests.blood:10
```

- `--sig` 看签名，`--docs` 看文档，`--callers` 看谁调用，`--expanded` 看 derive 展开后的代码（第（八）篇有完整输出）。
- 一次可以传多个符号，因为每次调用都会打开 store，批量传更省。

### `blood lint` 与 `blood check`

- `blood check`：类型、所有权、服务接线、lint 级别的健全性检查；`--json` 输出机器可读结果（第（十）篇展示）。
- `blood lint`：健全性、风格、死代码检查；`--fix --dry-run` 预览自动修复，`--dead` 列出不可达定义，`--entry NAME` 设起点。
- `blood check path/` 和 `blood lint path/` 是仓库规定的「完成门禁」（一次在结尾跑，不要放进内循环）。

### `blood profile` 与 `blood bench`

```text
$ blood bench -k sum
name                       median ns/iter  p95 ns/iter  peak RSS
----------------------------------------------------------------
hello.benchdemo.bench_sum            0.27         0.28   1.5 MiB
bench: 1 benchmark (-O3)
```

`blood profile hello.sizes.main` 会打印真实指令数、分配、字节拷贝和静态告警（第（十二）篇全文引用）。两者都要求：**先量，再改**。

### 其余动词

| 命令 | 用途 |
|---|---|
| `blood new PATH [--lib \| --workspace]` | 新建包 / 库 / 工作区 |
| `blood guide [topic]` | 内置离线指南（`std`、`language`、`ownership`、`effects`、`testing`、`concurrency`、`traps` 等） |
| `blood build [ENTRY] -o OUT [--dev] [--emit exe\|dylib\|cdylib\|staticlib\|ir] [--target TRIPLE]` | 构建产物 |
| `blood run [ENTRY \| FILE.blood]` | 构建并运行 |
| `blood pkg add\|remove\|update\|lock\|fetch\|why\|info` | 依赖管理（第（十一）篇） |
| `blood toolchain install\|list\|default\|use` | 编译器版本管理 |
| `blood lsp` | 内置语言服务器 |
| `blood daemon start\|stop\|status` | 常驻服务，`BLOOD_DAEMON=1` 可选启用 |
| `blood cache prune --max-gb N` | 清理共享缓存和可重建的 store 部分 |
| `blood load [--stage-only] .` | 把 checkout 绑定进 store（可只做绑定不做检查） |

## 常用命令速查

仓库的 `AGENTS.md` / `skills/blood/SKILL.md` 给了一套推荐节奏，翻译过来就是：

```sh
# 内循环：改完直接跑最相关的测试，不要每次 check + lint
blood test -k 'order total' src/order_tests.blood

# 写新测试 / 改了类型定义之后，跑对应测试文件
blood test src/order_tests.blood

# 收尾门禁：一次
blood check src/order.blood
blood lint src/
blood build app.main -o ./app

# 排查
blood show app.order.total --callers
blood map src/order.blood --sig
blood profile app.main --lines
```

> 注意 `blood test` 默认会自动同步工作区（除非 `--frozen`）；在 CI 里可以用 `--frozen` 拒绝未加载的改动。

## 一个测试骨架

```blood
namespace shop.order

@derive(Copy, Eq, Show)
pub struct Total { cents: u64 }

pub fn line_total(price: u64, qty: u64) -> u64 {
    price * qty
}

test "line total multiplies price and quantity" {
    assert line_total(300, 2) == 600
}

@tag("unit")
@timeout(ms: 500)
test "zero quantity costs nothing" {
    assert line_total(300, 0) == 0
}

test "totals never lose cents" (seed: u64, mut t: std.Tape) {
    let price = t.uint_span(1, 10_000)
    let qty = t.uint_span(0, 100)
    let total = line_total(price, qty)
    assert total / price == qty || qty == 0
}
```

几个写法上的建议：

- **验行为，不验内部步骤**：优先断言返回值、错误类型和可见状态。
- **需要文件、时钟、环境时用 `provide` 替身**，不要碰真实文件系统；真需要时用 `TempDir` 并在 `defer` 里 `close`。
- **属性测试只写一条不变量**：例如「总数能被单价整除」；不要把多个断言塞进一个性质里，缩小器会分不清是哪条失败。
- **模型检查留给有限状态**：状态数量、动作定义、`check` 不变量写清楚；用 `verify.breaks` 确认模型能抓住注入的 bug。
- **回归令牌化**：把 `--replay` 的 `bt1_` 令牌存进测试，修好代码后它仍能作为回归用例。

## 一张图总结

```mermaid
flowchart TD
    A["编辑源文件"] --> B["blood test -k 片段"]
    B --> C{"命中缓存?"}
    C -->|"是"| D["跳过，计入 cached"]
    C -->|"否"| E["挑选测试：兄弟 *_tests.blood + 一跳调用方"]
    E --> F{"执行引擎"}
    F -->|"普通测试"| G["native 原生执行"]
    F -->|"带 Tape 参数或纤维"| H["vm 虚拟执行"]
    G --> I{"通过?"}
    H --> I
    I -->|"是"| J["ok: passed"]
    I -->|"否"| K["打印失败、栈、--replay 令牌"]
    K --> L["缩小输入，输出 reduced 令牌"]
    L --> M["blood test --replay 令牌 --engine vm"]
    J --> N["收尾：blood check + blood lint + blood build"]
```

下一篇从单线程测试走向并发：`scope`、`fork`、`race`、`with_timeout` 和通道怎么配合——[（六）结构化并发](06-structured-concurrency.md)。
