# Polars 入门（七）：从 pandas 迁移，互操作、性能与七个坑

> 本文基于 Polars 2.2.0，Python 3.12.13。pandas 对比版本为 3.1.2。

系列导航：[Polars 基础使用](index.md) · 上一篇：[惰性查询与执行计划](06-lazy-and-query-plan.md)

## 目录

- [一句话](#一句话)
- [先决定边界](#先决定边界)
- [互操作：to_pandas 与 from_pandas](#互操作to_pandas-与-from_pandas)
- [迁移对照表](#迁移对照表)
- [性能：少写 Python 循环](#性能少写-python-循环)
- [七个坑](#七个坑)
- [迁移清单](#迁移清单)
- [小结](#小结)

## 一句话

**Polars 不是 pandas 2.0，迁移不是换 API，而是换执行模型。** 最稳的策略是混合：Polars 做 ETL 和聚合，pandas 留在 sklearn、matplotlib 等生态边界。

## 先决定边界

不要一上来就把整个项目改成 Polars。先问三个问题：

```mermaid
flowchart TD
    A["已有 pandas 代码"] --> B{"数据规模与查询模式"}
    B -->|"几千行，交互为主"| C["保留 pandas"]
    B -->|"百万行以上，反复 ETL"| D["Polars 做数据管道"]
    D --> E{"下游依赖 pandas 生态?"}
    E -->|"是（sklearn / 绘图 / 报表）"| F["边界处 to_pandas"]
    E -->|"否"| G["全链路 Polars"]
    F --> H["用真实数据基准测试"]
    G --> H
```

判断标准不是「Polars 更酷」，而是：

- 数据量是否已经到了 pandas 内存/速度的痛点？
- 是否有大量重复的读取、过滤、聚合、写文件？
- 团队是否能接受「没有 Index、没有 inplace、表达式优先」的心智模型？
- 下游是否有绕不开的 pandas 生态依赖？

如果前两项答案是「是」，Polars 值得进；如果只是几千行数据做交互分析，pandas 更省事。

## 互操作：to_pandas 与 from_pandas

两个方向各一行：

```python
import pandas as pd
import polars as pl

pdf = pd.DataFrame({"name": ["Alice", "Bob", "Carol"], "score": [90, 85, 77]})
pldf = pl.from_pandas(pdf)

print(pldf)
print(pldf.to_pandas())
```

`from_pandas` 输出：

```text
shape: (3, 2)
┌───────┬───────┐
│ name  ┆ score │
│ ---   ┆ ---   │
│ str   ┆ i64   │
╞═══════╪═══════╡
│ Alice ┆ 90    │
│ Bob   ┆ 85    │
│ Carol ┆ 77    │
└───────┴───────┘
```

`to_pandas` 输出：

```text
    name  score
0  Alice     90
1    Bob     85
2  Carol     77
```

看起来无损，但有两个细节：

**一、pandas 的 Index 不会被带过来。** 默认的 `RangeIndex(0, 1, 2)` 本来就不是数据，丢掉没关系；但如果你用的是有业务含义的索引，它会**静默丢失**：

```python
pdf2 = pdf.copy()
pdf2.index = ["a", "b", "c"]
print(pdf2)
print(pl.from_pandas(pdf2))
```

```text
    name  score
a  Alice     90
b    Bob     85
c  Carol     77
shape: (3, 2)
┌───────┬───────┐
│ name  ┆ score │
│ ---   ┆ ---   │
│ str   ┆ i64   │
╞═══════╪═══════╡
│ Alice ┆ 90    │
│ Bob   ┆ 85    │
│ Carol ┆ 77    │
└───────┴───────┘
```

没有报错，也没有 `index` 列。要保留索引，先把它变成普通列：

```python
print(pl.from_pandas(pdf2.reset_index()))
```

```text
shape: (3, 3)
┌───────┬───────┬───────┐
│ index ┆ name  ┆ score │
│ ---   ┆ ---   ┆ ---   │
│ str   ┆ str   ┆ i64   │
╞═══════╪═══════╪═══════╡
│ a     ┆ Alice ┆ 90    │
│ b     ┆ Bob   ┆ 85    │
│ c     ┆ Carol ┆ 77    │
└───────┴───────┴───────┘
```

**二、null 与 NaN 在边界处可能合并。** pandas 传统上用 `NaN` 表示缺失，Polars 把 `null` 和 `NaN` 分开。默认转换会把 Polars 的 `null` 变成 pandas 的 `NaN`：

```python
p = pl.DataFrame({"x": [1.0, None, float("nan")]})
print(p.to_pandas())
print(pl.from_pandas(p.to_pandas()))
```

```text
     x
0  1.0
1  NaN
2  NaN
shape: (3, 1)
┌──────┐
│ x    │
│ ---  │
│ f64  │
╞══════╡
│ 1.0  │
│ null │
│ null │
└──────┘
```

原来的 `null` 和 `NaN`，一来一回都变成了 `null`——**区分丢了**。如果这个区分重要，用 Arrow 扩展类型：

```python
q = p.to_pandas(use_pyarrow_extension_array=True)
print(q)
print(pl.from_pandas(q))
```

```text
      x
0   1.0
1  <NA>
2   NaN
shape: (3, 1)
┌──────┐
│ x    │
│ ---  │
│ f64  │
╞══════╡
│ 1.0  │
│ null │
│ NaN  │
└──────┘
```

这次 `null` 和 `NaN` 都保住了。代价是 pandas 侧列类型变成 `double[pyarrow]`，部分老代码/库不一定兼容。边界选哪种，取决于下游是否真的区分「缺失」和「不是数」。

## 迁移对照表

| pandas | Polars | 说明 |
|--------|--------|------|
| `df.iloc[0]` | `df.row(0)` / `df[0, "col"]` | Polars 的 `df[0]` 是一行 DataFrame |
| `df.loc[...]` | `filter` + 显式键列 | 没有标签索引，条件写出来 |
| `df["new"] = ...` | `with_columns(...)` | 没有列赋值 |
| `df.drop(..., inplace=True)` | 重新赋值 / `select` / `exclude` | 没有 inplace |
| `df.reset_index()` | 通常不需要；有业务索引时先保留成列 | Polars 没有 Index |
| `df.apply(...)` | 表达式；最后才用 `map_elements` | Python UDF 会拖慢并行 |
| `df.merge(...)` | `df.join(..., how=...)` | 语义类似，参数不同 |
| `df.groupby(...)` | `df.group_by(...)` | 下划线命名 |
| `pd.read_csv(...)` | `pl.read_csv` / `pl.scan_csv` | scan 返回 LazyFrame |
| `df.to_parquet(...)` | `df.write_parquet(...)` | 写法不同，格式相同 |

最重要的一行不是 API 对照，而是：**pandas 的 Index 不是 Polars 的一等公民**。迁移时先把「靠索引表达的信息」变成显式列，后面会少很多麻烦。

## 性能：少写 Python 循环

Polars 的快，来自表达式在 Rust 层向量化、多线程执行。一旦把逻辑塞回 Python，优势就没了。下面是同一个「按数量分档」的两种写法：

```python
big = pl.read_parquet("orders_big.parquet")

def native():
    return (
        big.with_columns(
            tier=pl.when(pl.col("quantity") >= 4)
            .then(pl.lit("high"))
            .otherwise(pl.lit("low"))
        )
        .select("tier")
    )

def udf():
    return (
        big.with_columns(
            tier=pl.col("quantity").map_elements(
                lambda q: "high" if q >= 4 else "low",
                return_dtype=pl.String,
            )
        )
        .select("tier")
    )
```

2,000,000 行，各跑 3 次取最小值（同一台 Apple M3，仅代表这次运行）：

| 写法 | 耗时 |
|------|------|
| `when/then` 表达式 | 0.003 s |
| `map_elements` + Python lambda | 0.135 s |

结果完全一致（`native().equals(udf())` 为 `True`），但 `map_elements` 慢了约 45 倍。原因很直接：它要把每个值转成 Python 对象、调用 lambda、再转回 Arrow，GIL 和对象开销都回来了。

这不是说 `map_elements` 永远不能用。调用外部库、处理复杂嵌套结构、没有原生表达式可用时，它是逃生口。但**先找表达式，找不到再考虑 UDF**。

同样的对比也适用于整表聚合。第 1 篇的 200 万行基准里：

| 操作 | Polars | pandas |
|------|--------|--------|
| 过滤 + 分组聚合 | 0.040 s | 0.178 s |
| 读取 CSV | 0.058 s | 0.051 s |
| 读取 Parquet | 0.021 s | 0.036 s |

Polars 不是每个环节都更快：CSV 解析基本打平。真正的差距在列式聚合和 lazy 查询。迁移前用**你自己的数据**跑一遍，比看任何排行榜都可靠。

## 七个坑

### 坑 1：pandas Index 静默丢失

`pl.from_pandas(pdf)` 不会把 Index 变成列，也不会警告。有业务含义的索引先 `reset_index()`，或者确认它真的不需要保留。

### 坑 2：没有 inplace，也没有列赋值

```python
pldf["double"] = pldf["score"] * 2
```

```text
TypeError: DataFrame object does not support `Series` assignment by index

Use `DataFrame.with_columns`.
```

改成：

```python
pldf = pldf.with_columns(double=pl.col("score") * 2)
```

一开始会觉得啰嗦，习惯之后反而更容易追踪每一步产生了什么新表。

### 坑 3：`df[0]` 不是一行 Series

```python
orders = pl.read_csv("orders.csv", try_parse_dates=True)

print(orders[0].shape)
print(orders[0, "category"])
```

```text
(1, 7)
coffee
```

要一行元组用 `orders.row(0)`；要单个值用 `orders[0, "category"]`。别把 pandas 的 `iloc` 直觉直接搬过来。

### 坑 4：null 和 NaN 在 pandas 边界合并

默认 `to_pandas()` 会把 `null` 变成 `NaN`，再转回来时两者都成了 `null`。需要保留区分就用 `use_pyarrow_extension_array=True`，并确认下游库能处理 Arrow 扩展类型。

### 坑 5：用 `map_elements` 写业务逻辑

上面的基准已经说明：同样逻辑，表达式比 Python UDF 快几十倍。迁移时先做一次「UDF 清查」，能改成 `when/then`、`str.*`、`dt.*` 的都改掉。

### 坑 6：join 的 null 键默认不匹配

pandas 的 merge 通常把缺失键也当作可匹配；Polars 默认 `nulls_equal=False`。两个表都有 `null` 键时，不会自动连上。需要匹配就显式 `nulls_equal=True`，或者先把 null 填成哨兵值。

### 坑 7：提前 collect，放弃 lazy 优化

```python
# 反例：先全量读进内存，再过滤
df = pl.scan_parquet("orders_big.parquet").collect()
df = df.filter(pl.col("status") == "paid")
```

这样 `filter` 发生在 `collect()` 之后，谓词下推和投影下推都失效了。正确写法是把 `filter` / `select` 留在 LazyFrame 上，最后再 `collect()`：

```python
df = (
    pl.scan_parquet("orders_big.parquet")
    .filter(pl.col("status") == "paid")
    .select("order_id", "quantity")
    .collect()
)
```

## 迁移清单

按这个顺序迁移，风险最低：

1. **从边界开始**：先替换读文件、清洗、聚合、写 Parquet 这些 ETL 环节，保留模型训练/绘图在 pandas。
2. **把索引变成列**：`pdf.reset_index()` 后再 `pl.from_pandas`，避免静默丢失。
3. **清查 UDF**：`apply`、`map`、`iterrows` 逐条对照表达式；确实没有原生实现的再保留 `map_elements`。
4. **对齐空值语义**：确认哪些列可能是 null、哪些是 NaN，join 键是否允许 null。
5. **对齐顺序语义**：pandas 的 `groupby` 默认排序，Polars 不保证；需要顺序就显式 `sort` 或 `maintain_order=True`。
6. **用真实数据跑基准**：对比行数、聚合值、耗时和内存峰值，不要只看小样本。
7. **保留回退路径**：边界处 `to_pandas()` 仍然可用，不必一次性删掉 pandas 依赖。

## 小结

- Polars 和 pandas 是两套执行模型，不是同一套 API 的更快实现；
- 互操作能走通，但 Index 会丢、null/NaN 可能合并，要显式处理；
- 表达式优先，`map_elements` 是逃生口，不是日常工具；
- join 的 null 键、group_by 的顺序、lazy 的 collect 时机，是迁移时最容易踩的三个语义坑；
- 最稳的架构是混合：Polars 做数据管道，pandas 守生态边界。

这个系列到这里结束。下一篇可以往两个方向走：用 Polars 写一个完整的 ETL 小项目，或者读 Polars 的查询引擎源码，看优化器到底怎么改写计划。
