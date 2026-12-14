# 查询语言：一张点菜单的写法

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（3/12）。示例查询可直接在配套 GraphiQL 里运行。

## 目录

- [生活比喻：点菜单](#生活比喻点菜单)
- [一张点菜单的结构](#一张点菜单的结构)
- [变量不是字符串拼接](#变量不是字符串拼接)
- [别名与多次查询](#别名与多次查询)
- [片段与组件数据需求](#片段与组件数据需求)
- [指令与条件字段](#指令与条件字段)
- [多个 operation 与 operationName](#多个-operation-与-operationname)
- [空 selection set](#空-selection-set)
- [验证阶段拦住什么](#验证阶段拦住什么)
- [本篇小结](#本篇小结)

## 生活比喻：点菜单

一张 GraphQL 查询像在餐厅点单：

- **选菜**：`product` 是要点的菜，`name`、`price` 是要求端上来的部分；
- **写规格**：`product(id: "1")` 里的参数是「几分熟、不要香菜」；
- **加备注**：`@include`、`@skip` 相当于「有货再上」「不要辣」；
- **套餐组合**：fragment 是把常点的几样打包成「A 套餐」，但套餐里的菜仍然要一样样做；
- **一桌多单**：多个 operation 是同一份菜单上的不同桌号，用 `operationName` 指定做哪一桌。

服务员（服务端）先检查菜名、规格和备注是否合法，再送进厨房。点菜单写得越自由，厨房越需要知道怎么读；这一篇讲的就是这张单子的写法。

## 一张点菜单的结构

一个 GraphQL 查询文档由 operation 和 fragment 组成。最常见的 operation 是 query：

```graphql
query ProductCard($id: ID!) {
  product(id: $id) {
    name
    price
    reviews(first: 2) {
      edges {
        node {
          rating
        }
      }
    }
  }
}
```

拆开看：

| 部分 | 例子 | 作用 |
|------|------|------|
| operation 类型 | `query` | 读；另有 `mutation`、`subscription` |
| operation 名 | `ProductCard` | 日志、代码生成、多 operation 选择 |
| 变量定义 | `($id: ID!)` | 声明类型和是否必填 |
| selection set | `{ product { ... } }` | 要选哪些字段 |
| 字段参数 | `id: $id`、`first: 2` | 给字段传值 |
| 嵌套 selection | `product { ... }` | 沿数据图继续选 |

结构可以用一棵树表示：

```mermaid
flowchart TB
    Doc["Document"] --> Op["Operation<br/>query ProductCard"]
    Doc --> Frag["Fragment<br/>可选"]
    Op --> Var["VariableDefinition<br/>$id: ID!"]
    Op --> Sel["SelectionSet"]
    Sel --> F1["Field: product"]
    F1 --> Arg["Argument: id = $id"]
    F1 --> Sel2["SelectionSet"]
    Sel2 --> F2["name / price / reviews"]
    Frag --> FS["FragmentSpread / InlineFragment"]
```

只有 `operation` 是必需的；`query` 关键字和 operation 名可以省略。匿名的 `{ ping }` 是合法的 query operation。但在日志、代码生成和多 operation 场景里，**起名字是好习惯**：

```graphql
query HealthCheck {
  ping
}
```

operation 类型决定了执行方式：

- `query`：只读，根字段可以并行执行；
- `mutation`：写入，根字段按顺序串行执行（第 4、6 篇）；
- `subscription`：订阅，根字段只有一个，返回事件流（第 8 篇）。

selection set 里能出现的东西比想象中多：

- 普通字段：`name`；
- 带参数的字段：`product(id: "1")`；
- 别名：`cheap: product(id: "1")`；
- fragment spread：`...ProductCore`；
- inline fragment：`... on Order { status }`；
- 指令：`reviews @include(if: $withReviews) { ... }`；
- 元字段：`__typename`。

## 变量不是字符串拼接

把参数写死在查询里也能跑：

```graphql
query {
  product(id: "1") {
    name
  }
}
```

但业务代码里几乎总是用变量：

```graphql
query ProductWithOptionalReviews($id: ID!, $withReviews: Boolean = false) {
  product(id: $id) {
    ...ProductCore
    reviews(first: 2) @include(if: $withReviews) {
      edges {
        node {
          ...ReviewCore
        }
      }
    }
  }
}

fragment ProductCore on Product {
  id
  name
  category
  price
  rating
}

fragment ReviewCore on Review {
  id
  rating
  body
  user {
    name
  }
}
```

请求体大致是：

```json
{
  "query": "query ProductWithOptionalReviews($id: ID!, $withReviews: Boolean = false) { ... }",
  "variables": {
    "id": "1",
    "withReviews": false
  },
  "operationName": "ProductWithOptionalReviews"
}
```

变量有两个作用：

1. **类型检查**：变量声明 `$id: ID!`，传错类型会在执行前失败；
2. **把值留在查询文本之外**：客户端不需要拼字符串，避免 SQL 注入式的查询注入，也让 CDN、日志和持久化查询能按「查询 + 变量」分开缓存。

`withReviews` 为 `false`：

```bash
$ node scripts/query.mjs queries/30-variables-fragments.graphql variables/30-without-reviews.json
HTTP 200 application/graphql-response+json; charset=utf-8  33.6ms
{
  "data": {
    "product": {
      "id": "1",
      "name": "深入理解计算机系统",
      "category": "BOOKS",
      "price": 60.48,
      "rating": 3.8
    }
  }
}
```

`withReviews` 为 `true` 时，`reviews` 字段才出现：

```bash
$ node scripts/query.mjs queries/30-variables-fragments.graphql variables/30-with-reviews.json
HTTP 200 application/graphql-response+json; charset=utf-8  32.9ms
{
  "data": {
    "product": {
      "id": "1",
      "name": "深入理解计算机系统",
      "category": "BOOKS",
      "price": 60.48,
      "rating": 3.8,
      "reviews": {
        "edges": [
          {
            "node": {
              "id": "327",
              "rating": 3,
              "body": "还行，适合预算有限的时候。",
              "user": {
                "name": "赵书瑶"
              }
            }
          },
          {
            "node": {
              "id": "353",
              "rating": 2,
              "body": "物流很快，但产品本身一般。",
              "user": {
                "name": "罗可欣"
              }
            }
          }
        ]
      }
    }
  }
}
```

缺必填变量时，服务端在执行前拒绝：

```graphql
query NeedsVariable($id: ID!) {
  product(id: $id) {
    name
  }
}
```

```bash
$ node scripts/query.mjs queries/34-missing-variable.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  36.7ms
{
  "errors": [
    {
      "message": "Variable \"$id\" has invalid value: Expected a value of non-null type \"ID!\" to be provided.",
      "locations": [
        {
          "line": 1,
          "column": 21
        }
      ]
    }
  ]
}
```

这条错误没有 resolver 路径，因为它根本还没开始执行。**变量是值，不是查询语法**；服务端仍然会用变量类型对值做强校验。

## 别名与多次查询

同一个字段在同一个 selection set 里出现多次，需要别名区分。比如同时看最便宜和最贵的商品：

```graphql
query ComparePrices {
  cheapest: products(first: 2, orderBy: { field: PRICE, direction: ASC }) {
    edges {
      node {
        name
        price
      }
    }
  }
  priciest: products(first: 2, orderBy: { field: PRICE, direction: DESC }) {
    edges {
      node {
        name
        price
      }
    }
  }
}
```

```bash
$ node scripts/query.mjs queries/31-aliases.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  36.0ms
{
  "data": {
    "cheapest": {
      "edges": [
        {
          "node": {
            "name": "深入理解计算机系统",
            "price": 60.48
          }
        },
        {
          "node": {
            "name": "瑜伽垫",
            "price": 80.66
          }
        }
      ]
    },
    "priciest": {
      "edges": [
        {
          "node": {
            "name": "路由器",
            "price": 376.86
          }
        },
        {
          "node": {
            "name": "摄像头",
            "price": 362.17
          }
        }
      ]
    }
  }
}
```

别名的响应键由客户端决定，因此可以起 `cheap`、`expensive` 这种业务名。它也是「别名炸弹」攻击的基础：攻击者用几百个别名让同一个昂贵字段执行多次。第 9 篇会用别名上限拦截。

需要注意：**重复字段和别名不同**。

```graphql
query {
  product(id: "1") { name }
  product(id: "1") { price }
}
```

这两个 `product` 没有别名，字段收集阶段会合并成一个字段，selection set 取并集，只调用一次 resolver。加上别名 `a: product(...)` 和 `b: product(...)` 才会变成两个独立的响应字段。

## 片段与组件数据需求

片段把一组字段打包起来：

```graphql
fragment ProductCore on Product {
  id
  name
  category
  price
  rating
}
```

使用方式有两种：

```graphql
# 用具名片段展开
...ProductCore

# 在接口/联合上按具体类型展开
... on Order {
  status
  total
}
```

September 2026 Edition 对片段的说明做了调整：**片段首先是组件的数据需求声明**，不只是「少写几个字段」的文本复用。这影响了前端工程的组织方式：

- 商品卡片组件声明 `ProductCard` 片段；
- 页面查询把卡片、价格、评价等片段组合起来；
- 代码生成把片段类型和查询类型分开，片段掩码（fragment masking）防止组件越权读取未声明的字段（第 11 篇）。

片段不能随便跨类型使用。下面这个查询把 `ProductCore` 展开到了 `User` 上：

```graphql
query WrongFragment {
  user(id: "1") {
    ...ProductCore
  }
}

fragment ProductCore on Product {
  id
  name
}
```

```bash
$ node scripts/query.mjs queries/33-fragment-type-error.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  35.1ms
{
  "errors": [
    {
      "message": "Fragment \"ProductCore\" cannot be spread here as objects of type \"User\" can never be of type \"Product\".",
      "locations": [
        {
          "line": 3,
          "column": 5
        }
      ],
      "extensions": {
        "code": "GRAPHQL_VALIDATION_FAILED"
      }
    }
  ]
}
```

这是 validation 阶段能抓住的典型错误：类型系统知道 `User` 和 `Product` 没有交集，不需要等运行时。

片段可以嵌套，也可以循环引用吗？规范允许片段引用另一个片段，但禁止形成循环（会触发 `NoFragmentCycles` 验证规则）。片段也不能定义自己的变量；变量来自 operation。

## 指令与条件字段

GraphQL 内置两个条件指令：

- `@include(if: Boolean!)`：条件为 true 才包含该字段；
- `@skip(if: Boolean!)`：条件为 true 则跳过该字段。

它们用在字段、片段展开和内联片段上。上面的 `reviews` 字段就用 `@include(if: $withReviews)` 控制。实际输出里，`withReviews=false` 时响应中完全没有 `reviews` 键，而不是 `reviews: null`。

指令的位置是 schema 约束的。`@include` 只能出现在 `FIELD`、`FRAGMENT_SPREAD`、`INLINE_FRAGMENT` 这些位置；把字段指令放到类型定义上会 validation 失败。自定义指令（如 `@deprecated`）的位置由 SDL 的 `on` 声明，第 2 篇已经看过。

条件字段的常见误区：

- **只影响响应形状，不影响数据获取**。即使 `@include(if: false)`，如果别的字段仍然需要同一个关联数据，resolver 可能还是会查库；不要把指令当性能优化。
- **不要用指令做权限**。`@include(if: $isAdmin)` 只是客户端选择字段，攻击者可以自己发一个包含该字段的查询；权限必须在 resolver/数据层判断。
- **变量默认值要小心**。`$withReviews: Boolean = false` 让不传时默认不包含；如果客户端传 `null`，`if` 需要非空布尔，会报错。

## 多个 operation 与 operationName

一个文档可以包含多个 operation：

```graphql
query OnlyPing {
  ping
}

query OnlyMe {
  me {
    name
    city
  }
}
```

客户端通过 `operationName` 指定执行哪一个：

```bash
$ OPERATION_NAME=OnlyMe node scripts/query.mjs queries/32-multi-operation.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  35.2ms
{
  "data": {
    "me": {
      "name": "吴亦辰",
      "city": "广州"
    }
  }
}
```

如果不提供 `operationName`，服务端无法决定执行哪个：

```bash
$ node scripts/query.mjs queries/32-multi-operation.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  35.4ms
{
  "errors": [
    {
      "message": "Could not determine what operation to execute.",
      "extensions": {
        "code": "OPERATION_RESOLUTION_FAILURE"
      }
    }
  ]
}
```

多个 operation 的典型用途：

- 一个 `.graphql` 文件里放同一资源的查询和 mutation；
- 客户端按交互场景选择 operation，而不是发整份文档；
- 代码生成按 operation 名生成不同的 Hook/函数。

生产日志里也应该记录 `operationName`。只知道「收到一个 POST /graphql」对排障帮助不大；知道「执行了 `UpdateOrderStatus`，耗时 84ms，错误码 `INVALID_TRANSITION`」才有用。

## 空 selection set

September 2026 Edition 允许空的 selection set：

```graphql
query EmptySelection {
  ping
  product(id: "1") {
  }
}
```

```bash
$ node scripts/query.mjs queries/17-empty-selection.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  33.5ms
{
  "data": {
    "ping": "pong",
    "product": {}
  }
}
```

最小的合法查询甚至可以是：

```graphql
{}
```

```text
{
  "data": {}
}
```

这个变化初看有点奇怪：一个对象字段返回 `{}` 有什么用？它的实际场景是 **客户端本地字段**：前端查询里可能混有只存在于客户端缓存层的字段（比如 Apollo 的 `@client` 指令、Relay 的客户端扩展）。发送前剥掉这些字段后，可能剩下空 selection set。以前服务端会拒绝，现在规范允许通过。

这条特性也说明 GraphQL 规范在向「客户端组合查询」演进，而不是只服务「服务端返回固定结构」。不过，服务端和工具链的落地有先后：本系列的 graphql-js 17.1.0 已经支持；老版本服务端或某些网关仍然会拒绝空 selection set。跨端项目要确认网关和客户端版本。

## 验证阶段拦住什么

`parse` 只检查语法，`validate` 才检查语义。实际遇到的错误大致分三类：

| 阶段 | 例子 | 响应 |
|------|------|------|
| parse | `{ product(id: }`，括号不配对 | 语法错误，通常 400 |
| validate | 字段不存在、片段类型不匹配、变量缺失、`@oneOf` 不满足 | 400，`GRAPHQL_VALIDATION_FAILED` |
| execute | resolver 抛异常、非空字段返回 null | 200/4xx，`errors` 带 `path` |

字段不存在时，服务端还会给建议：

```graphql
query UnknownField {
  product(id: "1") {
    name
    nope
  }
}
```

```text
Cannot query field "nope" on type "Product". Did you mean "name"?
```

这个建议对开发很友好，对生产也是一种信息泄露：攻击者可以一步步猜出 schema 字段。第 9 篇讲关闭 introspection 时，字段建议也应该一起考虑。

validation 阶段会做的检查包括：

- 字段是否存在于父类型；
- 参数名、类型、必填项；
- 变量是否声明、是否使用、类型是否匹配；
- 片段是否在兼容类型上展开、是否成环；
- 指令是否在合法位置、参数是否正确；
- `@oneOf` 输入是否恰好一个非空字段。

这些检查都在执行前完成，且与数据无关。也就是说，一个通过的查询在结构上是合法的，但 resolver 仍可能失败。

## 本篇小结

- 查询文档由 operation、selection set、变量、片段和指令组成；operation 名让日志和代码生成可追踪。
- 变量是值，不是查询文本；服务端会在执行前做类型校验，客户端也不该拼字符串。
- 别名能让同一字段在一个查询里出现多次；重复字段会被合并，别名不会。
- 片段首先是组件的数据需求声明；类型不匹配会在 validation 阶段被拒绝。
- `@include`/`@skip` 只改变响应形状，不是权限或性能控制。
- September 2026 允许空 selection set；graphql-js 17.1 已支持，跨端项目要确认工具链。

下一篇写写入：[（四）Mutation 与错误：失败也是返回的一部分](04-mutations-and-errors.md)。
