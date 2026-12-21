# （十七）Rattle 面向对象：没有继承，怎么多态

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（17/17）。示例默认用 Rust 方言（`#![dialect(Rust)]`）。

C++ 的面向对象像**家族继承**：基类是父亲，派生类是儿子，孙子改一改爷爷的虚函数。Rattle（和 Rust 一样）**没有继承**——它把「对象」拆成两块：struct 装数据，trait 管接口。

这篇讲 Rattle 的面向对象：struct 加 `impl` 是对象，trait 是接口，`dyn` 是动态多态；没有继承，复用靠 trait 默认方法、组合和泛型。

## 目录

- [生活比喻：插座和电器](#生活比喻插座和电器)
- [对象：struct 加 impl](#对象struct-加-impl)
- [封装：pub 与模块](#封装pub-与模块)
- [接口：trait](#接口trait)
- [多态：泛型与 dyn](#多态泛型与-dyn)
- [没有继承，怎么复用](#没有继承怎么复用)
- [运算符重载：实现 core 的 trait](#运算符重载实现-core-的-trait)
- [trait 定律与 named impls](#trait-定律与-named-impls)
- [析构：Drop 与所有权](#析构drop-与所有权)
- [三方对照](#三方对照)
- [常见坑](#常见坑)
- [收尾](#收尾)

## 生活比喻：插座和电器

Rattle 的 trait 像**插座标准**，`dyn Shape` 是一个**万能插座**：任何 struct 只要「插头对得上」（实现了 `Shape`），就能插进去。

- 你不用关心它是什么，只关心它能做什么；
- 想让一个新类型插上电，不用改插座——给它写一个 `impl Shape for ...` 就行；
- 插座可以带「默认电路」（trait 的默认方法），也可以只规定插孔样子（只有签名的方法）；
- 继承像「父子血脉」：儿子自动带父亲的基因。Rattle 没有这条线，要复用就组合、写 trait 默认方法、或者用泛型。

## 对象：struct 加 impl

在 Rattle 里，「对象」由两块拼成：**struct 装数据，`impl` 装方法**。拿着 `shapes` 示例：

```rattle
struct Circle {
    radius: f64,
}

struct Rectangle {
    width: f64,
    height: f64,
}

struct Triangle(f64, f64, f64);
```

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

- **`&self`**：只读借用（`area(&self)` 不改 `self`）；
- **`&mut self`**：可变借用（`split_off(&mut self)` 会改）；
- **`self`**：拿走所有权（`add(self, other: Fraction)`）。

方法写在 `impl` 块里。构造函数用**关联函数**（没有 `self` 的函数）——`Circle { radius: 2.5 }` 是结构体字面量，`Fraction::new(...)` 是 `impl` 里的关联函数（来自 `fraction_arithmetic` 示例）：

```rattle
impl Fraction {
    fn new(num: i64, den: i64) -> Self { ... }
}
```

和 C++ 的成员函数不同，Rattle 没有 `this` 指针的隐式魔法：`self` 就是第一个参数，`&self`、`&mut self`、`self` 三种写法把「怎么借」写在签名里。

## 封装：pub 与模块

- `struct` 的字段、`impl` 的方法，加 `pub` 才对模块外可见；不加 `pub` 只在当前模块里能访问。
- 模块用 `mod name { ... }` 定义，`use path::name;` 把名字引进来。`todo` 示例里：

```rattle
mod todo {
    pub enum Priority { ... }
    pub struct List { ... }
}

use todo::{Command, List, Priority};
```

- 把「内部的字段」留在模块里，只暴露方法——这就是 Rattle 的封装：**不是 `private` 关键字，而是「默认不 pub，加 pub 才出去」**。

## 接口：trait

`trait` 定义「一类类型共有的方法」，相当于 C++ 的纯虚基类 / Java 的 interface。`shapes` 示例：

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
- **带函数体的方法**（`describe`）是**默认方法**，实现者可以直接用，也可以覆盖；
- 实现 trait 就是 `impl Shape for Circle { ... }`——可以为 `Circle`、`Rectangle`、`Triangle` 各写一份。

trait 还可以有：

- **supertrait**（trait 的 trait）：`pub trait Shape: Clone { ... }`——要求实现 `Shape` 的类型也实现 `Clone`（`tests/programs/shapes` 示例）；
- **关联类型**：`impl Iterator for Collatz { type Item = u64; ... }`（`sequences` 示例）；`impl Add for Fraction { type Output = Fraction; ... }`（`fraction_arithmetic` 示例）；
- **`Self`**：方法签名里代表「实现这个 trait 的类型」——比如 `fn children(&self) -> Vec<Self>;`；
- **关联函数**：`fn new()` 这种没有 self 的方法，用 `Type::new()` 调用。

## 多态：泛型与 dyn

**泛型是静态多态**：一次写好，每个满足约束的类型都能用（`search_tree` 示例）：

```rattle
impl<T: Ord> Tree<T> {
    fn insert(&mut self, value: T) -> bool { ... }
}
```

**`dyn` 是动态多态**：同一个变量里放不同的类型、调同一个方法（`shapes` 示例）：

```mermaid
flowchart LR
    T["trait Shape<br/>name / area / perimeter"] --> C["impl Shape for Circle"]
    T --> R["impl Shape for Rectangle"]
    T --> Tr["impl Shape for Triangle"]
    C --> D["Box&lt;dyn Shape&gt;<br/>或 &amp;dyn Shape"]
    R --> D
    Tr --> D
```

```rattle
let mut shapes: Vec<Box<dyn Shape>> = vec![
    Box::new(Circle { radius: 2.5 }),
    Box::new(Rectangle { width: 3.0, height: 7.5 }),
    Box::new(Triangle(5.0, 5.0, 6.0)),
];

for shape in &shapes {
    println!("{}", shape.describe());
}
```

也可以借成 `&dyn Shape`（`tests/programs/shapes` 示例）：

```rattle
pub fn twin_sides(shape: &dyn Shape) -> u8 {
    let sides = {
        let twin = shape.clone();
        twin.sides()
    };
    sides
}
```

Rattle 自己的两条规则：

- **`dyn Trait` 不是类型**：`&dyn Trait`、`Box<dyn Trait>` 是两个字长的库结构体（第 8 篇「每个类型都有大小」）。
- **纯 Rattle 里，`dyn` 要能离开作用域，得有 `Drop`**：写 `Box<dyn Shape + Drop>`；Rust 方言里类型默认可以 drop，所以示例里直接写 `Box<dyn Shape>`。

泛型和 `dyn` 怎么选？要性能 / 内联 / 泛型算法，用泛型；要「一个容器里放不同种类的东西」、接口边界清晰，用 `dyn`。Rattle 的泛型还有自己的特点——默认「只编译一次」，类型大小和方法在运行时传进去。

## 没有继承，怎么复用

Rattle 没有 `class` 继承，也不打算有。原来靠继承做的事，各有替代：

| 想做的事 | C++ 的做法 | Rattle 的做法 |
|---|---|---|
| 统一的接口 | 抽象基类 + 纯虚函数 | `trait` |
| 复用默认行为 | 基类的普通方法 | trait 的**默认方法** |
| 「是 一种」关系 | 公有继承 | supertrait 约束 / 实现 trait |
| 「有 一个」关系 | 成员变量 | **组合**：struct 里放另一个 struct |
| 多种实现共用代码 | 模板 / 基类 | 泛型 + `impl` |

例子：`todo` 示例的 `List` 不是继承自某个基类，而是**包含**一个 `Vec<Task>`：

```rattle
pub struct List {
    tasks: Vec<Task>,
}
```

「List 有一堆 Task」是组合（has-a）；「List 实现了某个 trait」是另一回事。**优先组合，不靠继承**——这条 Rust 社区的老建议，在 Rattle 里是语法层面的强制。

## 运算符重载：实现 core 的 trait

`+`、`*`、`==` 这些运算符在 Rattle 里也是 trait。`fraction_arithmetic` 示例给分数实现 `Add` 和 `Mul`：

```rattle
use std::ops::{Add, Mul};

#[derive(Debug, Clone, Copy, PartialEq)]
struct Fraction {
    num: i64,
    den: i64,
}

impl Add for Fraction {
    type Output = Fraction;

    fn add(self, other: Fraction) -> Fraction {
        Fraction::new(self.num * other.den + other.num * self.den, self.den * other.den)
    }
}

impl Mul for Fraction {
    type Output = Fraction;

    fn mul(self, other: Fraction) -> Fraction {
        Fraction::new(self.num * other.num, self.den * other.den)
    }
}
```

`fmt::Display` 也是 trait——实现了就能 `{}` 打印：

```rattle
impl fmt::Display for Fraction {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        if self.den == 1 {
            write!(f, "{}", self.num)
        } else {
            write!(f, "{}/{}", self.num, self.den)
        }
    }
}
```

`core::ops` 里有一整套运算符 trait：`Add`、`Sub`、`Mul`、`Div`、`Rem`、`Neg`、`Index`、`Deref`、`DerefMut`、`Drop` 等。`core/src/ops.rt` 开头有一句提醒：**运算符的 trait 没有前置条件**——整数的实现在溢出时会 panic，浮点的实现可能给出 NaN。

## trait 定律与 named impls

两个 Rattle 特有的点：

- **trait 定律**：手写 `PartialEq` 或 `Ord` 的 `impl` 必须**证明自己守定律**——比如序的传递性。规格写在 `specs/Impls.antt`，证明写在 `proofs/Impls.antt`（GUIDE）。所以「看起来像相等」不够，得证。
- **named impls**：同一个类型可以**用不同的方式实现同一个 trait**——`impl Ord for Point as ByX`（GUIDE）：

```rattle
pub impl PartialOrd for Point as ByX { .. }
pub impl Ord for Point as ByX { .. }
pub impl<T: Key> Key for T as Reversed { .. }
```

同一个 `Point` 可以同时有「按 x 排序」和「按 y 排序」两个序——调用时写 `ByX::cmp` 或 `<ByX as Ord>::cmp` 选一个。这是 Rattle 比 Rust 多出来的一步（`tests/programs/orders/README.md`）。

## 析构：Drop 与所有权

- Rust 方言里，类型离开作用域自动 drop；**纯 Rattle 里，类型默认是线性的**，要自动 drop 就 `#[derive(Drop)]`（第 8 篇）。
- 想自己写析构函数，实现 `Drop`：

```rattle
impl Drop for Noisy {
    fn drop(&mut self);
}
```

（`tests/programs/allowing` 示例；带函数体就写 `fn drop(&mut self) { ... }`。）

- 有析构函数的类型不能有线性字段；析构函数跑完，编译器再 drop 每个字段。
- 也就是说：Rattle 的「对象」和所有权是绑死的——**谁拥有对象，谁负责它的析构**；和 C++ 的「拷贝一份对象，析构两次」不是一回事。

## 三方对照

| 概念 | C++ | Rust | Rattle |
|---|---|---|---|
| 数据 + 方法 | `class` | `struct` + `impl` | `struct` + `impl` |
| 接口 | 抽象基类 | `trait` | `trait` |
| 继承 | 有 | 没有 | 没有 |
| 动态多态 | 虚函数 + 指针 / 引用 | `dyn Trait` + `Box` / `&` | `dyn Trait` + `Box` / `&` |
| 静态多态 | 模板 | 泛型 | 泛型（默认只编译一次） |
| 运算符重载 | `operator+` | 实现 `std::ops` 的 trait | 实现 `core::ops` 的 trait |
| 析构 | 析构函数 | `Drop` | `Drop`（但类型默认线性） |
| 可见性 | `public` / `private` | `pub` | `pub` |

## 常见坑

- **想 `class Derived : Base`**：Rattle 没有继承。拆成 trait + 组合。
- **纯 Rattle 里 `Box<dyn Trait>` 报「不能离开作用域」**：加 `+ Drop`，写 `Box<dyn Shape + Drop>`。
- **`impl` 块放错约束**：`impl<T: Ord> Tree<T>` 的方法要比较；放进 `impl<T> Tree<T>` 编译不过。
- **`&self` 改不了东西**：要改就 `&mut self`，调用方也得是 `let mut`。
- **手写的 `PartialEq` / `Ord` 没证定律**：trait laws 是证明义务，不是一句注释。
- **`dyn` 不是类型**：函数参数写 `&dyn Shape` 或 `Box<dyn Shape>`，不能直接写 `dyn Shape`。
- **同名方法来自不同 trait**：用完全限定写法（`<ByX as Ord>::cmp`）把实现选清楚。

## 收尾

Rattle 的面向对象可以压成一句话：**struct 管数据，trait 管接口，`dyn` 管动态多态，组合代替继承**。没有类、没有虚函数表式的继承层次——换来的是更小的概念集合和更直的关系：一个类型能做什么，看它实现了哪些 trait 就够了。

---

**相关文章**

- [（三）Rattle 基础语法：结构体、枚举与模式匹配](03-basics-structs-enums.md)
- [（八）类型系统：Rattle 和 Rust 的七处不同](08-types-and-rust-habits.md)
- [（九）unsafe 与汇编：逃生门也上锁](09-unsafe-asm-and-handwritten-proofs.md)
- [系列索引](index.md)
