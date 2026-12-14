# 分页、过滤与排序：Cursor 是书签，不是页码

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）、better-sqlite3 13.2.0。
> 系列：GraphQL 系列（5/12）。示例会临时插入商品 61，演示后可删除它或用 `node src/seed.mjs --force` 重置。

## 目录

- [列表接口的难点](#列表接口的难点)
- [生活比喻：页码与书签](#生活比喻页码与书签)
- [Offset 分页与漂移](#offset-分页与漂移)
- [Connection 模型](#connection-模型)
- [稳定游标与 keyset SQL](#稳定游标与-keyset-sql)
- [过滤与排序的输入设计](#过滤与排序的输入设计)
- [真实实现](#真实实现)
- [totalCount 与性能](#totalcount-与性能)
- [本篇小结](#本篇小结)

## 列表接口的难点

「返回一个列表」看起来简单，实际要回答四个问题：

1. **分页**：一次返回多少？下一页从哪里开始？
2. **排序**：按时间、价格还是名称？升序还是降序？
3. **过滤**：只看某个类目、某个状态、某个用户？
4. **一致性**：翻页过程中有人插入、删除，用户会不会看到重复或遗漏？

REST 常见的 `?page=2&limit=20` 只回答了第一个问题的一半。GraphQL 把这些参数都放进字段参数，但**设计分页语义仍然是服务端的责任**。

## 生活比喻：页码与书签

Offset 分页像「翻到第 3 页」：你告诉服务员「跳过前 60 条，给我 20 条」。如果这期间有人在前台加了一条新记录，原来的第 61 条就变成了第 62 条，你再翻页时可能看到重复，也可能漏掉一条。

Cursor 分页像「夹一个书签」：你不说第几页，只把「上次读到的位置」交给服务员。只要这个位置是稳定的（比如 `created_at + id`），即使书架上新增了书，下一页也不会重复。

| 维度 | Offset | Cursor |
|------|--------|--------|
| 参数 | `page` / `offset` / `limit` | `first` / `after` |
| 位置 | 数字偏移 | 不透明游标 |
| 插入/删除时 | 容易漂移 | 相对稳定 |
| 跳到第 N 页 | 容易 | 不方便 |
| 大偏移性能 | 越翻越慢 | 按索引 seek |
| 适用场景 | 后台表格、报表 | Feed、无限滚动、API |

## Offset 分页与漂移

实验里商品按创建时间倒序，第一页是 60、59、58：

```graphql
query ProductPage1 {
  products(first: 3, orderBy: { field: CREATED_AT, direction: DESC }) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      node {
        id
        name
        createdAt
      }
    }
  }
}
```

```bash
$ node scripts/query.mjs queries/28-page1.graphql
HTTP 200 application/graphql-response+json; charset=utf-8  36.7ms
{
  "data": {
    "products": {
      "totalCount": 60,
      "pageInfo": {
        "hasNextPage": true,
        "endCursor": "eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDItMjhUMDA6MDA6MDAuMDAwWiIsImlkIjo1OH0"
      },
      "edges": [
        {
          "cursor": "eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDMtMDJUMDA6MDA6MDAuMDAwWiIsImlkIjo2MH0",
          "node": { "id": "60", "name": "香水", "createdAt": "2026-03-02T00:00:00.000Z" }
        },
        {
          "cursor": "eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDMtMDFUMDA6MDA6MDAuMDAwWiIsImlkIjo1OX0",
          "node": { "id": "59", "name": "面膜", "createdAt": "2026-03-01T00:00:00.000Z" }
        },
        {
          "cursor": "eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDItMjhUMDA6MDA6MDAuMDAwWiIsImlkIjo1OH0",
          "node": { "id": "58", "name": "卸妆水", "createdAt": "2026-02-28T00:00:00.000Z" }
        }
      ]
    }
  }
}
```

为了看清游标，把它解码：

```bash
$ node -e "console.log(Buffer.from('eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDItMjhUMDA6MDA6MDAuMDAwWiIsImlkIjo1OH0', 'base64url').toString())"
{"t":"ProductPage","f":"CREATED_AT","d":"DESC","k":"2026-02-28T00:00:00.000Z","id":58}
```

游标里包含类型、排序字段、方向、排序键和 id。客户端不需要理解它，只要原样回传。

现在在第一页之后插入一个新商品 61（创建时间比所有商品都新），再用 offset 翻第二页：

```sql
INSERT INTO products (id, name, category, price, stock, created_at)
VALUES (61, '新上架的台灯', 'HOME', 159.00, 10, '2026-12-13T10:00:00.000Z');

-- 第一页此时变成 61, 60, 59
SELECT id, name FROM products ORDER BY created_at DESC, id DESC LIMIT 3;

-- 用 offset 翻第二页
SELECT id, name FROM products ORDER BY created_at DESC, id DESC LIMIT 3 OFFSET 3;
```

```text
OFFSET 3 第二页:
[ { id: 58, name: '卸妆水' },
  { id: 57, name: '眼霜' },
  { id: 56, name: '唇膏' } ]
```

`58` 在第一页已经出现过，offset 第二页又出现了。如果用户滚动了很久，重复项可能更多。

```mermaid
sequenceDiagram
    participant C as Client
    participant G as GraphQL
    participant DB as SQLite

    C->>G: products(first: 3)
    G->>DB: ORDER BY created_at DESC LIMIT 4
    DB-->>G: 60, 59, 58, 57
    G-->>C: 60, 59, 58 + cursor(58)
    Note over DB: 新商品 61 插入
    C->>G: products(first: 3, after: cursor(58))
    G->>DB: WHERE (created_at, id) < cursor(58)
    DB-->>G: 57, 56, 55, 54
    G-->>C: 57, 56, 55（无重复）
```

用游标 `after: cursor(58)` 查询，keyset 条件排除所有 `(created_at, id) < (58 的排序键)` 的行：

```sql
SELECT id, name
FROM products
WHERE (created_at, id) < ('2026-02-28T00:00:00.000Z', 58)
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

```text
[ { id: 57, name: '眼霜' },
  { id: 56, name: '唇膏' },
  { id: 55, name: '身体乳' } ]
```

没有重复。对应的 GraphQL 查询：

```bash
$ node scripts/query.mjs queries/29-page2.graphql variables/29-page2.json
HTTP 200 application/graphql-response+json; charset=utf-8  35.4ms
{
  "data": {
    "products": {
      "pageInfo": {
        "hasNextPage": true,
        "hasPreviousPage": true,
        "startCursor": "eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDItMjdUMDA6MDA6MDAuMDAwWiIsImlkIjo1N30",
        "endCursor": "eyJ0IjoiUHJvZHVjdFBhZ2UiLCJmIjoiQ1JFQVRFRF9BVCIsImQiOiJERVNDIiwiayI6IjIwMjYtMDItMjVUMDA6MDA6MDAuMDAwWiIsImlkIjo1NX0"
      },
      "edges": [
        { "node": { "id": "57", "name": "眼霜", "createdAt": "2026-02-27T00:00:00.000Z" } },
        { "node": { "id": "56", "name": "唇膏", "createdAt": "2026-02-26T00:00:00.000Z" } },
        { "node": { "id": "55", "name": "身体乳", "createdAt": "2026-02-25T00:00:00.000Z" } }
      ]
    }
  }
}
```

注意：新插入的 61 不会出现在第二页，因为它排在游标之前。这是游标分页的「快照」语义：**翻页期间的新数据不强行塞进当前序列**，用户刷新第一页才会看到。想保证严格一致性，需要在数据库层做快照（如 PostgreSQL 的 REPEATABLE READ），或者在客户端合并/去重。

## Connection 模型

GraphQL 社区最通用的分页结构是 Relay Connection：

```graphql
type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

type ProductEdge {
  cursor: String!
  node: Product!
}

type ProductConnection {
  edges: [ProductEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}
```

查询形状：

```graphql
products(first: 10, after: $cursor) {
  totalCount
  pageInfo { hasNextPage endCursor }
  edges {
    cursor
    node { id name price }
  }
}
```

为什么不用 `[Product!]!` 加一个 `nextCursor`？Connection 的好处是：

- 每条边可以带自己的游标和边级数据（比如关系属性、排序位置）；
- `pageInfo` 语义标准化，客户端库能统一处理；
- `edges` 和 `node` 的层级让分页和实体解耦；
- Relay、Apollo、urql 等客户端对 Connection 有成熟支持。

它也有代价：schema 变长、响应多一层嵌套、每个列表都要定义 Connection/Edge 类型。对于内部小接口，直接返回数组加 `nextCursor` 也完全可以；只要全项目约定一致。

本系列只实现 forward pagination（`first` + `after`）。规范还定义了 `last`/`before`，双向分页会让游标和 `hasPreviousPage` 更复杂；除非产品真的需要「跳到最后」或双向滚动，否则不必一次做全。

## 稳定游标与 keyset SQL

游标必须满足两个条件：

1. **能定位到上一页的最后一个元素**；
2. **排序键变化时游标仍然有效**（不依赖 offset）。

本系列的游标是：

```json
{ "t": "ProductPage", "f": "CREATED_AT", "d": "DESC", "k": "2026-02-28T00:00:00.000Z", "id": 58 }
```

- `t`：游标类型，防止把订单游标传给商品连接；
- `f`/`d`：排序字段和方向，防止换了排序还用旧游标；
- `k`：排序键的值；
- `id`：并列时的稳定 tie-breaker。

SQL 使用行值比较：

```sql
WHERE (created_at, id) < (?, ?)
ORDER BY created_at DESC, id DESC
LIMIT ?
```

`<` 和排序方向一致：DESC 用 `<`，ASC 用 `>`。如果只按 `created_at` 排序，同一时间的多条记录顺序不稳定，游标会重复或遗漏；加上 `id` 才能保证全序。

**游标不是签名，也不是权限凭证**。本系列用 base64url 编码 JSON，客户端可以解码，甚至可以伪造；服务端只把它当「位置参数」，所有数据访问仍然按当前用户过滤。不要把用户 ID、权限或敏感信息放进游标，也不要用可预测的游标当授权。

## 过滤与排序的输入设计

过滤和排序参数应该用 schema 类型约束，而不是自由字符串：

```graphql
enum SortDirection {
  ASC
  DESC
}

enum ProductSortField {
  CREATED_AT
  PRICE
  NAME
}

input ProductOrder {
  field: ProductSortField! = CREATED_AT
  direction: SortDirection! = DESC
}

type Query {
  products(
    first: Int = 10
    after: String
    category: Category
    search: String
    orderBy: ProductOrder
  ): ProductConnection!
}
```

这样客户端只能传枚举里的值。服务端还要做一层 allowlist：

```js
const fieldSql = {
  CREATED_AT: 'created_at',
  PRICE: 'price',
  NAME: 'name',
}[orderBy.field];

const keyOf = {
  CREATED_AT: (row) => row.created_at,
  PRICE: (row) => row.price,
  NAME: (row) => row.name,
}[orderBy.field];
```

**绝对不要把客户端传来的字段名直接拼进 `ORDER BY`**。即使是枚举，重新映射到 SQL 标识符也应该是显式白名单；这是 SQL 注入的最后一道门。第 9 篇的「查询成本」还会限制 `first` 的大小。

过滤条件同样参数化：

```js
if (args.category) {
  where.push('category = ?');
  baseParams.push(args.category);
}
if (args.search) {
  where.push("name LIKE ? ESCAPE '\\'");
  baseParams.push(`%${escapeLike(args.search)}%`);
}
```

`search` 里的 `%`、`_` 和反斜杠要转义，否则用户输入的 `%` 会变成通配符，性能和语义都会失控。

排序切换时旧游标怎么处理？本系列在游标里记录 `f` 和 `d`，如果客户端换了排序还用旧游标，直接返回 `BAD_USER_INPUT`，要求从第一页开始。另一种做法是用「排序 + 游标」的复合键，在 SQL 里同时校验；前者更简单。

## 真实实现

商品连接的核心代码：

```js
function productsConnection(args) {
  const first = clampFirst(args.first);
  const orderBy = args.orderBy ?? { field: 'CREATED_AT', direction: 'DESC' };
  const fieldSql = { CREATED_AT: 'created_at', PRICE: 'price', NAME: 'name' }[orderBy.field];
  const keyOf = { CREATED_AT: (row) => row.created_at, PRICE: (row) => row.price, NAME: (row) => row.name }[orderBy.field];
  const dir = orderBy.direction === 'ASC' ? 'ASC' : 'DESC';

  const where = [];
  const baseParams = [];
  if (args.category) {
    where.push('category = ?');
    baseParams.push(args.category);
  }
  if (args.search) {
    where.push("name LIKE ? ESCAPE '\\'");
    baseParams.push(`%${escapeLike(args.search)}%`);
  }
  const baseWhere = where.length ? `WHERE ${where.join(' AND ')}` : '';
  const totalCount = get(`SELECT COUNT(*) AS n FROM products ${baseWhere}`, baseParams).n;

  if (args.after) {
    const cursor = parseCursor(args.after, 'ProductPage');
    if (cursor.f !== orderBy.field || cursor.d !== dir) {
      throw badInput('游标与当前排序不一致，请从第一页重新开始', 'after');
    }
    where.push(`(${fieldSql}, id) ${dir === 'ASC' ? '>' : '<'} (?, ?)`);
    baseParams.push(cursor.k, cursor.id);
  }

  const rows = all(
    `SELECT * FROM products ${where.length ? `WHERE ${where.join(' AND ')}` : ''}
      ORDER BY ${fieldSql} ${dir}, id ${dir} LIMIT ?`,
    [...baseParams, first + 1],
  );

  return buildConnection({
    items: rows,
    first,
    cursorOf: (row) => encodeCursor({
      t: 'ProductPage', f: orderBy.field, d: dir, k: keyOf(row), id: row.id,
    }),
    nodeOf: toProduct,
    totalCount,
    hasPreviousPage: Boolean(args.after),
  });
}
```

关键细节：

- 查询 `first + 1` 条，用来判断 `hasNextPage`，不额外查一次；
- `totalCount` 是独立查询，过滤条件不包括游标；
- 游标校验排序字段和方向，防止「换了排序还用旧书签」；
- SQL 里的 `fieldSql` 和 `dir` 来自白名单/枚举，不来自原始字符串；
- `first` 有上限（文章 9 会看到默认 100 的硬限制）。

## totalCount 与性能

`totalCount` 很方便，但它是一次 `COUNT(*)`。在千万级表上：

- 带复杂 `WHERE` 的 count 可能比取一页数据还慢；
- count 和列表查询不在同一个快照里，数字可能比实际列表多/少；
- 翻页时每次都 count，是重复劳动。

常见取舍：

| 方案 | 适用 |
|------|------|
| 每次 `COUNT(*)` | 小表、后台管理、数据量可控 |
| 只返回 `hasNextPage` | Feed、搜索、无限滚动 |
| 近似计数 | 产品只需要「约 1 万条」 |
| 缓存 count | 列表过滤组合有限、可接受短暂过期 |
| 单独 count 接口 | 计数和列表解耦，按需调用 |

本系列为了教学保留 `totalCount`，但真实 API 应该按场景选择，不要默认所有连接都带精确总数。

## 本篇小结

- Offset 分页在插入/删除时会漂移，适合后台表格和「跳到第 N 页」，不适合无限滚动。
- Cursor 分页用「排序键 + id」定位，避免重复；新数据出现在游标之前时，当前序列不强行合并。
- Connection 是社区通用结构：`edges/node/cursor/pageInfo/totalCount`，不是 GraphQL 规范强制，但生态支持最好。
- 游标是不透明的位置参数，不是签名、不是权限；排序字段和方向要写进游标并校验。
- 过滤和排序用 enum + 输入对象，SQL 端再做 allowlist + 参数化。
- `totalCount` 是额外查询，小表可用，大表要按场景降级或缓存。

下一篇进入执行引擎：[（六）执行引擎：resolver 怎样把一张图端上桌](06-execution-engine.md)。
