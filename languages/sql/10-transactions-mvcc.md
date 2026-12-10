# 事务与 MVCC：为什么你读到的是「过去」

> 本文基于 PostgreSQL 18.4。默认隔离级别是 READ COMMITTED；MVCC 通过堆表 tuple 的 `xmin/xmax` + VACUUM 实现，不是 undo log。
> 系列：SQL 系列（10/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [一个奇怪的现象](#一个奇怪的现象)
- [生活比喻：银行柜台的快照](#生活比喻银行柜台的快照)
- [ACID 各自靠什么实现](#acid-各自靠什么实现)
- [隔离级别与三种读](#隔离级别与三种读)
- [PostgreSQL 默认 RC](#postgresql-默认-rc)
- [WAL、堆表与 VACUUM](#wal堆表与-vacuum)
- [MVCC：xmin、xmax 与 ctid](#mvccxminxmax-与-ctid)
- [快照与可见性](#快照与可见性)
- [快照读与锁定读](#快照读与锁定读)
- [两个会话实验：RC vs RR](#两个会话实验rc-vs-rr)
- [幻读：RC 与 RR 的差别](#幻读rc-与-rr-的差别)
- [SERIALIZABLE 与 SSI](#serializable-与-ssi)
- [长事务的代价](#长事务的代价)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 一个奇怪的现象

开两个会话，对同一行做实验。

会话 A（默认 READ COMMITTED）：

```sql
BEGIN;
SELECT balance FROM account_demo WHERE id = 1;
```

读到 `100`。这时会话 B 把余额改成 `200` 并提交：

```sql
UPDATE account_demo SET balance = 200 WHERE id = 1;
```

会话 A 再读一次，看到 `200`——因为 RC 每条语句都拿新快照。

但如果 A 用 `REPEATABLE READ`：

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM account_demo WHERE id = 1;
-- 会话 B 更新并提交
SELECT balance FROM account_demo WHERE id = 1;
```

第二次读还是 `100`，直到 A 提交后下一次查询才看到 `200`。

```text
-- 会话 A（REPEATABLE READ）
+------------+
| first_read |
+------------+
|        100 |
+------------+

-- 会话 B（在 A 第二次读之前执行）
+----------------+
| b_after_update |
+----------------+
|            200 |
+----------------+

-- 会话 A 第二次读
+-------------+
| second_read |
+-------------+
|         100 |
+------------+

-- 会话 A COMMIT 之后
+--------------+
| after_commit |
+--------------+
|          200 |
+--------------+
```

A 不是读到了缓存，也不是数据库坏了。它读的是**事务开始时的快照**。这就是 MVCC（Multi-Version Concurrency Control，多版本并发控制）。

## 生活比喻：银行柜台的快照

想象你去银行查余额：

- 你取号时，柜台给你打印了一份**当前账户快照**；
- 别人之后转账，你的快照不会变；
- 你办完业务（提交事务），下次再来才会拿到新快照；
- 如果你要“现在立刻看最新余额并锁住账户”，那就用锁定读（`FOR UPDATE`）。

MVCC 就是给每个事务发一份“世界快照”。普通 `SELECT` 看快照，`UPDATE` / `DELETE` / `SELECT ... FOR UPDATE` 在 RC 下看最新版本（RR 下仍按事务快照扫描已存在的行）。

## ACID 各自靠什么实现

| 特性 | 含义 | PostgreSQL 的主要实现 |
|------|------|----------------------|
| Atomicity 原子性 | 事务里的操作要么全做，要么全不做 | WAL + 事务状态；失败回滚 |
| Consistency 一致性 | 约束、外键、唯一键不被破坏 | 约束 + 应用逻辑 + 事务 |
| Isolation 隔离性 | 并发事务互不干扰 | MVCC + 行锁 + SSI（SERIALIZABLE） |
| Durability 持久性 | 提交后崩溃也不丢 | WAL + fsync + checkpoint |

四个特性里，**隔离性和性能是直接冲突的**：隔离越强，并发越低。隔离级别就是让业务在两者之间选。

## 隔离级别与三种读

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
|---------|------|-----------|------|
| READ UNCOMMITTED | PostgreSQL 实际按 RC 处理 | 可能 | 可能 |
| READ COMMITTED | 不会 | 可能 | 可能 |
| REPEATABLE READ | 不会 | 不会 | 不会（快照隔离） |
| SERIALIZABLE | 不会 | 不会 | 不会（SSI） |

三种“读”：

- **脏读**：读到了另一个事务**未提交**的修改；
- **不可重复读**：同一事务内两次读同一行，结果不同（别人提交了修改）；
- **幻读**：同一事务内两次按条件查，第二次多出（或少了）行（别人插入/删除了符合条件的行）。

PostgreSQL 默认是 `READ COMMITTED`，和 SQL 标准一致；MySQL 默认是 `REPEATABLE READ`。

```sql
SHOW transaction_isolation;
```

```text
+-----------------------+
| transaction_isolation |
+-----------------------+
| read committed        |
+-----------------------+
```

## PostgreSQL 默认 RC

PostgreSQL 选择 RC 作为默认，原因可以概括为：

- RC 的并发冲突更少，事务不用长期持有快照；
- 应用更容易理解和排查“读到最新已提交数据”的行为；
- 需要事务级一致性时，显式 `BEGIN ISOLATION LEVEL REPEATABLE READ` 或 `SERIALIZABLE`。

这和 MySQL 默认 RR 相反。迁移时最明显的差异：

- MySQL RR 下同一事务两次读结果不变；PostgreSQL RC 下可能变；
- MySQL 的 `SELECT ... FOR UPDATE` 是当前读；PostgreSQL RR 下 `FOR UPDATE` 仍按事务快照扫描，RC 下才看最新已提交行（下一节演示）；
- PostgreSQL 没有间隙锁，RR 靠快照防幻读，SERIALIZABLE 靠 SSI。

改隔离级别是**会话/事务级决策**，不要随手改全局；要评估现有 SQL 的依赖。

## WAL、堆表与 VACUUM

PostgreSQL 的日志/存储和 MySQL 不一样：

| 组件 | 作用 |
|------|------|
| WAL（Write-Ahead Log） | 崩溃恢复、复制；先写日志再写数据页 |
| 堆表 | 数据行（tuple）存在堆文件里，多版本共存 |
| `xmin` / `xmax` | 行的创建/删除事务 ID，MVCC 的核心 |
| `ctid` | 行的物理位置（页号, 行号），会变化 |
| VACUUM | 清理死 tuple、更新 visibility map、回收空间 |
| autovacuum | 后台自动 VACUUM/ANALYZE |

没有 MySQL 的 undo log。旧版本直接留在堆表里，靠 `VACUUM` 清理。这意味着：

- 长事务会让旧版本无法清理，表和索引膨胀；
- 大量更新/删除后需要 VACUUM，否则扫描变慢、Index Only Scan 的 `Heap Fetches` 变多；
- `VACUUM FULL` 会重写表并持有 ACCESS EXCLUSIVE 锁，线上慎用；`pg_repack` 可在线整理。

## MVCC：xmin、xmax 与 ctid

每一行 tuple 有隐藏事务字段：

- `xmin`：创建这行的事务 ID；
- `xmax`：删除/更新这行的事务 ID（0 表示未删除）；
- `ctid`：物理位置。

```sql
CREATE TABLE mvcc_demo (id INT PRIMARY KEY, v INT NOT NULL);
INSERT INTO mvcc_demo VALUES (1, 100);
SELECT id, v, xmin, xmax, ctid FROM mvcc_demo;
```

```text
+----+-----+------+------+-------+
| id |  v  | xmin | xmax | ctid  |
+----+-----+------+------+-------+
|  1 | 100 |  980 |    0 | (0,1) |
+----+-----+------+------+-------+
```

`UPDATE` 不原地修改，而是写一个新 tuple，并把旧 tuple 的 `xmax` 设为当前事务：

```sql
UPDATE mvcc_demo SET v = 200 WHERE id = 1;
SELECT id, v, xmin, xmax, ctid FROM mvcc_demo;
```

```text
+----+-----+------+------+-------+
| id |  v  | xmin | xmax | ctid  |
+----+-----+------+------+-------+
|  1 | 200 |  981 |    0 | (0,2) |
+----+-----+------+------+-------+
```

`xmin` 从 980 变成 981，`ctid` 从 `(0,1)` 变成 `(0,2)`；旧 tuple 还在堆里，等 VACUUM 清理。

```mermaid
flowchart LR
    T1["事务 980<br/>INSERT v=100"] --> V1["tuple (0,1)<br/>xmin=980, xmax=981"]
    T2["事务 981<br/>UPDATE v=200"] --> V2["tuple (0,2)<br/>xmin=981, xmax=0"]
    V1 -. "死 tuple，等待 VACUUM" .-> GC["VACUUM"]
```

查看死 tuple：

```sql
SELECT relname, n_live_tup, n_dead_tup
FROM pg_stat_user_tables
WHERE relname = 'mvcc_demo';
```

`n_dead_tup` 增长说明 VACUUM 跟不上。autovacuum 会处理，但大批量更新/删除后可以手动 `VACUUM ANALYZE`。

## 快照与可见性

PostgreSQL 用**事务快照**判断可见性。快照里有：

- `xmin`：最早仍活跃的事务 ID；
- `xmax`：下一个未分配的事务 ID；
- `xip`：快照时仍活跃的事务 ID 列表。

规则（简化）：

- tuple 的 `xmin` 小于快照 `xmin`：创建它的事务早已提交，可见；
- tuple 的 `xmin` 在 `xip` 中：创建它的事务当时还活跃，不可见；
- tuple 的 `xmin` 大于等于快照 `xmax`：快照之后才开始，不可见；
- `xmax` 非 0 且删除事务已提交：该 tuple 对当前快照不可见。

`READ COMMITTED` 在**每条语句**开始时取新快照；`REPEATABLE READ` 在**事务第一条语句**时取快照，整个事务复用。这就是两者行为差异的根源。

查看当前事务 ID 和快照：

```sql
SELECT pg_current_xact_id() AS xid, pg_current_snapshot() AS snapshot;
```

```text
+-----+----------+
| xid | snapshot |
+-----+----------+
| 982 | 982:982: |
+-----+----------+
```

`982:982:` 表示 `xmin:xmax:xip`，空 `xip` 说明没有其他活跃事务。

## 快照读与锁定读

PostgreSQL 的读分两类：

| 类型 | 语句 | 读什么 | 加锁 |
|------|------|--------|------|
| 快照读 | 普通 `SELECT` | 事务快照对应的版本 | 不加锁 |
| 锁定读 | `SELECT ... FOR UPDATE`、`FOR NO KEY UPDATE`、`FOR SHARE`、`FOR KEY SHARE` | 按语句/事务快照扫描，再对命中的行加锁 | 加行锁 |
| 当前写 | `UPDATE`、`DELETE` | 在 RC 下看最新已提交行；RR 下可能等待/冲突 | 加行锁 |

关键差异：

- **RC 下**：`UPDATE`/`DELETE`/`SELECT FOR UPDATE` 看语句开始时的最新已提交数据；
- **RR 下**：普通读和 `FOR UPDATE` 的扫描都用事务快照；RR 下 `UPDATE` 遇到并发修改会等待，然后可能报 `could not serialize access due to concurrent update`；
- **PostgreSQL 没有 MySQL 的“当前读”语义**：`FOR UPDATE` 不是“无视快照读最新”，而是“按快照找到行，再锁住”。

`SELECT ... FOR UPDATE` 是排他行锁；`FOR NO KEY UPDATE` 是不锁唯一键的较轻排他锁；`FOR SHARE`/`FOR KEY SHARE` 是共享锁。第十一篇展开。

## 两个会话实验：RC vs RR

准备一张账户表：

```sql
DROP TABLE IF EXISTS account_demo;
CREATE TABLE account_demo (id INT PRIMARY KEY, balance INT NOT NULL);
INSERT INTO account_demo VALUES (1, 100);
```

### READ COMMITTED

会话 A：

```sql
BEGIN;
SHOW transaction_isolation;
SELECT balance AS first_read FROM account_demo WHERE id = 1;
SELECT pg_sleep(3);  -- 给会话 B 留出更新时间
SELECT balance AS second_read FROM account_demo WHERE id = 1;
COMMIT;
SELECT balance AS after_commit FROM account_demo WHERE id = 1;
```

会话 B（在 A 第一次读之后执行）：

```sql
UPDATE account_demo SET balance = 200 WHERE id = 1;
SELECT balance AS b_after_update FROM account_demo WHERE id = 1;
```

关键输出：

```text
-- 会话 A
transaction_isolation = read committed
first_read  = 100
second_read = 200
after_commit = 200

-- 会话 B
b_after_update = 200
```

RC 下每条 `SELECT` 都取新快照，所以 A 的第二次读能看到 B 已提交的 200。这就是“不可重复读”。

### REPEATABLE READ

先把余额重置回 100，再重复同样的步骤：

```sql
UPDATE account_demo SET balance = 100 WHERE id = 1;
```

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SHOW transaction_isolation;
SELECT balance AS first_read FROM account_demo WHERE id = 1;
SELECT pg_sleep(3);
SELECT balance AS second_read FROM account_demo WHERE id = 1;
COMMIT;
SELECT balance AS after_commit FROM account_demo WHERE id = 1;
```

```text
-- 会话 A
transaction_isolation = repeatable read
first_read  = 100
second_read = 100
after_commit = 200
```

A 的第二次读仍然是 100，因为 RR 的快照在事务第一条语句时创建，整个事务复用；B 的更新虽然已提交，但对 A 的快照不可见。A 提交后，下一次查询创建新快照，看到 200。

## 幻读：RC 与 RR 的差别

准备 `phantom_demo`：

```sql
DROP TABLE IF EXISTS phantom_demo;
CREATE TABLE phantom_demo (id INT PRIMARY KEY, user_id INT NOT NULL);
INSERT INTO phantom_demo VALUES (1, 1), (2, 2);
```

### READ COMMITTED

会话 A：

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT COUNT(*) AS first_count FROM phantom_demo WHERE user_id = 1;
SELECT pg_sleep(3);
SELECT COUNT(*) AS second_count FROM phantom_demo WHERE user_id = 1;
SELECT id AS current_read_id FROM phantom_demo WHERE user_id = 1 FOR UPDATE;
COMMIT;
```

会话 B 在中间插入一行：

```sql
INSERT INTO phantom_demo VALUES (3, 1);
```

关键输出：

```text
-- 会话 A
first_count  = 1
second_count = 2
current_read_id = 1, 3
```

RC 下每条语句新快照，第二次 count 看到 2；`FOR UPDATE` 也看到新行并锁住。

### REPEATABLE READ

重置数据后，用 RR 重复：

```text
-- 会话 A
first_count  = 1
second_count = 1
current_read_id = 1
```

RR 下普通 `SELECT` 和 `FOR UPDATE` 都用事务快照，所以都看不到 B 新插入的 3。PostgreSQL 的 RR 通过快照隔离避免幻读；`FOR UPDATE` 不会像 MySQL 那样做“当前读”看到新行。

如果 RR 事务里执行 `UPDATE` 碰到并发修改，可能报：

```text
ERROR:  could not serialize access due to concurrent update
```

这是快照隔离的“写冲突”，需要应用重试整个事务。

## SERIALIZABLE 与 SSI

`SERIALIZABLE` 在 RR 快照隔离之上增加 **SSI（Serializable Snapshot Isolation）**：检测可能导致不可串行化的读写依赖，冲突时回滚一个事务，报 `40001`。

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- 读写事务
COMMIT;
```

SSI 的代价：

- 需要跟踪 predicate locks（谓词锁），有额外内存/CPU 开销；
- 冲突时事务会失败，应用必须重试；
- 适合“必须严格串行化”的金融/库存场景，不适合所有高并发写入。

PostgreSQL 的 `SERIALIZABLE` 和 MySQL 的 `SERIALIZABLE` 实现不同：MySQL 主要靠锁，PostgreSQL 靠 SSI。

## 长事务的代价

一个开了很久没提交的事务，会带来：

1. **旧 tuple 无法清理**：VACUUM 的 `xmin` horizon 被长事务拖住，死 tuple 堆积，表和索引膨胀；
2. **锁持有时间长**：行锁、表锁、advisory lock 一直不释放，阻塞其他事务；
3. **连接被占住**：连接池里的连接被长事务占用，吞吐下降；
4. **WAL 增长**：大量修改产生 WAL，checkpoint/复制压力变大；
5. **回滚代价大**：失败时回滚要做大量工作。

排查长事务：

```sql
SELECT pid, usename, state,
       now() - xact_start AS duration,
       wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY duration DESC;
```

设置保护：

```sql
-- 会话级：事务空闲超过 60 秒自动断开
SET idle_in_transaction_session_timeout = '60s';
-- 语句级：单条语句超过 5 秒取消
SET statement_timeout = '5s';
-- 锁等待超过 2 秒失败
SET lock_timeout = '2s';
```

实践建议：

- 事务里不做网络 IO、不调外部服务、不等用户输入；
- 只读事务也尽快提交，别开着连接慢慢算；
- 大批量操作拆小批，每批提交；
- 监控 `pg_stat_activity`、`pg_stat_user_tables.n_dead_tup`、WAL 生成速率。

## PostgreSQL 方言

- **默认隔离级别是 READ COMMITTED**：和 SQL 标准一致；MySQL 默认 RR。
- **没有 undo log**：旧版本在堆表里，靠 VACUUM 清理；长事务导致膨胀，不是 undo 增长。
- **`xmin`/`xmax`/`ctid`**：MVCC 和物理位置的隐藏字段；`ctid` 不稳定。
- **RR 是快照隔离**：普通读和 `FOR UPDATE` 都用事务快照；RC 每条语句新快照。
- **`SERIALIZABLE` 用 SSI**：冲突报 `40001`，应用要重试。
- **`BEGIN ISOLATION LEVEL ...`**：事务级设置；也可以 `SET TRANSACTION ISOLATION LEVEL ...`。
- **`pg_current_snapshot()` / `pg_stat_activity`**：排查快照和长事务。
- **`idle_in_transaction_session_timeout` / `statement_timeout` / `lock_timeout`**：防止长事务和锁等待。

## 本篇小结

- PostgreSQL 默认 RC；RC 每条语句新快照，RR 事务级快照，SERIALIZABLE 用 SSI 检测冲突。
- MVCC 通过 tuple 的 `xmin/xmax` 和 VACUUM 实现；没有 undo log，旧版本留在堆表里。
- RC 下同一事务两次读可能不同；RR 下快照不变；RR 的 `FOR UPDATE` 不看到新插入的行。
- 幻读在 RC 下可能发生；RR 用快照避免；SERIALIZABLE 用 SSI 防止更复杂的串行化异常。
- 长事务会拖住 VACUUM、锁和连接池；事务要短、要提交、不要在事务里做慢操作。
- `statement_timeout`、`lock_timeout`、`idle_in_transaction_session_timeout` 是三道保险。

下一篇拆锁：[（十一）锁：死锁不是数据库坏了](11-locks.md)。
