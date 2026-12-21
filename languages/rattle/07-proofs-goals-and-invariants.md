# （七）证明怎么写：目标、已知事实与循环不变量

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（7/17）。代码摘录自仓库的 GUIDE、REFERENCE 与 `skills/rattle/SKILL.md`。

## 目录

- [证明就是填一个结构体](#证明就是填一个结构体)
- [生活比喻：改卷子](#生活比喻改卷子)
- [证明循环](#证明循环)
- [目标、事实和策略](#目标事实和策略)
- [循环不变量与 measure](#循环不变量与-measure)
- [不变量、模型与 ghost 字段](#不变量模型与-ghost-字段)
- [一个完整的循环例子](#一个完整的循环例子)
- [策略与引理](#策略与引理)
- [写证明的几条纪律](#写证明的几条纪律)
- [本篇小结](#本篇小结)

## 证明就是填一个结构体

第 6 篇的 `max` 有一份 `ensures`。编译器把它变成**证明义务**，生成一个记录类型 `needs.max-needs`——`max` 的每个目标占一个字段。**证明一个函数，就像把这个结构体的每个字段填上值**。

GUIDE 给的 `proofs/Lib.antt`：

```antt
from RattleGenerated.Prelude use ThisTarget
mod proofs ⦃this_target : ThisTarget⦄ where

use Rattle.a.crate.needs as needs
from std.Logic use inl, inr

pub max {𝓁} : needs.max-needs {𝓁}
max = record { returns = λ known. elim known.if-x-y.branch [ inl way ↦ grind_qf | inr way ↦ grind_qf ] }
```

逐段看：

- `needs.max-needs`：编译器给 `max` 生成的目标（`needs` 是生成的模块，仓库里没有它的文本）。
- `λ known. ..`：闭包；`known` 里是这一刻能用的事实。`known.if-x-y.branch` 说明 `if` 走了哪一边。
- `elim` 像 `match`，对 `if` 的每个分支给一个分支：`inl way ↦ ..`、`inr way ↦ ..`。
- `grind_qf` 是一个策略（tactic）：用等式和算术去搜一个证明。

每个证明文件开头都长这样：前两行固定，证明名后面带一个 `{𝓁}`（宇宙层级）并一路传下去。`mod` 后面的名字只在 `Lib.antt` 里叫 `proofs`，其他文件通常用自己的文件名。

## 生活比喻：改卷子

把证明想成一张已经批改过的卷子：

- **目标（goal）** 是题目：「证明返回值等于 `max x y`」；
- **已知（known）** 是题目给的条件：`x < y` 这一支、或另一支；
- **策略（tactic）** 是解题套路：`grind_qf` 负责「用等式和算术搜一下」，`auto` 是一整套常用套路；
- 你能做的，是把自动批改没做出来的题**一题一题补上**；`?` 就是「这题先空着」——批改（构建）会把缺什么印出来。

卷子上没做的题是常态，不是失败。仓库的原话：**「Open goals are normal」**，做好跑二十遍以上的准备。

## 证明循环

`skills/rattle/SKILL.md` 把这套流程写成了循环：

1. 写 spec、代码和合同；在 `proofs/Lib.antt` 里放默认策略那一行。
2. 在 Bazel 模块根目录跑 `bazel run //PACKAGE:NAME.dev`；想只看某几个函数，加 `-- --only PREFIX`。小 crate 几秒就出结果，每次编辑后都跑。
3. 输出会列出每个未了结的目标、它能用的事实，以及可以粘贴的文本。**不要猜名字，复制它。**
4. 先给每个循环写不变量；再看策略还留下什么。
5. 对每个剩下的目标，先问：按印出来的事实，它是不是真的？
   - 不是：加强不变量，或者加强被调函数的 `ensures`（调用方永远看不到函数体）；
   - 是：把引理加进策略的规则集，或者单独回答这个目标。
6. `bazel build` 退出码为 0 才算完。`.dev` 不给判定；测试用 `NAME.tests.dev`。

```mermaid
flowchart TB
    A["写 spec / 代码 / 合同"] --> B["bazel run //PACKAGE:NAME.dev"]
    B --> C{"有未了结的 goal？"}
    C -->|"有"| D["读 goal 与 known 事实"]
    D --> E{"按已知事实，它成立吗？"}
    E -->|"成立"| F["加引理 / 用策略回答这个 goal"]
    E -->|"不成立"| G["加强不变量或 callee 的 ensures"]
    F --> B
    G --> B
    C -->|"没有"| H["bazel build 退出 0"]
    H --> I["完成"]
```

## 目标、事实和策略

**目标从哪来。** `Rattle.CRATE.crate.needs` 装每个函数的目标；`Rattle.CRATE.crate.given` 装 `Invariants.antt` 给它的东西。`Invariants.antt` 里给函数一个 `record`，字段就是循环的不变量和 measure。

**一个默认策略。** 在 `proofs/Lib.antt` 里写一行，让策略自动尝试你没回答的每个目标：

```antt
pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
```

或者用一个规则集（rule set）：

```antt
pub ruleset default_tactic = (auto, append-nil, append_assoc)
```

**事实的名字。** 输出里的事实形如 `known.STEP.FIELD`：

| 事实 | 例子 |
|---|---|
| `requires` | `known.requires`（有多个条款时是 `.NAME` 或 `.unnamed-2`） |
| 循环不变量 | `known.loop-i.invariant` |
| 被调函数的承诺 | `known.push.ensures.value` |
| 逐元素事实 | `known.element-xs.is`、`known.i.is` |

写错字段名（比如 `known.zzz`）会在报错里把全部字段列出来——照抄即可。

**分支之后要 `elim`。** 过了一个 `if` 或 `match` 的汇合点，用：

```text
elim known.if-x-y.branch [ inl way ↦ .. | inr way ↦ .. ]
```

或 `known.match-e.branch`。分支自己的事实是 `way.STEP.FIELD`。

**`prove!`：一次证明，多处使用。**

```rattle
let (left, right) = (a / 2, b / 2);
prove! { left + right < 256 };
left + right
```

它加一个叫 `prove` 的目标，后面的目标把事实当成 `known.prove` 用；这段代码从不运行，也不进合同。

**`?` 和 `{! e !}`。** 没写完的证明写 `?`，构建会把你需要补的东西打印出来；`{! e !}` 是探针，报错还会说 `e` 是否合适。

## 循环不变量与 measure

循环的**不变量**（每一次迭代都成立的事实）放在 `proofs/Invariants.antt` 里；如果循环必须结束，还要给一个**递减的 measure**。

规则（来自 SKILL.md）：

- 循环的名字：`for` 循环用循环变量名；`while` 用条件里的第一个变量；也可以用标签 `'scan: while`，字段名就变成 `scan`。
- 对切片或 `Vec` 做 `for x in` 的循环，`now.x-iterator` 是**还没遍历的列表**；这种循环最好证，规格直接对列表递归。
- 对 `a..b` 循环有 `now.i` 和 `now.i-end`；用下标写的循环，规格写成 `get_or` 或 `take i` 更顺。
- **total 代码**里的 `while`、`loop` 还要一个 `loop-i-measure`；`for` 一般不需要。
- 不变量里，`&` 变量写 `now.xs.now`，measure 里写 `now.xs`；`&mut` 的当前值是 `now.v.old`，进入函数时的值是 `now.args.v.old`，measure 看到的是 `now.v`。
- 一个循环只保留它不变量说过的东西：该带上的边界（`now.low ≤ now.high`）、长度、被改过结构体的自身不变量，都要写。
- 需要结束的递归函数 `f`，要写 `abbrev pub f-size`。要在 total 代码里 drop 一个递归类型：标 `#[derive(Drop)] #[total]`，并给出 `T-impl-Drop-drop-size`。
- 泛型函数先接泛型参数：`abbrev pub f {𝓁} : (g : _) → f-given {𝓁, _} g`。

## 不变量、模型与 ghost 字段

类型也可以有合同。**不变量**（invariant）是「这个类型的每个值都保证成立」的事实；**模型**（model）是合同里代表这个值的数学值。GUIDE 的 `Even`：

```rattle
use std::marker::Model;

#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}

impl Model for Even {
    ghost Value = { ℕ };
    ghost Even = { λ n. n };
}

impl Even {
    #[total]
    pub fn new() -> Even
        ensures { result ≡ 0 }
    {
        Even { n: 0 }
    }
}
```

- `even` 是 `ghost` 字段，**只存在于证明里**：创建或修改 `Even` 的代码要证明它；拥有 `Even` 的代码可以直接假设它。
- `Value` 说：合同把 `Even` 看成一个自然数。后一行说这个自然数怎么从字段算出来（`λ n. n` 就是 `|n| n`）。
- 所以 `new` 的合同可以简单写 `result ≡ 0`。

`traits` 也可以有 ghost 成员，REFERENCE.md 里有写法。

## 一个完整的循环例子

REFERENCE.md 的「A loop」：一个 crate 叫 `spikes`，`specs.above` 数一个列表里大于 limit 的数有几个。

```antt
abbrev pub above : ℕ → List ℕ → ℕ
above _ [] = 0
above limit (x ∷ rest) = cond (ltb limit x) 1 0 + above limit rest
```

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

它的 `proofs/Invariants.antt`：

```antt
from RattleGenerated.Prelude use ThisTarget
mod invariants ⦃this_target : ThisTarget⦄ where

from Rattle.spikes.crate.given use count_above-given
from Rattle.spikes.specs use above
from Prim.Native.Nat use ℕ, ◌+◌, ◌-◌, ◌≤◌
from native.List use length, take
from std.Path use ◌≡◌

abbrev pub count_above {𝓁} : count_above-given {𝓁, _}
count_above = record {
  loop-x = λ now. (now.count + above now.limit now.x-iterator ≡ above now.limit now.readings.now) × (now.count + length now.x-iterator ≤ length now.readings.now);
}
```

读法：循环变量是 `x`，所以字段叫 `loop-x`；`x-iterator` 是还没遍历的列表。不变量的**前半句**给出 `ensures`（已数的 + 剩下的 = 全部）；**后半句**说明 `count` 不会溢出。默认策略能证掉每个目标，所以这个循环不需要 measure。

需要 measure 的循环，会有第二个字段，比如 `loop-index-measure = λ now. length now.bytes - now.index`。

## 策略与引理

SKILL.md 给了一张「要证什么 → 加什么」的表：

| 要证 | 加到规则集，或 `grind` 的调用里 | 来自 |
|---|---|---|
| `get_or`、push/pop、切片的 `==` | `with_elements`、`with_lists` | `Rattle.core.specs.Lemmas.Auto` |
| `1 << k` | `with_powers` | 同上 |
| `++`、`take`、`drop`、`set` 的 `get_or` | `elements`、`lengths` | `native.List` |
| `get_elem?` 的同类事实、下标循环、交换 | `at_front`、`at_back`、`at_take`、`at_set_same`、`at_set_other`、`take_next`、`drop_next`、`swap_permutes` | 见 SKILL 的 import 块 |
| 字里的一位（`test_bit`）、掩码 | `digit_laws`、`bit_laws` | `native.Bits` |
| 迭代器适配器与 `collect` | `with_iterators` | `Rattle.alloc.specs.Lemmas.Collecting` |
| 哈希表 | `with_maps` | `Rattle.std.specs.Lemmas.Lookups` |
| SIMD lane | `lanes` | `Rattle.core.specs.Lemmas.Numbers.Simd` |
| 有符号除法 | `signed` | `Rattle.core.specs.Lemmas.Numbers.Integers.Signed` |

**策略不做归纳（induction）。** 关于你的 spec 的事实，要自己证成引理，再加进 `default_tactic`（必须是 `pub`）：

```antt
pub below-append : (limit : ℕ) (xs ys : List ℕ) → below limit (xs ++ ys) ≡ below limit xs ++ below limit ys
below-append _ [] _ = refl
below-append limit (x ∷ xs) ys = grind (append_assoc, below-append limit xs ys)
```

`grind` 到上限不等于目标不成立。把它切成带类型的小步：`let step : a ≡ b = grind_qf only (known.push.ensures.value) in grind only (step, ..)`。`suc i` 和 `i + 1` 不是 `refl` 相等的，要 `grind` 或 `omega` 来帮你换。

找现成的引理：SKILL 的 `references/lemmas.md` 列了列表、位、浮点的常用引理；也可以 `grep` 仓库里的 `rattle/library/*/specs`、`antt/lib`。

## 写证明的几条纪律

SKILL.md 里明说的，提炼一下：

- **未了结的目标是常态**，做好跑二十遍以上。
- **不要用弱化合同、加强 `requires`、加 `proved = False`、`unproved` 或 `axioms` 来换一个「过」**——除非你明知道自己在干什么。
- 证不出来，就把它留着的 goal 和原因说清楚。
- 名字一律从输出里复制；不要猜。
- 先写循环不变量，再写别的。
- 长引理放 `proofs/NAME.antt`，在 `proofs/Lib.antt` 里写 `pub mod NAME`（`Invariants` 除外）。

## 本篇小结

- 证明 = 填 `needs` 记录：每个目标一个字段；`λ known. ..` 里是已知事实。
- `grind_qf`、`auto` 是策略；`?` 是空着的题，构建会告诉你缺什么；`prove!` 一次证明、多处使用。
- 循环不变量写在 `proofs/Invariants.antt`；total 循环还要 measure。
- `ghost` 字段是不变量、`Model` 是数学值；`Even` 的例子是模板。
- 策略不做归纳：先证引理，再加进 `default_tactic`。
- 纪律：不要弱化合同换「过」；证不出来就说清楚哪个 goal。
- 下一篇：Rattle 的类型系统和 Rust 到底有哪几处不同。

下一篇：[（八）类型系统：Rattle 和 Rust 的七处不同](08-types-and-rust-habits.md)。
