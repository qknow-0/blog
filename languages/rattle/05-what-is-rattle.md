# （五）Rattle 是什么：Rust 的形状，证明的里子

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（5/17）。

## 目录

- [一个没有边界检查的下标](#一个没有边界检查的下标)
- [生活比喻：带验房师的毛坯房](#生活比喻带验房师的毛坯房)
- [三块拼图](#三块拼图)
- [三个目标](#三个目标)
- [合同长什么样](#合同长什么样)
- [它现在是什么状态](#它现在是什么状态)
- [它不是什么](#它不是什么)
- [这个系列怎么读](#这个系列怎么读)
- [本篇小结](#本篇小结)

## 一个没有边界检查的下标

Rust 里，`v[i]` 会做边界检查，越界就 panic。Rattle 的 `Vec::at` 里没有检查——索引有没有越界，由调用方保证。仓库 README 拿它当门面：

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

四行里信息量很大：

- `requires { index < length self.now }`：调用方必须先证明索引在长度之内；`self.now` 是 `&self` 此刻指向的值。
- `ensures { specs.IsAt self.now index result.now }`：函数承诺，返回值就是第 `index` 个元素。
- `#[total]`：这个函数不会 panic，也会结束。
- 函数体里是 `unsafe` 解引用原始指针——没有任何运行时的边界检查。

一句话：**语法像 Rust；当类型系统证明不了安全时，Rattle 向你要一份证明**。合同和证明用 AnTT 写——一个类似 Agda、Lean 的证明助手。这就是 Rattle 和 Rust 最大的不同。

## 生活比喻：带验房师的毛坯房

Rust 像一套按建筑规范交付的房子：承重墙、水电、门锁（所有权、借用、生命周期）开发商（编译器）都替你验过，验完才交钥匙。

Rattle 在这套房子上多带了一位**验房师**：

- **结构本身能证明安全的**（普通借用检查能过的代码），验房师直接签字；
- **结构证明不了的**——用 `unsafe` 碰原始指针，或者你想确认「这个函数真的把数组排好序了」——你得递上一份检测报告：合同 + 证明；
- 报告由 AnTT 逐条检查，通过才交房。

所以 Rattle 的 `unsafe` 和 Rust 的 `unsafe` 不是一回事：Rust 的 `unsafe` 是「我说了算，后果自负」；Rattle 的 `unsafe` 是「我说了，但我要拿出证据」。`Vec::at` 里那句 `unsafe`，安全与否由 `requires` 和调用方的证明来兜底。

## 三块拼图

仓库顶层有三个目录：

| 目录 | 是什么 |
|---|---|
| `rattle/` | Rattle 语言本体：编译器、程序逻辑、标准库和示例 |
| `antt/` | AnTT：合同和证明用的依赖类型理论 + 证明助手 |
| `x86-model/` | x86 处理器和 Linux 进程的形式化模型，Lean 和 AnTT 各一份 |

它们的关系可以画成这样：

```mermaid
flowchart LR
    SRC["Rattle 源码<br/>src/*.rt + 合同"] --> FE["前端<br/>（可信，未验证）"]
    FE --> MIR["MIR<br/>（有形式语义）"]
    MIR --> PO["证明义务<br/>（AnTT 命题）"]
    PO --> ANTT["AnTT<br/>检查 proofs/"]
    MIR --> BE["验证过的后端"]
    BE --> EXE["x86-64 Linux 可执行文件"]
    EXE -.-> MODEL["x86 / Linux 模型<br/>（证明的落点）"]
```

几个关键点，后面的文章会逐一展开：

- 合同和证明是**关于 MIR 的**（编译器中间表示），不是关于源码文本的；
- 前端（源码 → MIR）**没有被验证**，属于可信基的一部分（第 11 篇）；
- 后端**验证过**：它证明自己保住了 MIR 的语义，一路到 x86-64 可执行文件（第 11 篇）；
- 证明最后落在 `x86-model` 上：一个 x86 处理器 + Linux 进程的模型（第 13 篇）。

## 三个目标

README 一开始就给了三个目标，每个都带一句可量化的说法：

| 目标 | README 的说法 |
|---|---|
| Correctness | 端到端验证通用程序，一直验证到可执行文件的字节在目标处理器上运行；默认内存安全，可以扩展到大型系统的功能正确性证明；并且明确写出对环境的假设 |
| Fast compilation | debug 构建比 Rust 快 10 倍；增量模式下，从编辑到二进制少于 100ms |
| Fast binaries | 表达力和 Rust 相当，适合 OS 内核、驱动、运行时、分布式系统这类底层编程；有一个完全验证过的、自举的 O3 后端，和 LLVM O3 竞争 |

动机写在目标后面那一段里：他们希望 Rattle 能扩展到大型代码库，**并随着模型变聪明，让更强的模型帮忙机械化越来越复杂的证明**——

> We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code.

翻译过来：当大部分代码都是 LLM 写的时候，程序的形式化验证是一项关键技术。这是理解 Rattle 的一把钥匙：它把「谁来写证明」押在了模型身上。

## 合同长什么样

README 里最简单的一个完整例子是 `max`：

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

- `ensures` 里是一句 AnTT 命题：返回值 `result` 等于 `specs.larger x y`。
- `larger` 定义在 crate 的 `specs/Lib.antt` 里：

```antt
abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

- 它的证明在 `proofs/Lib.antt` 里，一行为什么要证明：

```antt
from RattleGenerated.Prelude use ThisTarget
mod proofs ⦃this_target : ThisTarget⦄ where

use Rattle.a.crate.needs as needs
from std.Logic use inl, inr

pub max {𝓁} : needs.max-needs {𝓁}
max = record { returns = λ known. elim known.if-x-y.branch [ inl way ↦ grind_qf | inr way ↦ grind_qf ] }
```

读不懂很正常——第 6 篇讲合同和 Rust 方言，第 7 篇讲这些目标、事实和策略怎么读。先记住两个事实：**合同写在函数签名里，用 AnTT 写**；**证明是另一个目录里的 AnTT 代码，编译器会检查它**。

## 它现在是什么状态

仓库自己说得很清楚：

- **Research preview. Not maintained and not accepting contributions.**（研究预览，不维护，也不接受贡献。）
- **没做过安全审计**：README 顶部有警告，不要用它部署，或用来验证不受信任、恶意的代码。
- **只支持 x86-64 Linux**，没有 glibc。
- **语言和标准库不完整**：没有 `static mut`、`union`、`repr(packed)`、过程宏、build script、包管理器；`os::linux` 只有部分系统调用。
- **前端没有被验证**，而且已知有 bug：威胁模型那一页列了一串已知漏洞，还明说「每一次搜索都找到了东西，所以还会有更多」。
- **构建很重**：从源码自举 4–6 小时（12 核、32 GiB 内存）；跑测试要 32 GiB 内存和 100 GB 磁盘，90 分钟 + 45 分钟。

这些「限制」不是脚注，是这件事的一半——第 14 篇和第 16 篇会把它们摊开。

## 它不是什么

- **不是 Rust 的替代品**：语法、类型系统、MIR、标准库都跟着 Rust 走（README 在致谢里说「owe the most to Rust」），但只支持一个目标平台，没有包管理器。
- **不是「自动证明一切」**：编译器会生成证明义务，但有些要手写（`unsafe`、原始指针要用分离逻辑）；前端本身是可信的。
- **不是 Lean / Agda 的竞品**：AnTT 是给 Rattle 写合同和证明用的证明助手；它顺手把几乎整个 Mathlib 翻译了一遍、也检查了一份 GRH 的证明（第 10 篇），但它的主职是给程序当「公证处」。
- **不是已审计的产物**：研究预览，四处都是已知漏洞和开放问题。

## 这个系列怎么读

17 篇分三部分（01–04 是基础语法，05–16 是原来的 12 篇系列；17 是面向对象）：

| 篇 | 主题 | 讲什么 |
|---|---|---|
| 01 | [变量、类型与初始化](01-basics-types.md) | `let` / `mut`、字面量、标量类型、复合类型、`&str` 与 `String` |
| 02 | [条件、循环与函数](02-basics-control-flow.md) | `if` / `else`、`match`、循环、函数、`?`、闭包 |
| 03 | [结构体、枚举与模式匹配](03-basics-structs-enums.md) | struct、enum、`impl`、`derive`、trait、泛型 |
| 04 | [Vec、String、Option 与标准库](04-basics-std.md) | Vec、String、Option、迭代器、集合 |
| 05 | 本篇 | 是什么、为什么、三块拼图 |
| 06 | [契约与 Rust 方言](06-contracts-and-rust-dialect.md) | `requires`/`ensures`、crate 结构、从 Rust 方言起步 |
| 07 | [证明怎么写](07-proofs-goals-and-invariants.md) | 目标、事实、策略、循环不变量 |
| 08 | [类型系统](08-types-and-rust-habits.md) | 和 Rust 的差异：线性类型、算子也要证明…… |
| 09 | [unsafe 与汇编](09-unsafe-asm-and-handwritten-proofs.md) | 逃生门也上锁 |
| 10 | [AnTT](10-antt-proof-assistant.md) | 证明助手、Mathlib、GRH |
| 11 | [MIR 与验证后端](11-mir-and-verified-backend.md) | 合同怎么跟到可执行文件 |
| 12 | [自举](12-bootstrapping.md) | 编译器怎么从 AnTT 里长出来 |
| 13 | [x86 模型](13-x86-model.md) | 在模型里跑 Linux 和 Doom |
| 14 | [威胁模型](14-threat-model.md) | 「已验证」到底保证了什么 |
| 15 | [三个大示例](15-examples-zlib-raytracer-compiler.md) | zlib、光线追踪、表达式编译器 |
| 16 | [上手与边界](16-getting-started-and-limits.md) | 怎么上手，什么时候别用 |
| 17 | [面向对象](17-oop.md) | struct、trait、dyn；没有继承怎么多态 |

学习路径有四条：

- **只看个热闹（30 分钟）**：05 → 06 → 14。
- **想写 Rattle（语言线）**：01 → 04 → 05 → 06 → 07 → 08 → 09 → 16。
- **想知道凭什么是「验证」（原理线）**：05 → 10 → 11 → 12 → 13 → 14。
- **想看东西有多大（示例线）**：05 → 15 → 14。

时间紧的话，读 **05、06、14** 三篇：总览、合同、威胁模型——知道它是什么、凭什么、边界在哪。

## 本篇小结

- Rattle 是 Anthropic 2026-12-17 发布的 research preview：Rust 风格的系统语言，外加 AnTT 写的合同与证明。
- 三个目录：`rattle/`（语言）、`antt/`（证明助手）、`x86-model/`（x86 与 Linux 模型）。
- 三个目标：正确性（端到端验证）、编译快（比 Rust debug 快 10 倍）、二进制快（O3 后端和 LLVM O3 竞争）。
- `requires` / `ensures` 写在函数签名里；证明是可被检查的 AnTT 代码。
- 只支持 x86-64 Linux，没做安全审计，不维护，标准库不完整。
- 下一篇从 Rust 方言和第一个契约开始。

下一篇：[（六）契约与 Rust 方言：先签合同，再写代码](06-contracts-and-rust-dialect.md)。
