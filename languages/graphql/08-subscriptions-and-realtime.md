# 订阅与实时：从请求-响应到事件流

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（8/12）。SSE 示例会修改订单 1199 的状态，实验后可用 `node src/seed.mjs --force` 重置。

## 目录

- [从请求-响应到事件流](#从请求-响应到事件流)
- [生活比喻：叫号屏与取餐号](#生活比喻叫号屏与取餐号)
- [Subscription 的 schema 与执行](#subscription-的-schema-与执行)
- [Yoga 的 SSE 实测](#yoga-的-sse-实测)
- [PubSub 和生命周期](#pubsub-和生命周期)
- [SSE 与 WebSocket 的取舍](#sse-与-websocket-的取舍)
- [多实例与重连](#多实例与重连)
- [什么时候不该用订阅](#什么时候不该用订阅)
- [本篇小结](#本篇小结)

## 从请求-响应到事件流

Query 和 Mutation 都是「客户端问一次，服务端答一次」。用户盯着订单页等发货，难道每秒轮询一次？

Subscription 提供第三条路：

```graphql
subscription WatchOrder {
  orderStatusChanged(orderId: "1199") {
    id
    status
    total
    createdAt
  }
}
```

客户端建立一条长连接，订阅某个订单的状态。订单从 `PENDING` 变成 `PAID`、再变成 `SHIPPED` 时，服务端主动推送两个事件。连接在客户端关闭或超时后才结束。

这改变的不只是 API 形状，还有运营模型：

- 连接是有状态的，服务端要管理生命周期；
- 推送可能丢失，客户端要能重连和补数据；
- 多实例部署时，事件要跨进程广播；
- 鉴权发生在订阅建立时，但连接可能持续很久。

**Subscription 不是「免费的 WebSocket」**，它是一套事件流契约。

## 生活比喻：叫号屏与取餐号

Query 像你去柜台问：「我的餐好了吗？」问一次答一次，你得多跑几趟。

Subscription 像取餐号：你拿到号码后坐在大厅，叫号屏在你那桌的订单变化时亮起来。你不用一直问，但前提是：

- 你能听见叫号（连接没断）；
- 屏幕和厨房共享同一套状态（多实例一致）；
- 错过叫号后还能去柜台补（重连/补偿查询）。

如果只是「偶尔看一眼」，问一次就够了；给每个用户都挂一块叫号屏，成本和复杂度都不一样。

订阅的事件流大致是这样：

```mermaid
sequenceDiagram
    participant C as Client
    participant Y as Yoga
    participant P as PubSub
    participant DB as SQLite

    C->>Y: subscription orderStatusChanged(1199)
    Y->>DB: 检查订单与权限
    Y->>P: subscribe(ORDER_STATUS_CHANGED:1199)
    Y-->>C: SSE 连接建立
    Note over C,P: 另一个请求触发 Mutation
    P-->>Y: 订单状态事件
    Y-->>C: event: next / data
    C->>Y: 断开连接
    Y->>P: unsubscribe
```

## Subscription 的 schema 与执行

Schema 里至少有一个 `Subscription` 类型：

```graphql
type Subscription {
  orderStatusChanged(orderId: ID!): Order!
}
```

规则和 Query/Mutation 不同：

1. 每个订阅 operation 的根 selection set **只能有一个字段**（经过片段展开后）；
2. 这个字段必须返回对象类型；
3. 根字段的 resolver 不是普通 `resolve`，而是一个返回 **AsyncIterable** 的 `subscribe` 函数；
4. 每个事件到达时，执行引擎用 `resolve`（或默认解析）把 payload 变成字段值。

实验的实现：

```js
const Subscription = {
  orderStatusChanged: {
    subscribe: (_parent, { orderId }) => {
      const id = parseId(orderId, 'orderId');
      if (!get('SELECT id FROM orders WHERE id = ?', [id])) {
        throw new GraphQLError('订单不存在', { extensions: { code: 'ORDER_NOT_FOUND' } });
      }
      return pubSub.subscribe(orderTopic(id));
    },
    resolve: (payload) => payload,
  },
};
```

`subscribe` 返回一个异步迭代器；Yoga 把它接到传输层（SSE 或 WebSocket）。`resolve` 收到的 `payload` 是发布者传进来的订单对象。

注意 `subscribe` 里先检查订单是否存在，这是最小的访问控制示例。真实系统还要检查「当前用户是否有权看这个订单」，而且要在订阅建立时检查一次；连接存活期间权限变化怎么办，需要业务决定（断开重连、定期重新鉴权，或者接受订阅期间权限不撤销的风险）。

## Yoga 的 SSE 实测

Yoga 6 默认支持 **GraphQL over SSE** 的 distinct connections 模式：一次订阅一条 HTTP 连接，事件用 Server-Sent Events 推送。

先建订阅（`curl -N` 不缓冲）：

```bash
$ curl -sN --max-time 4 -X POST http://localhost:4000/graphql \
  -H 'content-type: application/json' \
  -H 'accept: text/event-stream' \
  --data '{"query":"subscription { orderStatusChanged(orderId: \"1199\") { id status total } }"}'
```

另开一个终端，触发两次状态变化：

```graphql
mutation UpdateStatus($input: UpdateOrderStatusInput!) {
  updateOrderStatus(input: $input) {
    order { id status total createdAt }
    userErrors { field code message }
  }
}
```

```bash
$ node scripts/query.mjs queries/20-update-status.graphql variables/20-update-status.json
# 响应截断，只保留订单字段
HTTP 200 application/graphql-response+json; charset=utf-8  42.6ms
{
  "data": {
    "updateOrderStatus": {
      "order": { "id": "1199", "status": "PAID", "total": 1346.79, ... },
      "userErrors": []
    }
  }
}
```

再发一次 `PAID -> SHIPPED`：

```bash
$ node scripts/query.mjs queries/20-update-status.graphql variables/20-update-status-1199-shipped.json
HTTP 200 application/graphql-response+json; charset=utf-8  104.0ms
# 响应体省略，status 为 SHIPPED
```

订阅端收到：

```text
:

event: next
data: {"data":{"orderStatusChanged":{"id":"1199","status":"PAID","total":1346.79}}}

event: next
data: {"data":{"orderStatusChanged":{"id":"1199","status":"SHIPPED","total":1346.79}}}
```

逐行拆：

- 第一行 `:` 是 SSE 注释/心跳，客户端应忽略；
- `event: next` 是 GraphQL over SSE 的事件类型，表示一次执行结果；
- `data:` 后面是完整的 GraphQL 响应 JSON；
- 服务端没有发 `event: complete`，因为连接被 `curl --max-time` 主动断开了。

HTTP 响应头大致是：

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

SSE 走普通 HTTP，天然穿过大多数代理和 CDN，不需要 WebSocket 升级；代价是只能服务端→客户端单向推送，客户端要发消息只能另开 HTTP 请求。

## PubSub 和生命周期

Yoga 提供 `createPubSub`：

```js
import { createPubSub } from 'graphql-yoga';

export const pubSub = createPubSub();
export const orderTopic = (orderId) => `ORDER_STATUS_CHANGED:${orderId}`;
```

Mutation 里更新订单后发布：

```js
const result = tx(() => {
  // 查订单、校验状态转移、UPDATE orders、递增 data_version
  return { order: toOrder(get('SELECT * FROM orders WHERE id = ?', [orderId])) };
});

if (result.errors) return { order: null, userErrors: result.errors };

pubSub.publish(orderTopic(orderId), result.order);
return { order: result.order, userErrors: [] };
```

顺序很重要：**事务提交后再 publish**。如果在事务里 publish，订阅者可能在事务回滚前就收到「订单已支付」，随后数据库又回滚，事件就是假的。

pub/sub 的语义通常是 **at-most-once**：没有消费确认，订阅者掉线期间的事件会丢。如果需要可靠投递，要用消息队列（Kafka、NATS、RabbitMQ）或事件表 + 补偿查询，而不是只靠内存 PubSub。

生命周期：

1. 客户端建立订阅连接；
2. 服务端执行 `subscribe`，返回 AsyncIterable；
3. 每次 `publish(topic, payload)`，所有订阅该 topic 的迭代器收到数据；
4. 客户端断开或服务端调用 `iterator.return()`，迭代器结束；
5. 清理订阅关系，释放连接。

内存 PubSub 的订阅表在多实例部署下是各自独立的：用户连到实例 A，mutation 在实例 B 执行，A 的订阅者收不到事件。这时需要共享事件总线。Yoga 提供 Redis-backed EventTarget，也可以用 NATS/Kafka 自行接入。

## SSE 与 WebSocket 的取舍

| 维度 | SSE | WebSocket |
|------|-----|-----------|
| 方向 | 服务端→客户端 | 双向 |
| 协议 | 普通 HTTP | 独立升级协议 |
| 代理/CDN | 通常更友好 | 需要支持 upgrade |
| 自动重连 | 浏览器内置，支持 `Last-Event-ID` | 需要客户端实现 |
| 多路复用 | 每条订阅一个连接（distinct mode） | 一条连接多个 operation |
| 浏览器连接数 | 受同域 HTTP 连接数限制 | 通常不受同限制 |
| 适用 | 通知、状态推送、单向流 | 协作编辑、双向实时交互、高频消息 |

Yoga 默认的 SSE 是「一条订阅一条连接」。订阅多的时候可以装 `@graphql-yoga/plugin-graphql-sse` 使用单连接模式（`/graphql/stream`），或者换 WebSocket。

WebSocket 的协议常用 `graphql-ws`（`graphql-transport-ws`）。它支持一条连接上多个订阅、心跳和双向消息，但部署复杂度更高：反向代理要正确转发 upgrade、负载均衡要支持长连接、鉴权要在握手阶段完成。

选择建议：

- 只需要服务端推状态：SSE 足够，先上 SSE；
- 需要客户端在同一连接里发消息、或订阅数量很多：考虑 WebSocket；
- 只需要「偶尔刷新」：轮询更简单，别为了用 GraphQL 而上订阅。

## 多实例与重连

单实例实验里 PubSub 在内存中，多实例部署要解决两个问题：

### 事件广播

方案：

- **Redis Pub/Sub**：简单，适合中小规模；消息不持久化，实例掉线期间会丢；
- **Redis Streams / Kafka / NATS JetStream**：可持久化、可重放，复杂度更高；
- **数据库事件表 + 轮询**：不追求低延迟时可用，事务提交后写事件表，订阅端轮询或 CDC。

选型取决于「丢一个事件」的业务代价。订单状态推送丢了，用户刷新页面能看到；支付成功通知丢了，可能需要补偿任务。

### 重连与补偿

SSE 支持 `Last-Event-ID`，服务端可以据此重放事件；但本实验的 PubSub 不保存历史，重连后只能重新查询当前状态。生产方案通常组合：

1. 订阅建立时先查一次当前快照（`order` 最新状态）；
2. 记录事件 ID，断线重连带 `Last-Event-ID`；
3. 服务端从事件表/流里补发缺失事件；
4. 对于无法补发的场景，客户端收到 `resync` 信号后重新拉取查询。

这和第 5 篇的分页一样：**实时流不是数据库，最终一致性要靠查询兜底**。

## 什么时候不该用订阅

Subscription 很适合：

- 订单状态、物流轨迹、审批进度；
- 聊天/协作中的新消息；
- 长任务的阶段进度；
- 行情、监控指标（高频、单向）。

不适合：

- 一次性后台任务：用 job API + 轮询，或 webhook；
- 客户端偶尔需要最新数据：普通查询 + 轮询更简单；
- 需要严格「至少一次」或顺序保证：用消息队列 + 业务幂等，GraphQL 订阅只是传输层；
- 大量短生命周期订阅：每条连接都占资源，连接数会先于 QPS 成为瓶颈。

还有一点常被忽略：**订阅的鉴权发生在建立时**。如果用户权限在连接期间被撤销，长连接可能继续收到数据。高安全场景需要定期重新鉴权、服务端主动断开，或者把敏感字段放到单独的短连接订阅里。

## 本篇小结

- Subscription 用一个根字段返回事件流；`subscribe` 返回 AsyncIterable，`resolve` 处理每个事件。
- Yoga 默认用 SSE 推订阅，普通 HTTP、自动重连友好；WebSocket 适合双向和多路复用。
- PubSub 要在事务提交后发布；内存 PubSub 只适合单实例，多实例要 Redis/NATS/Kafka。
- 订阅是 at-most-once，断线会丢事件；重连要结合快照查询、事件 ID 和补偿。
- 鉴权在订阅建立时做，长连接期间权限变化要单独设计。
- 不是所有实时需求都要订阅；轮询、webhook、job API 往往更简单。

下一篇进入工程实践：[（九）安全与成本：开放式菜单也要有护栏](09-security-and-cost-control.md)。
