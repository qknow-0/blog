# AKShare 源码阅读（十）：10 个可以直接带走的代码模式

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（10/11）。

## 目录

- [模式 1：配置在调用时读取](#模式-1配置在调用时读取)
- [模式 2：异常多重继承兼容旧代码](#模式-2异常多重继承兼容旧代码)
- [模式 3：懒加载 + deepcopy 隔离](#模式-3懒加载--deepcopy-隔离)
- [模式 4：两阶段排序](#模式-4两阶段排序)
- [模式 5：词法归一化](#模式-5词法归一化)
- [模式 6：可插拔的重试判定](#模式-6可插拔的重试判定)
- [模式 7：确定性生成物 + `--check`](#模式-7确定性生成物----check)
- [模式 8：保持行尾的写文件](#模式-8保持行尾的写文件)
- [模式 9：双向棘轮](#模式-9双向棘轮)
- [模式 10：包内资源用 `importlib.resources.files`](#模式-10包内资源用-importlibresourcesfiles)
- [读完之后](#读完之后)

```mermaid
mindmap
  root((10 个模式))
    稳定性
      调用时读取配置
      异常多重继承
      可插拔重试
    元数据与搜索
      懒加载 + deepcopy
      两阶段排序
    文本处理
      词法归一化
    工程化
      确定性生成物
      行尾保持写入
      双向棘轮
      包资源访问
```

## 模式 1：配置在调用时读取

### 源码

```python
# akshare/utils/http.py:100-104
def _apply_defaults(kwargs: dict) -> dict:
    kwargs.setdefault("timeout", config.timeout)
    # proxies 为 None 时 requests 仍会读取 HTTP_PROXY、HTTPS_PROXY 环境变量
    kwargs.setdefault("proxies", config.proxies)
    return kwargs
```

### 好在哪

默认值在**每次请求时**从全局配置读取，而不是在 import 时固化。运行中执行 `ak.set_timeout(5)`，下一次请求立即生效；显式传入的 `timeout=` 通过 `setdefault` 优先。

### 模式

**调用时求值（resolve at call time）**：可变配置不要在初始化时烘焙进对象，而是在使用点读取。

### 骨架代码

```python
class Config:
    def __init__(self):
        self.timeout = (10, 60)

config = Config()

def request(method, url, **kwargs):
    kwargs.setdefault("timeout", config.timeout)
    return session.request(method, url, **kwargs)

# 注意：进程级可变单例不是线程安全的。
# 多线程场景应改用 contextvars.ContextVar 或显式传参。
```

## 模式 2：异常多重继承兼容旧代码

### 源码

```python
# akshare/utils/http.py:69-72
class Push2RateLimitError(RateLimitError, requests.exceptions.ConnectionError):
    """
    东方财富 push2 限流。同时是 RateLimitError 与 requests.ConnectionError 的子类，
    原先捕获 requests.ConnectionError 的代码不受影响
    """
```

### 好在哪

引入新的业务语义（限流）时，旧代码里 `except requests.ConnectionError` 仍然能捕获它，不会因为异常类型变化导致未捕获异常穿透。新代码可以改用更精确的 `RateLimitError`，迁移是渐进的。

### 模式

**兼容性多重继承（compatibility multiple inheritance）**：新异常同时继承"新语义基类"和"旧实现基类"，让两代捕获逻辑都成立。

### 骨架代码

```python
class LegacyError(Exception): ...

class NewDomainError(Exception): ...

class MigratedError(NewDomainError, LegacyError):
    """新代码按 NewDomainError 捕获，旧代码按 LegacyError 捕获，都成立。"""
```

注意顺序：新语义类在前，旧类在后；MRO 会先匹配新语义。别滥用——只有"对外语义确实变化，但仍需兼容"时才值得。

## 模式 3：懒加载 + deepcopy 隔离

### 源码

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

# akshare/registry.py:504-517
def interface_info(name: str) -> Dict:
    records = _load()["interfaces"]
    for record in records:
        if record["name"] == name:
            return copy.deepcopy(record)
    ...
```

### 好在哪

- **懒加载**：`import akshare` 时不读 1.1 MB JSON，首次检索才加载；
- **deepcopy 隔离**：`interface_info` 返回嵌套结构的深拷贝，用户对 `info["outputs"].append(...)` 不会污染进程级缓存；
- **失败信息可操作**：元数据加载失败时提示重装或重建。

对应的测试甚至断言了嵌套 list 不是同一个对象：

```python
def test_interface_info_deepcopy_isolates_nested_structures(monkeypatch):
    # 节选：省略了局部 registry 的构造
    ...
    info = registry.interface_info("isolated_probe")
    assert info["outputs"] is not cached_record["outputs"]
    info["outputs"].append({"name": "polluted"})
    assert len(cached_record["outputs"]) == 1
```

### 模式

**懒加载缓存 + 防御性拷贝（lazy cache + defensive copy）**：缓存对外只读数据，返回时深拷贝，兼顾启动性能与缓存安全。

### 骨架代码

```python
import copy, json
from pathlib import Path

_cache = None

def load_metadata(path: Path) -> dict:
    global _cache
    if _cache is None:
        _cache = json.loads(path.read_text(encoding="utf-8"))
    return _cache

def get_record(name: str) -> dict:
    for record in load_metadata(path)["records"]:
        if record["name"] == name:
            return copy.deepcopy(record)
    raise KeyError(name)
```

## 模式 4：两阶段排序

### 源码

```python
# akshare/registry.py:436-459（节选）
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

**精确匹配不参与分数比较**。2-gram 降级召回会让长名称的分数膨胀，如果只按分数排序，用户输入的完整接口名可能被挤到后面。用 `is_exact` 作为第一排序键，分数只在非精确匹配之间比较，语义清晰。

### 模式

**召回 + 重排（recall + rerank）**：宽松规则负责"别漏"，硬规则负责"必须第一"；不要试图用一个分数同时表达相关性和业务优先级。

### 骨架代码

```python
def search(records, query):
    exact, scored = [], []
    for record in records:
        score = relevance(query, record)
        if not score:
            continue
        (exact if record["name"] == query.strip() else scored).append((score, record))
    scored.sort(key=lambda x: (-x[0], x[1]["name"]))
    return exact + [r for _, r in scored]
```

## 模式 5：词法归一化

### 源码

```python
# akshare/utils/jsonish.py:52-72（节选）
def _to_json(text: str) -> str:
    def replace(m: re.Match) -> str:
        kind = m.lastgroup
        value = m.group(0)
        if kind == "dq":
            return value
        if kind == "sq":
            return _single_to_double(value)
        if kind == "comment":
            return ""
        if kind == "hex":
            return str(int(value, 16))
        if kind == "word":
            if _KEY_AFTER.match(text, m.end()):
                return f'"{value}"'
            return _LITERALS.get(value, value)
        if kind == "hole":
            return "null"
        return ""  # trailing

    return _TOKEN.sub(replace, text)
```

### 好在哪

**先按 token 切分，再对 token 做局部改写**。字符串整体匹配后原样保留，字符串内部的冒号、逗号、方括号、`//` 不会被误改。如果直接用全局正则替换单引号/裸词，HTML 片段里的内容很容易被破坏。

### 模式

**词法归一化（lexical normalization）**：处理方言文本时，先保护字面量 token，再改结构 token，最后交给标准解析器。

### 骨架代码

```python
import re

TOKEN = re.compile(r'("(?:[^"\\]|\\.)*")|(\x27(?:[^\x27\\]|\\.)*\x27)')

def normalize_quotes(text: str) -> str:
    def repl(m):
        if m.group(1):
            return m.group(1)          # 双引号字符串原样保留
        body = m.group(2)[1:-1]
        return '"' + body.replace('"', '\\"') + '"'
    return TOKEN.sub(repl, text)
```

## 模式 6：可插拔的重试判定

### 源码

```python
# akshare/utils/http.py:186-241（结构示意，省略了异常分支）
def request_with_retry(
    method, url, *, max_retries=3, base_delay=1.0,
    fresh_session=False, retry_if=None, **kwargs
):
    for attempt in range(max_retries):
        response = request(method, url, **kwargs)
        retry = response.status_code in _RETRY_STATUS or (
            retry_if is not None and retry_if(response)
        )
        if not retry or attempt == max_retries - 1:
            return response
```

调用方可以为"200 状态码但内容是错误"的情况注入判定：

```python
r = http.request_with_retry(
    "GET", url, retry_if=lambda resp: "__ERROR" in resp.text
)
```

### 好在哪

- 默认策略（429/5xx/网络异常）内置，不需要每次重复；
- 上游的"200 但返回错误正文"这种非标准行为，由调用方注入判定；
- 不传 `retry_if` 时行为完全不变，向后兼容；
- 重试逻辑只写一遍，退避、抖动、最后一次语义都在一个地方。

### 模式

**策略注入（strategy injection）**：把"是否需要重试"做成可选的谓词参数，框架负责循环与退避，调用方只提供判定。

### 骨架代码

```python
def with_retry(fn, *, attempts=3, should_retry=None, backoff=1.0, sleep=time.sleep):
    last_exc = None
    for i in range(attempts):
        try:
            result = fn()
        except RETRYABLE as exc:
            last_exc = exc
        else:
            if not (should_retry and should_retry(result)) or i == attempts - 1:
                return result
        sleep(backoff * 2**i)
    raise last_exc
```

## 模式 7：确定性生成物 + `--check`

### 源码

```python
# scripts/build_registry.py:606-617
def serialize(records: List[Dict]) -> str:
    """
    确定性序列化。禁止写入时间戳与版本号，否则会污染 --check 的 diff 比对。
    """
    payload = {"schema_version": SCHEMA_VERSION, "interfaces": records}
    return (
        json.dumps(payload, ensure_ascii=False, separators=(",", ":"), sort_keys=True)
        + "\n"
    )
```

```python
# scripts/build_registry.py:787-816（节选）
if args.check:
    ...
    current = (repo_root / OUTPUT_RELPATH).read_text(encoding="utf-8")
    if current != text:
        problems.append("interfaces.json 与源不同步，请运行 python scripts/build_registry.py")
    ...
```

### 好在哪

- **生成物可逐字节比对**：没有时间戳、没有版本号、键排序固定，`--check` 直接比字符串；
- **CI 门禁简单**：不需要解析语义，生成后 diff 即可；
- **避免手改**：`__init__.py` 的 `__all__` 有"由脚本生成，请勿手工编辑"的标记，生成块可幂等替换；
- **git 友好**：内容不变就不写文件，避免 mtime/行尾噪声。

### 模式

**确定性代码生成（deterministic codegen）**：生成物只依赖输入内容，不依赖运行时间/环境；用 `--check` 模式在 CI 里做同步门禁。

### 骨架代码

```python
import json, sys
from pathlib import Path

def build() -> str:
    data = collect()
    return json.dumps(data, ensure_ascii=False, sort_keys=True, indent=2) + "\n"

def main(check: bool) -> int:
    target = Path("generated.json")
    new = build()
    if check:
        return 0 if target.read_text() == new else 1
    if target.read_text() != new:
        target.write_text(new, encoding="utf-8")
    return 0
```

## 模式 8：保持行尾的写文件

### 源码

```python
# scripts/build_registry.py:620-640
def write_if_changed(path: pathlib.Path, text: str) -> bool:
    if path.exists():
        raw = path.read_bytes()
        if raw.decode("utf-8").replace("\r\n", "\n") == text:
            return False
        newline = "\r\n" if b"\r\n" in raw else "\n"
    else:
        newline = "\n"
    path.write_text(text, encoding="utf-8", newline=newline)
    return True
```

### 好在哪

- **内容未变不写**：避免 mtime 变化和 pre-commit 后的"幽灵修改"；
- **沿用现有行尾**：Windows 上 `core.autocrlf=true` 时工作区是 CRLF，无条件写 LF 会让 git 把文件标为已修改；
- **比较时归一化**：`replace("\r\n", "\n")` 让"语义相同、行尾不同"不触发重写。

### 模式

**幂等写入（idempotent write）**：写入前比较，内容相同就不碰文件；保留目标文件的格式约定。

### 骨架代码

```python
from pathlib import Path

def write_if_changed(path: Path, text: str) -> bool:
    if path.exists():
        raw = path.read_bytes()
        if raw.decode("utf-8").replace("\r\n", "\n") == text:
            return False
        newline = "\r\n" if b"\r\n" in raw else "\n"
    else:
        newline = "\n"
    path.write_text(text, encoding="utf-8", newline=newline)
    return True
```

## 模式 9：双向棘轮

### 源码

```python
# tests/test_positional_columns.py:52-77（节选，断言消息有简化）
def test_positional_columns_do_not_grow():
    baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
    current = _scan()
    grown = {
        f: f"{baseline.get(f, 0)} -> {n}"
        for f, n in current.items()
        if n > baseline.get(f, 0)
    }
    assert not grown, f"以下文件新增了按位置赋列名的写法：{grown}"

def test_positional_columns_baseline_is_tight():
    baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
    current = _scan()
    shrunk = {
        f: f"{n} -> {current.get(f, 0)}"
        for f, n in baseline.items()
        if current.get(f, 0) < n
    }
    assert not shrunk, f"以下文件按位置赋列名的处数已减少，请更新基线：{shrunk}"
```

### 好在哪

- **新增违规挡住**：棘轮第一维；
- **修复必须同步基线**：棘轮第二维，防止基线腐烂；
- **可按文件计数**：比逐个接口维护白名单轻；
- **配套 `--update`**：一条命令刷新，维护成本低。

### 模式

**棘轮（ratchet）**：已知债务用基线固定，只许减少；基线本身也受测试保护。

### 骨架代码

```python
import json
from pathlib import Path

BASELINE = Path("baseline.json")

def test_no_growth():
    baseline = json.loads(BASELINE.read_text())
    assert not {k: v for k, v in scan().items() if v > baseline.get(k, 0)}

def test_tight():
    baseline = json.loads(BASELINE.read_text())
    assert not {k: v for k, v in baseline.items() if scan().get(k, 0) < v}
```

## 模式 10：包内资源用 `importlib.resources.files`

### 源码

```python
# akshare/datasets.py:12-19
def _data_path(file: str) -> pathlib.Path:
    """
    原先用 importlib.resources.path，它自 Python 3.11 起弃用，而且返回的路径只在 with 块内
    保证有效，块结束后就 return 出去。akshare 总是以普通目录安装，files() 返回的就是磁盘上的
    真实路径，可以直接使用
    """
    return pathlib.Path(str(resources.files("akshare.data").joinpath(file)))
```

### 好在哪

- **现代 API**：`resources.path()` 自 Python 3.11 起弃用，`files()` 是官方替代；
- **不受 with 块限制**：返回 `Traversable`，转成 `Path` 后可在任意时刻使用；
- **不拼相对路径**：不依赖模块文件位置，`zip` 安装/命名空间包也能工作；
- **统一入口**：所有内置数据文件（JS、JSON、ZIP）都通过 `datasets.py` 获取，路径逻辑只有一份。

### 模式

**包资源访问器（package resource accessor）**：所有包内数据文件通过一个函数解析，不按 `__file__` 拼路径。

### 骨架代码

```python
from importlib import resources
from pathlib import Path

def data_path(name: str) -> Path:
    return Path(str(resources.files("mypkg.data").joinpath(name)))

js = data_path("decoder.js").read_text(encoding="utf-8")
```

## 读完之后

AKShare 不是"架构漂亮"的库：8.7 万行级别的代码里，有 445 处按位置命名，有 1000 多个独立函数，有一个 2301 行的 `__init__.py`。但它有几种很扎实的工程习惯：

1. **把规范变成测试**：命名、返回类型、超时、TLS、set 遍历顺序，都有机械检查；
2. **把约束变成 lint**：统一 HTTP 入口不是靠自觉，而是 ruff banned-api；
3. **把历史变成资产**：改名映射、移除名单、registry 元数据，都是可查询的数据；
4. **把错误变引导**：限流提示、反爬提示、改名提示，都在告诉用户下一步做什么；
5. **把债务变成棘轮**：不假装存量问题不存在，也不放任增长，用基线逐步收紧。

这五点比任何一个具体模式都更值得带走。下次你维护一个"接口多、上游杂、变更频繁"的库时，可以从这里抄作业。
