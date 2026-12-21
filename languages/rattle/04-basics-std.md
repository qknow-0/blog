# （四）Rattle 基础语法：Vec、String、Option 与标准库入门

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（4/17）· 基础语法。示例默认用 Rust 方言（`#![dialect(Rust)]`）。

标准库像一套预制家具：你不需要从砍树开始做书架，直接拿 `Vec` 装东西、用 `String` 处理文本、用 `Option` / `Result` 表达缺失和失败、用迭代器把循环写得可读。它们已经处理好了内存管理、边界情况和常见操作。

但预制家具也有说明书：`Vec` 会扩容（容量翻倍，不是每次 +1）；`HashMap` 的迭代顺序不保证；纯 Rattle 里下标不是「越界 panic」，而是要证明「没越界」。这篇从最常用的四类组件开始，把标准库的日常用法串起来。

## 目录

- [标准库的层次：core、alloc、std](#标准库的层次coreallocstd)
- [Vec：会自动扩容的数组](#vec会自动扩容的数组)
- [String 与 &str：文本](#string-与-str文本)
- [Option 与 Result：没有值，或者出错](#option-与-result没有值或者出错)
- [迭代器：不要手写循环](#迭代器不要手写循环)
- [打印与格式化](#打印与格式化)
- [集合：HashMap、BTreeMap 与其它](#集合hashmapbtreemap-与其它)
- [IO 一瞥：std::io](#io-一瞥stdio)
- [一张图：容器怎么选](#一张图容器怎么选)
- [常见坑](#常见坑)
- [收尾](#收尾)

## 标准库的层次：core、alloc、std

Rattle 的库分三层（`rattle/library/*/README.md`）：

| 层 | 有什么 |
|---|---|
| `core` | 每个 crate 都有；不需要堆的那些：数字、`Option`、`Result`、切片、`str`、迭代器、`mem` 等 |
| `alloc` | 需要堆的：`Box`、`Vec` |
| `std` | 有操作系统的程序：`String`、格式化、`fs`、`io`、`thread`、`sync` 的锁，以及集合；它也带着 `core` 和 `alloc` 的模块（同名） |

一个 crate 要用 `std`，在 Bazel 的依赖里写 `@rattle//library/std`（指南里的 `deps = ["@rattle//library/std"]`），就拿到了前奏。

**前奏（prelude）** 里的名字不用 `use` 就能用：`Option`、`Result`、`Some`、`None`、`Ok`、`Err`、`Clone`、`Copy`、`Drop`、`Iterator`、`Default`、`From` / `Into` 等等。

## Vec：会自动扩容的数组

`Vec<T>` 是放在堆上的可变长数组。最常用的写法：

```rattle
let mut kept: Vec<u32> = Vec::new();
kept.push(3);
kept.push(5);
```

```rattle
let mut is_prime = vec![true; limit + 1];
```

`vec!` 是宏：`vec![1, 2, 3]` 是三个元素，`vec![true; limit + 1]` 是 `limit + 1` 个 `true`。

常用方法：

| 方法 | 作用 |
|---|---|
| `Vec::new()`、`Vec::with_capacity(n)` | 造一个空向量（可预留容量） |
| `.push(x)`、`.pop()` | 尾部追加 / 弹出（`pop` 返回 `Option<T>`） |
| `.len()`、`.is_empty()` | 长度 / 是否为空 |
| `.clear()`、`.truncate(n)` | 清空 / 截到 `n` 个 |
| `.insert(i, x)`、`.remove(i)` | 在位置 `i` 插入 / 删除 |
| `.reserve(n)`、`.shrink_to_fit()` | 调整容量 |
| `.extend_from_slice(&[..])` | 追加一段切片 |
| `.iter()`、`.iter_mut()` | 迭代器（见下文） |
| `.get(i)` | 返回 `Option<&T>`，越界是 `None` |
| `.sort_by(...)`、`.sort_by_key(...)` | 排序 |

两个要点：

- **扩容**：`push` 时如果满了，**容量翻倍**；原来是 0 的话先变成 4（字节是 8，元素大于 1,024 字节时是 1）。所以知道大小就用 `Vec::with_capacity(n)`。
- **下标**：`is_prime[i]` 在 Rust 方言里越界会 panic；**在纯 Rattle 里，下标是一条证明义务**——要证明 `i < len`。不想证明就用 `.get(i)`，它返回 `Option`。

（来自 `word_frequency` 示例）

```rattle
let mut counts: Vec<WordCount> = Vec::new();
for word in words {
    match counts.iter_mut().find(|entry| entry.word == *word) {
        Some(entry) => entry.count += 1,
        None => counts.push(WordCount {
            word: word.clone(),
            count: 1,
        }),
    }
}
```

## String 与 &str：文本

字符串有两种：`&str`（借用的文本）和 `String`（拥有的、可变的文本）。

```rattle
let borrowed: &str = "hello";
let mut owned = String::new();
owned.push('€');              // 追加一个字符
let mut mixed = String::from("@AZ[（三）é");
mixed.make_ascii_lowercase(); // 小写
let label = format!("#{}", n); // 格式化
```

常用方法：

| 方法 | 作用 |
|---|---|
| `String::new()`、`String::from("...")` | 造 `String` |
| `.push(c)`、`.push_str(s)`、`.pop()` | 追加字符 / 追加文本 / 弹出字符 |
| `.as_str()` | 借成 `&str` |
| `.chars()`、`.as_bytes()` | 字符迭代器 / 字节切片 |
| `.split(',')`、`.split_whitespace()`、`.split_once(':')` | 切分 |
| `.trim()` | 去首尾空白 |
| `.parse::<u32>()` | 解析成数字，返回 `Result` |
| `.to_string()`、`.to_lowercase()` | 转成 `String` |

`&str` 的 `to_string`、`to_lowercase`、`join` 等方法来自前奏里的 trait；`String::from` 和 `.to_string()` 都能从 `&str` 造 `String`。

解析：`"42".parse::<u32>()` 返回 `Result<u32, ParseIntError>`；仓库的 `text` 测试里是 `n.to_string().as_str().parse::<u32>()`。

## Option 与 Result：没有值，或者出错

两个枚举都在前奏里（定义见[（三）结构体、枚举与模式匹配](03-basics-structs-enums.md)）：

```rattle
enum Option<T> { Some(T), None }
enum Result<T, E> { Ok(T), Err(E) }
```

```rattle
let found: Option<&u32> = kept.get(3);
match found {
    Some(x) => println!("{x}"),
    None => println!("没有"),
}
```

- **`?`**：在返回 `Option` / `Result` 的函数里，遇到 `None` / `Err` 就提前返回（见[（二）](02-basics-control-flow.md)）。
- **`if let Some(x) = ...`**：只处理有值的情况。
- **`Option` 的方法**：`map`、`unwrap_or`、`is_some`、`is_none`、`ok_or`、`filter` 等。
- **`Result` 的方法**：`ok()`（变成 `Option`）、`map_err`、`unwrap_or`、`is_ok_and` 等。
- **`unwrap()` / `expect(...)`** 会 panic；在纯 Rattle 里，只有 unconfined 的 crate 里才会打印错误信息。

仓库里很常见的一行：

```rattle
rest.split(',').filter_map(|s| s.trim().parse().ok()).collect()
```

`parse()` 是 `Result` → `.ok()` 变 `Option` → `filter_map` 丢掉 `None` → `collect` 收集成 `Vec<u32>`。

## 迭代器：不要手写循环

迭代器是「一串值的流水线」：`.iter()` 拿到迭代器，中间用适配器变换，最后用 `for` 或消费者收尾。

| 适配器 / 消费者 | 作用 |
|---|---|
| `.map(f)` | 每个元素做一次变换 |
| `.filter(p)` | 只留下谓词为真的 |
| `.filter_map(f)` | 变换并丢掉 `None` |
| `.enumerate()` | 加上下标，变 `(i, x)` |
| `.take(n)`、`.skip(n)` | 取前 `n` 个 / 跳过 `n` 个 |
| `.step_by(n)` | 每 `n` 个取一个 |
| `.any(p)`、`.find(p)`、`.position(p)` | 有没有 / 找到第一个 / 找到位置 |
| `.max_by_key(f)`、`.sum()`、`.count()` | 最大值 / 求和 / 计数 |
| `.collect()`、`.fold(..)` | 收成一个集合 |

仓库里的例子：

```rattle
let letters: usize = words.iter().map(|w| w.len()).sum();
```

```rattle
let words: Vec<String> = TEXT.split_whitespace().map(normalize).collect();
```

```rattle
for (rank, entry) in counts.iter().take(5).enumerate() {
    println!("{}. {:<8} {}", rank + 1, entry.word, "#".repeat(entry.count));
}
```

`collect()` 的目标类型常要写出来（`let words: Vec<String> = ...`）。

## 打印与格式化

- `println!("hello")` 打印一行；`format!("...")` 返回 `String`；`write!(f, "...")` 写到实现了 `fmt::Write` 的地方。
- 格式里 `{}` 是 `Display`，`{:?}` 是 `Debug`（`#[derive(Debug)]` 的类型才能用）；`{name}` 可以直接写变量名。
- **纯 Rattle 里，`println!` 要在 `#[unconfined]` 的函数里**；`format!` 不需要 IO，`#[total]` 函数里也能用。

```rattle
impl fmt::Display for Task {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let mark = if self.done { 'x' } else { ' ' };
        write!(f, "[{}] {} ({:?})", mark, self.title, self.priority)
    }
}
```

## 集合：HashMap、BTreeMap 与其它

`std::collections` 里（`std/src/collections.rt`）：

| 类型 | 说明 |
|---|---|
| `HashMap<K, V>` / `HashSet<K>` | 哈希表 / 哈希集合 |
| `BTreeMap<K, V>` / `BTreeSet<K>` | 按 key 有序的 map / set |
| `VecDeque<T>` | 双端队列 |
| `BinaryHeap<T>` | 二叉堆 |
| `LinkedList<T>` | 链表 |

```rattle
use std::collections::HashMap;

let mut counts: HashMap<String, usize> = HashMap::new();
```

三个和 Rust 一样的注意点（仓库里专门写了）：

- `HashMap` / `HashSet` 的**迭代顺序不保证**；
- 默认 hasher 是 `FoldState`，**种子固定**——要防「按哈希碰撞挑的 key」，换成 `RandomState`；
- `BTreeMap` / `BTreeSet` 按 key 的顺序遍历（key 要有 `Ord`）。

## IO 一瞥：std::io

`cat` 示例用 `std::io` 读写文件描述符：

```rattle
use std::io::{self, Errno};

const INPUT: u32 = 0;
const OUTPUT: u32 = 1;

let count = io::read(INPUT, &mut buffer)?;
let written = io::write(OUTPUT, bytes)?;
```

- `io::read(fd, &mut buf)` / `io::write(fd, bytes)` 返回 `Result`（错误类型 `Errno`），用 `?` 往上递。
- 标准输出、文件、网络在 `std::io` / `std::fs` / `std::net` 里；它们大多需要 `#[unconfined]`（IO 合同）。
- 打印用 `println!` 最省事；要在合同里说清「打印了什么」，用 `io::write`。

## 一张图：容器怎么选

```mermaid
flowchart TD
    A{"要装什么？"} -->|"固定数量，同一类型"| B["数组 [T; N]"]
    A -->|"可变长的列表"| C["Vec<T>"]
    A -->|"文本"| D["String / &str"]
    A -->|"键值对，按哈希找"| E["HashMap<K, V>"]
    A -->|"键值对，要按 key 排序"| F["BTreeMap<K, V>"]
    A -->|"先进先出 / 双端"| G["VecDeque<T>"]
    A -->|"可能有，可能没有"| H["Option<T>"]
```

## 常见坑

- **下标越界**：方言里 panic；纯 Rattle 里是证明义务——先证明 `i < len`，或用 `.get(i)`。
- **`Vec` 扩容**：容量翻倍；不确定大小就 `with_capacity`。`push` 可能搬走旧缓冲区里的元素（引用会失效）。
- **`collect` 没写类型**：`let v: Vec<_> = ...collect();` 或 `let v: Vec<u32> = ...` 得有一个。
- **`for x in &v`**：在纯 Rattle 里，`Vec` 的 `for` 循环要迭代器——用 `v.iter()` / `v.iter_mut()`。
- **`HashMap` 的迭代顺序**：每次运行可能不同；不要依赖它。
- **`unwrap()`**：会 panic；纯 Rattle 里还要求 unconfined。能用 `?`、`unwrap_or` 就用它们。
- **`println!` 需要 unconfined**：纯 Rattle 的 `#[total]` 函数不能写。

## 收尾

`Vec` 管列表，`String` / `&str` 管文本，`Option` / `Result` 管缺失和失败，迭代器管「对一串值做同样的事」。这四样加上前一篇的结构体、枚举、trait，日常 Rattle 代码的 80% 就能读懂了——剩下的 20%，是合同和证明，在 05–16 的系列里。

---

**相关文章**

- [（一）Rattle 基础语法：变量、类型与初始化](01-basics-types.md)
- [（二）Rattle 基础语法：条件、循环与函数](02-basics-control-flow.md)
- [（三）Rattle 基础语法：结构体、枚举与模式匹配](03-basics-structs-enums.md)
- [（五）Rattle 是什么：Rust 的形状，证明的里子](05-what-is-rattle.md)
- [（六）契约与 Rust 方言](06-contracts-and-rust-dialect.md)
