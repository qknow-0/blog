# （二）基础语法与类型：没有 import、没有 lifetime，先把数据装对盒子

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。示例在 macOS 27.3 / Apple Silicon 上 `blood test` 实跑。
> 系列：Blood 系列（2/14）· 基础语法与类型。

去一家新餐厅，菜单上最要紧的不是菜名有多少，而是三件事：档口在哪、菜装什么盘、点什么配什么。写 Blood 也差不多——`namespace` 是档口，类型是盘子，函数签名和模式匹配决定什么配什么。

这一篇覆盖 Blood 写日常代码要用到的全部基础语法：文件与命名空间、变量与类型、结构体、枚举、模式匹配、控制流、函数、泛型、trait、闭包、字符串和可见性。所有例子都来自一个能跑的 `basics.blood` + `basics_tests.blood`，文末给出完整代码和实跑结果。

## 目录

- [从最小的程序开始](#从最小的程序开始)
- [文件、包与命名空间](#文件包与命名空间)
- [变量与类型](#变量与类型)
- [结构体](#结构体)
- [枚举与模式匹配](#枚举与模式匹配)
- [控制流](#控制流)
- [函数、方法与泛型](#函数方法与泛型)
- [trait 与 impl](#trait-与-impl)
- [闭包](#闭包)
- [字符串](#字符串)
- [可见性](#可见性)
- [完整示例](#完整示例)
- [常见拒绝与陷阱](#常见拒绝与陷阱)
- [一张图总结](#一张图总结)

## 从最小的程序开始

`blood new hello` 生成的 `main.blood`：

```blood
namespace hello

pub fn greet() -> str {
    "hello from hello\n"
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    std.sys.Stdio.write_out(greet())?
}

test "greets" {
    assert greet() == "hello from hello\n"
}
```

逐行看：

- `namespace hello`：这个文件属于哪个命名空间。**没有 `import`**——要用别处的公开定义，直接写完整路径，例如 `std.sys.Stdio.write_out`。
- `pub fn greet() -> str { ... }`：最后一个表达式就是返回值，不需要 `return`（也可以提前 `return`）。
- `needs { std.sys.Stdio }` 和 `fails { std.sys.IoError }`：这个函数需要什么服务、可能以什么错误失败。`write_out(...)` 后面的 `?` 把 `IoError` 向上抛。
- `test "greets" { ... }`：测试块。测试里可以直接用 `?`，失败会算作测试失败，不必在 `test` 上写 `fails`。

运行：

```text
$ blood test
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

## 文件、包与命名空间

一个 `.blood` 文件属于一个**包**（由 `package.blood` 定义），文件里写 `namespace`：

- `namespace a.b` 从这一行生效，到下一个 `namespace` 或文件结尾。
- 没有 import。用 `p.thing` 的完整路径；只有带 `@prelude` 的名字可以裸写，例如 `Vec`、`Option`、`Result`、`Map`、`Set`、`Ordering`、`NotFound`、`Eq`、`Copy`、`Shared`、`Mutex`、`Atomic`。
- 注释只有 `//` 和 `///`。`/* */` 会被拒绝。`///` 写在定义上方就是文档注释。
- **一行一条语句**，末尾的 `;` 可以省略。
- 一个包里，公开名字必须唯一。`duplicate_definition` 会在 `blood load` 阶段拒绝，而不是等到运行时。

```blood
namespace shop.cart

/// 一行商品。
pub struct Line {
    sku: str
    qty: u64 = 1
}

@derive(Copy, Eq)
pub enum Status {
    Open
    Paid { at: u64 }
}

const MAX_LINES: u64 = 100

pub fn add(a: u64, b: u64) -> u64 { a + b }

/// 第一个参数是类型本身 → 方法，写成 `line.total()`。
pub fn Line.total(l: Line) -> u64 { l.qty * 3 }
```

上面这段来自语言参考里的例子，展示了几条固定写法：

- 结构体字段可以写默认值（`qty: u64 = 1`）。
- 枚举变体有单位、单字段带花括号、元组等形状。
- `pub fn Line.total(l: Line)` 是方法定义：函数名写成 `类型.方法名`，第一个参数是接收者。
- `@derive(Copy, Eq)` 由编译器生成 trait 实现，第（八）篇细讲。

## 变量与类型

### 用 `let` 绑定，默认就可变

Blood 没有 `let mut`；`let` 绑定的变量本身是可以修改的：

```blood
let n: u64 = 1
n += 1
assert n == 2
```

变量没有「不可变绑定」和「可变绑定」两种，而是把「能不能改」放在**调用点**上：函数参数默认是只读借用，要改就写 `mut`，要拿走就写 `move`。这个设计第（三）篇会展开。

### 类型清单

| 类别 | 类型 | 说明 |
|---|---|---|
| 整数 | `u8` `u16` `u32` `u64`、`i8` `i16` `i32` `i64` | 加减乘除溢出默认 trap；位宽转换用 `.to_u64()` 这类方法 |
| 浮点 | `f32`、`f64` | `-x`、`/`、`%` 可用 |
| 布尔 | `bool` | `&&`、`\|\|` 短路 |
| 文本 | `str` | UTF-8，拥有所有权；24 字节，≤23 字节内联 |
| 序列 | `[T]`、`[T; N]`、`Vec<T>` | 切片（借用）、定长数组、堆上可增长数组 |
| 可选与结果 | `Option<T>`、`Result<T, E>` | `.Some(x)` / `.None`、`.Ok(x)` / `.Err(e)` |
| 堆 | `Box<T>` | 独占一个堆值 |
| 组合 | `(A, B)`、`struct`、`enum` | 元组用 `.0` / `.1` 读取 |
| 借用 | `view T` | 只读视图；`[T]` 也是借用 |
| 数值向量 | `simd<u32, 4>` | 按 lane 运算，不可下标 |

字面量通常从「槽位」推出类型：返回类型、变量标注、字段类型或参数类型。槽位缺失时会报 `untyped_literal`：

```blood
pub fn one() -> u64 { Option.Some(1) ?? 0 }
```

```text
[check] rejected untyped_literal: the literal has no type from its slot: annotate the binding (`let n: u64 = 0`), suffix it (`1u64`), or type the field or parameter it fills (hello.errs_bad.one) at bad_tmp.blood:3:35 (expr 2)
```

修复方式三选一：`let n: u64 = 0`、`1u64`、给字段或参数补类型。注意这条错误本身已经给出了修改建议——Blood 的诊断通常带「怎么改」的提示，读诊断比读源码更快。

### 没有 `as` 转换

没有 `as` 或强制转换语法，要显式调用方法：

```blood
let x: i64 = 7
let y: u64 = x.to_u64()
```

整数转换**不会 trap**，装不下会回绕（比如 `(-4i64).to_u64()` 得到 `18446744073709551612`）；所以从负数转无符号前先 `std.num.max(n, 0)` 或 `std.num.clamp(n, 0, 255)`。浮点转换会停在类型上下限，NaN 变 0。

## 结构体

```blood
@derive(Copy, Eq, Show)
pub struct Point { x: i64, y: i64 = 0 }
```

- 字段可以声明默认值，构造时可以省略：`Point { x: 3 }` → `y` 是 0。
- 更新语法 `Point { x: p.x + dx, ..p }`：只写要改的字段，其余从 `p` 搬过去。
- 简写 `Row { next, n: 0 }` 会把同名局部变量填进字段。
- 结构体不能直接内联包含自己（会 `unsupported_type`）；递归结构要用 `Vec` / `Box`，枚举可以直接递归。
- 有 `Copy` 的类型赋值时是复制；其余类型默认是**亲和（affine）**——移动或 `.clone()`，没有隐藏的引用计数。

`@derive(Copy, Eq, Show)` 为 `Point` 生成相等比较和 `Show`（字符串插值会用到）。`==` 走 `std.Eq`，`< <= > >=` 走 `std.Ord`，这也是唯一可以重载的两个运算符；算术运算符不可重载。

## 枚举与模式匹配

```blood
@derive(Copy, Eq, Show)
pub enum Shape {
    Dot
    Circle { r: u64 }
    Rect { w: u64, h: u64 }
}
```

### 构造规则

| 形状 | 构造 | 匹配 |
|---|---|---|
| 单位变体 | `Shape.Dot` 或 `.Dot` | `.Dot` |
| 单字段命名变体 | `.Some(x)` / `Option.Some(x)` / `.Paid(ts)` | `.Some(x)` |
| 多字段命名变体 | `.Rect { w: 4, h: 3 }` | `.Rect { w, h }` |
| 元组变体 | `Shape.Pt(3, 4)` | `.Pt(x, y)` |

表达式里，类型已知时用 `.Variant(...)`，否则写完整枚举名；裸写 `Some(x)` / `Ok(x)` 会被拒（`unbound_name`）。在 `match`、`is`、`let ... else` 的模式位置，`.Some(v)`、`Option.Some(v)`、`Some(v)` 都可以。

### `match` 必须穷尽

```blood
pub fn area(s: Shape) -> u64 {
    match s {
        .Dot => 0
        .Circle(r) => 3 * r * r
        .Rect { w, h } => w * h
    }
}
```

`match` 是表达式，也可以带守卫：

```blood
pub fn classify(s: Shape) -> str {
    match s {
        .Circle(r) if r > 10 => "big circle"
        .Circle(_) => "circle"
        .Rect { w, h } if w == h => "square"
        .Rect { .. } => "rect"
        .Dot => "dot"
    }
}
```

守卫必须只读（不能赋值、修改、move、`fail` 或调用 `needs` 函数），否则 `invalid_pattern_guard`。

### `is` 与 `let ... else`

```blood
if s is .Circle(r) && r > 0 { ... }

let .Some(v) = xs.get_cloned(0) else { return 0 }
v
```

- `is` 绑定比 `??` 紧，所以写 `(a ?? .None) is .Some(_)`。
- `if x is .Some(v) && cond` 可以把 `is` 放 `&&` 左边，让 `v` 在 `cond` 和 true 分支都可用。
- `is` 不支持元组；匹配元组用 `match (a, b) { (.Some(x), .Some(y)) => ..., _ => ... }`。

## 控制流

### `if` 是表达式

```blood
let label = if s.published { "Published" } else { "Publish" }
```

条件链就是普通的 `else if`，没有特殊语法。

### `for` 与 `for ... else`

`for` 可以遍历范围、数组、切片、`Vec`、`std.Iter`。遍历 `Vec` 时可以选借用、可变、消费：

```blood
for i in 0..4 { }
for x in xs { }          // 借用
for x in mut xs { }      // 原地修改
for x in move xs { }     // 消费
```

`for ... else` 是「没找到时」的分支；`for` 里的 `break 值` 成为整个循环的值：

```blood
pub fn index_of(xs: [u64], want: u64) -> Option<u64> {
    for i in 0..xs.len() {
        if xs[i] == want { break .Some(i) }
    } else {
        .None
    }
}
```

### `loop` 与 `while`

带状态的 `loop` 用 `continue(...)` 把下一轮的状态传回去；每一条路都必须是 `continue` 或 `break` / `return`：

```blood
pub fn sum_to(n: u64) -> u64 {
    loop (i: u64 = 0, acc: u64 = 0) {
        if i > n { break acc } else { continue(i + 1, acc + i) }
    }
}
```

`while cond { }` 和 `while expr is Pattern { }` 也在。Blood **不保证尾调用优化**：想写常驻循环就用 `loop` + `continue`，别靠递归。

## 函数、方法与泛型

### 签名顺序是固定的

```text
fn 名字(参数) -> 返回类型 needs { 服务 } fails { 错误 }
```

返回类型在 `needs` / `fails` **前面**；这是 `callee_facts` 的一环，写反了会被拒。`requires cond` 和 `ensures { r => cond }` 可以写在函数上，它们是**运行时**合同（第（四）篇会讲）。

### 调用点的三种参数

| 参数写法 | 含义 |
|---|---|
| `x: T` | 只读借用（默认） |
| `mut x: T` | 独占借用，可以修改 |
| `move x: T` | 拿走所有权 |

函数签名和调用点都要写（点号接收者的 `mut` 是自动的）：

```blood
pub fn bump(mut n: u64) { n += 1 }

let n = 1
bump(mut n)
assert n == 2
```

### 方法是 `T.f`

```blood
pub fn Point.moved(p: Point, dx: i64) -> Point { Point { x: p.x + dx, ..p } }

let q = p.moved(5)
```

构造器约定是 `T.new`、`T.from_*`、`T.with_capacity`、`T.open`。方法只是普通函数，`p.moved(5)` 和 `Point.moved(p, 5)` 等价。

### 泛型

```blood
pub fn biggest<T: std.Ord + std.Copy>(move a: T, move b: T) -> T {
    match a.cmp(b) { .Less => b, _ => a }
}
```

- 类型参数从实参和期望类型推断；只有推不出来才显式写 `biggest<u64>(3, 9)`。
- 泛型函数默认要求 `T: Discard`（允许丢弃），要接收线性类型写 `T: ?Discard`。
- 泛型结构体/枚举上的 `@derive` 会为每个使用它的实例化写一份实现（语言参考里的 `Duo<T>` 例子）。

## trait 与 impl

```blood
pub trait Described {
    fn describe(s: Self) -> str
}

impl Described for Shape {
    fn describe(s: Self) -> str { "shape: ${classify(s)}" }
}
```

- trait 方法用 `Self` 指代实现它的类型。
- 运算符 trait 只有 `std.Eq` 和 `std.Ord`；`@derive` 可以写一份，也可以手写 `impl`。
- **不能**手写 `impl std.Clone`、`std.Copy`、`Discard`、`Storable`、`Portable`、`Shareable` 这些结构标记 trait——它们由类型的组成结构决定。
- 目前**没有 `dyn Trait`（trait object）、关联类型、泛型 trait 方法**。要多态，用 `enum`、泛型约束 `<T: Trait>`，或者 `service` + `layer`（第（四）篇）。

## 闭包

闭包是**二等**的：捕获外部变量的闭包必须直接传给调用，不能存进变量、字段或返回值。语法用花括号 + `=>`：

```blood
pub fn evens(move xs: Vec<u64>) -> Vec<u64> {
    xs.retain { x => x % 2 == 0 }
    xs
}
```

闭包类型写成 `A -> B`（只读借用，右结合）：

```blood
pub fn twice<T>(x: T, f: T -> T from { f }) -> T { f(f(x)) }
```

调用：

```blood
assert twice(2u64) { x => x * 3 } == 18
```

`from { f }` 是捕获说明：告诉编译器闭包可以读哪些外部变量（`twice` 把 `f` 透传）。几条固定规则：

- 作为参数直接写 `{ x => ... }`；末尾参数可以写成尾随闭包：`xs.filter { x => x.ok }`。
- 无参闭包写 `retry() { refresh() }` 或 `{ => refresh() }`；`{ refresh() }` 是普通块，不是闭包。
- 在 `if`、`while`、`match`、`for` 的头部放闭包要加括号：`if (xs.any { x => x > 0 }) { ... }`。
- 存入变量或字段的只能是 `fn(T) -> R`（无捕获的函数指针/闭包）；捕获变量的闭包不能存（`unsupported:closure`）。
- 闭包字面量不能自己声明 `fails` 集合，它从参数类型继承；传 `&mut` 风格的闭包时写 `{ mut x: T => ... }` 或 `{ move x: T => ... }`。

## 字符串

```blood
let name = "blood"
let text = "hello, $name (${1 + 2})"
let s = ""
s.push(" world")
```

- `$name` 插值单个变量；长一点的表达式写 `${...}`；`$$` 是字面美元符号；`r#"..."#` 是原始字符串，`"""` 是多行字符串。
- 插值要求类型实现 `Show`；`@derive(Show)` 打印枚举时会写 `Shape.Dot` 而不是 `Dot`。
- **不能用 `+` 拼接 `str`**，用 `s.push(t)`。
- `s.len()` 是字节数。切片 `s[a..b]` 切在 UTF-8 字符中间会 trap（`utf8_boundary`）；用 `.chars()` 迭代字符，`.floor_char_boundary(i)` 找安全边界，或者把外部字节收进 `std.bytes.Bytes` 再 `to_str()?`。
- `let tail: view str = s[a..b]` 可以避免分配；要把切片留作拥有值，用 `.to_owned()`（第（三）、（七）篇）。

## 可见性

- `pub` 导出定义和（`pub struct` 的）字段。
- `priv` 表示文件内、或同命名空间/包内的语义；`priv fn T.f` 只在本文件可用。
- 现状有个坑：语言参考说「今天解析器仍把裸定义当作公开」，所以**新写的内部辅助函数要显式写 `priv`**，不要留裸定义等未来收紧。
- 读另一个包的 `priv` 字段从 0.0.22 起会被拒（`sealed_field_read`）。

## 完整示例

`basics.blood`：

```blood
namespace hello.basics

@derive(Copy, Eq, Show)
pub struct Point { x: i64, y: i64 = 0 }

@derive(Copy, Eq, Show)
pub enum Shape {
    Dot
    Circle { r: u64 }
    Rect { w: u64, h: u64 }
}

pub fn area(s: Shape) -> u64 {
    match s {
        .Dot => 0
        .Circle(r) => 3 * r * r
        .Rect { w, h } => w * h
    }
}

pub fn classify(s: Shape) -> str {
    match s {
        .Circle(r) if r > 10 => "big circle"
        .Circle(_) => "circle"
        .Rect { w, h } if w == h => "square"
        .Rect { .. } => "rect"
        .Dot => "dot"
    }
}

pub fn sum_to(n: u64) -> u64 {
    loop (i: u64 = 0, acc: u64 = 0) {
        if i > n { break acc } else { continue(i + 1, acc + i) }
    }
}

pub fn index_of(xs: [u64], want: u64) -> Option<u64> {
    for i in 0..xs.len() {
        if xs[i] == want { break .Some(i) }
    } else {
        .None
    }
}

pub fn biggest<T: std.Ord + std.Copy>(move a: T, move b: T) -> T {
    match a.cmp(b) { .Less => b, _ => a }
}

pub fn evens(move xs: Vec<u64>) -> Vec<u64> {
    xs.retain { x => x % 2 == 0 }
    xs
}

pub fn twice<T>(x: T, f: T -> T from { f }) -> T { f(f(x)) }

pub fn Point.moved(p: Point, dx: i64) -> Point { Point { x: p.x + dx, ..p } }

pub trait Described {
    fn describe(s: Self) -> str
}

impl Described for Shape {
    fn describe(s: Self) -> str { "shape: ${classify(s)}" }
}
```

`basics_tests.blood`：

```blood
namespace hello.basics

test "struct defaults and update syntax" {
    let p = Point { x: 1, y: 2 }
    let q = p.moved(5)
    assert q == Point { x: 6, y: 2 }
    assert Point { x: 3 }.y == 0
}

test "enum variants and exhaustive match" {
    assert area(.Circle(2)) == 12
    assert classify(.Rect { w: 4, h: 4 }) == "square"
    assert classify(.Circle(20)) == "big circle"
    assert Shape.Dot.describe() == "shape: dot"
}

test "loops, option and for-else" {
    assert sum_to(4) == 10
    let xs: Vec<u64> = [3, 5, 7]
    assert index_of(xs, 7) == .Some(2)
    assert index_of(xs, 9) == .None
}

test "generics, closures and traits" {
    assert biggest<u64>(3, 9) == 9
    assert evens([1, 2, 3, 4]).len() == 2
    assert twice(2u64) { x => x * 3 } == 18
}
```

实跑输出：

```text
$ blood test basics_tests.blood --show-output
query-v2 test scope=reaching
hello.basics.enum variants and exhaustive match (depth 0, Direct) native
  pass cases=1
()

hello.basics.generics, closures and traits (depth 0, Direct) native
  pass cases=1
()

hello.basics.loops, option and for-else (depth 0, Direct) native
  pass cases=1
()

hello.basics.struct defaults and update syntax (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=4 executed=4 passed=4 failed=0 skipped=0 refused=0
```

注意 `blood test` 的输出里有 `(depth 0, Direct) native`：这两个字段是测试选择与执行引擎的信息（第（五）篇解释）。`query-v2 test scope=reaching` 说明它走的是查询驱动的测试计划。

## 常见拒绝与陷阱

| 你写的东西 | 会发生什么 | 怎么改 |
|---|---|---|
| `/* 注释 */` | `syntax_error` | 只用 `//`、`///` |
| `let mut x = 1` | 解析错误或多余关键字 | `let x = 1`，`let` 本来就可变 |
| `x as u64` | 不支持 | `x.to_u64()` |
| `Vec.new<T>()` 推不出类型 | `untyped_literal` / 类型错误 | 给绑定或槽位补类型：`let v: Vec<u64> = []` |
| `Some(1)` 裸写 | `unbound_name` | 类型已知写 `.Some(1)`，否则 `Option.Some(1)` |
| `s1 + s2` | 不支持 `+` on `str` | `s1.push(s2)` 或 `"$s1$s2"` |
| 在 `if` 头部直接写闭包 | 语法提示 | 加括号：`if (xs.any { x => x > 0 }) { ... }` |
| 裸定义的新辅助函数 | 目前当作公开 | 显式写 `priv` |
| `match` 漏分支 | `non_exhaustive_match` | 补分支或 `_ => ...` |
| 存捕获变量的闭包 | `second_class_closure` / `unsupported:closure` | 直接传给调用，或改成显式参数 |
| `if mut x is ...` | 不支持 | 先 match 或 `@derive` 后借用 |

还有一条：Blood 的 `region` 和 `recur` 是保留关键字；当标识符用要写 `r#region`。`callee_facts` 会级联报错——**修第一个**，后面的往往随之消失。

## 一张图总结

```mermaid
flowchart TD
    A["一个 .blood 文件"] --> B["namespace 声明"]
    B --> C["类型定义 struct / enum"]
    B --> D["函数 fn 签名为 参数 -> 返回 needs fails"]
    B --> E["测试 test 块"]
    C --> F["@derive 生成 Eq / Show / Json 等"]
    D --> G["pub 导出 / priv 隐藏"]
    D --> H["方法 T.f 第一个参数是接收者"]
    F --> I["模式匹配 match / if is / let else"]
    H --> J["调用点标记 mut / move"]
    I --> K["类型检查：穷尽、类型、所有权"]
```

下一篇把这图里的「所有权」那一格拆开：Blood 不写 lifetime，却要求你说清楚每个值是借、是改、还是搬——[（三）所有权与内存](03-ownership-and-memory.md)。
