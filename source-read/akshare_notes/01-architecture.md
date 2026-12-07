# AKShare 源码阅读（一）：952 个数据接口，怎么组织成一个库

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（1/11）。项目要求 Python >= 3.11.5，本文的静态统计与源码摘录基于该快照。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：一座农产品批发市场](#生活比喻一座农产品批发市场)
- [仓库长什么样](#仓库长什么样)
- [三层结构：门面、接口、内核](#三层结构门面接口内核)
- [一次调用的完整链路](#一次调用的完整链路)
- [为什么是函数，不是类](#为什么是函数不是类)
- [接口命名就是 API 契约](#接口命名就是-api-契约)
- [元数据为什么单独成层](#元数据为什么单独成层)
- [这个架构的优缺点](#这个架构的优缺点)
- [本系列导读](#本系列导读)

## 一句话概括

AKShare 是一个用 Python 写的**财经数据接口库**：把东方财富、新浪财经、同花顺、巨潮资讯、腾讯证券等几十个数据源的网页接口，统一包装成 `ak.接口名(...) -> pandas.DataFrame` 的函数调用。截至快照，共有 **952 个公开数据接口**，覆盖股票、基金、期货、期权、债券、指数、宏观、外汇、利率、现货、能源、加密货币、另类数据、交易日历等 15 个类目。

它不生产数据，也不保证上游一直可用；它的核心价值是**用一套稳定的命名和返回格式，把几百个易变的网页接口挡在后面**。

## 生活比喻：一座农产品批发市场

把 AKShare 想成一座大型农产品批发市场：

| 角色 | 对应模块 | 职责 |
|------|---------|------|
| **市场大门** | `akshare/__init__.py` | 所有摊位统一从这里进出，用户只认 `ak.xxx` |
| **摊位** | `akshare/stock/...`、`akshare/fund/...` 等 | 一个摊位卖一种数据，摊位自己负责进货、挑拣、打包 |
| **称重处** | `pandas.DataFrame` | 不管卖的是白菜还是海鲜，最后都按同一种规格称出来 |
| **市场管理处** | `akshare/registry.py` + `data/interfaces.json` | 摊位名录、新旧摊位对照表、查询指引 |
| **公共水电** | `akshare/utils/http.py` | 统一供水供电：超时、代理、重试、限流识别 |
| **翻译员** | `akshare/utils/jsonish.py`、bundled JS | 上游说不标准的方言时，负责翻译成 JSON |

这个市场没有"总店长"——没有一个类统管所有摊位。它靠的是**统一门面 + 统一称重规格 + 统一水电**，而不是统一继承结构。后面所有设计决策，几乎都能从这三条推出来。

## 仓库长什么样

先看规模。这个快照里：

```text
akshare/                      # Python 包本体
├── __init__.py               # 2301 行，329 条 import，唯一门面
├── registry.py               # 538 行，接口检索层
├── request.py                # 87 行，带重试的 GET + 异常映射
├── exceptions.py             # 异常基类与 5 个子类
├── datasets.py               # 包内数据文件的路径解析
├── data/                     # 内置数据：interfaces.json、renames.json、js 文件
├── utils/                    # 公共内核：http、context、params、jsonish、func
├── stock/                    # 最大的类目：158 个文件，按主题再分 9 个子包
│   ├── board/  finance/  flow/  holder/  issue/
│   ├── other/  quote/  research/  valuation/
│   └── cons.py               # URL、参数、JS 解码器等常量
├── futures/  option/  fund/  index/  macro/  bond/
├── fx/  spot/  energy/  crypto/  interest_rate/
├── alternative/  research/  calendar/
└── scripts/（仓库根）         # build_registry.py 等构建期工具
```

静态统计（`find akshare -name '*.py'` + `wc -l`）：

| 指标 | 数值 |
|------|------|
| Python 文件 | 380 个 |
| Python 代码行 | 86,842 行 |
| 公开数据接口 | 952 个（`interfaces.json` 中 `documented: true` 全部） |
| `__all__` 导出名 | 968 个（952 个接口 + 16 个公共 API / 异常类） |
| 类目包 | 15 个资产类目 |
| 测试模块 / 测试函数 | 39 个 test_*.py（含 conftest 共 41 个文件）/ 299 个（参数化后 479 个用例） |
| 内置数据文件 | 10 个，其中 `interfaces.json` 约 1.1 MB |

```mermaid
mindmap
  root((AKShare 952 接口))
    stock 391
      board 板块与热度
      finance 财务与主营
      flow 资金与交易
      holder 股东与机构
      issue 发行上市分红
      quote 行情
      research 研报资讯
      valuation 估值指标
      other 其他
    macro 139
    fund 95
    futures 88
    index 68
    option 46
    bond 44
    alternative 31
    spot 16
    fx 11
    research 8
    interest_rate 7
    energy 4
    crypto 3
    calendar 1
```

注意 `stock` 一个类目就占 391 个接口、158 个文件，所以它内部又按主题拆成 9 个子包；其余类目大多是扁平的，比如 `futures/` 41 个文件、151 个函数定义，`macro/` 17 个文件、171 个函数定义。

## 三层结构：门面、接口、内核

```mermaid
flowchart TB
    USER["用户 / AKTools / MCP 客户端"]
    INIT["akshare/__init__.py<br/>唯一门面<br/>329 条 import + 生成的 __all__"]
    REGISTRY["registry.py<br/>接口检索<br/>search / interface_info / list_categories"]
    META[("data/interfaces.json<br/>952 条元数据")]
    RENAMES[("data/renames.json<br/>409 改名前名 / 131 移除")]

    subgraph IFACE["接口层：一个文件对应一个数据源 / 主题"]
        STOCK["stock/quote/stock_hist_em.py"]
        SINA["stock/quote/stock_zh_a_sina.py"]
        MACRO["macro/macro_china.py"]
        FUND["fund/fund_em.py"]
        OTHER["... 其余 380 个文件"]
    end

    subgraph KERNEL["公共内核：接口层依赖它，它不依赖接口层"]
        HTTP["utils/http.py<br/>统一请求 / 重试 / 限流识别"]
        CONTEXT["utils/context.py<br/>全局超时与代理"]
        JSONISH["utils/jsonish.py<br/>JS 对象字面量解析"]
        FUNC["utils/func.py<br/>分页 / 复权对齐 / K 线合成"]
        PARAMS["utils/params.py<br/>参数类型转换"]
        ERR["exceptions.py<br/>异常体系"]
        DATA["datasets.py<br/>包内数据路径"]
    end

    UPSTREAM["东方财富 / 新浪 / 腾讯 / 同花顺 / 巨潮 ..."]

    USER --> INIT
    INIT --> IFACE
    INIT --> REGISTRY
    REGISTRY --> META
    REGISTRY --> RENAMES
    IFACE --> KERNEL
    IFACE --> UPSTREAM
    KERNEL --> UPSTREAM
    USER -. "ak.search()" .-> REGISTRY
    USER -. "ak.接口名()" .-> INIT
```

三层职责非常清楚：

1. **门面层**只做导出。所有公开接口都要在 `__init__.py` 对应类目的注释块里 import 一次，用户才能 `ak.接口名()` 调用。`__all__` 由 `scripts/build_registry.py` 自动生成，文件里有显式的"请勿手工编辑"标记。
2. **接口层**负责"从某个上游拿某类数据，并整理成 DataFrame"。一个模块通常只放同一类目的接口，文件名是"类目_主题_数据源"，例如 `stock/quote/stock_hist_em.py`。
3. **内核层**处理所有接口都会遇到的事：发请求、设超时/代理、重试、解析不标准 JSON、分页、参数校验、抛异常。内核不 import 任何接口模块，依赖方向单向。

`stock/quote/stock_hist_tx.py` 是一个少见的横向复用例子：它从 `akshare/index/index_stock_zh.py` 导入 `_TX_COLUMNS`、`_tx_volume_multiplier`、`get_tx_start_year`——同一家腾讯的数据格式先在指数接口里实现，股票接口直接复用，而不是再抄一份。这和"每个文件一个数据源"并不矛盾：**共享的是同一数据源的协议知识，不是抽象基类。**

## 一次调用的完整链路

以 `ak.stock_zh_a_hist_em(symbol="000001")` 为例：

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户代码
    participant I as akshare/__init__.py
    participant F as stock_hist_em.py<br/>stock_zh_a_hist_em()
    participant H as utils/http.py
    participant E as 东方财富 push2his
    participant P as pandas

    U->>I: ak.stock_zh_a_hist_em(symbol="000001")
    I->>F: 直接调用导出的函数对象
    F->>F: 参数映射<br/>period daily→101<br/>adjust qfq→fqt=1
    F->>H: http.get(url, params)
    H->>H: 注入全局 timeout / proxies
    H->>E: HTTPS GET
    E-->>H: JSON（klines 是逗号分隔字符串数组）
    H-->>F: requests.Response
    F->>P: split → DataFrame
    F->>P: 按位置命名中文列<br/>to_numeric / to_datetime
    F-->>U: pandas.DataFrame
```

这里有一个值得注意的分工：`stock_zh_a_hist_em` 本身只有 85 行，复权（前复权/后复权）是**上游按 `fqt` 参数算好后返回的**，本地只做参数映射和类型整理。而新浪的 `stock_zh_a_hist_sina` 就复杂得多——上游只给不复权行情和复权因子，本地必须自己对齐因子、做乘除。**同一个业务概念，在不同数据源下代码量差 10 倍**，这是这个库最真实的复杂度来源。

## 为什么是函数，不是类

很多数据 SDK 会设计 `AKShareClient`、`DataSource` 基类、`QuoteProvider` 接口。AKShare 没有，原因可以列三条：

**第一，上游没有任何统一性可言。** 东方财富返回 JSON 里套 CSV 字符串；新浪返回 `var xxx = ...;` 的 JS 赋值；腾讯返回 `_var=kline_dayqfq2024={...}` 的函数包装；巨潮要先用 JS 算出 `Accept-Enckey` 请求头；同花顺的部分接口还要执行混淆脚本解密。硬套一个 `fetch()` 抽象，最后每个子类都在重写 `fetch()`，抽象没有收益。

**第二，函数签名就是文档。** `stock_zh_a_hist_em(symbol, period, start_date, end_date, adjust)` 一眼能看出参数；用户复制文档里的调用示例就能跑。类还要多一层实例化、生命周期、配置传递的心智负担。

**第三，这个库的阅读方式是"找接口、改代码"。** 用户经常拿一个现成接口当模板，复制到自己的脚本里改 URL 和字段。函数 + 单文件的形式最适合这种用法；继承体系反而会让人先读三层父类才能改一行。

代价也很明显：**重复代码多**。同一个"按位置给列命名"的写法在 169 个文件里出现 445 次（`tests/positional_columns_baseline.json` 的基线），项目只能靠测试"棘轮"控制不再新增，而不是一次性重构掉。这是一个有意识的取舍：优先保证每个接口独立可读、可改、可替换，而不是追求 DRY。

## 接口命名就是 API 契约

`docs/contributing.md` 把命名规则写成了硬约束，核心结构是：

```text
类目_市场或品种_主题_频率_数据源
```

例如 `stock_zh_a_hist_tx`：`stock` 类目、`zh` 中国内地、`a` A 股、`hist` 历史行情、`tx` 腾讯。数据源/交易所标记必须放末尾：`em`、`sina`、`ths`、`tx`、`cninfo`、`xq`、`jsl`、`lg`、`js`，以及 `sse`、`szse`、`bse`、`shfe`、`dce`、`czce`、`cffex`、`gfex`、`ine`。

规则不只是文档：`tests/test_naming.py` 会机械检查前缀、禁用词、数据源位置三类问题，并用 `tests/naming_baseline.json` 记录存量违规，**只许减少、不许增加**。当前快照里这份基线已经清空——说明 1.20.41～1.20.46 的批量改名确实做完了。

改名的历史没有丢：`data/renames.json` 记录 409 个旧名到新名/移除版本的映射，由 `scripts/build_registry.py` 从 `docs/changelog.md` 的"接口更名一览表"生成。用户写错旧名时，`ak` 的 `__getattr__` 会给出明确提示，而不是一句 `has no attribute`。这是把"命名规范"从文档约束变成了运行时 UX。

## 元数据为什么单独成层

952 个接口，光靠 `dir(ak)` 和 docstring 很难让用户（尤其是 AI Agent）找到想要的那个。AKShare 的做法是**把接口元数据从代码里抽出来，变成可检索的数据**：

- `data/interfaces.json`（约 1.1 MB）：每条记录含 `name`、`module`、`category`、`desc`、`params`、`outputs`、`example`、`rate_limit`、`alternatives` 等字段；
- `data/renames.json`：旧接口名的去向；
- `registry.py`：`search()`、`interface_info()`、`list_categories()` 三个运行时 API；
- `scripts/build_registry.py`：从 `__init__.py` 的 import 表、`docs/data/` 下的 Markdown 文档、源码静态分析三处合并生成，`--check` 模式在 CI 里做同步门禁。

这个设计让 AKTools 的 MCP 服务可以只加载 JSON、不 import 整个包，就能向 LLM 描述"有哪些接口、参数是什么"；也避免了文档和代码各说各话——只要文档缺失或导出缺失，CI 会失败。

这套检索层的实现细节、打分公式和几个很有意思的工程技巧，会在第二篇展开。

补充一句：AKShare 仓库里没有 LLM system prompt、task contract 或 tool description 模板，它和 LLM 的结合点是独立项目 AKTools 提供的 MCP 服务（文档见 `docs/mcp.md`）。因此本系列没有"Prompt 全集"一篇；源码里面向 AI 的部分是接口元数据与检索层本身。

## 这个架构的优缺点

**有效的场景：**

- 接口数量多、上游异构、变更频繁——函数 + 单文件让每个接口可以独立修改甚至删除，不会牵连继承树；
- 用户以"查文档、复制示例、改两行"为主——门面 + 扁平命名最直观；
- 需要给 AI Agent 提供工具目录——元数据 JSON + 检索 API 天然适合 MCP。

**会崩的场景：**

- 需要统一事务、连接池、批量并发抓取——这个库不提供这类能力，它是一次性取数的脚本集合；
- 上游大面积改版——没有统一解析层，坏一个接口就要改一个文件；测试只能覆盖到"已知的回归"，覆盖不了全部 952 个接口；
- 强类型/大数据量场景——DataFrame 是唯一出口，列名是中文业务名，跨语言或跨系统消费需要额外的映射层。

理解了这个"市场"的结构，后面的文章就可以逐个摊位拆了。下一篇先看市场管理处：952 个接口的检索与元数据系统。

## 本系列导读

| 篇目 | 主题 |
|------|------|
| （一）架构全景 | 门面、接口层、公共内核的整体划分 |
| （二）接口检索层 | `registry.py` 如何给 952 个接口做搜索、改名提示与元数据 |
| （三）统一 HTTP 层 | 全局超时/代理、指数退避重试、push2 限流与大商所反爬识别 |
| （四）同一件事三种写法 | A 股日线的东方财富 / 新浪 / 腾讯实现对比 |
| （五）分页与批量抓取 | 翻页、时间窗、总页数保护与进度条 |
| （六）JS 解密与宽松解析 | mini-racer、`jsonish` 与上游的 JavaScript 方言 |
| （七）DataFrame 标准化 | 中文列名、单位换算、空表契约与列顺序基线 |
| （八）异常与参数校验 | 错误信息如何成为用户接口 |
| （九）测试与质量门禁 | 299 个测试、棘轮基线、CI 与发布校验 |
| （十）优秀代码模式精选 | 10 个可以直接带走的模式与骨架代码 |
| （十一）期货与期权数据地图 | 以沪金 au 为例：数据来源、接口选择、实操与坑 |
