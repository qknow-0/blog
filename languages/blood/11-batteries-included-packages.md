# （十一）开箱即用的包生态：90 个包，SQLite、HTTP 和 GPU 窗口都在仓库里

> 本文基于 Blood 0.0.22 官方 macOS arm64 发行包与 anomalyco/blood 仓库快照 f722a84（2026-12-24）。SQL、HTTP 测试与包管理命令在 macOS 27.3 / Apple Silicon 实跑；UI 部分只读仓库示例，未在本机跑图形窗口。
> 系列：Blood 系列（11/14）· 包生态。

大部分语言的「开箱即用」是「标准库 + 官方包管理器的推荐清单」。Blood 的仓库里直接放着 `pkg/` 目录：**90 个第一方包目录，从纯 Blood 写的 SQLite、HTTP/1.1 和 HTTP/2 服务器、正则引擎，到原生 GPU 窗口 UI、图像甚至 PDF**。很多包不是小玩具——`bsqlite` 有 259 个文件、20 万行；`ui` 有 297 个文件、20.5 万行；`http` 有 207 个文件、16 万行。

同时它有一套**能力（caps）+ 授权（grants）**的依赖模型：你加一个包，它要什么能力会先拦下来让你确认，transitive 依赖要根包逐条授权。这一篇看包系统怎么用、包里有什么，以及 SQLite 和 HTTP 两个端到端实测。

## 目录

- [包、工作区与依赖来源](#包工作区与依赖来源)
- [能力与授权](#能力与授权)
- [清单与锁文件](#清单与锁文件)
- [90 个包里有什么](#90-个包里有什么)
- [实跑一 SQLite](#实跑一-sqlite)
- [实跑二 HTTP 服务](#实跑二-http-服务)
- [实跑三 原生 UI](#实跑三-原生-ui)
- [自研工具](#自研工具)
- [什么时候会卡住](#什么时候会卡住)
- [一张图总结](#一张图总结)

## 包、工作区与依赖来源

一个包有一个 `package.blood`，最小只要：

```blood
Package { name: "app" }
```

常用字段：`name`、`version`、`entry`（`blood run` 默认运行的入口）、`deps`、`test_deps`、`caps`、`test_caps`、`grants`（没有 workspace 时放这里）、`toolchain`、`ffi` / `allow_ffi` / `allow_callbacks`，以及 `batches`（像编译器那样把文件分批加载）。

工作区用一个 `workspace.blood` 收拢多个成员：

```blood
Workspace { members: ["app", "pkg/*"] }
```

`members` 必填；`*` 只匹配一层，`**` 匹配所有层。工作区里 `grants` 和 `toolchain` 也放在根上。

依赖来源三种：

| 来源 | 写法 | 行为 |
|---|---|---|
| 官方版本包 | `.Blood`（默认） | 从 compiler 的 `vX.Y.Z` 标签获取；`blood pkg add csv` 就是这种 |
| 工作区本地路径 | `.Path { path: "../shared" }` 或省略 `source` 按名字找成员 | 直接读工作区目录 |
| Git 仓库 | `.Git { url, tag \| branch \| rev, path? }` | `path` 选子目录；`package.lock` 固定到 commit |

**没有中心包仓库**。发布一个包的方式是：把仓库推到 Git、打 tag（`git tag v0.1.0 && git push --tags`），别人用 `blood pkg add github:owner/mylib@v0.1.0` 或带 `--path pkg/foo` 的子目录。包里的程序（例如 examples）要单独放到工作区成员里，因为从外部拉取时，库包里的 `main` 会被要求具备相应权限。

关于版本：`toolchain: "X.Y.Z"` 固定编译器版本（不写 `v`）；`blood toolchain use/install/list/default` 管理本地版本；`.Blood` 依赖始终跟着当前编译器版本标签走。我们在 `pkgdemo` 里加的包全部是 `version: "0.1.0"`，但 `lock` 里的 `ref` 是 `refs/tags/v0.0.22`，`commit` 是 `0d07ddcf89721ce27cff19f8a346029fc0f28937`——**正好就是 v0.0.22 发布说明里写的归档构建 commit**。

## 能力与授权

这是 Blood 包系统里最有意思、也最需要实操一遍的部分。

### 能力清单

`caps` 可以列：`.Fs`、`.Net`、`.Process`、`.Env`、`.Stdio`、`.Tty`、`.Clock`、`.Random`、`.Db`、`.Scheduler`；`[]` 表示一样都不给；**不写 `caps` 等于全部允许**。`test_caps` 是测试时额外允许的集合。

准确的边界（避免误解）：

- `caps` 限制的是**这个包自己的代码可以 `provide` 什么**、它的 `main` 可以 `needs` 什么，以及**你可以授予依赖什么**；
- 它**不限制调用方传进来的服务**：一个声明 `needs { std.sys.Env }` 的函数，即使所在包 `caps: []` 也能读环境变量，因为提供者不是它；
- 在你自己的 workspace 里，想限权就得给**每个**包都写 `caps`；不写 `caps` 的成员可以用任何能力，哪怕你的 `caps` 和它的 `Dep.caps` 都是 `[]`；
- **从别处拉来的包**会被检查需要什么：直接依赖只能要 `Dep { caps }` 列出的能力（或更少，如果它自己的 `caps` 更小）；间接依赖如果要用能力，根包需要在 `grants` 里用 `via` 链名逐条授权。

### 走一遍真实流程

在 `pkgdemo` 里第一次加 `bsqlite`：

```text
$ blood pkg add bsqlite
pkg: authority approval required (no files modified)
  direct dependency 'bsqlite' requires caps: [.Clock, .Fs, .Stdio]
    manifest: Dep { name: "bsqlite", source: .Blood, caps: [.Clock, .Fs, .Stdio] }
    flags:    --caps Clock,Fs,Stdio
```

**第一次不会改任何文件**，只打印需要粘贴的清单行和命令行 flag。按提示加：

```text
$ blood pkg add bsqlite --caps Clock,Fs,Stdio
pkg: added bsqlite
  Dep { name: "bsqlite", source: .Blood, caps: [.Clock, .Fs, .Stdio] }
  + bsqlite 0.1.0 (0d07ddcf8972)
```

`package.blood` 里多了一行 `Dep { name: "bsqlite", source: .Blood, caps: [.Clock, .Fs, .Stdio] }`。`sql` 类似（`--caps Clock`）。

加 `http` 时更有意思，它会连带拉 3 个间接依赖，并要求根包写 `grants`：

```text
$ blood pkg add http --caps Clock,Fs,Net,Process,Random,Scheduler
pkg: authority approval required (no files modified)
  transitive dependency 'schedule' (via http -> schedule) requires caps: [.Clock]
    grants:   Grant { via: ["http", "schedule"], caps: [.Clock] }
  transitive dependency 'tls' (via http -> tls) requires caps: [.Fs]
    grants:   Grant { via: ["http", "tls"], caps: [.Fs] }
  transitive dependency 'tls.io' (via http -> tls.io) requires caps: [.Fs, .Net]
    grants:   Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
```

把三行 `Grant` 粘进 `package.blood` 的 `grants: [...]`，再跑同一条命令：

```text
pkg: added http
  Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
  + http 0.1.0 (0d07ddcf8972)
  + schedule 0.1.0 (0d07ddcf8972)
  + tls 0.1.0 (0d07ddcf8972)
  + tls.io 0.1.0 (0d07ddcf8972)
```

这就是「默认拒绝、逐条授权」的体验：加一个会碰网络的 HTTP 包，你会明确知道它拉了 `tls`、`tls.io`、`schedule`，以及它们各自要哪些能力。`grant` 里 `via` 从你添加的包开始数：`["http", "tls", "tls.io"]` 的意思就是「http 依赖的 tls 依赖的 tls.io」。

### FFI 与回调

- C 代码需要 `ffi`、`allow_ffi` 或 `allow_callbacks`；`allow_ffi: true` 允许**可信原生代码**以程序的全部权限运行，不是沙箱。
- `ffi.symbols` 列出链接的符号（精确名或结尾 `*`）。
- 拉来的包可以定义 `@export` / `@c_fn` 回调，但只有你在 `allow_callbacks` 里逐个列出名字才行。
- 从外部拉来的包即使 `allow_ffi`，它的 **Blood 代码也不能用 `std.Unsafe`**（SECURITY.md）——这是第（十三）篇的内容。

## 清单与锁文件

`blood pkg add` 之后会生成/更新 `package.lock`。我们项目里的 `sql.sqlite` 条目长这样（截取）：

```text
LockedDep {
  name: "sql.sqlite"
  url: "https://github.com/anomalyco/blood.git"
  version: "0.1.0"
  ref: "refs/tags/v0.0.22"
  commit: "0d07ddcf89721ce27cff19f8a346029fc0f28937"
  hash: "blake3:8851fa749fbbc9c31697a2faf34b0a44b20a9721fd66495a55df408969c06373"
  path: "pkg/sql/sqlite"
  deps: ["bsqlite", "sql"]
  caps: [.Clock, .Fs, .Stdio]
}
```

要点：

- `ref` 固定到标签，`commit` 固定到 40 位 SHA，`hash` 是内容的 `blake3` 摘要；`package.lock` 保证别人在同样的清单下拿到同样的内容与依赖图。
- `blood pkg lock` / `blood pkg fetch` / `blood pkg why NAME` / `blood pkg info NAME` 配合排查：为什么这个包在依赖图里、它从哪来、它声明了什么。
- 0.0.22 的项目里，拉下来的包内容在 `.blood/pkgs/<哈希>/`（我们正是靠它读到了 0.0.22 版的 `pkg/http` README，第（八）篇那场命名漂移就是在这里解决的）。包指南（对应快照/新版）说明较新版本会直接从只读的每用户缓存 `~/.cache/blood/v1/pkgs` 读取，不复制进 checkout，并校验 lock 里的摘要。
- 想加一个尚未发布的官方版本，可以设置 `BLOOD_PKG_OFFICIAL_REPO` 指向一个同内容的仓库；发布之后取消它，再 `blood pkg fetch`。

## 90 个包里有什么

`pkg/` 下的一级目录有 90 个；每个有 README 的包里，标记 `(early)` 的是测试和使用最少的那批。按领域摘录（完整列表在 `pkg/README.md`）：

| 领域 | 包 |
|---|---|
| 数据格式 | `arrow`(early)、`cbor`(early)、`config`、`csv`、`gguf`(early)、`html`(early)、`md`、`mermaid`、`msgpack`(early)、`parquet`(early)、`pdf`、`proto`/`proto.gen`、`semver`(early)、`toml`、`xml`、`yaml`(early) |
| 压缩与归档 | `brotli`、`lz4`(early)、`snappy`(early)、`tar`、`xz`(early)、`zip`（gzip/deflate/zstd 在 `std.compress`） |
| 数据库 | `bsqlite`、`bsqlite.cabi`、`kv`、`pg`、`redis`(early)、`sql`、`sql.sqlite`、`sql.pg` |
| 网络 | `grpc`、`http`、`http.h3`(early)、`http.tls`、`jsonrpc`(early)、`jwt`(early)、`mcp`/`mcp.stdio`(early)、`quic`(early)、`tls`/`tls.io` |
| 文本与搜索 | `ansi`、`diff`、`fuzzy`、`grammar`、`regex`、`syntax`、`tree_sitter` |
| 集合与数值 | `bitmap`(early)、`blas`/`blas.cblas`(early)、`cache`(early)、`decimal`(early)、`graph`(early)、`kmeans`、`math`、`math.tex`、`pool`、`ratelimit`(early)、`rational`(early)、`schedule`、`sketch`(early)、`trie`(early)、`uint`(early) |
| 加密（未审计） | `bls`(early)、`kzg`(early)、`merkle`、`secp256k1`(early) |
| 界面 | `ui`、`ui.app`、`ui.desktop`、`ui.terminal`、`ui.android`、`ui.web`、`tui`、`terminal`、`vt`、`pty`、`ui.inbox`、`ui.authority`、`ui.doc`、`ui.handoff`、`ui.render_plan`、`ui.tokens` |
| 图形、音频与时间 | `audio`/`audio.sfx`、`color`、`ffv1`(early)、`flac`(early)、`gpu`、`image`/`image.cabi`、`materials`、`motion`、`noise`、`shader`、`svg`、`time`、`timeline` |
| 系统与测试 | `abi`、`binfmt`、`blood_core`、`git`(early)、`jni`(early)、`log`、`log.otlp`、`lua`(early)、`metrics`(early)、`objc`、`otel`(early)、`verify`、`walk`、`watch`/`watch.cabi` |

几个大包的实测规模（`.blood` 文件数 / 行数，含测试）：

| 包 | 文件 | 行数 | 说明 |
|---|---:|---:|---|
| `bsqlite` | 259 | 204,614 | 纯 Blood 的 SQLite 3 读取器、事务引擎与 WAL 写入器；不含 `unsafe` |
| `ui` | 297 | 205,539 | macOS/Linux/Windows 原生窗口，含 iOS/Android/Web 宿主 |
| `http` | 207 | 160,015 | HTTP/1.1 与 HTTP/2 客户端/服务器、HPACK、TLS 1.3、路由、表单、Cookie、SSE、WebSocket |
| `image` | 106 | 47,296 | 图像解码、缩放、编码 |
| `regex` | 69 | 44,139 | 正则引擎（Wasm 基准里的 `regex_teddy` 用的就是它） |
| `sql` | 50 | 33,864 | `sql.Db` 接口、类型化值、`@derive(sql.Row)`、事务 |
| `terminal` | 47 | 30,012 | `tui` 之下的终端屏幕、输入解码、绘制 |
| `tui` | 44 | 26,676 | 全屏与内联终端应用 |
| `verify` | 40 | 25,158 | 属性测试、模型检查、线性化、模拟（第（五）篇） |
| `math` | 26 | 19,599 | 2D/3D 向量、矩阵、四元数 |
| `sql/sqlite` | 9 | 5,623 | SQLite 的 `sql.Db` 适配器与连接池层 |

`bsqlite` README 开头：`Pure-Blood SQLite 3 reader, transaction engine and WAL writer. ... No unsafe, no .copy().`，还带一个命令行 `apps/bsqlite/`（`bsqlitecli.main`）。它甚至能读真实数据库和未 checkpoint 的 WAL 帧，逐页编辑 B-tree，通过 rollback journal 或 WAL 事务发布。

## 实跑一 SQLite

前面提到一个坑：**`sql` 只是接口，适配器是单独的包**。在 `pkgdemo` 里我们先只加了 `sql`，然后写 README 风格的内存数据库测试：

```text
[load] rejected unbound_name: sql.sqlite.Memory is not bound; did you mean std.Gen.Memory or std.sys.Dns.Memory? (orders_tests.blood) at orders_tests.blood:7:35
```

加上 `sql.sqlite`（它又把 `bsqlite` 引来）之后就通了。完整测试（前面第（八）篇出现过，这里保留以串起流程）：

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

依赖图（从 `package.lock`）：`sql.sqlite` → `sql` + `bsqlite`；`sql` 只能用 `.Clock`；`bsqlite`/`sql.sqlite` 用 `.Clock, .Fs, .Stdio`。`sql.sqlite` 的层：

- `sql.sqlite.Memory`：全新的内存库（只要求 `std.sys.Clock`，不需要文件系统）；
- `sql.sqlite.MemoryWith(...)`：可带 `busy_ms`、语句缓存、初始 migration；
- `sql.sqlite.Open(path, options)`：文件库，开 WAL、`synchronous = NORMAL`、外键约束；`trusted: true` 只给调用方担保的本地库（跳过整库 B-tree/freelist 检查），README 明确说**不要对不可信文件用**；
- `sql.pg`：PostgreSQL 适配器；`sql.Recorder(dialect)`：测试替身，记录每次调用。

`sql"..."` 插值查询（已实测）：

```blood
let created = sql"INSERT INTO items(name) VALUES($name) RETURNING id, name".returning_one<Item>()?
let found = sql"SELECT id, name FROM items WHERE id = ${created.id}".query_one<Item>()?
```

这里 `$name` 和 `${created.id}` 都是**绑定参数**——`pkg/sql/README.md` 的原话是「never pasted into the SQL text」。项目遵守自己的数据库规范：禁止拼接 SQL 字符串。

## 实跑二 HTTP 服务

依赖 `http` 加了四个包（见上文 `blood pkg add` 输出），并且根包 `package.blood` 里多了三条 `Grant`。测试代码（0.0.22 写法）：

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

`http.Call.Loopback` 让客户端请求不经过套接字直接进 `Users.App` 的处理器——测试既覆盖了路由、JSON 编解码、类型化客户端，又不需要端口和网络。`pkg/http` 还提供：

- **HTTP/1.1 与 HTTP/2 客户端/服务器**：`http.Client`（`Client.Host` / `ClientFetch` / `Client.Reactor(config)`）、`http.ClientRequest.get/post/...` + `with_timeout` / `with_max_response_bytes` 构建器、重定向与重试（`execute_with_redirects`、`execute_with_retry`，`pkg/schedule` 驱动）、JSON 响应 `json<T>()`。
- **测试替身**：`http.Client.Stub(.empty())` + `http.ClientStubCtrl.on_get(path, status, body)`（v0.0.22 README 里的 GitHub star 计数例子就是不联网测的）。
- **服务端**：`@derive(http.Api)`、原始 `http.App` 层、`http.serve(8080)`（只监听 `127.0.0.1`）、`http.serve_with(addr: http.ANY_ADDR)`、`http.listen_on`、`http.listen` 连接队列、SSE、WebSocket（WebSocket 握手用 `std.crypto`，同样未审计）。
- **客户端策略**：默认拒绝明文 `http://`（`RequestError.Insecure`）和私有地址（`allow_http: true` / `allow_private_ips: true` 才放行）；重定向默认 10 次、跨源剥掉敏感头、禁止 HTTPS 降级；响应体默认上限 8 MiB；`Client.execute_all` 并发上限 256。
- **TLS 1.3** 只通过 `pkg/tls`，**未审计，不要用于生产**。

## 实跑三 原生 UI

`pkg/ui` 是仓库里最大的包：原生窗口在 macOS、Linux、Windows 上绘制，另有 iOS、Android 和 Web 宿主；`ui.kit` 提供控件、布局、文本和动画。README 里那个带 4 个开关、进度条和 Publish 按钮的发布检查清单应用，示例是 `pkg/ui/examples/checklist.blood`，`wc -l` 实测 **64 行**。

关键片段（来自仓库示例）：

```blood
fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Toggle(i) => { s.done[i] = !s.done[i]; s.published = false }
        .Publish => s.published = true
    }
    move cmds
}

pub fn main() -> u8 {
    provide { ui.WindowHost } { ui.run("Release checklist", 400.0, 350.0, State {}, draw, on) }
}
```

- 状态是一个普通结构体 `State`，消息是普通枚举 `Msg`，`draw(s: State, mut v: ui.View<Msg>)` 画界面，`on` 处理消息——没有多线程 UI 框架的特殊类型。
- 布局用 `v.col` / `v.row` / `v.text` / `v.rect` / `v.style(...)` 和 `ui.kit.switch` / `divider_h` / `button` 这些函数。
- 在仓库根运行：`blood run ui.checklist.main`。macOS 上要求 Xcode Command Line Tools 16.3+；Linux 要 Clang 19+、Vulkan 驱动、`wgpu-native` v29（`/usr/local`）以及 Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig 开发包。**我们在本机没有跑这个图形窗口**（只核对了源码与 64 行计数）——这一点必须说明。
- `pkg/README` 说明浏览器应用用独立的 `ui.web` 包；此外还有 `tui` 全屏终端 UI、`terminal`、`vt`（无窗口终端模拟）、`pty`、`ui.desktop` 等。

仓库的 `bench/everyday/` 里还有三个完整应用作为 CI 基准：

| 应用 | 展示 |
|---|---|
| `todobackend` | Todo-Backend REST API + HTMX 片段 + 离线深色模式浏览器 UI，基于 `http.App` + `bsqlite` |
| `etl` | 分页 HTTP 抓取（带重试）、流式 RFC 4180 CSV、SQLite 加载、原子输出 |
| `webhook-hub` | HMAC-SHA256 webhook 入口、幂等 SQLite 队列、签名出站投递 |

构建 TodoMVC 并打开（来自仓库说明，未在本机跑）：

```sh
blood build --dev bench.everyday.todobackend.main -o /tmp/todobackend
/tmp/todobackend    # http://127.0.0.1:3000，在当前目录创建 todos.db
```

## 自研工具

`apps/` 有 24 个目录：`bawk2`、`bbat`、`bbench`、`bcsv`、`bdev`、`bdiff`、`bdu`、`bfd`、`bfzf`、`bgrep`、`bhash`、`bjq`、`blood-loc`、`blood-sd`、`blood-tools`、`bmd`、`bpm`、`bproto`、`bsed`、`bsort`、`bsqlite`、`bterm`、`btoml`、`bwc`。

它们不只是演示：`bdev` 是仓库存货/构建的开发工具（`docs/guide/README.md` 里提到的 `bdev gen-guide`），`bgrep`、`bjq`、`bsed`、`bsort`、`bcsv`、`btoml`、`bmd`、`bsqlite` 覆盖日常文本/数据工具，`bfd` 是查找工具，`bterm` 是终端，`bpm` 是包管理，`blood-loc` 是行数统计。对照 `apps/README.md` 和 `tools/release/tools.json`，这些工具走独立的发布通道 `https://anoma.ly/release/<tool>`，带 `dev` / `stable` 两个频道，并同步到 AUR 和 Homebrew tap（`anomalyco/homebrew-tap`）。

一个语言仓库自己写 `grep`、`jq`、`sed`、`sqlite`、`toml`——这既是吃自己狗粮，也是最诚实的压力测试：如果语言或标准库写系统工具不好用，先难受的是作者自己。

## 什么时候会卡住

- **没有中心仓库**：包只能按 Git URL/tag 获取，团队私有包需要配好 Git 认证（如 `gh auth setup-git`）；官方包用 `.Blood`，跟随编译器版本标签，不能像普通依赖那样随意指定别的 tag（`csv@ref`、`--tag`、`--branch`、`--rev` 会被拒）。
- **能力拒绝不是 bug**：`pkg: authority approval required` 表示你必须把打印的 `Dep` / `Grant` 行粘贴进清单或重新带 `--caps`；权限清单必须由根包显式写，子包自己的 `grants` 不算数。
- **版本都还没到 1.0**：我们拉到的官方包全是 `0.1.0`；标记 `early` 的包测试最少；API 会改（第（八）篇的 `App` → `Http.App` 就是例子）。
- **未审计的密码学/TLS**：`http`、`tls`、`jwt`、`bls` 等不要拿去上线。
- **Native 依赖**：`pkg/ui` 需要系统图形栈；`pkg/http` 的 WebSocket 握手也用到 `std.crypto`；Wasm 构建需要 `wasm-ld`；`pkg/quic` 依赖 ngtcp2/OpenSSL。
- **不要用 `trusted: true` 的 SQLite 路径打开不可信文件**（`sql.sqlite.Open` 的明确警告）。

## 一张图总结

```mermaid
flowchart TD
    Root["根包 package.blood"] --> Direct["直接依赖 Dep: http caps Clock Fs Net Process Random Scheduler"]
    Direct --> Gate["能力闸门"]
    Root --> Grants["根包 grants 逐条授权"]
    Grants --> Gate
    Gate --> PkgHttp["http 0.1.0"]
    Gate --> PkgSched["schedule 0.1.0"]
    Gate --> PkgTls["tls 0.1.0"]
    Gate --> PkgTlsIo["tls.io 0.1.0"]
    PkgHttp --> Lock["package.lock: ref / commit / blake3"]
    PkgSched --> Lock
    PkgTls --> Lock
    PkgTlsIo --> Lock
    Root --> OwnCaps["本包 caps / test_caps 限定自己的 main 与 provide"]
    OwnCaps --> Host["std.sys.Host / 文件 / 网络 / 时钟"]
```

把这一篇收成几句话：

- 官方包在同一个仓库的 `pkg/` 里，`blood pkg add NAME` 按编译器 release 标签拉取，`package.lock` 用 commit + blake3 固定内容；
- 能力默认拒绝，直接依赖用 `Dep { caps }`，间接依赖用根包 `grants` 的 `via` 链授权；
- `sql` 是接口，`sql.sqlite` 是适配器（底下是纯 Blood 的 `bsqlite`）；`http` 用 `@derive(http.Api)` + `Call.Loopback` 可以不联网测；`ui` 64 行能画出原生窗口；
- 没有中心仓库、密码学未审计、API 还在变——按 pre-alpha 对待。

下一篇看性能：Blood 怎么量、运行时默认值是什么、Wasm 对决那六个工作负载和 11 道门禁——[（十二）性能与 WebAssembly](12-performance-and-wasm.md)。
