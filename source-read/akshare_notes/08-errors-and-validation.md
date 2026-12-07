# AKShare 源码阅读（八）：错误信息也是 API

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（8/11）。

## 目录

- [错误不是异常类的附属品](#错误不是异常类的附属品)
- [异常体系：六个类够不够](#异常体系六个类够不够)
- [参数校验：把文本变成类型](#参数校验把文本变成类型)
- [迁移保护：旧写法要给出路](#迁移保护旧写法要给出路)
- [空数据、失败与告警：三种语义要分开](#空数据失败与告警三种语义要分开)
- [属性错误：改名与拼写提示](#属性错误改名与拼写提示)
- [上游封锁：把解析错误翻译成业务错误](#上游封锁把解析错误翻译成业务错误)
- [测试：错误信息也被断言](#测试错误信息也被断言)
- [优秀代码：`to_int` 的 bool 陷阱](#优秀代码to_int-的-bool-陷阱)
- [优秀代码：`missing_attribute_message` 的分层提示](#优秀代码missing_attribute_message-的分层提示)
- [骨架代码：一个可操作的错误提示](#骨架代码一个可操作的错误提示)
- [局限](#局限)

## 错误不是异常类的附属品

很多库的错误处理只做一件事：定义几个异常类，出问题时 `raise` 一个。AKShare 的做法更进一步：**错误信息本身是用户接口的一部分**。

原因很现实。这个库的失败大多不是程序 bug，而是：

- 上游限流了（该等多久？能不能重试？）；
- 上游反爬了（是不是所有接口都不能用了？有没有替代接口？）；
- 参数写错了（应该是 `YYYYMMDD` 还是 `YYYY-MM-DD`？复权因子能不能配周线？）；
- 接口改名了（新名字是什么？）；
- 非交易日（是没数据，还是接口挂了？）。

这些问题，用户看 traceback 是解决不了的。所以 AKShare 在错误信息上花的功夫，和写接口本身差不多。

## 异常体系：六个类够不够

`akshare/exceptions.py` 只有 43 行：

```python
# 节选，省略了部分 docstring
class AkshareException(Exception):
    """Base exception for akshare library"""
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)

class APIError(AkshareException):
    def __init__(self, message, status_code=None):
        self.status_code = status_code
        super().__init__(f"API Error: {message} (Status code: {status_code})")

class DataParsingError(AkshareException): ...
class InvalidParameterError(AkshareException): ...
class NetworkError(AkshareException): ...
class RateLimitError(AkshareException): ...
```

分类维度很清楚：

| 异常 | 语义 | 用户该做什么 |
|------|------|-------------|
| `InvalidParameterError` | 参数不合法 | 改参数 |
| `NetworkError` | 重试后仍连不上 | 检查网络/代理 |
| `RateLimitError` | 被限流 | 等待，或换数据源 |
| `APIError` | 上游返回非 200 | 看状态码，可能等或换源 |
| `DataParsingError` | 响应无法解析 | 上游格式变了，升级库或报 issue |

HTTP 层还有两个子类，把"可等待"的错误进一步细分：

- `Push2RateLimitError(RateLimitError, requests.exceptions.ConnectionError)`：东方财富 push2 限流；
- `DceBlockedError(APIError)`：大商所反爬 412。

`request.py` 负责把传输层的各种失败映射到这套异常：

```python
try:
    response = http.request_with_retry(...)
except RateLimitError:
    raise
except RequestException as e:
    raise NetworkError(f"Failed to connect after {max_retries} attempts: {str(e)}") from e
if response.status_code == 429:
    raise RateLimitError(...)
if response.status_code != 200:
    raise APIError(..., status_code=response.status_code)
```

所有 `raise ... from e` 都保留了原始异常链，用户既能看业务语义，也能追到底层原因。

```mermaid
flowchart TB
    E["调用失败"] --> Q1{"参数不合法？"}
    Q1 -->|是| P["InvalidParameterError<br/>改参数"]
    Q1 -->|否| Q2{"响应可解析？"}
    Q2 -->|否| D["DataParsingError<br/>上游格式变了"]
    Q2 -->|是| Q3{"状态码 / 封锁状态"}
    Q3 -->|429 或 push2 断连| R["RateLimitError<br/>等待或换源"]
    Q3 -->|412 + dce.com.cn| B["DceBlockedError<br/>换替代接口"]
    Q3 -->|其他非 200| A["APIError<br/>看状态码"]
    Q3 -->|200| Q4{"有数据？"}
    Q4 -->|否| EMPTY["空表 + 告警<br/>正常业务状态"]
    Q4 -->|是| OK["DataFrame"]
```

## 参数校验：把文本变成类型

AKShare 的接口参数绝大多数是字符串，比如 `date="20240101"`、`start_page="1"`。但当用户通过 HTTP API、MCP 或配置文件调用时，参数值往往只能是文本：

```text
fund_fh_em(page="-1") 不等于 -1
search(documented_only="false") 作为布尔值为真
```

`akshare/utils/params.py` 提供两个转换函数：

```python
_TRUE = {"true", "1", "yes", "y", "on"}
_FALSE = {"false", "0", "no", "n", "off"}

def to_int(value: Any, name: str) -> int:
    if isinstance(value, bool):
        raise InvalidParameterError(f"参数 {name} 应为整数，收到 {value!r}")
    if isinstance(value, int):
        return value
    try:
        number = float(str(value).strip())
    except ValueError:
        raise InvalidParameterError(f"参数 {name} 应为整数，收到 {value!r}") from None
    if not number.is_integer():
        raise InvalidParameterError(f"参数 {name} 应为整数，收到 {value!r}")
    return int(number)

def to_bool(value: Any, name: str) -> bool:
    if isinstance(value, bool):
        return value
    text = str(value).strip().lower()
    if text in _TRUE:
        return True
    if text in _FALSE:
        return False
    raise InvalidParameterError(f"参数 {name} 应为 true 或 false，收到 {value!r}")
```

测试覆盖了边界：

```python
@pytest.mark.parametrize("value, expected", [(5, 5), ("5", 5), (" -1 ", -1), ("3.0", 3), (2.0, 2)])
def test_to_int(value, expected):
    assert to_int(value, "page") == expected

@pytest.mark.parametrize("value", ["abc", "1.5", "", True, None])
def test_to_int_rejects(value):
    with pytest.raises(InvalidParameterError, match="page"):
        to_int(value, "page")
```

注意 `"3.0"` 被接受为 3，`"1.5"` 被拒绝——这符合"整数参数"的语义，也避免悄悄截断。`True` 被拒绝是刻意的：Python 里 `bool` 是 `int` 的子类，如果不显式挡住，`to_int(True)` 会返回 1，把布尔参数误当页数。

这还不算完。`tests/test_params.py` 还有一个结构测试，扫描所有公开接口的数字/布尔参数，要求它们必须经过 `to_int` / `to_bool` / `int()` / `float()` 转换：

```python
def test_numeric_params_accept_text():
    """新增数字或布尔参数时，必须在模块里经 to_int、to_bool 或 int()、float() 转换"""
    params = list(_numeric_params())
    assert len(params) >= 5
    missing = []
    for name, param in params:
        source = pathlib.Path(inspect.getsourcefile(getattr(ak, name))).read_text(
            encoding="utf-8"
        )
        patterns = (
            f"to_int({param}",
            f"to_bool({param}",
            f"int({param}",
            f"float({param}",
        )
        if not any(p in source for p in patterns):
            missing.append(f"{name}.{param}")
    assert not missing
```

这是"把规范变成测试"的又一处：不是要求所有参数都支持文本，而是**要求声明为数字/布尔类型的参数必须处理文本输入**。

## 迁移保护：旧写法要给出路

参数语义调整比改名更隐蔽：用户代码不报错，但结果不对。`reject_old_symbol_usage` 专门处理这种情况：

```python
def reject_old_symbol_usage(symbol: str, choices, name: str, example: str) -> None:
    """
    参数含义调整后的保护：旧代码把报表类型传给 symbol 时给出明确的报错
    """
    if symbol in choices:
        raise InvalidParameterError(
            f"{name} 的参数自 1.20.52 起调整：symbol 为代码，"
            f"{symbol} 这类取值改用 indicator 传入，如 {example}"
        )
```

它检查用户传入的 `symbol` 是否其实是 `indicator` 的合法取值；如果是，说明用户还在用旧写法，直接给出新写法和示例。这比"查不到数据返回空表"好得多——后者会让用户以为股票代码写错了。

日期参数也有类似保护：

```python
def _parse_tx_date(value: str, name: str) -> datetime.date:
    text = str(value).strip().replace("-", "")
    if len(text) == 8 and text.isdigit():
        try:
            return datetime.datetime.strptime(text, "%Y%m%d").date()
        except ValueError:
            pass
    raise InvalidParameterError(
        f"{name} 应为 YYYYMMDD 或 YYYY-MM-DD 格式的日期，如 '20240101'，收到 {value!r}"
    )
```

错误信息里带上了正确格式和示例，用户不需要去翻文档。

## 空数据、失败与告警：三种语义要分开

数据接口有三种"没有正常结果"的情况，AKShare 尽量把它们分开：

| 情况 | 语义 | 处理 |
|------|------|------|
| 非交易日 / 该标的没有数据 | 正常业务状态 | 返回带列名空表，必要时 `warnings.warn` |
| 上游明确失败（非 200、被封锁） | 错误 | 抛 `APIError` / `RateLimitError` 等 |
| 上游返回 200 但内容是错误 | 解析/数据错误 | 抛 `DataParsingError`，或按 `retry_if` 重试 |

例子：

```python
# 非交易日：不发请求，返回空表 + 告警
with pytest.warns(UserWarning, match="非交易日"):
    vol = ak.option_vol_gfex(symbol="碳酸锂", date="20261114")
assert vol.empty and list(vol.columns) == ["合约系列", "隐含波动率"]

# 无数据 vs 失败：用 None / False 区分
monkeypatch.setattr(futures_cot, "_futures_rank_sum", lambda **kwargs: None)
df = ak.futures_rank_sum(date="20261114", symbols="RB")  # 空表
monkeypatch.setattr(futures_cot, "_futures_rank_sum", lambda **kwargs: False)
with pytest.raises(APIError):
    ak.futures_rank_sum(date="20261113", symbols="RB")
```

已退市股票也是一个例子：新浪的行情接口照常返回历史行情，但股本接口返回 `(null)`，于是发 `UserWarning`，`outstanding_share` 与 `turnover` 留空。

原则是：**空表不是失败，失败也不应该伪装成空表。** 当然，存量代码并不完全遵守——`stock_zh_a_hist_em` 无数据时返回 0×0 空表，既不告警也不带列名。

## 属性错误：改名与拼写提示

访问不存在的接口名时，`akshare/__init__.py` 的 `__getattr__` 会调用 `missing_attribute_message()`：

```python
def __getattr__(name: str):
    if name.startswith("_"):
        raise AttributeError(f"module 'akshare' has no attribute '{name}'")
    from akshare.registry import missing_attribute_message
    raise AttributeError(missing_attribute_message(name))
```

提示分三层：

1. **旧接口名**：查 `renames.json`，给出新名、版本和文档链接；
2. **拼写错误**：用 `difflib.get_close_matches(..., cutoff=0.8)` 找相近接口；
3. **兜底**：提示 `ak.search("关键词")`。

实测（Python 3.14.6 + AKShare 1.20.74）：

```text
>>> import akshare as ak
>>> ak.stock_zh_a_daily
AttributeError: stock_zh_a_daily 已在 1.20.46 更名为 stock_zh_a_hist_sina，请改用 ak.stock_zh_a_hist_sina；参数与返回的列也可能有调整，用 ak.interface_info("stock_zh_a_hist_sina") 查看。完整对照见 https://akshare.akfamily.xyz/changelog.html#changelog-rename

>>> ak.stock_zh_a_hisr
AttributeError: module 'akshare' has no attribute 'stock_zh_a_hisr'；相近的接口：stock_zh_a_gdhs、stock_zh_a_hist_tx、stock_zh_a_hist_em。可用 ak.search("关键词") 查找接口
```

这两条信息都不是"猜"出来的：旧名来自数据表，相近名来自 `difflib` 加 952 条接口名。

## 上游封锁：把解析错误翻译成业务错误

第二篇讲过 push2 限流和大商所 412 的检测，这里只强调**错误翻译**的价值。

没有这层翻译时，用户看到的可能是：

```text
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```

或者：

```text
zipfile.BadZipFile: File is not a zip file
```

有了这层翻译，用户看到的是：

```text
东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。
首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；
等待期间不要重复调用东方财富的行情接口，否则会延长限流。
```

以及：

```text
大连商品交易所网站（dce.com.cn）对程序访问启用了反爬虫验证，请求被拒绝（HTTP 412），
大商所相关接口暂时无法获取数据。大商所合约的成交持仓排名可改用
ak.futures_hold_pos_sina(symbol="多单持仓", contract="M2701", date="20261104")，按单个合约查询。
```

第二条甚至给出了**可执行的替代方案**。这不是"错误处理"，而是"故障时的用户引导"。

## 测试：错误信息也被断言

错误信息一旦成为契约，就需要测试。`tests/test_http_retry.py` 里的断言：

```python
with pytest.raises(http.Push2RateLimitError) as excinfo:
    http.request_with_retry("get", url)
assert "限流" in str(excinfo.value)
```

```python
with pytest.raises(http.DceBlockedError, match="反爬虫验证") as info:
    call()
assert isinstance(info.value, APIError)
```

`tests/test_params.py`：

```python
with pytest.raises(InvalidParameterError, match="page"):
    to_int(value, "page")
with pytest.raises(InvalidParameterError, match="flag"):
    to_bool("maybe", "flag")
```

`tests/test_kline_period.py`：

```python
with pytest.raises(InvalidParameterError, match="daily、weekly、monthly"):
    check_kline_period("20240101")
with pytest.raises(InvalidParameterError, match="复权因子"):
    check_kline_period("weekly", "hfq-factor")
```

这些断言有一个副作用：**改错误文案可能导致测试失败**。对普通的内部异常，这可能是负担；但对"用户会读的错误信息"，它保证文案不会被随手改掉，也保证关键信息（限流、反爬、复权因子）始终存在。

## 优秀代码：`to_int` 的 bool 陷阱

### 源码

```python
# akshare/utils/params.py:19-40
def to_int(value: Any, name: str) -> int:
    if isinstance(value, bool):
        raise InvalidParameterError(f"参数 {name} 应为整数，收到 {value!r}")
    if isinstance(value, int):
        return value
    try:
        number = float(str(value).strip())
    except ValueError:
        raise InvalidParameterError(f"参数 {name} 应为整数，收到 {value!r}") from None
    if not number.is_integer():
        raise InvalidParameterError(f"参数 {name} 应为整数，收到 {value!r}")
    return int(number)
```

### 好在哪

- **先挡 bool**：`True` 和 `False` 是 `int` 的子类，不挡就会变成 1/0；
- **接受 `"3.0"`、`2.0`**：来自 HTTP/MCP 的参数经常是 `"3.0"`，只要值是整数就接受；
- **拒绝 `"1.5"`、`""`、`None`**：不做静默截断或默认值；
- **错误信息带参数名和 `repr`**：`收到 '1.5'` 能看出是字符串还是数字；
- **`from None`**：去掉 `ValueError` 的噪声链，用户只需要看到业务错误。

### 模式

**宽容输入、严格语义（lenient input, strict semantics）**：接受多种表示形式（int、float、字符串），但只接受语义上合法的值，不做猜测性转换。

### 骨架代码

```python
def parse_int(value, field: str) -> int:
    if isinstance(value, bool):
        raise ValueError(f"{field} 应为整数，收到 {value!r}")
    if isinstance(value, int):
        return value
    try:
        number = float(str(value).strip())
    except ValueError:
        raise ValueError(f"{field} 应为整数，收到 {value!r}") from None
    if not number.is_integer():
        raise ValueError(f"{field} 应为整数，收到 {value!r}")
    return int(number)
```

## 优秀代码：`missing_attribute_message` 的分层提示

### 源码

```python
# akshare/registry.py:100-120
def missing_attribute_message(name: str) -> str:
    hint = renamed_hint(name)
    if hint:
        return hint
    message = f"module 'akshare' has no attribute '{name}'"
    try:
        names = [item["name"] for item in _load()["interfaces"]]
    except DataParsingError:
        return message
    close = difflib.get_close_matches(name, names, n=3, cutoff=0.8)
    if close:
        message += "；相近的接口：" + "、".join(close)
    return message + '。可用 ak.search("关键词") 查找接口'
```

### 好在哪

- **先查历史，再猜拼写**：旧名有确定答案，优先给出；`difflib` 只在没有确定答案时使用；
- **元数据加载失败时降级**：`except DataParsingError` 返回基础消息，不因为"提示功能"再抛一个异常；
- **最多给三个候选**：避免一次列出几十个接口；
- **最后给搜索入口**：`cutoff=0.8` 都匹配不到时，引导用户用 `ak.search`，而不是死胡同。

### 模式

**分层错误提示（layered error hint）**：确定信息 → 相似候选 → 通用检索入口，逐层降级，但每一层都可行动。

### 骨架代码

```python
import difflib

def missing_name_message(name: str, known: dict[str, str]) -> str:
    if name in known:
        return f"{name} 已改名为 {known[name]}"
    close = difflib.get_close_matches(name, list(known), n=3, cutoff=0.8)
    suffix = f"；相近的名称：{'、'.join(close)}" if close else ""
    return f"未知名称 {name}{suffix}。可用 search() 查找"
```

## 骨架代码：一个可操作的错误提示

把"发生了什么、为什么、下一步怎么办"做成数据结构，而不是拼接字符串：

```python
from dataclasses import dataclass


@dataclass
class UserFacingError(Exception):
    what: str            # 发生了什么
    why: str = ""        # 为什么
    next_step: str = ""  # 下一步怎么办
    doc: str = ""        # 文档或对照表

    def __str__(self) -> str:
        parts = [self.what]
        if self.why:
            parts.append(self.why)
        if self.next_step:
            parts.append(f"建议：{self.next_step}")
        if self.doc:
            parts.append(f"文档：{self.doc}")
        return "；".join(parts)


def renamed_error(name: str, new_name: str, version: str, url: str) -> UserFacingError:
    return UserFacingError(
        what=f"{name} 已在 {version} 更名为 {new_name}",
        why="接口名是对外契约，改名属于不兼容变更",
        next_step=f"改用 ak.{new_name}，并用 ak.interface_info('{new_name}') 查看参数",
        doc=url,
    )


def blocked_error(host: str, alternative: str) -> UserFacingError:
    return UserFacingError(
        what=f"{host} 对程序访问启用了反爬虫验证",
        why="上游返回了需要浏览器执行脚本的验证页，继续重试只会延长封禁",
        next_step=f"稍后再试，或改用替代接口：{alternative}",
    )
```

使用：

```python
raise renamed_error(
    "stock_zh_a_daily",
    "stock_zh_a_hist_sina",
    "1.20.46",
    "https://akshare.akfamily.xyz/changelog.html#changelog-rename",
)
```

这样测试可以只断言 `what`/`next_step` 字段，用户看到的文案也能统一组织；需要国际化或接入文档链接时，不用改所有异常抛出点。

## 局限

- 异常映射没有覆盖所有接口：只有 3 个模块使用 `request.py`，其余接口自己 `.json()`，可能抛出裸 `JSONDecodeError`；
- 空结果语义不统一：0×0、带列名空表、告警三种做法并存；
- 错误文案变化会导致测试失败，需要维护成本；
- `difflib.get_close_matches` 对中文接口名效果一般，拼写错误提示主要适用于英文名；
- `reject_old_symbol_usage` 是一次性的迁移保护，没有通用的参数版本兼容机制。

如果只带走一条：**错误信息应该回答"发生了什么、为什么、下一步怎么办"，而不是只回答"哪个异常类"**。AKShare 的 push2 提示和 DCE 提示，是把"故障引导"写进代码的样本。
