# AKShare 源码阅读（七）：DataFrame 作为唯一出口

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（7/11）。

## 目录

- [为什么所有接口都返回 DataFrame](#为什么所有接口都返回-dataframe)
- [契约一：返回类型被测试锁死](#契约一返回类型被测试锁死)
- [契约二：列名是中文业务名](#契约二列名是中文业务名)
- [按位置命名 vs 按字段重命名](#按位置命名-vs-按字段重命名)
- [契约三：空结果也要有列](#契约三空结果也要有列)
- [单位与类型：最容易出错的"隐形契约"](#单位与类型最容易出错的隐形契约)
- [常量为什么集中到 `cons.py`](#常量为什么集中到-conspy)
- [测试如何守住列契约](#测试如何守住列契约)
- [优秀代码：`set_df_columns` 与空表契约](#优秀代码set_df_columns-与空表契约)
- [骨架代码：一个标准接口的五步结构](#骨架代码一个标准接口的五步结构)
- [局限](#局限)

## 为什么所有接口都返回 DataFrame

AKShare 的 952 个接口，返回类型只有一个：`pandas.DataFrame`。这不是随便定的，而是由消费端倒推出来的：

- AKTools 的 HTTP API 把返回值直接转成表格/JSON；
- MCP 服务把返回值当作"可展示的数据表"交给 LLM；
- 下游用户无论用 pandas、Polars 还是导出 CSV，DataFrame 都是最短路径。

如果有的接口返回字符串、有的返回字典、有的返回列表，消费端就要为每个接口写适配。`tests/test_return_dataframe.py` 的注释记录了这个历史：

```text
AKTools 的 HTTP 与 MCP 服务把接口的返回值当作表格处理；1.20.65 之前有 13 个接口返回字符串、
列表、元组或字典，另有 4 个在非交易日返回 None。全程不联网。
```

这句话说明两件事：**契约是后来统一的**，以及**统一契约需要测试来守**。

```mermaid
flowchart LR
    A["上游响应<br/>JSON / JS / HTML / 文件"] --> B["解析成记录"]
    B --> C["rename<br/>按上游字段名映射"]
    C --> D["显式选列<br/>挡住上游新增字段"]
    D --> E["类型转换<br/>to_numeric / to_datetime"]
    E --> F["单位归一<br/>手 / 股 / 元 / %"]
    F --> G["DataFrame<br/>列名 / 顺序 / 空表契约"]
```

## 契约一：返回类型被测试锁死

`test_return_dataframe.py` 用两种方式检查：

**（1）函数签名注解**：

```python
def test_every_interface_is_annotated_as_dataframe():
    wrong = [
        name
        for name in INTERFACES
        if inspect.signature(getattr(ak, name)).return_annotation is not pd.DataFrame
    ]
    assert wrong == [], f"返回值注解不是 pd.DataFrame 的接口: {wrong}"
```

**（2）AST 扫描函数体里的 `return`**，凡是返回常量、字典、列表、元组、集合、f-string 的，一律失败：

```python
_NOT_A_TABLE = (ast.Constant, ast.Dict, ast.List, ast.Tuple, ast.Set, ast.JoinedStr)

def _bad_returns(func) -> list:
    tree = ast.parse(textwrap.dedent(inspect.getsource(func)))
    found = []

    def visit(node):
        for child in ast.iter_child_nodes(node):
            if isinstance(child, (ast.FunctionDef, ast.AsyncFunctionDef, ast.Lambda)):
                continue
            if isinstance(child, ast.Return) and (
                child.value is None or isinstance(child.value, _NOT_A_TABLE)
            ):
                found.append(ast.unparse(child))
            visit(child)

    visit(tree.body[0])
    return found
```

这个测试覆盖了 952 个公开接口，但每条接口的 `return` 路径远多于 952 条——AST 扫描是**结构约束**，不是行为测试。它能防住"直接返回字面量"的退化，不能证明每条路径都返回正确的表，后者靠接口自己的回归测试。

一个例外是 `stock_a_code_to_symbol`：它是给 `Series.apply` 用的字符串工具函数，不登记为数据接口，但仍在 `__all__` 里：

```python
def test_stock_a_code_to_symbol():
    assert ak.stock_a_code_to_symbol("600000") == "sh600000"
    ...
    assert "stock_a_code_to_symbol" not in INTERFACES
    assert "stock_a_code_to_symbol" in ak.__all__
```

## 契约二：列名是中文业务名

大多数 A 股接口返回中文列名：

```text
日期  股票代码  开盘  收盘  最高  最低  成交量  成交额  振幅  涨跌幅  涨跌额  换手率
```

对中文用户，这比 `date / open / close / high / low / volume / amount` 更直观；对跨语言或 AI 消费，则多了一层映射成本。AKShare 的选择是**优先面向人读**，把机器可读的字段说明放进 `interfaces.json` 的 `outputs` 表：

```json
"outputs": [
  {"name": "日期", "type": "object", "desc": "交易日"},
  {"name": "股票代码", "type": "str", "desc": "不带市场标识的股票代码"},
  {"name": "成交量", "type": "int64", "desc": "注意单位：手"}
]
```

但这套契约并不完全统一：新浪、腾讯的行情接口返回英文列名（`date/open/high/low/close/volume/amount/turnover`），东方财富的接口返回中文列名。同一个业务概念，列名和单位都不同——这一点在第四篇的对比表里已经展开。

## 按位置命名 vs 按字段重命名

AKShare 里最常见的列名写法是：

```python
temp_df.columns = ["日期", "开盘", "收盘", "最高", "最低", "成交量", "成交额", ...]
```

它依赖"上游返回的字段顺序永远不变"。上游加一个字段，就会抛 `Length mismatch`，这是接口失效最常见的原因之一。更好的写法是：

```python
temp_df = temp_df.rename(
    columns={
        "REPORT_DATE": "日期",
        "OPEN": "开盘",
        "CLOSE": "收盘",
        # 其余列同理
    }
)
temp_df = temp_df[
    [
        "日期",
        "开盘",
        "收盘",
        # 其余列同理
    ]
]
```

`rename` 按字段名映射，上游加字段不会炸；显式选列则保证多出来的字段不会漏给用户。`tests/test_positional_columns.py` 用 AST 统计"赋值右侧是列表字面量"的 `df.columns = [...]` 写法，并维护一份**只许减少、不许新增**的基线：

```text
当前快照：tests/positional_columns_baseline.json 记录 169 个文件、445 处。
```

这个数字很有信息量：项目自己清楚存量写法有问题，但没有选择一次性大重构，而是用棘轮（ratchet）逐步偿还。新增代码必须用 `rename`，老代码修一处、基线减一处。

## 契约三：空结果也要有列

最容易被忽略的契约是"没有数据时返回什么"。AKShare 里存在两种都算合理的语义：

**（1）空表 + 告警**：非交易日不应该发请求，返回带列名的空表，并提醒用户：

```python
def test_non_trading_day_returns_an_empty_frame(monkeypatch):
    def no_network(*args, **kwargs):
        raise AssertionError("不应发出请求")

    monkeypatch.setattr(option_commodity.http, "post", no_network)
    with pytest.warns(UserWarning, match="非交易日"):
        vol = ak.option_vol_gfex(symbol="碳酸锂", date="20261114")
    assert vol.empty and list(vol.columns) == ["合约系列", "隐含波动率"]
```

**（2）区分"无数据"和"失败"**：`futures_rank_sum` 在没有数据时返回空表，在接口失败时抛 `APIError`：

```python
def test_futures_rank_sum_non_trading_day_and_failure(monkeypatch):
    monkeypatch.setattr(futures_cot, "_futures_rank_sum", lambda **kwargs: None)
    df = ak.futures_rank_sum(date="20261114", symbols="RB")
    assert df.empty and list(df.columns) == futures_cot.RANK_SUM_COLUMNS
    monkeypatch.setattr(futures_cot, "_futures_rank_sum", lambda **kwargs: False)
    with pytest.raises(APIError):
        ak.futures_rank_sum(date="20261113", symbols="RB")
```

这里 `None`（没有数据）和 `False`（失败）被刻意区分：前者是正常业务状态，后者是错误。**空表不是失败，失败也不应该伪装成空表。**

但也有反例：`stock_zh_a_hist_em` 在无数据时返回 `pd.DataFrame()`，0 行 0 列，没有列名。这类不一致是存量债务，不是设计目标。

## 单位与类型：最容易出错的"隐形契约"

列名之外，还有四个必须核对的东西：**单位、类型、索引、时间格式**。

### 单位

以 A 股日线为例：

| 字段 | 东方财富 `_em` | 新浪 `_sina` | 腾讯 `_tx` |
|------|---------------|-------------|-----------|
| 成交量 | 手 | 股 | 股（内部 ×100） |
| 成交额 | 元 | 元 | 元（内部 ×10000） |
| 换手率 | % | 小数（成交量/流通股本） | 小数（内部 ÷100） |

腾讯的 `_tx_volume_multiplier` 是单位归一的好例子：

```python
def _tx_volume_multiplier(symbol: str) -> int:
    """
    腾讯只对科创板股票（sh688）和科创板 CDR（sh689）返回“股”，其余均为“手”，
    包括沪深主板、创业板、北交所、B 股、ETF 以及指数（sh000/sz399，含科创 50）。
    依据：成交额除以成交量，按“手”换算后落在当日最低价与最高价之间；
    指数的成交额除以成交量约为 1000～8000 元，只能是每手金额。
    """
    if symbol.startswith(("sh688", "sh689")):
        return 1
    return 100
```

注意它的判定不是"某个市场统一 ×100"，而是按代码段区分——这是从数据反推出来的，不是拍脑袋。

### 类型

数值列统一用 `pd.to_numeric(..., errors="coerce")`：上游偶尔返回 `"-"`、空字符串、`"null"`，转成 NaN 比抛异常更符合"表格数据"的语义。

日期列统一用：

```python
temp_df["日期"] = pd.to_datetime(temp_df["日期"], errors="coerce").dt.date
```

即 **`datetime.date` 对象**，不是字符串。这样用户可以直接做日期比较、排序，导出时也不会带时间部分。

### 索引

这里最不统一：

- `stock_zh_a_hist_em`：RangeIndex，日期是一列；
- `_stock_zh_a_daily_sina`：内部用 DatetimeIndex 对齐因子，返回前 `reset_index()`，日期变成一列；
- 腾讯版：内部 DatetimeIndex 去重排序，最后 `reset_index(drop=True)`，日期是一列。

对用户来说"日期是一列"比较一致，但中间过程用索引做 as-of 对齐、最后再落地成列，是这个库常见的模式。

## 常量为什么集中到 `cons.py`

`akshare/stock/cons.py` 有 1101 行，里面是 URL 模板、请求 payload、列名映射、甚至 `hk_js_decode` 这样的 JS 解码器。例如：

```python
zh_sina_a_stock_url = "http://vip.stock.finance.sina.com.cn/quotes_service/api/json_v2.php/Market_Center.getHQNodeData"
zh_sina_a_stock_payload = {
    "page": "1",
    "num": "80",
    "sort": "symbol",
    "asc": "1",
    "node": "hs_a",
    "symbol": "",
    "_s_r_a": "page",
}
zh_sina_a_stock_hfq_url = "https://finance.sina.com.cn/realstock/company/{}/hfq.js"
zh_sina_a_stock_qfq_url = "https://finance.sina.com.cn/realstock/company/{}/qfq.js"
```

集中管理的好处是：同一数据源的多个接口共享协议知识，上游改地址只改一处；`stock_hist_tx.py` 复用 `index/index_stock_zh.py` 的列定义和单位换算，也是同样的思路。

代价是 `cons.py` 变成了一个"什么都有"的杂物间：URL、payload、列名、JS 源码混在一起，没有清晰的边界。这是大多数"务实型"数据抓取项目的常见状态。

## 测试如何守住列契约

`tests/test_column_names.py` 收集了几个真实的列名瑕疵，每个都对应一类上游格式问题：

**（1）定宽文本的补齐空格**：郑商所期权文件用空格把单元格补齐到固定宽度，直接读会带尾随空格；接口要 strip 后再返回。

```python
def test_option_hist_yearly_czce_strips_padding(monkeypatch):
    ...
    assert list(df.columns) == ["交易日期", "合约代码", "昨结算", ...]
    assert df["持仓量"].tolist() == ["2", "1,155"]
```

**（2）没有表头的 HTML 表格**：新浪外盘期货详情页的第 7 张表是"项目-内容"三组一行，没有表头，接口把它规范成 `item`/`value` 两列。

**（3）`reset_index()` 泄漏行号**：上期所日行情过滤掉 efp 行后 `reset_index()` 没 `drop`，多出一列不连续的行号；测试断言列和索引都正确。

**（4）上游新增字段**：中证商品指数上游多了十多个字段，过去会原样带出英文字段名；现在显式选择 6 列。

**（5）列名随版本漂移**：`stock_register_db` 从 2 列恢复为 14 列，测试逐列断言。

这些测试的共同点是：**不测"数据值对不对"（那需要联网），只测"形状对不对"**——列名、列顺序、索引、空值。这是数据接口库里性价比最高的一类测试。

## 优秀代码：`set_df_columns` 与空表契约

### 源码

```python
# akshare/utils/func.py:173-187
def set_df_columns(df: pd.DataFrame, cols: List[str]) -> pd.DataFrame:
    """
    设置 pandas.DataFrame 为空的情况
    :param df: 需要设置命名的数据框
    :type df: pandas.DataFrame
    :param cols: 字段的列表
    :type cols: list
    :return: 重新设置后的数据
    :rtype: pandas.DataFrame
    """
    if df.shape == (0, 0):
        return pd.DataFrame(data=[], columns=cols)
    else:
        df.columns = cols
        return df
```

### 好在哪

- **空表也带列名**：下游不用判断"有没有列"，可以直接 `df["日期"]`；
- **一个函数同时管两种路径**：空表构造带列名的空表，非空表按位置命名（遗留写法）；
- **很小**：15 行，没有依赖，测试容易覆盖。

它不解决"按位置命名"的根本问题，但至少保证了空结果的形状一致。更好的版本是用 `rename` + 显式选列，把"空表带列名"作为统一出口。

### 模式

**空对象模式（Null Object）**：用"带结构、无数据"的对象代替 `None`，让调用方无需分支处理。

### 骨架代码

```python
def ensure_columns(df: pd.DataFrame, columns: list[str]) -> pd.DataFrame:
    if df.empty and len(df.columns) == 0:
        return pd.DataFrame(columns=columns)
    missing = [c for c in columns if c not in df.columns]
    if missing:
        raise ValueError(f"缺少列: {missing}")
    return df[columns]
```

## 骨架代码：一个标准接口的五步结构

把 AKShare 接口的共性压缩一下，基本是五步：

```python
def some_interface(symbol: str = "000001") -> pd.DataFrame:
    # 1. 参数校验与映射
    symbol = normalize_symbol(symbol)
    params = {}  # 按接口填写

    # 2. 请求
    r = http.get(url, params=params)
    data = jsonish.loads(r.text)

    # 3. 解析成记录
    records = data["data"]["list"]
    df = pd.DataFrame(records)

    # 4. 重命名并按字段选列（不要按位置）
    df = df.rename(columns={
        "SECURITY_CODE": "代码",
        "SECURITY_NAME_ABBR": "名称",
        "CLOSE": "最新价",
    })
    df = df[["代码", "名称", "最新价"]]

    # 5. 类型转换与单位归一
    df["最新价"] = pd.to_numeric(df["最新价"], errors="coerce")
    df["日期"] = pd.to_datetime(df["日期"], errors="coerce").dt.date
    return df
```

如果每个接口都遵守这五步，列契约、空表契约、单位契约就能保持一致。AKShare 的问题是历史存量太杂，不能一次性强推；它的解法是用测试和基线逐步收敛。

## 局限

- 中文列名对中文用户友好，但跨语言/跨系统消费需要额外映射；
- 列名与单位不统一：东方财富中文列 vs 新浪/腾讯英文列；换手率 % vs 小数；
- 445 处按位置命名仍在基线里，上游加字段就会 `Length mismatch`；
- 空结果行为不一致：有的 0×0，有的带列名，有的告警；
- 文档输出表和真实返回可能漂移，1.20.68 一次性同步了 63 个接口的输出表，说明人工维护文档的滞后是常态；
- 索引不统一：日期有时是列、有时是索引，用户需要自己 `reset_index()`。

如果只带走一条原则：**数据接口的契约不止是"返回 DataFrame"，还包括列名、列顺序、单位、空值、索引和时间格式六件事；只测返回类型，等于没测契约。**
