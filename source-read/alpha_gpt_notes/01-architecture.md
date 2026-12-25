# AlphaGPT 源码阅读（一）：自动写因子的系统，怎么切成研究端和实盘端

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（1/10）。
> 阅读方式：仓库共 33 个 Python 文件、3103 行（`wc -l`，不含 `.git`），静态源码阅读。完整链路依赖 PostgreSQL、Birdeye API、Solana RPC 与私钥，本系列没有执行真实链上交易；文中标注“纯 Python 复算”的结果来自按源码逻辑重写的标量或简化实验。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：配方研究所与街边门店](#生活比喻配方研究所与街边门店)
- [仓库长什么样](#仓库长什么样)
- [五个目录，两条链路](#五个目录两条链路)
- [核心契约：一个 JSON 文件](#核心契约一个-json-文件)
- [为什么这么拆](#为什么这么拆)
- [优秀代码：兼容旧格式的策略加载](#优秀代码兼容旧格式的策略加载)
- [这个架构的优缺点](#这个架构的优缺点)
- [本系列导读](#本系列导读)

## 一句话概括

AlphaGPT 是一套面向 Solana meme 币的“**因子挖掘 + 实盘执行**”系统：用一个小型 Transformer 以强化学习的方式生成公式（因子），用栈式虚拟机把公式解释成每个代币每个时间点的信号，用向量化回测给公式打分，再拿高分公式接入链上扫描、风控和 Jupiter 交易。

它最值得读的地方不在模型有多大——主模型只有约 9.1 万个参数——而在于**把“自动写公式”拆成了一个可验证的闭环**：公式是离散 token 序列，解释器只做张量运算，评分器只做回测，交易层只消费信号分数。

仓库 README 只有 21 行，其中“社区曾使用开源版本管理了 1.66 亿人民币规模资金”的说法无法从代码或仓库历史验证，阅读时把它当作项目自述即可。仓库另有一份 66 行的 `CATREADME.md` 速读摘要，基本框架与源码一致，但把未接入的 DexScreener 也列进了数据管线，细节以源码为准。

## 生活比喻：配方研究所与街边门店

把 AlphaGPT 想成一家连锁饮品公司：

| 角色 | 对应模块 | 职责 |
|------|---------|------|
| **原料采购** | `data_pipeline/` | 从 Birdeye 榜单挑热门代币，把 1 分钟 K 线拉回冷库（PostgreSQL / TimescaleDB） |
| **配方语言** | `model_core/vocab.py`、`ops.py` | 规定配方只能用 6 种原料和 12 种动作来描述 |
| **试吃机器** | `model_core/vm.py` | 按配方一步步操作，算出每个代币每个时刻的“好喝程度” |
| **配方研发员** | `model_core/alphagpt.py`、`engine.py` | 一个小 Transformer 不断“写配方”，写得好的被奖励 |
| **内部评审** | `model_core/backtest.py` | 按统一规则给配方打分：收益、换手成本、大回撤、交易活跃度 |
| **研发成果** | `best_meme_strategy.json` | 最后只带走一个文件：一串 token 编号 |
| **门店值班** | `strategy_manager/runner.py` | 每分钟补货、巡台、按信号买、按止损/止盈/移动止盈/AI 信号卖 |
| **收银与配送** | `execution/` | 向 Jupiter 询价、组装交易、签名、发到 Solana RPC |
| **门店看板** | `dashboard/` | 看持仓、看市场快照、看日志 |

研究所（`model_core/`）可以慢慢算、反复试；门店（`strategy_manager/` + `execution/`）只关心分钟级的“买不买、卖不卖”。两者之间只靠一张配方纸（JSON）交接，这就是整个仓库的骨架。

## 仓库长什么样

`wc -l` 统计（只看 `.py`）：

| 目录 | 文件数 | 行数 | 主要内容 |
|------|-------:|-----:|---------|
| `model_core/` | 9 | 830 | 词表、算子、特征、VM、模型、回测、数据加载、训练引擎 |
| `data_pipeline/` | 9 | 483 | 配置、DB 管理、Birdeye/DexScreener provider、旧 fetcher、processor、入口 |
| `strategy_manager/` | 5 | 439 | 策略配置、组合状态、风控、实盘循环 |
| `execution/` | 5 | 274 | 执行配置、Jupiter 封装、RPC 封装、交易门面、mint decimals |
| `dashboard/` | 3 | 230 | Streamlit 页面、数据服务、Plotly 图表 |
| `lord/` | 1 | 379 | LoRD 正则化的独立实验脚本 |
| 根目录 | 1 | 468 | `times.py`：A 股 ETF 版的单文件研究脚本 |
| **合计** | **33** | **3103** | 另有 `paper/20251226.pdf`、`assets/` 等非代码文件 |

```text
source-read/AlphaGPT/
├── README.md / CATREADME.md / LICENSE / requirements*.txt
├── model_core/
│   ├── config.py          # ModelConfig
│   ├── vocab.py           # 6 特征 + 12 算子 = 18 token
│   ├── ops.py             # 算子实现与 OPS_CONFIG
│   ├── vm.py              # StackVM
│   ├── factors.py         # MemeIndicators / FeatureEngineer / AdvancedFactorEngineer
│   ├── alphagpt.py        # LoopedTransformer / MTPHead / LoRD / AlphaGPT
│   ├── backtest.py        # MemeBacktest
│   ├── data_loader.py     # CryptoDataLoader
│   └── engine.py          # AlphaEngine.train
├── data_pipeline/
│   ├── config.py  db_manager.py  data_manager.py  run_pipeline.py
│   ├── providers/{base,birdeye,dexscreener}.py
│   ├── fetcher.py         # 旧实现，未被引用
│   └── processor.py       # 未被引用
├── strategy_manager/
│   ├── config.py  portfolio.py  risk.py  runner.py
├── execution/
│   ├── config.py  jupiter.py  rpc_handler.py  trader.py  utils.py
├── dashboard/
│   ├── app.py  data_service.py  visualizer.py
├── lord/experiment.py     # LoRD + modular addition 实验
├── times.py               # A 股 ETF 单文件实验
├── paper/20251226.pdf     # 与 AlphaGPT 无关的 Uniswap V4 论文
└── assets/  helpme.jpg  showcase.png
```

先用一张 mindmap 看目录：

```mermaid
mindmap
  root((AlphaGPT))
    data_pipeline
      BirdeyeProvider
      DBManager
      Config
      run_pipeline
    model_core
      FormulaVocab
      StackVM
      FeatureEngineer
      AlphaGPT
      MemeBacktest
      AlphaEngine
    strategy_manager
      StrategyRunner
      PortfolioManager
      RiskEngine
    execution
      SolanaTrader
      JupiterAggregator
      QuickNodeClient
    dashboard
      Streamlit app
      DashboardService
      Plotly
    research
      times.py
      lord experiment
```

## 五个目录，两条链路

整个仓库可以画成两条主链路加一条旁路：

```mermaid
flowchart LR
    subgraph OFF["离线研究链路"]
        API["Birdeye API"] --> DP["data_pipeline<br/>抓取 · 过滤 · 批写"]
        DP --> DB[("PostgreSQL<br/>tokens / ohlcv")]
        DB --> DL["CryptoDataLoader<br/>pivot → 张量"]
        DL --> FE["FeatureEngineer<br/>6 维特征"]
        FE --> VM["StackVM<br/>解释公式"]
        FE --> MODEL["AlphaGPT + AlphaEngine"]
        VM --> MODEL
        MODEL --> BT["MemeBacktest<br/>打分"]
        BT --> MODEL
        MODEL --> JSON["best_meme_strategy.json"]
    end

    subgraph LIVE["在线实盘链路"]
        JSON --> SR["StrategyRunner<br/>60s 循环"]
        DB --> DM["DataManager<br/>每 15 分钟同步"]
        DM --> DB
        SR --> RM["RiskEngine<br/>流动性 / 可卖性"]
        SR --> PM["PortfolioManager"]
        PM --> PSTATE["portfolio_state.json"]
        SR --> EX["SolanaTrader"]
        EX --> JUP["Jupiter Quote/Swap"]
        EX --> RPC["Solana RPC"]
    end

    subgraph SIDE["旁路"]
        DASH["dashboard<br/>Streamlit"] --> PSTATE
        DASH --> DB
        DASH --> LOGS["strategy.log<br/>（代码里没有写入点）"]
    end
```

注意两个方向：

1. **离线链路只读数据库、写一个 JSON**。训练结束后产出 `best_meme_strategy.json` 和 `training_history.json`，不保存模型权重。
2. **在线链路只读这个 JSON 和数据库**。`StrategyRunner` 初始化时加载公式，循环里重新调用 `CryptoDataLoader.load_data(limit_tokens=300)` 拿特征，再用同一个 `StackVM` 算信号。

也就是说，“公式”是研究和实盘之间唯一的策略传递物。代码共享了 `model_core.vocab`、`model_core.ops`、`model_core.vm`、`model_core.factors` 这四块，所以训练时看到的 token 语义和线上执行的 token 语义理论上是同一套。

## 核心契约：一个 JSON 文件

训练结束时保存公式的代码只有两行（`model_core/engine.py:141-143`）：

```python
# model_core/engine.py:141-143
with open("best_meme_strategy.json", "w") as f:
    json.dump(self.best_formula, f)
```

`self.best_formula` 是一串整数，例如按“词表 + 栈式求值”可得到的一个合法 12 token 公式（纯 Python 复算用）：

```json
[2, 0, 3, 13, 0, 1, 6, 8, 10, 11, 12, 12]
```

它对应的表达式是：

```text
SIGN(SIGN(ABS(NEG(MUL(GATE(PRESSURE, RET, FOMO), ADD(RET, LIQ_SCORE))))))
```

实盘端加载时（`strategy_manager/runner.py:30-38`）：

```python
try:
    with open("best_meme_strategy.json", "r") as f:
        # 兼容早期版本
        data = json.load(f)
        self.formula = data if isinstance(data, list) else data.get("formula")
    logger.success(f"Loaded Strategy: {self.formula}")
except FileNotFoundError:
    logger.critical("Strategy file not found! Please train model first.")
    exit(1)
```

这个契约简单，但**没有版本号，也没有冗余校验信息**：

- 公式里只有整数 ID，不带 `FEATURE_NAMES`、`OPS_CONFIG` 的名称或顺序；
- 如果以后调整 `FEATURE_NAMES` 的顺序、在 `OPS_CONFIG` 中间插入一个算子，旧公式的 ID 会静默指向别的特征/算子，线上行为直接改变且没有任何报错；
- 如果训练从未找到合法公式，`best_formula` 为 `None`，JSON 里是 `null`；实盘加载后 `self.formula = None`，`StackVM.execute` 在 `for token in formula_tokens` 处抛 `TypeError` 被 `except Exception` 吞成 `None`，最终表现为“策略永远没信号”，难以排查；
- 训练端的 `CryptoDataLoader` 用 500 个 token、实盘端用 300 个 token，公式本身不带“训练时使用的特征版本”，无法判断是否兼容。

一个更稳的契约应该长这样：

```json
{
  "version": 1,
  "formula": [2, 0, 3, 13, 0, 1, 6, 8, 10, 11, 12, 12],
  "vocab": ["RET", "LIQ_SCORE", "...", "MAX3"],
  "features": ["RET", "LIQ_SCORE", "PRESSURE", "FOMO", "DEV", "LOG_VOL"],
  "created_at": "2026-06-12T00:00:00Z",
  "meta": { "max_tokens": 12, "train_tokens": 500 }
}
```

加载时做 schema 校验、版本比对和 vocab 比对，不兼容就拒绝启动——在交易系统里，**启动失败远比“带着错位的公式继续跑”便宜**。

## 为什么这么拆

这种“研究端 / 实盘端”的拆分在量化系统里很常见，具体到 AlphaGPT 有三个合理的动机：

### 1. 离线重计算 vs 在线低延迟

离线训练一次要跑 8192（`BATCH_SIZE`）× 1000（`TRAIN_STEPS`）个公式评估，还要做回测评分和反向传播，天然是批处理、异步 IO、GPU/CPU 重计算；实盘循环每 60 秒一轮，要尽量少做事、尽快完成，并且能响应 `STOP_SIGNAL` 文件。把两者放在不同入口、不同循环里，避免训练任务拖慢或阻塞交易循环。

### 2. 数据存储分开：PostgreSQL vs JSON 文件

研究端需要 SQL 聚合、时间范围查询、批量 pivot，所以用 PostgreSQL（尝试 TimescaleDB hypertable）；实盘需要的持仓状态只有一个 dict，几 KB，直接落 `portfolio_state.json`，不依赖数据库可用性。这是“按数据规模选存储”的例子。

### 3. 共享最小内核，而不是共享整个应用

两边共享的只有四个模块：

- `FORMULA_VOCAB` / `OPS_CONFIG`：token 语义；
- `StackVM`：公式解释；
- `FeatureEngineer`：特征计算；
- `StrategyConfig` 里的阈值只被实盘使用，训练回测自己硬编码了一套（后面会看到这也是问题）。

其余部分各自实现——`CryptoDataLoader` 用同步 SQLAlchemy 读库给训练用；`DataManager` 用 asyncpg 异步写库给实时同步用；`dashboard` 用 Streamlit 独立进程读文件。边界清晰，但也带来了重复。

### 被模糊掉的边界

| 概念 | 出现位置 | 当前值 | 风险 |
|------|---------|--------|------|
| 最小流动性 | `model_core/backtest.py` | `min_liq = 500000.0` | 训练回测的“可交易”门槛 |
| 最小流动性 | `strategy_manager/risk.py` | 硬编码 `5000` | 实盘风控门槛宽 100 倍 |
| 最小流动性 | `data_pipeline/config.py` | `MIN_LIQUIDITY_USD = 500000.0` | 数据管线选币门槛 |
| 手续费 | `model_core/config.py` | `BASE_FEE = 0.005` | 未被任何模块引用 |
| 手续费 | `model_core/backtest.py` | `base_fee = 0.0060` | 训练评分实际使用 |
| 持仓上限 | `strategy_manager/config.py` | `MAX_OPEN_POSITIONS = 3` | 实盘配置 |
| 持仓上限 | `dashboard/app.py` | 显示 `x / 5` | 看板展示不一致 |
| 数据库 URL | `model_core/config.py`、`data_pipeline/config.py`、`dashboard/data_service.py` | 三套拼接逻辑 | `DB_PORT` 支持不一致，默认密码重复 |

这些不一致不一定会立刻出错，但会让“训练时看到的规则”和“实盘执行的规则”悄悄分叉。本系列第七、八篇会逐项展开。

## 优秀代码：兼容旧格式的策略加载

### 源码

```python
# strategy_manager/runner.py:30-38
try:
    with open("best_meme_strategy.json", "r") as f:
        # 兼容早期版本
        data = json.load(f)
        self.formula = data if isinstance(data, list) else data.get("formula")
    logger.success(f"Loaded Strategy: {self.formula}")
except FileNotFoundError:
    logger.critical("Strategy file not found! Please train model first.")
    exit(1)
```

### 好在哪

- **向前兼容旧产物**：早期训练直接 `json.dump(list)`，后来有人想改成带 `formula` 字段的字典；这里的 `isinstance(data, list)` 让两种格式都能读，属于很实用的数据格式迁移层。
- **失败快、提示明确**：文件不存在直接 `logger.critical` 并 `exit(1)`，不会让一个没有策略的进程空转交易循环。
- **加载后立刻打日志**：把公式打印出来，方便对照训练日志里的 `best_formula`。

### 模式

**Adapter / 兼容层（数据格式迁移）**：读取方同时接受旧格式（裸列表）和新格式（字典字段）。优点是部署时无需停服迁移；代价是格式判断散落在读取处，字段多了会变复杂。

### 局限

- `data.get("formula")` 不校验内容是 `list[int]`，也不校验长度和 token 范围；
- `exit(1)` 写在类构造函数里，单元测试或嵌入其他进程时很难优雅处理（更好的做法是抛异常，由入口决定退出）；
- 没有版本号，无法判断“公式是从哪套词表训练出来的”。

### 骨架代码（可直接改用）

```python
import json
from pathlib import Path

def load_strategy(path: str) -> list[int]:
    data = json.loads(Path(path).read_text())
    payload = data if isinstance(data, list) else data["formula"]
    if not isinstance(payload, list) or not all(isinstance(t, int) for t in payload):
        raise ValueError(f"invalid strategy payload: {payload!r}")
    return payload
```

如果新版本要保存更多元数据，推荐在训练端直接写带版本的字典，读取端按 `version` 分支，旧裸列表只在过渡期接受：

```python
def load_strategy(path: str) -> dict:
    data = json.loads(Path(path).read_text())
    if isinstance(data, list):
        return {"version": 0, "formula": data}
    if data.get("version") != 1:
        raise ValueError(f"unsupported strategy version: {data.get('version')}")
    return data
```

## 这个架构的优缺点

### 优点

| 优点 | 说明 |
|------|------|
| 研究 / 执行分离 | 离线训练和在线交易有清晰入口，互不阻塞 |
| 共享最小内核 | 词表、VM、特征、模型在训练和实盘复用同一套代码 |
| 公式可解释 | 策略不是黑盒神经网络权重，而是一串可打印、可回放的 token 序列 |
| 代码量小 | 33 个 Python 文件、3103 行，适合通读和改造成自己的实验 |
| 有抽象意识 | `DataProvider` ABC、`FormulaVocab`、`PortfolioManager`、`RiskEngine` 等职责清楚 |
| 生产思维萌芽 | STOP 信号、并发信号量、429 重试、优先级费用、moonbag 分仓止盈、dry-run 风格的回测 |

### 缺点

| 缺点 | 影响 |
|------|------|
| 公式契约无版本 | 修改词表顺序会让旧策略静默错位 |
| 配置四处分叉 | 训练、回测、风控、看板的阈值不一致 |
| 无测试 | 仓库里没有任何 `test_*.py`，核心逻辑只能靠人读 |
| 无包结构与锁版本 | 依赖 `requirements.txt` 的宽范围 `>=`，入口依赖当前工作目录（`open("...json")` 相对路径） |
| 静默异常多 | 大量 `except Exception: return None/[]/0.0`，故障表现为“没信号 / 没数据” |
| 死代码与半成品 | `fetcher.py`、`processor.py`、DexScreener、`AdvancedFactorEngineer`、`QKNorm` 等未接入 |
| 研究脚本各自为政 | `times.py`、`lord/experiment.py` 复制了模型和训练代码，与主流程不一致 |
| 链上可靠性不足 | 交易确认结果未检查、状态落盘非原子，见第八篇 |
| 仓库杂项 | `paper/20251226.pdf` 是一篇 Uniswap V4 的论文，与 AlphaGPT 无关；README 宣传口径无代码佐证 |

**适合的场景**：学习“强化学习找公式 + 小额链上执行”的最小原型，或者当作自己搭建因子挖掘系统的参考骨架。
**不适合的场景**：直接接真实资金。至少要先补上第九、十篇列出的确认、对账、风控与测试缺口。

另外，仓库里**没有任何 LLM prompt 模板**——AlphaGPT 的“GPT”是一个从零训练的小 Transformer，不调用大模型 API，也没有 system prompt、tool description 之类的东西。因此本系列没有单独的 Prompt 全集篇。

## 本系列导读

| 篇目 | 主题 |
|------|------|
| （一）架构全景 | 研究端 / 实盘端怎么切、共享内核和 JSON 契约 |
| （二）数据管线 | Birdeye 抓取、过滤、TimescaleDB、COPY 批写与三个暗坑 |
| （三）公式与虚拟机 | 18 个 token 的词表、12 个算子与 StackVM |
| （四）因子工程 | 6 个主特征、面板张量、归一化与时间轴陷阱 |
| （五）模型结构 | Looped Transformer、MTPHead、QKNorm、LoRD 与参数账本 |
| （六）训练与奖励 | REINFORCE、`MemeBacktest` 评分公式与奖励偏差 |
| （七）实盘循环 | 扫描、持仓状态机、moonbag、STOP 信号与风控 |
| （八）执行与安全 | Jupiter 报价、VersionedTransaction 签名、确认漏洞与安全审计 |
| （九）研究脚本 | `times.py` 的语法掩码与 `lord/experiment.py` 的 grokking 实验 |
| （十）模式与体检 | 可复用代码模式、测试缺口、上线前检查清单 |

下一篇进入数据层：[（二）从热门榜到 OHLCV 面板——数据管线的过滤、并发与三个暗坑](02-data-pipeline.md)。
