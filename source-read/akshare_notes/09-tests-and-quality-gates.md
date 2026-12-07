# AKShare 源码阅读（九）：用测试守住 952 个契约

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（9/11）。

## 目录

- [952 个接口，299 个测试，怎么配](#952-个接口299-个测试怎么配)
- [第一道门：警告也是错误](#第一道门警告也是错误)
- [第二道门：结构测试](#第二道门结构测试)
- [第三道门：只许收紧的棘轮](#第三道门只许收紧的棘轮)
- [第四道门：元数据与发布校验](#第四道门元数据与发布校验)
- [CI 流水线：3 个系统 × 5 个 Python 版本](#ci-流水线3-个系统--5-个-python-版本)
- [pre-commit：在提交前挡住问题](#pre-commit在提交前挡住问题)
- [lint 规则：把架构约束写进 ruff](#lint-规则把架构约束写进-ruff)
- [确定性：为什么序列化不能带时间戳](#确定性为什么序列化不能带时间戳)
- [实测：跑一遍检查和测试](#实测跑一遍检查和测试)
- [优秀代码：双向棘轮](#优秀代码双向棘轮)
- [局限](#局限)

## 952 个接口，299 个测试，怎么配

先看数字：

| 指标 | 数值 |
|------|------|
| 公开接口 | 952 |
| 测试模块 | 39 个 `test_*.py`（另加 `conftest.py` / `__init__.py`） |
| 测试函数 | 299（参数化后 479 个用例） |
| 网络依赖 | 无（测试用 monkeypatch 替换传输层） |
| CI 矩阵 | 3 OS × 5 Python（3.11–3.15） |

299 个测试函数（参数化后 479 个用例）显然覆盖不了 952 个接口的每条分支。AKShare 的策略不是"追求覆盖率"，而是**守住契约中能机械检查的部分**：

- 返回类型是不是 DataFrame；
- 列名/列顺序/索引是否符合预期；
- 命名的前缀、用词、数据源位置是否合规；
- 元数据是否与代码同步；
- 发布版本号是否三处一致；
- 是否有人绕过了统一 HTTP 层、是否遍历了 set、是否写死了 timeout。

这些检查大部分**不需要联网**，因此可以在每个 PR、每个平台、每个 Python 版本上跑。

## 第一道门：警告也是错误

`tests/conftest.py` 有一个 autouse fixture，所有测试运行期间产生的 `DeprecationWarning` / `FutureWarning`，只要来源文件在 `akshare/` 目录下，就判定测试失败：

```python
# tests/conftest.py:13-36（节选）
@pytest.fixture(autouse=True)
def _fail_on_akshare_deprecations():
    with warnings.catch_warnings(record=True) as caught:
        warnings.simplefilter("always")
        yield
    ours = [
        w
        for w in caught
        if issubclass(w.category, (DeprecationWarning, FutureWarning))
        and str(Path(w.filename).resolve()).startswith(AKSHARE_DIR)
    ]
    if ours:
        lines = [
            f"{Path(w.filename).relative_to(ROOT)}:{w.lineno} "
            f"{w.category.__name__}: {w.message}"
            for w in ours
        ]
        pytest.fail("akshare 代码触发了弃用警告：\n" + "\n".join(lines))
```

注释解释了两个关键设计：

- **按警告来源文件路径判断**，而不是按模块名或类别：pandas 会把警告的来源标记为"调用它的 akshare 模块"，按类别全局失败会误伤第三方库；
- **不用 pytest 的 `filterwarnings`**：它只能按类别或模块名匹配，前者误伤第三方，后者匹配不到 pandas 的警告。

这保证 `akshare` 自身代码不会在新版 pandas/NumPy 上留下弃用债务，也解释了为什么我在 Python 3.14 + pandas 3.1.2 下跑测试时，只有 `py_mini_racer` 的两条第三方告警，没有 akshare 的。

## 第二道门：结构测试

有几类测试不测行为，测"代码的形状"：

| 测试 | 检查 | 失败意味着 |
|------|------|-----------|
| `test_return_dataframe.py` | 所有接口注解为 `pd.DataFrame`，函数体不返回字面量 | 有人破坏了统一返回契约 |
| `test_iteration_order.py` | 禁止 `for x in set(...)`、`list(set(...))` 等 | 结果顺序会随哈希种子变化 |
| `test_params.py` | 数字/布尔参数必须经过转换；禁止写死 `timeout=` | 文本参数会失效，全局超时被绕过 |
| `test_tls_verify.py` | `verify=False` 只允许出现在 `index_research_sw.py` | 证书校验被悄悄关闭 |
| `test_positional_columns.py` | 按位置命名列的出现次数不得超过基线 | 上游加字段会 `Length mismatch` |
| `test_naming.py` | 接口名前缀、禁用词、数据源位置 | 命名契约漂移 |

以 `test_iteration_order.py` 为例，它用 AST 遍历整个 `akshare/` 包：

```python
# tests/test_iteration_order.py:20-45（节选）
def test_no_iteration_over_set():
    offenders = []
    for path in sorted((ROOT / "akshare").rglob("*.py")):
        tree = ast.parse(path.read_text(encoding="utf-8"))
        for node in ast.walk(tree):
            target = None
            if isinstance(node, (ast.For, ast.comprehension)):
                target = node.iter
            elif isinstance(node, ast.Call) and isinstance(node.func, ast.Name) \
                    and node.func.id in ("list", "tuple", "enumerate") and node.args:
                target = node.args[0]
            if target is not None and _is_set(target):
                offenders.append(f"{path.relative_to(ROOT).as_posix()}:{target.lineno}")
    assert not offenders, (
        f"以下位置遍历了 set，顺序每次运行都不同，请改用 dict.fromkeys：{offenders}"
    )
```

原因是硬性的：Python 对字符串的哈希每个进程随机，遍历 `set` 得到的顺序每次都不同，`futures_rank_table_shfe` 返回的字典、`futures_rank_sum` 返回的行就不可复现。去重要保留首次出现顺序时，用 `dict.fromkeys(...)`。

这类测试的价值在于：**它检查的是"写法"，不是"某次运行的结果"**，因此能在代码进入主干之前拦住问题，而不是等某个用户发现顺序不对。

## 第三道门：只许收紧的棘轮

存量问题不能一次性修完，但也不能放任增长。AKShare 用**双向棘轮**：

1. 新增违规 → 失败；
2. 修复了违规但没更新基线 → 也失败（提示基线腐烂）。

`tests/test_naming.py` 是最完整的例子：

```python
def test_naming_violations_do_not_grow():
    baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
    grown = {
        name: sorted(set(found) - set(baseline.get(name, [])))
        for name, found in _scan().items()
        if set(found) - set(baseline.get(name, []))
    }
    assert not grown, f"以下接口名不符合规范，请改名：{grown}"

def test_naming_baseline_is_tight():
    baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
    current = _scan()
    stale = {
        name: sorted(set(found) - set(current.get(name, [])))
        for name, found in baseline.items()
        if set(found) - set(current.get(name, []))
    }
    assert not stale, (
        "以下接口已改名或已合规，请运行 "
        f"python tests/test_naming.py --update 更新基线：{stale}"
    )
```

当前快照的 `naming_baseline.json` 是空文件（0 条），说明 1.20.41～1.20.46 的批量改名已经全部完成；但双向棘轮仍在，新增违规无法混进来。

同样的模式用在：

- `positional_columns_baseline.json`：169 个文件、445 处按位置命名，只许减少；
- `registry_baseline.json`：`undocumented` 与 `orphaned` 两个名单，当前都是 0。

**为什么"基线变紧"也要失败？** 因为基线一旦腐烂，它就不再是"已知债务清单"，而是"历史快照"；有人修复了问题，基线却还留着，下一次真正的新增违规就会被掩盖。双向检查强制基线与现实同步。

## 第四道门：元数据与发布校验

`scripts/build_registry.py --check` 在 CI 的独立 job 里运行，检查：

- `interfaces.json` 与源不同步 → 失败；
- `renames.json` 与更新日志/移除名单不同步 → 失败；
- `__init__.py` 的 `__all__` 与导入表不同步 → 失败；
- 新增接口缺文档、文档条目没有对应导出 → 失败；
- 文档条目缺锚点标签 → 失败；
- 同类接口对照表里有未导出/自引用/重复项 → 失败。

这个 job 只依赖标准库，不需要安装 akshare，所以跑得很快，也不会因为依赖问题误报。

发布流程还有一层校验 `scripts/check_release.py`：

```python
def collect_problems(repo_root: pathlib.Path, tag: str) -> List[str]:
    problems: List[str] = []
    tag_version = parse_tag(tag)
    file_version = read_version(repo_root / "akshare" / "_version.py")
    if tag_version != file_version:
        problems.append(
            f"tag 版本 {tag_version} 与 akshare/_version.py 的 {file_version} 不一致"
        )
    changelog_text = (repo_root / "docs" / "changelog.md").read_text(encoding="utf-8")
    if not has_version_entry(changelog_text, file_version):
        problems.append(f"docs/changelog.md 缺少 {file_version} 的版本说明")
    return problems
```

它校验三处必须一致：**git tag、`_version.py`、`changelog.md`**。发布工作流在 build 和 upload **之前**调用它——因为 PyPI 的版本号一经占用不可重用，发错版本号无法撤回，只能改用下一个号。

上传前还会检查构建产物文件名是否带上了 tag 版本；即使构建后端取错版本号，也会在 `dist/` 阶段被发现。

## CI 流水线：3 个系统 × 5 个 Python 版本

```mermaid
flowchart LR
    PR["push / PR to main"] --> LINT["lint job<br/>ruff format --check<br/>ruff check"]
    PR --> TEST["test job<br/>3 OS × 5 Python<br/>pytest（全离线）"]
    PR --> LOW["lowest-deps job<br/>按声明下限安装依赖<br/>import + pytest"]
    PR --> REG["registry-check<br/>build_registry.py --check<br/>仅标准库"]

    TAG["tag v*.*.*"] --> CHECK["check_release.py<br/>tag = _version = changelog"]
    CHECK --> BUILD["python -m build<br/>校验产物版本 + twine check"]
    BUILD --> OIDC["PyPI Trusted Publishing<br/>OIDC，无需保存密码"]
    OIDC --> GH["创建 GitHub Release"]
```

几个值得学的点：

**（1）lint 与 test 分离。** lint 与平台/Python 版本无关，单独跑一次即可，不必在 3×5 的矩阵里重复 15 遍。lint job 只装 ruff（`--only-group lint`），不装 akshare 本体。

**（2）`--locked` 而不是 `--frozen`。** 两者都严格按 `uv.lock` 安装，但 `--frozen` 只是"不更新锁文件"，改了 `pyproject.toml` 却忘记重新 lock 时它会静默放过；`--locked` 断言锁文件无需变更，依赖声明与锁文件脱节会直接失败。

**（3）lowest-deps job。** 按 `pyproject.toml` 声明的最低版本安装依赖再跑测试，确认版本下限真实可用。注释记录过历史教训：1.20.7 之前声明的 `lxml>=4.2.1` 在 Python 3.11 上没有预编译包、源码也编译不过；`pandas>=2.0.0` 不兼容 NumPy 2。版本下限从不被测试，就会悄悄失效。

**（4）发布用 PyPI Trusted Publishing。** 通过 GitHub OIDC 换取临时上传令牌，不需要保存 PyPI 密码；同时生成 PEP 740 数字证明（attestations）。

## pre-commit：在提交前挡住问题

`.pre-commit-config.yaml` 的本地钩子：

| 钩子 | 作用 |
|------|------|
| `build-interface-registry` | 改动 `docs/data`、`akshare/**.py` 或同类接口表后，自动重建 registry 与 `__all__` |
| `ruff-check` / `ruff-format` | 与 CI 同一条命令、同一个 `uv.lock` 版本 |
| `check-punctuation` | 中文正文标点统一为全角，只检查 docstring、注释和 Markdown 正文 |
| `conventional-pre-commit` | 提交信息格式 |
| 通用钩子 | check-yaml/toml/json、end-of-file-fixer、trailing-whitespace、大文件、私钥检测 |

这里有一个细节：registry 钩子的 `files` 正则包含 `akshare/.*\.py`，因为 `rate_limit` 字段由源码中实际请求的服务器地址静态推断——改了接口源码，登记也可能需要重建。

ruff 的版本来源只有一个：`pyproject.toml` 的 `lint` 组，经 `uv.lock` 锁定。之前用 `astral-sh/ruff-pre-commit` 时，它的 `rev` 是独立于 lint 组的第二处钉版，Dependabot 只改得动 `pyproject.toml`，造成版本漂移。改为本地钩子后，版本号只有一处。

## lint 规则：把架构约束写进 ruff

`pyproject.toml` 里的 `select` 很短，但每一条都有明确目的：

```toml
select = ["E4", "E7", "E9", "F", "S307", "S501", "TID251"]
```

| 规则 | 作用 |
|------|------|
| `S307` | 禁止对上游响应调用 `eval`（已全部改为 `ast.literal_eval`） |
| `S501` | 禁止 `verify=False`；唯一例外是证书链不完整的申万宏源站点 |
| `TID251` | 禁止直接使用 `requests.get` / `Session` / `curl_cffi.requests` 等，必须走 `akshare.utils.http` |

`TID251` 的 `banned-api` 列表覆盖了 requests、curl_cffi、urllib3、http.client 的常见绕过路径：

```toml
"requests.get".msg = "改用 akshare.utils.http.get，以应用全局超时与代理"
"requests.Session".msg = "改用 akshare.utils.http.Session，以应用全局超时与代理"
"curl_cffi.requests.get".msg = "改用 akshare.utils.http.curl_get，以应用全局超时与代理"
"urllib3.PoolManager".msg = "改用 akshare.utils.http.Session 并挂载自定义 HTTPAdapter"
"http.client.HTTPSConnection".msg = "改用 akshare.utils.http.get，以应用全局超时与代理"
```

S501 有一个刻意保留的例外：申万宏源研究站点只发送站点证书、不发送中间证书，无法完成校验。代码只对访问该站点的会话关闭校验（`session.verify = False`），S501 检查不到这种写法；`tests/test_tls_verify.py` 用文件扫描保证这个例外**只出现在一个模块里**：

```python
def test_verify_false_appears_only_in_swsresearch_module():
    hits = sorted(
        path.relative_to(ROOT).as_posix()
        for path in (ROOT / "akshare").rglob("*.py")
        if _VERIFY_OFF.search(path.read_text(encoding="utf-8"))
    )
    assert hits == ["akshare/index/index_research_sw.py"]
```

这是一个"lint 管不到的地方，用测试补上"的典型：规则有例外不可怕，可怕的是例外扩散。

## 确定性：为什么序列化不能带时间戳

`build_registry.py` 的序列化要求**逐字节确定**：

```python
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

同样，`write_if_changed()` 只在内容变化时写入，并沿用目标文件现有的行尾风格：

```python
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

原因写在注释里：Windows 上 `core.autocrlf=true`，工作区文件是 CRLF；若无条件以 LF 重写，内容未变的文件也会被 git 标为已修改。pre-commit 钩子每次提交都会运行这个脚本，于是提交后工作区总残留一个只有行尾差异的 `interfaces.json`。

**确定性是可测试性的前提**：如果生成物每次都不一样，`--check` 就只能比"语义"，不能比字节，门禁就弱了一层。

## 实测：跑一遍检查和测试

在 Python 3.14.6 + 临时虚拟环境（pandas 3.1.2、pytest 9.2.0）下，直接跑源码树里的检查：

```text
$ python3 scripts/build_registry.py --check
[registry] 校验通过

$ python3 scripts/check_release.py v1.20.74
[release] 版本元数据校验通过：1.20.74

$ python3 scripts/check_release.py v1.20.75
[release] tag 版本 1.20.75 与 akshare/_version.py 的 1.20.74 不一致
[release] 校验失败，已阻止发布
```

离线测试子集（registry、jsonish、http、http_retry、naming、build_registry、positional_columns、js_engine、return_dataframe、column_names、iteration_order、tls_verify）：

```text
$ python -m pytest tests/test_registry.py tests/test_jsonish.py tests/test_http.py \
    tests/test_http_retry.py tests/test_naming.py tests/test_build_registry.py \
    tests/test_positional_columns.py tests/test_js_engine.py \
    tests/test_return_dataframe.py tests/test_column_names.py \
    tests/test_iteration_order.py tests/test_tls_verify.py -q

........................................................................ [ 33%]
........................................................................ [ 67%]
......................................................................   [100%]
214 passed, 2 warnings in 4.38s
```

全量套件：

```text
$ python -m pytest -q
...............................................................          [100%]
479 passed, 2 warnings in 4.65s
```

两条告警都来自 `py_mini_racer` 的 ctypes 结构体，不是 akshare 代码；conftest 的来源过滤正确地放过了它们。299 个测试函数参数化后是 479 个用例，4.65 秒跑完，全程不联网——这就是"质量门禁"应该有的运行成本。

## 优秀代码：双向棘轮

### 源码

```python
# tests/test_naming.py:97-120
def test_naming_violations_do_not_grow():
    baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
    grown = {
        name: sorted(set(found) - set(baseline.get(name, [])))
        for name, found in _scan().items()
        if set(found) - set(baseline.get(name, []))
    }
    assert not grown, (
        f"以下接口名不符合 docs/contributing.md 的“接口命名规范”，请改名：{grown}"
    )

def test_naming_baseline_is_tight():
    baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
    current = _scan()
    stale = {
        name: sorted(set(found) - set(current.get(name, [])))
        for name, found in baseline.items()
        if set(found) - set(current.get(name, []))
    }
    assert not stale, (
        "以下接口已改名或已合规，请运行 "
        f"python tests/test_naming.py --update 更新基线：{stale}"
    )
```

### 好在哪

- **允许分批偿还债务**：不要求一次性修完 445 处按位置命名，但新增违规必须挡住；
- **基线不会腐烂**：修复后必须更新基线，否则测试失败；
- **违规按"接口 + 类型"记录**：`{"name": ["prefix"]}`，同一接口新增一种违规也会被抓住；
- **可自动更新**：`python tests/test_naming.py --update` 一条命令刷新基线，维护成本低；
- **测试即文档**：基线的存在本身就是一份"已知债务清单"。

### 模式

**棘轮（Ratchet）**：用快照/基线把存量问题固定住，只允许单向改善；新增行为必须符合新规则。

### 骨架代码

```python
# tests/test_lint_debt.py
import json
from pathlib import Path

BASELINE = Path(__file__).parent / "lint_baseline.json"

def scan() -> dict[str, int]:
    # 返回 {文件路径: 违规次数}
    ...

def test_no_new_violations():
    baseline = json.loads(BASELINE.read_text())
    grown = {f: n for f, n in scan().items() if n > baseline.get(f, 0)}
    assert not grown, f"新增违规，请修复：{grown}"

def test_baseline_is_tight():
    baseline = json.loads(BASELINE.read_text())
    current = scan()
    shrunk = {f: n for f, n in baseline.items() if current.get(f, 0) < n}
    assert not shrunk, f"违规已减少，请运行 --update 收紧基线：{shrunk}"
```

## 局限

- 299 个测试函数（479 个用例）对 952 个接口，覆盖率有限；测试集中在"曾经出过问题"的接口和机械规则上；
- 所有测试离线，无法发现上游接口变更（字段改名、接口下线）——这是数据抓取库的固有难题；
- 文档输出表与真实返回的一致性仍靠人工同步（1.20.68 一次性同步 63 个接口），没有自动化；
- 棘轮基线需要人工 `--update`，忘记更新会让 CI 失败，但这是有意的提醒；
- lowest-deps job 不在必需检查里，失败只提示而不阻塞合并。

如果只带走一条：**质量门禁的性价比不在于覆盖率数字，而在于"能否在提交前机械地挡住某一类退化"**。结构测试、双向棘轮、确定性生成物、版本三处一致，这四样东西加起来的维护成本不高，但能挡住大量低级错误。
