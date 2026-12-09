# 事务与 MVCC：为什么你读到的是「过去」

> 本文基于 MySQL 9.7.0。InnoDB 默认隔离级别是 REPEATABLE READ；MVCC、Read View、next-key lock 都是 InnoDB 的实现。
> 系列：SQL 系列（10/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [一个奇怪的现象](#一个奇怪的现象)
- [生活比喻：银行柜台的快照](#生活比喻银行柜台的快照)
- [ACID 各自靠什么实现](#acid-各自靠什么实现)
- [隔离级别与三种读](#隔离级别与三种读)
- [MySQL 为什么默认 RR](#mysql-为什么默认-rr)
- [redo、undo、binlog](#redoundobinlog)
- [MVCC：隐藏列与版本链](#mvcc隐藏列与版本链)
- [Read View：可见性判断](#read-view可见性判断)
- [快照读与当前读](#快照读与当前读)
- [两个会话实验：RR vs RC](#两个会话实验rr-vs-rc)
- [幻读与 next-key lock](#幻读与-next-key-lock)
- [长事务的代价](#长事务的代价)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 一个奇怪的现象

开两个会话，对同一行做实验。

会话 A：

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT balance FROM account_demo WHERE id = 1;
```

读到 `100`。这时会话 B 把余额改成 `200` 并提交：

```sql
UPDATE account_demo SET balance = 200 WHERE id = 1;
```

会话 A 再读一次，还是 `100`。直到 A 执行 `COMMIT`，下一次查询才看到 `200`。

```text
-- 会话 A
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
+-------------+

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
- 如果你要“现在立刻看最新余额并锁住账户”，那就不是快照，是**当前读**。

MVCC 就是给每个事务发一份“世界快照”。普通 `SELECT` 看快照，`UPDATE` / `DELETE` / `SELECT ... FOR UPDATE` 看最新版本并加锁。

## ACID 各自靠什么实现

| 特性 | 含义 | InnoDB 的主要实现 |
|------|------|------------------|
| Atomicity 原子性 | 事务里的操作要么全做，要么全不做 | undo log：回滚时恢复旧版本 |
| Consistency 一致性 | 约束、外键、唯一键不被破坏 | 约束 + 应用逻辑 + 事务 |
| Isolation 隔离性 | 并发事务互不干扰 | MVCC + 锁 |
| Durability 持久性 | 提交后崩溃也不丢 | redo log + doublewrite + 刷盘 |

四个特性里，**隔离性和性能是直接冲突的**：隔离越强，并发越低。隔离级别就是让业务在两者之间选。

## 隔离级别与三种读

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
|---------|------|-----------|------|
| READ UNCOMMITTED | 可能 | 可能 | 可能 |
| READ COMMITTED | 不会 | 可能 | 可能 |
| REPEATABLE READ | 不会 | 不会 | InnoDB 下快照读不会，当前读由 next-key lock 处理 |
| SERIALIZABLE | 不会 | 不会 | 不会（读也加锁） |

三种“读”：

- **脏读**：读到了另一个事务**未提交**的修改；
- **不可重复读**：同一事务内两次读同一行，结果不同（别人提交了修改）；
- **幻读**：同一事务内两次按条件查，第二次多出（或少了）行（别人插入/删除了符合条件的行）。

MySQL 默认是 `REPEATABLE READ`，SQL 标准默认是 `READ COMMITTED`。先确认：

```sql
SELECT @@transaction_isolation;
```

```text
+-------------------------+
| @@transaction_isolation |
+-------------------------+
| REPEATABLE-READ         |
+-------------------------+
```

## MySQL 为什么默认 RR

历史原因：早期 MySQL 的 binlog 默认是 statement-based，主从复制重放 SQL。如果主库用 RC，同一个事务里的两条语句可能看到不同快照，重放到从库时可能产生不一致。RR 让事务内快照一致，降低复制风险。

MySQL 8.0 默认 `binlog_format=ROW`，理论上 RC 也安全，但默认值为了兼容历史行为仍然是 RR。很多互联网公司会把全局隔离级别改成 RC，原因是：

- RC 的间隙锁更少，并发插入冲突更小；
- 很多业务能接受“同一事务两次读可能不同”；
- 但 RC 下需要更小心处理不可重复读和幻读。

改隔离级别是**全局性决策**，要评估现有 SQL 的依赖，不要随手改。

## redo、undo、binlog

三个日志经常被混淆：

| 日志 | 层级 | 作用 | 特点 |
|------|------|------|------|
| redo log | InnoDB | 崩溃恢复，保证已提交事务不丢 | 循环写，WAL，物理日志 |
| undo log | InnoDB | 回滚 + MVCC 旧版本 | 逻辑日志，按事务链组织 |
| binlog | MySQL Server | 主从复制、point-in-time 恢复 | 追加写，逻辑日志 |

- 事务提交时，redo log 先刷盘（`innodb_flush_log_at_trx_commit=1`），保证持久性；数据页可以之后慢慢刷。
- undo log 记录“怎么撤销这次修改”，回滚时用；MVCC 也靠它保留旧版本。
- binlog 是 Server 层的，所有存储引擎共用；`ROW` 格式记录行变更，`STATEMENT` 记录 SQL，`MIXED` 混合。

MVCC 主要和 **undo log** 有关：每行有隐藏的 `DB_TRX_ID` 和 `DB_ROLL_PTR`，指向 undo 里的旧版本。读旧版本就是顺着版本链往回找。

## MVCC：隐藏列与版本链

InnoDB 的聚簇索引行里，除了用户列，还有隐藏列：

- `DB_TRX_ID`：最后修改这行的事务 ID；
- `DB_ROLL_PTR`：指向 undo log 中旧版本的指针；
- `DB_ROW_ID`：没有主键时使用的隐藏行 ID。

每次 `UPDATE` 不直接覆盖旧行，而是：

1. 把旧版本写入 undo log；
2. 修改当前行，更新 `DB_TRX_ID`；
3. `DB_ROLL_PTR` 指向旧版本。

于是一行数据形成一条**版本链**：

```mermaid
flowchart LR
    V3["当前版本<br/>balance=200<br/>trx_id=200"] -->|"roll_ptr"| V2["undo 版本<br/>balance=100<br/>trx_id=100"]
    V2 -->|"roll_ptr"| V1["更早版本<br/>..."]
```

不同事务按自己的 Read View 沿着版本链找“我能看到的最新版本”。

## Read View：可见性判断

Read View 是事务在某个时刻的“活跃事务名单”，包含：

- `m_ids`：创建快照时活跃（未提交）的事务 ID 列表；
- `min_trx_id`：`m_ids` 中的最小值；
- `max_trx_id`：创建快照时下一个将要分配的事务 ID；
- `creator_trx_id`：当前事务 ID。

判断一行版本是否可见，大致规则：

- 版本的 `trx_id` 等于当前事务：可见；
- 版本的 `trx_id` 小于 `min_trx_id`：说明修改它的事务早已提交，可见；
- 版本的 `trx_id` 大于等于 `max_trx_id`：说明修改它的事务在快照之后才开始，不可见；
- 版本的 `trx_id` 在 `m_ids` 里：修改它的事务当时还活跃，不可见；
- 否则可见。

不可见就顺着 `DB_ROLL_PTR` 找上一个版本，直到找到可见版本。这就是“读到过去”的机制。

`REPEATABLE READ` 在**第一次读**时创建 Read View，之后整个事务复用；`READ COMMITTED` 在**每条语句**开始时创建新的 Read View。所以：

- RR：同一事务两次读，快照不变；
- RC：同一事务两次读，可能看到别人已提交的新数据。

## 快照读与当前读

InnoDB 的读分两类：

| 类型 | 语句 | 读什么 | 加锁 |
|------|------|--------|------|
| 快照读（consistent read） | 普通 `SELECT` | Read View 对应的旧版本 | 不加锁 |
| 当前读（locking read） | `SELECT ... FOR UPDATE`、`SELECT ... FOR SHARE`、`UPDATE`、`DELETE` | 最新已提交版本 | 加锁 |

普通 `SELECT` 不会阻塞别人写入，也不会被别人的写阻塞；它读快照。

`UPDATE` / `DELETE` 必须先读最新版本，再判断条件、加锁、修改。它们读到的是当前数据，不是快照。

`SELECT ... FOR UPDATE` 是当前读 + 排他锁；`SELECT ... FOR SHARE`（8.0）是当前读 + 共享锁；老写法 `LOCK IN SHARE MODE` 等价。

## 两个会话实验：RR vs RC

准备一张账户表：

```sql
DROP TABLE IF EXISTS account_demo;
CREATE TABLE account_demo (id INT PRIMARY KEY, balance INT NOT NULL);
INSERT INTO account_demo VALUES (1, 100);
```

### REPEATABLE READ

会话 A：

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT balance AS first_read FROM account_demo WHERE id = 1;
SELECT SLEEP(3);  -- 给会话 B 留出更新时间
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
first_read  = 100
second_read = 100
after_commit = 200

-- 会话 B
b_after_update = 200
```

A 的第二次读仍然是 100，因为 RR 的 Read View 在第一次 `SELECT` 时创建，整个事务复用；B 的更新虽然已提交，但对 A 的快照不可见。A 提交后，下一次查询创建新快照，看到 200。

### READ COMMITTED

先把余额重置回 100，再重复同样的步骤，只改隔离级别：

```sql
UPDATE account_demo SET balance = 100 WHERE id = 1;
```

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
SELECT balance AS first_read FROM account_demo WHERE id = 1;
SELECT SLEEP(3);
SELECT balance AS second_read FROM account_demo WHERE id = 1;
COMMIT;
```

```text
-- 会话 A
first_read  = 100
second_read = 200
after_commit = 200
```

RC 下每条 `SELECT` 都创建新的 Read View，所以 A 的第二次读能看到 B 已提交的 200。这就是“不可重复读”。

## 幻读与 next-key lock

快照读在 RR 下不会看到别人新插入的行：

```sql
DROP TABLE IF EXISTS phantom_demo;
CREATE TABLE phantom_demo (id INT PRIMARY KEY, user_id INT NOT NULL);
INSERT INTO phantom_demo VALUES (1, 1), (2, 2);
```

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT COUNT(*) AS snapshot_before FROM phantom_demo WHERE user_id = 1;
SELECT SLEEP(3);
SELECT COUNT(*) AS snapshot_after FROM phantom_demo WHERE user_id = 1;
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
snapshot_before = 1
snapshot_after  = 1
current_read_id = 1, 3
```

- 快照读两次都是 1 行：Read View 看不到 B 新插入的行；
- `FOR UPDATE` 是当前读，看到最新数据，返回 id=1 和 id=3。

那“RR 解决幻读”怎么理解？

- **快照读**：靠一致性快照，看不到幻影行；
- **当前读**：靠 next-key lock（记录锁 + 间隙锁）锁住范围，阻止别人在范围内插入；
- 如果事务里先快照读、再当前读，可能出现“快照看不见、当前读看得见”的现象，这不是 bug，是两种读的语义不同。

RC 下间隙锁基本不生效（外键约束和唯一性检查除外），当前读更容易出现幻读，但并发插入冲突更少。第十一篇会详细拆锁。

实验结束清理：

```sql
DROP TABLE account_demo, phantom_demo;
```

## 长事务的代价

一个开了很久没提交的事务，会带来：

1. **undo log 无法清理**：Read View 还需要旧版本，purge 线程不能删；历史版本链越来越长，占用磁盘和 buffer pool；
2. **锁持有时间长**：行锁、间隙锁、MDL 一直不释放，阻塞其他事务；
3. **连接被占住**：连接池里的连接被长事务占用，吞吐下降；
4. **主从延迟**：大事务提交时 binlog 一次写很多，从库重放慢；
5. **回滚代价大**：出错时回滚要执行大量 undo。

排查长事务：

```sql
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS seconds,
       trx_mysql_thread_id, trx_query
FROM information_schema.INNODB_TRX
ORDER BY seconds DESC;
```

`SHOW ENGINE INNODB STATUS` 的 `TRANSACTIONS` 段里也能看到 `History list length`（历史版本链长度），它持续增长通常意味着有长事务或未提交的只读事务。

实践建议：

- 事务里不做网络 IO、不调外部服务、不等用户输入；
- 只读事务也尽快提交，别开着连接慢慢算；
- 设置 `innodb_lock_wait_timeout`、应用层事务超时；
- 大批量操作拆小批，每批提交。

## MySQL 方言

- **默认隔离级别是 REPEATABLE READ**：SQL 标准默认是 READ COMMITTED，PostgreSQL、Oracle 也默认 RC。
- **`transaction_isolation`**：MySQL 8.0 的变量名；老版本是 `tx_isolation`。
- **`START TRANSACTION WITH CONSISTENT SNAPSHOT`**：立即创建一致性快照，而不是等第一次读；只对 InnoDB 有效。
- **`FOR SHARE`**：MySQL 8.0 新增，替代 `LOCK IN SHARE MODE`。
- **RC 下间隙锁基本关闭**：但外键检查和唯一性检查仍可能加锁。
- **binlog_format**：8.0 默认 `ROW`；statement-based 复制下 RR 更安全，是 MySQL 默认 RR 的历史原因之一。
- **`information_schema.INNODB_TRX`**：查看当前事务；`SHOW ENGINE INNODB STATUS` 看更细的锁和事务信息。

## 本篇小结

- MVCC 让普通 `SELECT` 读快照，不阻塞写入；`UPDATE/DELETE/FOR UPDATE` 是当前读，读最新版本并加锁。
- InnoDB 行有隐藏的 `DB_TRX_ID`、`DB_ROLL_PTR`，旧版本在 undo log 里形成版本链。
- Read View 决定哪些版本可见：RR 在第一次读时创建并复用，RC 每条语句创建新的。
- RR 下快照读看不到别人新提交的修改，RC 下能看到；这就是不可重复读的差别。
- 幻读要分快照读和当前读：快照读靠一致性视图，当前读靠 next-key lock；两者语义不同。
- 长事务会拖住 undo purge、锁和连接池；事务要短、要提交、不要在事务里做慢操作。

下一篇拆锁：[（十一）锁：死锁不是数据库坏了](11-locks.md)。
