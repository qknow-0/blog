# （十三）x86 模型：在模型里跑 Linux、Doom 和 Lean

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（13/17）。摘录自 `x86-model/README.md` 与顶层 README.md。

## 目录

- [生活比喻：飞行模拟器](#生活比喻飞行模拟器)
- [模型里有什么](#模型里有什么)
- [它能跑什么](#它能跑什么)
- [测试过的，不是证明的](#测试过的不是证明的)
- [两份模型：Lean 和 AnTT](#两份模型lean-和-antt)
- [为什么 Rattle 需要它](#为什么-rattle-需要它)
- [本篇小结](#本篇小结)

## 生活比喻：飞行模拟器

Rattle 的证明最后落在「一个 x86 处理器 + 一个 Linux 进程」上。但他们没法证明「真实的 Intel 芯片确实这样工作」——于是造了一台**飞行模拟器**：

- 模拟器里的每一条指令、每一页内存、每一个系统调用，都有明确的、非确定性的形式语义；
- 一架飞机（一段可执行文件）在模拟器里飞过，说明它在**模型的规则**里是安全的；
- 但「真飞机和模拟器一样」这件事，**是测出来的，不是证出来的**——这是第 14 篇威胁模型里要算的账。

## 模型里有什么

`x86-model/` 有五个子目录：

| 目录 | 内容 |
|---|---|
| `x86/` | 机器：解码器、编码器、指令、内存序、分页、中断和虚拟机（Lean 和 AnTT 两份） |
| `x86-user/` | Linux 下的进程，架在机器的指令和内存之上（Lean 和 AnTT 两份） |
| `x86-run/` | 在语义上运行二进制、在模型上启动 Linux（Lean） |
| `x86-examples/` | 在模型上跑 Linux、Doom、编译器和其他软件（脚本） |
| `x86-demo/` | 一个简单表达式语言的小型验证编译器（Lean） |

```mermaid
flowchart TB
    EXE["可执行文件"] --> RUN["x86-run<br/>在语义上运行二进制"]
    RUN --> USER["x86-user<br/>Linux 下的进程"]
    USER --> X86["x86<br/>指令、内存序、分页、中断"]
    EX["x86-examples / x86-demo"] --> RUN
```

它按 **Intel 和 AMD 的手册**实现 x86 的规格（`x86/docs/COVERAGE.md` 列出了没覆盖的部分），还**专门为几款被观察到偏离手册的芯片家族**做了特化。内存模型是 **x86-TSO**（Sewell 等，CACM 2010）：

- 指令的语义来自 Intel / AMD 手册，加上对实验数据的综合（类似 Stratified Synthesis）；
- 语义是**非确定性的操作语义**；
- `x86-run` 需要 x86-64 Linux 和 C 编译器，要跑进程的话要 Linux 6.7 以上。

## 它能跑什么

顶层 README 的说法：

> Linux boots on the model, from reset to a shell on four processors. It can also boot a second Linux inside a virtual machine.

——**Linux 在模型上从复位启动，直到四个处理器上的 shell**；还能在虚拟机里再启动一个 Linux。

`x86-examples` 里的程序都能在 x86 模型上成功执行，README 给了大约耗时：

| 示例 | 约耗时 | 跑的是什么 |
|---|---|---|
| `nginx/run.sh` | 3 分钟 | TLS web 服务器 |
| `linux/run.sh shell` | 5 分钟 | 启动 Linux，挂一个 shell |
| `java/run.sh` | 11 分钟 | OpenJDK 和它的 JIT |
| `gcc/run.sh` | 14 分钟 | 编译并运行一个光线追踪程序 |
| `doom/run.sh` | 15 分钟 | 在 320×200 下跑 70 帧 Doom |
| `kvm/run.sh` | 15 分钟 | 在 Linux 里用 KVM 跑 Linux |
| `python/run.sh` | 17 分钟 | CPython 和 NumPy |
| `lean/run.sh` | 50 分钟 | 在模型上跑 Lean，检查一条关于 x86 模型自己的证明 |

最后那一条值得多看一眼：**Lean 在模型上运行，检查一条关于模型的证明**——「在模型里证明模型」。

`x86-demo` 是一个小型的**验证编译器**（表达式语言），带端到端证明：编译出来的二进制，作为「写操作会成功」的 Linux 模型下的进程，打印的就是表达式求值的结果。README 给的例子：

```sh
x86-demo/.lake/build/bin/compile 1 2 add 7 mul neg > program && chmod +x program &&
./program && x86-run/.lake/build/bin/x86-run ./program   # Both print -21.
```

它和 Rattle 的 `exprc` 示例是「一个语言的两种写法」：同一个表达式语言、同一条性质，一个在 Lean 里证，一个在 Rattle 里证（第 15 篇）。

## 测试过的，不是证明的

x86-model 的 README 写得很直接：

> That real systems behave as the model says is tested, not proved: `x86/docs/CLAIM.md` and `x86-user/docs/CLAIM.md` state the two claims and what they assume.

- 这个模型被 Claude **大量红队攻击**过，也在真实硬件上做了大量 fuzz 测试；
- 但**真机和模型一致**这件事是**测的**，不是证的；
- 证明到此为止：再往上（真硅片、真内核），只能靠 `CLAIM.md` 里的假设。

威胁模型的细节里还有一句值得记住（第 14 篇还会说）：**Linux 模型和 6.18 的构建做过对比，它的 `CLAIM.md` 说那些测试跳过了大约一半带线程的程序，模型还因为不明原因拒绝了一些轨迹；而且只有 Lean 那一份被测过**——证明用的 AnTT 那一份，是「认为它和 Lean 那一份相等」。

## 两份模型：Lean 和 AnTT

- **Lean 版**：可执行的解释器、`x86-run`、`x86-examples`、`x86-demo` 都在 Lean 这边；
- **AnTT 版**：Rattle 的 `IsCompiledFrom` 定理用的那份。

构建（README）：

- Lean 侧用 elan 装 Lean；`./env.sh ./build_all.sh` 构建 Lean 和 AnTT 全部组件，或者 `lake build` 只构建 Lean 的。
- AnTT 侧按 `antt` 文件夹的说明；`ANTT_HOME` 指向 AnTT 检出目录，`env.sh` 把 AnTT 放进 `PATH` 并链接库。

## 为什么 Rattle 需要它

回到第 11 篇：后端定理 `IsCompiledFrom` 说的不是「跑在真机上安全」，而是：

> …carries those contracts down to a **process on our model of x86-64 and Linux**.

——合同的落点被明确写成「我们的 x86-64 和 Linux 模型上的进程」。所以：

- 定理的**形状**由模型决定：指令语义、内存序、系统调用的行为；
- 模型里的假设（「kernel 按 Linux 6.18 的意图行事」「没有 debugger」「没有别的进程改内存」……）都来自 `CLAIM.md` 这类声明，而不是证明；
- 这也解释了为什么 Rattle 的「已验证」总带着一条尾巴：**它验证的是模型里的事**。

## 本篇小结

- `x86-model` 是 x86 处理器 + Linux 进程的形式化模型，Lean 和 AnTT 各一份；按 Intel / AMD 手册加芯片特化实现，内存模型是 x86-TSO。
- 能在模型上跑：Linux 从复位到 shell、虚拟机里的 Linux、nginx、Java JIT、GCC、Doom、CPython、Lean 本身。
- `x86-demo` 有一个小验证编译器 + 端到端证明（和 Rattle 的 `exprc` 对应）。
- 「真机符合模型」是**测的，不是证的**；只有 Lean 那一份模型被测过。
- Rattle 后端的定理，落点明确写成「我们模型上的进程」——所以「已验证」只在模型里成立。
- 下一篇：威胁模型，把「已验证」的边界一次性算清楚。

下一篇：[（十四）威胁模型：「已验证」到底保证了什么](14-threat-model.md)。
