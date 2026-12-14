# Mutation 与错误：失败也是返回的一部分

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（4/12）。示例会写入 `shop.db`，实验后可用 `node src/seed.mjs --force` 重置。

## 目录

- [写操作不是一次查询](#写操作不是一次查询)
- [生活比喻：点菜与下单](#生活比喻点菜与下单)
- [Mutation 的执行语义](#mutation-的执行语义)
- [Input 与 Payload 模式](#input-与-payload-模式)
- [成功路径与幂等](#成功路径与幂等)
- [预期错误与 userErrors](#预期错误与-usererrors)
- [顶层错误与错误路径](#顶层错误与错误路径)
- [GraphQL over HTTP 的状态码](#graphql-over-http-的状态码)
- [错误设计清单](#错误设计清单)
- [本篇小结](#本篇小结)

## 写操作不是一次查询

Query 的 resolver 应该是只读的：同样的查询、同样的数据，返回同样的结果。Mutation 不一样——它改变状态，而且必须考虑：

- **顺序**：一个 mutation 里的两个写操作谁先执行？
- **原子性**：第二件商品库存不足，第一件商品的扣减要不要回滚？
- **幂等**：客户端超时重试，会不会下两次单？
- **错误表达**：库存不足是「系统错误」还是「业务结果」？

GraphQL 把这些问题留给了 resolver 和业务层。语言本身只规定执行语义和错误形状，不提供事务、锁或重试。**Mutation 不是「POST 一下」那么简单，它是一次状态变更的入口**。

## 生活比喻：点菜与下单

Query 像看菜单：你可以问「这个菜多少钱」「有哪些配料」，问一百遍也不会改变厨房。

Mutation 像下单：服务员把单子送进后厨，厨房开始消耗食材、占用灶台。下单可能成功，也可能因为「卖完了」「地址不对」「支付失败」被拒。好的餐厅不会只回一句「系统错误」，而是会说清楚「哪道菜没了，换一道还是退单」。

GraphQL 的 Mutation 设计也应该这样：

| 情况 | 表达方式 |
|------|---------|
| 卖完了、余额不足、状态不允许 | 业务结果，放在 payload 的 `userErrors` |
| 数据库连不上、下游超时 | 系统错误，抛异常并记录日志 |
| 字段类型不对、参数缺失 | validation 错误，执行前就拒绝 |
| 部分字段失败 | `errors` + 部分 `data`，看非空传播范围 |

本系列的订单状态机：

```mermaid
stateDiagram-v2
    [*] --> PENDING: createOrder
    PENDING --> PAID: 支付成功
    PENDING --> CANCELLED: 用户取消
    PAID --> SHIPPED: 发货
    PAID --> CANCELLED: 退款/取消
    SHIPPED --> DELIVERED: 确认收货
    DELIVERED --> [*]
    CANCELLED --> [*]
```

不是所有转移都允许。`PENDING -> SHIPPED` 是非法跳跃，应该作为 `userErrors` 返回，而不是让数据库状态变成脏数据。

## Mutation 的执行语义

规范对 Mutation 有一条关键规则：**根 selection set 中的字段必须按顺序串行执行**。原因很直白：写操作可能有依赖，不能像 Query 那样并行。

```graphql
mutation SerialRoots {
  a: updateOrderStatus(input: { orderId: "1199", status: PAID }) {
    order { id status }
  }
  b: updateOrderStatus(input: { orderId: "1196", status: PAID }) {
    order { id status }
  }
}
```

实验里给 resolver 加了 120ms 的模拟延迟，日志显示 `a` 完全结束后 `b` 才开始；总耗时约 287ms。第 6 篇会展开 resolver 日志。这里记住结论：**Mutation 的串行是规范保证，不是某个框架的巧合**。

串行只保证根字段的顺序，不代表整个 mutation 是一个事务。如果 `a` 成功、`b` 失败，`a` 的写入通常不会自动回滚（除非 resolver 自己开了跨字段的事务）。需要原子性的写操作，应该放在**一个 resolver** 里，由它开启数据库事务，而不是拆成两个根字段。

另一个限制：Mutation 的根字段只能返回对象类型，不能直接返回标量。这是规范要求，目的是让写操作至少有一个可扩展的响应结构。

## Input 与 Payload 模式

Mutation 的参数和返回都建议用专门的类型：

```graphql
input CreateOrderItemInput {
  productId: ID!
  quantity: Int!
}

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

type UserError {
  field: String
  code: String!
  message: String!
}

type CreateOrderPayload {
  order: Order
  userErrors: [UserError!]!
}

type Mutation {
  createOrder(input: CreateOrderInput!): CreateOrderPayload!
}
```

这就是常说的 **Input/Payload 模式**：

- 一个 `input` 参数，方便以后加字段而不破坏位置参数；
- 一个 `payload` 返回，既能放成功数据，也能放业务错误；
- `userErrors` 永远存在（非空列表），客户端不需要判断字段有没有返回；
- `code` 是稳定的机器可读标识，`message` 是给人看的，可能变。

为什么不让 `createOrder` 直接返回 `Order!`？因为那样业务失败只能靠抛异常或返回 `null`。抛异常会被当成系统错误，返回 `null` 又触发非空传播，客户端拿不到结构化的失败原因。

resolver 的核心逻辑（节选自实验代码）：

```js
createOrder: async (_parent, { input }, _ctx) => {
  const userId = parseId(input.userId, 'userId');
  const requested = new Map();

  for (const item of input.items ?? []) {
    const productId = parseId(item.productId, 'items.productId');
    if (!Number.isInteger(item.quantity) || item.quantity < 1 || item.quantity > 99) {
      return {
        order: null,
        userErrors: [userError('items.quantity', 'INVALID_QUANTITY', '购买数量必须在 1 到 99 之间')],
      };
    }
    requested.set(productId, (requested.get(productId) ?? 0) + item.quantity);
  }

  const result = tx(() => {
    if (key) {
      const existing = get('SELECT order_id FROM idempotency_keys WHERE key = ?', [key]);
      if (existing) return { orderId: existing.order_id, reused: true };
    }

    const lines = [];
    for (const [productId, quantity] of requested) {
      const product = get('SELECT * FROM products WHERE id = ?', [productId]);
      if (!product) {
        return { errors: [userError('items.productId', 'PRODUCT_NOT_FOUND', '商品不存在')] };
      }
      lines.push({ product, quantity });
    }

    const stockErrors = lines
      .filter(({ product, quantity }) => product.stock < quantity)
      .map(({ product, quantity }) => userError(
        'items.quantity',
        'OUT_OF_STOCK',
        `${product.name} 库存不足：需要 ${quantity}，仅剩 ${product.stock}`,
      ));
    if (stockErrors.length) return { errors: stockErrors };

    const totalCents = lines.reduce(
      (sum, { product, quantity }) => sum + Math.round(product.price * 100) * quantity,
      0,
    );
    // INSERT orders、INSERT order_items、UPDATE products.stock 在同一个事务里
    // ...
    return { orderId, reused: false };
  });

  if (result.errors) return { order: null, userErrors: result.errors };
  return { order: toOrder(get('SELECT * FROM orders WHERE id = ?', [result.orderId])), userErrors: [] };
}
```

这段代码里有几个工程点：

1. **先校验、再写入**：所有商品和库存检查完成前，不执行 `INSERT`；
2. **同一个事务**：订单、订单项、扣库存、幂等键一起提交；
3. **金额用分计算**：`Math.round(price * 100) * quantity`，避免浮点累加误差；
4. **业务错误不抛异常**：`userErrors` 走到正常响应，HTTP 仍是成功；
5. **幂等键在事务内查**：重试时返回已有订单，不重复扣库存。

SQLite 是单写者，实验里不用处理复杂并发；生产数据库还要考虑 `SELECT ... FOR UPDATE`、唯一约束或乐观锁。事务和锁的数据库侧细节见 [SQL 系列](../sql/index.md) 的第十、十一篇。

## 成功路径与幂等

创建订单的请求：

```graphql
mutation CreateOrder($input: CreateOrderInput!) {
  createOrder(input: $input) {
    order {
      id
      status
      total
      createdAt
      items {
        quantity
        unitPrice
        product {
          id
          name
          stock
        }
      }
    }
    userErrors {
      field
      code
      message
    }
  }
}
```

变量：

```json
{
  "input": {
    "userId": "1",
    "items": [{ "productId": "1", "quantity": 2 }],
    "payment": { "walletId": "wallet-demo" },
    "idempotencyKey": "demo-order-001"
  }
}
```

第一次执行：

```bash
$ node scripts/query.mjs queries/10-create-order.graphql variables/10-create-order.json
HTTP 200 application/graphql-response+json; charset=utf-8  38.3ms
{
  "data": {
    "createOrder": {
      "order": {
        "id": "1201",
        "status": "PENDING",
        "total": 120.96,
        "createdAt": "2026-12-14T07:49:03.158Z",
        "items": [
          {
            "quantity": 2,
            "unitPrice": 60.48,
            "product": {
              "id": "1",
              "name": "深入理解计算机系统",
              "stock": 141
            }
          }
        ]
      },
      "userErrors": []
    }
  }
}
```

商品 1 的库存从 143 扣到 141：

```bash
$ node scripts/query.mjs queries/11-product-stock.graphql variables/11-product-1.json
HTTP 200 application/graphql-response+json; charset=utf-8  36.7ms
{
  "data": {
    "product": {
      "id": "1",
      "name": "深入理解计算机系统",
      "stock": 141
    }
  }
}
```

**重试同一个幂等键**，服务端返回同一张订单，库存不再扣减（响应截断，只保留关键字段）：

```bash
$ node scripts/query.mjs queries/10-create-order.graphql variables/10-create-order.json
HTTP 200 application/graphql-response+json; charset=utf-8  36.4ms
...
        "id": "1201",
        "status": "PENDING",
        "total": 120.96,
        "createdAt": "2026-12-14T07:49:03.158Z",
...
              "stock": 141
```

幂等键要满足：

- **客户端生成或服务端下发**，每次「逻辑上的同一个请求」复用同一个键；
- **有作用域**：通常按用户/租户隔离，不能用一个全局键表；
- **有 TTL**：永不过期的键表会无限增长；过期后重试可能重新执行；
- **不能替代唯一约束**：并发下仍需要数据库唯一索引兜底；
- **不要用业务参数拼接**：商品列表很长时，哈希碰撞和顺序差异都难处理，最好用 UUID。

## 预期错误与 userErrors

库存不足是典型业务错误。商品 9 固定库存为 0：

```graphql
mutation OutOfStock {
  createOrder(input: {
    userId: "1"
    items: [{ productId: "9", quantity: 1 }]
    payment: { walletId: "wallet-demo" }
  }) {
    order { id status total }
    userErrors { field code message }
  }
}
```

```bash
$ node scripts/query.mjs queries/12-out-of-stock.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  35.0ms
{
  "data": {
    "createOrder": {
      "order": null,
      "userErrors": [
        {
          "field": "items.quantity",
          "code": "OUT_OF_STOCK",
          "message": "网络是怎样连接的 库存不足：需要 1，仅剩 0"
        }
      ]
    }
  }
}
```

注意几点：

- **HTTP 200**：请求本身成功执行了，只是业务结果是「库存不足」；
- **`data.createOrder.order` 是 null**，但 `createOrder` 本身不是 null，客户端还能读到 `userErrors`；
- **错误 code 稳定**，message 可以本地化或改写；
- **field 指回输入路径**，前端可以把错误显示在具体商品行旁边。

如果这是电商 API，客户端通常会区分：

```ts
if (payload.data.createOrder.userErrors.length > 0) {
  // 展示业务错误，不下单成功页
} else {
  // 成功
}
```

而不是用 `if (!response.ok)` 判断。GraphQL 的业务错误在 HTTP 层是成功的，这是很多从 REST 迁过来的团队最容易踩的坑。

## 顶层错误与错误路径

和 `userErrors` 对应的，是 GraphQL 的顶层 `errors` 数组。它用于系统错误、非空字段失败、validation 失败等。

实验里给 `Product.name` 加了一个可控错误开关：

```js
const Product = {
  name: (product) => {
    if (process.env.SIMULATE_ERROR === 'name' && product.id === '1') {
      throw new GraphQLError('商品名服务不可用', {
        extensions: { code: 'NAME_SERVICE_DOWN' },
      });
    }
    return product.name;
  },
};
```

查询两个商品，只让第一个失败：

```graphql
query NullBubble {
  a: product(id: "1") {
    name
    price
  }
  b: product(id: "2") {
    name
    price
  }
}
```

```bash
$ SIMULATE_ERROR=name node src/server.mjs
$ node scripts/query.mjs queries/26-null-bubble.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  43.2ms
{
  "errors": [
    {
      "message": "商品名服务不可用",
      "locations": [
        {
          "line": 3,
          "column": 5
        }
      ],
      "path": [
        "a",
        "name"
      ],
      "extensions": {
        "code": "NAME_SERVICE_DOWN"
      }
    }
  ],
  "data": {
    "a": null,
    "b": {
      "name": "SQL 必知必会",
      "price": 101.71
    }
  }
}
```

发生了什么？

1. `a` 的 `name` 是 `String!`，resolver 抛错；
2. `name` 无法返回 null，错误传播到父对象 `Product`；
3. `a` 这个 `Product` 在 `Query` 上是可空的，于是 `a: null`；
4. 兄弟字段 `b` 不受影响，继续返回；
5. `errors[0].path` 精确记录失败路径 `["a", "name"]`。

这就是**非空字段的错误冒泡**。如果 `a` 的字段也是非空（比如 `product(id: "1"): Product!`），错误会继续往上冒，可能让整个 `data` 变成 null。第 6 篇会从执行引擎角度再讲一遍。

错误对象的标准字段：

| 字段 | 含义 | 是否必出现 |
|------|------|-----------|
| `message` | 人类可读描述 | 是 |
| `locations` | 查询中的位置 | 通常有 |
| `path` | 响应中的路径 | 执行期错误通常有 |
| `extensions` | 自定义元数据，如 `code` | 可选 |

错误对象还可以有扩展，但不要把内部堆栈、SQL、密码放进 `extensions`。客户端拿到的错误应该是「可行动的信息」，完整错误留给服务端日志。

### 错误屏蔽

Yoga 默认 `maskedErrors: true`。如果 resolver 抛的是普通 `Error`：

```js
ping: () => {
  if (process.env.SIMULATE_ERROR === 'throw') {
    throw new Error('数据库连接失败，password=redacted-in-example，不要泄露这句话');
  }
  return 'pong';
},
```

客户端只会看到：

```bash
$ node scripts/query.mjs queries/27-ping.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  41.4ms
{
  "errors": [
    {
      "message": "Unexpected error.",
      "locations": [{ "line": 1, "column": 3 }],
      "path": ["ping"],
      "extensions": {
        "code": "INTERNAL_SERVER_ERROR"
      }
    }
  ],
  "data": null
}
```

原始 message 不会泄露，服务端日志里才保留完整错误。显式抛 `GraphQLError` 时，message 会透传，因为你声明了「这是可以给客户端看的错误」：

```js
throw new GraphQLError('上游库存服务不可用，请稍后重试', {
  extensions: { code: 'UPSTREAM_UNAVAILABLE', http: { status: 503 } },
});
```

```bash
$ node scripts/query.mjs queries/27-ping.graphql
HTTP 503 application/graphql-response+json; charset=utf-8  45.6ms
{
  "errors": [
    {
      "message": "上游库存服务不可用，请稍后重试",
      "locations": [{ "line": 1, "column": 3 }],
      "path": ["ping"],
      "extensions": {
        "code": "UPSTREAM_UNAVAILABLE"
      }
    }
  ],
  "data": null
}
```

注意：响应体里的 `extensions.http` 被去掉了，但 HTTP 状态码变成了 503。**`extensions.http` 是传输层约定，不应该出现在客户端可见的错误扩展里**；Yoga 会用它设置状态码，然后剥离。

## GraphQL over HTTP 的状态码

GraphQL 长期以来的「经典做法」是：无论成功失败都返回 HTTP 200，错误放在 `errors` 里。好处是客户端只需要解析一种响应；坏处是监控、网关、CDN、浏览器都把失败当成功，重试和告警全部失灵。

2026 年 11 月 12 日，GraphQL 项目发布了独立的 **GraphQL over HTTP** 规范，给出了一套约定：

- 响应内容类型用 `application/graphql-response+json`；
- 有 `data` 返回：`2xx`（通常 200）；
- 只有错误、没有 `data`：`4xx`/`5xx`；
- `data` 和 `errors` 同时存在（部分成功）：推荐 `294 Partial Success`（一个非标准分配的 2xx 代码）；
- 请求体不是合法 JSON / 无法解析：400；
- validation 失败、operation 无法确定、变量强制转换失败：常见 422（具体实现可调整，只要符合总规则）；
- 用 GET 发 mutation：405，并带 `Allow` 头；
- 不支持的 `Content-Type`：415；不支持的 `Accept`：406。

规范还处于落地早期，不同服务端的实现进度不一样。Yoga 6.2 的表现（实测）：

| 场景 | `Accept: application/json` | `Accept: application/graphql-response+json` |
|------|----------------------------|---------------------------------------------|
| 成功查询 | 200 + `application/json` | 200 + `application/graphql-response+json` |
| 字段不存在 | 200（兼容旧客户端） | 400 + `application/graphql-response+json` |
| `@oneOf` 两个字段 | 200 | 400 |
| 带 `data` 的部分失败 | 200 | 200（没有用 294） |
| 未预期的异常、`data: null` | 200 | 200 |
| 显式 `extensions.http.status=503` | 503 | 503 |
| GET mutation | 405 | 405 |

看两个实测响应。字段不存在，用新媒体类型：

```bash
$ node scripts/query.mjs queries/14-unknown-field.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  37.5ms
{
  "errors": [
    {
      "message": "Cannot query field \"nope\" on type \"Product\". Did you mean \"name\"?",
      "locations": [{ "line": 4, "column": 5 }],
      "extensions": {
        "code": "GRAPHQL_VALIDATION_FAILED"
      }
    }
  ]
}
```

同一个请求，用旧媒体类型：

```bash
$ ACCEPT=application/json node scripts/query.mjs queries/14-unknown-field.graphql
HTTP 200 application/json; charset=utf-8  36.3ms
{
  "errors": [
    {
      "message": "Cannot query field \"nope\" on type \"Product\". Did you mean \"name\"?",
      "locations": [{ "line": 4, "column": 5 }],
      "extensions": {
        "code": "GRAPHQL_VALIDATION_FAILED"
      }
    }
  ]
}
```

所以「GraphQL 总是返回 200」不是规范事实，而是历史实现习惯。新客户端应该优先请求 `application/graphql-response+json`，让网关和监控看到真实的失败；同时保留 `application/json` 兼容旧客户端。

`294 Partial Success` 值得单独说：它不是 HTTP 标准里已分配的状态码，只是规范在 2xx 范围内的建议。很多 CDN、负载均衡和客户端库会把它当未知状态处理。**上线前要测自己的基础设施**，别只看规范文本。Yoga 6.2 对「有 data、也有 errors」的响应仍返回 200；如果你需要 294，要在网关或自定义 result processor 里实现。

## 错误设计清单

1. **区分三类错误**：validation（请求结构）、userErrors（业务预期）、errors（系统/执行）。
2. **业务错误用 payload**：库存、余额、状态机不允许，都放 `userErrors`，带稳定的 `code` 和 `field`。
3. **系统错误抛 `GraphQLError` 或普通 Error**：普通 Error 要被 masking，避免泄露；需要给客户端看的才写 message。
4. **错误路径要可定位**：`path` 自动生成，`userErrors.field` 手工指回输入字段，两者别混。
5. **错误码稳定、message 可改**：客户端按 `code` 分支，不按中文文案匹配。
6. **HTTP 状态交给传输层**：不要在 resolver 里 `res.status = 500`；用 `extensions.http.status` 或框架约定。
7. **幂等键 + 唯一约束**：重试安全不是靠客户端自觉。
8. **日志记录完整错误**：请求 ID、operationName、用户/租户、错误堆栈；响应只给安全摘要。
9. **不要把 SQL、堆栈、密钥放进 `extensions`**。
10. **测试每一种失败路径**：库存不足、重复键、非法状态、下游超时；第 12 篇用 `node:test` 做 operation 测试。

## 本篇小结

- Mutation 的根字段串行执行，但一个 mutation 不等于一个数据库事务；原子性要在单个 resolver 里做。
- Input/Payload 模式把「业务失败」变成正常响应的一部分；`userErrors` 带 code/field，客户端可结构化处理。
- 非空字段的错误会向上冒泡；`errors.path` 记录失败位置，兄弟字段仍可能返回。
- 普通 `Error` 默认被 masking；`GraphQLError` 的 message 会透传，`extensions.http` 可控制 HTTP 状态但不会出现在响应体。
- GraphQL over HTTP 已经有独立规范：成功 2xx、仅错误 4xx/5xx、部分成功推荐 294；Yoga 6.2 已支持新媒体类型，但部分成功的状态码仍返回 200，基础设施要实测。
- 幂等靠幂等键、唯一约束和事务，不靠「客户端不会重试」的假设。

下一篇讲列表接口：[（五）分页、过滤与排序：Cursor 是书签，不是页码](05-pagination-filtering-sorting.md)。
