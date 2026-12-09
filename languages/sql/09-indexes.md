# InnoDB 索引：B+Tree 不是玄学

> 本文基于 MySQL 9.7.0。`EXPLAIN ANALYZE` 从 8.0.18 起支持；skip scan 从 8.0.13 起支持；不可见索引从 8.0 起支持。
> 系列：SQL 系列（9/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [索引不是越多越好](#索引不是越多越好)
- [生活比喻：图书馆的目录卡](#生活比喻图书馆的目录卡)
- [B+Tree 与 InnoDB 页](#btree-与-innodb-页)
- [聚簇索引：主键就是表](#聚簇索引主键就是表)
- [二级索引：为什么存主键](#二级索引为什么存主键)
- [回表与覆盖索引](#回表与覆盖索引)
- [最左前缀与 skip scan](#最左前缀与-skip-scan)
- [索引选择性](#索引选择性)
- [索引失效的几种写法](#索引失效的几种写法)
- [EXPLAIN 字段速读](#explain-字段速读)
- [实验：加索引前后](#实验加索引前后)
- [索引设计清单](#索引设计清单)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 索引不是越多越好

索引让查询变快，但不是免费的：

- 每个索引都是一棵 B+Tree，占磁盘和内存；
- 插入、更新、删除要维护所有相关索引，写越慢；
- 优化器要在多个索引之间选，索引太多反而增加决策成本；
- 低选择性的索引（比如性别、状态）可能根本不会被用。

索引的核心问题是：**为哪些查询、按什么顺序、建哪些列**。这一篇从 InnoDB 的存储结构讲起，再用 30 万行订单做加索引前后的对照实验。

## 生活比喻：图书馆的目录卡

图书馆的书不是按书名随便堆的：

- **聚簇索引**：书架本身按书号排列，书就在书架上；按书号找书，直接走到对应位置；
- **二级索引**：另外一本“按作者查书”的目录卡，卡片上写着“作者 → 书号”，先查目录拿到书号，再去书架取书；
- **回表**：查目录拿到书号后，还要去书架取书；
- **覆盖索引**：目录卡上已经写了我需要的全部信息（比如作者和出版年份），不用再去书架。

数据库的 B+Tree 就是这套目录系统。索引不是“把数据复制一份”，而是维护一个**有序的查找结构**。

## B+Tree 与 InnoDB 页

InnoDB 以**页**为单位读写，默认一页 16KB。B+Tree 的节点就是页：

```mermaid
flowchart TB
    ROOT["根页<br/>key 范围指针"]
    I1["内部页<br/>1 ～ 500"]
    I2["内部页<br/>501 ～ 1000"]
    L1["叶子页<br/>主键 1 ～ 250<br/>整行数据"]
    L2["叶子页<br/>主键 251 ～ 500<br/>整行数据"]
    L3["叶子页<br/>主键 501 ～ 750<br/>整行数据"]
    L4["叶子页<br/>主键 751 ～ 1000<br/>整行数据"]
    ROOT --> I1
    ROOT --> I2
    I1 --> L1
    I1 --> L2
    I2 --> L3
    I2 --> L4
    L1 <--> L2
    L2 <--> L3
    L3 <--> L4
```

B+Tree 的特点：

- 非叶子节点只存 key 和指针，不存数据，所以一页能放很多 key，树很“矮”；
- 所有数据都在叶子节点，叶子节点之间用双向链表连接，范围查询（`BETWEEN`、`>=`、`ORDER BY`）很高效；
- 千万级表通常 3～4 层，查一行最多几次页读取；
- 页在 buffer pool 里缓存，命中内存时几乎不碰磁盘。

和 B-Tree 的区别：B-Tree 的非叶子节点也存数据，范围查询要中序遍历；B+Tree 把数据都放叶子并用链表串起来，更适合数据库的范围扫描。哈希索引只适合等值查询，不支持范围，InnoDB 的自适应哈希索引是另一层优化，不是用户建的索引。

## 聚簇索引：主键就是表

InnoDB 的表**本身**就是一棵按主键组织的 B+Tree，叫聚簇索引（clustered index）：

- 叶子节点存整行数据；
- 按主键顺序排列，所以主键范围查询很快；
- 没有主键时，InnoDB 用隐藏的 6 字节 row ID 组织；
- 有多个唯一非空索引时，选第一个作为聚簇键。

这就是为什么主键选择很重要：

- **自增 BIGINT**：插入总是追加到最右叶子，页分裂少，索引紧凑；
- **随机 UUID**：插入位置随机，页分裂多，缓存命中率低；
- **长字符串主键**：聚簇索引和所有二级索引都会变大。

`orders` 的主键是 `order_id BIGINT UNSIGNED AUTO_INCREMENT`，插入有序，范围扫描友好。

## 二级索引：为什么存主键

二级索引（secondary index）是另一棵 B+Tree，叶子节点存的是**索引列 + 主键值**，不是行地址。

```mermaid
flowchart LR
    Q["WHERE user_id = 42"] --> S["二级索引<br/>idx_orders_user_created<br/>叶子: (user_id, created_at, order_id)"]
    S -->|"拿到 order_id"| C["聚簇索引 PRIMARY<br/>叶子: 整行数据"]
    C --> R["返回 total_amount 等列"]
    S -. "覆盖索引：只查 user_id, created_at" .-> R2["无需回表"]
```

为什么存主键而不是物理地址？

- 行可能因为页分裂而移动，物理地址不稳定；
- 主键是稳定的逻辑标识，行移动后二级索引不用改；
- 代价是二级索引可能比想象中大：主键越长，每个二级索引条目越大。

如果主键是 `BIGINT`（8 字节），二级索引条目就是“索引列 + 8 字节主键”；如果主键是 `CHAR(36)` 的 UUID，每个二级索引都要多存 36 字节，几千万行就是几个 GB 的差距。

## 回表与覆盖索引

通过二级索引查数据，通常要两步：

1. 在二级索引找到主键；
2. 用主键去聚簇索引取整行。

第二步叫**回表**。回表是随机 IO，行数多时很贵。

如果查询需要的列都在二级索引里，就不用回表，这叫**覆盖索引**（covering index）：

```sql
-- 覆盖索引：只查 user_id, created_at，索引里都有
SELECT user_id, created_at
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```sql
-- 非覆盖：还要 total_amount，必须回表
SELECT order_id, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

用 `EXPLAIN` 看 `Extra`：

```text
-- 覆盖索引
Extra: Backward index scan; Using index

-- 非覆盖
Extra: Backward index scan
```

`Using index` 表示“只读索引，不回表”。实测耗时（`EXPLAIN ANALYZE`，整理成树）：

```text
-- 覆盖索引
-> Limit: 10 row(s)  (cost=15.7 rows=10) (actual time=0.0849..0.0989 rows=10 loops=1)
    -> Covering index lookup on orders using idx_orders_user_created (user_id = 42) (reverse)
       (cost=15.7 rows=154) (actual time=0.0758..0.0893 rows=10 loops=1)

-- 非覆盖
-> Limit: 10 row(s)  (cost=53.9 rows=10) (actual time=0.972..0.974 rows=10 loops=1)
    -> Index lookup on orders using idx_orders_user_created (user_id = 42) (reverse)
       (cost=53.9 rows=154) (actual time=0.971..0.972 rows=10 loops=1)
```

10 行数据，覆盖索引 0.099ms，非覆盖 0.974ms，差约 10 倍。行数越多、回表越随机，差距越大。

写查询时，如果某个高频查询只需要少数几列，可以考虑把这些列放进联合索引，做成覆盖索引；但别为了覆盖所有查询把索引建得太宽——索引也是要维护的。

## 最左前缀与 skip scan

为了能反复加删索引，先复制一张不带二级索引的订单表，再建联合索引：

```sql
DROP TABLE IF EXISTS orders_index_demo;
CREATE TABLE orders_index_demo (
  order_id BIGINT UNSIGNED NOT NULL,
  user_id BIGINT UNSIGNED NOT NULL,
  status ENUM('pending','paid','shipped','completed','cancelled','refunded') NOT NULL,
  total_amount DECIMAL(12,2) NOT NULL,
  created_at DATETIME NOT NULL,
  paid_at DATETIME NULL,
  PRIMARY KEY (order_id)
) ENGINE=InnoDB;
INSERT INTO orders_index_demo SELECT * FROM orders;

ALTER TABLE orders_index_demo ADD INDEX idx_user_created (user_id, created_at);
ANALYZE TABLE orders_index_demo;
```

联合索引 `(user_id, created_at)` 的排序是：先按 `user_id`，`user_id` 相同再按 `created_at`。所以它能支持：

- `WHERE user_id = 42`：用最左列；
- `WHERE user_id = 42 AND created_at >= '2025-01-01'`：两列都用；
- `ORDER BY user_id, created_at`：索引顺序；
- `WHERE created_at >= ...`：**传统上**用不了最左前缀。

看实际执行计划：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT order_id FROM orders_index_demo
WHERE user_id = 42 AND created_at >= '2025-01-01';
```

```text
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+------+----------+--------------------------+
| id | select_type | table             | partitions | type  | possible_keys    | key              | key_len | ref  | rows | filtered | Extra                    |
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+------+----------+--------------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | range | idx_user_created | idx_user_created | 13      | NULL |   67 |   100.00 | Using where; Using index |
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+------+----------+--------------------------+
```

`key_len = 13` 表示两列都用上了（`user_id` 8 字节 + `created_at` 5 字节）。只查 `user_id` 时 `key_len = 8`。

那 `WHERE created_at >= ...` 呢？在 MySQL 8.0.13+ 上，优化器可能用 **skip scan**：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT order_id FROM orders_index_demo
WHERE created_at >= '2025-12-01';
```

```text
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+-------+----------+----------------------------------------+
| id | select_type | table             | partitions | type  | possible_keys    | key              | key_len | ref  | rows  | filtered | Extra                                  |
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+-------+----------+----------------------------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | range | idx_user_created | idx_user_created | 13      | NULL | 99688 |   100.00 | Using where; Using index for skip scan |
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+-------+----------+----------------------------------------+
```

`Using index for skip scan` 的意思是：既然 `user_id` 只有约 2000 个不同值，优化器就“跳过”每个 `user_id`，在每个 `user_id` 内部用 `created_at` 做范围查找。它避免了全表扫描，但仍然扫了约 99,688 行。

结论：

- **最左前缀仍然是联合索引设计的基本原则**：等值条件放左边，范围条件放右边；
- skip scan 是优化器的补救，不是“随便建索引都能用”；
- 第一列基数很低（比如只有几个值）时 skip scan 效果较好；第一列基数很高时，skip scan 可能比全表扫描还慢。

## 索引选择性

选择性 = 不同值个数 / 总行数。选择性越高，索引越能快速缩小范围。

```sql
SHOW INDEX FROM orders;
```

```text
+--------+------------+---------------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table  | Non_unique | Key_name                  | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+--------+------------+---------------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| orders |          0 | PRIMARY                   |            1 | order_id    | A         |      299199 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_orders_user_created   |            1 | user_id     | A         |        2032 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_orders_user_created   |            2 | created_at  | A         |      268938 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_orders_status_created |            1 | status      | A         |           5 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_orders_status_created |            2 | created_at  | A         |      294923 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
+--------+------------+---------------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
```

- `status` 的 cardinality 是 5：只有 6 个状态，选择性很低；
- `user_id` 的 cardinality 约 2032：接近 2000 个用户，选择性高；
- 联合索引第二列的 cardinality 接近总行数，因为第一列已经把范围缩小了。

低选择性列单独建索引通常没意义。比如 `WHERE status = 'completed'` 命中 70% 的行，优化器可能觉得全表扫描更便宜：

```text
+----+-------------+--------+------------+------+---------------------------+---------------------------+---------+-------+--------+----------+-----------------------+
| id | select_type | table  | partitions | type | possible_keys             | key                       | key_len | ref   | rows   | filtered | Extra                 |
+----+-------------+--------+------------+------+---------------------------+---------------------------+---------+-------+--------+----------+-----------------------+
|  1 | SIMPLE      | orders | NULL       | ref  | idx_orders_status_created | idx_orders_status_created | 1       | const | 149651 |   100.00 | Using index condition |
+----+-------------+--------+------------+------+---------------------------+---------------------------+---------+-------+--------+----------+-----------------------+
```

即使走了索引，也要回表 14.9 万次，未必比全表扫描快。低选择性列适合放在**联合索引的非第一列**，配合高选择性列或范围条件：

```text
EXPLAIN ... WHERE status = 'completed' AND created_at >= '2025-12-01';
-> type=range, key=idx_orders_status_created, rows=16786
```

`status` 缩小到 70%，`created_at` 再缩小到 1.6 万行，索引才真正有用。

## 索引失效的几种写法

### 函数作用在列上

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT order_id FROM orders_index_demo
WHERE DATE(created_at) = '2025-12-01';
```

```text
+----+-------------+-------------------+------------+-------+---------------+------------------+---------+------+--------+----------+--------------------------+
| id | select_type | table             | partitions | type  | possible_keys | key              | key_len | ref  | rows   | filtered | Extra                    |
+----+-------------+-------------------+------------+-------+---------------+------------------+---------+------+--------+----------+--------------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | index | NULL          | idx_user_created | 13      | NULL | 299096 |   100.00 | Using where; Using index |
+----+-------------+-------------------+------------+-------+---------------+------------------+---------+------+--------+----------+--------------------------+
```

`type = index` 是**全索引扫描**，不是范围查找。`DATE(created_at)` 对每一行都要算，B+Tree 无法按函数结果定位。

改写成范围：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT order_id FROM orders_index_demo
WHERE created_at >= '2025-12-01' AND created_at < '2025-12-02';
```

```text
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+-------+----------+----------------------------------------+
| id | select_type | table             | partitions | type  | possible_keys    | key              | key_len | ref  | rows  | filtered | Extra                                  |
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+-------+----------+----------------------------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | range | idx_user_created | idx_user_created | 13      | NULL | 33226 |   100.00 | Using where; Using index for skip scan |
+----+-------------+-------------------+------------+-------+------------------+------------------+---------+------+-------+----------+----------------------------------------+
```

`type = range`，能用索引定位。原则：**把函数作用在常量上，不要作用在列上**。

### 隐式类型转换

`user_id` 是 `BIGINT UNSIGNED`，传字符串 `'42'` 会怎样？

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT order_id FROM orders_index_demo
WHERE user_id = '42';
```

```text
+----+-------------+-------------------+------------+------+------------------+------------------+---------+-------+------+----------+--------------------------+
| id | select_type | table             | partitions | type | possible_keys    | key              | key_len | ref   | rows | filtered | Extra                    |
+----+-------------+-------------------+------------+------+------------------+------------------+---------+-------+------+----------+--------------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | ref  | idx_user_created | idx_user_created | 8       | const |  154 |   100.00 | Using where; Using index |
+----+-------------+-------------------+------------+------+------------------+------------------+---------+-------+------+----------+--------------------------+
```

常量 `'42'` 被转成数字，索引仍然可用。**危险的是反过来**：列是字符串，传数字，或者两表连接列类型不一致，MySQL 会对**列**做转换，索引失效。

### 前导模糊 LIKE

```sql
-- 能用索引：前缀确定
WHERE username LIKE 'user_1%'

-- 不能用索引：前导 %
WHERE username LIKE '%123%'
```

`LIKE '%xxx'` 无法在 B+Tree 上定位起点，只能扫。需要全文检索/倒排索引时，别硬用 B+Tree。

### OR、NOT、!=

- `OR` 两边都有索引时，可能走 index merge；否则容易全表扫描；
- `NOT IN`、`!=`、`NOT LIKE` 通常无法有效利用索引；
- 范围很宽的条件（比如 `created_at > '2000-01-01'`）可能直接全表扫描。

遇到这些写法，先 `EXPLAIN`，不要凭感觉。

## EXPLAIN 字段速读

`EXPLAIN FORMAT=TRADITIONAL` 的列很多，日常先看五个：

| 列 | 看什么 |
|----|--------|
| `type` | 访问类型：`const` > `eq_ref` > `ref` > `range` > `index` > `ALL`，越左越好 |
| `key` | 实际使用的索引；`NULL` 表示没用索引 |
| `key_len` | 索引使用了多少字节；联合索引可判断用了几列 |
| `rows` | 优化器估计要扫多少行；不是精确值 |
| `Extra` | `Using index`（覆盖）、`Using where`（回表后过滤）、`Using filesort`（额外排序）、`Using temporary`（临时表）、`Using index condition`（ICP） |

`type` 的常见值：

- `const`：主键/唯一索引等值查一行；
- `eq_ref`：连接时被驱动表用主键/唯一索引查一行；
- `ref`：普通索引等值查多行；
- `range`：索引范围扫描；
- `index`：全索引扫描；
- `ALL`：全表扫描。

MySQL 9.7 默认 `explain_format = TREE`，直接 `EXPLAIN` 是树形；想看传统表格用 `FORMAT=TRADITIONAL`。`EXPLAIN ANALYZE` 会实际执行并给出 `actual time`、`rows`、`loops`，比估算更可靠。

## 实验：加索引前后

沿用前面准备好的 `orders_index_demo`，先把联合索引删掉，回到无索引状态：

```sql
ALTER TABLE orders_index_demo DROP INDEX idx_user_created;
ANALYZE TABLE orders_index_demo;
```

没有二级索引时：

```sql
EXPLAIN ANALYZE
SELECT order_id, total_amount
FROM orders_index_demo
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```text
-> Limit: 10 row(s)  (cost=30185 rows=10) (actual time=31.4..31.4 rows=10 loops=1)
    -> Sort: orders_index_demo.created_at DESC, limit input to 10 row(s) per chunk  (cost=30185 rows=299199) (actual time=31.4..31.4 rows=10 loops=1)
        -> Filter: (orders_index_demo.user_id = 42)  (cost=30185 rows=299199) (actual time=0.415..31.2 rows=154 loops=1)
            -> Table scan on orders_index_demo  (cost=30185 rows=299199) (actual time=0.283..26.2 rows=300000 loops=1)
```

```text
+----+-------------+-------------------+------------+------+---------------+------+---------+------+--------+----------+-----------------------------+
| id | select_type | table             | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra                       |
+----+-------------+-------------------+------------+------+---------------+------+---------+------+--------+----------+-----------------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 299199 |    10.00 | Using where; Using filesort |
+----+-------------+-------------------+------------+------+---------------+------+---------+------+--------+----------+-----------------------------+
```

全表扫描 30 万行，再用 filesort 排序，实际 31.4ms。

加联合索引：

```sql
ALTER TABLE orders_index_demo ADD INDEX idx_user_created (user_id, created_at);
ANALYZE TABLE orders_index_demo;
```

再跑同样的查询：

```text
-> Limit: 10 row(s)  (cost=53.9 rows=10) (actual time=0.485..0.629 rows=10 loops=1)
    -> Index lookup on orders_index_demo using idx_user_created (user_id = 42) (reverse)
       (cost=53.9 rows=154) (actual time=0.478..0.621 rows=10 loops=1)
```

```text
+----+-------------+-------------------+------------+------+------------------+------------------+---------+-------+------+----------+---------------------+
| id | select_type | table             | partitions | type | possible_keys    | key              | key_len | ref   | rows | filtered | Extra               |
+----+-------------+-------------------+------------+------+------------------+------------------+---------+-------+------+----------+---------------------+
|  1 | SIMPLE      | orders_index_demo | NULL       | ref  | idx_user_created | idx_user_created | 8       | const |  154 |   100.00 | Backward index scan |
+----+-------------+-------------------+------------+------+------------------+------------------+---------+-------+------+----------+---------------------+
```

31.4ms → 0.629ms，约 50 倍。差别不是“索引让磁盘变快”，而是：

- 不用扫 30 万行，只扫这个用户的约 154 行；
- 不用额外排序，索引本身按 `(user_id, created_at)` 有序，反向扫描直接取 10 行；
- 只回表 10 次，不是 30 万次。

实验结束清理：

```sql
DROP TABLE orders_index_demo;
```

## 索引设计清单

1. **先有查询，再有索引**：按真实 `WHERE`、`JOIN`、`ORDER BY` 设计，不要给每列都建。
2. **等值列在前，范围列在后**：`(user_id, created_at)` 支持 `user_id = ? AND created_at > ?`；反过来不行。
3. **高频查询考虑覆盖索引**：把 `SELECT` 需要的列放进联合索引，避免回表；但别让索引无限变宽。
4. **连接列类型一致**：两表 JOIN 的列类型/字符集一致，否则隐式转换会让索引失效。
5. **低选择性列不要单独建索引**：状态、性别、布尔值，放在联合索引里配合高选择性列。
6. **长字符串用前缀索引**：`INDEX (url(200))`，但前缀索引无法覆盖完整列值，排序/去重要注意。
7. **控制索引数量**：每个额外索引都增加写入成本和磁盘占用；一般单表 5～8 个索引就要审视。
8. **用 `EXPLAIN ANALYZE` 验证**：估算行数可能不准，实际耗时和 `loops` 更可靠。
9. **测试索引用不可见索引**：`ALTER TABLE ... ALTER INDEX idx INVISIBLE` 让优化器忽略它，观察性能变化，再决定删不删（MySQL 8.0+）。
10. **外键列需要索引**：InnoDB 要求外键列有索引；想删索引时可能报 `needed in a foreign key constraint`，这是真实存在的限制。

## MySQL 方言

- **`EXPLAIN FORMAT=TREE`**：MySQL 9.7 默认；8.x 默认传统表格，可用 `FORMAT=TRADITIONAL` / `FORMAT=JSON`。
- **`EXPLAIN ANALYZE`**：8.0.18+，实际执行查询并输出实际耗时/行数；有副作用（会真跑），不要在写操作上随便用。
- **Skip scan**：8.0.13+，联合索引第一列基数低时可用；不是所有查询都能触发。
- **不可见索引**：8.0+，`ALTER INDEX ... INVISIBLE`；优化器默认不使用，但索引仍然维护。
- **索引提示**：`USE INDEX`、`FORCE INDEX`、`IGNORE INDEX` 可以干预优化器，但优先修查询/索引，不要长期硬编码。
- **`SHOW INDEX`**：`Cardinality` 是估算值，`ANALYZE TABLE` 会更新统计信息；统计信息不准时，执行计划可能选错。

## 本篇小结

- InnoDB 表就是按主键组织的 B+Tree（聚簇索引），二级索引叶子存“索引列 + 主键”。
- 二级索引查非覆盖列要回表；覆盖索引（`Using index`）只读索引，快很多。
- 联合索引遵循最左前缀；8.0.13+ 的 skip scan 能补救部分场景，但不是设计替代品。
- 索引选择性看 `Cardinality`：低选择性列单独建索引往往没用，联合索引里配合范围条件才有价值。
- 函数、隐式转换、前导 `%`、`OR/NOT/!=` 都可能让索引失效；先 `EXPLAIN`，再改写法。
- `EXPLAIN` 看 `type/key/key_len/rows/Extra`；`EXPLAIN ANALYZE` 看实际耗时和行数。
- 索引不是越多越好：按查询设计、控制数量、用不可见索引做实验。

下一篇进入事务内部：[（十）事务与 MVCC：为什么你读到的是「过去」](10-transactions-mvcc.md)。
