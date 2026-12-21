# （三）Rattle 基础语法：结构体、枚举与模式匹配，把数据装进类型

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（3/17）· 基础语法。示例默认用 Rust 方言（`#![dialect(Rust)]`）。

光有标量和数组还不够。真实程序里，数据总是「几个值绑在一起」（结构体），或者「几种情况之一」（枚举）。把它们装进类型，再用模式匹配拆开——这是 Rust 系语言最顺手的部分，Rattle 原样继承。

这篇讲结构体、枚举、`impl` 方法、`derive`、trait 和泛型。和 Rust 最大的不同只有一条：**Rattle 的类型默认是线性的**，想自动 drop 得自己写 `#[derive(Drop)]`。

## 目录

- [结构体：把字段装进一个盒子](#结构体把字段装进一个盒子)
- [tuple 结构体与单元结构体](#tuple-结构体与单元结构体)
- [方法：impl 块](#方法impl-块)
- [derive：Debug、Clone、Copy 与 Drop](#derivedebugclonecopy-与-drop)
- [枚举：每个变体带不同的数据](#枚举每个变体带不同的数据)
- [match 的更多写法](#match-的更多写法)
- [Option 与 Result](#option-与-result)
- [trait：共享的形状](#trait共享的形状)
- [泛型：类型参数与约束](#泛型类型参数与约束)
- [模块、use 与可见性](#模块use-与可见性)
- [一张图总结](#一张图总结)
- [常见坑](#常见坑)
- [收尾](#收尾)

## 结构体：把字段装进一个盒子

结构体（`struct`）把几个有名字的字段绑在一起（来自 `word_frequency` 示例）：

```rattle
#[derive(Debug)]
struct WordCount {
    word: String,
    count: usize,
}
```

另一个（来自 `todo` 示例）：

```rattle
struct Task {
    title: String,
    priority: Priority,
    done: bool,
}
```

**构造**用结构体字面量——字段名和值成对写（来自 `word_frequency` 示例）：

```rattle
counts.push(WordCount {
    word: word.clone(),
    count: 1,
});
```

**读字段**用点号：`entry.count`；改字段：`entry.count += 1`（都要在可变绑定上）。

字段的简写：变量名和字段名相同时，可以直接写 `word, count`（来自 `exprc` 示例的 `Node { value, children: Vec::new() }`）。

## tuple 结构体与单元结构体

**tuple 结构体**——字段没有名字，只有顺序（来自 `shapes` 示例）：

```rattle
struct Triangle(f64, f64, f64);
```

用 `.0`、`.1`、`.2` 访问。另一个（`steps` 示例）：

```rattle
struct Last(u8);
```

**单元结构体**——没有字段，只用来占个类型（来自 `text` 示例）：

```rattle
#[derive(Drop)]
struct Nowhere;
```

## 方法：impl 块

用 `impl` 给类型加方法（来自 `todo` 示例）：

```rattle
impl List {
    pub fn new() -> Self {
        Self { tasks: Vec::new() }
    }

    pub fn apply(&mut self, command: Command) -> Result<(), &'static str> {
        ...
    }
}
```

三种 `self`：

| 写法 | 含义 |
|---|---|
| `fn area(&self) -> f64` | 只读借用 |
| `fn apply(&mut self, ...)` | 可变借用 |
| `fn eval(self, ...)` | 拿走所有权（调用后这个值不能再用） |

没有 `self` 的关联函数（构造函数）用 `Type::name()` 调用：`List::new()`、`Student::parse(line)`、`Node::new(1)`。`Self` 就是「当前这个类型」——`List::new` 返回 `Self`，也就是 `List`。

（来自 `grades` 示例）

```rattle
impl Student {
    fn parse(line: &str) -> Option<Student> { ... }
    fn average(&self) -> f64 { ... }
    fn grade(&self) -> Grade { ... }
}
```

## derive：Debug、Clone、Copy 与 Drop

`#[derive(...)]` 让编译器自动实现这些 trait（来自 `todo` 示例）：

```rattle
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum Priority {
    Low,
    Normal,
    Urgent,
}
```

- `Debug`：能用 `{:?}` 打印；
- `Clone` / `Copy`：能复制；
- `PartialEq` / `Eq`：能 `==` 比较；`PartialOrd` / `Ord`：能 `>`、`<`、排序。
- **`Drop`：这是 Rattle 和 Rust 最大的不同。** Rust 里类型默认就有 drop；Rattle 的类型**默认是线性的**——值必须恰好被消耗一次，离开作用域是错误。想让它离开作用域时被自动 drop，就写 `#[derive(Drop)]`：

```rattle
#[derive(Drop)]
struct Pause {
    is_over: bool,
}
```

`exprc` 的 `Expr` 就故意没有 `Drop`——注释说「It has no `Drop`, since a derived one would recurse. Use it up, or give it to `free`.」。线性类型的完整规则（线性 / `Drop` / `Copy` 三种）在系列[（八）类型系统](08-types-and-rust-habits.md)。

## 枚举：每个变体带不同的数据

最简单的枚举只有名字（来自 `grades` 示例）：

```rattle
enum Grade {
    A,
    B,
    C,
    F,
}
```

每个变体可以带数据——**单元变体**、**tuple 变体**、**struct 变体**（来自 `todo` 示例）：

```rattle
pub enum Command {
    Add { title: String, priority: Priority },
    Finish(usize),
    Rename(usize, String),
    ClearDone,
}
```

递归的枚举用 `Box` 把子节点放到堆上（来自 `exprc` 示例）：

```rattle
#[derive(Clone, Copy)]
pub enum BinOp {
    Add,
    Sub,
    Mul,
    And,
    Or,
    Xor,
}

pub enum Expr {
    Const(i64),
    Un(UnOp, Box<Expr>),
    Bin(BinOp, Box<Expr>, Box<Expr>),
}
```

构造变体就是写路径：`Grade::A`、`Command::Finish(0)`、`Command::Rename(1, "buy rye flour".to_string())`、`Expr::Const(7)`。

## match 的更多写法

枚举最常见的用法是 `match`（来自 `todo` 示例）：

```rattle
match command {
    Command::Add { title, priority } => {
        ...
    }
    Command::Finish(index) => {
        ...
    }
    Command::Rename(index, title) => {
        ...
    }
    Command::ClearDone => self.tasks.retain(|t| !t.done),
}
```

几个要点：

- **变体的模式长得和构造一样**：tuple 变体写 `Command::Finish(index)`，struct 变体写 `Command::Add { title, priority }`。
- **模式里的名字是绑定**：`index`、`title` 直接成为局部变量。
- **嵌套模式**：`Some(Student { name, scores }) => ...` 可以一直拆下去。
- **`_` 忽略**；`..` 忽略剩下的字段（`Some(Student { name, .. })`）。
- **`if` 守卫**：`n if n % 2 == 0 => ...`。
- **`if let` 只拆一种**：`if let Err(why) = list.apply(command) { ... }`。

## Option 与 Result

标准库的两个枚举就在前奏里（不用 `use`）：

```rattle
enum Option<T> {
    Some(T),
    None,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

- `Option<T>`：值「可能有，可能没有」。`if let Some(x) = ... { ... }`、`match ... { Some(x) => ..., None => ... }`。
- `Result<T, E>`：操作「成功或失败」。`?` 把 `Err` 提前返回（见[（二）条件、循环与函数](02-basics-control-flow.md)）。
- 常见方法：`is_some()`、`is_none()`、`map(...)`、`ok()`；`Result` 有 `ok()`、`unwrap()`、`expect(...)`（后两个在纯 Rattle 里要 unconfined 才能打印错误，而且会 panic）。
- 例子（来自 `grades` 示例）：`rest.split(',').filter_map(|s| s.trim().parse().ok()).collect()`——`parse()` 返回 `Result`，`.ok()` 变成 `Option`，`filter_map` 把 `None` 丢掉。

## trait：共享的形状

`trait` 定义「一类类型共有的方法」（来自 `shapes` 示例）：

```rattle
trait Shape {
    fn name(&self) -> &str;
    fn area(&self) -> f64;
    fn perimeter(&self) -> f64;

    fn describe(&self) -> String {
        format!("{:<10} area {:>7.2}  perimeter {:>6.2}", self.name(), self.area(), self.perimeter())
    }
}
```

- 只有签名的方法（`name`、`area`、`perimeter`）由实现者写；
- 带函数体的方法（`describe`）是**默认方法**，实现者可以覆盖。
- 实现 trait（来自 `shapes` 示例）：

```rattle
impl Shape for Circle {
    fn name(&self) -> &str {
        "circle"
    }
    fn area(&self) -> f64 {
        PI * self.radius.powi(2)
    }
    fn perimeter(&self) -> f64 {
        2.0 * PI * self.radius
    }
}
```

`impl Trait for Type` 和「固有 `impl Type`」分开写：前者是「这个类型实现了那个 trait」，后者是「这个类型自己的方法」。

## 泛型：类型参数与约束

结构体和 `impl` 都能带类型参数（来自 `search_tree` 示例）：

```rattle
struct Node<T> {
    value: T,
    left: Option<Box<Node<T>>>,
    right: Option<Box<Node<T>>>,
}

struct Tree<T> {
    root: Option<Box<Node<T>>>,
    len: usize,
}

impl<T> Node<T> {
    fn height(&self) -> usize { ... }
    fn walk<'a>(&'a self, out: &mut Vec<&'a T>) { ... }
}

impl<T: Ord> Tree<T> {
    fn new() -> Self {
        Tree { root: None, len: 0 }
    }

    fn insert(&mut self, value: T) -> bool { ... }
}
```

- `<T>` 是类型参数；`impl<T: Ord>` 里的 `T: Ord` 是**约束**——只有能比较大小的 `T` 才能用这些方法。
- 方法里还能有**生命周期**参数：`fn walk<'a>(&'a self, out: &mut Vec<&'a T>)` 表示「输出里引用的 `T` 和 `self` 活得一样久」。
- `impl` 块按约束拆开写：`impl<T> Node<T>` 里放不需要 `Ord` 的方法，`impl<T: Ord> Tree<T>` 里放需要比较的 `insert`。
- `fn collatz(start: u64) -> impl Iterator<Item = u64>` 是另一种常见写法：返回一个「实现了 Iterator 的类型」，具体类型先藏着。

**Rattle 的一个不同**：泛型代码默认「只编译一次」——类型大小和方法在运行时传进去（类似 Swift），也可以特化（像 Rust）。不管哪种，**一个泛型函数对每个满足约束的类型只验证一次**。类型太大、嵌套太深（默认上限 128）可能会 abort。细节在系列[（八）](08-types-and-rust-habits.md)。

## 模块、use 与可见性

- `mod name { ... }` 定义一个模块，里面的名字用 `path::name` 访问（来自 `todo` 示例）：

```rattle
mod todo {
    use std::fmt;
    pub enum Priority { ... }
    pub struct List { ... }
}

use todo::{Command, List, Priority};
```

- `use` 把名字引进当前作用域：`use std::cmp::Ordering;`、`use std::f64::consts::PI;`、`use std::io::{self, Write};`。
- `pub` 暴露给外部；不加 `pub` 的名字只在模块内部可见。
- 除了内联的 `mod name { ... }`，也可以用 `mod name;` 指向一个文件——Rattle 会找 `name.rt`、`name.rs` 或 `name/mod.rs`。

## 一张图总结

```mermaid
mindmap
  root((数据装进类型))
    结构体
      命名字段 struct
      tuple 结构体
      单元结构体
    枚举
      单元变体
      tuple 变体
      struct 变体
    共享行为
      impl 块
      trait 与默认方法
    泛型
      类型参数 T
      约束 T: Ord
      生命周期 'a
```

## 常见坑

- **忘了 `#[derive(Drop)]`**：纯 Rattle 里类型默认线性，离开作用域是错误。Rust 方言里不用。
- **`Some LIMIT` 里的 `LIMIT` 是新变量**：在条款（以及匹配）里，模式里的名字会**绑定新变量**，不是常量。要匹配常量得写对路径。
- **`match` 没覆盖全**：加 `_` 或一个绑定。
- **`impl` 块写错约束**：`impl<T> Tree<T> { fn insert... }` 会编译不过——`insert` 要比较大小，得在 `impl<T: Ord> Tree<T>` 里。
- **`&self` 改不了字段**：要改就写 `&mut self`，调用方的变量也得是 `let mut`。
- **递归枚举没有 `Box`**：`Expr::Bin(BinOp, Expr, Expr)` 是无限大小，要 `Box<Expr>`。

## 收尾

结构体是「一个盒子里装几个字段」，枚举是「几种情况之一」，`match` 把盒子拆开看，`impl` 和 trait 决定盒子能做什么，泛型让盒子能装任何东西。这四样加起来，就能给数据建模型了——接下来就是标准库：`Vec`、`String`、`Option` 和迭代器。

---

**相关文章**

- [（一）Rattle 基础语法：变量、类型与初始化](01-basics-types.md)
- [（二）Rattle 基础语法：条件、循环与函数](02-basics-control-flow.md)
- [（四）Rattle 基础语法：Vec、String、Option 与标准库入门](04-basics-std.md)
- [（八）类型系统：Rattle 和 Rust 的七处不同](08-types-and-rust-habits.md)
