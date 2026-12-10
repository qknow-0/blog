# 写入与事务边界：INSERT、UPDATE、DELETE 的安全姿势

> 本文基于 PostgreSQL 18.4。`RETURNING`、`ON CONFLICT`、事务性 DDL 是 PostgreSQL 的核心差异；`MERGE` 从 15 起支持。
> 系列：SQL 系列（8/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [写操作比查询危险](#写操作比查询危险)
- [生活比喻：一笔转账](#生活比喻一笔转账)
- [INSERT 与 RETURNING](#insert-与-returning)
- [UPSERT：ON CONFLICT](#upserton-conflict)
- [UPDATE：FROM 与批量更新](#updatefrom-与批量更新)
- [DELETE 与分批删除](#delete-与分批删除)
- [TRUNCATE 与 COPY](#truncate-与-copy)
- [事务：全有或全无](#事务全有或全无)
- [DDL 也是事务性的](#ddl-也是事务性的)
- [应用层的事务边界](#应用层的事务边界)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 写操作比查询危险

`SELECT` 写错了，最多是查不到或查得慢；`UPDATE` / `DELETE` 写错了，数据可能就没了。

写操作的三条底线：

1. **先 `SELECT` 再改**：用同样的 `WHERE` 查一遍，确认影响范围；
2. **能用事务就用事务**：改完先看结果，确认无误再 `COMMIT`；
3. **批量操作要分批**：避免一次锁太多行、撑爆 WAL/undo 或拖慢复制。

这一篇把 `INSERT`、`UPDATE`、`DELETE` 和事务边界放在一起讲，因为它们经常出现在同一个业务操作里。

## 生活比喻：一笔转账

转账要做两件事：

- 从 A 的账户扣 100；
- 给 B 的账户加 100。

这两步必须**一起成功或一起失败**。如果只扣了 A 的钱，B 没收到，账就乱了。

数据库事务就是保证这件事的机制：

```text
BEGIN
  扣 A 100
  加 B 100
COMMIT
```

中间任何一步失败，就 `ROLLBACK`，两边都不变。`SAVEPOINT` 像“部分撤销”：一桌菜点了三道，退掉最后一道，前面两道还在。

psql 默认自动提交（autocommit）；要跨多条语句，必须显式 `BEGIN`。

## INSERT 与 RETURNING

单行插入：

```sql
INSERT INTO users (username, email, city, status, created_at)
VALUES ('user_x', 'user_x@example.com', '北京', 'active', now());
```

**显式写列名**，不要依赖表结构顺序：

```sql
-- 不推荐：列顺序变化时直接出错
INSERT INTO users VALUES (NULL, 'user_x', 'user_x@example.com', '北京', 'active', now());
```

多行插入比多条单行插入快得多，因为一次网络往返、一次事务：

```sql
INSERT INTO products (name, category, price, stock, created_at) VALUES
  ('测试商品-1', '图书', 29.90, 100, now()),
  ('测试商品-2', '图书', 39.90, 200, now()),
  ('测试商品-3', '图书', 49.90, 300, now());
```

PostgreSQL 用 `RETURNING` 直接拿插入/更新的结果，不需要 `LAST_INSERT_ID()`：

```sql
INSERT INTO products (name, category, price, stock, created_at)
VALUES ('测试商品-4', '图书', 59.90, 400, now())
RETURNING product_id, name, price;
```

```text
+------------+------------+-------+
| product_id |    name    | price |
+------------+------------+-------+
|        501 | 测试商品-4 | 59.90 |
+------------+------------+-------+
```

`RETURNING` 可以返回任意列、表达式，甚至 `*`。批量插入时返回每一行：

```sql
INSERT INTO products (name, category, price, stock, created_at)
VALUES
  ('测试商品-5', '图书', 69.90, 500, now()),
  ('测试商品-6', '图书', 79.90, 600, now())
RETURNING product_id, name;
```

`COPY` 是 PostgreSQL 批量导入的最快方式（服务端 `COPY` 或客户端 `\copy`）：

```sql
COPY products (name, category, price, stock, created_at)
FROM '/path/products.csv' WITH (FORMAT csv, HEADER true);
```

`COPY` 不是 SQL 标准，但做数据迁移/初始化非常常用；权限和文件路径受服务端限制。

## UPSERT：ON CONFLICT

“存在就更新，不存在就插入”用 `ON CONFLICT`：

```sql
CREATE TEMP TABLE upsert_demo (
  id INT PRIMARY KEY,
  sku TEXT UNIQUE,
  stock INT NOT NULL
);
INSERT INTO upsert_demo VALUES (1, 'SKU-1', 10);

INSERT INTO upsert_demo VALUES (1, 'SKU-1', 5)
ON CONFLICT (id) DO UPDATE
SET stock = upsert_demo.stock + EXCLUDED.stock
RETURNING id, stock;
```

```text
+----+-------+
| id | stock |
+----+-------+
|  1 |    15 |
+----+-------+
```

`EXCLUDED` 是“本次试图插入的那一行”的别名。也可以用 `ON CONFLICT (sku)` 指定冲突键；不指定列时，任何唯一约束冲突都会触发。

用插入值覆盖：

```sql
INSERT INTO upsert_demo VALUES (1, 'SKU-1', 100)
ON CONFLICT (id) DO UPDATE
SET stock = EXCLUDED.stock
RETURNING id, stock;
```

```text
+----+-------+
| id | stock |
+----+-------+
|  1 |   100 |
+----+-------+
```

忽略冲突：

```sql
INSERT INTO upsert_demo VALUES (1, 'SKU-1', 999)
ON CONFLICT (id) DO NOTHING;
```

这相当于 MySQL 的 `INSERT IGNORE`，但语义更明确：只忽略冲突，不会把其他错误静默掉。执行后可以用 `RETURNING` 判断是否真的插入了：

```sql
INSERT INTO upsert_demo (id, sku, stock) VALUES (2, 'SKU-2', 50)
RETURNING id, sku, stock;
```

```text
+----+-------+-------+
| id |  sku  | stock |
+----+-------+-------+
|  2 | SKU-2 |    50 |
+----+-------+-------+
```

PostgreSQL 15+ 还有 `MERGE`，适合“源表 → 目标表”的批量同步：

```sql
MERGE INTO products p
USING staging_products s ON p.product_id = s.product_id
WHEN MATCHED THEN UPDATE SET price = s.price, stock = s.stock
WHEN NOT MATCHED THEN INSERT (name, category, price, stock, created_at)
VALUES (s.name, s.category, s.price, s.stock, now());
```

`MERGE` 的并发语义和锁行为要仔细评估；单行 UPSERT 用 `ON CONFLICT` 更简单。

## UPDATE：FROM 与批量更新

一条 `UPDATE` 的标准流程：

1. 用同样的 `WHERE` 跑 `SELECT`，确认命中的行数和内容；
2. 开事务，执行 `UPDATE ... RETURNING`；
3. 看返回行和结果；
4. 确认无误再 `COMMIT`，否则 `ROLLBACK`。

```sql
BEGIN;
SELECT order_id, total_amount FROM orders WHERE user_id = 42 AND status = 'pending';
UPDATE orders SET status = 'cancelled'
WHERE user_id = 42 AND status = 'pending'
RETURNING order_id;
-- 确认后再 COMMIT，否则 ROLLBACK
ROLLBACK;
```

`UPDATE ... FROM` 用另一张表的值更新本表。比如用明细汇总回填订单总额：

```sql
CREATE TEMP TABLE order_demo (order_id INT PRIMARY KEY, total NUMERIC(12,2) NOT NULL DEFAULT 0);
CREATE TEMP TABLE item_demo (order_id INT, amount NUMERIC(12,2));
INSERT INTO order_demo (order_id) VALUES (1), (2), (3);
INSERT INTO item_demo VALUES (1, 10.00), (1, 20.00), (2, 5.50), (3, 99.99);

UPDATE order_demo o
SET total = t.total
FROM (
  SELECT order_id, SUM(amount) AS total
  FROM item_demo
  GROUP BY order_id
) t
WHERE t.order_id = o.order_id
RETURNING o.order_id, o.total;
```

```text
+----------+-------+
| order_id | total |
+----------+-------+
|        1 | 30.00 |
|        2 |  5.50 |
|        3 | 99.99 |
+----------+-------+
```

批量更新注意：

- **尽量按主键或索引列分批**，比如 `WHERE id BETWEEN ? AND ?`；
- 更新索引列会触发索引维护，比更新普通列更贵；
- 大事务会持有大量行锁和 WAL，影响其他会话；必要时拆成多批，每批提交；
- PostgreSQL 没有 `UPDATE ... LIMIT`；要分批就用 `WHERE id IN (SELECT ... LIMIT n)` 或 `ctid` 子查询。

## DELETE 与分批删除

`DELETE` 也是先 `SELECT` 确认范围，再执行。删大量数据时，分批删：

```sql
CREATE TEMP TABLE events_demo (
  id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  payload TEXT
);
INSERT INTO events_demo (payload)
SELECT 'row-' || n FROM generate_series(1, 10000) n;

SELECT COUNT(*) AS before_delete FROM events_demo;
DELETE FROM events_demo
WHERE id IN (SELECT id FROM events_demo ORDER BY id LIMIT 1000);
SELECT COUNT(*) AS after_first_batch FROM events_demo;
DELETE FROM events_demo
WHERE id IN (SELECT id FROM events_demo ORDER BY id LIMIT 1000);
SELECT COUNT(*) AS after_second_batch FROM events_demo;
```

```text
+---------------+
| before_delete |
+---------------+
|         10000 |
+---------------+

DELETE 1000
+-------------------+
| after_first_batch |
+-------------------+
|              9000 |
+-------------------+

DELETE 1000
+--------------------+
| after_second_batch |
+--------------------+
|               8000 |
+--------------------+
```

psql 的命令标签 `DELETE 1000` 就是删除行数；应用里可以用 `cursor.rowcount` 或 `RETURNING`。

`DELETE ... USING` 可以按另一张表删：

```sql
DELETE FROM order_items oi
USING orders o
WHERE oi.order_id = o.order_id
  AND o.status = 'cancelled';
```

`DELETE` 的批量删除要注意：

- 删除会留下死 tuple，需要 `VACUUM` 回收；大量删除后 `VACUUM`/autovacuum 可能跟不上；
- 外键引用会让删除失败，或用 `ON DELETE CASCADE`；
- 大批量删除拆批，避免长事务和复制延迟；
- 软删除（`deleted_at`）和硬删除的取舍见第十三篇。

## TRUNCATE 与 COPY

`TRUNCATE` 清空整张表，比逐行 `DELETE` 快：

```sql
TRUNCATE events_demo RESTART IDENTITY;
SELECT COUNT(*) AS after_truncate FROM events_demo;
```

```text
+----------------+
| after_truncate |
+----------------+
|              0 |
+----------------+
```

和 MySQL 不同，PostgreSQL 的 `TRUNCATE` **是事务性的**：

```sql
BEGIN;
TRUNCATE events_demo;
ROLLBACK;
SELECT COUNT(*) FROM events_demo;
```

回滚后数据还在。`RESTART IDENTITY` 重置 identity 序列；`CASCADE` 会级联清空引用表，慎用。

`COPY` 是批量导入/导出的最快方式：

```sql
COPY products TO '/tmp/products.csv' WITH (FORMAT csv, HEADER true);
COPY products FROM '/tmp/products.csv' WITH (FORMAT csv, HEADER true);
```

服务端 `COPY` 需要超级用户或 `pg_write_server_files` 角色；普通应用用 `\copy`（客户端）或驱动提供的 `copy_expert`/`copy` API。

## 事务：全有或全无

用库存扣减演示：

```sql
DROP TABLE IF EXISTS inventory_app;
CREATE TABLE inventory_app (product_id INT PRIMARY KEY, stock INT NOT NULL);
INSERT INTO inventory_app VALUES (1, 10), (2, 20);

BEGIN;
UPDATE inventory_app SET stock = stock - 3 WHERE product_id = 1;
SELECT product_id, stock FROM inventory_app ORDER BY product_id;
ROLLBACK;
SELECT product_id, stock FROM inventory_app ORDER BY product_id;
```

```text
-- 事务内
+------------+-------+
| product_id | stock |
+------------+-------+
|          1 |     7 |
|          2 |    20 |
+------------+-------+

-- ROLLBACK 后
+------------+-------+
| product_id | stock |
+------------+-------+
|          1 |    10 |
|          2 |    20 |
+------------+-------+
```

把 `ROLLBACK` 换成 `COMMIT`，结果就保留下来：

```sql
BEGIN;
UPDATE inventory_app SET stock = stock - 3 WHERE product_id = 1;
COMMIT;
SELECT product_id, stock FROM inventory_app ORDER BY product_id;
```

```text
+------------+-------+
| product_id | stock |
+------------+-------+
|          1 |     7 |
|          2 |    20 |
+------------+-------+
```

`SAVEPOINT` 可以只回滚一部分：

```sql
CREATE TEMP TABLE savepoint_demo (id INT PRIMARY KEY);
BEGIN;
INSERT INTO savepoint_demo VALUES (1);
SAVEPOINT sp1;
INSERT INTO savepoint_demo VALUES (2);
ROLLBACK TO SAVEPOINT sp1;
COMMIT;
SELECT * FROM savepoint_demo;
```

```text
+----+
| id |
+----+
|  1 |
+----+
```

事务的生命周期：

```mermaid
stateDiagram-v2
    [*] --> 事务中: BEGIN
    事务中 --> 事务中: INSERT / UPDATE / DELETE
    事务中 --> 保存点: SAVEPOINT sp1
    保存点 --> 事务中: ROLLBACK TO sp1
    事务中 --> 已提交: COMMIT
    事务中 --> 已回滚: ROLLBACK
    已提交 --> [*]
    已回滚 --> [*]
```

几个重要事实：

- **事务不会自动解决并发问题**。两个事务同时读 `stock=10`，都减 3，最后可能是 7 而不是 4；要么用 `SELECT ... FOR UPDATE` 锁行，要么用原子条件更新 `UPDATE ... SET stock = stock - 3 WHERE stock >= 3`。第十一篇展开。
- **PostgreSQL 默认 `READ COMMITTED`**：同一事务里的两条语句可能看到不同快照；要事务级快照用 `REPEATABLE READ`（第十篇）。
- **事务越长，锁和 WAL 越多**。不要在事务里做网络 IO、调外部服务、等用户输入；一个请求一个短事务。
- **DDL 默认也在事务里**：`CREATE/ALTER/DROP/TRUNCATE` 可以回滚，这是 PostgreSQL 和 MySQL 的重要差异。

## DDL 也是事务性的

在 PostgreSQL 里，DDL 和 DML 一样受事务控制：

```sql
CREATE TEMP TABLE ddl_tx_demo (id INT PRIMARY KEY);
BEGIN;
INSERT INTO ddl_tx_demo VALUES (99);
CREATE TABLE ddl_should_vanish (id INT);
ROLLBACK;
SELECT COUNT(*) AS survived FROM ddl_tx_demo;
SELECT to_regclass('public.ddl_should_vanish') AS table_after_rollback;
```

```text
+----------+
| survived |
+----------+
|        0 |
+----------+

+----------------------+
| table_after_rollback |
+----------------------+
| NULL                 |
+----------------------+
```

`ROLLBACK` 同时撤销了 `INSERT` 和 `CREATE TABLE`。这意味着：

- 迁移脚本可以包在一个事务里，失败自动回滚（但 `CREATE INDEX CONCURRENTLY` 等少数语句不能在事务块里执行）；
- 不要在一个大事务里混入大量 DML 和 DDL，否则锁和 WAL 会很大；
- 迁移仍要单独评审、单独执行，不能因为“能回滚”就随意改生产表。

## 应用层的事务边界

数据库事务只是工具，边界由应用决定。几条经验：

1. **一个请求一个事务**，请求结束前提交或回滚；不要跨请求、跨线程传递事务。
2. **事务里只做数据库操作**：不要在里面发 HTTP、调支付、发消息；这些操作放事务外，用幂等键或 outbox 表保证最终一致。
3. **先检查后写入要在同一事务内**：`SELECT stock` 和 `UPDATE stock` 分开两个事务，检查就失效了；要么用条件更新，要么 `SELECT ... FOR UPDATE`。
4. **捕获异常后必须回滚**：应用框架通常帮你做，但手写连接池代码要显式 `rollback()`，否则连接还回池子时事务还开着。
5. **重试要幂等**：唯一键、幂等 token、`INSERT ... ON CONFLICT` 都能帮助重试安全。
6. **连接池参数要配套**：连接超时、查询超时、事务超时、连接最大生命周期；长事务会占住连接，拖垮整个池。

## PostgreSQL 方言

- **`RETURNING`**：`INSERT/UPDATE/DELETE` 直接返回结果；MySQL 没有，只能靠 `LAST_INSERT_ID()` 或再查一次。
- **`ON CONFLICT`**：UPSERT/忽略冲突的标准写法；`EXCLUDED` 表示待插入行。
- **没有 `REPLACE INTO` / `INSERT IGNORE`**：用 `ON CONFLICT DO UPDATE` / `DO NOTHING`。
- **`MERGE`**：PostgreSQL 15+，适合批量同步。
- **没有 `UPDATE ... LIMIT` / `DELETE ... LIMIT`**：用 `WHERE id IN (SELECT ... LIMIT n)` 分批。
- **DDL 事务性**：`CREATE/ALTER/DROP/TRUNCATE` 可以回滚；`CREATE INDEX CONCURRENTLY` 等例外。
- **`TRUNCATE` 可回滚**：`RESTART IDENTITY` 重置序列，`CASCADE` 级联。
- **`COPY`**：批量导入/导出的最快方式；服务端 `COPY` 与客户端 `\copy` 权限不同。

## 本篇小结

- 写操作先 `SELECT` 确认范围，再事务内执行，确认后 `COMMIT`。
- `RETURNING` 直接拿插入/更新结果；批量导入用 `COPY`。
- UPSERT 用 `ON CONFLICT ... DO UPDATE`，忽略冲突用 `DO NOTHING`；没有 `REPLACE INTO`。
- `UPDATE ... FROM` / `DELETE ... USING` 是多表写入的常用形式；分批删除用 `WHERE id IN (SELECT ... LIMIT n)`。
- PostgreSQL 的 DDL 和 `TRUNCATE` 都是事务性的，可以回滚；这是和 MySQL 的重要差异。
- 事务保证原子性，但不自动解决并发；事务边界由应用控制，保持短小、幂等、可重试。

下一篇进入 PostgreSQL 存储与索引：[（九）PostgreSQL 索引：B-Tree 与堆表](09-indexes.md)。
