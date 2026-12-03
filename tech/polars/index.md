# Polars 基础使用系列

Polars 2.2.0 入门系列，7 篇从执行模型讲到 pandas 迁移。示例全部实际运行，输出来自 Apple M3 / Python 3.12.13 环境。

- 源码：<https://github.com/pola-rs/polars>
- 文档：<https://docs.pola.rs/>

## 目录

- [系列文章](#系列文章)
- [适合谁](#适合谁)
- [学习路径](#学习路径)
- [运行环境](#运行环境)

## 系列文章

- [（一）为什么需要另一个 DataFrame](01-why-polars.md) — 2026-12-03
  - 从 pandas 的执行模型讲起，理解 Arrow、表达式和 lazy 三层设计；附 200 万行实测。
- [（二）DataFrame 与 Series，先把数据装进列里](02-dataframe-basics.md) — 2026-12-03
  - 创建、查看、选择、过滤、增加列；没有 Index 的表格长什么样，为什么不可变不是缺点。
- [（三）表达式系统，写配方而不是写循环](03-expressions.md) — 2026-12-03
  - `select`/`with_columns`/`filter`/`agg` 四个上下文，`when/then`、字符串、日期和选择器。
- [（四）数据读写与类型，CSV、Parquet、JSON 和空值](04-io-and-types.md) — 2026-12-03
  - `read_*` 与 `scan_*`、schema 推断、Parquet 中间格式、null 与 NaN 的区别。
- [（五）分组、连接与窗口，把多张表拼成答案](05-groupby-joins-windows.md) — 2026-12-03
  - `group_by` 聚合、`over` 窗口、四种 join，以及 null 键和顺序的坑。
- [（六）惰性查询与执行计划，让优化器先干活](06-lazy-and-query-plan.md) — 2026-12-03
  - `explain()`、谓词/投影下推、out-of-core、`sink_parquet` 和 `collect_all`。
- [（七）从 pandas 迁移，互操作、性能与七个坑](07-pandas-migration.md) — 2026-12-03
  - `to_pandas`/`from_pandas`、Index 与 null 的边界问题、表达式与 UDF 的性能差。

## 适合谁

- 用过 pandas，想换一套更适合大数据清洗/ETL 的 DataFrame 工具；
- 刚开始学 Polars，不想只看 API 列表，想知道「为什么这样设计」；
- 已经在用 Polars，但不确定 lazy、streaming、`map_elements` 该什么时候用。

不假设读者懂 Rust。所有示例都是 Python。

## 学习路径

```mermaid
flowchart LR
    A["（一）执行模型<br/>为什么是 Polars"] --> B["（二）DataFrame / Series<br/>数据怎么组织"]
    B --> C["（三）表达式<br/>怎么描述计算"]
    C --> D["（四）IO 与类型<br/>数据怎么进出"]
    D --> E["（五）分组 / 连接 / 窗口<br/>怎么得到答案"]
    E --> F["（六）Lazy 与执行计划<br/>怎么让查询更快"]
    F --> G["（七）pandas 迁移<br/>怎么落到真实项目"]
```

如果只读一篇，先读（一）；如果要马上上手，读（二）（三）（四）；如果已经在写生产管道，直接看（六）。

## 运行环境

- Polars 2.2.0
- Python 3.12.13
- pandas 3.1.2（仅对比用）
- pyarrow 26.0.1
- Apple M3，8 核，16 GB 内存

安装：

```bash
uv add polars
# 需要 pandas 互操作时
uv add "polars[pandas,pyarrow]"
```

系列里的 `orders.csv` / `customers.csv` 是演示数据，可直接复制文章中的 CSV 块复现。
