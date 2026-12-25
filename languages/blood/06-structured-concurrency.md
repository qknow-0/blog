# （六）结构化并发：任务有作用域，取消会等人

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。并发测试、`--list` 输出和拒绝诊断均在 macOS 27.3 / Apple Silicon 实跑。
> 系列：Blood 系列（6/14）· 结构化并发。

餐厅打烊时，经理必须等所有服务员下班才能锁门；不能留下几个还在后厨切菜的「孤儿」。结构化并发就是这个规矩：**每个任务都属于一个词法作用域，作用域返回之前，里面的任务要么已经结束，要么已经被取消并等到它结束。**

Blood 把这件事做进了语法：`scope { ... }`、`fork { ... }`、`all { ... }`、`race { ... }`、`with_timeout(d) { ... }` 不是库函数，而是语言级构式；任务句柄 `Task<T, E>` 还是**线性类型**——你可以不 join 它，但不能假装它不存在（必须 `join`、`cancel` 或交给作用域）。这一篇把整套 API 和规则过一遍，再给出四个实跑示例和两条真实踩坑记录。

## 目录

- [任务也是服务](#任务也是服务)
- [作用域与任务](#作用域与任务)
- [竞速与超时](#竞速与超时)
- [并行 CPU 工作](#并行-cpu-工作)
- [锁、原子与通道](#锁原子与通道)
- [取消](#取消)
- [实跑示例](#实跑示例)
- [两条踩坑记录](#两条踩坑记录)
- [一张图总结](#一张图总结)

## 任务也是服务

任务代码在签名里写：

```blood
fn work() -> u64 needs { std.tasks.Tasks } { ... }
```

和文件系统一样，`Tasks` 是一个服务：生产代码只声明它，谁负责提供由根决定。

- `main` 或测试里 `provide { std.tasks.PoolTasks }`：用 OS 线程池真正并行；`std.tasks.Tasks.width()` 给出并行度。
- `blood test --engine vm`：在 VM 纤维上跑 `std.tasks.Tasks.Deterministic`。`std.tasks.sleep` 走虚拟时间，配 `std.tasks.SimClock` 还能带动 `std.sys.Clock`。
- 原生跑 `Deterministic` 时，`fork` 内联执行：`race` 的第一个分支可能比一个更短的 `sleep` 先完成——**不要用「真实睡眠」断言竞速顺序**，要么用 `fiber_sleep`，要么用 VM。
- `SimClock` 停在 0，并跳过 `sleep`；`std.tasks.sleep` 也可以阻塞（真睡）。
- 在 WebAssembly 上任务轮流跑，`width() == 1`，`PoolTasks` 内联执行；`Channel.recv` 如果需要靠后面的任务才能收到，就永远不会返回（即使包在 `with_timeout` 里）；`recv_timeout` 会立刻返回 `Timeout`。
- 如果测试调用了真实服务或 `PoolTasks` 的 `fork`，它会变成 native，`--engine vm` 会拒绝。

一个直接证据是 `blood test --list` 会标出每个用例的执行引擎（来自 `hello` 实验室项目）：

```text
example.concurrency.all joins two arms deterministically (depth 0, Direct) vm
hello.basics.enum variants and exhaustive match (depth 0, Direct) native
hello.conc.par_map keeps order on a real pool (depth 0, Direct) native
hello.conc.race picks the first answer and cancels the sibling (depth 0, Direct) vm
hello.props.all rows fit on the pages (depth 0, Direct) vm
```

用了 `Tasks.Deterministic` 或用 `Tape` 的测试自动走 `vm`；其他走 `native`。

## 作用域与任务

- `scope { ... }`：作用域退出时 **join 所有还没 join 的任务**。
- `scope(max_concurrency = N) { ... }`：`N` 必须是整数字面量；等不及的 `fork` 可能顺手执行排队的工作。运行时才确定的并发度用 `std.tasks.for_n_bounded`。
- `fork { expr }`：返回线性 `Task<T, E>`。
  - `Task.join(move t)` → `Result<T, E>`
  - `Task.join_ok(move t)` → `T`（只适用于不能失败的 `Task<T, NoError>`）
  - `Task.cancel(move t)` → 取消任务并等待它退出
- `fork` 捕获的规则比普通闭包更严：
  - 只能捕获 `Shareable` 的视图（共享的服务、`Mutex`、`Atomic` 等）；纯 bit 值按值快照；
  - 不能把非 `Copy` 或线性的外部局部变量 move 进去（`worker_violation`），哪怕它是 `Portable` 的——要么借用（如果 `Shareable`），要么通过通道转移，要么在 `fork` 里对 `Shared<T>` 调 `.share()`；
  - 返回值必须是 `Portable`；
  - 调用外部 C 需要 `shareable extern service`；并行回调要求 Blood 服务是 `shareable service`（或 `std.tasks.Tasks`），`shareable service` 的层只能 `needs` shareable 服务或 `Tasks`。
  - `std.os.Fd` / `std.os.DirFd` 可以不可变借进 `fork`。

## 竞速与超时

| 构式 | 语义 |
|---|---|
| `all { a(), b() }` | 等所有分支，把各自的结果组成元组；任一失败会**取消并 join 其他分支**，再把错误向外抛 |
| `race { ... }` | 第一个完成的非失败结果获胜；取消并 join 其他分支；没有结果（全失败）时按源码顺序返回第一个错误 |
| `race_ok { ... }` | 等第一个成功的结果；失败不会取消其他分支；如果全部失败，按源码顺序抛第一个错误 |
| `with_timeout(d) { ... }` | 超时后取消并 join 内部任务，失败 `std.tasks.Timeout`；`d <= 0` 立即失败；需要底层的 `Tasks` 能并发 |

来自 `skills/blood/examples/concurrency.blood` 的例子：

```blood
priv fn conc_add(x: u64, y: u64) -> u64 needs { std.tasks.Tasks } {
    let (a, b) = all { x * 2, y + 3 }
    a + b
}

test "all joins two arms deterministically" {
    provide { std.tasks.Tasks.Deterministic } {
        assert conc_add(10, 4) == 27
    }
}
```

`race` 的经典用法：

```blood
test "race picks the first answer and cancels the sibling" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```

`all_arms_fail` 展示了 `race_ok` 的「全失败按源码顺序报第一个错」：

```blood
priv fn all_arms_fail() -> u64 needs { std.tasks.Tasks } fails { ArmError } {
    race_ok {
        {
            std.tasks.fiber_sleep(1_000_000u64)
            fail ArmError { code: 7 }
        },
        { fail ArmError { code: 9 } },
    }
}
```

（`fiber_sleep` 是 VM 上的虚拟时间睡眠；原生下是空操作，所以源码里注释特意写了「让 arm 1 先失败」。）

## 并行 CPU 工作

`std.tasks.Tasks.width()` 是 `PoolTasks` 的并行度。并行原语（都只需要 `needs { std.tasks.Tasks }`）：

| 函数 | 行为 |
|---|---|
| `par_map(items, f) -> Vec<U>` | 保持输入顺序 |
| `par_for(items, f)` | 访问所有元素；即使被取消也不跳过 |
| `par_map_dynamic(items, chunk_len, f)` | 工作窃取式并行 map |
| `par_for_chunks_mut(items, chunk_len, f)` | 给每个块 `(chunk_index, 不重叠的 mut 切片)`；`chunk_len == 0` 会 trap；取消时不跳过任何块 |
| `std.tasks.for_n_bounded` | 运行时才确定的并发度限制 |

我们写了一个最直接的验证：

```blood
test "par_map keeps order on a real pool" {
    provide { std.tasks.PoolTasks } {
        let xs: Vec<u64> = [1, 2, 3, 4, 5]
        let ys = std.tasks.par_map(xs, { x => x * x })
        assert ys == [1, 4, 9, 16, 25]
    }
}
```

实跑通过。并行 worker 能碰到的只有 `shareable` 的服务和状态（`Mutex`、`Atomic`）；通道、锁和大部分 `std.sys` I/O 在线程存活期间借出槽位；大多数 `std.os`、`Bytes.read_from_fd` 和 C 调用不是 `shareable` 的。

## 锁、原子与通道

### 原子 `std.sync.Atomic<T>`

内联的 `Portable + Shareable` 整数或布尔，不分配堆内存：

- `Atomic.new(move v)`、`a.load(o)`、`a.store(v, o)`、`Atomic.into_inner(move a)`；
- 整数还有 `fetch_add(v, o)`、`compare_exchange(expected, desired, ok, fail) -> (T, bool)`；
- 顺序枚举 `std.sync.Ordering.{Relaxed, Acquire, Release, AcqRel, SeqCst}`；
- 可以跨作用域内的 `fork` 借用；要逃出作用域用 `Shared.new_atomic<u64>(0)`。

### 互斥锁 `std.sync.Mutex<T>`

内联、线性、零堆分配的锁：

- `Mutex.new(move v)`；
- `m.with { mut v => ... }`：借用锁里的值，**不需要在闭包参数前写 `mut` 之外的标记**；闭包可以 `fails E`，失败时解锁；
- `Mutex.into_inner(move m) -> T`：消费线性锁；
- 重入或中毒会 trap；失败会解锁。

### 共享 `std.sync.Shared<T>`

线性、原子引用计数的共享：

- `Shared.new(v)`、`x.share()`（在 `fork` 里用）、`Shared.with(f)`；
- `Shared.new_mutex(v)` + `Shared.with_mutex(s, f)`（把闭包的 `fails` 透传）；`try_with_mutex`；
- 释放：`Shared.release`、`Shared.release_mutex`、`Shared.release_atomic`。

`pkg/http` 的示例里就有一行 `let notes: std.sync.Shared<std.sync.Mutex<Vec<Note>>> = std.sync.Shared.new_mutex<Vec<Note>>([])`（第（十一）篇）。

### 通道 `std.sync.Channel<T>`

线性 MPMC FIFO；`T: ?Discard + std.Portable`：

- `Channel.new(cap)`：`cap == 0` 表示无界；
- `ch.try_send(move item)`：`.Ok(())`、`.Err(.Full { item })`、`.Err(.Closed { item })`；
- `ch.try_recv()`：`.Ok(item)`、`.Err(.Empty)`、`.Err(.Closed)`；
- `ch.send(move item)`：阻塞直到成功或关闭；
- `ch.recv() -> T fails { ChannelClosed }`：阻塞；被取消的作用域里，发送和接收都直接返回关闭，而不是继续等；
- 关闭：`Channel.close(ch)` 叫醒等待者但保留句柄；消费：`Channel.release(move ch)`（`T` 可丢弃时）或 `close_drain(move ch) { move item => ... }` / `into_vec(move ch)`（线性 `T`）；
- 多生产者用 `ch.sink()` → `Sink.share(s)`；`Sink.close(s)` 关闭所有生产者，最后一个 `Sink.release(move s)` 关闭并叫醒；
- **先关闭输入再 join，先确保有界输出不会阻塞发送者再 join**；
- `std.sync.WaitFlag`：不需要 fd 的信号，`new()`、`notify_all()`、`wait_timeout(ns) -> bool`、`close(move f)`。

## 取消

- 在任务里用 `std.tasks.scope_token()` 拿到 `CancelToken`（`is_cancelled`、`cancel`）；或者 `CancelSource`（`new`、`token`、`share`、`cancel`、`close`）。
- 取消会叫醒：`sleep`、`CancelToken.wait`、`WaitFlag.wait_cancel`、`Channel.recv` / `send`，以及（VM 纤维以外的）`wait_any`。
- 正在等待 `std.sys.Net` / `Unix` 套接字的调用通常也能停下，但在 `defer` / `errdefer` 里不会——它会以 `std.sys.IoError` 失败，`kind` 为 `.Other { code: std.os.ECANCELED }`。
- 取消**不**叫醒 `Semaphore.acquire` 和 `Latch.wait`，等它们用带 `_timeout` 的版本。
- `with_timeout` 会取消并 join 内部任务；内部如果用 `?` 传播了 `sleep` 的 `Cancelled`，`catch` 可能同时要处理 `Timeout` 和 `Cancelled`（我们实测时编译器要求两个都覆盖，见下一节）。

## 实跑示例

### 1. 来自仓库的 `concurrency.blood`

复制到实验室项目直接跑：

```text
$ blood test conc_tests.blood --show-output
ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0
```

（两个用例：`all` 双分支、`race_ok` 全失败按源码顺序报错。）

### 2. 竞速、超时、线程池

```blood
namespace hello.conc

test "race picks the first answer and cancels the sibling" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}

test "a timeout stops slow work" {
    provide { std.tasks.Tasks.Deterministic } {
        let slow = try {
            with_timeout(std.time.millis(5)) {
                std.tasks.sleep(std.time.millis(50))?
                "late"
            }
            false
        } catch {
            std.tasks.Timeout {} => true,
            std.tasks.Cancelled {} => true,
        }
        assert slow
    }
}

test "par_map keeps order on a real pool" {
    provide { std.tasks.PoolTasks } {
        let xs: Vec<u64> = [1, 2, 3, 4, 5]
        let ys = std.tasks.par_map(xs, { x => x * x })
        assert ys == [1, 4, 9, 16, 25]
    }
}
```

```text
$ blood test conc_demo_tests.blood --show-output
query-v2 test scope=reaching
hello.conc.par_map keeps order on a real pool (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0
```

第一次写 `catch` 时我们只写了 `std.tasks.Timeout {} => true`，编译器拒绝：

```text
refused hello.conc.a timeout stops slow work: [check] rejected non_exhaustive_match: this `catch` does not cover every case of `std.tasks.Cancelled` — handle the remaining cases, or add `_ => ?` to pass them on (hello.conc.a timeout stops slow work) at conc_demo_tests.blood:15:20 (expr 3)
```

补上 `Cancelled` 臂后通过。这是 Blood 错误检查的实际价值：**`with_timeout` 的失败集合不只是 `Timeout`**。

### 3. 互斥锁、原子和通道

```blood
namespace hello.sync

test "mutex and atomic" {
    let m = std.sync.Mutex.new<u64>(0)
    m.with { mut v => v += 1 }
    assert m.with { v => v } == 1
    assert std.sync.Mutex.into_inner(move m) == 1
    let a = std.sync.Atomic.new<u64>(0)
    let _ = a.fetch_add(1, std.sync.Ordering.SeqCst)
    assert a.load(std.sync.Ordering.SeqCst) == 1
}

test "producer and consumer meet on a channel" {
    provide { std.tasks.Tasks.Deterministic } {
        let ch = std.sync.Channel.new<u64>(1)
        scope {
            let p = fork {
                let r = ch.send(42)
                match r {
                    .Ok(()) => 1u64,
                    .Err(_) => 0u64,
                }
            }
            let r = try { ch.recv()? }
            let _ = std.tasks.Task.join_ok(move p)
            std.sync.Channel.release(move ch)
            let got = match r {
                .Ok(v) => v,
                .Err(_) => 0u64,
            }
            assert got == 42
        }
    }
}
```

```text
$ blood test sync_demo_tests.blood --show-output
query-v2 test scope=reaching
hello.sync.mutex and atomic (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0
```

上面这段代码为了满足线性检查，写得有点「绕」：`ch.recv()?` 的 `?` 不能在 `fork` 分支里提前返回（否则 `p` 和 `ch` 没被消费），而且 `Result` 不支持 `??`（`??` 只给 `Option` / 失败）。这些限制在前两条踩坑里都有编译器提示。

第（十一）篇还会看到仓库里 `examples/easyracer`（15 个 EasyRacer 结构化并发场景，跑在 `PoolTasks` + `pkg/http` 上）和 `examples/llm-gateway`（有 1,024 条流并发回环自测的流式 LLM 反向代理）。

## 两条踩坑记录

### 1. 线性锁必须消费

```text
[access] rejected linear_not_consumed: linear value `m` must be consumed before scope exit (hello:hello.sync.mutex and atomic) at sync_demo_tests.blood:6:12 (expr 14)
 --> sync_demo_tests.blood:6:12
  |
6 |     assert m.with { v => v } == 1
 at sync_demo_tests.blood:4:13 (expr 1): `m` bound here
 --> sync_demo_tests.blood:4:13
  |
4 |     let m = std.sync.Mutex.new<u64>(0)
  hint: consume `m` on every exit path (e.g. `close(move m)` or return it)
```

`Mutex` 是线性的；`m.with` 只借用它。要离开作用域，必须 `Mutex.into_inner(move m)`、返回出去，或用该类型自己的 `close`/`release`。同样的检查会落在 `Task`、`Channel`、`Fd` 上。

### 2. `?` 不能从并发分支提前返回

```text
refused hello.sync.producer and consumer meet on a channel: [check] rejected jump_out_of_defer: `?` returns early, and it cannot leave a concurrent arm: it runs as its own task (hello.sync.producer and consumer meet on a channel) at sync_demo_tests.blood:17:17 (expr 9)
  --> sync_demo_tests.blood:17:17
   |
17 |                 ch.send(42)?
```

`fork { ... }` 的体是一个独立任务，`?` 的语义是「提前返回这个任务」——但分支里没有统一的失败出口，所以被拒。改成匹配 `Result` 再返回即可。

另外，作用域里如果写了 `let p = fork { ... }`，后面又用了可能提前返回的 `?`（比如 `ch.recv()?`），线性检查会要求你在**每条退出路径**消费 `p`：

```text
[access] rejected linear_not_consumed: linear value `p` must be consumed before scope exit (hello:hello.sync.producer and consumer meet on a channel) at sync_demo_tests.blood:24:23 (expr 18)
  hint: consume `p` on every exit path (e.g. `close(move p)` or return it)
```

解决的顺序是：先把可能失败的接收结果存成 `Result`（`try { ch.recv()? }` 或 `ch.try_recv()`），再 `join` 任务、`release` 通道，最后才处理错误或断言。

## 一张图总结

```mermaid
sequenceDiagram
    participant Main as main · scope
    participant A as 任务 A sleep 40ms
    participant B as 任务 B sleep 10ms
    Main->>A: fork
    Main->>B: fork
    B-->>Main: 返回 replica
    Main->>A: 取消并等待结束
    Note over Main: race 取 B 的结果，A 被取消并 join
    Main->>Main: 作用域退出前 join 所有任务
```

把这一篇压成几条规则：

- 任务代码写 `needs { std.tasks.Tasks }`；根上 `provide { PoolTasks }` 或测试里 `Deterministic`。
- `scope` 管生命周期，`fork` 返回线性 `Task`；`join` / `join_ok` / `cancel` 三选一，每条路径都要消费。
- 竞速用 `race` / `race_ok`，等全部用 `all`，限时用 `with_timeout`；catch 覆盖 `Timeout` 和 `Cancelled`。
- 并行 map 用 `par_map` / `par_map_dynamic`；共享状态用 `Atomic`、`Mutex`、`Shared`、`Channel`，别裸共享可变数据。
- 取消不是「扔掉不管」：它会叫醒等待者，并由作用域 join 到任务真正退出。

下一篇离开并发，看看标准库的数据类型：`str`、`Bytes`、`Vec`、`Map` 和 JSON 的实测行为——[（七）标准库](07-stdlib-data-and-text.md)。
