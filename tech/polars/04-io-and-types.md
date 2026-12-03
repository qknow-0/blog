# Polars 入门（四）：数据读写与类型，CSV、Parquet、JSON 和空值

> 本文基于 Polars 2.2.0，Python 3.12.13。

系列导航：[Polars 基础使用](index.md) · 上一篇：[表达式系统](03-expressions.md) · 下一篇：[分组、连接与窗口](05-groupby-joins-windows.md)

## 目录

- [一句话](#一句话)
- [read 与 scan 是两种读法](#read-与-scan-是两种读法)
- [先准备一份脏数据](#先准备一份脏数据)
- [CSV：先看类型，再谈清洗](#csv先看类型再谈清洗)
- [Parquet：分析的默认中间格式](#parquet分析的默认中间格式)
- [JSON 与 NDJSON](#json-与-ndjson)
- [null 与 NaN 不是一回事](#null-与-nan-不是一回事)
- [去重与缺失值处理](#去重与缺失值处理)
- [常见坑](#常见坑)
- [小结](#小结)

## 一句话

**CSV 用来交换，Parquet 用来做分析中间格式，JSON 用来接外部系统；进 Polars 的第一件事不是算，而是确认类型和空值。**

## read 与 scan 是两种读法

Polars 的 IO 函数有两套前缀：

| 前缀 | 返回 | 执行时机 | 适用场景 |
|------|------|----------|----------|
| `read_*` | `DataFrame` | 立即读取 | 探索、小数据 |
| `scan_*` | `LazyFrame` | 调用 `collect()` 才读 | 生产流水线、大文件 |

```python
df = pl.read_csv("orders.csv")          # 立刻读进内存
lf = pl.scan_csv("orders.csv")          # 只记录计划
out = lf.filter(pl.col("status") == "paid").collect()
```

`scan_*` 的价值不只是「延迟」：它让优化器看到过滤和选列条件，从而在扫描阶段就跳过不需要的列和行。这一点第 6 篇会展开；这篇先把「读进来」和「类型对不对」处理好。

## 先准备一份脏数据

真实数据不会像上一篇那么干净。下面这份 `messy_orders.csv` 有缺失值、重复行和空状态：

```csv
order_id,customer_id,category,quantity,unit_price,ordered_at,status
1001,1,coffee,2,28.5,2026-11-01 09:15:00,paid
1002,2,tea,,18.0,2026-11-01 10:02:00,paid
1003,1,cake,3,,2026-11-02 14:30:00,paid
1004,3,coffee,1,28.5,,refunded
1005,4,tea,4,18.0,2026-11-04 19:20:00,paid
1005,4,tea,4,18.0,2026-11-04 19:20:00,paid
1006,5,cake,2,35.0,2026-11-05 12:10:00,
```

读进来：

```python
import polars as pl

df = pl.read_csv("messy_orders.csv", try_parse_dates=True)
print(df)
```

输出：

```text
shape: (7, 7)
┌──────────┬─────────────┬──────────┬──────────┬────────────┬─────────────────────┬──────────┐
│ order_id ┆ customer_id ┆ category ┆ quantity ┆ unit_price ┆ ordered_at          ┆ status   │
│ ---      ┆ ---         ┆ ---      ┆ ---      ┆ ---        ┆ ---                 ┆ ---      │
│ i64      ┆ i64         ┆ str      ┆ i64      ┆ f64        ┆ datetime[μs]        ┆ str      │
╞══════════╪═════════════╪══════════╪══════════╪════════════╪═════════════════════╪══════════╡
│ 1001     ┆ 1           ┆ coffee   ┆ 2        ┆ 28.5       ┆ 2026-11-01 09:15:00 ┆ paid     │
│ 1002     ┆ 2           ┆ tea      ┆ null     ┆ 18.0       ┆ 2026-11-01 10:02:00 ┆ paid     │
│ 1003     ┆ 1           ┆ cake     ┆ 3        ┆ null       ┆ 2026-11-02 14:30:00 ┆ paid     │
│ 1004     ┆ 3           ┆ coffee   ┆ 1        ┆ 28.5       ┆ null                ┆ refunded │
│ 1005     ┆ 4           ┆ tea      ┆ 4        ┆ 18.0       ┆ 2026-11-04 19:20:00 ┆ paid     │
│ 1005     ┆ 4           ┆ tea      ┆ 4        ┆ 18.0       ┆ 2026-11-04 19:20:00 ┆ paid     │
│ 1006     ┆ 5           ┆ cake     ┆ 2        ┆ 35.0       ┆ 2026-11-05 12:10:00 ┆ null     │
└──────────┴─────────────┴──────────┴──────────┴────────────┴─────────────────────┴──────────┘
```

空字符串被识别为 `null`，日期列因为 `try_parse_dates=True` 变成了 `Datetime`。但注意：**这是 Polars 推断的结果，不是数据本身的事实**。

## CSV：先看类型，再谈清洗

读完先看 schema：

```python
print(df.schema)
```

```text
Schema({'order_id': Int64, 'customer_id': Int64, 'category': String, 'quantity': Int64, 'unit_price': Float64, 'ordered_at': Datetime(time_unit='us', time_zone=None), 'status': String})
```

CSV 没有类型信息，Polars 默认扫描前 100 行推断 schema。前 100 行里如果 `quantity` 恰好都有值，它就会推断成整数；第 101 行突然出现 `"3.5"`，读取就可能失败或得到意外的类型。

生产环境更稳的做法是**显式声明 schema**：

```python
print(
    pl.read_csv(
        "orders.csv",
        schema_overrides={"order_id": pl.Int32},
        try_parse_dates=True,
    ).schema
)
```

```text
Schema({'order_id': Int32, 'customer_id': Int64, 'category': String, 'quantity': Int64, 'unit_price': Float64, 'ordered_at': Datetime(time_unit='us', time_zone=None), 'status': String})
```

`schema_overrides` 只覆盖指定列，其余列仍然自动推断。如果想完全关掉推断、全部按字符串读：

```python
print(pl.read_csv("orders.csv", infer_schema_length=0).schema)
```

```text
Schema({'order_id': String, 'customer_id': String, 'category': String, 'quantity': String, 'unit_price': String, 'ordered_at': String, 'status': String})
```

这一步常用于「先原样读进来，再显式 cast」的 ETL：先把数据落地，避免推断阶段的意外失败；后续用 `cast` 或 `str.strptime` 精确控制转换。

## Parquet：分析的默认中间格式

CSV 是文本、无类型、按行存；Parquet 是二进制、带 schema、按列存。对分析型工作流，Parquet 几乎总是更好的中间格式：

- **类型随文件走**：`Int64`、`Float64`、`Datetime` 都保留，不需要每次重新推断；
- **列裁剪**：只读查询用到的列；
- **压缩**：同一列的数据相似度高，压缩率好；
- **统计信息**：每个 row group 带 min/max，过滤时可以跳过整块数据。

上一篇的 200 万行订单，CSV 是 135.2 MB，Parquet 只有 27.2 MB——大约 5 倍差距。读取速度也更快。

```python
clean = pl.read_csv("orders.csv", try_parse_dates=True)
clean.write_parquet("orders_demo.parquet")

pq = pl.read_parquet("orders_demo.parquet")
print(pq.schema)
print(pq.head(2))
```

```text
Schema({'order_id': Int64, 'customer_id': Int64, 'category': String, 'quantity': Int64, 'unit_price': Float64, 'ordered_at': Datetime(time_unit='us', time_zone=None), 'status': String})
shape: (2, 7)
┌──────────┬─────────────┬──────────┬──────────┬────────────┬─────────────────────┬────────┐
│ order_id ┆ customer_id ┆ category ┆ quantity ┆ unit_price ┆ ordered_at          ┆ status │
│ ---      ┆ ---         ┆ ---      ┆ ---      ┆ ---        ┆ ---                 ┆ ---    │
│ i64      ┆ i64         ┆ str      ┆ i64      ┆ f64        ┆ datetime[μs]        ┆ str    │
╞══════════╪═════════════╪══════════╪══════════╪════════════╪═════════════════════╪════════╡
│ 1001     ┆ 1           ┆ coffee   ┆ 2        ┆ 28.5       ┆ 2026-11-01 09:15:00 ┆ paid   │
│ 1002     ┆ 2           ┆ tea      ┆ 1        ┆ 18.0       ┆ 2026-11-01 10:02:00 ┆ paid   │
└──────────┴─────────────┴──────────┴──────────┴────────────┴─────────────────────┴────────┘
```

类型原样保留，不需要 `try_parse_dates`，也不需要 `schema_overrides`。如果数据要反复读、要跨进程传、要当缓存，优先写 Parquet。

```mermaid
flowchart TD
    A["外部数据源"] --> B{"文件格式"}
    B -->|"CSV"| C["scan_csv / read_csv<br/>无类型，需要推断"]
    B -->|"Parquet"| D["scan_parquet / read_parquet<br/>schema 随文件"]
    B -->|"JSON / NDJSON"| E["scan_ndjson / read_ndjson<br/>嵌套结构，部分类型要手动转"]
    C --> F["检查 schema"]
    D --> F
    E --> F
    F --> G["null / NaN 处理"]
    G --> H["分析 / 聚合"]
    H -->|"中间结果"| I["write_parquet"]
    I --> H
```

## JSON 与 NDJSON

Polars 支持两种 JSON：

- `read_json`：文件是一个 JSON 数组；
- `read_ndjson` / `scan_ndjson`：每行一个 JSON 对象（Newline Delimited JSON）。

```python
pq.write_ndjson("orders_demo.ndjson")
print(open("orders_demo.ndjson").readline().strip())
print(pl.read_ndjson("orders_demo.ndjson").schema)
```

```text
{"order_id":1001,"customer_id":1,"category":"coffee","quantity":2,"unit_price":28.5,"ordered_at":"2026-11-01 09:15:00","status":"paid"}
Schema({'order_id': Int64, 'customer_id': Int64, 'category': String, 'quantity': Int64, 'unit_price': Float64, 'ordered_at': String, 'status': String})
```

注意最后一行：**`ordered_at` 从 `Datetime` 变成了 `String`**。JSON 没有日期类型，写出时被序列化成字符串，读回来不会自动还原。`write_json` 同理：

```python
pq.write_json("orders_demo.json")
print(pl.read_json("orders_demo.json").schema)
```

```text
Schema({'order_id': Int64, 'customer_id': Int64, 'category': String, 'quantity': Int64, 'unit_price': Float64, 'ordered_at': String, 'status': String})
```

需要时间语义时，JSON 读进来后要显式转换：

```python
df = pl.read_ndjson("orders_demo.ndjson").with_columns(
    pl.col("ordered_at").str.to_datetime("%Y-%m-%d %H:%M:%S")
)
```

JSON 更适合和外部系统交换，不适合当分析中间格式；要保留类型和列裁剪，还是 Parquet。

## null 与 NaN 不是一回事

这是从 pandas 过来最容易混的地方：

- **null**：缺失值，任何 dtype 都可以有；
- **NaN**：一个浮点数值，表示「不是数」，类型仍然是 `f64`。

Polars 把它们分开存：

```python
x = pl.DataFrame({"a": [1.0, None, 0.0], "b": [0.0, 2.0, 0.0]})
print(x.with_columns(div=pl.col("a") / pl.col("b")))
print(x.select(
    pl.col("a").is_null().alias("is_null"),
    pl.col("a").is_nan().alias("is_nan"),
))
```

```text
shape: (3, 3)
┌──────┬─────┬──────┐
│ a    ┆ b   ┆ div  │
│ ---  ┆ --- ┆ ---  │
│ f64  ┆ f64 ┆ f64  │
╞══════╪═════╪══════╡
│ 1.0  ┆ 0.0 ┆ inf  │
│ null ┆ 2.0 ┆ null │
│ 0.0  ┆ 0.0 ┆ NaN  │
└──────┴─────┴──────┘
shape: (3, 2)
┌─────────┬────────┐
│ is_null ┆ is_nan │
│ ---     ┆ ---    │
│ bool    ┆ bool   │
╞═════════╪════════╡
│ false   ┆ false  │
│ true    ┆ null   │
│ false   ┆ false  │
└─────────┴────────┘
```

几个细节：

- `1.0 / 0.0` 得到 `inf`，不是异常；
- `null / 2.0` 仍然是 `null`，null 会传播；
- `0.0 / 0.0` 得到 `NaN`；
- 对 `null` 调 `is_nan()` 返回 `null`，不是 `false`。

所以清洗时不要用 `is_nan()` 代替 `is_null()`。反过来，`is_null()` 也抓不到 `NaN`。两个都要检查时：

```python
x.filter(pl.col("a").is_null() | pl.col("a").is_nan())
```

## 去重与缺失值处理

先看空值分布：

```python
print(df.null_count())
```

```text
shape: (1, 7)
┌──────────┬─────────────┬──────────┬──────────┬────────────┬────────────┬────────┐
│ order_id ┆ customer_id ┆ category ┆ quantity ┆ unit_price ┆ ordered_at ┆ status │
│ ---      ┆ ---         ┆ ---      ┆ ---      ┆ ---        ┆ ---        ┆ ---    │
│ u32      ┆ u32         ┆ u32      ┆ u32      ┆ u32        ┆ u32        ┆ u32    │
╞══════════╪═════════════╪══════════╪══════════╪════════════╪════════════╪════════╡
│ 0        ┆ 0           ┆ 0        ┆ 1        ┆ 1          ┆ 1          ┆ 1      │
└──────────┴─────────────┴──────────┴──────────┴────────────┴────────────┴────────┘
```

`drop_nulls()` 会删掉任何含 null 的行：

```python
print(df.drop_nulls().select("order_id", "quantity", "unit_price", "status"))
```

```text
shape: (3, 4)
┌──────────┬──────────┬────────────┬────────┐
│ order_id ┆ quantity ┆ unit_price ┆ status │
│ ---      ┆ ---      ┆ ---        ┆ ---    │
│ i64      ┆ i64      ┆ f64        ┆ str    │
╞══════════╪══════════╪════════════╪════════╡
│ 1001     ┆ 2        ┆ 28.5       ┆ paid   │
│ 1005     ┆ 4        ┆ 18.0       ┆ paid   │
│ 1005     ┆ 4        ┆ 18.0       ┆ paid   │
└──────────┴──────────┴────────────┴────────┘
```

更常见的做法是只对关键列删空，或者按业务规则填充：

```python
print(
    df.with_columns(
        pl.col("quantity").fill_null(pl.col("quantity").mean().round().cast(pl.Int64)),
        pl.col("unit_price").fill_null(0.0),
        pl.col("status").fill_null("unknown"),
    ).select("order_id", "quantity", "unit_price", "status")
)
```

```text
shape: (7, 4)
┌──────────┬──────────┬────────────┬──────────┐
│ order_id ┆ quantity ┆ unit_price ┆ status   │
│ ---      ┆ ---      ┆ ---        ┆ ---      │
│ i64      ┆ i64      ┆ f64        ┆ str      │
╞══════════╪══════════╪════════════╪══════════╡
│ 1001     ┆ 2        ┆ 28.5       ┆ paid     │
│ 1002     ┆ 3        ┆ 18.0       ┆ paid     │
│ 1003     ┆ 3        ┆ 0.0        ┆ paid     │
│ 1004     ┆ 1        ┆ 28.5       ┆ refunded │
│ 1005     ┆ 4        ┆ 18.0       ┆ paid     │
│ 1005     ┆ 4        ┆ 18.0       ┆ paid     │
│ 1006     ┆ 2        ┆ 35.0       ┆ unknown  │
└──────────┴──────────┴────────────┴──────────┘
```

注意 `quantity` 的填充值是全列均值四舍五入（2.667 → 3），不是每组的均值。按组填充要结合 `over`，第 5 篇会讲。

最后去重：

```python
print(
    df.unique(subset=["order_id"], keep="first")
    .select("order_id", "quantity", "unit_price", "status")
    .sort("order_id")
)
```

```text
shape: (6, 4)
┌──────────┬──────────┬────────────┬──────────┐
│ order_id ┆ quantity ┆ unit_price ┆ status   │
│ ---      ┆ ---      ┆ ---        ┆ ---      │
│ i64      ┆ i64      ┆ f64        ┆ str      │
╞══════════╪══════════╪════════════╪══════════╡
│ 1001     ┆ 2        ┆ 28.5       ┆ paid     │
│ 1002     ┆ null     ┆ 18.0       ┆ paid     │
│ 1003     ┆ 3        ┆ null       ┆ paid     │
│ 1004     ┆ 1        ┆ 28.5       ┆ refunded │
│ 1005     ┆ 4        ┆ 18.0       ┆ paid     │
│ 1006     ┆ 2        ┆ 35.0       ┆ null     │
└──────────┴──────────┴────────────┴──────────┘
```

`subset` 指定判重键，`keep="first"` 保留第一条。注意去重后的顺序不保证，需要顺序就显式 `sort`。

## 常见坑

1. **默认只推断前 100 行**。生产数据用 `schema_overrides` 或先全量按字符串读入，再显式 cast。
2. **JSON 不保留时间类型**。`Datetime` 写出去是字符串，读回来要 `str.to_datetime`。
3. **`fill_null` 的均值是全列均值**。按组填充要 `over`，或者先分组聚合再 join。
4. **null 和 NaN 混用**。`is_null` 与 `is_nan` 是两个判断，清洗时要明确业务上哪个算缺失。
5. **`drop_nulls()` 默认删任何列**。只关心关键列时用 `drop_nulls(subset=[...])`，避免误删有效行。
6. **CSV 读得进来不等于类型对**。`order_id` 变成 `f64`、日期变成 `str`，通常不会报错，但会在后续 join/排序里出问题。

## 小结

- `read_*` 立即读，`scan_*` 只建计划；
- CSV 是交换格式，类型靠推断，生产环境要显式 schema；
- Parquet 保留类型、压缩率高、能列裁剪，是分析的默认中间格式；
- JSON/NDJSON 适合接外部系统，但不保留日期类型；
- null 是缺失值，NaN 是浮点值，两者要分开判断；
- 去重、删空、填充都要明确「对哪些列」和「按什么规则」。

下一篇把多张表拼在一起：分组聚合、join、窗口函数。
