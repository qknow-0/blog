# SQL 系列：从一条查询到 PostgreSQL

> 基于 PostgreSQL 18.4，14 篇从 SQL 语言讲到存储、MVCC、锁、查询优化与工程实践。
> 所有示例在 Docker 里实跑，输出来自 Apple M3 / PostgreSQL 18.4 环境。

- 配套数据集：[dataset.md](dataset.md)（电商库 `shop`，六张表，约 180 万行）
- 适用版本：PostgreSQL 18.4；SQL 与 CTE/窗口函数在 14+ 基本通用，版本差异单独标注

## 目录

- [系列说明](#系列说明)
- [系列文章](#系列文章)
- [适合谁](#适合谁)
- [学习路径](#学习路径)
- [运行环境](#运行环境)
- [三个约定](#三个约定)
- [与已有文章的关系](#与已有文章的关系)

## 系列说明

这个系列不是 PostgreSQL 手册，也不按 `SELECT / INSERT / UPDATE` 的语法目录平铺。它想回答四个问题：

1. **SQL 怎么写**：从单表过滤、聚合、JOIN，到子查询、CTE、窗口函数；
2. **它为什么这样设计**：逻辑执行顺序、三值逻辑、`ON` 与 `WHERE` 的差别、递归 CTE 的终止条件；
3. **PostgreSQL 为什么快、为什么锁**：堆表、B-Tree、MVCC、`xmin/xmax`、行锁、SSI、执行计划；
4. **工程上怎么用**：Schema 设计与迁移、连接池、事务边界、参数化查询、ORM/N+1 与重试。

每条结论尽量落到可复现的实验上：同一份 `shop` 数据、真实的 `EXPLAIN` 输出、两个会话复现的快照读、锁等待和死锁。

## 系列文章

### 第一部分：SQL 语言

- [（一）SQL 与 PostgreSQL：从一条 Docker 命令到第一张表](01-sql-and-postgresql.md) — 2026-12-09
  - SQL 的四类语句、postmaster/backend 架构、库/表/行/列；启动 18.4，跑通第一条查询。
- [（二）数据类型与约束：字段选型是第一笔技术债](02-types-and-constraints.md) — 2026-12-09
  - `NUMERIC` vs `REAL`、`TEXT`/`VARCHAR`、`TIMESTAMP`/`TIMESTAMPTZ`、枚举、`JSONB`、NULL、外键；用真实报错解释约束。
- [（三）SELECT 的逻辑执行顺序：你写的顺序，不是它执行的顺序](03-select-logical-order.md) — 2026-12-09
  - `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT/OFFSET`；三值逻辑、别名可见性、NULL 排序。
- [（四）聚合与分组：GROUP BY 之后，世界变小了](04-aggregation.md) — 2026-12-09
  - 聚合函数、`FILTER`、`HAVING`、`GROUP BY ROLLUP`、`GROUPING()`；GMV、客单价、漏斗。
- [（五）JOIN：关系数据库的「关系」到底指什么](05-joins.md) — 2026-12-09
  - 五种 JOIN、`ON` vs `WHERE`、自连接、反连接、`FULL OUTER JOIN`、hash/merge/nested loop 与并行。
- [（六）子查询与 CTE：把复杂查询拆成可读的步骤](06-subqueries-cte.md) — 2026-12-09
  - 标量/`IN`/`EXISTS`/相关子查询、派生表、`LATERAL`、递归 CTE、`MATERIALIZED`、`SEARCH`/`CYCLE`。
- [（七）窗口函数：聚合不折叠行](07-window-functions.md) — 2026-12-09
  - `ROW_NUMBER/RANK`、`LAG/LEAD`、累计与滑动窗口、`ROWS/RANGE/GROUPS`；分组 Top-N 和环比。
- [（八）写入与事务边界：INSERT、UPDATE、DELETE 的安全姿势](08-writes-and-transactions.md) — 2026-12-09
  - `RETURNING`、`ON CONFLICT`、`UPDATE ... FROM`、分批删除、`COPY`、事务性 DDL。

### 第二部分：PostgreSQL 机制

- [（九）PostgreSQL 索引：B-Tree 与堆表](09-indexes.md) — 2026-12-09
  - 堆表、B-Tree、Index Only Scan、`INCLUDE`、表达式索引、VACUUM/膨胀；`EXPLAIN (ANALYZE, BUFFERS)` 前后对照。
- [（十）事务与 MVCC：为什么你读到的是「过去」](10-transactions-mvcc.md) — 2026-12-09
  - RC/RR/SERIALIZABLE、`xmin/xmax`、快照、VACUUM、SSI；两个会话演示 RC/RR 与幻读差异。
- [（十一）锁：死锁不是数据库坏了](11-locks.md) — 2026-12-09
  - 行锁四模式、无间隙锁、advisory lock、`pg_locks`、`SKIP LOCKED`；两个会话复现死锁。
- [（十二）查询优化实战：EXPLAIN 不说谎](12-query-optimization.md) — 2026-12-09
  - 慢查询、`EXPLAIN (ANALYZE, BUFFERS)`、并行查询、表达式索引、物化视图；深分页与聚合优化。

### 第三部分：工程实践

- [（十三）Schema 设计与迁移：把改表当成一次发布](13-schema-and-migrations.md) — 2026-12-09
  - 主键、范式与反范式、软删除/审计列；`ADD COLUMN DEFAULT`、`CREATE INDEX CONCURRENTLY`、`NOT VALID`、expand-contract。
- [（十四）应用层使用 PostgreSQL：连接池、事务边界与参数化](14-application-layer.md) — 2026-12-09
  - 连接池、事务边界、SQL 注入、ORM/N+1、重试与幂等、超时监控、读写分离与最小权限。

## 适合谁

- 会写 `SELECT * FROM t WHERE ...`，但说不清 `LEFT JOIN` 的 `ON` 和 `WHERE` 为什么不等价；
- 用过索引，但不知道 PostgreSQL 的堆表、Index Only Scan、`INCLUDE` 和 VACUUM 是什么；
- 背过「RR 解决幻读」，但没在 PostgreSQL 里真正开两个会话看过快照和锁；
- 正在设计表、做迁移或写应用层代码，想知道怎么不锁表、怎么避免 N+1；
- 想从「会写 SQL」走到「看得懂执行计划、解释得了锁、改得动 Schema」。

不假设读者做过 DBA。所有实验都在本地 Docker 里完成，不碰生产库。

## 学习路径

三条路线，按需要选：

| 路线 | 篇目 | 目标 |
|------|------|------|
| SQL 语言线 | 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 | 把查询写对、写清楚 |
| PostgreSQL 机制线 | 01 → 05 → 09 → 10 → 11 → 12 | 看懂索引、MVCC、锁和执行计划 |
| 工程实践线 | 01 → 02 → 13 → 14 | 会设计表、改表，并在应用层安全地用 PostgreSQL |

时间紧的话，最少读 **03、05、09、10、12** 五篇：逻辑顺序、JOIN、索引、MVCC、优化，覆盖日常 80% 的困惑；要上线改表再加 **13**，要写应用代码再加 **14**。

## 运行环境

本系列基于 **PostgreSQL 18.4**（Docker `postgres:18.4-alpine`）。启动命令：

```bash
docker run -d --name pg-lab \
  -e POSTGRES_PASSWORD=lab_password \
  -e POSTGRES_DB=shop \
  -p 5433:5432 \
  postgres:18.4-alpine
```

`lab_password` 只是本地实验密码，不是任何真实凭证。端口用 5433，避免和本机已有的 PostgreSQL 冲突。容器就绪后：

```bash
docker exec -it pg-lab psql -U postgres -d shop
```

然后按 [dataset.md](dataset.md) 建表、灌数据。所有文章默认你已经完成这一步。

版本说明：PostgreSQL 每年发布一个主版本，18 是当前主版本；本系列用到的 CTE、窗口函数、`ON CONFLICT`、`EXPLAIN (ANALYZE, BUFFERS)` 在 14+ 上都有，涉及版本差异的地方会单独标注。

## 三个约定

- **PostgreSQL 方言框**：每个和标准 SQL/MySQL 有差异的地方，用「PostgreSQL 方言」小节单独说明，比如 `RETURNING`、`ON CONFLICT`、`FILTER`、`FULL OUTER JOIN`、无间隙锁。
- **真实输出**：终端输出、`EXPLAIN`、报错信息都来自上面的 Docker 环境，不手写；数据量小的地方会说明「在 30 万行数据集上」。
- **一个场景讲透**：每篇围绕一个中心问题，最多一两个例子，不堆语法清单。

## 与已有文章的关系

- 分库分表、读写分离、复制与故障切换在 [Database Scaling](../../architecture/system-design/04-database-scaling.md) 和 [Replication](../../architecture/system-design/05-replication.md)，本系列不展开架构细节，只在第十四篇讲应用侧的路由与一致性取舍。
- Repository、Unit of Work 等应用层模式在 [应用架构](../../architecture/app-architecture/00-overview.md) 系列，本系列聚焦数据库与直接使用它的应用层。
- 连接池、事务边界、参数化查询、迁移规范集中在第十三、十四篇。

从第一篇开始：[（一）SQL 与 PostgreSQL：从一条 Docker 命令到第一张表](01-sql-and-postgresql.md)。
