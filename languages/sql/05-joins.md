# JOIN：关系数据库的「关系」到底指什么

> 本文基于 PostgreSQL 18.4。PostgreSQL 支持 `FULL OUTER JOIN`、`LATERAL`、hash join / merge join，并可能并行执行连接。
> 系列：SQL 系列（5/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [关系不是外键，是集合](#关系不是外键是集合)
- [生活比喻：两张名单按学号连线](#生活比喻两张名单按学号连线)
- [五种 JOIN](#五种-join)
- [INNER JOIN：只要匹配上的](#inner-join只要匹配上的)
- [LEFT JOIN 与反连接](#left-join-与反连接)
- [ON 与 WHERE：为什么不等价](#on-与-where为什么不等价)
- [多表 JOIN：三张表怎么拼](#多表-join三张表怎么拼)
- [自连接：一张表当两张用](#自连接一张表当两张用)
- [CROSS JOIN：笛卡尔积的危险](#cross-join笛卡尔积的危险)
- [FULL OUTER JOIN：两边都要](#full-outer-join两边都要)
- [JOIN 算法与 EXPLAIN](#join-算法与-explain)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 关系不是外键，是集合

关系数据库里的“关系”（relation）不是“外键关系”，而是**数学上的关系**：一组带列名的元组集合。一张表就是一个关系，JOIN 是两个关系按条件组合成一个新关系。

外键只是约束，保证引用完整性；JOIN 不依赖外键也能做。你可以把 `orders.user_id` 和 `users.user_id` 连起来，哪怕没有外键；也可以 JOIN 两个毫无约束关系的表，只要列能对上。

逻辑上，JOIN 是集合运算：

```text
A JOIN B ON 条件 = { 把 A 的每一行和 B 的每一行拼起来 | 条件为真 }
```

至于数据库用嵌套循环、哈希表还是排序合并来算，是物理执行层的事。

## 生活比喻：两张名单按学号连线

桌上有两张名单：

- 左边是学生名单：学号、姓名；
- 右边是成绩单：学号、科目、分数。

`JOIN` 就是拿左边每一行的学号，去右边找学号相同的行，把两行拼成一行：

```text
(1001, 张三) + (1001, 数学, 90) → (1001, 张三, 数学, 90)
```

- `INNER JOIN`：只保留两边都有的学号；
- `LEFT JOIN`：左边所有学生都保留，右边没成绩的科目填 NULL；
- `RIGHT JOIN`：右边所有成绩都保留，左边没学生信息的填 NULL；
- `FULL OUTER JOIN`：两边都保留，没匹配的填 NULL；
- `CROSS JOIN`：每个学生和每条成绩都拼一次，不管学号；
- 自连接：同一张名单，左边当学生、右边当班长，按“班长学号”连线。

JOIN 条件就是“按哪个字段连线”。连线的字段最好有索引，否则数据库要一条条比对。

## 五种 JOIN

```mermaid
flowchart LR
    U["users<br/>user_id, username, city"] -->|"users.user_id = orders.user_id"| O["orders<br/>order_id, user_id, status"]
    O -->|"orders.order_id = order_items.order_id"| I["order_items<br/>product_id, quantity, amount"]
    I -->|"order_items.product_id = products.product_id"| P["products<br/>product_id, category, price"]
```

| 类型 | 结果 | 典型用途 |
|------|------|---------|
| `INNER JOIN` | 只保留两边都匹配的行 | 订单 + 用户，只算有用户的订单 |
| `LEFT JOIN` | 左表全部保留，右表没匹配填 NULL | 所有用户 + 他们的订单数（包括 0） |
| `RIGHT JOIN` | 右表全部保留，左表没匹配填 NULL | 很少用，通常换成调换顺序的 LEFT JOIN |
| `FULL OUTER JOIN` | 两边都保留，未匹配填 NULL | 对账、找两边差异 |
| `CROSS JOIN` | 笛卡尔积 | 生成组合、日期 × 门店，慎用 |
| 自连接 | 同一张表用两个别名连接 | 员工-经理、分类-父分类 |

PostgreSQL 支持全部五种（包括 `FULL OUTER JOIN`）；MySQL 不支持 `FULL OUTER JOIN`，这是常见差异。

## INNER JOIN：只要匹配上的

统计下单最多的用户：

```sql
SELECT u.user_id, u.username, COUNT(o.order_id) AS orders
FROM users u
JOIN orders o ON o.user_id = u.user_id
GROUP BY u.user_id, u.username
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

执行逻辑：

1. 从 `users` 取一行；
2. 拿 `user_id` 去 `orders` 找 `user_id` 相同的行；
3. 拼成 `(user_id, username, order_id)` 的中间结果；
4. 对中间结果按 `user_id, username` 分组，`COUNT(o.order_id)` 数订单。

`INNER JOIN` 只保留匹配上的行。如果某个用户没有订单，他不会出现在结果里。

注意 `COUNT(o.order_id)` 和 `COUNT(*)` 在 INNER JOIN 下结果一样，因为每一行都有 `o.order_id`；但在 LEFT JOIN 下不一样，后者会数到 NULL 扩展行。写 LEFT JOIN 时，通常用 `COUNT(右表列)` 来数“匹配到的数量”。

## LEFT JOIN 与反连接

`LEFT JOIN` 保留左表所有行。右表没匹配时，右表列全是 NULL。

找出“没有大额退款订单”的用户：

```sql
SELECT u.user_id, u.username
FROM users u
LEFT JOIN orders o
  ON o.user_id = u.user_id
 AND o.status = 'refunded'
 AND o.total_amount > 20000
WHERE o.order_id IS NULL
ORDER BY u.user_id
LIMIT 5;
```

```text
+---------+-----------+
| user_id | username  |
+---------+-----------+
|       1 | user_0001 |
|       4 | user_0004 |
|       5 | user_0005 |
|       8 | user_0008 |
|      12 | user_0012 |
+---------+-----------+
```

这个模式叫**反连接**（anti-join）：

- `LEFT JOIN` 把所有用户都保留；
- `ON` 里加条件，只有匹配“退款 + 大额”的订单才连上；
- `WHERE o.order_id IS NULL` 只留下没连上的用户。

等价的 `NOT EXISTS` 写法：

```sql
SELECT u.user_id, u.username
FROM users u
WHERE NOT EXISTS (
  SELECT 1 FROM orders o
  WHERE o.user_id = u.user_id
    AND o.status = 'refunded'
    AND o.total_amount > 20000
)
ORDER BY u.user_id
LIMIT 5;
```

```text
+---------+-----------+
| user_id | username  |
+---------+-----------+
|       1 | user_0001 |
|       4 | user_0004 |
|       5 | user_0005 |
|       8 | user_0008 |
|      12 | user_0012 |
+---------+-----------+
```

两种写法结果一样。PostgreSQL 优化器通常会把 `NOT EXISTS` 改写成反连接（Anti Join），也可能把 `LEFT JOIN ... IS NULL` 改写；看 `EXPLAIN` 确认。**不要用 `NOT IN` 做反连接**，右表有 NULL 时会整段失效（第二篇的 `NOT IN (10, NULL)` 就是这个坑）。

## ON 与 WHERE：为什么不等价

这是 LEFT JOIN 最容易错的地方。看两个查询：

```sql
-- 写法 A：条件放在 ON 里
SELECT u.user_id, COUNT(o.order_id) AS refunded_high
FROM users u
LEFT JOIN orders o
  ON o.user_id = u.user_id
 AND o.status = 'refunded'
 AND o.total_amount > 20000
GROUP BY u.user_id
ORDER BY refunded_high ASC
LIMIT 5;
```

```text
+---------+---------------+
| user_id | refunded_high |
+---------+---------------+
|    1560 |             0 |
|    1269 |             0 |
|     652 |             0 |
|      51 |             0 |
|    1136 |             0 |
+---------+---------------+
```

```sql
-- 写法 B：条件放在 WHERE 里
SELECT u.user_id, COUNT(o.order_id) AS refunded_high
FROM users u
LEFT JOIN orders o ON o.user_id = u.user_id
WHERE o.status = 'refunded'
  AND o.total_amount > 20000
GROUP BY u.user_id
ORDER BY refunded_high ASC
LIMIT 5;
```

```text
+---------+---------------+
| user_id | refunded_high |
+---------+---------------+
|    1798 |             1 |
|     758 |             1 |
|     951 |             1 |
|      70 |             1 |
|    1750 |             1 |
+---------+---------------+
```

差别在于执行阶段：

- 写法 A 的 `ON` 条件属于**连接阶段**。用户 1560 没有符合条件的订单，`LEFT JOIN` 仍然保留他，右表列填 NULL，`COUNT(o.order_id)` 得到 0；
- 写法 B 的 `WHERE` 条件属于**连接后的过滤阶段**。用户 1560 的右表列是 NULL，`o.status = 'refunded'` 对 NULL 不成立，整行被过滤掉。LEFT JOIN 实际上退化成了 INNER JOIN。

规则：

- **想保留左表所有行**，右表的过滤条件放 `ON`；
- **想过滤掉没有匹配的左表行**，条件放 `WHERE`；
- 如果 `WHERE` 里只写 `o.order_id IS NULL`，那是反连接，不是退化。

## 多表 JOIN：三张表怎么拼

订单明细、商品、订单三张表连起来，按类目统计收入：

```sql
SELECT p.category, COUNT(*) AS items, ROUND(SUM(oi.amount), 2) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
JOIN orders o ON o.order_id = oi.order_id
WHERE o.status IN ('paid','shipped','completed')
GROUP BY p.category
ORDER BY revenue DESC;
```

```text
+----------+--------+--------------+
| category | items  |   revenue    |
+----------+--------+--------------+
| 手机     | 107872 | 943581545.98 |
| 电脑     |  96617 | 886736194.22 |
| 家电     | 109467 | 692342643.19 |
| 服饰     | 132764 | 484702913.87 |
| 运动     |  65138 | 165034219.21 |
| 食品     | 140903 | 116250193.39 |
| 美妆     |  55695 | 107351167.44 |
| 图书     |  83610 |  37147925.43 |
+----------+--------+--------------+
```

逻辑上：

1. `order_items`（90 万行）先和 `products`（500 行）按 `product_id` 连接，拿到类目和价格；
2. 再和 `orders`（30 万行）按 `order_id` 连接，拿到订单状态；
3. `WHERE` 过滤掉无效状态；
4. 按类目分组，`COUNT(*)` 数明细行，`SUM(oi.amount)` 汇总金额。

复杂度上要小心**行数膨胀**：

- 订单 1 : N 明细，JOIN 后行数变成明细行数；
- 如果同时 JOIN 两个 1 : N 的表（比如订单 + 明细 + 支付流水），行数会相乘；
- 先聚合再 JOIN，或者用 `EXISTS` 半连接，往往比直接多表 JOIN 更稳。

JOIN 的字段类型要一致。`users.user_id` 和 `orders.user_id` 都是 `BIGINT`；如果一个改成 `TEXT`，PostgreSQL 会做隐式/显式转换，可能导致索引失效或额外的 cast 开销。

## 自连接：一张表当两张用

员工表的 `manager_id` 指向同一张表的 `employee_id`，查员工和经理：

```sql
SELECT e.employee_id, e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
ORDER BY e.employee_id
LIMIT 8;
```

```text
+-------------+----------+---------+
| employee_id | employee | manager |
+-------------+----------+---------+
|           1 | 员工01   | NULL    |
|           2 | 员工02   | 员工01  |
|           3 | 员工03   | 员工01  |
|           4 | 员工04   | 员工01  |
|           5 | 员工05   | 员工02  |
|           6 | 员工06   | 员工03  |
|           7 | 员工07   | 员工04  |
|           8 | 员工08   | 员工02  |
+-------------+----------+---------+
```

自连接必须用别名区分两次出现的同一张表，否则 `e.name` 和 `m.name` 无法指向不同的行。

根节点（员工 01）没有经理，用 `LEFT JOIN` 保留，`manager` 为 NULL。如果只用 `INNER JOIN`，根节点会消失。

自连接也是递归 CTE 的基础。第六篇会用 `WITH RECURSIVE` 把整棵树展开，不用手写多层 JOIN。

## CROSS JOIN：笛卡尔积的危险

```sql
SELECT COUNT(*) AS combinations FROM users CROSS JOIN products;
```

```text
+--------------+
| combinations |
+--------------+
|      1000000 |
+--------------+
```

2000 个用户 × 500 个商品 = 100 万行。CROSS JOIN 本身有用（生成日期 × 门店的完整组合），但**忘记写 ON 条件**时，结果会爆炸。

PostgreSQL 的 `JOIN` 语法要求 `ON`/`USING`（或用 `CROSS JOIN`）：

```sql
SELECT u.user_id, o.order_id
FROM users u JOIN orders o;
```

```text
ERROR:  syntax error at or near ";"
LINE 1: SELECT u.user_id, o.order_id FROM users u JOIN orders o;
                                                               ^
```

MySQL 允许 `JOIN` 不带 `ON`（等价于 CROSS JOIN），PostgreSQL 不允许。这是好事：少了一个误写笛卡尔积的机会。真需要笛卡尔积时，显式写 `CROSS JOIN`。

## FULL OUTER JOIN：两边都要

PostgreSQL 支持 `FULL OUTER JOIN`：

```sql
CREATE TEMP TABLE a (id INT PRIMARY KEY);
CREATE TEMP TABLE b (id INT PRIMARY KEY);
INSERT INTO a VALUES (1), (2), (3);
INSERT INTO b VALUES (2), (3), (4);

SELECT a.id AS a_id, b.id AS b_id
FROM a FULL JOIN b USING (id)
ORDER BY id;
```

```text
+------+------+
| a_id | b_id |
+------+------+
|    1 | NULL |
|    2 |    2 |
|    3 |    3 |
| NULL |    4 |
+------+------+
```

`FULL JOIN` = `LEFT JOIN` + `RIGHT JOIN` 的并集：

- 只在 `a` 出现的 1：`b_id = NULL`；
- 两边都出现的 2、3：正常连接；
- 只在 `b` 出现的 4：`a_id = NULL`。

对账、找两边差异时很有用。MySQL 不支持 `FULL OUTER JOIN`，需要用 `LEFT JOIN ... UNION ... RIGHT JOIN` 模拟。

## JOIN 算法与 EXPLAIN

逻辑上的 JOIN 是集合运算，物理上有几种算法：

- **Nested Loop Join**：外层表每一行，去内层表找匹配。内层有索引时是索引查找，没索引时是全表扫描；小表驱动大表、内层有索引时效率最高。
- **Hash Join**：用较小的表建哈希表，再扫另一张表探测。适合等值连接、没有合适索引或大表连接；PostgreSQL 很常用。
- **Merge Join**：两边按连接键排序，再归并；适合已有排序或大表排序后连接。
- **Parallel Join**：PostgreSQL 可以把扫描/连接拆给多个 worker 并行执行。

看一个真实执行计划：

```sql
EXPLAIN
SELECT u.city, COUNT(*) AS orders
FROM users u
JOIN orders o ON o.user_id = u.user_id
GROUP BY u.city;
```

```text
                                              QUERY PLAN
-------------------------------------------------------------------------------------------------------
 Finalize GroupAggregate  (cost=7011.55..7013.67 rows=10 width=15)
   Group Key: u.city
   ->  Gather Merge  (cost=7011.55..7013.49 rows=17 width=15)
         Workers Planned: 1
         ->  Sort  (cost=6011.54..6011.57 rows=10 width=15)
               Sort Key: u.city
               ->  Partial HashAggregate  (cost=6011.28..6011.38 rows=10 width=15)
                     Group Key: u.city
                     ->  Hash Join  (cost=68.00..5128.92 rows=176471 width=7)
                           Hash Cond: (o.user_id = u.user_id)
                           ->  Parallel Seq Scan on orders o  (cost=0.00..4596.71 rows=176471 width=8)
                           ->  Hash  (cost=43.00..43.00 rows=2000 width=15)
                                 ->  Seq Scan on users u  (cost=0.00..43.00 rows=2000 width=15)
```

读法：

- 计划从下往上读：先扫 `orders`（并行顺序扫描），再扫 `users` 建哈希表；
- `Hash Join` 用 `o.user_id = u.user_id` 做哈希连接；
- 然后 `Partial HashAggregate` 分组，`Gather Merge` 汇总 worker 结果，最后 `Finalize GroupAggregate`；
- PostgreSQL 选择了 Hash Join + 并行，而不是嵌套循环，因为 30 万订单全表扫描 + 哈希比 2000 次索引查找更划算。

`EXPLAIN (ANALYZE, BUFFERS)` 看实际耗时：

```text
 Finalize GroupAggregate  (cost=7011.55..7013.67 rows=10 width=15) (actual time=34.524..36.095 rows=10.00 loops=1)
   ...
   ->  Hash Join  (cost=68.00..5128.92 rows=176471 width=7) (actual time=0.426..21.664 rows=150000.00 loops=2)
         Hash Cond: (o.user_id = u.user_id)
         ->  Parallel Seq Scan on orders o  (actual time=0.025..7.799 rows=150000.00 loops=2)
         ->  Hash  (actual time=0.393..0.393 rows=2000.00 loops=2)
   ...
 Execution Time: 36.137 ms
```

查询实际耗时约 36ms，两个 worker 各扫一半订单。如果 `orders` 很大、过滤条件很强，优化器可能改回嵌套循环 + 索引；**算法由代价模型决定，不是写死的**。

## PostgreSQL 方言

- **支持 `FULL OUTER JOIN`**：MySQL 不支持。
- **`JOIN` 必须带 `ON`/`USING`**：否则语法错误；MySQL 允许省略（等价 CROSS JOIN）。
- **`LATERAL`**：派生表可以引用前面的表，适合“每组取前 N 条”等场景。
- **`USING(col)`**：连接列同名时的简写，结果列只保留一份。
- **Hash Join / Merge Join / Nested Loop**：优化器根据代价选择，可能并行执行。
- **`EXPLAIN (ANALYZE, BUFFERS)`**：看实际耗时、行数、循环次数和缓冲区访问。
- **`enable_hashjoin` / `enable_nestloop`**：可以临时关闭某类算法做实验，不建议生产硬编码。

## 本篇小结

- 关系数据库的“关系”是集合，不是外键；JOIN 是按条件组合两个关系。
- `INNER JOIN` 只留匹配；`LEFT JOIN` 保留左表全部，未匹配填 NULL；反连接用 `LEFT JOIN ... IS NULL` 或 `NOT EXISTS`。
- `ON` 属于连接阶段，`WHERE` 属于连接后过滤；LEFT JOIN 里右表条件放错位置，会把外连接退化成内连接。
- 多表 JOIN 注意行数膨胀；连接字段类型一致、有索引，性能才有保障。
- PostgreSQL 支持 `FULL OUTER JOIN`；`JOIN` 不带 `ON` 会语法错误；`CROSS JOIN` 要显式写。
- JOIN 算法由优化器选：嵌套循环、哈希连接、归并连接，甚至并行；`EXPLAIN` 看真实计划。

下一篇把复杂查询拆开：[（六）子查询与 CTE：把复杂查询拆成可读的步骤](06-subqueries-cte.md)。
