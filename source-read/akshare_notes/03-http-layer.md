# AKShare 源码阅读（三）：一次请求要过几道关

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（3/11）。

## 目录

- [问题：1100 个调用点，怎么保证策略一致](#问题1100-个调用点怎么保证策略一致)
- [全局配置：单例 + 上下文管理器](#全局配置单例--上下文管理器)
- [请求入口：`_apply_defaults` 的 20 行](#请求入口_apply_defaults-的-20-行)
- [重试：指数退避 + 抖动，但不是什么错都重试](#重试指数退避--抖动但不是什么错都重试)
- [聪明之一：从异常链里认出 push2 限流](#聪明之一从异常链里认出-push2-限流)
- [聪明之二：大商所的 412 不是普通错误](#聪明之二大商所的-412-不是普通错误)
- [curl_cffi 分支：为什么需要浏览器 TLS 指纹](#curl_cffi-分支为什么需要浏览器-tls-指纹)
- [用 lint 强制纪律](#用-lint-强制纪律)
- [旧适配器 `request.py`：异常映射](#旧适配器-requestpy异常映射)
- [测试如何证明"默认值真的到了传输层"](#测试如何证明默认值真的到了传输层)
- [优秀代码：异常链遍历](#优秀代码异常链遍历)
- [局限与可借鉴](#局限与可借鉴)

## 问题：1100 个调用点，怎么保证策略一致

静态统计这个快照里的 HTTP 调用点：

| 调用方式 | 出现次数（含定义处） |
|---------|------------------|
| `http.get(...)` | 984 |
| `http.post(...)` | 119 |
| `curl_get(...)` | 12 |
| `curl_post(...)` | 2 |
| `request_with_retry(...)` | 10 |

一千多个调用点，如果每个接口自己写 `requests.get(url, timeout=...)`，就会出现经典的三类问题：

1. 有人设超时，有人不设——不设的请求可能永远挂住；
2. 用户想统一走代理，得逐个接口改代码；
3. 上游限流时，每个接口自己决定重试几次，重复代码且策略不一致。

AKShare 的解法是把所有网络访问收敛到 `akshare/utils/http.py` 一个入口，然后用 **ruff 的 banned-api 规则强制**：除了 `http.py` 自己和测试/脚本，任何人直接调用 `requests.get`、`requests.Session`、`curl_cffi.requests.get` 都会 lint 失败。

```toml
# pyproject.toml:170-187（节选）
[tool.ruff.lint.flake8-tidy-imports.banned-api]
"requests.get".msg = "改用 akshare.utils.http.get，以应用全局超时与代理"
"requests.post".msg = "改用 akshare.utils.http.post，以应用全局超时与代理"
"requests.Session".msg = "改用 akshare.utils.http.Session，以应用全局超时与代理"
"curl_cffi.requests.get".msg = "改用 akshare.utils.http.curl_get，以应用全局超时与代理"
```

这比"写在贡献文档里请大家遵守"强得多：**架构约束变成了 CI 约束**。TID251 是一条 ruff 规则（banned-api），不是自定义脚本，维护成本也低。

## 全局配置：单例 + 上下文管理器

```python
# akshare/utils/context.py:8-40（节选）
DEFAULT_TIMEOUT = (10, 60)  # 连接超时 10 秒、读取超时 60 秒

class AkshareConfig:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.proxies = None
            cls._instance.timeout = DEFAULT_TIMEOUT
        return cls._instance

config = AkshareConfig()
```

对外 API 只有四个：`ak.set_timeout()`、`ak.get_timeout()`、`ak.set_proxies()`、`ak.get_proxies()`，外加一个 `ak.ProxyContext`：

```python
with ak.ProxyContext({"http": "http://127.0.0.1:7890", "https": "http://127.0.0.1:7890"}):
    df = ak.stock_zh_a_hist_em(symbol="000001")
# 退出后恢复原来的代理设置
```

关键细节是**调用时读取**，而不是 import 时读取：

```python
# akshare/utils/http.py:100-104
def _apply_defaults(kwargs: dict) -> dict:
    kwargs.setdefault("timeout", config.timeout)
    # proxies 为 None 时 requests 仍会读取 HTTP_PROXY、HTTPS_PROXY 环境变量
    kwargs.setdefault("proxies", config.proxies)
    return kwargs
```

所以运行中执行 `ak.set_timeout(5)`，下一次请求立即生效，不需要重新 import 或重建 session。`setdefault` 保证显式传入的参数优先：`http.get(url, timeout=3)` 不会被全局配置覆盖。

## 请求入口：`_apply_defaults` 的 20 行

所有路径最终都走 `request()`：

```python
# akshare/utils/http.py:107-125
def request(method: str, url: str, **kwargs) -> requests.Response:
    try:
        response = requests.request(method, url, **_apply_defaults(kwargs))
    except requests.exceptions.ConnectionError as exc:
        _raise_if_push2_ban(url, exc)
        raise
    _raise_if_dce_blocked(url, response)
    return response
```

`get()` / `post()` 只是薄封装；`Session` 继承 `requests.Session` 并重写 `request()`，让经 session 发出的每个请求同样应用默认值。这是一个典型的**代理/装饰器组合**：不改变 `requests` 的调用签名，只在入口处补默认值和做领域判断，所以现有接口代码几乎不需要改。

`get_buffer()` 解决的是另一个坑：pandas 直接读 URL 时（`pd.read_csv("https://...")`）会自己用 urllib 下载，完全绕过全局超时与代理。所以：

```python
def get_buffer(url: str, **kwargs) -> io.BytesIO:
    r = get(url, **kwargs)
    r.raise_for_status()
    return io.BytesIO(r.content)
```

先把文件下载到内存，再交给 pandas 解析。`raise_for_status()` 保证错误页不会被当成 CSV/Excel 数据静默解析。

```mermaid
flowchart TB
    CALL["http.get / post<br/>Session / curl_get"] --> DEFAULTS["_apply_defaults<br/>调用时读取全局 timeout / proxies"]
    DEFAULTS --> SEND["requests / curl_cffi 发请求"]
    SEND -->|ConnectionError| BAN{"host 是 push2<br/>且服务器未响应就断开？"}
    BAN -->|是| RATE["Push2RateLimitError<br/>不重试，立即报错"]
    BAN -->|否| RETRY["request_with_retry<br/>429/5xx/超时：指数退避 + 抖动"]
    SEND -->|HTTP 响应| DCE{"host 是 dce.com.cn<br/>且状态码 412？"}
    DCE -->|是| BLOCK["DceBlockedError<br/>不重试"]
    DCE -->|否| OK["返回响应给接口层"]
    RETRY --> OK
```

## 重试：指数退避 + 抖动，但不是什么错都重试

```python
# akshare/utils/http.py:186-242（节选）
last_exc = None
for attempt in range(max_retries):
    try:
        if fresh_session:
            with Session() as session:
                adapter = HTTPAdapter(pool_connections=1, pool_maxsize=1)
                session.mount("http://", adapter)
                session.mount("https://", adapter)
                response = session.request(method, url, **kwargs)
        else:
            response = request(method, url, **kwargs)
    except Push2RateLimitError:
        raise
    except _RETRY_EXCEPTIONS as exc:
        last_exc = exc
    else:
        retry = response.status_code in _RETRY_STATUS or (
            retry_if is not None and retry_if(response)
        )
        if not retry or attempt == max_retries - 1:
            return response
        last_exc = None
    if attempt < max_retries - 1:
        time.sleep(base_delay * 2**attempt + random.uniform(0, base_delay))
raise last_exc
```

策略表：

| 情况 | 是否重试 | 最终行为 |
|------|---------|---------|
| 429、500、502、503、504 | 是 | 用尽次数后返回最后一次响应 |
| ConnectionError / Timeout / ChunkedEncodingError | 是 | 用尽次数后抛最后一次异常 |
| 404、403 等其他状态码 | 否 | 原样返回，由调用方处理 |
| push2 限流 | 否 | 立即抛 `Push2RateLimitError` |
| `retry_if` 判定为坏响应（如 200 里返回错误 JSON） | 可选 | 用尽次数后返回最后一次响应 |

三个设计点：

1. **抖动（jitter）**：`base_delay * 2**attempt + random.uniform(0, base_delay)`，避免多个客户端在同一时刻齐步重试；
2. **`fresh_session`**：部分东方财富接口复用连接时会被断开，此时每次请求新建连接池（`pool_connections=1, pool_maxsize=1`），代价是失去连接复用；
3. **用尽次数后的语义分两种**：重试状态码时返回最后一次响应（调用方可能想读错误正文），网络异常时抛异常（没有响应可读）。这个区分写在了 docstring 里，也被测试钉住。

## 聪明之一：从异常链里认出 push2 限流

东方财富 push2 系行情服务器（`push2`、`push2his`、`push2ex`、`push2delay` 及 `82.push2` 等编号子域）在短时间内请求较多时，会直接断开连接。实测（源码注释记录于 2026-10-30）：

- 翻页约 5 页即被封，首次约 5 分钟恢复；
- 解封后再请求一两次又会被封，冷却 7 分钟仍未恢复；
- 此时重试只会延长封禁。

所以 AKShare 不但不重试，还要把普通的 `ConnectionError` 识别成"限流"并给出可操作的提示。识别逻辑并不简单，因为 requests 抛出的形态是嵌套的：

```text
ConnectionError(ProtocolError("Connection aborted.",
    RemoteDisconnected("Remote end closed connection without response")))
```

`_closed_without_response()` 做的是**异常图遍历**：

```python
def _closed_without_response(exc: BaseException) -> bool:
    stack, seen = [exc], set()
    while stack:
        e = stack.pop()
        if id(e) in seen:
            continue
        seen.add(id(e))
        if isinstance(e, (RemoteDisconnected, ConnectionResetError)):
            return True
        stack.extend(a for a in e.args if isinstance(a, BaseException))
        stack.extend(x for x in (e.__cause__, e.__context__) if x is not None)
    return False
```

它同时检查 `args` 里嵌套的异常、`__cause__`、`__context__`，用 `seen` 防止环形引用。然后：

```python
def _raise_if_push2_ban(url: str, exc: requests.exceptions.ConnectionError) -> None:
    host = urlsplit(url).hostname or ""
    if _PUSH2_HOST.match(host) and _closed_without_response(exc):
        raise Push2RateLimitError(_PUSH2_BAN_MESSAGE) from exc
```

异常类用了**多重继承**：

```python
class Push2RateLimitError(RateLimitError, requests.exceptions.ConnectionError):
    """东方财富 push2 限流。同时是 RateLimitError 与 requests.ConnectionError 的子类，
    原先捕获 requests.ConnectionError 的代码不受影响"""
```

这样新代码可以捕获 `RateLimitError`，旧代码里 `except requests.ConnectionError` 也不会漏掉。这是在不破坏已有调用方的前提下引入新语义的经典手法。

配套的提示文本也写得很具体：

```text
东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。
首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；
等待期间不要重复调用东方财富的行情接口，否则会延长限流。
```

这不是装饰。对数据抓取库来说，"失败后该等多久、能不能重试"是用户最需要的信息；只抛 `ConnectionError` 只会让人反复重试，把封禁时间越拖越长。

## 聪明之二：大商所的 412 不是普通错误

大连商品交易所全站启用了瑞数动态反爬虫验证：程序请求会返回 HTTP 412 和一个需要浏览器执行混淆脚本的验证页。后续解析会报 `BadZipFile`、`JSONDecodeError` 等莫名其妙的问题，或者返回空表。

AKShare 的处理是：识别 `dce.com.cn` 域名的 412，直接抛 `DceBlockedError`，并在消息里给出替代接口：

```python
_DCE_HOST = re.compile(r"(?:^|\.)dce\.com\.cn$")

def _raise_if_dce_blocked(url: str, response) -> None:
    host = urlsplit(url).hostname or ""
    if response.status_code == 412 and _DCE_HOST.search(host):
        raise DceBlockedError(_DCE_BLOCKED_MESSAGE, status_code=412)
```

这比"让用户去猜为什么 ZIP 解压失败"高出一个层次。原则是：**能识别的上游封锁，应该在 HTTP 层就地变成明确的业务错误，而不是让错误在解析层以另一种形态爆炸。**

## curl_cffi 分支：为什么需要浏览器 TLS 指纹

有些网站会检查 TLS 握手指纹（JA3 等），普通 `requests` 的指纹容易被识别为脚本。`curl_cffi` 通过 curl 的 `impersonate` 能力模拟 Chrome 等浏览器的握手。AKShare 为它单独提供 `curl_get` / `curl_post` / `CurlSession`，同样经 `_apply_defaults` 注入全局超时与代理。

有一个容易踩的坑写在 docstring 里：

```text
注意 curl_cffi 把连接超时与读取超时组成的二元组的两项之和当作整个请求的总时长上限，
与 requests 中读取超时表示两次收到数据之间的最长间隔不同
```

同一个 `timeout=(10, 60)`，在 requests 里是"连接 10 秒、两次收到数据间隔最长 60 秒"，在 curl_cffi 里是"整个请求最多 70 秒"。统一配置层不能假装两个库语义完全一致，把这个差异记录下来比隐藏它更重要。

## 用 lint 强制纪律

再回看 pyproject 里那条规则。它禁用的不只是 `requests.get`，还包括：

```text
requests.post / request / Session / session / put / delete / head / patch / options
curl_cffi.requests.get / post / request / Session
urllib3.PoolManager
http.client.HTTPSConnection / HTTPConnection
```

也就是**所有绕过统一入口的常见路径**。唯一豁免的是 `akshare/utils/http.py` 自己、`tests/**`（不发真实请求的测试）和 `scripts/**`。

这条规则在注释里和 S113（请求未设超时）互斥：因为所有请求都经过统一入口补默认超时，S113 就没必要单独启用了。`pyproject.toml` 的注释本身就是一份设计日志：

```text
TID251 要求数据接口经 akshare.utils.http 发请求（含 curl_cffi 版本），从而统一应用全局超时与代理
（ak.set_timeout / ak.set_proxies）。它覆盖了 S113（请求未设超时）的用途，
因此不再单独启用 S113。
```

## 旧适配器 `request.py`：异常映射

`akshare/request.py` 是另一层薄封装：在 `http.request_with_retry` 之上，把结果映射成 AKShare 自己的异常：

```python
def _get_checked(url, params, headers, proxies, max_retries, retry_delay):
    ...
    try:
        response = http.request_with_retry(
            "get", url, max_retries=max_retries, base_delay=retry_delay, **kwargs
        )
    except RateLimitError:
        raise
    except RequestException as e:
        raise NetworkError(f"Failed to connect after {max_retries} attempts: {str(e)}") from e
    if response.status_code == 429:
        raise RateLimitError(...)
    if response.status_code != 200:
        raise APIError(..., status_code=response.status_code)
    return response
```

映射表：

| 上游情况 | 抛出的异常 |
|---------|-----------|
| 429 或 push2 限流 | `RateLimitError`（后者还有专门子类） |
| 其他非 200 | `APIError(status_code=...)` |
| 重试耗尽仍连接失败/超时 | `NetworkError` |
| JSON 解析失败 / 空响应 | `DataParsingError` |

但它只有 3 个模块在用（`stock/research/stock_info.py`、`stock/valuation/stock_value_em.py`、`fund/fund_qdii_jsl.py`）。绝大多数接口直接 `http.get()`，然后自己 `r.json()`；这意味着"非 200 状态码"和"JSON 解析失败"在这些接口里不会变成 AKShare 的统一异常。这是历史演进中的不一致，也是这个库"每个接口独立"的代价。

## 测试如何证明"默认值真的到了传输层"

`tests/test_http.py` 的关键手法：monkeypatch `requests.Session.send`，记录最终交给传输层的 `kwargs`，然后返回一个空响应。**全程不联网**，却能证明：

- `http.get` / `http.post` / `http.request` / `Session().get` / `Session().post` 五种入口都带上 `DEFAULT_TIMEOUT`；
- 显式 `timeout=3` 优先于全局配置；
- 运行中 `ak.set_timeout(5)` 立即生效；
- `ak.set_proxies()` 对 `get` 和 `Session` 都生效；
- `ProxyContext` 退出后恢复原值；
- 模块自己给 `session.proxies` 赋的值不会被全局 `None` 覆盖；
- `get_buffer()` 遇到 403 会抛 `HTTPError`，而不是把错误页当数据。

`tests/test_http_retry.py` 则用脚本化的响应序列（异常实例、状态码、JSON 正文）验证重试次数、退避区间、push2 不重试、DCE 412 不重试、`retry_if`、`fresh_session` 等行为，并把 `time.sleep` 换成记录函数，避免测试真的等待。这是**离线测试网络策略**的标准做法：把传输层替换成可编程的边界，策略逻辑就变成纯函数。

## 优秀代码：异常链遍历

### 源码

```python
# akshare/utils/http.py:76-91
def _closed_without_response(exc: BaseException) -> bool:
    """
    判断异常链中是否有服务器未响应就断开连接的错误；requests 会把它包装为
    ConnectionError(ProtocolError("Connection aborted.", RemoteDisconnected(...)))
    """
    stack, seen = [exc], set()
    while stack:
        e = stack.pop()
        if id(e) in seen:
            continue
        seen.add(id(e))
        if isinstance(e, (RemoteDisconnected, ConnectionResetError)):
            return True
        stack.extend(a for a in e.args if isinstance(a, BaseException))
        stack.extend(x for x in (e.__cause__, e.__context__) if x is not None)
    return False
```

### 好在哪

- **处理了真实异常形态**：不是只看最外层类型，而是沿着 `args`、`__cause__`、`__context__` 所有可能路径找根因；
- **有环保护**：异常链可能出现循环引用，`seen` 用 `id()` 去重；
- **没有副作用**：纯判定函数，容易测试；
- **业务价值**：区分"服务器主动断开"和"网络超时"，前者对 push2 意味着限流，后者才值得重试。

### 模式

**异常链根因匹配（exception-chain root-cause matching）**：第三方库抛出的异常可能是多层包装的，判断类别时要遍历整条链，而不是只看最外层。

### 骨架代码

```python
from collections.abc import Iterator

def walk_exception_chain(exc: BaseException) -> Iterator[BaseException]:
    stack, seen = [exc], set()
    while stack:
        e = stack.pop()
        if id(e) in seen:
            continue
        seen.add(id(e))
        yield e
        stack.extend(a for a in e.args if isinstance(a, BaseException))
        stack.extend(x for x in (e.__cause__, e.__context__) if x is not None)

def is_connection_reset(exc: BaseException) -> bool:
    return any(isinstance(e, (ConnectionResetError,)) for e in walk_exception_chain(exc))
```

## 局限与可借鉴

**局限：**

- 全局配置是进程级可变单例，不是线程/协程局部的；多线程同时 `set_timeout` 会互相影响，`ProxyContext` 也不是线程安全的；
- `request.py` 的统一异常映射没有覆盖全部接口，只有 3 个模块使用；
- `request_with_retry` 默认不开启，大多数 `http.get` 调用没有重试；
- 重试策略里 `max_retries` 含第一次请求，命名容易误解（文档已说明，但参数名不够好）；
- 没有内置连接池的生命周期管理 API；`fresh_session=True` 会绕过连接复用。

**可借鉴：**

1. **统一入口 + lint 强制**，比单纯的代码规范有效；
2. **调用时读取全局配置**，让运行时修改立即生效；
3. **领域特定的错误识别**（push2、DCE）放在传输层，解析层只处理"数据是否正常"；
4. **异常多重继承**兼容旧捕获逻辑；
5. **离线测试传输层边界**，把重试策略变成可证明的纯逻辑；
6. 把第三方库的语义差异写进 docstring（curl_cffi 的 timeout），而不是假设它们一致。
