# 查询优化实战：EXPLAIN 不说谎

> 本文基于 MySQL 9.7.0。`EXPLAIN ANALYZE` 从 8.0.18 起支持；慢查询日志、`optimizer_trace` 各版本可用。
> 系列：SQL 系列（12/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [优化不是猜](#优化不是猜)
- [生活比喻：体检报告](#生活比喻体检报告)
- [第一步：找到慢查询](#第一步找到慢查询)
- [第二步：EXPLAIN ANALYZE](#第二步explain-analyze)
- [案例一：深分页](#案例一深分页)
- [案例二：函数让索引失效](#案例二函数让索引失效)
- [案例三：聚合 JOIN 的瓶颈不在索引](#案例三聚合-join-的瓶颈不在索引)
- [优化的四个杠杆](#优化的四个杠杆)
- [常见反模式](#常见反模式)
- [优化后的验证](#优化后的验证)
- [optimizer_trace：看优化器怎么想](#optimizer_trace看优化器怎么想)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 优化不是猜

“这条 SQL 慢，加个索引吧。”——这是最常见的错误起点。

慢的原因可能有很多：

- 扫了太多行（缺索引、条件不 selective、范围太宽）；
- 回表太多（覆盖索引缺失）；
- 排序/临时表（`ORDER BY`、`GROUP BY` 无法利用索引）；
- 锁等待、IO 等待、网络传输；
- SQL 本身写得不对（深分页、函数作用在列上、N+1）；
- 数据量增长，统计信息过期，优化器选错计划。

优化的顺序应该是：**测量 → 定位 → 假设 → 验证**。先看慢日志和执行计划，再决定加索引、改 SQL 还是改数据模型。

## 生活比喻：体检报告

身体不舒服，医生不会直接开药：

1. 先验血、拍片（慢日志、`EXPLAIN`）；
2. 看指标异常（`Rows_examined`、`type=ALL`、`Using filesort`）；
3. 判断病因（缺索引、回表、聚合太重）；
4. 开药（加索引、改 SQL、加缓存）；
5. 复查（`EXPLAIN ANALYZE` 对比前后）。

`EXPLAIN` 是化验单，不是诊断书。它告诉你“扫了多少行、用了哪个索引”，不告诉你“业务上应不应该这样查”。

## 第一步：找到慢查询

MySQL 慢查询日志记录超过 `long_query_time` 的语句：

```sql
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 0.1;
SHOW VARIABLES LIKE 'slow_query_log_file';
```

```text
+---------------------+----------------------------------------+
| Variable_name       | Value                                  |
+---------------------+----------------------------------------+
| slow_query_log_file | /var/lib/mysql/13989f616ec7-slow.log   |
+---------------------+----------------------------------------+
```

跑一条 1 秒多的聚合查询，日志里会出现：

```text
# Time: 2026-12-09T09:26:39.047783Z
# User@Host: root[root] @ localhost []  Id:   157
# Query_time: 1.366851  Lock_time: 0.000013  Rows_sent: 8  Rows_examined: 1848162
use shop;
SET timestamp=1796808397;
SELECT p.category, COUNT(*) AS items, ROUND(SUM(oi.amount),2) AS revenue
FROM order_items oi
JOIN products p ON p.product_id=oi.product_id
JOIN orders o ON o.order_id=oi.order_id
WHERE o.status IN ('paid','shipped','completed')
GROUP BY p.category
ORDER BY revenue DESC;
```

最重要的三个数：

- `Query_time`：总耗时 1.366851 秒；
- `Rows_sent`：返回 8 行；
- `Rows_examined`：检查了 1,848,162 行。

返回 8 行，检查 185 万行，比例 1 : 231,000。这就是“慢”的直接原因：不是网络，不是磁盘，是**扫描/计算了太多行**。

慢日志是入口，不是终点。接下来用 `EXPLAIN` 看它具体怎么扫。

## 第二步：EXPLAIN ANALYZE

`EXPLAIN` 是估算，`EXPLAIN ANALYZE` 会实际执行并给出真实耗时/行数。MySQL 9.7 默认 `explain_format=TREE`，输出是树形；文章里把客户端输出中的 `\n` 展开成换行，便于阅读。

读树形计划，重点看：

- 每个节点的 `cost`（估算成本）和 `rows`（估算行数）；
- `actual time=... rows=... loops=...`：实际首行耗时、总耗时、实际行数、执行次数；
- 节点类型：`Table scan`、`Index lookup`、`Index range scan`、`Covering index scan`、`Sort`、`Aggregate`、`Nested loop inner join`、`Hash join`；
- 哪一层的 `actual time` 最大，瓶颈就在哪。

估算行数和实际行数差很多，说明统计信息不准，可以 `ANALYZE TABLE` 或考虑直方图。

## 案例一：深分页

需求：按 `order_id` 排序，取第 200,001～200,010 行。

```sql
EXPLAIN ANALYZE
SELECT * FROM orders
ORDER BY order_id
LIMIT 200000, 10;
```

```text
-> Limit/Offset: 10/200000 row(s)  (cost=13543 rows=10) (actual time=27.4..27.4 rows=10 loops=1)
    -> Index scan on orders using PRIMARY  (cost=13543 rows=200010) (actual time=0.596..24.3 rows=200010 loops=1)
```

它确实走了主键索引，但**扫了 200,010 行**，然后把前 200,000 行丢掉。实际 27.4ms。

改成 keyset pagination（游标分页），记住上一页最后一个 `order_id`：

```sql
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE order_id > 200000
ORDER BY order_id
LIMIT 10;
```

```text
-> Limit: 10 row(s)  (cost=29992 rows=10) (actual time=0.672..0.674 rows=10 loops=1)
    -> Filter: (orders.order_id > 200000)  (cost=29992 rows=149651) (actual time=0.5..0.502 rows=10 loops=1)
        -> Index range scan on orders using PRIMARY over (200000 < order_id)
           (cost=29992 rows=149651) (actual time=0.359..0.361 rows=10 loops=1)
```

27.4ms → 0.674ms，约 40 倍。返回的行完全一样：

```text
+----------+---------+--------------+
| order_id | user_id | total_amount |
+----------+---------+--------------+
|   200001 |     731 |      9224.37 |
|   200002 |     913 |      7768.71 |
|   200003 |     311 |     13490.67 |
+----------+---------+--------------+
```

区别：

- `LIMIT offset, 10`：先按顺序产生 `offset + 10` 行，再丢弃前 `offset` 行；
- `WHERE order_id > last_seen ORDER BY order_id LIMIT 10`：直接从 `last_seen` 后面取 10 行。

keyset 分页的限制：

- 需要一个稳定、唯一的排序键（`order_id` 或 `(created_at, id)`）；
- 只能“下一页/上一页”，不能直接跳到第 N 页；
- 如果排序键有重复值，要加第二排序键做游标。

对“无限滚动”“导出”“后台批处理”，keyset 是首选；对“用户输入页码跳转”，可以缓存每页起始 ID，或者接受 offset 的成本。

## 案例二：函数让索引失效

需求：统计 2025-12-01 当天的订单数。

写法 A：

```sql
EXPLAIN ANALYZE
SELECT COUNT(*) FROM orders
WHERE DATE(created_at) = '2025-12-01';
```

```text
-> Aggregate: count(0)  (cost=99159 rows=1) (actual time=27.7..27.7 rows=1 loops=1)
    -> Filter: (cast(orders.created_at as date) = '2025-12-01')
       (cost=30195 rows=299302) (actual time=1.45..27.6 rows=441 loops=1)
        -> Covering index scan on orders using idx_orders_status_created
           (cost=30195 rows=299302) (actual time=0.38..18.9 rows=300000 loops=1)
```

写法 B：

```sql
EXPLAIN ANALYZE
SELECT COUNT(*) FROM orders
WHERE created_at >= '2025-12-01'
  AND created_at <  '2025-12-02';
```

```text
-> Aggregate: count(0)  (cost=15999 rows=1) (actual time=0.12..0.12 rows=1 loops=1)
    -> Filter: ((orders.created_at >= TIMESTAMP'2025-12-01 00:00:00')
                and (orders.created_at < TIMESTAMP'2025-12-02 00:00:00'))
       (cost=8338 rows=33249) (actual time=0.0277..0.111 rows=441 loops=1)
        -> Covering index skip scan on orders using idx_orders_status_created
           over '2025-12-01 00:00:00' <= created_at < '2025-12-02 00:00:00'
           (cost=8338 rows=33249) (actual time=0.0218..0.0866 rows=441 loops=1)
```

27.7ms → 0.12ms，约 230 倍。两者结果一样，都是 441 单。

原因：`DATE(created_at)` 对每一行计算函数值，B+Tree 无法按函数结果定位，只能全索引扫描；范围条件能直接定位到 `created_at` 的区间。

原则：**把函数作用在常量上，不要作用在列上。**

如果业务确实经常按“日期”查，可以：

- 用范围条件改写；
- 加生成列 `created_date DATE AS (DATE(created_at)) STORED`，再给生成列建索引；
- 数据仓库场景按天分区/预聚合。

## 案例三：聚合 JOIN 的瓶颈不在索引

回到慢日志里的查询：按类目统计有效订单的商品数和收入。

```sql
EXPLAIN ANALYZE
SELECT p.category, COUNT(*) AS items, ROUND(SUM(oi.amount), 2) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
JOIN orders o ON o.order_id = oi.order_id
WHERE o.status IN ('paid','shipped','completed')
GROUP BY p.category
ORDER BY revenue DESC;
```

```text
-> Sort: revenue DESC  (actual time=1604..1604 rows=8 loops=1)
    -> Table scan on <temporary>  (actual time=1604..1604 rows=8 loops=1)
        -> Aggregate using temporary table  (actual time=1604..1604 rows=8 loops=1)
            -> Nested loop inner join  (cost=720074 rows=777690) (actual time=3.28..1360 rows=792066 loops=1)
                -> Nested loop inner join  (cost=406183 rows=896830) (actual time=3.24..857 rows=900000 loops=1)
                    -> Table scan on oi  (cost=92293 rows=896830) (actual time=3.21..328 rows=900000 loops=1)
                    -> Single-row index lookup on p using PRIMARY (product_id = oi.product_id)
                       (cost=0.25 rows=1) (actual time=490e-6..506e-6 rows=1 loops=900000)
                -> Filter: (o.`status` in ('paid','shipped','completed'))
                   (cost=0.25 rows=0.867) (actual time=438e-6..479e-6 rows=0.88 loops=900000)
                    -> Single-row index lookup on o using PRIMARY (order_id = oi.order_id)
                       (cost=0.25 rows=1) (actual time=247e-6..263e-6 rows=1 loops=900000)
```

读法：

- 扫 `order_items` 90 万行；
- 每行去 `products` 主键查 1 次（90 万次）；
- 每行去 `orders` 主键查 1 次（90 万次）；
- 再按状态过滤，只有约 88% 的订单有效；
- 最后用临时表聚合，只有 8 个类目，但聚合前已经处理了 79 万行。

单次索引查找只要 0.5 微秒，乘 180 万次就是 1 秒多。**瓶颈不是某一次查找慢，而是次数太多。**

试着加一个覆盖索引：

```sql
ALTER TABLE order_items
ADD INDEX idx_items_order_product_amount (order_id, product_id, amount);
ANALYZE TABLE order_items;
```

再跑同样的查询：

```text
-> Sort: revenue DESC  (actual time=1281..1281 rows=8 loops=1)
    -> Table scan on <temporary>  (actual time=1281..1281 rows=8 loops=1)
        -> Aggregate using temporary table  (actual time=1280..1280 rows=8 loops=1)
            -> Nested loop inner join  (actual time=1.41..1075 rows=792066 loops=1)
                -> Nested loop inner join  (actual time=1.35..647 rows=792066 loops=1)
                    -> Filter: (o.`status` in ('paid','shipped','completed'))
                       (actual time=1.32..75 rows=264022 loops=1)
                        -> Covering index range scan on o using idx_orders_status_created ...
                           (actual time=1.03..42.3 rows=264022 loops=1)
                    -> Covering index lookup on oi using idx_items_order_product_amount
                       (order_id = o.order_id) (actual time=0.00183..0.00204 rows=3 loops=264022)
                -> Single-row index lookup on p using PRIMARY ...
                   (actual time=451e-6..466e-6 rows=1 loops=792066)
```

计划变了：先从 `orders` 的有效状态出发（26.4 万单），再用覆盖索引取明细，最后查商品。但实际时间仍约 1.28 秒，聚合临时表还是 1.28 秒，79 万次商品查找还在。

同一条查询多次运行会在 1.2～1.6 秒之间波动，这里看趋势，不要纠结毫秒级差异。**加索引改变了访问路径，但没有改变“要处理 79 万行”这个事实。** 这不是索引能解决的问题。

缩小时间范围：

```sql
... WHERE o.status IN ('paid','shipped','completed')
      AND o.created_at >= '2025-10-01'
```

```text
-> Sort: revenue DESC  (actual time=701..701 rows=8 loops=1)
    -> Table scan on <temporary>  (actual time=701..701 rows=8 loops=1)
        -> Aggregate using temporary table  (actual time=701..701 rows=8 loops=1)
            -> Nested loop inner join  (actual time=0.898..662 rows=98907 loops=1)
                -> Nested loop inner join  (actual time=0.841..601 rows=98907 loops=1)
                    -> Filter: (... and o.created_at >= '2025-10-01')
                       (actual time=0.226..13.7 rows=32969 loops=1)
                        -> Covering index range scan on o using idx_orders_status_created ...
                           (actual time=0.207..5.45 rows=32969 loops=1)
                    -> Index lookup on oi using idx_items_order (order_id = o.order_id)
                       (actual time=0.0174..0.0177 rows=3 loops=32969)
                -> Single-row index lookup on p using PRIMARY ...
                   (actual time=524e-6..540e-6 rows=1 loops=98907)
```

处理行数从 79 万降到 9.9 万，时间从 1.6 秒降到 0.7 秒。方向对了，但仍然不够快——因为每次查询都要重新算。

真正的解法是**预聚合**：

```sql
CREATE TABLE daily_category_revenue (
  day      DATE          NOT NULL,
  category VARCHAR(30)   NOT NULL,
  items    BIGINT        NOT NULL,
  revenue  DECIMAL(18,2) NOT NULL,
  PRIMARY KEY (day, category)
);
```

每天/每小时增量写入汇总结果，报表查询只读这张小表：

```sql
SELECT category, SUM(items) AS items, SUM(revenue) AS revenue
FROM daily_category_revenue
WHERE day >= '2025-10-01'
GROUP BY category
ORDER BY revenue DESC;
```

730 天 × 8 个类目只有约 6000 行，查询是毫秒级。代价是要维护汇总逻辑（定时任务、增量更新、回填），以及接受“报表有延迟”。

这个案例的结论：

- 不是所有慢查询都靠加索引解决；
- 先看 `Rows_examined` 和 `loops`，找到“次数 × 单次成本”的大头；
- 减少数据量（时间范围、分区、归档）比优化单次查找更有效；
- 报表类查询适合预聚合/物化视图，不适合每次实时扫明细。

实验结束后删掉临时索引，恢复数据集原状：

```sql
ALTER TABLE order_items DROP INDEX idx_items_order_product_amount;
```

## 优化的四个杠杆

按收益从大到小：

1. **减少行数**：更早过滤、缩小时间范围、分区、归档历史数据、分页。
2. **改善访问路径**：合适的联合索引、覆盖索引、正确的连接顺序、避免回表。
3. **改写 SQL**：keyset 分页、去掉列上的函数、把子查询改成 JOIN/EXISTS、预聚合、避免 `SELECT *`。
4. **架构层**：缓存、读写分离、汇总表、搜索引擎/列存、异步任务。

大多数“SQL 慢”在前两层就能解决；第三层需要理解执行计划；第四层是业务架构决策。

## 常见反模式

| 反模式 | 问题 | 替代 |
|--------|------|------|
| `SELECT *` | 阻止覆盖索引，传输多余列 | 明确列名 |
| `LIMIT 100000, 20` | 扫描并丢弃前 10 万行 | keyset 分页 |
| `WHERE DATE(col) = ...` | 函数作用在列上，索引失效 | 范围条件/生成列 |
| `LIKE '%keyword%'` | 前导 `%` 无法走 B+Tree | 全文索引/搜索引擎 |
| `ORDER BY RAND()` | 全表随机排序 | 随机 ID/预生成随机列 |
| 应用层 N+1 查询 | 1 次列表 + N 次详情 | JOIN/批量查询 |
| 大表 `COUNT(*)` 做分页 | 每次扫全表/全索引 | 缓存总数/近似计数 |
| 索引过多 | 写入变慢、优化器选择困难 | 按查询设计、定期清理 |
| `OR` / `NOT IN` + NULL | 索引失效或结果为空 | `UNION`/`NOT EXISTS` |
| 在事务里做网络 IO | 长事务、锁、undo 膨胀 | 事务外调用、幂等/outbox |

## 优化后的验证

改完 SQL/索引，必须验证：

1. **再跑 `EXPLAIN ANALYZE`**：对比实际耗时、`rows`、`loops`；
2. **用生产规模的数据**：小表上的索引差异可能看不出来，甚至更慢；
3. **看 p95/p99**：单次快不代表稳定，冷缓存、并发、锁等待都要考虑；
4. **观察写入影响**：新增索引会拖慢 INSERT/UPDATE/DELETE，检查写入延迟；
5. **回滚方案**：索引可以 `INVISIBLE` 观察，SQL 改动要能回退；
6. **防止回归**：慢日志告警、Code Review 检查执行计划、定期 `ANALYZE TABLE`。

一个常见的误区：在开发库 1000 行的表上加索引，发现“变快了”，上线到 1000 万行却变慢。**优化要在接近真实的数据量和分布上做。**

## optimizer_trace：看优化器怎么想

当优化器选错索引、或者你想知道它比较了哪些访问路径：

```sql
SET optimizer_trace = 'enabled=on';
SELECT COUNT(*) FROM orders
WHERE user_id = 42 AND status = 'completed';
SELECT TRACE FROM information_schema.OPTIMIZER_TRACE\G
SET optimizer_trace = 'enabled=off';
```

`TRACE` 是一大段 JSON，里面有：

- `rows_estimation`：各索引的估算行数；
- `considered_access_paths`：候选访问路径和成本；
- `chosen_access_path`：最终选择；
- `join_optimization`：连接顺序。

它适合排查“为什么没用我想要的索引”。如果确认优化器选错，可以：

- `ANALYZE TABLE` 更新统计信息；
- 建更合适的联合索引/覆盖索引；
- 临时用 `FORCE INDEX` 验证假设（不要长期硬编码）；
- 用 optimizer hint（8.0+）做更细的干预。

## MySQL 方言

- **`EXPLAIN ANALYZE`**：8.0.18+；会实际执行，写操作慎用。
- **慢查询日志**：`slow_query_log`、`long_query_time`、`log_queries_not_using_indexes`；日志文件路径见 `slow_query_log_file`。
- **`optimizer_trace`**：JSON 格式，受 `optimizer_trace_max_mem_size` 限制；只在当前会话有效。
- **直方图**：MySQL 8.0 支持 `ANALYZE TABLE t UPDATE HISTOGRAM ON col`，对倾斜数据有帮助。
- **不可见索引**：`ALTER TABLE ... ALTER INDEX ... INVISIBLE`，用于测试删索引的影响。
- **索引提示**：`USE INDEX` / `FORCE INDEX` / `IGNORE INDEX`，以及 8.0 的 optimizer hints；优先改查询和索引，不要依赖提示。

## 本篇小结

- 优化从测量开始：慢日志看 `Query_time`、`Rows_sent`、`Rows_examined`；`EXPLAIN ANALYZE` 看实际耗时和行数。
- 深分页用 keyset pagination，27ms → 0.7ms；`OFFSET` 越大越慢。
- 函数作用在列上会让索引退化成全扫描，27ms → 0.12ms；改写范围条件或加生成列。
- 聚合 JOIN 的瓶颈可能是“处理行数 × 查找次数”，不是缺索引；先减少行数，再考虑预聚合。
- 优化的四个杠杆：减少行数、改善访问路径、改写 SQL、架构层缓存/汇总。
- 改完必须用真实数据验证，关注 p95、写入影响和回滚方案。

下一篇进入工程实践：[（十三）Schema 设计与迁移：把改表当成一次发布](13-schema-and-migrations.md)。
