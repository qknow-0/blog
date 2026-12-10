# PostgreSQL 索引：B-Tree 与堆表

> 本文基于 PostgreSQL 18.4。`INCLUDE` 覆盖索引从 11 起；`CREATE INDEX CONCURRENTLY` 从早期版本就有；JIT/并行查询默认开启。
> 系列：SQL 系列（9/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [索引不是越多越好](#索引不是越多越好)
- [生活比喻：图书馆的目录卡](#生活比喻图书馆的目录卡)
- [堆表与 B-Tree](#堆表与-b-tree)
- [没有聚簇索引](#没有聚簇索引)
- [回表与 Index Only Scan](#回表与-index-only-scan)
- [覆盖索引：INCLUDE](#覆盖索引include)
- [最左前缀与联合索引](#最左前缀与联合索引)
- [索引选择性](#索引选择性)
- [索引失效的几种写法](#索引失效的几种写法)
- [EXPLAIN 字段速读](#explain-字段速读)
- [实验：加索引前后](#实验加索引前后)
- [VACUUM 与索引膨胀](#vacuum-与索引膨胀)
- [索引设计清单](#索引设计清单)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 索引不是越多越好

索引让查询变快，但不是免费的：

- 每个索引都是一棵 B-Tree，占磁盘和内存；
- 插入、更新、删除要维护所有相关索引，写越慢；
- 优化器要在多个索引之间选，索引太多反而增加决策成本；
- 低选择性的索引（比如性别、状态）可能根本不会被用。

索引的核心问题是：**为哪些查询、按什么顺序、建哪些列**。这一篇从 PostgreSQL 的堆表结构讲起，再用 30 万行订单做加索引前后的对照实验。

## 生活比喻：图书馆的目录卡

图书馆的书不是按书名随便堆的：

- **堆表（heap）**：书放在书架上，位置由 `ctid` 标识，不保证按任何顺序；
- **B-Tree 索引**：另外一本“按作者查书”的目录卡，卡片上写着“作者 → ctid”；
- **回表（heap fetch）**：查目录拿到 ctid 后，还要去书架取书；
- **Index Only Scan**：目录卡上已经写了我需要的全部信息，不用再去书架；
- **VACUUM**：定期清理被替换下来的旧书页，否则书架越来越乱。

PostgreSQL 没有“表按主键排列”的聚簇索引概念；表是堆，索引是独立的目录。

## 堆表与 B-Tree

PostgreSQL 的表是**堆表**（heap）：

- 行按插入顺序写入页面，不保证任何物理顺序；
- 每行有一个 `ctid`（页号 + 行号），但它会随 `UPDATE`/`VACUUM` 变化，不能当稳定 ID；
- 主键只是**一个唯一 B-Tree 索引**，不是表的物理组织方式；
- `CLUSTER` 可以按某个索引重排一次表，但之后不会自动维护。

B-Tree 索引的结构：

```mermaid
flowchart TB
    ROOT["根页<br/>key 范围指针"]
    I1["内部页<br/>1 ～ 500"]
    I2["内部页<br/>501 ～ 1000"]
    L1["叶子页<br/>key + ctid"]
    L2["叶子页<br/>key + ctid"]
    L3["叶子页<br/>key + ctid"]
    L4["叶子页<br/>key + ctid"]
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

B-Tree 的特点：

- 非叶子节点存 key 和指针，叶子节点存 key + `ctid`；
- 叶子节点之间用双向链表连接，范围查询（`BETWEEN`、`>=`、`ORDER BY`）很高效；
- 千万级表通常 3～4 层，查一行最多几次页读取；
- 页在 shared buffers 里缓存，命中内存时几乎不碰磁盘。

## 没有聚簇索引

MySQL 的 InnoDB 表是“按主键组织的聚簇索引”，二级索引叶子存主键。PostgreSQL 完全不同：

- 表是堆，主键是独立 B-Tree；
- 主键索引叶子存 `ctid`，不是整行；
- 二级索引叶子也存 `ctid`；
- 行更新会产生新版本，`ctid` 可能变化，索引指向新版本；
- 没有“主键顺序即物理顺序”的保证。

这带来几个差异：

- 主键选择不会像 InnoDB 那样直接影响表数据布局，但仍影响索引大小和唯一性检查；
- 随机 UUID 主键不会导致“页分裂”问题，但会让索引更大、缓存命中率更低；
- `ORDER BY id` 不保证顺序扫描，除非走索引或 `CLUSTER`；
- `CLUSTER orders USING idx_orders_user_created` 可以重排一次，但后续插入不会保持顺序。

## 回表与 Index Only Scan

通过 B-Tree 索引查数据，通常要两步：

1. 在索引里找到 `ctid`；
2. 用 `ctid` 去堆表取整行。

第二步叫**回表**（heap fetch）。回表是随机 IO，行数多时很贵。

如果查询需要的列都在索引里，就不用回表，这叫 **Index Only Scan**：

```sql
-- 覆盖：user_id, created_at, total_amount 都在索引里
SELECT user_id, created_at, total_amount
FROM orders_index_demo
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 1000;
```

```sql
-- 非覆盖：还要 order_id，必须回表
SELECT order_id, total_amount
FROM orders_index_demo
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 1000;
```

`EXPLAIN` 看 `Index Only Scan` 和 `Heap Fetches`：

```text
-- Index Only Scan
Limit  (cost=0.42..19.03 rows=149 width=24) (actual time=0.031..0.170 rows=154.00 loops=1)
  Buffers: shared hit=7 read=1
  ->  Index Only Scan Backward using idx_demo_cover on orders_index_demo
        (cost=0.42..19.03 rows=149 width=24) (actual time=0.030..0.164 rows=154.00 loops=1)
        Index Cond: (user_id = 42)
        Heap Fetches: 0
        Buffers: shared hit=7 read=1
Execution Time: 0.213 ms

-- 非覆盖：Bitmap Heap Scan + 回表
Limit  (cost=497.09..497.46 rows=149 width=24) (actual time=1.291..1.299 rows=154.00 loops=1)
  ->  Sort  (cost=497.09..497.46 rows=149 width=24) (actual time=1.290..1.293 rows=154.00 loops=1)
        Sort Key: created_at DESC
        ->  Bitmap Heap Scan on orders_index_demo  (cost=5.58..491.71 rows=149 width=24)
              Recheck Cond: (user_id = 42)
              Heap Blocks: exact=152
              ->  Bitmap Index Scan on idx_demo_cover  (cost=0.00..5.54 rows=149 width=0)
Execution Time: 1.363 ms
```

Index Only Scan 0.213ms，非覆盖 1.363ms，差约 6 倍。注意：**Index Only Scan 依赖 visibility map**，新写入/更新的页可能还没标记为“全可见”，`Heap Fetches` 不为 0；`VACUUM` 后才会稳定。

写查询时，如果某个高频查询只需要少数几列，可以考虑把这些列放进索引，做成覆盖索引；但别为了覆盖所有查询把索引建得太宽——索引也是要维护的。

## 覆盖索引：INCLUDE

PostgreSQL 11+ 支持 `INCLUDE`，把“只用于返回、不用于过滤/排序”的列放进索引叶子：

```sql
CREATE INDEX idx_demo_cover
ON orders_index_demo (user_id, created_at)
INCLUDE (total_amount);
```

- `user_id, created_at` 是索引键，参与查找和排序；
- `total_amount` 是 included column，只存在叶子节点，不参与 B-Tree 排序；
- 查询 `SELECT user_id, created_at, total_amount` 可以走 Index Only Scan。

`INCLUDE` 适合“过滤键 + 少量返回列”的查询；不要把大量列都塞进去，否则索引会变胖，写放大也严重。

## 最左前缀与联合索引

联合索引 `(user_id, created_at)` 的排序是：先按 `user_id`，`user_id` 相同再按 `created_at`。所以它能支持：

- `WHERE user_id = 42`：用最左列；
- `WHERE user_id = 42 AND created_at >= '2025-01-01'`：两列都用；
- `ORDER BY user_id, created_at`：索引顺序；
- `WHERE created_at >= ...`：PostgreSQL 18 可以用 **skip scan**，但扫描范围大，通常不如专用索引。

PostgreSQL 18 的 B-tree 支持 skip scan：当第一列 `status` 基数很低时，优化器可以“跳过”每个 `status` 值，在内部用 `created_at` 做范围查找。看执行计划：

```sql
EXPLAIN SELECT order_id
FROM orders
WHERE created_at >= '2025-12-01';
```

```text
                                          QUERY PLAN
----------------------------------------------------------------------------------------------
 Bitmap Heap Scan on orders  (cost=345.19..3329.15 rows=12157 width=8)
   Recheck Cond: (created_at >= '2025-12-01 00:00:00'::timestamp without time zone)
   ->  Bitmap Index Scan on idx_orders_status_created  (cost=0.00..342.15 rows=12157 width=0)
         Index Cond: (created_at >= '2025-12-01 00:00:00'::timestamp without time zone)
```

它确实用了 `(status, created_at)` 索引的第二列，但估计要扫 12,157 行：skip scan 不是免费的，它要枚举第一列的不同值。第一列基数高、范围宽时，优化器可能改回顺序扫描。

结论：

- **最左前缀仍然是联合索引设计的基本原则**：等值条件放左边，范围条件放右边；
- PostgreSQL 18 的 skip scan 是补救，不是“随便建索引都能用”；
- 只按 `created_at` 高频查询时，单独建 `(created_at)` 或表达式索引更直接。

## 索引选择性

选择性 = 不同值个数 / 总行数。选择性越高，索引越能快速缩小范围。

```sql
SELECT attname, n_distinct, correlation
FROM pg_stats
WHERE tablename = 'orders'
  AND attname IN ('user_id', 'status', 'created_at');
```

`n_distinct` 是 PostgreSQL 统计的不同值数量（负数表示比例）。`user_id` 接近 2000，`status` 只有 6 个值，选择性低。

低选择性列单独建索引通常没意义。比如 `WHERE status = 'completed'` 命中 70% 的行，优化器可能觉得顺序扫描更便宜：

```sql
EXPLAIN SELECT order_id, total_amount FROM orders WHERE status = 'completed';
```

```text
                          QUERY PLAN
---------------------------------------------------------------
 Seq Scan on orders  (cost=0.00..6582.00 rows=210300 width=16)
   Filter: (status = 'completed'::order_status)
```

即使走了索引，也要回表 21 万次，未必比顺序扫描快。低选择性列适合放在**联合索引的非第一列**，配合高选择性列或范围条件：

```sql
EXPLAIN SELECT order_id
FROM orders
WHERE status = 'completed' AND created_at >= '2025-12-01';
```

```text
                                                            QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on orders  (cost=255.77..3215.60 rows=8522 width=8)
   Recheck Cond: ((status = 'completed'::order_status) AND (created_at >= '2025-12-01 00:00:00'::timestamp without time zone))
   ->  Bitmap Index Scan on idx_orders_status_created  (cost=0.00..253.64 rows=8522 width=8)
         Index Cond: ((status = 'completed'::order_status) AND (created_at >= '2025-12-01 00:00:00'::timestamp without time zone))
```

这时 `(status, created_at)` 联合索引才有价值：`status` 缩小到 70%，`created_at` 再缩小到约 8,500 行。

## 索引失效的几种写法

### 函数作用在列上

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM orders
WHERE date(created_at) = DATE '2025-12-01';
```

```text
 Finalize Aggregate  (actual time=18.003..19.421 rows=1.00 loops=1)
   ->  Gather  (actual time=17.864..19.410 rows=2.00 loops=1)
         ->  Parallel Seq Scan on orders  (actual time=0.347..16.086 rows=220.50 loops=2)
               Filter: (date(created_at) = '2025-12-01'::date)
               Rows Removed by Filter: 149780
 Execution Time: 19.545 ms
```

`date(created_at)` 对每一行计算，普通 B-Tree 无法按函数结果定位，只能顺序扫描。

两种改法：

1. 改写成范围条件：

   ```sql
   WHERE created_at >= DATE '2025-12-01'
     AND created_at <  DATE '2025-12-02'
   ```

2. 建**表达式索引**：

   ```sql
   CREATE INDEX idx_orders_created_date ON orders (date(created_at));
   ```

建表达式索引后：

```text
 Bitmap Heap Scan on orders  (actual time=0.088..0.617 rows=441.00 loops=1)
   Recheck Cond: (date(created_at) = '2025-12-01'::date)
   ->  Bitmap Index Scan on idx_orders_created_date  (actual time=0.057..0.057 rows=441.00 loops=1)
 Execution Time: 0.661 ms
```

19.5ms → 0.66ms。原则：**能改写成范围就改写；确实要按函数查，就建表达式索引**。

### 隐式类型转换

PostgreSQL 的类型推断比 MySQL 严格：

- `WHERE user_id = '42'`：字符串常量会被推断成 integer，索引仍可用；
- `WHERE user_id::text = '42'`：在**列**上做 cast，普通索引失效，除非建 `(user_id::text)` 表达式索引；
- 两表 JOIN 的列类型不一致，可能产生额外的 cast，索引也可能失效。

### 前导模糊 LIKE

```sql
-- 能用索引：前缀确定
WHERE username LIKE 'user_1%'

-- 不能用 B-Tree 索引：前导 %
WHERE username LIKE '%123%'
```

`LIKE '%xxx'` 无法在 B-Tree 上定位起点，只能扫。需要模糊搜索时用 `pg_trgm` 扩展建 GIN 索引，或者用全文检索。

### OR、NOT、!=

- `OR` 两边都有索引时，可能走 BitmapOr；否则容易顺序扫描；
- `NOT IN`、`!=`、`NOT LIKE` 通常无法有效利用索引；
- 范围很宽的条件（比如 `created_at > '2000-01-01'`）可能直接顺序扫描。

遇到这些写法，先 `EXPLAIN`，不要凭感觉。

## EXPLAIN 字段速读

`EXPLAIN` 的文本输出里，日常先看这些：

| 字段 | 看什么 |
|------|--------|
| 节点类型 | `Seq Scan`、`Index Scan`、`Index Only Scan`、`Bitmap Heap Scan`、`Hash Join`、`Nested Loop`、`Sort` |
| `cost` | 启动成本..总成本，单位是抽象的页读取代价 |
| `rows` | 优化器估计返回行数 |
| `width` | 平均行宽（字节） |
| `actual time` | 实际首行..总耗时（毫秒） |
| `loops` | 节点执行次数 |
| `Buffers` | shared hit/read，命中缓存/读磁盘的页数 |
| `Heap Fetches` | Index Only Scan 回表次数；0 最好 |

访问方式大致从好到差：

- `Index Only Scan`：只读索引，不回表；
- `Index Scan`：索引 + 回表；
- `Bitmap Index Scan + Bitmap Heap Scan`：批量回表，适合中等选择率；
- `Seq Scan`：全表扫描，小表或高选择率时可能最优。

`EXPLAIN (ANALYZE, BUFFERS)` 会实际执行并给出真实耗时、行数、缓存；`EXPLAIN` 只是估算。

## 实验：加索引前后

复制一张没有二级索引的表：

```sql
DROP TABLE IF EXISTS orders_index_demo;
CREATE TABLE orders_index_demo AS TABLE orders;
ANALYZE orders_index_demo;
```

`CREATE TABLE AS` 只复制数据，不复制索引/约束。

没有索引时：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, total_amount
FROM orders_index_demo
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```text
 Limit  (cost=6040.00..6040.03 rows=10 width=24) (actual time=7.901..8.960 rows=10.00 loops=1)
   Buffers: shared hit=2307 read=512
   ->  Sort  (cost=6040.00..6040.37 rows=149 width=24) (actual time=7.900..8.958 rows=10.00 loops=1)
         Sort Key: created_at DESC
         Sort Method: top-N heapsort  Memory: 26kB
         ->  Gather  (cost=1000.00..6036.78 rows=149 width=24) (actual time=1.012..8.905 rows=154.00 loops=1)
               Workers Planned: 1
               Workers Launched: 1
               ->  Parallel Seq Scan on orders_index_demo  (actual time=0.806..5.946 rows=77.00 loops=2)
                     Filter: (user_id = 42)
                     Rows Removed by Filter: 149923
 Execution Time: 9.011 ms
```

全表扫描 30 万行，再用 top-N heapsort 排序，实际 9ms。

加联合索引：

```sql
CREATE INDEX idx_demo_user_created ON orders_index_demo (user_id, created_at);
ANALYZE orders_index_demo;
```

再跑同样的查询：

```text
 Limit  (cost=0.42..40.06 rows=10 width=24) (actual time=0.074..0.130 rows=10.00 loops=1)
   Buffers: shared hit=13 read=3
   ->  Index Scan Backward using idx_demo_user_created on orders_index_demo
         (cost=0.42..587.00 rows=148 width=24) (actual time=0.072..0.127 rows=10.00 loops=1)
         Index Cond: (user_id = 42)
         Index Searches: 1
         Buffers: shared hit=13 read=3
 Execution Time: 0.171 ms
```

9ms → 0.17ms，约 50 倍。差别不是“索引让磁盘变快”，而是：

- 不用扫 30 万行，只扫这个用户的约 150 行；
- 不用额外排序，索引本身按 `(user_id, created_at)` 有序，反向扫描直接取 10 行；
- 只回表 10 次，不是 30 万次。

实验结束清理：

```sql
DROP TABLE orders_index_demo;
DROP INDEX IF EXISTS idx_orders_created_date;
```

## VACUUM 与索引膨胀

PostgreSQL 的 `UPDATE` 不会原地修改行，而是写一个新版本，旧版本留在堆里成为**死 tuple**。索引可能继续指向旧版本，直到 `VACUUM` 清理。

- **autovacuum** 会自动清理死 tuple、更新统计信息；
- 大量更新/删除后，表和索引会“膨胀”（bloat），磁盘占用变大、扫描变慢；
- `VACUUM` 回收空间给后续复用，但不把空间还给操作系统；`VACUUM FULL` 会重写表并锁表；
- `pg_stat_user_tables` 的 `n_live_tup` / `n_dead_tup` 可以看死 tuple 数量；
- 索引膨胀可以用 `REINDEX` / `REINDEX CONCURRENTLY` 重建。

```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE relname IN ('orders', 'order_items', 'events');
```

长时间不 vacuum，除了空间浪费，还会影响 Index Only Scan（visibility map 不干净，Heap Fetches 变多）和查询计划。

## 索引设计清单

1. **先有查询，再有索引**：按真实 `WHERE`、`JOIN`、`ORDER BY` 设计，不要给每列都建。
2. **等值列在前，范围列在后**：`(user_id, created_at)` 支持 `user_id = ? AND created_at > ?`；反过来不行。
3. **高频查询考虑覆盖索引**：用 `INCLUDE` 把返回列放进索引，避免回表；但别让索引无限变宽。
4. **连接列类型一致**：两表 JOIN 的列类型一致，避免额外 cast。
5. **低选择性列不要单独建索引**：状态、布尔值，放在联合索引里配合高选择性列。
6. **长字符串用表达式/前缀/全文索引**：B-Tree 对长文本不友好；`pg_trgm` GIN 做模糊搜索。
7. **控制索引数量**：每个额外索引都增加写入成本和磁盘占用；一般单表 5～8 个索引就要审视。
8. **用 `EXPLAIN (ANALYZE, BUFFERS)` 验证**：估算行数可能不准，实际耗时、`loops`、`Buffers` 更可靠。
9. **在线建索引用 `CREATE INDEX CONCURRENTLY`**：不阻塞写入，但不能在事务块里执行，失败会留下 invalid 索引。
10. **定期 `ANALYZE`**：统计信息过期会让优化器选错计划；大批量导入后手动 `ANALYZE`。

## PostgreSQL 方言

- **没有聚簇索引**：表是堆，主键是独立 B-Tree；`CLUSTER` 只能手动重排一次。
- **`ctid`**：行的物理位置，会随更新/VACUUM 变化，不能当稳定 ID。
- **Index Only Scan**：依赖 visibility map；`VACUUM` 后 `Heap Fetches` 才会稳定为 0。
- **`INCLUDE`**：11+ 的覆盖索引写法，included columns 不参与排序。
- **表达式索引/部分索引**：`CREATE INDEX ... (lower(email))`、`... WHERE status='refunded'`。
- **PostgreSQL 18 支持 B-tree skip scan**：旧版本没有；第一列基数高时仍可能顺序扫描，不能依赖。
- **`CREATE INDEX CONCURRENTLY`**：在线建索引，不能在事务块里执行。
- **`VACUUM` / `REINDEX` / `pg_repack`**：处理膨胀和索引重建。

## 本篇小结

- PostgreSQL 表是堆，主键和二级索引都是独立 B-Tree，叶子存 `ctid`；没有 MySQL 的聚簇索引。
- 索引查非覆盖列要回表；Index Only Scan（`Heap Fetches: 0`）只读索引，快很多。
- 联合索引遵循最左前缀；PostgreSQL 18 的 skip scan 能补救部分场景，但通常另建索引更稳。
- 索引选择性看 `pg_stats.n_distinct`：低选择性列单独建索引往往没用。
- 函数、列上 cast、前导 `%`、`OR/NOT/!=` 都可能让索引失效；先 `EXPLAIN`，再改写法或建表达式索引。
- 死 tuple 和索引膨胀靠 autovacuum/`VACUUM` 处理；Index Only Scan 的 `Heap Fetches` 依赖 visibility map。
- 索引不是越多越好：按查询设计、控制数量、用 `CREATE INDEX CONCURRENTLY` 上线。

下一篇进入事务内部：[（十）事务与 MVCC：为什么你读到的是「过去」](10-transactions-mvcc.md)。
