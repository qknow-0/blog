# （十一）MIR 与验证后端：合同怎样跟到可执行文件

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（11/17）。摘录自 `rattle/README.md`、`rattle/compiler/backend/refinement/README.md`、GUIDE.md 与 THREAT_MODEL.md。

## 目录

- [生活比喻：从厨房到餐桌的配送单](#生活比喻从厨房到餐桌的配送单)
- [合同是关于 MIR 的](#合同是关于-mir-的)
- [后端的定理：IsCompiledFrom](#后端的定理iscompiledfrom)
- [定理的范围与限制](#定理的范围与限制)
- [可信的前端](#可信的前端)
- [证明义务是怎么来的](#证明义务是怎么来的)
- [本篇小结](#本篇小结)

## 生活比喻：从厨房到餐桌的配送单

把编译器想成一家餐厅：

- **前端**（源码 → MIR）是**点单员**：把客人潦草的手写单翻译成后厨的标准单。这一步没有被验证——如果点单员看错了字，后面全错。
- **MIR** 是**后厨的标准单**：它有完整的、形式化的语义——「这道菜到底是什么意思」写得清清楚楚。
- **合同和证明**都是**关于这张标准单**的：不是关于客人手写的那几行字。
- **后端**（MIR → 可执行文件）是**配送**：它有一个定理，保证送出去的成品和标准单是同一道菜——每一趟「公平的运行」都对应标准单上一趟公平的运行。
- **x86 模型**是**餐桌**：定理的落点，一个形式化的 x86 + Linux。

前厅会看错单、后厨到餐桌的路上也会被杀掉——这些都在「限制」里写着。

## 合同是关于 MIR 的

顶层 README 的说法：

> Rattle has fully defined formal semantics on its MIR, the compiler's intermediate representation, and a function's contracts are lifted into proof obligations over its MIR.

翻译过来：

- **MIR 有完整的、形式化的语义**（不是「大致这样」）；
- 一个函数的**合同被提升为关于其 MIR 的证明义务**。

为什么强调 MIR 而不是源码？因为「源码语言还没有定义语义」：

> Because the surface language does not currently have defined semantics, the frontend's compilation of Rattle source to MIR is trusted.

——源码到 MIR 这一步（前端）是**可信的**，不在证明的覆盖范围里。第 14 篇会把这条算进可信基。

之后的流程是（`rattle/README.md`）：

1. 编译器把每个函数变成证明义务；
2. **借用检查器**能解决的那部分常规义务，直接解决；
3. 剩下的留给策略（tactic）或手写证明；
4. 后端把 MIR 降到 x86 Linux 可执行文件——**每个后端都要证明自己保住了原程序的语义**。

## 后端的定理：IsCompiledFrom

`rattle/compiler/backend/refinement/README.md` 定义了一条定理 **`IsCompiledFrom`**：每个后端的源码**证明**它给一个验证过的构建产出的可执行文件满足这条定理，从而把合同一路带到「我们的 x86-64 + Linux 模型上的进程」。

定理说的是：

> Every fair run of the executable corresponds to a fair run of its MIR, unless the process is killed.

展开一点：

- 除非进程被杀，**可执行文件的每一次公平运行**都对应**它 MIR 的一次公平运行**；
- 每个线程发出的系统调用相同（除了运行时自己的那些：内存、线程、等待）；
- 请求和应答按同样的顺序出现；
- 两边以同样的方式结束。

因为运行可以是无限的，所以这条定理**同时保住了终止性和无死锁**，还有安全性——虽然溢出算作「终止」。

定理只适用于 **MIR 不会 fault 的程序**——「验证过一个程序」建立的就是这个。它**不覆盖带 foreign code 的程序**。

## 定理的范围与限制

refinement 的 README 把「不保什么」列得很细：

| 限制 | 含义 |
|---|---|
| 溢出 | 可执行文件可能因为**栈不够**在任意调用处 abort，或因为通用代码的类型表没地方而 abort。**一个立刻溢出的可执行文件照样满足定理**——所以还是要跑一遍，才知道它真的在前进 |
| 内存与线程 | Linux 可以拒绝分配；定理只约束总的请求量 |
| 信号 | 进程随时可能被杀：`main` 的 `ensures` 对此什么也没说。安全性一直成立到收到 `SIGKILL`、`SIGTERM` 这类信号之前；但某个信号（比如带线程的程序收到 `SIGQUIT`）之后就不保证了 |
| 系统调用 | 定理描述程序**发出**什么调用，而不是它们对世界的影响（文件最后是什么内容）；调用也可能一直挂着 |
| 时间 | 没有任何东西约束可执行文件跑多久 |

它还假设了一串环境条件（来自 README 与 THREAT_MODEL）：

- 处理器是 **x86-64-v3**（构建要求 AVX-512 时再加上它），kernel 按 **Linux 6.18** 的意图行事，且两者都没有 bug；
- 没有线程被饿死（实时调度和 deadline 调度可以饿死线程，所以允许它们但不保证）；
- 可执行文件在运行时不变，没有被挂 uprobe；
- 程序不会通过 `/proc/self/mem` 打开自己的内存，不打开 `/proc`、`/sys` 里的东西（**这些没有任何证明检查**，任何路径都可能是指向它们的符号链接）；
- 文件描述符 0、1、2 启动时是开着的；
- 没有 seccomp 过滤器挡住程序能到达的系统调用；
- 只会来 `SIGPIPE`、程序订阅的信号和普通的致命信号；
- vDSO 的 `clock_gettime` 像系统调用一样工作，且最多用 4,088 字节栈；
- 还有一条他们没有证完的：如果 Linux 在冻结进程后重启系统调用，调用的输入没有变。

## 可信的前端

前端是「可信基」里的大块头。THREAT_MODEL.md：

> Proofs are about MIR, so a bug in lowering source to MIR or in reading a contract means that we verify the wrong program or statement.

——证明是关于 MIR 的：**如果前端把源码降到 MIR 时出了 bug，或者读合同时读错了，我们验证的就是另一个程序、另一个命题**。

同一页还说：

> The front end's correctness is best effort, and it silently miscompiles some programs.

——前端的正确性是**尽力而为**，它会**悄悄错译**一些程序（例如，选了一个和你想的不一样的方法）。这些程序**仍然可以通过验证**：证明描述的是前端产出的 MIR，而不是你读到的源码。

但前端也有一条好消息（`rattle/README.md`）：前端**被证明内存安全**（除了它调用 AnTT 的部分），只是「正确」这件事没有被证明。

## 证明义务是怎么来的

把上面几篇拼起来，从「合同」到「验证过的可执行文件」这条链是这样的：

```mermaid
flowchart TB
    A["src/*.rt<br/>函数 + requires / ensures"] --> B["前端<br/>降到 MIR"]
    B --> C["MIR<br/>形式语义"]
    C --> D["证明义务<br/>AnTT 命题"]
    D --> E["借用检查器<br/>常规义务"]
    D --> F["策略 / 手写证明"]
    E --> G["AnTT 检查 proofs/"]
    F --> G
    C --> H["后端<br/>IsCompiledFrom 定理"]
    H --> I["x86-64 Linux 可执行文件"]
    I --> J["x86 / Linux 模型<br/>（模型的假设）"]
```

几个容易忽略的细节：

- **借用检查器和证明生成器不被信任**：它们出了错，最坏是「好程序拿不到证明」，**不会**变成假定理——因为它们的输出最后由 AnTT 重新检查。
- `goals.f` 这个目标说的是：`f` 的 MIR 在满足合同的前提下满足契约（见第 9 篇的 BY_HAND）。
- 构建时 `o3 = True` 只是让后端去优化；**验证是对 MIR 做的**，和后端优化无关。
- 用 `unsafe`、`asm fn` 或 foreign code 的程序，这条链的落点会变：`asm fn` 的判定覆盖机器码本身（第 9 篇）；foreign code 的合同变成公理，定理只到 MIR（第 14 篇）。

## 本篇小结

- 合同和证明都是**关于 MIR 的**；MIR 有完整的形式语义；前端（源码 → MIR）**可信但不被验证**。
- 后端的 `IsCompiledFrom` 定理：可执行文件每一次公平的运行，对应 MIR 一次公平的运行；保住安全、终止、无死锁。
- 定理不保：栈溢出（「立刻溢出的程序也满足」）、内存/线程分配失败、信号、系统调用的副作用、时间。
- 模型假设：x86-64-v3 + Linux 6.18 的意图且无 bug、无饥饿、无 `/proc/self/mem`、无 seccomp 挡路……
- 借用检查器和证明生成器不被信任，AnTT 会重查它们的输出。
- 前端会悄悄错译——所以「验证」只对 MIR 说话，不对源码的文本说话。
- 下一篇：编译器怎么用 AnTT 自举起来。

下一篇：[（十二）自举：编译器怎样从 AnTT 里长出来](12-bootstrapping.md)。
