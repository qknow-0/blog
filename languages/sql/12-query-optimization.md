# 查询优化实战：EXPLAIN 不说谎

> 本文基于 PostgreSQL 18.4。`EXPLAIN (ANALYZE, BUFFERS)`、并行查询、JIT、`pg_stat_statements` 是核心工具。
> 系列：SQL 系列（12/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [优化不是猜](#优化不是猜)
- [生活比喻：体检报告](#生活比喻体检报告)
- [第一步：找到慢查询](#第一步找到慢查询)
- [第二步：EXPLAIN ANALYZE](#第二步explain-analyze)
- [案例一：深分页](#案例一深分页)
- [案例二：函数让索引失效](#案例二函数让索引失效)
- [案例三：聚合 JOIN 与并行查询](#案例三聚合-join-与并行查询)
- [优化的四个杠杆](#优化的四个杠杆)
- [常见反模式](#常见反模式)
- [优化后的验证](#优化后的验证)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 优化不是猜

“这条 SQL 慢，加个索引吧。”——这是最常见的错误起点。

慢的原因可能有很多：

- 扫了太多行（缺索引、条件不 selective、范围太宽）；
- 回表太多（Index Only Scan 缺失）；
- 排序/临时表（`ORDER BY`、`GROUP BY` 无法利用索引）；
- 锁等待、IO 等待、网络传输；
- SQL 本身写得不对（深分页、函数作用在列上、N+1）；
- 数据量增长，统计信息过期，优化器选错计划；
- 并行度不够，或者 `work_mem` 太小导致落盘。

优化的顺序应该是：**测量 → 定位 → 假设 → 验证**。先看慢日志和执行计划，再决定加索引、改 SQL 还是改数据模型。

## 生活比喻：体检报告

身体不舒服，医生不会直接开药：

1. 先验血、拍片（慢日志、`EXPLAIN`）；
2. 看指标异常（`Seq Scan`、`Rows Removed by Filter`、`Buffers read`）；
3. 判断病因（缺索引、回表、聚合太重、并行度不足）；
4. 开药（加索引、改 SQL、加缓存、调 `work_mem`）；
5. 复查（`EXPLAIN ANALYZE` 对比前后）。

`EXPLAIN` 是化验单，不是诊断书。它告诉你“扫了多少行、用了哪个索引”，不告诉你“业务上应不应该这样查”。

## 第一步：找到慢查询

PostgreSQL 有两种常用入口：

1. **`log_min_duration_statement`**：超过阈值的语句写服务端日志；
2. **`pg_stat_statements`**：聚合统计 SQL 的执行次数、总耗时、平均耗时。

打开慢语句日志：

```sql
ALTER SYSTEM SET log_min_duration_statement = '100ms';
SELECT pg_reload_conf();
```

之后在 `docker logs pg-lab` 或 PostgreSQL 日志里能看到：

```text
LOG:  duration: 237.202 ms  statement: SELECT p.category, COUNT(*) ...
```

`pg_stat_statements` 需要扩展：

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

它适合找“累计耗时最高”的 SQL，而不只是单次最慢的。

最重要的指标：

- **执行时间**：单次/总耗时；
- **返回行数**：`rows`；
- **扫描行数/缓冲区**：`EXPLAIN` 里的 `rows` 和 `Buffers`。

返回 8 行、扫了 79 万行、读了 7900 个页——这就是“慢”的直接原因。

## 第二步：EXPLAIN ANALYZE

`EXPLAIN` 是估算，`EXPLAIN (ANALYZE, BUFFERS)` 会实际执行并给出真实耗时、行数、循环次数和缓冲区访问：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ...
```

读计划时重点看：

- 节点类型：`Seq Scan`、`Index Scan`、`Index Only Scan`、`Bitmap Heap Scan`、`Hash Join`、`Nested Loop`、`Sort`、`Aggregate`、`Gather`；
- `actual time=... rows=... loops=...`：实际首行/总耗时、行数、执行次数；
- `Rows Removed by Filter`：过滤掉了多少行；
- `Buffers: shared hit=... read=...`：命中缓存/读磁盘的页数；
- `Workers Planned/Launched`：并行度；
- `Sort Method` / `Batches` / `Memory Usage`：是否落盘。

哪一层的 `actual time` 最大，瓶颈就在哪。

## 案例一：深分页

需求：按 `order_id` 排序，取第 200,001～200,010 行。

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
ORDER BY order_id
LIMIT 10 OFFSET 200000;
```

```text
 Limit  (cost=7091.59..7091.95 rows=10 width=44) (actual time=19.137..19.138 rows=10.00 loops=1)
   Buffers: shared hit=2403
   ->  Index Scan using orders_pkey on orders (cost=0.42..10637.18 rows=300000 width=44)
         (actual time=0.045..15.966 rows=200010.00 loops=1)
         Index Searches: 1
         Buffers: shared hit=2403
 Execution Time: 19.224 ms
```

它确实走了主键索引，但**扫了 200,010 行**，然后把前 200,000 行丢掉。实际 19ms。

改成 keyset pagination（游标分页），记住上一页最后一个 `order_id`：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
WHERE order_id > 200000
ORDER BY order_id
LIMIT 10;
```

```text
 Limit  (cost=0.42..0.80 rows=10 width=44) (actual time=0.515..0.517 rows=10.00 loops=1)
   Buffers: shared hit=6 read=1
   ->  Index Scan using orders_pkey on orders (cost=0.42..3767.24 rows=99067 width=44)
         (actual time=0.514..0.515 rows=10.00 loops=1)
         Index Cond: (order_id > 200000)
         Index Searches: 1
         Buffers: shared hit=6 read=1
 Execution Time: 0.550 ms
```

19.2ms → 0.55ms，约 35 倍。返回的行完全一样。

区别：

- `LIMIT 10 OFFSET 200000`：先按顺序产生 `200000 + 10` 行，再丢弃前 200000 行；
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
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM orders
WHERE date(created_at) = DATE '2025-12-01';
```

```text
 Finalize Aggregate  (actual time=10.199..11.335 rows=1.00 loops=1)
   Buffers: shared hit=2832
   ->  Gather  (actual time=10.049..11.330 rows=2.00 loops=1)
         Workers Planned: 1
         Workers Launched: 1
         ->  Partial Aggregate  (actual time=8.513..8.513 rows=1.00 loops=2)
               ->  Parallel Seq Scan on orders  (actual time=0.180..8.478 rows=220.50 loops=2)
                     Filter: (date(created_at) = '2025-12-01'::date)
                     Rows Removed by Filter: 149780
 Execution Time: 11.436 ms
```

`date(created_at)` 对每一行计算，普通 B-Tree 无法按函数结果定位，只能顺序扫描。

写法 B：建表达式索引：

```sql
CREATE INDEX idx_orders_created_date ON orders (date(created_at));
ANALYZE orders;
```

再跑同样的查询：

```text
 Aggregate  (actual time=0.524..0.525 rows=1.00 loops=1)
   Buffers: shared hit=408 read=3
   ->  Bitmap Heap Scan on orders  (actual time=0.075..0.511 rows=441.00 loops=1)
         Recheck Cond: (date(created_at) = '2025-12-01'::date)
         Heap Blocks: exact=408
         ->  Bitmap Index Scan on idx_orders_created_date
               (actual time=0.046..0.047 rows=441.00 loops=1)
 Execution Time: 0.564 ms
```

11.4ms → 0.56ms，约 20 倍。两者结果一样，都是 441 单。

改法：

- 用范围条件改写：`created_at >= DATE '2025-12-01' AND created_at < DATE '2025-12-02'`；
- 或者建表达式索引（本例）；
- 数据仓库场景按天分区/预聚合。

原则：**把函数作用在常量上，不要作用在列上；确实要按函数查，就建表达式索引。**

## 案例三：聚合 JOIN 与并行查询

按类目统计有效订单的商品数和收入：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT p.category, COUNT(*) AS items, ROUND(SUM(oi.amount), 2) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
JOIN orders o ON o.order_id = oi.order_id
WHERE o.status IN ('paid','shipped','completed')
GROUP BY p.category
ORDER BY revenue DESC;
```

```text
 Sort  (cost=24738.74..24738.76 rows=8 width=47) (actual time=235.924..237.064 rows=8.00 loops=1)
   Sort Key: (round(sum(oi.amount), 2)) DESC
   Buffers: shared hit=3436 read=7900
   ->  Finalize GroupAggregate  (actual time=235.892..237.046 rows=8.00 loops=1)
         Group Key: p.category
         ->  Gather Merge  (actual time=234.397..235.543 rows=24.00 loops=1)
               Workers Planned: 2
               Workers Launched: 2
               ->  Partial HashAggregate  (actual time=229.353..229.357 rows=8.00 loops=3)
                     ->  Hash Join  (actual time=36.173..200.946 rows=264022.00 loops=3)
                           Hash Cond: (oi.product_id = p.product_id)
                           ->  Parallel Hash Join  (actual time=36.018..176.650 rows=264022.00 loops=3)
                                 Hash Cond: (oi.order_id = o.order_id)
                                 ->  Parallel Seq Scan on order_items oi  (actual time=2.768..94.972 rows=300000.00 loops=3)
                                 ->  Parallel Hash  (actual time=32.350..32.351 rows=88007.33 loops=3)
                                       ->  Parallel Seq Scan on orders o
                                             Filter: (status = ANY ('{paid,shipped,completed}'::order_status[]))
                                             Rows Removed by Filter: 11993
 Execution Time: 237.202 ms
```

读法：

- PostgreSQL 用了 2 个并行 worker，`Parallel Seq Scan` 扫 `order_items` 和 `orders`；
- 两个 `Hash Join` 完成连接，`Partial HashAggregate` 在 worker 内预聚合，`Gather Merge` 汇总；
- 返回 8 行，执行 237ms；比 MySQL 的单线程计划快很多，但仍然是“处理 79 万行”的量级。

这个查询的瓶颈不是“缺索引”，而是：

- 要扫描 90 万明细、30 万订单；
- 要 JOIN 商品、过滤状态、聚合 8 个类目；
- 每次都从头算，没有预聚合。

优化方向：

1. **缩小时间范围**：`AND o.created_at >= '2025-10-01'`，行数从 79 万降到 9.9 万，查询约 70～100ms；
2. **预聚合**：建 `daily_category_revenue` 汇总表/物化视图，报表只读几千行；
3. **调并行度/`work_mem`**：让 Hash Aggregate 不落盘，但这是辅助手段；
4. **物化视图**：`CREATE MATERIALIZED VIEW ...` + `REFRESH MATERIALIZED VIEW CONCURRENTLY`。

预聚合示例：

```sql
CREATE MATERIALIZED VIEW mv_category_revenue AS
SELECT date_trunc('day', o.created_at)::date AS day,
       p.category,
       COUNT(*) AS items,
       SUM(oi.amount) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
JOIN orders o ON o.order_id = oi.order_id
WHERE o.status IN ('paid','shipped','completed')
GROUP BY day, p.category;

CREATE UNIQUE INDEX ON mv_category_revenue (day, category);
```

报表查询只读汇总：

```sql
SELECT category, SUM(items) AS items, SUM(revenue) AS revenue
FROM mv_category_revenue
WHERE day >= DATE '2025-10-01'
GROUP BY category
ORDER BY revenue DESC;
```

代价是要刷新物化视图（定时/增量），以及接受报表延迟。`REFRESH MATERIALIZED VIEW CONCURRENTLY` 需要唯一索引，且比普通刷新慢，但不阻塞读。

实验结束清理：

```sql
DROP INDEX IF EXISTS idx_orders_created_date;
```

## 优化的四个杠杆

按收益从大到小：

1. **减少行数**：更早过滤、缩小时间范围、分区、归档历史数据、分页。
2. **改善访问路径**：合适的联合索引、覆盖索引（`INCLUDE`）、避免回表、正确的连接方式。
3. **改写 SQL**：keyset 分页、去掉列上的函数、把子查询改成 JOIN/EXISTS、预聚合、避免 `SELECT *`。
4. **架构层**：缓存、读写分离、物化视图/汇总表、列存/搜索引擎、异步任务。

大多数“SQL 慢”在前两层就能解决；第三层需要理解执行计划；第四层是业务架构决策。

PostgreSQL 还多一个杠杆：**并行度/资源参数**。`max_parallel_workers_per_gather`、`work_mem`、`random_page_cost` 会影响计划，但不要用调参掩盖索引/ SQL 问题。

## 常见反模式

| 反模式 | 问题 | 替代 |
|--------|------|------|
| `SELECT *` | 阻止 Index Only Scan，传输多余列 | 明确列名 |
| `LIMIT 100000, 20` | 扫描并丢弃前 10 万行 | keyset 分页 |
| `WHERE date(col) = ...` | 函数作用在列上，索引失效 | 范围条件/表达式索引 |
| `LIKE '%keyword%'` | 前导 `%` 无法走 B-Tree | `pg_trgm` GIN/全文检索 |
| `ORDER BY random()` | 全表随机排序 | 随机 ID/预生成随机列 |
| 应用层 N+1 查询 | 1 次列表 + N 次详情 | JOIN/批量查询 |
| 大表 `COUNT(*)` 做分页 | 每次扫全表/索引 | 缓存总数/近似计数 |
| 索引过多 | 写入变慢、优化器选择困难 | 按查询设计、定期清理 |
| `OR` / `NOT IN` + NULL | 索引失效或结果为空 | `UNION`/`NOT EXISTS` |
| 在事务里做网络 IO | 长事务、锁、WAL 膨胀 | 事务外调用、幂等/outbox |

## 优化后的验证

改完 SQL/索引，必须验证：

1. **再跑 `EXPLAIN (ANALYZE, BUFFERS)`**：对比实际耗时、`rows`、`loops`、`Buffers`；
2. **用生产规模的数据**：小表上的索引差异可能看不出来，甚至更慢；
3. **看 p95/p99**：单次快不代表稳定，冷缓存、并发、锁等待都要考虑；
4. **观察写入影响**：新增索引会拖慢 INSERT/UPDATE/DELETE，检查写入延迟和 WAL 量；
5. **回滚方案**：索引可以 `DROP INDEX CONCURRENTLY` 观察，SQL 改动要能回退；
6. **防止回归**：慢日志告警、`pg_stat_statements` 监控、Code Review 检查执行计划、定期 `ANALYZE`。

一个常见的误区：在开发库 1000 行的表上加索引，发现“变快了”，上线到 1000 万行却变慢。**优化要在接近真实的数据量和分布上做。**

## PostgreSQL 方言

- **`EXPLAIN (ANALYZE, BUFFERS)`**：实际执行 + 缓冲区统计；MySQL 的 `EXPLAIN ANALYZE` 没有 Buffers。
- **`pg_stat_statements`**：按总耗时/调用次数聚合 SQL，需要 `CREATE EXTENSION`。
- **`auto_explain`**：自动记录慢语句的执行计划。
- **`log_min_duration_statement`**：慢语句日志阈值，`ALTER SYSTEM` + `pg_reload_conf()`。
- **并行查询**：`Gather`/`Gather Merge`、`Parallel Seq Scan`、`max_parallel_workers_per_gather`。
- **JIT**：大查询可能启用 JIT，`EXPLAIN` 会显示 `JIT` 段；小查询 JIT 反而有开销。
- **物化视图**：`CREATE MATERIALIZED VIEW`、`REFRESH MATERIALIZED VIEW CONCURRENTLY`（需要唯一索引）。
- **`work_mem`**：排序/哈希聚合的内存上限，超过会落盘；按会话/查询调整。

## 本篇小结

- 优化从测量开始：慢日志看执行时间，`EXPLAIN (ANALYZE, BUFFERS)` 看实际耗时、行数、Buffers。
- 深分页用 keyset pagination，19ms → 0.55ms；`OFFSET` 越大越慢。
- 函数作用在列上会让索引退化成全扫描；改写范围条件或建表达式索引，11ms → 0.56ms。
- 聚合 JOIN 的瓶颈可能是“处理行数 × 连接次数”，不是缺索引；PostgreSQL 会用并行查询，但仍要减少行数/预聚合。
- 优化的四个杠杆：减少行数、改善访问路径、改写 SQL、架构层缓存/汇总。
- 改完必须用真实数据验证，关注 p95、写入影响、WAL 和回滚方案。

下一篇进入工程实践：[（十三）Schema 设计与迁移：把改表当成一次发布](13-schema-and-migrations.md)。
