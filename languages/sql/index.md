# SQL 系列：从一条查询到 InnoDB

> 基于 MySQL 9.7.0，14 篇从 SQL 语言讲到 InnoDB 索引、MVCC、锁、查询优化与工程实践。
> 所有示例在 Docker 里实跑，输出来自 Apple M3 / MySQL 9.7.0 环境。

- 配套数据集：[dataset.md](dataset.md)（电商库 `shop`，六张表，约 180 万行）
- 适用版本：MySQL 9.7.0（Innovation release）；生产主流的 8.4 LTS 在文中单独标注差异

## 目录

- [系列说明](#系列说明)
- [系列文章](#系列文章)
- [适合谁](#适合谁)
- [学习路径](#学习路径)
- [运行环境](#运行环境)
- [三个约定](#三个约定)
- [与已有文章的关系](#与已有文章的关系)

## 系列说明

这个系列不是 MySQL 手册，也不按 `SELECT / INSERT / UPDATE` 的语法目录平铺。它想回答四个问题：

1. **SQL 怎么写**：从单表过滤、聚合、JOIN，到子查询、CTE、窗口函数；
2. **它为什么这样设计**：逻辑执行顺序、三值逻辑、`ON` 与 `WHERE` 的差别、递归 CTE 的终止条件；
3. **MySQL 为什么快、为什么锁**：B+Tree、聚簇索引、MVCC、Read View、间隙锁、执行计划；
4. **工程上怎么用**：Schema 设计与迁移、连接池、事务边界、参数化查询、ORM/N+1 与重试。

每条结论尽量落到可复现的实验上：同一份 `shop` 数据、真实的 `EXPLAIN` 输出、两个会话复现的锁等待和死锁。

## 系列文章

### 第一部分：SQL 语言

- [（一）SQL 与 MySQL：从一条 Docker 命令到第一张表](01-sql-and-mysql.md) — 2026-12-09
  - SQL 的四类语句、client-server 架构、库/表/行/列；启动 9.7.0，跑通第一条查询。
- [（二）数据类型与约束：字段选型是第一笔技术债](02-types-and-constraints.md) — 2026-12-09
  - `DECIMAL` vs `FLOAT`、`VARCHAR` vs `TEXT`、`DATETIME` vs `TIMESTAMP`、字符集、NULL、外键；用真实报错解释约束。
- [（三）SELECT 的逻辑执行顺序：你写的顺序，不是它执行的顺序](03-select-logical-order.md) — 2026-12-09
  - `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`；三值逻辑、别名可见性、分页。
- [（四）聚合与分组：GROUP BY 之后，世界变小了](04-aggregation.md) — 2026-12-09
  - 聚合函数、`HAVING`、`ONLY_FULL_GROUP_BY`、`WITH ROLLUP`、条件聚合；GMV、客单价、漏斗。
- [（五）JOIN：关系数据库的「关系」到底指什么](05-joins.md) — 2026-12-09
  - 五种 JOIN、`ON` vs `WHERE`、自连接、反连接、hash join；多表关联与执行计划。
- [（六）子查询与 CTE：把复杂查询拆成可读的步骤](06-subqueries-cte.md) — 2026-12-09
  - 标量/`IN`/`EXISTS`/相关子查询、派生表、递归 CTE；组织树和「每人最新一单」。
- [（七）窗口函数：聚合不折叠行](07-window-functions.md) — 2026-12-09
  - `ROW_NUMBER/RANK`、`LAG/LEAD`、累计与滑动窗口、`ROWS` vs `RANGE`；分组 Top-N 和环比。
- [（八）写入与事务边界：INSERT、UPDATE、DELETE 的安全姿势](08-writes-and-transactions.md) — 2026-12-09
  - 批量插入、UPSERT、`REPLACE` 的坑、`UPDATE ... JOIN`、分批删除、autocommit 与事务边界。

### 第二部分：MySQL 机制

- [（九）InnoDB 索引：B+Tree 不是玄学](09-indexes.md) — 2026-12-09
  - 聚簇/二级/覆盖索引、最左前缀、回表、ICP、索引失效；`EXPLAIN` 前后对照实验。
- [（十）事务与 MVCC：为什么你读到的是「过去」](10-transactions-mvcc.md) — 2026-12-09
  - ACID、隔离级别、redo/undo、Read View、快照读 vs 当前读；两个会话演示 RC/RR 差异。
- [（十一）锁：死锁不是数据库坏了](11-locks.md) — 2026-12-09
  - 行锁、间隙锁、next-key lock、MDL、锁等待；两个会话复现死锁并读 `SHOW ENGINE INNODB STATUS`。
- [（十二）查询优化实战：EXPLAIN 不说谎](12-query-optimization.md) — 2026-12-09
  - 慢查询日志、`EXPLAIN ANALYZE`、optimizer trace、深分页；一条慢查询的完整改造过程。

### 第三部分：工程实践

- [（十三）Schema 设计与迁移：把改表当成一次发布](13-schema-and-migrations.md) — 2026-12-09
  - 主键、范式与反范式、状态/软删除/审计列；`INSTANT/INPLACE/COPY`、MDL、expand-contract 与迁移工具。
- [（十四）应用层使用 MySQL：连接池、事务边界与参数化](14-application-layer.md) — 2026-12-09
  - 连接池、事务边界、SQL 注入、ORM/N+1、重试与幂等、超时监控、读写分离与最小权限。

## 适合谁

- 会写 `SELECT * FROM t WHERE ...`，但说不清 `LEFT JOIN` 的 `ON` 和 `WHERE` 为什么不等价；
- 用过索引，但不知道二级索引为什么存主键、最左前缀到底卡在哪；
- 背过「RR 解决幻读」，但没在 MySQL 里真正开两个会话看过；
- 正在设计表、做迁移或写应用层代码，想知道怎么不锁表、怎么避免 N+1；
- 想从「会写 SQL」走到「看得懂执行计划、解释得了锁、改得动 Schema」。

不假设读者做过 DBA。所有实验都在本地 Docker 里完成，不碰生产库。

## 学习路径

三条路线，按需要选：

| 路线 | 篇目 | 目标 |
|------|------|------|
| SQL 语言线 | 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 | 把查询写对、写清楚 |
| MySQL 机制线 | 01 → 05 → 09 → 10 → 11 → 12 | 看懂索引、事务、锁和执行计划 |
| 工程实践线 | 01 → 02 → 13 → 14 | 会设计表、改表，并在应用层安全地用 MySQL |

时间紧的话，最少读 **03、05、09、10、12** 五篇：逻辑顺序、JOIN、索引、MVCC、优化，覆盖日常 80% 的困惑；要上线改表再加 **13**，要写应用代码再加 **14**。

## 运行环境

本系列基于 **MySQL 9.7.0**（Docker `mysql:9.7.0`，`mysqld Ver 9.7.0 for Linux on aarch64`）。启动命令：

```bash
docker run -d --name sql-lab \
  -e MYSQL_ROOT_PASSWORD=lab_password \
  -e MYSQL_DATABASE=shop \
  -p 3306:3306 \
  -v sql_lab_data:/var/lib/mysql \
  mysql:9.7.0
```

`lab_password` 只是本地实验密码，不是任何真实凭证。容器就绪后：

```bash
docker exec -it sql-lab mysql -uroot -plab_password shop
```

然后按 [dataset.md](dataset.md) 建表、灌数据。所有文章默认你已经完成这一步。

版本说明：MySQL 9.x 是 Innovation release，更新快、支持周期短；生产环境更常见的是 **8.4 LTS**。本系列用到的 CTE、窗口函数、`EXPLAIN ANALYZE`、hash join 在 8.0/8.4 上都有，涉及版本差异的地方会单独标注。

## 三个约定

- **MySQL 方言框**：每个和标准 SQL 有差异的地方，用「MySQL 方言」小节单独说明，比如 `LIMIT`、反引号、没有 `FULL OUTER JOIN`、`ON DUPLICATE KEY UPDATE`。
- **真实输出**：终端输出、`EXPLAIN`、报错信息都来自上面的 Docker 环境，不手写；数据量小的地方会说明「在 30 万行数据集上」。
- **一个场景讲透**：每篇围绕一个中心问题，最多一两个例子，不堆语法清单。

## 与已有文章的关系

- 分库分表、读写分离、复制与故障切换在 [Database Scaling](../../architecture/system-design/04-database-scaling.md) 和 [Replication](../../architecture/system-design/05-replication.md)，本系列不展开架构细节，只在第十四篇讲应用侧的路由与一致性取舍。
- Repository、Unit of Work 等应用层模式在 [应用架构](../../architecture/app-architecture/00-overview.md) 系列，本系列聚焦数据库与直接使用它的应用层。
- 连接池、事务边界、参数化查询、迁移规范集中在第十三、十四篇。

从第一篇开始：[（一）SQL 与 MySQL：从一条 Docker 命令到第一张表](01-sql-and-mysql.md)。
