# Schema 演进与测试：餐厅不能停业装修

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）、GraphQL Inspector 8.0.1。
> 系列：GraphQL 系列（12/12）。

## 目录

- [GraphQL 没有 v2](#graphql-没有-v2)
- [生活比喻：餐厅不能停业装修](#生活比喻餐厅不能停业装修)
- [演进规则](#演进规则)
- [弃用与删除](#弃用与删除)
- [GraphQL Inspector](#graphql-inspector)
- [契约测试](#契约测试)
- [可观测性](#可观测性)
- [发布流程](#发布流程)
- [生产清单](#生产清单)
- [本篇小结](#本篇小结)

## GraphQL 没有 v2

REST 可以用 `/v2/users` 把不兼容的改动隔离开；GraphQL 只有一个端点、一张 schema，客户端不会「切版本」：

- 客户端发的是它理解的字段；
- 服务端必须同时满足新旧客户端；
- 删一个字段，所有还在用它的人都断。

所以 GraphQL 的演进策略是 **additive first**：先加字段，让客户端迁移，标记旧字段 deprecated，观察使用情况，最后删除。**Schema 演进是一次长期的兼容性管理，不是一次发布**。

## 生活比喻：餐厅不能停业装修

餐厅每天营业，不能为了换菜单关门三个月：

- 新菜可以随时加（加字段）；
- 旧菜可以标「即将下架」，但先别从菜单撤掉（deprecate）；
- 老客人点旧菜，厨房还能做（兼容期）；
- 确认没人点了，再撤（删除）；
- 换菜系（改字段类型）风险最大，要提前通知、提供替代、甚至开新窗口。

GraphQL schema 就是那块每天要营业的菜单板。

## 演进规则

按风险从低到高：

| 变更 | 兼容性 | 说明 |
|------|--------|------|
| 新增 object 字段（可空） | 安全 | 老客户端不选就没影响 |
| 新增 object 字段（非空） | 有条件 | 老客户端不选没问题，但 resolver 必须永远有值 |
| 新增 type、enum 值、union 成员 | 通常安全 | 某些穷举 enum 的客户端可能受影响 |
| 新增可选参数 | 安全 | 默认值要合理 |
| 新增必填参数 | **破坏** | 老客户端不传参数会失败 |
| 删除字段/参数/枚举值 | **破坏** | 老客户端直接 validation 失败 |
| 改字段类型 | **破坏** | 如 `Float` → `String` |
| 可空 → 非空 | 通常兼容但危险 | 服务端要保证不再返回 null，客户端可能没处理 |
| 非空 → 可空 | **破坏** | 客户端假设非空，可能解引用 null |
| 删除 interface 的实现 | **破坏** | 依赖接口的片段失效 |
| 改参数类型 | **破坏** | 变量/字面量可能无法强制转换 |

几个容易被忽略的点：

- **新增 enum 值**：GraphQL 层面兼容，但客户端如果用 `switch` 穷举所有值，会进入 default 分支；严格说属于「行为变更」，不是 schema validation 能发现的。
- **新增必填参数**：即使只加在查询字段上，所有老查询也会失败；应该先加可空参数，再在服务端默认值里逐步切换。
- **可空 → 非空**：GraphQL Inspector 可能标成非破坏，因为「服务端承诺更多」；但客户端可能从来没处理过 null，服务端一旦出错，影响面更大。把它当破坏性变更管理更稳。
- **字段语义变化**：类型没变，但 `price` 从「含税」变成「不含税」，schema diff 看不出来；这类变更要靠文档、版本化字段名（`priceWithTax`）和客户端沟通。

## 弃用与删除

GraphQL 用 `@deprecated(reason: "...")` 标记字段、参数、枚举值、输入字段。实验里的 `User.phone`：

```graphql
phone: String @deprecated(reason: "手机号属于 PII，请改用 email 或站内信")
```

introspection 会暴露 `isDeprecated` 和 `deprecationReason`（文章 2 的实测）。生产流程：

1. **加替代字段**：`contactEmail` 或 `maskedPhone`；
2. **标记 deprecated**：写清楚替代方案和迁移截止时间；
3. **观察使用**：在 resolver 里对 deprecated 字段打点，统计调用方和量；
4. **通知客户端**：代码生成会把 deprecated 标记带进 IDE/CI 警告；
5. **等待窗口**：至少覆盖客户端发布周期（移动端可能数月）；
6. **删除**：在下一个破坏性窗口或大版本周期移除，并同步 schema diff。

不要「今天标记，明天删除」。deprecated 不是删除开关，是迁移公告。

如果字段涉及安全（密码、内部 token、真实手机号），不能按普通字段等迁移窗口：应该立刻限制权限或脱敏，再走弃用流程。**安全问题和兼容性问题分开处理**。

September 2026 还允许**指令定义本身被弃用**（文章 2 实测）。平台团队替换公共指令（如 `@auth` → `@requires`）时，可以给旧指令加 `@deprecated`，让代码生成和文档提示迁移。

## GraphQL Inspector

靠人眼审 schema diff 不可靠。GraphQL Inspector 可以做破坏性变更检测（终端输出去掉了 CLI 的 `[log]` 前缀，保留结果）：

```bash
$ npx graphql-inspector diff schema-v1.graphql schema-v2-breaking.graphql
Detected the following changes (5) between schemas:

✖  Enum value OrderStatus.CANCELLED was removed
✖  Object field Product.description was removed
✖  Field Product.price changed type from Float! to String!
✖  Argument Query.product(includeStock:) of type Boolean! was added
✔  Field Product.rating changed type from Float to Float!

Detected 4 breaking changes
```

退出码是 1。CI 里直接跑，就能让破坏性变更无法合并。

安全变更的示例：

```bash
$ npx graphql-inspector diff schema-v1.graphql schema-v2-safe.graphql
Detected the following changes (2) between schemas:

✔  Object field Query.serverTime was added
✔  Object field User.loyaltyTier was added

No breaking changes detected
```

退出码是 0。

几个实践建议：

- **把上一次发布的 schema 存成基线**（`schema-v1.graphql`），不要和「当前工作区」比；
- 每次 PR 都跑 diff，破坏性变更要显式批准，不要只看 CI 绿灯；
- 对「可空 → 非空」这类 Inspector 标为兼容但实际危险的变更，加团队规则；
- 对新增 enum 值，检查客户端是否有穷举逻辑；
- 把 diff 报告贴到 PR，让 reviewer 看到具体改了什么。

GraphQL Inspector 8.0.1 支持 GraphQL 17 schema，本系列实测版本可用。

## 契约测试

Schema diff 检查「接口形状」，operation 测试检查「行为」。实验用 Node 内置的 `node:test` + graphql-js 直接执行，不启动 HTTP：

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { createHash } from 'node:crypto';
import { graphql, printSchema, validateSchema } from 'graphql';
import { createContext } from '../src/resolvers.mjs';
import { schema } from '../src/schema.mjs';

test('schema 通过校验', () => {
  assert.equal(validateSchema(schema).length, 0);
});

test('schema 快照没有意外变化', () => {
  const hash = createHash('sha256').update(printSchema(schema)).digest('hex');
  assert.equal(hash, '27ea45ba9650c1c93170fd42ea3c95dcf0f93da5d2ccc1f89229025d0502b460');
});

test('ProductCard 查询返回声明的字段', async () => {
  const result = await graphql({
    schema,
    source: `query { product(id: "1") { name price rating } }`,
    contextValue: createContext(),
  });
  assert.equal(result.errors, undefined);
  assert.equal(result.data.product.name, '深入理解计算机系统');
  assert.equal(typeof result.data.product.price, 'number');
});

test('库存不足是 userErrors，不是崩溃', async () => {
  const result = await graphql({
    schema,
    source: `mutation {
      createOrder(input: {
        userId: "1"
        items: [{ productId: "9", quantity: 1 }]
        payment: { walletId: "wallet-demo" }
      }) {
        order { id }
        userErrors { code }
      }
    }`,
    contextValue: createContext(),
  });
  assert.equal(result.errors, undefined);
  assert.equal(result.data.createOrder.order, null);
  assert.equal(result.data.createOrder.userErrors[0].code, 'OUT_OF_STOCK');
});

test('坏 ID 返回 BAD_USER_INPUT', async () => {
  const result = await graphql({
    schema,
    source: '{ user(id: "abc") { name } }',
    contextValue: createContext(),
  });
  assert.equal(result.data.user, null);
  assert.equal(result.errors[0].extensions.code, 'BAD_USER_INPUT');
});
```

```bash
$ node --test --test-reporter=spec test/schema.test.mjs
✔ schema 通过校验 (2.065709ms)
✔ schema 快照没有意外变化 (1.199333ms)
✔ ProductCard 查询返回声明的字段 (6.376209ms)
✔ 库存不足是 userErrors，不是崩溃 (1.729ms)
✔ 坏 ID 返回 BAD_USER_INPUT (0.855333ms)
ℹ tests 5
ℹ suites 0
ℹ pass 5
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 314.01725
```

这几类测试分别覆盖：

- **schema 校验**：SDL 本身是否合法；
- **schema 快照**：类型/SDL 有没有意外变化；哈希变化说明「有人改了契约」，需要人工确认并更新期望值；
- **成功路径**：查询字段、类型、值；
- **业务错误路径**：`userErrors` 的结构和 code；
- **输入错误路径**：`BAD_USER_INPUT` 扩展码。

还可以补：

- **权限测试**：不同 context 用户访问同一字段，断言 `FORBIDDEN`；
- **分页测试**：cursor 往返、越界、排序切换；
- **订阅测试**：发布事件后，迭代器收到 payload；
- **性能契约**：SQL 次数上限、查询耗时上限（用计数器/模拟延迟，不要依赖 CI 机器速度）。

测试直接用 schema + resolver，不启 HTTP，速度快，也能精确控制 context。HTTP 层的行为（状态码、媒体类型、SSE）单独用集成测试覆盖。

## 可观测性

GraphQL 的日志不能只记「POST /graphql 200」。至少包含：

| 字段 | 用途 |
|------|------|
| `operationName` | 区分查询/Mutation，聚合慢操作 |
| 查询 hash | 不记录完整查询也能聚类；持久化查询的键 |
| 用户/租户 | 定位影响面 |
| 耗时 | P50/P95/P99，按 operation 维度 |
| `errors[].extensions.code` | 业务/系统错误分类 |
| 错误路径 | 哪个字段失败 |
| SQL 次数/耗时 | 识别 N+1（开发/采样环境） |
| 订阅连接数/事件数 | 实时容量 |

注意事项：

- **不要记录完整变量**：可能有手机号、地址、支付信息；
- **查询文本脱敏后再采样**：内联参数里的敏感值要处理；
- **错误日志记录完整堆栈，响应只给安全摘要**；
- **为 deprecated 字段打点**：想知道能不能删，先看还有没有调用；
- **使用 OpenTelemetry**：GraphQL 已有语义约定提案，trace 里带 operationName、query hash、resolver span；
- **采样**：高 QPS 下按 operation + 错误采样，不要全量存查询文本。

实验里的 `[sql]` 和 `[resolver]` 日志是开发观察工具，不要在生产全量打开。生产应使用结构化日志 + metrics + tracing。

## 发布流程

```mermaid
flowchart LR
    A["修改 SDL"] --> B["GraphQL Inspector diff"]
    B -->|"breaking"| C["改方案或开迁移窗口"]
    B -->|"safe"| D["codegen --check"]
    D --> E["contract tests + tsc"]
    E --> F["灰度发布"]
    F --> G["监控错误率/延迟/deprecated 调用"]
    G --> H["观察期后删除旧字段"]
    C --> A
```

一个可执行的发布顺序：

1. **本地**：改 SDL + resolver + operations；跑 `graphql-inspector diff`；
2. **CI**：`graphql-codegen --check`、`tsc --noEmit`、operation 测试、schema 快照；
3. **灰度**：先让一小部分客户端/流量用新字段；监控错误和延迟；
4. **扩大**：确认 deprecated 字段调用量下降；通知剩余客户端；
5. **删除**：在约定窗口移除旧字段，再次 diff + 测试 + 灰度；
6. **回滚**：保留旧 schema 兼容期或 feature flag，出问题能切回。

移动端是最大的变量：用户可能几个月不更新 App。删除字段前至少覆盖一个完整的移动端发布周期，或者保留一个「兼容层」映射旧字段到新字段。

## 生产清单

| 项 | 检查 |
|----|------|
| Schema 基线 | 上次发布的 SDL 已入库，diff 有基线 |
| 破坏性检测 | CI 跑 GraphQL Inspector，退出码为 1 时阻塞合并 |
| 代码生成 | `graphql-codegen --check` 通过，生成物和 operations 同源 |
| 类型检查 | `tsc --noEmit` 通过 |
| 契约测试 | 成功/业务错误/输入错误/权限/分页/订阅至少各一条 |
| 弃用 | 替代字段先上，`@deprecated` 带 reason，打点观察 |
| 删除窗口 | 覆盖客户端发布周期，有通知和回滚方案 |
| 监控 | operationName、query hash、错误码、P95、SQL 次数 |
| 安全 | 深度/别名/分页/请求体限制，introspection 策略 |
| 缓存 | GET/ETag/CDN 策略，私有数据不进共享缓存 |
| 文档 | schema 描述、迁移指南、变更日志 |
| 回滚 | 旧字段/旧 resolver 可快速恢复，feature flag 可用 |

## 本篇小结

- GraphQL 没有 v2，schema 演进靠「先加、再弃用、最后删」；兼容期要覆盖客户端发布周期。
- 新增必填参数、删字段/枚举值、改类型、非空→可空都是破坏性变更；可空→非空虽然常被标为兼容，也要谨慎。
- GraphQL Inspector 做 schema diff，破坏性变更退出码 1，适合卡在 CI。
- Schema 快照 + operation 测试覆盖契约和行为；直接用 graphql-js 执行比启 HTTP 更快。
- 可观测性要记录 operationName、query hash、错误码和延迟，不记录敏感变量；deprecated 字段要有调用数据。
- 发布流程 = diff → codegen → 测试 → 灰度 → 监控 → 删除；移动端兼容窗口要留足。

---

这个系列到这里就完整了：从一条查询、schema、Mutation/错误、分页，到执行引擎、N+1、订阅、安全、缓存、客户端类型和演进。下一步可以展开的方向：

- **Federation**：把一张 schema 拆成多个服务，组合层怎么处理实体和查询计划；
- **订阅的多实例与可靠投递**：Redis Streams/Kafka、重放和补偿；
- **`@defer`/`@stream` 稳定后**：增量交付对客户端缓存和网关的影响；
- **持久化查询/trusted documents**：从开发流程到网关 allowlist 的完整落地。

回到系列首页：[GraphQL 系列：从一个端点到一张数据图](index.md)。
