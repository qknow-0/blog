# Polars 入门（一）：为什么需要另一个 DataFrame

> 本文基于 Polars 2.2.0，Python 3.12.13。对比环境为 pandas 3.1.2、pyarrow 26.0.1，机器是 Apple M3（8 核 / 16 GB）。

系列导航：[Polars 基础使用](index.md) · 下一篇：[DataFrame 与 Series](02-dataframe-basics.md)

## 目录

- [一句话](#一句话)
- [先看一个真实的工作流](#先看一个真实的工作流)
- [pandas 的问题不是慢](#pandas-的问题不是慢)
- [Polars 的三层设计](#polars-的三层设计)
  - [第一层：Arrow 列式内存](#第一层arrow-列式内存)
  - [第二层：Expression 表达式](#第二层expression-表达式)
  - [第三层：Lazy 与优化器](#第三层lazy-与优化器)
- [实测：200 万行订单](#实测200-万行订单)
- [安装与第一个程序](#安装与第一个程序)
- [什么时候不该用 Polars](#什么时候不该用-polars)
- [小结](#小结)

## 一句话

Polars 是一个用 Rust 写的**列式 DataFrame 查询引擎**。你用表达式描述「要算什么」，它负责把计算拆到多核上跑；数据只在调用 `collect()` 或立即执行的方法时才真正流动。

它常被介绍成「更快的 pandas」，但这个说法会误导人。pandas 的核心是**带索引的表格 + 大量 Python 方法**；Polars 的核心是**表达式 + 查询计划 + 执行引擎**。两者都能处理表格，但心智模型不同。

## 先看一个真实的工作流

假设有五笔咖啡订单，要按城市汇总收入：

```python
import polars as pl

sales = pl.DataFrame({
    "city": ["Shanghai", "Beijing", "Shanghai", "Shenzhen", "Beijing"],
    "category": ["coffee", "tea", "cake", "coffee", "coffee"],
    "revenue": [57.0, 18.0, 105.0, 28.5, 60.0],
})

result = (
    sales.group_by("city")
    .agg(pl.col("revenue").sum().alias("revenue"))
    .sort("revenue", descending=True)
)
print(result)
```

输出：

```text
shape: (3, 2)
┌──────────┬─────────┐
│ city     ┆ revenue │
│ ---      ┆ ---     │
│ str      ┆ f64     │
╞══════════╪═════════╡
│ Shanghai ┆ 162.0   │
│ Beijing  ┆ 78.0    │
│ Shenzhen ┆ 28.5    │
└──────────┴─────────┘
```

这段代码里有三个关键角色：

- `pl.col("revenue").sum()` 不是立刻求和，而是描述「把 revenue 这一列求和」的**表达式**；
- `group_by("city").agg(...)` 给表达式一个**上下文**：每个城市一组，分别执行；
- `.sort(...)` 是在结果上继续描述顺序。

整条链直到 `print(result)` 之前，Polars 都有机会重写、合并、并行化这些步骤。这就是它和 pandas 最根本的区别。

## pandas 的问题不是慢

pandas 非常成功，生态也远比 Polars 成熟。说「pandas 慢」既不公平，也不准确——读一个几百 MB 的 CSV，pandas 往往和 Polars 打平。真正的问题在**执行模型**，规模上来之后才逐渐暴露：

| 维度 | pandas | Polars |
|------|--------|--------|
| 行标签 | 有 Index，运算自动对齐 | 没有 Index，行就是位置 |
| 计算描述 | 方法调用、`apply`、Python 循环 | Expression 表达式树 |
| 执行时机 | 默认立即执行 | eager / lazy 两种，lazy 先优化再执行 |
| 并行 | 多数操作单线程 | 按列、按块多线程 |
| 内存布局 | NumPy / Arrow 混合 | Arrow 列式内存 |
| 缺失值 | `NaN`、`None`、`NaT` 多套语义 | `null` 与 `NaN` 分开 |

具体来说：

1. **隐式索引**。pandas 的 Index 很方便，但两个 DataFrame 相加时会自动按标签对齐，排错时经常要问「这个 NaN 是数据缺失，还是索引没对上？」Polars 干脆不要索引——要按键连接就显式 `join`，要排序就显式 `sort`，每一步都看得见。
2. **Python 层的逐行逻辑**。`apply`、`iterrows`、`map` 最终都要回到 Python 解释器，GIL 和对象开销把并行度吃掉了。Polars 的表达式在 Rust 层执行，向量化、多线程。
3. **可变对象**。pandas 支持 `inplace=True` 和列赋值，代码读起来短，但调用链一长就难追踪「到底哪一步改了原表」。Polars 的 DataFrame 是不可变的，每次变换返回新对象，天然适合链式流水线。
4. **单机内的并行**。pandas 3.x 在字符串等路径上引入了 Arrow 后端，但整体仍以单线程为主。Polars 从设计之初就把「多核」当默认前提。

所以更准确的说法是：**pandas 是「表格 + 方法库」，Polars 是「表格 + 查询引擎」**。小数据、强交互、依赖 sklearn/matplotlib 的场景，pandas 仍然更顺手；数据清洗、聚合、ETL 这类「把一张表变成另一张表」的工作，Polars 的模型更合适。

## Polars 的三层设计

```mermaid
flowchart LR
    A["Python API<br/>pl.col / pl.scan_* / group_by"] --> B["逻辑计划<br/>Logical Plan"]
    B --> C["优化器<br/>谓词下推 / 投影下推 / CSE"]
    C --> D{"执行引擎"}
    D -->|"in-memory"| E["Arrow 列式内存<br/>多线程执行"]
    D -->|"streaming / OOC"| F["分块执行<br/>必要时落盘"]
    E --> G["DataFrame 结果"]
    F --> G
```

### 第一层：Arrow 列式内存

Polars 的列不是 Python 对象列表，而是 Arrow 兼容的列式缓冲区：

- 数值列是连续的 `int64` / `float64` 数组；
- 字符串列是 UTF-8 字节缓冲区 + 偏移量数组；
- 每列带一个 null bitmap，标记哪些位置为空。

列式布局带来两个直接好处：**同一列的数据在内存里连续**，CPU 缓存命中率高，也方便 SIMD；**每一列的类型一致**，不需要像 Python 列表那样为每个元素保存类型信息。

Arrow 还意味着互操作成本低。Polars 和 pandas、DuckDB、PyArrow 之间可以共享一部分内存，不必把所有数据序列化成 Python 对象。后面的 IO 文章会看到，Parquet 之所以是 Polars 的「主场」，就是因为它本身就是列式格式。

没有 Index 也是这一层的结果：DataFrame 就是一组等长的列，行号只是位置，不是数据的一部分。

### 第二层：Expression 表达式

表达式是 Polars 最值得先学会的东西。`pl.col("revenue")` 返回的不是一列数据，而是一个**表达式对象**：

```python
import polars as pl

print(pl.col("revenue") + 1)
```

输出：

```text
[(col("revenue")) + (dyn int: 1)]
```

它描述的是一棵树：`col("revenue")` 是一个叶子节点，`+ 1` 是一个运算节点。真正执行时，Polars 把这棵树交给引擎，按列批量计算。

表达式的好处是**同一份配方可以放进不同上下文**：

```python
revenue = pl.col("quantity") * pl.col("unit_price")

# 上下文 1：选择并计算
df.select(revenue.alias("revenue"))

# 上下文 2：先过滤，再计算
df.filter(revenue > 60)

# 上下文 3：分组后聚合
df.group_by("category").agg(revenue.sum())
```

同样的表达式，在 `select` 里是投影，在 `filter` 里是布尔掩码，在 `agg` 里是聚合函数。这种「描述与执行分离」让优化器有机会做公共子表达式消除（CSE），也避免了 pandas 里「先建临时列、再删临时列」的中间状态。

### 第三层：Lazy 与优化器

Polars 有两套 API：

- **eager**：`pl.read_csv(...)` 立刻读进内存，后续方法立刻执行，适合交互式探索；
- **lazy**：`pl.scan_csv(...)` / `pl.scan_parquet(...)` 只记录计划，调用 `.collect()` 才执行，适合生产流水线。

lazy 的价值不在「延迟」，而在**优化器能看到全貌**。例如：

```python
lf = (
    pl.scan_parquet("orders_big.parquet")
    .filter(pl.col("status") == "paid", pl.col("city") == "Shanghai")
    .select("order_id", "category", "quantity", "unit_price")
)
print(lf.explain())
```

输出（Polars 2.2.0）：

```text
simple π 4/4 ["order_id", "category", ... 2 other columns]
  Parquet SCAN [orders_big.parquet]
  PROJECT 6/8 COLUMNS
  SELECTION: (col("city") == "Shanghai") & (col("status") == "paid")
  ESTIMATED ROWS: 2000000
```

注意 `Parquet SCAN` 下面的两行：

- `PROJECT 6/8 COLUMNS`：只读查询真正需要的 6 列（4 个输出列 + 2 个过滤列），另外 2 列不读；
- `SELECTION`：过滤条件下推到扫描阶段，不满足条件的行组直接跳过。

如果先 `collect()` 再 `filter`，优化器就看不到了，所有列都要读进内存再筛。这是 lazy 最常见的用法差异。

Polars 2.0 起，执行引擎默认按需启用 **out-of-core**：当数据量超过可用内存阈值（默认 80%）时，会分块处理并落盘，磁盘预算默认 64 GB。也可以显式选择：

```python
lf.collect(engine="streaming")
```

它仍然是单机多线程引擎，不是分布式集群。数据大到一台机器放不下时，应该考虑 DuckDB/ClickHouse/Spark，而不是把 Polars 当分布式系统用。

## 实测：200 万行订单

为了不凭感觉讲性能，我生成了一份 200 万行的订单数据：

| 属性 | 值 |
|------|-----|
| 行数 | 2,000,000 |
| 列数 | 8（订单、客户、城市、品类、数量、单价、时间、状态） |
| CSV 大小 | 135.2 MB |
| Parquet 大小 | 27.2 MB |
| 内存估算 | 108.2 MB |

测试方式：每个操作先热身一轮，再跑 3 次取最小值。同一台机器、同一份文件，pandas 3.1.2 / Polars 2.2.0：

| 操作 | Polars | pandas | 观察 |
|------|--------|--------|------|
| 读取 CSV | 0.058 s | 0.051 s | 打平，CSV 解析不是 Polars 的绝对优势 |
| 读取 Parquet | 0.021 s | 0.036 s | 列式格式 + 并行读取 |
| 过滤 + 分组聚合 | 0.040 s | 0.178 s | 表达式引擎 + 多线程 |
| 同样的查询走 lazy | 0.015 s | — | 投影 / 谓词下推，只读需要的列 |

<details>
<summary>复现这份 200 万行数据</summary>

```python
import numpy as np
import polars as pl

rng = np.random.default_rng(42)
n = 2_000_000
cities = np.array(["Shanghai", "Beijing", "Shenzhen", "Hangzhou", "Chengdu", "Wuhan"])
categories = np.array(["coffee", "tea", "cake", "sandwich"])
prices = np.array([18.0, 28.5, 35.0, 30.0])
seconds = rng.integers(0, 365 * 24 * 3600, n)
ts = (
    np.datetime64("2026-01-01T00:00:00")
    + seconds.astype("timedelta64[s]")
).astype("datetime64[us]")

df = pl.DataFrame({
    "order_id": np.arange(1, n + 1, dtype=np.int64),
    "customer_id": rng.integers(1, 200_001, n, dtype=np.int64),
    "city": cities[rng.integers(0, len(cities), n)],
    "category": categories[rng.integers(0, len(categories), n)],
    "quantity": rng.integers(1, 6, n, dtype=np.int64),
    "unit_price": prices[rng.integers(0, len(prices), n)],
    "ordered_at": ts,
    "status": np.where(rng.random(n) < 0.92, "paid", "refunded"),
})
df.write_csv("orders_big.csv")
df.write_parquet("orders_big.parquet")
```

</details>

关键代码：

```python
# Polars：eager
df = pl.read_parquet("orders_big.parquet")
out = (
    df.filter(pl.col("status") == "paid")
    .with_columns(revenue=pl.col("quantity") * pl.col("unit_price"))
    .group_by("city", "category")
    .agg(pl.col("revenue").sum())
    .sort("revenue", descending=True)
)

# Polars：lazy
out_lazy = (
    pl.scan_parquet("orders_big.parquet")
    .filter(pl.col("status") == "paid")
    .with_columns(revenue=pl.col("quantity") * pl.col("unit_price"))
    .group_by("city", "category")
    .agg(pl.col("revenue").sum())
    .sort("revenue", descending=True)
    .collect()
)
```

这组数字最值得注意的不是「Polars 快 4 倍」，而是：

- **CSV 读取打平**。Polars 不会因为用 Rust 写就自动赢过 pandas；
- **Parquet + 聚合明显更快**。这是列式存储和表达式引擎共同作用的结果；
- **lazy 比 eager 快**。因为扫描阶段就只读 5/8 列，还提前过滤了行，不是把所有数据搬进内存再算。

这只是微基准，换机器、换数据分布、换文件系统，数字都会变。正确的做法是：**拿你自己的数据、你自己的查询跑一遍**，而不是看别人的排行榜。

## 安装与第一个程序

用 uv：

```bash
uv add polars
# 需要和 pandas / pyarrow 互操作时
uv add "polars[pandas,pyarrow]"
```

或用 pip：

```bash
pip install polars
```

Polars 2.2.0 的 extras 很多，按需安装即可，不必上 `polars[all]`。基础 DataFrame 功能不需要 pandas、pyarrow 或 numpy。

验证版本：

```bash
$ python -c "import polars as pl; print(pl.__version__)"
2.2.0
```

第一个完整程序：

```python
import polars as pl

df = pl.DataFrame({
    "name": ["Alice", "Bob", "Carol"],
    "score": [90, 85, 77],
})

print(df.filter(pl.col("score") >= 80))
print(df.select(pl.col("score").mean().alias("avg_score")))
```

输出：

```text
shape: (2, 2)
┌───────┬───────┐
│ name  ┆ score │
│ ---   ┆ ---   │
│ str   ┆ i64   │
╞═══════╪═══════╡
│ Alice ┆ 90    │
│ Bob   ┆ 85    │
└───────┴───────┘
shape: (1, 1)
┌───────────┐
│ avg_score │
│ ---       │
│ f64       │
╞═══════════╡
│ 84.0      │
└───────────┘
```

## 什么时候不该用 Polars

Polars 不是万能替换：

- **数据很小、交互为主**：几千行数据、Jupyter 里边看边改，pandas 的生态和调试体验更成熟；
- **依赖 pandas 生态**：scikit-learn、matplotlib、statsmodels 等库的入口仍然是 pandas/numpy，强行全链路 Polars 只会增加转换成本；
- **大量 Python 自定义逻辑**：如果每个值都要调用一个 Python 函数，`map_elements` 会把并行优势吐回去，这种情况下 pandas + 向量化可能更直接；
- **需要分布式**：Polars 是单机多线程 + out-of-core，不是 Spark 的替代品；
- **需要事务和并发写入**：它是分析引擎，不是 OLTP 数据库。

更现实的用法是**混合架构**：Polars 负责 ETL、聚合、特征工程，到了模型训练/绘图边界再 `to_pandas()`。第 7 篇会专门讲这条边界怎么划。

## 小结

- Polars 的核心不是「Rust 写的 pandas」，而是 **Arrow 列式内存 + Expression + Lazy 优化器** 三层设计；
- 它没有 Index，所有操作显式表达，适合链式数据流水线；
- CSV 读取不一定更快，真正的优势在列式格式、聚合、惰性查询和多线程执行；
- 单机多线程 + out-of-core，不是分布式系统。

下一篇从最基础的对象开始：DataFrame 和 Series 到底怎么组织数据，以及为什么 Polars 的「不可变」不是缺点。
