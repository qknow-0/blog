# Schema 与类型系统：先签菜单，再开厨房

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（2/12）。完整 SDL 见 [dataset.md](dataset.md)。

## 目录

- [契约先于实现](#契约先于实现)
- [生活比喻：菜单与后厨](#生活比喻菜单与后厨)
- [SDL 的六种构件](#sdl-的六种构件)
- [可空性是接口设计](#可空性是接口设计)
- [接口、联合与片段](#接口联合与片段)
- [输入对象与 OneOf](#输入对象与-oneof)
- [指令也能被弃用](#指令也能被弃用)
- [introspection 是自描述](#introspection-是自描述)
- [schema-first 与 code-first](#schema-first-与-code-first)
- [设计清单](#设计清单)
- [本篇小结](#本篇小结)

## 契约先于实现

REST 的契约通常写在 OpenAPI 文档里，代码和文档各维护一份；文档过期是常态。GraphQL 把契约放进了运行时：**schema 就是 API 的类型定义**，请求要先过 validation，字段不存在或类型不对根本执行不到 resolver。

这带来两个直接结果：

1. 客户端可以基于 schema 做补全、类型生成和静态检查；
2. 服务端改 schema 是一次「公开接口变更」，不能悄悄改字段类型。

先看这个系列用的 schema 的骨架（完整版在 [dataset.md](dataset.md)）：

```graphql
schema {
  query: Query
  mutation: Mutation
  subscription: Subscription
}

type Query {
  product(id: ID!): Product
  products(first: Int = 10, after: String, category: Category): ProductConnection!
}

type Product {
  id: ID!
  name: String!
  price: Float!
  rating: Float
  reviews(first: Int = 3, after: String): ReviewConnection!
}
```

这段 SDL 已经说明了四件事：

- 入口是 `Query`，客户端只能从 `Query` 的字段开始查；
- `product` 接收一个非空的 `ID`，返回可空的 `Product`；
- `Product.price` 永远有值，`Product.rating` 可能为空；
- `reviews` 返回一个 Connection，分页参数写在字段参数里。

## 生活比喻：菜单与后厨

把 schema 想成餐厅菜单：

| 菜单 | GraphQL |
|------|---------|
| 菜名、配料、可选做法 | 类型、字段、参数 |
| 菜单上没写的菜不能点 | schema 里没有的字段 validation 失败 |
| 菜单更新要重新印刷 | schema 变更要通知客户端、跑破坏性检查 |
| 后厨能不能做是另一回事 | 字段存在不代表当前用户有权限，鉴权在 resolver |

菜单写得再漂亮，厨房没有食材也做不出来。反过来，厨房会做一百道菜，菜单只印十道，客户端也点不到。**schema 是前厅和后厨之间的公开契约**，不是数据库表的镜像，也不是 resolver 的清单。

## SDL 的六种构件

Schema Definition Language（SDL）不是编程语言，没有控制流、变量和函数；它只描述类型。常用的构件有六类，可以按「输出、输入、包装」来记：

```mermaid
mindmap
  root((类型系统))
    输出类型
      Object
      Interface
      Union
      Enum
      Scalar
    输入类型
      InputObject
      Enum
      Scalar
    包装
      NonNull
      List
```

### 标量 Scalar

GraphQL 内置五个标量：`Int`、`Float`、`String`、`Boolean`、`ID`。本系列自定义了一个：

```graphql
"""ISO-8601 格式的 UTC 时间，例如 2026-12-13T08:30:00.000Z。"""
scalar DateTime
```

`DateTime` 需要自己写序列化和反序列化。实验里只做输出，所以 `serialize` 直接接受 ISO 字符串；真实系统还要处理时区、非法输入和 `parseLiteral`。

选择标量时，不要把所有东西都塞进 `String`：

- 金额可以用 `Float` 演示，生产环境更推荐整数分或自定义 `Money` 标量；
- 时间用 `DateTime` 而不是裸 `String`，客户端才能做类型区分；
- 枚举值用 `enum`，不要用「字符串约定」表达有限集合。

### 对象 Object

对象有字段，字段有类型：

```graphql
type Product {
  id: ID!
  name: String!
  category: Category!
  price: Float!
  stock: Int!
  description: String
  createdAt: DateTime!
  rating: Float
  reviewCount: Int!
  reviews(first: Int = 3, after: String): ReviewConnection!
}
```

注意 `reviews` 不是 `[Review!]!`，而是 `ReviewConnection!`。列表能表达「有哪些」，但表达不了「下一页从哪开始」「一共有多少」。分页是一个独立的设计问题，第 5 篇展开。

### 枚举 Enum

```graphql
enum Category {
  BOOKS
  ELECTRONICS
  HOME
  SPORTS
  BEAUTY
}

enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  DELIVERED
  CANCELLED
}
```

枚举的值是 schema 的一部分。客户端能在类型里看到 `OrderStatus`，也能在代码生成时得到联合类型。代价是：**新增枚举值对某些客户端也是破坏性变更**，比如用 `switch` 穷举所有值的代码。第 12 篇讲演进时会区分「新增字段」和「新增枚举值」。

### 列表与非空 List、NonNull

| 写法 | 含义 | 可以返回 `null` 吗 |
|------|------|------------------|
| `String` | 可空字符串 | 可以 |
| `String!` | 非空字符串 | 不可以 |
| `[String!]!` | 非空列表，元素非空 | 列表和元素都不可以 |
| `[String]!` | 非空列表，元素可空 | 元素可以 |

类型包装可以嵌套，`[String!]!` 读作「非空的、元素为非空字符串的列表」。**非空不是优化，是契约**：一旦声明 `String!`，resolver 返回 `null` 就会触发错误传播，第 6 篇会用日志演示这个「多米诺」。

### 输入对象 Input

输入对象只能用做参数，不能作为返回类型：

```graphql
input CreateOrderInput {
  userId: ID!
  items: [CreateOrderItemInput!]!
  payment: PaymentInput!
  idempotencyKey: String
}
```

输入和输出分开设计，是 GraphQL 比 RPC 风格更啰嗦、也更清楚的地方。`Product` 是「读出来的形状」，`CreateOrderInput` 是「写进去的形状」，两者不应该强行复用。一个常见的错误是把数据库实体直接暴露成 GraphQL 类型，既泄露内部字段，又让输入输出绑死。

### 接口 Interface 与联合 Union

接口表达「这些类型共享一组字段」：

```graphql
interface Activity {
  id: ID!
  user: User!
  createdAt: DateTime!
  summary: String!
}

type Order implements Activity {
  id: ID!
  user: User!
  createdAt: DateTime!
  summary: String!
  status: OrderStatus!
  total: Float!
}

type Review implements Activity {
  id: ID!
  user: User!
  createdAt: DateTime!
  summary: String!
  rating: Int!
  body: String!
}
```

联合表达「返回值可能是这些类型之一」：

```graphql
union SearchResult = User | Product | Order
```

接口和联合都不负责决定运行时的具体类型；resolver 要提供 `__resolveType`，或者让返回对象带 `__typename`。第 3 篇用 inline fragment 选择具体字段，第 6 篇会看字段收集过程。

## 可空性是接口设计

可空性是最容易随手写错、又最难改的地方。看三个字段：

```graphql
type Product {
  stock: Int!
  rating: Float
  reviewCount: Int!
}
```

- `stock: Int!`：商品一定有库存数量，0 就是 0，不能用 `null` 表示「不知道」；
- `rating: Float`：没有评价时返回 `null`。如果写成 `Float!` 并用 0 表示没有评价，客户端无法区分「0 分」和「还没人评」；
- `reviewCount: Int!`：没有评价时是 0，这个 0 有明确含义。

判断一个字段该不该是非空，可以问三个问题：

1. **不存在时返回什么**：有明确的零值（`0`、`false`、空列表）吗？
2. **客户端能不能处理 null**：如果暂时缺数据，整个对象是否应该变成 null？
3. **未来会不会缺**：今天一定有值，明天加了异步数据源还会不会一定有？

非空字段的错误传播很「暴力」：`Product.name: String!` 的 resolver 抛错，`Product` 本身如果可空，就变成 `null`；如果 `Product` 也是非空，错误继续往上冒，可能把整个列表或整个响应变成 `null`。详细机制在第 6 篇，这里先记住：**不要为了「看起来更严格」到处加 `!`**。

反过来，可空字段让客户端多写判空逻辑，也让错误更容易局部化。GraphQL 的错误设计允许「部分成功」：一个字段失败，返回 `data` 的其余部分加 `errors`。非空越多，部分成功的空间越小。

本系列的 `User.phone` 还有一个演进示例：

```graphql
phone: String @deprecated(reason: "手机号属于 PII，请改用 email 或站内信")
```

字段仍在、类型仍是 `String`，但 introspection 会标记 `isDeprecated: true`。**弃用不是删除**，老客户端继续能用，新客户端知道不该再用。第 12 篇讲删除时机。

## 接口、联合与片段

接口和联合的价值在客户端：同一个查询里可以返回不同具体类型，再用 fragment 选择各自的字段。例如：

```graphql
query ActivityFeed {
  activity(first: 30) {
    __typename
    id
    createdAt
    summary
    user { name }
    ... on Order {
      status
      total
    }
    ... on Review {
      rating
      product { name }
    }
  }
}
```

`__typename` 是 introspection 提供的元字段，返回具体类型名。客户端可以用它判断该走哪个组件。`... on Order` 是 inline fragment，只在运行时类型是 `Order` 时生效。

服务端需要告诉 GraphQL「这个对象是什么类型」。实验里 `Activity.__resolveType` 直接读对象上的 `__typename`：

```js
const Activity = {
  __resolveType: (obj) => obj.__typename,
};
```

真实系统里，`__typename` 可能来自数据库的类型字段、微服务的响应头，或者领域对象的构造函数。不要依赖「猜类型」，显式标记更可靠。

接口与联合的选择：

- **有共享字段**：用 interface，例如「所有活动都有 id、user、createdAt」；
- **只需要多态返回**：用 union，例如「搜索结果可能是用户、商品或订单」；
- **客户端需要按类型分支**：两者都需要 fragment，interface 还多一层共享字段约束。

## 输入对象与 OneOf

输入对象是 Mutation 的入口形状。本系列的下单输入：

```graphql
input PaymentInput @oneOf {
  cardNumber: String
  walletId: ID
}

input CreateOrderInput {
  userId: ID!
  items: [CreateOrderItemInput!]!
  payment: PaymentInput!
  idempotencyKey: String
}
```

`@oneOf` 是 September 2025 加入、September 2026 继续收紧校验的指令：`PaymentInput` 的字段必须**恰好提供一个，且值不能为 null**。它适合表达「银行卡、钱包、账户三选一」这种互斥输入。

introspection 能看到 `isOneOf`：

```graphql
query IntrospectPayment {
  __type(name: "PaymentInput") {
    name
    kind
    isOneOf
    inputFields {
      name
      type {
        kind
        name
      }
    }
  }
}
```

```bash
$ node scripts/query.mjs queries/19-introspection-oneof.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  35.0ms
{
  "data": {
    "__type": {
      "name": "PaymentInput",
      "kind": "INPUT_OBJECT",
      "isOneOf": true,
      "inputFields": [
        {
          "name": "cardNumber",
          "type": {
            "kind": "SCALAR",
            "name": "String"
          }
        },
        {
          "name": "walletId",
          "type": {
            "kind": "SCALAR",
            "name": "ID"
          }
        }
      ]
    }
  }
}
```

提供两个字段会直接 validation 失败：

```text
Within OneOf Input Object type "PaymentInput", exactly one field must be specified,
and the value for that field must be non-null.
```

这条错误发生在 resolver 之前，HTTP 状态和错误结构见第 4 篇实测。

## 指令也能被弃用

September 2026 Edition 新增了「指令定义上可以应用指令」的能力，并允许指令本身被 `@deprecated` 标记。示例：

```graphql
directive @legacy @deprecated(reason: "改用 @current") on FIELD_DEFINITION
directive @current on FIELD_DEFINITION

type Query {
  old: String @legacy
  now: String @current
}
```

这里的 `@deprecated` 不是加在字段 `old` 上，而是加在 `legacy` 这个**指令定义**上。graphql-js 17.1.0 已经支持：

```js
import { buildSchema } from 'graphql';

const schema = buildSchema(`
  directive @legacy @deprecated(reason: "改用 @current") on FIELD_DEFINITION
  directive @current on FIELD_DEFINITION
  type Query { old: String, now: String }
`);

const directive = schema.getDirective('legacy');
console.log(`directive @${directive.name} deprecated=${Boolean(directive.deprecationReason)}`);
console.log(`reason: ${directive.deprecationReason}`);
```

```text
directive @legacy deprecated=true
reason: 改用 @current
```

这个特性的实际价值不在「弃用一个字段」，而在**平台团队维护公共指令**时：比如旧的 `@auth` 指令要换成 `@requires`，可以先标记弃用、保留一段时间，再在主要客户端迁移完成后删除。规范还禁止指令定义之间形成循环，避免语义自我指涉。

## introspection 是自描述

GraphQL 服务天生带一份自描述：客户端可以查询 `__schema`、`__type`、`__typename`。这既是 GraphiQL 补全的基础，也是代码生成、schema diff、契约测试的基础。

查 `User` 类型（输出截断，只保留关键字段）：

```graphql
query IntrospectUser {
  __type(name: "User") {
    name
    kind
    fields(includeDeprecated: true) {
      name
      isDeprecated
      deprecationReason
      type {
        kind
        name
        ofType {
          kind
          name
          ofType {
            kind
            name
          }
        }
      }
    }
  }
}
```

```bash
$ node scripts/query.mjs queries/18-introspection-user.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  36.9ms
{
  "data": {
    "__type": {
      "name": "User",
      "kind": "OBJECT",
      "fields": [
        {
          "name": "phone",
          "isDeprecated": true,
          "deprecationReason": "手机号属于 PII，请改用 email 或站内信",
          "type": {
            "kind": "SCALAR",
            "name": "String",
            "ofType": null
          }
        }
        // 其余字段省略
      ]
    }
  }
}
```

`includeDeprecated: true` 很关键：默认 introspection 不返回 deprecated 字段，代码生成器或文档工具需要显式打开才能看到迁移中的旧字段。

实验 schema 的类型统计（不含 `__` 开头的 introspection 类型）：

```text
自定义类型总数: 39
{
  SCALAR: 6,
  ENUM: 4,
  INTERFACE: 1,
  OBJECT: 21,
  INPUT_OBJECT: 6,
  UNION: 1
}
```

39 个类型里有很大一部分是 Connection/Edge/Payload 这种结构性类型。这是 GraphQL 的一个特点：**类型系统会把分页、输入输出和错误显式化**，schema 因此比 REST 的 JSON 大，但客户端能看到的约束也更完整。

introspection 生产环境要不要开？第 9 篇给策略：开发开、生产通常关，但关闭它不等于安全，schema 也可能通过错误信息、文档或客户端包泄露。

## schema-first 与 code-first

写 GraphQL 服务端通常有两条路：

| 方式 | 代表 | 优点 | 代价 |
|------|------|------|------|
| schema-first | SDL + resolver | 契约独立、跨语言、评审直观 | SDL 与 resolver 可能漂移 |
| code-first | Pothos、gqtx、graphql-js 程序化 | 类型由代码推导、重构友好 | 需要运行时生成 SDL，跨语言消费要多一步 |

本系列用 **SDL-first**：`schema.graphql` 是唯一契约，`makeExecutableSchema` 把 SDL 和 resolver 绑定。原因是：

- SDL 是 GraphQL 规范的一部分，换语言也能用；
- 文章里可以单独看类型设计，不被 TypeScript 类型体操干扰；
- schema diff、代码生成、契约测试都直接基于 SDL。

code-first 不是「不写 schema」，而是「用代码生成 schema」。团队如果前后端都用 TypeScript，code-first 的类型推导会更顺手；如果客户端有 iOS、Android、Web 多端，SDL 作为中立契约更稳。

无论哪种方式，都要避免「SDL 和代码各维护一份」。选择一个 source of truth，另一个由工具生成。

## 设计清单

1. **先画图再写类型**：实体、关系、查询入口、分页需求先画出来。
2. **输入输出分开**：不要拿数据库实体同时做读模型和写模型。
3. **非空要有理由**：能用零值表达就用零值；不能确定永远有值就用可空。
4. **有限集合用 enum**：状态、类目、排序字段；不要用自由字符串。
5. **分页统一 Connection**：`edges/node/cursor/pageInfo/totalCount`，客户端代码生成一次到处用。
6. **弃用而不是删除**：字段先 `@deprecated`，观察调用方，再按第 12 篇的流程移除。
7. **不要暴露内部字段**：数据库密码、内部状态、软删除标记不进 schema。
8. **描述写给人看**：SDL 的 `"""..."""` 会进 GraphiQL 文档，比注释更有用。
9. **错误用类型表达**：Mutation 的预期错误用 `userErrors`，不要靠抛异常，第 4 篇展开。
10. **一个字段一个语义**：`price` 是当前价，`unitPrice` 是下单价，不要混。

## 本篇小结

- Schema 是 GraphQL 的公开契约，SDL 用对象、标量、枚举、接口、联合、输入对象描述数据图。
- 非空 `!` 是契约，不是优化；它决定错误传播的范围，也决定未来演进的自由度。
- `@oneOf` 让互斥输入在 schema 层被约束；September 2026 还允许指令定义本身被弃用。
- introspection 是自描述能力，开发期是工具基础，生产期是安全取舍。
- schema-first 和 code-first 都能用，关键是保持单一 source of truth。

下一篇进入查询语言：[（三）查询语言：一张点菜单的写法](03-query-language.md)。
