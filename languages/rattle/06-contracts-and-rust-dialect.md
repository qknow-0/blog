# （六）契约与 Rust 方言：先签合同，再写代码

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（6/17）。

## 目录

- [不写合同也能过：Rust 方言](#不写合同也能过rust-方言)
- [生活比喻：合同的两面](#生活比喻合同的两面)
- [一个完整的契约：max](#一个完整的契约max)
- [契约的六个档](#契约的六个档)
- [契约里能写什么](#契约里能写什么)
- [一个 crate 的样子](#一个-crate-的样子)
- [怎么跑：dev、unproved 与增量](#怎么跑devunproved-与增量)
- [一个容易踩的坑：合同写弱了也能过](#一个容易踩的坑合同写弱了也能过)
- [本篇小结](#本篇小结)

## 不写合同也能过：Rust 方言

Rattle 有一个「Rust 方言」：模块加上 `#![dialect(Rust)]`（或者文件后缀直接叫 `.rs`），就按 Rust 的规矩来——

- 整数溢出、除以零、移位越界、下标越界都会 panic；
- 整数之间的转换截断，浮点转整数饱和；
- 浮点可以是 NaN；
- 类型不需要 `derive` 就可以被 drop。

方言下的代码，**不写合同也能证明内存安全**。GUIDE 里的例子：

```rattle
fn normalize(word: &str) -> String {
    word.chars()
        .filter(|c| c.is_alphabetic())
        .collect::<String>()
        .to_lowercase()
}
```

仓库说这个函数「没有任何合同、没有任何手写证明」就被证明安全了。

但这份证明只说明**安全**：程序仍然可能 panic、可能跑不完、可能打印错的东西。方言是普通 Rattle 的语法糖——借用检查、MIR、逻辑和后端都看不到它，它的程序拿到的是普通判定；和前端其他部分一样，**这层脱糖是可信的**（没被验证）。

几个边界：

- `.rs` 文件里**不能写合同**、ghost 代码和 `#![dialect(..)]`；要加合同，就把文件改名为 `.rt` 并写上 `#![dialect(Rust)]`。
- 作为 crate 根时，`.rs` 文件会让 crate 变成 unconfined（可以 IO）；但如果它在一个 confined 的根下面，就不能打印——因为 `.rs` 里写不了 `#[unconfined]`。
- 在 `.rs` 文件里，`ghost`、`requires`、`ensures`、`gen` 都只是普通名字。

方言适合「先让现有 Rust 代码过一遍证明」；要写合同，就回到纯 Rattle。

## 生活比喻：合同的两面

一份合同有两面：

- **`requires`** 是甲方要先满足的条件——「货到付款？先验货」；调用方必须证明它。
- **`ensures`** 是乙方给出的承诺——「如果我能返回，那结果一定满足……」。

合同上的字**不会在运行时执行**（AnTT 命题，never runs）。它只干两件事：给读代码的人看；给编译器生成「证明义务」。没有 `requires`，就没有调用方要交的作业；没有 `ensures`，就没有要证明的承诺。

还有一点和 Rust 的 `debug_assert!` 不同：`requires` 在 release 构建里也不会被检查，**它在任何构建里都不检查**。

## 一个完整的契约：max

GUIDE 里的 `max`：

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

- `ensures` 里是 AnTT 命题，`result` 是返回值，`specs` 是 crate 自己的 `specs/` 目录导出的 AnTT 库。
- `specs.larger` 定义在 `specs/Lib.antt`：

```antt
from Prim.Native.Nat use ℕ
from native.Bool use ltb
from std.Bool use cond

abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

第一行说 `larger` 接受两个自然数（`ℕ`）并返回一个；第二行是函数体，读作「若 `x < y` 则 `y` 否则 `x`」。`abbrev` 让证明能透过名字看到定义。

- `#[total]` 表示「不 panic，且会结束」——所以才配得上 `ensures`。

条款里用的是**数学值**：`u8` 是自然数，`Vec` 是列表。用 `≡` 写相等、`×` 写「且」、`⊎` 写「或」、`→` 写「推出」；有符号整数是 `ℤ`，写法是 `x <ℤ pos 100`。

## 契约的六个档

函数可以带的东西，从弱到强：

| 语法 | 含义 |
|---|---|
| 无契约 | 没有未定义行为；除了通过参数或静态变量之外不做 IO；但可能 panic，也可能永不返回 |
| `requires { P }` | 每个被验证的调用方都要证明 `P`；运行时不检查 |
| `ensures { Q }` | 函数返回时 `Q` 成立 |
| `#[never_panics]` | 函数不 panic |
| `#[total]` | 不 panic；且在没有线程被饿死的前提下一定结束。系统调用可能阻塞，所以 total 代码不做 IO |
| `#[unconfined]` | 函数可以退出，也可以做任意 IO，例如 `println!` |

- crate 级别可以用 `#![total]` 或 `#![never_panics]` 给默认值；`#[partial]` 把某个函数从 `#![total]` 里挑出来。
- 用了 `println!` 的 `main` 必须是 unconfined，于是它既不能是 total，也不能有 `ensures`。

## 契约里能写什么

条款（clause）的 `{ ... }` 里是一句 AnTT 命题。它能看到这些名字：

| 名字 | 是什么 |
|---|---|
| 参数 | 每个参数用原名字 |
| `result` | 只在 `ensures` 里：返回值 |
| `specs` | crate 自己的 AnTT 库，来自 `specs/` 目录 |
| `types` | 编译器为你的类型和常量生成的 AnTT 定义，比如 `types.LIMIT` |
| 前奏 | 数字、列表、逻辑的常用定义 |
| 更多 | 用 `ghost { from .. use .. };` 引入 |

条款里不能调用 Rattle 函数——所以 `specs/` 就是「给合同写词汇表」的地方。

引用的值怎么在条款里出现，GUIDE 给了一张表：

| 代码里 | 条款里 |
|---|---|
| `x: &T` | `x.now` |
| `x: &mut T` | `x.old` 和 `x.new`（借用结束时的值） |

所以 `Vec::push` 的合同可以写成「新向量 = 旧向量末尾追加一个 `value`」：

```rattle
pub fn push(&mut self, value: T)
    ensures { self.new ≡ self.old ++ [ value ] }
```

这份合同还有两个「做不到」：

- 合同**管不了栈溢出**——任何调用都可能耗尽栈；
- 只有一条特殊的限制能排除堆溢出。

合同还可以描述 IO、锁和取消——GUIDE 指向了 `tests/programs/cat`、`tests/programs/counter`、`tests/programs/cancel` 三个例子。

## 一个 crate 的样子

一个 crate 把代码、规格和证明放在不同目录：

| 路径 | 放什么 |
|---|---|
| `src/` | 代码和合同，`.rt` 文件（没有合同的代码也可以用 `.rs`） |
| `specs/` | 合同用到的定义，AnTT 写 |
| `proofs/` | 证明，AnTT 写 |
| `lemmas/` | 别的 crate 可以 import 的证明 |
| `BUILD.bazel` | 一条 `rattle_library` 或 `rattle_binary` 规则 |

```starlark
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "program",
    deps = ["@rattle//library/std"],
)
```

- crate 的名字就是 Bazel 规则的 `name`；根是 `src/main.rt` 或 `src/lib.rt`。
- 想要「只对这一种目标成立」，在 crate 根写 `#![targets("x86_64-linux")]`；不写的话，目标还要对 32 位的 `usize` 成立。
- 默认是 dev 构建；规则里 `o3 = True` 才是 release 构建。`whole_program = True` 会把整个程序的 crate 当一个整体来优化。
- 规则里 `proved = False` 会跳过自己和依赖的证明——之后什么都不保证，而且验证过的 crate 不能依赖它。
- 标准库就挂在 `@rattle//library/std`；其他规则属性（`axioms`、`logic`、`threads` 等）在 REFERENCE.md 里。
- 一个 crate 要承诺什么，读它的合同、`specs/` 和它们 import 的 `lemmas/` 就够了：`proofs/` 不用读，AnTT 会检查。

```mermaid
flowchart LR
    SRC["src/*.rt<br/>代码 + 合同"] --> MIR["MIR"]
    MIR --> PO["证明义务"]
    SPECS["specs/*.antt<br/>合同用到的定义"] --> PO
    PO --> PROOFS["proofs/*.antt<br/>证明"]
    PROOFS --> ANTT["AnTT 检查"]
    ANTT -->|"全部通过"| OK["构建通过"]
    MIR --> BE["后端"] --> EXE["可执行文件"]
```

## 怎么跑：dev、unproved 与增量

- 每次编辑后，普通构建都会把整个 crate 重新验证一遍。想快一点，用 `bazel run //PACKAGE:NAME.dev`：只重查变了的部分，`-- --only PREFIX` 再缩到某几个函数。**`.dev` 不给判定**，最终还得靠普通构建。
- `rattle build --unproved` 完全跳过证明，不需要 Bazel；`--incremental` 会保持运行、每次回车只重编受影响的部分，`--watch` 在文件变化时重编。
- 仓库明说：**unproved 构建什么都不保证，连安全代码都可能损坏内存**。
- 一个通过的验证构建通常什么都不打印；有公理（axiom）时才会打印公理的名字和类型。
- `#[test]` 函数也被当作普通函数验证——每次构建都会验，除非规则里的 `unproved_tests` 把它排除。
- 想从源码装编译器，得先跑 `./bootstrap.sh`（4–6 小时）——这是第 12 篇的内容。

## 一个容易踩的坑：合同写弱了也能过

**一份太弱的合同也能被证明**。比如你写「返回值 ≤ 100」，函数体其实只会返回 0——证明通过，但这不是你想要的规格。

仓库给的自检办法是：把结果和状态的各种情况都覆盖到，然后**故意把函数体改坏，确认构建会拒绝它**。

还有一个更隐蔽的坑：条款里的模式变量会**绑定新变量**。比如 `Some LIMIT` 里的 `LIMIT` 是新模式变量，匹配任何 `Some`，不是你想的那个常量——要写 `result ≡ Some types.LIMIT`。第 14 篇会讲这一串「会误导人的合同」。

## 本篇小结

- Rust 方言（`#![dialect(Rust)]` 或 `.rs`）能不加合同地证明安全，但只管安全，不管对不对。
- 合同两面：`requires`（调用方证明）和 `ensures`（函数承诺）；合同不会在运行时执行。
- 合同的六个档：无契约 → `requires` → `ensures` → `#[never_panics]` → `#[total]` → `#[unconfined]`。
- `&T` 在条款里是 `.now`，`&mut T` 是 `.old` / `.new`。
- crate 分 `src/`、`specs/`、`proofs/`、`lemmas/`、`BUILD.bazel`；`o3 = True` 是 release。
- `.dev` 只重查变化、不给判定；`--unproved` 什么都不保证。
- 合同写弱了也能过——覆盖所有情况，再故意改坏函数体确认构建会拒绝。

下一篇：[（七）证明怎么写：目标、已知事实与循环不变量](07-proofs-goals-and-invariants.md)。
