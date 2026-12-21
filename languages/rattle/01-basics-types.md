# （一）Rattle 基础语法：变量、类型与初始化，先把数据放进正确的盒子

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（1/17）· 基础语法。示例默认用 Rust 方言（`#![dialect(Rust)]`）；纯 Rattle 的差别见文末，以及[（八）类型系统](08-types-and-rust-habits.md)。

搬家的时候，你会先看物品大小再选盒子。衣服放收纳箱，书放纸箱，易碎品放带泡沫的箱子——盒子选错了，东西要么装不下，要么被压坏。

Rattle 是**静态类型语言**，语法和 Rust 几乎一样：每个变量在编译期就确定了类型，类型决定了它能装什么、能做哪些操作。区别在「装错盒子」的后果：在纯 Rattle 里，连 `a + b` 都要你证明不会溢出；在 Rust 方言里，溢出和越界退化成运行时 panic——先保住「能写」的体验。

这篇从最小的程序开始，把变量、类型、字面量、初始化、`const` 这些地基打牢。

## 目录

- [从最小的程序开始](#从最小的程序开始)
- [变量：let 与 mut](#变量let-与-mut)
- [类型标注与字面量](#类型标注与字面量)
- [标量类型](#标量类型)
- [复合类型](#复合类型)
- [字符串：&str 与 String](#字符串str-与-string)
- [const 与 static](#const-与-static)
- [类型转换：as](#类型转换as)
- [纯 Rattle 的两处不同](#纯-rattle-的两处不同)
- [一张图总结](#一张图总结)
- [入门检查清单](#入门检查清单)

## 从最小的程序开始

一个能用 Rust 方言跑起来的 Rattle 程序：

```rattle
#![dialect(Rust)]

fn main() {
    let answer = 6 * 7;
    println!("{answer}");
}
```

- `#![dialect(Rust)]` 写在文件最上面：这个 crate 按 Rust 的规矩来——溢出会 panic、下标越界会 panic、浮点可以是 NaN、类型不用 `derive` 也能被 drop（Rust 方言的细节见系列[（六）](06-contracts-and-rust-dialect.md)）。
- `fn main()` 是入口。
- `let` 绑定变量；`println!` 是宏，`{answer}` 里写变量名。

同一个程序，写成**纯 Rattle**（不用方言）要多一个标记：

```rattle
#[unconfined]
fn main() {
    println!("hello");
}
```

`println!` 是 IO，所以 `main` 要标 `#[unconfined]`——「这个函数可以退出、可以做任意 IO」。这是纯 Rattle 和方言的第一个差别：**方言给全 crate 默认开了 unconfined**，纯 Rattle 要自己写。

## 变量：let 与 mut

变量默认**不可变**，要改就写 `mut`：

```rattle
let limit = 10;          // 不可变
let mut count = 0;       // 可变
count += 1;
```

这和 Rust 一样。下面这些写法在仓库的测试里随处可见：

```rattle
let mut count = 0;
let mut buffer = [0; 4096];
let mut is_prime = vec![true; limit + 1];
```

**解构绑定**一次拆开一个值：

```rattle
let (name, rest) = line.split_once(':')?;
```

RHS 经 `?` 拆开后是一个元组，左边用同样的形状接住它。`?` 的用法见[（二）条件、循环与函数](02-basics-control-flow.md)。

## 类型标注与字面量

类型写在变量名后面，用冒号隔开：

```rattle
let n: u64 = 42;
let scores: Vec<u32> = Vec::new();
let bytes: &[u8] = b"hi";
```

Rust 方言里，大多数时候**不用写**类型标注——编译器能推出来。仓库里的例子：

```rattle
let words: Vec<String> = TEXT.split_whitespace().map(normalize).collect();
let letters: usize = words.iter().map(|w| w.len()).sum();
```

「集合装的是什么」这类信息推断不出来，所以要写 `Vec<String>`；`letters` 的 `usize` 也是同理。

字面量（和 Rust 相同）：

| 写法 | 例子 |
|---|---|
| 十进制整数 | `42`、`1_000` |
| 十六进制 | `0xff`、`0x67a9_20d7_b679_ac04` |
| 带后缀 | `21u8`、`1u8` |
| 浮点 | `1.5`、`2.0` |
| 布尔 | `true`、`false` |
| 字符 | `'x'`、`'€'` |
| 字符串 | `"hello"` |
| 字节 | `b'o'`、`b'\n'` |
| 字节串 | `b"hi"` |

没有后缀的数字由上下文推断。**在纯 Rattle 里，`as` 转换要证明「数装得下」；而方言里整数 `as` 截断、浮点转整数饱和**（见下文「类型转换」）。

## 标量类型

Rattle 的标量和 Rust 一一对应：

| 家族 | 类型 | 说明 |
|---|---|---|
| 无符号整数 | `u8`、`u16`、`u32`、`u64`、`u128`、`usize` | `usize` 是下标和长度的类型 |
| 有符号整数 | `i8`、`i16`、`i32`、`i64`、`i128`、`isize` | |
| 浮点 | `f32`、`f64` | 纯 Rattle 里算术要证明「不是 NaN」；方言里可以是 NaN |
| 布尔 | `bool` | `true` / `false` |
| 字符 | `char` | 单引号，Unicode 标量值 |
| 单元 | `()` | 「没有值」；`Ok(())` 里的就是它 |

两个和 Rust 有关的点：

- **`usize` 的宽度**：除非 crate 根写了 `#![targets("x86_64-linux")]`，否则 `usize` 要按 32 位也能成立——涉及 `usize` 的合同要同时满足 32 位；写了这一行才按 x86-64 的 64 位算。
- **浮点的 NaN**：纯 Rattle 里 `f32` / `f64` 的算术要证明「结果不是 NaN」；想允许 NaN，用 `std::num::MaybeNan<f64>`。Rust 方言里浮点可以是 NaN，所以 `1.0 / 0.0` 不会在编译期或运行期报错。

## 复合类型

| 类型 | 写法 | 例子 |
|---|---|---|
| 元组 | `(A, B)` | `let (left, right) = (a / 2, b / 2);` |
| 数组 | `[T; N]` | `let mut buffer = [0; 4096];`、`let xs = [1, 2, 3];` |
| 切片 | `&[T]` / `&mut [T]` | `fn write_all(mut bytes: &[u8]) -> ...` |
| 引用 | `&T` / `&mut T` | `bytes: &[u8]`、`reader: &mut String` |
| 向量 | `Vec<T>` | `let mut kept: Vec<u32> = Vec::new();` |
| 堆上箱子 | `Box<T>` | `Box::new(value)` |
| 可选值 | `Option<T>` | `Some(3)`、`None` |
| 结果 | `Result<T, E>` | `Ok(())`、`Err(e)` |

- **数组**长度固定、在栈上：`[0; 4096]` 是「4096 个 0」。数组的类型写作 `[T; N]`，在合同里被看成列表。
- **切片**是对一段连续数据的借用：`bytes: &[u8]`；长度要用 `.len()`，切一刀用 `split_at`（cat 示例里的 `bytes = bytes.split_at(written).1;`）。
- **`Vec<T>`** 是会扩容的数组，`Box<T>` 把值放到堆上。
- **`Option` / `Result`** 是标准库的两个枚举，`Some` / `None` / `Ok` / `Err` 都在前奏里，不用 `use`。

## 字符串：&str 与 String

字符串字面量是 `&str`（借用的文本）：

```rattle
let text = "hello\n";
```

可变的文本用 `String`：

```rattle
let mut text = String::new();
text.push('€');
let owned = String::from("@AZ[é");
let label = format!("#{}", n);
```

常用的方法（都在仓库的测试里出现过）：

| 方法 | 作用 |
|---|---|
| `String::new()` / `String::from("...")` | 造一个 `String` |
| `.push(c)` / `.push_str(s)` | 追加字符 / 文本 |
| `.as_str()` | 借成 `&str` |
| `.chars()` | 字符迭代器 |
| `.as_bytes()` | 字节切片 `&[u8]` |
| `.split_whitespace()`、`.split(',')`、`.split_once(':')` | 切分 |
| `.trim()` | 去掉首尾空白 |
| `.parse::<u32>()` | 解析成数字，返回 `Result` |
| `.to_string()`、`.to_lowercase()` | 转成 `String` |

`&str` 的很多方法（`to_string`、`to_lowercase`、`join` 等）来自前奏里的 trait——不用额外 `use`。

## const 与 static

**常量**用 `const`：编译期确定，没有地址，用一次抄一次。

```rattle
const INPUT: u32 = 0;
const OUTPUT: u32 = 1;
const NAME: &str = "rattle";
```

`cat` 示例就是拿 `INPUT`、`OUTPUT` 当文件描述符：

```rattle
const INPUT: u32 = 0;
const OUTPUT: u32 = 1;
```

**静态变量**用 `static`：有固定地址，整个程序一份。`static` 有，但 **`static mut` 没有**——想要可变状态，用 `Atomic*`、`Mutex` 或者 `thread_local!`。

有一个构建上的细节：`const` 或 `static` 如果调用了库里的 `const fn`（比如 `AtomicUsize::new(0)`、`size_of`），规则里要加 `const_eval = True`；用 `thread_local!` 也一样。

## 类型转换：as

两种语言里的 `as` 风险不同：

```rattle
let letters: usize = words.iter().map(|w| w.len()).sum();
let average = letters as f64 / words.len() as f64;
```

- **Rust 方言**：整数之间的转换截断，浮点转整数饱和——不会 panic。
- **纯 Rattle**：`n as u8` 是一条证明义务——你要证明「这个数装得下」。装不下？那就不该写 `as`。

`usize` 在纯 Rattle 里还多一层：没写 `#![targets("x86_64-linux")]` 时，目标要对 32 位的 `usize` 也成立。想要会失败的转换，标准库有 `TryFrom` / `TryInto`（前奏里）——失败返回 `Result`，不靠证明。

## 纯 Rattle 的两处不同

只写 Rust 方言的话，语法和 Rust 一样。切到纯 Rattle，两件事立刻感觉到：

1. **算子要证明**：`+`、`-`、`*`、`/`、`%`、`<<`、`>>`、下标 `a[i]`、切片 `&a[i..j]`、`as`、浮点算术——运行时不检查，全部变成证明义务。想回绕用 `wrapping_add`，想允许 NaN 用 `MaybeNan`。
2. **类型默认是线性的**：值必须恰好被消耗一次，离开作用域是错误。想有 Rust 那种「离开作用域自动 drop」，写 `#[derive(Drop)]`；想能复制，写 `#[derive(Copy)]`。

再加上前面说过的 `#[unconfined]`（做 IO 要标）。这三条展开在系列的[（八）类型系统](08-types-and-rust-habits.md)。

## 一张图总结

```mermaid
flowchart TD
    A["要一个值"] --> B{"大小、类型已知？"}
    B -->|"已知，长度固定"| C["数组 [T; N]<br/>或元组 (A, B)"]
    B -->|"长度可变"| D["Vec<T>"]
    B -->|"文本"| E["&str 借用 / String 拥有"]
    B -->|"可能没有值"| F["Option<T>"]
    B -->|"可能失败"| G["Result<T, E>"]
    D --> H["用 vec! 或 Vec::new() 初始化"]
    E --> I["字面量是 &str<br/>要改就 String::from"]
```

## 入门检查清单

| 场景 | 建议 |
|---|---|
| 普通变量 | `let`；要改才写 `mut` |
| 固定大小 | `[T; N]`（栈上） |
| 可变长列表 | `Vec<T>`，`vec![...]` 或 `Vec::new()` |
| 只读文本参数 | 用 `&str` |
| 要拼接 / 修改的文本 | `String` |
| 可能缺失的值 | `Option<T>`，别用魔法值 |
| 可能失败的操作 | `Result<T, E>` + `?` |
| 编译期常量 | `const` |
| 全局共享 | `static`（没有 `static mut`） |
| 整数转换 | 方言里 `as` 截断；纯 Rattle 里 `as` 要证明装得下 |
| 溢出 | 方言会 panic；纯 Rattle 用 `wrapping_*` 或证明 |

类型不是仪式，而是约束：**你选的类型越准确，能帮你抓到的错误就越多。** 入门阶段最重要的习惯不是背语法，而是看到每个变量时都能回答：它是什么类型、可变吗、在栈上还是堆上、什么时候被释放。

---

**相关文章**

- [（二）Rattle 基础语法：条件、循环与函数](02-basics-control-flow.md)
- [（三）Rattle 基础语法：结构体、枚举与模式匹配](03-basics-structs-enums.md)
- [（四）Rattle 基础语法：Vec、String、Option 与标准库入门](04-basics-std.md)
- [（六）契约与 Rust 方言](06-contracts-and-rust-dialect.md)
- [（八）类型系统：Rattle 和 Rust 的七处不同](08-types-and-rust-habits.md)
