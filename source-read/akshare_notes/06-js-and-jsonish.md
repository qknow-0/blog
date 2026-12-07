# AKShare 源码阅读（六）：上游不给你 JSON——JS 解密与宽松解析

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（6/11）。

## 目录

- [问题：不是所有接口都返回 JSON](#问题不是所有接口都返回-json)
- [三类"方言"](#三类方言)
- [jsonish：把 JavaScript 对象字面量变成 JSON](#jsonish把-javascript-对象字面量变成-json)
- [词法扫描：一个正则覆盖七种写法](#词法扫描一个正则覆盖七种写法)
- [测试：817 份真实响应与 demjson 对比](#测试817-份真实响应与-demjson-对比)
- [mini-racer：把上游的 JS 搬进 Python 进程](#mini-racer把上游的-js-搬进-python-进程)
- [为什么把 JS 文件打包进 `akshare/data`](#为什么把-js-文件打包进-aksharedata)
- [被废弃的方案：`multi_decrypt.py`](#被废弃的方案multi_decryptpy)
- [安全边界：执行上游 JS 的风险控制](#安全边界执行上游-js-的风险控制)
- [优秀代码：`jsonish` 的令牌扫描](#优秀代码jsonish-的令牌扫描)
- [骨架代码：JS 对象字面量 → JSON](#骨架代码js-对象字面量--json)
- [局限](#局限)

## 问题：不是所有接口都返回 JSON

严格的 JSON 只允许双引号键名、双引号字符串，不允许注释、尾随逗号、`undefined`、十六进制数。但国内财经网站返回的数据，大量是 **JavaScript 对象字面量**，甚至是需要执行脚本才能还原的密文。

AKShare 面对上游的三种"方言"：

| 方言 | 典型来源 | 处理方式 |
|------|---------|---------|
| 宽松 JS 对象字面量 | 新浪、天天基金、腾讯 | `akshare/utils/jsonish.py` 词法改写后交给 `json.loads` |
| 加密/编码的 JS 赋值 | 新浪行情、新浪交易日历 | 打包上游 JS 解码器，用 `py_mini_racer` 执行 |
| 动态 token | 巨潮资讯、同花顺 | 打包 JS，调用函数生成请求头/参数 |

## 三类"方言"

**第一类：键名不加引号、单引号、数组空位。**

```javascript
{datas:[["000001","华夏成长混合","混合型-灵活","0.9680"]],count:["1"]}
```

**第二类：字符串里包含各种会干扰解析的字符。**

```javascript
{ content:"<div class='box'><a title='华夏成长混合' href='http://x.com/a'>",arryear:[2024]}
```

HTML 片段里的单引号、冒号、斜杠，不能当作语法处理；只有字符串**外部**的字符才需要改写。

**第三类：整段内容是加密的。**

```text
var _sh600000 = "LC/AAApNDXCw6mHbaPgkryxXv10eAJP1LW0...";
```

这段字符串必须交给新浪自己的解码函数才能变成 JSON。新浪的交易日历、A 股历史行情都走这条路。

```mermaid
flowchart TB
    R["上游响应"] --> Q{"内容形态"}
    Q -->|严格 JSON| J["json.loads<br/>快路径"]
    Q -->|JS 对象字面量| L["jsonish.loads<br/>词法改写 + json.loads"]
    Q -->|加密的 JS 赋值| M["mini-racer 执行解码器<br/>eval + call"]
    Q -->|需要动态 token| T["执行打包 JS<br/>生成请求头 / 参数"]
    M --> L
    L --> DF["记录 → DataFrame"]
    J --> DF
    T --> REQ["带 token 重新请求"]
    REQ --> R
```

## jsonish：把 JavaScript 对象字面量变成 JSON

`akshare/utils/jsonish.py` 只有 98 行，替代的是 2015 年停止维护的 demjson（最后版本 2.2.4）。文件开头的说明把设计讲得很清楚：

```text
新浪、天天基金、腾讯等数据源常返回 JavaScript 写法而非严格 JSON：键名不加引号、
单引号字符串、数组中的空位、undefined、末尾多余的逗号、十六进制数等。
先按严格 JSON 解析，失败时只改写字符串以外的部分，转成 JSON 后再交给 json.loads。
```

主流程：

```python
def loads(text: str) -> Any:
    if isinstance(text, (bytes, bytearray)):
        text = text.decode("utf-8")
    try:
        return json.loads(text, strict=False)
    except ValueError:
        pass
    converted = _to_json(text.strip())
    try:
        return json.loads(converted, strict=False)
    except ValueError as e:
        pos = getattr(e, "pos", 0) or 0
        snippet = converted[max(0, pos - 40) : pos + 40]
        raise DataParsingError(
            f"无法解析上游返回的数据：{e}；附近内容：{snippet!r}"
        ) from e
```

**先严格解析，失败才改写。** 绝大多数响应本来就是合法 JSON，走快路径；只有方言才进入词法扫描。`strict=False` 允许字符串里出现制表符等控制字符——JavaScript 允许，原先的 demjson 也允许（这个修复记录在 1.20.72）。

## 词法扫描：一个正则覆盖七种写法

核心是一条带命名分组的正则：

```python
_GAP = r"(?:\s|//[^\n]*|/\*.*?\*/)*"  # 空白与注释，判断逗号与空位时需要跳过
_TOKEN = re.compile(
    rf"""
    (?P<dq>"(?:[^"\\]|\\.)*")
  | (?P<sq>'(?:[^'\\]|\\.)*')
  | (?P<hole>(?<=[\[,]){_GAP}(?=,))
  | (?P<trailing>,{_GAP}(?=[\]}}]))
  | (?P<comment>//[^\n]*|/\*.*?\*/)
  | (?P<hex>(?<![\w.$])[-+]?0[xX][0-9a-fA-F]+(?![\w$]))
  | (?P<word>(?<![\w.$])[A-Za-z_$][\w$]*(?![\w$]))
    """,
    re.VERBOSE | re.DOTALL,
)
```

匹配顺序非常关键：

1. **双引号字符串整体匹配**，原样保留；
2. **单引号字符串整体匹配**，转成双引号；
3. **数组空位**：只匹配"前面是 `[` 或 `,`、后面是 `,`"的位置，替换成 `null`；
4. **尾随逗号**：后面是 `]` 或 `}` 的逗号，删掉；
5. **注释**：删掉；
6. **十六进制数**：转十进制；
7. **裸词**：后面跟冒号的当键名加引号；`undefined` 转 `null`；其余原样留给 `json.loads` 报错。

字符串正则排在最前，所以字符串内部的冒号、逗号、方括号、`//` 都不会被后续规则误改。这是整个实现正确性的根基，也有一组专门的测试：

```python
@pytest.mark.parametrize(
    "text",
    [
        '{"s":"a:b, [c,,d]"}',
        '{"s":"he said \\"hi\\", x:1"}',
        '{"u":"http://x.com/a,,b // not a comment"}',
        '{"s":"[1,]"}',
    ],
)
def test_string_contents_untouched(text):
    """字符串内部的冒号、逗号、方括号、斜杠不能被当作语法改写"""
    assert jsonish.loads(text) == json.loads(text)
```

单引号转双引号时还要处理转义：

```python
def _escape_for_double_quotes(m: re.Match) -> str:
    if m.group(0) == '"':
        return '\\"'
    # 单引号字符串里的 \' 在 JSON 中不是合法转义，还原为 '
    return "'" if m.group(1) == "'" else m.group(0)

def _single_to_double(text: str) -> str:
    return '"' + _SQ_ESCAPE.sub(_escape_for_double_quotes, text[1:-1]) + '"'
```

实测效果（Python 3.14.6 + AKShare 1.20.74）：

```python
from akshare.utils import jsonish

print(jsonish.loads("{datas:[['000001','华夏成长混合']],count:['1']}"))
print(jsonish.loads("{a:undefined,b:0x1F,c:[1,,2],d:'it\\'s'}"))
print(jsonish.loads('{ content:"<div class=\'box\'></div>",arryear:[2024]}'))
```

```text
{'datas': [['000001', '华夏成长混合']], 'count': ['1']}
{'a': None, 'b': 31, 'c': [1, None, 2], 'd': "it's"}
{'content': "<div class='box'></div>", 'arryear': [2024]}
```

非法输入不会抛裸 `JSONDecodeError`，而是带上下文的业务异常：

```python
jsonish.loads('{a:foo}')
```

```text
DataParsingError: 无法解析上游返回的数据：Expecting value: line 1 column 6 (char 5)；附近内容：'{"a":foo}'
```

## 测试：817 份真实响应与 demjson 对比

`tests/test_jsonish.py` 的开头记录了一次很重要的上线前验证：

```text
上线前用 22 + 35 个接口抓取的 817 份真实响应与 demjson 逐份比对，结果全部一致。
这里的用例取自那批响应的开头片段，覆盖实际出现过的写法，并补充 JavaScript 语法的边界情况。
```

测试里的 `REAL_SNIPPETS` 都是从真实响应截取的，包括：

- 天天基金：键名不加引号；
- 新发基金：数组空位（`[["023100",...,,"30466187",...]]`）；
- 新浪宏观：键名含保留字 `except`，值里有空格和等号；
- 新浪期货品种：单引号、末尾逗号后跟注释；
- 新浪外盘：单双引号混用、浮点数；
- 天天基金持仓：双引号字符串里含单引号 HTML 属性。

边界用例还覆盖了 `[1,]`、`[1,,]`、`[,1]`、`[1, /* c */ ]`、`{a:0x1F,b:-0x10}`、`{$a:1,_b:2,true:3}`、`NaN`、字符串里的制表符、bytes 输入等。**用真实语料建立回归集，再用语法边界补全**，这是替换一个解析器时最扎实的做法。

## mini-racer：把上游的 JS 搬进 Python 进程

`py_mini_racer` 内嵌 V8，可以在 Python 进程里执行 JavaScript、调用函数。AKShare 用它处理三类任务。

### 1. 新浪交易日历：执行内置解码器

```python
# akshare/calendar/calendar_trade_date_hist.py:19-39（节选）
url = "https://finance.sina.com.cn/realstock/company/klc_td_sh.txt"
r = http.get(url)
js_code = py_mini_racer.MiniRacer()
js_code.eval(hk_js_decode)
dict_list = js_code.call("d", r.text.split("=")[1].split(";")[0].replace('"', ""))
temp_df = pd.DataFrame(dict_list)
temp_df.columns = ["trade_date"]
```

`hk_js_decode` 是打包在 `akshare/stock/cons.py` 里的解码器源码；新浪把日期列表编码成一串字符，只有执行它的 JS 函数 `d` 才能还原。

### 2. 巨潮资讯：用 JS 生成请求 token

```python
# akshare/bond/bond_issue_cninfo.py:27-58（节选）
url = "http://webapi.cninfo.com.cn/api/sysapi/p_sysapi1120"
js_code = py_mini_racer.MiniRacer()
js_content = _get_file_content_cninfo("cninfo.js")
js_code.eval(js_content)
mcode = js_code.call("getResCode1")
headers = {
    "Accept": "*/*",
    "Accept-Enckey": mcode,
    # 其余浏览器请求头略
}
r = http.post(url, headers=headers, params=params)
data_json = r.json()
```

这里的 JS 不解析数据，而是**计算一个动态请求头** `Accept-Enckey`。服务端会校验这个 token，纯 Python 无法复现它的生成逻辑，只能跑上游的 JS。

### 3. 新浪 A 股行情：解码加密字符串

`stock_zh_a_sina.py` 的 `_stock_zh_a_daily_sina` 用的也是 `hk_js_decode`：

```python
js_code = py_mini_racer.MiniRacer()
js_code.eval(hk_js_decode)
dict_list = js_code.call(
    "d", r.text.split("=")[1].split(";")[0].replace('"', "")
)
```

## 为什么把 JS 文件打包进 `akshare/data`

`akshare/data/` 里有：

| 文件 | 大小 | 用途 |
|------|------|------|
| `ths.js` | 39 KB | 同花顺 token（`v()`） |
| `cninfo.js` | 204 KB | 巨潮资讯 token（`getResCode1()`） |
| `jm.js` | 114 KB | 艺恩电影数据解密（`alternative_movie_yien.py`） |
| `outcrypto.js` | 47 KB | 真气网空气质量解密（`alternative_air_zhenqi.py`） |
| `crypto.js` | 8.2 KB | 真气网空气质量解密（名字叫 crypto，实际不是加密货币） |
| `interfaces.json` | 1.1 MB | 接口元数据 |
| `renames.json` | 32 KB | 改名对照 |
| `calendar.json` | 120 KB | 交易日历缓存（期货、期权模块读取） |
| `crypto_info.zip` | 119 KB | 加密货币信息文件；当前快照里只有 `datasets.get_crypto_info_csv()` 提供路径，未见其他模块调用 |

这些 JS 是数据源公开返回给浏览器的脚本，打包进库的好处是**版本可复现**：不依赖运行时从上游下载，也不会因为上游更新脚本而导致不同用户跑出不同结果。代价是**会过期**：上游一旦改算法，打包的 JS 就失效，需要发新版本。

路径解析用的是现代 API：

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

`importlib.resources.files()` 返回 `Traversable`，在普通安装下就是真实磁盘路径；不像已弃用的 `resources.path()`，它不受上下文管理器生命周期限制。这个细节对"把数据文件放进 Python 包"的项目是通用的。

## 被废弃的方案：`multi_decrypt.py`

`akshare/utils/multi_decrypt.py` 是一段明确标注废弃的代码：

```python
"""
利用多进行执行 js 代码方案

1. 未能解决 gevent 调用问题
2. 导致 js 代码执行缓慢
3. 该方案废弃，这里仅作参考

同时发现 gevent 里面无法调用异步的接口
"""
```

它用 `ProcessPoolExecutor(max_workers=1)` 每次调用新建进程执行 JS。想法是隔离 JS 执行、避免阻塞主进程，但每次调用都启动进程池，开销远大于直接在 `MiniRacer` 里 `eval`；而且与 gevent 的 monkey patch 不兼容。

这段代码没有删除，而是保留为"我们试过、不行"的记录。**在源码阅读里，被废弃的代码往往比最终方案更能说明约束**：它告诉你哪些路走不通、为什么。

## 安全边界：执行上游 JS 的风险控制

执行上游 JS 本质上是**运行第三方代码**。AKShare 的控制措施：

1. **JS 文件随包发布、经过版本管理**，不是运行时从任意 URL 下载；
2. **使用 V8 隔离环境**（mini-racer），JS 只能访问自己的上下文，不能直接读文件、发起网络请求（除非脚本自身用 V8 的 API，而打包的脚本是公开的固定版本）；
3. **Python 侧禁止 `eval`**：ruff 的 S307 规则禁止对上游响应调用 `eval`，存量已清零；因子文件解析用 `ast.literal_eval`；
4. **离线测试固定行为**：`tests/test_js_engine.py` 用固定的加密 payload 解码，断言 8796 个日期、首尾日期，以及对整个结果 JSON 的 SHA-256：

```python
def test_hk_js_decode_trade_dates():
    ctx = py_mini_racer.MiniRacer()
    ctx.eval(hk_js_decode)
    dates = ctx.call("d", SINA_TRADE_DATE_PAYLOAD)
    assert len(dates) == 8796
    assert dates[0] == "1990-12-19T00:00:00.000Z"
    assert dates[-1] == "2026-12-31T00:00:00.000Z"
    blob = json.dumps(dates, ensure_ascii=False, sort_keys=True)
    digest = hashlib.sha256(blob.encode()).hexdigest()
    assert digest == "1e4d0930cbbebededb659539549734a4da3a18785f5f3a1f91df57081439003d"
```

token 类函数无法断言具体值（每次可能不同），测试只断言类型和长度：

```python
def test_bundled_js_tokens():
    for js_file, func in (("ths.js", "v"), ("cninfo.js", "getResCode1")):
        ctx = py_mini_racer.MiniRacer()
        ctx.eval(get_ths_js(js_file).read_text(encoding="utf-8"))
        token = ctx.call(func)
        assert isinstance(token, str) and len(token) > 10, (js_file, token)
```

## 优秀代码：`jsonish` 的令牌扫描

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

- **词法优先于语法**：先把"字符串"整体吞掉，字符串内部内容绝不参与后续替换；
- **单遍扫描**：一条正则 + 一个替换函数，复杂度 O(n)，几 MB 文本只需零点几秒；
- **上下文感知**：裸词是键名还是值，由"后面是否紧跟冒号"决定（`_KEY_AFTER` 前瞻），不是靠猜；
- **最小改写**：只改必须改的字符，其余原样保留，出错时 `json.loads` 的位置更接近原文；
- **错误可诊断**：最终失败时输出出错位置附近的 40 个字符，用户能看出是哪一段上游文本有问题。

### 模式

**词法归一化（lexical normalization）**：把方言转换为标准格式时，先按 token 切分、保护字面量，再对 token 做局部改写，避免用全局正则直接替换。

### 骨架代码

```python
import json, re

TOKEN = re.compile(r"""
    (?P<dq>"(?:[^"\\]|\\.)*")
  | (?P<sq>'(?:[^'\\]|\\.)*')
  | (?P<word>(?<![\w.$])[A-Za-z_$][\w$]*(?![\w$]))
""", re.VERBOSE | re.DOTALL)

def js_object_to_json(text: str) -> str:
    def repl(m):
        kind = m.lastgroup
        if kind == "dq":
            return m.group(0)
        if kind == "sq":
            body = re.sub(r"\\(.)", lambda x: "'" if x.group(1) == "'" else x.group(0), m.group(0)[1:-1])
            return '"' + body.replace('"', '\\"') + '"'
        # 裸词：后面跟冒号就加引号，否则保持
        if re.match(r"\s*:", text[m.end():]):
            return f'"{m.group(0)}"'
        return m.group(0)
    return TOKEN.sub(repl, text)

assert json.loads(js_object_to_json("{a:'x'}")) == {"a": "x"}
```

## 骨架代码：JS 对象字面量 → JSON

把上面的规则组装成一个独立函数，可以直接放进你的抓取项目：

```python
import json
import re

_GAP = r"(?:\s|//[^\n]*|/\*.*?\*/)*"
_TOKEN = re.compile(
    rf"""
    (?P<dq>"(?:[^"\\]|\\.)*")
  | (?P<sq>'(?:[^'\\]|\\.)*')
  | (?P<hole>(?<=[\[,]){_GAP}(?=,))
  | (?P<trailing>,{_GAP}(?=[\]}}]))
  | (?P<comment>//[^\n]*|/\*.*?\*/)
  | (?P<hex>(?<![\w.$])[-+]?0[xX][0-9a-fA-F]+(?![\w$]))
  | (?P<word>(?<![\w.$])[A-Za-z_$][\w$]*(?![\w$]))
    """,
    re.VERBOSE | re.DOTALL,
)
_KEY_AFTER = re.compile(r"\s*:")
_SQ_ESCAPE = re.compile(r"\\(.)|\"", re.DOTALL)


def _single_to_double(text: str) -> str:
    def esc(m):
        if m.group(0) == '"':
            return '\\"'
        return "'" if m.group(1) == "'" else m.group(0)

    return '"' + _SQ_ESCAPE.sub(esc, text[1:-1]) + '"'


def js_to_json(text: str) -> str:
    def repl(m):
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
            return "null" if value == "undefined" else value
        if kind == "hole":
            return "null"
        return ""  # trailing comma

    return _TOKEN.sub(repl, text)


def loads(text: str):
    try:
        return json.loads(text, strict=False)
    except ValueError:
        return json.loads(js_to_json(text.strip()), strict=False)
```

实测：

```python
print(loads("{datas:[['000001','华夏成长混合']],count:['1']}"))
print(loads("{a:undefined,b:0x1F,c:[1,,2],d:'it\\'s',e:true}"))
print(loads("{ a: 1, // comment\n b: [1,], }"))
```

```text
{'datas': [['000001', '华夏成长混合']], 'count': ['1']}
{'a': None, 'b': 31, 'c': [1, None, 2], 'd': "it's", 'e': True}
{'a': 1, 'b': [1]}
```

这段代码只处理"对象字面量"；如果上游返回的是函数调用、模板字符串或真正的加密文本，仍然需要执行 JS（mini-racer）或专门解码。

## 局限

- JS 解码器打包在库里，上游改算法就必须发新版本；没有运行时自动更新机制；
- `py_mini_racer` 依赖 V8 二进制，部分平台/架构可能没有预编译包；
- token 类测试只能断言"像 token"，无法断言正确性，真正的验证要靠真实请求；
- `jsonish` 不处理函数调用、模板字符串、BigInt 等更复杂的 JS 语法，遇到就会报 `DataParsingError`；
- 执行上游 JS 始终是安全边界上的一块风险，需要持续审计打包的脚本。

下一篇回到数据本身：无论上游给的是 JSON、JS 还是 HTML，最后都要变成一张列名稳定、单位明确的 DataFrame。
