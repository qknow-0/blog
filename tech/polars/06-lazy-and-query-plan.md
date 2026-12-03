# Polars 入门（六）：惰性查询与执行计划，让优化器先干活

> 本文基于 Polars 2.2.0，Python 3.12.13。

系列导航：[Polars 基础使用](index.md) · 上一篇：[分组、连接与窗口](05-groupby-joins-windows.md) · 下一篇：[从 pandas 迁移](07-pandas-migration.md)

## 目录

- [一句话](#一句话)
- [eager 与 lazy 是两种执行方式](#eager-与-lazy-是两种执行方式)
- [同一个查询的两张脸](#同一个查询的两张脸)
- [优化器到底做了什么](#优化器到底做了什么)
- [out-of-core 与 streaming](#out-of-core-与-streaming)
- [sink_parquet：不落地也能写](#sink_parquet不落地也能写)
- [collect_all 与 cache](#collect_all-与-cache)
- [常见坑](#常见坑)
- [小结](#小结)

## 一句话

**lazy 不是「晚点算」，是把整张订单先交给优化器，让它决定读哪些列、跳过哪些行、在哪一步聚合，最后才开火。**

## eager 与 lazy 是两种执行方式

同一个过滤，有两种写法：

```python
# eager：立刻读、立刻过滤
df = pl.read_parquet("orders_big.parquet")
result = df.filter(pl.col("status") == "paid").select("order_id", "quantity")

# lazy：先建计划，collect 时才执行
lf = pl.scan_parquet("orders_big.parquet")
result = (
    lf.filter(pl.col("status") == "paid")
    .select("order_id", "quantity")
    .collect()
)
```

| 对比项 | eager | lazy |
|--------|-------|------|
| 入口 | `read_*` | `scan_*` |
| 返回 | `DataFrame` | `LazyFrame` |
| 执行 | 每步立即执行 | `collect()` / `sink_*()` 才执行 |
| 优化 | 局部、有限 | 全局重写计划 |
| 适合 | 探索、小数据 | ETL、大文件、复杂查询 |

eager 不是「错的」。在 Jupyter 里点一步看一步，eager 更直接；但只要查询跨多个步骤、数据大到需要少读几列，lazy 的优势就会显现。

## 同一个查询的两张脸

构造一个带过滤和聚合的 lazy 查询：

```python
lf = (
    pl.scan_parquet("orders_big.parquet")
    .filter(pl.col("status") == "paid", pl.col("city") == "Shanghai")
    .group_by("category")
    .agg(pl.col("quantity").sum())
)
```

看优化后的计划：

```python
print(lf.explain())
```

```text
AGGREGATE[maintain_order: false]
  [col("quantity").sum()] BY [col("category")]
  FROM
  simple π 2/2 ["category", "quantity"]
    Parquet SCAN [orders_big.parquet]
    PROJECT 4/8 COLUMNS
    SELECTION: (col("city") == "Shanghai") & (col("status") == "paid")
    ESTIMATED ROWS: 2000000
```

再看未优化的计划：

```python
print(lf.explain(optimized=False))
```

```text
AGGREGATE[maintain_order: false]
  [col("quantity").sum()] BY [col("category")]
  FROM
  FILTER col("city") == "Shanghai"
  FROM
    FILTER col("status") == "paid"
    FROM
      Parquet SCAN [orders_big.parquet]
      PROJECT */8 COLUMNS
      ESTIMATED ROWS: 2000000
```

差别都在 `Parquet SCAN` 下面：

| 项目 | 未优化 | 优化后 |
|------|--------|--------|
| 读取列 | `PROJECT */8`（全部 8 列） | `PROJECT 4/8`（4 列） |
| 过滤位置 | 扫描之后两个独立 Filter | 下推到扫描节点 `SELECTION` |
| 扫描量 | 全表 | 只读需要的列 + 带过滤条件 |

这两条就是最常被提到的优化：

- **投影下推（projection pushdown）**：只读查询用到的列。这里输出 `category`、`quantity`，过滤用 `city`、`status`，共 4 列；另外 4 列不读。
- **谓词下推（predicate pushdown）**：把 `status = 'paid'`、`city = 'Shanghai'` 推到扫描阶段。Parquet 的 row group 有 min/max 统计，能整块跳过的数据就不读。

SQL 数据库的优化器天天做这些事，Polars 把它们搬到了 DataFrame 上。

## 优化器到底做了什么

Polars 的优化器不是单一规则，而是一串改写。常见的几类：

1. **谓词下推**：把 `filter` 尽量往数据源推，减少中间结果行数；
2. **投影下推**：只保留最终需要的列，减少内存带宽；
3. **切片下推**：`head` / `slice` 尽量早执行；
4. **公共子表达式消除（CSE）**：相同表达式只算一次；
5. **聚合重排**：把能提前的聚合提前，减少后续处理量；
6. **类型/常量折叠**：编译期能算的常量直接算掉。

这些改写不需要你手写。你只需要做对一件事：**尽量用 `scan_*` 构建完整计划，最后再 `collect()`**。一旦提前 `collect()`，优化器就只能看到后面的部分，前面的信息丢了。

```mermaid
flowchart TB
    subgraph Before["优化前"]
        direction LR
        A["scan_parquet<br/>PROJECT */8"] --> B["filter"]
        B --> C["group_by"]
        C --> D["agg"]
        D --> E["collect"]
    end
    subgraph After["优化后"]
        direction LR
        A2["scan_parquet<br/>PROJECT 4/8 + SELECTION"] --> D2["agg"]
        D2 --> E2["结果"]
    end
    Before -.->|"优化器改写"| After
```

一个容易忽略的细节：lazy 的 `head()` 是计划的一部分，位置不同语义就不同。

```python
print(lf.head(3).collect())
```

```text
shape: (3, 2)
┌──────────┬──────────┐
│ category ┆ quantity │
│ ---      ┆ ---      │
│ str      ┆ i64      │
╞══════════╪══════════╡
│ cake     ┆ 229470   │
│ tea      ┆ 232246   │
│ sandwich ┆ 229211   │
└──────────┴──────────┘
```

这里的 `head(3)` 作用在**聚合之后**，所以是「取 3 个品类」，不是「取前 3 行原始数据」。想限制输入，应该把 `head()` 放在 `scan` 之后、聚合之前；想限制输出，就放在最后。位置不同，结果完全不同。

## out-of-core 与 streaming

Polars 2.0 起引入了默认的 out-of-core 行为：当查询需要的内存超过阈值（默认是可用内存的 80%），执行器会分块处理，把中间数据落到磁盘，磁盘预算默认 64 GB。

你也可以显式选择流式引擎：

```python
print(lf.collect(engine="streaming"))
```

```text
shape: (4, 2)
┌──────────┬──────────┐
│ category ┆ quantity │
│ ---      ┆ ---      │
│ str      ┆ i64      │
╞══════════╪══════════╡
│ coffee   ┆ 230564   │
│ tea      ┆ 232246   │
│ sandwich ┆ 229211   │
│ cake     ┆ 229470   │
└──────────┴──────────┘
```

结果和普通 `collect()` 一致，行序可能不同——`group_by` 本来就不保证顺序。

需要说清楚边界：

- Polars 是**单机多线程**，out-of-core 让它在数据大于内存时仍能跑，但它不是分布式系统；
- 数据大到一台机器磁盘都放不下，应该换 DuckDB/ClickHouse/Spark 这类方案；
- 流式执行对算子有支持范围，不是所有查询都能完全流式化；
- 小数据上用 `engine="streaming"` 可能多了一点调度开销，未必更快。

判断是否需要流式，最实用的信号是：数据文件明显大于内存、或者你看到内存峰值接近上限。否则先用默认 `auto`，让 Polars 自己决定。

## sink_parquet：不落地也能写

如果查询结果要写成文件，不一定要先 `collect()` 成 DataFrame：

```python
out = lf.sink_parquet("shanghai_paid.parquet")
print("return:", out)
print(pl.read_parquet("shanghai_paid.parquet"))
```

```text
return: None
shape: (4, 2)
┌──────────┬──────────┐
│ category ┆ quantity │
│ ---      ┆ ---      │
│ str      ┆ i64      │
╞══════════╪══════════╡
│ coffee   ┆ 230564   │
│ tea      ┆ 232246   │
│ sandwich ┆ 229211   │
│ cake     ┆ 229470   │
└──────────┴──────────┘
```

`sink_parquet` 把结果直接流到文件，避免在 Python 里物化整个结果集。默认返回 `None`（立即执行）；需要拿到 LazyFrame 继续编排时，可以传 `lazy=True`。对「读大文件 → 清洗 → 写 Parquet」的 ETL，这是最常用的收尾方式。

## collect_all 与 cache

多个查询共享同一段扫描时，可以一起执行：

```python
a = lf.select(pl.len())
b = lf.select(pl.col("quantity").sum())
print(pl.collect_all([a, b]))
```

这里的 `lf` 已经包含过滤和聚合，结果分别是 4 个分组、921491 件商品。`collect_all` 适合「同一个数据源，多个独立聚合」的报表场景。

如果要复用的是更靠前的中间结果，可以先 `cache()`：

```python
base = pl.scan_parquet("orders_big.parquet").filter(pl.col("status") == "paid")
cached = base.cache()

by_city = cached.group_by("city").agg(pl.len())
by_category = cached.group_by("category").agg(pl.col("quantity").sum())
result = pl.collect_all([by_city, by_category])
```

`cache()` 会把中间结果保留下来，避免两个下游查询各扫一遍源文件。注意：**LazyFrame 本身不是结果**。重复 `collect()` 同一个未缓存的 LazyFrame，会重新执行整条计划；需要复用就 `cache()`，或者把结果物化成 DataFrame。

## 常见坑

1. **提前 `collect()`**。`scan().collect().filter()` 等于放弃下推，先全量读进内存再过滤。
2. **在 lazy 链路里用 Python UDF**。`map_elements` 会把数据转成 Python 对象，既慢又阻断部分优化；能用表达式就用表达式。
3. **`head()` 位置放错**。放在聚合后是「取前 N 个分组」，放在扫描后才是「只读前 N 行」。
4. **以为 lazy 会自动缓存**。同一个 LazyFrame 多次 `collect()` 会重复执行；需要复用用 `cache()`。
5. **在小数据上迷信 streaming**。流式有调度开销，数据不大时默认 `auto` 通常更合适。
6. **把 Polars 当分布式引擎**。out-of-core 解决「大于内存」，不解决「大于单机」。

## 小结

- `scan_*` 构建 LazyFrame，`collect()` 才执行；优化器在两者之间工作；
- 谓词下推、投影下推是 lazy 最大的收益，`explain()` 可以直接看到；
- Polars 2.x 默认按需 out-of-core，`engine="streaming"` 可显式选择；
- `sink_parquet` 直接写文件，避免物化结果；
- LazyFrame 不是缓存，复用前考虑 `cache()` / `collect_all()`；
- 单机多线程 + out-of-core，不是分布式。

下一篇换视角：如果你已经有大量 pandas 代码，怎么迁移、哪些地方不要迁、互操作时有哪些坑。
