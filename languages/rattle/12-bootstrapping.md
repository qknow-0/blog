# （十二）自举：编译器怎样从 AnTT 里长出来

> 本文基于 anthropics/rattle 的初始发布（2026-12-17，commit 3237c14）。
> 系列：Rattle 系列（12/17）。摘录自 `rattle/README.md`、`rattle/bootstrap/README.md` 与顶层 README.md。

## 目录

- [生活比喻：先用铁皮搭一台能造机器的机器](#生活比喻先用铁皮搭一台能造机器的机器)
- [两把钥匙：AnTT 和 Rust](#两把钥匙antt-和-rust)
- [六个阶段](#六个阶段)
- [重新检查证明](#重新检查证明)
- [花多少时间与机器](#花多少时间与机器)
- [自举里信什么](#自举里信什么)
- [不走证明的路：unproved 构建](#不走证明的路unproved-构建)
- [本篇小结](#本篇小结)

## 生活比喻：先用铁皮搭一台能造机器的机器

一个用 Rattle 写的编译器，谁来编译它？——用另一台「铁皮搭的」机器：

- 先用 **Rust** 造出 **AnTT**（Cargo 负责，这是唯一一个不需要 Rattle 的环节）；
- 再用 **AnTT 跑一个用 AnTT 写的小编译器**（它只会把 Rattle 源码变成 MIR 再变成可执行文件）；
- 用小编译器造出「真正的编译器」；
- 真正的编译器**自己编译自己**，反复几轮，直到最后两次 O3 构建**逐字节相同**。

这就像先用铁皮搭一台能造机器的机器，再用它造出真正的机器，最后让真正的机器造自己——如果最后两台机器造出来的东西一模一样，就说明这台机器能造自己了（或者至少说明它没在这件事上出错）。

## 两把钥匙：AnTT 和 Rust

`rattle/README.md` 的「Bootstrapping」：

1. **Build AnTT**：Cargo 构建 AnTT；AnTT 既能跑程序也能检查证明。这一步**信任 AnTT 的 Rust 生产实现**。
2. **Build a first compiler**：AnTT 运行一个小 Rattle 编译器——**它自己是用 AnTT 写的**；它有一个参照前端（reference front end）和一个简单、验证过的后端。它把真正的编译器源码编译成可执行文件。
3. **Self-host**：编译器再把自己的源码重新编译若干次，最后两次 O3 构建必须逐字节一致。

最后那个 `rattle` 可执行文件**没有被验证**：它静态链接了 AnTT（Rust 写的），而且 `bootstrap.sh` 构建它的时候**没有检查证明**。

## 六个阶段

`rattle/bootstrap/README.md` 说 `bootstrap.sh` 跑的是一张固定日程表，「类似 rustc 的」：

| 阶段 | 由谁构建 | 得到什么 |
|---|---|---|
| 0 | Cargo | AnTT |
| 1 | AnTT | 一个慢的编译器，没有 prover（证明器） |
| 2 | 第 1 阶段 | 完整的编译器 |
| 3 | 第 2 阶段 | 一个 dev 构建，快到可以跑 O3 |
| 4 | 第 3 阶段 | 一个 O3 构建 |
| 5 | 第 4 阶段 | 另一个 O3 构建，**必须和阶段 4 逐字节相同** |

第 1 阶段里，AnTT 跑的那个小 Rattle 编译器也是用 AnTT 写的：**参照前端**把源码降到 MIR，`backend/` 里一个简单后端把 MIR 变成可执行文件。这个后端**和主编译器共享同一条定理**（第 11 篇的 `IsCompiledFrom`），AnTT 直接检查它的证明。不过那条定理假设参照收的 MIR 不会 fault——这一点他们**没有证明**。

```mermaid
flowchart LR
    S0["0 · Cargo<br/>构建 AnTT"] --> S1["1 · AnTT 跑<br/>AnTT 写的小编译器"]
    S1 --> S2["2 · 完整编译器"]
    S2 --> S3["3 · dev 构建"]
    S3 --> S4["4 · O3 构建"]
    S4 --> S5["5 · O3 构建"]
    S5 -.->|"逐字节一致"| S4
```

## 重新检查证明

`rattle` 可执行文件平时**自己**检查证明——所以一个有 bug 的编译器可能接受一份坏证明。想绕开这一点：对一个没有 `async`、汇编或 foreign code 的程序，可以**只用 AnTT 重新检查它的证明**（`bootstrap/recheck/README.md`），再用 bootstrap 后端编译它。

也就是说，信任链可以有两条：

- **日常路线**：`rattle` 检查、编译——快，但信任 `rattle` 自己的证明检查；
- **复核路线**：AnTT 亲手检查证明 → bootstrap 后端编译——慢，但少信一层 `rattle`。

## 花多少时间与机器

顶层 README 的硬要求：

- 写 Rattle 程序需要 **x86-64 Linux + AVX2、16 GiB 内存、约 10 GB 磁盘、网络、gcc、Bazelisk（装成 `bazel`）**；
- **从源码构建编译器**需要 4–6 小时，还要 rustup 和 **32 GiB 内存**。

自举那一步（`rattle/README.md`）：

> Bootstrapping the compiler takes four to six hours on 12 cores with 32 GiB of memory.

还需要 rustup、网络、Bash 4.4 以上、GNU 命令行工具（coreutils 8.31 以上），以及 `../x86-model` 里的 x86 模型。然后：

```sh
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh
```

- 跑完的结果在 `build/rattle`；
- 「健康的一轮可以安静一个小时」，还会打一条「有些函数没被编译」的无害提示；
- 改了编译器或逻辑之后，`./bootstrap.sh build/rattle` 从已有编译器重建，**约 45 分钟**。

测试更重：

```sh
bazel test --define checked=off //...              # 测试，以及逻辑、库、示例的证明
bazel test //compiler:proved //compiler:verdicts   # 编译器自己的证明
```

README 说这两条在 12 核上大约 90 分钟和 45 分钟，要留 **32 GiB 内存和 100 GB 磁盘**，还建议在沙箱里跑（测试会运行未验证的程序）。

装上以后，第一次跑的是：

```sh
echo hello | bazel run //tests/programs/cat   # 证明一个复制输入的程序，并运行它
bazel test //tests/runner/stack:stack_test    # 跑一个 crate 的 #[test] 函数
```

「第一次构建会检查逻辑和标准库，在 12 核上大约 5 分钟。」

## 自举里信什么

bootstrap README 列的可信清单：

- AnTT，以及构建它的 Rust 工具链；
- **参照前端**（没有被验证）；
- MIR 的语义、x86 和 Linux 的模型；
- 驱动构建的 shell 脚本。

再加一条：**最后那个 `rattle` 可执行文件没有被验证**。`rattle/README.md` 说得很清楚：它静态链接了 AnTT，`bootstrap.sh` 也没有检查证明；所以他们用 AnTT 单独重新检查后端证明（`bootstrap/recheck`），「避免信任它检查自己的后端」。

## 不走证明的路：unproved 构建

想快（比如只是迭代），可以完全跳过证明：

```sh
bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std}
build/rattle build --unproved --crate-name bank --output build/bank \
    --library-crates core,os,access,heap,global,alloc,std \
    $(for c in core os access heap global alloc std; do echo $c=bazel-bin/library/$c/$c.rti; done) \
    bank=tests/first_programs/bank/src/main.rt,core,std
build/bank
```

仓库的警告：

> Rattle makes no guarantees for these builds, and even safe code can corrupt memory.

——不给任何保证，**连安全代码都可能损坏内存**。`rattle build --unproved` 支持 `--incremental` 和 `--watch`（第 6 篇）；规则里 `proved = False` 也是同样的效果。这些构建适合试手，不适合「我验证过了」这句话。

## 本篇小结

- Rattle 编译器用 Rattle 写，所以自举要借 AnTT：Cargo 造 AnTT → AnTT 跑一个 AnTT 写的小编译器 → 造出真编译器 → 自举。
- 六个阶段，最后两次 O3 构建**逐字节一致**；第 1 阶段的简单后端和主编译器共享同一条定理。
- 自举 4–6 小时（12 核、32 GiB）；改完编译器再自举约 45 分钟；测试 90 + 45 分钟、32 GiB 内存、100 GB 磁盘。
- 最终的 `rattle` 可执行文件**没有被验证**；可以只用 AnTT 复核证明，再用 bootstrap 后端编译。
- 自举可信：AnTT 和 Rust 工具链、参照前端、MIR 语义、x86/Linux 模型、构建脚本。
- `--unproved` 构建很快，但什么都不保证。
- 下一篇：证明落点的那个 x86 模型。

下一篇：[（十三）x86 模型：在模型里跑 Linux、Doom 和 Lean](13-x86-model.md)。
