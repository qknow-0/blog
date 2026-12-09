# 聚合与分组：GROUP BY 之后，世界变小了

> 本文基于 MySQL 9.7.0。`ONLY_FULL_GROUP_BY` 从 MySQL 5.7.5 起默认开启；`WITH ROLLUP` 是 MySQL 方言。
> 系列：SQL 系列（4/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [聚合是什么](#聚合是什么)
- [生活比喻：把账单装订成册](#生活比喻把账单装订成册)
- [五个聚合函数](#五个聚合函数)
- [GROUP BY：分组语义](#group-by分组语义)
- [HAVING：过滤分组](#having过滤分组)
- [ONLY_FULL_GROUP_BY：为什么不让我选 username](#only_full_group_by为什么不让我选-username)
- [条件聚合：一条 SQL 做漏斗](#条件聚合一条-sql-做漏斗)
- [WITH ROLLUP：小计与总计](#with-rollup小计与总计)
- [COUNT 的三种写法](#count-的三种写法)
- [聚合与 NULL](#聚合与-null)
- [实战：月度 GMV](#实战月度-gmv)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 聚合是什么

前面的查询都是一行进、一行出。聚合是**多行进、一行出**：

```sql
SELECT COUNT(*) FROM orders;
```

30 万行订单，压缩成一个数字。`GROUP BY` 则把“多行进、一行出”按某个维度切分成多组，每组输出一行：

```sql
SELECT status, COUNT(*) FROM orders GROUP BY status;
```

六个状态，六行结果。聚合的本质是**折叠**：把一组明细行折叠成一个汇总值。

## 生活比喻：把账单装订成册

想象桌上有 30 万张订单小票：

- `GROUP BY status`：按状态分成六摞；
- `COUNT(*)`：数每摞有多少张；
- `SUM(total_amount)`：把每摞的金额加起来；
- `AVG(total_amount)`：每摞的总金额除以张数；
- `HAVING`：只保留张数超过 10 万的那几摞；
- `SELECT status, COUNT(*)`：给每摞贴一个标签，写上张数。

装订成册之后，**单张小票就看不见了**。你只能说“已完成这一摞有 210154 张”，不能说“第 7 张的金额是多少”。这就是为什么 `GROUP BY` 之后不能随便选普通列——数据库不知道你想看哪一张小票。

## 五个聚合函数

| 函数 | 作用 | 是否忽略 NULL |
|------|------|--------------|
| `COUNT(*)` | 行数 | 不适用（数行） |
| `COUNT(col)` | 非 NULL 值个数 | 是 |
| `SUM(col)` | 求和 | 是 |
| `AVG(col)` | 平均值 | 是（分母是非 NULL 行数） |
| `MIN(col)` / `MAX(col)` | 最小/最大值 | 是 |

`COUNT(DISTINCT col)` 统计去重后的非 NULL 值。聚合函数可以组合表达式，比如 `SUM(quantity * unit_price)`、`AVG(DATEDIFF(paid_at, created_at))`。

聚合函数**不能嵌套**：

```sql
-- 错误：聚合函数不能套聚合函数
SELECT MAX(COUNT(*)) FROM orders GROUP BY status;
```

要取“最大的分组计数”，得用子查询或窗口函数：

```sql
SELECT MAX(cnt) FROM (
  SELECT COUNT(*) AS cnt FROM orders GROUP BY status
) t;
```

## GROUP BY：分组语义

`GROUP BY` 后面写分组键，可以是一列、多列或表达式：

```sql
SELECT status, COUNT(*) AS cnt
FROM orders
GROUP BY status
ORDER BY cnt DESC;
```

```text
+-----------+--------+
| status    | cnt    |
+-----------+--------+
| completed | 210154 |
| shipped   |  30061 |
| paid      |  23807 |
| cancelled |  15032 |
| pending   |  11915 |
| refunded  |   9031 |
+-----------+--------+
```

执行过程：先按 `status` 把行分成六组，再对每组执行 `COUNT(*)`，最后每组输出一行。`GROUP BY` 之后的 `SELECT` 只能出现：

- `GROUP BY` 里的列；
- 聚合函数；
- 由它们组成的表达式。

多列分组：

```sql
SELECT city, status, COUNT(*) AS users
FROM users
GROUP BY city, status
ORDER BY city, status
LIMIT 6;
```

```text
+--------+----------+-------+
| city   | status   | users |
+--------+----------+-------+
| 上海   | active   |   267 |
| 上海   | inactive |    20 |
| 上海   | banned   |    13 |
| 北京   | active   |   397 |
| 北京   | inactive |    24 |
| 北京   | banned   |    17 |
+--------+----------+-------+
```

分组键是 `(city, status)` 组合，所以同一个城市会出现多行。`NULL` 也会形成一个独立的组；`GROUP BY` 把 NULL 当作“同一组”，这和 `WHERE col = NULL` 的语义不同。

## HAVING：过滤分组

`WHERE` 过滤行，`HAVING` 过滤组。`HAVING` 在 `GROUP BY` 之后执行，所以能用聚合函数：

```sql
SELECT status, COUNT(*) AS cnt
FROM orders
GROUP BY status
HAVING COUNT(*) > 20000
ORDER BY cnt DESC;
```

```text
+-----------+--------+
| status    | cnt    |
+-----------+--------+
| completed | 210154 |
| shipped   |  30061 |
| paid      |  23807 |
+-----------+--------+
```

如果条件只依赖单行，放在 `WHERE` 里更高效：

```sql
-- 推荐：先过滤掉不参与统计的订单，再分组
SELECT status, COUNT(*) AS cnt
FROM orders
WHERE created_at >= '2025-01-01'
GROUP BY status;

-- 不推荐：先把所有订单分组，再丢掉不要的组
SELECT status, COUNT(*) AS cnt
FROM orders
GROUP BY status
HAVING status IN ('completed', 'shipped');
```

第二个写法能跑，但分组阶段处理了 30 万行，而第一个写法只处理 2025 年的订单。**能在 `WHERE` 里过滤的，不要拖到 `HAVING`。**

`HAVING` 也可以不带 `GROUP BY`，此时整张表被当成一个组：

```sql
SELECT COUNT(*) AS cnt FROM orders HAVING COUNT(*) > 0;
```

这种写法很少用，知道它合法即可。

## ONLY_FULL_GROUP_BY：为什么不让我选 username

如果你写：

```sql
SELECT city, username, COUNT(*) AS users
FROM users
GROUP BY city;
```

MySQL 会报错：

```text
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains
nonaggregated column 'shop.users.username' which is not functionally dependent on
columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

原因很直观：北京有 438 个用户，`SELECT username` 到底要显示哪一个？MySQL 5.7.5 之前会随便挑一个，结果不确定；5.7.5 之后默认开启 `ONLY_FULL_GROUP_BY`，直接拒绝这种有歧义的查询。

三种处理方式：

1. **把列加进 GROUP BY**：如果业务上确实按 `(city, username)` 分组，就写全；
2. **用聚合函数包住**：比如 `MIN(username)`、`MAX(username)`，明确要哪一个；
3. **用 `ANY_VALUE` 明确表示“随便一个”**：

```sql
SELECT city, ANY_VALUE(username) AS sample_user, COUNT(*) AS users
FROM users
GROUP BY city
ORDER BY users DESC
LIMIT 3;
```

```text
+--------+-------------+-------+
| city   | sample_user | users |
+--------+-------------+-------+
| 北京   | user_0002   |   438 |
| 上海   | user_0012   |   300 |
| 广州   | user_0006   |   240 |
+--------+-------------+-------+
```

`ANY_VALUE` 不是“修复错误”，而是**把不确定性写进 SQL**：你明确告诉数据库“这里我只要一个代表值”。如果业务需要确定值，还是用 `MIN/MAX` 或子查询。

有一个例外：如果 `GROUP BY` 的列是主键或唯一键，MySQL 能识别函数依赖，允许选其他列：

```sql
SELECT order_id, user_id
FROM orders
GROUP BY order_id
LIMIT 3;
```

```text
+----------+---------+
| order_id | user_id |
+----------+---------+
|    64409 |       1 |
|   153790 |       1 |
|   298398 |       1 |
+----------+---------+
```

`order_id` 是主键，确定一个 `order_id` 就确定了整行，所以 `user_id` 没有歧义。这是 SQL 标准的函数依赖，不是 MySQL 的随意放宽。

## 条件聚合：一条 SQL 做漏斗

聚合函数配合 `CASE` 或布尔表达式，可以在一条 SQL 里同时算多个指标。这在报表和漏斗分析里非常常用。

先看事件表的分布：

```sql
SELECT event_type, COUNT(*) AS event_cnt, COUNT(DISTINCT user_id) AS users
FROM events
GROUP BY event_type
ORDER BY event_cnt DESC;
```

```text
+------------+-----------+-------+
| event_type | event_cnt | users |
+------------+-----------+-------+
| view       |    495657 |  2000 |
| cart       |     74414 |   800 |
| favorite   |     29929 |   300 |
+------------+-----------+-------+
```

`events` 的设计是分层的：2000 个用户有浏览行为，其中 800 个有加购，300 个有收藏。用条件聚合可以一行算出来：

```sql
SELECT COUNT(DISTINCT CASE WHEN event_type = 'view' THEN user_id END) AS viewers,
       COUNT(DISTINCT CASE WHEN event_type = 'cart' THEN user_id END) AS carters,
       COUNT(DISTINCT CASE WHEN event_type = 'favorite' THEN user_id END) AS favoriters
FROM events;
```

```text
+---------+---------+------------+
| viewers | carters | favoriters |
+---------+---------+------------+
|    2000 |     800 |        300 |
+---------+---------+------------+
```

`CASE WHEN ... THEN user_id END` 对不匹配的行返回 `NULL`，`COUNT(DISTINCT ...)` 自动跳过 NULL，所以每个指标只统计对应行为的用户。浏览→加购转化率 40.0%，浏览→收藏转化率 15.0%。

MySQL 里布尔表达式返回 1/0，所以条件计数还可以写得更短：

```sql
SELECT COUNT(*) AS orders,
       SUM(status = 'completed') AS completed,
       SUM(status = 'cancelled') AS cancelled,
       SUM(CASE WHEN status IN ('paid','shipped','completed') THEN total_amount ELSE 0 END) AS gmv
FROM orders;
```

```text
+--------+-----------+-----------+---------------+
| orders | completed | cancelled | gmv           |
+--------+-----------+-----------+---------------+
| 300000 |    210154 |     15032 | 3433146802.73 |
+--------+-----------+-----------+---------------+
```

`SUM(status = 'completed')` 等价于“completed 的行数”，因为每行贡献 1 或 0。`SUM(CASE WHEN ... THEN total_amount ELSE 0 END)` 则是“只对有效状态求和”。这种写法比多条 `SELECT` 快，也比 `GROUP BY status` 更适合“一行多指标”的报表。

但要注意：`SUM(条件)` 依赖 MySQL 把布尔转成 1/0 的行为，其他数据库可能要求 `CASE WHEN`。跨库时用 `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` 更稳。

## WITH ROLLUP：小计与总计

`WITH ROLLUP` 在分组结果后追加小计/总计行，用 NULL 表示汇总层级：

```sql
SELECT category, COUNT(*) AS products, ROUND(AVG(price), 2) AS avg_price
FROM products
GROUP BY category WITH ROLLUP;
```

```text
+----------+----------+-----------+
| category | products | avg_price |
+----------+----------+-----------+
| 图书     |       53 |    212.45 |
| 家电     |       69 |   3026.59 |
| 手机     |       68 |   4175.54 |
| 服饰     |       84 |   1746.20 |
| 电脑     |       61 |   4401.59 |
| 美妆     |       35 |    927.80 |
| 运动     |       41 |   1220.78 |
| 食品     |       89 |    394.32 |
| NULL     |      500 |   2073.66 |
+----------+----------+-----------+
```

最后一行 `category = NULL` 是全表总计：500 个商品，平均价格 2073.66。`ROLLUP` 生成的是**层级汇总**，多列分组时会生成多级小计：

```sql
SELECT city, status, COUNT(*) AS users
FROM users
GROUP BY city, status WITH ROLLUP;
```

结果会包含：

- 每个 `(city, status)` 组合；
- 每个 `city` 的小计（`status = NULL`）；
- 全表总计（`city = NULL, status = NULL`）。

注意：`ROLLUP` 产生的 NULL 和真实数据里的 NULL 长得一样。MySQL 8.0 提供 `GROUPING()` 函数区分：

```sql
SELECT city, COUNT(*) AS users, GROUPING(city) AS is_total
FROM users
GROUP BY city WITH ROLLUP;
```

```text
+--------+-------+----------+
| city   | users | is_total |
+--------+-------+----------+
| 上海   |   300 |        0 |
| 北京   |   438 |        0 |
| 南京   |   118 |        0 |
| 广州   |   240 |        0 |
| 成都   |   155 |        0 |
| 杭州   |   186 |        0 |
| 武汉   |   126 |        0 |
| 深圳   |   189 |        0 |
| 苏州   |   131 |        0 |
| 西安   |   117 |        0 |
| NULL   |  2000 |        1 |
+--------+-------+----------+
```

`GROUPING(city) = 1` 表示这一行是汇总行，不是真实城市值。

## COUNT 的三种写法

| 写法 | 含义 | 示例结果 |
|------|------|---------|
| `COUNT(*)` | 行数，包括所有 NULL | 300000 |
| `COUNT(paid_at)` | `paid_at` 非 NULL 的行数 | 273053 |
| `COUNT(DISTINCT status)` | `status` 去重后的非 NULL 值个数 | 6 |

```sql
SELECT COUNT(*) AS orders,
       COUNT(paid_at) AS paid_orders,
       COUNT(*) - COUNT(paid_at) AS unpaid_orders
FROM orders;
```

```text
+--------+-------------+---------------+
| orders | paid_orders | unpaid_orders |
+--------+-------------+---------------+
| 300000 |      273053 |         26947 |
+--------+-------------+---------------+
```

几个常见误区：

- **`COUNT(*)` 不比 `COUNT(1)` 慢**。InnoDB 对 `COUNT(*)` 有专门优化，`COUNT(1)` 不会更快；可读性上 `COUNT(*)` 更清楚。
- **`COUNT(col)` 跳过 NULL**，所以 `COUNT(paid_at)` 不是“订单总数”，而是“已支付订单数”。
- **`COUNT(DISTINCT col)` 也跳过 NULL**，多个 NULL 只算 0 个。
- **`COUNT(*)` 在 InnoDB 里也不是 O(1)**：它要扫一个最小的二级索引来数行，表越大越慢。缓存计数、汇总表是常见的优化手段。

## 聚合与 NULL

聚合函数对 NULL 的处理不统一：

- `COUNT(*)` 数行，不看列值；
- `COUNT(col)`、`SUM(col)`、`AVG(col)`、`MIN/MAX(col)` 都忽略 NULL；
- `SUM` 在全是 NULL 的组上返回 NULL，不是 0；
- `AVG` 的分母是**非 NULL 行数**，不是总行数。

```sql
CREATE TEMPORARY TABLE null_agg (id INT PRIMARY KEY, v INT NULL);
INSERT INTO null_agg VALUES (1, 10), (2, NULL), (3, 20), (4, NULL);
SELECT COUNT(*) AS rows_cnt, COUNT(v) AS non_null, SUM(v) AS sum_v, AVG(v) AS avg_v
FROM null_agg;
```

```text
+----------+----------+-------+---------+
| rows_cnt | non_null | sum_v | avg_v   |
+----------+----------+-------+---------+
|        4 |        2 |    30 | 15.0000 |
+----------+----------+-------+---------+
```

`AVG = 30 / 2 = 15`，不是 `30 / 4 = 7.5`。如果业务要求“NULL 当 0 参与平均”，得显式写：

```sql
SELECT AVG(COALESCE(v, 0)) AS avg_with_zero FROM null_agg;
```

```text
+---------------+
| avg_with_zero |
+---------------+
|        7.5000 |
+---------------+
```

`SUM` 在空组上的行为也要注意：

```sql
SELECT SUM(v) AS sum_empty FROM null_agg WHERE id > 100;
```

```text
+-----------+
| sum_empty |
+-----------+
|      NULL |
+-----------+
```

想让空组返回 0，用 `COALESCE(SUM(v), 0)`。

## 实战：月度 GMV

把订单按月分组，统计订单数、GMV、客单价：

```sql
SELECT DATE_FORMAT(created_at, '%Y-%m') AS month,
       COUNT(*) AS orders,
       ROUND(SUM(total_amount), 2) AS gmv,
       ROUND(AVG(total_amount), 2) AS avg_order
FROM orders
WHERE status IN ('paid','shipped','completed')
GROUP BY month
ORDER BY month
LIMIT 6;
```

```text
+---------+--------+--------------+-----------+
| month   | orders | gmv          | avg_order |
+---------+--------+--------------+-----------+
| 2024-01 |  11365 | 141319199.95 |  12434.60 |
| 2024-02 |  10333 | 129914444.22 |  12572.77 |
| 2024-03 |  11316 | 139268477.54 |  12307.22 |
| 2024-04 |  10850 | 135628080.89 |  12500.28 |
| 2024-05 |  11230 | 139676122.15 |  12437.77 |
| 2024-06 |  10962 | 122660724.35 |  11189.63 |
+---------+--------+--------------+-----------+
```

几个值得注意的点：

- **GMV 的口径写死在 `WHERE` 里**：只算 `paid/shipped/completed`，不含待支付、取消、退款。报表里一定要把口径写清楚，否则不同人算出的 GMV 对不上。
- **`GROUP BY month` 用的是表达式**，不是列。MySQL 允许 `GROUP BY` 用 `SELECT` 别名（这里 `month`），但跨库时建议重复表达式或用子查询。
- **6 月 GMV 明显下降**：这是种子数据里的 618 折扣（单价 0.90 倍）造成的，不是查询错误。真实业务里，促销月的“订单数上升、客单价下降”很常见。
- **`ORDER BY month`** 按字符串排序，`YYYY-MM` 格式刚好和日期顺序一致；如果格式是 `MM/YYYY`，排序就会错。

想看全年 12 个月，把 `LIMIT 6` 去掉；11/12 月会出现双 11/双 12 的 GMV 峰值，第七篇会用窗口函数算环比。

## MySQL 方言

- **`WITH ROLLUP`**：MySQL 写法；标准 SQL 用 `GROUP BY ROLLUP(...)` 或 `GROUPING SETS`，PostgreSQL 也支持 `ROLLUP`。
- **`ANY_VALUE`**：MySQL 特有，用来绕过 `ONLY_FULL_GROUP_BY` 的歧义检查。
- **`GROUPING()`**：MySQL 8.0 支持，用来区分 `ROLLUP` 产生的 NULL 和真实 NULL。
- **布尔求和**：`SUM(status = 'completed')` 依赖 MySQL 把布尔转成 1/0；跨库时用 `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`。
- **`GROUP_CONCAT`**：MySQL 特有的组内字符串拼接，比如 `GROUP_CONCAT(username ORDER BY user_id SEPARATOR ',')`；默认长度受 `group_concat_max_len` 限制。
- **`ONLY_FULL_GROUP_BY`**：MySQL 5.7.5 起默认开启；老项目可能关掉了，不代表写法正确。

## 本篇小结

- 聚合是多行折叠成一行；`GROUP BY` 按维度分组，每组一行。
- `WHERE` 过滤行，`HAVING` 过滤组；能在 `WHERE` 过滤的不要拖到 `HAVING`。
- `ONLY_FULL_GROUP_BY` 拒绝有歧义的非聚合列；加进 `GROUP BY`、用聚合函数或 `ANY_VALUE` 明确表达意图。
- 条件聚合 `COUNT(DISTINCT CASE WHEN ...)` / `SUM(CASE WHEN ...)` 是一条 SQL 多指标的核心技巧。
- `WITH ROLLUP` 生成小计/总计，用 `GROUPING()` 区分汇总行。
- `COUNT(*)` 数行，`COUNT(col)` 跳过 NULL，`AVG` 的分母是非 NULL 行数。

下一篇把表拼起来：[（五）JOIN：关系数据库的「关系」到底指什么](05-joins.md)。
