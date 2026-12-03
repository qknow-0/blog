# Polars 入门（五）：分组、连接与窗口，把多张表拼成答案

> 本文基于 Polars 2.2.0，Python 3.12.13。

系列导航：[Polars 基础使用](index.md) · 上一篇：[数据读写与类型](04-io-and-types.md) · 下一篇：[惰性查询与执行计划](06-lazy-and-query-plan.md)

## 目录

- [一句话](#一句话)
- [先把两张表连起来](#先把两张表连起来)
- [group_by：把行折叠成组](#group_by把行折叠成组)
- [聚合里还能过滤和排序](#聚合里还能过滤和排序)
- [over：不改变行数的分组统计](#over不改变行数的分组统计)
- [join：四种连接各管什么](#join四种连接各管什么)
- [null 键不会自动相等](#null-键不会自动相等)
- [顺序不保证](#顺序不保证)
- [常见坑](#常见坑)
- [小结](#小结)

## 一句话

**`group_by` 把多行折叠成一组一行，`over` 把分组统计贴回每一行，`join` 按键把两张表拼在一起。** 三者解决的是同一件事的不同形状：数据怎么从「明细」变成「答案」。

## 先把两张表连起来

订单表只有 `customer_id`，没有城市和姓名。再准备一份客户表：

```csv
customer_id,name,city,signup_date
1,Alice,Shanghai,2025-01-12
2,Bob,Beijing,2025-03-04
3,Carol,Shenzhen,2024-11-20
4,David,Hangzhou,2025-06-08
5,Eve,Chengdu,2025-02-17
```

```python
import polars as pl

orders = pl.read_csv("orders.csv", try_parse_dates=True).with_columns(
    revenue=pl.col("quantity") * pl.col("unit_price")
)
customers = pl.read_csv("customers.csv", try_parse_dates=True)
df = orders.join(customers, on="customer_id", how="left")

print(df.select("order_id", "name", "city", "category", "revenue", "status"))
```

输出：

```text
shape: (8, 6)
┌──────────┬───────┬──────────┬──────────┬─────────┬──────────┐
│ order_id ┆ name  ┆ city     ┆ category ┆ revenue ┆ status   │
│ ---      ┆ ---   ┆ ---      ┆ ---      ┆ ---     ┆ ---      │
│ i64      ┆ str   ┆ str      ┆ str      ┆ f64     ┆ str      │
╞══════════╪═══════╪══════════╪══════════╪═════════╪══════════╡
│ 1001     ┆ Alice ┆ Shanghai ┆ coffee   ┆ 57.0    ┆ paid     │
│ 1002     ┆ Bob   ┆ Beijing  ┆ tea      ┆ 18.0    ┆ paid     │
│ 1003     ┆ Alice ┆ Shanghai ┆ cake     ┆ 105.0   ┆ paid     │
│ 1004     ┆ Carol ┆ Shenzhen ┆ coffee   ┆ 28.5    ┆ refunded │
│ 1005     ┆ David ┆ Hangzhou ┆ tea      ┆ 72.0    ┆ paid     │
│ 1006     ┆ Eve   ┆ Chengdu  ┆ cake     ┆ 70.0    ┆ pending  │
│ 1007     ┆ Bob   ┆ Beijing  ┆ coffee   ┆ 60.0    ┆ paid     │
│ 1008     ┆ Alice ┆ Shanghai ┆ tea      ┆ 54.0    ┆ paid     │
└──────────┴───────┴──────────┴──────────┴─────────┴──────────┘
```

`how="left"` 保留左表全部订单；如果某笔订单的 `customer_id` 在客户表里不存在，`name`/`city` 会是 `null`。这次的示例数据都能匹配上。

## group_by：把行折叠成组

按城市汇总：

```python
print(
    df.group_by("city")
    .agg(
        orders=pl.len(),
        customers=pl.col("customer_id").n_unique(),
        revenue=pl.col("revenue").sum(),
        avg_revenue=pl.col("revenue").mean().round(2),
    )
    .sort("revenue", descending=True)
)
```

输出：

```text
shape: (5, 5)
┌──────────┬────────┬───────────┬─────────┬─────────────┐
│ city     ┆ orders ┆ customers ┆ revenue ┆ avg_revenue │
│ ---      ┆ ---    ┆ ---       ┆ ---     ┆ ---         │
│ str      ┆ u32    ┆ u32       ┆ f64     ┆ f64         │
╞══════════╪════════╪═══════════╪═════════╪═════════════╡
│ Shanghai ┆ 3      ┆ 1         ┆ 216.0   ┆ 72.0        │
│ Beijing  ┆ 2      ┆ 1         ┆ 78.0    ┆ 39.0        │
│ Hangzhou ┆ 1      ┆ 1         ┆ 72.0    ┆ 72.0        │
│ Chengdu  ┆ 1      ┆ 1         ┆ 70.0    ┆ 70.0        │
│ Shenzhen ┆ 1      ┆ 1         ┆ 28.5    ┆ 28.5        │
└──────────┴────────┴───────────┴─────────┴─────────────┘
```

几个细节：

- `pl.len()` 是「这一组有多少行」，不是 Python 的 `len`；
- `n_unique()` 统计去重后的客户数；
- `sum()`、`mean()` 是聚合表达式，只在 `agg` 上下文里生效；
- `sort` 在聚合之后，按结果列排序。

按多个键分组，就是给 `group_by` 传多列：

```python
print(
    df.group_by("city", "status").agg(
        orders=pl.len(),
        revenue=pl.col("revenue").sum(),
    ).sort("city", "status")
)
```

```text
shape: (5, 4)
┌──────────┬──────────┬────────┬─────────┐
│ city     ┆ status   ┆ orders ┆ revenue │
│ ---      ┆ ---      ┆ ---    ┆ ---     │
│ str      ┆ str      ┆ u32    ┆ f64     │
╞══════════╪══════════╪════════╪═════════╡
│ Beijing  ┆ paid     ┆ 2      ┆ 78.0    │
│ Chengdu  ┆ pending  ┆ 1      ┆ 70.0    │
│ Hangzhou ┆ paid     ┆ 1      ┆ 72.0    │
│ Shanghai ┆ paid     ┆ 3      ┆ 216.0   │
│ Shenzhen ┆ refunded ┆ 1      ┆ 28.5    │
└──────────┴──────────┴────────┴─────────┘
```

分组键越多，组越细，结果行数可能接近原表。真正需要「明细」的时候，不要为了统一写法硬套 `group_by`。

## 聚合里还能过滤和排序

聚合表达式不是只能 `sum`/`mean`。它可以在组内先过滤，再聚合：

```python
print(
    df.group_by("city").agg(
        paid_revenue=pl.col("revenue").filter(pl.col("status") == "paid").sum(),
        refunded=pl.col("status").eq("refunded").sum(),
        top_category=pl.col("category").sort_by("revenue", descending=True).first(),
    ).sort("paid_revenue", descending=True)
)
```

```text
shape: (5, 4)
┌──────────┬──────────────┬──────────┬──────────────┐
│ city     ┆ paid_revenue ┆ refunded ┆ top_category │
│ ---      ┆ ---          ┆ ---      ┆ ---          │
│ str      ┆ f64          ┆ u32      ┆ str          │
╞══════════╪══════════════╪══════════╪══════════════╡
│ Shanghai ┆ 216.0        ┆ 0        ┆ cake         │
│ Beijing  ┆ 78.0         ┆ 0        ┆ coffee       │
│ Hangzhou ┆ 72.0         ┆ 0        ┆ tea          │
│ Chengdu  ┆ 0.0          ┆ 0        ┆ cake         │
│ Shenzhen ┆ 0.0          ┆ 1        ┆ coffee       │
└──────────┴──────────────┴──────────┴──────────────┘
```

这里做了三件不同的事：

- `filter(...).sum()`：只对组内 `paid` 的行求和；
- `eq("refunded").sum()`：布尔值求和，等于统计 `refunded` 行数；
- `sort_by("revenue", descending=True).first()`：组内按收入排序，取第一条。

`Chengdu` 和 `Shenzhen` 的 `paid_revenue` 是 0，因为一组只有 `pending`，一组只有 `refunded`。`top_category` 仍然有值，因为它没有过滤条件——这正好说明**每个聚合表达式可以有自己的组内逻辑**。

## over：不改变行数的分组统计

`group_by` 会把 3 行 Shanghai 折叠成 1 行。如果想把「城市总收入」贴回每一行，用 `over`：

```python
print(
    df.with_columns(
        city_revenue=pl.col("revenue").sum().over("city"),
        city_share=(pl.col("revenue") / pl.col("revenue").sum().over("city")).round(3),
        city_rank=pl.col("revenue").rank(descending=True).over("city").cast(pl.Int32),
    )
    .select("order_id", "city", "revenue", "city_revenue", "city_share", "city_rank")
    .sort("city", "city_rank")
)
```

```text
shape: (8, 6)
┌──────────┬──────────┬─────────┬──────────────┬────────────┬───────────┐
│ order_id ┆ city     ┆ revenue ┆ city_revenue ┆ city_share ┆ city_rank │
│ ---      ┆ ---      ┆ ---     ┆ ---          ┆ ---        ┆ ---       │
│ i64      ┆ str      ┆ f64     ┆ f64          ┆ f64        ┆ i32       │
╞══════════╪══════════╪═════════╪══════════════╪════════════╪═══════════╡
│ 1007     ┆ Beijing  ┆ 60.0    ┆ 78.0         ┆ 0.769      ┆ 1         │
│ 1002     ┆ Beijing  ┆ 18.0    ┆ 78.0         ┆ 0.231      ┆ 2         │
│ 1006     ┆ Chengdu  ┆ 70.0    ┆ 70.0         ┆ 1.0        ┆ 1         │
│ 1005     ┆ Hangzhou ┆ 72.0    ┆ 72.0         ┆ 1.0        ┆ 1         │
│ 1003     ┆ Shanghai ┆ 105.0   ┆ 216.0        ┆ 0.486      ┆ 1         │
│ 1001     ┆ Shanghai ┆ 57.0    ┆ 216.0        ┆ 0.264      ┆ 2         │
│ 1008     ┆ Shanghai ┆ 54.0    ┆ 216.0        ┆ 0.25       ┆ 3         │
│ 1004     ┆ Shenzhen ┆ 28.5    ┆ 28.5         ┆ 1.0        ┆ 1         │
└──────────┴──────────┴─────────┴──────────────┴────────────┴───────────┘
```

`over("city")` 做的是「按 city 分组计算，但结果按原来的行展开」：

- `sum().over("city")`：每一行都拿到所属城市的总收入；
- `rank().over("city")`：每个城市内部排名，行数不变；
- `city_share`：当前行收入 / 城市总收入。

`over` 也可以带排序，做累计值：

```python
print(
    df.with_columns(
        cumulative=pl.col("revenue").cum_sum().over("customer_id", order_by="ordered_at"),
    )
    .select("customer_id", "ordered_at", "revenue", "cumulative")
    .sort("customer_id", "ordered_at")
)
```

```text
shape: (8, 4)
┌─────────────┬─────────────────────┬─────────┬────────────┐
│ customer_id ┆ ordered_at          ┆ revenue ┆ cumulative │
│ ---         ┆ ---                 ┆ ---     ┆ ---        │
│ i64         ┆ datetime[μs]        ┆ f64     ┆ f64        │
╞═════════════╪═════════════════════╪═════════╪════════════╡
│ 1           ┆ 2026-11-01 09:15:00 ┆ 57.0    ┆ 57.0       │
│ 1           ┆ 2026-11-02 14:30:00 ┆ 105.0   ┆ 162.0      │
│ 1           ┆ 2026-11-07 11:40:00 ┆ 54.0    ┆ 216.0      │
│ 2           ┆ 2026-11-01 10:02:00 ┆ 18.0    ┆ 18.0       │
│ 2           ┆ 2026-11-06 16:05:00 ┆ 60.0    ┆ 78.0       │
│ 3           ┆ 2026-11-03 08:45:00 ┆ 28.5    ┆ 28.5       │
│ 4           ┆ 2026-11-04 19:20:00 ┆ 72.0    ┆ 72.0       │
│ 5           ┆ 2026-11-05 12:10:00 ┆ 70.0    ┆ 70.0       │
└─────────────┴─────────────────────┴─────────┴────────────┘
```

`order_by="ordered_at"` 决定了累计顺序，不需要先对整表排序。这是窗口函数比「先 sort 再 group_by」更直接的地方。

取每个客户最近一单：

```python
print(
    df.group_by("customer_id").agg(
        last_order=pl.col("order_id").sort_by("ordered_at").last(),
        last_at=pl.col("ordered_at").max(),
    ).sort("customer_id")
)
```

```text
shape: (5, 3)
┌─────────────┬────────────┬─────────────────────┐
│ customer_id ┆ last_order ┆ last_at             │
│ ---         ┆ ---        ┆ ---                 │
│ i64         ┆ i64        ┆ datetime[μs]        │
╞═════════════╪════════════╪═════════════════════╡
│ 1           ┆ 1008       ┆ 2026-11-07 11:40:00 │
│ 2           ┆ 1007       ┆ 2026-11-06 16:05:00 │
│ 3           ┆ 1004       ┆ 2026-11-03 08:45:00 │
│ 4           ┆ 1005       ┆ 2026-11-04 19:20:00 │
│ 5           ┆ 1006       ┆ 2026-11-05 12:10:00 │
└─────────────┴────────────┴─────────────────────┘
```

`sort_by(...).last()` 取的是「按时间排序后的最后一条」，不是「输入顺序的最后一条」。这类组内 top-N 用表达式写，比先排序再 `group_by().first()` 更清楚。

```mermaid
flowchart LR
    subgraph G["group_by"]
        G1["多行"] --> G2["每组一行<br/>行数变少"]
    end
    subgraph O["over"]
        O1["多行"] --> O2["每行保留<br/>附加分组统计"]
    end
    G1 --> A["聚合结果"]
    O1 --> B["明细 + 统计"]
```

## join：四种连接各管什么

用一份小表演示四种 join：

```python
orders2 = pl.DataFrame({
    "order_id": [1, 2, 3, 4],
    "customer_id": [1, 2, 2, 9],
    "amount": [10, 20, 30, 40],
})
customers2 = pl.DataFrame({
    "customer_id": [1, 2, 3],
    "name": ["Alice", "Bob", "Carol"],
})
```

`orders2` 里 `customer_id=9` 在客户表中不存在。

**left join**：保留左表全部行，右表匹配不上补 null：

```python
print(orders2.join(customers2, on="customer_id", how="left"))
```

```text
shape: (4, 4)
┌──────────┬─────────────┬────────┬───────┐
│ order_id ┆ customer_id ┆ amount ┆ name  │
│ ---      ┆ ---         ┆ ---    ┆ ---   │
│ i64      ┆ i64         ┆ i64    ┆ str   │
╞══════════╪═════════════╪════════╪═══════╡
│ 1        ┆ 1           ┆ 10     ┆ Alice │
│ 2        ┆ 2           ┆ 20     ┆ Bob   │
│ 3        ┆ 2           ┆ 30     ┆ Bob   │
│ 4        ┆ 9           ┆ 40     ┆ null  │
└──────────┴─────────────┴────────┴───────┘
```

**semi join**：只保留左表中「在右表有匹配」的行，不增加右表列：

```python
print(orders2.join(customers2, on="customer_id", how="semi"))
```

```text
shape: (3, 3)
┌──────────┬─────────────┬────────┐
│ order_id ┆ customer_id ┆ amount │
│ ---      ┆ ---         ┆ ---    │
│ i64      ┆ i64         ┆ i64    │
╞══════════╪═════════════╪════════╡
│ 1        ┆ 1           ┆ 10     │
│ 2        ┆ 2           ┆ 20     │
│ 3        ┆ 2           ┆ 30     │
└──────────┴─────────────┴────────┘
```

**anti join**：只保留左表中「在右表没有匹配」的行：

```python
print(orders2.join(customers2, on="customer_id", how="anti"))
```

```text
shape: (1, 3)
┌──────────┬─────────────┬────────┐
│ order_id ┆ customer_id ┆ amount │
│ ---      ┆ ---         ┆ ---    │
│ i64      ┆ i64         ┆ i64    │
╞══════════╪═════════════╪════════╡
│ 4        ┆ 9           ┆ 40     │
└──────────┴─────────────┴────────┘
```

**inner join** 两边都保留匹配行；**full join** 两边都保留。日常最常用的是 `left`、`inner`，检查「哪些左表行没有对应」时用 `anti`，过滤「只保留有对应的左表行」时用 `semi`。

```mermaid
flowchart LR
    O["orders2"] --> J{"join 类型"}
    C["customers2"] --> J
    J -->|"inner"| I["两边都匹配"]
    J -->|"left"| L["左表全保留<br/>右表补 null"]
    J -->|"semi"| S["左表有匹配的行"]
    J -->|"anti"| A["左表无匹配的行"]
```

join 还可以加 `validate`，提前暴露键重复问题：

```python
orders2.join(customers2, on="customer_id", how="left", validate="m:1")
```

如果右表 `customer_id` 有重复，`m:1` 会直接报错，而不是悄悄产生笛卡尔积。生产 ETL 建议显式写 `validate`——它比事后查行数便宜。

## null 键不会自动相等

这是 pandas 用户常踩的坑。Polars 的 join 默认 `nulls_equal=False`：

```python
a = pl.DataFrame({"k": [1, None], "x": ["a", "b"]})
b = pl.DataFrame({"k": [1, None], "y": ["one", "none"]})

print(a.join(b, on="k", how="left"))
```

```text
shape: (2, 3)
┌──────┬─────┬──────┐
│ k    ┆ x   ┆ y    │
│ ---  ┆ --- ┆ ---  │
│ i64  ┆ str ┆ str  │
╞══════╪═════╪══════╡
│ 1    ┆ a   ┆ one  │
│ null ┆ b   ┆ null │
└──────┴─────┴──────┘
```

`null` 行没有匹配到右表的 `null`。如果业务上「两个缺失值算同一个键」，显式打开：

```python
print(a.join(b, on="k", how="left", nulls_equal=True))
```

```text
shape: (2, 3)
┌──────┬─────┬──────┐
│ k    ┆ x   ┆ y    │
│ ---  ┆ --- ┆ ---  │
│ i64  ┆ str ┆ str  │
╞══════╪═════╪══════╡
│ 1    ┆ a   ┆ one  │
│ null ┆ b   ┆ none │
└──────┴─────┴──────┘
```

不要默认「空键会匹配空键」；要么显式 `nulls_equal=True`，要么在 join 前把 null 填充成一个明确的哨兵值。

## 顺序不保证

`group_by` 默认不保证输出顺序。同一段代码，不同进程、不同数据分布，组的顺序可能不同：

```python
print(df.group_by("category").agg(pl.len().alias("n")))
```

如果下游依赖顺序，有两个选择：

```python
# 1. 显式排序（推荐）
df.group_by("category").agg(pl.len().alias("n")).sort("category")

# 2. 保持首次出现的顺序
df.group_by("category", maintain_order=True).agg(pl.len().alias("n"))
```

`maintain_order=True` 会多一点开销，但能保证组按输入中首次出现的顺序输出。更常见的做法是聚合完直接 `.sort(...)`，让顺序由结果列决定，而不是由执行细节决定。

## 常见坑

1. **`group_by` 后忘了 `sort`**。默认顺序不保证，分页、导出、对比测试前要显式排序。
2. **`pl.len()` 写成 `len()`**。后者是 Python 内置函数，不是聚合表达式。
3. **join 键类型不一致**。`Int64` 和 `String` 的键不会隐式转换，先 `cast` 再 join。
4. **null 键默认不匹配**。需要匹配时显式 `nulls_equal=True`，或先填充。
5. **右表键重复导致行数膨胀**。用 `validate="m:1"` / `"1:1"` 提前拦截。
6. **`over` 和 `group_by` 混用**。`over` 保持行数，`group_by` 折叠行数；先想清楚要「明细 + 统计」还是「每组一行」。

## 小结

- `group_by(...).agg(...)` 把多行折叠成每组一行，聚合表达式里可以过滤、排序、取 top-N；
- `over(...)` 保持行数，把分组统计贴回明细；
- join 的 `left`/`inner`/`semi`/`anti` 各有明确语义，生产环境加 `validate`；
- null 键默认不相等，这不是 bug，是显式规则；
- 分组顺序不保证，需要顺序就排序或 `maintain_order=True`。

下一篇进入 Polars 的性能核心：惰性查询、执行计划和 out-of-core 执行。
