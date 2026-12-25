# AlphaGPT 源码阅读（十）：模式提炼、测试缺口与上线前检查清单

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（10/10）。
> 说明：本文汇总前九篇的代码模式与问题清单；文中的命令输出来自仓库快照上的实际执行，单元测试骨架为纯 Python 复刻并已在本地运行通过。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：拆车厂](#生活比喻拆车厂)
- [六个可以带走的代码模式](#六个可以带走的代码模式)
- [模式一：注册表加栈式解释器](#模式一注册表加栈式解释器)
- [模式二：词表由注册表派生](#模式二词表由注册表派生)
- [模式三：Provider 抽象与有界并发](#模式三provider-抽象与有界并发)
- [模式四：批量归一化 REINFORCE](#模式四批量归一化-reinforce)
- [模式五：牛顿-舒尔茨低秩衰减](#模式五牛顿-舒尔茨低秩衰减)
- [模式六：哨兵文件与优先级规则链](#模式六哨兵文件与优先级规则链)
- [工程体检表](#工程体检表)
- [测试现状与最小测试集](#测试现状与最小测试集)
- [上线前检查清单](#上线前检查清单)
- [仓库杂项](#仓库杂项)
- [系列收尾](#系列收尾)

## 一句话概括

AlphaGPT 只有 33 个 Python 文件、3103 行，但把“自动写公式 → 回测打分 → 实盘执行”的完整链路都写了一遍。它值得借鉴的是几个小而清晰的结构模式（注册表解释器、共享特征入口、无循环回测、批量归一化策略梯度、牛顿-舒尔茨正则、哨兵文件取消），需要警惕的是工程卫生（无测试、配置漂移、无版本契约、静默吞异常、交易确认不检查、硬编码凭证）。

这一篇把十篇的内容压缩成一张可带走的清单：六个模式 + 工程体检表 + 最小测试集 + 上线前检查表。

## 生活比喻：拆车厂

前九篇是在逐个零件拆解这辆原型车；最后一篇是拆车厂出厂前的总检：

- 哪些零件设计得好、可以拆下来装到别的车上（六个模式）；
- 哪些地方有隐患、需要记在问题清单上（工程体检表）；
- 出厂前必须测哪些项目（最小测试集）；
- 真要上路（接真钱）前必须逐项打勾（上线前清单）。

## 六个可以带走的代码模式

| # | 模式 | 源码位置 | 核心思想 | 适用场景 |
|---|------|---------|---------|---------|
| 1 | 注册表 + 栈式解释器 | `model_core/ops.py`、`vm.py` | 命令表描述算子，栈解释 token 序列 | DSL、规则引擎、简单表达式语言 |
| 2 | 词表由注册表派生 | `model_core/vocab.py` | 编号/偏移从单一列表派生 | 任何“枚举 + 持久化 ID”的协议 |
| 3 | Provider 抽象 + 有界并发 | `data_pipeline/providers/`、`data_manager.py` | 上游适配 + 分批 gather + Semaphore | 多数据源抓取、批量 ETL |
| 4 | 批量归一化 REINFORCE | `model_core/engine.py` | 采样 → 打分 → 减均值除标准差 → 加权 log 概率 | 离散结构生成（公式、SQL、DSL） |
| 5 | 牛顿-舒尔茨低秩衰减 | `model_core/alphagpt.py` | 近似 polar 因子做低秩正则，免 SVD | 小模型正则、谱控制 |
| 6 | 哨兵文件 + 优先级规则链 | `strategy_manager/runner.py` | 文件协作取消；条件 + 动作 + 原因短路 | 长驻任务、交易/告警规则 |

下面每个模式给出精简的“源码要点 / 好在哪 / 骨架”，更详细的拆解见对应篇章。

## 模式一：注册表加栈式解释器

### 源码要点

```python
# model_core/ops.py:25-38（节选）
OPS_CONFIG = [
    ('ADD', lambda x, y: x + y, 2),
    ('SUB', lambda x, y: x - y, 2),
    ('NEG', lambda x: -x, 1),
    ('GATE', _op_gate, 3),
    # ...
]
```

```python
# model_core/vm.py:7-9
self.feat_offset = FORMULA_VOCAB.operator_offset
self.op_map = {i + self.feat_offset: cfg[1] for i, cfg in enumerate(OPS_CONFIG)}
self.arity_map = {i + self.feat_offset: cfg[2] for i, cfg in enumerate(OPS_CONFIG)}
```

### 好在哪

- 算子、元数、名称写在同一张表，新增算子不需要改解释器；
- 解释器把“非法公式”变成统一返回值 `None`，适合高比例非法采样的 RL 训练；
- 结束时强制 `len(stack) == 1`，保证只有一个结果，等价于后缀表达式的语法验证；
- 对算子结果做 NaN/Inf 清洗，避免单个坏公式破坏训练。

### 模式与骨架

**Command / Interpreter** 模式。骨架：

```python
class StackVM:
    def __init__(self, n_features, registry):        # registry: [(name, fn, arity)]
        self.n_features = n_features
        self.ops = {n_features + i: (fn, arity) for i, (_, fn, arity) in enumerate(registry)}

    def execute(self, tokens, features):             # features: dict[int, value]
        stack = []
        for tok in tokens:
            if 0 <= tok < self.n_features:
                stack.append(features[tok]); continue
            fn, arity = self.ops.get(tok, (None, 0))
            if fn is None or len(stack) < arity:
                return None
            args = [stack.pop() for _ in range(arity)][::-1]
            stack.append(fn(*args))
        return stack[0] if len(stack) == 1 else None
```

（完整可运行版本及 5 条 unittest 见第三篇；要点是：未知 token、栈下溢、结果不唯一 → 统一 `None`。）

## 模式二：词表由注册表派生

### 源码要点

```python
# model_core/vocab.py:16-41
@dataclass(frozen=True)
class FormulaVocab:
    feature_names: tuple[str, ...]
    operator_names: tuple[str, ...]

    @property
    def feature_count(self) -> int:
        return len(self.feature_names)

    @property
    def operator_offset(self) -> int:
        return self.feature_count

    @property
    def token_names(self) -> tuple[str, ...]:
        return self.feature_names + self.operator_names

    @property
    def size(self) -> int:
        return len(self.token_names)

FORMULA_VOCAB = FormulaVocab(
    feature_names=FEATURE_NAMES,
    operator_names=tuple(cfg[0] for cfg in OPS_CONFIG),
)
```

### 好在哪

- `frozen=True` 防止运行时被改写；
- `operator_offset`、`size`、`token_names` 全由数据推导，不写魔法数字；
- 算子名从 `OPS_CONFIG` 自动收集，新增算子不会漏登记。

### 模式与骨架

**Single Source of Truth**。骨架：

```python
@dataclass(frozen=True)
class TokenVocab:
    features: tuple[str, ...]
    operators: tuple[tuple[str, int], ...]     # (name, arity)

    @property
    def offset(self) -> int:
        return len(self.features)

    @property
    def names(self) -> tuple[str, ...]:
        return self.features + tuple(n for n, _ in self.operators)

    def fingerprint(self) -> str:
        import hashlib
        return hashlib.sha256("|".join(self.names).encode()).hexdigest()[:12]
```

**重要提醒**：派生只解决“同一版本内一致”，一旦 ID 被写进持久化文件（`best_meme_strategy.json`），它就变成了外部契约，必须带 `fingerprint`/版本号一起存，加载时比对（第一篇）。

## 模式三：Provider 抽象与有界并发

### 源码要点

```python
# data_pipeline/providers/base.py:3-10
class DataProvider(ABC):
    @abstractmethod
    async def get_trending_tokens(self, limit: int):
        pass

    @abstractmethod
    async def get_token_history(self, session, address: str, days: int, **kwargs):
        pass
```

```python
# data_pipeline/providers/birdeye.py:74-77（节选）
async with self.semaphore:
    try:
        async with session.get(url, params=params) as resp:
            if resp.status == 200:
                ...
```

```python
# data_pipeline/data_manager.py:61-73（节选）
batch_size = 20
for i in range(0, len(tasks), batch_size):
    batch = tasks[i:i+batch_size]
    results = await asyncio.gather(*batch)
    records = [item for sublist in results if sublist for item in sublist]
    await self.db.batch_insert_ohlcv(records)
```

### 好在哪

- `DataProvider` 抽象让 Birdeye / DexScreener 可替换（虽然 DexScreener 目前是空壳）；
- 共享 `aiohttp.ClientSession`，复用连接和 header；
- `Semaphore` 控制全局并发，`batch_size` 控制同时等待的任务数和单次写库量；
- 单请求返回空列表 + 过滤空结果，避免一个失败请求炸掉整批。

### 模式与骨架

**Adapter + Bulkhead + Batching**。骨架：

```python
async def fetch_in_batches(provider, items, *, batch_size=20, on_batch=None):
    results = []
    async with aiohttp.ClientSession(headers=provider.headers) as session:
        for start in range(0, len(items), batch_size):
            batch = items[start:start + batch_size]
            got = await asyncio.gather(
                *(provider.get_history(session, x) for x in batch),
                return_exceptions=True,
            )
            rows = []
            for x, r in zip(batch, got):
                if isinstance(r, Exception):
                    log.warning("fetch failed for {}: {!r}", x, r)
                elif r:
                    rows.extend(r)
            if rows and on_batch:
                await on_batch(rows)
            results.extend(rows)
    return results
```

**修正提醒**：原实现的 `batch_insert_ohlcv` 在 `UniqueViolationError` 时 `pass`，整批 COPY 失败会丢数据；入库应改成“临时表 COPY + `INSERT ... ON CONFLICT DO NOTHING`”，并统计插入条数（第二篇）。

## 模式四：批量归一化 REINFORCE

### 源码要点

```python
# model_core/engine.py:108-120
adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)

loss = 0
for t in range(len(log_probs)):
    loss += -log_probs[t] * adv

loss = loss.mean()

self.opt.zero_grad()
loss.backward()
self.opt.step()
```

### 好在哪

- 用 batch 均值做 baseline、不引入额外 critic，代码极简；
- 除标准差归一化优势尺度，`1e-5` 防零除；
- 序列级奖励直接乘到每一步的 log 概率上，适用于整个公式只有末端奖励的场景；
- `opt.step()` 之后单独调 LoRD `step()`，正则和优化解耦。

### 模式与骨架

**Policy Gradient (REINFORCE) with batch baseline**。骨架：

```python
def policy_loss(log_probs: list[torch.Tensor], rewards: torch.Tensor) -> torch.Tensor:
    """log_probs: 每步 [B]；rewards: [B]。"""
    adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)
    logp = torch.stack(log_probs, dim=1).sum(dim=1)     # [B]
    return -(logp * adv).mean()
```

**修正提醒**：

1. 分离格式奖励与收益奖励，避免“非法公式（-5）比合法低活跃公式（-10）得分高”；
2. 用活跃 token 的条件均值/活跃率系数，避免中位数塌缩成常数；
3. 训练目标（回测退出规则、成本、流动性门槛）要与实盘一致；
4. 存模型权重、随机种子、词表版本，才能续训/复现（第六篇）。

## 模式五：牛顿-舒尔茨低秩衰减

### 源码要点

```python
# model_core/alphagpt.py:59-67
for _ in range(self.num_iterations):
    A = Y.T @ Y
    Y = 0.5 * Y @ (3.0 * I - A)

if transposed:
    Y = Y.T

W.sub_(self.decay_rate * Y.to(orig_dtype))
```

### 好在哪

- 用 5 次矩阵迭代近似 polar 因子，避免显式 SVD 的高开销；
- 非方阵先转置成“行 ≤ 列”，用 `eye(X.shape[-1])` 对齐 `Y.T @ Y` 的维度；
- `@torch.no_grad()` + fp32 计算 + 还原 dtype，对混合精度训练友好；
- 关键词过滤只作用于 2D 注意力权重，不误伤 embedding/bias/norm。

### 模式与骨架

**Regularization Hook**。骨架：

```python
@torch.no_grad()
def polar_factor(X: torch.Tensor, iters: int = 5) -> torch.Tensor:
    """Return an orthogonal-polar approximation of X (same singular vectors)."""
    dtype = X.dtype
    W = X.float()
    transposed = W.shape[0] > W.shape[1]
    if transposed:
        W = W.T
    W = W / (W.norm() + 1e-8)
    Y = W
    I = torch.eye(W.shape[-1], device=W.device, dtype=W.dtype)
    for _ in range(iters):
        Y = 0.5 * Y @ (3.0 * I - Y.T @ Y)
    Y = Y.T if transposed else Y
    return Y.to(dtype)
```

**修正提醒**：`StableRankMonitor` 在 `model_core` 里找 `q_proj/k_proj` 找不到参数，恒返回 0；应改为监控 `attention` 或把手写 `q_proj/k_proj` 层引入主模型（第五、九篇）。`lord/experiment.py` 复制版的 `eye(min(r, c))` 在非方阵时会形状不匹配，也应同步修正。

## 模式六：哨兵文件与优先级规则链

### 源码要点

```python
# strategy_manager/runner.py:85-104（节选）
def _stop_requested(self):
    if not os.path.exists(self.stop_signal_path):
        return False
    try:
        with open(self.stop_signal_path, "r") as f:
            signal = f.read().strip().upper()
    except OSError:
        return True
    return signal in {"", "STOP", "STOPPED"}
```

```python
# strategy_manager/runner.py:125-149（节选）
if pnl_pct <= StrategyConfig.STOP_LOSS_PCT:
    await self._execute_sell(token_addr, 1.0, "StopLoss")
    continue
if not pos.is_moonbag and pnl_pct >= StrategyConfig.TAKE_PROFIT_Target1:
    await self._execute_sell(token_addr, StrategyConfig.TP_Target1_Ratio, "Moonbag")
    pos.is_moonbag = True
    self.portfolio.save_state()
    continue
# ... 移动止盈、AI 退出
```

### 好在哪

- 跨进程取消不需要 IPC/RPC，一个文件即可由 UI/运维触发；
- 文件读取失败也视为停止（fail-safe），空文件/STOP/STOPPED 都兼容；
- 优先级链 `if ... continue` 命中即短路，避免同一轮对同一仓位多次卖出；
- 退出原因作为参数传给 `_execute_sell`，日志可解释。

### 模式与骨架

**Sentinel File + Priority Rule Chain**。骨架：

```python
@dataclass(frozen=True)
class ExitRule:
    name: str
    predicate: Callable[[Position, float, float], bool]
    ratio: float = 1.0

RULES = [
    ExitRule("StopLoss", lambda p, px, s: pnl(p, px) <= -0.05),
    ExitRule("TakeProfit", lambda p, px, s: not p.is_moonbag and pnl(p, px) >= 0.10, 0.5),
    ExitRule("TrailingStop", lambda p, px, s: max_gain(p, px) > 0.05 and drawdown(p, px) > 0.03),
    ExitRule("AIExit", lambda p, px, s: not p.is_moonbag and 0 <= s < 0.45),
]

def next_exit(pos: Position, price: float, score: float) -> ExitRule | None:
    return next((r for r in RULES if r.predicate(pos, price, score)), None)
```

**修正提醒**：STOP 文件触发后内容变 `STOPPED`，重启前需人工删除或启动时识别过期文件；状态落盘用 tmp + `os.replace` 原子替换（第七篇）。

## 工程体检表

| 严重度 | 问题 | 位置 | 影响 | 建议 |
|--------|------|------|------|------|
| 高 | 公开硬编码 Tushare token | `times.py:13` | 凭证泄露，且已进入公开历史 | 撤销/轮换，改环境变量；清理历史（第八篇） |
| 高 | 交易确认结果未检查、`max_retries` 未使用 | `execution/rpc_handler.py:21-34` | 交易失败也当作成功 → 幽灵持仓 | 确认成功才记账；启动对账；超时/重发（第八篇） |
| 高 | 历史流动性/FDV 用当前快照回填 | `data_pipeline/providers/birdeye.py:84-85` | 回测前视 + 幸存者偏差 | 缺失留 NULL/采集历史时序（第二篇） |
| 高 | COPY 重复键整批失败被静默吞掉 | `data_pipeline/db_manager.py:70-80` | 重叠窗口下数据几乎不再更新 | 临时表 + `ON CONFLICT DO NOTHING` + 插入计数告警（第二篇） |
| 高 | 全样本 `robust_norm` | `model_core/factors.py:178-182`、`times.py:157-162` | 特征前视、实盘重算漂移 | 因果滚动统计或保存训练 scaler（第四篇） |
| 中 | 公式 JSON 契约无版本 | `model_core/engine.py:142`、`strategy_manager/runner.py:30-35` | 改词表/特征顺序后旧策略静默错位 | 带 `version`、`vocab`、`features`、hash 校验（第一篇） |
| 中 | 配置重复与阈值漂移 | `ModelConfig` / `Config` / `StrategyConfig` / `MemeBacktest` / `RiskEngine` / dashboard | 训练与实盘规则不一致 | 单一 settings 模块 + 配置一致性测试（第六、七篇） |
| 中 | 静默吞异常 | `db_manager.py:77-80`、`rpc_handler.py:14-16,32-34`、`vm.py:38-39`、多处 `except Exception` | 故障被伪装成正常/0 值，难排查 | 分类异常、结构化日志、脱敏告警；金额路径 fail-closed（第八篇） |
| 中 | 未使用的 `value`/critic、QKNorm、task_weights | `model_core/alphagpt.py:176,146,250`、`engine.py:75` | 误导读者/浪费参数；无 baseline | 删除或真正接入（第五篇） |
| 中 | StableRankMonitor 关键词不匹配 | `model_core/engine.py:39-42` vs `alphagpt.py` | 训练历史中的 `stable_rank` 恒为 0 | 改用 `attention` 或统一命名（第五篇） |
| 中 | 看板进程读取私钥 | `dashboard/data_service.py:22-32` | 只读 UI 进程持有私钥，暴露面扩大 | 看板只读公钥地址（第八篇） |
| 中 | SQL 字符串拼接 | `model_core/data_loader.py:17-29`、`dashboard/data_service.py:62-70` | 潜在注入，违反参数化规范 | `text()` + 绑定参数 / `ANY($1)`（第八篇） |
| 中 | `send_and_confirm` 外的交易状态不一致 | `runner.py:222-241`、`trader.py:18-48` | 两次报价/两种滑点、按预估数量记账 | 用链上余额差/交易解析记账，统一滑点（第七、八篇） |
| 中 | 数据管线死代码与空实现 | `fetcher.py`、`processor.py`、`providers/dexscreener.py`、`MAX_FDV=inf` | 误以为有双数据源/旧路径可用 | 删除或接入并补测试（第二篇） |
| 中 | 实盘循环阻塞、订单/状态无原子性 | `runner.py:60`、`portfolio.py:60-63` | 延迟、崩溃损坏状态、重复/丢失记账 | `asyncio.to_thread`、原子写、订单幂等/对账（第七篇） |
| 中 | 奖励排序反了 | `engine.py:92-97`、`backtest.py:27`；`times.py:297-340` | 非法公式比合法差公式得分高；中位数塌缩为常数 | 分离格式/收益奖励，条件均值（第六、九篇） |
| 中 | 回测与实盘规则不一致 | 回测阈值 0.85、实盘 AI 退出 0.45、止损/移动止盈等 | 学到的策略不是执行的策略 | 共享策略规则配置（第六、七篇） |
| 低 | 无测试、无锁版本、无 `.env.example`、无打包配置 | 全仓库 | 回归风险、部署不可复现 | pytest + 依赖锁 + 模板（下节） |
| 低 | `times.py` 掩码对二元算子不充分 | `times.py:195-212` | 仍会生成少量未完成公式 | 用 `slots_after <= remaining_steps - 1`（第九篇） |
| 低 | `lord/experiment.py` 的 `eye(min(r,c))` | `lord/experiment.py:48` | 非方阵权重形状错误（当前实验没触发） | 用 `eye(X.shape[-1])`（第九篇） |
| 低 | 非原子 JSON 写、每次价格更新写盘 | `portfolio.py:37-42,60-63` | 性能/文件损坏风险 | 临时文件 + `os.replace`，批量写（第七篇） |
| 低 | 看板 PnL 用 `highest_price` 而非当前价、持仓上限显示 5 与实际 3 不符 | `dashboard/app.py:59,64`；`data_service.py:49-50` | 展示误导 | 用最新价、统一读取配置（第一篇） |
| 信息 | 无关论文与宣传口径 | `paper/20251226.pdf`（Uniswap V4 差分博弈，6 页，2025-12-27 创建）；`README.md` 1.66 亿元说法 | 误解项目方向/无法验证 | 仓库说明中厘清；引用时注明未验证 |

## 测试现状与最小测试集

仓库里没有任何测试文件：

```text
$ find . -name "test_*.py" -not -path "./.git/*"
（无输出）
```

### 最小可行测试集

研究原型不需要 100% 覆盖率，但下面 8 类测试最值得先补：

| 测试 | 验证点 | 针对的问题 |
|------|--------|-----------|
| 词表快照测试 | `FORMULA_VOCAB.token_names` + 特征名哈希固定 | 改了特征顺序/算子顺序却没升版本 |
| StackVM 单元测试 | 合法后缀求值、下溢、结果不唯一、未知 token | 解释器回归 |
| 无前视测试 | 扰动未来 K 线，断言过去时刻的特征不变 | 当前 `robust_norm` / `torch.roll` 会失败 |
| 回测奖励单元测试 | 已知输入下 `activity<5 → -10`、换手成本、median 行为 | 奖励公式回归 |
| 配置一致性测试 | 回测/实盘的最小流动性、费率、买入阈值一致 | 阈值漂移 |
| 策略文件兼容测试 | 旧裸列表与新字典均可读；非法/`null` 拒绝 | 加载契约 |
| 状态与停止信号测试 | `Position` 序列化往返、`STOP_SIGNAL` 空/STOP/STOPPED/读失败 | 退出逻辑 |
| 交易确认状态机测试 | mock RPC 返回 confirmed/failed/timeout 时行为 | `send_and_confirm` 假成功 |

### 可直接运行的纯 Python 骨架测试

第三篇的 `StackVM` 骨架配了 5 条 `unittest` 并已运行通过：

```text
$ python3 -m unittest -v test_vm_skeleton
test_add_postfix (test_vm_skeleton.StackVMTest.test_add_postfix) ... ok
test_ternary_gate_and_unary (test_vm_skeleton.StackVMTest.test_ternary_gate_and_unary) ... ok
test_unbalanced_is_none (test_vm_skeleton.StackVMTest.test_unbalanced_is_none) ... ok
test_underflow_is_none (test_vm_skeleton.StackVMTest.test_underflow_is_none) ... ok
test_unknown_token_is_none (test_vm_skeleton.StackVMTest.test_unknown_token_is_none) ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.000s

OK
```

对应的测试代码：

```python
import unittest
from vm_skeleton import FEATURES, OPERATORS, StackVM

FEAT = {0: 0.02, 1: 0.5, 2: 0.1, 3: 0.2, 4: 0.0, 5: 1.0}

class StackVMTest(unittest.TestCase):
    def setUp(self):
        self.vm = StackVM(FEATURES, OPERATORS)

    def test_add_postfix(self):
        self.assertAlmostEqual(self.vm.execute([0, 1, 6], FEAT), 0.52)

    def test_underflow_is_none(self):
        self.assertIsNone(self.vm.execute([0, 6], FEAT))

    def test_unbalanced_is_none(self):
        self.assertIsNone(self.vm.execute([0, 1, 2], FEAT))

    def test_unknown_token_is_none(self):
        self.assertIsNone(self.vm.execute([0, 99], FEAT))
```

### 一条“先会失败”的无前视测试

把这条测试加到任何实现特征工程的项目里，当前 AlphaGPT 的 `robust_norm` 会直接失败（概念示例，T 为时间步）：

```python
import torch
from model_core.factors import FeatureEngineer

def test_future_change_does_not_affect_past_features():
    torch.manual_seed(0)
    base = {
        'open': torch.rand(1, 100) + 1, 'high': torch.rand(1, 100) + 1.2,
        'low': torch.rand(1, 100) + 0.8, 'close': torch.rand(1, 100) + 1,
        'volume': torch.rand(1, 100) + 10, 'liquidity': torch.full((1, 100), 1e6),
        'fdv': torch.full((1, 100), 5e6),
    }
    changed = {k: v.clone() for k, v in base.items()}
    changed['close'][:, 50:] *= 10            # 只改未来
    f1 = FeatureEngineer.compute_features(base)
    f2 = FeatureEngineer.compute_features(changed)
    assert torch.allclose(f1[:, :, :50], f2[:, :, :50])   # 当前实现会在这里失败
```

这条测试的价值在于：它把“回测是否前视”从口头讨论变成一个 CI 里可失败的断言。

## 上线前检查清单

```mermaid
flowchart LR
    A["公式契约加版本<br/>vocab hash"] --> B["数据管线修复<br/>去重 · point-in-time"]
    B --> C["特征因果化<br/>滚动统计 / 冻结 scaler"]
    C --> D["回测与实盘规则统一<br/>阈值 · 成本 · 退出"]
    D --> E["执行层<br/>确认 · 对账 · 风控"]
    E --> F["安全审计<br/>凭据 · 私钥 · SQL"]
    F --> G["测试与观测"]
    G --> H["小额灰度"]
```

如果要基于 AlphaGPT 跑真实资金，按顺序逐项打勾：

### 策略与训练

- [ ] `best_meme_strategy.json` 带 `version`、`vocab_hash`、`feature_version`，加载时校验，不兼容拒绝启动
- [ ] 训练/验证按时间切分（walk-forward），没有全样本归一化、没有流动性快照回填
- [ ] 回测与实盘共享同一套阈值（买入 0.85、退出、止损/移动止盈、费率、最小流动性、trade size）
- [ ] 奖励函数没有“非法高于低活跃”排序问题；记录了格式奖励、活跃率、收益分布
- [ ] 保存模型权重、优化器状态、随机种子、训练数据快照，可复现/可续训
- [ ] 公式可解释、可回放；对历史 token 做样本外与分年表现，不只看一个总分

### 数据

- [ ] OHLCV 增量写入使用临时表/`ON CONFLICT`，监控每次插入条数；连续 0 条告警
- [ ] `liquidity`/`fdv` 使用 point-in-time 数据，历史缺失留空
- [ ] 数据新鲜度监控（最新 K 线时间 vs 当前时间）、上游 401/403/429 分类告警
- [ ] DDL 版本化（migration），代币元数据更新完整（name/decimals）
- [ ] 死代码清理（`fetcher.py`、`processor.py`、DexScreener 占位）或不用的明确标注

### 执行

- [ ] `send_and_confirm` 检查确认状态/err；区分 confirmed/failed/timeout；超时重发与 blockhash 刷新
- [ ] 只有确认成功才写入持仓；数量以链上余额差或交易解析为准，而不是 quote 的 `outAmount`
- [ ] 启动时与钱包链上余额对账；定期对账；记录已实现盈亏、手续费、退出原因
- [ ] 滑点上限、价格冲击上限、最小输出、mint/freeze authority、Token-2022 支持
- [ ] 显式 HTTP/RPC 超时、重试与退避；`get_balance` 不再把故障伪装成 0
- [ ] 签名前校验交易消息（程序白名单、账户、金额）

### 安全

- [ ] 轮换并移除公开仓库中的 Tushare token；所有凭证走环境变量/密钥管理
- [ ] 看板不读取私钥，只读公钥地址
- [ ] 所有 SQL 参数化（`data_loader`、`data_service`）
- [ ] 热钱包最小余额隔离；KMS/HSM/独立 signer/多签；限制进程与环境变量访问
- [ ] `.env` 不提交、提供 `.env.example`；仓库不含源码 clone（本知识库已通过 `.gitignore` 与 `backup.sh --exclude` 排除）
- [ ] 日志脱敏，不记录完整私钥/敏感变量；上游错误响应截断

### 运维

- [ ] `STOP_SIGNAL` 语义明确（是否持久化、如何恢复）；多检查点覆盖耗时步骤
- [ ] 组合状态原子写；进程崩溃后可恢复/对账；JSON schema 版本化
- [ ] 主循环中阻塞操作移到线程/进程，价格请求并行；记录循环耗时、RQ 错误率
- [ ] 结构化日志 + metrics（每轮耗时、信号数、成交数、失败原因、持仓数）+ 告警
- [ ] 依赖版本锁定（`uv lock` / pip-tools），CI 跑测试、依赖扫描、secret 扫描

## 仓库杂项

读仓库时几个容易困惑的点：

1. **`paper/20251226.pdf` 与 AlphaGPT 无关**：`pdfinfo` 显示 6 页，创建于 2025-12-27，标题为 *Defense in Predatory Markets: A Differential Game Framework for AMM Liquidity via Uniswap V4 Hooks*，讨论的是 Uniswap V4 JIT 流动性攻击与 HJI 方程，不是 AlphaGPT 的论文。`CATREADME.md` 把它归为“研究材料/独立实验脚本”；不要把它当作理解 AlphaGPT 的必读材料。
2. **`CATREADME.md` 是速读摘要，有小偏差**：它说 data_pipeline “拉取 Birdeye/DexScreener 的代币与 OHLCV”，但 DexScreener 两个核心方法返回空列表、未被调用；说“当前因子与算子一览”与代码一致（6 主特征、12 扩展、12 算子），但扩展 12 因子未接入。可以当索引用，结论以源码为准。
3. **README 的宣传口径无法验证**：“社区曾使用开源版本管理了 1.66 亿人民币规模资金”没有仓库内证据；本项目仅供学习/研究，不应作为投资建议或收益背书。
4. **没有 Prompt 模板**：AlphaGPT 不调用 LLM API，没有 system prompt、tool description、任务契约之类的文本；“AlphaGPT”的 GPT 指的是从零训练的 9 万参数 Transformer。因此本系列没有单独的 Prompt 全集篇（源码阅读规范中的“如有”条件不满足）。
5. **License 是 Apache License 2.0**（`LICENSE` 11,357 字节），不是 MIT；引用代码片段时保留版权/许可声明。
6. **Git 历史只有 1 个 commit**：`d851f22 Update README.md`，2026-06-12；无法从历史看演化过程，文中“为什么这么改”的判断来自代码结构本身，而不是提交信息。
7. **本地 clone 的隔离**：`source-read/AlphaGPT/` 已加入本仓库 `.gitignore`（`source-read/AlphaGPT`）和 `scripts/backup.sh` 的 `--exclude`，笔记目录为 `source-read/alpha_gpt_notes/`（snake_case），避免把第三方源码（以及其中的硬编码 token）提交到知识库。

## 系列收尾

十篇写下来，AlphaGPT 给人的整体印象是：**想法有意思、骨架抓住了重点、实现是研究原型**。

值得学习的主线：

1. **把策略表示成可解释的公式**，用栈式虚拟机执行，模型只负责生成 token——比直接输出连续动作更容易审计、回放和复用；
2. **训练、回测、实盘共享同一套词表/特征/公式解释器**，并用一个 JSON 文件作为唯一交接点——边界清楚；
3. **向量化特征与回测**，无 Python 循环，代码短、可读、跑得快（相对纯 Python 循环）；
4. **REINFORCE + batch 归一化、Newton-Schulz LoRD、语法槽位掩码** 这些小技巧，在自己的离散生成任务里可以直接迁移；
5. **哨兵文件 STOP、分批 gather + Semaphore、STOP 前后检查点** 这些小工程手段，成本低、收益高。

必须做但还没做的功课：

- 给公式契约加版本与 hash、给配置去重、给关键路径加测试；
- 修数据管线的重复键丢数据与流动性前视；
- 修交易确认、记账、对账与热钱包安全；
- 统一回测与实盘规则，降低奖励函数偏差。

如果只带走一句话：**这是一个很好的“自动写因子”教学原型，但要接真钱，先把第八篇和第十篇的清单逐项补齐。**

### 本系列目录

| # | 文章 | 主题 |
|---|------|------|
| 1 | [架构全景](01-architecture.md) | 研究端/实盘端怎么切、共享内核和 JSON 契约 |
| 2 | [数据管线](02-data-pipeline.md) | Birdeye、过滤、TimescaleDB、COPY 批写与三个暗坑 |
| 3 | [公式与虚拟机](03-formula-vocab-and-vm.md) | 18 token 词表、12 算子与 StackVM |
| 4 | [因子工程](04-factors.md) | 6 个主特征、面板张量、归一化与时间轴陷阱 |
| 5 | [模型结构](05-model.md) | LoopedTransformer、MTPHead、LoRD 与参数账本 |
| 6 | [训练与奖励](06-training-and-backtest.md) | REINFORCE、`MemeBacktest` 与奖励偏差 |
| 7 | [实盘循环](07-strategy-runner.md) | 扫描、持仓状态机、moonbag、STOP 与风控 |
| 8 | [执行与安全](08-execution-and-security.md) | Jupiter、签名确认与安全审计 |
| 9 | [研究脚本](09-research-scripts.md) | `times.py` 掩码与 `lord/experiment.py` |
| 10 | 模式与体检 | 六个模式、体检表、最小测试集、上线检查清单 |

回到源码阅读索引：[源码阅读](../index.md) · 源码阅读规范：[README](../README.md) · 数据来源：[imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT)
