# AKShare 源码阅读（四）：同一件事，三种写法——A 股日线

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（4/11）。

## 目录

- [同一个业务问题，三个数据源](#同一个业务问题三个数据源)
- [东方财富：薄适配器](#东方财富薄适配器)
- [新浪：把复权数学搬回本地](#新浪把复权数学搬回本地)
- [腾讯：按时间窗翻页 + 单位归一](#腾讯按时间窗翻页--单位归一)
- [三种实现的对比表](#三种实现的对比表)
- [复权到底在做什么](#复权到底在做什么)
- [优秀代码 1：`ffill_to_index` 的 as-of 对齐](#优秀代码-1ffill_to_index-的-as-of-对齐)
- [优秀代码 2：`resample_kline` 的聚合映射](#优秀代码-2resample_kline-的聚合映射)
- [设计启示：同一个概念，三份契约](#设计启示同一个概念三份契约)
- [局限](#局限)

## 同一个业务问题，三个数据源

"给我某只 A 股某段时间的日线，可选前复权/后复权"是 AKShare 里最常用的需求。库里有三个接口做同一件事：

| 接口 | 数据源 | 模块 |
|------|--------|------|
| `stock_zh_a_hist_em` | 东方财富 | `stock/quote/stock_hist_em.py` |
| `stock_zh_a_hist_sina` | 新浪财经 | `stock/quote/stock_zh_a_sina.py` |
| `stock_zh_a_hist_tx` | 腾讯证券 | `stock/quote/stock_hist_tx.py` |

参数看起来几乎一样，代码量却差了一个数量级：东方财富版 85 行，新浪版 210 多行，腾讯版 84 行。差异不在"代码写得好不好"，而在**上游把多少工作留给了客户端**。

```mermaid
flowchart LR
    subgraph EM["东方财富"]
        E1["kline/get<br/>fqt=0/1/2"] --> E2["klines: CSV 字符串数组"]
        E2 --> E3["按位置命名中文列<br/>to_numeric"]
    end
    subgraph SINA["新浪财经"]
        S1["klc_td_sh.txt<br/>JS 赋值"] --> S2["mini-racer 解码"]
        S2 --> S3["行情 + 股本 + 复权因子<br/>三份数据"]
        S3 --> S4["ffill_to_index 对齐<br/>qfq 除法 / hfq 乘法"]
    end
    subgraph TX["腾讯"]
        T1["每 2 年一个窗口<br/>640 条上限"] --> T2["_var= 函数包装<br/>jsonish 解析"]
        T2 --> T3["volume ×100<br/>amount ×10000<br/>turnover ÷100"]
    end
    E3 --> OUT["pandas.DataFrame"]
    S4 --> OUT
    T3 --> OUT
```

## 东方财富：薄适配器

```python
# akshare/stock/quote/stock_hist_em.py:952-1036（节选）
def stock_zh_a_hist_em(
    symbol: str = "000001",
    period: str = "daily",
    start_date: str = "19700101",
    end_date: str = "20500101",
    adjust: str = "",
) -> pd.DataFrame:
    market_code = 1 if symbol.startswith("6") else 0
    adjust_dict = {"qfq": "1", "hfq": "2", "": "0"}
    period_dict = {"daily": "101", "weekly": "102", "monthly": "103"}
    url = "https://push2his.eastmoney.com/api/qt/stock/kline/get"
    params = {
        "fields1": "f1,f2,f3,f4,f5,f6",
        "fields2": "f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61,f116",
        "ut": "7eea3edcaed734bea9cbfc24409ed989",
        "klt": period_dict[period],
        "fqt": adjust_dict[adjust],
        "secid": f"{market_code}.{symbol}",
        "beg": start_date,
        "end": end_date,
    }
    r = http.get(url, params=params)
    data_json = r.json()
    if not (data_json["data"] and data_json["data"]["klines"]):
        return pd.DataFrame()
    temp_df = pd.DataFrame([item.split(",") for item in data_json["data"]["klines"]])
    temp_df["股票代码"] = symbol
    temp_df.columns = ["日期", "开盘", "收盘", "最高", "最低", "成交量",
                       "成交额", "振幅", "涨跌幅", "涨跌额", "换手率", "股票代码"]
    temp_df["日期"] = pd.to_datetime(temp_df["日期"], errors="coerce").dt.date
    # 其余 11 列同理逐列 to_numeric，最后按固定顺序选列
    return temp_df[
        [
            "日期",
            "股票代码",
            "开盘",
            "收盘",
            "最高",
            "最低",
            "成交量",
            "成交额",
            "振幅",
            "涨跌幅",
            "涨跌额",
            "换手率",
        ]
    ]
```

三个参数映射表把 Python 世界翻译成东方财富的世界：

- `period`：`daily/weekly/monthly` → `klt=101/102/103`；
- `adjust`：空/`qfq`/`hfq` → `fqt=0/1/2`；
- `symbol`：6 开头 → 市场 1，其余 → 市场 0。

**复权是上游算好的**。`fqt=1` 返回前复权价格，`fqt=2` 返回后复权价格，本地不做任何因子运算。周线、月线也是上游聚合好的。所以这个接口只做三件事：参数映射、CSV 字符串拆列、类型转换。

注意一个契约瑕疵：无数据时返回 `pd.DataFrame()`（0 行 0 列），而不是"带列名的空表"。`stock_zh_a_hist_tx` 和很多其他接口会返回带列名的空表；这里不一致。使用方如果要拼表，最好自己判断列是否为空。

## 新浪：把复权数学搬回本地

新浪只提供三份原料：

1. **行情**：`https://quotes.sina.cn/cn/api/jsonp.php/var%20_{symbol}=/KC_MarketDataService.getKLineData?...`，返回的是 `var _sh600000 = ...;` 形式的 JS 赋值，内容是加密的；
2. **股本**：`StockService.getAmountBySymbol` 返回流通股本变动记录；
3. **复权因子**：`qfq.js` / `hfq.js` 返回因子表。

客户端要自己完成：解密、对齐、复权、换手率、可选的周/月线合成。

### 第一步：用 JS 解码行情

```python
# akshare/stock/quote/stock_zh_a_sina.py:188-215（节选）
r = http.get(zh_sina_a_stock_hist_url.format(symbol))
if r.status_code == 404:
    raise InvalidParameterError(
        f"新浪财经没有 {symbol} 的历史行情，请检查股票代码，格式如 sh600000、sz000001、bj920000"
    )
js_code = py_mini_racer.MiniRacer()
js_code.eval(hk_js_decode)
dict_list = js_code.call(
    "d", r.text.split("=")[1].split(";")[0].replace('"', "")
)  # 执行js解密代码
data_df = pd.DataFrame(dict_list)
```

`hk_js_decode` 是内置在 `stock/cons.py` 里的 JS 解码器；新浪把行情编码成一串字符，必须执行它的 JS 才能还原成对象数组。这一步在第六篇会展开。

接着按索引去重、排序：

```python
data_df.index = pd.to_datetime(data_df["date"], errors="coerce").dt.tz_localize(None)
data_df = data_df[~data_df.index.duplicated(keep="first")].sort_index()
```

注释里记录了一个真实的坑：不能按开高低收量去重，冷门股不同交易日的价量可能完全相同（#7477），只能按日期索引去重。

### 第二步：股本与换手率

```python
r = http.get(zh_sina_a_stock_amount_url.format(symbol, symbol))
if "[" in r.text:
    amount_data_json = jsonish.loads(r.text[r.text.find("[") : r.text.rfind("]") + 1])
else:
    warnings.warn(
        f"新浪财经没有 {symbol} 的股本数据（通常是已退市的股票），"
        "outstanding_share 与 turnover 为空"
    )
    amount_data_json = []
    price_columns = ["open", "high", "low", "close", "volume", "amount"]
```

已退市的股票有历史行情，但股本接口返回 `(null)`。原先直接解析空文本会报与原因无关的 `JSONDecodeError`，现在改为显式告警并留下空列。这是"数据缺失"与"接口失败"分开处理的典型例子。

股本单位是万股，转成股：

```python
temp_df["outstanding_share"] = temp_df["outstanding_share"] * 10000
temp_df["turnover"] = temp_df["volume"] / temp_df["outstanding_share"]
```

注意新浪的 `turnover` 是**小数**（0.0021 = 0.21%），而东方财富的"换手率"单位是 **%**（0.21）。同一个业务指标，两个接口的契约不同，这是跨源使用时最容易踩的坑之一。

### 第三步：复权因子对齐

```python
def _fq_factor(method: str) -> pd.DataFrame:
    if method == "hfq":
        r = http.get(zh_sina_a_stock_hfq_url.format(symbol))
        hfq_factor_df = pd.DataFrame(
            ast.literal_eval(r.text.split("=")[1].split("\n")[0])["data"]
        )
        ...
        hfq_factor_df.columns = ["date", "hfq_factor"]
        hfq_factor_df.index = pd.to_datetime(hfq_factor_df.date)
        ...
```

因子表是按"变动日期"记录的，不是每个交易日都有。对齐用的是 `ffill_to_index`：

```python
temp_df = temp_df.join(ffill_to_index(hfq_factor_df, temp_df.index))
temp_df["open"] = temp_df["open"] * temp_df["hfq_factor"]
temp_df["high"] = temp_df["high"] * temp_df["hfq_factor"]
temp_df["close"] = temp_df["close"] * temp_df["hfq_factor"]
temp_df["low"] = temp_df["low"] * temp_df["hfq_factor"]
```

前复权则是除法：

```python
temp_df["open"] = temp_df["open"] / temp_df["qfq_factor"]
```

为什么一个乘一个除？见下面的"复权到底在做什么"。

### 第四步：周线 / 月线合成

新浪上游只有日线，`period="weekly"` 或 `"monthly"` 时本地合成：

```python
# stock_zh_a_sina.py:322-351（节选）
def stock_zh_a_hist_sina(
    symbol: str = "sh603843",
    period: str = "daily",
    start_date: str = "19900101",
    end_date: str = "21000118",
    adjust: str = "",
) -> pd.DataFrame:
    check_kline_period(period, adjust)
    if period == "daily":
        return _stock_zh_a_daily_sina(
            symbol=symbol, start_date=start_date, end_date=end_date, adjust=adjust
        )
    temp_df = _stock_zh_a_daily_sina(symbol=symbol, adjust=adjust)
    return resample_kline(temp_df, period, start_date, end_date)
```

`check_kline_period` 还挡住了一个语义错误：复权因子（`adjust` 以 `-factor` 结尾）不是行情，不能和 weekly/monthly 一起用。

## 腾讯：按时间窗翻页 + 单位归一

腾讯接口的 URL 是：

```text
https://proxy.finance.qq.com/ifzqgtimg/appstock/app/newfqkline/get
```

参数形如：

```python
params = {
    "_var": f"kline_day{adjust}{year}",
    "param": f"{symbol},day,{year}-01-01,{year + 1}-12-31,640,{adjust}",
    "r": "0.8205512681390605",
}
```

一次最多 640 条，所以按 **2 个自然年**一个窗口翻页（约 490 个交易日，留出余量）：

```python
_TX_YEARS_PER_REQUEST = 2
range_end = min(end.year, datetime.date.today().year) + 1
for year in tqdm(range(start.year, range_end, _TX_YEARS_PER_REQUEST), leave=False):
    ...
```

起始年份也不是随便给的。`get_tx_start_year()` 先请求 `weekTrends` 接口拿到该证券最早的数据日期，再与用户传入的 `start_date` 取较大值；北交所股票 `weekTrends` 返回空，则改用"从日 K 向前翻页，不足一页即到头"的兜底（`_get_tx_first_kline_date`）。

返回文本是 `_var=kline_dayqfq2024={...}` 的函数包装，所以：

```python
data_json = jsonish.loads(data_text[data_text.find("={") + 1 :])["data"][symbol]
if "day" in data_json.keys():
    temp_df = pd.DataFrame(data_json["day"])
elif "hfqday" in data_json.keys():
    temp_df = pd.DataFrame(data_json["hfqday"])
else:
    temp_df = pd.DataFrame(data_json["qfqday"])
```

复权同样由上游提供，只是键名不同：不复权 `day`、后复权 `hfqday`、前复权 `qfqday`。

最后是单位归一，这是腾讯版最值得读的部分：

```python
big_df = big_df.iloc[:, _TX_KLINE_FIELDS]
big_df.columns = _TX_COLUMNS
...
big_df["volume"] = big_df["volume"] * _tx_volume_multiplier(symbol)
big_df["turnover"] = big_df["turnover"] / 100
big_df["amount"] = big_df["amount"] * 10000
```

`_tx_volume_multiplier` 的判定逻辑来自对上游的实测：

```python
# akshare/index/index_stock_zh.py:335-345
def _tx_volume_multiplier(symbol: str) -> int:
    """返回腾讯成交量换算为股的乘数。

    腾讯只对科创板股票（sh688）和科创板 CDR（sh689）返回“股”，其余均为“手”，
    包括沪深主板、创业板、北交所、B 股、ETF 以及指数（sh000/sz399，含科创 50）。
    依据：成交额除以成交量，按“手”换算后落在当日最低价与最高价之间；
    指数的成交额除以成交量约为 1000～8000 元，只能是每手金额。
    """
    if symbol.startswith(("sh688", "sh689")):
        return 1
    return 100
```

这段注释是整篇文章最像"工程实录"的地方：没有官方文档告诉你单位，作者用"成交额 ÷ 成交量应落在当日价格区间"这个可验证的不变量反推出乘数，并用指数数据交叉验证。

## 三种实现的对比表

| 维度 | 东方财富 `_em` | 新浪 `_sina` | 腾讯 `_tx` |
|------|---------------|-------------|-----------|
| 代码格式 | 6 位数字 | 带 `sh/sz/bj` 前缀 | 可带可不带，内部补全 |
| 周期 | daily / weekly / monthly（上游） | daily / weekly / monthly（本地合成） | 仅 daily |
| 复权 | 上游 `fqt` 参数 | 本地因子表乘除 | 上游 `day/hfqday/qfqday` |
| 复权因子接口 | 无 | `qfq-factor` / `hfq-factor` | 无 |
| 返回列名 | 中文（日期、开盘…） | 英文（date、open…） | 英文（date、open…） |
| volume 单位 | 手 | 股 | 股（内部 ×100 或 ×1） |
| amount 单位 | 元 | 元 | 元（内部 ×10000） |
| turnover | % | 小数（成交量/流通股本） | 小数（内部 ÷100） |
| 无数据 | 0 行 0 列 | 取决于上游，可能告警 | 带列名空表 |
| 额外限制 | push2 限流 | 大量抓取封 IP | 每窗 640 条 |

这张表解释了一个经常被问到的问题：**为什么不能把三个接口当成完全等价的替代品？** 参数接口像，但单位和列名不一样；直接换接口，代码可能不报错却算出错误的收益率。

## 复权到底在做什么

前复权：**保持当前价格不变**，把历史价格按因子调整，使价格序列连续。实现上是历史价格 **除以** `qfq_factor`。

后复权：**保持历史价格不变**，把之后的价格按因子调整。实现上是价格 **乘以** `hfq_factor`。

两者的因子表都由交易所的除权除息事件决定。关键点是：**因子只在事件日变化**，所以要把"按事件日期记录"的因子表，对齐到"每个交易日"：

```python
def ffill_to_index(df: pd.DataFrame, index: pd.Index) -> pd.DataFrame:
    df = df[~df.index.duplicated(keep="last")].sort_index()
    return df.reindex(df.index.union(index)).ffill().reindex(index)
```

这三行做的事情是"as-of join"：对每个交易日，取不晚于它的最近一条因子记录。先取并集、再前向填充、最后只保留交易日，既不会带进非交易日的行，也能处理"变动日不是交易日"的情况。

## 优秀代码 1：`ffill_to_index` 的 as-of 对齐

### 源码

```python
# akshare/utils/func.py:73-86
def ffill_to_index(df: pd.DataFrame, index: pd.Index) -> pd.DataFrame:
    """
    把按变动日期记录的数据（股本、复权因子等）对齐到指定日期：每个日期取不晚于它的最近一条记录
    先在两组日期的并集上前向填充，再只保留指定日期，因此变动日不是交易日时也能取到正确的值，
    且不会多出非交易日的行。早于第一条记录的日期为 NaN；同一日期有多条记录时取最后一条
    """
    df = df[~df.index.duplicated(keep="last")].sort_index()
    return df.reindex(df.index.union(index)).ffill().reindex(index)
```

### 好在哪

- **三行解决 as-of join**：不用 `merge_asof`，也不用手写循环；
- **并集 + 前向填充 + 回切**：保证只输出目标日期，且变动日落在非交易日也能正确携带；
- **重复日期取最后一条**：上游同一天可能有多条股本变动，保留最后一条是业务上更合理的选择；
- **对 NaN 有明确语义**：早于第一条记录的日期保持 NaN，而不是用未来值倒填。

### 模式

**As-of join（按时间点对齐）**：把低频事件表对齐到高频时间轴，取"该时点之前最近的一条"。

### 骨架代码

```python
def asof_align(events: pd.DataFrame, target_index: pd.Index) -> pd.DataFrame:
    """events 以 DatetimeIndex 为索引，按变动日期记录。"""
    events = events[~events.index.duplicated(keep="last")].sort_index()
    return (
        events.reindex(events.index.union(target_index))
        .ffill()
        .reindex(target_index)
    )

# 股本、复权因子、基金份额、分红记录，都可以用同一个函数对齐到交易日
```

## 优秀代码 2：`resample_kline` 的聚合映射

### 源码

```python
# akshare/utils/func.py:124-170（节选）
def resample_kline(df, period, start_date="", end_date=""):
    freq = KLINE_PERIODS[period]
    if freq is None or df.empty:
        return df
    dates = pd.to_datetime(df["date"])
    df = df.iloc[dates.argsort(kind="stable").to_numpy()]
    key = pd.to_datetime(df["date"]).dt.to_period(freq).rename(None)
    how = {}
    for col in df.columns:
        if col in _KLINE_FIRST:
            how[col] = "first"
        elif col in _KLINE_MAX:
            how[col] = "max"
        elif col in _KLINE_MIN:
            how[col] = "min"
        elif col in _KLINE_SUM:
            # 整个周期都没有数据时保持为空，而不是 0
            how[col] = lambda x: x.sum(min_count=1)
        else:
            how[col] = "last"
    temp_df = df.groupby(key, sort=True).agg(how).reset_index(drop=True)
```

配套的列分组：

```python
KLINE_PERIODS = {"daily": None, "weekly": "W", "monthly": "M"}
_KLINE_FIRST = {"open", "prevclose"}
_KLINE_MAX = {"high"}
_KLINE_MIN = {"low"}
_KLINE_SUM = {"volume", "amount", "turnover", ...}
```

### 好在哪

- **聚合规则按列声明**：开盘取第一、最高取 max、最低取 min、成交量/额/换手率求和、其余取最后一条；比写 10 个 if 清楚；
- **`sum(min_count=1)`**：整个周期没有数据时保持 NaN，而不是悄悄变成 0；
- **先排序再分组**：`argsort(kind="stable")` 保证同一周期内"第一/最后"有确定含义；
- **`to_period("W"/"M")`**：周线按自然周、月线按自然月分组，与行情软件的口径一致；
- **日期取周期内最后一个交易日**：`else` 分支的 "last" 让 `date` 列自然落在周期末尾。

### 模式

**声明式聚合（declarative aggregation）**：用"列 → 聚合函数"的映射表代替过程式 if/else，新增列时只改映射表。

### 骨架代码

```python
AGG_BY_COLUMN = {
    "open": "first",
    "high": "max",
    "low": "min",
    "volume": lambda s: s.sum(min_count=1),
    "amount": lambda s: s.sum(min_count=1),
    # 未列出的列默认取最后一条
}

def resample_bars(df, freq):
    key = pd.to_datetime(df["time"]).dt.to_period(freq)
    how = {col: AGG_BY_COLUMN.get(col, "last") for col in df.columns}
    return df.groupby(key).agg(how).reset_index(drop=True)
```

## 设计启示：同一个概念，三份契约

三个接口并存不是重复劳动，而是**数据源故障时的冗余**：`interfaces.json` 里 `stock_zh_a_hist_em` 的 `alternatives` 字段明确列出了另外两个接口。东方财富 push2 限流时，可以换新浪；新浪封 IP 时，可以换腾讯。

但"可替代"不等于"可直接替换"：

1. **列名不同**：`_em` 用中文，`_sina`/`_tx` 用英文；
2. **单位不同**：换手率一个用 %，两个用小数；成交量 `_em` 用手，另外两个用股；
3. **复权方式不同**：一个是上游算，一个是本地因子表，一个是上游分接口；
4. **空结果行为不同**：0 列、可能缺列、带列名空表。

这也是为什么 `registry_alternatives.json` 的注释强调："同类接口的参数写法与返回列通常不同，调用方需要另行查看各自的说明。"

## 局限

- `stock_zh_a_hist_em` 的市场前缀判断只有"6 开头 → 1，其余 → 0"，对于北交所等新代码段是否始终正确，需要跟随上游变化维护；
- 新浪版把大量逻辑塞进一个函数，复权分支有重复代码（hfq 和 qfq 各写一遍），可读性一般；
- 腾讯版依赖"2 年窗口 + 640 条上限"的经验值，若上游调整上限，需要重新验证；
- 三个接口的单位契约不统一，跨源比较必须先做归一化，这个负担落在用户身上。

如果让我只从这一篇带走一件事：**"同一个业务概念"在源码里往往对应多份互不兼容的契约，读接口不能只看函数签名，必须把"单位、空值、复权、时间范围"四件事逐一核对。**
