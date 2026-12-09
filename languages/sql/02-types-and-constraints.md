# 数据类型与约束：字段选型是第一笔技术债

> 本文基于 MySQL 9.7.0。`CHECK` 约束从 MySQL 8.0.16 起真正生效；`utf8mb4_0900_ai_ci` 从 8.0 起是默认排序规则。
> 系列：SQL 系列（2/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [为什么字段选型是第一笔技术债](#为什么字段选型是第一笔技术债)
- [生活比喻：仓库货架](#生活比喻仓库货架)
- [数值类型：精确与近似](#数值类型精确与近似)
- [字符串与字符集](#字符串与字符集)
- [时间类型：DATETIME 与 TIMESTAMP](#时间类型datetime-与-timestamp)
- [ENUM 与 JSON](#enum-与-json)
- [约束：把规则写进表结构](#约束把规则写进表结构)
- [NULL：三值逻辑](#null三值逻辑)
- [实战：审计 orders 表](#实战审计-orders-表)
- [MySQL 方言](#mysql-方言)
- [本篇小结](#本篇小结)

## 为什么字段选型是第一笔技术债

建表时写下 `price FLOAT`、`phone INT`、`status TEXT`，当下都能跑。问题在半年后：

- 金额对账差 0.01 元，查三天才发现是浮点误差；
- 手机号开头的 0 被 `INT` 吃掉，或者 11 位号码超过 `INT` 范围；
- 状态字段里同时出现 `paid`、`PAID`、`Paid`（带尾随空格），每个查询都要 `LOWER(TRIM(...))`；
- 想把 `VARCHAR(20)` 改成 `VARCHAR(100)`，1000 万行的表要锁表几分钟。

字段选型是**第一笔技术债**：写下去容易，改起来要动数据、动索引、动应用代码。这一篇把常见的类型和约束拆开，最后审计一遍 `shop` 的 `orders` 表。

## 生活比喻：仓库货架

把表想成一排仓库货架：

| 类型 | 货架 | 特点 |
|------|------|------|
| `INT` / `BIGINT` | 固定尺寸的格子 | 占固定空间，取放快 |
| `DECIMAL` | 带厘克的收银托盘 | 精确到分，金额专用 |
| `FLOAT` / `DOUBLE` | 带刻度的秤 | 近似值，快但不精确 |
| `CHAR` | 固定长度的盒子 | 不够长会补空格 |
| `VARCHAR` | 可伸缩的隔板 | 按实际长度占空间 |
| `TEXT` | 仓库外的临时堆场 | 主货架只放指针，读取慢 |
| `DATETIME` | 墙上的本地时钟 | 不随时区变化 |
| `TIMESTAMP` | UTC 原子钟 | 按会话时区换算，有 2038 上限 |
| `ENUM` | 贴好标签的固定格子 | 只能放标签里的值 |
| 外键 | 两排货架焊在一起 | 一边动了，另一边不能乱 |

选型就是给每种数据找到合适的货架。下面按类别看。

## 数值类型：精确与近似

MySQL 的整数类型：

| 类型 | 存储 | 有符号范围 | 无符号范围 |
|------|------|-----------|-----------|
| `TINYINT` | 1 字节 | -128 ～ 127 | 0 ～ 255 |
| `SMALLINT` | 2 字节 | -32768 ～ 32767 | 0 ～ 65535 |
| `MEDIUMINT` | 3 字节 | -8388608 ～ 8388607 | 0 ～ 16777215 |
| `INT` | 4 字节 | -2147483648 ～ 2147483647 | 0 ～ 4294967295 |
| `BIGINT` | 8 字节 | -2^63 ～ 2^63-1 | 0 ～ 2^64-1 |

几个选择建议：

- **主键用 `BIGINT UNSIGNED`**。`INT UNSIGNED` 上限 42.9 亿，看起来够，但订单、日志、事件表增长快，提前用 BIGINT 比以后改主键便宜得多。
- **布尔值用 `TINYINT(1)` 或 `ENUM('Y','N')`**，别用字符串。`TINYINT(1)` 的 `(1)` 只是显示宽度，MySQL 8.0.17 起已废弃，不影响存储。
- **状态、类型用 `TINYINT` 或 `ENUM`**，别用 `VARCHAR(20)` 存 `completed` 这种固定值。

小数分两种：

- `DECIMAL(p, s)`：定点数，精确。`p` 是总位数，`s` 是小数位。金额用 `DECIMAL(12,2)`、价格用 `DECIMAL(10,2)`。
- `FLOAT` / `DOUBLE`：浮点数，近似。`FLOAT` 约 7 位有效数字，`DOUBLE` 约 15 位。

浮点误差不是 MySQL 的 bug，是 IEEE 754 的二进制表示决定的。看实验：

```sql
SELECT 0.1 + 0.2 AS decimal_literal,
       CAST(0.1 AS DOUBLE) + CAST(0.2 AS DOUBLE) AS double_sum,
       (CAST(0.1 AS DOUBLE) + CAST(0.2 AS DOUBLE)) = 0.3 AS double_eq;
```

```text
+-----------------+---------------------+-----------+
| decimal_literal | double_sum          | double_eq |
+-----------------+---------------------+-----------+
|             0.3 | 0.30000000000000004 |         0 |
+-----------------+---------------------+-----------+
```

十进制字面量 `0.1 + 0.2` 得到精确的 `0.3`；转成 `DOUBLE` 后得到 `0.30000000000000004`，和 `0.3` 比较结果是 `0`（false）。

把同样的数放进三种类型的列里求和：

```sql
CREATE TEMPORARY TABLE money_demo (
  id INT PRIMARY KEY,
  d  DECIMAL(12,2),
  f  FLOAT,
  db DOUBLE
);
INSERT INTO money_demo VALUES
  (1, 0.10, 0.10, 0.10),
  (2, 0.20, 0.20, 0.20),
  (3, 0.30, 0.30, 0.30);
SELECT SUM(d) AS dec_sum, SUM(f) AS float_sum, SUM(db) AS double_sum FROM money_demo;
SELECT SUM(d) = 0.60 AS dec_eq, SUM(f) = 0.6 AS float_eq, SUM(db) = 0.6 AS double_eq FROM money_demo;
```

```text
+---------+--------------------+--------------------+
| dec_sum | float_sum          | double_sum         |
+---------+--------------------+--------------------+
|    0.60 | 0.6000000163912773 | 0.6000000000000001 |
+---------+--------------------+--------------------+

+--------+----------+-----------+
| dec_eq | float_eq | double_eq |
+--------+----------+-----------+
|      1 |        0 |         0 |
+--------+----------+-----------+
```

`DECIMAL` 求和精确等于 `0.60`；`FLOAT` 和 `DOUBLE` 都不等于 `0.6`。所以：

- **钱、库存、积分、任何需要精确相等比较的量，一律 `DECIMAL`**；
- `DOUBLE` 只用于科学计算、统计近似值、坐标等不要求精确相等的场景；
- 不要用 `FLOAT` 存金额，也不要在应用层用 `double` 接 `DECIMAL` 后再做相等判断。

`DECIMAL(12,2)` 的最大值是 `9999999999.99`（10 位整数 + 2 位小数）。选精度时按业务上限留余量，但也不要盲目 `DECIMAL(65,30)`——索引和计算都会变大。

## 字符串与字符集

### CHAR、VARCHAR、TEXT

| 类型 | 长度 | 存储 | 适用 |
|------|------|------|------|
| `CHAR(n)` | 固定 n 个字符 | 固定长度，不足补空格 | 国家代码、MD5、固定长度编码 |
| `VARCHAR(n)` | 最多 n 个字符 | 变长，额外 1～2 字节长度 | 用户名、邮箱、标题 |
| `TEXT` | 最多 65535 字节 | 行外存储，主行放指针 | 文章正文、日志、JSON 大文本 |

关键点：

- `VARCHAR(50)` 的 50 是**字符数**，不是字节数。`utf8mb4` 下每个字符最多 4 字节，所以索引长度要按字节算。
- InnoDB 的索引键长度上限是 **3072 字节**（`DYNAMIC` / `COMPRESSED` 行格式）。`utf8mb4` 下，`VARCHAR(768)` 是能完整建索引的上限；更长的列只能建前缀索引，比如 `INDEX (url(200))`。
- `TEXT` 不能直接建完整索引，只能前缀索引；它和主行分开存储，查询时可能多一次 IO。**经常出现在 `WHERE` / `ORDER BY` 里的字段，不要用 `TEXT`。**
- `CHAR` 适合长度固定的值。MySQL 在读取 `CHAR` 时会去掉尾部空格，比较时也按去除后的值处理；这和 `VARCHAR` 的行为不同。

### utf8mb4 与排序规则

MySQL 里常看到 `utf8`、`utf8mb3`、`utf8mb4`：

- `utf8mb3` 是旧的三字节 UTF-8，存不了 emoji 和部分生僻字；
- `utf8mb4` 是完整的四字节 UTF-8，**新表一律用它**；
- `utf8` 在 MySQL 8.0 里是 `utf8mb3` 的别名，不要再使用。

排序规则（collation）决定字符串怎么比较、怎么排序。默认的 `utf8mb4_0900_ai_ci`：

- `ai` = accent-insensitive，`é` 和 `e` 视为相同；
- `ci` = case-insensitive，`Alice` 和 `alice` 视为相同；
- `0900` 是 Unicode 9.0 的排序规则。

```sql
SELECT 'Alice' = 'alice' AS ci_eq,
       BINARY 'Alice' = 'alice' AS bin_eq;
```

```text
+-------+--------+
| ci_eq | bin_eq |
+-------+--------+
|     1 |      0 |
+-------+--------+
```

默认排序规则下大小写不敏感；加 `BINARY` 后按字节比较，结果不同。需要严格区分大小写时，可以用 `utf8mb4_0900_as_cs` 或 `utf8mb4_bin`，但要注意索引和查询的一致性。

### 一个真实的字符集坑

表是 `utf8mb4`，不代表连接也是 `utf8mb4`。Docker 里的 `mysql` 客户端受 locale 影响，默认可能是 `latin1`：

```sql
SELECT @@character_set_client AS client,
       @@character_set_connection AS conn,
       @@character_set_results AS results;
```

```text
+--------+--------+---------+
| client | conn   | results |
+--------+--------+---------+
| latin1 | latin1 | latin1  |
+--------+--------+---------+
```

在这个连接里插入一个 emoji：

```sql
CREATE TEMPORARY TABLE emoji_demo (s VARCHAR(10) CHARACTER SET utf8mb4);
INSERT INTO emoji_demo VALUES ('😀');
SELECT s, HEX(s) AS hex_value, CHAR_LENGTH(s) AS chars, LENGTH(s) AS bytes
FROM emoji_demo;
```

```text
+------+--------------------+-------+-------+
| s    | hex_value          | chars | bytes |
+------+--------------------+-------+-------+
| 😀 | C3B0C5B8CB9CE282AC |     4 |     9 |
+------+--------------------+-------+-------+
```

一个 emoji 变成 4 个字符、9 个字节。正确的 UTF-8 编码应该是 `F09F9880`，1 个字符、4 个字节。原因是客户端用 `latin1` 解释应用发来的 UTF-8 字节，再转成 `utf8mb4` 存进去，发生了**双重编码**。

修复方式是在连接上声明字符集：

```sql
SET NAMES utf8mb4;
```

```text
+---------+---------+---------+
| client  | conn    | results |
+---------+---------+---------+
| utf8mb4 | utf8mb4 | utf8mb4 |
+---------+---------+---------+

+------+-----------+-------+-------+
| s    | hex_value | chars | bytes |
+------+-----------+-------+-------+
| 😀 | F09F9880  |     1 |     4 |
+------+-----------+-------+-------+
```

工程上要做三件事：

1. 建库建表统一 `utf8mb4`；
2. 连接串统一 `charset=utf8mb4`（MySQL 驱动一般有 `characterEncoding` / `charset` 参数）；
3. 初始化脚本前加 `SET NAMES utf8mb4`，或者客户端启动加 `--default-character-set=utf8mb4`。

排查时用 `HEX()` 看真实字节，不要只看终端显示——终端可能把错误的字节“显示对了”。

## 时间类型：DATETIME 与 TIMESTAMP

| 类型 | 范围 | 时区 | 存储 |
|------|------|------|------|
| `DATE` | 1000-01-01 ～ 9999-12-31 | 无 | 3 字节 |
| `DATETIME` | 1000-01-01 00:00:00 ～ 9999-12-31 23:59:59 | 无 | 5 字节 + 小数秒 |
| `TIMESTAMP` | 1970-01-01 00:00:01 UTC ～ 2038-01-19 03:14:07 UTC | 有，按会话时区换算 | 4 字节 |
| `TIME` | -838:59:59 ～ 838:59:59 | 无 | 3 字节 |
| `YEAR` | 1901 ～ 2155 | 无 | 1 字节 |

`TIMESTAMP` 的 2038 上限不是传闻，插进去就报错：

```sql
CREATE TEMPORARY TABLE ts_demo (ts TIMESTAMP NULL);
INSERT INTO ts_demo VALUES ('2038-01-19 03:14:07');
SELECT ts FROM ts_demo;
INSERT INTO ts_demo VALUES ('2038-01-19 03:14:08');
```

```text
+---------------------+
| ts                  |
+---------------------+
| 2038-01-19 03:14:07 |
+---------------------+

ERROR 1292 (22007): Incorrect datetime value: '2038-01-19 03:14:08' for column 'ts' at row 1
```

两条路怎么选：

- **业务时间用 `DATETIME`**：订单创建时间、支付时间、生日、账期。它不随时区变化，存什么读什么，范围到 9999 年。
- **审计/系统时间可以用 `TIMESTAMP`**：`created_at`、`updated_at` 这类由数据库维护的时间，`TIMESTAMP` 会自动转 UTC 存储，跨时区部署时更省心。
- 如果业务是跨时区的，建议**统一存 UTC，展示时在应用层转换**，不要依赖数据库会话时区。

本系列的 `shop` 用 `DATETIME` 存业务时间，所有输出都按 UTC 解释，避免时区干扰。需要毫秒/微秒时用 `DATETIME(3)` / `DATETIME(6)`，默认精度是秒。

## ENUM 与 JSON

### ENUM

`ENUM` 把固定集合存成 1～2 个字节的整数，比 `VARCHAR` 省空间，还能在数据库层限制取值：

```sql
status ENUM('pending','paid','shipped','completed','cancelled','refunded')
```

它有一个容易踩的点：**排序按定义顺序，不按字母顺序**。

```sql
SELECT status, COUNT(*) AS cnt
FROM orders
GROUP BY status
ORDER BY status;
```

```text
+-----------+--------+
| status    | cnt    |
+-----------+--------+
| pending   |  11915 |
| paid      |  23807 |
| shipped   |  30061 |
| completed | 210154 |
| cancelled |  15032 |
| refunded  |   9031 |
+-----------+--------+
```

顺序是 `pending → paid → shipped → completed → cancelled → refunded`，和 `ENUM` 的定义一致。想按业务阶段展示时这很方便；想按字母排序时反而要显式 `ORDER BY CAST(status AS CHAR)`。

`ENUM` 的代价：

- 新增/删除枚举值要 `ALTER TABLE`，应用和数据库要一起发版；
- 值本身是整数，跨系统传输时要映射成字符串；
- 不适合经常变化的集合（比如标签、渠道）。

稳定的小集合（订单状态、性别、布尔）适合 `ENUM`；经常变的用 `TINYINT` + 字典表，或者独立的关联表。

### JSON

MySQL 5.7 起有 `JSON` 类型，8.0 增强了对 JSON 的索引和函数支持。适合存结构不固定的扩展字段，比如商品属性、日志上下文：

```sql
SELECT JSON_EXTRACT('{"color":"black","size":42}', '$.color') AS color;
```

但不要把 JSON 当成“不用设计表结构”的借口：

- 经常出现在 `WHERE`、`JOIN`、`ORDER BY` 里的字段，应该拆成普通列；
- 想给 JSON 字段建索引，MySQL 8.0 要用**生成列 + 索引**，不能直接对 JSON 建 B+Tree；
- JSON 没有强 schema，校验要靠应用层或 `CHECK (JSON_SCHEMA_VALID(...))`。

一句话：**JSON 适合“读多写少、结构灵活”的附属信息，不适合当核心业务字段。**

## 约束：把规则写进表结构

约束是数据库层的“护栏”。应用会漏，数据库不会。

### PRIMARY KEY

主键 = 唯一 + 非空。InnoDB 用主键组织**聚簇索引**，行数据就挂在主键 B+Tree 的叶子节点上（第九篇展开）。所以主键的选择直接影响插入和查询性能。

- 自增整数主键：插入有序，页分裂少，二级索引小；
- UUID 主键：随机插入，页分裂多，但分布式生成方便；用 `BINARY(16)` 存比 `CHAR(36)` 省空间；
- 业务主键（手机号、身份证）：可能变更、可能很长，一般不推荐。

`AUTO_INCREMENT` 只是 MySQL 的便利，不是业务语义。别依赖“ID 连续”做业务判断——删除、回滚、批量插入都会留下空洞。

### UNIQUE

唯一约束保证列值不重复，但**允许 NULL**，而且多行 NULL 不算重复：

```sql
CREATE TEMPORARY TABLE unique_demo (email VARCHAR(100) UNIQUE);
INSERT INTO unique_demo VALUES (NULL), (NULL), ('a@example.com');
SELECT COUNT(*) AS total, COUNT(email) AS non_null FROM unique_demo;
```

```text
+-------+----------+
| total | non_null |
+-------+----------+
|     3 |        1 |
+-------+----------+
```

两行 NULL 都插进去了。如果业务要求“要么填、要么唯一”，应该加 `NOT NULL`；如果允许“未填”，这个行为正好合适。

### NOT NULL 与 DEFAULT

- 能 `NOT NULL` 就 `NOT NULL`。`NULL` 会让三值逻辑、索引统计、应用判空都变复杂。
- `DEFAULT` 只在**省略该列**时生效；显式写 `NULL` 不会被默认值替换。
- `NOT NULL DEFAULT 0` 常见于计数、金额；`NOT NULL DEFAULT CURRENT_TIMESTAMP` 常见于创建时间。

### CHECK

MySQL 8.0.16 起真正执行 `CHECK`：

```sql
CREATE TEMPORARY TABLE check_demo (
  id INT PRIMARY KEY,
  price DECIMAL(10,2) CHECK (price >= 0)
);
INSERT INTO check_demo VALUES (1, -1);
```

```text
ERROR 3819 (HY000): Check constraint 'check_demo_chk_1' is violated.
```

`CHECK` 适合简单的域约束：价格非负、数量大于 0、状态在允许集合内。复杂业务规则还是放应用层，数据库约束保持简单、稳定。

### FOREIGN KEY

外键保证引用完整性。`orders.user_id` 指向 `users.user_id`，删除还有订单的用户会失败：

```sql
DELETE FROM users WHERE user_id = 1;
```

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails
(`shop`.`orders`, CONSTRAINT `fk_orders_user` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`))
```

外键的好处：

- 数据库层保证不会出现“孤儿订单”；
- `ON DELETE CASCADE` / `ON UPDATE CASCADE` 能自动处理关联数据；
- 表关系写在 DDL 里，新人看结构就能懂。

外键的代价：

- 插入/删除要检查父表，增加锁和 IO；
- 分库分表后跨库外键无法维护；
- 大表加外键、改外键可能锁表；
- 高并发写入时，父表的热点行可能成为瓶颈。

所以互联网公司常见两种做法：**核心强一致业务保留外键**，**高并发、准备分片的业务在应用层保证引用完整性**。本系列保留外键，是为了让实验能真实报错；生产怎么选，要看一致性要求和规模。

## NULL：三值逻辑

SQL 的布尔值有三种：`TRUE`、`FALSE`、`UNKNOWN`。`NULL` 参与比较时，结果通常是 `UNKNOWN`，而 `WHERE` 只保留结果为 `TRUE` 的行。

```sql
CREATE TEMPORARY TABLE null_demo (id INT PRIMARY KEY, v INT NULL);
INSERT INTO null_demo VALUES (1, 10), (2, NULL), (3, 20), (4, 30);

SELECT COUNT(*) AS rows_cnt, COUNT(v) AS non_null, SUM(v) AS sum_v, AVG(v) AS avg_v
FROM null_demo;
```

```text
+----------+----------+-------+---------+
| rows_cnt | non_null | sum_v | avg_v   |
+----------+----------+-------+---------+
|        4 |        3 |    60 | 20.0000 |
+----------+----------+-------+---------+
```

`COUNT(*)` 数行数，4；`COUNT(v)` 跳过 NULL，3；`SUM` / `AVG` 也跳过 NULL，所以 `AVG = 60 / 3 = 20`，不是 `60 / 4 = 15`。

几个经典陷阱：

```sql
SELECT COUNT(*) AS eq_null FROM null_demo WHERE v = NULL;
SELECT COUNT(*) AS is_null FROM null_demo WHERE v IS NULL;
SELECT COUNT(*) AS not_in_10_20 FROM null_demo WHERE v NOT IN (10, 20);
SELECT COUNT(*) AS not_in_10_null FROM null_demo WHERE v NOT IN (10, NULL);
```

```text
+---------+
| eq_null |
+---------+
|       0 |
+---------+

+---------+
| is_null |
+---------+
|       1 |
+---------+

+--------------+
| not_in_10_20 |
+--------------+
|            1 |
+--------------+

+----------------+
| not_in_10_null |
+----------------+
|              0 |
+----------------+
```

- `v = NULL` 永远不成立，要用 `v IS NULL`；
- `v NOT IN (10, 20)` 能选出 `v = 30` 的 1 行；
- `v NOT IN (10, NULL)` 一行都选不出来：对 `v = 30`，表达式变成 `30 <> 10 AND 30 <> NULL`，后半段是 `UNKNOWN`，整体不是 `TRUE`。

这不是 MySQL 的怪癖，是 SQL 三值逻辑的标准行为。避免方式：

- 设计上尽量 `NOT NULL`；
- 查询时先过滤 `IS NOT NULL`，或者用 `NOT EXISTS`；
- 应用层不要用 `null` 表示“空字符串”或“0”，语义要分清。

## 实战：审计 orders 表

```sql
DESCRIBE orders;
```

```text
+--------------+---------------------------------------------------------------------+------+-----+---------+----------------+
| Field        | Type                                                                | Null | Key | Default | Extra          |
+--------------+---------------------------------------------------------------------+------+-----+---------+----------------+
| order_id     | bigint unsigned                                                     | NO   | PRI | NULL    | auto_increment |
| user_id      | bigint unsigned                                                     | NO   | MUL | NULL    |                |
| status       | enum('pending','paid','shipped','completed','cancelled','refunded') | NO   | MUL | NULL    |                |
| total_amount | decimal(12,2)                                                       | NO   |     | 0.00    |                |
| created_at   | datetime                                                            | NO   |     | NULL    |                |
| paid_at      | datetime                                                            | YES  |     | NULL    |                |
+--------------+---------------------------------------------------------------------+------+-----+---------+----------------+
```

逐列看：

| 列 | 选型 | 理由 |
|----|------|------|
| `order_id` | `BIGINT UNSIGNED` 自增 | 容量大，插入有序，聚簇索引友好 |
| `user_id` | `BIGINT UNSIGNED NOT NULL` + 外键 | 与用户表主键类型一致，避免隐式转换 |
| `status` | `ENUM` | 固定六态，省空间，数据库层限制取值 |
| `total_amount` | `DECIMAL(12,2)` | 金额精确，最大 99 亿，默认 0.00 |
| `created_at` | `DATETIME NOT NULL` | 业务时间，不带时区 |
| `paid_at` | `DATETIME NULL` | 未支付时确实未知，是合理的 NULL |

`paid_at` 是 NULL 的正面例子：它的语义是“尚未支付”，不是“支付时间等于空”。查询未支付订单：

```sql
SELECT COUNT(*) AS unpaid
FROM orders
WHERE paid_at IS NULL;
```

```text
+--------+
| unpaid |
+--------+
|  26947 |
+--------+
```

反过来，`status` 用 `NOT NULL` + `ENUM`，就不需要处理“状态是 NULL”这种第三种情况。

## MySQL 方言

- **`UNSIGNED`**：MySQL 特有，标准 SQL 没有无符号整数。
- **`AUTO_INCREMENT`**：MySQL 写法；PostgreSQL 用 `GENERATED ... AS IDENTITY` 或 `SERIAL`。
- **`ENUM` / `SET`**：MySQL 特有，PostgreSQL 用 `CREATE TYPE ... AS ENUM` 或 `CHECK`。
- **`TINYINT(1)` / `INT(11)`**：`(n)` 是显示宽度，MySQL 8.0.17 起废弃，不要依赖它。
- **`utf8mb4_0900_ai_ci`**：MySQL 8.0 新增的排序规则，其他数据库没有。
- **`TIMESTAMP` 2038**：MySQL 的 `TIMESTAMP` 是 4 字节 Unix 时间戳，2038 年溢出；PostgreSQL 的 `timestamp` 没有这个限制。
- **`CHECK`**：MySQL 8.0.16 之前只解析不执行，老项目里的 `CHECK` 可能只是装饰。

## 本篇小结

- 金额用 `DECIMAL`，不用 `FLOAT/DOUBLE`；ID 用 `BIGINT UNSIGNED`。
- 字符串统一 `utf8mb4`，连接也要 `SET NAMES utf8mb4`；`VARCHAR(n)` 的 n 是字符数。
- 业务时间用 `DATETIME`，审计时间可以用 `TIMESTAMP`，但要知道 2038 上限。
- `ENUM` 适合稳定小集合，排序按定义顺序；JSON 适合附属信息，不适合核心过滤字段。
- 约束要写进表结构：主键、唯一、非空、默认、检查、外键；外键是取舍，不是教条。
- NULL 是三值逻辑，`= NULL` 永远不成立，`NOT IN` 遇到 NULL 会整段失效。

下一篇讲查询：[（三）SELECT 的逻辑执行顺序：你写的顺序，不是它执行的顺序](03-select-logical-order.md)。
