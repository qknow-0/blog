# 执行引擎：resolver 怎样把一张图端上桌

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（6/12）。Mutation 日志示例会修改订单 1199/1196，实验后可用 `node src/seed.mjs --force` 重置。

## 目录

- [解析和验证之后](#解析和验证之后)
- [生活比喻：后厨分工](#生活比喻后厨分工)
- [Resolver 的四个参数](#resolver-的四个参数)
- [字段收集与执行顺序](#字段收集与执行顺序)
- [Query 并行 Mutation 串行](#query-并行-mutation-串行)
- [错误传播](#错误传播)
- [Context 与请求边界](#context-与请求边界)
- [执行的代价](#执行的代价)
- [本篇小结](#本篇小结)

## 解析和验证之后

前三篇都在讲「请求长什么样」：schema 定义契约，查询选择字段，Mutation 表达写入。现在进入服务端最核心的一步：**execute**。

一个通过 validation 的查询并没有自动产生数据。执行引擎要做的是：

1. 选择 operation（query / mutation / subscription）；
2. 收集根 selection set 中的字段；
3. 依次或并行调用每个字段的 resolver；
4. resolver 返回对象后，继续收集它的子字段；
5. 把结果按响应键组装成 JSON；
6. 遇到错误时，按非空规则决定传播范围。

这个过程可以用一张图概括：

```mermaid
flowchart TB
    Op["选择 operation"] --> Collect["CollectFields<br/>展开片段、处理指令"]
    Collect --> Root["执行根 selection set"]
    Root -->|"query"| Parallel["并行解析每个根字段"]
    Root -->|"mutation"| Serial["按顺序串行解析"]
    Parallel --> Resolve["调用 resolver<br/>(source, args, context, info)"]
    Serial --> Resolve
    Resolve --> Value{"返回值类型"}
    Value -->|"对象"| Collect2["继续收集子字段"]
    Value -->|"标量/枚举"| Done["完成值"]
    Value -->|"Promise/异步"| Await["等待"]
    Await --> Value
    Collect2 --> Resolve
    Value -->|"错误"| Propagate["非空传播 / 记录 errors"]
    Propagate --> Done
    Done --> JSON["组装 data"]
```

执行引擎本身不认识 SQL，也不认识 HTTP。它只认识 schema、resolver 和 resolver 的返回值。**性能问题、权限问题、数据一致性问题，最终都落在 resolver 上**。

## 生活比喻：后厨分工

把一次查询想成一张宴席订单：

- **字段收集**是领班读单：把「宫保鸡丁、米饭、汤」按桌号整理好，合并重复项；
- **resolver** 是各个档口的厨师：凉菜、热菜、主食各自处理；
- **Query** 像冷盘和热菜，可以同时开工；
- **Mutation** 像主食和甜点，必须按顺序上，否则客人先吃甜点；
- **非空错误**像某道菜做砸了：如果它是套餐的主菜（非空），整桌可能都要退；如果是可选小菜（可空），只是这道菜空着。

领班不会关心厨师用什么锅、从哪里进货，但它必须知道每道菜属于哪一桌、什么时候上。**执行引擎负责调度，resolver 负责做事**。

## Resolver 的四个参数

字段 resolver 的签名是：

```js
function resolver(source, args, context, info) {
  // ...
}
```

| 参数 | 含义 | 例子 |
|------|------|------|
| `source` | 父对象，上一层的解析结果 | 解析 `Order.user` 时，`source` 是订单对象 |
| `args` | 字段参数，已做类型校验 | `product(id: "1")` 的 `{ id: "1" }` |
| `context` | 每个请求共享的上下文 | 当前用户、数据库连接、DataLoader |
| `info` | 查询元信息 | 字段名、路径、返回类型、operation |

实验里的订单字段：

```js
const Order = {
  user: (order, _args, ctx) => loadUser(ctx, order.userId),
  items: (order, _args, ctx) => loadItemsByOrder(ctx, order.id),
  itemCount: async (order, _args, ctx) => (await loadItemsByOrder(ctx, order.id)).length,
  summary: (order) => `订单 #${order.id} · ¥${Number(order.total).toFixed(2)}`,
};
```

`Order.user` 不接收参数，`source` 是 `toOrder` 生成的订单对象，里面有内部的 `userId`。resolver 用 `loadUser` 去取用户；第 7 篇会把这个 `loadUser` 换成 DataLoader。

如果没有写 resolver，GraphQL 使用默认字段解析器：**按字段名从 `source` 上取属性**。所以 `toOrder` 返回的对象必须有 `id`、`status`、`total`、`createdAt` 这些与 schema 字段同名的属性。数据库行的 `created_at` 不能直接对上 `createdAt`，实验里用 `toOrder` 做了映射：

```js
const toOrder = (row) => row && {
  id: String(row.id),
  userId: row.user_id,
  status: row.status,
  total: row.total,
  createdAt: row.created_at,
};
```

`info` 包含很多有用的东西：

```js
const useResolverLogging = (info) => ({
  field: `${info.parentType.name}.${info.fieldName}`,
  key: info.path.key,
  path: info.path.prev,
  operation: info.operation.operation,
  returnType: String(info.returnType),
});
```

实验用 instrumentation 包装每个字段 resolver，打印 `parentType.fieldName`、`path.key`、operation 和耗时：

```js
export function instrumentSchema(schema) {
  for (const type of Object.values(schema.getTypeMap())) {
    if (!type || type.name.startsWith('__') || typeof type.getFields !== 'function') continue;
    for (const field of Object.values(type.getFields())) {
      const original = field.resolve ?? defaultFieldResolver;
      field.resolve = function (source, args, context, info) {
        const started = performance.now();
        const label = `${info.parentType.name}.${info.fieldName}`;
        console.error(`[resolver] start ${label} path=${info.path.key} op=${info.operation.operation}`);
        const value = original.call(this, source, args, context, info);
        if (value && typeof value.then === 'function') {
          return value.finally(() => {
            console.error(`[resolver] end   ${label} ${(performance.now() - started).toFixed(1)}ms`);
          });
        }
        console.error(`[resolver] end   ${label} ${(performance.now() - started).toFixed(1)}ms`);
        return value;
      };
    }
  }
}
```

这段代码本身不生产数据，只是观察执行顺序。**先看清引擎在做什么，再谈优化**。

## 字段收集与执行顺序

执行引擎不是简单地从上到下遍历文本。它先做 **CollectFields**：

- 展开 fragment spread 和 inline fragment；
- 处理 `@include`/`@skip`，决定字段是否参与执行；
- 合并同一个响应键下的重复字段（selection set 取并集）；
- 保留别名产生的不同响应键；
- 记录 `__typename` 这类元字段。

例如：

```graphql
query {
  product(id: "1") { name }
  product(id: "1") { price }
}
```

两个 `product` 没有别名，响应键相同，会合并成一个字段；resolver 只调用一次，子 selection set 同时包含 `name` 和 `price`。这与「客户端发了两个 product 字段」的直觉不同，也是为什么别名是「让同一字段执行两次」的手段。

字段收集的结果是一棵按响应键组织的计划树。执行时：

- 根字段先执行；
- 每个字段完成一个值后，才继续它的子 selection set；
- 同一个 selection set 内的兄弟字段，在 Query 中可以并行；
- 异步 resolver 返回 Promise，引擎等它完成后再继续。

这也解释了为什么 `path` 是数组：它记录响应键的路径，别名的键也在其中。

## Query 并行 Mutation 串行

GraphQL 规范允许 Query 的根字段并行执行，Mutation 的根字段必须串行。这不是实现细节，是语义：

- Query 是只读的，并行不会改变结果（除了副作用，但 resolver 不该有副作用）；
- Mutation 是写入，顺序可能影响结果，所以必须按文档顺序执行。

实验里给 `Query.product` 和 `Mutation.updateOrderStatus` 加了 `SIMULATE_LATENCY_MS=120` 的模拟延迟，让顺序肉眼可见。

查询两个商品的别名：

```graphql
query ParallelRoots {
  a: product(id: "1") { name price }
  b: product(id: "2") { name price }
}
```

```bash
$ LOG_RESOLVERS=1 SIMULATE_LATENCY_MS=120 node src/server.mjs
$ node scripts/query.mjs queries/24-parallel.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  167.1ms
```

resolver 日志（截断）：

```text
[resolver] start Query.product path=a op=query
[resolver] start Query.product path=b op=query
[resolver] end   Query.product 123.0ms
[resolver] start Product.name path=name op=query
...
[resolver] end   Query.product 123.5ms
[resolver] start Product.name path=name op=query
...
```

两个 `Query.product` 的 start 都在 end 之前，说明它们在并行。总耗时约 167ms，而不是 240ms（2 × 120ms）——如果把 120ms 换成真实的下游 HTTP 或数据库往返，这个差别会直接体现在 P99 上。

Mutation 两个别名：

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

```bash
$ node scripts/query.mjs queries/25-serial-mutation.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  287.1ms
```

日志：

```text
[resolver] start Mutation.updateOrderStatus path=a op=mutation
[resolver] end   Mutation.updateOrderStatus 122.8ms
...
[resolver] start Mutation.updateOrderStatus path=b op=mutation
[resolver] end   Mutation.updateOrderStatus 122.7ms
...
```

`a` 完全结束后 `b` 才开始，总耗时约 287ms。**串行是规范保证，不是「框架碰巧这样实现」**。

但注意：串行不等于事务。如果 `a` 写成功、`b` 抛错，`a` 的写入通常还在。需要原子性时，把多个写操作放进一个 resolver 的数据库事务里，而不是拆成多个 mutation 根字段。

## 错误传播

执行引擎的另一个核心职责是处理错误。GraphQL 的错误分两类：

- **字段错误**：某个字段的 resolver 抛错，记录到 `errors`，并影响该字段的「完成值」；
- **请求错误**：parse/validation/operation 选择失败，整个请求没有 `data`。

字段错误的关键规则是 **non-null propagation**：

1. 字段返回错误，且字段类型可空 → 该字段置 `null`，兄弟字段继续；
2. 字段返回错误，且字段类型非空 → 错误向父对象传播；
3. 父对象可空 → 父对象置 `null`，继续执行其他兄弟；
4. 父对象也非空 → 继续向上，直到可空祖先或 `data` 根。

实验输出（第 4 篇也出现过）：

```bash
$ SIMULATE_ERROR=name node src/server.mjs
$ node scripts/query.mjs queries/26-null-bubble.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  43.2ms
{
  "errors": [
    {
      "message": "商品名服务不可用",
      "locations": [
        { "line": 3, "column": 5 }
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

`a.name` 是 `String!`，抛错后 `a` 这个可空 `Product` 变成 `null`；`b` 不受影响。错误对象的 `path` 精确到 `a.name`，客户端可以知道是哪一块失败。

如果 `Query.a` 的类型是 `Product!`，错误会继续冒到根，可能让 `data` 变成 null。**非空设计的代价就在这里**：接口看起来更严格，但失败时的影响范围也更大。

执行引擎不会自动重试、不会自动降级、不会把错误吞掉。它只负责按规则传播和记录；要不要把某个字段改成可空、要不要在 resolver 里 catch 下游错误返回兜底值，是 API 设计决策。

## Context 与请求边界

`context` 是每个请求独立的共享对象。实验里：

```js
export function createContext() {
  return {
    loaders: createLoaders(),
    useLoader: process.env.USE_DATALOADER !== '0',
  };
}
```

它适合放：

- 当前认证用户、租户、语言；
- 请求级 DataLoader（第 7 篇）；
- trace ID、请求开始时间；
- 数据库 session/事务上下文（注意连接池和事务边界，见 SQL 系列第 14 篇）。

它不适合放：

- 全局可变状态；
- 跨请求复用的 DataLoader（会缓存到下一个用户的数据）；
- 长生命周期的事务。

`context` 的生命周期是「一个 GraphQL 请求」。HTTP 请求进来，Yoga 建 context；执行结束，context 丢弃。Subscription 的 context 生命周期不同，在订阅期间一直存在，第 8 篇单独讲。

## 执行的代价

理解执行顺序后，可以估算一个查询的成本：

- 根字段数量；
- 每个字段的嵌套深度；
- 每个列表字段可能返回多少元素；
- 每个元素触发多少子 resolver；
- 这些 resolver 里有多少次数据库/下游调用。

例如文章 1 的订单图：

```text
order          1 次
user           1 次
items          N 次（订单项数量）
product        M 次（订单项数量）
```

如果 N/M 是 5，可能是 1+1+5+5 次 resolver；如果每个 `product` 都单独查库，就是 N+1。执行引擎不会替你去重或批量，它只按字段调用 resolver。

第 7 篇用 DataLoader 把「每个父对象查一次子对象」合并成「一次 WHERE IN」。这也是为什么前面的字段收集、context、info 都要先搞清楚：DataLoader 的批函数就挂在 context 上，按 field 的 key 收集请求。

## 本篇小结

- 执行引擎负责选择 operation、收集字段、调用 resolver、组装响应和处理错误；它不认识数据库。
- resolver 的四个参数是 `source`、`args`、`context`、`info`；默认 resolver 按字段名取属性。
- 字段收集会展开片段、处理指令、合并重复字段；别名是让同一字段执行多次的手段。
- Query 根字段可并行，Mutation 根字段串行；串行不等于事务。
- 非空字段的错误会向上冒泡，`errors.path` 记录位置；可空字段让失败局部化。
- `context` 是请求级共享状态，是认证、DataLoader 和 trace 的挂载点。
- 执行代价 = 字段数 × 列表规模 × resolver 的下游调用；N+1 是下一篇文章的主题。

下一篇：[（七）N+1 与 DataLoader：别让服务员跑二十趟](07-n-plus-one-and-dataloader.md)。
