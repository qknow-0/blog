# 缓存与性能：一个 POST 端点的缓存难题

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（10/12）。示例启用 `CACHE_MODE=1`；会修改订单 1199，实验后可用 `node src/seed.mjs --force` 重置。

## 目录

- [一个 POST 端点为什么难缓存](#一个-post-端点为什么难缓存)
- [生活比喻：菜单板与版本号](#生活比喻菜单板与版本号)
- [HTTP 缓存与 GET](#http-缓存与-get)
- [ETag 与 304](#etag-与-304)
- [数据版本从哪来](#数据版本从哪来)
- [客户端缓存](#客户端缓存)
- [执行层优化](#执行层优化)
- [defer 与 stream 的现状](#defer-与-stream-的现状)
- [缓存清单](#缓存清单)
- [本篇小结](#本篇小结)

## 一个 POST 端点为什么难缓存

REST 的 `GET /products/1` 可以直接被浏览器、CDN、反向代理缓存：URL 是键，响应体是值，HTTP 头里写 `Cache-Control`、`ETag` 就行。

GraphQL 的默认姿势是 `POST /graphql`，请求体里包含查询和变量。HTTP 缓存按 URL 取键，**默认不会读 POST body**，所以：

- CDN 看到的只是「同一个 URL」，无法区分不同查询；
- 变量不同，响应不同，URL 却一样；
- 鉴权头不同，响应也不同，不能公开缓存；
- Mutation 绝对不能缓存。

这不代表 GraphQL 不能缓存，而是**要先把「查询」变成 HTTP 可识别的键**。常见做法：

1. Query 用 GET，查询和变量放进 URL；
2. 用 `application/graphql-response+json` 明确响应类型；
3. 用 ETag/Last-Modified 做条件请求；
4. 私有数据加 `private`/`no-store`，不要进公共 CDN；
5. 客户端再做一层规范化缓存（normalized cache）。

## 生活比喻：菜单板与版本号

把 API 想成餐厅门口的菜单板：

- **CDN** 是印了很多份菜单的印刷厂，按「哪天、哪版」缓存；
- **ETag** 是菜单版号，客人问「还是第 1 版吗」，是就不用重新拿；
- **数据版本** 是厨房换菜时把版号加一，印刷厂知道要重印；
- **客户端缓存** 是客人桌上的那份菜单，服务员改价时得想办法通知他。

菜单板不是「一份菜一个 URL」，而是「一张板 + 一个版号」。GraphQL 的 GET + ETag 就是在做这件事。

缓存可以分三层看：

```mermaid
flowchart LR
    B["浏览器<br/>客户端缓存"] -->|"GET + If-None-Match"| CDN["CDN / 反向代理"]
    CDN -->|"未命中"| Y["Yoga"]
    Y --> R["resolver<br/>DataLoader"]
    R --> DB[("SQLite")]
    Y -->|"ETag + Cache-Control"| CDN
    CDN -->|"200 / 304"| B
```

## HTTP 缓存与 GET

GraphQL over HTTP 规范允许 Query 走 GET：

```text
GET /graphql?query=...&variables=...&operationName=...
```

实验里的 GET 查询：

```bash
$ curl -s -D - -o /tmp/body -G http://localhost:4000/graphql \
  --data-urlencode query@queries/35-orders-cache.graphql \
  -H 'accept: application/graphql-response+json'
```

响应：

```text
HTTP/1.1 200 OK
Content-Type: application/graphql-response+json; charset=utf-8
ETag: "v1-1j3pCePI3qVgMNDDpalg27"
Cache-Control: public, max-age=60, stale-while-revalidate=30
Vary: Accept
content-length: 198
...
```

```json
{"data":{"orders":{"edges":[{"node":{"id":"1200","status":"PAID","total":219.54}},{"node":{"id":"1199","status":"PENDING","total":1346.79}},{"node":{"id":"1198","status":"PAID","total":1503.18}}]}}}
```

GET 的注意点：

- **只有 Query 可以走 GET**。Mutation 用 GET 会被 405 拒绝（文章 4 实测），因为 GET 应该是安全、幂等的；
- 查询和变量都进了 URL，URL 会变长，也会进入日志。不要把敏感变量放进 GET；
- 不同客户端库对 GET 的支持程度不同，Apollo/urql 有各自策略；很多 GraphQL 客户端默认仍用 POST；
- CDN/反向代理要按完整 URL（含 query/variables）做缓存键；
- 带用户身份的查询要用 `Cache-Control: private`，不能进共享缓存。

GraphQL over HTTP 规范把 GET 作为一等公民，但许多现有网关仍只接受 POST。上线前要确认代理、WAF、CDN 都支持。

## ETag 与 304

实验的缓存插件只处理 GET，用「查询参数 + Accept + 数据版本」算 ETag：

```js
import { createHash } from 'node:crypto';
import { dataVersion } from './db.mjs';

const CACHE_CONTROL = 'public, max-age=60, stale-while-revalidate=30';

function etagFor(request, version) {
  const params = [...new URL(request.url).searchParams.entries()]
    .sort(([a], [b]) => a.localeCompare(b));
  const accept = request.headers.get('accept') ?? '';
  const hash = createHash('sha256')
    .update(JSON.stringify({ params, accept, version }))
    .digest('base64url')
    .slice(0, 22);
  return `"v${version}-${hash}"`;
}

export function cachePlugin() {
  return {
    onRequestParse({ request, endResponse }) {
      if (process.env.CACHE_MODE !== '1' || request.method !== 'GET') return;
      const etag = etagFor(request, dataVersion());
      if (request.headers.get('if-none-match') === etag) {
        endResponse(new Response(null, {
          status: 304,
          headers: { ETag: etag, 'Cache-Control': CACHE_CONTROL, Vary: 'Accept' },
        }));
      }
    },

    onExecutionResult({ request, result, setResult }) {
      if (process.env.CACHE_MODE !== '1' || request.method !== 'GET') return;
      if (!result || typeof result[Symbol.asyncIterator] === 'function') return;
      const etag = etagFor(request, dataVersion());
      setResult({
        ...result,
        extensions: {
          ...(result.extensions ?? {}),
          http: {
            ...(result.extensions?.http ?? {}),
            headers: {
              ...(result.extensions?.http?.headers ?? {}),
              ETag: etag,
              'Cache-Control': CACHE_CONTROL,
              Vary: 'Accept',
            },
          },
        },
      });
    },
  };
}
```

客户端带 `If-None-Match` 再请求：

```bash
$ curl -s -D - -o /dev/null -G http://localhost:4000/graphql \
  --data-urlencode query@queries/35-orders-cache.graphql \
  -H 'accept: application/graphql-response+json' \
  -H 'if-none-match: "v1-1j3pCePI3qVgMNDDpalg27"'
```

```text
HTTP/1.1 304 
cache-control: public, max-age=60, stale-while-revalidate=30
etag: "v1-1j3pCePI3qVgMNDDpalg27"
vary: Accept
...
```

304 没有响应体，`-o /dev/null` 的 body 字节数为 0。浏览器/CDN 会用本地缓存的内容，节省带宽和序列化。

### 为什么 ETag 里要有数据版本

如果 ETag 只由查询文本算，数据变了但查询没变，客户端会一直拿旧数据。实验的 `meta.data_version` 在每次写入时递增：

```js
export function bumpDataVersion() {
  run("UPDATE meta SET value = CAST(CAST(value AS INTEGER) + 1 AS TEXT) WHERE key = 'data_version'");
}
```

更新订单 1199（响应截断，只保留订单字段）：

```bash
$ node scripts/query.mjs queries/20-update-status.graphql variables/20-update-status.json
HTTP 200 application/graphql-response+json; charset=utf-8  49.6ms
{
  "data": {
    "updateOrderStatus": {
      "order": { "id": "1199", "status": "PAID", "total": 1346.79, ... },
      "userErrors": []
    }
  }
}
```

用旧 ETag 再请求：

```bash
$ curl -s -D - -o /tmp/body -G http://localhost:4000/graphql \
  --data-urlencode query@queries/35-orders-cache.graphql \
  -H 'accept: application/graphql-response+json' \
  -H 'if-none-match: "v1-1j3pCePI3qVgMNDDpalg27"'
```

```text
HTTP/1.1 200 OK
Content-Type: application/graphql-response+json; charset=utf-8
ETag: "v2-7InRPGlkmu3Bu0E6QGbp2k"
Cache-Control: public, max-age=60, stale-while-revalidate=30
Vary: Accept
...
```

```json
{"data":{"orders":{"edges":[{"node":{"id":"1200","status":"PAID","total":219.54}},{"node":{"id":"1199","status":"PAID","total":1346.79}},{"node":{"id":"1198","status":"PAID","total":1503.18}}]}}}
```

订单 1199 的状态从 `PENDING` 变成了 `PAID`，ETag 从 `v1` 变成 `v2`。再用新 ETag 请求，又得到 304。这就是「版本号驱动失效」：比「每个实体单独失效」简单，但会**保守地让所有 GET 查询失效**——哪怕这次写入和某个查询无关。

## 数据版本从哪来

实验用一张 `meta` 表存全局版本：

```sql
CREATE TABLE meta (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);
INSERT INTO meta (key, value) VALUES ('data_version', '1');
```

写入事务里递增：

```js
function createOrderResolver() {
  return tx(() => {
    // ... 校验、INSERT、UPDATE
    bumpDataVersion();
    return { orderId, reused: false };
  });
}
```

几种失效粒度的对比：

| 粒度 | 实现 | 优点 | 缺点 |
|------|------|------|------|
| 全局版本 | 一个计数器，所有写递增 | 简单、不会漏 | 所有查询一起失效，命中率低 |
| 按实体 | 每行/每类一个版本 | 精准 | 关系查询难追踪 |
| 按结果 | 对响应体算 hash | 精准 | 需要先执行查询，失去缓存意义 |
| TTL 优先 | 不主动失效，靠短 TTL | 简单 | 有一段时间的旧数据 |

生产环境通常组合：

- 列表/详情用短 `max-age` + 实体版本；
- 用户私有数据用 `private`，并由客户端缓存主导；
- 写操作通过 WebSocket/SSE 或者 mutation 返回值更新客户端缓存；
- 对一致性要求高的场景直接 `no-store`，不要硬缓存。

多实例部署时，`meta.data_version` 必须共享（放数据库/Redis），或者每个实例独立版本但接受不一致。全局版本会让缓存命中率下降，跨实例的失效策略要按业务权衡。

## 客户端缓存

HTTP 缓存是「整段响应」，客户端缓存更细：按实体和字段存储。

Apollo Client、urql 等客户端有规范化缓存（normalized cache）：

- 用 `__typename + id` 作为实体键；
- 查询结果被拆成实体，多个查询共享；
- mutation 可以更新/失效指定实体，而不必重新拉整页；
- fragment 掩码让组件只读自己声明的字段（第 11 篇）。

规范化缓存的坑：

- **不同查询的同一实体字段可能冲突**，要定义 merge 策略；
- **分页连接的缓存**要按参数（`first/after/filter`）区分；
- **mutation 后要手动更新/失效**，否则页面显示旧数据；
- **服务端字段可能按权限裁剪**，同一实体对不同用户的内容不同，不能共享缓存键；
- **缓存不是数据库**，刷新/重连后仍需服务端数据。

HTTP 缓存和客户端缓存不是二选一：CDN 缓存公共查询，客户端缓存实体和交互状态，服务端 DataLoader 批量取数。三层各管一段。

## 执行层优化

GraphQL 的性能问题通常不是「解析慢」，而是：

1. **N+1**：第 7 篇用 DataLoader 解决；
2. **过度取数**：客户端要 3 个字段，resolver 查了 30 列；用 `SELECT` 指定列、只 join 需要的表；
3. **大列表**：`first` 上限 + 游标分页；
4. **重复计算**：评分聚合、价格计算等可以缓存/物化；
5. **总数字段**：`totalCount` 在大表上很贵，按需返回；
6. **序列化**：超大 JSON 的序列化和传输也是成本，分页/裁剪字段同样重要。

一个查询的「成本」不仅看深度，还要看列表规模。第 9 篇的成本护栏和这里的执行优化是互补的：护栏防攻击，优化提性能。

## defer 与 stream 的现状

GraphQL 的 `@defer`/`@stream` 可以让响应分批到达：快的字段先返回，慢的字段稍后补。对「首屏快、局部慢」的详情页很有吸引力。

但截至本文写作（2026-12）：

- **核心规范 September 2026 Edition 没有包含**增量交付；
- 增量交付提案（RFC #1110）处于 **RFC 2 / Draft** 阶段，`@stream` 还在补充；
- graphql-js 17 提供实验性的 `GraphQLDeferDirective`、`GraphQLStreamDirective` 和 `experimentalExecuteIncrementally()`，默认不启用；
- GraphQL Yoga 通过 `@graphql-yoga/plugin-defer-stream` 提供实验支持，响应是 `multipart/mixed`。

这意味着：

- 不要把它当成稳定特性写进核心客户端；
- 需要评估多段响应的代理/CDN 支持、客户端解析、错误处理；
- 实验性 API 可能变，生产使用要锁版本并做回退方案。

在稳定版本出来前，优先用分页、字段裁剪、客户端并行请求解决「首屏慢」；`@defer` 是未来的优化手段，不是现在的默认答案。

## 缓存清单

1. **Query 用 GET**，Mutation 不用；确认代理/WAF/CDN 支持。
2. **公共数据**：`Cache-Control: public` + ETag + `Vary: Accept`。
3. **私有数据**：`private` 或 `no-store`；不要把带用户身份的响应放进共享缓存。
4. **ETag 包含数据版本**；接受全局失效的保守性，或设计实体级版本。
5. **304 响应不能有 body**；条件请求要能正确命中。
6. **客户端缓存按实体**；mutation 后更新/失效，不要假设缓存自动一致。
7. **DataLoader 按请求**；不要把请求级缓存做成全局。
8. **分页有上限**；`totalCount` 按需，不要默认返回。
9. **持久化查询/APQ** 可以减小请求体并限制任意查询；和 CDN 缓存分开设计。
10. **`@defer`/`@stream` 仍实验**；评估基础设施后再上。

## 本篇小结

- GraphQL 默认 POST 让 HTTP 缓存失效；Query 走 GET、使用 `application/graphql-response+json` 才能进入 CDN/条件请求体系。
- ETag 要包含「查询 + 变量 + Accept + 数据版本」；实验里 v1→304→写→v2→304，订单状态变化能被客户端感知。
- 全局数据版本简单但保守；生产可按实体/结果/TTL 组合。
- 客户端规范化缓存按实体共享，但 mutation 后要显式更新，权限裁剪的数据不能共享缓存键。
- 执行层优化（DataLoader、字段裁剪、分页、聚合缓存）和 HTTP 缓存是互补的。
- `@defer`/`@stream` 仍是 RFC 2 草案 + 实验实现，不是 September 2026 核心规范的一部分。

下一篇写客户端：[（十一）客户端与代码生成：把菜单打印成类型](11-client-and-codegen.md)。
