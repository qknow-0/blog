# （七）标准库：str 管文本，Bytes 管字节，Map 默认不安全

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。示例程序 `stdlib_demo.blood` 与测试均在 macOS 27.3 / Apple Silicon 实跑。
> 系列：Blood 系列（7/14）· 标准库。

有一个经典的「选盒子」问题：你手上是一段数据，它到底是文本、字节，还是键值集合？选错了，要么到处 `clone` 和转换，要么踩上哈希碰撞。

Blood 的标准库把这些选择做成明确的类型：

- **`str` 管 UTF-8 文本**，24 字节，≤23 字节内联；
- **`[u8]` / `Vec<u8>` / `Bytes` 管字节**，不假设 UTF-8；
- **`Map` / `Set` / `OrderedMap` 是快速但不加随机种子的哈希集合**，只给可信键；不可信的键用 `SecureMap`。

这一篇把 `std/` 的版图和常用类型过一遍，最后给出一个能打印真实输出的演示程序。

## 目录

- [标准库的版图](#标准库的版图)
- [文本 str](#文本-str)
- [字节与缓冲区](#字节与缓冲区)
- [序列与切片](#序列与切片)
- [集合](#集合)
- [JSON](#json)
- [其他常用模块](#其他常用模块)
- [实跑演示](#实跑演示)
- [一张图总结](#一张图总结)

## 标准库的版图

`std/` 下有 639 个 `.blood` 文件。顶层是单文件模块（`vec.blood`、`map.blood`、`text.blood`、`bytes.blood`、`json.blood`、`tasks.blood`、`test.blood`、`sort.blood`、`num.blood` 等），再按领域分子目录：

| 领域 | 子目录 |
|---|---|
| 集合与数据结构 | `algebra/`、`btree/`、`bytes/`、`heap/`、`map/`、`patch/`、`vec/` |
| 文本、编码与 Web 格式 | `enc/`、`json/`、`parse/`、`text/`、`url/` |
| 数学与数值 | `bigint/`、`math/` |
| 压缩、加密与序列化 | `bind/`、`bit/`、`compress/`、`crypto/` |
| 系统、宿主服务与 FFI | `ffi/`、`mem/`、`os/`、`path/`、`sys/` |
| 并发、运行时与工具 | `cli/`、`hot/`、`meta/`、`perf/`、`rt/`、`sim/`、`sync/`、`test/`、`ws/` |

裸名可用的 `@prelude` 包括 `Vec`、`Box`、`Option`、`Result`、`Map`、`Set`、`Ordering`、`NotFound`、`Eq`、`Copy`、`Storable`、`Shared`、`Mutex`、`Atomic`。其余一律写完整路径，例如 `std.text.join`、`std.sys.Fs`。

> 警告依旧成立：`std.crypto` 和 `std.hash` 里的 BLAKE3 未审计，不要用于生产（第（十三）篇）。

## 文本 str

`str` 是**拥有所有权的 UTF-8 文本**，24 字节；短文本内联存储。常用方法（点号调用即可，签名来自 `blood guide std`）：

```text
.len() -> u64            .is_empty() -> bool       .byte(i) -> u8
.starts_with(s) / .ends_with(s) / .contains(s) -> bool
.find(s) -> u64 fails { NotFound }  .find_from(s, from)
.trim() -> str           .trim_start_view() -> view str   .trim_end_view() -> view str
.split(sep) -> Vec<str>  .lines() -> Vec<str>      .replace(a, b) -> str
.push(s)                 .chars() -> Chars (for c: u32)   .is_char_boundary(i)
```

几个必须记住的语义：

- **长度是字节数**：`s.len()` 不数「字」，数 UTF-8 字节。
- **切片切在字符中间会 trap**（`utf8_boundary`）。比如 `"血"[0..1]` 会炸——「血」是 3 个字节。先 `s.is_char_boundary(i)` 或 `s.floor_char_boundary(i)`，或者按 `.chars()` 迭代。
- **没有 `+`**：拼接用 `s.push(t)`，或者模板 `"$a$b"` / `"${expr}"`（要求 `Show`）。
- `trim()` / `split()` / `lines()` 返回**拥有所有权的 `str` / `Vec<str>`**；要零拷贝视图用 `trim_start_view()`、`trim_end_view()`、`std.text.split_views(s, sep) -> Vec<view str>`。
- `find` 找不到是**失败**（`NotFound`），不是返回 `None`；用 `??` 给默认值，或改 `try { s.find(x)? } catch { NotFound { .. } => ... }`。
- `from_utf8(Vec<u8>)` / `from_utf8_slice([u8])` 校验失败 `Malformed`；`std.text.from_utf8_lossy` 把非法字节换成 U+FFFD。
- 自己从外部读字节做文本时：收进 `std.bytes.Bytes`，最后 `b.to_str()?` 做一次 UTF-8 校验，比逐段校验省事。

## 字节与缓冲区

三种字节容器，按分配模式选：

| 类型 | 特点 | 用途 |
|---|---|---|
| `[u8]` | 借用切片 `(ptr, len)`，16 字节 | 只读扫描、传给函数；函数签名里 `[u8]` 自动接受数组、`str`、`Vec<u8>`、`Bytes` |
| `Vec<u8>` | 拥有、可增长（24 字节头） | 返回给调用方；`b"..."` 可以填进去 |
| `std.bytes.Bytes` | 追加型构建器，`view_of()` 借出、`into_vec()` 零拷贝转走 | 循环里反复 `push_*`，避免每步重新分配 |

`Bytes` 常用操作：

```text
Bytes.new() / Bytes.with_capacity(n) / Bytes.zeroed(n)
.push_byte(b) / .push_bytes(d[a..b]) / .push_str(s) / .push_u64(x) / .push_i64(x)
.push_u16_le(x) / push_u32_be(x) / push_u64_le(x) ...（原始字节）
.view_of() -> [u8]        .slice_mut(from, to) -> [u8]    .resize(n, fill)    .clear()
.to_str() -> str fails { Malformed }   // 校验 UTF-8，拥有
.into_str(move b) -> str fails { Malformed }  // 校验并转移存储，不拷贝
.into_vec(move b) -> Vec<u8>          // 零拷贝
Bytes.from_vec(move v)                // 零拷贝反向
```

`b"..."` 是固定长度字节数组 `[u8; N]`（不是 `str`）。我们演示程序里的 `std.sys.Fs.write("/a.txt", b"hi")` 就是字节字面量。

更底层的协议编解码：

- `std.bytes.Reader.new([u8])` 是零分配、`Copy` 的游标：`u8()`、`u32_le()`、`take(n) -> Option<[u8]>`、`skip(n)`、`pos()`、`remaining()`。
- `std.bytes.Writer.new()` / `with_capacity(n)`：`push_u64_le`、`push_hex`、`view_of()`、`into_vec()`。
- `std.bind.Pack`：规范化的无符号 varint（拒绝 `80 00` 这种非最短编码）和 ZigZag 有符号编码，配 `@derive(bind.Pack)` 生成结构体编解码（第（八）篇）。没有 LEB128，要 LEB128 用 `pkg/binfmt` 的 `SpanCursor` / `ByteSink`。
- 帧格式：`out.push_u32_be(0)` 占位 → 写 payload → `out.put_u32_be(at, length)` 回填。

常见错误：把 `Bytes` 当 `[u8]` 直接下标？可以，`Bytes` 的 `view_of()` 借出切片后用 `d[a..b]`；`.len()` 直接有。别在循环里 `Vec<u8>.push` 之后又保存了旧切片——`Vec` 扩容后旧视图的借用会被所有权检查拦住（不是静默悬垂）。

## 序列与切片

```blood
let arr: [u64; 3] = [1, 2, 3]   // 定长数组，内联在栈/结构体里
let sl: [u64] = arr              // 借用切片
let v: Vec<u64> = [1, 2, 3]      // 拥有所有权的 Vec（24 字节头）
```

| 访问方式 | 结果 | 说明 |
|---|---|---|
| `v[i]` | `T`（借用视图） | 越界直接 trap（`bounds_check`）；确认下标合法时最快 |
| `v.get(i)` | `T fails { NotFound }` | 失败可 `??` 或 `catch`；在 `Vec` 上是**克隆** |
| `v.get_view(i)` | `Option<view T>` | 不克隆 |
| `v.get_cloned(i)` | `Option<T>` | 明确要一份拷贝 |
| `v.view_of()` | `[T]` | 借出整个切片；`v.slice_mut(a, b)` 可变切片 |

常用方法：`Vec.new<T>()`、`Vec.with_capacity<T>(n)`、`Vec.filled<T>(n, v)`、`push` / `pop`（失败 `NotFound`）、`retain` / `sort` / `sort_by` / `map` / `filter` / `fold` / `find` / `contains`、`append_move` / `append_copy`、`clear()`（保留容量，适合循环复用）、`truncate(n)`、`reverse()`。

陷阱清单（来自 `blood guide traps`）：

- **`Vec.remove(0)` 是 O(n) 搬移**：循环里频繁删头用 `std.VecDeque.pop_front`、游标，或者 `v.reverse()` 后 `v.pop()`（此时末尾就是头部）。
- `v.get(i)` / `find` / `filter` 会克隆；只读用 `get_view` / `v[i]`，原地过滤用 `retain`。
- `Vec.slice(v, a, b)` 会分配新 `Vec`；只要切片用 `v.view_of()[a..b]` 或 `v.slice_mut(a, b)`。
- `Vec.append_cloned` 会克隆每个元素；能转移就用 `append_move`。
- `v.reserve(spare)` 预留容量、`v.clear()` 复用缓冲区，能显著减少分配。

## 集合

`Map<K, V>` / `Set<T>` 在 `@prelude` 里，`std.OrderedMap` 要写完整路径。共同约束：键 `K` 或元素 `T` 必须 `Eq + Hash`。

### 默认 Map 的两个重要事实

1. **不加密随机种子**。`std.Map` / `std.Set` / `std.OrderedMap` 用固定哈希，不做随机化。好处是快、每次运行顺序一致、编译期也能用；坏处是**能构造键的人可以挑碰撞让每次查找退化成线性扫描**。所以：
   - 键来自外部（HTTP 参数、文件、用户输入）→ 用 `std.SecureMap<K, V>`（SipHash-1-3 + 随机密钥，`needs { std.sys.Random } fails { std.sys.IoError }`）；
   - `caps: []` 的包不能碰 `Random`，用 `std.BTreeMap` / `std.BTreeSet`（或者测试/编译期专用的固定密钥 `with_key`）。
2. **`Map` 保持插入顺序，直到你 `remove`**。文档原话：
   - `Map.remove(k)` 是 O(1) 交换删除：把最后一个元素挪进空位（顺序变了）；
   - `Map.shift_remove(k)` 保持其余元素的插入顺序（有搬移开销）；
   - `std.OrderedMap` 的 `remove` 也保持顺序（它不在 prelude，要 `std.OrderedMap.new<K, V>()`）。

后文「实跑演示」里的真实输出会验证这一点。

常用操作：

```text
Map.new<K, V>()
m.insert(move k, move v)       // 键值被 move 进去
m.get(k) -> V fails { NotFound }      // 克隆值
m.lookup(k) -> Option<V>       // 克隆值
m.get_view(k) -> Option<view V>       // 借用值
m.contains(k) -> bool          // O(1) 查键，不取值
m.keys_view() / m.values_view() -> 切片
m.for_each { k, v => ... }     // 遍历，不克隆
m.into_entries()               // 消费 map，拿走键值
m.len()
```

`Set.new<T>()`，`insert` 返回 `bool`（是否新插入），`remove` 返回 `bool`，`contains`，`items_view()`。

### 不可信键的安全表

用 `provide { std.sys.Random.Fixed }` 固定随机源，就能写确定性的安全表测试（我们实测）：

```blood
test "untrusted keys go in a SecureMap" {
    provide { std.sys.Random.Fixed } {
        let m = std.SecureMap.new<str, u64>()?
        m.insert("alice", 1)
        m.insert("bob", 2)
        assert m.get("alice")? == 1
        assert m.len() == 2
    }
}
```

实跑输出：

```text
hello.secure.untrusted keys go in a SecureMap (depth 0, Direct) native
  pass cases=1
()
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

`pkg/http` 自己信不过任何请求头，所以它**根本不把请求头放 map**：按顺序扫描，并限制数量（HTTP/1.1 默认 32 个，除非调高 `ConnLimits.max_headers`）。这个例子值得学：当键不可信、表又高频时，不放表有时比换安全表更简单。

## JSON

`std.json` 是标准库的一部分，派生入口是 `@derive(std.Json)`：

```blood
@derive(std.Json, Show)
struct Rec { name: str, n: u64, tags: Vec<str> }

let rec = Rec { name: "blood", n: 7, tags: ["lang", "systems"] }
let js = std.json.encode(rec)
let back: Rec = std.json.decode(js)?
```

- `std.json.encode<T: std.Json>(T) -> str`；`std.json.decode<T: std.Json>(str) -> T fails { std.json.Bad }`。
- `std.json.format_pretty(str) -> str fails { std.json.Bad }` 把紧凑 JSON 美化（缩进默认 2，`PrettyOptions { indent, max_output }`）。
- 解析失败是 `std.json.Bad { at, field, expected, found }`，包含字节偏移和期望的 token 类型——诊断信息很具体。
- 流式 NDJSON：`std.json.Framer` + `std.json.decode_bytes<T>`（Wasm 基准的 `json_ndjson` 用的就是它）。
- 只要字段子集或按需读取？`std.json.Cursor.new([u8])` 提供 `.field(name)` / `.as_u64()` 等按字段读取的游标，`blood guide std` 有签名。
- 派生生成的 `from_json_at` 会检查嵌套深度（默认最多 128 层），并在字段缺失/类型不符时报带位置的 `Bad`。

真正生成的 JSON 长什么样？看演示程序的输出：`{"name":"blood","n":7,"tags":["lang","systems"]}`——字段顺序按结构体声明顺序，紧凑无空格。

## 其他常用模块

- **`std.num`**：`parse_u64` / `parse_i64`（失败 `Malformed`、`std.Overflow`）、`parse_f64`、`min` / `max` / `clamp`、`.to_u64()` / `.to_i64()` 等转换；`std.u64.MAX`、`std.i64.MIN` 这样的伴生常量。
- **`std.text`**：`join(Vec<str>, sep)`、`show<T: Show>(T)`、`push_u64(mut s, n)`、`decode_char`、`Chars` 迭代器。
- **`std.path`**：`join(a, b)`、`parent`、`normalize`、`relative(base, p)`、`OsPath.from_str`；路径是字节/OS 路径语义，跨平台细节在 `std.path.OsPath`。
- **`std.sort`**：通用排序；`Vec.sort` / `sort_by` 更常用。
- **`std.enc`**：hex、base64、base32、percent 编码/解码（Wasm 基准和包大量使用）。
- **`std.compress`**：deflate、gzip、zstd 的编码与解码（在标准库里，不是外部包）。
- **`std.url`、`std.uuid`、`std.mime`、`std.unicode`、`std.utf16`**：各自领域的小模块。
- **`std.hash` / `std.crypto`**：BLAKE3、SHA-256、AES-GCM 等——**未审计**，仅当学习/基准，不要进生产（第（十三）篇）。

## 实跑演示

`stdlib_demo.blood` 一次性展示了 JSON 编解码、`Map` 的 `remove` / `shift_remove` 顺序差异、`lines`、`split_views` 和 `of_str`：

```blood
namespace hello.stdlib

@derive(std.Json, Show)
struct Rec { name: str, n: u64, tags: Vec<str> }

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError, std.json.Bad } {
    let out = std.bytes.Bytes.new()

    let rec = Rec { name: "blood", n: 7, tags: ["lang", "systems"] }
    let js = std.json.encode(rec)
    let back: Rec = std.json.decode(js)?
    out.push_str("json: ")
    out.push_str(js)
    out.push_str("\ndecoded: ${back.name}/${back.n}\n")

    let m = Map.new<str, u64>()
    m.insert("b", 2)
    m.insert("a", 1)
    m.insert("c", 3)
    out.push_str("map keys: ")
    for k in m.keys_view() { out.push_str("$k ") }
    let _ = m.remove("b")
    out.push_str("| after remove: ")
    for k in m.keys_view() { out.push_str("$k ") }
    out.push_str("\n")

    let m2 = Map.new<str, u64>()
    m2.insert("b", 2)
    m2.insert("a", 1)
    m2.insert("c", 3)
    let _ = m2.shift_remove("b")
    out.push_str("| after shift_remove: ")
    for k in m2.keys_view() { out.push_str("$k ") }
    out.push_str("\n")

    let text = "ann,5\nbob,3\n"
    out.push_str("lines: ${text.lines().len()}\n")
    let parts = std.text.split_views("a,b,c", ",")
    out.push_str("split_views: ${parts.len()} -> ${parts[0]}/${parts[2]}\n")

    let bytes = std.bytes.of_str("hi")
    out.push_str("bytes: ${bytes.len()}\n")

    std.sys.Stdio.write_out(out.view_of())?
    0
}
```

实跑输出：

```text
$ blood run hello.stdlib.main
json: {"name":"blood","n":7,"tags":["lang","systems"]}
decoded: blood/7
map keys: b a c | after remove: c a 
| after shift_remove: a c 
lines: 2
split_views: 3 -> a/c
bytes: 2
```

逐行解释：

- **JSON**：`encode` 产出紧凑 JSON，`decode` 回读成功；字段顺序跟结构体声明一致。
- **`map keys: b a c`**：`Map` 按插入顺序（`b`、`a`、`c`）遍历。
- **`after remove: c a`**：`remove("b")` 把最后一个键 `c` 搬到 `b` 的空位，于是顺序变成 `c a`——O(1) 交换删除的证据。
- **`after shift_remove: a c`**：`shift_remove("b")` 搬移后续元素，保持插入顺序。
- **`lines: 2`**：`lines()` 返回 `Vec<str>`，2 行。
- **`split_views: 3 -> a/c`**：`split_views` 返回 3 个 `view str`，第一个 `a`、第三个 `c`。
- **`bytes: 2`**：`std.bytes.of_str("hi")` 得到 2 字节。

注意输出里 `after remove: c a` 后面还跟了一个空格——因为循环是 `"$k "`，每个键后都带空格，包括最后一个。这是真实输出的样子，没有手工修掉。

## 一张图总结

```mermaid
flowchart TD
    A["手上有一段数据"] --> B{"它是 UTF-8 文本吗"}
    B -->|"是"| C["str 或 view str"]
    B -->|"不是或不确定"| D["字节: 切片, Vec u8, 或 Bytes"]
    C --> E{"要保存, 放进字段或跨块吗"}
    E -->|"是"| F["拥有所有权的 str"]
    E -->|"否"| G["view str"]
    D --> H{"要反复追加吗"}
    H -->|"是"| I["std.bytes.Bytes"]
    H -->|"否"| J["u8 切片 或 Vec u8"]
    K["键值集合"] --> L{"键可信吗"}
    L -->|"不可信"| M["std.SecureMap"]
    L -->|"可信"| N["Map, Set, 或 OrderedMap"]
```

选型的口诀：

- **文本用 `str`，要借就 `view str`，要攒字节就 `Bytes`**；
- **键可信用 `Map`，键不可信用 `SecureMap`**；
- **要保留插入顺序又删中间元素，用 `shift_remove` 或 `OrderedMap`**；
- **只读 borrowing 用 `get_view` / `keys_view` / `for_each`，别顺手 `.get()` 把值克隆一遍**。

下一篇讲「让编译器替你写代码」：`@derive` 展开、CLI / JSON / SQL / HTTP 派生，以及怎么用 `blood show --expanded` 检查生成结果——[（八）编译期代码生成](08-compile-time-derives.md)。
