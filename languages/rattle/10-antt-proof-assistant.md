# （十）AnTT：给程序写合同的证明助手

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（10/17）。摘录自 `antt/README.md`、`antt/docs/overview.md`、`antt/mathlib/README.md`。

## 目录

- [生活比喻：数学的公证处](#生活比喻数学的公证处)
- [AnTT 是什么](#antt-是什么)
- [那个 Bag 的例子](#那个-bag-的例子)
- [为什么它和 Lean 不一样](#为什么它和-lean-不一样)
- [规模：Mathlib 与 GRH](#规模mathlib-与-grh)
- [可信基与两个 kernel](#可信基与两个-kernel)
- [怎么用：antt check 与 antt-core](#怎么用antt-check-与-antt-core)
- [它有多新](#它有多新)
- [本篇小结](#本篇小结)

## 生活比喻：数学的公证处

如果把 Rattle 的合同比作一份需要公证的文书，AnTT 就是**公证处**：

- 它不关心你的程序跑得多快，只检查「这份证明是否真的证明了这个命题」；
- 它有**一个小而慢的复核窗口**（第二个 kernel）：重要的公证书可以换个窗口再核一遍；
- 它的语言和人类常用的数学写法不太一样——更精确，也更啰嗦；
- 公证处自己也只开了几个月，它对自己的薄弱环节（缓存、新 kernel）说得很坦白。

## AnTT 是什么

AnTT（读作「ant」，蚂蚁）是一个**证明助手**，实现的是**直谓的笛卡尔立方类型论**（predicative Cartesian cubical type theory），最直接的灵感来自（Cubical）Agda 和 cooltt。它被用来写 Rattle 的合同层和证明层。

README 里它对自己的定位很有意思：

> AnTT is designed for large-scale verification projects consisting primarily of agent-authored code.

——为「主要由 agent 写的、大规模的验证项目」设计。这体现在它的隐式参数和 instance 求解器上：**倾向于可预测的算法**，代价是有时用户得自己多写注解。

它自报的几个特性：

| 特性 | 说的是什么 |
|---|---|
| 表达力强的类型 | 支持索引类型、高阶归纳类型（HIT）和带计算内容的 univalence；经典公理（如排中律）可以按项目选择开启 |
| 好性质 | 类型检查和定义等价性在代换下稳定；策略是双向类型检查器里的规则；**和 Lean 不同，没有可变的 goal 状态**；可约性用 Gratzer 等人的 controlled unfolding 管理 |
| 规模 | 类型检查是并行的、按声明缓存的；定义**默认不透明**；冷启动检查一遍 Mathlib 的翻译，在 16 核上大约 6 分钟（初步数据） |
| 小 kernel | 一个极小的 kernel 会**重新检查** elaborator 产出的每一个项 |
| 可嵌入 | 以 Rust 库的形式打包；宿主可以加模块、语法、策略插件，或者调用 parser、elaborator、kernel |

```mermaid
flowchart LR
    SRC["AnTT 源码<br/>（Rattle 的 specs/ 与 proofs/）"] --> ELAB["elaborator"]
    ELAB --> TERM["核心项"]
    TERM --> K1["快 kernel（judge）<br/>antt check 的判定"]
    TERM --> K2["慢 kernel（proved）<br/>antt-core 复核"]
```

## 那个 Bag 的例子

README 用「无序的有限自然数多重集」当例子——一个**高阶归纳类型**（HIT）：

```antt
from std.Nat use add_left_comm, zero, ℕ, ◌+◌
from std.Path use refl, ◌≡◌

infixr 5 ◌∷◌
data Bag : Type 0 where
  [] : Bag
  ◌∷◌ : ℕ → Bag → Bag
  -- A path constructor establishing that `Bag` is unordered
  swap : (x y : ℕ) (xs : Bag) → x ∷ y ∷ xs ≡ y ∷ x ∷ xs

sum : Bag → ℕ
sum [] = zero
sum (x ∷ xs) = x + sum xs
-- Goal               : sum (x ∷ y ∷ xs) ≡ sum (y ∷ x ∷ xs)
-- Goal (normal form) : x + (y + sum xs) ≡ y + (x + sum xs)
-- add_left_comm      : (n m k : ℕ) → n + (m + k) ≡ m + (n + k)
sum (swap x y xs i) = add_left_comm x y (sum xs) i

total : sum (7 ∷ 8 ∷ 9 ∷ []) ≡ 24
-- `sum` is opaque to the normalizer unless we ask to unfold it
unfolding sum
total = refl
```

几个看点：

- `data Bag` 除了构造子 `[]` 和 `∷`，还有一个**路径构造子** `swap`：`x ∷ y ∷ xs` 和 `y ∷ x ∷ xs` 之间有一条「路径」，所以 `Bag` 是无序的。
- 证明 `sum` 对 `swap` 也成立，要用到加法交换律的引理 `add_left_comm`。
- **定义默认不透明**：`sum` 对 normalizer 不透明，除非你写 `unfolding sum` 才展开——这就是 controlled unfolding。

## 为什么它和 Lean 不一样

README 和 overview 里点出了几处刻意的设计选择：

- **没有可变的 goal 状态**。策略可以依赖期望的类型和上下文，但它实现的是双向类型检查器里的规则（检查或合成），不是改一个全局的 goal 栈。
- **controlled unfolding**（Gratzer 等）：比 Lean 的 `opaque` 声明或模块更灵活，也不像 `@[irreducible]` 那样只是给 elaborator 一个提示。
- **默认不透明**：定义默认不被展开，避免「意外展开」破坏缓存。
- **按声明的并行缓存**：缓存会考虑被调用的定义有没有被展开。
- **instance / 隐式求解可预测**：为 agent 用户设计——宁可多要注解，不要不可预测的猜测。
- **允许的经典公理**：`Prim.Axiom.lem`（排中律，只用于命题）和 `Prim.Axiom.ac`（选择，只用于集合），按 crate 选择开启，verdict 会打印。

## 规模：Mathlib 与 GRH

`antt/mathlib` 里放了两份从 Lean 翻译来的大东西：

| 内容 | 规模 |
|---|---|
| **Mathlib** | 几乎整个 Lean Mathlib 的 AnTT 库：除策略和已弃用名字外，230,940 条定理里只缺 88 条 |
| **广义黎曼猜想（GRH）** | 把一份已有的 Lean 证明（`lsernau/grh-lean`）翻译成 AnTT 并检查；1.4 GB 证明项，需要在你自己机器上生成 |

- 那份 GRH 证明的仓库致谢写着：**证明是 Levent Alpöge 的，与 Claude 一起完成；Lean 文本由 Claude（AI）写成。** README 特意说：**这些都不是新的数学**，而且这份证明**还没有经过同行评审**。
- 跑一遍的代价（Mathlib 的 README）：在 16 核上 `grh` 大约 10 分钟、26 GiB 内存、9 GB 磁盘，之前还要花约 1 小时构建 Lean 证明；只检查 Mathlib 库不需要 Lean。
- 它要你信任的东西：GRH 的命题写在约 50 行 AnTT 里（基于 AnTT 自己的实数），加上两个 kernel、两个公理和检查脚本——**不需要信任 Lean 或翻译器**。
- Mathlib 的翻译不需要 Lean 编译产物就能检查；冷启动 16 核约 6 分钟（初步数据）——这是 AnTT 拿来说「我能扛大项目」的资本。

## 可信基与两个 kernel

AnTT 有**两个 kernel**：

- **快 kernel**（`kernels/judge`）：`antt check` 的日常判定用它；
- **慢 kernel**（`kernels/proved`）：`antt-core` 用它**重新检查**已经完成的文件；它通过 Aeneas 从 Rust 翻译到 Lean，有一个（未发表的）定理说：它接受的、不含公理的定义集合有模型，所以不会证明 `⊥`。

`antt check` 信任的东西（README）：

- 快 kernel、序列化器和把项交给它的代码；
- 之前运行的缓存；
- 启用的 native extensions；
- 第三方 crate：`libc`、`num-bigint`、`mimalloc`；
- Rust 工具链；
- elaborator 和插件把源码变成「你以为的那个命题」——**没有任何第二个程序检查这一步**。

重要的定理可以这样复核：

```bash
export ANTT_CACHE_DIR=$(mktemp -d)
antt check src
antt-core --show NAME $ANTT_CACHE_DIR
```

`antt-core` 用慢 kernel 重新检查 `antt check` 写下的核心项，并打印 `NAME` 的类型（传递闭包）的展开形式，让你对照命题。注意：`antt-core` 不读项目文件，项目用到的 native extensions 和公理要通过 `--allow-native-ext`、`--allow-axioms` 传给它。

## 怎么用：antt check 与 antt-core

- 构建：`cargo build --release -p antt -p antt-core`；会通过 rustup 取 `rust-toolchain.toml` 里钉住的 Rust 1.99 nightly；还需要 C 编译器（编 mimalloc）。约 15 分钟、9 GiB 内存。
- 常用命令（overview）：`check`、`report`（JSON）、`print`、`nf`、`type`、`info`、`tokens`、`fmt`、`lsp`、`interface`；`antt-core` 是第二个程序，不用 elaborator，只重查已完成的文件。
- **要一个「算数的」判定**：用一个空的缓存目录（`ANTT_CACHE_DIR`，绝对路径）或者 `--no-cache`——AnTT 自己说，**缓存是它最弱的一环**，已知的「假命题被接受」里有超过一半是从缓存来的。
- 和 Rattle 的关系：Rattle 的 `specs/`、`proofs/` 都是 AnTT 文件；Bazel 集成会用到 interface files——又一种缓存。

## 它有多新

AnTT 的 overview 自己列了账，而且很不客气：

- **Research preview**，不维护、不接受贡献；两个 kernel 和 elaborator 的核心**只有几天到几周**；
- 「**没有人逐行读过 kernel**」；
- 自 8 月 31 日以来，已知的 wrong yes（被接受但本不该被接受、或读成了另一个意思的文本）**至少 591 个**——主要是他们自己用构造出来的文本攻击时发现的；
- 其中 **31 次是假命题被检查通过**（4 次在主 kernel），**8 个仍未关闭**；缓存的 stale yes 等也还在；
- 它把自己和 Lean、Agda、Verus 放在一张表里比：Lean 的 kernel 是未验证的代码，AnTT 的主 kernel 也是；AnTT 的「已证明」kernel 证明的是它自己的一套规则（更宽松/更严格都有），**不能直接推出 AnTT 规则本身的一致性**；证明没发表。

这些数字在读「verified」这个词时很重要：**Rattle 的可信基里就包括 AnTT 的 elaborator 和 kernel**，所以 Rattle 的保证上限，就是这里的账。

## 本篇小结

- AnTT 是给 Rattle 写合同和证明的证明助手：直谓笛卡尔立方类型论，灵感来自 Cubical Agda 和 cooltt。
- 它面向「agent 写的、大规模验证项目」：没有可变 goal 状态、默认不透明、controlled unfolding、按声明缓存。
- `Bag` 例子展示了高阶归纳类型和「默认不透明」的 `unfolding`。
- 规模上翻译了几乎整个 Mathlib（230,940 条定理里缺 88 条）和一份 GRH 证明（1.4 GB 证明项，未同行评审）。
- 两个 kernel：快的日常用，慢的（经 Aeneas 翻译）复核；可信基包括 elaborator、缓存、native extensions 和工具链。
- 它很新，而且自己把「已知问题」列得很清楚——第 14 篇会把它和 Rattle 的威胁模型拼起来看。

下一篇：[（十一）MIR 与验证后端：合同怎样跟到可执行文件](11-mir-and-verified-backend.md)。
