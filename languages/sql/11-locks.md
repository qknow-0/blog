# 锁：死锁不是数据库坏了

> 本文基于 MySQL 9.7.0。间隙锁、next-key lock 是 InnoDB 在 REPEATABLE READ 下的行为；`NOWAIT` / `SKIP LOCKED` 从 8.0 起支持。
> 系列：SQL 系列（11/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [锁是什么](#锁是什么)
- [生活比喻：洗手间的门](#生活比喻洗手间的门)
- [锁的粒度：表锁、行锁、MDL](#锁的粒度表锁行锁mdl)
- [共享锁与排他锁](#共享锁与排他锁)
- [意向锁](#意向锁)
- [记录锁、间隙锁、next-key lock](#记录锁间隙锁next-key-lock)
- [实验一：行锁等待](#实验一行锁等待)
- [实验二：间隙锁 RR vs RC](#实验二间隙锁-rr-vs-rc)
- [死锁：两个事务互相等](#死锁两个事务互相等)
- [读懂死锁日志](#读懂死锁日志)
- [死锁的预防与重试](#死锁的预防与重试)
- [锁与索引](#锁与索引)
- [NOWAIT 与 SKIP LOCKED](#nowait-与-skip-locked)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 锁是什么

锁是并发控制的手段：一个事务修改数据时，先“占住”它，别的事务要么等，要么失败。

InnoDB 的锁有几个容易误解的点：

- **锁加在索引记录上，不是抽象的行上**。没有索引的查询可能锁住扫过的所有记录和间隙；
- **锁在事务提交或回滚时释放**，不是语句结束就释放（autocommit 单语句除外）；
- **普通 `SELECT` 不加锁**，它读 MVCC 快照；`SELECT ... FOR UPDATE`、`UPDATE`、`DELETE` 才加锁。

锁的目标不是“让所有人都排队”，而是在保证正确性的前提下，让并发尽可能高。

## 生活比喻：洗手间的门

- **共享锁（S）**：门上挂“有人”，但允许多人同时进（读-读兼容）；
- **排他锁（X）**：门反锁，只能一个人进（写-写、读-写互斥）；
- **意向锁**：门口贴“我打算用里面的某个隔间”，用来快速判断整层楼能不能被锁；
- **间隙锁**：不锁具体隔间，而是锁住“两个隔间之间的空地”，防止别人在这里加新隔间；
- **MDL**：整栋楼在装修，任何人都不能进出（DDL 与 DML 互斥）。

死锁就是：A 占了 1 号隔间等 2 号，B 占了 2 号等 1 号，谁也不让谁。数据库会检测到环，杀掉其中一个事务。

## 锁的粒度：表锁、行锁、MDL

InnoDB 的锁可以按粒度分：

| 粒度 | 锁 | 说明 |
|------|----|------|
| 表级 | 意向锁（IS/IX） | 表示“事务打算在表内某些行上加 S/X 锁” |
| 表级 | AUTO-INC 锁 | 自增列分配，语句结束释放 |
| 表级 | MDL（metadata lock） | 保护表结构，DDL 与 DML 互斥 |
| 行级 | 记录锁（record lock） | 锁住索引记录 |
| 行级 | 间隙锁（gap lock） | 锁住索引记录之间的间隙 |
| 行级 | next-key lock | 记录锁 + 前面的间隙锁 |
| 行级 | 插入意向锁 | INSERT 时对间隙的一种意向锁 |

InnoDB 默认没有表级读写锁（除了显式 `LOCK TABLES`），行锁是主力。

**MDL 经常被忽略**：一个长查询（哪怕只是 `SELECT`）会持有表的 MDL 共享锁；这时 `ALTER TABLE` 要等 MDL 排他锁，后面的所有查询又排在 `ALTER` 后面，形成“MDL 等待队列”，整张表像被锁住一样。排查长事务时，别忘了看 MDL。

## 共享锁与排他锁

| 锁 | 获取方式 | 兼容性 |
|----|---------|--------|
| 共享锁 S | `SELECT ... FOR SHARE` / `LOCK IN SHARE MODE` | S-S 兼容，S-X 冲突 |
| 排他锁 X | `SELECT ... FOR UPDATE` / `UPDATE` / `DELETE` | X 与任何锁冲突 |

```sql
-- 共享锁：允许别人也读，但不允许别人改
SELECT * FROM lock_demo WHERE id = 10 FOR SHARE;

-- 排他锁：不允许别人读（当前读）或改
SELECT * FROM lock_demo WHERE id = 10 FOR UPDATE;
```

普通 `SELECT` 不加锁，所以它能和 `FOR UPDATE` 共存（读快照）；但 `FOR UPDATE` 会阻塞其他 `FOR UPDATE`、`UPDATE`、`DELETE`。

## 意向锁

意向锁是**表级**的，表示“事务打算在表内的某些行上加锁”：

- `IS`（ intention shared）：打算加共享行锁；
- `IX`（intention exclusive）：打算加排他行锁。

它们在加行锁之前自动获取。作用是让表级锁（比如 `LOCK TABLES ... WRITE`）能快速判断“表里有没有行锁”，不用逐行检查。

意向锁之间大多兼容：`IS` 和 `IS`、`IX` 和 `IX`、`IS` 和 `IX` 都兼容；它们只和表级 S/X 锁冲突。日常 SQL 很少直接感知意向锁，但看 `performance_schema.data_locks` 时会看到。

## 记录锁、间隙锁、next-key lock

InnoDB 在 `REPEATABLE READ` 下做范围查询/更新时，通常加 **next-key lock**：

```text
next-key lock = 记录锁 + 该记录前面的间隙锁
```

假设索引里有 10、20、30：

```mermaid
flowchart LR
    G0["间隙<br/>(-∞, 10)"] --> R10["记录 10"]
    R10 --> G1["间隙<br/>(10, 20)"]
    G1 --> R20["记录 20"]
    R20 --> G2["间隙<br/>(20, 30)"]
    G2 --> R30["记录 30"]
    R30 --> G3["间隙<br/>(30, +∞)"]
```

- **记录锁**：锁住 `id=10` 这一条索引记录；
- **间隙锁**：锁住 `(10, 20)` 这段“没有记录的空间”，阻止插入 `id=15`；
- **next-key lock**：锁住 `(-∞, 10]` 或 `(10, 20]` 这样的范围，既锁记录又锁间隙。

间隙锁只在 `REPEATABLE READ` 及以上、且是范围/非唯一索引等值查询时明显；`READ COMMITTED` 下大部分间隙锁会关闭。

## 实验一：行锁等待

准备一张表：

```sql
DROP TABLE IF EXISTS lock_demo;
CREATE TABLE lock_demo (id INT PRIMARY KEY, v INT NOT NULL);
INSERT INTO lock_demo VALUES (10, 100), (20, 200), (30, 300);
```

会话 A 锁住 `id=10`，保持事务 5 秒：

```sql
START TRANSACTION;
SELECT id, v FROM lock_demo WHERE id = 10 FOR UPDATE;
SELECT SLEEP(5);
ROLLBACK;
```

会话 B 在 A 持有锁时更新同一行，并把锁等待超时调成 2 秒：

```sql
SET SESSION innodb_lock_wait_timeout = 2;
UPDATE lock_demo SET v = v + 1 WHERE id = 10;
```

关键输出：

```text
-- 会话 A
+----+-----+
| id | v   |
+----+-----+
| 10 | 100 |
+----+-----+

-- 会话 B
ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

B 等了 2 秒，拿不到锁，报 `1205`。`innodb_lock_wait_timeout` 默认是 50 秒：

```text
+--------------------------+-------+
| Variable_name            | Value |
+--------------------------+-------+
| innodb_lock_wait_timeout | 50    |
+--------------------------+-------+
```

行锁等的是**同一行**的排他锁。A 回滚后，B 再执行就能成功。

## 实验二：间隙锁 RR vs RC

在 `REPEATABLE READ` 下，范围查询会锁间隙。会话 A：

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT id, v FROM lock_demo WHERE id BETWEEN 10 AND 20 FOR UPDATE;
SELECT SLEEP(5);
ROLLBACK;
```

会话 B 尝试插入 `id=15`（在 10 和 20 之间）：

```sql
SET SESSION innodb_lock_wait_timeout = 2;
INSERT INTO lock_demo VALUES (15, 150);
```

```text
-- 会话 B
ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

插入被间隙锁挡住，`id=15` 没有插进去。10 和 20 之间本没有记录，但 A 的 next-key lock 锁住了这段间隙。

换成 `READ COMMITTED`：

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
SELECT id, v FROM lock_demo WHERE id BETWEEN 10 AND 20 FOR UPDATE;
SELECT SLEEP(5);
COMMIT;
```

同样的插入：

```sql
SET SESSION innodb_lock_wait_timeout = 2;
INSERT INTO lock_demo VALUES (15, 150);
SELECT id, v FROM lock_demo WHERE id = 15;
```

```text
-- 会话 B
+----+-----+
| id | v   |
+----+-----+
| 15 | 150 |
+----+-----+
```

RC 下间隙锁基本不生效，插入成功。这就是 RC “并发插入冲突更少”的原因，也是它更容易出现幻读的原因：别人可以在你查询的范围内插入新行。

## 死锁：两个事务互相等

准备两张账户行：

```sql
DROP TABLE IF EXISTS deadlock_demo;
CREATE TABLE deadlock_demo (id INT PRIMARY KEY, v INT NOT NULL);
INSERT INTO deadlock_demo VALUES (1, 100), (2, 200);
```

会话 A 先锁 `id=1`，再去锁 `id=2`；会话 B 反过来：

```sql
-- 会话 A
START TRANSACTION;
UPDATE deadlock_demo SET v = v + 1 WHERE id = 1;
SELECT SLEEP(2);
UPDATE deadlock_demo SET v = v + 1 WHERE id = 2;
COMMIT;
```

```sql
-- 会话 B
START TRANSACTION;
UPDATE deadlock_demo SET v = v + 1 WHERE id = 2;
SELECT SLEEP(2);
UPDATE deadlock_demo SET v = v + 1 WHERE id = 1;
COMMIT;
```

```mermaid
flowchart LR
    A["事务 A"] -->|"持有 id=1<br/>等待 id=2"| B["事务 B"]
    B -->|"持有 id=2<br/>等待 id=1"| A
```

结果：

```text
-- 会话 A
SLEEP(2) 返回 0，COMMIT 成功

-- 会话 B
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```

最终数据：A 成功，B 被回滚。

```text
+----+-----+
| id | v   |
+----+-----+
|  1 | 101 |
|  2 | 201 |
+----+-----+
```

两个事务都 `UPDATE` 了一行，但只有 A 的两条更新都提交；B 的第一条更新被回滚，所以最终只增加了 1。**InnoDB 检测到等待环后，会选一个“牺牲者”回滚**，另一个继续。牺牲者不一定是“后开始”的那个，由死锁检测算法决定。

## 读懂死锁日志

`SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK` 段记录了最近一次死锁（节选）：

```text
LATEST DETECTED DEADLOCK
------------------------
*** (1) TRANSACTION:
TRANSACTION 3099, ACTIVE 3 sec starting index read
LOCK WAIT 3 lock struct(s), heap size 1128, 2 row lock(s), undo log entries 1
UPDATE deadlock_demo SET v = v + 1 WHERE id = 2

*** (1) HOLDS THE LOCK(S):
RECORD LOCKS ... index PRIMARY of table `shop`.`deadlock_demo`
lock_mode X locks rec but not gap
 0: len 4; hex 80000001; asc     ;;

*** (1) WAITING FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS ... lock_mode X locks rec but not gap waiting
 0: len 4; hex 80000002; asc     ;;

*** (2) TRANSACTION:
TRANSACTION 3100, ACTIVE 3 sec starting index read
UPDATE deadlock_demo SET v = v + 1 WHERE id = 1

*** (2) HOLDS THE LOCK(S):
RECORD LOCKS ... lock_mode X locks rec but not gap
 0: len 4; hex 80000002; asc     ;;

*** (2) WAITING FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS ... lock_mode X locks rec but not gap waiting
 0: len 4; hex 80000001; asc     ;;

*** WE ROLL BACK TRANSACTION (2)
```

读法：

- `(1)` 持有 `id=1` 的记录锁，等待 `id=2`；
- `(2)` 持有 `id=2`，等待 `id=1`；
- 两个事务形成环，InnoDB 选择回滚事务 `(2)`；
- `hex 80000001` / `80000002` 是主键值的十六进制表示（1 和 2）；
- `lock_mode X locks rec but not gap` 表示排他记录锁，不包含间隙。

日常排查锁问题，先看：

```sql
SELECT ENGINE_TRANSACTION_ID, OBJECT_NAME, INDEX_NAME,
       LOCK_TYPE, LOCK_MODE, LOCK_STATUS, LOCK_DATA
FROM performance_schema.data_locks;
```

它能看到当前持有哪些锁、哪些在等待；`performance_schema.data_lock_waits` 能看到等待关系。

## 死锁的预防与重试

死锁不可能完全消灭，但可以降低概率：

1. **统一加锁顺序**：所有事务都按 `id` 升序更新，A 和 B 都先锁 1 再锁 2，就不会成环。这是最有效的手段。
2. **缩短事务**：锁持有时间越短，冲突窗口越小。
3. **用索引缩小锁范围**：没有索引的 `UPDATE` 会扫全表、锁大量记录和间隙，冲突概率暴增。
4. **不要在事务里等外部事件**：用户输入、HTTP 调用、消息确认，都会拉长持锁时间。
5. **按需加锁**：普通查询不要随手 `FOR UPDATE`；只有“读-判断-写”必须原子的场景才用。
6. **应用层重试**：捕获 `1213`（死锁）和 `1205`（锁等待超时），做退避重试；重试逻辑必须幂等。
7. **监控**：`SHOW ENGINE INNODB STATUS`、`performance_schema`、慢日志；死锁频繁说明加锁顺序或索引设计有问题。

死锁重试示例（伪代码）：

```text
for attempt in 1..3:
    try:
        begin
        update A where id = 1
        update B where id = 2
        commit
        break
    catch Deadlock (1213):
        rollback
        sleep(random_backoff)
```

## 锁与索引

InnoDB 锁的是索引记录。如果 `WHERE` 没有走索引，InnoDB 会扫描全表，并锁住扫描到的所有记录和间隙——相当于锁了整张表。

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

## NOWAIT 与 SKIP LOCKED

MySQL 8.0 支持两种“不想等”的锁行为：

```sql
-- 拿不到锁立刻报错，不等待
SELECT * FROM lock_demo WHERE id = 10 FOR UPDATE NOWAIT;

-- 跳过已被锁定的行，取其他行（适合队列消费）
SELECT * FROM lock_demo WHERE id > 0 ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

- `NOWAIT` 适合“拿不到就返回失败/重试”的场景，避免连接被锁等待占住；
- `SKIP LOCKED` 适合多消费者抢任务队列：每个消费者跳过别人正在处理的行，拿下一行；
- 两者都要配合索引和合理的事务边界，否则可能跳过太多或锁住太多。

实验结束清理：

```sql
DROP TABLE lock_demo, deadlock_demo;
```

## MySQL 方言

- **`FOR SHARE`**：MySQL 8.0 的共享锁写法，替代 `LOCK IN SHARE MODE`。
- **`NOWAIT` / `SKIP LOCKED`**：8.0+；5.7 不支持。
- **`performance_schema.data_locks` / `data_lock_waits`**：8.0+；5.7 用 `information_schema.INNODB_LOCKS` / `INNODB_LOCK_WAITS`（已废弃）。
- **`innodb_lock_wait_timeout`**：默认 50 秒，会话/全局可调；只影响“等锁超时”，不影响死锁检测。
- **`innodb_deadlock_detect`**：默认 ON；关闭后死锁只能靠锁等待超时暴露，极不推荐。
- **间隙锁**：RR 下范围/非唯一索引查询会加；RC 下大部分关闭（外键、唯一性检查除外）。
- **MDL**：`performance_schema.metadata_locks` 查看；长查询会阻塞 DDL。

## 本篇小结

- InnoDB 锁加在索引记录和间隙上，不是抽象的行；普通 `SELECT` 不加锁，当前读才加锁。
- 共享锁 S 与排他锁 X 互斥；意向锁是表级的“预告”；MDL 保护表结构，长查询会阻塞 DDL。
- RR 下范围查询加 next-key lock（记录 + 间隙），阻止范围内插入；RC 下间隙锁基本关闭，插入冲突更少但更容易幻读。
- 死锁是两个事务互相等待成环，InnoDB 会检测并回滚一个牺牲者；应用必须能重试 `1213` 和 `1205`。
- 统一加锁顺序、缩短事务、用好索引，是降低死锁概率的三件套。
- `NOWAIT` 和 `SKIP LOCKED` 让“不想等”和“跳过被锁行”成为显式选择。

下一篇做一次完整的查询优化：[（十二）查询优化实战：EXPLAIN 不说谎](12-query-optimization.md)。
