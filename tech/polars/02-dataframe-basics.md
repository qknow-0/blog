# Polars 入门（二）：DataFrame 与 Series，先把数据装进列里

> 本文基于 Polars 2.2.0，Python 3.12.13。示例沿用系列中的咖啡订单数据。

系列导航：[Polars 基础使用](index.md) · 上一篇：[为什么需要另一个 DataFrame](01-why-polars.md) · 下一篇：[表达式系统](03-expressions.md)

## 目录

- [一句话](#一句话)
- [准备一份数据](#准备一份数据)
- [DataFrame 是什么](#dataframe-是什么)
- [读进来先看什么](#读进来先看什么)
- [选择、过滤、增加列](#选择过滤增加列)
- [行访问：别把 DataFrame 当二维数组](#行访问别把-dataframe-当二维数组)
- [不可变：没有 inplace](#不可变没有-inplace)
- [Series：一列也是一个对象](#series一列也是一个对象)
- [常见坑](#常见坑)
- [小结](#小结)

## 一句话

**DataFrame 是一排等长的列，Series 是其中一列。** 行号只是位置，不是数据的一部分——这是从 pandas 切到 Polars 时最先要换掉的观念。

## 准备一份数据

后面几篇都会用这份 `orders.csv`：

```csv
order_id,customer_id,category,quantity,unit_price,ordered_at,status
1001,1,coffee,2,28.5,2026-11-01 09:15:00,paid
1002,2,tea,1,18.0,2026-11-01 10:02:00,paid
1003,1,cake,3,35.0,2026-11-02 14:30:00,paid
1004,3,coffee,1,28.5,2026-11-03 08:45:00,refunded
1005,4,tea,4,18.0,2026-11-04 19:20:00,paid
1006,5,cake,2,35.0,2026-11-05 12:10:00,pending
1007,2,coffee,2,30.0,2026-11-06 16:05:00,paid
1008,1,tea,3,18.0,2026-11-07 11:40:00,paid
```

读入时加 `try_parse_dates=True`，让 Polars 把 `ordered_at` 从字符串解析成 `Datetime`：

```python
import polars as pl

df = pl.read_csv("orders.csv", try_parse_dates=True)
print(df)
```

输出：

```text
shape: (8, 7)
┌──────────┬─────────────┬──────────┬──────────┬────────────┬─────────────────────┬──────────┐
│ order_id ┆ customer_id ┆ category ┆ quantity ┆ unit_price ┆ ordered_at          ┆ status   │
│ ---      ┆ ---         ┆ ---      ┆ ---      ┆ ---        ┆ ---                 ┆ ---      │
│ i64      ┆ i64         ┆ str      ┆ i64      ┆ f64        ┆ datetime[μs]        ┆ str      │
╞══════════╪═════════════╪══════════╪══════════╪════════════╪═════════════════════╪══════════╡
│ 1001     ┆ 1           ┆ coffee   ┆ 2        ┆ 28.5       ┆ 2026-11-01 09:15:00 ┆ paid     │
│ 1002     ┆ 2           ┆ tea      ┆ 1        ┆ 18.0       ┆ 2026-11-01 10:02:00 ┆ paid     │
│ 1003     ┆ 1           ┆ cake     ┆ 3        ┆ 35.0       ┆ 2026-11-02 14:30:00 ┆ paid     │
│ 1004     ┆ 3           ┆ coffee   ┆ 1        ┆ 28.5       ┆ 2026-11-03 08:45:00 ┆ refunded │
│ 1005     ┆ 4           ┆ tea      ┆ 4        ┆ 18.0       ┆ 2026-11-04 19:20:00 ┆ paid     │
│ 1006     ┆ 5           ┆ cake     ┆ 2        ┆ 35.0       ┆ 2026-11-05 12:10:00 ┆ pending  │
│ 1007     ┆ 2           ┆ coffee   ┆ 2        ┆ 30.0       ┆ 2026-11-06 16:05:00 ┆ paid     │
│ 1008     ┆ 1           ┆ tea      ┆ 3        ┆ 18.0       ┆ 2026-11-07 11:40:00 ┆ paid     │
└──────────┴─────────────┴──────────┴──────────┴────────────┴─────────────────────┴──────────┘
```

`shape: (8, 7)` 是 8 行 7 列；第三行的 `i64`、`str`、`f64`、`datetime[μs]` 是每一列的 dtype。

## DataFrame 是什么

可以把 DataFrame 想成一排**等长的货架**：

```mermaid
flowchart TB
    DF["DataFrame<br/>8 行 × 7 列"] --> C1["Series: order_id<br/>Int64"]
    DF --> C2["Series: customer_id<br/>Int64"]
    DF --> C3["Series: category<br/>String"]
    DF --> C4["Series: quantity<br/>Int64"]
    DF --> C5["Series: unit_price<br/>Float64"]
    DF --> C6["Series: ordered_at<br/>Datetime"]
    DF --> C7["Series: status<br/>String"]
```

- 每一列是一个 `Series`，有自己的名字和 dtype；
- 所有列长度相同，第 0 行就是每一列的第 0 个元素；
- 没有 pandas 那种 Index，行号只是位置。

这个设计有两个直接结果：

1. **列操作是主角**。选列、算列、按列聚合都很自然；跨列逐行操作反而不自然，需要用表达式或 `map_elements`。
2. **不存在「索引对不上」**。两个表要组合，就显式 `join`；要排序，就显式 `sort`。不会有隐藏的标签对齐。

## 读进来先看什么

```python
print(df.shape)
print(df.schema)
```

输出：

```text
(8, 7)
Schema({'order_id': Int64, 'customer_id': Int64, 'category': String, 'quantity': Int64, 'unit_price': Float64, 'ordered_at': Datetime(time_unit='us', time_zone=None), 'status': String})
```

`shape` 看规模，`schema` 看类型。类型比列名更值得检查：日期是不是被读成字符串、金额是不是被读成整数、ID 是不是意外变成了浮点数，都会在后面埋坑。

想快速扫一眼每列的样子，用 `glimpse()`：

```python
df.glimpse()
```

输出：

```text
Rows: 8
Columns: 7
$ order_id             <i64> 1001, 1002, 1003, 1004, 1005, 1006, 1007, 1008
$ customer_id          <i64> 1, 2, 1, 3, 4, 5, 2, 1
$ category             <str> 'coffee', 'tea', 'cake', 'coffee', 'tea', 'cake', 'coffee', 'tea'
$ quantity             <i64> 2, 1, 3, 1, 4, 2, 2, 3
$ unit_price           <f64> 28.5, 18.0, 35.0, 28.5, 18.0, 35.0, 30.0, 18.0
$ ordered_at  <datetime[μs]> 2026-11-01 09:15:00, 2026-11-01 10:02:00, 2026-11-02 14:30:00, 2026-11-03 08:45:00, 2026-11-04 19:20:00, 2026-11-05 12:10:00, 2026-11-06 16:05:00, 2026-11-07 11:40:00
$ status               <str> 'paid', 'paid', 'paid', 'refunded', 'paid', 'pending', 'paid', 'paid'
```

`glimpse()` 比 `print(df)` 更适合宽表：每个列一行，不会因为列太多被折叠。

## 选择、过滤、增加列

这三个操作覆盖了日常 80% 的表格处理：

```python
# 选列
print(df.select("order_id", "category", "quantity"))

# 过滤行
print(
    df.filter((pl.col("category") == "coffee") | (pl.col("quantity") >= 4))
    .select("order_id", "category", "quantity", "status")
)

# 增加列（不修改原表）
print(
    df.with_columns(
        revenue=pl.col("quantity") * pl.col("unit_price"),
        is_paid=pl.col("status") == "paid",
    ).select("order_id", "revenue", "is_paid")
)
```

过滤结果：

```text
shape: (4, 4)
┌──────────┬──────────┬──────────┬──────────┐
│ order_id ┆ category ┆ quantity ┆ status   │
│ ---      ┆ ---      ┆ ---      ┆ ---      │
│ i64      ┆ str      ┆ i64      ┆ str      │
╞══════════╪══════════╪══════════╪══════════╡
│ 1001     ┆ coffee   ┆ 2        ┆ paid     │
│ 1004     ┆ coffee   ┆ 1        ┆ refunded │
│ 1005     ┆ tea      ┆ 4        ┆ paid     │
│ 1007     ┆ coffee   ┆ 2        ┆ paid     │
└──────────┴──────────┴──────────┴──────────┘
```

增加列结果：

```text
shape: (8, 3)
┌──────────┬─────────┬─────────┐
│ order_id ┆ revenue ┆ is_paid │
│ ---      ┆ ---     ┆ ---     │
│ i64      ┆ f64     ┆ bool    │
╞══════════╪═════════╪═════════╡
│ 1001     ┆ 57.0    ┆ true    │
│ 1002     ┆ 18.0    ┆ true    │
│ 1003     ┆ 105.0   ┆ true    │
│ 1004     ┆ 28.5    ┆ false   │
│ 1005     ┆ 72.0    ┆ true    │
│ 1006     ┆ 70.0    ┆ false   │
│ 1007     ┆ 60.0    ┆ true    │
│ 1008     ┆ 54.0    ┆ true    │
└──────────┴─────────┴─────────┘
```

注意 `filter` 里的条件写法：

- `==` 返回布尔 Series；
- `|` 是逐元素「或」，`&` 是「与」；
- 每个条件都要用括号包起来，Python 的运算符优先级会让 `a == x | b == y` 变成完全不同的意思。

排序也很直接：

```python
print(
    df.sort("unit_price", "quantity", descending=[True, False])
    .select("order_id", "unit_price", "quantity")
    .head(3)
)
```

输出：

```text
shape: (3, 3)
┌──────────┬────────────┬──────────┐
│ order_id ┆ unit_price ┆ quantity │
│ ---      ┆ ---        ┆ ---      │
│ i64      ┆ f64        ┆ i64      │
╞══════════╪════════════╪══════════╡
│ 1006     ┆ 35.0       ┆ 2        │
│ 1003     ┆ 35.0       ┆ 3        │
│ 1007     ┆ 30.0       ┆ 2        │
└──────────┴────────────┴──────────┘
```

单价相同的时候，`quantity` 升序——`descending=[True, False]` 按列顺序生效。

## 行访问：别把 DataFrame 当二维数组

这是 pandas 用户最容易踩的坑之一：

```python
print(df[0])
print(df[0, "category"])
print(df.row(0))
```

输出：

```text
shape: (1, 7)
┌──────────┬─────────────┬──────────┬──────────┬────────────┬─────────────────────┬────────┐
│ order_id ┆ customer_id ┆ category ┆ quantity ┆ unit_price ┆ ordered_at          ┆ status │
│ ---      ┆ ---         ┆ ---      ┆ ---      ┆ ---        ┆ ---                 ┆ ---    │
│ i64      ┆ i64         ┆ str      ┆ i64      ┆ f64        ┆ datetime[μs]        ┆ str    │
╞══════════╪═════════════╪══════════╪══════════╪════════════╪═════════════════════╪════════╡
│ 1001     ┆ 1           ┆ coffee   ┆ 2        ┆ 28.5       ┆ 2026-11-01 09:15:00 ┆ paid   │
└──────────┴─────────────┴──────────┴──────────┴────────────┴─────────────────────┴────────┘
coffee
(1001, 1, 'coffee', 2, 28.5, datetime.datetime(2026, 11, 1, 9, 15), 'paid')
```

- `df[0]` 返回的是**只有一行的 DataFrame**，不是一行 Series；
- `df[0, "category"]` 返回单个值；
- `df.row(0)` 返回 Python 元组，适合把一行交给外部代码。

在 pandas 里 `df.iloc[0]` 是一行 Series，列名变成索引；Polars 没有这套行标签语义，所以不要指望 `df[0]["category"]` 能按你熟悉的方式工作。需要逐行访问时，先问自己：**能不能用表达式批量算？** 大多数时候可以，而且快得多。

## 不可变：没有 inplace

Polars 的 DataFrame 是不可变的。`with_columns`、`filter`、`select` 都返回新对象：

```python
new = df.with_columns(revenue=pl.col("quantity") * pl.col("unit_price"))
print("df columns:", df.columns)
print("new columns:", new.columns)
```

输出：

```text
df columns: ['order_id', 'customer_id', 'category', 'quantity', 'unit_price', 'ordered_at', 'status']
new columns: ['order_id', 'customer_id', 'category', 'quantity', 'unit_price', 'ordered_at', 'status', 'revenue']
```

原表没有 `revenue`，新表有。这个约束初看麻烦，实际是链式流水线的基础：

```python
result = (
    df.filter(pl.col("status") == "paid")
    .with_columns(revenue=pl.col("quantity") * pl.col("unit_price"))
    .group_by("category")
    .agg(pl.col("revenue").sum())
    .sort("revenue", descending=True)
)
```

每一步都产生一个新表，中间状态不会被后续步骤偷偷改掉。调试时也可以把任意一步单独 `print` 出来。

Polars 不支持 pandas 那种列赋值：

```python
df["double"] = df["quantity"] * 2
```

报错：

```text
TypeError: DataFrame object does not support `Series` assignment by index

Use `DataFrame.with_columns`.
```

这不是「还没实现」，而是设计选择：要新增列，就明确写出 `with_columns`；要替换列，也在同一个调用里表达。

## Series：一列也是一个对象

从 DataFrame 取一列，得到的是 `Series`：

```python
s = df["quantity"]
print(s)
print("sum:", s.sum(), "mean:", s.mean(), "max:", s.max())
```

输出：

```text
shape: (8,)
Series: 'quantity' [i64]
[
	2
	1
	3
	1
	4
	2
	2
	3
]
sum: 18 mean: 2.25 max: 4
```

Series 有自己的 dtype 和聚合方法。分类列的常见操作：

```python
print(df["category"].unique().sort())
print(df.select(pl.col("category").value_counts().alias("counts")).unnest("counts"))
```

输出：

```text
shape: (3,)
Series: 'category' [str]
[
	"cake"
	"coffee"
	"tea"
]
shape: (3, 2)
┌──────────┬───────┐
│ category ┆ count │
│ ---      ┆ ---   │
│ str      ┆ u32   │
╞══════════╪═══════╡
│ coffee   ┆ 3     │
│ cake     ┆ 2     │
│ tea      ┆ 3     │
└──────────┴───────┘
```

`value_counts()` 在 Polars 里返回一个 struct 列（字段是 `category` 和 `count`），所以要用 `unnest("counts")` 展开。这比 pandas 的 `value_counts()` 多一步，但类型更明确。

`Series` 和 `DataFrame` 的关系可以用一张图概括：

```mermaid
flowchart LR
    subgraph DF["DataFrame（不可变）"]
        direction TB
        A["order_id: Series"]
        B["category: Series"]
        C["quantity: Series"]
    end
    A -->|"df['order_id']"| S1["Series 对象"]
    DF -->|"with_columns / filter / select"| NEW["新的 DataFrame"]
    DF -.->|"原对象不变"| DF
    NEW --> CHAIN["继续链式操作"]
```

## 常见坑

1. **`df[0]` 不是一行 Series**。它是只含一行的 DataFrame。要单个值用 `df[0, "col"]`，要元组用 `df.row(0)`。
2. **没有 `inplace=True`**。所有变换返回新对象；想「保存修改」就重新赋值。
3. **条件必须加括号**。`pl.col("a") == 1 | pl.col("b") == 2` 的优先级不是你以为的那样，写成 `(pl.col("a") == 1) | (pl.col("b") == 2)`。
4. **`value_counts()` 返回 struct**。记得 `unnest` 或直接取字段。
5. **schema 比列名更重要**。日期读成 `str`、ID 读成 `f64`，后面聚合或连接就会出问题。读完先看 `df.schema`。

## 小结

- DataFrame 是一组等长的列，Series 是其中一列；
- 没有 Index，行号只是位置；
- `select` / `filter` / `with_columns` 是最常用的三个操作，全部返回新对象；
- `df[0]` 是一行 DataFrame，不是一行 Series；
- 读完数据先看 `shape` 和 `schema`，类型错了后面全错。

下一篇进入 Polars 的核心：表达式系统。你会看到同一份「配方」如何在不同上下文里复用，以及为什么它比 Python 循环快得多。
