# AKShare 源码阅读（二）：952 个接口的"搜索引擎"是怎么造出来的

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（2/11）。

## 目录

- [问题：用户怎么可能记住 952 个接口名](#问题用户怎么可能记住-952-个接口名)
- [元数据先于搜索](#元数据先于搜索)
- [构建流水线：AST + Markdown + 静态调用图](#构建流水线ast--markdown--静态调用图)
- [检索层的整体结构](#检索层的整体结构)
- [打分公式：六个字段、四个权重](#打分公式六个字段四个权重)
- [同义词与分段匹配](#同义词与分段匹配)
- [2-gram 兜底与精确名置顶](#2-gram-兜底与精确名置顶)
- [改名映射：旧接口名也要能"找到回家的路"](#改名映射旧接口名也要能找到回家的路)
- [优秀代码 1：`_normalize` 与 `\x00` 分隔符](#优秀代码-1_normalize-与-x00-分隔符)
- [优秀代码 2：`_rank` 的精确名置顶](#优秀代码-2_rank-的精确名置顶)
- [为什么不用 jieba / Elasticsearch](#为什么不用-jieba--elasticsearch)
- [局限与可借鉴之处](#局限与可借鉴之处)

## 问题：用户怎么可能记住 952 个接口名

AKShare 的接口名虽然规范，但数量摆在那里：单是 A 股行情就有 `stock_zh_a_hist_em`、`stock_zh_a_hist_sina`、`stock_zh_a_hist_tx`、`stock_zh_a_hist_min_em`、`stock_zh_a_spot_em`、`stock_zh_a_spot_sina`……用户记得住业务概念（"A 股历史行情"），记不住后缀。

过去只能靠文档搜索，或者对着 `dir(ak)` 猜。1.20.x 之后新增了三个 API：

```python
import akshare as ak

ak.search("A股 历史行情")          # 按自然语言找接口
ak.interface_info("stock_zh_a_hist_em")  # 查单个接口的完整元数据
ak.list_categories()               # 列出全部类目与接口数量
```

这相当于给库内置了一个**只查接口目录的搜索引擎**。实现只有 538 行，没有第三方搜索库，没有分词器，没有倒排索引——但效果并不差。这一篇拆它的做法。

## 元数据先于搜索

搜索的前提是有一份结构化目录。AKShare 的做法是构建期生成 `akshare/data/interfaces.json`（约 1.1 MB），运行时懒加载：

```python
# akshare/registry.py:269-286
def _load() -> Dict:
    global _REGISTRY
    if _REGISTRY is None:
        try:
            path = get_registry_json()
            _REGISTRY = json.loads(path.read_text(encoding="utf-8"))
        except (OSError, ValueError) as e:
            raise DataParsingError(
                f"接口元数据加载失败，请重装 akshare 或运行 "
                f"python scripts/build_registry.py 重新生成: {e}"
            ) from e
    return _REGISTRY
```

`import akshare` 时不会读这个文件，只有第一次调用 `search()` / `interface_info()` / `list_categories()` 才加载。每个接口记录长这样（以 `stock_zh_a_hist_em` 为例，节选）：

```json
{
  "name": "stock_zh_a_hist_em",
  "module": "akshare.stock.quote.stock_hist_em",
  "category": "stock",
  "documented": true,
  "desc": "东方财富-沪深京 A 股日频率数据；历史行情数据按日频率更新，当日收盘价请在收盘后获取",
  "params": [
    {"name": "symbol", "type": "str", "desc": "symbol='603777'；股票代码..."},
    {"name": "period", "type": "str", "desc": "period='daily'; choice of {...}"}
  ],
  "outputs": [
    {"name": "日期", "type": "object", "desc": "交易日"},
    {"name": "股票代码", "type": "str", "desc": "不带市场标识的股票代码"}
  ],
  "example": "import akshare as ak\n\nstock_zh_a_hist_em_df = ...",
  "rate_limit": "eastmoney_push2",
  "alternatives": ["stock_zh_a_hist_sina", "stock_zh_a_hist_tx"]
}
```

这份数据有三个特点，后面都会用到：

1. **以导出为准**：`interfaces.json` 里的每个 `name` 都保证能 `getattr(ak, name)` 取到；
2. **文档即元数据**：参数表、输出表、示例代码都从 `docs/data/` 的 Markdown 解析；
3. **确定性序列化**：不写时间戳、不写版本号，键排序固定，所以可以用 `--check` 做逐字节比对。

## 构建流水线：AST + Markdown + 静态调用图

`scripts/build_registry.py` 只依赖标准库（`ast`、`json`、`re`、`pathlib`），刻意**不 import akshare**——这样 CI 里不需要安装 pandas、lxml 等运行时依赖就能校验。

```mermaid
flowchart LR
    INIT["akshare/__init__.py<br/>329 条 import"]
    DOCS["docs/data/**.md<br/>29 个文件"]
    SRC["akshare/**.py<br/>接口源码"]
    ALT["scripts/registry_alternatives.json<br/>人工维护的同类接口表"]
    REMOVED["scripts/registry_removed.json<br/>已移除名单"]
    CHANGELOG["docs/changelog.md<br/>接口更名一览表"]

    PARSE_INIT["collect_exports()<br/>AST 解析导出"]
    PARSE_DOCS["collect_doc_records()<br/>正则解析接口条目"]
    PARSE_SRC["ModuleIndex + requests_push2()<br/>静态追踪 push2 地址"]
    BUILD_ALT["resolve_alternatives()<br/>展开人工对照表"]
    BUILD_RENAMES["build_renames()<br/>旧名 → 新名 / 移除版本"]

    MERGE["merge_records()<br/>以导出为主键合并"]
    OUT[("interfaces.json")]
    OUT2[("renames.json")]
    ALL["__init__.py 的 __all__ 块"]

    INIT --> PARSE_INIT
    DOCS --> PARSE_DOCS
    SRC --> PARSE_SRC
    ALT --> BUILD_ALT
    REMOVED --> BUILD_RENAMES
    CHANGELOG --> BUILD_RENAMES
    PARSE_INIT --> MERGE
    PARSE_DOCS --> MERGE
    PARSE_SRC --> MERGE
    BUILD_ALT --> MERGE
    MERGE --> OUT
    BUILD_RENAMES --> OUT2
    PARSE_INIT --> ALL
```

几个关键决定：

**（1）导出表是主键，文档是附加信息。** `merge_records()` 的不变量写得很明确：

```python
# scripts/build_registry.py:569-579
"""
以导出表为主键集合合并文档信息。

不变量①：结果中的每个 name 都保证可通过 getattr(ak, name) 取到，
因此文档中存在而代码未导出的条目会被丢弃。
"""
```

这避免了"文档里写了但代码里没有"的幽灵接口；反过来，代码里有但文档没有的接口会保留并标记 `documented: false`，由 `registry_baseline.json` 的棘轮控制存量（当前快照已经清空）。

**（2）push2 限流标记是静态分析出来的。** `rate_limit` 字段不是手填的。`ModuleIndex` 会解析每个接口所在模块的 AST，从函数体里的字符串常量、模块级常量、以及最多 3 层同模块函数调用中，追踪是否出现 `push2*.eastmoney.com`：

```python
# scripts/build_registry.py:416-457（节选）
stack = [(module, func_name, 0)]
seen: Set[Tuple[str, str]] = set()
while stack:
    mod, name, depth = stack.pop()
    if (mod, name) in seen:
        continue
    seen.add((mod, name))
    info = index.get(mod)
    ...
    for stmt in _function_body(node):
        if _strings_hit_push2(stmt):
            return True
        for sub in ast.walk(stmt):
            if isinstance(sub, ast.Name) and sub.id in info["push2_constants"]:
                return True
            if depth < MAX_CALL_DEPTH and isinstance(sub, ast.Call) \
                    and isinstance(sub.func, ast.Name):
                stack.append((mod, sub.func.id, depth + 1))
```

追踪不到的情况（属性调用 `obj.method()`、运行时拼接主机名）会漏标，但不会误标；测试里专门用一组合成模块验证了直接字符串、辅助函数、模块常量、相对导入、f-string 片段、文档字符串误报、超过深度等边界。

**（3）同类接口对照表只能人工维护。** `_em`、`_sina`、`_tx` 三个 A 股日线接口属于同一业务概念，但"同类"关系无法从名称或描述可靠推断——按字面猜会把 ST 股票列表配给日线。所以这部分放在 `scripts/registry_alternatives.json` 里人工维护，构建时展开成对称关系。它的主要用途是：**东方财富 push2 被限流时，至少有一个不走 push2 的替代接口**，测试里对这条业务规则有专门断言。

## 检索层的整体结构

```mermaid
flowchart TB
    Q["search(query, limit, category, documented_only)"]
    LOAD["_load()<br/>懒加载 interfaces.json"]
    FILTER["按 category / documented 过滤"]
    RANK["_rank(query, records)"]
    TOK["_tokenize<br/>按空白与标点切分"]
    PREP["_prepare<br/>归一化 name/desc/category/outputs"]
    SCORE["_score<br/>权重打分 + 同义词"]
    BIGRAM["_bigrams<br/>2-gram 降级召回"]
    PIN["精确名 / 旧名置顶"]
    TIE["并列时排序<br/>类目 → 境内 → 名称长度"]
    DF["返回 DataFrame<br/>接口名 / 类目 / 描述 / 有无文档 / 匹配分"]

    Q --> LOAD --> FILTER --> RANK
    RANK --> TOK --> SCORE
    RANK --> PREP
    RANK --> BIGRAM
    RANK --> PIN --> TIE --> DF
    SCORE --> DF
```

`search()` 本身只做参数校验、过滤和结果整形；真正的逻辑集中在 `_rank()` 和 `_score()`。

## 打分公式：六个字段、四个权重

先看常量（`akshare/registry.py:178-185`）：

```python
WEIGHT_NAME_EXACT = 100.0
WEIGHT_NAME = 10.0
WEIGHT_DESC = 5.0
WEIGHT_CATEGORY = 3.0
WEIGHT_OUTPUT = 2.0
BONUS_ALL_TOKENS = 1.5
WEIGHT_LATER_TOKEN = 0.8
PENALTY_UNDOCUMENTED = 0.5
```

对每个查询 token，分别检查它是否出现在接口名、描述、类目、输出列名四个字段：

- 接口名命中：+10
- 描述命中：+5
- 类目命中：+3
- 输出列名命中：+2
- **第一个 token 全额计分，后面的 token 打 0.8 折**——第一个词通常是品种（"可转债"），后面的词是数据类型（"日线"），只命中一个时，命中品种的更可能是目标；
- 所有 token 都命中：总分 ×1.5；
- 没有文档的接口：×0.5；
- 单 token 且与接口名完全相等：直接 100 分，后续逻辑不再算。

这些常数不是拍脑袋写死的，测试 `tests/test_registry.py` 用一组"四个字段互不重叠"的合成记录钉住了相对次序：

```python
def test_score_desc_gt_category_gt_output_when_each_hits_alone():
    desc_only = _score(["delta"], FIELD_RECORD)
    category_only = _score(["kappa"], FIELD_RECORD)
    output_only = _score(["epsilon"], FIELD_RECORD)
    assert desc_only > category_only > output_only > 0
```

## 同义词与分段匹配

接口描述沿用数据源网站的栏目名，和用户的说法经常对不上：描述里写"日频率""历史行情"，用户搜"日线"。只做字面匹配时，"期货 日线"的前几名里可能一个日线行情都没有。

`SYNONYM_GROUPS` 定义了 31 组同义词：

```python
# 节选，共 31 组
SYNONYM_GROUPS: Tuple[Tuple[str, ...], ...] = (
    ("日线", "日k", "日k线", "日频", "历史行情", "daily", "hist"),
    ("分时", "分钟", "分钟线", "minute", "min"),
    ("实时", "实时行情", "行情快照", "spot", "realtime"),
    ("a股", "沪深京a股", "沪深a股", "zh_a"),
    ("港股", "hk"),
    ("美股", "us"),
    ("可转债", "转债", "cov", "cb"),
    ...
)
```

命中组内任意一个词，就按整组去匹配。英文词按**整段**匹配：`us` 只命中 `stock_us_hist_sina` 里的 `us` 段，不会命中 `industry` 里的子串 `us`：

```python
def _name_has_segments(name_segments: List[str], word: str) -> bool:
    parts = word.split("_")
    size = len(parts)
    return any(
        name_segments[start : start + size] == parts
        for start in range(len(name_segments) - size + 1)
    )
```

含下划线的词（如 `fund_flow`、`zh_a`）要求各段连续出现，所以 `zh_a` 命中 `stock_zh_a_hist_em`，不命中 `stock_zh_ah_spot_tx`。

同义词只用于接口名、描述、类目，**不用于输出列名**。原因写在注释里：输出列名是数据字段，不是对接口的描述，用同义词匹配会把含"日线"类列名的无关接口带进来。

## 2-gram 兜底与精确名置顶

中文查询常常不带空格（"行情历史"），而描述里可能是"历史行情"，整段子串匹配不到。`_rank()` 会额外把非 ASCII 的 token 拼起来做 2-gram：

```python
def _bigrams(query: str) -> List[str]:
    compact = re.sub(r"\s+", "", query)
    return [compact[i : i + 2] for i in range(len(compact) - 1)]
```

"行情历史"会拆成 `行情`、`情历`、`历史`，其中 `行情` 和 `历史` 能命中描述，于是接口被召回。降级分乘 0.5，避免盖过正常的按词命中。

但 2-gram 还有一个副作用：**接口名越长，按字符累加的分越容易超过精确命中的 100 分**。如果不处理，用户输入一个完整接口名，反而可能被一个名字更长、共享子串的接口挤到后面。`_rank()` 的解法不是调权重，而是把"精确命中"变成**无条件置顶**：

```python
# akshare/registry.py:445-459
if record["name"] in pinned:
    score = max(score, 1.0)
if score > 0:
    is_exact = (
        (len(tokens) == 1 and tokens[0] == record["name"])
        or record["name"] == stripped
        or record["name"] in pinned
    )
    scored.append((record, score, is_exact))
scored.sort(key=lambda item: (not item[2], -item[1], _tie_break(item[0])))
return [dict(record, _score=score) for record, score, _ in scored]
```

排序键的第一维是 `not is_exact`：精确匹配永远排在最前，分数只在非精确匹配之间比较。测试 `test_search_exact_name_survives_trailing_punctuation` 专门覆盖了用户输入 `stock_zh_a_hist_em,`（带尾随标点）的情况——`_tokenize` 会剥掉标点，`is_exact` 的判定必须与 `_score` 的精确名捷径口径一致，否则精确查询会失去置顶保证。

`_score` 里还有一个小细节：**用 `"\x00"` 拼接输出列名**，而不是空格。因为 `_normalize` 会压缩所有空白，如果列名 `市盈率` 和 `动态` 之间用空格分隔，压缩后变成 `市盈率动态`，查询 `率动` 就会产生跨列名的假匹配。这个坑有专门的测试：

```python
def test_score_does_not_match_across_adjacent_column_boundary():
    assert _score(["率动"], COLUMN_BOUNDARY_RECORD) == 0
```

## 运行效果：三个真实查询

在 Python 3.14.6 + AKShare 1.20.74 下实际运行（本地源码 + 依赖直接安装）：

```python
import akshare as ak

print(ak.search("A股 历史行情", limit=5)[["接口名", "匹配分"]].to_string(index=False))
```

```text
                     接口名  匹配分
      stock_zh_a_hist_em 40.5
    stock_zh_a_hist_sina 40.5
  stock_zh_a_hist_min_em 34.5
stock_zh_a_hist_min_sina 34.5
      stock_zh_a_hist_tx 33.0
```

第一个查询的两个 40.5 分正好对应 `_em` 和 `_sina` 两个日线接口；分时接口因为 `min` 不在"历史行情"的同义词组里，分数低了一档。

```python
print(ak.search("可转债 日线", limit=5)[["接口名", "匹配分"]].to_string(index=False))
```

```text
                接口名  匹配分
bond_cb_hist_min_em 34.5
 bond_cb_daily_sina 33.0
        bond_cb_jsl 15.0
    bond_cb_info_em 15.0
    bond_cb_list_em 15.0
```

这个查询暴露了一个真实局限：分时接口 `bond_cb_hist_min_em` 排在真正的日线接口 `bond_cb_daily_sina` 前面。原因是 `日线` 的同义词组包含 `hist`，而 `hist_min` 也含 `hist`，名称分打了平手；最后的排序差异来自描述字段的命中。用户仍然能一眼看到 `bond_cb_daily_sina`，但排序质量确实依赖同义词表继续打磨。

```python
print(ak.search("行情历史", limit=3)[["接口名", "匹配分"]].to_string(index=False))
```

```text
                        接口名  匹配分
         stock_zh_a_hist_em  4.5
     stock_zh_kcb_hist_sina  4.5
stock_board_concept_hist_em  4.5
```

"行情历史"和描述里的"历史行情"顺序相反，主分匹配不到，是 2-gram 兜底把它们召回的。注意分数只有 4.5——降级分打了 0.5 折，不会盖过正常查询。

精确名的行为：

```python
print(ak.search("stock_zh_a_hist_em,", limit=3)[["接口名", "匹配分"]].to_string(index=False))
```

```text
               接口名   匹配分
stock_zh_a_hist_em 100.0
```

尾随逗号被 `_tokenize` 剥掉后仍按精确名处理，排在第一位。

## 改名映射：旧接口名也要能"找到回家的路"

接口改名是破坏性变更。AKShare 在 `docs/changelog.md` 文末维护"接口更名一览表"，`build_registry.py` 用正则解析每一行：

```python
RENAME_ROW_RE = re.compile(
    r"^\| *(\d+\.\d+\.\d+) *\| *(\w+) *\| *(\w+) *\| *\d{8} *\|", re.M
)
```

然后处理多条改名链：如果 `A -> B`、`B -> C`，而 A、B 都不存在了，就把 A 直接指向 C；如果最终名称也被移除了，就归入 `removed`。最终生成 409 条改名记录、131 条移除记录。

用户访问旧名时，`akshare/__init__.py` 的 `__getattr__` 会先查改名表：

```python
def __getattr__(name: str):
    if name.startswith("_"):
        raise AttributeError(f"module 'akshare' has no attribute '{name}'")
    from akshare.registry import missing_attribute_message
    raise AttributeError(missing_attribute_message(name))
```

`missing_attribute_message()` 的逻辑是：旧名 → 给出新名和版本；否则用 `difflib.get_close_matches(..., cutoff=0.8)` 找相近接口；再否则提示 `ak.search("关键词")`。于是：

```text
>>> import akshare as ak
>>> ak.stock_zh_a_daily
AttributeError: stock_zh_a_daily 已在 1.20.46 更名为 stock_zh_a_hist_sina，请改用 ak.stock_zh_a_hist_sina；...
```

这比 `module 'akshare' has no attribute 'xxx'` 有用得多，也把"改名"这件事从一次性的迁移成本，变成了长期的可用性资产。

## 优秀代码 1：`_normalize` 与 `\x00` 分隔符

### 源码

```python
# akshare/registry.py:299-331（节选）
def _normalize(text: str) -> str:
    """
    压缩字符串内的全部空白，用于消除源文档里 latin/数字与中日韩字符之间
    人工插入的排版空格（如「A 股」）对子串匹配造成的干扰。
    """
    # str.split() 认定的空白与正则 \s 完全一致，但对短字符串快得多；
    # 检索时每条记录、每个 token 都要调用这里。
    return "".join(text.split())

def _prepare(record: Dict) -> Tuple[str, str, str, str]:
    columns = "\x00".join(
        column.get("name") or "" for column in record.get("outputs") or []
    )
    return (
        _normalize(record["name"]),
        _normalize(record.get("desc") or ""),
        _normalize(record.get("category") or ""),
        _normalize(columns),
    )
```

### 好在哪

- **性能**：短字符串上 `"".join(text.split())` 比 `re.sub(r"\s+", "", text)` 快一个数量级，而检索时每条记录、每个 token 都要归一化；
- **正确性**：`str.split()` 认定的空白集合与正则 `\s` 完全一致，覆盖全角空格、不间断空格、换行、制表符；
- **分隔符技巧**：多个字段拼接后还要做子串匹配，必须保留字段边界，但任何真实空白都会被 `_normalize` 压掉。用 `\x00` 这种不会出现在真实列名里的字符做分隔，既不影响 `_normalize`，又能阻止跨字段的假匹配。

### 模式

**哨兵分隔符（sentinel separator）**：拼接多个可搜索字段时，用一个领域内不可能出现的字符做分隔，避免字段边界被查询词跨越命中。

### 骨架代码

```python
def normalize(text: str) -> str:
    # 压缩全部 Unicode 空白；短文本比正则快
    return "".join(text.split())

def prepare_fields(record: dict) -> dict[str, str]:
    return {
        "name": normalize(record.get("name") or ""),
        "desc": normalize(record.get("desc") or ""),
        # 字段内部用 \x00 保留边界，查询词无法跨字段命中
        "tags": "\x00".join(normalize(t) for t in record.get("tags") or []),
    }
```

## 优秀代码 2：`_rank` 的精确名置顶

### 源码

```python
# akshare/registry.py:426-459（节选）
tokens = [word for word in words if not _SECURITY_CODE_RE.fullmatch(word)]
fallback_tokens = _bigrams(
    "".join(word for word in tokens if not _ASCII_WORD_RE.fullmatch(word.lower()))
)
renamed = _load_renames()["renamed"]
pinned = {renamed[word][0] for word in [stripped, *words] if word in renamed}
scored = []
for record in records:
    fields = _prepare(record)
    score = _score(tokens, record, fields)
    if fallback_tokens:
        score = max(score, FALLBACK_DISCOUNT * _score(fallback_tokens, record, fields))
    if record["name"] in pinned:
        score = max(score, 1.0)
    if score > 0:
        is_exact = (
            (len(tokens) == 1 and tokens[0] == record["name"])
            or record["name"] == stripped
            or record["name"] in pinned
        )
        scored.append((record, score, is_exact))
scored.sort(key=lambda item: (not item[2], -item[1], _tie_break(item[0])))
```

### 好在哪

- **召回与排序分离**：2-gram 只负责"别漏"，排序时精确匹配走单独通道，不受分数膨胀影响；
- **口径一致**：`is_exact` 的判定和 `_score` 里的精确名捷径使用同样的 token 化结果，带尾随标点的精确查询也能正确置顶；
- **改名旧名也置顶**：用户搜旧接口名时，当前名称和精确名一样优先，避免被名字更短的其他数据源挤掉；
- **可解释**：每个分数都能说出"哪个字段命中、哪个 token 命中了几次"，出问题时容易调；这是纯黑盒搜索库给不了的。

### 模式

**两阶段排序（recall + rerank）**：先用宽松规则召回候选，再用硬规则（精确匹配、业务优先级）做最终排序；不要在同一个分数里既表达"相关性"又表达"必须第一"。

### 骨架代码

```python
def search(records, query):
    exact = []
    scored = []
    for record in records:
        score = weighted_score(query, record)
        if score <= 0:
            continue
        if record["name"] == query.strip():
            exact.append(record)
        else:
            scored.append((score, record))
    scored.sort(key=lambda x: (-x[0], x[1]["name"]))
    return exact + [record for _, record in scored]
```

## 为什么不用 jieba / Elasticsearch

- **数据量小**：952 条记录、每条几百字，全量线性扫描一轮是毫秒级，倒排索引反而增加构建与依赖成本；
- **零依赖**：`registry.py` 只依赖 `pandas`（返回值）和标准库；用户不需要额外装分词器；
- **领域词表可控**：同义词是人工维护的 31 组，比通用分词器更懂"可转债 = cb = cov"这类业务含义；
- **可解释性**：评分公式和字段权重公开，用户能理解为什么某个接口排第一；这对一个需要"教用户找接口"的库很重要。

## 局限与可借鉴之处

**局限：**

- 排序质量依赖同义词表的人工维护，新概念（比如"北向资金"的新叫法）需要有人补；
- 2-gram 对长查询的召回有帮助，但也会带来噪声，0.5 的折扣是经验值；
- `interface_info()` 是线性扫描，952 条下没问题，数量再大一个量级就需要建索引；
- 证券代码被排除在匹配之外，所以搜 `600519` 找不到接口——这是有意的（代码不是接口属性），但对"搜索即入口"的预期是个例外。

**可借鉴：**

1. 元数据由构建脚本从代码与文档**生成**，而不是手写第三份；
2. 用它自己的 `--check` 模式做 CI 门禁，避免元数据漂移；
3. 搜索排序把"精确匹配"做成独立通道，而不是靠加大权重；
4. 改名历史作为数据保留，运行时转成错误提示，把破坏性变更变成长期 UX；
5. 测试直接钉住权重相对次序和边界条件，权重调整时不会悄悄改变排序语义。
