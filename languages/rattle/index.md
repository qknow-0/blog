# Rattle 系列：Rust 的形状，证明的里子

> 基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 17 篇，统一编号 01–17：01–04 基础语法（变量与类型、控制流与函数、结构体与枚举、标准库），05–16 系列（契约、证明、类型系统、AnTT、MIR 与验证后端、自举、x86 模型、威胁模型与三个大示例），17 面向对象（struct、trait 与 dyn）。

- 适用版本：anthropics/rattle 初始发布（2026-12-17，commit 3237c14，main 分支），Research preview
- 语言形态：Rust 风格的系统语言 + AnTT 写的合同和证明
- 官方要求：x86-64 Linux（AVX2）、16 GiB 内存、约 10 GB 磁盘、gcc、Bazelisk；从源码构建编译器 4–6 小时、32 GiB 内存

## 目录

- [系列说明](#系列说明)
- [基础语法](#基础语法)
- [面向对象](#面向对象)
- [系列文章](#系列文章)
- [适合谁](#适合谁)
- [学习路径](#学习路径)
- [运行环境](#运行环境)
- [三个约定](#三个约定)
- [与已有文章的关系](#与已有文章的关系)

## 系列说明

Rattle 是 Anthropic 在 2026-12-17 发布的 research preview：一个 Rust 风格、带依赖类型合同的系统编程语言。仓库里放着三块东西——`rattle/`（语言本体）、`antt/`（证明助手）、`x86-model/`（x86 与 Linux 的形式化模型）。

这个系列不按「语法 → 标准库 → 案例」平铺，也不是 README 的翻译。它想回答四个问题：

1. **它是什么、想干什么**：和 Rust 的关系，三个目标（正确性、编译快、二进制快），为什么押注「LLM 写大多数代码」的时代；
2. **怎么写、怎么证**：`requires` / `ensures`、AnTT 写的合同、目标 / 事实 / 策略、循环不变量、Rust 方言；
3. **凭什么说「已验证」**：MIR 的形式语义、验证过的后端、自举、x86 模型——以及威胁模型里那一整页「不保什么」；
4. **它能做到什么程度**：zlib、光线追踪、表达式编译器三个大示例，还有它现在还缺什么、什么时候别用。

每条结论都尽量指回仓库里的出处（README、GUIDE、REFERENCE、THREAT_MODEL、各示例 README）；数字全部是仓库里的原文数字。

## 基础语法

- [（一）Rattle 基础语法：变量、类型与初始化，先把数据放进正确的盒子](01-basics-types.md) — 2026-12-21
  - `let` / `mut`、字面量、标量类型、复合类型、`&str` 与 `String`、`const` / `static`、`as` 转换；纯 Rattle 和 Rust 方言的差别。
- [（二）Rattle 基础语法：条件、循环与函数，把执行路径写清楚](02-basics-control-flow.md) — 2026-12-21
  - `if` / `else`、`match`、`if let` / `while let`、三种循环、函数、`?` 运算符、闭包、泛型与 trait 约束一瞥。
- [（三）Rattle 基础语法：结构体、枚举与模式匹配，把数据装进类型](03-basics-structs-enums.md) — 2026-12-21
  - 结构体、tuple / 单元结构体、`impl` 块、`derive` 与 `Drop`、枚举、`match` 写法、`Option` / `Result`、trait、泛型、模块。
- [（四）Rattle 基础语法：Vec、String、Option 与标准库入门](04-basics-std.md) — 2026-12-21
  - `core` / `alloc` / `std` 的层次、`Vec`、`String`、`Option` / `Result`、迭代器、打印、集合、`std::io`、容器怎么选。

## 面向对象

- [（十七）Rattle 面向对象：没有继承，怎么多态](17-oop.md) — 2026-12-21
  - struct + `impl` 是对象、`trait` 是接口、`dyn Trait` 是动态多态；没有继承，复用靠 trait 默认方法、组合与泛型；运算符重载、trait 定律、named impls、`Drop`。

## 系列文章

### 第一部分：语言

- [（五）Rattle 是什么：Rust 的形状，证明的里子](05-what-is-rattle.md) — 2026-12-21
  - 一个没有边界检查的下标、三块拼图（rattle / antt / x86-model）、三个目标、合同时什么、现在是什么状态、系列怎么读。
- [（六）契约与 Rust 方言：先签合同，再写代码](06-contracts-and-rust-dialect.md) — 2026-12-21
  - `#![dialect(Rust)]` 与 `.rs` 文件、`max` 的完整契约、合同的六个档、条款里能写什么、一个 crate 的样子、`.dev` 与 `--unproved`。
- [（七）证明怎么写：目标、已知事实与循环不变量](07-proofs-goals-and-invariants.md) — 2026-12-21
  - 证明就是填一个 `needs` 记录、证明循环、`known` 事实、`grind_qf` / `auto`、循环不变量与 measure、ghost 字段与 `Model`、策略与引理。
- [（八）类型系统：Rattle 和 Rust 的七处不同](08-types-and-rust-habits.md) — 2026-12-21
  - 算子也要证明、类型默认线性、panic 直接终止、泛型只编译一次、每个类型都有大小、`Mutex<T, Leveled>`、pinning 与 async、SIMD。
- [（九）unsafe 与汇编：逃生门也上锁](09-unsafe-asm-and-handwritten-proofs.md) — 2026-12-21
  - `unsafe` 也要证明、原始指针的分离逻辑手写证明、证明脚本、`asm fn` 的四个支柱与限制。

### 第二部分：背后的机器

- [（十）AnTT：给程序写合同的证明助手](10-antt-proof-assistant.md) — 2026-12-21
  - 直谓笛卡尔立方类型论、`Bag` 例子、和 Lean 的不同、Mathlib 与 GRH、两个 kernel、可信基、它有多新。
- [（十一）MIR 与验证后端：合同怎样跟到可执行文件](11-mir-and-verified-backend.md) — 2026-12-21
  - 合同是关于 MIR 的、`IsCompiledFrom` 定理、定理的范围与限制、可信的前端、证明义务从哪来。
- [（十二）自举：编译器怎样从 AnTT 里长出来](12-bootstrapping.md) — 2026-12-21
  - 两把钥匙（AnTT 和 Rust）、六个阶段、重新检查证明、4–6 小时的自举、自举里信什么、`--unproved` 构建。
- [（十三）x86 模型：在模型里跑 Linux、Doom 和 Lean](13-x86-model.md) — 2026-12-21
  - x86 + x86-user + x86-run + x86-examples + x86-demo、能跑什么、测试过的不是证明的、Lean 和 AnTT 两份模型。
- [（十四）威胁模型：「已验证」到底保证了什么](14-threat-model.md) — 2026-12-21
  - 保证什么、什么是可信的、机器假设、foreign code 与公理、已知漏洞、前端 bug、怎样被测试过、自查清单。

### 第三部分：示例与判断

- [（十五）三个大示例：zlib、光线追踪与表达式编译器](15-examples-zlib-raytracer-compiler.md) — 2026-12-21
  - exprc 的一句话定理、zlib 的 500 行规格与三个实现、光线追踪的渲染方程与 Embree 对比、rounding 与 chunks、共同的三板斧。
- [（十六）上手与边界：什么时候别用 Rattle](16-getting-started-and-limits.md) — 2026-12-21
  - 装什么跑什么、语言还缺什么、它自己列出的 10 个开放问题、什么时候别用、值得关注的三个理由、系列回顾。

## 适合谁

- 会写 Rust，想看「把证明写进类型系统」在真实语言里长什么样；
- 听说过 Lean / Coq / Agda，但想知道「验证一个程序」和「证明一个定理」差在哪；
- 对 ZK、安全、形式化方法有兴趣，想评估 Rattle 能不能用、值不值得跟；
- 想理解那篇「AI 写代码时代为什么需要形式化验证」的论证；
- 只是想知道：Anthropic 这个仓库到底装了什么。

不假设读者学过类型论。AnTT 的部分尽量用类比和最小例子讲；想深入的话，仓库里有 `antt/docs/primer.md`。

## 学习路径

三条路线，按需要选：

| 路线 | 篇目 | 目标 |
|---|---|---|
| 先学语法 | 01 → 04 → 05 → 06 → 16 | 会写普通 Rattle 代码 |
| 面向对象 | 03 → 17 → 08 | 看懂 trait 与 dyn |
| 看个热闹 | 05 → 06 → 14 | 30 分钟知道它是什么、凭什么、边界在哪 |
| 写 Rattle | 01 → 04 → 05 → 06 → 07 → 08 → 09 → 16 | 能读合同、写第一个 crate |
| 原理线 | 05 → 10 → 11 → 12 → 13 → 14 | 搞清「已验证」四个字背后的每一块 |
| 示例线 | 05 → 15 → 14 | 看它现在能做到什么、不能做到什么 |

时间紧的话，读 **05、06、14** 三篇：总览、合同、威胁模型。

## 运行环境

本系列基于 **anthropics/rattle 初始发布（2026-12-17，commit 3237c14）**。官方要求：

- 写 Rattle 程序：x86-64 Linux（AVX2）、16 GiB 内存、约 10 GB 磁盘、网络、gcc、Bazelisk（装成 `bazel`）；
- 从源码构建编译器：4–6 小时，还需要 rustup 和 32 GiB 内存；
- 测试：约 90 + 45 分钟（12 核），32 GiB 内存、100 GB 磁盘。

```sh
echo hello | bazel run //tests/programs/cat   # 证明一个复制输入的程序，并运行它
bazel test //tests/runner/stack:stack_test    # 跑一个 crate 的 #[test] 函数
```

本系列**没有在本机实际构建 Rattle**（需要 x86-64 Linux）。文章里的代码、命令和数字都摘录自仓库文档与源码，每处都标了出处；没有「本机实测输出」。

## 三个约定

- **出处优先**：代码摘录给路径（如 `rattle/docs/GUIDE.md`、`rattle/examples/zlib/README.md`）；数字是仓库原文的数字（含「preliminary」标注）。
- **不替它说好话**：威胁模型里的限制、已知漏洞、AnTT 自己的攻击记录照实写；「已验证」后面跟着的那串小字不省略。
- **术语保留英文**：contract、MIR、AnTT、tactic、axiom、goal、`Drop` 等不翻译，第一次出现时给一句中文解释。

## 与已有文章的关系

- [Rust 系列](../rust/index.md)：所有权、生命周期、`Box<dyn>`、异步——Rattle 的语法、类型系统、MIR、标准库都跟着 Rust，先读 Rust 系列会更顺；Rattle 的不同点集中在第 8 篇。
- [C++ 系列](../cpp/index.md)：模板与 concepts 那篇可以对照 Rattle 的泛型（「只编译一次」）看。
- [SQL 系列](../sql/index.md)、[GraphQL 系列](../graphql/index.md)：同样按「系列」写的长篇，可作为写法参照——但 Rattle 没有能跑的本地实验环境，这是它和那两个系列最大的不同。
- 源码阅读系列（`source-read/`）：Rattle 的仓库本身就是一份可以读的源码；本系列只取文档和示例里能核实的事实，不做源码通读。

想先写代码：从 [（一）Rattle 基础语法：变量、类型与初始化，先把数据放进正确的盒子](01-basics-types.md) 开始；想看全貌：从 [（五）Rattle 是什么：Rust 的形状，证明的里子](05-what-is-rattle.md) 开始。
