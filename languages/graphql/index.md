# GraphQL 系列：从一个端点到一张数据图

> 基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 12 篇，从 SDL、查询、Mutation 讲到执行引擎、DataLoader、订阅、安全、缓存与 Schema 演进；所有示例在本地 SQLite 实验库实跑。

- 配套数据集：[dataset.md](dataset.md)（电商库 `shop`，五张业务表加两张辅助表，约 4300 行）
- 适用版本：GraphQL 规范 September 2026 Edition（2026-11-12 发布）；GraphQL over HTTP September 2026 Edition
- 运行环境：Node.js 22.22.2、graphql-js 17.1.0、GraphQL Yoga 6.2.0、better-sqlite3 13.2.0

## 目录

- [系列说明](#系列说明)
- [系列文章](#系列文章)
- [适合谁](#适合谁)
- [学习路径](#学习路径)
- [运行环境](#运行环境)
- [三个约定](#三个约定)
- [与已有文章的关系](#与已有文章的关系)

## 系列说明

这个系列不按 `type / query / mutation / subscription` 的语法目录平铺，也不是 GraphQL 服务端框架的使用手册。它想回答四个问题：

1. **Schema 怎么设计**：类型、可空性、输入对象、接口、联合、分页连接，为什么这样定；
2. **查询怎么执行**：解析、验证、字段收集、resolver、并行与串行、错误如何沿着非空字段向上冒泡；
3. **工程上怎么不踩坑**：N+1、DataLoader、订阅、深度/别名攻击、HTTP 缓存、代码生成；
4. **Schema 怎么演进**：GraphQL 没有 v2，字段只能加和弃用，破坏性变更怎么在 CI 里拦住。

每条结论尽量落到可复现的实验上：同一份 SQLite 数据、真实的 HTTP 响应、真实的 SQL 日志和 `EXPLAIN` 之外的执行日志。规范更新到 2026 年 11 月发布的 September 2026 Edition，包括空 selection set、`@oneOf` 与「指令也可以被弃用」这些新变化。

## 系列文章

### 第一部分：语言与类型系统

- [（一）GraphQL 与「一个端点」：把套餐换成单点](01-graphql-and-one-endpoint.md) — 2026-12-14
  - REST 的 over/under-fetching、GraphQL 的三件事、第一个 Yoga 服务、一条查询取回整张订单图；GraphQL 不是银弹。
- [（二）Schema 与类型系统：先签菜单，再开厨房](02-schema-and-type-system.md) — 2026-12-14
  - SDL 六种构件、可空性、接口与联合、`@oneOf`、指令的弃用、introspection；schema-first 与 code-first 的取舍。
- [（三）查询语言：一张点菜单的写法](03-query-language.md) — 2026-12-14
  - operation、selection set、变量、别名、片段、`@include`/`@skip`、多 operation 与 `operationName`、空 selection set。
- [（四）Mutation 与错误：失败也是返回的一部分](04-mutations-and-errors.md) — 2026-12-14
  - Mutation 串行语义、Input/Payload 模式、`userErrors`、非空字段冒泡、错误路径；GraphQL over HTTP 的状态码。
- [（五）分页、过滤与排序：Cursor 是书签，不是页码](05-pagination-filtering-sorting.md) — 2026-12-14
  - Offset 漂移、Relay Connection、稳定游标、keyset SQL、过滤/排序输入设计、`totalCount` 的代价。

### 第二部分：执行与实时

- [（六）执行引擎：resolver 怎样把一张图端上桌](06-execution-engine.md) — 2026-12-14
  - Resolver 签名、默认解析、字段收集、query 并行与 mutation 串行、非空错误传播；用日志看执行顺序。
- [（七）N+1 与 DataLoader：别让服务员跑二十趟](07-n-plus-one-and-dataloader.md) — 2026-12-14
  - 复现 27 次 SQL 的 N+1、按请求批处理、DataLoader 的批函数与缓存、5 次 SQL 的前后对比、替代方案。
- [（八）订阅与实时：从请求-响应到事件流](08-subscriptions-and-realtime.md) — 2026-12-14
  - Subscription 的 schema 与执行、Yoga 的 SSE、`createPubSub`、SSE 与 WebSocket 的取舍、多实例与重连。

### 第三部分：工程实践

- [（九）安全与成本：开放式菜单也要有护栏](09-security-and-cost-control.md) — 2026-12-14
  - Introspection、深度限制、别名炸弹、查询成本、分页上限、请求体大小、认证授权与限流；真实 400/413 响应。
- [（十）缓存与性能：一个 POST 端点的缓存难题](10-caching-and-performance.md) — 2026-12-14
  - GET + CDN、`application/graphql-response+json`、ETag/304、数据版本、客户端规范化缓存、`@defer` 的现状。
- [（十一）客户端与代码生成：把菜单打印成类型](11-client-and-codegen.md) — 2026-12-14
  - GraphQL Code Generator 8、TypedDocumentNode、片段掩码、TypeScript 7 端到端类型检查、规范化缓存的边界。
- [（十二）Schema 演进与测试：餐厅不能停业装修](12-schema-evolution-and-testing.md) — 2026-12-14
  - 加字段、弃用与删除、GraphQL Inspector 破坏性检测、schema 快照与 operation 测试、可观测性与发布清单。

## 适合谁

- 会写 REST API，但被「一个页面调五个接口」和「字段多拿少拿」困扰，想理解 GraphQL 的取舍；
- 用过 GraphQL，但说不清 resolver 为什么会被调用、非空字段报错为什么把整块数据变成 `null`；
- 正在设计 GraphQL schema，想知道分页、输入对象、错误和空值到底怎么定；
- 被 N+1、DataLoader、introspection 关闭、query depth 限制这些词绕晕，想要一份能跑的实验；
- 想把 GraphQL 接到 TypeScript 前端，并在 CI 里拦住破坏性 schema 变更。

不假设读者做过 GraphQL 服务端。所有实验都在本地 Node.js + SQLite 里完成，不碰生产库。

## 学习路径

三条路线，按需要选：

| 路线 | 篇目 | 目标 |
|------|------|------|
| 语言线 | 01 → 02 → 03 → 04 → 05 | 把 schema 和查询写对、写清楚 |
| 执行线 | 01 → 06 → 07 → 08 | 看懂 resolver、N+1、批量与事件流 |
| 工程线 | 01 → 02 → 09 → 10 → 11 → 12 | 能上线：安全、缓存、类型、演进与测试 |

时间紧的话，最少读 **03、04、06、07、09** 五篇：查询语法、Mutation/错误、执行、N+1、安全，覆盖日常 80% 的困惑。要做客户端再加 **11**，要长期维护 schema 再加 **12**。

## 运行环境

本系列基于 **Node.js 22.22.2（LTS）**、**graphql-js 17.1.0**、**GraphQL Yoga 6.2.0**、**better-sqlite3 13.2.0**。Node 22 是当前机器上的 LTS；graphql-js 17 声明支持 Node 22/24/26，Yoga 6 要求 Node >= 22.15。实验目录：

```bash
mkdir graphql-lab && cd graphql-lab
npm init -y
npm pkg set type=module
npm install graphql@17.1.0 graphql-yoga@6.2.0 @graphql-tools/schema@11.0.10 \
  better-sqlite3@13.2.0 dataloader@2.2.3 @envelop/core@6.0.2
```

然后按 [dataset.md](dataset.md) 建 `shop.db`、写 schema 和启动服务：

```bash
node src/seed.mjs --force
node src/server.mjs
# GraphQL Yoga ready on http://localhost:4000/graphql
```

浏览器打开 `http://localhost:4000/graphql` 是 GraphiQL；命令行用 `curl` 或系列里的 `scripts/query.mjs`。

版本说明：GraphQL 规范没有「GraphQL 4」这种编号，按发布日期分版（October 2021、September 2025、September 2026）。本系列用 **September 2026 Edition**；新特性在文中标注「2026 新增」，工具实现进度不同会单独说明。

## 三个约定

- **规范注记**：规范怎么写、当前工具怎么做，不一致时分开说。比如规范推荐部分成功用 `2xx`、错误用 `4xx/5xx`，而 Yoga 6.2 对 validation 错误返回 400、对带 `data` 的部分成功仍返回 200；文中给出实测。
- **真实输出**：HTTP 状态、响应 JSON、SQL 日志、resolver 日志都来自上面的实验环境，不手写；为了篇幅会截断长列表，并注明「截断」。
- **一个场景讲透**：每篇围绕一个中心问题，最多一两个例子；不堆语法清单，也不重复官方文档。

## 与已有文章的关系

- 已有速览 [GraphQL：让客户端决定要什么数据](../../tech/http/graphql-guide.md) 适合先看 10 分钟建立直觉；本系列把它展开成可运行的工程细节。
- 数据建模、索引、事务、N+1 的数据库侧原理在 [SQL 系列](../sql/index.md)；本系列的 DataLoader 篇只讲 GraphQL 的批量层，不重讲数据库索引。
- 客户端缓存和 React 组件写法会涉及 [React](../react/index.md)；第十一篇只写请求与类型生成，不搭建 UI。
- 未来要拆服务时再看 Federation；本系列第十二篇会讲单图演进，联邦图属于另一个量级的话题。

从第一篇开始：[（一）GraphQL 与「一个端点」：把套餐换成单点](01-graphql-and-one-endpoint.md)。
