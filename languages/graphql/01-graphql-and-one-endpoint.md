# GraphQL 与「一个端点」：把套餐换成单点

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）、better-sqlite3 13.2.0。
> 系列：GraphQL 系列（1/12）。配套数据与 schema 见 [dataset.md](dataset.md)。

## 目录

- [从一个页面需求说起](#从一个页面需求说起)
- [生活比喻：套餐与单点](#生活比喻套餐与单点)
- [一个端点到底意味着什么](#一个端点到底意味着什么)
- [启动实验环境](#启动实验环境)
- [第一条查询](#第一条查询)
- [一次请求取回一张订单图](#一次请求取回一张订单图)
- [GraphiQL 与 introspection](#graphiql-与-introspection)
- [GraphQL 不是银弹](#graphql-不是银弹)
- [规范和工具版本](#规范和工具版本)
- [这个系列怎么读](#这个系列怎么读)
- [本篇小结](#本篇小结)

## 从一个页面需求说起

假设要做一个订单详情页，需要这些数据：

- 订单号、状态、总额；
- 下单用户的名字和城市；
- 订单里每一件商品的名字、单价、数量。

REST 风格的做法通常是两个接口：

```text
GET /api/orders/1199
GET /api/users/40
```

如果订单接口不内联商品，还要再调：

```text
GET /api/orders/1199/items
```

每个接口都返回一个固定结构。订单接口可能顺手返回了 `created_at`、`updated_at`、`shipping_address`、`coupon` 等二十个字段；页面只用了三个。商品接口又返回了完整商品描述、分类树、库存日志。**多拿**和**少拿**同时发生，前端只能在「请求太多」和「字段太肥」之间选一个。

GraphQL 的出发点很直接：**客户端描述它要的字段，服务端按这个描述返回一张图**。一个请求就能取回订单、用户、订单项、商品，而且只包含请求里出现的字段。

## 生活比喻：套餐与单点

REST 像餐厅的套餐：菜单上写着 A 套餐有主食、汤、沙拉、饮料，你只能整份点。想只要主食和饮料？厨房说「套餐不能拆」。

GraphQL 像单点菜单：菜单（schema）列出所有能做的菜和配料，你写一张点菜单（query）：

```graphql
{
  order(id: "1199") {
    total
    user { name }
    items { quantity product { name } }
  }
}
```

服务员（GraphQL 服务端）先检查这张单子：菜名是否在菜单上、参数对不对、有没有点不存在的配料。检查通过，厨房（resolver + 数据库）才真正开工。

这个比喻里最重要的一点是：**单点不等于厨房更轻松**。套餐一次做四道菜，单点可能让厨师跑更多趟。GraphQL 只改变了「客户端怎么表达需求」，没有自动改变后端怎么取数据。N+1、缓存、权限，后面一个都少不了。

| 角色 | REST | GraphQL |
|------|------|---------|
| 菜单 | 一组固定 URL 和响应结构 | 一张有类型的 schema |
| 点单 | 选接口、拼查询参数 | 写 selection set、传变量 |
| 上菜 | 服务端决定返回哪些字段 | 服务端只返回请求的字段 |
| 加菜 | 再发一个请求 | 在同一个查询里继续嵌套 |

## 一个端点到底意味着什么

GraphQL 服务通常只有一个 URL，比如 `POST /graphql`。所有查询、变更、订阅都走这个入口。请求体大致长这样：

```json
{
  "query": "query { order(id: \"1199\") { total } }",
  "variables": {},
  "operationName": "OrderSnapshot"
}
```

服务端收到后，分四步：

```mermaid
flowchart LR
    C["客户端<br/>GraphiQL / fetch"] -->|"POST /graphql<br/>query + variables"| Y["Yoga 6<br/>HTTP handler"]
    Y --> P["parse<br/>字符串变 Document"]
    P --> V["validate<br/>按 schema 检查"]
    V --> E["execute<br/>收集字段、调用 resolver"]
    E --> R["resolver<br/>Query / Order / User ..."]
    R --> DB[("SQLite<br/>shop.db")]
    DB --> R
    R --> E
    E --> J["JSON<br/>data + errors"]
    J --> C
    V -. "validation 失败" .-> J
```

四个阶段各有职责：

1. **parse**：把查询字符串解析成 AST。语法错误在这一步就返回。
2. **validate**：用 schema 检查字段是否存在、参数类型对不对、片段能不能展开、变量有没有提供。
3. **execute**：按字段逐个调用 resolver，把结果组装成响应。
4. **serialize**：把 `data` 和 `errors` 序列化成 JSON。

一个端点不意味着「一个请求解决所有问题」，也不意味着没有路由。它意味着 **HTTP 路由不再对应资源结构，资源结构搬进了 schema**。URL 层面的版本、限流、鉴权仍然存在，只是入口收敛成了一个。

## 启动实验环境

本系列用 Node.js 22 + GraphQL Yoga 6 + SQLite。先按 [dataset.md](dataset.md) 生成 `shop.db` 和 `schema.graphql`，然后安装依赖：

```bash
mkdir graphql-lab && cd graphql-lab
npm init -y
npm pkg set type=module
npm install graphql@17.1.0 graphql-yoga@6.2.0 @graphql-tools/schema@11.0.10 \
  better-sqlite3@13.2.0 dataloader@2.2.3 @envelop/core@6.0.2
node src/seed.mjs --force
```

实验的入口文件是 `src/server.mjs`。完整版在第 9、10 篇会加上安全规则和缓存插件；第一天的最小骨架只需要这些：

```js
import { createServer } from 'node:http';
import { createYoga } from 'graphql-yoga';
import { schema } from './schema.mjs';
import { createContext } from './resolvers.mjs';

const yoga = createYoga({
  schema,
  context: createContext,
  graphiql: true,
});

createServer(yoga).listen(4000, () => {
  console.error('GraphQL Yoga ready on http://localhost:4000/graphql');
});
```

启动：

```bash
node src/server.mjs
# GraphQL Yoga ready on http://localhost:4000/graphql
```

完整的 `schema.mjs` 和 `resolvers.mjs` 不是单篇代码清单，而是按主题拆在后续文章里；本系列的终端输出都来自这套实验。这里有两个容易忽略的点：

- `schema` 是从 SDL + resolver 构建出来的，不是数据库表自动生成的；第 2 篇讲 SDL，第 6 篇讲 resolver。
- `context` 是每个请求新建的，第 7 篇会用它挂 DataLoader；不要把它做成全局单例。

## 第一条查询

客户端发送一个带 operation name 的查询：

```graphql
query FirstLook {
  ping
  me {
    id
    name
    city
  }
  product(id: "1") {
    name
    category
    price
    rating
    reviewCount
  }
}
```

用系列里的查询脚本执行：

```bash
$ node scripts/query.mjs queries/01-first.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  49.5ms
{
  "data": {
    "ping": "pong",
    "me": {
      "id": "1",
      "name": "吴亦辰",
      "city": "广州"
    },
    "product": {
      "name": "深入理解计算机系统",
      "category": "BOOKS",
      "price": 60.48,
      "rating": 3.8,
      "reviewCount": 9
    }
  }
}
```

逐行看：

- `ping` 是健康检查字段，返回 `"pong"`；
- `me` 在实验里固定返回 id=1 的用户，真实系统从认证上下文取；
- `product` 的 `rating` 来自评价表的平均值，`reviewCount` 是评价条数；
- 响应里的字段顺序和查询一致，但 **JSON 对象字段顺序本身没有语义**；
- 注意 `id` 是字符串 `"1"`。数据库是整数主键，GraphQL 的 `ID` 标量在输出时序列化成字符串。

如果只想要名字，不写 `price`，响应里就没有 `price`。服务端不需要为「要不要返回某个字段」写一堆 `include` 参数；选择权在客户端，约束在 schema。

`ping`、`me` 这种字段看起来像 REST 的 `/health`、`/me`，但它们在 GraphQL 里只是 `Query` 类型上的普通字段。**GraphQL 不是把 REST 端点换个名字，而是把「能查什么」声明成类型系统的一部分**。

## 一次请求取回一张订单图

现在把订单、用户、订单项和商品串起来：

```graphql
query OrderSnapshot {
  order(id: "1199") {
    id
    status
    total
    user {
      name
      city
    }
    items {
      quantity
      unitPrice
      product {
        name
        price
      }
    }
  }
}
```

```bash
$ node scripts/query.mjs queries/36-order-snapshot.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  59.3ms
{
  "data": {
    "order": {
      "id": "1199",
      "status": "PENDING",
      "total": 1346.79,
      "user": {
        "name": "徐然",
        "city": "西安"
      },
      "items": [
        {
          "quantity": 3,
          "unitPrice": 290.21,
          "product": {
            "name": "蓝牙音箱",
            "price": 290.21
          }
        },
        {
          "quantity": 2,
          "unitPrice": 238.08,
          "product": {
            "name": "保温杯",
            "price": 238.08
          }
        }
      ]
    }
  }
}
```

服务端拿到这一张图，并不意味着只查了一次数据库。`order`、`user`、`items`、`product` 每一层都可能触发一次查询：

```mermaid
flowchart TB
    Q["Query.order"] --> O["orders 表"]
    O --> U["User resolver"]
    O --> I["Order.items"]
    I --> OI["order_items 表"]
    I --> P["Product resolver"]
    P --> PT["products 表"]
    U --> UT["users 表"]
```

这正是 GraphQL 的性能陷阱：**查询的嵌套深度由客户端决定，数据库访问次数也随之变化**。第 6 篇看执行顺序，第 7 篇用 DataLoader 把「每个订单项查一次商品」合并成批量查询。

另一个细节：`unitPrice` 来自订单项保存的下单时价格快照，而 `product.price` 是商品当前价格。示例里二者碰巧相同；真实系统里商品改价后，它们会不同。GraphQL 的字段名必须能表达这种区别，不能都叫 `price`。

## GraphiQL 与 introspection

浏览器打开 `http://localhost:4000/graphql`，Yoga 会渲染 GraphiQL。它不只是个输入框：

- 左侧写查询，右侧看 JSON；
- 有 schema 文档和字段自动补全；
- 能看类型、参数、deprecated 字段；
- 能发变量、设置 operation name。

用命令行也能确认它返回的是 HTML 而不是 JSON：

```bash
$ curl -s -H 'accept: text/html' -o /dev/null \
    -w '%{http_code} %{content_type}\n' http://localhost:4000/graphql
200 text/html
```

GraphiQL 的补全依赖 **introspection**：客户端先问服务端「你的 schema 长什么样」，再拿这些信息做提示。introspection 是 GraphQL 的标准化能力，也是一把双刃剑——开发时非常好用，生产环境暴露完整 schema 可能给攻击者提供地图。第 9 篇会讲怎么在生产和开发之间切换。

## GraphQL 不是银弹

GraphQL 经常被包装成「REST 的替代品」，更准确的说法是「另一种 API 契约」。它有明确的成本：

| 维度 | REST | GraphQL |
|------|------|---------|
| 请求次数 | 页面复杂时容易多次往返 | 一次查询可取多块数据 |
| 响应形状 | 服务端固定 | 客户端选择 |
| HTTP 缓存 | 天然按 URL 缓存 | 默认 POST，需要额外设计（第 10 篇） |
| 错误 | HTTP 状态码 + 错误体 | 200/4xx + `errors` 数组（第 4 篇） |
| 版本 | `/v1`、`/v2` | 无版本号，靠字段演进（第 12 篇） |
| N+1 | 也可能有，但路径更可控 | 客户端可嵌套深层关系，风险更高（第 7 篇） |
| 安全 | 每个端点的权限清晰 | 一个入口，需要深度/成本/别名限制（第 9 篇） |
| 工具 | HTTP 工具链成熟 | 需要 GraphQL 客户端和代码生成（第 11 篇） |

具体来说：

- **不是数据库查询语言**。GraphQL 不生成 SQL；resolver 里想怎么写数据库就怎么写。把 GraphQL 查询直接翻译成 SQL 的产品存在，但那是实现，不是语言本身。
- **不是传输协议**。HTTP、SSE、WebSocket 都能承载 GraphQL；GraphQL over HTTP 直到 2026 年才有独立规范。
- **不自动解决 N+1**。嵌套查询越自由，后端越需要主动批处理。
- **不是安全边界**。schema 里能看到的字段不等于当前用户能看；鉴权必须在 resolver/数据层做。
- **不一定比 REST 好**。公开、可缓存、结构固定的资源，用 REST 或静态 JSON 可能更简单。

选择 GraphQL 的理由，通常不是「更酷」，而是 **客户端类型多、字段需求差异大、前后端迭代节奏不同**。如果只有一个客户端、接口结构稳定，引入 GraphQL 会增加 schema、代码生成、安全和缓存的学习成本。

## 规范和工具版本

GraphQL 不是某个框架的方言，它有公开规范：

- 核心规范：<https://spec.graphql.org/September2026/>
- GraphQL over HTTP：<https://http-spec.graphql.org/September2026/>
- GraphQL.js：<https://www.graphql-js.org/>
- GraphQL Yoga：<https://the-guild.dev/graphql/yoga-server/docs>

本系列写作时，核心规范的最新版本是 **September 2026 Edition**（2026-11-12 发布）。它延续了 2025 年恢复的年度发布节奏，主要变化包括：

- **空 selection set 合法化**：`{}` 和 `{ user { } }` 通过验证，方便客户端在发送前剥掉只属于客户端的字段；第 3 篇演示；
- **指令可以应用在指令定义上**：自定义指令本身也能被 `@deprecated` 标记；第 2 篇演示；
- **`@oneOf` 的进一步校验**：防止定义永远无法满足的 OneOf 输入对象；第 2、4 篇使用；
- **片段语义澄清**：片段首先是「组件的数据需求声明」，不只是文本复用；第 3 篇讨论。

工具版本也要说清楚，因为规范新特性不一定马上落地：

| 组件 | 版本 | 说明 |
|------|------|------|
| Node.js | 22.22.2 LTS | Yoga 6 最低 Node 22.15；graphql-js 17 支持 22/24/26 |
| graphql-js | 17.1.0 | 2026-06 发布 v17；支持空 selection set、指令弃用、`@oneOf` |
| GraphQL Yoga | 6.2.0 | 内置 GraphiQL、SSE 订阅、`application/graphql-response+json` 协商 |
| better-sqlite3 | 13.2.0 | 同步 SQLite 驱动，便于观察 SQL |
| TypeScript | 7.0.2 | 第 11 篇的客户端类型检查 |
| GraphQL Code Generator | 8.0.0 | 第 11 篇生成 TypeScript 类型 |
| GraphQL Inspector | 8.0.1 | 第 12 篇检测破坏性 schema 变更 |

Yoga 6.2 已经支持 `Accept: application/graphql-response+json`：客户端要新媒体类型时，validation 错误返回 400、响应头是 `application/graphql-response+json`；继续要 `application/json` 时，为了兼容旧客户端仍然返回 200。这个差异在第 4 篇实测。

## 这个系列怎么读

12 篇分三部分：

| 部分 | 篇目 | 主题 |
|------|------|------|
| 语言与类型系统 | 01–05 | schema、查询、Mutation、错误、分页 |
| 执行与实时 | 06–08 | resolver、N+1/DataLoader、订阅 |
| 工程实践 | 09–12 | 安全、缓存、客户端/types、演进与测试 |

如果只想快速上手，按 **03 → 04 → 06 → 07 → 09** 读；如果想系统设计一个 API，按顺序读，并在第 2、5、12 篇多停一会。

## 本篇小结

- GraphQL 用一张有类型的 schema 描述数据图，客户端用 selection set 选择字段；一个端点承载所有 operation。
- 执行分 parse、validate、execute、serialize 四步；真正的数据获取发生在 resolver。
- 一次查询可以取回嵌套的订单图，但不等于一次数据库查询；N+1 和缓存是必须自己解决的问题。
- GraphQL 适合客户端多、字段需求差异大的场景，不是 REST 的无条件替代品。
- 本系列基于 September 2026 Edition、graphql-js 17.1.0、Yoga 6.2.0、Node.js 22.22.2，后续每篇都会标注实测输出。

下一篇从 schema 开始：[（二）Schema 与类型系统：先签菜单，再开厨房](02-schema-and-type-system.md)。
