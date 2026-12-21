# （八）类型系统：Rattle 和 Rust 的七处不同

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（8/17）。差异条目来自 GUIDE.md 的「The language」与 REFERENCE.md。

## 目录

- [生活比喻：餐盘、一次性筷子和押金](#生活比喻餐盘一次性筷子和押金)
- [1. 算子也要证明](#1-算子也要证明)
- [2. 类型默认是线性的](#2-类型默认是线性的)
- [3. panic 直接终止](#3-panic-直接终止)
- [4. 泛型默认只编译一次](#4-泛型默认只编译一次)
- [5. 每个类型都有大小](#5-每个类型都有大小)
- [6. 线程与锁的层级](#6-线程与锁的层级)
- [7. pinning 与 async](#7-pinning-与-async)
- [SIMD 与其它](#simd-与其它)
- [Rust 习惯在这里会失效](#rust-习惯在这里会失效)
- [本篇小结](#本篇小结)

## 生活比喻：餐盘、一次性筷子和押金

Rattle 的每个值都归一个主人，可以借给很多读者（`&`）或一个写者（`&mut`）——这一层和 Rust 一样。不同在「用完之后」：

- **线性类型（默认）** 像食堂的餐盘：**拿了就得还回来**（被消耗掉一次），随手放桌上（离开作用域）是错误。
- **`Drop` 类型** 像吃完有人收走的餐盘：可以离开作用域，编译器替你 drop，还能配一个自己的析构函数。
- **`Copy` 类型** 像一次性筷子：可以随便复制，没有析构函数。

```mermaid
mindmap
  root((类型离开作用域时))
    线性 默认
      必须恰好消耗一次
      离开作用域是错误
    Drop
      仿射 像多数 Rust 类型
      编译器 drop 可配析构函数
    Copy
      可以复制
      没有析构函数
```

Rust 里几乎所有的类型都是「有人收走」的（都有 drop glue）；Rattle 反过来，**默认是食堂餐盘**，想要「有人收走」得自己写 `#[derive(Drop)]`。

## 1. 算子也要证明

Rattle **不在运行时检查**溢出和越界。每一个算子都变成一条证明义务：

| 你写的 | 你要证 |
|---|---|
| `a + b`、`a - b`、`a * b`、`-a` | 不溢出 |
| `a / b`、`a % b` | `b` 不为零，且商不溢出 |
| `a << n`、`a >> n` | `n` 不为负，且小于 `a` 的位数 |
| `a[i]` | `i` 在界内 |
| `&a[i..j]` | 范围在界内；字符串还要落在字符边界 |
| `n as u8` | 这个数装得下（`usize` 可能是 32 位，除非 crate 写了 `#![targets("x86_64-linux")]`） |
| `f32` / `f64` 的算术 | 结果不是 NaN |

- 想要回绕，用 `wrapping_add` 这类方法；想允许 NaN，用 `std::num::MaybeNan<f64>`。
- 只有**算子和 `f64::sqrt`** 带「不是 NaN」这条义务——`mul_add`、`hypot` 照样能产出 NaN，验证过的程序也不例外。
- 浮点参数本身就可能是 NaN，所以默认策略连 `a * 2.0` 都证不出来（除非有前提）。

这和 Rust 的 debug 构建（溢出 panic）也不是一回事：Rattle 在**任何构建**里都不检查，它让你证明。

## 2. 类型默认是线性的

Rattle 有三种类型，区别在值离开作用域时发生什么：

- **线性（默认）**：值必须被**恰好消耗一次**；让它离开作用域是错误。
- **`Drop`**：仿射（affine）类型，像多数 Rust 类型，可以离开作用域，编译器 drop 它（可以跑你自己的析构函数）。
- **`Copy`**：也可以离开作用域，还可以用 `memcpy` 随便复制；没有析构函数。

类型参数也默认是线性的——所以泛型代码里 drop 一个 `T`，要写 `T: Drop` 约束。自己的类型想用 Rust 的默认行为：

```rattle
#[derive(Drop)]
struct Pause {
    is_over: bool,
}
```

- 可以用「给所有字段起名字」的模式消耗一个线性值；`_` 字段在该值本该离开作用域时被 drop。
- 线性不等于禁止泄漏：安全代码仍可以把值留在 static 或 `Rc` 环里。
- 析构函数是 `fn drop(&mut self) { .. }`。编译器在跑完析构函数之后 drop 每一个字段；**有线性字段的类型不能实现 `Drop`**。
- `match` 只有在每个分支都拿走线性字段时，才能消耗一个线性枚举——包括 panic 的分支（写 `Some(_rest) => unreachable!()`）。`for` 循环会 drop 迭代器，所以线性元素要用 `while let`。

## 3. panic 直接终止

- 没有栈展开（unwinding）：panic 直接让进程死于 `SIGILL`，**一个析构函数都不跑**。
- 大多数库的 panic 会往 stderr 打一句话；`panic!`、`assert!` 一般只在 Rust 方言的 crate 里打印。
- 栈溢出什么也不打，直接 `SIGTRAP`。

所以「panic 时清理资源」这套 RAII 习惯，在 Rattle 里不成立。

## 4. 泛型默认只编译一次

Rattle 的泛型可以像 Swift 那样**只编译一次**，把类型大小和方法在运行时传进去；也可以像 Rust 那样为具体类型特化——**单态化只是优化，不是必须的**。不管哪种，函数对于每一个满足约束的类型都只验证一次。

代价在运行时：

- 通用代码在运行时给类型布局，**类型太大、包含自己、嵌套太深都会 abort**。
- 嵌套深度的默认上限是 128，可用 `--//bazel:max_type_depth` 改。
- 可执行文件为「类型表」预留 256 MiB 地址空间（规则里的 `table_space` 可调）；表从不释放，填满就 abort——验证过的程序也一样。

## 5. 每个类型都有大小

`str`、`[T]`、`dyn Trait` 在 Rattle 里**不是类型**。`&[T]` 和 `Box<dyn Trait>` 是两个字长的库结构体；泛型项只有显式支持这种参数，才接受它们。

这和 Rust 的 `?Sized`、`str`、`[T]` 作为类型的世界观不同——Rattle 用「指针结构体」把它们都收进两字长的世界里。

## 6. 线程与锁的层级

- 普通 `Mutex` 不需要证明，**可能死锁**。
- `Mutex<T, Leveled>` 给每把锁一个数字层级（ghost 参数，`with_level` 传入）；你要证明：锁按从高到低的层级获取，并且每个守卫都被 drop 或解锁。
- 只有 `main` 是 `#[total]` 的程序才被证明**无死锁**。这样的 main 不能读写，唯一的输出是退出码。
- 和 Rust 不一样：`lock()` 和 `join()` 不用 `unwrap()`。
- `JoinHandle` 被 drop 会 detach 线程；`Relaxed` 原子操作按 acquire 或 release 处理。

## 7. pinning 与 async

- **pinning 是语言的一部分**：future 通过 `&pin mut` 引用轮询；被 pin 的值的字段如果标了 `pin`，也是 pinned。
- `Pin<&mut T>` 和 `Pin<Box<T>>` 是 `&pin mut T` 和 `PinBox<T>` 的别名。
- `async` 块可以有和 `async fn` 相同的条款；`async` 闭包更受限：还不能写条款，也不能借出捕获。

## SIMD 与其它

- `Simd<T, N>` 有 `N` 条 lane，`N` 是 2 的幂、最大 64。**它的算子不需要证明**：整数回绕、移位按位宽取模、浮点 lane 可以变 NaN。条款把向量看成 lane 的列表，每条合同说单条 lane 发生什么；比较产生 `Mask`。
- **trait laws**：手写 `PartialEq`、`Ord` 要实现并证明自己的定律（比如序的传递性）。
- **named impls**：同一个类型可以按不同方式实现同一个 trait（`impl Ord for Point as ByX`）。
- **闭包合同**：闭包也有合同；调用 `F: Fn(u8)` 要证明它的 `requires`。只想接受「随时可调用」的闭包，加 `F: Unconditional`。
- `unsafe`、`asm fn`、按路径跟踪借用的借用检查器——第 9 篇讲。
- **缺的东西**：没有 `static mut`、`union`、`repr(packed)`、枚举上的 `repr(C)`、`asm!`、`core::arch`、`include_bytes!`；没有过程宏、build script、包管理器。

## Rust 习惯在这里会失效

`skills/rattle/SKILL.md` 专门列了一节「Rust habits that fail」：

- 结构体、枚举、类型参数、闭包参数、`dyn` 想离开作用域，必须是 `Drop` 或 `Copy`：写 `#[derive(Drop)]`、`T: Drop`、`impl Fn(u8) + Drop`、`Box<dyn S + Drop>`。
- `+`、`[i]`、`as`、浮点算子都是目标，运行时不检查。
- 迭代器链、捕获 `&mut` 的闭包、`dyn`、`Cell`、match guard 不好证；用 `for` 循环、泛型、`&mut`、朴素的 `match` 分支。
- 原始指针要手写证明（第 9 篇）；能选的话，用下标、`split_at_mut`、`Simd`、`std::slot` 或库里的集合。
- `impl` 不能加条款；把条款放在 trait 的 `ghost` 成员上。
- `println!` 需要 `#[unconfined]`，那 `main` 就什么都承诺不了。
- 条款的模式里的名字会**绑定新变量**：`Some LIMIT ↦ ..` 匹配任何 `Some`，要写 `result ≡ Some types.LIMIT`。

## 本篇小结

- 算子（加减乘除、移位、下标、切片、`as`、浮点）都变成证明义务，运行时不检查。
- 类型默认线性：必须恰好消耗一次；`Drop` 才有 Rust 式的自动 drop；`Copy` 才能复制。
- panic 不展开栈，直接 `SIGILL`；栈溢出 `SIGTRAP`。
- 泛型「默认只编译一次」，运行时布局类型；嵌套深度默认上限 128。
- `str`、`[T]`、`dyn Trait` 不是类型；`&[T]`、`Box<dyn Trait>` 是两字长结构体。
- `Mutex<T, Leveled>` 才有层级证明；只有 `main` 是 `#[total]` 才能证明无死锁。
- pinning 和 async 是语言的一部分；`Simd<T, N>` 的算子不需要证明。
- 下一篇：`unsafe`、原始指针和汇编的「逃生门」怎么上锁。

下一篇：[（九）unsafe 与汇编：逃生门也上锁](09-unsafe-asm-and-handwritten-proofs.md)。
