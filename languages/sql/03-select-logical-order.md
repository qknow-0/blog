# SELECT 的逻辑执行顺序：你写的顺序，不是它执行的顺序

> 本文基于 MySQL 9.7.0。逻辑执行顺序是 SQL 标准的语义顺序，物理执行计划可能完全不同。
> 系列：SQL 系列（3/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [一条 SQL 的书写顺序不等于执行顺序](#一条-sql-的书写顺序不等于执行顺序)
- [生活比喻：点菜与出菜](#生活比喻点菜与出菜)
- [逻辑执行顺序](#逻辑执行顺序)
- [FROM 与 JOIN：先确定数据源](#from-与-join先确定数据源)
- [WHERE：行级过滤，别名还不可见](#where行级过滤别名还不可见)
- [GROUP BY 与 HAVING：分组之后](#group-by-与-having分组之后)
- [SELECT：投影与别名](#select投影与别名)
- [DISTINCT：对结果去重](#distinct对结果去重)
- [ORDER BY：排序与 NULL](#order-by排序与-null)
- [LIMIT：截断与深分页](#limit截断与深分页)
- [三值逻辑在 WHERE 里的表现](#三值逻辑在-where-里的表现)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 一条 SQL 的书写顺序不等于执行顺序

我们习惯这样写查询：

```sql
SELECT city, COUNT(*) AS users
FROM users
WHERE status = 'active'
GROUP BY city
HAVING COUNT(*) >= 150
ORDER BY users DESC
LIMIT 5;
```

从上到下读，像是“先选列，再过滤，再分组，再排序”。但数据库不是这么执行的。SQL 的**逻辑执行顺序**是：

```text
FROM / JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

`SELECT` 排在 `WHERE`、`GROUP BY`、`HAVING` 后面。这就是为什么 `WHERE` 里不能使用 `SELECT` 起的别名——那时候别名还不存在。

先记住一句话：**书写顺序是给人看的，逻辑顺序是给语义看的，物理执行是优化器决定的。** 三者不是一回事。

## 生活比喻：点菜与出菜

你在餐厅点菜，菜单上写的是：

```text
凉菜 → 热菜 → 主食 → 甜点
```

这是**书写顺序**，方便你阅读。厨房真正的流程是：

```text
备菜 → 热菜 → 凉菜 → 主食 → 甜点
```

热菜先下锅，凉菜最后拌，因为凉菜放久了会不好吃。厨房不会按菜单排版顺序做菜。

SQL 也是这样：你按 `SELECT ... FROM ... WHERE ...` 写，数据库按“先找表、再过滤、再分组、最后算列和排序”的逻辑执行。优化器还会进一步调整：能走索引就走索引，能下推的过滤就下推，`ORDER BY` 能利用索引就省掉排序。

## 逻辑执行顺序

```mermaid
flowchart TD
    FROM["FROM / JOIN<br/>确定数据源，生成工作集"] --> WHERE["WHERE<br/>逐行过滤"]
    WHERE --> GROUP["GROUP BY<br/>按列分组"]
    GROUP --> HAVING["HAVING<br/>过滤分组"]
    HAVING --> SELECT["SELECT<br/>计算表达式与别名"]
    SELECT --> DISTINCT["DISTINCT<br/>对投影结果去重"]
    DISTINCT --> ORDER["ORDER BY<br/>排序"]
    ORDER --> LIMIT["LIMIT<br/>截断结果"]
```

逐个阶段看。

## FROM 与 JOIN：先确定数据源

`FROM` 决定从哪些表取数据，`JOIN` 决定表怎么拼。这个阶段生成一个“工作集”，后面的 `WHERE`、`GROUP BY` 都在这个集合上操作。

单表查询最简单：

```sql
FROM users
```

多表连接时，`FROM a JOIN b ON ...` 先按连接条件把行拼起来。连接类型和连接条件会在第五篇展开；这里只需要知道：**`WHERE` 是在连接之后、分组之前执行的。**

这也解释了一个常见问题：`LEFT JOIN` 的 `ON` 和 `WHERE` 为什么不等价？因为 `ON` 属于连接阶段，`WHERE` 属于连接后的过滤阶段。第五篇会用真实数据演示。

## WHERE：行级过滤，别名还不可见

`WHERE` 对工作集逐行判断，只保留结果为 `TRUE` 的行。它发生在 `GROUP BY` 之前，也发生在 `SELECT` 之前。

```sql
SELECT city, COUNT(*) AS users
FROM users
WHERE status = 'active'
GROUP BY city;
```

这里 `status` 是表里的列，`WHERE` 能直接看到。但 `SELECT` 里起的别名 `users`，`WHERE` 看不到：

```sql
SELECT city, COUNT(*) AS users
FROM users
WHERE users > 100
GROUP BY city;
```

```text
ERROR 1054 (42S22): Unknown column 'users' in 'where clause'
```

原因就是逻辑顺序：`WHERE` 执行时，`SELECT` 还没发生，别名还不存在。

`WHERE` 只做行级过滤，不要在这里写聚合函数：

```sql
-- 错误：WHERE 阶段还没有分组，COUNT(*) 没有意义
SELECT city FROM users WHERE COUNT(*) > 100 GROUP BY city;
```

```text
ERROR 1111 (HY000): Invalid use of group function
```

聚合条件是 `HAVING` 的职责。

## GROUP BY 与 HAVING：分组之后

`GROUP BY` 把工作集按列值切成若干组，每组最终输出一行。分组之后，**普通列不能直接出现在 `SELECT` 里**，除非它在 `GROUP BY` 中，或者被聚合函数包住。

```sql
SELECT city, COUNT(*) AS users
FROM users
WHERE status = 'active'
GROUP BY city
HAVING COUNT(*) >= 150
ORDER BY users DESC
LIMIT 5;
```

```text
+--------+-------+
| city   | users |
+--------+-------+
| 北京   |   397 |
| 上海   |   267 |
| 广州   |   216 |
| 杭州   |   165 |
| 深圳   |   165 |
+--------+-------+
```

执行过程：

1. `FROM users`：拿到 2000 行；
2. `WHERE status = 'active'`：过滤掉 inactive / banned，剩下约 1760 行；
3. `GROUP BY city`：按城市分成 10 组；
4. `HAVING COUNT(*) >= 150`：只保留组内行数 ≥ 150 的组；
5. `SELECT`：输出城市名和计数，别名 `users`；
6. `ORDER BY users DESC`：按计数倒序；
7. `LIMIT 5`：取前 5 个城市。

`HAVING` 在 `GROUP BY` 之后，所以它能用聚合函数，也能用 `SELECT` 里的别名（MySQL 扩展）：

```sql
SELECT city, COUNT(*) AS users
FROM users
GROUP BY city
HAVING users > 300
ORDER BY users DESC;
```

```text
+--------+-------+
| city   | users |
+--------+-------+
| 北京   |   438 |
+--------+-------+
```

注意：标准 SQL 不保证 `HAVING` 能引用 `SELECT` 别名，MySQL 允许；跨数据库时建议在 `HAVING` 里重复聚合表达式，或者用子查询/CTE。

`WHERE` 和 `HAVING` 的分工：

| 子句 | 执行阶段 | 作用对象 | 能否用聚合 | 性能 |
|------|---------|---------|-----------|------|
| `WHERE` | 分组前 | 单行 | 不能 | 先过滤，通常更快 |
| `HAVING` | 分组后 | 分组 | 能 | 分组后才过滤，可能白算 |

能放在 `WHERE` 的条件，不要放到 `HAVING`。先把不需要的行过滤掉，再分组，代价更小。

## SELECT：投影与别名

`SELECT` 决定最终输出哪些列、做什么计算。它发生在 `GROUP BY` / `HAVING` 之后，所以：

- 可以用聚合函数；
- 可以用 `CASE`、`COALESCE`、算术表达式；
- 可以起别名；
- 别名可以被 `ORDER BY` 引用，但不能被 `WHERE` 引用。

```sql
SELECT order_id, total_amount,
       CASE WHEN total_amount >= 20000 THEN '高客单'
            WHEN total_amount >= 10000 THEN '中客单'
            ELSE '低客单' END AS bucket
FROM orders
ORDER BY order_id DESC
LIMIT 5;
```

```text
+----------+--------------+-----------+
| order_id | total_amount | bucket    |
+----------+--------------+-----------+
|   300000 |      8939.96 | 低客单    |
|   299999 |      9238.28 | 低客单    |
|   299998 |      9115.51 | 低客单    |
|   299997 |     30193.02 | 高客单    |
|   299996 |     15306.34 | 中客单    |
+----------+--------------+-----------+
```

`CASE` 是表达式，不是语句；它可以在 `SELECT`、`WHERE`、`ORDER BY` 里使用。`bucket` 只是输出别名，不能在同级 `WHERE` 里用。

`SELECT *` 的问题是：

- 返回不需要的列，增加网络传输和内存；
- 表结构变化时，应用可能拿到意料之外的列；
- 覆盖索引可能失效，因为 `*` 通常需要回表。

日常查询尽量写明确列名；调试时再用 `SELECT *`。

## DISTINCT：对结果去重

`DISTINCT` 作用于 `SELECT` 投影后的整行，不是单个列。

```sql
SELECT COUNT(*) AS total,
       COUNT(DISTINCT city) AS cities,
       COUNT(DISTINCT status) AS statuses,
       COUNT(DISTINCT city, status) AS city_status_pairs
FROM users;
```

```text
+-------+--------+----------+-------------------+
| total | cities | statuses | city_status_pairs |
+-------+--------+----------+-------------------+
|  2000 |     10 |        3 |                30 |
+-------+--------+----------+-------------------+
```

`COUNT(DISTINCT city, status)` 统计的是“城市 + 状态”组合的数量，10 个城市 × 3 种状态 = 30 种组合。如果是 `SELECT DISTINCT city, status`，去重的是整行组合，不是单独的 `city` 或 `status`。

`DISTINCT` 通常意味着排序或哈希去重，数据量大时成本不低。能用 `GROUP BY` 或 `EXISTS` 替代时，先看执行计划。

## ORDER BY：排序与 NULL

`ORDER BY` 在 `SELECT` 和 `DISTINCT` 之后执行，所以它能用：

- 列名；
- `SELECT` 别名；
- 表达式；
- 列的位置（`ORDER BY 2`，MySQL 支持，但不建议）。

NULL 在 MySQL 的排序里：

- `ASC`：NULL 在最前；
- `DESC`：NULL 在最后。

```sql
CREATE TEMPORARY TABLE null_sort (id INT PRIMARY KEY, v INT NULL);
INSERT INTO null_sort VALUES (1, 20), (2, NULL), (3, 10);

SELECT id, v FROM null_sort ORDER BY v ASC;
SELECT id, v FROM null_sort ORDER BY v DESC;
```

```text
+----+------+
| id | v    |
+----+------+
|  2 | NULL |
|  3 |   10 |
|  1 |   20 |
+----+------+

+----+------+
| id | v    |
+----+------+
|  1 |   20 |
|  3 |   10 |
|  2 | NULL |
+----+------+
```

如果想让 NULL 固定排在最后（升序），可以加一个排序键：

```sql
SELECT id, v FROM null_sort ORDER BY v IS NULL, v;
```

`v IS NULL` 返回 0/1，先按“是否为空”排序，再按值排序。

**没有 `ORDER BY` 的查询，结果顺序不保证。** 今天按主键顺序返回，明天加了索引、改了执行计划，顺序可能就变了。分页、导出、对账这类场景必须显式排序。

## LIMIT：截断与深分页

`LIMIT` 在 `ORDER BY` 之后执行，取排序结果的前 N 行。

```sql
SELECT order_id, user_id, total_amount
FROM orders
ORDER BY order_id DESC
LIMIT 5;
```

```text
+----------+---------+--------------+
| order_id | user_id | total_amount |
+----------+---------+--------------+
|   300000 |    1722 |      8939.96 |
|   299999 |    1302 |      9238.28 |
|   299998 |    1284 |      9115.51 |
|   299997 |     227 |     30193.02 |
|   299996 |     277 |     15306.34 |
+----------+---------+--------------+
```

`LIMIT 5 OFFSET 299995` 也能拿到最后 5 行：

```sql
SELECT order_id, user_id, total_amount
FROM orders
ORDER BY order_id
LIMIT 5 OFFSET 299995;
```

```text
+----------+---------+--------------+
| order_id | user_id | total_amount |
+----------+---------+--------------+
|   299996 |     277 |     15306.34 |
|   299997 |     227 |     30193.02 |
|   299998 |    1284 |      9115.51 |
|   299999 |    1302 |      9238.28 |
|   300000 |    1722 |      8939.96 |
+----------+---------+--------------+
```

但 `OFFSET` 不是“跳过”的魔法：数据库要先产生前 299995 行，再丢掉。翻到第 2 万页时，前面几万页的数据都被扫了一遍。深分页的优化（keyset pagination）在第十二篇展开。

## 三值逻辑在 WHERE 里的表现

`WHERE` 只保留结果为 `TRUE` 的行。`NULL` 参与比较时，结果是 `UNKNOWN`，不是 `TRUE`，所以不会被保留。

```sql
SELECT 1 = 1 AS t, 1 = NULL AS unknown, NULL = NULL AS null_eq, NULL IS NULL AS is_null;
```

```text
+---+---------+---------+---------+
| t | unknown | null_eq | is_null |
+---+---------+---------+---------+
| 1 |    NULL |    NULL |       1 |
+---+---------+---------+---------+
```

- `1 = 1` 是 `TRUE`；
- `1 = NULL` 是 `UNKNOWN`；
- 连 `NULL = NULL` 也是 `UNKNOWN`；
- 只有 `IS NULL` 返回 `TRUE`。

所以在 `WHERE` 里判断空值，必须写 `IS NULL` / `IS NOT NULL`；`= NULL` 和 `!= NULL` 都不会命中任何行。第二篇已经用 `NOT IN (10, NULL)` 演示过这个坑，这里不再重复。

`COALESCE` / `IFNULL` 可以在表达式层把 NULL 换掉：

```sql
SELECT order_id, paid_at, COALESCE(paid_at, '未支付') AS paid_label
FROM orders
WHERE paid_at IS NULL
ORDER BY order_id
LIMIT 3;
```

```text
+----------+---------+------------+
| order_id | paid_at | paid_label |
+----------+---------+------------+
|       26 | NULL    | 未支付     |
|       39 | NULL    | 未支付     |
|       58 | NULL    | 未支付     |
+----------+---------+------------+
```

注意：`COALESCE` 只改变输出，不改变过滤条件；`WHERE paid_at IS NULL` 仍然要单独写。

## MySQL 方言

- **别名可见性**：MySQL 允许 `HAVING` 和 `ORDER BY` 引用 `SELECT` 别名；`WHERE` 不行。标准 SQL 对 `HAVING` 别名的支持因数据库而异。
- **`LIMIT offset, count`**：MySQL 写法；标准 SQL 用 `OFFSET ... FETCH`，PostgreSQL 两种都支持。
- **`ORDER BY` 列位置**：`ORDER BY 2` 表示按第 2 列排序，MySQL 支持，但列顺序变化时容易出错，不建议。
- **NULL 排序**：MySQL 没有 `NULLS FIRST/LAST` 语法；用 `ORDER BY col IS NULL, col` 控制。
- **`LIMIT` 必须配合 `ORDER BY`**：没有排序的 `LIMIT` 结果是“随机的”，不是“前 N 个”。

## 本篇小结

- 逻辑执行顺序：`FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`。
- `WHERE` 在 `SELECT` 之前，所以不能用别名；`HAVING`、`ORDER BY` 在 `SELECT` 之后，可以用别名。
- 能放 `WHERE` 的过滤条件不要放 `HAVING`，先过滤再分组更省。
- `DISTINCT` 作用于整行投影；`ORDER BY` 不保证没有排序时的结果顺序；`LIMIT` 深分页会扫描偏移量之前的行。
- SQL 的三值逻辑让 `NULL` 成为“不确定”，判断空值只能用 `IS NULL`。

下一篇把行折叠成答案：[（四）聚合与分组：GROUP BY 之后，世界变小了](04-aggregation.md)。
