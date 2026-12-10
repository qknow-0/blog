# SQL 与 PostgreSQL：从一条 Docker 命令到第一张表

> 本文基于 PostgreSQL 18.4（Docker `postgres:18.4-alpine`）。SQL 语法在 PostgreSQL 14+ 上基本通用，差异会单独标注。
> 系列：SQL 系列（1/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [SQL 到底是什么](#sql-到底是什么)
- [生活比喻：点菜单与厨房](#生活比喻点菜单与厨房)
- [SQL 的四类语句](#sql-的四类语句)
- [PostgreSQL 的 client-server 结构](#postgresql-的-client-server-结构)
- [启动一个一次性实验环境](#启动一个一次性实验环境)
- [第一张表与第一条查询](#第一张表与第一条查询)
- [声明式：你描述结果，优化器决定路径](#声明式你描述结果优化器决定路径)
- [PostgreSQL 18 与版本策略](#postgresql-18-与版本策略)
- [本篇小结](#本篇小结)

## SQL 到底是什么

SQL 是 **Structured Query Language**，结构化查询语言。名字里有“查询”，但它不只是查：

- 建表、改表、删表；
- 插入、更新、删除数据；
- 查询、聚合、连接、窗口计算；
- 授权、事务、存储过程。

更准确的定义是：**SQL 是关系数据库的操作语言**。它描述“我要什么数据”，而不是“你按什么步骤去拿”。这个区别会在第三篇讲逻辑执行顺序时反复出现。

SQL 是标准（ISO/IEC 9075），但各家数据库都有方言：PostgreSQL、MySQL、Oracle、SQL Server 在分页、字符串拼接、日期函数、`UPSERT` 上写法不同。本系列讲 SQL 本身，用 PostgreSQL 作为可运行的示例；遇到 PostgreSQL 特有写法，会用「PostgreSQL 方言」小节单独标出。

## 生活比喻：点菜单与厨房

把数据库想成一家餐厅：

| 角色 | 对应 | 职责 |
|------|------|------|
| 菜单 | SQL | 你用来表达“我要什么”的语言 |
| 服务员 | 客户端（`psql`、应用驱动） | 把你的话传给厨房，把菜端回来 |
| 厨房 | PostgreSQL Server | 解析、优化、执行 |
| 冰箱与灶台 | 共享缓冲区 + 堆表文件 | 真正存放和读写数据 |
| 厨师长 | 优化器 | 决定先切菜还是先烧水，走哪条路最快 |
| 清洁工 | autovacuum | 定期清理旧版本 tuple 和统计信息 |

你点菜时说“一份牛肉面，不要香菜”，不会说“先烧水，再下面，煮三分钟，捞出来加牛肉”。SQL 也是这样：

```sql
SELECT username, city
FROM users
WHERE status = 'active'
ORDER BY user_id
LIMIT 5;
```

你只说结果长什么样；至于走主键索引顺序扫 5 行、还是走 `status` 索引再排序，是优化器的事。

## SQL 的四类语句

| 类别 | 全称 | 代表语句 | 作用 |
|------|------|---------|------|
| DDL | Data Definition Language | `CREATE` / `ALTER` / `DROP` / `TRUNCATE` | 定义库、表、索引、视图 |
| DML | Data Manipulation Language | `INSERT` / `UPDATE` / `DELETE` | 增删改数据 |
| DQL | Data Query Language | `SELECT` | 查询数据 |
| DCL | Data Control Language | `GRANT` / `REVOKE` | 权限控制 |
| TCL | Transaction Control Language | `BEGIN` / `COMMIT` / `ROLLBACK` / `SAVEPOINT` | 事务控制 |

有些教材把 `SELECT` 归进 DML，这没有对错，只是分类习惯。本系列单独把 DQL 拎出来，因为查询是日常写得最多、也最值得深挖的部分。

一个 PostgreSQL 的重要特性：**DDL 是事务性的**。你可以：

```sql
BEGIN;
CREATE TABLE tmp_demo (id INT);
ROLLBACK;
```

表不会留下。这和 MySQL 的“DDL 隐式提交”相反，做迁移时更安全，第十三篇会展开。

## PostgreSQL 的 client-server 结构

PostgreSQL 不是“一个文件”，而是客户端和服务器两个部分：

```mermaid
flowchart LR
    APP["应用 / psql"] -->|"TCP 5432 或 Unix socket"| PM["postmaster<br/>监听连接"]
    PM -->|"fork"| B1["backend 进程<br/>每个连接一个"]
    PM -->|"fork"| B2["backend 进程"]
    subgraph SERVER["PostgreSQL Server"]
        B1 --> PARSER["解析器<br/>语法树"]
        PARSER --> OPT["优化器<br/>代价模型、选路径"]
        OPT --> EXEC["执行器<br/>算子流水线"]
        EXEC --> SHARED["shared buffers<br/>缓存数据页"]
        EXEC --> WAL["WAL<br/>预写日志"]
        SHARED --> HEAP[("堆表 / 索引文件")]
        WAL --> WALFILE[("pg_wal")]
    end
```

几个关键分工：

- **postmaster** 是主进程，监听连接，收到连接后 fork 一个 **backend 进程**；
- 每个连接一个 backend，会话状态、临时表、prepared statement 都在 backend 里；
- **shared buffers** 是所有 backend 共享的页缓存，替代 MySQL 的 buffer pool；
- **WAL**（Write-Ahead Log）保证崩溃恢复和复制；
- **autovacuum** 后台清理死 tuple、更新统计信息，是 PostgreSQL 的“清洁工”；
- PostgreSQL 没有 MySQL 那种“可插拔存储引擎”，默认就是堆表 + 索引，选择在索引和表访问方式上。

`psql` 里可以看当前连接和后台进程：

```sql
SELECT pid, usename, state, query
FROM pg_stat_activity
WHERE datname = current_database();
```

## 启动一个一次性实验环境

本机不需要装 PostgreSQL，用 Docker 起一个隔离实例：

```bash
docker run -d --name pg-lab \
  -e POSTGRES_PASSWORD=lab_password \
  -e POSTGRES_DB=shop \
  -p 5433:5432 \
  postgres:18.4-alpine
```

`lab_password` 只是本地实验密码，不要拿去任何真实环境。端口用 5433，避免和本机已有的 PostgreSQL 冲突。容器启动后确认：

```bash
docker ps --filter name=pg-lab
```

第一次启动会初始化数据目录。连进去：

```bash
docker exec -it pg-lab psql -U postgres -d shop
```

先看版本和几个默认值：

```sql
SHOW server_version;
SHOW transaction_isolation;
SHOW server_encoding;
```

```text
+----------------+
| server_version |
+----------------+
| 18.4           |
+----------------+

+-----------------------+
| transaction_isolation |
+-----------------------+
| read committed        |
+-----------------------+

+-----------------+
| server_encoding |
+-----------------+
| UTF8            |
+-----------------+
```

这三个值后面都会用到：

- `18.4` 是当前版本；PostgreSQL 每年发布一个大版本，18 是当前主版本；
- `read committed` 是 PostgreSQL 默认隔离级别，和 SQL 标准一致；MySQL 默认是 `REPEATABLE READ`（第十篇会对比）；
- `UTF8` 是数据库编码，PostgreSQL 在建库时确定编码，之后不能随意改。

## 第一张表与第一条查询

本系列的完整建表和 180 万行种子数据在 [dataset.md](dataset.md)。这里先看结果。`psql` 的 `\dt` 列出表：

```sql
\dt
```

```text
              List of tables
+--------+-------------+-------+----------+
| Schema |    Name     | Type  |  Owner   |
+--------+-------------+-------+----------+
| public | employees   | table | postgres |
| public | events      | table | postgres |
| public | order_items | table | postgres |
| public | orders      | table | postgres |
| public | products    | table | postgres |
| public | users       | table | postgres |
+--------+-------------+-------+----------+
```

`\d` 看一张表的结构：

```sql
\d users
```

```text
                                         Table "public.users"
+------------+-----------------------------+-----------+----------+----------------------------------+
|   Column   |            Type             | Collation | Nullable |             Default              |
+------------+-----------------------------+-----------+----------+----------------------------------+
| user_id    | bigint                      |           | not null | generated by default as identity |
| username   | character varying(50)       |           | not null |                                  |
| email      | character varying(120)      |           | not null |                                  |
| city       | character varying(40)       |           | not null |                                  |
| status     | user_status                 |           | not null | 'active'::user_status            |
| created_at | timestamp without time zone |           | not null |                                  |
+------------+-----------------------------+-----------+----------+----------------------------------+
Indexes:
    "users_pkey" PRIMARY KEY, btree (user_id)
    "idx_users_city_status" btree (city, status)
    "uk_users_email" UNIQUE CONSTRAINT, btree (email)
Referenced by:
    TABLE "events" CONSTRAINT "fk_events_user" FOREIGN KEY (user_id) REFERENCES users(user_id)
    TABLE "orders" CONSTRAINT "fk_orders_user" FOREIGN KEY (user_id) REFERENCES users(user_id)
```

这张表已经把后面几篇的伏笔埋好了：

- `user_id`：identity 主键，自增，唯一且非空；
- `uk_users_email`：唯一约束，`email` 不允许重复；
- `idx_users_city_status`：普通 B-tree 索引，`(city, status)` 联合索引；
- `user_status`：枚举类型，`status` 只能取三个值之一；
- `timestamp without time zone`：不带时区的业务时间；
- `Referenced by`：外键引用关系，PostgreSQL 的 `\d` 会直接列出。

看真实数据：

```sql
SELECT user_id, username, city, status, created_at
FROM users
ORDER BY user_id
LIMIT 5;
```

```text
+---------+-----------+------+--------+---------------------+
| user_id | username  | city | status |     created_at      |
+---------+-----------+------+--------+---------------------+
|       1 | user_0001 | 杭州 | active | 2023-09-03 20:27:37 |
|       2 | user_0002 | 北京 | active | 2023-01-10 04:16:03 |
|       3 | user_0003 | 北京 | active | 2023-05-25 19:03:49 |
|       4 | user_0004 | 武汉 | active | 2023-04-10 19:51:18 |
|       5 | user_0005 | 苏州 | active | 2023-02-15 17:47:12 |
+---------+-----------+------+--------+---------------------+
```

`SELECT` 后面写列名，`FROM` 指定表，`ORDER BY` 排序，`LIMIT 5` 取前 5 行。SQL 关键字大小写不敏感，`SELECT` 和 `select` 等价；习惯上关键字大写、表名列名小写，便于阅读。

PostgreSQL 的标识符：

- 不加引号的标识符会被折叠成小写：`Users` 等同 `users`；
- 加双引号保留大小写和特殊字符：`"Users"` 和 `users` 是两张不同的表；
- 字符串用单引号，双引号是标识符，不是字符串；
- 标识符最长 63 字节，超长会被截断。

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

`EXPLAIN` 用来看它选了什么（PostgreSQL 默认文本格式）：

```sql
EXPLAIN SELECT order_id, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```text
                                                QUERY PLAN
----------------------------------------------------------------------------------------------------------
 Limit  (cost=0.42..40.06 rows=10 width=24)
   ->  Index Scan Backward using idx_orders_user_created on orders  (cost=0.42..591.03 rows=149 width=24)
         Index Cond: (user_id = 42)
```

`EXPLAIN (ANALYZE, BUFFERS)` 会实际执行并给出真实耗时和缓冲区访问：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

```text
                                                                       QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.42..40.06 rows=10 width=24) (actual time=1.019..2.156 rows=10.00 loops=1)
   Buffers: shared hit=5 read=11
   ->  Index Scan Backward using idx_orders_user_created on orders  (cost=0.42..591.03 rows=149 width=24)
         (actual time=1.018..2.153 rows=10.00 loops=1)
         Index Cond: (user_id = 42)
         Index Searches: 1
         Buffers: shared hit=5 read=11
 Planning Time: 0.030 ms
 Execution Time: 2.175 ms
```

先不用看懂所有字段，记住三个：

- `Index Scan Backward using idx_orders_user_created`：走联合索引反向扫描；
- `Index Cond: (user_id = 42)`：用 `user_id` 做索引条件；
- `Buffers: shared hit=5 read=11`：命中缓存 5 页，读磁盘 11 页。

这些判断都是优化器做的，不是你在 SQL 里指定的。你写的是“要什么”，它决定“怎么拿”。这也是为什么同一个查询在数据量变化、索引增删、统计信息更新之后，执行计划可能完全不同。

## PostgreSQL 18 与版本策略

PostgreSQL 的版本策略和 MySQL 不同：

- 每年发布一个**主版本**（17、18、19……），主版本号递增；
- 每个主版本支持约 5 年，小版本只做修复，不改变兼容性；
- 没有 MySQL 的“LTS / Innovation”双轨；
- 升级主版本通常用 `pg_upgrade` 或逻辑复制，不能直接换二进制文件。

本系列用 18.4，原因是它是当前主版本，Docker 镜像可直接拉取。文章里用到的 CTE、窗口函数、`ON CONFLICT`、`EXPLAIN (ANALYZE, BUFFERS)` 在 14+ 上都有；如果某个写法只在更新版本可用，会单独标注。

## 本篇小结

- SQL 是声明式语言：描述结果，不描述步骤；PostgreSQL 是它的一个实现。
- SQL 分 DDL / DML / DQL / DCL / TCL；PostgreSQL 的 DDL 是事务性的。
- PostgreSQL 是 postmaster + 每连接一个 backend；shared buffers、WAL、autovacuum 是核心组件。
- `\dt`、`\d`、`\d+` 是 `psql` 的元命令，比 `DESCRIBE` 更快。
- `EXPLAIN` 看优化器选择的执行路径；`EXPLAIN (ANALYZE, BUFFERS)` 看实际耗时和缓存命中。

下一篇从字段选型开始：[（二）数据类型与约束：字段选型是第一笔技术债](02-types-and-constraints.md)。
