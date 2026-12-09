# Schema 设计与迁移：把改表当成一次发布

> 本文基于 MySQL 9.7.0。`ALGORITHM=INSTANT` 从 MySQL 8.0 起支持并持续增强；在线 DDL 的具体能力以当前版本为准。
> 系列：SQL 系列（13/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [Schema 是长期契约](#schema-是长期契约)
- [生活比喻：营业中的装修](#生活比喻营业中的装修)
- [主键怎么选](#主键怎么选)
- [范式与反范式](#范式与反范式)
- [shop 库里的两个反范式](#shop-库里的两个反范式)
- [状态、软删除与审计列](#状态软删除与审计列)
- [命名与约束](#命名与约束)
- [迁移要版本化](#迁移要版本化)
- [在线 DDL：三种算法](#在线-ddl三种算法)
- [DDL 也会等锁：MDL](#ddl-也会等锁mdl)
- [Expand-Contract：无停机改表](#expand-contract无停机改表)
- [迁移工具选型](#迁移工具选型)
- [迁移检查清单](#迁移检查清单)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## Schema 是长期契约

代码可以每天发布，Schema 一旦写进生产库，就会活很久：

- 应用、报表、数据仓库、下游服务都会依赖表结构；
- 改字段类型、改主键、删列，往往比改代码难十倍；
- 大表 DDL 可能锁表几分钟，甚至把数据库拖垮。

所以 Schema 设计的目标不是“当下能跑”，而是**在不阻塞业务的前提下演进**。这一篇讲两件事：表怎么设计，改表怎么发布。

## 生活比喻：营业中的装修

数据库迁移像给一家正在营业的餐厅装修：

- **承重墙**（主键、核心字段）不能随便动；
- 想换门面，不能先把门封死再施工，顾客还要进出；
- 正确做法是**先建新门，再引导客流，最后封旧门**——这就是 expand-contract；
- 施工时间要挑低峰，门口要有人疏导（监控锁、控制并发）。

“停机维护”不是不能做，而是大多数业务不愿意付这个代价。在线迁移的核心是：**任何一步都不能让旧代码和新代码同时崩溃。**

## 主键怎么选

主键的选择会跟着表一辈子，还会影响所有二级索引（第九篇讲过，二级索引叶子存主键）。

| 方案 | 优点 | 代价 | 适用 |
|------|------|------|------|
| `BIGINT UNSIGNED AUTO_INCREMENT` | 插入有序、索引紧凑、页分裂少 | 暴露 ID 总量；分布式生成要额外方案 | 大多数业务表 |
| UUID（`BINARY(16)`） | 应用侧可生成、全局唯一 | 随机插入、页分裂、索引变大 | 多写入端、离线生成 |
| 时间有序 UUID（UUIDv7） | 全局唯一 + 近似有序 | 需要应用/库支持 | 分布式 + 有序需求 |
| Snowflake / 号段 | 趋势递增、可包含时间/机器位 | 依赖发号器 | 大规模分布式 |
| 业务字段（手机号/邮箱） | 看起来直观 | 会变更、长、泄露信息 | 不推荐做主键 |

几条原则：

- **主键用无业务含义的代理键**，业务唯一性用 `UNIQUE` 约束保证；
- 分布式系统优先“趋势递增”的 ID（Snowflake、号段、UUIDv7），避免纯随机 UUID 的插入抖动；
- 主键越短越好，因为每个二级索引都要复制一份；
- 不要用 `INT` 省空间：订单、事件表增长快，`INT UNSIGNED` 的 42.9 亿上限并不保险。

UUID 如果一定要用，存 `BINARY(16)` 而不是 `CHAR(36)`：36 字节的字符串主键会让所有二级索引一起变胖。

## 范式与反范式

范式是“避免冗余”的规则：

- **1NF**：字段原子，不把多个值塞进一个字段；
- **2NF**：非主键字段完全依赖主键，不依赖主键的一部分（联合主键场景）；
- **3NF**：非主键字段不依赖其他非主键字段（消除传递依赖）。

范式减少更新异常：同一个事实只存一处，改一次就不会漏。但范式也会带来更多 JOIN，读性能可能下降。

反范式是**有意引入冗余**，换取读性能或历史快照。关键不是“要不要冗余”，而是：

1. 冗余的数据由谁维护？
2. 不一致时以谁为准？
3. 有没有校验/修复机制？

没有一致性方案的反范式，只是给自己埋雷。

## shop 库里的两个反范式

`shop` 库有两个真实的反范式，都是为了业务语义：

### order_items.unit_price：历史价格快照

```sql
SELECT oi.order_id, oi.product_id, oi.unit_price, p.price AS current_price
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
WHERE oi.order_id = 1;
```

`order_items.unit_price` 是**下单时的价格**，`products.price` 是**当前价格**。商品调价后，两者会不同。

这不是冗余错误，而是必须的：

- 订单金额是历史事实，不能随商品调价而变化；
- 如果报表 JOIN 当前价格，历史 GMV 会被“重算”，账对不上；
- 所以订单明细要保存价格、数量、金额的快照。

代价是：商品信息（名称、类目）如果也变化，历史订单展示要决定“显示下单时的名称，还是当前名称”。常见做法是快照关键字段，或者接受展示当前名称。

### orders.total_amount：汇总冗余

`orders.total_amount` 是明细金额的汇总：

```sql
SELECT COUNT(*) AS mismatch
FROM orders o
JOIN (
  SELECT order_id, ROUND(SUM(amount), 2) AS total
  FROM order_items
  GROUP BY order_id
) t ON t.order_id = o.order_id
WHERE o.total_amount <> t.total;
```

```text
+----------+
| mismatch |
+----------+
|        0 |
+----------+
```

它是冗余的：每次都可以从 `order_items` 算出来。保留它的理由：

- 列表页/报表频繁读订单总额，不想每次聚合 90 万行明细；
- 支付、对账、风控需要快速读取订单金额；
- 写入时在同一事务里更新，保证一致性。

代价是：任何明细变更都必须同步更新 `total_amount`。所以需要：

- 写入路径统一（不要让某个脚本只改明细不改总额）；
- 定期跑一致性校验（上面那条 SQL）；
- 对账任务发现不一致时修复并告警。

**反范式的核心不是“少 JOIN”，而是“明确谁维护冗余、怎么校验”。**

## 状态、软删除与审计列

### 状态字段

- 稳定的小集合：`ENUM` 或 `TINYINT` + 应用常量；
- 经常变化的集合：独立字典表/状态机表；
- 状态值不要复用：`3` 以前表示“已取消”，现在改成“已退款”，历史数据就乱了；
- 状态流转要写进文档或状态机，不要只靠应用 if/else。

### 软删除

软删除用 `deleted_at` 标记：

```sql
SELECT * FROM users WHERE deleted_at IS NULL;
```

好处是可恢复、可审计；代价是：

- 所有查询都要带 `deleted_at IS NULL`，漏一处就出 bug；
- 唯一索引变复杂：邮箱删除后还想复用，`UNIQUE(email)` 会冲突；
- 表越来越大，需要归档。

MySQL 没有 PostgreSQL 的部分索引，常见做法是：

- 唯一索引加 `deleted_at`：`UNIQUE (email, deleted_at)`，但同一秒删除多条会冲突；
- 用生成列：`active_email VARCHAR(120) AS (IF(deleted_at IS NULL, email, NULL)) STORED`，再对生成列建唯一索引；
- 或者硬删除 + 归档表，接受不可恢复。

### 审计列

常见审计列：

```sql
created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```

注意：

- `DATETIME` 不带时区，跨时区部署要统一存 UTC 或统一约定时区；
- `ON UPDATE CURRENT_TIMESTAMP` 只在行真的变化时更新；
- 需要“谁改的”就加 `updated_by`，但别把审计塞进核心业务表导致写放大，必要时用审计日志表。

## 命名与约束

一套一致的命名能省很多沟通成本：

| 对象 | 约定 | 示例 |
|------|------|------|
| 表 | 小写 snake_case，复数 | `order_items` |
| 列 | 小写 snake_case | `total_amount` |
| 主键 | `<表名单数>_id` | `order_id` |
| 唯一索引 | `uk_<表>_<列>` | `uk_users_email` |
| 普通索引 | `idx_<表>_<列>` | `idx_orders_user_created` |
| 外键 | `fk_<表>_<引用表>` | `fk_orders_user` |

其他建议：

- 避免保留字做表名/列名（`order`、`group`、`key`），必须用时加反引号；
- 布尔字段用 `is_` / `has_` 前缀，类型用 `TINYINT(1)`；
- 金额字段带 `_amount` / `_price` 后缀，类型 `DECIMAL`；
- 时间字段带 `_at` 后缀，日期带 `_date`；
- 不要用 `data`、`info`、`value` 这种万能列名，语义不清；
- 枚举值写注释或字典表，不要让后来人猜 `status=3` 是什么。

## 迁移要版本化

迁移脚本必须和代码一样进版本库，并且**只增不改**：

```text
migrations/
├── V20261209_01__create_orders.sql
├── V20261209_02__add_orders_status_index.sql
└── V20261215_01__add_users_email.sql
```

一个迁移记录表：

```sql
CREATE TABLE schema_migrations (
  version     VARCHAR(50)  PRIMARY KEY,
  description VARCHAR(200) NOT NULL,
  checksum    CHAR(64)     NOT NULL,
  applied_at  DATETIME     NOT NULL,
  execution_ms INT         NOT NULL,
  success     TINYINT(1)   NOT NULL
);
```

规则：

- **已应用的迁移不要再改**：校验和会变，环境之间会漂移；
- **一个迁移只做一件事**：出问题好定位，回滚/重跑简单；
- **迁移脚本要能在空库和生产库上都跑通**：空库验证结构，生产库验证兼容性；
- **迁移用户和应用用户分开**：应用用户只给 DML 权限，迁移用户才有 DDL 权限；
- **回滚不是“撤销脚本”**：生产回滚通常用一个新的前向迁移（forward fix），而不是执行 down；
- **迁移前备份**：至少确认备份可用，尤其是删列/改类型。

## 在线 DDL：三种算法

MySQL 的 `ALTER TABLE` 可以指定算法和锁：

```sql
ALTER TABLE t
  ADD COLUMN c INT,
  ALGORITHM=INSTANT,  -- INSTANT / INPLACE / COPY
  LOCK=NONE;          -- NONE / SHARED / EXCLUSIVE
```

- `INSTANT`：只改元数据，几乎瞬间完成；
- `INPLACE`：重建/修改表或索引，但尽量不拷贝整表，允许并发 DML（配合 `LOCK=NONE`）；
- `COPY`：创建新表、逐行拷贝、重建索引，最慢，通常阻塞写入。

准备一张 30 万行的表：

```sql
SET SESSION cte_max_recursion_depth = 400000;
DROP TABLE IF EXISTS ddl_demo;
CREATE TABLE ddl_demo (id INT PRIMARY KEY, payload VARCHAR(20) NOT NULL);
INSERT INTO ddl_demo
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 300000)
SELECT n, CONCAT('row-', n) FROM seq;
ANALYZE TABLE ddl_demo;
```

### INSTANT 加列

```sql
ALTER TABLE ddl_demo ADD COLUMN note VARCHAR(20) NULL, ALGORITHM=INSTANT;
```

```text
Query OK, 0 rows affected (0.08 sec)
```

30 万行的表，0.08 秒完成。表结构里已经有新列：

```text
CREATE TABLE `ddl_demo` (
  `id` int NOT NULL,
  `payload` varchar(20) NOT NULL,
  `note` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```

`INSTANT` 的代价是：新列的默认值/位置有约束，不是所有 `ALTER` 都能用。比如改字段类型：

```sql
ALTER TABLE ddl_demo MODIFY COLUMN payload VARCHAR(80) NOT NULL, ALGORITHM=INSTANT;
```

```text
ERROR 1846 (0A000): ALGORITHM=INSTANT is not supported.
Reason: Need to rebuild the table to change column type. Try ALGORITHM=COPY/INPLACE.
```

MySQL 会直接告诉你原因和可用的算法，这比“猜它锁不锁表”强。

### INPLACE 加索引

```sql
ALTER TABLE ddl_demo ADD INDEX idx_payload (payload), ALGORITHM=INPLACE, LOCK=NONE;
```

```text
Query OK, 0 rows affected (0.95 sec)
```

30 万行加索引约 1 秒，`LOCK=NONE` 允许并发读写。索引建好后（`SHOW INDEX` 节选）：

```text
+----------+------------+-------------+--------------+-------------+-----------+-------------+
| Table    | Non_unique | Key_name    | Seq_in_index | Column_name | Cardinality | Index_type  |
+----------+------------+-------------+--------------+-------------+-----------+-------------+
| ddl_demo |          0 | PRIMARY     |            1 | id          |      299466 | BTREE       |
| ddl_demo |          1 | idx_payload |            1 | payload     |      299660 | BTREE       |
+----------+------------+-------------+--------------+-------------+-----------+-------------+
```

### COPY 改类型

```sql
ALTER TABLE ddl_demo MODIFY COLUMN payload VARCHAR(40) NOT NULL, ALGORITHM=COPY;
```

```text
Query OK, 300000 rows affected (1.03 sec)
Records: 300000  Duplicates: 0  Warnings: 0
```

30 万行拷贝约 1 秒。线上千万行、带多个索引的表，COPY 可能是几分钟到几十分钟，期间写入会被阻塞。

### INSTANT 删列

```sql
ALTER TABLE ddl_demo DROP COLUMN note, ALGORITHM=INSTANT;
```

```text
Query OK, 0 rows affected (0.09 sec)
```

删列也能 INSTANT。但注意：INSTANT 删列后，底层数据文件不会立刻回收空间，后续插入可能复用；需要 `OPTIMIZE TABLE`/重建才能彻底整理。

选择顺序：

1. 能 `INSTANT` 就 `INSTANT`；
2. 不能就 `INPLACE + LOCK=NONE`；
3. 只能 `COPY` 时，评估锁表时间，必要时用 `pt-online-schema-change` / `gh-ost`。

## DDL 也会等锁：MDL

DDL 不只要改数据字典，还要拿**元数据锁（MDL）**。一个长查询会持有 MDL 共享锁，`ALTER TABLE` 要等它释放：

会话 A 开着事务查表：

```sql
START TRANSACTION;
SELECT COUNT(*) FROM ddl_demo;
SELECT SLEEP(5);
COMMIT;
```

会话 B 执行 DDL，并把锁等待超时调到 2 秒：

```sql
SET SESSION lock_wait_timeout = 2;
ALTER TABLE ddl_demo ADD COLUMN tmp_mdl INT;
```

```text
ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

DDL 等了 2 秒没拿到 MDL，超时失败。更危险的是**等待队列**：DDL 在等长查询，后面的查询又排在 DDL 后面，整张表像被冻结。排查：

```sql
SELECT * FROM performance_schema.metadata_locks;
SELECT * FROM performance_schema.processlist WHERE command <> 'Sleep';
```

迁移建议：

- 在低峰执行 DDL；
- 设置较短的 `lock_wait_timeout`，拿不到锁就失败重试，不要无限等；
- 迁移前 kill 掉长事务/长查询；
- 监控 `Waiting for table metadata lock` 状态。

## Expand-Contract：无停机改表

直接改列/改类型会锁表、破坏旧代码。更稳的方式是 expand-contract：

1. **Expand**：加新列/新表，旧代码不受影响；
2. **Backfill**：分批回填数据；
3. **Dual write**：新代码同时写新旧两处；
4. **Switch**：读切到新列；
5. **Contract**：确认旧代码下线后，删除旧列。

用 `profile_demo` 演示“给用户加邮箱并最终设为非空唯一”：

```sql
SET SESSION cte_max_recursion_depth = 20000;
CREATE TABLE profile_demo (id INT PRIMARY KEY, name VARCHAR(20) NOT NULL);
INSERT INTO profile_demo
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 10000)
SELECT n, CONCAT('user-', n) FROM seq;

-- Expand：先加可空列，INSTANT
ALTER TABLE profile_demo ADD COLUMN email VARCHAR(120) NULL, ALGORITHM=INSTANT;
```

先回填一批：

```sql
UPDATE profile_demo
SET email = CONCAT('user', id, '@example.com')
WHERE email IS NULL
ORDER BY id
LIMIT 2000;

SELECT COUNT(*) AS total, COUNT(email) AS filled FROM profile_demo;
```

```text
+-------+--------+
| total | filled |
+-------+--------+
| 10000 |   2000 |
+-------+--------+
```

继续分批，直到全部回填：

```sql
UPDATE profile_demo
SET email = CONCAT('user', id, '@example.com')
WHERE email IS NULL;

SELECT ROW_COUNT() AS backfilled_last_batch;
SELECT COUNT(*) AS total, COUNT(email) AS filled FROM profile_demo;
```

```text
+-----------------------+
| backfilled_last_batch |
+-----------------------+
|                  8000 |
+-----------------------+

+-------+--------+
| total | filled |
+-------+--------+
| 10000 |  10000 |
+-------+--------+
```

确认没有 NULL 后，收紧约束：

```sql
ALTER TABLE profile_demo MODIFY COLUMN email VARCHAR(120) NOT NULL;
ALTER TABLE profile_demo ADD UNIQUE INDEX uk_profile_email (email), ALGORITHM=INPLACE, LOCK=NONE;
```

```text
Query OK, 0 rows affected (0.30 sec)
Query OK, 0 rows affected (0.14 sec)
```

最终结构：

```text
CREATE TABLE `profile_demo` (
  `id` int NOT NULL,
  `name` varchar(20) NOT NULL,
  `email` varchar(120) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_profile_email` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```

真实发布顺序比 SQL 更复杂：

1. 先发“能读旧结构、也能写新列”的代码；
2. 迁移加列（可空）；
3. 后台任务分批回填；
4. 代码双写，读开始切新列；
5. 确认旧列没人读后，停止写旧列；
6. 最后删除旧列（或保留一段时间）。

改列名、改类型都可以套这个流程：**加新列 → 双写 → 回填 → 切读 → 删旧列**。不要在高峰直接 `MODIFY` 千万行的大表。

## 迁移工具选型

| 工具 | 语言/生态 | 特点 | 适合 |
|------|-----------|------|------|
| Alembic | Python / SQLAlchemy | 自动生成 + 手写，revision 链，可降级 | Python 项目 |
| Flyway | Java，SQL 为主 | 版本化 SQL、校验和、`migrate/info/validate` | 多语言、SQL 优先 |
| Liquibase | Java，XML/YAML/SQL | changelog、回滚标签、数据库无关 | 企业多数据库 |
| goose | Go | SQL/Go 迁移，轻量，up/down | Go 项目 |
| Django migrations | Python / Django | ORM 自动生成，生态完整 | Django 项目 |
| Rails migrations | Ruby / Rails | 约定优于配置，生态成熟 | Rails 项目 |

共同点：

- 迁移表记录版本、校验和、执行时间；
- 迁移按版本顺序执行，已应用的不再改；
- 支持空库初始化；
- 失败要能定位到具体版本；
- 生产环境一般禁用自动回滚，用前向修复。

Alembic 迁移示例：

```python
"""add users.email

Revision ID: 20261209_01
Revises: 20261201_03
"""
from alembic import op
import sqlalchemy as sa

def upgrade():
    op.add_column("users", sa.Column("email", sa.String(120), nullable=True))
    op.create_index("uk_users_email", "users", ["email"], unique=True)

def downgrade():
    op.drop_index("uk_users_email", table_name="users")
    op.drop_column("users", "email")
```

自动生成的迁移**必须人工 review**：Alembic 可能漏掉类型变化、索引、数据回填；`downgrade` 也不一定安全。线上执行前用 `--sql` 输出 SQL 或 `--dry-run` 检查。

## 迁移检查清单

发布前逐条确认：

- [ ] 新结构对旧代码向后兼容吗？
- [ ] 用的是 `INSTANT` / `INPLACE + LOCK=NONE` 吗？必须 `COPY` 时评估过锁表时间吗？
- [ ] 大表回填是分批、可暂停、可重试的吗？
- [ ] 有没有长事务/长查询会挡住 MDL？
- [ ] 应用发布顺序和迁移顺序一致吗？
- [ ] 回滚方案是什么？前向修复还是备份恢复？
- [ ] 从库延迟能接受吗？大事务会不会拖慢复制？
- [ ] 迁移用户权限最小化了吗？
- [ ] 备份可用吗？演练过恢复吗？
- [ ] 监控能看到锁等待、复制延迟、错误日志吗？

实验结束清理：

```sql
DROP TABLE ddl_demo, profile_demo;
```

## MySQL 方言

- **`ALGORITHM=INSTANT`**：8.0+，加/删列、改默认值等元数据操作可用；限制随版本变化，失败时 MySQL 会给出原因。
- **`LOCK=NONE`**：在线 DDL 允许并发读写；不是所有操作都支持，需配合 `ALGORITHM=INPLACE`。
- **`lock_wait_timeout`**：MDL 等待超时；和 `innodb_lock_wait_timeout`（行锁）不是一回事。
- **`performance_schema.metadata_locks`**：8.0+ 查看 MDL；老版本用 `SHOW PROCESSLIST` 看 `Waiting for table metadata lock`。
- **没有部分索引**：软删除唯一约束要用生成列或复合唯一键。
- **`pt-online-schema-change` / `gh-ost`**：MySQL 生态的在线改表工具，分别基于触发器和 binlog；使用前评估触发器、外键、复制格式、磁盘空间。
- **`OPTIMIZE TABLE`**：回收 INSTANT 删除列留下的空间，可能重建表，线上慎用。

## 本篇小结

- Schema 是长期契约；主键用紧凑、趋势递增的代理键，业务唯一性用 `UNIQUE`。
- 范式减少冗余，反范式换取读性能/历史快照；冗余必须有维护者和一致性校验。
- 订单明细保存历史价格、订单保存汇总金额，都是有意反范式；关键是知道谁维护、怎么校验。
- 迁移要版本化、只增不改、一个迁移一件事；应用用户和迁移用户分开。
- 在线 DDL 优先 `INSTANT`，其次 `INPLACE + LOCK=NONE`，最后才 `COPY`；COPY 前评估锁表时间。
- DDL 会等 MDL；长查询会阻塞迁移，迁移前清理长事务、设置锁等待超时。
- 大表改结构用 expand-contract：加新列 → 回填 → 双写 → 切读 → 删旧列。

下一篇从数据库走到应用：[（十四）应用层使用 MySQL：连接池、事务边界与参数化](14-application-layer.md)。
