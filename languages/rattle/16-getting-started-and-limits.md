# （十六）上手与边界：什么时候别用 Rattle

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（16/17）。摘录自 `rattle/README.md`、GUIDE.md 与顶层 README.md。

## 目录

- [生活比喻：买之前先量尺寸](#生活比喻买之前先量尺寸)
- [上手：装什么、跑什么](#上手装什么跑什么)
- [语言还缺什么](#语言还缺什么)
- [它自己列出的开放问题](#它自己列出的开放问题)
- [什么时候别用 Rattle](#什么时候别用-rattle)
- [值得关注的三个理由](#值得关注的三个理由)
- [系列回顾](#系列回顾)
- [本篇小结](#本篇小结)

## 生活比喻：买之前先量尺寸

Rattle 像一个装修极其讲究的样板间：墙里走线一丝不苟（合同、证明、验证后端、x86 模型），但**只在这块地上盖**（x86-64 Linux），而且**水电还没接全**（标准库、FFI、工具链），门口还挂着「研究预览，不维护」的牌子。

所以最后的忠告不是「快用」，而是**量一量尺寸**：

- 你的问题是不是正好落在它能覆盖的范围内？
- 你要的保证，它的威胁模型到底给不给？
- 你愿意为「证明」付出多少（读合同、写证明、等自举的 6 小时）？

## 上手：装什么、跑什么

**要求**（顶层 README）：

- x86-64 Linux，带 AVX2；
- 16 GiB 内存，约 10 GB 磁盘；
- 网络、gcc、Bazelisk（装成 `bazel`）；
- **从源码构建编译器**：4–6 小时，还需要 rustup 和 32 GiB 内存。

**构建并跑第一个程序**（在 `rattle/` 目录里）：

```sh
echo hello | bazel run //tests/programs/cat   # 证明一个复制输入的程序，并运行它
bazel test //tests/runner/stack:stack_test    # 跑一个 crate 的 #[test] 函数
```

「第一次构建会检查逻辑和标准库，在 12 核上大约 5 分钟。」想在**自己的 Bazel 模块**里用 Rattle，看 `tests/outside`。

**迭代时**：

- `bazel run //PACKAGE:NAME.dev`，`-- --only PREFIX` 只看某些函数（不给判定）；
- `rattle build --unproved` + `--incremental` / `--watch`：不验证，快，**什么都不保证**；
- 改了编译器：`./bootstrap.sh build/rattle` 约 45 分钟（第 12 篇）。

**该读的文档**（都在 `rattle/docs/` 下）：

| 文档 | 内容 |
|---|---|
| `GUIDE.md` | 入门：契约、证明、语言、缺什么 |
| `REFERENCE.md` | 细则和边界情况 |
| `BY_HAND.md` | 分离逻辑手写证明 |
| `MACROS.md` | 宏 |
| `THREAT_MODEL.md` | 「已验证」的边界（第 14 篇） |

另外 `skills/` 下有两个 Agent Skills 格式的 skill（`rattle` 和 `antt`），可以拷进你工具的 skills 目录给模型用。学 AnTT 从 `antt/docs/primer.md` 开始。

## 语言还缺什么

GUIDE.md 的「What is missing」列表（原样翻译）：

- **语言特性**：没有 `static mut`、`union`、`repr(packed)`、枚举上的 `repr(C)`、`asm!`、`core::arch`、`include_bytes!`；没有过程宏、build script、包管理器。
- **完整的标准库**：常见类型都有，但少了比较冷门的方法；**不能启动进程**；`os::linux` 只有部分系统调用，没有 `mmap` 和 `io_uring`。
- **库的合同**：除了少数模块，库都被证明安全，但**大多数还没有功能合同**——比如，依赖「迭代器产出什么」的证明现在做不到。
- **验证过的 FFI**：调用外部函数要把它的合同当公理，而且没有定理覆盖最终的可执行文件；被外部代码调用的程序需要 `proved = False`。
- **完整的证明生成**：有些安全代码生成不了证明；有些合法函数生成的证明过不了检查；非常大的函数和 crate 会超过 AnTT 的步数上限。
- **泛型类型的编译期检查**：类型太大、嵌套太深或包含自己，可能编得过、运行时 abort——**验证过的程序也一样**。
- **调试信息**：可执行文件有函数名，但没有行号表和 unwind 表；内联函数在 profiler 和调试器里显示成调用方的名字。

## 它自己列出的开放问题

顶层 README 的「Open questions」一栏，可以当作「团队自己觉得还没解决的问题」：

| 问题 | 一句话 |
|---|---|
| **Effects** | 合同能说一个函数调什么系统调用、会不会 panic、会不会不终止——但每条语句各有各的机制。能不能在表层语言里统一成 effect system？ |
| **Contract legibility** | 怎么让不熟 AnTT 的人类也能读懂合同？怎么设计采用形式化方法的「pit of success」？ |
| **Proving abort-freedom** | 语义建模了栈和堆溢出，但没有机制排除它们。资源界限怎么写进合同、传给优化后端？ |
| **Proving liveness and constant time** | 能证终止，但证不了 liveness，也证不了时间/旁路的安全性质。 |
| **Proving FFI** | 调 C 就把它的合同当公理，没有定理覆盖得到的可执行文件。能不能跨语言组合定理？ |
| **Rattle for kernel development** | 适合高保证的内核开发，但需要 freestanding target、硬件模型、不符合调用约定的汇编桩。 |
| **More targets** | 目前只支持 x86-64 Linux、没有 glibc；跨架构/跨系统的库怎么证？ |
| **Scaling verification** | 目前验证的是单个用户态 Linux 进程；怎么扩展到大型分布式系统的定理？ |
| **Incremental adoption** | 怎么在已有的 Rust crate 图里逐步采用，或者从 JS、JVM、.NET 这些生态里用？ |
| **Toolchain and package management** | 目前依赖 Bazel 式的 monorepo，没有包注册表。 |

## 什么时候别用 Rattle

| 你的情况 | 为什么 |
|---|---|
| 要部署、或要验证不可信 / 恶意代码 | README 的警告：**没做过安全审计**，不要用于这些用途 |
| 目标不是 x86-64 Linux | 只支持这一个目标（没有 glibc） |
| 需要完整的标准库、包管理、过程宏 | 都没有；标准库「不完整」 |
| 要保证「不会栈溢出 / 堆溢出」 | 资源耗尽仍会 abort；「立刻溢出的程序满足任何合同」 |
| 要 liveness、常量时间、旁路安全 | 自己列在开放问题里 |
| 需要 FFI 的完整定理 | 外部函数的合同变成公理；只验证到 MIR |
| 要验证多进程、跨网络的系统 | 目前只验证单个用户态 Linux 进程 |
| 只是想要内存安全 | Rust 就够了——Rattle 的 Rust 方言也只是「证明安全」这一档 |
| 不想读合同和 `specs/` | 读合同、规格、`lemmas/` 是使用它的前提 |

## 值得关注的三个理由

尽管这么多「别」，它仍然值得关注：

1. **它把整条链都覆盖了**：从源码合同、MIR 语义、验证后端，一直到形式化的 x86 + Linux 模型——这种「端到端」在公开的系统语言里很罕见。
2. **Rust 方言给了一条渐进的路**：`.rs` 文件不改就能证明内存安全；一条函数、一个类型地加合同；`--unproved` 先跑起来。不是「全部重写或不用」。
3. **它押注的方向**：README 那句「当 LLM 写大部分代码时，形式化验证是关键」——`antt` 为 agent 写的代码设计，`skills/` 直接给模型用。这可能是它最值得看的地方。

## 系列回顾

| 篇 | 主题 | 一句话 |
|---|---|---|
| 01 | [变量、类型与初始化](01-basics-types.md) | `let` / `mut`、字面量、类型、复合类型 |
| 02 | [条件、循环与函数](02-basics-control-flow.md) | `if` / `match`、循环、函数、`?`、闭包 |
| 03 | [结构体、枚举与模式匹配](03-basics-structs-enums.md) | struct、enum、`impl`、trait、泛型 |
| 04 | [Vec、String、Option 与标准库](04-basics-std.md) | Vec、String、Option、迭代器 |
| 05 | [Rattle 是什么](05-what-is-rattle.md) | Rust 的形状，证明的里子 |
| 06 | [契约与 Rust 方言](06-contracts-and-rust-dialect.md) | `requires` / `ensures` 和 crate 布局 |
| 07 | [证明怎么写](07-proofs-goals-and-invariants.md) | 目标、事实、策略、循环不变量 |
| 08 | [类型系统](08-types-and-rust-habits.md) | 和 Rust 的七处不同 |
| 09 | [unsafe 与汇编](09-unsafe-asm-and-handwritten-proofs.md) | 逃生门也上锁 |
| 10 | [AnTT](10-antt-proof-assistant.md) | 证明助手、Mathlib、GRH |
| 11 | [MIR 与验证后端](11-mir-and-verified-backend.md) | 合同怎么跟到可执行文件 |
| 12 | [自举](12-bootstrapping.md) | 编译器怎样从 AnTT 里长出来 |
| 13 | [x86 模型](13-x86-model.md) | 在模型里跑 Linux、Doom 和 Lean |
| 14 | [威胁模型](14-threat-model.md) | 「已验证」到底保证了什么 |
| 15 | [三个大示例](15-examples-zlib-raytracer-compiler.md) | zlib、光线追踪、表达式编译器 |
| 16 | 本篇 | 上手与边界 |
| 17 | [Rattle 面向对象](17-oop.md) | 没有继承，怎么多态 |

## 本篇小结

- 上手门槛：x86-64 Linux + AVX2、16 GiB 内存、10 GB 磁盘；从源码构建 4–6 小时（32 GiB 内存）；第一条命令是 `echo hello | bazel run //tests/programs/cat`。
- 缺的东西很多：语言特性、完整标准库、库的功能合同、FFI、完整证明生成、调试信息、包管理。
- 它自己列了 10 个开放问题：Effects、合同可读性、abort-freedom、liveness 与常量时间、FFI、内核开发、更多目标、可扩展性、渐进采用、工具链。
- 什么时候别用：要部署、非 x86-64 Linux、要完整标准库、要资源保证、要 FFI 定理、要验证多进程系统、只要内存安全。
- 值得关注：端到端覆盖、Rust 方言的渐进路径、押注「LLM 写大多数代码」的时代。
- 系列完。下一篇就没有了——回到 [系列索引](index.md)。

---

回到 [Rattle 系列索引](index.md)。
