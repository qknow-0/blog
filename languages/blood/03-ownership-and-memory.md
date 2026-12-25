# （三）所有权与内存：不写 lifetime，让 24 字节把话说清楚

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。诊断输出、`size_of` 结果与测试均在 macOS 27.3 / Apple Silicon 实跑。
> 系列：Blood 系列（3/14）· 所有权与内存。

想象一座只有一个馆藏副本的图书馆。一本书放在书架上时只有一个「主人」（owner）；别人可以坐在馆里看（借用），要在书上批注就得独占（`mut`），要带回家就转移所有权（`move`）；想自己留一份就别带走原书，去复印（`.clone()`）。

Rust 的借书规则和这个很像，但 Rust 还要为每张借条预先写一个「有效期」——生命周期参数 `'a`。Blood 的想法是：**管理员只要看到读者最后一次翻页是什么时候，就知道借阅何时结束**，不需要你提前写借条。代价是检查规则要自己推断每个视图的来源（origins），并把这套推断做成函数摘要。

这篇拆 Blood 的所有权检查：三个标记、十六条规则里最常用的部分、24 字节的缓冲区布局、线性类型、克隆阶梯、Arena，以及四条真实的拒绝诊断。

## 目录

- [为什么没有生命周期参数](#为什么没有生命周期参数)
- [基本词汇](#基本词汇)
- [调用点标记](#调用点标记)
- [所有权规则速览](#所有权规则速览)
- [零引用计数缓冲区](#零引用计数缓冲区)
- [线性类型](#线性类型)
- [克隆阶梯](#克隆阶梯)
- [Arena 与受限切片](#arena-与受限切片)
- [四条真实诊断](#四条真实诊断)
- [一个可复用的骨架](#一个可复用的骨架)
- [一张图总结](#一张图总结)

## 为什么没有生命周期参数

`docs/features/ownership-spec.md` 把这套设计的核心写在开头：

- 概念还是 Rust 那套：**一写多读**，一个值只有一个所有者；
- 区别是**没有人写生命周期**；
- 检查器为每个函数推断两件事：结果可以指向哪些地方（origins），以及可以修改哪些地方；
- 调用方按函数摘要被检查。所以**改一个函数体可能让调用方失败**，并且调用方会在同一次运行里被重新检查。

这意味着它放弃了 Rust 那种「函数签名带完整借用关系」的显式性，换来两件事：写起来没有 `<'a>`，以及跨函数推断可以更精细——例如函数修改的是 `g.score`，只借用 `g.name` 的视图仍然有效（规则 5）；Rust 会拒绝这种调用。

具体怎么推断、调用方怎么重新检查，最终落在编译器 `compiler/own/`（约 4.3 万行生产代码，第（九）篇会看到目录规模）。

## 基本词汇

| 词 | 含义 |
|---|---|
| **place**（地点） | 一个局部变量，或者通往它的路径：`g`、`g.name`、`rows[i].n` |
| **owner**（所有者） | 负责释放值的那个绑定。释放发生在**最后一次使用后**，可以早于块结束 |
| **view**（视图） | 只读借用。`let w = v[0]` 让 `w` 成为 `v[0]` 的视图；`view T` 和切片 `[T]` 本身也是视图 |
| **holder**（持有者） | 保存视图的东西：局部变量、`view T` 字段、`Vec<view T>`，或者返回值 |
| **origins**（来源） | 一个视图可能指向的那些 place，由检查器推断；签名可以用 `from { a, b }` 收窄 |
| **clone** | 造出第二个所有者 |

几个容易混的点：

- 对 `view T` 或切片调用 `.clone()` **只复制借用本身**，不会复制底层存储。要拿到拥有所有权的副本，对 `view T` 用 `.to_owned()`，对 `[T]` 用 `.to_vec()`。
- 视图不会让缓冲区活着。`let w = v[0]` 之后，视图的借用到 `w` 最后一次使用为止。
- `s[a..b]` 切 `str` 得到的也是视图；想把它放进字段或 `Vec<str>`，需要 `s[a..b].to_owned()`（或 `.clone()`）。

## 调用点标记

| 参数写法 | 含义 | 调用点 |
|---|---|---|
| `x: T` | 只读借用 | `f(x)` |
| `mut x: T` | 独占借用，可写 | `f(mut x)` |
| `move x: T` | 拿走所有权 | `f(move x)` |

- 签名和调用点都要写；唯一的例外是点号调用，接收者的 `mut` 是自动的：`v.push(1)`。
- `for x in xs` 是借用遍历，`for x in mut xs` 原地修改，`for x in move xs` 消费。
- 调用 `f(move x)` 之后 `x` 就没了，重新赋值前不能读（`use_after_move`）。
- 参数是只读借用时，不能在里面修改它（`cannot_mutate_immutable_borrow`），也不能把它的值 move 出去（`moved_read_param`）。
- `.clone()` 是内建能力，不需要 derive；`@derive(Clone)` 会被拒。

## 所有权规则速览

`docs/features/ownership-spec.md` 给了 16 条规则，每条都有可运行的 `examples/ownership-spec/r*.blood`。下面按日常写代码的频率挑重点：

1. **签名说清每个参数发生什么**：只读参数不能改、不能 move 出去。
2. **move 之后值就没了**：`keep(move s)` 之后再用 `s` 是 `use_after_move`，直到重新赋值。
3. **借用结束于持有者的最后一次使用**：`let w = v[0]; let n = w.len(); v.push("x")` 合法；如果之后还读 `w`，`push` 就是 `live_view`。
4. **活视图锁住它所在的 place，不锁旁边的字段**：`g.name` 被借用时，写 `g.score` 可以，写 `g.name` 是 `live_view`。
5. **`mut` 调用只和它真正会改的地方冲突**：函数只改 `g.score`，借用 `g.name` 的视图不受影响；改 `g.name` 的函数就冲突。
6. **元素也是 place**：`rows[i].n = 5` 原地写；`let r = rows[i]` 是视图，写 `rows[i].n` 时 `r` 还活着就是 `live_view`。注意给 `r.n` 赋值只改局部副本，不影响 `rows`（除非 `r` 是 `mut` 视图/引用语义）。
7. **参数从左到右算完，调用才拿走 `mut`**：`v.push(v.len())` 合法；同一个 place 同时按 `mut` 传两次会 `call_aliases` / `aliased_call_arguments`。
8. **`mut` place 可以暂时空着**：把 `p.a` move 出去再补回来可以，退出时还空着是 `mut_place_empty`——不需要像 Rust 那样 `mem::replace`。
9. **整体 move 后整体重新赋值**：`move p` 之后，重新赋值整个 `p` 可以；只写一个字段是 `use_after_move`。
10. **从元素里拷出，不要从元素里 move**：`keep(v[0].clone())` 可以，`keep(move v[0])` 是 `move_from_index`；`Copy` 类型直接拷贝。
11. **返回的视图仍绑在来源上**：`-> view str` 可以返回参数的视图，调用方使用结果期间来源被锁住；局部变量的视图不能返回（`view_escapes`）。
12. **Arena 切片留在块内**：`provide { std.mem.Arena }` 里造的切片不能逃出块（`region_escape_return`）。
13. **字段可以保存视图**：写 `view T` 类型；只要这个结构体还被使用，来源就被锁住，即使结构体被 move 或 clone。
14. **`Vec` 里的视图要写明**：`Vec<view str>` 存视图（`std.text.split_views` 返回它）；`Vec<str>` 只存拥有所有权的文本。
15. **捕获闭包暂时不能存**：捕获变量的闭包必须直接传给调用；只有无捕获、不失败的闭包可以以 `fn(...) -> ...` 类型存进局部或字段。
16. **视图不能比来源的块活得更久**：局部变量在块结束时消失，之后还在用它的视图是 `view_escapes`。

文档注明：规则 1–14 和 16 已实现；规则 15 是目标设计，当前对应「直接拒绝」。

对照 Rust 的一句总结：**Blood 把「借用检查」做得更上下文敏感（规则 3–5、8、11），但把「显式生命周期」和「存储闭包」这两块暂时简化了。**

## 零引用计数缓冲区

Blood 没有 GC，也没有隐藏的引用计数。核心缓冲区统一是 64 位下的 **24 字节** `buf<T>` 结构 `{ ptr, len, cap }`，`Vec<T>` 和 `Box<T>` 都包在它之上。

我们写了一个程序，用 `std.mem.size_of` 实测常见类型的尺寸（`sizes.blood`）：

```blood
pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let out = std.bytes.Bytes.new()
    line(mut out, "size_of<str>", std.mem.size_of<str>())
    line(mut out, "size_of<Vec<u64>>", std.mem.size_of<Vec<u64>>())
    line(mut out, "size_of<Box<u64>>", std.mem.size_of<Box<u64>>())
    line(mut out, "size_of<[u8]>", std.mem.size_of<[u8]>())
    line(mut out, "size_of<Option<str>>", std.mem.size_of<Option<str>>())
    line(mut out, "size_of<u64>", std.mem.size_of<u64>())
    line(mut out, "size_of<u8>", std.mem.size_of<u8>())
    std.sys.Stdio.write_out(out.view_of())?
    0
}
```

实际输出：

```text
size_of<str> = 24 bytes
size_of<Vec<u64>> = 24 bytes
size_of<Box<u64>> = 8 bytes
size_of<[u8]> = 16 bytes
size_of<Option<str>> = 24 bytes
size_of<u64> = 8 bytes
size_of<u8> = 1 bytes
```

几个要点：

- **`str` 是 24 字节且 ≤23 字节内联**：短字符串不分配堆内存。`Vec<T>` 也是 24 字节 `{ ptr, len, cap }`；`Box<T>` 只存一个 8 字节指针（64 位）；切片 `[T]` 是 16 字节的 `(ptr, len)`。
- **`Option<str>` 也是 24 字节**：靠 niche 编码——拥有所有权的 `str` 的容量字段位于偏移 16，合法容量小于 `1 << 48`（256 TiB），`compiler/codegen/layout.blood` 把 `STR_NICHE_FIRST` 定为 `0xC000_0000_0000_0000` 之上的值用来表示 `.None`。`CAP_LIMIT = 281474976710656`。这就是「不需要额外 tag」的布局技巧。
- **静态（`cap == 0`）和借来的文本不会原地释放**；只有堆上 owning buffer 释放。
- **没有隐藏拷贝（CoW）**：`.clone()` 就是深拷贝；复制一下 `Vec` 不会触发写时复制，因为默认语义是 move，想共享必须显式用 `Shared<T>` / `Channel<T>` / `Sink<T>`（它们用原子引用计数）。
- **递归枚举的单元**是无头的，唯一拥有，`.clone()` 会深拷贝。
- 分配器按线程缓存：≤4 KiB 块走 free list，32/64 字节块走 16 KiB slab；这些细节和 `BLOOD_RT_SCRUB` / `BLOOD_RT_NOCACHE` / `BLOOD_RT_GUARD` 开关在第（十二）篇。

## 线性类型

大多数类型是**亲和（affine）**的：可以丢弃，也可以不丢；`linear` 类型是**线性**的：必须恰好消费一次，否则 `linear_not_consumed`。

自带的线性类型包括：

- `std.sync.Shared<T>`（原子引用计数共享，`linear`）
- `std.os.Fd`、`std.os.DirFd`
- `std.tasks.Task<T, E>`
- `std.sync.Mutex<T>`、`std.sync.Channel<T>`（线性，必须 `release` / `close_drain` / `into_inner` 等消费）
- `pkg/kv` 的 `KvDb`

一个来自我们并发实验的真实例子（第（六）篇详述）：`Mutex` 是线性的，`m.with { ... }` 之后如果直接离开作用域，会报：

```text
[access] rejected linear_not_consumed: linear value `m` must be consumed before scope exit (hello:hello.sync.mutex and atomic) at sync_demo_tests.blood:6:12 (expr 14)
  hint: consume `m` on every exit path (e.g. `close(move m)` or return it)
```

必须写 `std.sync.Mutex.into_inner(move m)` 或把它返回出去。同理，`Mutex` 在 `scope` 里的 `fork` 任务如果可能提前返回，也必须保证每条路径都消费 `Task`——`?` 提前返回时同样要检查。

配套工具：

- `linear T` 的容器用 `Vec.new_linear<T>()` + `push_linear` / `pop_linear` / `drain_with`。
- `Option<linear T>`：`if x is .Some(v)` 只借用局部；`let .Some(v) = x else { return }` 消费 owning 局部。
- 交换值不用 `mem::replace`：`std.mem.take(mut x)`、`std.mem.replace(mut x, move v)`、`Vec.replace` / `Vec.take`。
- `defer` / `errdefer` 按 LIFO 在结构化退出（正常结束、`return`、`?`、`fail`、`break`、`continue`）执行；trap 不会跑用户 `defer`。返回线性值时如果 `defer ...?` 可能失败会取消转移，报 `linear_not_consumed`。

## 克隆阶梯

`blood guide ownership` 给了一条从「零拷贝」到「真复制」的阶梯：

1. **借用**：`view`、`get_view`、`get_view_str`、`view_of` / `view_of_mut`；
2. **move 到单调用方 sink**：`Vec.push`、`Map.insert` 这类按值接收的接口；
3. **要拥有视图显示的内容**：`to_owned()`（`view T`）/ `to_vec()`（`[T]`）；
4. **复制一个所有者**：`.clone()`。

命名惯例也一致：`as_*` 借用，`to_*` 复制/拥有，`into_*` 消费，`from_*` 构造。

`blood guide traps` 列了一张「常见隐藏拷贝」表，写代码时对着查很省事：

| 会克隆/分配的写法 | 优先换成 |
|---|---|
| `Vec.append_cloned(mut v, more)` | `append_move(mut v, move more)` / `append_copy` |
| `Vec.slice(v, a, b)` | `v.view_of()[a..b]` / `v.slice_mut(a, b)` |
| `v.get(i)`、`find(p)`、`filter(k)` | `v.get_view(i)` / `v[i]`；`find_index(p)`；`retain(k)` |
| `Map.get`、`lookup*`、`std.OrderedMap.get` | `get_view(k)`、`get_view_str(key)`、`for_each`、`into_entries()` |
| `Map.keys/values/entries` | `keys_view()`、`values_view()`、`for_each`、`into_entries()` |
| `v.reverse()` 后 `pop()` 的 FIFO | 直接 `std.VecDeque.pop_front` |
| 反复 `s.byte(i)` | `let b: [u8] = s` 后再按字节读 |

## Arena 与受限切片

短生命周期、大量小分配的扫描，用 Arena：

```blood
pub fn sum(n: u64) -> u64 {
    provide { std.mem.Arena } {
        let xs: [u64] = std.slice.new(n, 2)
        let t = 0
        for i in 0..xs.len() {
            t += xs[i]
        }
        t
    }
}
```

- Arena 里的切片不能逃出 `provide` 块（`region_escape_return`）；要带出去就 `.to_owned()` / `.clone()`。
- 这个块是词法作用域的，所以编译器能静态检查「切片留在块里」，不需要生命周期标签。
- Arena 分配不计入 `@budget` 的堆分配额度（第（八）篇）。

## 四条真实诊断

下面是故意写错时 `blood check` 的真实输出（都在 0.0.22 上实测）。Blood 的诊断会指出两个位置：**哪条语句不合法**，以及**它和之前哪一步冲突**。

### 1. `use_after_move`

```blood
struct Boxed { n: u64 }

pub fn take(move b: Boxed) -> u64 { b.n }

pub fn demo() -> u64 {
    let b = Boxed { n: 1 }
    let a = take(move b)
    a + b.n
}
```

```text
[access] rejected use_after_move: use of moved value `b` (moved at expr 5) — `.clone()` `b` before moving it (hello:hello.errs_move.demo) at errs/move_use.blood:10:9 (expr 8)
  --> errs/move_use.blood:10:9
   |
10 |     a + b.n
 at errs/move_use.blood:9:23 (expr 5): `b` moved here
 --> errs/move_use.blood:9:23
  |
9 |     let a = take(move b)
error: 1 definition(s) refused
```

### 2. `live_view`

```blood
pub struct Game { name: str, score: u64 }

pub fn play_rename(mut g: Game) -> u64 {
    let n = g.name
    g.name = "x"
    n.len()
}
```

```text
[access] rejected live_view: cannot mutate or move `g` while view `n` borrows it (borrowed at expr 1) — finish using `n` first or `.clone()` it (hello:hello.errs_view.play_rename) at errs/live_view.blood:7:5 (expr 4)
 --> errs/live_view.blood:7:5
  |
7 |     g.name = "x"
 at errs/live_view.blood:6:13 (expr 1): `n` borrows `g` here
 --> errs/live_view.blood:6:13
  |
6 |     let n = g.name
error: 1 definition(s) refused
```

### 3. `moved_read_param`

```blood
pub fn steal(x: Vec<u64>) -> Vec<u64> { x }
```

```text
[access] rejected moved_read_param: cannot move out of read parameter `x`; parameter 1 is a read borrow; its value is moved into an owned result here — write `move` on that parameter, or `.clone()` it (hello:hello.errs_param.steal) at errs/moved_param.blood:3:41 (expr 0)
 --> errs/moved_param.blood:3:41
  |
3 | pub fn steal(x: Vec<u64>) -> Vec<u64> { x }
  hint: change parameter `x` to `move x: T` (and pass `move` at call sites), or pass `x.clone()` here
error: 1 definition(s) refused
```

### 4. `region_escape_return`

```blood
pub fn leak() -> [u64] {
    provide { std.mem.Arena } {
        let xs = std.slice.new<u64>(3, 1)
        xs
    }
}
```

```text
[access] rejected region_escape_return: a slice or view leaves the `Arena` block that supplies it: return an owned value (`.to_owned()` or `.clone()`), or keep the scan inside the block (hello:hello.errs_arena.leak) at errs/arena.blood:4:5 (expr 0)
 --> errs/arena.blood:4:5
  |
4 |     provide { std.mem.Arena } {
5 |         let xs = std.slice.new<u64>(3, 1)
6 |         xs
7 |     }
error: 1 definition(s) refused
```

四个诊断有同一个特点：消息是**可操作**的，不是一句「borrow checker 报错」。`use_after_move` 告诉你 `b` 在哪一行被 move 了；`live_view` 告诉你视图在哪一行借了 `g`；`moved_read_param` 直接给出签名改法；`region_escape_return` 给出两条出路。

## 一个可复用的骨架

「返回视图」还是「返回拥有值」是 Blood 里最常见的 API 决策。下面这个骨架（已实测）：

```blood
pub fn first_token_view(line: str) -> view str {
    line.trim_start_view()
}

pub fn first_token_owned(line: str) -> str {
    line.trim_start_view().to_owned()
}

test "a view borrows, an owned copy keeps its own storage" {
    let text = "  blood"
    let v = first_token_view(text)
    assert v == "blood"
    let owned = first_token_owned(text)
    assert owned == "blood" && owned.len() == 5
}
```

规则是：

- 返回 `view str` 时，调用方持有结果期间不能修改来源；适合「调用方本来就有原文本、只是扫一眼」的场景；
- 要保存、放进结构体字段、放进 `Vec<str>`、跨越来源块——一律 `to_owned()`；
- 同时提供两个入口通常比强迫调用方 `.to_owned()` 更清晰：名字里用 `view` 后缀（参考 `std.text.split_views` / `trim_start_view` 的命名）。

实跑输出：

```text
$ blood test own_demo_tests.blood --show-output
query-v2 test scope=reaching
hello.own.a view borrows, an owned copy keeps its own storage (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

## 一张图总结

```mermaid
stateDiagram-v2
    [*] --> 拥有: let v = 构造
    拥有 --> 借出: 传参 / let w = v[i]
    借出 --> 拥有: 最后一次使用后借用结束
    拥有 --> 被移走: move v / f(move v)
    被移走 --> 拥有: 重新赋值
    拥有 --> 独立副本: .clone() / .to_owned()
    独立副本 --> 拥有: 各自释放
    拥有 --> 线性: 线性类型
    线性 --> [*]: into_inner / release
    拥有 --> [*]: 最后一次使用后释放
```

把这张图记成一句话：**平常是借用，要改写 `mut`，要拿走写 `move`，要留下就 `clone`；最后使用的位置决定借用到哪里结束。** 下一篇讲「函数签名的另一半」：`needs` 和 `fails`——[（四）效果、错误与依赖注入](04-effects-errors-and-services.md)。
