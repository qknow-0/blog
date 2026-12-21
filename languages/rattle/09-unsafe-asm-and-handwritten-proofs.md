# （九）unsafe 与汇编：逃生门也上锁

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（9/17）。摘录自 GUIDE.md、`rattle/docs/BY_HAND.md`、`rattle/logic/assembly/README.md`。

## 目录

- [生活比喻：刷卡才能进的应急通道](#生活比喻刷卡才能进的应急通道)
- [unsafe 也要证明](#unsafe-也要证明)
- [原始指针：手写分离逻辑证明](#原始指针手写分离逻辑证明)
- [手写证明长什么样](#手写证明长什么样)
- [asm fn：汇编也要过同一张质检单](#asm-fn汇编也要过同一张质检单)
- [汇编能做什么、不能做什么](#汇编能做什么不能做什么)
- [什么时候必须手写](#什么时候必须手写)
- [本篇小结](#本篇小结)

## 生活比喻：刷卡才能进的应急通道

Rust 的 `unsafe` 像墙上写着「紧急出口」的洞：钻过去后果自负。Rattle 的 `unsafe` 像一条装了门禁的应急通道——**门可以过，但得刷卡，还得留下记录**：

- 借用检查器管不到的地方（原始指针、裸内存读写）可以写 `unsafe`；
- 但 `unsafe` 块和别的代码一样**要被验证**：安全与否由逻辑里的证明来说话；
- 没有外部代码（foreign code）的验证程序，**没有未定义行为**——对任何输入、任何线程调度都一样。

## unsafe 也要证明

GUIDE 的原话：`unsafe` 标出借用检查器不够用的地方，然后「we prove safety in the logic instead」。第 5 篇的 `Vec::at` 就是典型：

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

- 调用方证明了 `index < length`，函数才敢直接做指针加法、解引用；
- `unsafe` 块里没有边界检查；安全**不是**靠「这里我保证」（Rust 的口头承诺），而是靠 `requires` 和调用方的证明。

借用检查器本身**不被信任**：它的输出由 AnTT 重新检查。所以 `unsafe` 多出来的负担，最终都落在证明上。

## 原始指针：手写分离逻辑证明

`rattle/docs/BY_HAND.md` 开头说得很直白：

> Code that follows a raw pointer is proved by hand in separation logic, as is some safe code.

也就是说：

- 跟原始指针打交道的代码，**要在分离逻辑（separation logic）里手写证明**；
- 有一部分「安全代码」目前也得手写。

`rattle/library/std` 里一个「必须结束的 `join`」就是「安全代码也要手写」的例子。

分离逻辑的断言在说「你拥有什么」：

| 断言 | 拥有什么 |
|---|---|
| `room c p` | 在 `p` 处有一个 MIR 类型 `c` 的位置（不必有值） |
| `points c q p v` | 这个位置的份额 `q`，持有值 `v`；任何份额可读，只有 `whole` 可写 |
| `raw_bytes p n` | `p` 开始的 `n` 个字节 |
| `own T m v` | 源类型 `T` 的值 `v` 拥有的一切（条款看到的是它的模型 `m`） |
| `place T m p` | 一个持有这种值的位置 |
| `shared T κ m p` | 指向 `p` 的 `&'κ T` 拥有的东西，可复制 |
| `alive τ` | 一个令牌，让生命周期 `τ.lifetime` 不结束 |
| `observed λ π. P` | 关于 `&mut` 最近一次取值 `π` 的事实 |

连接词很简单：`P ∗ Q` 表示两块**分开**拥有；`P ⊢ Q` 是把 `P` 换成 `Q` 的蕴含（可以忘掉一部分）；`itself` 证明 `P ⊢ P`。

`BY_HAND.md` 的入门例子：一个程序用两个指针，一个写、一个读：

```rattle
fn main() -> u8
    ensures { result ≡ 7 }
{
    let mut byte: u8 = 0;
    let start = &raw mut byte;
    unsafe {
        let address = addr(start);
        store(with_addr(start, address), 7);
        load(start)
    }
}
```

## 手写证明长什么样

`goals.f` 这个目标说的是：`f` 的 MIR 在满足合同的前提下满足契约。如果 `proofs/Lib.antt` 里导出一个 `f-by_hand` 的证明，它就**替掉**编译器生成的那份证明（除非 `f` 里有 `prove!`）。

手写证明是一个**脚本（script）**：从一个名字叫 `"pre"` 的状态（前置条件）开始，每一步证明下一条语句成立。

| 源码 | MIR | 步骤 |
|---|---|---|
| `let mut byte` | `with_storage`（因为它要取地址） | `reserving` 给出 `"byte"`（一个 `room`）和 `"storage"`（释放权） |
| `= 0` | `store` | `storing` 把 `room` 变成 `points` |
| `&raw mut byte` | `address_of` | `addressing` 需要知道这个位置是对齐的等；`learn` 从 `room` 得到它 |
| `addr`、`with_addr` | `assign` | `assigning` 算出各个值 |
| `store` | `store` | `storing` 需要 `room`：`points_room` 把 0 忘掉 |
| `load` | `load` | `loading` 从 `"byte"` 读出 7 |
| `byte` 作用域结束 | `with_storage` 结束 | `releasing` 交出 `"byte"` 和 `"storage"` |
| 返回 | `return` | `returning` 找到值；`leaving` 从列出的名字证明后置条件 |

写手写证明的时候，`bazel run //PACKAGE:NAME.dev -- --only PREFIX` 只重查这些函数和它们用到的函数。`?` 放在没写完的脚本末尾，报错会把那里的目标打成一长行。

## asm fn：汇编也要过同一张质检单

`rattle/logic/assembly/README.md` 的开头：

> An `asm fn` is an ordinary function with machine code that is proved to give the same answer.

它给「编译器写不好的内核」用——而它**不是语言的逃生门**：代码只能对参数做计算。最小的样子：

```rattle
#[total]
asm fn add_scaled(to: &mut [u32], from: &[u32], scale: u32)
    requires { length to.old ≡ length from.now }
    ensures { specs.IsScaledSum to.old from.now scale to.new }
    for "x86-64-v3" { specs.in_avx2 }
{
    // 参照实现，用 Rattle 写
}
```

它的四个支柱：

- **代码是一个 AnTT 项**：一串指令，所以函数可以展开或生成它；
- **代码和参照实现共用一份合同**，而合同只允许一个答案；只要 `requires` 成立，二者就对得上（除非某一方 abort，比如堆、栈不够）；
- **判定覆盖代码**：如果构建的处理器能跑它，程序里就把代码放在参照实现的位置，并在一台小机器上运行；后端的证明说明 x86-64 遵守这台机器；
- **unproved 构建跑的是参照实现**，就像解释器那样。

zlib 示例的 `assembly` 变体就用了六个 `asm fn` 内核；README 原话是「even the inline AVX-512 assembly is proved」。

## 汇编能做什么、不能做什么

`asm fn` 的约束（来自 assembly README 的 Limits）：

- 只能是自由函数、total、非泛型；参数和返回值是至多 64 位的标量，可以借用标量、数组、切片、`Simd` 和某些结构体。
- 参照实现只能碰自己的参数；程序里不能碰系统调用、线程、原子操作、可写静态变量或间接调用。
- **规模有限**：几千条指令可以；3 万条时 AnTT 会耗尽栈；一个程序可以有 2,000 个这样的函数，3,000 个就会让判定超出步数。
- 不能调用任何东西，不能读越切片末尾；没有 `push`、`pop`、整数除法；没有 AES、SHA、ADX。
- 模型的机器有些标志位不知道；没有定义常量时间（constant time）。
- AVX-512 只按 512 位工作；带 AVX-512 的 `asm fn`，其判定只在支持的处理器上成立。

写一个 `asm fn` 要三步：写机器码或 `specs/` 里的 `Body`；像普通函数一样证参照实现；证 `Implements`（`f-asm-by_hand`）——说出答案是什么、证合同只允许这个答案、再跑一遍代码。

## 什么时候必须手写

- **原始指针 / `unsafe` 裸内存操作**：分离逻辑手写证明。
- **部分安全代码**：目前也得手写，比如某些「必须结束」的线程 `join`。
- **手写证明没有工具的地方**（BY_HAND 的「What has no tool yet」）：没有一个模块导出所有步骤；没有「借出两部分、保留剩下的」的步骤（先切分）；某个界的位置变了，引用的位置也会变；一些库的分配器用到的引理是私有的，自己的分配器要抄一遍。

反过来，`unsafe` 多出来的风险也不该被低估：威胁模型里专门有一节讲「unsafe 代码可能在你意想不到的地方用到已释放的内存」。第 14 篇会把整张「可信基」的账算清楚。

## 本篇小结

- `unsafe` 不是「我说了算」：`unsafe` 块和别处一样要被验证。
- 原始指针要在分离逻辑里**手写证明**；断言描述「你拥有什么」，`P ∗ Q` 是分开拥有，`P ⊢ Q` 是蕴含。
- 手写证明是一步步的脚本：`f-by_hand` 替掉编译器生成的证明。
- `asm fn` 是带机器码的普通函数：代码和参照实现共用一个只允许一个答案的合同，判定覆盖代码。
- 汇编的限制很多：几千条指令、不能调用、没有整数除法、常量时间还没定义。
- 有些安全代码目前也得手写；手写证明的工具还不完整。
- 下一篇：给合同写证明的助手 AnTT 到底是什么。

下一篇：[（十）AnTT：给程序写合同的证明助手](10-antt-proof-assistant.md)。
