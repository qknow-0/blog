# AlphaGPT 源码阅读（二）：从热门榜到 OHLCV 面板——数据管线的过滤、并发与三个暗坑

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（2/10）。
> 说明：数据管线依赖 PostgreSQL、TimescaleDB 与 Birdeye API，本文为静态阅读；跨表问题按源码逻辑推演，未连接真实数据库与 API。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：采购员的一天](#生活比喻采购员的一天)
- [数据流全景](#数据流全景)
- [两张表：tokens 与 ohlcv](#两张表tokens-与-ohlcv)
- [抓取与过滤：BirdeyeProvider](#抓取与过滤birdeyeprovider)
- [优秀代码：上游 JSON 的防御式解析](#优秀代码上游-json-的防御式解析)
- [优秀代码：有界并发与批量入库](#优秀代码有界并发与批量入库)
- [暗坑一：历史 K 线用的是今天的流动性](#暗坑一历史-k-线用的是今天的流动性)
- [暗坑二：COPY 撞到重复键，整批静默丢弃](#暗坑二copy-撞到重复键整批静默丢弃)
- [暗坑三：没接线的代码与不生效的过滤](#暗坑三没接线的代码与不生效的过滤)
- [骨架代码：增量写入的可靠姿势](#骨架代码增量写入的可靠姿势)
- [本篇小结](#本篇小结)

## 一句话概括

`data_pipeline` 做三件事：从 Birdeye 热门榜拿候选代币，按流动性/FDV 过滤，再为每个代币拉最近 7 天的 1 分钟 K 线，通过 `COPY` 写进 PostgreSQL 的 `ohlcv` 表（有 TimescaleDB 就转成 hypertable）。

入口是 `data_pipeline/run_pipeline.py`，主流程只有 21 行；但抓取、并发、批写和异常处理分布在 9 个文件里，读的时候要把它们串起来看。

## 生活比喻：采购员的一天

把管线想成一家餐厅的采购流程：

| 步骤 | 源码位置 | 对应动作 |
|------|---------|---------|
| 看今天的热销榜 | `BirdeyeProvider.get_trending_tokens()` | 拿 500 个（付费 API）或 100 个（免费 API）候选代币 |
| 验货 | `DataManager.pipeline_sync_daily()` 里的三个 `if` | 流动性 < 50 万美元不要；FDV < 1000 万美元不要；FDV 上限写着“剔除巨无霸” |
| 登记供应商 | `DBManager.upsert_tokens()` | 写/更新 `tokens` 表 |
| 去批发市场拿货 | `get_token_history(session, address, ...)` | 每个 token 拉 7 天 1m OHLCV |
| 排队等待 | `asyncio.Semaphore(Config.CONCURRENCY)` | 最多 20 个并发请求；遇到 429 睡 2 秒重试 |
| 一车一车入库 | `asyncio.gather(*batch)` + `batch_insert_ohlcv()` | 每 20 个 token 一批，`COPY` 进 `ohlcv` |

采购规则看起来完整，但真正到仓库门口还有三个问题：**历史货物的“新鲜度标签”贴错了时间**、**一车货里有一件重复就整车退回且没人知道**、**仓库旁边还停着两辆没装货的车**。下面逐个说。

## 数据流全景

```mermaid
flowchart TB
    RUN["run_pipeline.py:main()"] --> INIT["DataManager.initialize()"]
    INIT --> DB0["DBManager.connect()<br/>+ init_schema()"]
    INIT --> SYNC["DataManager.pipeline_sync_daily()"]
    SYNC --> TREND["BirdeyeProvider.get_trending_tokens()<br/>limit = 500 if paid else 100"]
    TREND --> FILTER["过滤<br/>liq >= 500k<br/>fdv >= 10M<br/>fdv <= inf"]
    FILTER -->|"没有候选"| WARN["warning 并返回"]
    FILTER --> UP["upsert_tokens<br/>ON CONFLICT (address) DO UPDATE"]
    FILTER --> TASKS["为每个 token 创建协程对象<br/>get_token_history(session, address, ...)"]
    UP --> DB[("PostgreSQL<br/>tokens / ohlcv")]
    TASKS --> GATHER["每批 20 个 gather"]
    GATHER --> HIST["BirdeyeProvider.get_token_history()<br/>Semaphore(20) · 429 递归重试"]
    HIST --> COPY["DBManager.batch_insert_ohlcv()<br/>COPY ... columns 10 个"]
    COPY --> DB
    GATHER -->|"下一批"| GATHER
```

`data_pipeline/config.py` 的默认值（`load_dotenv()` 加载 `.env`，没配就走默认）：

| 配置 | 默认值 | 说明 |
|------|-------|------|
| `DB_DSN` | `postgresql://postgres:password@localhost:5432/crypto_quant` | 从 `DB_USER/PASSWORD/HOST/PORT/NAME` 拼出来 |
| `CHAIN` | `solana` | 过滤 DexScreener 交易对时用 |
| `TIMEFRAME` | `1m` | Birdeye OHLCV 周期，注释说也支持 `15min` |
| `MIN_LIQUIDITY_USD` | `500000.0` | 候选代币最小流动性 |
| `MIN_FDV` | `10000000.0` | 最小 FDV |
| `MAX_FDV` | `float('inf')` | 注释说要剔除 WIF/BONK 这种巨无霸，实际没有上限 |
| `HISTORY_DAYS` | `7` | 拉最近 7 天历史 |
| `CONCURRENCY` | `20` | Birdeye 请求信号量 |
| `BIRDEYE_IS_PAID` | `True` | 决定 trending 的 limit 是 500 还是 100 |

## 两张表：tokens 与 ohlcv

`DBManager.init_schema()`（`data_pipeline/db_manager.py:18-53`）建表：

```sql
-- tokens：代币元数据
CREATE TABLE IF NOT EXISTS tokens (
    address TEXT PRIMARY KEY,
    symbol TEXT,
    name TEXT,
    decimals INT,
    chain TEXT,
    last_updated TIMESTAMP DEFAULT NOW()
);

-- ohlcv：一根 K 线一行；主键是 (time, address)
CREATE TABLE IF NOT EXISTS ohlcv (
    time TIMESTAMP NOT NULL,
    address TEXT NOT NULL,
    open DOUBLE PRECISION,
    high DOUBLE PRECISION,
    low DOUBLE PRECISION,
    close DOUBLE PRECISION,
    volume DOUBLE PRECISION,
    liquidity DOUBLE PRECISION,
    fdv DOUBLE PRECISION,
    source TEXT,
    PRIMARY KEY (time, address)
);
```

之后尝试：

```python
# data_pipeline/db_manager.py:47-53
try:
    await conn.execute("SELECT create_hypertable('ohlcv', 'time', if_not_exists => TRUE);")
    logger.info("Converted ohlcv to Hypertable.")
except Exception:
    logger.warning("TimescaleDB extension not found, using standard Postgres.")

await conn.execute("CREATE INDEX IF NOT EXISTS idx_ohlcv_address ON ohlcv (address);")
```

这里有两个值得肯定的设计：

1. **主键包含时间列**：`PRIMARY KEY (time, address)`，TimescaleDB 的 hypertable 要求分区键包含在唯一约束里，这样建表同时兼容普通 PostgreSQL 和 TimescaleDB。
2. **降级而不是崩溃**：`create_hypertable` 失败时只打 warning，继续用普通表——对自部署用户比较友好，不会因为没装扩展就完全跑不起来。

`idx_ohlcv_address` 单独给 `address` 建索引也有必要：主键前导列是 `time`，按 `address IN (...)` 查询时用不上主键索引。

但要注意：`CREATE TABLE IF NOT EXISTS` **只建表，不做 migration**。如果以后给 `ohlcv` 加列或改类型，没有版本化的 DDL 机制，旧库不会自动升级；`upsert_tokens` 也只更新 `symbol` 和 `last_updated`，不更新 `name`、`decimals`、`chain`：

```python
# data_pipeline/db_manager.py:59-64
await conn.executemany("""
    INSERT INTO tokens (address, symbol, name, decimals, chain, last_updated)
    VALUES ($1, $2, $3, $4, $5, NOW())
    ON CONFLICT (address) DO UPDATE
    SET symbol = EXCLUDED.symbol, last_updated = NOW();
""", tokens)
```

代币改名后 `name` 会一直是第一次写入的旧值；不过对下游训练来说 `name` 几乎不用，影响较小。

## 抓取与过滤：BirdeyeProvider

`BirdeyeProvider` 实现 `DataProvider` 抽象（`data_pipeline/providers/base.py:3-10`），两个抽象方法：

```python
class DataProvider(ABC):
    @abstractmethod
    async def get_trending_tokens(self, limit: int):
        pass

    @abstractmethod
    async def get_token_history(self, session, address: str, days: int, **kwargs):
        pass
```

`get_trending_tokens` 请求 `/defi/token_trending`，参数 `sort_by=rank&sort_type=asc&offset=0&limit=...`；返回 `data.tokens` 列表。代码逐条转换并做类型清洗：

```python
# data_pipeline/providers/birdeye.py:43-51
results.append({
    'address': t['address'],
    'symbol': t.get('symbol', 'UNKNOWN'),
    'name': t.get('name', 'UNKNOWN'),
    'decimals': t.get('decimals', 6),
    'liquidity': self._as_float(t.get('liquidity')),
    'fdv': self._as_float(t.get('fdv'))
})
```

`DataManager` 过滤后，`/defi/ohlcv` 的每根 K 线被整理成 10 元组，正好对应 `batch_insert_ohlcv` 的 10 列：

```python
# data_pipeline/providers/birdeye.py:82-97（节选）
for item in items:
    candle_liquidity = self._as_float(item.get('liquidity'), snapshot_liquidity)
    candle_fdv = self._as_float(item.get('fdv'), snapshot_fdv)
    formatted.append((
        datetime.fromtimestamp(item['unixTime']),  # time
        address,                                  # address
        float(item['o']),                         # open
        float(item['h']),                         # high
        float(item['l']),                         # low
        float(item['c']),                         # close
        float(item['v']),                         # volume
        candle_liquidity,                         # liquidity
        candle_fdv,                               # fdv
        'birdeye'                                 # source
    ))
```

## 优秀代码：上游 JSON 的防御式解析

### 源码

```python
# data_pipeline/providers/birdeye.py:17-24
@staticmethod
def _as_float(value, default=0.0):
    try:
        if value is None:
            return default
        return float(value)
    except (TypeError, ValueError):
        return default
```

配合 `get_trending_tokens` 里的 `t.get('symbol', 'UNKNOWN')`、`t.get('decimals', 6)`，以及 `get_token_history` 里对 `data.get('data', {}).get('items', [])` 的多层 `.get`。

### 好在哪

- **上游字段可能缺失或类型漂移**：`liquidity` 可能是字符串、`None` 或缺失，`float(None)` 会抛 `TypeError`，`float("abc")` 会抛 `ValueError`；`_as_float` 把这两类都降级为默认值，不让一条脏数据打断整批入库。
- **默认值有业务含义**：流动性缺失按 0 处理，会被 `liq < MIN_LIQUIDITY_USD` 过滤掉；而 `get_token_history` 里默认值又是“快照值”，试图让字段始终有值。
- **枚举/字段名用 `.get` 兜底**：`symbol`、`name` 缺失显示 `UNKNOWN`，避免 `KeyError` 让整个 trending 请求返回空。

### 模式

**Adapter（适配器）**：把上游多变形的 JSON 适配成内部固定的 10 列元组。核心手法是“集中式取值 + 统一兜底”，而不是每个调用点各写一遍 `try/except`。

### 骨架代码

```python
def as_float(value, default=0.0):
    """把上游 JSON 的任意标量安全转成 float，失败返回 default。"""
    try:
        return default if value is None else float(value)
    except (TypeError, ValueError):
        return default

def parse_ohlcv_item(item, address):
    return (
        datetime.fromtimestamp(item["unixTime"]),
        address,
        float(item["o"]), float(item["h"]), float(item["l"]), float(item["c"]),
        as_float(item.get("v")),
        as_float(item.get("liquidity")),
        as_float(item.get("fdv")),
        "birdeye",
    )
```

### 反面：兜底掩盖了语义缺失

`_as_float` 对“字段缺失”和“字段真的是 0”返回同一个值，下游无法区分。更糟的是 `get_token_history` 用 `snapshot_liquidity` / `snapshot_fdv` 给每根历史 K 线补上**当前**的流动性——这个兜底正是下面暗坑一的来源。

## 优秀代码：有界并发与批量入库

### 源码

`DataManager.pipeline_sync_daily()` 的抓取部分（`data_pipeline/data_manager.py:51-73`）：

```python
async with aiohttp.ClientSession(headers=self.birdeye.headers) as session:
    tasks = []
    for t in selected_tokens:
        tasks.append(self.birdeye.get_token_history(
            session,
            t['address'],
            liquidity=t.get('liquidity'),
            fdv=t.get('fdv'),
        ))

    batch_size = 20
    total_candles = 0

    for i in range(0, len(tasks), batch_size):
        batch = tasks[i:i+batch_size]
        results = await asyncio.gather(*batch)

        records = [item for sublist in results if sublist for item in sublist]

        # 批量写入
        await self.db.batch_insert_ohlcv(records)
        total_candles += len(records)
        logger.info(f"Processed batch {i}/{len(tasks)}. Inserted {len(records)} candles.")
```

`BirdeyeProvider` 内部用 `asyncio.Semaphore(Config.CONCURRENCY)` 限制并发，遇到 HTTP 429 睡 2 秒再递归重试：

```python
# data_pipeline/providers/birdeye.py:74-102（节选）
async with self.semaphore:
    try:
        async with session.get(url, params=params) as resp:
            if resp.status == 200:
                ...
            elif resp.status == 429:
                logger.warning(f"Birdeye 429 for {address}, retrying...")
                await asyncio.sleep(2)
                return await self.get_token_history(session, address, days, liquidity=liquidity, fdv=fdv)
            else:
                return []
    except Exception as e:
        logger.error(f"Birdeye Fetch Error {address}: {e}")
        return []
```

### 好在哪

- **共享一个 `ClientSession`**：trending 用完就关，history 的所有请求复用同一个 session（带 `X-API-KEY` header），减少 TCP/TLS 建连开销，也更快触发连接池复用。
- **分批 `gather`**：一次最多等 20 个 token，每批回来就立刻写库，内存不需要同时持有 500 个 token 的全部 K 线；进度日志按 `i/total` 打印，便于观察。
- **信号量 + 429 退避**：有界并发避免把 Birdeye 限流打爆；429 时退避重试而不是直接丢数据。
- **`if sublist` 过滤空结果**：某个 token 返回 `[]` 或异常时得到空列表，不会让 `records` 里出现 `None` 导致 COPY 失败（单个请求的异常被 provider 内部吞掉了）。

### 模式

**Producer–Batch Consumer（分批聚合）** + **Bulkhead / Semaphore（隔离并发）**。`asyncio.gather` 限制每批大小，等价于手写了一个粗粒度的 `TaskGroup` 窗口；`Semaphore` 则是在 provider 层做全局并发闸门。

### 局限

- `batch_size = 20` 和 `Config.CONCURRENCY = 20` 是硬编码的巧合相等；改一个不改另一个，要么并发被信号量卡住，要么批次太小效率不高。
- 429 的递归没有最大次数/指数退避：持续被限流会无限递归（理论上会撞 Python 递归深度，虽然每层都会 `await` 让出栈）；也没有处理 5xx 和网络超时（`aiohttp` 默认没有显式超时）。
- 503/429 之外的错误只返回 `[]`，与“该代币真的没有数据”不可区分。
- 最致命的是 `batch_insert_ohlcv` 的异常处理——见暗坑二。

## 暗坑一：历史 K 线用的是今天的流动性

`get_token_history` 接收 `liquidity` 和 `fdv` 两个参数，但它们是从**当前 trending 榜单**拿的实时快照。代码对每根历史 K 线做：

```python
candle_liquidity = self._as_float(item.get('liquidity'), snapshot_liquidity)
candle_fdv = self._as_float(item.get('fdv'), snapshot_fdv)
```

问题在于 Birdeye 的 `/defi/ohlcv` 响应通常只有 `unixTime/o/h/l/c/v`，没有逐根 K 线的 `liquidity`、`fdv`。于是每个历史时间点都会落到 `snapshot_liquidity`——也就是**用今天的流动性回填过去 7 天的每一分钟**。

下游谁在用这两列？

1. `MemeBacktest.evaluate`（`model_core/backtest.py:10-15`）：

   ```python
   liquidity = raw_data['liquidity']
   is_safe = (liquidity > self.min_liq).float()
   position = (signal > 0.85).float() * is_safe
   impact_slippage = self.trade_size / (liquidity + 1e-9)
   ```

   回测判断“能不能买”和“滑点多大”都依赖 `liquidity`。如果每一分钟都是同一个今天的快照，回测看到的流动性曲线是一条（近似）水平线，且包含了“今天还活着、今天流动性还够”这个未来信息——这是一个**前视偏差（lookahead bias）**。
2. `FeatureEngineer` / `MemeIndicators.liquidity_health` 把 `liquidity` 和 `fdv` 压成 `LIQ_SCORE`，模型生成的公式也可能用到它。

更隐蔽的是**幸存者偏差**：候选池来自今天的 trending 榜单；用今天的热门币，拿今天的流动性，去回测过去 7 天的 K 线。能上榜说明至少今天还有热度/流动性，那些曾经热门后来又归零、被下架或流动性枯竭的币根本不会进入训练集。模型学到的高分公式，是在“幸存者样本”上评估出来的。

修正方向：

- 历史 K 线的 `liquidity`/`fdv` 如果拿不到就写 `NULL`，回测时用“当时可得的最近值”或直接跳过需要该字段的样本，不要回填今天的快照；
- 单独采集流动性的时间序列（或至少保存每次采样的 `(time, liquidity)` 快照），回测时按 `time` 做 point-in-time join；
- 训练/回测阶段把 `MIN_LIQUIDITY` 做成特征可用性门槛，并记录数据来源时间戳；
- 在回测报告里显式标注“无前视”的字段与“快照回填”的字段，避免误读。

## 暗坑二：COPY 撞到重复键，整批静默丢弃

`DBManager.batch_insert_ohlcv` 的实现（`data_pipeline/db_manager.py:66-80`）：

```python
async def batch_insert_ohlcv(self, records):
    if not records: return
    async with self.pool.acquire() as conn:
        try:
            await conn.copy_records_to_table(
                'ohlcv',
                records=records,
                columns=['time', 'address', 'open', 'high', 'low', 'close',
                         'volume', 'liquidity', 'fdv', 'source'],
                timeout=60
            )
        except asyncpg.UniqueViolationError:
            pass # 忽略重复
        except Exception as e:
            logger.error(f"Batch insert error: {e}")
```

作者的意图是“忽略重复行”，但 PostgreSQL 的 `COPY` 没有 `ON CONFLICT` 子句，而且**一条 `COPY` 语句是一个原子操作**：只要批里任意一行违反了 `(time, address)` 主键约束，整条 COPY 失败并回滚，批内其他新行也一起没了。异步驱动抛出的就是 `asyncpg.UniqueViolationError`，然后被 `pass` 静默吞掉。

为什么重复几乎必然发生？

- 每次同步拉的是 `now - HISTORY_DAYS` 到 `now` 的 7 天 1 分钟 K 线，`datetime.fromtimestamp(item['unixTime'])` 把时间戳转成分钟级整点时间；
- 第一次运行把历史写进去后，第二次运行（比如 15 分钟后）拉取的窗口与第一次高度重叠，重叠分钟的 `(time, address)` 完全相同；
- 只要一批里出现 1 行重复，这一批 20 个 token 的所有新 K 线都写不进去，日志上只多一行被吞掉的异常（代码没有打日志）。

结果是：**管线看似成功退出，库里却停留在第一次或很早以前的数据**；如果第一次正好没有重复还好，之后每次同步都会大批失败。`StrategyRunner` 每 15 分钟调用一次 `pipeline_sync_daily()`，实盘端拿到的可能是过期数据。

修复方式：不能直接给 `COPY` 加 `ON CONFLICT`，常见做法是先用临时/中间表承接 COPY，再在事务里 `INSERT ... SELECT ... ON CONFLICT DO NOTHING`：

```python
async def upsert_ohlcv(pool, records):
    if not records:
        return 0
    async with pool.acquire() as conn:
        async with conn.transaction():
            await conn.execute("""
                CREATE TEMP TABLE ohlcv_stage (
                    time TIMESTAMP NOT NULL, address TEXT NOT NULL,
                    open DOUBLE PRECISION, high DOUBLE PRECISION,
                    low DOUBLE PRECISION, close DOUBLE PRECISION,
                    volume DOUBLE PRECISION, liquidity DOUBLE PRECISION,
                    fdv DOUBLE PRECISION, source TEXT
                ) ON COMMIT DROP
            """)
            await conn.copy_records_to_table(
                "ohlcv_stage", records=records,
                columns=["time","address","open","high","low","close",
                         "volume","liquidity","fdv","source"],
            )
            status = await conn.execute("""
                INSERT INTO ohlcv
                SELECT time, address, open, high, low, close,
                       volume, liquidity, fdv, source
                FROM ohlcv_stage
                ON CONFLICT (time, address) DO NOTHING
            """)
            # status 形如 "INSERT 0 123"，可返回插入条数用于监控
            return int(status.split()[-1])
```

如果数据量不大，也可以直接 `executemany` 逐行 `INSERT ... ON CONFLICT DO NOTHING`，但牺牲吞吐；折中方案是“临时表 COPY + 一条合并 INSERT”，兼得两者优点。另外请把 `UniqueViolationError` 的计数打出来、指标上报，而不是 `pass`。

## 暗坑三：没接线的代码与不生效的过滤

仓库里有一些“看起来在数据管线里，实际上没有运行”的内容。用 grep 可以很快验证：

```bash
$ grep -rn "DataProcessor\|BirdeyeFetcher\|get_token_details_batch" --include="*.py" .
./data_pipeline/providers/dexscreener.py:14:    async def get_token_details_batch(self, session, addresses):
./data_pipeline/processor.py:5:class DataProcessor:
./data_pipeline/fetcher.py:8:class BirdeyeFetcher:
```

| 文件 | 状态 | 具体问题 |
|------|------|---------|
| `data_pipeline/fetcher.py` | 未被任何模块 import | `BirdeyeFetcher.get_token_history` 返回 8 元组（缺 `liquidity`、`fdv`、`source`），而 `DBManager.batch_insert_ohlcv` 要求 10 列；如果拿它替换 provider，COPY 会直接失败 |
| `data_pipeline/processor.py` | 未被任何模块 import | `clean_ohlcv` 只按 `time` 排序、`ffill()`，没有 `groupby('address')`；多代币混在一起会把 A 币的价格填到 B 币上；`add_basic_factors` 的 rolling 同样缺分组 |
| `data_pipeline/providers/dexscreener.py` | 被 `DataManager.__init__` 实例化但从未调用 | `get_trending_tokens` 和 `get_token_history` 都直接 `return []`；只有 `get_token_details_batch` 有实现，却不在 `DataProvider` 抽象里，也没人调用 |
| `Config.MAX_FDV = float('inf')` | 生效 | 过滤条件 `if fdv > Config.MAX_FDV: continue` 永远不成立；注释里“剔除 WIF/BONK 这种巨无霸”的意图没有落地 |
| `fetcher.py` 的 `days=30` | 未生效 | 真正运行的是 `BirdeyeProvider.get_token_history(days=Config.HISTORY_DAYS)`，默认 7 天；仓库常见的 30 天印象来自这份死代码 |
| 429 处理 | 生效但无上限 | 只处理 429，没有 5xx 重试、没有超时、没有指数退避；`logger.warning` 后立刻 `sleep(2)` 再递归 |
| `upsert_tokens` | 生效但有截断 | 冲突时只更新 `symbol` 和 `last_updated`，不更新 `name/decimals/chain` |

这类死代码在小型研究仓库很常见，但读代码时要特别小心：**不能把“文件存在”当成“功能存在”**。比如 `CATREADME.md` 写“data_pipeline：拉取 Birdeye/DexScreener 的代币与 OHLCV”，实际活跃路径只有 Birdeye；DexScreener 只是预留的骨架，且两个核心方法返回空列表。

另外 `run_pipeline.py:7-9` 检查 `BIRDEYE_API_KEY` 是否为空，但 `DataManager` 初始化时并不校验；真正调用 API 时会拿到 401/403，`get_trending_tokens` 记一条 error 后返回 `[]`，管线的表现是“Raw candidates found: 0 → Tokens selected after filtering: 0 → warning: No tokens passed the filter. Relax constraints in Config.” 容易把鉴权失败误判为过滤太严格。

## 骨架代码：增量写入的可靠姿势

把上面的修正合起来，一个更可靠的数据管线骨架如下（伪代码，重点是事务、去重、可观测性）：

```python
async def sync_ohlcv(pool, provider, tokens):
    inserted, skipped = 0, 0
    async with aiohttp.ClientSession(headers=provider.headers) as session:
        for start in range(0, len(tokens), 20):
            batch = tokens[start:start + 20]
            results = await asyncio.gather(
                *(provider.get_token_history(session, t["address"]) for t in batch),
                return_exceptions=True,
            )
            records = []
            for t, result in zip(batch, results):
                if isinstance(result, Exception):
                    skipped += 1
                    log.warning("fetch failed address={} err={!r}", t["address"], result)
                elif result:
                    records.extend(result)
            if records:
                n = await upsert_ohlcv(pool, records)  # 临时表 COPY + ON CONFLICT DO NOTHING
                inserted += n
                skipped += len(records) - n
    return {"inserted": inserted, "skipped": skipped}
```

要点：

1. **`return_exceptions=True`**：单个请求失败不拖垮整批，但失败会被计数并记录，不会静默消失；
2. **上游没给的历史字段留空**：`get_token_history` 里对 `liquidity`/`fdv` 不要回填当前快照，宁可是 `None`，再由下游决定是否跳过；
3. **中间表 + `ON CONFLICT`**：让重复行被跳过但不丢弃新行，同时返回 `INSERT 0 n` 用于日志和指标（如果连续多次同步 `inserted == 0`，说明数据没更新，应告警）；
4. **鉴权/限流错误显式上报**：区分 401/403/429/5xx，而不是统一返回 `[]`；
5. **配置统一**：`HISTORY_DAYS`、`MIN_LIQUIDITY_USD`、`MAX_FDV` 集中在一个配置里，`MAX_FDV` 给出真实上限（如 `500_000_000`）或在注释里说明“故意不设上限”。

## 本篇小结

- 管线的主流程清晰：Birdeye trending → 过滤 → upsert tokens → 并发拉 7 天 1m OHLCV → 每批 20 个 COPY 入库；TimescaleDB 可选，失败降级到普通表。
- **好代码**：`_as_float` + `.get` 的防御式解析、`Semaphore(20)` 控制并发、分批 `gather` 控制内存、COPY 批量写入、hypertable 失败降级。
- **暗坑一**：历史 K 线的 `liquidity`/`fdv` 用当前 trending 快照回填，回测 `is_safe` 和滑点计算因此带前视与幸存者偏差。
- **暗坑二**：`COPY` 遇到主键重复会整批回滚，`except UniqueViolationError: pass` 吞掉了错误，重叠窗口让后续同步几乎必然静默丢数据；应使用中间表 + `ON CONFLICT DO NOTHING` 并统计插入条数。
- **暗坑三**：`fetcher.py`、`processor.py`、DexScreener 都是未接线或半成品；`MAX_FDV=inf` 使注释里的过滤不生效；429 重试无上限、无其他错误处理。
- 修正优先级：先解决重复键丢数据（否则线上数据不更新），再处理流动性快照前视（否则回测分数不可信），最后清理死代码与配置漂移。

下一篇看公式语言本身：[（三）公式就是程序——18 个 token 的词表和栈式虚拟机](03-formula-vocab-and-vm.md)。
