# 贯穿数据集：电商库 shop

> SQL 系列（MySQL 9.7.0 示例）的配套数据集。全系列共用这一套表和种子数据，避免每篇文章临时造表。
> 返回系列目录：[index.md](index.md)

## 目录

- [为什么需要一套贯穿数据](#为什么需要一套贯穿数据)
- [数据模型](#数据模型)
- [数据规模](#数据规模)
- [建库建表](#建库建表)
- [生成种子数据](#生成种子数据)
- [验证数据](#验证数据)
- [几个约定](#几个约定)

## 为什么需要一套贯穿数据

SQL 教程最容易犯的错，是每讲一个知识点就换一套玩具表：讲 JOIN 用 `A/B`，讲窗口函数用 `t1/t2`。读者学完能背语法，却不知道这些语句在真实表结构上长什么样。

这套 `shop` 库用六张表覆盖全系列的例子：

| 表 | 作用 | 主要出现在 |
|----|------|-----------|
| `users` | 用户与城市、状态 | 过滤、分组、JOIN、索引 |
| `products` | 商品与类目、价格 | 聚合、窗口函数、排序 |
| `orders` | 订单主表 | 时间范围、状态过滤、事务 |
| `order_items` | 订单明细 | 多表 JOIN、金额汇总、索引 |
| `events` | 浏览/加购/收藏事件 | 漏斗、条件聚合、窗口 |
| `employees` | 员工与上下级关系 | 自连接、递归 CTE |

数据是**确定性生成**的：用 `CRC32()` 做伪随机，不用 `RAND()`。同一份 SQL 在任何机器上跑，得到的分布一致，文章里的输出才能复现。

## 数据模型

```mermaid
erDiagram
    users ||--o{ orders : "下单"
    users ||--o{ events : "产生"
    orders ||--|{ order_items : "包含"
    products ||--o{ order_items : "被购买"
    products ||--o{ events : "被浏览"
    employees ||--o{ employees : "管理"

    users {
        bigint user_id PK
        varchar username
        varchar email UK
        varchar city
        enum status
        datetime created_at
    }
    products {
        bigint product_id PK
        varchar name
        varchar category
        decimal price
        int stock
        datetime created_at
    }
    orders {
        bigint order_id PK
        bigint user_id FK
        enum status
        decimal total_amount
        datetime created_at
        datetime paid_at
    }
    order_items {
        bigint item_id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        decimal unit_price
        decimal amount
    }
    events {
        bigint event_id PK
        bigint user_id FK
        enum event_type
        bigint product_id FK
        datetime created_at
    }
    employees {
        int employee_id PK
        varchar name
        int manager_id FK
        varchar department
        decimal salary
        date hired_at
    }
```

几个建模选择：

- **金额一律 `DECIMAL`**，不用 `FLOAT/DOUBLE`；订单总额 `total_amount` 是明细金额的汇总，方便讲 `UPDATE ... JOIN` 和一致性校验。
- **订单状态用 `ENUM`**：`pending / paid / shipped / completed / cancelled / refunded`。真实项目里很多团队更愿意用 `TINYINT` 或状态机表，第二篇会讨论这个取舍。
- **外键真实存在**：`orders.user_id`、`order_items.order_id` 都带 `FOREIGN KEY`。这会让删除/更新演示出现真实报错，也方便讲外键的代价。
- **时间范围 2024-01 ～ 2025-12**，24 个月，够做同比和环比；11/12 月有双 11/双 12 的销量和客单价抬升，6 月有 618 折扣，图表不会是一条直线。
- **`employees.manager_id` 自引用**：60 人、5 层，专门给递归 CTE 用。

## 数据规模

| 表 | 行数 | 说明 |
|----|------|------|
| `users` | 2,000 | 10 个城市，状态有 active/inactive/banned |
| `products` | 500 | 8 个类目，价格从几元到近万元 |
| `orders` | 300,000 | 24 个月，状态按 70/10/8/4/5/3 分布 |
| `order_items` | 900,000 | 每单固定 3 条明细，数量 1～3，11/12 月加 1 |
| `events` | 600,000 | view/cart/favorite 三类行为 |
| `employees` | 60 | 1 个根节点，5 层树 |

初始化耗时约 **20 秒**（Apple M3、Docker 29.4、MySQL 9.7.0）。如果机器较慢，主要时间花在 90 万条明细的 JOIN 写入和 30 万订单的汇总更新上。

## 建库建表

把下面两段 SQL 分别保存为 `schema.sql` 和 `seed.sql`，或者直接粘进 `mysql` 客户端。**注意：`DROP DATABASE` 会删掉旧的 `shop` 库，只在自己的实验环境执行。**

```sql
DROP DATABASE IF EXISTS shop;
CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
USE shop;
SET NAMES utf8mb4;

CREATE TABLE users (
  user_id    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  username   VARCHAR(50)  NOT NULL,
  email      VARCHAR(120) NOT NULL,
  city       VARCHAR(40)  NOT NULL,
  status     ENUM('active','inactive','banned') NOT NULL DEFAULT 'active',
  created_at DATETIME NOT NULL,
  PRIMARY KEY (user_id),
  UNIQUE KEY uk_users_email (email),
  KEY idx_users_city_status (city, status)
) ENGINE=InnoDB;

CREATE TABLE products (
  product_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  name       VARCHAR(100) NOT NULL,
  category   VARCHAR(30)  NOT NULL,
  price      DECIMAL(10,2) NOT NULL,
  stock      INT NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL,
  PRIMARY KEY (product_id),
  KEY idx_products_category (category)
) ENGINE=InnoDB;

CREATE TABLE orders (
  order_id     BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id      BIGINT UNSIGNED NOT NULL,
  status       ENUM('pending','paid','shipped','completed','cancelled','refunded') NOT NULL,
  total_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  created_at   DATETIME NOT NULL,
  paid_at      DATETIME NULL,
  PRIMARY KEY (order_id),
  KEY idx_orders_user_created (user_id, created_at),
  KEY idx_orders_status_created (status, created_at),
  CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (user_id)
) ENGINE=InnoDB;

CREATE TABLE order_items (
  item_id    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  order_id   BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NOT NULL,
  quantity   INT NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  amount     DECIMAL(12,2) NOT NULL,
  PRIMARY KEY (item_id),
  KEY idx_items_order (order_id),
  KEY idx_items_product (product_id),
  CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (order_id),
  CONSTRAINT fk_items_product FOREIGN KEY (product_id) REFERENCES products (product_id)
) ENGINE=InnoDB;

CREATE TABLE events (
  event_id   BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id    BIGINT UNSIGNED NOT NULL,
  event_type ENUM('view','cart','favorite','purchase') NOT NULL,
  product_id BIGINT UNSIGNED NULL,
  created_at DATETIME NOT NULL,
  PRIMARY KEY (event_id),
  KEY idx_events_user_time (user_id, created_at),
  KEY idx_events_type_time (event_type, created_at),
  CONSTRAINT fk_events_user FOREIGN KEY (user_id) REFERENCES users (user_id),
  CONSTRAINT fk_events_product FOREIGN KEY (product_id) REFERENCES products (product_id)
) ENGINE=InnoDB;

CREATE TABLE employees (
  employee_id INT UNSIGNED NOT NULL,
  name        VARCHAR(50) NOT NULL,
  manager_id  INT UNSIGNED NULL,
  department  VARCHAR(30) NOT NULL,
  salary      DECIMAL(10,2) NOT NULL,
  hired_at    DATE NOT NULL,
  PRIMARY KEY (employee_id),
  KEY idx_employees_manager (manager_id),
  CONSTRAINT fk_employees_manager FOREIGN KEY (manager_id) REFERENCES employees (employee_id)
) ENGINE=InnoDB;
```

## 生成种子数据

`cte_max_recursion_depth` 默认只有 1,000，生成 30 万订单、90 万明细必须先调大。没有这一步，会直接报 `Recursive query aborted after 1001 iterations`。

```sql
USE shop;
SET NAMES utf8mb4;
SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO users (user_id, username, email, city, status, created_at)
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 2000
)
SELECT n,
       CONCAT('user_', LPAD(n, 4, '0')),
       CONCAT('user', n, '@example.com'),
       CASE
         WHEN m < 20 THEN '北京'
         WHEN m < 36 THEN '上海'
         WHEN m < 48 THEN '广州'
         WHEN m < 58 THEN '深圳'
         WHEN m < 67 THEN '杭州'
         WHEN m < 75 THEN '成都'
         WHEN m < 82 THEN '武汉'
         WHEN m < 88 THEN '南京'
         WHEN m < 94 THEN '西安'
         ELSE '苏州'
       END,
       CASE WHEN s < 88 THEN 'active' WHEN s < 96 THEN 'inactive' ELSE 'banned' END,
       TIMESTAMPADD(SECOND, CRC32(CONCAT('signup_time', n)) % 86400,
                    DATE_ADD('2023-01-01 00:00:00', INTERVAL CRC32(CONCAT('signup_day', n)) % 365 DAY))
FROM (
  SELECT n, CRC32(CONCAT('city', n)) % 100 AS m, CRC32(CONCAT('status', n)) % 100 AS s
  FROM seq
) x;

INSERT INTO products (product_id, name, category, price, stock, created_at)
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 500
),
base AS (
  SELECT n,
         CASE
           WHEN m < 15 THEN '手机'
           WHEN m < 27 THEN '电脑'
           WHEN m < 40 THEN '家电'
           WHEN m < 55 THEN '服饰'
           WHEN m < 75 THEN '食品'
           WHEN m < 85 THEN '图书'
           WHEN m < 93 THEN '运动'
           ELSE '美妆'
         END AS category,
         CRC32(CONCAT('price', n)) % 500000 AS raw_price
  FROM (
    SELECT n, CRC32(CONCAT('category', n)) % 100 AS m
    FROM seq
  ) x
)
SELECT n,
       CONCAT('商品-', LPAD(n, 3, '0')),
       category,
       ROUND((9.90 + raw_price / 100) * CASE category
         WHEN '手机' THEN 1.60
         WHEN '电脑' THEN 1.80
         WHEN '家电' THEN 1.20
         WHEN '服饰' THEN 0.60
         WHEN '食品' THEN 0.15
         WHEN '图书' THEN 0.08
         WHEN '运动' THEN 0.50
         ELSE 0.40 END, 2),
       10 + CRC32(CONCAT('stock', n)) % 500,
       TIMESTAMPADD(SECOND, CRC32(CONCAT('product_time', n)) % 86400,
                    DATE_ADD('2023-06-01 00:00:00', INTERVAL CRC32(CONCAT('product_day', n)) % 180 DAY))
FROM base;

INSERT INTO orders (order_id, user_id, status, total_amount, created_at, paid_at)
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 300000
),
base AS (
  SELECT n,
         1 + CRC32(CONCAT('order_user', n)) % 2000 AS user_id,
         CASE
           WHEN s < 70 THEN 'completed'
           WHEN s < 80 THEN 'shipped'
           WHEN s < 88 THEN 'paid'
           WHEN s < 92 THEN 'pending'
           WHEN s < 97 THEN 'cancelled'
           ELSE 'refunded'
         END AS status,
         TIMESTAMPADD(SECOND, CRC32(CONCAT('order_time', n)) % 86400,
                      DATE_ADD('2024-01-01 00:00:00', INTERVAL CRC32(CONCAT('order_day', n)) % 730 DAY)) AS created_at
  FROM (
    SELECT n, CRC32(CONCAT('order_status', n)) % 100 AS s
    FROM seq
  ) x
)
SELECT n, user_id, status, 0, created_at,
       CASE WHEN status IN ('paid','shipped','completed','refunded')
            THEN TIMESTAMPADD(MINUTE, 1 + CRC32(CONCAT('paid_minute', n)) % 120, created_at)
            ELSE NULL END
FROM base;

INSERT INTO order_items (item_id, order_id, product_id, quantity, unit_price, amount)
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 900000
),
item_base AS (
  SELECT n, 1 + FLOOR((n - 1) / 3) AS order_id, (n - 1) % 3 AS k
  FROM seq
)
SELECT ib.n,
       o.order_id,
       1 + ((o.order_id * 13 + ib.k * 97 + MONTH(o.created_at) * 37) % 500),
       1 + ((ib.n * 7) % 3) + (CASE WHEN MONTH(o.created_at) IN (11,12) THEN 1 ELSE 0 END),
       ROUND(p.price * (CASE WHEN MONTH(o.created_at) = 6 THEN 0.90
                             WHEN MONTH(o.created_at) = 11 THEN 0.85
                             WHEN MONTH(o.created_at) = 12 THEN 0.90
                             ELSE 1.00 END), 2),
       (1 + ((ib.n * 7) % 3) + (CASE WHEN MONTH(o.created_at) IN (11,12) THEN 1 ELSE 0 END))
         * ROUND(p.price * (CASE WHEN MONTH(o.created_at) = 6 THEN 0.90
                                 WHEN MONTH(o.created_at) = 11 THEN 0.85
                                 WHEN MONTH(o.created_at) = 12 THEN 0.90
                                 ELSE 1.00 END), 2)
FROM item_base ib
JOIN orders o
  ON o.order_id = ib.order_id
JOIN products p
  ON p.product_id = 1 + ((o.order_id * 13 + ib.k * 97 + MONTH(o.created_at) * 37) % 500);

UPDATE orders o
JOIN (
  SELECT order_id, SUM(amount) AS total
  FROM order_items
  GROUP BY order_id
) t ON t.order_id = o.order_id
SET o.total_amount = t.total;

INSERT INTO events (event_id, user_id, event_type, product_id, created_at)
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 600000
),
base AS (
  SELECT n,
         1 + CRC32(CONCAT('event_user', n)) % 2000 AS user_id,
         CRC32(CONCAT('event_type', n)) % 100 AS r,
         1 + CRC32(CONCAT('event_product', n)) % 500 AS product_id,
         TIMESTAMPADD(SECOND, CRC32(CONCAT('event_time', n)) % 86400,
                      DATE_ADD('2024-01-01 00:00:00', INTERVAL CRC32(CONCAT('event_day', n)) % 730 DAY)) AS created_at
  FROM seq
)
SELECT n,
       user_id,
       CASE
         WHEN user_id <= 1200 THEN 'view'
         WHEN user_id <= 1700 THEN CASE WHEN r < 70 THEN 'view' ELSE 'cart' END
         ELSE ELT(1 + r % 3, 'view', 'cart', 'favorite')
       END,
       product_id,
       created_at
FROM base;

SET FOREIGN_KEY_CHECKS = 0;
INSERT INTO employees (employee_id, name, manager_id, department, salary, hired_at)
WITH RECURSIVE seq(n) AS (
  SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 60
)
SELECT n,
       CONCAT('员工', LPAD(n, 2, '0')),
       CASE
         WHEN n = 1 THEN NULL
         WHEN n <= 4 THEN 1
         WHEN n <= 12 THEN 2 + ((n - 5) % 3)
         WHEN n <= 30 THEN 5 + ((n - 13) % 8)
         ELSE 13 + ((n - 31) % 18)
       END,
       ELT(1 + (n % 6), '技术','产品','运营','市场','财务','人事'),
       ROUND(8000 + (n * 137) % 12000 + (n % 100) / 100, 2),
       DATE_ADD('2018-01-01', INTERVAL (n * 37) DAY)
FROM seq;
SET FOREIGN_KEY_CHECKS = 1;

ANALYZE TABLE users, products, orders, order_items, events, employees;
```

## 验证数据

```sql
SELECT 'users' AS table_name, COUNT(*) AS rows_count FROM users
UNION ALL SELECT 'products', COUNT(*) FROM products
UNION ALL SELECT 'orders', COUNT(*) FROM orders
UNION ALL SELECT 'order_items', COUNT(*) FROM order_items
UNION ALL SELECT 'events', COUNT(*) FROM events
UNION ALL SELECT 'employees', COUNT(*) FROM employees;
```

```text
+-------------+------------+
| table_name  | rows_count |
+-------------+------------+
| users       |       2000 |
| products    |        500 |
| orders      |     300000 |
| order_items |     900000 |
| events      |     600000 |
| employees   |         60 |
+-------------+------------+
```

再确认订单总额和明细一致：

```sql
SELECT COUNT(*) AS mismatch
FROM orders o
JOIN (
  SELECT order_id, ROUND(SUM(amount), 2) AS total
  FROM order_items
  GROUP BY order_id
) t ON t.order_id = o.order_id
WHERE o.total_amount <> t.total;
```

```text
+----------+
| mismatch |
+----------+
|        0 |
+----------+
```

## 几个约定

- **金额单位是元**，`DECIMAL(12,2)`；销量是件，时间是 `DATETIME`，没有时区。
- **`orders.status` 的统计口径**：本系列说 GMV 时统一用 `status IN ('paid','shipped','completed')`，不含 `pending / cancelled / refunded`。文章里每次写清楚，不让读者猜。
- **`events` 没有 `purchase` 事件**：下单行为统一看 `orders`，事件表只做浏览/加购/收藏漏斗，避免两套购买口径打架。
- **`CRC32()` 是确定性的**：同样的字符串永远得到同样的整数；`CRC32(CONCAT('order_day', n)) % 730` 把订单铺到两年里。它不是加密哈希，只用来造可复现的伪随机分布。
- **`SET NAMES utf8mb4` 不是可选项**：Docker 容器里的 `mysql` 客户端受 locale 影响，默认连接字符集可能是 `latin1`。服务端表是 `utf8mb4`，但客户端用 `latin1` 发中文，会被双重编码：`杭州` 在库里变成 6 个字符、12 个字节。脚本开头统一 `SET NAMES utf8mb4`，或者连接时加 `--default-character-set=utf8mb4`。第二篇会用 `HEX()` 把这个问题拆开看。
- **`employees` 种子数据临时关闭了外键检查**：`INSERT ... SELECT` 不保证父行先于子行写入，先关再开是初始化自引用表的常用做法。业务写入时不要这么干。

下一篇从环境开始：[（一）SQL 与 MySQL：从一条 Docker 命令到第一张表](01-sql-and-mysql.md)。
