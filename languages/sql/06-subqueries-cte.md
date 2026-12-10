# 子查询与 CTE：把复杂查询拆成可读的步骤

> 本文基于 PostgreSQL 18.4。CTE 在 PostgreSQL 8.4+；`MATERIALIZED`/`NOT MATERIALIZED` 从 12 起；`SEARCH`/`CYCLE` 从 14 起。
> 系列：SQL 系列（6/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [子查询是什么](#子查询是什么)
- [生活比喻：草稿纸上的中间结果](#生活比喻草稿纸上的中间结果)
- [标量子查询](#标量子查询)
- [IN、EXISTS 与半连接](#inexists-与半连接)
- [相关子查询](#相关子查询)
- [派生表与 LATERAL](#派生表与-lateral)
- [CTE：给中间结果起名字](#cte给中间结果起名字)
- [递归 CTE：组织树](#递归-cte组织树)
- [递归的边界与 SEARCH/CYCLE](#递归的边界与-searchcycle)
- [性能：优化器会改写什么](#性能优化器会改写什么)
- [PostgreSQL 方言](#postgresql-方言)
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

子查询不带 `FROM users`，和外层没有关联，所以是**非相关子查询**：优化器可以只算一次平均金额，再扫订单表。`EXPLAIN` 里通常显示为 `SubPlan` 或直接优化成常量。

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
ERROR:  more than one row returned by a subquery used as an expression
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

结果一样。很多资料会说“`EXISTS` 比 `IN` 快”，但在 PostgreSQL 里不一定：优化器会把两者改写成**半连接**（Semi Join）或哈希半连接。看 `IN` 的执行计划：

```sql
EXPLAIN
SELECT u.user_id, u.username
FROM users u
WHERE u.user_id IN (
  SELECT user_id FROM orders WHERE status = 'refunded'
);
```

```text
                                               QUERY PLAN
---------------------------------------------------------------------------------------------------------
 Hash Join  (cost=3297.36..3344.46 rows=2000 width=18)
   Hash Cond: (orders.user_id = u.user_id)
   ->  HashAggregate  (cost=3229.36..3249.19 rows=1983 width=8)
         Group Key: orders.user_id
         ->  Bitmap Heap Scan on orders  (cost=256.96..3205.96 rows=9360 width=8)
               Recheck Cond: (status = 'refunded'::order_status)
               ->  Bitmap Index Scan on idx_orders_status_created  (cost=0.00..254.62 rows=9360 width=0)
                     Index Cond: (status = 'refunded'::order_status)
   ->  Hash  (cost=43.00..43.00 rows=2000 width=18)
         ->  Seq Scan on users u  (cost=0.00..43.00 rows=2000 width=18)
```

读法：

- `orders` 先用 `idx_orders_status_created` 的 Bitmap Index Scan 找出退款订单；
- `HashAggregate` 对 `user_id` 去重；
- 再和 `users` 做 Hash Join（半连接）；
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
|    1301 | user_1301 |    187 |
|    1623 | user_1623 |    187 |
+---------+-----------+--------+
```

子查询里的 `o.user_id = u.user_id` 引用了外层的 `u.user_id`，所以外层每取一行，子查询都要执行一次。看执行计划：

```sql
EXPLAIN
SELECT u.user_id, u.username,
       (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.user_id) AS orders
FROM users u
ORDER BY orders DESC
LIMIT 5;
```

```text
                                                        QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=38941.22..38941.23 rows=5 width=26)
   ->  Sort  (cost=38941.22..38946.22 rows=2000 width=26)
         Sort Key: ((SubPlan 1)) DESC
         ->  Seq Scan on users u  (cost=0.00..38908.00 rows=2000 width=26)
               SubPlan 1
                 ->  Aggregate  (cost=19.42..19.43 rows=1 width=8)
                       ->  Index Only Scan using idx_orders_user_created on orders o  (cost=0.42..19.05 rows=150 width=0)
                             Index Cond: (user_id = u.user_id)
```

`SubPlan 1` 表示它依赖外层，执行 2000 次。每次走 `idx_orders_user_created` 的 Index Only Scan，单次很快，但 2000 次累积起来就不便宜。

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

## 派生表与 LATERAL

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
+------+------------+
| city | avg_orders |
+------+------------+
| 杭州 |      150.9 |
| 上海 |      150.8 |
| 广州 |      150.7 |
| 北京 |      150.2 |
| 南京 |      149.9 |
| 西安 |      149.8 |
| 武汉 |      149.5 |
| 苏州 |      149.5 |
| 成都 |      148.9 |
| 深圳 |      148.2 |
+------+------------+
```

普通派生表不能引用前面的表；`LATERAL` 可以：

```sql
SELECT u.user_id, u.username, t.order_id, t.created_at
FROM users u
CROSS JOIN LATERAL (
  SELECT order_id, created_at
  FROM orders o
  WHERE o.user_id = u.user_id
  ORDER BY created_at DESC
  LIMIT 1
) t
ORDER BY u.user_id
LIMIT 5;
```

这是“每个用户取最新一单”的另一种写法。`LATERAL` 相当于每行执行一次子查询，代价和 OFFSET 无关，但外层行多时要注意；窗口函数通常更高效（第七篇）。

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
+------+------------+
| city | avg_orders |
+------+------------+
| 杭州 |      150.9 |
| 上海 |      150.8 |
| 广州 |      150.7 |
| 北京 |      150.2 |
| 南京 |      149.9 |
| 西安 |      149.8 |
| 武汉 |      149.5 |
| 苏州 |      149.5 |
| 成都 |      148.9 |
| 深圳 |      148.2 |
+------+------------+
```

结果和派生表一样。PostgreSQL 12+ 对非递归 CTE 有两种处理：

- 默认 **inline**（如果 CTE 只被引用一次，通常直接合并进主查询）；
- `MATERIALIZED` 强制物化，`NOT MATERIALIZED` 强制内联。

```sql
WITH user_orders AS MATERIALIZED (
  SELECT user_id, COUNT(*) AS orders
  FROM orders
  GROUP BY user_id
)
SELECT ...
```

CTE 的主要价值是**可读性**：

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
+------+------------+
| city | avg_orders |
+------+------------+
| 杭州 |      150.9 |
| 上海 |      150.8 |
| 广州 |      150.7 |
| 北京 |      150.2 |
| 南京 |      149.9 |
| 西安 |      149.8 |
| 武汉 |      149.5 |
| 苏州 |      149.5 |
| 成都 |      148.9 |
| 深圳 |      148.2 |
+------+------------+
```

CTE 不等于视图：它只在当前语句有效，不会存进数据库；也不等于临时表：它没有独立索引，是否物化由优化器/`MATERIALIZED` 决定。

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
+-------------+--------+------------+-------+
| employee_id |  name  | manager_id | level |
+-------------+--------+------------+-------+
|           1 | 员工01 |       NULL |     1 |
|           2 | 员工02 |          1 |     2 |
|           3 | 员工03 |          1 |     2 |
|           4 | 员工04 |          1 |     2 |
|           5 | 员工05 |          2 |     3 |
|           6 | 员工06 |          3 |     3 |
|           7 | 员工07 |          4 |     3 |
|           8 | 员工08 |          2 |     3 |
|           9 | 员工09 |          3 |     3 |
|          10 | 员工10 |          4 |     3 |
|          11 | 员工11 |          2 |     3 |
|          12 | 员工12 |          3 |     3 |
|          13 | 员工13 |          5 |     4 |
|          14 | 员工14 |          6 |     4 |
|          15 | 员工15 |          7 |     4 |
|          16 | 员工16 |          8 |     4 |
|          17 | 员工17 |          9 |     4 |
|          18 | 员工18 |         10 |     4 |
|          19 | 员工19 |         11 |     4 |
|          20 | 员工20 |         12 |     4 |
+-------------+--------+------------+-------+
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
+-------------+--------+------------+-------+
| employee_id |  name  | manager_id | depth |
+-------------+--------+------------+-------+
|           2 | 员工02 |          1 |     1 |
|           5 | 员工05 |          2 |     2 |
|           8 | 员工08 |          2 |     2 |
|          11 | 员工11 |          2 |     2 |
|          13 | 员工13 |          5 |     3 |
|          16 | 员工16 |          8 |     3 |
|          19 | 员工19 |         11 |     3 |
|          21 | 员工21 |          5 |     3 |
|          24 | 员工24 |          8 |     3 |
|          27 | 员工27 |         11 |     3 |
|          29 | 员工29 |          5 |     3 |
|          31 | 员工31 |         13 |     4 |
|          34 | 员工34 |         16 |     4 |
|          37 | 员工37 |         19 |     4 |
|          39 | 员工39 |         21 |     4 |
|          42 | 员工42 |         24 |     4 |
|          45 | 员工45 |         27 |     4 |
|          47 | 员工47 |         29 |     4 |
|          49 | 员工49 |         13 |     4 |
|          52 | 员工52 |         16 |     4 |
|          55 | 员工55 |         19 |     4 |
|          57 | 员工57 |         21 |     4 |
|          60 | 员工60 |         24 |     4 |
+-------------+--------+------------+-------+
```

把路径拼出来：

```sql
WITH RECURSIVE org AS (
  SELECT employee_id, name, manager_id, name::text AS path
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  SELECT e.employee_id, e.name, e.manager_id,
         org.path || ' > ' || e.name
  FROM employees e
  JOIN org ON e.manager_id = org.employee_id
)
SELECT employee_id, name, path
FROM org
WHERE employee_id = 60;
```

```text
+-------------+--------+--------------------------------------------+
| employee_id |  name  |                    path                    |
+-------------+--------+--------------------------------------------+
|          60 | 员工60 | 员工01 > 员工02 > 员工08 > 员工24 > 员工60 |
+-------------+--------+--------------------------------------------+
```

`name::text` 是给路径定一个初始类型；不写的话，PostgreSQL 会按锚点列的类型推断，拼接结果可能被当成 `varchar(n)` 截断。

## 递归的边界与 SEARCH/CYCLE

PostgreSQL 没有 `cte_max_recursion_depth` 这种会话变量；递归会一直执行到没有新行，或者内存/临时空间耗尽。**必须用业务条件保证终止**：

- 用 `level` / `depth` 加 `WHERE depth < 10`；
- 数据里不能有环；有环时用 `CYCLE` 子句检测。

PostgreSQL 14+ 提供 `SEARCH` 和 `CYCLE`：

```sql
WITH RECURSIVE org AS (
  SELECT employee_id, name, manager_id
  FROM employees
  WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, e.name, e.manager_id
  FROM employees e
  JOIN org ON e.manager_id = org.employee_id
)
SEARCH DEPTH FIRST BY employee_id SET ordercol
CYCLE employee_id SET is_cycle USING path
SELECT employee_id, name, ordercol, is_cycle
FROM org
ORDER BY ordercol
LIMIT 5;
```

`CYCLE` 会记录路径并在检测到环时停止；对有环的图数据，比手写 `path` 字符串更清晰。

三个注意点：

1. **`UNION ALL` 不去重**：如果数据有环，会无限重复；`UNION` 会去重，但代价更高，也不能完全防环。
2. **用 `depth` 或 `CYCLE` 做业务级保护**：不要依赖数据库“跑不动了自然停”。
3. **递归 CTE 不是万能的图遍历**：层级浅、数据量小很合适；大规模图遍历、频繁查询，考虑闭包表、物化路径或专门的图数据库。

## 性能：优化器会改写什么

子查询/CTE 的性能，不能靠“子查询一定慢”这种口诀。PostgreSQL 的优化器会做这些改写：

- **非相关标量子查询**：只算一次，结果当常量；
- **`IN` / `EXISTS`**：改写成半连接（Semi Join）或哈希半连接；
- **派生表 / CTE**：默认可以内联，`MATERIALIZED` 强制物化，`NOT MATERIALIZED` 强制内联；
- **相关子查询**：可能保持 `SubPlan`，也可能被改写成 JOIN。

判断标准只有一个：**看 `EXPLAIN` 的节点类型、`rows`、`actual time` 和 `loops`**，不要凭写法猜。

一个实用建议：如果相关子查询在 `SELECT` 列表里对每一行执行，而外层有几十万行，优先改写成 JOIN + GROUP BY 或派生表；如果外层只有几百行，相关子查询的可读性更好，性能差异可以接受。

## PostgreSQL 方言

- **CTE 从 PostgreSQL 8.4 起支持**；`MATERIALIZED` / `NOT MATERIALIZED` 从 12 起。
- **递归 CTE 必须写 `WITH RECURSIVE`**；`SEARCH` / `CYCLE` 从 14 起。
- **没有 `cte_max_recursion_depth`**：递归没有固定深度上限，靠业务条件/`CYCLE` 终止。
- **`LATERAL`**：派生表可以引用前面的表，适合“每组取前 N 条”。
- **`generate_series`**：生成日期序列、数字序列的常用函数。
- **序列/identity**：`SELECT ... RETURNING` 拿自增 ID；没有 `LAST_INSERT_ID()`。

## 本篇小结

- 子查询按结果分标量、行、表；按相关性分非相关、相关。相关子查询对外层每行执行一次，外层大时要注意。
- `IN` 和 `EXISTS` 在 PostgreSQL 里常被改写成半连接；`NOT IN` 遇到可空列要用 `NOT EXISTS` 替代。
- 派生表和 CTE 都是给中间结果起名字；CTE 更易读，`MATERIALIZED` 可控制物化。
- 递归 CTE 是“锚点 + 递归部分”，适合组织树、分类树、BOM；必须有终止条件，用 `CYCLE` 防环。
- 不要凭“子查询慢”下结论，`EXPLAIN` 看 `SubPlan`、Semi Join、Hash Join 和实际行数。

下一篇让聚合不折叠行：[（七）窗口函数：聚合不折叠行](07-window-functions.md)。
