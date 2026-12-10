# 锁：死锁不是数据库坏了

> 本文基于 PostgreSQL 18.4。PostgreSQL 没有间隙锁；行锁、表锁、advisory lock、SSI 谓词锁是主要机制。
> 系列：SQL 系列（11/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [锁是什么](#锁是什么)
- [生活比喻：洗手间的门](#生活比喻洗手间的门)
- [锁的粒度：行锁、表锁、advisory lock](#锁的粒度行锁表锁advisory-lock)
- [行锁的四种模式](#行锁的四种模式)
- [实验一：行锁等待](#实验一行锁等待)
- [实验二：没有间隙锁](#实验二没有间隙锁)
- [死锁：两个事务互相等](#死锁两个事务互相等)
- [读懂锁与等待](#读懂锁与等待)
- [死锁的预防与重试](#死锁的预防与重试)
- [锁与索引](#锁与索引)
- [SKIP LOCKED 与 NOWAIT](#skip-locked-与-nowait)
- [advisory lock](#advisory-lock)
- [PostgreSQL 方言](#postgresql-方言)
- [本篇小结](#本篇小结)

## 锁是什么

锁是并发控制的手段：一个事务修改数据时，先“占住”它，别的事务要么等，要么失败。

PostgreSQL 的锁有几个容易误解的点：

- **行锁加在 tuple 上，通过 `ctid`/事务 ID 定位**；没有 MySQL 的间隙锁；
- **锁在事务提交或回滚时释放**，不是语句结束就释放；
- **普通 `SELECT` 不加锁**，它读 MVCC 快照；`SELECT ... FOR UPDATE`、`UPDATE`、`DELETE` 才加锁；
- **RR/RC 下 `FOR UPDATE` 的扫描都用快照**，只是 RC 每条语句新快照，RR 用事务快照。

锁的目标不是“让所有人都排队”，而是在保证正确性的前提下，让并发尽可能高。

## 生活比喻：洗手间的门

- **共享锁（S）**：门上挂“有人”，但允许多人同时进（读-读兼容）；
- **排他锁（X）**：门反锁，只能一个人进（写-写、读-写互斥）；
- **表锁**：整层楼封锁，装修改造时使用；
- **advisory lock**：一把你自己约定的钥匙，数据库只负责保管，不关心你锁什么；
- **SSI 谓词锁**：SERIALIZABLE 下的“逻辑锁”，检测读写依赖，不是真的锁住行。

死锁就是：A 占了 1 号隔间等 2 号，B 占了 2 号等 1 号，谁也不让谁。数据库会检测到环，杀掉其中一个事务。

## 锁的粒度：行锁、表锁、advisory lock

PostgreSQL 的锁可以按粒度分：

| 粒度 | 锁 | 说明 |
|------|----|------|
| 行级 | `FOR UPDATE` / `FOR NO KEY UPDATE` | 排他行锁 |
| 行级 | `FOR SHARE` / `FOR KEY SHARE` | 共享行锁 |
| 表级 | `ACCESS SHARE` / `ROW SHARE` / `ROW EXCLUSIVE` / `SHARE` / `SHARE ROW EXCLUSIVE` / `EXCLUSIVE` / `ACCESS EXCLUSIVE` | 由语句自动获取，或 `LOCK TABLE` 显式加 |
| 事务级 | advisory lock | 用户自定义锁，`pg_advisory_lock` 等 |
| SSI | predicate lock | SERIALIZABLE 下的逻辑锁 |

PostgreSQL 没有 MySQL 的意向锁/间隙锁/next-key lock。表锁由语句自动获取（比如 `SELECT` 拿 `ACCESS SHARE`，`UPDATE` 拿 `ROW EXCLUSIVE`，`ALTER TABLE` 拿 `ACCESS EXCLUSIVE`），日常很少手动 `LOCK TABLE`。

**ACCESS EXCLUSIVE 是迁移的噩梦**：`ALTER TABLE` 要拿它，所有读写都得等。长查询会挡住 DDL，DDL 又会挡住后面的查询，形成等待队列。`lock_timeout` 可以让 DDL 快速失败，第十三篇展开。

## 行锁的四种模式

| 模式 | 语句 | 冲突 |
|------|------|------|
| `FOR UPDATE` | 排他锁，阻止其他 `FOR UPDATE`/`FOR NO KEY UPDATE`/`FOR SHARE`/`FOR KEY SHARE`/`UPDATE`/`DELETE` | 最强 |
| `FOR NO KEY UPDATE` | 不锁唯一键的排他锁，允许其他 `FOR KEY SHARE` | 常用于 UPDATE 非键列 |
| `FOR SHARE` | 共享锁，阻止排他锁，但允许其他共享锁 | 读-读兼容 |
| `FOR KEY SHARE` | 只锁键值，允许 `FOR NO KEY UPDATE` | 最弱 |

```sql
-- 排他锁：不允许别人改/加锁
SELECT * FROM lock_demo WHERE id = 10 FOR UPDATE;

-- 共享锁：允许别人也读，但不允许别人改
SELECT * FROM lock_demo WHERE id = 10 FOR SHARE;
```

普通 `SELECT` 不加锁，所以它能和 `FOR UPDATE` 共存（读快照）；但 `FOR UPDATE` 会阻塞其他 `FOR UPDATE`、`UPDATE`、`DELETE`。

## 实验一：行锁等待

准备一张表：

```sql
DROP TABLE IF EXISTS lock_demo;
CREATE TABLE lock_demo (id INT PRIMARY KEY, v INT NOT NULL);
INSERT INTO lock_demo VALUES (10, 100), (20, 200), (30, 300);
```

会话 A 锁住 `id=10`，保持事务 5 秒：

```sql
BEGIN;
SELECT id, v FROM lock_demo WHERE id = 10 FOR UPDATE;
SELECT pg_sleep(5);
COMMIT;
```

会话 B 在 A 持有锁时更新同一行，并设置锁等待超时 2 秒：

```sql
SET lock_timeout = '2s';
UPDATE lock_demo SET v = v + 1 WHERE id = 10;
```

```text
-- 会话 B
ERROR:  canceling statement due to lock timeout
CONTEXT:  while updating tuple (0,1) in relation "lock_demo"
```

B 等了 2 秒，拿不到锁，报 `lock_timeout`。行锁等的是**同一行**的排他锁。A 提交/回滚后，B 再执行就能成功。

`lock_timeout` 是语句级锁等待超时；`statement_timeout` 是整条语句超时；`deadlock_timeout` 是死锁检测的等待阈值（默认 1 秒）。三者的作用不同。

## 实验二：没有间隙锁

PostgreSQL **没有间隙锁**。在 RR 下锁住一个范围，不会阻止别人在范围中间插入新行：

会话 A：

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT id, v FROM lock_demo WHERE id BETWEEN 10 AND 20 FOR UPDATE;
SELECT pg_sleep(5);
COMMIT;
```

会话 B 尝试插入 `id=15`（在 10 和 20 之间）：

```sql
INSERT INTO lock_demo VALUES (15, 150);
SELECT id, v FROM lock_demo WHERE id = 15;
```

```text
-- 会话 B
+----+-----+
| id |  v  |
+----+-----+
| 15 | 150 |
+----+-----+
```

插入成功。PostgreSQL 不会因为 A 锁了 10 和 20 就锁住它们之间的间隙；这是和 MySQL InnoDB 最大的锁差异之一。

那 PostgreSQL 怎么防幻读？

- RR 下靠**事务快照**：A 的普通读和 `FOR UPDATE` 都看不到 B 新插入的 15；
- SERIALIZABLE 下靠 **SSI 谓词锁**：检测到可能导致不可串行化的读写依赖时，回滚一个事务（`40001`）；
- 没有“锁间隙阻止插入”的机制。

## 死锁：两个事务互相等

准备两行数据：

```sql
DROP TABLE IF EXISTS deadlock_demo;
CREATE TABLE deadlock_demo (id INT PRIMARY KEY, v INT NOT NULL);
INSERT INTO deadlock_demo VALUES (1, 100), (2, 200);
```

会话 A 先锁 `id=1`，再去锁 `id=2`；会话 B 反过来：

```sql
-- 会话 A
BEGIN;
UPDATE deadlock_demo SET v = v + 1 WHERE id = 1;
SELECT pg_sleep(2);
UPDATE deadlock_demo SET v = v + 1 WHERE id = 2;
COMMIT;
```

```sql
-- 会话 B
BEGIN;
UPDATE deadlock_demo SET v = v + 1 WHERE id = 2;
SELECT pg_sleep(2);
UPDATE deadlock_demo SET v = v + 1 WHERE id = 1;
COMMIT;
```

```mermaid
flowchart LR
    A["事务 A"] -->|"持有 id=1<br/>等待 id=2"| B["事务 B"]
    B -->|"持有 id=2<br/>等待 id=1"| A
```

结果（本次运行 A 成为牺牲者）：

```text
-- 会话 A
BEGIN
UPDATE 1
ERROR:  deadlock detected
DETAIL:  Process 837 waits for ShareLock on transaction 993; blocked by process 844.
Process 844 waits for ShareLock on transaction 992; blocked by process 837.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,2) in relation "deadlock_demo"
ROLLBACK

-- 会话 B
BEGIN
UPDATE 1
UPDATE 1
COMMIT
```

最终数据：

```text
+----+-----+
| id |  v  |
+----+-----+
|  1 | 101 |
|  2 | 201 |
+----+-----+
```

两个事务都更新了一行，但只有 B 的两条更新都提交；A 被回滚。**PostgreSQL 检测到等待环后，会选一个“牺牲者”回滚**，另一个继续。牺牲者不一定是“后开始”的那个，由死锁检测算法决定。

## 读懂锁与等待

客户端只看到 `deadlock detected` 或 `lock timeout`，细节在服务端日志：

```bash
docker logs pg-lab 2>&1 | grep -A 30 'deadlock detected'
```

服务端日志会列出两个进程、各自持有/等待的锁、被阻塞的查询。排查当前锁：

```sql
SELECT pid, pg_blocking_pids(pid) AS blockers,
       wait_event_type, wait_event, state, query
FROM pg_stat_activity
WHERE datname = current_database()
  AND pid <> pg_backend_pid();
```

`pg_blocking_pids(pid)` 直接告诉你“谁挡住了这个进程”。更细的锁信息：

```sql
SELECT locktype, relation::regclass, mode, granted, pid
FROM pg_locks
WHERE database = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER BY granted, pid;
```

- `locktype`：`relation`、`tuple`、`transactionid`、`advisory`、`virtualxid` 等；
- `mode`：`AccessShareLock`、`RowExclusiveLock`、`ExclusiveLock`、`ShareLock` 等；
- `granted`：是否已获得；`false` 表示在等待；
- `transactionid` 锁表示等待某个事务提交/回滚。

## 死锁的预防与重试

死锁不可能完全消灭，但可以降低概率：

1. **统一加锁顺序**：所有事务都按 `id` 升序更新，A 和 B 都先锁 1 再锁 2，就不会成环。这是最有效的手段。
2. **缩短事务**：锁持有时间越短，冲突窗口越小。
3. **用索引缩小锁范围**：没有索引的 `UPDATE` 会扫全表并锁大量行，冲突概率暴增。
4. **不要在事务里等外部事件**：用户输入、HTTP 调用、消息确认，都会拉长持锁时间。
5. **按需加锁**：普通查询不要随手 `FOR UPDATE`；只有“读-判断-写”必须原子的场景才用。
6. **应用层重试**：捕获 `40P01`（死锁）和 `40001`（序列化失败），做退避重试；重试逻辑必须幂等。
7. **监控**：`pg_locks`、`pg_stat_activity`、服务端日志；死锁频繁说明加锁顺序或索引设计有问题。

重试示例（伪代码）：

```python
for attempt in range(3):
    try:
        with engine.begin() as conn:
            conn.execute(text("UPDATE ... WHERE id = 1"))
            conn.execute(text("UPDATE ... WHERE id = 2"))
        break
    except OperationalError as exc:
        code = exc.orig.sqlstate if getattr(exc.orig, "sqlstate", None) else None
        if code not in ("40P01", "40001") or attempt == 2:
            raise
        time.sleep((2 ** attempt) * 0.1 + random.random() * 0.05)
```

## 锁与索引

PostgreSQL 的 `UPDATE`/`DELETE` 通过扫描找到 tuple，再对 tuple 加锁。如果 `WHERE` 没有走索引，会扫全表并锁住所有命中的行——并发冲突会急剧增加。

```sql
-- 如果 v 没有索引，这个 UPDATE 会扫全表、锁大量行
UPDATE lock_demo SET v = v + 1 WHERE v > 100;
```

所以：

- 更新/删除的条件列要有索引；
- `SELECT ... FOR UPDATE` 的条件列也要有索引，否则“锁一行”变成“锁一片”；
- 联合索引要让等值条件用上最左前缀，范围条件尽量缩小；
- 不要用 `FOR UPDATE` 扫描大范围，再在应用层过滤；把过滤条件下推到 SQL 里。

第九篇的 `orders_index_demo` 实验说明：有索引时只扫 154 行，没索引时扫 30 万行。锁的代价同理：扫得越多，锁得越多。

## SKIP LOCKED 与 NOWAIT

PostgreSQL 支持两种“不想等”的锁行为：

```sql
-- 拿不到锁立刻报错，不等待
SELECT * FROM lock_demo WHERE id = 10 FOR UPDATE NOWAIT;

-- 跳过已被锁定的行，取其他行（适合队列消费）
SELECT * FROM lock_demo
WHERE id > 0
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

- `NOWAIT` 适合“拿不到就返回失败/重试”的场景，避免连接被锁等待占住；
- `SKIP LOCKED` 适合多消费者抢任务队列：每个消费者跳过别人正在处理的行，拿下一行；
- 两者都要配合索引和合理的事务边界，否则可能跳过太多或锁住太多。

`SKIP LOCKED` 是 PostgreSQL 做任务队列的常用模式，比 `SELECT ... FOR UPDATE` 后排队更高效。

## advisory lock

advisory lock 是“应用自定义的锁”：

```sql
-- 会话级：会一直持有到会话结束或手动释放
SELECT pg_advisory_lock(42);
SELECT pg_advisory_unlock(42);

-- 事务级：提交/回滚自动释放
BEGIN;
SELECT pg_advisory_xact_lock(42);
COMMIT;

-- 非阻塞尝试
SELECT pg_try_advisory_lock(42);  -- true/false
```

适合：

- 定时任务防重（同一时刻只允许一个实例跑）；
- 分布式锁的轻量替代（单库场景）；
- 保护某个业务资源，但不想锁具体行。

注意：advisory lock 不参与 MVCC，不保证业务数据一致性；它只是“大家约定的一把锁”。连接池场景要确保锁和释放用同一个连接。

## PostgreSQL 方言

- **没有间隙锁/next-key lock**：RR 靠快照防幻读；SERIALIZABLE 靠 SSI。
- **行锁模式**：`FOR UPDATE`、`FOR NO KEY UPDATE`、`FOR SHARE`、`FOR KEY SHARE`；MySQL 只有 `FOR UPDATE`/`FOR SHARE`（8.0）。
- **`NOWAIT` / `SKIP LOCKED`**：PostgreSQL 9.5+ 支持；适合队列。
- **`pg_locks` / `pg_blocking_pids` / `pg_stat_activity`**：排查锁和等待。
- **`lock_timeout` / `statement_timeout` / `deadlock_timeout`**：锁等待、语句超时、死锁检测。
- **advisory lock**：`pg_advisory_lock`、`pg_advisory_xact_lock`、`pg_try_advisory_lock`。
- **服务端日志**：死锁详情在 `docker logs`/PostgreSQL 日志里，客户端只有错误摘要。

## 本篇小结

- PostgreSQL 行锁加在 tuple 上，没有间隙锁；普通 `SELECT` 不加锁，锁定读才加锁。
- 行锁四种模式：`FOR UPDATE`、`FOR NO KEY UPDATE`、`FOR SHARE`、`FOR KEY SHARE`。
- RR 下范围 `FOR UPDATE` 不会阻止范围中间插入；RR 靠快照防幻读，SERIALIZABLE 靠 SSI。
- 死锁是两个事务互相等待成环，PostgreSQL 会检测并回滚一个牺牲者；应用必须能重试 `40P01`/`40001`。
- 统一加锁顺序、缩短事务、用好索引，是降低死锁概率的三件套。
- `NOWAIT` 和 `SKIP LOCKED` 让“不想等”和“跳过被锁行”成为显式选择；advisory lock 适合应用级互斥。

下一篇做一次完整的查询优化：[（十二）查询优化实战：EXPLAIN 不说谎](12-query-optimization.md)。
