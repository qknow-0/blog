# （十五）三个大示例：zlib、光线追踪与表达式编译器

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（15/17）。摘录自 `rattle/examples/` 下的 exprc、zlib、ray_tracer、rounding、chunks 各 README，以及顶层 README。

## 目录

- [生活比喻：三个样板间](#生活比喻三个样板间)
- [exprc：一个验证过的编译器](#exprc一个验证过的编译器)
- [zlib：五百行规格，三个实现](#zlib五百行规格三个实现)
- [光线追踪：从渲染方程到 SIMD 和线程](#光线追踪从渲染方程到-simd-和线程)
- [其它两个：舍入与并行分块](#其它两个舍入与并行分块)
- [共同的三板斧](#共同的三板斧)
- [本篇小结](#本篇小结)

## 生活比喻：三个样板间

README 举了三个「样板间」，每个都在回答同一个问题：**「验证过」的大程序，是不是也能快、也能大？**

- **exprc** 是「小户型」：一个完整的编译器，从头到尾每一层都有合同；
- **zlib** 是「真实户型」：真实世界的压缩格式，三种实现共用一份规格；
- **光线追踪** 是「豪宅」：从物理定律一路证到 SIMD 和线程，性能对标 Intel Embree。

## exprc：一个验证过的编译器

`examples/exprc` 是一个把**小表达式语言**编译成 x86 Linux 可执行文件的编译器，针对 x86 处理器的形式模型证明正确。它是 `x86-model` 里 Lean 版 `x86-demo` 的 Rattle 对应物——同一个语言，同一条性质。

语言本身：64 位整数上的算术和位运算；生成的程序算出表达式的值并打印。

```sh
bazel build //examples/exprc/cli
echo '1 2 add 7 mul neg' | bazel-bin/examples/exprc/cli/cli > program
chmod +x program && ./program  # prints -21
```

**顶层定理**用的是「规格 = 解释器」：

```rattle
pub fn eval(&self) -> u64
    ensures { word result ≡ twin.eval self.now }
{ ... }

pub fn interpret(expr: &Expr) -> String
    ensures { result ≡ twin.interpret expr.now }
{ ... }

pub fn compile(expr: Expr) -> Vec<u8>
    ensures { Prints result (twin.interpret expr) }
{
    link(&evaluate(expr))
}
```

- `compile` 的合同说：**生成的字节在被 Linux 加载、运行之后，打印的正好是解释器的返回值**。顶层 README 说：「its theorem is one line」。
- crate 标着 `#![total]`：`compile` 额外被证明**会结束、不会 panic**；唯一可能失败的地方是用完堆或栈。
- `twin` 是 AnTT 里的一份「孪生」定义（合同还不能直接调 Rattle 函数）。**twin 不需要被信任**：如果它和解释器在某个表达式上不一致，`interpret` 的合同就证不出来——Rattle 代码仍然是基准。

证明是**按编译器的各个 pass 拆开**的：

```rattle
pub fn evaluate(expr: Expr) -> Vec<u8>
    ensures { Computes result (twin.eval expr) }

pub fn link(body: &[u8]) -> Vec<u8>
    ensures { (value : U64) → Computes body.now value → Prints result (line value) }
```

`evaluate` 生成「把值留在 `rax`」的代码，`link` 把这种代码变成会打印值的可执行文件，两条一拼就是定理。再往下，每个发指令的函数都有一个关于「跑起来会怎样」的 Hoare 三元组合同；最底层的 `encode` 对着模型的解码器证明：每条被模拟的处理器都会把它发出的字节解码成预期的指令。

`Prints` 是 `x86-user` 模型里 `Correct` 的一个实例：**不管 Linux 怎么加载这个文件，每一趟公平的执行都会把文本写到标准输出、不做别的可见操作、以状态 0 退出**——而且所有环境假设都写在 `Ready` 这个名字里：进程怎么启动、`writes_succeed` 是一个「写标准输出永不失败、没有信号打扰」的环境。

## zlib：五百行规格，三个实现

`examples/zlib` 做的是 lean-zip 实验的 Rattle 版：用 Rattle 实现 zlib 格式（RFC 1950 和 1951）的压缩和解压，并一路证明到 x86 可执行文件。

顶层 README 的说法：

> A verified zlib that decompresses whole files about **1.5x as fast as libdeflate**, the fastest unverified library in our preliminary benchmark. Three implementations meet the same 500-line specification, and even the inline AVX-512 assembly is proved.

三个实现共用**同一份约 500 行的参照解码器**（`format/src/zlib.rt`，照着 RFC 写的普通 Rattle）：

1. **lean-zip 的算法**（`variants/lean_zip`）：翻译自 lean-zip 的编码器和解码器；
2. **更快的算法**（`variants/faster`）：不同的算法，主要在 Silesia 和 Canterbury 基准集上调过；
3. **内联汇编**（`variants/assembly`）：同样的算法，加上六个 `asm fn` 内核（AVX-512）；**内联的 x86 汇编同样对着规格被验证过**。

`compress` / `decompress` 的合同以参照解码器为规格——比如 `decompress` 的 `ensures` 分三种情况：成功时输出正好是参照解码器的结果；`Err Invalid` 时参照解码器也返回 `None`；`Err TooSmall` 时输出缓冲区确实不够大。往返定理（`round_trip/src/main.rt`）从这两条合同直接推出，**不需要手写证明**。

基准测试的细节（README 的「Performance (preliminary)」）：

- 每个压缩级别都跑；对比 lean-zip 和六个未验证库：zlib、zlib-ng、zlib-rs、miniz_oxide、libdeflate、Intel ISA-L；
- 结果报告在 **42 个没调过参的公开文件**（held-out）上；
- 机器是 AMD EPYC 9R45（Zen 5）；
- README 特意说：这些结果是想说明「Rattle 里能做到什么」，**不是**说它是最好的 zlib 实现；而且它缺一些完整 zlib 的特性（流式、预置字典）。

## 光线追踪：从渲染方程到 SIMD 和线程

`examples/ray_tracer` 是一个用 Rattle 写的路径追踪器，**对着描述渲染方程的规格证明正确**——从实数的物理到浮点、SIMD 和线程。

规格分三层：

1. **渲染方程**（`solution`）：光传输的物理模型，每个像素的值是一个积分；
2. **规格**（`picture`）：一个在**实数**上、非确定性的路径追踪器，允许最大 ε 的几何误差——约 170 行 AnTT，用 `May` 单子表达非确定性；
3. **实现**（`render`）：用浮点计算的 Rattle 程序。

```mermaid
flowchart TB
    EQ["渲染方程 solution<br/>光传输的物理"] --> PIC["规格 picture<br/>实数上的非确定性路径追踪器"]
    PIC --> RENDER["实现 render<br/>plain / fast"]
```

两条定理把它们连起来：

- **`SpecConverges`**：规格收敛到渲染方程。README 说：一张图胜过三段文字——这是「物理 → 规格」；
- **实现细化规格**：`render` 的合同说结果属于 `picture` 允许的那组图：

```rattle
pub fn render(scene: &Scene) -> Vec<Color>
    ensures { result ∈ picture (3 ÷ 100_000) net scene.now }
```

（容差 3·10⁻⁵，坐标范围 −1 到 1；crate 标 `#![total]`，额外证明**会结束、不 panic**；唯一失败的方式是堆、栈或线程不够。）

两个实现：

- **`plain`**：逐函数翻译规格，实数换成 `f64`，每条光线对每个形状都测一遍；
- **`fast`**：生产级光线追踪器的那一套——8 路 AVX2 向量化、BVH 构建和光线求交都多线程、8 路 BVH、wavefront 调度、AoSoA 数据布局、大型场景用手写的 AVX2+FMA 内核遍历 BVH（`--define=kernel=avx512` 可选验证过的 AVX-512 版本，但构建会假定处理器有 VBMI2、VNNI、VPOPCNTDQ）。**这些优化对着同一份规格被验证**；证明还排除了数据竞争和死锁。

性能（初步，README 的「Performance (preliminary)」）：

| 场景 | 形状数 | `fast` 对比 Embree 4.4 |
|---|---:|---|
| stairs | 27 | 1.2x–1.6x（小场景） |
| town | 6,251 | 1.2x–1.6x（小场景） |
| desk | 5.2 百万 | 0.9x–1.0x（大场景） |
| room | 5.9 百万 | 0.9x–1.0x（大场景） |
| hall | 11.4 百万 | 0.9x–1.0x（大场景） |

- 比较对象是 Intel Embree 4.4（未验证的库）加一个向量化的 C++ 移植基线；
- 两边都是 256 采样/像素，1280×720，12 个 vCPU 的 Ice Lake Xeon（共享机器），至少三次运行的中位数，比例波动约 10%；
- 大场景里光 BVH 构建就比 Embree 慢 4x–5x；
- 5 个场景每个颜色通道的平均绝对差在 0.001 到 1.9（满 255）之间；
- 这些数字来自**较早版本的编译器**，基准脚本也不在这份仓库里。

README 还补了一句：这些定理证明 `render` 实现了收敛的算法，但**不约束单张图的误差**——`render` 用固定容差、四次反弹、16 位随机数。

## 其它两个：舍入与并行分块

`examples/rounding`：**17 个 `f32` 函数被证明对每个参数都正确地舍入**——指数、对数、双曲函数及其反函数、反三角函数、立方根；`sin`、`cos`、`tan` 在角度绝对值不超过 6.5 时也有。它们还发现 core 的实现在这个范围里**在 31 个参数上会舍错**，`src/lib.rt` 把这 31 个点修补掉了，并且要证明「没有别的」。证明靠搜索：AnTT 在检查证明的时候搜索，**不信任任何硬编码的「困难点」列表**；一次搜索要花两三分钟处理器时间。

`examples/chunks`：`each_chunk` 把切片按块分给每个线程跑一个闭包，保证「每个块都满足闭包的后置条件」。`number_rows` 用它按行填一张图，证明每个像素最后是什么。它是 `thread::join` 之上的安全代码；**没有证明它会结束**。

## 共同的三板斧

三个大示例的套路是一致的：

1. **规格 = 一个慢的参照实现**：解释器（exprc）、参照解码器（zlib）、实数上的非确定性规格（光线追踪）。规格短小、照文档写，**不要信任 twin/附属的数学**。
2. **顶层合同写成一句话**：
   - exprc：`Prints result (twin.interpret expr)`；
   - zlib：`twin.decode (take result out.new) ≡ Some data.now`；
   - 光线追踪：`result ∈ picture (3 ÷ 100_000) net scene.now`。
3. **证明按 pass 拆开**：调用方只看合同，所以 `evaluate` + `link`、编码 + 解码、轨迹 + 相交……各证各的，再拼起来。

再加两条 Rattle 的特色：

- **能 `#![total]` 就 `#![total]`**：三个示例的顶层都因此额外得到「会结束、不 panic」。
- **优化和证明互不打架**：换实现（zlib 的三个变体）、加 SIMD、加线程、写汇编——都对着同一份规格，上层证明不用改。

## 本篇小结

- exprc：编译器 → x86 可执行文件；规格是解释器；定理一句话；`evaluate` 和 `link` 两条合同拼出定理；最底层的 `encode` 对着模型解码器证明。
- zlib：约 500 行参照解码器；三个实现（lean-zip、更快的算法、内联 AVX-512 汇编）共用同一份规格；解压约比 libdeflate 快 1.5x（初步基准，Zen 5，42 个 held-out 文件）。
- 光线追踪：渲染方程 → 实数规格（约 170 行）→ 浮点实现；`fast` 用 AVX2、BVH、线程，大型场景 0.9x–1.0x Embree，小场景 1.2x–1.6x；证明排除了数据竞争和死锁。
- rounding：17 个 `f32` 函数正确舍入，找出 core 的 31 个漏点；chunks：线程分块，没证终止。
- 三板斧：慢的参照规格、一句话的顶层合同、按 pass 拆证明。
- 下一篇：怎么上手，以及什么时候别用。

下一篇：[（十六）上手与边界：什么时候别用 Rattle](16-getting-started-and-limits.md)。
