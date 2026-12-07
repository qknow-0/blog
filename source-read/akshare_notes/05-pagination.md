# AKShare 源码阅读（五）：翻页这件小事，为什么每个数据源都不一样

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（5/11）。

## 目录

- [分页不是循环：先问三个问题](#分页不是循环先问三个问题)
- [东方财富模板：第一页决定总页数](#东方财富模板第一页决定总页数)
- [模板的边界：f3、空页、总页数漂移](#模板的边界f3空页总页数漂移)
- [新浪：先查总数，再逐页抓](#新浪先查总数再逐页抓)
- [腾讯：按时间窗而不是页码](#腾讯按时间窗而不是页码)
- [百度：先拿总数，再按日期过滤](#百度先拿总数再按日期过滤)
- [东方财富机构调研：两档策略](#东方财富机构调研两档策略)
- [进度条：`get_tqdm` 的小适配](#进度条get_tqdm-的小适配)
- [节流：随机 sleep 不是限流器](#节流随机-sleep-不是限流器)
- [测试：把"翻页过程中被封"变成可回归的行为](#测试把翻页过程中被封变成可回归的行为)
- [优秀代码：第一页驱动的分页器](#优秀代码第一页驱动的分页器)
- [骨架代码：带上限、去重、断点语义的通用分页器](#骨架代码带上限去重断点语义的通用分页器)
- [局限](#局限)

## 分页不是循环：先问三个问题

抓一个列表接口的全量数据，表面上是"for page in pages: fetch(page)"，实际要先回答三个问题：

1. **总共有多少页？** 有的接口返回 total，有的要先查一个 count 接口，有的根本不告诉你；
2. **每页多少条？** 有的固定 50/100，有的由第一页决定，有的按时间窗口而不是页码；
3. **翻到一半失败怎么办？** 重试当前页？从头再来？直接报错？还是换一种粒度重新查？

AKShare 里没有统一的分页框架，而是针对不同数据源各写一套。这一篇看四种典型做法，以及它们各自的坑。

## 东方财富模板：第一页决定总页数

最常用的是 `akshare/utils/func.py` 里的 `fetch_paginated_data`，被 18 个模块引用（加上定义所在的 `func.py`，共 19 个文件）：

```python
# akshare/utils/func.py:19-70
def _get_page(url: str, params: Dict):
    r = http.request_with_retry("get", url, params=params, fresh_session=True)
    r.raise_for_status()
    return r

def fetch_paginated_data(url: str, base_params: Dict):
    params = base_params.copy()
    r = _get_page(url, params)
    data_json = r.json()
    per_page_num = len(data_json["data"]["diff"])
    total_page = math.ceil(data_json["data"]["total"] / per_page_num)
    temp_list = []
    temp_list.append(pd.DataFrame(data_json["data"]["diff"]))
    tqdm = get_tqdm()
    for page in tqdm(range(2, total_page + 1), leave=False):
        params.update({"pn": page})
        time.sleep(random.uniform(0.5, 1.5))
        r = _get_page(url, params)
        data_json = r.json()
        inner_temp_df = pd.DataFrame(data_json["data"]["diff"])
        temp_list.append(inner_temp_df)
    temp_df = pd.concat(temp_list, ignore_index=True)
    temp_df["f3"] = pd.to_numeric(temp_df["f3"], errors="coerce")
    temp_df = temp_df.sort_values(by=["f3"], ascending=False, ignore_index=True)
    temp_df = temp_df.reset_index()
    temp_df["index"] = temp_df["index"].astype(int) + 1
    return temp_df
```

这个模板有几条隐含假设：

- 响应结构固定为 `data.diff`（列表）+ `data.total`（总数）；
- 第一页的 `len(diff)` 就是每页条数；
- 页码参数叫 `pn`，从 1 开始；
- 每条记录都有 `f3` 字段（东方财富行情列表里是涨跌幅）；
- 调用方接受"按 f3 降序 + 重新编号"的默认排序。

在东方财富的 `clist/get` 系列接口里，这些假设都成立，所以模板好用；一旦换一个数据源或换一个 `fs` 参数段，就可能踩坑。

```mermaid
sequenceDiagram
    autonumber
    participant F as fetch_paginated_data
    participant H as utils/http.py
    participant E as 东方财富 clist

    F->>H: 第 1 页（无延迟）
    H-->>F: data.total / data.diff
    F->>F: per_page = len(diff)<br/>total_page = ceil(total / per_page)
    loop page = 2 .. total_page
        F->>F: sleep(0.5 ~ 1.5s)
        F->>H: GET ?pn=page
        H-->>F: data.diff
    end
    F->>F: concat → 按 f3 排序 → 重新编号
    F-->>F: DataFrame
```

## 模板的边界：f3、空页、总页数漂移

**（1）`f3` 是硬编码的。** 函数名和文档都写着"东方财富-分页获取数据"，`f3` 是行情列表里的涨跌幅字段。18 个调用方都是东方财富的列表接口，所以目前没出问题；但这个函数不是通用分页器，把它拿去抓一个没有 `f3` 的接口，会在 `temp_df["f3"]` 直接 `KeyError`。

**（2）第一页为空会除零。** `per_page_num = len(data_json["data"]["diff"])`，如果上游返回空列表（比如查询区间没有数据），`math.ceil(total / 0)` 会抛 `ZeroDivisionError`。目前很多调用方依赖"这个接口至少有一页"的假设。

**（3）总页数是快照。** 翻页期间上游数据可能新增，`total` 已经变化，但循环用的是第一页算出的 `total_page`；可能少抓，也可能多抓一页空数据。对于按日更新的行情列表，影响通常可接受。

**（4）没有去重。** 如果上游在翻页期间排序变化，同一行可能出现在两页里；模板不去重，调用方拿到的结果可能重复。

**（5）随机 sleep 不是限流器。** 每页之间睡 0.5～1.5 秒只是降低触发风控的概率，不保证不触发。push2 的实测封禁阈值大约是 5 页，模板本身无法避免；真正的保护是 `http.request_with_retry` 识别出 push2 限流后立即抛错、不再继续翻页。

## 新浪：先查总数，再逐页抓

新浪的实时行情没有"第一页返回 total"的设计，而是单独提供一个 count 接口：

```python
# akshare/stock/quote/stock_zh_a_sina.py:38-50
def _get_zh_a_page_count() -> int:
    res = http.get(zh_sina_a_stock_count_url)
    page_count = int(re.findall(re.compile(r"\d+"), res.text)[0]) / 80
    if isinstance(page_count, int):
        return page_count
    else:
        return int(page_count) + 1
```

每页 80 条，先请求 `Market_Center.getHQNodeStockCount` 拿总数，再算页数。然后：

```python
big_df = pd.DataFrame()
page_count = _get_zh_a_page_count()
zh_sina_stock_payload_copy = zh_sina_a_stock_payload.copy()
tqdm = get_tqdm()
for page in tqdm(range(1, page_count + 1), leave=False, desc="Please wait for a moment"):
    zh_sina_stock_payload_copy.update({"page": page})
    r = http.get(zh_sina_a_stock_url, params=zh_sina_stock_payload_copy)
    data_json = jsonish.loads(r.text)
    big_df = pd.concat([big_df, pd.DataFrame(data_json)], ignore_index=True)
```

这里有一个值得注意的细节：`page_count` 用 `/` 计算，Python 3 里结果永远是 `float`，所以 `isinstance(page_count, int)` 永远为 `False`。当总数恰好是 80 的整数倍时，`4000 / 80 = 50.0`，函数返回 `51`，会多发一次请求、拿到一页空数据。结果不会错，只是多一次请求；对"大量抓取容易封 IP"的新浪接口来说，这一次多余请求也不是完全无代价。如果写成 `divmod(total, 80)` 或 `math.ceil(total / 80)`，语义会更准确。

新浪也没有随机 sleep，循环是连续请求；文档里明确写了"重复运行本函数会被新浪暂时封 IP"。这是一个**文档层面的限流提示**，不是代码层面的保护。

## 腾讯：按时间窗而不是页码

腾讯日 K 接口不按"第几页"翻，而是按日期范围查询，单次上限 640 条：

```python
# akshare/stock/quote/stock_hist_tx.py:116-132
url = "https://proxy.finance.qq.com/ifzqgtimg/appstock/app/newfqkline/get"
# 每次请求覆盖两个自然年（约 490 个交易日，低于单次 640 条的上限），按两年步进
range_end = min(end.year, datetime.date.today().year) + 1
big_df = pd.DataFrame()
tqdm = get_tqdm()
for year in tqdm(range(start.year, range_end, _TX_YEARS_PER_REQUEST), leave=False):
    params = {
        "_var": f"kline_day{adjust}{year}",
        "param": f"{symbol},day,{year}-01-01,{year + 1}-12-31,640,{adjust}",
        "r": "0.8205512681390605",
    }
    r = http.get(url, params=params)
    ...
```

时间窗分页的关键是**窗口大小必须由上限反推**：640 条，一年约 244 个交易日，两年约 488 条，留出余量，所以 `_TX_YEARS_PER_REQUEST = 2`。如果上游把上限调低，或某个市场交易日更多，窗口就要缩小。

另一个细节是起始边界。`get_tx_start_year()` 先查该证券最早的数据日期，再与用户传入的 `start_date` 取较大值；否则从 1900 年开始循环会产生大量空请求。北交所股票的 `weekTrends` 返回空，代码会退化为"从日 K 向前翻页，不足一页即到头"。**同样的"翻页"概念，在时间窗模式下变成了"定窗口 + 定起点"。**

## 百度：先拿总数，再按日期过滤

百度股市通的财经日历是另一种：先请求一次，拿到目标日期的总记录数，再按 100 条一页翻，但每页返回的是**整个日历**，需要本地按日期过滤：

```python
# akshare/utils/baidu_finance.py:143-171（节选）
if "Result" in data_json and "calendarInfo" in data_json["Result"]:
    calendar_info = data_json["Result"]["calendarInfo"]
    for item in calendar_info:
        if item.get("date") == target_date:
            total_records = item.get("total", 0)
            break

total_pages = math.ceil(total_records / 100) if total_records > 0 else 1
for page in range(total_pages):
    if page > 0:
        params = base_params.copy()
        params["pn"] = str(page)
        response = http.curl_get(url=url, params=params, headers=headers)
        ...
    if "Result" in data_json and "calendarInfo" in data_json["Result"]:
        for item in data_json["Result"]["calendarInfo"]:
            if item.get("date") == target_date and item.get("list"):
                processed_df = process_func(item["list"])
                big_df = pd.concat([big_df, processed_df], ignore_index=True)
```

这里的页码从 0 开始，第一页已经在"拿总数"时取过，循环从 `page=0` 开始但只有 `page>0` 才发请求。分页参数、起始页、过滤逻辑都和其他数据源不同。

## 东方财富机构调研：两档策略

`stock_jgdy_detail_em` 是一个把"分页策略"做成业务决策的例子：

```python
# akshare/stock/holder/stock_jgdy_em.py:25-28
_SURVEY_MAX_PAGES = 40
_SURVEY_MAX_TOTAL_PAGES = 2000
```

- 总页数 ≤ 40：一次查询，逐页取完；
- 40 < 总页数 ≤ 2000：改成**按调研日期逐天查询**，从最近一天向前，每天一个窗口；
- 总页数 > 2000：直接抛 `InvalidParameterError`，提示"数据量过大，请改用更近的日期（建议只查询最近一个月内）"。

为什么不是简单地"都按天查"或"都一次查完"？因为上游对一次查询里靠后的页码时常返回"服务器繁忙"：1.20.69 的记录是，`date="20261112"` 时原查询共 68 页，每次有 9～13 页被拒；按天查询后每天只有几页，能取回全部 3384 条。而 40 页以内一次查询更快，2000 页以上则说明查询范围大到没有意义，应该让用户缩小范围。

这是一个很好的设计样例：**分页策略应该由"上游的拒绝模式"和"业务上的合理范围"共同决定，而不是一个固定的循环。**

## 进度条：`get_tqdm` 的小适配

分页往往要跑几秒到几十秒，进度条是必要的 UX。`akshare/utils/tqdm.py` 只做一件事：检测是否在 Jupyter 里，选 `tqdm.notebook` 还是普通 `tqdm`；禁用时返回一个恒等函数：

```python
def get_tqdm(enable: bool = True):
    if not enable:
        return lambda iterable, *args, **kwargs: iterable
    try:
        shell = get_ipython().__class__.__name__
        if shell == "ZMQInteractiveShell":
            from tqdm.notebook import tqdm
        else:
            from tqdm import tqdm
    except (NameError, ImportError):
        from tqdm import tqdm
    return tqdm
```

所有分页循环都用 `tqdm(range(...), leave=False)`：结束后不留下进度条，避免在 notebook 或日志里堆一堆已完成的行。这个函数很小，但解决了"同一个库在终端和 Jupyter 里都能用"的实际问题。

## 节流：随机 sleep 不是限流器

`fetch_paginated_data` 每页之间 `time.sleep(random.uniform(0.5, 1.5))`。这个设计有三个问题：

1. **它不感知上游的限流状态**：第 1 页成功、第 2 页被断开，代码已经睡过 0.5～1.5 秒，但这次睡眠没有任何保护作用；
2. **它不区分接口**：有些接口每秒可以请求多次，有些（push2）约 5 页就封；统一 sleep 对前者太慢，对后者不够；
3. **它无法阻止并发调用**：多个进程同时抓同一数据源时，每个进程都觉得自己睡够了。

真正有效的保护在 HTTP 层：`request_with_retry` 识别 push2 限流后立即抛出，**不再重试、不再翻下一页**。测试 `test_fetch_paginated_data_stops_at_ban` 验证了这一点：第 1 页成功、第 2 页被断开后，总请求数恰好是 2，不会继续请求第 3 页。

## 测试：把"翻页过程中被封"变成可回归的行为

`tests/test_http_retry.py` 用一个脚本化的 `requests.Session.send` 替换真实网络：

```python
def test_fetch_paginated_data_stops_at_ban(script):
    from akshare.utils.func import fetch_paginated_data

    page = {"data": {"total": 300, "diff": [{"f3": 1}] * 100}}
    calls, _ = script(page, _remote_disconnected())
    with pytest.raises(http.Push2RateLimitError):
        fetch_paginated_data(PUSH2_URL, {"pn": "1", "pz": "100"})
    # 第 1 页成功、第 2 页被断开后立即停止，不再重试，也不再请求第 3 页
    assert len(calls) == 2
```

另一个测试验证临时错误会重试：

```python
def test_fetch_paginated_data_retries_transient_error(script):
    page = {"data": {"total": 200, "diff": [{"f3": 1}] * 100}}
    calls, _ = script(page, requests.exceptions.ReadTimeout("slow"), page)
    assert len(fetch_paginated_data(PUSH2_URL, {"pn": "1", "pz": "100"})) == 200
    assert len(calls) == 3
```

这两个测试一起定义了一个很细的语义：**翻页遇到"限流"立即停，遇到"临时超时"重试当前页**。没有真实网络，也能把行为钉死。

## 优秀代码：第一页驱动的分页器

### 源码

```python
# akshare/utils/func.py:30-70（节选）
params = base_params.copy()
r = _get_page(url, params)
data_json = r.json()
per_page_num = len(data_json["data"]["diff"])
total_page = math.ceil(data_json["data"]["total"] / per_page_num)
temp_list = [pd.DataFrame(data_json["data"]["diff"])]
for page in range(2, total_page + 1):
    params.update({"pn": page})
    time.sleep(random.uniform(0.5, 1.5))
    r = _get_page(url, params)
    temp_list.append(pd.DataFrame(r.json()["data"]["diff"]))
temp_df = pd.concat(temp_list, ignore_index=True)
```

### 好在哪

- **不依赖固定页大小**：每页条数由第一页实际返回决定，上游从 100 改成 50 也不用改代码；
- **总页数用 `ceil`**：最后一页不满也能覆盖；
- **参数复制**：`base_params.copy()` 避免修改调用方传入的字典；
- **固定页码语义**：`pn` 从 1 开始，循环从 2 开始，第一页不会重复请求；
- **失败立即上抛**：`_get_page` 内用 `raise_for_status()` + 统一的 push2/DCE 识别，不在分页逻辑里吞错。

### 模式

**首包驱动的分页（first-response-driven pagination）**：不预设页大小和总页数，用第一页的元数据推导后续请求。

### 骨架代码

```python
def paginate(fetch_page, *, start=1, max_pages=1000):
    """fetch_page(page) 返回 (items, total, per_page)。"""
    items, total, per_page = fetch_page(start)
    yield from items
    if not per_page:
        return
    total_pages = min(math.ceil(total / per_page), max_pages)
    for page in range(start + 1, start + total_pages):
        batch, _, _ = fetch_page(page)
        if not batch:
            break
        yield from batch
```

## 骨架代码：带上限、去重、断点语义的通用分页器

如果要把上面的经验做成一个更通用的组件，至少需要四个参数：

```python
from dataclasses import dataclass, field
from typing import Callable, Iterable
import math, time, random

@dataclass
class PageResult:
    items: list
    total: int | None = None
    per_page: int | None = None
    has_more: bool = True

@dataclass
class Paginator:
    fetch: Callable[[int], PageResult]
    max_pages: int = 1000
    delay: tuple[float, float] = (0.5, 1.5)
    stop_on: Callable[[BaseException], bool] = field(default=lambda exc: False)

    def collect(self) -> Iterable[dict]:
        seen_ids = set()
        page = 1
        while page <= self.max_pages:
            try:
                result = self.fetch(page)
            except BaseException as exc:
                if self.stop_on(exc):
                    raise
                raise
            for item in result.items:
                key = item.get("id")
                if key is not None:
                    if key in seen_ids:
                        continue
                    seen_ids.add(key)
                yield item
            if not result.has_more or not result.items:
                break
            page += 1
            time.sleep(random.uniform(*self.delay))
```

三个"必须显式"的点：**页数上限**（防止上游 total 异常导致死循环）、**去重键**（防止翻页期间排序漂移）、**停止条件**（哪些异常应该保留现场、哪些可以重试）。这三件事在 `fetch_paginated_data` 里都没有，是它只能做"东方财富模板"的原因。

## 局限

- 没有通用分页框架，18 个调用方共享一个带 `f3` 假设的模板，其他数据源各写各的；
- `fetch_paginated_data` 无页数上限、无去重、无空页保护；
- 新浪页数计算存在"整除时多请求一页"的小瑕疵；
- 随机 sleep 不能替代真正的速率限制；
- 机构调研的两档策略是好的，但只此一家，没有沉淀成可复用的模式。

下一篇换一个方向：当上游返回的根本不是 JSON，而是 JavaScript 时，AKShare 怎么把数据"捞"出来。
