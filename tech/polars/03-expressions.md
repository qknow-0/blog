# Polars 入门（三）：表达式系统，写配方而不是写循环

> 本文基于 Polars 2.2.0，Python 3.12.13。

系列导航：[Polars 基础使用](index.md) · 上一篇：[DataFrame 与 Series](02-dataframe-basics.md) · 下一篇：[数据读写与类型](04-io-and-types.md)

## 目录

- [一句话](#一句话)
- [表达式不是数据](#表达式不是数据)
- [三个上下文](#三个上下文)
- [复用同一份配方](#复用同一份配方)
- [条件表达式](#条件表达式)
- [字符串与日期](#字符串与日期)
- [选择器](#选择器)
- [常见坑](#常见坑)
- [小结](#小结)

## 一句话

表达式是**对一列或多列「要算什么」的描述**，不是数据本身。你写配方，Polars 决定在哪一列、哪一批数据、哪个线程上执行。

## 表达式不是数据

在 pandas 里，`df["price"] * 2` 会立刻算出结果。在 Polars 里，`pl.col("price") * 2` 只是构造了一棵表达式树：

```python
import polars as pl

print(pl.col("revenue") + 1)
```

输出：

```text
[(col("revenue")) + (dyn int: 1)]
```

`col("revenue")` 是叶子节点，`+ 1` 是父节点。表达式没有绑定任何 DataFrame，也没有读取任何数据。它要等到被放进 `select`、`with_columns`、`filter` 或 `agg` 里，才真正执行。

这个设计带来三个好处：

1. **可复用**：同一个表达式可以放进不同上下文；
2. **可优化**：优化器能看到整棵树，做公共子表达式消除、谓词下推；
3. **可并行**：执行器按列/按块拆分，不需要 Python 层逐行调度。

可以把它想成一张配方卡：上面写着「取 quantity 列，乘以 unit_price 列，再加 1」，但没说是哪家店的哪批货。配方本身不产生结果，执行时才把配方套到具体数据上。

## 三个上下文

看同一个表达式在三种上下文里的行为：

```python
import polars as pl

df = pl.read_csv("orders.csv", try_parse_dates=True)

revenue = (pl.col("quantity") * pl.col("unit_price")).alias("revenue")

# 上下文 1：投影
print(df.select("order_id", "category", revenue))
```

输出：

```text
shape: (8, 3)
┌──────────┬──────────┬─────────┐
│ order_id ┆ category ┆ revenue │
│ ---      ┆ ---      ┆ ---     │
│ i64      ┆ str      ┆ f64     │
╞══════════╪══════════╪═════════╡
│ 1001     ┆ coffee   ┆ 57.0    │
│ 1002     ┆ tea      ┆ 18.0    │
│ 1003     ┆ cake     ┆ 105.0   │
│ 1004     ┆ coffee   ┆ 28.5    │
│ 1005     ┆ tea      ┆ 72.0    │
│ 1006     ┆ cake     ┆ 70.0    │
│ 1007     ┆ coffee   ┆ 60.0    │
│ 1008     ┆ tea      ┆ 54.0    │
└──────────┴──────────┴─────────┘
```

```python
# 上下文 2：过滤
print(df.filter(revenue > 60).select("order_id", "category", revenue))
```

输出：

```text
shape: (3, 3)
┌──────────┬──────────┬─────────┐
│ order_id ┆ category ┆ revenue │
│ ---      ┆ ---      ┆ ---     │
│ i64      ┆ str      ┆ f64     │
╞══════════╪══════════╪═════════╡
│ 1003     ┆ cake     ┆ 105.0   │
│ 1005     ┆ tea      ┆ 72.0    │
│ 1006     ┆ cake     ┆ 70.0    │
└──────────┴──────────┴─────────┘
```

```python
# 上下文 3：分组聚合
print(
    df.group_by("category")
    .agg(revenue.sum().alias("revenue"))
    .sort("revenue", descending=True)
)
```

输出：

```text
shape: (3, 2)
┌──────────┬─────────┐
│ category ┆ revenue │
│ ---      ┆ ---     │
│ str      ┆ f64     │
╞══════════╪═════════╡
│ cake     ┆ 175.0   │
│ coffee   ┆ 145.5   │
│ tea      ┆ 144.0   │
└──────────┴─────────┘
```

同一份 `revenue` 配方：

- 在 `select` 里是**投影**：算出新列；
- 在 `filter` 里是**布尔掩码**：算出每行是否保留；
- 在 `agg` 里是**聚合输入**：每个分组求和。

这就是「写配方」的意思。你不需要为三种场景写三套代码，也不需要先建临时列再删掉。

```mermaid
flowchart LR
    E["表达式<br/>quantity * unit_price"] --> S["select<br/>投影"]
    E --> W["with_columns<br/>新增/替换列"]
    E --> F["filter<br/>布尔掩码"]
    E --> G["group_by.agg<br/>分组聚合"]
    E --> O["over<br/>窗口计算"]
    S --> R["新 DataFrame"]
    W --> R
    F --> R
    G --> R
    O --> R
```

## 复用同一份配方

把表达式赋给变量，是 Polars 代码保持可读性的关键：

```python
revenue = (pl.col("quantity") * pl.col("unit_price")).alias("revenue")
is_paid = pl.col("status") == "paid"

result = (
    df.filter(is_paid)
    .with_columns(revenue)
    .group_by("category")
    .agg(revenue.sum().alias("revenue"))
    .sort("revenue", descending=True)
)
```

这比在每一步重复写 `pl.col("quantity") * pl.col("unit_price")` 更好维护：单价字段改了名、折扣逻辑变了，只改一处。

注意 `.alias("revenue")` 的位置。Polars 的表达式默认继承最左边输入列的名字，`quantity * unit_price` 默认叫 `quantity`。`alias` 不只是改显示名，它也决定了后续 `select`、`with_columns` 输出的列名。

## 条件表达式

Polars 没有 `np.where`，用 `pl.when().then().otherwise()`：

```python
print(
    df.with_columns(revenue)
    .with_columns(
        tier=pl.when(pl.col("revenue") >= 80)
        .then(pl.lit("high"))
        .when(pl.col("revenue") >= 50)
        .then(pl.lit("mid"))
        .otherwise(pl.lit("low"))
    )
    .select("order_id", "revenue", "tier")
)
```

输出：

```text
shape: (8, 3)
┌──────────┬─────────┬──────┐
│ order_id ┆ revenue ┆ tier │
│ ---      ┆ ---     ┆ ---  │
│ i64      ┆ f64     ┆ str  │
╞══════════╪═════════╪══════╡
│ 1001     ┆ 57.0    ┆ mid  │
│ 1002     ┆ 18.0    ┆ low  │
│ 1003     ┆ 105.0   ┆ high │
│ 1004     ┆ 28.5    ┆ low  │
│ 1005     ┆ 72.0    ┆ mid  │
│ 1006     ┆ 70.0    ┆ mid  │
│ 1007     ┆ 60.0    ┆ mid  │
│ 1008     ┆ 54.0    ┆ mid  │
└──────────┴─────────┴──────┘
```

`when/then/otherwise` 是按顺序匹配的：先判断 `>= 80`，不满足再判断 `>= 50`，最后落到 `otherwise`。`pl.lit("high")` 把 Python 字符串提升成表达式常量；如果直接写 `"high"`，Polars 也会自动转，但显式 `lit` 更清楚。

## 字符串与日期

Polars 把字符串、日期、列表等操作放进独立的 namespace，用 `.str`、`.dt`、`.list` 访问：

```python
print(
    df.select(
        pl.col("category").str.to_uppercase().alias("category_upper"),
        pl.col("category").str.len_chars().alias("name_len"),
        pl.col("status").str.starts_with("pa").alias("starts_with_pa"),
    )
)
```

输出：

```text
shape: (8, 3)
┌────────────────┬──────────┬────────────────┐
│ category_upper ┆ name_len ┆ starts_with_pa │
│ ---            ┆ ---      ┆ ---            │
│ str            ┆ u32      ┆ bool           │
╞════════════════╪══════════╪════════════════╡
│ COFFEE         ┆ 6        ┆ true           │
│ TEA            ┆ 3        ┆ true           │
│ CAKE           ┆ 4        ┆ true           │
│ COFFEE         ┆ 6        ┆ false          │
│ TEA            ┆ 3        ┆ true           │
│ CAKE           ┆ 4        ┆ false          │
│ COFFEE         ┆ 6        ┆ true           │
│ TEA            ┆ 3        ┆ true           │
└────────────────┴──────────┴────────────────┘
```

日期列上可以继续取日期、星期、小时、格式化：

```python
print(
    df.select(
        pl.col("ordered_at").dt.date().alias("day"),
        pl.col("ordered_at").dt.weekday().alias("weekday"),
        pl.col("ordered_at").dt.hour().alias("hour"),
        pl.col("ordered_at").dt.strftime("%Y-%m").alias("month"),
    )
)
```

输出：

```text
shape: (8, 4)
┌────────────┬─────────┬──────┬─────────┐
│ day        ┆ weekday ┆ hour ┆ month   │
│ ---        ┆ ---     ┆ ---  ┆ ---     │
│ date       ┆ i8      ┆ i8   ┆ str     │
╞════════════╪═════════╪══════╪═════════╡
│ 2026-11-01 ┆ 7       ┆ 9    ┆ 2026-11 │
│ 2026-11-01 ┆ 7       ┆ 10   ┆ 2026-11 │
│ 2026-11-02 ┆ 1       ┆ 14   ┆ 2026-11 │
│ 2026-11-03 ┆ 2       ┆ 8    ┆ 2026-11 │
│ 2026-11-04 ┆ 3       ┆ 19   ┆ 2026-11 │
│ 2026-11-05 ┆ 4       ┆ 12   ┆ 2026-11 │
│ 2026-11-06 ┆ 5       ┆ 16   ┆ 2026-11 │
│ 2026-11-07 ┆ 6       ┆ 11   ┆ 2026-11 │
└────────────┴─────────┴──────┴─────────┘
```

`weekday()` 按 ISO 标准：周一 = 1，周日 = 7。2026-11-01 是周日，所以是 7；11-02 是周一，所以是 1。这个细节在按周聚合时很容易错一天。

## 选择器

当表很宽、又不想一列一列写列名时，用 `polars.selectors`：

```python
import polars.selectors as cs

print(
    df.select(
        cs.numeric().exclude("order_id", "customer_id").mul(2).name.suffix("_x2")
    )
)
```

输出：

```text
shape: (8, 2)
┌─────────────┬───────────────┐
│ quantity_x2 ┆ unit_price_x2 │
│ ---         ┆ ---           │
│ i64         ┆ f64           │
╞═════════════╪═══════════════╡
│ 4           ┆ 57.0          │
│ 2           ┆ 36.0          │
│ 6           ┆ 70.0          │
│ 2           ┆ 57.0          │
│ 8           ┆ 36.0          │
│ 4           ┆ 70.0          │
│ 4           ┆ 60.0          │
│ 6           ┆ 36.0          │
└─────────────┴───────────────┘
```

选择器表达的是「哪几列」：

- `cs.numeric()`：所有数值列；
- `.exclude("order_id", "customer_id")`：排除 ID；
- `.mul(2)`：对选中的每一列做同一个表达式；
- `.name.suffix("_x2")`：批量改输出列名。

同样的批量操作也可以直接用 `pl.col` 的正则匹配：

```python
print(df.select(pl.col("^.*_id$")))
```

这会选中 `order_id` 和 `customer_id`。列名有规律时，正则比手写列表更稳。

## 常见坑

1. **同一个 `with_columns` 里的表达式看不到同批次新建的列**。`with_columns(revenue=..., tier=pl.when(pl.col("revenue")...))` 会报 `ColumnNotFoundError`，因为 `revenue` 是这条语句要新增的，不是输入列。拆成两次 `with_columns`，或者把 `revenue` 的表达式直接内联进 `tier`。
2. **条件表达式默认继承左列名**。不加 `alias`，`quantity * unit_price` 的输出列名通常是 `quantity`，后续再引用容易混。重要中间列都显式命名。
3. **`&&` / `||` 不适用**。Polars 表达式用 `&`、`|`、`~`，并且每个比较都要加括号。
4. **`weekday()` 从周一开始**，不是周日；跨周统计时先确认边界。
5. **表达式不要提前转成 Python 列表**。一旦 `to_list()` 再写循环，优化器和多线程都帮不上忙。

## 小结

- 表达式是描述，不是数据；它要放进上下文才执行；
- `select`、`with_columns`、`filter`、`group_by.agg`、`over` 是同一个表达式的不同舞台；
- 用变量复用表达式，用 `alias` 明确命名；
- 字符串、日期、列表各有 namespace，选择器可以批量处理宽表；
- 同一批 `with_columns` 里的表达式互相看不见，需要分步或内联。

下一篇离开「内存里的表」，讲数据怎么进来、怎么出去：CSV、Parquet、JSON，以及 null 和 NaN 的区别。
