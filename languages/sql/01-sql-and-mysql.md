# SQL 与 MySQL：从一条 Docker 命令到第一张表

> 本文基于 MySQL 9.7.0（Docker `mysql:9.7.0`）。SQL 语法在 8.0 / 8.4 上通用，涉及版本差异的地方单独标注。
> 系列：SQL 系列（1/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [SQL 到底是什么](#sql-到底是什么)
- [生活比喻：点菜单与厨房](#生活比喻点菜单与厨房)
- [SQL 的四类语句](#sql-的四类语句)
- [MySQL 的 client-server 结构](#mysql-的-client-server-结构)
- [启动一个一次性实验环境](#启动一个一次性实验环境)
- [第一张表与第一条查询](#第一张表与第一条查询)
- [声明式：你描述结果，优化器决定路径](#声明式你描述结果优化器决定路径)
- [MySQL 9.7 与 8.4 LTS](#mysql-97-与-84-lts)
- [本篇小结](#本篇小结)

## SQL 到底是什么

SQL 是 **Structured Query Language**，结构化查询语言。名字里有“查询”，但它不只是查：

- 建表、改表、删表；
- 插入、更新、删除数据；
- 查询、聚合、连接、窗口计算；
- 授权、事务、存储过程。

更准确的定义是：**SQL 是关系数据库的操作语言**。它描述“我要什么数据”，而不是“你按什么步骤去拿”。这个区别会在第三篇讲逻辑执行顺序时反复出现。

SQL 是标准（ISO/IEC 9075），但各家数据库都有方言：MySQL、PostgreSQL、Oracle、SQL Server 在分页、字符串拼接、日期函数、`UPSERT` 上写法不同。本系列讲 SQL 本身，用 MySQL 作为可运行的示例；遇到 MySQL 特有写法，会用「MySQL 方言」小节单独标出。

## 生活比喻：点菜单与厨房

把数据库想成一家餐厅：

| 角色 | 对应 | 职责 |
|------|------|------|
| 菜单 | SQL | 你用来表达“我要什么”的语言 |
| 服务员 | 客户端（`mysql` CLI、应用驱动） | 把你的话传给厨房，把菜端回来 |
| 厨房 | MySQL Server | 解析、优化、执行 |
| 冰箱与灶台 | 存储引擎（InnoDB） | 真正存放和读写数据 |
| 厨师长 | 优化器 | 决定先切菜还是先烧水，走哪条路最快 |

你点菜时说“一份牛肉面，不要香菜”，不会说“先烧水，再下面，煮三分钟，捞出来加牛肉”。SQL 也是这样：

```sql
SELECT username, city
FROM users
WHERE status = 'active'
ORDER BY user_id
LIMIT 5;
```

你只说结果长什么样；至于走主键顺序扫 5 行、还是走 `status` 索引再排序，是优化器的事。

## SQL 的四类语句

| 类别 | 全称 | 代表语句 | 作用 |
|------|------|---------|------|
| DDL | Data Definition Language | `CREATE` / `ALTER` / `DROP` / `TRUNCATE` | 定义库、表、索引、视图 |
| DML | Data Manipulation Language | `INSERT` / `UPDATE` / `DELETE` | 增删改数据 |
| DQL | Data Query Language | `SELECT` | 查询数据 |
| DCL | Data Control Language | `GRANT` / `REVOKE` | 权限控制 |
| TCL | Transaction Control Language | `START TRANSACTION` / `COMMIT` / `ROLLBACK` / `SAVEPOINT` | 事务控制 |

有些教材把 `SELECT` 归进 DML，这没有对错，只是分类习惯。本系列单独把 DQL 拎出来，因为查询是日常写得最多、也最值得深挖的部分。

一个容易被忽略的点：**DDL 在 MySQL 里会隐式提交当前事务**。你在事务里执行 `ALTER TABLE`，前面未提交的 DML 会被一起提交。第八篇讲事务边界时会再提。

## MySQL 的 client-server 结构

MySQL 不是“一个文件”，而是客户端和服务器两个进程：

```mermaid
flowchart LR
    APP["应用 / mysql CLI"] -->|"TCP 3306 或 Unix socket"| CONN
    subgraph SERVER["MySQL Server"]
        CONN["连接层<br/>认证、会话、线程"]
        PARSER["SQL 层：解析器<br/>语法树"]
        OPT["SQL 层：优化器<br/>选索引、定 JOIN 顺序"]
        EXEC["SQL 层：执行器<br/>按计划调用存储引擎"]
        INNO["存储引擎：InnoDB<br/>B+Tree、事务、锁"]
        CONN --> PARSER --> OPT --> EXEC --> INNO
    end
    INNO --> DISK[("表空间 / redo / undo")]
```

几个关键分工：

- **连接层**负责认证、建立会话。一个连接对应一个会话，会话级的变量（比如 `SET SESSION cte_max_recursion_depth`）只在这个连接里有效。
- **SQL 层**做解析、优化、执行。它不懂数据具体存在哪，只负责生成执行计划。
- **存储引擎层**真正读写数据。MySQL 支持多种引擎，默认是 InnoDB；`CREATE TABLE ... ENGINE=InnoDB` 就是在选引擎。

`SHOW ENGINES;` 能看到当前实例支持的引擎。日常只需要记住：**事务、行锁、外键、MVCC 都是 InnoDB 的能力**，不是 SQL 标准自带的。换成 MyISAM，这些语义就没了。

## 启动一个一次性实验环境

本机不需要装 MySQL，用 Docker 起一个隔离实例：

```bash
docker run -d --name sql-lab \
  -e MYSQL_ROOT_PASSWORD=lab_password \
  -e MYSQL_DATABASE=shop \
  -p 3306:3306 \
  -v sql_lab_data:/var/lib/mysql \
  mysql:9.7.0
```

`lab_password` 只是本地实验密码，不要拿去任何真实环境。容器启动后确认状态：

```bash
docker ps --filter name=sql-lab
```

第一次启动会初始化数据目录，通常几秒钟。连进去：

```bash
docker exec -it sql-lab mysql -uroot -plab_password shop
```

先看版本和几个默认值：

```sql
SELECT VERSION() AS version,
       @@character_set_server AS charset,
       @@collation_server AS collation,
       @@transaction_isolation AS isolation_level,
       @@autocommit AS autocommit;
```

```text
+---------+---------+--------------------+-----------------+------------+
| version | charset | collation          | isolation_level | autocommit |
+---------+---------+--------------------+-----------------+------------+
| 9.7.0   | utf8mb4 | utf8mb4_0900_ai_ci | REPEATABLE-READ |          1 |
+---------+---------+--------------------+-----------------+------------+
```

这五个值后面都会用到：

- `utf8mb4` 是真正完整的 UTF-8，能存 emoji；`utf8mb3` 不行。
- `utf8mb4_0900_ai_ci` 是 MySQL 8.0 起的默认排序规则，`ai` = accent-insensitive，`ci` = case-insensitive。
- `REPEATABLE-READ` 是 MySQL 默认隔离级别，和 SQL 标准默认的 `READ COMMITTED` 不同（第十篇解释为什么）。
- `autocommit = 1` 表示每条 SQL 自动提交；显式事务要用 `START TRANSACTION` 包起来。

## 第一张表与第一条查询

本系列的完整建表和 180 万行种子数据在 [dataset.md](dataset.md)。这里先看结果：

```sql
SHOW TABLES;
```

```text
+----------------+
| Tables_in_shop |
+----------------+
| employees      |
| events         |
| order_items    |
| orders         |
| products       |
| users          |
+----------------+
```

`DESCRIBE` 看一张表的结构：

```sql
DESCRIBE users;
```

```text
+------------+------------------------------------+------+-----+---------+----------------+
| Field      | Type                               | Null | Key | Default | Extra          |
+------------+------------------------------------+------+-----+---------+----------------+
| user_id    | bigint unsigned                    | NO   | PRI | NULL    | auto_increment |
| username   | varchar(50)                        | NO   |     | NULL    |                |
| email      | varchar(120)                       | NO   | UNI | NULL    |                |
| city       | varchar(40)                        | NO   | MUL | NULL    |                |
| status     | enum('active','inactive','banned') | NO   |     | active  |                |
| created_at | datetime                           | NO   |     | NULL    |                |
+------------+------------------------------------+------+-----+---------+----------------+
```

这张表已经把后面几篇的伏笔埋好了：

- `PRI`：主键，唯一且非空，InnoDB 用主键组织聚簇索引；
- `UNI`：唯一索引，`email` 不允许重复；
- `MUL`：普通索引，`city` 上有索引，允许重复；
- `auto_increment`：自增，插入时不指定就自动分配；
- `ENUM`：枚举，`status` 只能取三个值之一；
- `datetime`：日期时间，不带时区。

看真实数据：

```sql
SELECT user_id, username, city, status, created_at
FROM users
ORDER BY user_id
LIMIT 5;
```

```text
+---------+-----------+--------+--------+---------------------+
| user_id | username  | city   | status | created_at          |
+---------+-----------+--------+--------+---------------------+
|       1 | user_0001 | 杭州 | active | 2023-09-03 20:27:37 |
|       2 | user_0002 | 北京 | active | 2023-01-10 04:16:03 |
|       3 | user_0003 | 北京 | active | 2023-05-25 19:03:49 |
|       4 | user_0004 | 武汉 | active | 2023-04-10 19:51:18 |
|       5 | user_0005 | 苏州 | active | 2023-02-15 17:47:12 |
+---------+-----------+--------+--------+---------------------+
```

`SELECT` 后面写列名，`FROM` 指定表，`ORDER BY` 排序，`LIMIT 5` 取前 5 行。SQL 关键字大小写不敏感，`SELECT` 和 `select` 等价；习惯上关键字大写、表名列名小写，便于阅读。

`SHOW CREATE TABLE` 能看到完整定义，包括存储引擎和字符集：

```sql
SHOW CREATE TABLE users\G
```

```text
*************************** 1. row ***************************
       Table: users
Create Table: CREATE TABLE `users` (
  `user_id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `email` varchar(120) NOT NULL,
  `city` varchar(40) NOT NULL,
  `status` enum('active','inactive','banned') NOT NULL DEFAULT 'active',
  `created_at` datetime NOT NULL,
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `uk_users_email` (`email`),
  KEY `idx_users_city_status` (`city`,`status`)
) ENGINE=InnoDB AUTO_INCREMENT=2001 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```

这里有两个细节：

- 反引号用来包裹标识符，防止表名/列名和关键字冲突。`users` 不是保留字，但 `order`、`group` 是，这种表名必须写成 `` `order` ``。
- `ENGINE=InnoDB` 决定了这张表支持事务和行锁；`DEFAULT CHARSET=utf8mb4` 决定了字符存储方式。

## 声明式：你描述结果，优化器决定路径

同一条 SQL 可以有多种执行方式。比如：

```sql
SELECT order_id, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

`orders` 表上有 `(user_id, created_at)` 的联合索引，优化器可以选择“先按 `user_id` 找到这个人的所有订单，再按 `created_at` 倒序取 10 条”；也可以选择“全表扫描，边扫边排序”。它通常会选前者。

`EXPLAIN` 用来看它选了什么。注意：**MySQL 9.7 的 `explain_format` 默认是 `TREE`**，输出是树形；8.0 / 8.4 上默认是传统表格。两种都看一遍：

```sql
EXPLAIN SELECT order_id, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```text
+------------------------------------------------------------------------------------------------------------------------------------------------------+
| EXPLAIN                                                                                                                                              |
+------------------------------------------------------------------------------------------------------------------------------------------------------+
| -> Limit: 10 row(s)  (cost=53.9 rows=10)
    -> Index lookup on orders using idx_orders_user_created (user_id = 42) (reverse)  (cost=53.9 rows=154)
 |
+------------------------------------------------------------------------------------------------------------------------------------------------------+
```

```sql
EXPLAIN FORMAT=TRADITIONAL SELECT order_id, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```text
+----+-------------+--------+------------+------+-------------------------+-------------------------+---------+-------+------+----------+---------------------+
| id | select_type | table  | partitions | type | possible_keys           | key                     | key_len | ref   | rows | filtered | Extra               |
+----+-------------+--------+------------+------+-------------------------+-------------------------+---------+-------+------+----------+---------------------+
|  1 | SIMPLE      | orders | NULL       | ref  | idx_orders_user_created | idx_orders_user_created | 8       | const |  154 |   100.00 | Backward index scan |
+----+-------------+--------+------------+------+-------------------------+-------------------------+---------+-------+------+----------+---------------------+
```

先不用看懂所有列，记住三个：

- `type = ref`：走索引等值查找；
- `key = idx_orders_user_created`：实际用了这个联合索引；
- `rows = 154`：优化器估计要扫 154 行（这个用户大约有 150 单）。

这些判断都是优化器做的，不是你在 SQL 里指定的。你写的是“要什么”，它决定“怎么拿”。这也是为什么同一个查询在数据量变化、索引增删之后，执行计划可能完全不同。

## MySQL 9.7 与 8.4 LTS

MySQL 的版本线从 8.0 之后分成两条：

- **8.4 LTS**：长期支持版，生产环境的主流选择，支持周期长；
- **9.x Innovation**：创新版，更新快、新特性先上，支持周期短。

本系列用 9.7.0，原因是它是当前最新版本，且本机 Docker 镜像就是它。文章里用到的 CTE、窗口函数、`EXPLAIN ANALYZE`、hash join 在 8.0 / 8.4 上都有；如果某个写法只在 9.x 可用，或者默认行为变了，会单独标注。

第一个已经遇到的差异就是 `explain_format`：

```sql
SHOW VARIABLES LIKE 'explain_format';
```

```text
+----------------+-------+
| Variable_name  | Value |
+----------------+-------+
| explain_format | TREE  |
+----------------+-------+
```

在 9.7 上直接 `EXPLAIN` 得到树形输出；想回到熟悉的表格，用 `EXPLAIN FORMAT=TRADITIONAL`。这不是 SQL 标准的一部分，是 MySQL 的实现细节。

## 本篇小结

- SQL 是声明式语言：描述结果，不描述步骤；MySQL 是它的一个实现。
- SQL 分 DDL / DML / DQL / DCL / TCL，DDL 在 MySQL 里会隐式提交事务。
- MySQL 是 client-server 结构：连接层、SQL 层、InnoDB 存储引擎层。
- `EXPLAIN` 看优化器选择的执行路径；9.7 默认树形，8.x 常见表格。
- 生产环境优先 8.4 LTS；本系列用 9.7.0 演示，版本差异会标注。

下一篇从字段选型开始：[（二）数据类型与约束：字段选型是第一笔技术债](02-types-and-constraints.md)。
