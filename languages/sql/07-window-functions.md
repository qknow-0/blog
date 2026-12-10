# 窗口函数：聚合不折叠行

> 本文基于 PostgreSQL 18.4。窗口函数是标准 SQL；PostgreSQL 还支持 `GROUPS` 帧和 `FILTER` 子句。
> 系列：SQL 系列（7/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [窗口函数解决什么问题](#窗口函数解决什么问题)
- [生活比喻：不拆队伍的排名](#生活比喻不拆队伍的排名)
- [语法结构](#语法结构)
- [排名三兄弟：ROW_NUMBER、RANK、DENSE_RANK](#排名三兄弟row_numberrankdense_rank)
- [PARTITION BY：分组内的窗口](#partition-by分组内的窗口)
- [分组 Top-N](#分组-top-n)
- [LAG 与 LEAD：前后行](#lag-与-lead前后行)
- [累计与滑动窗口](#累计与滑动窗口)
- [ROWS、RANGE 与 GROUPS](#rowsrange-与-groups)
- [默认窗口帧](#默认窗口帧)
- [窗口函数与 GROUP BY](#窗口函数与-group-by)
- [最新一条：ROW_NUMBER 去重](#最新一条row_number-去重)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 窗口函数解决什么问题

普通聚合会把多行折叠成一行：

```sql
SELECT status, COUNT(*) FROM orders GROUP BY status;
```

六个状态，六行结果，每行的 `order_id` 不见了。

窗口函数不折叠行：**每一行都保留，同时多出一列“基于某个窗口算出来的值”**。

```sql
SELECT order_id, status,
       COUNT(*) OVER (PARTITION BY status) AS status_cnt
FROM orders
ORDER BY order_id
LIMIT 5;
```

```text
+----------+-----------+------------+
| order_id |  status   | status_cnt |
+----------+-----------+------------+
|        1 | completed |     210154 |
|        2 | completed |     210154 |
|        3 | paid      |      23807 |
|        4 | completed |     210154 |
|        5 | completed |     210154 |
+----------+-----------+------------+
```

每一行还是原来的订单，但多了一列“这个状态一共有多少单”。`GROUP BY` 做不到这一点——它会把行压扁。

窗口函数常见的四类用途：

- **排名**：`ROW_NUMBER`、`RANK`、`DENSE_RANK`、`NTILE`；
- **前后行**：`LAG`、`LEAD`、`FIRST_VALUE`、`LAST_VALUE`；
- **累计/滑动**：`SUM/AVG/COUNT ... OVER (ORDER BY ... ROWS BETWEEN ...)`；
- **分组内占比**：`value / SUM(value) OVER (PARTITION BY ...)`。

## 生活比喻：不拆队伍的排名

运动会颁奖：

- `GROUP BY` 像把每个班的学生合并成“班级平均分”，个人成绩不见了；
- 窗口函数像在每个人的成绩单上写“你在班里的排名”，队伍不拆，每个人还在自己的位置上。

“窗口”就是“跟你相关的那一组人”：同班同学、同月订单、当前订单之前的所有订单。`PARTITION BY` 决定窗口怎么切，`ORDER BY` 决定窗口内怎么排，`ROWS/RANGE` 决定窗口取多大。

## 语法结构

```sql
函数() OVER (
  [PARTITION BY 分区列]
  [ORDER BY 排序列]
  [ROWS|RANGE|GROUPS BETWEEN 起点 AND 终点]
)
```

- `PARTITION BY`：把结果集切成多个窗口；不写就是整个结果集一个窗口；
- `ORDER BY`：窗口内的顺序，决定排名、累计、前后行；
- 帧（frame）：窗口内取哪些行，默认和 `ORDER BY` 有关。

窗口函数在逻辑执行顺序里的位置：

```text
FROM → WHERE → GROUP BY → HAVING → 窗口函数 → SELECT → DISTINCT → ORDER BY → LIMIT
```

它在 `HAVING` 之后、`ORDER BY` 之前计算。所以**不能在同级 `WHERE` 里过滤窗口函数的结果**，必须套一层 CTE 或子查询。这也是分组 Top-N 要写两层的原因。

## 排名三兄弟：ROW_NUMBER、RANK、DENSE_RANK

三个函数都按 `ORDER BY` 排名，区别在并列：

```sql
CREATE TEMP TABLE scores (name VARCHAR(10), score INT);
INSERT INTO scores VALUES ('A', 10), ('B', 10), ('C', 9), ('D', 8);

SELECT name, score,
       ROW_NUMBER() OVER (ORDER BY score DESC) AS rn,
       RANK()       OVER (ORDER BY score DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY score DESC) AS drnk
FROM scores
ORDER BY score DESC;
```

```text
+------+-------+----+-----+------+
| name | score | rn | rnk | drnk |
+------+-------+----+-----+------+
| A    |    10 |  1 |   1 |    1 |
| B    |    10 |  2 |   1 |    1 |
| C    |     9 |  3 |   3 |    2 |
| D    |     8 |  4 |   4 |    3 |
+------+-------+----+-----+------+
```

| 函数 | 并列处理 | 下一名 | 用途 |
|------|---------|--------|------|
| `ROW_NUMBER` | 并列也给不同序号 | 连续 1,2,3,4 | 去重、取最新一条 |
| `RANK` | 并列同名次 | 跳号 1,1,3,4 | 体育排名、并列后留空 |
| `DENSE_RANK` | 并列同名次 | 不跳号 1,1,2,3 | “有多少个不同名次” |

`ROW_NUMBER` 遇到并列时，谁排前面取决于 `ORDER BY`；如果 `ORDER BY` 不能唯一确定顺序，结果可能不稳定。需要确定性时，加一个唯一列做第二排序键：

```sql
ROW_NUMBER() OVER (ORDER BY score DESC, name ASC)
```

## PARTITION BY：分组内的窗口

`PARTITION BY category` 表示“每个类目内部单独排名”，排名在每个类目里从 1 重新开始：

```sql
SELECT p.category, p.name, p.price,
       ROW_NUMBER() OVER (PARTITION BY p.category ORDER BY p.price DESC) AS rn
FROM products p
ORDER BY p.category, rn
LIMIT 6;
```

```text
+----------+----------+--------+----+
| category |   name   | price  | rn |
+----------+----------+--------+----+
| 图书     | 商品-302 | 399.61 |  1 |
| 图书     | 商品-321 | 398.62 |  2 |
| 图书     | 商品-130 | 393.83 |  3 |
| 图书     | 商品-252 | 389.56 |  4 |
| 图书     | 商品-156 | 385.03 |  5 |
| 图书     | 商品-050 | 364.00 |  6 |
+----------+----------+--------+----+
```

`PARTITION BY` 可以多列，比如 `PARTITION BY city, status`；不写就是全表一个窗口。

注意：`PARTITION BY` 不是 `GROUP BY`，它不减少行数。每个分区内的行都保留，只是各自带上分区内的计算结果。

## 分组 Top-N

“每个类目收入前 3 的商品”是窗口函数的经典场景：

```sql
WITH product_revenue AS (
  SELECT p.product_id, p.name, p.category,
         ROUND(SUM(oi.amount), 2) AS revenue
  FROM order_items oi
  JOIN products p ON p.product_id = oi.product_id
  JOIN orders o ON o.order_id = oi.order_id
  WHERE o.status IN ('paid','shipped','completed')
  GROUP BY p.product_id, p.name, p.category
),
ranked AS (
  SELECT product_id, name, category, revenue,
         ROW_NUMBER() OVER (PARTITION BY category ORDER BY revenue DESC) AS rn
  FROM product_revenue
)
SELECT category, name, revenue, rn
FROM ranked
WHERE rn <= 3
  AND category IN ('手机','电脑','图书')
ORDER BY category, rn;
```

```text
+----------+----------+-------------+----+
| category |   name   |   revenue   | rn |
+----------+----------+-------------+----+
| 图书     | 商品-321 |  1357503.20 |  1 |
| 图书     | 商品-302 |  1337435.98 |  2 |
| 图书     | 商品-130 |  1265398.84 |  3 |
| 手机     | 商品-003 | 26958884.89 |  1 |
| 手机     | 商品-285 | 26928879.37 |  2 |
| 手机     | 商品-366 | 26759191.66 |  3 |
| 电脑     | 商品-281 | 28863670.82 |  1 |
| 电脑     | 商品-305 | 28855708.75 |  2 |
| 电脑     | 商品-392 | 28605323.66 |  3 |
+----------+----------+-------------+----+
```

为什么不能直接写：

```sql
-- 错误：WHERE 执行时窗口函数还没算
SELECT ...
FROM product_revenue
WHERE ROW_NUMBER() OVER (PARTITION BY category ORDER BY revenue DESC) <= 3;
```

因为窗口函数在 `WHERE` 之后才计算。必须像上面那样，先在 CTE 里算出 `rn`，再在外层过滤。

取“前 3 名”还是“前 3 个”，要看业务：

- `ROW_NUMBER() <= 3`：固定 3 行，并列也拆开；
- `RANK() <= 3`：并列都保留，可能多于 3 行；
- `DENSE_RANK() <= 3`：按名次取，不跳号。

PostgreSQL 没有 `QUALIFY` 子句，所以必须用 CTE/子查询；BigQuery、Snowflake 支持 `QUALIFY`，写法更短。

## LAG 与 LEAD：前后行

`LAG` 取当前行之前第 N 行，`LEAD` 取之后第 N 行：

```sql
WITH monthly AS (
  SELECT to_char(created_at, 'YYYY-MM') AS month,
         ROUND(SUM(total_amount), 2) AS gmv
  FROM orders
  WHERE status IN ('paid','shipped','completed')
  GROUP BY month
)
SELECT month, gmv,
       LAG(gmv) OVER (ORDER BY month) AS prev_gmv,
       ROUND(100 * (gmv - LAG(gmv) OVER (ORDER BY month))
             / LAG(gmv) OVER (ORDER BY month), 1) AS mom_pct
FROM monthly
ORDER BY month
LIMIT 8;
```

```text
+---------+--------------+--------------+---------+
|  month  |     gmv      |   prev_gmv   | mom_pct |
+---------+--------------+--------------+---------+
| 2024-01 | 141319199.95 |         NULL |    NULL |
| 2024-02 | 129914444.22 | 141319199.95 |    -8.1 |
| 2024-03 | 139268477.54 | 129914444.22 |     7.2 |
| 2024-04 | 135628080.89 | 139268477.54 |    -2.6 |
| 2024-05 | 139676122.15 | 135628080.89 |     3.0 |
| 2024-06 | 122660724.35 | 139676122.15 |   -12.2 |
| 2024-07 | 143090312.08 | 122660724.35 |    16.7 |
| 2024-08 | 137949282.35 | 143090312.08 |    -3.6 |
+---------+--------------+--------------+---------+
```

第一行没有前一行，`LAG` 返回 NULL；`mom_pct` 也是 NULL。`LAG(gmv, 2)` 取前两行，`LAG(gmv, 1, 0)` 在边界返回默认值 0。

`LEAD` 反过来，常用于“距离下一次事件还有多久”：

```sql
SELECT user_id, order_id, created_at,
       LEAD(created_at) OVER (PARTITION BY user_id ORDER BY created_at) AS next_order_at
FROM orders
WHERE user_id = 1
ORDER BY created_at
LIMIT 5;
```

```text
+---------+----------+---------------------+---------------------+
| user_id | order_id |     created_at      |    next_order_at    |
+---------+----------+---------------------+---------------------+
|       1 |    64409 | 2024-01-09 05:46:28 | 2024-01-14 20:12:20 |
|       1 |   153790 | 2024-01-14 20:12:20 | 2024-01-22 09:07:48 |
|       1 |   298398 | 2024-01-22 09:07:48 | 2024-01-24 11:45:08 |
|       1 |   170069 | 2024-01-24 11:45:08 | 2024-01-26 18:54:44 |
|       1 |   254292 | 2024-01-26 18:54:44 | 2024-02-01 10:19:32 |
+---------+----------+---------------------+---------------------+
```

`PARTITION BY user_id` 让“上一单/下一单”按用户分组计算，不会跨用户。

## 累计与滑动窗口

累计和：

```sql
WITH monthly AS (
  SELECT to_char(created_at, 'YYYY-MM') AS month,
         ROUND(SUM(total_amount), 2) AS gmv
  FROM orders
  WHERE status IN ('paid','shipped','completed')
  GROUP BY month
)
SELECT month, gmv,
       SUM(gmv) OVER (ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_gmv,
       ROUND(AVG(gmv) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS ma3
FROM monthly
ORDER BY month
LIMIT 8;
```

```text
+---------+--------------+---------------+--------------+
|  month  |     gmv      |  running_gmv  |     ma3      |
+---------+--------------+---------------+--------------+
| 2024-01 | 141319199.95 |  141319199.95 | 141319199.95 |
| 2024-02 | 129914444.22 |  271233644.17 | 135616822.09 |
| 2024-03 | 139268477.54 |  410502121.71 | 136834040.57 |
| 2024-04 | 135628080.89 |  546130202.60 | 134937000.88 |
| 2024-05 | 139676122.15 |  685806324.75 | 138190893.53 |
| 2024-06 | 122660724.35 |  808467049.10 | 132654975.80 |
| 2024-07 | 143090312.08 |  951557361.18 | 135142386.19 |
| 2024-08 | 137949282.35 | 1089506643.53 | 134566772.93 |
+---------+--------------+---------------+--------------+
```

- `running_gmv` 是年初到当月的累计 GMV；
- `ma3` 是最近 3 个月（含当月）的移动平均；
- 第一行 `ma3` 只有 1 个月的数据，窗口会自动截断，不会报错。

帧的写法：

| 帧 | 含义 |
|----|------|
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | 从第一行到当前行 |
| `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` | 前 2 行 + 当前行，共 3 行 |
| `ROWS BETWEEN 1 FOLLOWING AND 3 FOLLOWING` | 后 1 到后 3 行 |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | 整个分区 |

## ROWS、RANGE 与 GROUPS

`ROWS` 按**物理行数**取窗口，`RANGE` 按**排序值范围**取窗口，`GROUPS` 按**并列组**取窗口。有重复值时差别很大：

```sql
CREATE TEMP TABLE frame_demo (id INT, v INT);
INSERT INTO frame_demo VALUES (1, 10), (2, 20), (3, 20), (4, 30);

SELECT id, v,
       SUM(v) OVER (ORDER BY v ROWS BETWEEN 1 PRECEDING AND CURRENT ROW)  AS rows_sum,
       SUM(v) OVER (ORDER BY v RANGE BETWEEN 1 PRECEDING AND CURRENT ROW) AS range_sum
FROM frame_demo
ORDER BY v, id;
```

```text
+----+----+----------+-----------+
| id | v  | rows_sum | range_sum |
+----+----+----------+-----------+
|  1 | 10 |       10 |        10 |
|  2 | 20 |       30 |        40 |
|  3 | 20 |       40 |        40 |
|  4 | 30 |       50 |        30 |
+----+----+----------+-----------+
```

逐行看：

- 第 1 行 `v=10`：`ROWS` 取前 1 行 + 当前行，只有 10；`RANGE` 取 `[9,10]`，也只有 10。
- 第 2 行 `v=20`：`ROWS` 取第 1 行（10）+ 当前行（20）= 30；`RANGE` 取 `[19,20]`，把两个 20 都算进去 = 40。
- 第 3 行 `v=20`：`ROWS` 取第 2 行（20）+ 当前行（20）= 40；`RANGE` 同样取所有 20 = 40。
- 第 4 行 `v=30`：`ROWS` 取第 3 行（20）+ 当前行（30）= 50；`RANGE` 取 `[29,30]`，只有 30。

结论：

- **移动平均、累计和通常用 `ROWS`**，因为你要的是“前 N 行”，不是“值在某个区间内的所有行”；
- **按时间范围聚合用 `RANGE`**，比如 `RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW`，它会把同一时间点/同一日期的所有行都算进来；
- `GROUPS` 按并列组计数，PostgreSQL 支持；MySQL 不支持 `GROUPS` 帧。

## 默认窗口帧

不写帧时，默认帧取决于有没有 `ORDER BY`：

- **有 `ORDER BY`**：默认 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`，包含当前行的所有“同伴”（排序值相同的行）；
- **没有 `ORDER BY`**：默认整个分区。

这解释了一个常见困惑：

```sql
SELECT id, v,
       SUM(v) OVER (ORDER BY v) AS running
FROM frame_demo
ORDER BY v, id;
```

```text
+----+----+---------+
| id | v  | running |
+----+----+---------+
|  1 | 10 |      10 |
|  2 | 20 |      50 |
|  3 | 20 |      50 |
|  4 | 30 |      80 |
+----+----+---------+
```

`SUM(v) OVER (ORDER BY v)` 在 `v=20` 的两行上都会把两个 20 都算进去，因为默认帧是 `RANGE`，不是 `ROWS`。如果你想要“逐行累加”，显式写 `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`。

## 窗口函数与 GROUP BY

窗口函数和 `GROUP BY` 可以出现在同一条查询里，但执行顺序是“先分组，再开窗”：

```sql
SELECT status, COUNT(*) AS cnt,
       ROUND(100 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct
FROM orders
GROUP BY status
ORDER BY cnt DESC;
```

```text
+-----------+--------+------+
|  status   |  cnt   | pct  |
+-----------+--------+------+
| completed | 210154 | 70.1 |
| shipped   |  30061 | 10.0 |
| paid      |  23807 |  7.9 |
| cancelled |  15032 |  5.0 |
| pending   |  11915 |  4.0 |
| refunded  |   9031 |  3.0 |
+-----------+--------+------+
```

`GROUP BY` 先把 30 万行压成 6 行，窗口函数再在这 6 行上算占比。`SUM(COUNT(*)) OVER ()` 里嵌套了聚合和窗口，PostgreSQL 允许；如果把窗口函数放在 `WHERE` 或 `HAVING` 里，就会报错。

## 最新一条：ROW_NUMBER 去重

“每个用户最新的一单”是窗口函数最常用的模式之一：

```sql
WITH ranked AS (
  SELECT order_id, user_id, created_at, total_amount,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
  FROM orders
)
SELECT order_id, user_id, created_at, total_amount
FROM ranked
WHERE rn = 1
ORDER BY user_id
LIMIT 5;
```

```text
+----------+---------+---------------------+--------------+
| order_id | user_id |     created_at      | total_amount |
+----------+---------+---------------------+--------------+
|   113882 |       1 | 2025-12-28 09:49:40 |      3923.12 |
|   129258 |       2 | 2025-12-23 20:09:41 |      2544.35 |
|   272006 |       3 | 2025-12-30 09:37:58 |     11293.44 |
|    95762 |       4 | 2025-12-26 01:31:03 |     10344.52 |
|   209565 |       5 | 2025-12-28 12:59:28 |     10270.08 |
+----------+---------+---------------------+--------------+
```

同样的需求也可以用相关子查询：

```sql
SELECT o.order_id, o.user_id, o.created_at, o.total_amount
FROM orders o
WHERE o.created_at = (
  SELECT MAX(o2.created_at) FROM orders o2 WHERE o2.user_id = o.user_id
)
LIMIT 5;
```

相关子查询每行执行一次；窗口函数通常一次扫描 + 排序就能算完。数据量大时，窗口函数更稳。注意：如果有同一用户同一时间的两单，`ROW_NUMBER` 只会留一条，需要加第二排序键决定留哪条。

PostgreSQL 还有 `DISTINCT ON`，也能做“每个用户最新一单”，但需要 `ORDER BY` 配合：

```sql
SELECT DISTINCT ON (user_id) user_id, order_id, created_at
FROM orders
ORDER BY user_id, created_at DESC;
```

## PostgreSQL 方言

- **窗口函数是标准 SQL**：PostgreSQL 8.4+ 支持；没有 MySQL 的版本门槛。
- **没有 `QUALIFY` 子句**：不能直接 `WHERE rn <= 3` 过滤窗口结果，必须套 CTE/子查询。
- **`ROWS` / `RANGE` / `GROUPS` 帧**：PostgreSQL 都支持；MySQL 不支持 `GROUPS`。
- **`RANGE` 的时间偏移**：支持 `RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW`，但 `ORDER BY` 必须是单个日期/数值列。
- **`LAG/LEAD` 的默认值**：`LAG(expr, offset, default)`，不写默认值时越界返回 NULL。
- **`LAST_VALUE` 的默认帧**：默认帧到当前行，`LAST_VALUE` 常拿到当前行而不是分区最后一行；要取最后一行，显式写 `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`。
- **`DISTINCT ON`**：PostgreSQL 特有，可以替代部分 `ROW_NUMBER` 场景。

## 本篇小结

- 窗口函数保留每一行，同时计算分区内的聚合/排名/前后值；`GROUP BY` 会折叠行。
- `ROW_NUMBER` 并列不重号，`RANK` 并列跳号，`DENSE_RANK` 并列不跳号；去重和取最新用 `ROW_NUMBER`。
- `PARTITION BY` 决定窗口怎么切，`ORDER BY` 决定窗口内顺序，`ROWS/RANGE/GROUPS` 决定窗口取多大。
- 分组 Top-N 要先用 CTE 算 `ROW_NUMBER`，再在外层过滤，不能直接写在 `WHERE` 里。
- `LAG/LEAD` 做环比、同比、前后事件；累计和移动平均用 `ROWS`，时间范围聚合用 `RANGE`。
- 默认帧有 `ORDER BY` 时是 `RANGE ... CURRENT ROW`，包含并列行；要逐行累加就显式写 `ROWS`。
- PostgreSQL 不支持 `QUALIFY`，但支持 `DISTINCT ON`、`GROUPS` 帧和 `FILTER`。

下一篇开始写数据：[（八）写入与事务边界：INSERT、UPDATE、DELETE 的安全姿势](08-writes-and-transactions.md)。
