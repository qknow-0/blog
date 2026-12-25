# （四）效果、错误与依赖注入：needs / fails / provide 是一套东西

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。代码、诊断、测试均在 macOS 27.3 / Apple Silicon 实跑。
> 系列：Blood 系列（4/14）· 效果、错误与服务。

厨房要接水和电才能开工（`needs`），一道菜可能炒糊（`fails`），餐厅负责把水电接通（`provide`）。在大多数语言里，这三件事分散在三处：依赖注入框架、异常类型、测试里的 mock。Blood 把它们收进同一个函数签名：

```blood
fn f(x: T) -> U needs { S } fails { E }
```

这一篇讲清楚三者怎么配合：`needs` 声明服务，`fails` 声明错误，`provide` 在根上把服务接起来；测试里直接把真实实现换成内存实现。还会覆盖 `?`、`??`、`try`/`catch`、`defer`/`errdefer`，以及「运行时合同」不是「证明」这件事。

## 目录

- [签名里的两行](#签名里的两行)
- [服务与层](#服务与层)
- [一个完整的服务例子](#一个完整的服务例子)
- [错误处理](#错误处理)
- [两条真实诊断](#两条真实诊断)
- [defer 与 errdefer](#defer-与-errdefer)
- [测试替身](#测试替身)
- [合同不是证明](#合同不是证明)
- [一张图总结](#一张图总结)

## 签名里的两行

```text
fn f(x: T) -> U needs { S } fails { E }
```

- **返回类型在最前面**，然后才是 `needs` / `fails`。写反了是 `callee_facts` 系列的拒绝。
- `needs { ... }`：函数体要用到哪些服务或 bundle。只能写服务/bundle，不能写层、值或函数（`effect_kind_mismatch`）。纯函数可以不写 `needs`——「纯」在签名里是可见的。
- `fails { ... }`：函数可能以哪些错误类型失败。错误类型必须是满足 `Discard` 的 struct/enum，否则 `invalid_error_type`。不在 `fails` 行里的 `fail` 是 `unhandled_failure`。
- 测试（`test "..."`）和 `main` 是根：它们不需要写 `fails` 行，`?` 的失败会直接让测试失败或让程序退出。
- `requires cond` 和 `ensures { r => cond }` 可以点在函数上——这是**运行时**合同，本节后面单讲。

`std.sys.Fs.read_text(path)` 的签名是 `-> str fails { std.sys.IoError, Malformed }`：它需要在某个 `needs { std.sys.Fs }` 的作用域里调用，可以以两种错误失败。编译器会把这两项一路检查到根。

## 服务与层

`service` 定义一组操作（接口）；`layer` 给出一个实现；`provide` 把层接进作用域。

```blood
service Greeter {
    fn greet(name: str) -> str
}

layer GreeterLive: Greeter {
    fn greet(name: str) -> str { "hello, $name" }
}
```

调用方只看到服务：

```blood
fn welcome() -> str needs { Greeter } {
    Greeter.greet("blood")
}
```

测试或 `main` 负责提供实现：

```blood
test "a layer answers a service" {
    provide { GreeterLive } {
        assert welcome() == "hello, blood"
    }
}
```

### 包装层

一个层可以依赖同一个服务，把它包起来：

```blood
layer GreeterShout: Greeter needs { Greeter } {
    fn greet(name: str) -> str { "${Greeter.greet(name)}!" }
}
```

```blood
test "wrapping layers stack" {
    provide { GreeterLive, GreeterShout } {
        assert welcome() == "hello, blood!"
    }
}
```

规则：

- **包装层从基础层向上叠**；`provide { S.Live, S.Auth, S.Log }` 里越靠右的包装层越靠近函数体。`provide` 自己会排序依赖，并在退出时按 LIFO 关掉有状态的层。
- `layer S.Wrap: S needs { S }` 只能捕获 `view` / `move` 的状态，不能捕获 `mut` 借用（`layer_captures_borrow`）。
- 层可以声明 `fails`，可以写 `let` 绑定步骤，可以注册 `defer` / `errdefer` 清理（要求一个直接的非泛型调用，且 `errdefer` 不能失败）。
- 服务操作可以收窄或省略 `fails`（实现比接口更「不会失败」是允许的）。
- `main` 不能自己构造会失败或带参数的层；`provide { std.sys.Host }` 是只给根用的懒加载宿主层。
- 不只在测试里：服务是开放的接口，纯代码库也可以写 `needs { MyService }`，任何包都可以写 `layer` 实现它。
- `bundle B = { A, C }` 可以把几个层打成一个组。

### 内置宿主服务

日常用到的宿主能力都是普通服务，所以测试能换：

| 服务 | 真实实现 | 测试实现 |
|---|---|---|
| 文件系统 `std.sys.Fs` | 走操作系统 | `std.sys.MemFs`、`std.sys.Fs.Empty` |
| 时钟 `std.sys.Clock` | `Clock.Live` | `Clock.Fixed`、`Clock.Test`（配 `Clock.TestControl` 推进） |
| 环境变量 `std.sys.Env` | 进程环境 | `Env.Test`（配 `Env.TestControl`）、`Env.Empty` |
| 标准输入输出 `std.sys.Stdio` | 终端 | `Stdio.Capture`、`Stdio.Null`、`Stdio.BrokenPipe`、`Stdio.Full` |
| 随机数 `std.sys.Random` | `Random.Live` | `Random.Fixed` |
| 子进程 `std.sys.Process` | 真实进程 | `Process.Test` |

`std.os.Libc` 是另一回事：它是原始 C 访问，需要 `ffi: Ffi {}`，不在 `std.sys.Host` 里（第（十三）篇）。

## 一个完整的服务例子

`effects_tests.blood` 同时验证了层、包装层、时钟和文件系统：

```blood
namespace hello.effects

service Greeter {
    fn greet(name: str) -> str
}

layer GreeterLive: Greeter {
    fn greet(name: str) -> str { "hello, $name" }
}

layer GreeterShout: Greeter needs { Greeter } {
    fn greet(name: str) -> str { "${Greeter.greet(name)}!" }
}

fn welcome() -> str needs { Greeter } {
    Greeter.greet("blood")
}

test "a layer answers a service" {
    provide { GreeterLive } {
        assert welcome() == "hello, blood"
    }
}

test "wrapping layers stack" {
    provide { GreeterLive, GreeterShout } {
        assert welcome() == "hello, blood!"
    }
}

test "clock and files are replaceable" {
    provide { std.sys.Clock.Fixed, std.sys.MemFs } {
        assert std.sys.Clock.now() == 0
        std.sys.Fs.write("/a.txt", b"hi")?
        assert std.sys.Fs.read_text("/a.txt")? == "hi"
    }
}
```

实跑：

```text
$ blood test effects_tests.blood --show-output
query-v2 test scope=reaching
hello.effects.a layer answers a service (depth 0, Direct) native
  pass cases=1
()

hello.effects.clock and files are replaceable (depth 0, Direct) native
  pass cases=1
()

hello.effects.wrapping layers stack (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0
```

注意 `b"hi"` 是固定的字节数组字面量；`std.sys.Fs.write` 接受字节，`read_text` 再按 UTF-8 解码成 `str`。

## 错误处理

### 抛出与传播

```blood
@derive(Copy, Show) struct TooBig { n: u64 }

pub fn checked(n: u64) -> u64 fails { TooBig } {
    if n > 100 { fail TooBig { n } } else { n }
}
```

- `fail .NotFound`、`fail .Bad { code: 42 }`、`fail .Bad(42)`：当 `fails` 行里只有一个「形状对得上」的变体时，可以用 `.` 简写。
- `x?`：向上抛。规则稍微细：
  - 如果当前函数（或 `try` 块）返回 `Result<T, E>`，`?` 返回 `.Err(e)`；要求 `E` 一致。
  - 否则（函数签名写了 `fails { E }`、测试块、`try` 块）`?` 直接 raise `e`；`E` 必须是错误类型，不能是 `str`。
  - 对 `Option`，`?` 只在返回 `Option` 的函数里有效，否则返回 `.None`。
- `x ?? fallback`：给失败或 `.None` 一个默认值，右结合。注意它吞掉调用可能抛出的**所有**失败类型，不只是某一个（`smoke.blood` 的例子：`pick` 可能 `fail Big` 或 `fail Odd`，`pick(n) ?? 0` 两个都吞）。
- `try f()` 或 `try { ... }` 不带 `catch`：把一种错误类型转成 `Result<T, E>`。

### 捕获

```blood
let a = try { checked(x)? } catch { TooBig { .. } => 100 }
```

- `catch` 里的模式可以写枚举错误的一个变体，用 `|` 合并模式（甚至跨错误类型）。
- `catch` 必须覆盖 `fails` 里的每一种情况，或者最后用 `_ => ?`（继续抛）/ `_ => v`（兜底）。漏了会 `non_exhaustive_match` 或 `unreachable_catch_arm`。
- 丢掉的兜底分支（`_ => ()`、`_ => ""`）会触发 `SilentCatch` / `EmptyCatchSwallow` 警告。
- 守卫必须纯只读：不能赋值、修改、move、`defer`、`fail` 或调用 `needs` 服务，否则 `invalid_pattern_guard`。
- 最后一个 `e => ...` 臂捕获前面没接住的；如果它只剩一种错误类型，可以 `"$e"` 打印（需要 `Show`）；如果有多种错误类型，`e` 只能 `fail e` 再抛，所以要给每种类型单独的臂。
- `main` 返回 `()` 或 `u8` 退出码；没捕获的失败会打印 `blood failure:` 并退出 1。

### 一个可用的骨架

```blood
pub fn main() -> u8 needs { std.sys.Env, std.sys.Fs, std.sys.Stdio } {
    let path = std.sys.Env.var("SCORES") ?? "scores.csv"
    try {
        let text = std.sys.Fs.read_text(path)?
        std.sys.Stdio.write_out(text)?
        0
    } catch {
        std.sys.IoError { path: p, .. } => {
            std.sys.Stdio.eprintln("I/O error: $p")
            1
        },
        std.Malformed { .. } => 2,
    }
}
```

这段来自 `skills/blood/examples/top3.blood` 的主函数部分（去掉了具体业务）。

## 两条真实诊断

### `unhandled_failure`——`?` 了但没声明失败

```blood
pub fn leak_err(path: str) -> str needs { std.sys.Fs } {
    std.sys.Fs.read_text(path)?
}
```

```text
[check] rejected unhandled_failure: `std.sys.IoError` is not handled here — add `std.sys.IoError` to this function's `fails { ... }` clause (`fails { std.sys.IoError }` where it has none), or handle it with `try { ... } catch { std.sys.IoError { .. } => ... }` (hello.errs_unhandled.leak_err) at errs/unhandled.blood:4:5 (expr 0)
 --> errs/unhandled.blood:4:5
  |
4 |     std.sys.Fs.read_text(path)?
  hint: propagate it with `expr?` (adding `fails { std.sys.IoError }` to the signature), or handle it here: `try { expr? } catch { std.sys.IoError { .. } => ... }` (or `expr ?? fallback` for a default). Inside a `test "..." { ... }` block no `fails` row is needed: a `?` there fails the test with that error
error: 1 definition(s) refused
```

注意 `read_text` 实际有两个失败类型（`IoError` 和 `Malformed`）；编译器按级联顺序先报到第一个 `IoError`，修完再报下一个。

### `service_wiring`——用了服务但没声明 `needs`

```blood
pub fn read(path: str) -> str fails { std.sys.IoError, std.Malformed } {
    std.sys.Fs.read_text(path)?
}
```

```text
[check] rejected service_wiring: this call needs `std.sys.Fs`, which the enclosing definition does not hold — write `needs { std.sys.Fs }` on it, or provide it at the root (hello.errs_wiring.read) at errs/wiring.blood:4:5 (expr 1)
 --> errs/wiring.blood:4:5
  |
4 |     std.sys.Fs.read_text(path)?
  hint: add `needs { std.sys.Fs }` after the return type (`fn f(...) -> R needs { std.sys.Fs }`), or at `main` or `test` provide a layer (`provide { MyLayer } { ... }`) or an `extern service` directly
error: 1 definition(s) refused
```

这两条信息合起来就是 Blood 的效果系统：**你既要说出「可能怎么失败」，也要说出「凭什么做得到」**。

## defer 与 errdefer

```blood
fn write_line(path: str, line: str) -> () needs { std.sys.Fs } fails { std.sys.IoError } {
    let fd: std.os.Fd = std.sys.Fs.open(path, std.sys.OpenHow.Truncate)?
    defer std.sys.Fs.close_quiet(move fd)
    std.sys.Fs.write_all(fd, line)?
}
```

- `defer action` 在**结构化退出**时按逆序执行：正常结束、`return`、`?`、`fail`、`break`、`continue` 都算；trap 不算（trap 直接终止，不会跑用户的 `defer`）。
- `errdefer action` 只在失败路径执行；`errdefer` 不能失败。
- `defer ...?` 在正常退出时如果失败可以把正常退出变成失败；但已经有一个失败在展开时，先前的失败获胜。返回线性值时，如果清理可能失败，会取消转移（`linear_not_consumed`）——清理的失败要本地处理掉。
- `defer` 动作里不能跳出去（包括 `?` 提前返回），否则 `jump_out_of_defer`。
- 从 `skills/blood/examples/defer.blood` 复制来的测试验证了顺序：

```blood
priv fn deferred_log(mut log: Vec<u64>, should_fail: bool) fails { std.NotFound } {
    defer log.push(1)
    defer log.push(2)
    errdefer log.push(3)
    if should_fail { fail std.NotFound {} }
}

test "defer runs last in first out and errdefer runs only on failure" {
    let ok: Vec<u64> = []
    deferred_log(mut ok, false)?
    assert ok.len() == 2 && ok[0] == 2 && ok[1] == 1
    let bad: Vec<u64> = []
    let failed = try {
        deferred_log(mut bad, true)?
        false
    } catch {
        std.NotFound { .. } => true
    }
    assert failed
    assert bad.len() == 3 && bad[0] == 3 && bad[1] == 2 && bad[2] == 1
}
```

实跑输出：

```text
$ blood test defer_tests.blood memfs_tests.blood --show-output
query-v2 test scope=reaching
example.defer_demo.defer runs last in first out and errdefer runs only on failure (depth 0, Direct) native
  pass cases=1
()

example.defer_demo.write_line writes a file under MemFs (depth 0, Direct) native
  pass cases=1
()

example.memfs.files in memory (depth 0, Direct) native
  pass cases=1
()

example.memfs.fresh capture, clock, and env test layers (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=4 executed=4 passed=4 failed=0 skipped=0 refused=0
```

## 测试替身

`provide` 的另一个好处：**每个 `provide` 块拿到全新状态**。同一个测试里写两个 `provide { std.sys.Stdio.Capture, std.sys.Clock.Test, std.sys.Env.Test }`，第二个块看到的都是空的。

来自 `memfs.blood` 的真实用例：

```blood
test "fresh capture, clock, and env test layers" {
    provide { std.sys.Stdio.Capture, std.sys.Clock.Test, std.sys.Env.Test } {
        assert std.sys.Stdio.Capture.stdin_left() == 0
        assert std.sys.Stdio.Capture.stdout_text()? == ""
        std.sys.Stdio.Capture.feed_text("hello")
        std.sys.Stdio.write_out("hi")?
        assert std.sys.Stdio.Capture.stdin_left() == 5
        assert std.sys.Stdio.Capture.stdout_text()? == "hi"

        assert std.sys.Clock.Test.reading() == 0
        std.sys.Clock.Test.advance(std.time.nanos(5))
        assert std.sys.Clock.Test.reading() == 5
        assert std.sys.Clock.now() == 5

        assert std.sys.Env.var("MODE") is .None
        std.sys.Env.Test.set("MODE", "test")
        assert (std.sys.Env.var("MODE") ?? "") == "test"
        assert std.sys.Env.Test.var_count() == 1
    }
    provide { std.sys.Stdio.Capture, std.sys.Clock.Test, std.sys.Env.Test } {
        assert std.sys.Stdio.Capture.stdin_left() == 0
        assert std.sys.Stdio.Capture.stdout_text()? == ""
        assert std.sys.Clock.Test.reading() == 0
        assert std.sys.Env.Test.var_count() == 0
    }
}
```

常用替身：

- **`std.sys.MemFs`**：内存文件系统，支持 `open` / `read_at` / `read_some` / `stat_fd` / `size` / `close`；`write_all` 对只读模式报 `IoKind.Invalid`，对目录报 `IoKind.IsDir`。
- **`std.sys.Clock.Test` / `Clock.Fixed`**：前者可 `advance`，后者固定返回 0；`Clock.TestControl` 给并发场景。
- **`std.sys.Env.Test` / `Env.TestControl`、`Stdio.Capture` / `CaptureControl`**：有状态测试层，状态在 `provide` 里。
- **`std.r#test.TempDir`**（线性）：真需要真实文件系统时用，`TempDir.with_prefix("...")` → `t.path()` → `t.close(move t)`（或 `keep` 保留）。
- **`std.sys.Random.Fixed`**：让 `std.SecureMap` 之类的随机源可重复（第（七）篇有实测）。
- **`std.test.Asserts`**：自定义断言行为的服务层；普通测试里的 `assert` 走内建检查。

## 合同不是证明

签名的最后一块是 `requires` / `ensures`：

```blood
pub fn checked_step(n: u64) -> u64 requires n < 100 ensures { r => r >= n } {
    n + 1
}
```

- 违约会在**运行时** trap：`RequiresViolation`（怪调用方并指出调用点）、`EnsuresViolation`（怪被调函数；`fail` 时跳过）。
- 常量级别的无符号字面量违约可能在编译期被静态拒绝（`contract_violation_static`）。
- 它们还会喂给边界证明器（bounds prover）和 LLVM 优化器，用来消除冗余检查（第（十二）篇的 `--prove`）。
- **但 SECURITY.md 明说：`requires` 和 `ensures` 是运行时合同，不是证明。** 它们不支持 trait/impl、service/layer 和 intrinsic；拦截条件之外的行为要靠测试、`pkg/verify` 的模型检查或代码审查。第（五）篇会讲 `verify` 能证到什么程度、什么时候只是 `Bounded` / `Sampled`。

## 一张图总结

```mermaid
flowchart TD
    Body["fn welcome() needs { Greeter }"] -->|"调用 Greeter.greet"| S["Greeter 服务接口"]
    Root["main 或 test 的 provide"] --> L2["GreeterShout 包装层"]
    L2 -->|"needs Greeter"| L1["GreeterLive 基础层"]
    L1 --> S
    S -.->|"运行时调用落到最上层"| L2
    Root --> H["std.sys.MemFs / Clock.Fixed / Stdio.Capture"]
    H -->|"提供 std.sys.* 服务"| Body
```

把这一篇压成一张清单：

- 函数要碰外部世界，就在 `needs` 写服务；
- 函数可能失败，就在 `fails` 写错误类型；
- 根上（`main` / `test`）用 `provide` 接层；
- 测试里换替身，不改业务代码；
- 清理用 `defer`，只在失败时清理用 `errdefer`；
- `requires`/`ensures` 是运行时检查，不是形式化证明。

下一篇进入工具链：`blood test` 怎么选测试、属性测试怎么把失败输入缩到最小、`--replay` 怎么重放，以及 `blood map` / `show` / `lint` / `profile` / `bench` 怎么配合——[（五）测试与工具链](05-testing-and-tooling.md)。
