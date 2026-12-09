# 写入与事务边界：INSERT、UPDATE、DELETE 的安全姿势

> 本文基于 MySQL 9.7.0。`ON DUPLICATE KEY UPDATE`、`REPLACE INTO`、`INSERT IGNORE` 是 MySQL 方言；MySQL 不支持 `RETURNING`。
> 系列：SQL 系列（8/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [写操作比查询危险](#写操作比查询危险)
- [生活比喻：一笔转账](#生活比喻一笔转账)
- [INSERT 的几种写法](#insert-的几种写法)
- [LAST_INSERT_ID：拿到自增主键](#last_insert_id拿到自增主键)
- [UPSERT：存在就更新，不存在就插入](#upsert存在就更新不存在就插入)
- [REPLACE 的坑](#replace-的坑)
- [UPDATE 的安全姿势](#update-的安全姿势)
- [DELETE 与分批删除](#delete-与分批删除)
- [事务：全有或全无](#事务全有或全无)
- [DDL 会隐式提交](#ddl-会隐式提交)
- [应用层的事务边界](#应用层的事务边界)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 写操作比查询危险

`SELECT` 写错了，最多是查不到或查得慢；`UPDATE` / `DELETE` 写错了，数据可能就没了。

写操作的三条底线：

1. **先 `SELECT` 再改**：用同样的 `WHERE` 查一遍，确认影响范围；
2. **能用事务就用事务**：改完先看结果，确认无误再 `COMMIT`；
3. **批量操作要分批**：避免一次锁太多行、撑爆 undo log 或主从延迟。

这一篇把 `INSERT`、`UPDATE`、`DELETE` 和事务边界放在一起讲，因为它们经常出现在同一个业务操作里。

## 生活比喻：一笔转账

转账要做两件事：

- 从 A 的账户扣 100；
- 给 B 的账户加 100。

这两步必须**一起成功或一起失败**。如果只扣了 A 的钱，B 没收到，账就乱了。

数据库事务就是保证这件事的机制：

```text
START TRANSACTION
  扣 A 100
  加 B 100
COMMIT
```

中间任何一步失败，就 `ROLLBACK`，两边都不变。`SAVEPOINT` 像“部分撤销”：一桌菜点了三道，退掉最后一道，前面两道还在。

`autocommit = 1` 时，每条 SQL 自己就是一个小事务；要跨多条语句，必须显式 `START TRANSACTION`。

## INSERT 的几种写法

单行插入：

```sql
INSERT INTO users (username, email, city, status, created_at)
VALUES ('user_x', 'user_x@example.com', '北京', 'active', NOW());
```

**显式写列名**，不要依赖表结构顺序：

```sql
-- 不推荐：列顺序变化时直接出错
INSERT INTO users VALUES (NULL, 'user_x', 'user_x@example.com', '北京', 'active', NOW());
```

多行插入比多条单行插入快得多，因为一次网络往返、一次事务：

```sql
INSERT INTO products (name, category, price, stock, created_at) VALUES
  ('测试商品-1', '图书', 29.90, 100, NOW()),
  ('测试商品-2', '图书', 39.90, 200, NOW()),
  ('测试商品-3', '图书', 49.90, 300, NOW());
```

批量大小要控制。单条 SQL 太大受 `max_allowed_packet` 限制；一次插入几十万行会长时间持锁、生成大量 undo。常见做法是每批 500～5000 行。

`INSERT ... SELECT` 把查询结果直接写进表：

```sql
INSERT INTO products_archive (product_id, name, category, price, created_at)
SELECT product_id, name, category, price, created_at
FROM products
WHERE created_at < '2023-10-01';
```

注意它会锁定源表和目标表的相应行，大表操作要分批，别在业务高峰跑。

`INSERT IGNORE` 遇到重复键不报错，而是跳过并给警告：

```sql
CREATE TEMPORARY TABLE ignore_demo (id INT PRIMARY KEY, v INT);
INSERT INTO ignore_demo VALUES (1, 10);
INSERT IGNORE INTO ignore_demo VALUES (1, 20);
SELECT * FROM ignore_demo;
```

```text
Warning (Code 1062): Duplicate entry '1' for key 'ignore_demo.PRIMARY'

+----+------+
| id | v    |
+----+------+
|  1 |   10 |
+----+------+
```

原来的 `(1, 10)` 没变，`(1, 20)` 被忽略。`INSERT IGNORE` 还会把一些其他错误降级成警告（比如严格模式下的数据截断），所以它**不是“安全的插入”**，只是“忽略冲突”。明确要更新时用 UPSERT。

## LAST_INSERT_ID：拿到自增主键

插入后想拿自增 ID：

```sql
CREATE TEMPORARY TABLE id_demo (id INT AUTO_INCREMENT PRIMARY KEY, v INT);
INSERT INTO id_demo (v) VALUES (1);
SELECT LAST_INSERT_ID() AS new_id;
INSERT INTO id_demo (v) VALUES (2), (3);
SELECT LAST_INSERT_ID() AS first_of_multi;
```

```text
+--------+
| new_id |
+--------+
|      1 |
+--------+

+----------------+
| first_of_multi |
+----------------+
|              2 |
+----------------+
```

多行插入时，`LAST_INSERT_ID()` 返回**第一批生成 ID 中的第一个**，不是最后一个。`id_demo` 里第二行是 2，第三行是 3，返回值是 2。

`LAST_INSERT_ID()` 是连接级的：A 连接插入后拿到的 ID，不会因为 B 连接插入而改变。应用里要用同一个连接/会话执行 `INSERT` 和 `LAST_INSERT_ID()`，不要插入完把连接还回池子再查。

MySQL 不支持 `INSERT ... RETURNING`：

```sql
INSERT INTO users (username, email, city, status, created_at)
VALUES ('x', 'x@example.com', '北京', 'active', NOW())
RETURNING user_id;
```

```text
ERROR 1064 (42000): You have an error in your SQL syntax; ... near 'RETURNING user_id'
```

PostgreSQL 支持 `RETURNING`，MySQL 只能用 `LAST_INSERT_ID()` 或插入后再 `SELECT`。

## UPSERT：存在就更新，不存在就插入

“存在就更新，不存在就插入”是常见需求。MySQL 用 `ON DUPLICATE KEY UPDATE`：

```sql
CREATE TEMPORARY TABLE upsert_demo (
  id INT PRIMARY KEY,
  sku VARCHAR(20) UNIQUE,
  stock INT NOT NULL
);
INSERT INTO upsert_demo VALUES (1, 'SKU-1', 10);

INSERT INTO upsert_demo VALUES (1, 'SKU-1', 5)
ON DUPLICATE KEY UPDATE stock = stock + 5;
SELECT ROW_COUNT() AS affected,
       (SELECT stock FROM upsert_demo WHERE id = 1) AS stock_after;
```

```text
+----------+-------------+
| affected | stock_after |
+----------+-------------+
|        2 |          15 |
+----------+-------------+
```

`ROW_COUNT()` 的语义：

- 插入新行：`1`；
- 更新已有行：`2`；
- 值没有变化：`0`（某些客户端配置下会是 1，看 `CLIENT_FOUND_ROWS`）。

如果要用“插入值”来更新，MySQL 8.0.19+ 推荐行别名，而不是已废弃的 `VALUES(col)`：

```sql
INSERT INTO upsert_demo VALUES (1, 'SKU-1', 100) AS new
ON DUPLICATE KEY UPDATE stock = new.stock;
SELECT ROW_COUNT() AS affected,
       (SELECT stock FROM upsert_demo WHERE id = 1) AS stock_after;
```

```text
+----------+-------------+
| affected | stock_after |
+----------+-------------+
|        2 |         100 |
+----------+-------------+
```

UPSERT 是原子操作，但高并发下多个事务同时 UPSERT 同一行可能死锁；应用要能重试。别用它代替“先查再插”的所有场景——如果逻辑复杂，显式事务 + `SELECT ... FOR UPDATE` 更清楚。

## REPLACE 的坑

`REPLACE INTO` 看起来像 UPSERT，实际语义是：**先删除冲突行，再插入新行**。

```sql
CREATE TEMPORARY TABLE replace_demo (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(100) UNIQUE,
  name VARCHAR(50)
);
INSERT INTO replace_demo (email, name) VALUES ('a@example.com', 'Alice');
SELECT id, email, name FROM replace_demo;

REPLACE INTO replace_demo (email, name) VALUES ('a@example.com', 'Alice2');
SELECT ROW_COUNT() AS affected;
SELECT id, email, name FROM replace_demo;
```

```text
+----+---------------+-------+
| id | email         | name  |
+----+---------------+-------+
|  1 | a@example.com | Alice |
+----+---------------+-------+

+----------+
| affected |
+----------+
|        2 |
+----------+

+----+---------------+--------+
| id | email         | name   |
+----+---------------+--------+
|  2 | a@example.com | Alice2 |
+----+---------------+--------+
```

`id` 从 1 变成 2。旧行被删除，新行重新分配了自增 ID。后果：

- 如果有其他表通过 `id` 引用这一行，外键可能报错或级联删除；
- 触发器会先收到 `DELETE` 再收到 `INSERT`；
- 自增 ID 产生空洞，审计日志可能对不上。

**需要更新时用 `ON DUPLICATE KEY UPDATE`，不要用 `REPLACE INTO`。**

## UPDATE 的安全姿势

一条 `UPDATE` 的标准流程：

1. 用同样的 `WHERE` 跑 `SELECT`，确认命中的行数和内容；
2. 开事务，执行 `UPDATE`；
3. 看 `ROW_COUNT()` 和结果；
4. 确认无误再 `COMMIT`，否则 `ROLLBACK`。

```sql
START TRANSACTION;
SELECT order_id, total_amount FROM orders WHERE user_id = 42 AND status = 'pending';
UPDATE orders SET status = 'cancelled' WHERE user_id = 42 AND status = 'pending';
SELECT ROW_COUNT() AS affected;
-- 确认后再 COMMIT，否则 ROLLBACK
ROLLBACK;
```

`ROW_COUNT()` 返回的是**实际发生变化**的行数。默认情况下，如果新值和旧值一样，不算变化（返回 0）；用 `CLIENT_FOUND_ROWS` 标志的客户端会返回匹配行数。

`UPDATE ... JOIN` 用另一张表的值更新本表。比如用明细汇总回填订单总额：

```sql
CREATE TEMPORARY TABLE order_demo (order_id INT PRIMARY KEY, total DECIMAL(12,2) NOT NULL DEFAULT 0);
CREATE TEMPORARY TABLE item_demo (order_id INT, amount DECIMAL(12,2));
INSERT INTO order_demo (order_id) VALUES (1), (2), (3);
INSERT INTO item_demo VALUES (1, 10.00), (1, 20.00), (2, 5.50), (3, 99.99);

UPDATE order_demo o
JOIN (SELECT order_id, SUM(amount) AS total FROM item_demo GROUP BY order_id) t
  ON t.order_id = o.order_id
SET o.total = t.total;
SELECT ROW_COUNT() AS updated;
SELECT order_id, total FROM order_demo ORDER BY order_id;
```

```text
+---------+
| updated |
+---------+
|       3 |
+---------+

+----------+-------+
| order_id | total |
+----------+-------+
|        1 | 30.00 |
|        2 |  5.50 |
|        3 | 99.99 |
+----------+-------+
```

批量更新注意：

- **尽量按主键或索引列分批**，比如 `WHERE id BETWEEN ? AND ? LIMIT 1000`；
- 更新索引列会触发索引维护，比更新普通列更贵；
- 大事务会持有大量行锁和 undo，影响其他会话；必要时拆成多批，每批提交；
- MySQL 客户端可以用 `--safe-updates`（或 `SET sql_safe_updates=1`）防止不带 `WHERE`/`LIMIT` 的更新，但应用代码不要依赖客户端参数。

## DELETE 与分批删除

`DELETE` 也是先 `SELECT` 确认范围，再执行。删大量数据时，分批删：

```sql
SET SESSION cte_max_recursion_depth = 20000;
CREATE TABLE events_demo (id INT AUTO_INCREMENT PRIMARY KEY, payload VARCHAR(20));
INSERT INTO events_demo (payload)
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 10000)
SELECT CONCAT('row-', n) FROM seq;

SELECT COUNT(*) AS before_delete FROM events_demo;
DELETE FROM events_demo ORDER BY id LIMIT 1000;
SELECT ROW_COUNT() AS deleted_first_batch;
SELECT COUNT(*) AS after_first_batch FROM events_demo;
DELETE FROM events_demo ORDER BY id LIMIT 1000;
SELECT ROW_COUNT() AS deleted_second_batch;
SELECT COUNT(*) AS after_second_batch FROM events_demo;
```

```text
+---------------+
| before_delete |
+---------------+
|         10000 |
+---------------+

+---------------------+
| deleted_first_batch |
+---------------------+
|                1000 |
+---------------------+

+-------------------+
| after_first_batch |
+-------------------+
|              9000 |
+-------------------+

+----------------------+
| deleted_second_batch |
+----------------------+
|                 1000 |
+----------------------+

+--------------------+
| after_second_batch |
+--------------------+
|               8000 |
+--------------------+
```

`DELETE ... ORDER BY ... LIMIT` 保证每次删的是同一端的行，循环执行直到 `ROW_COUNT() = 0`。不加 `ORDER BY` 的 `LIMIT` 删除也是“任意 1000 行”，分批边界不稳定。

`TRUNCATE` 和 `DELETE` 的区别：

| 操作 | 语义 | 事务 | 自增 | 触发器 | 速度 |
|------|------|------|------|--------|------|
| `DELETE` | 逐行删除 | 可回滚 | 不重置 | 触发 | 慢 |
| `TRUNCATE` | 重建表 | **隐式提交，不可回滚** | 重置 | 不触发 | 快 |

```sql
TRUNCATE TABLE events_demo;
SELECT COUNT(*) AS after_truncate FROM events_demo;
```

```text
+----------------+
| after_truncate |
+----------------+
|              0 |
+----------------+
```

实验结束清理：

```sql
DROP TABLE events_demo;
```

`TRUNCATE` 需要 `DROP` 权限，不能带 `WHERE`，不能用于有外键被引用的表。清空整张表用它，删部分数据用 `DELETE`。

软删除 vs 硬删除：

- **软删除**：加 `deleted_at` 字段，查询都带 `deleted_at IS NULL`；数据还在，能恢复，但索引、唯一约束、查询复杂度都会增加；
- **硬删除**：`DELETE` 掉，干净，但不可恢复；
- 审计要求高的业务常用软删除 + 定期归档；日志、事件表常用硬删除 + 分区/归档。

## 事务：全有或全无

用库存扣减演示：

```sql
DROP TABLE IF EXISTS inventory_demo;
CREATE TABLE inventory_demo (product_id INT PRIMARY KEY, stock INT NOT NULL);
INSERT INTO inventory_demo VALUES (1, 10), (2, 20);

START TRANSACTION;
UPDATE inventory_demo SET stock = stock - 3 WHERE product_id = 1;
SELECT product_id, stock FROM inventory_demo ORDER BY product_id;
ROLLBACK;
SELECT product_id, stock FROM inventory_demo ORDER BY product_id;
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
START TRANSACTION;
UPDATE inventory_demo SET stock = stock - 3 WHERE product_id = 1;
COMMIT;
SELECT product_id, stock FROM inventory_demo ORDER BY product_id;
```

```text
+------------+-------+
| product_id | stock |
+------------+-------+
|          1 |     7 |
|          2 |    20 |
+------------+-------+
```

实验结束清理：

```sql
DROP TABLE inventory_demo;
```

`SAVEPOINT` 可以只回滚一部分：

```sql
CREATE TEMPORARY TABLE savepoint_demo (id INT PRIMARY KEY);
START TRANSACTION;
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
    [*] --> 事务中: START TRANSACTION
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
- **事务越长，锁和 undo 越多**。不要在事务里做网络 IO、调外部服务、等用户输入；一个请求一个短事务。
- **有些语句会隐式提交**：DDL（`CREATE/ALTER/DROP/TRUNCATE`）、`LOCK TABLES` 等。下一节演示。
- **隔离级别决定你能看到什么**。MySQL 默认 `REPEATABLE READ`，第十篇用两个会话演示。

## DDL 会隐式提交

在事务里执行 DDL，前面未提交的 DML 会被一起提交：

```sql
CREATE TEMPORARY TABLE id_demo (id INT AUTO_INCREMENT PRIMARY KEY, v INT);
START TRANSACTION;
INSERT INTO id_demo (v) VALUES (99);
CREATE TABLE ddl_demo (id INT);
ROLLBACK;
SELECT COUNT(*) AS survived_after_rollback FROM id_demo WHERE v = 99;
```

```text
+-------------------------+
| survived_after_rollback |
+-------------------------+
|                       1 |
+-------------------------+
```

实验结束清理：

```sql
DROP TABLE ddl_demo;
```

`ROLLBACK` 没能撤掉 `INSERT`，因为 `CREATE TABLE` 前 MySQL 先隐式提交了当前事务。DDL 之后的 `ROLLBACK` 只能撤销 DDL 之后、下一条隐式提交之前的语句。

实践建议：

- 不要在业务事务里夹 DDL；
- 迁移脚本单独执行，和应用写入事务分开；
- 大表 `ALTER TABLE` 用在线 DDL 工具（`pt-online-schema-change`、`gh-ost`）或数据库自身的能力，先评估锁表时间。

## 应用层的事务边界

数据库事务只是工具，边界由应用决定。几条经验：

1. **一个请求一个事务**，请求结束前提交或回滚；不要跨请求、跨线程传递事务。
2. **事务里只做数据库操作**：不要在里面发 HTTP、调支付、发消息；这些操作放事务外，用幂等键或 outbox 表保证最终一致。
3. **先检查后写入要在同一事务内**：`SELECT stock` 和 `UPDATE stock` 分开两个事务，检查就失效了；要么用条件更新，要么 `SELECT ... FOR UPDATE`。
4. **捕获异常后必须回滚**：应用框架通常帮你做，但手写连接池代码要显式 `rollback()`，否则连接还回池子时事务还开着。
5. **重试要幂等**：唯一键、幂等 token、`INSERT ... ON DUPLICATE KEY UPDATE` 都能帮助重试安全。
6. **连接池参数要配套**：连接超时、查询超时、事务超时、连接最大生命周期；长事务会占住连接，拖垮整个池。

## MySQL 方言

- **`ON DUPLICATE KEY UPDATE`**：MySQL 特有；PostgreSQL 用 `INSERT ... ON CONFLICT ... DO UPDATE`。
- **`REPLACE INTO`**：MySQL 特有，语义是删除 + 插入，慎用。
- **`INSERT IGNORE`**：MySQL 特有，会把重复键等错误降级为警告。
- **没有 `RETURNING`**：用 `LAST_INSERT_ID()` 或插入后 `SELECT`。
- **`TRUNCATE` 隐式提交**：不能回滚，自增重置。
- **`ROW_COUNT()`**：MySQL 的连接函数，返回上一条 DML 影响的行数；`UPDATE` 默认只算实际变化。
- **`DELETE ... LIMIT` / `UPDATE ... LIMIT`**：MySQL 支持单表分批，标准 SQL 不保证。
- **`sql_safe_updates`**：MySQL 客户端/会话的安全开关，要求 `WHERE` 带键或 `LIMIT`；不是所有驱动默认开启。

## 本篇小结

- 写操作先 `SELECT` 确认范围，再事务内执行，确认后 `COMMIT`。
- 批量插入/更新/删除都要分批；`INSERT ... SELECT` 注意锁范围。
- `LAST_INSERT_ID()` 拿自增 ID，多行插入返回第一个；MySQL 没有 `RETURNING`。
- UPSERT 用 `ON DUPLICATE KEY UPDATE` 和行别名；`REPLACE INTO` 是删除 + 插入，会换 ID、触发级联，慎用。
- `TRUNCATE` 快但隐式提交、不可回滚；部分删除用 `DELETE ... LIMIT` 分批。
- 事务保证原子性，但不自动解决并发；DDL 会隐式提交；事务边界由应用控制，保持短小、幂等、可重试。

下一篇进入 InnoDB：[（九）InnoDB 索引：B+Tree 不是玄学](09-indexes.md)。
