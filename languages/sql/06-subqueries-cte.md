# 子查询与 CTE：把复杂查询拆成可读的步骤

> 本文基于 MySQL 9.7.0。CTE 与递归 CTE 从 MySQL 8.0 起支持；`LATERAL` 从 8.0.14 起支持。
> 系列：SQL 系列（6/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [子查询是什么](#子查询是什么)
- [生活比喻：草稿纸上的中间结果](#生活比喻草稿纸上的中间结果)
- [标量子查询](#标量子查询)
- [IN、EXISTS 与半连接](#inexists-与半连接)
- [相关子查询](#相关子查询)
- [派生表](#派生表)
- [CTE：给中间结果起名字](#cte给中间结果起名字)
- [递归 CTE：组织树](#递归-cte组织树)
- [递归的边界与坑](#递归的边界与坑)
- [性能：优化器会改写什么](#性能优化器会改写什么)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 子查询是什么

子查询就是**嵌套在另一条 SQL 里的查询**。按返回结果分三类：

| 类型 | 返回 | 典型位置 |
|------|------|---------|
| 标量子查询 | 1 行 1 列 | `SELECT`、`WHERE` 的比较表达式 |
| 行子查询 | 1 行多列 | `WHERE (a, b) = (...)` |
| 表子查询 | 多行多列 | `FROM`、`IN`、`EXISTS` |

按是否引用外层列，又分：

- **非相关子查询**：子查询独立，先算一次，外层再用结果；
- **相关子查询**：子查询引用外层列，外层每行都要算一次。

这两种的执行代价差很多，后面用 `EXPLAIN` 看。

## 生活比喻：草稿纸上的中间结果

复杂查询像一道多步算术题：

```text
(300000 条订单的平均金额) → 找出高于平均的订单
```

你不会把 30 万条订单全抄在一行里，而是先在草稿纸上算出平均值，再拿它去筛选。子查询就是草稿纸：

```sql
SELECT ...
FROM orders
WHERE total_amount > (SELECT AVG(total_amount) FROM orders);
```

括号里的 `SELECT AVG(...)` 先算出一个数，外层再拿这个数做比较。

CTE 则是给草稿纸上的中间结果**起个名字**：

```sql
WITH avg_amount AS (
  SELECT AVG(total_amount) AS avg_amt FROM orders
)
SELECT ...
FROM orders, avg_amount
WHERE total_amount > avg_amount.avg_amt;
```

递归 CTE 更进一步：把同一张草稿纸反复展开，直到没有新行。组织树、分类树、物料清单（BOM）都靠它。

## 标量子查询

标量子查询必须返回 1 行 1 列。返回多行会报错，返回 0 行则结果是 NULL。

先看平均订单金额：

```sql
SELECT ROUND(AVG(total_amount), 2) AS avg_amount FROM orders;
```

```text
+------------+
| avg_amount |
+------------+
|   13005.12 |
+------------+
```

找出高于平均金额的订单数：

```sql
SELECT COUNT(*) AS above_avg
FROM orders
WHERE total_amount > (SELECT AVG(total_amount) FROM orders);
```

```text
+-----------+
| above_avg |
+-----------+
|    124387 |
+-----------+
```

子查询不带 `FROM users`，和外层没有关联，所以是**非相关子查询**：优化器可以只算一次平均金额，再扫订单表。`EXPLAIN` 里通常显示为 `SUBQUERY` 或直接优化成常量。

标量子查询也可以放在 `SELECT` 列表里：

```sql
SELECT order_id, total_amount,
       (SELECT ROUND(AVG(total_amount), 2) FROM orders) AS avg_amount
FROM orders
ORDER BY order_id DESC
LIMIT 3;
```

```text
+----------+--------------+------------+
| order_id | total_amount | avg_amount |
+----------+--------------+------------+
|   300000 |      8939.96 |   13005.12 |
|   299999 |      9238.28 |   13005.12 |
|   299998 |      9115.51 |   13005.12 |
+----------+--------------+------------+
```

每一行都显示同一个平均值。如果子查询不相关，数据库通常只算一次；如果相关，就会变成“每行算一次”，代价完全不同。

标量子查询返回多行会报错：

```sql
SELECT (SELECT user_id FROM users) AS one_user;
```

```text
ERROR 1242 (21000): Subquery returns more than 1 row
```

## IN、EXISTS 与半连接

`IN` 和 `EXISTS` 都用来判断“是否存在匹配”，但写法不同。

找出有过退款订单的用户：

```sql
SELECT user_id, username
FROM users
WHERE user_id IN (SELECT user_id FROM orders WHERE status = 'refunded')
ORDER BY user_id
LIMIT 5;
```

```text
+---------+-----------+
| user_id | username  |
+---------+-----------+
|       1 | user_0001 |
|       2 | user_0002 |
|       3 | user_0003 |
|       5 | user_0005 |
|       6 | user_0006 |
+---------+-----------+
```

等价的 `EXISTS` 写法：

```sql
SELECT u.user_id, u.username
FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.user_id = u.user_id AND o.status = 'refunded'
)
ORDER BY u.user_id
LIMIT 5;
```

```text
+---------+-----------+
| user_id | username  |
+---------+-----------+
|       1 | user_0001 |
|       2 | user_0002 |
|       3 | user_0003 |
|       5 | user_0005 |
|       6 | user_0006 |
+---------+-----------+
```

结果一样。很多资料会说“`EXISTS` 比 `IN` 快”，但在 MySQL 8.0+ 里不一定：优化器会把两者都改写成**半连接**（semi-join）或物化子查询。看 `IN` 的执行计划：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT u.user_id, u.username
FROM users u
WHERE u.user_id IN (
  SELECT user_id FROM orders WHERE status = 'refunded'
);
```

```text
+----+--------------+-------------+------------+--------+---------------------------------------------------+---------------------------+---------+----------------+-------+----------+-----------------------+
| id | select_type  | table       | partitions | type   | possible_keys                                     | key                       | key_len | ref            | rows  | filtered | Extra                 |
+----+--------------+-------------+------------+--------+---------------------------------------------------+---------------------------+---------+----------------+-------+----------+-----------------------+
|  1 | SIMPLE       | u           | NULL       | ALL    | PRIMARY                                           | NULL                      | NULL    | NULL           |  2000 |   100.00 | NULL                  |
|  1 | SIMPLE       | <subquery2> | NULL       | eq_ref | <auto_distinct_key>                               | <auto_distinct_key>       | 8       | shop.u.user_id |     1 |   100.00 | NULL                  |
|  2 | MATERIALIZED | orders      | NULL       | ref    | idx_orders_user_created,idx_orders_status_created | idx_orders_status_created | 1       | const          | 16362 |   100.00 | Using index condition |
+----+--------------+-------------+------------+--------+---------------------------------------------------+---------------------------+---------+----------------+-------+----------+-----------------------+
```

读法：

- `orders` 先用 `idx_orders_status_created` 找出所有退款订单，物化成 `<subquery2>`；
- 对每个用户，用自动生成的去重键 `<auto_distinct_key>` 判断是否在子查询结果里；
- `EXISTS` 的写法通常会被改写成同样的半连接计划，所以两者在实际执行上往往没有差别。

真正要避开的不是 `IN`，而是 **`NOT IN` + 可空列**：

```sql
-- 如果子查询返回 NULL，整条查询一行都查不出来
SELECT * FROM users
WHERE user_id NOT IN (SELECT user_id FROM orders WHERE status = 'refunded');
```

`orders.user_id` 是 `NOT NULL`，这里没问题；但如果子查询列可空，就必须用 `NOT EXISTS`。第二篇已经演示过 `NOT IN (10, NULL)` 的坑。

## 相关子查询

子查询引用了外层列，就是相关子查询。比如每个用户的订单数：

```sql
SELECT u.user_id, u.username,
       (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.user_id) AS orders
FROM users u
ORDER BY orders DESC
LIMIT 5;
```

```text
+---------+-----------+--------+
| user_id | username  | orders |
+---------+-----------+--------+
|    1639 | user_1639 |    198 |
|     275 | user_0275 |    196 |
|    1249 | user_1249 |    190 |
|    1623 | user_1623 |    187 |
|    1301 | user_1301 |    187 |
+---------+-----------+--------+
```

子查询里的 `o.user_id = u.user_id` 引用了外层的 `u.user_id`，所以外层每取一行，子查询都要执行一次。看执行计划：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT u.user_id, u.username,
       (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.user_id) AS orders
FROM users u
ORDER BY orders DESC
LIMIT 5;
```

```text
+----+--------------------+-------+------------+------+-------------------------+-------------------------+---------+----------------+------+----------+---------------------------------+
| id | select_type        | table | partitions | type | possible_keys           | key                     | key_len | ref            | rows | filtered | Extra                           |
+----+--------------------+-------+------------+------+-------------------------+-------------------------+---------+----------------+------+----------+---------------------------------+
|  1 | PRIMARY            | u     | NULL       | ALL  | NULL                    | NULL                    | NULL    | NULL           | 2000 |   100.00 | Using temporary; Using filesort |
|  2 | DEPENDENT SUBQUERY | o     | NULL       | ref  | idx_orders_user_created | idx_orders_user_created | 8       | shop.u.user_id |  155 |   100.00 | Using index                     |
+----+--------------------+-------+------------+------+-------------------------+-------------------------+---------+----------------+------+----------+---------------------------------+
```

`DEPENDENT SUBQUERY` 表示它依赖外层，执行 2000 次。每次走 `idx_orders_user_created` 索引，单次很快，但 2000 次累积起来就不便宜。

这类查询通常可以改写成 JOIN + GROUP BY，让优化器一次算完：

```sql
SELECT u.user_id, u.username, COUNT(o.order_id) AS orders
FROM users u
LEFT JOIN orders o ON o.user_id = u.user_id
GROUP BY u.user_id, u.username
ORDER BY orders DESC
LIMIT 5;
```

结果一样，但执行计划变成一次连接 + 一次分组。**相关子查询不是错，只是在“外层行数多、子查询又不走索引”时会很慢。**

## 派生表

派生表是放在 `FROM` 里的子查询，必须起别名：

```sql
SELECT u.city, ROUND(AVG(t.orders), 1) AS avg_orders
FROM users u
JOIN (
  SELECT user_id, COUNT(*) AS orders
  FROM orders
  GROUP BY user_id
) t ON t.user_id = u.user_id
GROUP BY u.city
ORDER BY avg_orders DESC;
```

```text
+--------+------------+
| city   | avg_orders |
+--------+------------+
| 杭州   |      150.9 |
| 上海   |      150.8 |
| 广州   |      150.7 |
| 北京   |      150.2 |
| 南京   |      149.9 |
| 西安   |      149.8 |
| 武汉   |      149.5 |
| 苏州   |      149.5 |
| 成都   |      148.9 |
| 深圳   |      148.2 |
+--------+------------+
```

执行计划里会出现 `DERIVED`：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT u.city, ROUND(AVG(t.orders), 1) AS avg_orders
FROM users u
JOIN (
  SELECT user_id, COUNT(*) AS orders
  FROM orders
  GROUP BY user_id
) t ON t.user_id = u.user_id
GROUP BY u.city;
```

```text
+----+-------------+------------+------------+-------+-------------------------------+-------------------------+---------+----------------+--------+----------+----------------------------------------------+
| id | select_type | table      | partitions | type  | possible_keys                 | key                     | key_len | ref            | rows   | filtered | Extra                                        |
+----+-------------+------------+------------+-------+-------------------------------+-------------------------+---------+----------------+--------+----------+----------------------------------------------+
|  1 | PRIMARY     | u          | NULL       | index | PRIMARY,idx_users_city_status | idx_users_city_status   | 163     | NULL           |   2000 |   100.00 | Using index; Using temporary; Using filesort |
|  1 | PRIMARY     | <derived2> | NULL       | ref   | <auto_key0>                   | <auto_key0>             | 8       | shop.u.user_id |    149 |   100.00 | NULL                                         |
|  2 | DERIVED     | orders     | NULL       | index | idx_orders_user_created       | idx_orders_user_created | 13      | NULL           | 299302 |   100.00 | Using index                                  |
+----+-------------+------------+------------+-------+-------------------------------+-------------------------+---------+----------------+--------+----------+----------------------------------------------+
```

`<derived2>` 是物化后的临时结果，MySQL 自动为它建了 `<auto_key0>` 索引。派生表不是“免费”的：它要先把 2000 行聚合结果算出来，再参与外层连接。

## CTE：给中间结果起名字

CTE（Common Table Expression）用 `WITH` 定义，作用域是一条语句：

```sql
WITH user_orders AS (
  SELECT user_id, COUNT(*) AS orders
  FROM orders
  GROUP BY user_id
)
SELECT u.city, ROUND(AVG(user_orders.orders), 1) AS avg_orders
FROM users u
JOIN user_orders ON user_orders.user_id = u.user_id
GROUP BY u.city
ORDER BY avg_orders DESC;
```

```text
+--------+------------+
| city   | avg_orders |
+--------+------------+
| 杭州   |      150.9 |
| 上海   |      150.8 |
| 广州   |      150.7 |
| 北京   |      150.2 |
| 南京   |      149.9 |
| 西安   |      149.8 |
| 武汉   |      149.5 |
| 苏州   |      149.5 |
| 成都   |      148.9 |
| 深圳   |      148.2 |
+--------+------------+
```

结果和派生表一样，执行计划也一样（`DERIVED` + `<auto_key0>`）。CTE 在这里主要是**可读性**：

- 中间结果有名字，不用把嵌套子查询塞进 `FROM`；
- 一个 CTE 可以被后面的多个 CTE/主查询引用；
- 复杂报表可以按“步骤”从上往下读。

多个 CTE 用逗号分隔，后面的可以引用前面的：

```sql
WITH
user_orders AS (
  SELECT user_id, COUNT(*) AS orders FROM orders GROUP BY user_id
),
city_stats AS (
  SELECT u.city, AVG(user_orders.orders) AS avg_orders
  FROM users u JOIN user_orders ON user_orders.user_id = u.user_id
  GROUP BY u.city
)
SELECT city, ROUND(avg_orders, 1) AS avg_orders
FROM city_stats
ORDER BY avg_orders DESC;
```

```text
+--------+------------+
| city   | avg_orders |
+--------+------------+
| 杭州   |      150.9 |
| 上海   |      150.8 |
| 广州   |      150.7 |
| 北京   |      150.2 |
| 南京   |      149.9 |
| 西安   |      149.8 |
| 武汉   |      149.5 |
| 苏州   |      149.5 |
| 成都   |      148.9 |
| 深圳   |      148.2 |
+--------+------------+
```

CTE 不等于视图：它只在当前语句有效，不会存进数据库；也不等于临时表：它没有独立索引，是否物化由优化器决定。

## 递归 CTE：组织树

递归 CTE 的结构是“锚点 + 递归部分”：

```sql
WITH RECURSIVE org AS (
  -- 锚点：根节点
  SELECT employee_id, name, manager_id, 1 AS level
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  -- 递归部分：把当前层的下属接上
  SELECT e.employee_id, e.name, e.manager_id, org.level + 1
  FROM employees e
  JOIN org ON e.manager_id = org.employee_id
)
SELECT employee_id, name, manager_id, level
FROM org
ORDER BY level, employee_id
LIMIT 20;
```

```text
+-------------+----------+------------+-------+
| employee_id | name     | manager_id | level |
+-------------+----------+------------+-------+
|           1 | 员工01   |       NULL |     1 |
|           2 | 员工02   |          1 |     2 |
|           3 | 员工03   |          1 |     2 |
|           4 | 员工04   |          1 |     2 |
|           5 | 员工05   |          2 |     3 |
|           6 | 员工06   |          3 |     3 |
|           7 | 员工07   |          4 |     3 |
|           8 | 员工08   |          2 |     3 |
|           9 | 员工09   |          3 |     3 |
|          10 | 员工10   |          4 |     3 |
|          11 | 员工11   |          2 |     3 |
|          12 | 员工12   |          3 |     3 |
|          13 | 员工13   |          5 |     4 |
|          14 | 员工14   |          6 |     4 |
|          15 | 员工15   |          7 |     4 |
|          16 | 员工16   |          8 |     4 |
|          17 | 员工17   |          9 |     4 |
|          18 | 员工18   |         10 |     4 |
|          19 | 员工19   |         11 |     4 |
|          20 | 员工20   |         12 |     4 |
+-------------+----------+------------+-------+
```

执行过程：

```mermaid
flowchart LR
    A["锚点<br/>manager_id IS NULL<br/>员工01"] --> B["第 1 次递归<br/>员工02-04"]
    B --> C["第 2 次递归<br/>员工05-12"]
    C --> D["第 3 次递归<br/>员工13-30"]
    D --> E["第 4 次递归<br/>员工31-60"]
    E --> F["没有新行<br/>停止"]
```

每一轮把“上一轮新增的员工”当作 `org`，找他们的直接下属。直到某一轮没有新行，递归结束。

查某个人的整棵子树：

```sql
WITH RECURSIVE subtree AS (
  SELECT employee_id, name, manager_id, 1 AS depth
  FROM employees
  WHERE employee_id = 2

  UNION ALL

  SELECT e.employee_id, e.name, e.manager_id, s.depth + 1
  FROM employees e
  JOIN subtree s ON e.manager_id = s.employee_id
)
SELECT employee_id, name, manager_id, depth
FROM subtree
ORDER BY depth, employee_id;
```

```text
+-------------+----------+------------+-------+
| employee_id | name     | manager_id | depth |
+-------------+----------+------------+-------+
|           2 | 员工02   |          1 |     1 |
|           5 | 员工05   |          2 |     2 |
|           8 | 员工08   |          2 |     2 |
|          11 | 员工11   |          2 |     2 |
|          13 | 员工13   |          5 |     3 |
|          16 | 员工16   |          8 |     3 |
|          19 | 员工19   |         11 |     3 |
|          21 | 员工21   |          5 |     3 |
|          24 | 员工24   |          8 |     3 |
|          27 | 员工27   |         11 |     3 |
|          29 | 员工29   |          5 |     3 |
|          31 | 员工31   |         13 |     4 |
|          34 | 员工34   |         16 |     4 |
|          37 | 员工37   |         19 |     4 |
|          39 | 员工39   |         21 |     4 |
|          42 | 员工42   |         24 |     4 |
|          45 | 员工45   |         27 |     4 |
|          47 | 员工47   |         29 |     4 |
|          49 | 员工49   |         13 |     4 |
|          52 | 员工52   |         16 |     4 |
|          55 | 员工55   |         19 |     4 |
|          57 | 员工57   |         21 |     4 |
|          60 | 员工60   |         24 |     4 |
+-------------+----------+------------+-------+
```

把路径拼出来：

```sql
WITH RECURSIVE org AS (
  SELECT employee_id, name, manager_id, CAST(name AS CHAR(255)) AS path
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  SELECT e.employee_id, e.name, e.manager_id,
         CONCAT(org.path, ' > ', e.name)
  FROM employees e
  JOIN org ON e.manager_id = org.employee_id
)
SELECT employee_id, name, path
FROM org
WHERE employee_id = 60;
```

```text
+-------------+----------+------------------------------------------------------+
| employee_id | name     | path                                                 |
+-------------+----------+------------------------------------------------------+
|          60 | 员工60   | 员工01 > 员工02 > 员工08 > 员工24 > 员工60           |
+-------------+----------+------------------------------------------------------+
```

`CAST(name AS CHAR(255))` 是给路径定一个初始类型；不写的话，MySQL 会按锚点列的类型推断，可能截断后面的拼接结果。

## 递归的边界与坑

递归 CTE 必须有终止条件。如果数据里有环（A 的经理是 B，B 的经理又是 A），递归会一直跑，直到撞上 `cte_max_recursion_depth`。

MySQL 默认深度是 1000。手动调小看报错：

```sql
SET SESSION cte_max_recursion_depth = 3;

WITH RECURSIVE org AS (
  SELECT employee_id, name, manager_id, 1 AS level
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, e.name, e.manager_id, org.level + 1
  FROM employees e JOIN org ON e.manager_id = org.employee_id
)
SELECT COUNT(*) FROM org;
```

```text
ERROR 3636 (HY000): Recursive query aborted after 4 iterations.
Try increasing @@cte_max_recursion_depth to a larger value.
```

三个注意点：

1. **`UNION ALL` 不去重**：如果数据有环，会无限重复；`UNION` 会去重，但代价更高，也不能完全防环（环上的行可能一直产生新路径）。
2. **用 `depth` 或 `path` 做业务级保护**：比如 `WHERE depth < 10`，比单纯调大 `cte_max_recursion_depth` 安全。
3. **递归 CTE 不是万能的图遍历**：层级浅、数据量小很合适；大规模图遍历、频繁查询，考虑闭包表、物化路径或专门的图数据库。

## 性能：优化器会改写什么

子查询/CTE 的性能，不能靠“子查询一定慢”这种口诀。MySQL 8.0+ 的优化器会做这些改写：

- **非相关标量子查询**：只算一次，结果当常量；
- **`IN` / `EXISTS`**：改写成半连接（semi-join），可能物化成临时表并加自动索引；
- **派生表 / CTE**：可以合并（merge）进外层查询，也可以物化（materialize），看 `EXPLAIN` 的 `DERIVED` / `MATERIALIZED`；
- **相关子查询**：可能保持 `DEPENDENT SUBQUERY`，也可能被改写成 JOIN。

判断标准只有一个：**看 `EXPLAIN` 的 `select_type`、`table`、`rows` 和 `Extra`**，不要凭写法猜。

一个实用建议：如果相关子查询在 `SELECT` 列表里对每一行执行，而外层有几十万行，优先改写成 JOIN + GROUP BY 或派生表；如果外层只有几百行，相关子查询的可读性更好，性能差异可以接受。

## MySQL 方言

- **CTE 从 MySQL 8.0 起支持**；5.7 及更早只能用派生表。
- **递归 CTE 必须写 `WITH RECURSIVE`**，即使只有一层；`RECURSIVE` 是关键字。
- **`cte_max_recursion_depth`** 默认 1000，是会话变量；调大之前先想清楚数据是否有环。
- **`LATERAL`** 从 MySQL 8.0.14 起支持，可以让派生表引用前面的表；普通派生表不能相关引用。
- **没有 PostgreSQL 的 `MATERIALIZED` / `NOT MATERIALIZED` 提示**：是否物化由优化器决定，用 `EXPLAIN` 看。
- **CTE 不能跨语句复用**：它不是视图，也不是临时表；需要复用时建视图或临时表。

## 本篇小结

- 子查询按结果分标量、行、表；按相关性分非相关、相关。相关子查询对外层每行执行一次，外层大时要注意。
- `IN` 和 `EXISTS` 在 MySQL 8.0+ 常被改写成半连接，性能差异没有传说中那么大；`NOT IN` 遇到可空列要用 `NOT EXISTS` 替代。
- 派生表和 CTE 都是给中间结果起名字；CTE 更易读，执行计划可能和派生表相同。
- 递归 CTE 是“锚点 + 递归部分”，适合组织树、分类树、BOM；必须有终止条件，防止环和过深递归。
- 不要凭“子查询慢”下结论，`EXPLAIN` 看 `DEPENDENT SUBQUERY`、`DERIVED`、`MATERIALIZED` 和实际行数。

下一篇让聚合不折叠行：[（七）窗口函数：聚合不折叠行](07-window-functions.md)。
