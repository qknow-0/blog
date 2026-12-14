# 客户端与代码生成：把菜单打印成类型

> 本文基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）、TypeScript 7.0.2、GraphQL Code Generator 8.0.0、client preset 7.0.1。
> 系列：GraphQL 系列（11/12）。

## 目录

- [服务端类型安全只走了一半](#服务端类型安全只走了一半)
- [生活比喻：打印好的点菜单](#生活比喻打印好的点菜单)
- [客户端选型](#客户端选型)
- [GraphQL Code Generator](#graphql-code-generator)
- [TypedDocumentNode 与片段掩码](#typeddocumentnode-与片段掩码)
- [类型检查抓住什么](#类型检查抓住什么)
- [客户端缓存](#客户端缓存)
- [生成物怎么进 CI](#生成物怎么进-ci)
- [本篇小结](#本篇小结)

## 服务端类型安全只走了一半

服务端的 schema 已经用 SDL 和 TypeScript resolver 保证了类型；但客户端拿到 JSON 后，如果只写 `any`，类型安全在边界处断掉了：

```ts
const data = await response.json();
console.log(data.data.product.price.toFixed(2)); // 运行时才知道 product 是不是 null
```

手写 TypeScript 接口能补一部分，但 schema 一改（字段改名、类型从可空变非空），手写类型不会自动更新。GraphQL 的优势是 schema 可查询、可代码生成；把这一步接上，前后端共享同一份契约。

## 生活比喻：打印好的点菜单

手写类型像服务员每次拿白纸手写订单：能写，但菜名、单位、价格容易写错，厨房还得猜。

代码生成像提前印好带勾选框的点菜单：

- 菜名、规格、价格都是印刷体（schema 生成类型）；
- 服务员只勾选项（写变量）；
- 点不存在的菜会被系统拦住（TypeScript 编译失败）；
- 厨房拿到的单子格式统一（TypedDocumentNode）。

印刷版也有维护成本：菜单改了要重印（重新生成）；印刷机（codegen）和菜单版本要配套。

代码生成把 schema 和 operations 变成客户端可用的类型与文档：

```mermaid
flowchart LR
    S["schema.graphql"] --> CG["GraphQL Codegen"]
    O["operations/*.graphql"] --> CG
    CG --> T["TypedDocumentNode<br/>+ TypeScript 类型"]
    T --> C["客户端请求代码"]
    T --> TS["tsc --noEmit"]
    C --> API["POST /graphql"]
```

## 客户端选型

GraphQL 客户端大致分三层，可以按需组合：

| 层 | 选择 | 作用 |
|----|------|------|
| 传输 | 原生 fetch、urql、Apollo Client | 发 HTTP/SSE/WS，处理错误 |
| 缓存 | 无、文档缓存、规范化缓存 | 复用查询结果、更新实体 |
| 类型/文档 | 手写、GraphQL Code Generator、TypedDocumentNode | 生成类型和 DocumentNode |

本系列选择：

- **传输**：原生 `fetch`，看清 HTTP 请求本身；
- **类型**：GraphQL Code Generator 的 client preset；
- **运行时卸载**：`useFragment`（生成代码里的纯函数，不是 React Hook）；
- **缓存**：这一篇只讲概念，不在 Node 脚本里搭一个完整客户端缓存。

真实 React 项目可以换成 Apollo Client 4 或 urql，把 fetch 层替换掉；生成的类型和 DocumentNode 仍然适用。**不要把「客户端」等同于 React**：GraphQL 客户端可以在 Node、移动端、CLI 里运行。

## GraphQL Code Generator

安装：

```bash
npm install -D typescript@7.0.2 tsx@4.23.16 @types/node@22 \
  @graphql-codegen/cli@8.0.0 @graphql-codegen/client-preset@7.0.1 graphql-sock
```

配置 `codegen.yml`：

```yaml
schema: src/schema.graphql
documents: src/operations/**/*.graphql
generates:
  src/gql/:
    preset: client
    config:
      useTypeImports: true
```

操作文件 `src/operations/product-card.graphql`：

```graphql
fragment ProductCard on Product {
  id
  name
  price
  rating
}

query ProductCard($id: ID!) {
  product(id: $id) {
    ...ProductCard
  }
}
```

运行：

```bash
$ npx graphql-codegen --config codegen.yml
✔ Parse Configuration
✔ Generate to src/gql/
✔ Generate outputs
```

生成四个文件：

```text
src/gql/fragment-masking.ts
src/gql/gql.ts
src/gql/graphql.ts
src/gql/index.ts
```

关键类型（节选自 `src/gql/graphql.ts`）：

```ts
export type ProductCardFragment = {
  id: string;
  name: string;
  price: number;
  rating: number | null;
} & { ' $fragmentName'?: 'ProductCardFragment' };

export type ProductCardQueryVariables = Exact<{
  id: string | number;
}>;

export type ProductCardQuery = {
  product: {
    ' $fragmentRefs'?: {
      'ProductCardFragment': ProductCardFragment;
    };
  } | null;
};

export const ProductCardDocument = {
  kind: 'Document',
  definitions: [/* ... */],
} as unknown as DocumentNode<ProductCardQuery, ProductCardQueryVariables>;
```

注意 `ProductCardQuery.product` 的类型：它不是 `{ id; name; price; rating }`，而是只带 `$fragmentRefs` 的「片段引用」。这是**片段掩码**（fragment masking）在起作用。

## TypedDocumentNode 与片段掩码

片段掩码解决的问题是：组件不应该读取自己没声明过的字段。

- 查询选择 `product { ...ProductCard }`；
- 商品卡片组件只声明 `ProductCard` 片段；
- 生成类型里，查询结果只暴露「这里有 ProductCard 片段」，不直接暴露 `price`；
- 组件用 `useFragment(ProductCardFragmentDoc, data.product)` 解出自己声明的字段。

生成代码里的 `useFragment` 是纯函数（尽管名字像 React Hook）：

```ts
export function useFragment<TType>(
  _documentNode: DocumentTypeDecoration<TType, any>,
  fragmentType: FragmentType<DocumentTypeDecoration<TType, any>>,
): TType {
  return fragmentType as any;
}
```

运行时它只是类型断言；真正的工作由客户端缓存/数据层完成。组件拿到的类型是 `ProductCardFragment`，包含 `id`、`name`、`price`、`rating`，没有别的。

客户端脚本：

```ts
import { print } from 'graphql';
import { useFragment } from './gql';
import type { ProductCardQuery, ProductCardQueryVariables } from './gql/graphql';
import { ProductCardDocument, ProductCardFragmentDoc } from './gql/graphql';

const variables: ProductCardQueryVariables = { id: '1' };

const response = await fetch('http://localhost:4000/graphql', {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
    accept: 'application/graphql-response+json',
  },
  body: JSON.stringify({ query: print(ProductCardDocument), variables }),
});

const payload = await response.json() as {
  data?: ProductCardQuery;
  errors?: unknown;
};

if (payload.errors) throw new Error(JSON.stringify(payload.errors));

const product = payload.data?.product
  ? useFragment(ProductCardFragmentDoc, payload.data.product)
  : null;

console.log(product);
```

```bash
$ npx tsx src/client-demo.ts
{ id: '1', name: '深入理解计算机系统', price: 60.48, rating: 3.8 }
```

为什么用 `print(ProductCardDocument)`？因为 TypedDocumentNode 本身是 DocumentNode，不是字符串；`print` 把它序列化成查询文本。真实客户端库会直接接受 DocumentNode，不需要手动 `print`。

## 类型检查抓住什么

先跑编译：

```bash
$ npx tsc --noEmit
$ echo $?
0
```

再写一段「越权读取」的代码：

```ts
import type { ProductCardQuery } from './gql/graphql';

declare const data: ProductCardQuery;
console.log(data.product?.stock);
```

```bash
$ npx tsc --noEmit --ignoreConfig --strict --target ES2022 --module ESNext \
    --moduleResolution Bundler --skipLibCheck --types node src/client-wrong.ts
src/client-wrong.ts(4,27): error TS2339: Property 'stock' does not exist on type
'{ ' $fragmentRefs'?: { ProductCardFragment: ProductCardFragment; } | undefined; }'.
```

这段错误信息初看很丑，但它说明：

- `ProductCardQuery` 的 `product` 只暴露片段引用；
- 查询里没有选 `stock`，类型里也没有 `stock`；
- 想在组件里读 `stock`，必须回到操作文件加字段、重新 codegen。

片段掩码把「查询里选了什么」和「组件能读什么」绑定在一起，减少「组件偷偷依赖别的查询字段」的隐性耦合。代价是类型错误信息变长，初次使用需要适应。

如果不想用片段掩码，可以配置 `fragmentMasking: false`，查询类型会直接展开字段。团队小、组件不多时，这种直白模式更省事；大项目、多团队共享实体时，掩码更能防止越界依赖。

## 客户端缓存

代码生成解决类型，缓存解决「同一份数据请求多次」。

### 文档缓存

最简单：按「查询 + 变量」缓存响应。同样的查询直接命中，不再发请求。实现可以用 Map、HTTP 缓存（第 10 篇）或客户端库的 `cache-first` 策略。

优点是简单、可预测；缺点是同一实体被不同查询请求时无法共享，mutation 后要按查询失效。

### 规范化缓存

Apollo Client、urql 的 normalized cache 会把响应拆成实体：

```text
Product:1 -> { id, name, price, ... }
Query.products({"first":10}) -> [Product:60, Product:59, ...]
```

- 以 `__typename + id` 为键，多个查询共享同一个实体；
- mutation 更新 `Product:1`，所有引用它的查询自动看到新值；
- 分页、参数化查询需要缓存策略（`cache-first`、`network-only`、`no-cache`）；
- 实体关系、字段合并、失效需要显式配置。

代价：

- 缓存键和权限绑定：不同用户看到的字段可能不同，不能共享缓存；
- 同一实体在不同查询里返回的字段不一致，merge 策略要明确；
- mutation 后哪些实体失效，需要开发者维护；
- 服务端 `data_version` 变了，客户端缓存不会自动知道，除非 mutation 返回值或订阅通知。

### 什么时候需要客户端缓存

- 页面内多个组件复用同一实体；
- 列表 → 详情 → 返回列表，希望保留滚动位置和数据；
- 乐观更新（点赞、收藏）；
- 离线/弱网场景（配合持久化）。

如果只是一个 CLI 或简单页面，fetch + 文档缓存就够；不要为了「架构完整」引入一整套缓存，再花更多时间处理缓存失效。

## 生成物怎么进 CI

GraphQL Code Generator 支持 `--check`：只检查生成物是否最新，不写文件。

```bash
$ npx graphql-codegen --check --config codegen.yml
✔ Parse Configuration
✔ Generate to src/gql/
✔ Generate outputs
$ echo $?
0
```

CI 里建议：

1. 提交 `schema.graphql` 和 `src/operations/**/*.graphql`；
2. 运行 `npx graphql-codegen --check`，失败说明生成物过期；
3. 运行 `npx tsc --noEmit`，确保类型和实际使用一致；
4. 运行 schema diff（第 12 篇），拦住破坏性变更；
5. 决定生成物是否入库：
   - **入库**：CI 无需重新生成，审阅 diff 更直观，但容易忘记更新；
   - **不入库**：每次构建生成，仓库更干净，但需要保证 codegen 工具版本锁定。

生成物入库时，`--check` 很重要；不入库时，CI 直接运行 codegen 然后 `tsc` 校验。两种都可以，关键是**生成物和 schema/operations 同源、同版本**。

## 本篇小结

- GraphQL 的类型安全不该在客户端边界断掉；GraphQL Code Generator 从 schema 和 operations 生成 TypeScript 类型与 DocumentNode。
- client preset 生成 TypedDocumentNode；片段掩码让组件只能读自己声明的字段，`useFragment` 在运行时只是解包。
- TypeScript 编译能抓住「查询没选 `stock`，组件却读 `stock`」这类错误；错误信息长，但比运行时 undefined 好。
- 客户端缓存分文档缓存和规范化缓存；规范化缓存共享实体，但 mutation 后要显式更新/失效，权限不同的数据不能共享键。
- CI 里跑 `graphql-codegen --check`、`tsc --noEmit` 和 schema diff，保证生成物、类型和契约同步。

下一篇收尾：[（十二）Schema 演进与测试：餐厅不能停业装修](12-schema-evolution-and-testing.md)。
