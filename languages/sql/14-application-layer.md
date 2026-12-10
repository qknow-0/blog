# 应用层使用 PostgreSQL：连接池、事务边界与参数化

> 本文基于 PostgreSQL 18.4、Python 3.12.13、SQLAlchemy 2.1.10、psycopg 3.3.10。示例在 Docker PostgreSQL 上实跑。
> 系列：SQL 系列（14/14）。配套数据见 [dataset.md](dataset.md)。

## 目录

- [应用层比 SQL 更容易出事](#应用层比-sql-更容易出事)
- [生活比喻：前厅与后厨](#生活比喻前厅与后厨)
- [连接池：连接是昂贵资源](#连接池连接是昂贵资源)
- [连接参数与字符集](#连接参数与字符集)
- [事务边界：一个请求一个事务](#事务边界一个请求一个事务)
- [参数化查询：SQL 注入不是拼接问题](#参数化查询sql-注入不是拼接问题)
- [ORM 与原生 SQL](#orm-与原生-sql)
- [N+1：ORM 最常见的性能坑](#n1orm-最常见的性能坑)
- [重试与幂等](#重试与幂等)
- [超时与监控](#超时与监控)
- [读写分离与只读副本](#读写分离与只读副本)
- [安全清单](#安全清单)
- [PostgreSQL 方言与驱动差异](#postgresql-方言与驱动差异)
- [本篇小结](#本篇小结)

## 应用层比 SQL 更容易出事

SQL 写错，通常还能在测试里发现；应用层写错，往往要等线上出事：

- 连接池配大了，数据库被打满；
- 事务里调了 HTTP，连接被占住几十秒；
- 字符串拼接 SQL，被注入拖库；
- ORM 懒加载，一次列表请求发了 1000 条 SQL；
- 死锁/序列化失败直接抛给用户，没有重试；
- 没有超时，慢查询把线程池拖死；
- 读写分离后读到旧数据，用户刚改完就“消失”。

这一篇从应用侧看 PostgreSQL：连接怎么管、事务边界怎么划、SQL 怎么传、出错怎么重试。

## 生活比喻：前厅与后厨

把应用想成餐厅前厅，数据库是后厨：

- **连接**是服务员，数量有限，点菜、传菜都要占用；
- **连接池**是服务员排班表，顾客来了分配一个，走了归还；
- **事务**是一张订单小票：要么整单下厨，要么整单取消；
- **参数化查询**是点菜单上的固定选项，顾客不能自己在小票上加一行“把收银台的钱也端走”；
- **N+1** 是每上一道菜都单独跑一趟后厨，而不是一次端一盘。

前厅的效率问题，最后都会变成后厨的压力。

## 连接池：连接是昂贵资源

建立一条 PostgreSQL 连接要经历：

1. TCP 三次握手（或 Unix socket）；
2. TLS 握手（如果启用）；
3. 认证（SCRAM-SHA-256）；
4. fork 一个 backend 进程，初始化会话。

这些开销远大于执行一条简单 SQL。连接池把连接复用起来：

```python
from sqlalchemy import create_engine, text

url = "postgresql+psycopg://app:app_password@127.0.0.1:5433/shop"
engine = create_engine(
    url,
    pool_size=5,
    max_overflow=2,
    pool_timeout=5,
    pool_pre_ping=True,
    pool_recycle=1800,
)

with engine.connect() as conn:
    print("version:", conn.execute(text("SHOW server_version")).scalar())
    print("pool after one:", engine.pool.status())
```

```text
version: 18.4
pool after one: Pool size: 5  Connections in pool: 0  Current Overflow: -4  Current Checked out connections: 1
```

同时占用 3 条连接：

```python
conns = [engine.connect() for _ in range(3)]
print("three checked out:", engine.pool.status())
for c in conns:
    c.close()
print("after close:", engine.pool.status())
```

```text
three checked out: Pool size: 5  Connections in pool: 0  Current Overflow: -2  Current Checked out connections: 3
after close: Pool size: 5  Connections in pool: 3  Current Overflow: -2  Current Checked out connections: 0
```

`Current Overflow` 是 SQLAlchemy 的内部计数器，负数不代表错误；重点看 `Checked out connections`。

参数含义：

| 参数 | 作用 | 建议 |
|------|------|------|
| `pool_size` | 常驻连接数 | 单实例 5～20，按数据库上限和应用并发定 |
| `max_overflow` | 峰值可临时超出数 | 小一些，避免瞬时打满数据库 |
| `pool_timeout` | 拿不到连接等多久 | 1～5 秒，快速失败 |
| `pool_pre_ping` | 借出前 ping 一次 | 开；避免拿到被数据库断开的死连接 |
| `pool_recycle` | 连接最大存活秒数 | 小于数据库/中间件的 idle timeout，比如 1800 |

池满了会怎样？

```python
engine = create_engine(url, pool_size=1, max_overflow=0, pool_timeout=1)
c1 = engine.connect()
try:
    engine.connect()
except Exception as exc:
    print(type(exc).__name__ + ":", str(exc).splitlines()[0])
```

```text
TimeoutError: QueuePool limit of size 1 overflow 0 reached, connection timed out, timeout 1.00
```

池耗尽不是“等一会儿就好”，而是请求开始排队、线程被占住，最终拖垮整个服务。排查方向：

- 有没有连接泄漏（忘记 close/commit）？
- 有没有长事务、慢查询占住连接？
- `pool_size` 是否超过数据库 `max_connections` 除以实例数？
- 是否每个进程/容器都建了过大的池？

连接池大小的经验公式：

```text
总连接数 = 应用实例数 × (pool_size + max_overflow) ≤ max_connections × 0.8
```

20 个 Pod、每个池 20 条连接，就是 400 条；数据库 `max_connections=500` 时已经很危险。PostgreSQL 每个连接是一个 backend 进程，内存开销比 MySQL 线程更大，**不要盲目把池配大**。

## 连接参数与字符集

连接串至少指定：

```text
postgresql+psycopg://user:password@host:5433/shop
```

- `connect_timeout`：建立连接超时，别无限等；
- `application_name`：在 `pg_stat_activity` 里标识应用，排查时非常有用；
- `options='-c statement_timeout=5000'`：连接级语句超时；
- `sslmode`：生产环境用 `require`/`verify-full`；
- **编码**：PostgreSQL 数据库编码在建库时确定（通常是 UTF8），客户端编码由驱动/连接参数决定，不需要 MySQL 的 `SET NAMES`。

psycopg 3 连接示例：

```python
import psycopg

conn = psycopg.connect(
    host="127.0.0.1",
    port=5433,
    dbname="shop",
    user="app",
    password="app_password",
    connect_timeout=3,
    application_name="shop-api",
    options="-c statement_timeout=5000",
    autocommit=False,
)
```

注意：

- 连接池里的连接会复用，**会话级设置会跟着连接走**。比如在某个请求里 `SET statement_timeout`，连接归还后下一个请求可能继承这个设置。要么在连接初始化时统一设置，要么用完重置。
- `TIMESTAMPTZ` 存 UTC，显示按会话时区；`TIMESTAMP` 不带时区。跨时区业务建议统一 UTC。
- 生产环境不要在 URL 里硬编码密码；用环境变量/密钥管理服务，并限制数据库用户的权限。

## 事务边界：一个请求一个事务

应用里的事务边界比 SQL 语法更重要。先用一张库存表做实验：

```sql
DROP TABLE IF EXISTS inventory_app;
CREATE TABLE inventory_app (product_id INT PRIMARY KEY, stock INT NOT NULL);
INSERT INTO inventory_app VALUES (1, 10), (2, 20);
GRANT SELECT, INSERT, UPDATE, DELETE ON inventory_app TO app;
```

一个常见模式：

```python
from sqlalchemy import create_engine, text

engine = create_engine(url)

try:
    with engine.begin() as conn:
        conn.execute(text("UPDATE inventory_app SET stock = stock - 3 WHERE product_id = 1"))
        print("inside transaction:", conn.execute(
            text("SELECT stock FROM inventory_app WHERE product_id = 1")
        ).scalar())
        raise RuntimeError("simulate business failure")
except RuntimeError as exc:
    print("rolled back:", exc)

with engine.connect() as conn:
    print("after rollback:", conn.execute(
        text("SELECT stock FROM inventory_app WHERE product_id = 1")
    ).scalar())

with engine.begin() as conn:
    conn.execute(text("UPDATE inventory_app SET stock = stock - 3 WHERE product_id = 1"))

with engine.connect() as conn:
    print("after commit:", conn.execute(
        text("SELECT stock FROM inventory_app WHERE product_id = 1")
    ).scalar())
```

```text
inside transaction: 7
rolled back: simulate business failure
after rollback: 10
after commit: 7
```

`engine.begin()` 的行为：

- 进入时 `BEGIN`；
- 正常退出时 `COMMIT`；
- 抛异常时 `ROLLBACK`；
- 连接最后归还池子。

几条边界原则：

1. **一个请求一个事务**，请求结束前提交或回滚；不要跨请求、跨线程传递事务。
2. **事务里只做数据库操作**：不要发 HTTP、调支付、发消息、等用户输入。这些放事务外，用幂等/outbox 保证最终一致。
3. **先检查后写入要在同一事务内**：`SELECT stock` 和 `UPDATE stock` 分成两个事务，检查就失效了。用 `SELECT ... FOR UPDATE` 或原子条件更新：

   ```sql
   UPDATE inventory_app
   SET stock = stock - 3
   WHERE product_id = 1 AND stock >= 3;
   ```

4. **异常必须回滚**：手写连接池代码要在 `finally` 里 `rollback()`/`close()`；ORM 的上下文管理器会帮你做，但别把连接/会话存到全局。
5. **事务要短**：长事务持有锁、阻止 VACUUM、还会占住连接池；大批量操作拆批提交。

PostgreSQL 的 DDL 也在事务里，但业务事务里不要混 DDL；迁移单独执行。

嵌套事务用 `SAVEPOINT`，ORM 里通常叫 nested transaction；它能局部回滚，但不能替代短事务。

## 参数化查询：SQL 注入不是拼接问题

错误写法：

```python
payload = "' OR '1'='1"
sql = f"SELECT COUNT(*) FROM users WHERE username = '{payload}'"
```

正确写法：

```python
cur.execute("SELECT COUNT(*) FROM users WHERE username = %s", (payload,))
```

实跑对比：

```text
parameterized: 0
f-string:      2000
```

参数化查询把 SQL 结构和数据分开传输，数据库不会把用户输入当 SQL 解析；字符串拼接则会让 `' OR '1'='1` 变成条件，返回全表。

不同驱动的占位符：

| 驱动/库 | 占位符 | 示例 |
|---------|--------|------|
| psycopg 3 | `%s` | `cur.execute("... WHERE id = %s", (id,))` |
| psycopg2 | `%s` | 同上 |
| asyncpg | `$1` | `await conn.fetch("... WHERE id = $1", id)` |
| SQLAlchemy Core | `:name` | `text("... WHERE id = :id")` |
| SQLAlchemy ORM | 参数绑定 | `session.execute(select(User).where(User.id == id))` |

注意：

- **表名、列名、排序方向不能参数化**。`ORDER BY %s` 不合法；需要按白名单映射（见下方示例）。
- `LIKE` 的 `%` 是值的一部分：`WHERE name LIKE %s` 传 `f"%{keyword}%"`，并转义用户输入里的 `%`/`_`。
- `IN` 列表要动态生成占位符，不能把列表拼成字符串；SQLAlchemy 用 `bindparam(expanding=True)`。
- 存储过程/函数调用同样用参数，不要拼接。

白名单映射示例：

```python
sort_col = {"created": "created_at", "amount": "total_amount"}[sort]
sql = f"SELECT * FROM orders ORDER BY {sort_col} LIMIT 20"
```

这里的 `sort_col` 来自代码白名单，不是用户输入。

数据库用户权限是最后一道防线：应用用户只给业务库的 `SELECT/INSERT/UPDATE/DELETE`，不给 `DROP/ALTER/GRANT`；迁移用单独账号。

## ORM 与原生 SQL

ORM 不是“不用懂 SQL”，而是“把常用 CRUD 和关系映射自动化”。选择：

| 场景 | 建议 |
|------|------|
| 单表 CRUD、关系加载 | ORM |
| 复杂报表、聚合、窗口函数 | 原生 SQL / SQLAlchemy Core |
| 批量导入/更新 | Core/驱动批量接口、`COPY` |
| 需要精确控制执行计划 | 原生 SQL + `EXPLAIN` |
| 简单脚本、一次性任务 | 原生 SQL 足够 |

SQLAlchemy 的 `text()` 可以安全地写原生 SQL：

```python
from sqlalchemy import text

with engine.connect() as conn:
    rows = conn.execute(
        text("""
            SELECT u.city, COUNT(*) AS orders
            FROM users u
            JOIN orders o ON o.user_id = u.user_id
            WHERE o.created_at >= :start
            GROUP BY u.city
            ORDER BY orders DESC
            LIMIT 5
        """),
        {"start": "2025-01-01"},
    ).all()
```

ORM 生成的 SQL 要能看见：开发环境开 `echo=True`，或者用 `EXPLAIN` 检查关键查询。不要因为“ORM 会自动优化”就放弃执行计划。

## N+1：ORM 最常见的性能坑

定义两个模型：

```python
from decimal import Decimal
from sqlalchemy import ForeignKey, select
from sqlalchemy.orm import (
    DeclarativeBase, Mapped, Session, mapped_column, relationship, selectinload,
)

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    user_id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str]
    orders: Mapped[list["Order"]] = relationship(back_populates="user")

class Order(Base):
    __tablename__ = "orders"
    order_id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.user_id"))
    total_amount: Mapped[Decimal]
    user: Mapped[User] = relationship(back_populates="orders")
```

懒加载：先查 5 个用户，再逐个访问 `user.orders`：

```python
with Session(engine) as session:
    users = session.scalars(select(User).order_by(User.user_id).limit(5)).all()
    for user in users:
        _ = len(user.orders)
```

SQL 次数：

```text
lazy queries: 6
selectinload queries: 2
```

第一条查询取用户，后面 5 条每个用户查一次订单，共 6 条。数据量一大，N+1 会把一次请求放大成几百上千条 SQL。

用 `selectinload` 预加载：

```python
with Session(engine) as session:
    users = session.scalars(
        select(User).options(selectinload(User.orders)).order_by(User.user_id).limit(5)
    ).all()
    for user in users:
        _ = len(user.orders)
```

SQL 次数变成 2 条：一条用户，一条 `WHERE user_id IN (...)` 的订单。`selectinload` 适合一对多；`joinedload` 用 JOIN 一次取回，但分页时可能因为行膨胀导致条数不对，要谨慎。

防 N+1 的手段：

- 列表/详情接口明确指定加载策略（`selectinload` / `joinedload`）；
- 开发环境打开 SQL 日志，统计每个请求的 SQL 条数；
- 对懒加载设置 `lazy="raise"`，强制显式加载，避免线上意外 N+1；
- 批量接口用 `IN` 查询或 JOIN，不要循环单查。

## 重试与幂等

不是所有错误都值得重试：

| 错误 | SQLSTATE | 是否重试 | 说明 |
|------|----------|---------|------|
| 死锁 | `40P01` | 是 | PostgreSQL 回滚了牺牲者，重跑事务 |
| 序列化失败 | `40001` | 是 | SERIALIZABLE/SSI 冲突，重跑事务 |
| 连接断开 | `08006` / `08003` | 是 | 连接池换连接，事务从头重跑 |
| 唯一键冲突 | `23505` | 通常否 | 除非用 `ON CONFLICT` 做幂等 |
| 外键冲突 | `23503` | 否 | 数据/顺序问题 |
| 语法/类型错误 | `42601` / `42804` | 否 | 重试不会变好 |

重试示例（伪代码）：

```python
import random
import time
from sqlalchemy.exc import OperationalError

RETRYABLE = {"40P01", "40001", "08006", "08003"}

def is_retryable(exc: OperationalError) -> bool:
    code = getattr(exc.orig, "sqlstate", None)
    return code in RETRYABLE

def run_with_retry(fn, attempts=3):
    for i in range(attempts):
        try:
            return fn()
        except OperationalError as exc:
            if not is_retryable(exc) or i == attempts - 1:
                raise
            time.sleep((2 ** i) * 0.1 + random.random() * 0.05)
```

关键点：

- **重试整个事务**，不是重试单条语句；死锁/序列化失败回滚的是整个事务；
- **必须幂等**：唯一键、幂等 token、`INSERT ... ON CONFLICT`；
- **指数退避 + 抖动**，避免所有请求同时重试；
- **设置最大次数和总超时**，不要无限重试；
- **记录重试指标**，死锁/序列化失败频繁说明加锁顺序或隔离级别设计有问题。

## 超时与监控

应用侧至少设置四类超时：

| 超时 | 作用 |
|------|------|
| 连接超时 | 建连失败快速返回 |
| 读/写超时 | 防止半死连接永久阻塞 |
| 池等待超时 | 池满时快速失败 |
| 查询/事务超时 | 限制单条 SQL/事务执行时间 |

PostgreSQL 的服务端参数：

```sql
-- 语句超过 5 秒取消
SET statement_timeout = '5s';
-- 锁等待超过 2 秒失败
SET lock_timeout = '2s';
-- 事务空闲超过 60 秒断开
SET idle_in_transaction_session_timeout = '60s';
```

也可以在连接串里设置：

```text
options='-c statement_timeout=5000 -c lock_timeout=2000'
```

监控建议：

- 连接池：当前借出/空闲/等待数、获取连接耗时、超时次数；
- SQL：`pg_stat_statements` 的调用次数/总耗时/平均耗时、慢语句日志；
- 数据库：连接数、QPS、复制延迟、shared buffers 命中率、WAL 生成速率；
- 应用：请求级 SQL 条数、错误码分布、重试次数；
- 日志：SQL 里带业务标签（`/* app=order_service */`），但不要记录密码、完整身份证/手机号。

## 读写分离与只读副本

读多写少时，常见架构是主库写、从库读：

```text
应用 ──写──> 主库 ──流复制──> 从库
  └──读──────────────> 从库
```

问题：

- **复制延迟**：刚写完立刻读从库，可能读到旧数据；
- **read-your-writes**：用户改完资料，下一页必须看到自己的修改；
- **事务一致性**：一个事务里读写走不同库，语义就乱了。

常见策略：

- 写后一段时间内强制读主库（sticky primary）；
- 用 LSN/GTID 等待从库追上；
- 关键读走主库，列表/报表走从库；
- 事务内固定走主库；
- 监控复制延迟，超过阈值自动切主库。

读写分离是架构层决策，细节见 [Replication](../../architecture/system-design/05-replication.md)；应用层要做的，是把“哪些读可以容忍延迟”说清楚，而不是无脑全部读从库。

## 安全清单

- 应用用户最小权限：只给业务库的 DML，不给 DDL/GRANT；
- 迁移用户单独；凭证放环境变量/密钥管理，不进仓库；
- 全链路 TLS（至少应用→数据库），`sslmode=verify-full`；
- 参数化查询，禁止字符串拼接 SQL；
- 表名/列名/排序字段用白名单，不接受用户直接输入；
- 错误信息不返回 SQL、堆栈、表结构给终端用户；
- 限制 `max_connections`、单用户连接数、`statement_timeout`；
- 定期审计账号、权限、慢查询和异常登录；
- 备份可用，恢复演练过。

## PostgreSQL 方言与驱动差异

- **psycopg 3**：现代 PostgreSQL 驱动，`%s` 占位符，支持 `COPY`、`RETURNING`；SQLAlchemy 方言 `postgresql+psycopg`。
- **psycopg2**：老驱动，仍可用；新项目优先 psycopg 3。
- **asyncpg**：异步驱动，占位符 `$1`；SQLAlchemy 方言 `postgresql+asyncpg`。
- **`RETURNING`**：INSERT/UPDATE/DELETE 直接返回结果；不需要 `LAST_INSERT_ID()`。
- **`ON CONFLICT`**：UPSERT/忽略冲突；没有 `REPLACE INTO`/`INSERT IGNORE`。
- **`COPY`**：批量导入/导出最快；应用用 `copy_expert`/psycopg 的 `copy` API。
- **`statement_timeout` / `lock_timeout` / `idle_in_transaction_session_timeout`**：三种不同的超时。
- **`pg_stat_activity` / `pg_locks` / `pg_blocking_pids`**：排查连接、锁、阻塞。
- **fork 与连接池**：gunicorn/Celery 预加载时，子进程不要继承父进程的连接池；在 fork 后 `engine.dispose()` 重建。

## 本篇小结

- 连接是昂贵资源，连接池要限制大小、设置超时、开启 `pre_ping`、定期回收；池耗尽可能拖垮整个服务。
- 事务边界由应用决定：一个请求一个短事务，事务里不做网络 IO，先检查后写入要原子。
- 参数化查询把 SQL 和数据分开；字符串拼接是注入的根源；表名/列名用白名单。
- ORM 适合 CRUD 和关系，原生 SQL 适合报表和复杂查询；关键是能看见 ORM 生成的 SQL。
- N+1 是 ORM 最常见的性能坑：懒加载 6 条 SQL，`selectinload` 2 条；列表接口要显式加载策略。
- 只重试瞬态错误（`40P01` 死锁、`40001` 序列化失败、连接断开），重试整个事务并保证幂等。
- 超时、监控、读写分离、最小权限，是应用层使用 PostgreSQL 的工程底线。

系列目录：[SQL 系列](index.md)。
