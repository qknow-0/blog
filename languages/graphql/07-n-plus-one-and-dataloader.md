# N+1 与 DataLoader：别让服务员跑二十趟

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）、better-sqlite3 13.2.0、DataLoader 2.2.3。
> 系列：GraphQL 系列（7/12）。

## 目录

- [一个列表背后的查询次数](#一个列表背后的查询次数)
- [生活比喻：服务员跑二十趟](#生活比喻服务员跑二十趟)
- [生活比喻之外的执行流程](#生活比喻之外的执行流程)
- [复现 N+1](#复现-n1)
- [用 DataLoader 批处理](#用-dataloader-批处理)
- [DataLoader 的规则和坑](#dataloader-的规则和坑)
- [替代方案](#替代方案)
- [怎么验证优化有效](#怎么验证优化有效)
- [本篇小结](#本篇小结)

## 一个列表背后的查询次数

下面这条查询看起来很普通：

```graphql
query NPlusOne {
  products(first: 5) {
    edges {
      node {
        id
        name
        rating
        reviewCount
        reviews(first: 2) {
          edges {
            node {
              rating
              user {
                name
              }
            }
          }
        }
      }
    }
  }
}
```

它要 5 个商品，每个商品带评分、评价数和前 2 条评价，每条评价带用户名字。直觉上「5 个商品能有多贵」，但执行的 SQL 次数可能是 **27 次**。

N+1 的「1」是取主列表的那次查询，「N」是每个主对象触发一次子查询。嵌套一层就是 N+1，嵌套两层可能是 N×M。GraphQL 让客户端可以自由选择嵌套深度，因此这个问题比 REST 更常见。

## 生活比喻：服务员跑二十趟

一位服务员负责 5 桌客人，每桌要 2 杯饮料。

**N+1 的做法**：先问第一桌要什么，跑去吧台拿；回来问第二桌，再跑一趟；再回来问第三桌……5 桌跑 5 趟。如果每桌还要确认用户信息，就再跑 10 趟。

**批处理的做法**：先把 5 桌的订单收齐，去一次吧台说「3 杯可乐、2 杯茶、5 杯水」，一次端回来，再按桌分发。

DataLoader 就是那个「先收单、再合并」的领班。它把同一个 tick 内所有 resolver 的 key 收集起来，合并成一次批量查询，再把结果按 key 分回给每个 resolver。

## 生活比喻之外的执行流程

```mermaid
sequenceDiagram
    participant R as Resolver
    participant L as DataLoader
    participant DB as SQLite

    Note over R,DB: 没有 DataLoader：每个父对象查一次
    R->>DB: reviews(product 60)
    R->>DB: reviews(product 59)
    R->>DB: reviews(product 58)
    Note right of DB: 3 个商品 = 3 次查询

    Note over R,DB: 使用 DataLoader：同一 tick 合并
    R->>L: load(60), load(59), load(58)
    L->>DB: WHERE product_id IN (60, 59, 58)
    DB-->>L: 批量结果
    L-->>R: 按 key 分回每个商品
```

## 复现 N+1

实验里用环境变量关掉 DataLoader：

```bash
$ LOG_SQL=1 USE_DATALOADER=0 SQL_DELAY_MS=5 node src/server.mjs
$ node scripts/query.mjs queries/21-nplus1.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  242.1ms
```

SQL 日志（截断，共 27 条）：

```text
[sql 001] SELECT COUNT(*) AS n FROM products  0.12ms
[sql 002] SELECT * FROM products ORDER BY created_at DESC, id DESC LIMIT ?  [6]  0.20ms
[sql 003] SELECT COUNT(*) AS count, AVG(rating) AS avg_rating FROM reviews WHERE product_id = ?  ["60"]  0.09ms
[sql 004] SELECT COUNT(*) AS count, AVG(rating) AS avg_rating FROM reviews WHERE product_id = ?  ["60"]  0.04ms
[sql 005] SELECT * FROM reviews WHERE product_id = ? ORDER BY created_at DESC, id DESC  ["60"]  0.10ms
[sql 006] SELECT COUNT(*) AS count, AVG(rating) AS avg_rating FROM reviews WHERE product_id = ?  ["59"]  0.03ms
[sql 007] SELECT COUNT(*) AS count, AVG(rating) AS avg_rating FROM reviews WHERE product_id = ?  ["59"]  0.15ms
...
```

拆解 27 条：

| 来源 | 次数 |
|------|------|
| 商品总数 `COUNT(*)` | 1 |
| 商品列表 | 1 |
| 每个商品的 `rating` 聚合 | 5 |
| 每个商品的 `reviewCount` 聚合 | 5 |
| 每个商品的 `reviews` 列表 | 5 |
| 每条评价的 `user` | 10 |
| 合计 | 27 |

`rating` 和 `reviewCount` 本可以共用一次聚合，但它们分别调用 `loadReviewStats`，非 DataLoader 模式下各查一次；DataLoader 模式下同一个 key 会被缓存，只批一次。

`SQL_DELAY_MS=5` 是实验加的人工延迟，模拟每次数据库往返 5ms。真实环境里，如果数据库和 API 跨网络，每次往返可能是 1～20ms，27 次就是几十到几百毫秒；如果每次还带索引扫描，差距更大。

## 用 DataLoader 批处理

打开 DataLoader：

```bash
$ LOG_SQL=1 USE_DATALOADER=1 SQL_DELAY_MS=5 node src/server.mjs
$ node scripts/query.mjs queries/21-nplus1.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  80.6ms
```

SQL 日志只剩 5 条：

```text
[sql 001] SELECT COUNT(*) AS n FROM products  0.09ms
[sql 002] SELECT * FROM products ORDER BY created_at DESC, id DESC LIMIT ?  [6]  0.17ms
[sql 003] SELECT product_id, COUNT(*) AS count, AVG(rating) AS avg_rating FROM reviews WHERE product_id IN (?, ?, ?, ?, ?) GROUP BY product_id  [60,59,58,57,56]  0.13ms
[sql 004] SELECT * FROM reviews WHERE product_id IN (?, ?, ?, ?, ?) ORDER BY created_at DESC, id DESC  [60,59,58,57,56]  0.12ms
[sql 005] SELECT * FROM users WHERE id IN (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)  [13,179,172,79,165,140,148,61,189,83]  0.15ms
```

对比：

| 指标 | 不用 DataLoader | 用 DataLoader |
|------|----------------|---------------|
| SQL 次数 | 27 | 5 |
| 请求耗时（每次 SQL 模拟 5ms） | 242.1ms | 80.6ms |
| 响应数据 | 相同 | 相同 |

响应数据完全相同，差别只在 SQL 次数和耗时。把 5ms 换成真实网络延迟，或者把 5 个商品换成 50 个，差距会更明显。

### 批函数怎么写

用户 loader：

```js
import DataLoader from 'dataloader';

const user = new DataLoader(async (ids) => {
  const numeric = [...new Set(ids.map(Number))];
  if (!numeric.length) return [];

  const rows = all(
    `SELECT * FROM users WHERE id IN (${numeric.map(() => '?').join(', ')})`,
    numeric,
  );
  const byId = new Map(rows.map((row) => [row.id, toUser(row)]));

  // 必须按输入 keys 的顺序返回，长度也要一致
  return ids.map((id) => byId.get(Number(id)) ?? null);
});
```

评价 loader：

```js
const reviewsByProduct = new DataLoader(async (productIds) => {
  const numeric = [...new Set(productIds.map(Number))];
  if (!numeric.length) return [];

  const rows = all(
    `SELECT * FROM reviews
      WHERE product_id IN (${numeric.map(() => '?').join(', ')})
      ORDER BY created_at DESC, id DESC`,
    numeric,
  );

  const group = new Map();
  for (const row of rows) {
    if (!group.has(row.product_id)) group.set(row.product_id, []);
    group.get(row.product_id).push(toReview(row));
  }

  return productIds.map((id) => group.get(Number(id)) ?? []);
});
```

`Product.reviews` 拿到整组评价后，在内存里做 `first/after` 切片：

```js
reviews: async (product, args, ctx) => {
  const first = clampFirst(args.first, { fallback: 3, max: 50 });
  const reviews = await ctx.loaders.reviewsByProduct.load(String(product.id));
  return paginateNested({
    items: reviews,
    first,
    after: args.after,
    type: 'ReviewNested',
  });
},
```

这就是为什么 SQL 日志里 `reviews` 的批量查询没有 `LIMIT`：它取每个商品的全部评价，再按每个商品切前 2 条。数据量小的时候没问题；如果单个商品有几千条评价，应该把 `first` 也放进 loader 的 key，或者用 SQL 窗口函数在每个分组内做 `ROW_NUMBER()`（PostgreSQL 侧见 SQL 系列第 7 篇）。

### loader 是请求级的

```js
export function createContext() {
  return {
    loaders: createLoaders(),
    useLoader: process.env.USE_DATALOADER !== '0',
  };
}
```

每个 HTTP 请求新建一组 loader。**不要把 loader 放在模块顶层做成全局单例**：

- DataLoader 内部有缓存，全局 loader 会把用户 A 的 `user:1` 缓存给用户 B；
- 写入后缓存不会自动失效，下一次请求读到旧数据；
- 不同请求的批量窗口会混在一起，难以预测。

请求结束时 loader 随 context 一起丢弃，缓存自然清空。这是最安全的默认策略。

## DataLoader 的规则和坑

DataLoader 的契约很简单，但细节很多：

1. **批函数返回数组，长度和顺序与 keys 一致**。返回 `Promise<Array>`，每一项对应一个 key；缺失项用 `null` 或 `Error`。
2. **同一个 tick 内的 load 才会合并**。如果你在两次 load 之间 `await` 一个无关的异步操作，第二批会独立成新批次。GraphQL 的兄弟字段通常在同一 tick 内发起，所以能合并。
3. **缓存默认按 key 缓存**。同一个 loader 实例里重复 load 同一个 key 只查一次。需要用 `cache: false` 或 `.clear(key)` 处理写后读。
4. **key 要归一化**。`"1"` 和 `1` 在 JavaScript Map 里是两个键；本系列统一使用字符串 key，批函数里再 `Number()`。
5. **批函数抛错会影响整批**。单个 key 的业务错误应放在数组元素里（`new Error(...)`），而不是让整个 Promise reject；DataLoader 会把 Error 分发给对应的 key。
6. **IN 查询有上限**。SQLite 的变量数量有上限，PostgreSQL 也有参数上限；给 loader 设置 `maxBatchSize`，或手动分块。
7. **写操作后要清缓存**。同一个请求里先 load 再 mutation，再 load 同一 key，可能读到旧值；调用 `.clear(key)` 或重新创建 loader。
8. **缓存不是跨请求缓存**。它只解决同一请求内的重复读取，不是 Redis 或 HTTP 缓存；不要把它当应用缓存用。

一个常见的错误是批函数返回的数据顺序和 keys 不一致：

```js
// 错误：按数据库返回顺序，可能和 keys 不同
return rows.map(toUser);

// 正确：按输入 keys 对齐
const byId = new Map(rows.map((row) => [row.id, toUser(row)]));
return ids.map((id) => byId.get(Number(id)) ?? null);
```

数据库不保证 `WHERE id IN (...)` 的返回顺序，即使某些版本碰巧有序。DataLoader 不会替你排序，错位的数据会被分给错误的字段，表现为「用户名字串了」这种很难查的 bug。

另一个坑是 **loader 缓存与 mutation**。下单 mutation 里如果先用 loader 读了商品库存，扣减后再读同一商品，loader 会返回缓存里的旧库存。本系列的下单 resolver 直接查数据库，不走 loader；如果要在 mutation 里复用 loader，写完必须 `.clear(productId)`。

## 替代方案

DataLoader 不是唯一解。按查询形状可以选：

| 方案 | 适合 | 代价 |
|------|------|------|
| DataLoader | 同一个父类型批量取子对象 | 需要为每种关系写 loader；分页/排序要额外处理 |
| SQL JOIN / 聚合 | 父子关系固定、一次查询能取全 | resolver 要知道查询形状，GraphQL 的灵活性下降 |
| 预取 / lookahead | 能提前看到客户端选了哪些关联字段 | 实现复杂，容易和分页冲突 |
| 物化视图 / 缓存 | 热点数据、读多写少 | 新鲜度和失效策略 |
| Federation/网关批处理 | 多服务场景 | 基础设施复杂度 |

本系列用 DataLoader，因为它在「查询形状由客户端决定」的前提下最通用。真实项目经常混用：商品列表用 JOIN 一次取评分聚合，评价列表用 DataLoader 批量取用户；不要为了「统一」强行把所有查询塞进 DataLoader。

## 怎么验证优化有效

不要只看「感觉快了」。至少做三件事：

1. **数 SQL 次数**：打开 SQL 日志，跑同一查询，对比优化前后；
2. **测耗时**：用相同数据、相同延迟注入，比较 P50/P95，不要只测一次；
3. **核对数据**：优化前后响应必须完全一致。实验里 `diff` 两个 JSON（去掉耗时行）输出 `IDENTICAL`。

还可以在测试里断言查询次数：给数据库访问加计数器，运行一个固定查询，断言 `count < 10`。第 12 篇的 operation 测试可以扩展成这种「性能契约」测试。

## 本篇小结

- N+1 是「主查询 1 次 + 每个父对象子查询 N 次」，嵌套越深越严重；GraphQL 的灵活性会放大它。
- DataLoader 把同一 tick 的 key 合并成批量查询，并在请求内缓存；实验里 27 次 SQL 降到 5 次，242ms 降到 80.6ms（每次 SQL 模拟 5ms）。
- 批函数必须按输入 keys 的顺序返回；key 归一化、缺失值、单 key 错误、批大小都要处理。
- loader 必须按请求创建，不能全局共享；mutation 写后要清缓存。
- DataLoader 不是唯一方案；JOIN、预取、物化视图各有适用场景，按查询形状选择。
- 优化要用 SQL 次数、耗时和响应一致性验证，不能只靠直觉。

下一篇：[（八）订阅与实时：从请求-响应到事件流](08-subscriptions-and-realtime.md)。
