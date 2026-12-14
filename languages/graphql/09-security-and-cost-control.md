# 安全与成本：开放式菜单也要有护栏

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）。
> 系列：GraphQL 系列（9/12）。安全规则通过环境变量 `SECURE_MODE=1` 启用。

## 目录

- [一个端点就是一张攻击面](#一个端点就是一张攻击面)
- [生活比喻：开放式厨房也要有护栏](#生活比喻开放式厨房也要有护栏)
- [深度限制](#深度限制)
- [别名与查询成本](#别名与查询成本)
- [关闭 introspection](#关闭-introspection)
- [分页上限与请求体](#分页上限与请求体)
- [认证与授权在 resolver](#认证与授权在-resolver)
- [限流、超时与持久化查询](#限流超时与持久化查询)
- [上线清单](#上线清单)
- [本篇小结](#本篇小结)

## 一个端点就是一张攻击面

REST 里，每个 URL 是一个相对独立的入口：`GET /users/:id` 可以单独限流、鉴权、加缓存。GraphQL 把入口收敛成 `POST /graphql`，**所有查询和写入共享同一个路径、同一个解析器、同一套中间件**。

这带来一个直接后果：攻击者不需要找「哪个接口有漏洞」，只需要构造一个「形状很坏」的查询：

```graphql
query {
  a1: expensiveField
  a2: expensiveField
  ...
  a500: expensiveField
}
```

或者在深度上做文章：

```graphql
query {
  user(id: "1") {
    orders {
      user {
        orders {
          user {
            orders { ... }
          }
        }
      }
    }
  }
}
```

GraphQL 语言本身不限制查询的大小、深度、别名数量或列表参数。这些限制必须由服务端施加。**灵活是 GraphQL 的优点，也是攻击面**。

## 生活比喻：开放式厨房也要有护栏

开放式厨房让客人看到做菜过程，体验好，但你不能让客人自己进后厨翻冰箱。

- **菜单**（schema）可以公开，但**食材**（数据）要按客人身份给；
- 客人可以点很多菜，但**每桌有上限**（深度、别名、分页）；
- **试吃**（introspection）在开发时欢迎，营业时收起来；
- 后厨有**出餐时间**（超时）和**排队规则**（限流）。

护栏不是把 GraphQL 关掉，而是让它在可控范围内工作。

## 深度限制

先看一个攻击面的清单：

```mermaid
mindmap
  root((GraphQL 攻击面))
    查询形状
      深度嵌套
      别名放大
      片段循环/膨胀
      超大分页
    信息泄露
      introspection
      字段建议
      错误堆栈
    资源消耗
      昂贵过滤
      N+1
      批量请求
      超大请求体
    认证授权
      字段级权限
      对象级权限
      订阅长连接
```

深度限制的规则可以自己写。实验的实现会展开 fragment，统计每个字段的层级：

```js
function fragmentsOf(context) {
  const map = new Map();
  for (const definition of context.getDocument().definitions) {
    if (definition.kind === 'FragmentDefinition') {
      map.set(definition.name.value, definition);
    }
  }
  return map;
}

function walkSelectionSet(selectionSet, depth, fragments, onField, stack = new Set()) {
  for (const selection of selectionSet.selections) {
    if (selection.kind === 'Field') {
      onField(selection, depth);
      if (selection.selectionSet) {
        walkSelectionSet(selection.selectionSet, depth + 1, fragments, onField, stack);
      }
    } else if (selection.kind === 'InlineFragment') {
      walkSelectionSet(selection.selectionSet, depth, fragments, onField, stack);
    } else if (selection.kind === 'FragmentSpread') {
      const name = selection.name.value;
      const fragment = fragments.get(name);
      if (!fragment || stack.has(name)) continue;
      stack.add(name);
      walkSelectionSet(fragment.selectionSet, depth, fragments, onField, stack);
      stack.delete(name);
    }
  }
}

export function maxDepthRule(maxDepth) {
  return (context) => ({
    OperationDefinition(operation) {
      const fragments = fragmentsOf(context);
      let reported = false;
      walkSelectionSet(operation.selectionSet, 1, fragments, (field, depth) => {
        if (reported || depth <= maxDepth) return;
        reported = true;
        context.reportError(new GraphQLError(
          `查询深度 ${depth} 超过上限 ${maxDepth}，请拆分查询`,
          { nodes: [field], extensions: { code: 'QUERY_TOO_DEEP', maxDepth } },
        ));
      });
    },
  });
}
```

在 Yoga 里通过 Envelop 的 `useValidationRule` 挂上：

```js
import { useValidationRule } from '@envelop/core';

const plugins = [
  useValidationRule(maxDepthRule(4)),
  useValidationRule(maxAliasesRule(20)),
  useValidationRule(noIntrospectionRule()),
];
```

启动安全模式：

```bash
$ SECURE_MODE=1 MAX_DEPTH=4 MAX_ALIASES=20 node src/server.mjs
GraphQL Yoga ready on http://localhost:4000/graphql
```

深查询（深度 5）：

```bash
$ node scripts/query.mjs queries/22-deep.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  41.0ms
{
  "errors": [
    {
      "message": "查询深度 5 超过上限 4，请拆分查询",
      "locations": [{ "line": 6, "column": 11 }],
      "extensions": {
        "code": "QUERY_TOO_DEEP",
        "maxDepth": 4
      }
    }
  ]
}
```

深度规则有几个工程细节：

- **必须展开 fragment**，否则攻击者把深层字段藏在片段里就能绕过；
- 片段可能循环，虽然 `NoFragmentCycles` 会先报错，遍历时仍要防死循环；
- `@skip`/`@include` 的动态条件在静态验证阶段无法确定，本规则按「最坏情况」计算；这会误伤一些合法查询，但安全优先；
- 深度不是成本，一个深度 3 的字段如果返回百万条，仍然很贵。

限制值怎么定？看业务查询的真实最大深度，再加一点余量。实验里 4 是刻意压低的演示值；真实项目可能是 10～15，取决于客户端嵌套程度。

## 别名与查询成本

别名让同一个字段在一张查询里执行多次：

```graphql
query AliasBomb {
  p01: product(id: "1") { name }
  p02: product(id: "2") { name }
  ...
  p22: product(id: "22") { name }
}
```

每个别名都是一次 resolver 调用。如果没有别名限制，攻击者可以用几百个别名放大开销。

实验的规则：

```js
export function maxAliasesRule(maxAliases) {
  return (context) => ({
    OperationDefinition(operation) {
      const fragments = fragmentsOf(context);
      let count = 0;
      let lastAlias = null;
      walkSelectionSet(operation.selectionSet, 1, fragments, (field) => {
        if (field.alias) {
          count++;
          lastAlias = field;
        }
      });
      if (count > maxAliases) {
        context.reportError(new GraphQLError(
          `查询包含 ${count} 个别名，超过上限 ${maxAliases}`,
          { nodes: lastAlias ? [lastAlias] : [operation], extensions: { code: 'TOO_MANY_ALIASES', maxAliases } },
        ));
      }
    },
  });
}
```

```bash
$ node scripts/query.mjs queries/23-alias-bomb.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  33.0ms
{
  "errors": [
    {
      "message": "查询包含 22 个别名，超过上限 20",
      "locations": [{ "line": 23, "column": 3 }],
      "extensions": {
        "code": "TOO_MANY_ALIASES",
        "maxAliases": 20
      }
    }
  ]
}
```

**别名数量只是一个代理指标**。真正该限制的是查询成本：

```text
cost = Σ(field 的基础成本 × 列表规模 × 嵌套层数)
```

列表规模很难在验证阶段准确知道，因为 `first` 可能是变量、过滤条件可能命中很多行。实践中的折中：

- 深度 + 别名 + 最大分页，挡住最粗糙的攻击；
- 对高价值字段做静态成本估算（比如 `reviews` 的 `first` 上限 50）；
- 在网关按用户/租户做预算和限流；
- 用持久化查询（trusted documents）只允许已登记的 operation，彻底消除任意查询。

不要把「深度 × 别名」当成完备的成本模型；它们只是第一层护栏。

## 关闭 introspection

开发期 introspection 是必须的：GraphiQL 补全、代码生成、schema diff 都靠它。生产环境是否关闭，是权衡：

- 关闭能减少 schema 泄露和字段探测；
- 但 schema 还可能通过客户端包、错误信息、文档泄露；
- 内部服务、开发者门户可能需要保留；
- 关闭后 GraphiQL 也不能用，调试要走日志或本地 schema。

实验的规则：

```js
export function noIntrospectionRule() {
  return (context) => ({
    OperationDefinition(operation) {
      const fragments = fragmentsOf(context);
      let reported = false;
      walkSelectionSet(operation.selectionSet, 1, fragments, (field) => {
        if (reported) return;
        if (field.name.value === '__schema' || field.name.value === '__type') {
          reported = true;
          context.reportError(new GraphQLError(
            '生产环境已关闭 introspection',
            { nodes: [field], extensions: { code: 'INTROSPECTION_DISABLED' } },
          ));
        }
      });
    },
  });
}
```

```bash
$ node scripts/query.mjs queries/19-introspection-oneof.graphql
HTTP 400 application/graphql-response+json; charset=utf-8  32.6ms
{
  "errors": [
    {
      "message": "生产环境已关闭 introspection",
      "locations": [{ "line": 2, "column": 3 }],
      "extensions": {
        "code": "INTROSPECTION_DISABLED"
      }
    }
  ]
}
```

注意：

- `__typename` 是元字段，不是 introspection 查询，不要把它一起禁掉；
- 只禁 `__schema`/`__type` 也可能被绕过（比如通过字段建议猜字段），但它提高了攻击成本；
- 关闭 introspection 不是权限控制；真正的数据访问控制必须在 resolver/数据层；
- GraphiQL 在安全模式下也关掉了，否则它自己会请求 introspection 失败。

生产环境可以用「schema 白名单 + 客户端打包时生成类型」来替代在线 introspection：客户端构建时用 schema 生成代码，运行时不需要查询 `__schema`。

## 分页上限与请求体

即使有深度和别名限制，一个大 `first` 仍可能拉爆内存和数据库：

```graphql
query BigFirst($first: Int!) {
  products(first: $first) {
    edges { node { id name } }
  }
}
```

变量 `first: 1000`：

```bash
$ node scripts/query.mjs queries/15-big-first.graphql variables/15-big-first.json
HTTP 200 application/graphql-response+json; charset=utf-8  35.6ms
{
  "errors": [
    {
      "message": "first 最大为 100，请使用分页游标继续读取",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["products"],
      "extensions": {
        "code": "BAD_USER_INPUT",
        "field": "first"
      }
    }
  ],
  "data": null
}
```

服务端的 `clampFirst` 统一处理：

```js
function clampFirst(value, { max = 100, fallback = 10, field = 'first' } = {}) {
  if (value == null) return fallback;
  if (!Number.isInteger(value) || value < 1) {
    throw badInput(`${field} 必须是大于 0 的整数`, field);
  }
  if (value > max) {
    throw badInput(`${field} 最大为 ${max}，请使用分页游标继续读取`, field);
  }
  return value;
}
```

请求体本身也要限制。Yoga 默认上限是 25MB；安全模式下实验把它降到 100KB：

```js
const yoga = createYoga({
  schema,
  maxRequestBodySize: secure ? 100_000 : undefined,
});
```

发送 110KB 的请求：

```bash
$ curl -s -i -X POST http://localhost:4000/graphql \
    -H 'content-type: application/json' \
    -H 'accept: application/graphql-response+json' \
    --data-binary @/tmp/big.json
HTTP/1.1 413 Payload Too Large
content-type: application/json; charset=utf-8
# 其余响应头截断
...
{"errors":[{"message":"Request body too large","extensions":{"http":{"status":413},"code":"REQUEST_ENTITY_TOO_LARGE"}}]}
```

这里返回的是 `application/json`，不是 `application/graphql-response+json`，因为请求还没进入 GraphQL 执行阶段，是传输层拒绝。客户端要能处理这种「非 GraphQL 格式」的错误。

分页和请求体限制要一起看：一个请求体很小、但 `first=1000000` 的查询，体积限制拦不住；一个请求体很大、但合法分页的查询，体积限制会误伤。两道限制各有职责。

## 认证与授权在 resolver

GraphQL schema 公开了字段，不等于公开了数据。**授权必须在 resolver/数据层做**：

```js
const Query = {
  me: (_parent, _args, ctx) => {
    if (!ctx.user) throw new GraphQLError('未登录', { extensions: { code: 'UNAUTHENTICATED' } });
    return loadUser(ctx, ctx.user.id);
  },

  order: (_parent, { id }, ctx) => {
    const order = get('SELECT * FROM orders WHERE id = ?', [parseId(id, 'id')]);
    if (!order) return null;
    if (order.user_id !== ctx.user?.id && !ctx.user?.isAdmin) {
      throw new GraphQLError('无权访问该订单', { extensions: { code: 'FORBIDDEN' } });
    }
    return toOrder(order);
  },
};
```

几个原则：

- **不要靠隐藏字段做权限**：schema 里没有的字段，攻击者仍然可能通过别的字段/关联拿到数据；
- **对象级 + 字段级**：能否看订单（对象）和能否看订单里的成本价（字段）是两层；
- **DataLoader 也要带权限条件**：`WHERE id = ?` 之外还要 `AND tenant_id = ?`，不要先批量取再在内存里过滤；
- **订阅同样要鉴权**：`subscribe` 建立时检查用户是否有权看该订单，长连接期间权限撤销要单独处理；
- **context 来自可信来源**：从验证过的 token/session 取用户，不要让客户端传 `userId` 就信；
- **错误信息不要泄露存在性**：无权限时返回 `FORBIDDEN`，不要顺便告诉攻击者「订单存在但属于别人」。

本系列实验的 `me` 固定返回用户 1，没有实现登录；上面的代码是生产写法示意，不是实验代码。真实系统还需要 CSRF、CORS、cookie/token 策略，按 Web 安全常规处理。

## 限流、超时与持久化查询

### 限流

按用户 + IP + operation 维度限流，不要只按 URL：

- 匿名请求按 IP；
- 登录用户按 user/tenant；
- 高成本 operation 单独配额（比如导出、搜索）；
- 返回 `429 Too Many Requests` + `Retry-After`；
- 在网关做，别让请求打到 GraphQL 进程才限流。

### 超时

一个查询可能因为下游慢、N+1、复杂聚合跑很久。需要多层超时：

- HTTP 连接超时/空闲超时；
- GraphQL 执行超时（AbortSignal + 异步取消）；
- 数据库 `statement_timeout`；
- 下游 HTTP 客户端超时。

SQLite 是同步的，实验里没法优雅中断；PostgreSQL 的 `statement_timeout` 见 SQL 系列第 14 篇。超时后要确保连接被释放，不能把连接池拖死。

### 持久化查询与 trusted documents

既然任意查询是攻击面，最彻底的方案是**只允许预先登记的查询**：

1. 客户端构建时把查询文档上传/登记，服务端保存 `hash -> query`；
2. 运行时客户端只发 `sha256Hash` 和变量；
3. 服务端按 hash 找文档，找不到就拒绝；
4. 可选：自动持久化查询（APQ）允许客户端第一次带完整查询，服务端缓存 hash。

好处：

- 攻击者不能构造任意深度/别名/新字段的查询；
- 请求体只剩 hash + 变量，传输更小；
- 可以做查询级限流和缓存。

代价：

- 客户端发版要同步登记查询；
- 调试和临时查询不方便；
- 需要一套版本管理和存储。

GraphQL over HTTP 规范在首个版本里还没有把持久化查询纳入核心，属于生态扩展（Apollo APQ、Relay persisted queries、GraphQL Hive trusted documents 等）。选型时看清「自动持久化」还是「严格 allowlist」：前者仍允许新查询注册，后者才是强约束。

## 上线清单

| 项 | 建议 |
|----|------|
| 深度限制 | 按业务最大深度设置，展开 fragment 后计算 |
| 别名限制 | 限制单 operation 的别名数；高价值字段额外成本估算 |
| 分页上限 | `first` 默认 10，最大 100；嵌套列表单独上限 |
| 请求体 | 反向代理 + Yoga 双重限制；超限返回 413 |
| introspection | 生产默认关闭；开发者门户单独授权 |
| 字段建议 | 生产可关闭「Did you mean」提示，减少探测 |
| 认证 | context 从 token/session 取；对象级 + 字段级授权 |
| 订阅鉴权 | 建立时检查；长期连接定期复核 |
| 限流 | 网关按用户/IP/operation；429 + Retry-After |
| 超时 | HTTP、执行、数据库、下游四层 |
| 持久化 | 高安全场景用 allowlist/trusted documents |
| 日志 | 记录被拒查询、深度、别名数、operationName、耗时 |
| 错误 | masking 默认开启；不泄露堆栈/SQL/密钥 |
| 监控 | 错误率、P99、被拒率、慢查询、连接数 |

## 本篇小结

- 一个 GraphQL 端点把所有 operation 放在同一入口，查询形状本身就是攻击面。
- 深度限制要展开 fragment；别名限制挡住放大攻击；它们只是第一层成本护栏。
- introspection 生产环境默认关闭，但这不是权限控制；`__typename` 不要误伤。
- 分页上限、请求体大小、限流和超时要一起做，分别挡住不同维度的资源消耗。
- 认证授权必须在 resolver/数据层；DataLoader、订阅、错误信息都要带权限视角。
- 持久化查询/trusted documents 是最强的任意查询约束，但会改变客户端发布流程。

下一篇讲缓存：[（十）缓存与性能：一个 POST 端点的缓存难题](10-caching-and-performance.md)。
