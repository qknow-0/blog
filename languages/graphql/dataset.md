# 配套数据集与实验环境

> 本系列的 12 篇文章共用同一份电商数据：`shop` 库、五张业务表加两张辅助表、约 4300 行。
> 环境基于 GraphQL September 2026 Edition、graphql-js 17.1.0、GraphQL Yoga 6.2.0、Node.js 22.22.2（LTS）、better-sqlite3 13.2.0。

- 系列首页：[GraphQL 系列](index.md)
- 数据文件：`shop.db`（SQLite，单文件）
- 配套代码：`src/seed.mjs`、`src/schema.graphql`；服务端代码按主题拆在文章 01、04、06、07、08、09、10 中
- 所有数据均为生成数据，姓名、邮箱、手机号、城市均为虚构示例

## 目录

- [为什么用 SQLite](#为什么用-sqlite)
- [数据模型](#数据模型)
- [数据量与样本](#数据量与样本)
- [建表 SQL](#建表-sql)
- [种子脚本](#种子脚本)
- [GraphQL Schema](#graphql-schema)
- [启动与重置](#启动与重置)
- [约定与边界](#约定与边界)
- [返回系列](#返回系列)

## 为什么用 SQLite

GraphQL 的重点是类型系统、查询执行和 resolver 如何把图变成数据；数据库不是主角。选 SQLite 的理由很实际：

- 零服务、单文件，`git clone` 之外不需要再起一个数据库容器；
- better-sqlite3 提供同步 API，SQL 日志和 N+1 演示更直观；
- 数据集只有几千行，全量放进内存页缓存，性能噪声小；
- 换成 PostgreSQL 或 MySQL 时，schema 和 resolver 的结构不变，只换数据访问层。

SQLite 同时只有一个写者，不适合演示高并发事务；数据库侧的索引、MVCC、锁和迁移，在 [SQL 系列](../sql/index.md) 里用 PostgreSQL 展开。

## 数据模型

五张业务表：用户、商品、订单、订单项、评价；另有两张辅助表：幂等键和元数据。订单和商品是多对多，订单项是连接表；用户和商品都可以有评价。

```mermaid
erDiagram
    users ||--o{ orders : "下单"
    users ||--o{ reviews : "写评价"
    products ||--o{ order_items : "被购买"
    products ||--o{ reviews : "被评价"
    orders ||--o{ order_items : "包含"
    orders ||--o{ idempotency_keys : "幂等键指向"

    users {
        INTEGER id PK
        TEXT name
        TEXT email
        TEXT phone
        TEXT city
        TEXT created_at
    }
    products {
        INTEGER id PK
        TEXT name
        TEXT category
        REAL price
        INTEGER stock
        TEXT created_at
    }
    orders {
        INTEGER id PK
        INTEGER user_id FK
        TEXT status
        REAL total
        TEXT created_at
    }
    order_items {
        INTEGER id PK
        INTEGER order_id FK
        INTEGER product_id FK
        INTEGER quantity
        REAL unit_price
    }
    reviews {
        INTEGER id PK
        INTEGER product_id FK
        INTEGER user_id FK
        INTEGER rating
        TEXT body
        TEXT created_at
    }
```

| 表 | 行数 | 作用 |
|----|------|------|
| `users` | 200 | 用户，包含城市、注册时间；`phone` 在 GraphQL 里被标记为 deprecated |
| `products` | 60 | 商品，五个类目，每类 12 个；商品 9 的库存固定为 0，用来演示库存错误 |
| `orders` | 1200 | 订单，状态从 `PENDING` 到 `DELIVERED`/`CANCELLED`，时间跨度约一年 |
| `order_items` | 2459 | 订单项，保存下单时的单价快照，不跟随商品改价 |
| `reviews` | 400 | 评价，`(product_id, user_id)` 唯一，评分 1～5 |
| `idempotency_keys` | 0 | 写入时按需要插入，防止同一个下单请求创建多张订单 |
| `meta` | 1 | 只有一个 `data_version`，写入时递增；缓存文章用它生成 ETag |

几个刻意埋下的样本：

- 用户 1：吴亦辰，广州；系列里的 `me` 固定返回这个用户；
- 商品 1：深入理解计算机系统，价格 60.48，库存 143；
- 商品 9：网络是怎样连接的，库存 0，用于 `OUT_OF_STOCK`；
- 订单 1199：`PENDING`，用户 40（徐然），总额 1346.79，用于 Mutation 与订阅演示；
- 订单 1196：另一个 `PENDING` 订单，用于「两个 mutation 串行执行」的日志。

订单金额和订单项金额是同一笔钱：`orders.total = Σ(quantity × unit_price)`。种子脚本会在最后打印两个总和，二者必须相等：

```text
seeded /path/to/graphql-lab/shop.db
users=200 products=60 orders=1200 order_items=2459 reviews=400
orders.total=948180.34 order_items.total=948180.34
```

## 数据量与样本

下面的查询都基于最终种子数据（`--force` 重新生成后结果一致）：

```sql
SELECT id, name, email, phone, city, created_at
FROM users
WHERE id IN (1, 2, 3)
ORDER BY id;
```

```text
id | name   | email             | phone       | city | created_at
---+--------+-------------------+-------------+------+---------------------------
1  | 吴亦辰 | user001@example.com | 138****0001 | 广州 | 2026-05-13T14:13:18.000Z
2  | 孙致远 | user002@example.com | 138****0002 | 上海 | 2025-10-04T13:35:47.000Z
3  | 陈明哲 | user003@example.com | 138****0003 | 上海 | 2025-11-30T01:21:23.000Z
```

手机号是假数据，仍然按 PII 对待：GraphQL schema 里把它标成 `@deprecated`，文章 02 用 introspection 展示这一点。

```sql
SELECT id, name, category, price, stock
FROM products
WHERE id IN (1, 9, 60)
ORDER BY id;
```

```text
id | name                 | category | price  | stock
---+----------------------+----------+--------+------
1  | 深入理解计算机系统   | BOOKS    | 60.48  | 143
9  | 网络是怎样连接的     | BOOKS    | 163.68 | 0
60 | 香水                 | BEAUTY   | 271.14 | 168
```

```sql
SELECT id, user_id, status, total, created_at
FROM orders
WHERE id = 1199;
```

```text
id   | user_id | status  | total   | created_at
-----+---------+---------+---------+---------------------------
1199 | 40      | PENDING | 1346.79 | 2026-12-12T16:52:30.000Z
```

订单 1199 的订单项：

```sql
SELECT id, product_id, quantity, unit_price
FROM order_items
WHERE order_id = 1199
ORDER BY id;
```

```text
id   | product_id | quantity | unit_price
-----+------------+----------+-----------
2457 | 17         | 3        | 290.21
2458 | 34         | 2        | 238.08
```

`3 × 290.21 + 2 × 238.08 = 1346.79`，和订单总额一致。`unit_price` 是下单时的快照，即使商品之后改价，历史订单也不变。

## 建表 SQL

下面是 SQLite 的完整 DDL，包含主键、外键、检查约束和演示用的索引。`CHECK` 约束不是装饰：即使有人绕过 GraphQL 直接写库，非法状态、负价格和超范围评分也会被数据库拒绝。

```sql
DROP TABLE IF EXISTS idempotency_keys;
DROP TABLE IF EXISTS reviews;
DROP TABLE IF EXISTS order_items;
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS users;
DROP TABLE IF EXISTS meta;

CREATE TABLE users (
  id         INTEGER PRIMARY KEY,
  name       TEXT NOT NULL,
  email      TEXT NOT NULL UNIQUE,
  phone      TEXT,
  city       TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE products (
  id          INTEGER PRIMARY KEY,
  name        TEXT NOT NULL,
  category    TEXT NOT NULL CHECK (category IN ('BOOKS', 'ELECTRONICS', 'HOME', 'SPORTS', 'BEAUTY')),
  price       REAL NOT NULL CHECK (price >= 0),
  stock       INTEGER NOT NULL CHECK (stock >= 0),
  description TEXT,
  created_at  TEXT NOT NULL
);

CREATE TABLE orders (
  id         INTEGER PRIMARY KEY,
  user_id    INTEGER NOT NULL REFERENCES users(id),
  status     TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'DELIVERED', 'CANCELLED')),
  total      REAL NOT NULL CHECK (total >= 0),
  created_at TEXT NOT NULL
);

CREATE TABLE order_items (
  id         INTEGER PRIMARY KEY,
  order_id   INTEGER NOT NULL REFERENCES orders(id),
  product_id INTEGER NOT NULL REFERENCES products(id),
  quantity   INTEGER NOT NULL CHECK (quantity BETWEEN 1 AND 99),
  unit_price REAL NOT NULL CHECK (unit_price >= 0)
);

CREATE TABLE reviews (
  id         INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(id),
  user_id    INTEGER NOT NULL REFERENCES users(id),
  rating     INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
  body       TEXT NOT NULL,
  created_at TEXT NOT NULL,
  UNIQUE (product_id, user_id)
);

CREATE TABLE idempotency_keys (
  key        TEXT PRIMARY KEY,
  order_id   INTEGER NOT NULL REFERENCES orders(id),
  created_at TEXT NOT NULL
);

CREATE TABLE meta (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE INDEX idx_orders_created ON orders(created_at DESC, id DESC);
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC, id DESC);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC, id DESC);
CREATE INDEX idx_items_order ON order_items(order_id);
CREATE INDEX idx_items_product ON order_items(product_id);
CREATE INDEX idx_reviews_product_created ON reviews(product_id, created_at DESC, id DESC);
CREATE INDEX idx_reviews_user_created ON reviews(user_id, created_at DESC, id DESC);
CREATE INDEX idx_products_category ON products(category);
```

索引按查询模式设计：订单按时间、按用户、按状态分页；评价按商品、按用户；订单项按订单和商品。文章 05 的游标分页和文章 07 的批量加载都依赖这些索引。

## 种子脚本

种子脚本用 mulberry32 伪随机数生成器，固定种子 `20261214`，因此同一份代码在任何机器上都会生成相同的行。请保存为 `src/seed.mjs`，在 `graphql-lab` 根目录执行 `node src/seed.mjs --force`。

```js
import Database from 'better-sqlite3';
import { rmSync } from 'node:fs';
import { dirname, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const here = dirname(fileURLToPath(import.meta.url));
const dbPath = resolve(here, '..', 'shop.db');

if (process.argv.includes('--force')) {
  for (const suffix of ['', '-wal', '-shm']) {
    rmSync(`${dbPath}${suffix}`, { force: true });
  }
}

const db = new Database(dbPath);
db.pragma('journal_mode = WAL');
db.pragma('foreign_keys = ON');

db.exec(`
DROP TABLE IF EXISTS idempotency_keys;
DROP TABLE IF EXISTS reviews;
DROP TABLE IF EXISTS order_items;
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS users;
DROP TABLE IF EXISTS meta;

CREATE TABLE users (
  id         INTEGER PRIMARY KEY,
  name       TEXT NOT NULL,
  email      TEXT NOT NULL UNIQUE,
  phone      TEXT,
  city       TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE products (
  id          INTEGER PRIMARY KEY,
  name        TEXT NOT NULL,
  category    TEXT NOT NULL CHECK (category IN ('BOOKS', 'ELECTRONICS', 'HOME', 'SPORTS', 'BEAUTY')),
  price       REAL NOT NULL CHECK (price >= 0),
  stock       INTEGER NOT NULL CHECK (stock >= 0),
  description TEXT,
  created_at  TEXT NOT NULL
);

CREATE TABLE orders (
  id         INTEGER PRIMARY KEY,
  user_id    INTEGER NOT NULL REFERENCES users(id),
  status     TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'DELIVERED', 'CANCELLED')),
  total      REAL NOT NULL CHECK (total >= 0),
  created_at TEXT NOT NULL
);

CREATE TABLE order_items (
  id         INTEGER PRIMARY KEY,
  order_id   INTEGER NOT NULL REFERENCES orders(id),
  product_id INTEGER NOT NULL REFERENCES products(id),
  quantity   INTEGER NOT NULL CHECK (quantity BETWEEN 1 AND 99),
  unit_price REAL NOT NULL CHECK (unit_price >= 0)
);

CREATE TABLE reviews (
  id         INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(id),
  user_id    INTEGER NOT NULL REFERENCES users(id),
  rating     INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
  body       TEXT NOT NULL,
  created_at TEXT NOT NULL,
  UNIQUE (product_id, user_id)
);

CREATE TABLE idempotency_keys (
  key        TEXT PRIMARY KEY,
  order_id   INTEGER NOT NULL REFERENCES orders(id),
  created_at TEXT NOT NULL
);

CREATE TABLE meta (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE INDEX idx_orders_created ON orders(created_at DESC, id DESC);
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC, id DESC);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC, id DESC);
CREATE INDEX idx_items_order ON order_items(order_id);
CREATE INDEX idx_items_product ON order_items(product_id);
CREATE INDEX idx_reviews_product_created ON reviews(product_id, created_at DESC, id DESC);
CREATE INDEX idx_reviews_user_created ON reviews(user_id, created_at DESC, id DESC);
CREATE INDEX idx_products_category ON products(category);
`);

// Deterministic PRNG (mulberry32). Same seed -> same rows on every machine.
function mulberry32(seed) {
  return function () {
    seed |= 0;
    seed = (seed + 0x6d2b79f5) | 0;
    let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

const rand = mulberry32(20261214);
const randInt = (min, max) => min + Math.floor(rand() * (max - min + 1));
const pick = (items) => items[Math.floor(rand() * items.length)];
const round2 = (n) => Math.round(n * 100) / 100;
const iso = (ms) => new Date(ms).toISOString();

const NOW = Date.UTC(2026, 11, 13, 12, 0, 0); // 2026-12-13T12:00:00Z
const START = Date.UTC(2025, 11, 13, 0, 0, 0); // 2025-12-13T00:00:00Z

const SURNAMES = ['林', '陈', '王', '李', '张', '刘', '黄', '赵', '周', '吴', '徐', '孙', '马', '朱', '胡', '郭', '何', '高', '罗', '郑'];
const GIVEN = ['夏', '然', '子墨', '雨桐', '一诺', '浩然', '思远', '嘉宁', '若曦', '宇轩', '诗涵', '明哲', '可欣', '致远', '清扬', '安然', '亦辰', '书瑶', '景行', '知秋', '南乔', '星野', '初晴', '听澜'];
const CITIES = ['北京', '上海', '杭州', '深圳', '成都', '广州', '武汉', '西安'];

const CATALOG = {
  BOOKS: {
    label: '图书',
    names: ['深入理解计算机系统', 'SQL 必知必会', '图解 HTTP', '重构', '算法导论', '设计模式', '代码大全', '数据库系统概念', '网络是怎样连接的', 'JavaScript 高级程序设计', 'Rust 程序设计语言', '流畅的 Python'],
    base: 49,
  },
  ELECTRONICS: {
    label: '数码',
    names: ['降噪耳机', '机械键盘', '便携显示器', '智能手表', '蓝牙音箱', '无线鼠标', 'USB-C 扩展坞', '固态硬盘', '显示器支架', '摄像头', '移动电源', '路由器'],
    base: 199,
  },
  HOME: {
    label: '家居',
    names: ['香薰灯', '收纳箱', '记忆棉枕', '咖啡手冲壶', '电动牙刷', '桌面台灯', '空气加湿器', '床品四件套', '厨房秤', '保温杯', '扫把套装', '挂钟'],
    base: 79,
  },
  SPORTS: {
    label: '运动',
    names: ['瑜伽垫', '跳绳', '哑铃', '跑步腰包', '运动水壶', '筋膜枪', '登山杖', '泳镜', '骑行手套', '护膝', '羽毛球拍', '弹力带'],
    base: 59,
  },
  BEAUTY: {
    label: '美妆',
    names: ['保湿面霜', '温和洁面', '精华液', '防晒乳', '护手霜', '洗发水', '身体乳', '唇膏', '眼霜', '卸妆水', '面膜', '香水'],
    base: 99,
  },
};

const REVIEW_BODIES = {
  5: ['非常满意，做工和质感都超出预期。', '用了两周，体验很稳定，会推荐给朋友。', '细节做得很好，包装也很用心。'],
  4: ['整体不错，和描述基本一致。', '性价比可以，日常使用足够了。', '有一点点小瑕疵，但不影响使用。'],
  3: ['中规中矩，符合这个价位的预期。', '功能没问题，但谈不上惊喜。', '还行，适合预算有限的时候。'],
  2: ['和预期有差距，细节一般。', '用了几天就有些小问题，不太推荐。', '物流很快，但产品本身一般。'],
  1: ['质量不理想，已经申请退货。', '收到时就有损坏，体验很差。', '不满足基本使用需求。'],
};

const insertUser = db.prepare('INSERT INTO users (id, name, email, phone, city, created_at) VALUES (?, ?, ?, ?, ?, ?)');
const insertProduct = db.prepare('INSERT INTO products (id, name, category, price, stock, description, created_at) VALUES (?, ?, ?, ?, ?, ?, ?)');
const insertOrder = db.prepare('INSERT INTO orders (id, user_id, status, total, created_at) VALUES (?, ?, ?, ?, ?)');
const insertItem = db.prepare('INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (?, ?, ?, ?)');
const insertReview = db.prepare('INSERT OR IGNORE INTO reviews (product_id, user_id, rating, body, created_at) VALUES (?, ?, ?, ?, ?)');
const insertMeta = db.prepare('INSERT INTO meta (key, value) VALUES (?, ?)');

const products = [];

db.transaction(() => {
  // 200 users, join date spread over 2024-01 .. 2026-11.
  for (let id = 1; id <= 200; id++) {
    const name = pick(SURNAMES) + pick(GIVEN);
    const email = `user${String(id).padStart(3, '0')}@example.com`;
    const phone = `138****${String(id).padStart(4, '0')}`;
    const city = pick(CITIES);
    const joined = Date.UTC(2024, 0, 1) + randInt(0, 1030) * 86400000 + randInt(0, 86399) * 1000;
    insertUser.run(id, name, email, phone, city, iso(joined));
  }

  // 60 products, 12 per category. Product 9 is intentionally out of stock.
  let productId = 1;
  for (const [category, spec] of Object.entries(CATALOG)) {
    spec.names.forEach((name, index) => {
      const price = round2(spec.base + index * 13.7 + rand() * 40);
      const stock = productId === 9 ? 0 : randInt(10, 240);
      const createdAt = Date.UTC(2026, 0, 1) + productId * 86400000;
      const row = { id: productId, name, category, price, stock };
      products.push(row);
      insertProduct.run(productId, name, category, price, stock, `${name}，${spec.label}类目的演示商品。`, iso(createdAt));
      productId++;
    });
  }

  // 1200 orders, roughly one every 7 hours. IDs grow with time.
  for (let id = 1; id <= 1200; id++) {
    const userId = randInt(1, 200);
    const createdMs = START + id * 7.3 * 3600_000 + randInt(0, 3599) * 1000;
    const ageDays = (NOW - createdMs) / 86400000;

    let status;
    if (ageDays < 3) {
      status = rand() < 0.55 ? 'PENDING' : 'PAID';
    } else if (ageDays < 10) {
      status = rand() < 0.35 ? 'PAID' : rand() < 0.5 ? 'SHIPPED' : 'DELIVERED';
    } else if (ageDays < 30) {
      status = rand() < 0.2 ? 'PAID' : rand() < 0.5 ? 'SHIPPED' : 'DELIVERED';
    } else {
      status = rand() < 0.05 ? 'CANCELLED' : 'DELIVERED';
    }

    const count = randInt(1, 3);
    const chosen = new Set();
    const items = [];
    while (items.length < count) {
      const pid = randInt(1, 60);
      if (chosen.has(pid)) continue;
      chosen.add(pid);
      const product = products[pid - 1];
      const quantity = randInt(1, 3);
      items.push({ productId: pid, quantity, unitPrice: product.price });
    }

    const totalCents = items.reduce((sum, item) => sum + Math.round(item.unitPrice * 100) * item.quantity, 0);
    insertOrder.run(id, userId, status, totalCents / 100, iso(createdMs));
    for (const item of items) {
      insertItem.run(id, item.productId, item.quantity, item.unitPrice);
    }
  }

  // 400 reviews; unique (product_id, user_id) is enforced by the table.
  let inserted = 0;
  let attempts = 0;
  while (inserted < 400 && attempts < 5000) {
    attempts++;
    const productId = randInt(1, 60);
    const userId = randInt(1, 200);
    const dice = rand();
    const rating = dice < 0.05 ? 1 : dice < 0.12 ? 2 : dice < 0.25 ? 3 : dice < 0.55 ? 4 : 5;
    const body = pick(REVIEW_BODIES[rating]);
    const createdMs = Date.UTC(2026, 0, 1) + randInt(0, 340) * 86400000 + randInt(0, 86399) * 1000;
    const info = insertReview.run(productId, userId, rating, body, iso(createdMs));
    inserted += info.changes;
  }

  insertMeta.run('data_version', '1');
})();

const stats = {
  users: db.prepare('SELECT COUNT(*) AS n FROM users').get().n,
  products: db.prepare('SELECT COUNT(*) AS n FROM products').get().n,
  orders: db.prepare('SELECT COUNT(*) AS n FROM orders').get().n,
  orderItems: db.prepare('SELECT COUNT(*) AS n FROM order_items').get().n,
  reviews: db.prepare('SELECT COUNT(*) AS n FROM reviews').get().n,
  revenue: db.prepare('SELECT ROUND(SUM(total), 2) AS n FROM orders').get().n,
  orderRevenue: db.prepare('SELECT ROUND(SUM(quantity * unit_price), 2) AS n FROM order_items').get().n,
};

console.log(`seeded ${dbPath}`);
console.log(`users=${stats.users} products=${stats.products} orders=${stats.orders} order_items=${stats.orderItems} reviews=${stats.reviews}`);
console.log(`orders.total=${stats.revenue} order_items.total=${stats.orderRevenue}`);
db.close();
```

几个注意点：

- `--force` 会删除 `shop.db`、`shop.db-wal`、`shop.db-shm`，重新建库；
- 如果想比较不同查询的输出，先重新 seed 再截取结果，避免把手工插入的商品带进下一页；
- 修改种子脚本里的随机调用顺序（即使只是加一行 `randInt`）会改变后续所有评价数据；这是确定性，不是稳定性；
- 这是演示数据，订单历史没有回写到当前库存；库存是「当前可售数量」，不是历史流水推导出来的。

## GraphQL Schema

完整的 SDL。保存为 `src/schema.graphql`，由文章 01 的服务器用 `makeExecutableSchema` 加载；resolver 分别出现在文章 04（Mutation）、06（执行/字段）、07（DataLoader）、08（订阅）。

```graphql
"""ISO-8601 格式的 UTC 时间，例如 2026-12-13T08:30:00.000Z。"""
scalar DateTime

schema {
  query: Query
  mutation: Mutation
  subscription: Subscription
}

enum Category {
  BOOKS
  ELECTRONICS
  HOME
  SPORTS
  BEAUTY
}

enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  DELIVERED
  CANCELLED
}

enum SortDirection {
  ASC
  DESC
}

enum ProductSortField {
  CREATED_AT
  PRICE
  NAME
}

"""带创建时间的对象。Activity 接口用它统一订单和评价的时间线。"""
interface Activity {
  id: ID!
  user: User!
  createdAt: DateTime!
  summary: String!
}

type User {
  id: ID!
  name: String!
  email: String!
  phone: String @deprecated(reason: "手机号属于 PII，请改用 email 或站内信")
  city: String
  createdAt: DateTime!
  orders(first: Int = 3, after: String, status: OrderStatus): OrderConnection!
  reviews(first: Int = 3, after: String): ReviewConnection!
  reviewCount: Int!
}

type Product {
  id: ID!
  name: String!
  category: Category!
  price: Float!
  stock: Int!
  description: String
  createdAt: DateTime!
  """平均评分；没有评价时返回 null。保留 null 才能区分「0 分」和「还没人评」。"""
  rating: Float
  reviewCount: Int!
  reviews(first: Int = 3, after: String): ReviewConnection!
}

type Order implements Activity {
  id: ID!
  user: User!
  status: OrderStatus!
  total: Float!
  createdAt: DateTime!
  items: [OrderItem!]!
  itemCount: Int!
  summary: String!
}

type OrderItem {
  id: ID!
  product: Product!
  quantity: Int!
  unitPrice: Float!
  subtotal: Float!
}

type Review implements Activity {
  id: ID!
  product: Product!
  user: User!
  rating: Int!
  body: String!
  createdAt: DateTime!
  summary: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

type UserEdge {
  cursor: String!
  node: User!
}

type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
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

type OrderEdge {
  cursor: String!
  node: Order!
}

type OrderConnection {
  edges: [OrderEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type ReviewEdge {
  cursor: String!
  node: Review!
}

type ReviewConnection {
  edges: [ReviewEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

input ProductOrder {
  field: ProductSortField! = CREATED_AT
  direction: SortDirection! = DESC
}

"""September 2025 规范加入、2026 版继续收紧校验的 OneOf 输入对象。
两个字段必须恰好提供一个，且不能为 null。本实验里只做校验，不接真实支付。"""
input PaymentInput @oneOf {
  cardNumber: String
  walletId: ID
}

input CreateOrderItemInput {
  productId: ID!
  quantity: Int!
}

input CreateOrderInput {
  userId: ID!
  items: [CreateOrderItemInput!]!
  payment: PaymentInput!
  """同一把钥匙重复提交只创建一单；生产环境应由服务端生成或校验。"""
  idempotencyKey: String
}

input UpdateOrderStatusInput {
  orderId: ID!
  status: OrderStatus!
}

input AddReviewInput {
  productId: ID!
  userId: ID!
  rating: Int!
  body: String!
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

type UpdateOrderStatusPayload {
  order: Order
  userErrors: [UserError!]!
}

type AddReviewPayload {
  review: Review
  userErrors: [UserError!]!
}

union SearchResult = User | Product | Order

type Query {
  ping: String!
  """演示用的当前用户：固定返回 id=1 的用户，真实系统从认证上下文取。"""
  me: User
  user(id: ID!): User
  users(first: Int = 10, after: String, city: String): UserConnection!
  product(id: ID!): Product
  products(first: Int = 10, after: String, category: Category, search: String, orderBy: ProductOrder): ProductConnection!
  order(id: ID!): Order
  orders(first: Int = 10, after: String, status: OrderStatus, userId: ID): OrderConnection!
  """最近的订单和评价混排，用来演示 interface 和 inline fragment。"""
  activity(first: Int = 10): [Activity!]!
  search(term: String!): [SearchResult!]!
}

type Mutation {
  createOrder(input: CreateOrderInput!): CreateOrderPayload!
  updateOrderStatus(input: UpdateOrderStatusInput!): UpdateOrderStatusPayload!
  addReview(input: AddReviewInput!): AddReviewPayload!
}

type Subscription {
  """订阅某个订单的状态变化；运输过程中会多次推送。"""
  orderStatusChanged(orderId: ID!): Order!
}
```

Schema 里几个有意的设计：

- `rating: Float` 可空，区分「没有评价」和「0 分」；`reviewCount: Int!` 永远有值；
- `PaymentInput @oneOf` 是 September 2025 加入、2026 版继续收紧的输入对象：三个支付字段必须恰好提供一个；
- `User.phone` 用 `@deprecated` 标记，但字段仍然保留，老客户端不会立刻断；
- `Activity` 接口让订单和评价共享 `id/user/createdAt/summary`，`SearchResult` 联合让搜索结果可以跨类型；
- 列表接口统一用 Connection（`edges/node/cursor/pageInfo/totalCount`），分页语义在文章 05 展开；
- `Subscription.orderStatusChanged` 只暴露一个订阅字段，避免把订阅做成第二套查询 API。

## 启动与重置

安装依赖（与系列首页一致）：

```bash
mkdir graphql-lab && cd graphql-lab
npm init -y
npm pkg set type=module
npm install graphql@17.1.0 graphql-yoga@6.2.0 @graphql-tools/schema@11.0.10 \
  better-sqlite3@13.2.0 dataloader@2.2.3 @envelop/core@6.0.2
```

生成数据并启动：

```bash
node src/seed.mjs --force
node src/server.mjs
# GraphQL Yoga ready on http://localhost:4000/graphql
```

实验目录的代码地图：

```text
graphql-lab/
├── shop.db                  # seed 生成，不提交到 Git
├── package.json
└── src/
    ├── seed.mjs             # 本文
    ├── schema.graphql       # 本文
    ├── db.mjs               # 文章 01/06：SQLite 连接与 SQL 日志
    ├── resolvers.mjs        # 文章 04/06/07/08：查询、Mutation、DataLoader、订阅
    ├── server.mjs           # 文章 01/09/10：Yoga、安全插件、缓存插件
    ├── security.mjs         # 文章 09：深度、别名、introspection 规则
    └── cache.mjs            # 文章 10：ETag/304
```

命令行发请求可以用每篇都会用到的 `scripts/query.mjs`：

```js
import { readFileSync } from 'node:fs';

const file = process.argv[2];
if (!file) {
  console.error('usage: node scripts/query.mjs <query.graphql> [variables.json]');
  process.exit(1);
}

const query = readFileSync(file, 'utf8');
const variables = process.argv[3] ? JSON.parse(readFileSync(process.argv[3], 'utf8')) : undefined;
const operationName = process.env.OPERATION_NAME;
const endpoint = process.env.ENDPOINT || 'http://localhost:4000/graphql';
const accept = process.env.ACCEPT || 'application/graphql-response+json';
const started = performance.now();

const response = await fetch(endpoint, {
  method: 'POST',
  headers: { 'content-type': 'application/json', accept },
  body: JSON.stringify({ query, ...(variables ? { variables } : {}), ...(operationName ? { operationName } : {}) }),
});

const text = await response.text();
console.log(`HTTP ${response.status} ${response.headers.get('content-type') ?? ''}  ${(performance.now() - started).toFixed(1)}ms`);
if (text) console.log(JSON.stringify(JSON.parse(text), null, 2));
```

重置实验：先停掉服务，再执行 `node src/seed.mjs --force`，然后重新启动。运行中的 better-sqlite3 连接不会自动感知「数据库文件被删除后重建」，所以在服务运行时覆盖 `shop.db` 会出现「明明重新 seed 了，查询还是旧数据」——重启服务即可。

## 约定与边界

| 约定 | 说明 |
|------|------|
| ID | 数据库用整数主键，GraphQL `ID` 输出字符串（如 `"1"`）；本系列不用 Relay 全局 ID，保持示例可读；生产环境可换成 `base64(type:id)` |
| 时间 | 数据库存 ISO-8601 UTC 字符串，GraphQL 用自定义 `DateTime` 标量；生产环境用 `timestamptz`/`Date` |
| 金额 | SQLite 用 `REAL` 存演示金额，四舍五入到分；生产环境用整数分或 `NUMERIC`，不要用浮点数算钱 |
| 游标 | base64url 编码的 JSON，对客户端不透明；不是签名，不能当权限凭证 |
| SQL | 所有值走参数化查询；排序字段用 GraphQL enum 和代码内 allowlist，不把用户输入拼进 `ORDER BY` |
| 分页 | `first` 默认 10，服务端上限 100；嵌套评价上限 50；超过上限返回 `BAD_USER_INPUT` |
| 鉴权 | 示例的 `me` 固定用户 1，没有登录；文章 09 讲怎么从 context 注入认证用户并在 resolver 检查 |
| 数据 | 全部虚构，邮箱使用 `example.com`，手机号为生成的假号码；不要把自己的真实数据灌进来 |

SQLite 的限制也要知道：单写者、没有 PostgreSQL 的 MVCC 和行锁、没有真正的 `NUMERIC` 精确小数。本系列用它只是为了把 GraphQL 的执行路径讲清楚，不是建议生产业务库用 SQLite。

## 返回系列

- [GraphQL 系列首页](index.md)
- [第一篇：GraphQL 与「一个端点」](01-graphql-and-one-endpoint.md)
- [SQL 系列：从一条查询到 PostgreSQL](../sql/index.md)
