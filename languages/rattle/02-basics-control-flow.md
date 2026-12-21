# （二）Rattle 基础语法：条件、循环与函数，把执行路径写清楚

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（2/17）· 基础语法。示例默认用 Rust 方言（`#![dialect(Rust)]`）。

城市道路有岔路口、环岛和单行道。程序也一样：`if` 是岔路口，`match` 是多岔路口，`for` / `while` 是环岛，函数则是一条可以反复走的固定路线。

语法本身不难，难的是**把路径写清楚**：什么条件下走哪条路、循环什么时候停、函数拿到的是副本还是原件、出错时怎么往上递。这篇把条件和循环讲透，再落到函数、闭包和 `?` 运算符上。

## 目录

- [if 与 else：岔路口](#if-与-else岔路口)
- [match：多岔路口](#match多岔路口)
- [if let 与 while let](#if-let-与-while-let)
- [三种循环](#三种循环)
- [函数](#函数)
- [问号运算符：把错误往上递](#问号运算符把错误往上递)
- [闭包](#闭包)
- [泛型与 trait 约束一瞥](#泛型与-trait-约束一瞥)
- [纯 Rattle 里，函数签名后多一段](#纯-rattle-里函数签名后多一段)
- [一张图：条件分支的形状](#一张图条件分支的形状)
- [常见坑](#常见坑)
- [收尾](#收尾)

## if 与 else：岔路口

`if` 是**表达式**——有值，可以赋给变量（来自 `todo` 示例）：

```rattle
let mark = if self.done { 'x' } else { ' ' };
```

条件是 `bool`；`else if` 可以连写：

```rattle
if score >= 90 {
    "A"
} else if score >= 80 {
    "B"
} else {
    "C"
}
```

两个分支的类型必须相同（上面都是 `&str`）；没有 `else` 的 `if` 值是 `()`。

## match：多岔路口

`match` 按**模式**分支——比 `if` 连写更好读（来自 `grades` 示例）：

```rattle
match self.average().round() as u32 {
    90..=100 => Grade::A,
    80..=89 => Grade::B,
    65..=79 => Grade::C,
    _ => Grade::F,
}
```

能看到几种模式：

- **字面量**：`1`、`"A"`、`'x'`；
- **范围**：`90..=100`、`80..=89`；
- **`_`**：兜底，匹配任何东西；
- **绑定**：`n => ...` 把值绑到 `n`；
- **守卫**：`n if n % 2 == 0 => ...`（来自 `sequences` 示例）；
- **枚举变体**：`Command::Add { title, priority } => ...`、`Some(x) => ...`；
- **或模式**：`'.' | '?' | '!'`。

带守卫的 `match`：

```rattle
self.current = match n {
    1 => None,
    n if n % 2 == 0 => Some(n / 2),
    n => Some(3 * n + 1),
};
```

`match` 要求覆盖所有情况——所以最后通常有一个 `_` 或一个绑定。

## if let 与 while let

只关心「一种模式」时，用 `if let` 省掉 `_` 分支（来自 `word_frequency` 示例）：

```rattle
if let Some(longest) = words.iter().max_by_key(|w| w.len()) {
    println!("Longest word: {longest}");
}
```

循环里用 `while let`（来自 `maze_solver` 示例）：

```rattle
while let Some(current) = queue.pop_front() {
    ...
}
```

`if let` 不适合做 `else if` 链——多分支就换 `match`。

## 三种循环

**`loop`：一直转，直到 `break` 或 `return`**（来自 `cat` 示例）：

```rattle
loop {
    let count = io::read(INPUT, &mut buffer)?;
    if count == 0 {
        return Ok(());
    }
    write_all(buffer.split_at(count).0)?;
}
```

循环可以带标签：`'blocks: loop { ... }`（zlib 示例里用它跳出两层）。标签在纯 Rattle 里还有第二个用途：给循环不变量起名字（见系列[（七）](07-proofs-goals-and-invariants.md)）。

**`while`：条件为真时转**：

```rattle
while bytes.len() > 0 {
    let written = io::write(OUTPUT, bytes)?;
    bytes = bytes.split_at(written).1;
}
```

**`for … in …`：遍历一个迭代器**（来自 `sequences` 示例）：

```rattle
for multiple in (i * i..=limit).step_by(i) {
    is_prime[multiple] = false;
}
```

```rattle
for (rank, entry) in counts.iter().take(5).enumerate() {
    println!("{}. {:<8} {}", rank + 1, entry.word, "#".repeat(entry.count));
}
```

范围有两种：`0..n`（不含 `n`）和 `a..=b`（含 `b`）。`break` 跳出、`continue` 跳过这一轮、`return` 直接离开函数。

## 函数

```rattle
fn gcd(a: u64, b: u64) -> u64 {
    if b == 0 {
        a
    } else {
        gcd(b, a % b)
    }
}
```

- 参数写成 `name: Type`，返回值写在 `->` 后面；不写就是 `()`。
- **最后一个表达式（不带分号）就是返回值**。上面 `if` 的两个分支分别是 `a` 和 `gcd(...)`；有 `;` 结尾的语句不产生值。
- 也可以写 `return value;` 提前返回——`cat` 示例里 `if count == 0 { return Ok(()); }` 就是。
- 函数可以递归（上面 `gcd` 递归调自己）。
- `pub fn` 让别的模块能调用它；不加 `pub` 就只在当前模块可见。

带引用的参数：

```rattle
fn normalize(word: &str) -> String {
    word.chars()
        .filter(|c| c.is_alphabetic())
        .collect::<String>()
        .to_lowercase()
}
```

`&str` 是借用来的文本，函数**不拥有**它；要拿走所有权，就写 `word: String`（调用方必须把值交出去）。可变借用写 `&mut T`：

```rattle
fn push_and_pop(text: &mut String, c: char) -> Option<char> {
    text.push(c);
    text.pop()
}
```

## 问号运算符：把错误往上递

函数返回 `Option` 或 `Result` 时，`?` 会把「失败」提前返回（来自 `grades` 示例）：

```rattle
fn parse(line: &str) -> Option<Student> {
    let (name, rest) = line.split_once(':')?;
    let scores: Vec<u32> = rest.split(',').filter_map(|s| s.trim().parse().ok()).collect();
    if scores.is_empty() {
        return None;
    }
    Some(Student { name: name.trim().to_owned(), scores })
}
```

- `line.split_once(':')?`：如果 `:` 不存在，返回 `None`，后面的代码不执行。
- 同一个 `?` 用在 `Result` 上：出错时把 `Err(e)` 返回给调用方（`cat` 里的 `io::write(OUTPUT, bytes)?` 就是，函数返回 `Result<(), Errno>`）。

`?` 只能用在返回 `Option` / `Result` 的函数里——它不会抛异常，只是提前 `return`。

## 闭包

闭包是没有名字的小函数，用 `|参数| 表达式` 写：

```rattle
let doubled: Vec<u32> = numbers.iter().map(|x| x * 2).collect();
```

仓库里的例子：

```rattle
word.chars().filter(|c| c.is_alphabetic()).collect::<String>()
rest.split(',').filter_map(|s| s.trim().parse().ok()).collect()
counts.iter().take(5).enumerate()
```

闭包会捕获用到的外部变量；捕获 `&mut` 的闭包在纯 Rattle 里不好证，能写成 `for` 循环就写成 `for` 循环（见系列[（八）](08-types-and-rust-habits.md)的「Rust 习惯在这里会失效」）。

## 泛型与 trait 约束一瞥

函数可以带类型参数，也可以约束它必须支持什么：

```rattle
fn collatz(start: u64) -> impl Iterator<Item = u64> { ... }
```

`<T>` 是类型参数，`T: Ord` 是约束；`impl Iterator<Item = u64>` 是「返回一个实现了 `Iterator` 的类型，具体是什么先不说」。完整的结构体、枚举、trait 和泛型写法的细节在[（三）结构体、枚举与模式匹配](03-basics-structs-enums.md)。

## 纯 Rattle 里，函数签名后多一段

在 Rust 方言里，函数只管写。纯 Rattle 的函数在签名和 `{` 之间可以写合同：

```rattle
#[total]
fn count_above(readings: &[u32], limit: u32) -> usize
    ensures { result ≡ specs.above limit readings.now }
{
    let mut count = 0;
    for &x in readings {
        if x > limit {
            count += 1;
        }
    }
    count
}
```

`ensures { ... }` 是「返回时保证这件事」；`#[total]` 是「不 panic、会结束」。合同用 AnTT 写，写在 `specs/` 里。这部分的完整规矩在系列[（六）契约与 Rust 方言](06-contracts-and-rust-dialect.md)和[（七）证明怎么写](07-proofs-goals-and-invariants.md)。

同样一段代码，方言里的 `x > limit`、`count += 1` 是运行时检查（溢出 panic），纯 Rattle 里是证明义务——要证明 `count` 不会溢出、下标不会越界。

## 一张图：条件分支的形状

```mermaid
flowchart TD
    A{"要分几种情况？"} -->|"两种"| B["if / else"]
    A -->|"多种，按值分"| C["match"]
    A -->|"只关心一种模式"| D["if let"]
    A -->|"循环里等一个值"| E["while let"]
    B --> F["要不要重复执行？"]
    C --> F
    F -->|"至少一次，条件未知"| G["loop"]
    F -->|"条件为真时"| H["while"]
    F -->|"遍历容器或范围"| I["for in"]
```

## 常见坑

- **`if` 两个分支类型不一致**：一个返回 `i32`、一个返回 `String`，编译不过。
- **`match` 没覆盖全部**：最后加一个 `_ => ...` 或绑定。
- **`?` 用错函数**：函数返回 `()` 或 `u64` 时不能用 `?`。
- **闭包捕获 `&mut`**：纯 Rattle 里不好证；改用 `for` 循环和显式 `&mut`。
- **在纯 Rattle 里用 `while` / `loop`**：`#[total]` 函数的循环还要一个递减的 measure（证明它会结束）；`for` 一般不用。
- **忘了 `mut`**：要修改的变量（包括作为 `&mut` 传来传去的值）得声明成 `let mut`。

## 收尾

一句话总结这篇：**先选形状，再写路径**——两种情况用 `if`，多种情况按值分用 `match`，只关心一种模式用 `if let`，遍历用 `for`，条件循环用 `while`，一直转到 `break` 用 `loop`；函数把一段路包成可复用的路线，`?` 把错误提前递出去。

---

**相关文章**

- [（一）Rattle 基础语法：变量、类型与初始化](01-basics-types.md)
- [（三）Rattle 基础语法：结构体、枚举与模式匹配](03-basics-structs-enums.md)
- [（四）Rattle 基础语法：Vec、String、Option 与标准库入门](04-basics-std.md)
- [（六）契约与 Rust 方言](06-contracts-and-rust-dialect.md)
