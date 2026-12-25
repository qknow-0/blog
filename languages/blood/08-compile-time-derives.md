# （八）编译期代码生成：@derive 把 JSON、CLI、HTTP 的样板都写掉

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包。展开结果、CLI 输出、JSON/SQL/HTTP 测试均在 macOS 27.3 / Apple Silicon 实跑。
> 系列：Blood 系列（8/14）· 编译期代码生成。

写服务端程序，大量代码是「把结构体变成 JSON」「把命令行参数变成结构体」「把服务接口变成路由和客户端」。大多数语言靠宏、反射或者代码生成器；Blood 用的是 `@derive`：**在编译器里展开 trait 实现，展开过程本身跑在编译期 VM 上**。

仓库里一共有 13,761 处 `@derive(...)`——从最基础的 `Eq`、`Show`，到 `std.Json`、`cli.Command`、`sql.Row`、`http.Api`、`abi.C`。这一篇看看它怎么工作、长什么样，以及怎么用 `blood show --expanded` 检查生成代码。

## 目录

- [编译期到底指什么](#编译期到底指什么)
- [@derive 清单](#derive-清单)
- [看展开结果](#看展开结果)
- [CLI 派生](#cli-派生)
- [JSON 派生](#json-派生)
- [SQL 派生](#sql-派生)
- [HTTP 派生](#http-派生)
- [边界与限制](#边界与限制)
- [一张图总结](#一张图总结)

## 编译期到底指什么

仓库的 `docs/compiler-workflow.md` 有一句关键说明：

> Compile-time code runs on the BIR VM (both `const` initializers and `@derive` expansion).

也就是：

- **`const` 初始化器**的值在编译期用 BIR VM 求出来；
- **`@derive` 的展开**也在同一个编译期 VM 上运行；
- 编译期代码有**预算**：`@budget(max_steps:, max_heap_allocs:, max_buffer_copies:)`。默认编译期上限是 5000 万步、100 万次堆分配（可以调到 5 亿步、1000 万次分配，到顶会拒绝）。跑飞了的 `const` 或 derive 会被预算拦住，而不是卡死编译器。
- 同一套 `@budget` 在运行时是 trap：`step_budget_exceeded`、`heap_budget_exceeded`、`buffer_copy_budget_exceeded`。预算会阻止内联，所以要加在小的私有测试 wrapper 上，别加在热路径函数上。

编译器里负责这件事的目录（生产行数，不含测试）：

| 目录 | 行数 | 职责 |
|---|---:|---|
| `compiler/derive/` | 1,813 | `@derive` 的名字解析、排序、ID 映射 |
| `compiler/eval/` | 34,929 | 编译期求值（BIR VM） |
| `compiler/comptime/` | 3,815 | 编译期折叠、种子根 |
| `compiler/check/` | 58,584 | 把展开出来的定义当普通代码做类型/所有权检查 |

`@derive` 没有运行时反射，也没有「运行时发现结构体字段」这回事；所有实现代码在编译期就已经生成好，运行时就是普通的函数调用。

## @derive 清单

语言参考列出的常见可派生项：

```text
Copy, Eq, Ord, Hash, Show, Default
std.Json          JSON 编解码
std.SoA           结构体数组（每个字段放一个 Vec）
std.Draw          终端/UI 绘制
bind.Pack         二进制打包（varint/ZigZag）
cli.Command       命令行参数解析
http.Api          HTTP 服务路由 + 类型化客户端
sql.Row           查询结果行解码
abi.C / abi.Metal C 头文件 / Metal 结构体声明
verify.Statechart 状态图
```

不变量：

- **不要 `@derive(Clone)` 或 `@derive(std.Clone)`**：`.clone()` 是内建能力，由类型结构决定 `Clone` 是否成立；写了会被 `derive_attr` 拒绝。
- `std.Copy` 是结构标记，用 `@derive(Copy)` 声明；`Discard`、`Storable`、`Portable`、`Shareable` 这些结构 trait 由类型的组成结构决定，**不能**手写 `impl`。
- 运算符只有 `std.Eq` 与 `std.Ord` 会被 `==`、`<` 等调用；算术运算符不可重载。
- 泛型类型上的 `@derive` 生成一份泛型实现，在每个使用点实例化（语言参考的 `Duo<T>` 例子：`@derive(std.Eq, std.Show) pub struct Duo<T> { a: T, b: T }`）。
- `@derive(Eq, Ord)` 的枚举按 **tag 优先**比较；枚举变体的声明顺序就是 tag 顺序。
- 手写 `impl` 也可以（比如 `trait Described` 和 `impl Described for Shape`，第（二）篇）——`@derive` 只是替你写常见实现。

## 看展开结果

`blood show --expanded` 会打印 derive 生成的代码。对第（二）篇的 `Point`：

```blood
@derive(Copy, Eq, Show)
pub struct Point { x: i64, y: i64 = 0 }
```

```text
$ blood show hello.basics.Point --expanded
// @derive hello.basics.Eq_for_Point
namespace hello.basics;

impl std.Eq for Point {
    fn eq(v0: Point, v1: Point) -> bool {
        std.Eq.eq(v0.x, v1.x) && std.Eq.eq(v0.y, v1.y)
    }
}

// @derive hello.basics.Show_for_Point
namespace hello.basics;

impl std.Show for Point {
    fn show(v0: Point, mut v1: str) {
        std.Show.show("Point { x: ", mut v1)
        std.Show.show(v0.x, mut v1)
        std.Show.show(", y: ", mut v1)
        std.Show.show(v0.y, mut v1)
        std.Show.show(" }", mut v1)
    }
}
```

生成的代码是**人类可读的普通 Blood**：

- `Eq` 逐字段展开 `std.Eq.eq`；
- `Show` 推入字面量片段，再逐字段调用 `std.Show.show`（`mut v1: str` 是就地追加的字符串缓冲）；
- 名字形如 `Eq_for_Point`、`Show_for_Point`；`blood map --sig` 里能看到它们作为 `impl Eq for hello.basics.Point` 出现。

复杂派生的规模也不小：对 `@derive(std.Json, Eq, Show) struct User { id: i64, name: str }`，在实验室项目里 `blood show User --expanded | wc -l` 是 **279 行**——JSON 的 `from_json_at` 要处理嵌套深度、字段名匹配、缺字段、类型不符、空白跳过等。这也是为什么更该看展开结果而不是猜它生成了什么。

## CLI 派生

`skills/blood/examples/cli/main.blood` 是一个完整的 CLI 例子（我们把 `namespace` 改成 `hello.cli` 放进实验室项目）：

```blood
@derive(cli.Command)
pub struct Greet {
    @cli.Command(short: "n", help: "How many times to greet", default: "1")
    count: u64,
    @cli.Command(positional: true, help: "Who to greet")
    names: Vec<str>,
}

pub fn greet(g: Greet) needs { std.sys.Stdio } fails { std.sys.IoError } {
    for name in g.names {
        for _ in 0..g.count {
            std.sys.Stdio.write_out("hello, $name\n")?
        }
    }
}

pub fn main() -> u8 needs { std.sys.Env, std.sys.Stdio } {
    try {
        let g = cli.parse<Greet>(std.os.args())?
        greet(g)?
        0
    } catch {
        std.sys.IoError { .. } => 1,
        u => cli.report(u),
    }
}
```

`@cli.Command` 给字段打标签：

- `short: "n"` → `-n`
- `help: "..."` → 帮助文本
- `default: "1"` → 默认值
- `positional: true` → 位置参数（`names: Vec<str>` 收集所有剩余位置参数）

`cli.parse<Greet>(args)` 返回 `Result`；失败时 `catch` 里的 `u => cli.report(u)` 打印用法并把退出码作为 `main` 的 `u8` 返回。

实跑三个场景：

```text
$ blood run hello.cli.main -- -n 2 ana bob
hello, ana
hello, ana
hello, bob
hello, bob

$ blood run hello.cli.main -- --help
`greet [-n N] NAME...`: greet each name `n` times (default once).

Usage: greet [OPTIONS] [NAMES]...

Arguments:
  [NAMES]...  Who to greet

Options:
  -n, --count <COUNT>  How many times to greet [default: 1]
  -h, --help           Print help

$ blood run hello.cli.main -- --nope
error: unexpected argument '--nope' found

  tip: to pass '--nope' as a value, use '-- --nope'

Usage: greet [OPTIONS] [NAMES]...

For more information, try '--help'.
# 退出码是 2
```

帮助文本、默认值、错误提示和退出码全由 derive 生成。源文件里还有两个测试：`cli.parse<Greet>(["-n", "2", "ana", "bob"])` 断言字段解析正确；`greet` 测试用 `std.sys.Stdio.Capture` 断言输出恰好是 `"hello, ana\nhello, ana\n"`。

## JSON 派生

第（七）篇已经用过 `@derive(std.Json)`：

```blood
@derive(std.Json, Show)
struct Rec { name: str, n: u64, tags: Vec<str> }
```

实跑结果：

```text
json: {"name":"blood","n":7,"tags":["lang","systems"]}
decoded: blood/7
```

需要知道的细节：

- 字段顺序按结构体声明顺序输出；没有额外空白（要格式化用 `std.json.format_pretty`）。
- `decode<T: std.Json>(str) -> T fails { std.json.Bad }`；生成代码包含嵌套深度检查（最多 128 层）和字段匹配，错误带字节偏移与期望 token。
- 缺失字段或类型不符时，`Bad { at, field, expected, found }` 能直接定位到偏移。
- 只想要类型安全的一部分字段或者流式处理，用 `std.json.Cursor` 或 `std.json.Framer`/`decode_bytes`，不必走整结构体派生。
- 对没有 derive 的类型，编译器会拒绝 `encode`/`decode`，而不是留到运行时缺字段。

## SQL 派生

需要两个包：接口 `sql` 和 SQLite 适配器 `sql.sqlite`（它们都会拉 `bsqlite`，第（十一）篇讲包管理）。`pkgdemo` 项目里的实测：

```blood
@derive(sql.Row)
struct Order { customer: str, total: i64 }

test "find orders over 100" {
    provide { std.sys.Clock.Live, sql.sqlite.Memory } {
        sql.exec_script("CREATE TABLE orders(customer TEXT, total INTEGER)")?
        let _ = sql.exec(
            "INSERT INTO orders(customer, total) VALUES(?, ?), (?, ?)",
            [sql.text("Acme"), sql.int(45), sql.text("Beacon"), sql.int(180)],
        )?
        let query = "SELECT customer, total FROM orders WHERE total > ?"
        let rows = sql.query_as<Order>(query, [sql.int(100)])?
        assert rows.len() == 1 && rows[0].customer == "Beacon"
    }
}
```

```text
$ blood test orders_tests.blood --show-output
query-v2 test scope=reaching
pkgdemo.find orders over 100 (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

`@derive(sql.Row)` 生成从结果行到结构体的解码（按列名/顺序读列、类型转换、缺列或多列报错）。包 README 里还有更舒服的 `sql"..."` 插值写法：

```blood
let name = "alpha"
let created = sql"INSERT INTO items(name) VALUES($name) RETURNING id, name".returning_one<Item>()?
let found = sql"SELECT id, name FROM items WHERE id = ${created.id}".query_one<Item>()?
```

`$name` / `${expr}` 里的值通过**绑定参数**发给数据库，**不会**拼进 SQL 文本——同样是走了参数化，不是字符串拼接。这段我们在 `pkgdemo` 也实跑通过：

```text
$ blood test sql_interp_tests.blood --show-output
pkgdemo.sql interpolation binds values (depth 0, Direct) native
  pass cases=1
()
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

## HTTP 派生

`@derive(http.Api)` 作用于一个 `service` 声明上，生成路由、handler 调度，以及一份类型化客户端。下面是在 0.0.22 上实测通过的版本：

```blood
namespace pkgdemo

@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }

@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}

layer UsersLive: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}

test "get a user" {
    provide { UsersLive, Users.App, http.Call.Loopback } {
        let api = Users.Client { base: "http://local" }
        assert api.get(42)?.name == "Ada"
    }
}
```

```text
$ blood test users_tests.blood --show-output
query-v2 test scope=reaching
pkgdemo.get a user (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

这段有几个值得注意的地方：

- **`Users.App` / `Users.Client`** 是 0.0.22 里的派生名字；`http.Call.Loopback` 让客户端请求直接进服务端处理器，不开套接字。
- 把客户端表达式绑定到局部变量再调方法：`let api = Users.Client { base: "http://local" }`。直接链式调用结构体字面量的点方法，在 0.0.22 上会报 `not_built_yet: construct: malformed`。
- **我们踩到的文档漂移**：仓库 HEAD 的 README 已经写成 `Users.Http.App` / `Users.Http.Client`，并且把客户端写成一行链式调用；用 0.0.22 发行包跑时两种写法都不匹配，会分别报 `unbound_name` 或 `construct: malformed`。我们是从 `blood pkg add http` 下载到本地的 v0.0.22 包 README（`.blood/pkgs/<hash>/README.md`）里找到正确写法的。这正是 pre-alpha 的日常：**以你实际用的发行包为准**。
- 派生会生成路由冲突检查（`http.RouteConflict`）、处理参数提取、请求体解码、响应编码，以及把 handler 的 `fails` 错误类型映射成 HTTP 状态码（`std.NotFound` → 404，`Malformed`/`Overflow` → 400，`std.sys.IoError` → 500，请求体不是期望的 JSON → 422；自定义错误类型实现 `impl http.Status`）。
- `pkg/http` 还提供原始的 `http.App` 层（自己 `routes` + `handle`）作为逃生口；仓库 `bench/everyday/todobackend` 就是完整例子。

## 边界与限制

- **编译期代码的预算是硬边界**：默认 5000 万步 / 100 万次分配；`const` 初始化器也一样受限。别在编译期写大循环。
- **`@overflow(wrap)` 是逐函数的**：让 `+`、`-`、`*`、一元 `-` 回绕，移位按位掩码；`MIN / -1` 和 `MIN % -1` 仍然 trap。默认是 `@overflow(trap)`（检查溢出）。算术溢出默认 trap 是 Blood 的鲜明取舍——第（十二）篇会看到它与基准的关系。
- **没有运行时反射**：`@derive` 只能生成代码，不能根据运行时的类型名字符串找字段。
- **闭包字面量不能自己声明 `fails` 集合**：它从参数类型继承；存起来的闭包只能是 `fn(...)`（第（二）篇）。
- **派生不替代 trait 设计**：`service` + `layer` 管的是另一层（接口调用与依赖替换，第（四）篇）；`@derive` 管的是数据结构上的机械实现。
- **展开后的代码是普通代码**：可以 `blood show --expanded` 看、`blood map` 查、测试直接调；但生成的名字（`Json_for_User`、`Show_for_Point`）属于编译器约定，不要自己的代码去依赖这些名字。
- **派生代码同样受所有权检查**：例如 `Stdio.Capture` 的测试里、`greet` 的 `?` 传播，都是检查器逐行验过的，不是「宏展开绕过检查」。

## 一张图总结

```mermaid
flowchart LR
    A["源码 .blood"] --> B["解析为 AST"]
    C["const 初始化器"] --> D["BIR VM 编译期求值"]
    B --> E["@derive 展开"]
    E --> D
    D --> F["类型检查 + 所有权检查"]
    F --> G["BIR"]
    G --> H["LLVM IR 分片"]
    H --> I["clang 编译 + 链接"]
    J["blood show --expanded"] -.->|"查看生成代码"| E
```

一句话带走：**`@derive` 不是运行时魔法，而是编译期展开成普通 Blood**；用 `blood show --expanded` 看它写了什么，用 `@budget` 管住编译期计算，用本机发行包对照 API 名。

下一篇走进编译器本体：一个 67 万行 Blood 写成的自举编译器，阶段怎么分、BIR 是什么、LLVM 与原生后端怎么选——[（九）自举编译器](09-self-hosted-compiler.md)。
