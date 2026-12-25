# AlphaGPT 源码阅读（七）：实盘循环——扫描、持仓状态机与风控的边界

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（7/10）。
> 说明：`StrategyRunner` 依赖 PostgreSQL、Solana RPC、Jupiter API 与已训练的 `best_meme_strategy.json`，本文静态阅读；未连接钱包，未发起交易。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：值班店长](#生活比喻值班店长)
- [主循环](#主循环)
- [优秀代码：哨兵文件式协作取消](#优秀代码哨兵文件式协作取消)
- [持仓监控：优先级规则与 moonbag](#持仓监控优先级规则与-moonbag)
- [优秀代码：优先级规则的早退写法](#优秀代码优先级规则的早退写法)
- [扫描与入场](#扫描与入场)
- [买入与卖出的状态账](#买入与卖出的状态账)
- [风控与组合管理](#风控与组合管理)
- [训练与实盘的六个不一致](#训练与实盘的六个不一致)
- [骨架代码：更快、更稳的循环](#骨架代码更快更稳的循环)
- [本篇小结](#本篇小结)

## 一句话概括

`strategy_manager/runner.py` 是一个单进程 `asyncio` 循环：每轮重建特征 → 监控已有持仓（止损/首次止盈/moonbag/移动止盈/AI 信号五类退出规则）→ 在仓位未满时扫描最新信号排名 → 通过 `RiskEngine` 检查后调用 `SolanaTrader` 买入。状态由一个 JSON 文件（`portfolio_state.json`）持久化，人工急停通过一个哨兵文件（`STOP_SIGNAL`）触发。

整个策略层约 439 行（含配置、组合、风控），没有测试，也没有数据库事务；它更像一个“能跑起来的原型”，读它时要同时看“哪里写得巧”和“哪里会在真金白银面前出问题”。

## 生活比喻：值班店长

把 `StrategyRunner` 想成一家 24 小时营业的小店店长：

- **每 15 分钟补一次货**（`pipeline_sync_daily`），保证货架（特征张量）是最新的；
- **每分钟巡一次场**（`run_loop` 每 60 秒一轮，实际每轮先花时间重建特征）；
- **先看已经在手的货**（`monitor_positions`）：亏到 -5% 直接清仓；涨到 +10% 先卖一半、剩下一半标记为“让利润奔跑”（`is_moonbag`）；涨过 +5% 后从最高点回撤 3% 就全部清掉；如果还没变成 moonbag 且 AI 信号掉到 0.45 以下也清掉；
- **只有店里还有空位（< 3 个持仓）才去拉新货**（`scan_for_entries`）：按最新信号分数从高到低看，分数低于 0.85 的直接停；没买过的、通过了“流动性 + 能不能卖出”验货的才下单；
- **墙上有一个红色急停按钮**（`STOP_SIGNAL` 文件）：只要它出现，店长在下一个检查点就会停工并退出循环。

## 主循环

```mermaid
flowchart TB
    START["run_loop() 进入 while True"] --> STOP1{"STOP_SIGNAL 文件存在?"}
    STOP1 -->|"是"| EXIT["写 STOPPED，跳出循环"]
    STOP1 -->|"否"| SYNC{"距上次同步 > 900 秒?"}
    SYNC -->|"是"| PIPE["await data_mgr.pipeline_sync_daily()"]
    SYNC -->|"否"| LOAD
    PIPE --> LOAD["loader.load_data(limit_tokens=300)<br/>（同步阻塞事件循环）"]
    LOAD --> MAP["_build_token_mapping()"]
    MAP --> STOP2{"STOP?"}
    STOP2 -->|"是"| EXIT
    STOP2 -->|"否"| MON["await monitor_positions()"]
    MON --> STOP3{"STOP?"}
    STOP3 -->|"是"| EXIT
    STOP3 -->|"否"| CAP{"持仓数 < MAX_OPEN_POSITIONS (3)?"}
    CAP -->|"是"| SCAN["await scan_for_entries()"]
    CAP -->|"否"| SLEEP
    SCAN --> SLEEP["sleep max(10, 60 - elapsed)"]
    SLEEP --> STOP1
    START -.->|"任一轮异常"| ERR["logger.exception + sleep(30)"]
    ERR --> STOP1
```

对应代码（`strategy_manager/runner.py:45-83`）：

```python
async def run_loop(self):
    logger.info(">_< | Strategy Runner Started (Live Mode)")

    while True:
        try:
            if self._handle_stop_signal():
                break

            loop_start = time.time()

            if time.time() - self.last_scan_time > 900: # 15 min
                logger.info("o.O | Syncing Data Pipeline...")
                await self.data_mgr.pipeline_sync_daily()
                self.last_scan_time = time.time()

            self.loader.load_data(limit_tokens=300)
            await self._build_token_mapping()

            if self._handle_stop_signal():
                break

            await self.monitor_positions()

            if self._handle_stop_signal():
                break

            if self.portfolio.get_open_count() < StrategyConfig.MAX_OPEN_POSITIONS:
                await self.scan_for_entries()
            else:
                logger.info("=-= | Max positions reached. Scanning skipped.")

            elapsed = time.time() - loop_start
            sleep_time = max(10, 60 - elapsed)
            logger.info(f"Cycle finished in {elapsed:.2f}s. Sleeping {sleep_time:.2f}s...")
            await asyncio.sleep(sleep_time)

        except Exception as e:
            logger.exception(f"Global Loop Error: {e}")
            await asyncio.sleep(30)
```

值得肯定的设计：

- **单轮兜底**：`try/except` 包住整轮，单次 RPC/Jupiter 异常不会让进程死掉；记录 exception 后睡 30 秒重试；
- **周期与耗时解耦**：`sleep_time = max(10, 60 - elapsed)`，一轮耗时 20 秒就只睡 40 秒，尽量维持 60 秒节奏；
- **先监控、后开仓**：同轮内先处理已有持仓的退出，再考虑新开仓，避免刚开的仓在下一轮才被监控；
- **多处 STOP 检查**：在同步、重建特征、扫描等耗时步骤前后插入检查点，急停响应更及时。

需要注意的工程问题：

- `self.loader.load_data(limit_tokens=300)` 是**同步**调用（SQLAlchemy + pandas pivot + PyTorch 张量构造），会阻塞整个 asyncio 事件循环数秒甚至更久（第四篇估算 300 token 约 170 MB 张量，还有 DataFrame pivot 峰值）；期间无法处理其他协程（虽然这里只有一个主循环，但 WebSocket/RPC 的 keepalive 回调也会被延迟）；
- `pipeline_sync_daily` 名字叫 daily，实际每 900 秒（15 分钟）触发一次；名字有误导性；
- 如果一次循环耗时超过 50 秒，`sleep_time` 取最小值 10 秒，节奏会变慢；
- `loop_start` 计算的是整轮（含 15 分钟同步），一旦同步耗时，下一轮的“60 秒节奏”就名存实亡；
- 主循环没有 `asyncio.CancelledError` 专门处理，外部取消时依赖 `KeyboardInterrupt` / `finally` 里的 `shutdown`。

## 优秀代码：哨兵文件式协作取消

### 源码

```python
# strategy_manager/runner.py:85-104
def _stop_requested(self):
    if not os.path.exists(self.stop_signal_path):
        return False
    try:
        with open(self.stop_signal_path, "r") as f:
            signal = f.read().strip().upper()
    except OSError:
        return True
    return signal in {"", "STOP", "STOPPED"}

def _handle_stop_signal(self):
    if not self._stop_requested():
        return False
    logger.warning(f"STOP signal received from {self.stop_signal_path}. Trading loop will stop.")
    try:
        with open(self.stop_signal_path, "w") as f:
            f.write("STOPPED")
    except OSError as e:
        logger.warning(f"Failed to mark stop signal as consumed: {e}")
    return True
```

Dashboard 的“EMERGENCY STOP”按钮就是写入这个文件（`dashboard/app.py:45-48`）：

```python
if st.button("EMERGENCY STOP", type="primary"):
    with open("STOP_SIGNAL", "w") as f:
        f.write("STOP")
    st.error("STOP SIGNAL SENT, Process will terminate on next cycle.")
```

### 好在哪

- **进程间解耦**：一个 Streamlit 进程（或运维手动 `echo STOP > STOP_SIGNAL`）要停掉交易进程，不需要进程内共享变量、不需要 IPC，只靠一个文件路径（可用 `STOP_SIGNAL_PATH` 环境变量配置，默认 `STOP_SIGNAL`，见 `runner.py:28`）；
- **多点检查**：`run_loop`、`scan_for_entries`、`_execute_buy`、`_execute_sell` 都在关键步骤前调用，不会等到下一整轮才生效；
- **失败安全**：文件存在但读取出错（`OSError`）时返回 `True`，宁可停也不误交易；空文件、`STOP`、`STOPPED` 都视为停止；
- **写回 `STOPPED` 留痕**：停止后文件内容变成 `STOPPED`，方便事后确认“停服信号确实被消费了”（看板/监控可读）。

### 模式

**Sentinel File / Cooperative Cancellation（哨兵文件协作式取消）**：用一个共享文件系统里的特殊文件表达“请求停止”，工作循环在各个检查点轮询它。优点是不依赖语言/进程/网络，易由运维和 UI 触发；缺点是轮询间隔、文件残留、权限问题都要自己处理。

### 局限

1. **文件会残留**：`_stop_requested` 把 `STOPPED` 也当停止信号；一旦触发过，除非人工删文件，否则下次重启也会立刻停止（如果希望“重启即恢复”，应在启动时检查或改用带时间戳/一次性信号）；
2. **检查粒度不够细**：`scan_for_entries` 里已经在执行 `await risk.check_safety(...)` 的过程中无法中断；`_execute_buy` 拿到签名后也不会中途撤回（实际上链上交易发出后本来就无法撤回，只能等确认）；
3. **没有确认回执**：写文件的人（dashboard）不知道交易进程是否真的停了，只能靠 `STOPPED` 内容间接判断；
4. **文件路径依赖当前工作目录**：默认 `STOP_SIGNAL` 是相对路径，如果 dashboard 和 runner 的启动目录不同，按钮写到了别处，runner 看不到。

### 骨架代码

```python
from pathlib import Path

class StopSignal:
    def __init__(self, path: str | Path, done_token: str = "STOPPED"):
        self.path = Path(path)
        self.done_token = done_token

    def check(self) -> bool:
        if not self.path.exists():
            return False
        try:
            text = self.path.read_text().strip().upper()
        except OSError:
            return True                      # 读不了就当停止，fail-safe
        return text in {"", "STOP", self.done_token}

    def consume(self) -> bool:
        if not self.check():
            return False
        self.path.write_text(self.done_token)
        return True
```

更完整的实现可以记录触发时间戳（`STOPPED 2026-06-12T10:00:00Z`），并在启动时检查“是否是历史遗留文件”，避免重启即停。

## 持仓监控：优先级规则与 moonbag

`monitor_positions`（`strategy_manager/runner.py:110-149`）：

```python
async def monitor_positions(self):
    if not self.portfolio.positions: return

    logger.info(f"o.O | Monitoring {len(self.portfolio.positions)} positions...")

    for token_addr, pos in list(self.portfolio.positions.items()):
        current_price = await self._fetch_live_price_sol(token_addr)
        if current_price <= 0:
            logger.warning(f"Could not fetch price for {pos.symbol}, skipping.")
            continue

        self.portfolio.update_price(token_addr, current_price)

        pnl_pct = (current_price - pos.entry_price) / pos.entry_price

        if pnl_pct <= StrategyConfig.STOP_LOSS_PCT:
            logger.warning(f"!!! | STOP LOSS: {pos.symbol} PnL: {pnl_pct:.2%}")
            await self._execute_sell(token_addr, 1.0, "StopLoss")
            continue

        if not pos.is_moonbag and pnl_pct >= StrategyConfig.TAKE_PROFIT_Target1:
            logger.success(f"😄 | MOONBAG TP: {pos.symbol} PnL: {pnl_pct:.2%}")
            await self._execute_sell(token_addr, StrategyConfig.TP_Target1_Ratio, "Moonbag")
            pos.is_moonbag = True
            self.portfolio.save_state()
            continue

        max_gain = (pos.highest_price - pos.entry_price) / pos.entry_price
        drawdown = (pos.highest_price - current_price) / pos.highest_price

        if max_gain > StrategyConfig.TRAILING_ACTIVATION and drawdown > StrategyConfig.TRAILING_DROP:
            logger.warning(f"😠 | TRAILING STOP: {pos.symbol} Max: {max_gain:.2%} DD: {drawdown:.2%}")
            await self._execute_sell(token_addr, 1.0, "TrailingStop")
            continue

        if not pos.is_moonbag:
            ai_score = await self._run_inference(token_addr)
            if ai_score != -1 and ai_score < StrategyConfig.SELL_THRESHOLD:
                logger.info(f"🤖 | AI EXIT: {pos.symbol} Score: {ai_score:.2f}")
                await self._execute_sell(token_addr, 1.0, "AI_Signal")
```

### 状态机

```mermaid
stateDiagram-v2
    [*] --> OPEN: 买入成功 add_position
    OPEN --> CLOSED: StopLoss  pnl ≤ -5%
    OPEN --> CLOSED: TrailingStop  max_gain > 5% 且回撤 > 3%
    OPEN --> MOONBAG: pnl ≥ +10% 卖出 50%
    MOONBAG --> CLOSED: TrailingStop  max_gain > 5% 且回撤 > 3%
    MOONBAG --> CLOSED: StopLoss 剩余仓位 pnl ≤ -5%
    OPEN --> CLOSED: AI_Signal 非 moonbag 且 score < 0.45
    CLOSED --> [*]
```

规则优先级（同一轮内按顺序判断，命中即 `continue`，不会一轮卖两次）：

| 优先级 | 条件 | 动作 | 代码位置 |
|-------:|------|------|---------|
| 1 | `pnl_pct <= -0.05` | 卖出 100%，原因 `StopLoss` | `runner.py:125-128` |
| 2 | 非 moonbag 且 `pnl_pct >= 0.10` | 卖出 50%，标记 `is_moonbag=True`；`continue`（本轮不再执行 AI 退出/移动止盈） | `runner.py:130-135` |
| 3 | `max_gain > 0.05` 且从最高点回撤 `> 0.03` | 卖出 100%（含剩余 moonbag），原因 `TrailingStop` | `runner.py:137-143` |
| 4 | 非 moonbag 且 AI 信号 `< 0.45`（且不是 `-1`） | 卖出 100%，原因 `AI_Signal` | `runner.py:145-149` |

配置在 `strategy_manager/config.py:1-10`：

```python
class StrategyConfig:
    MAX_OPEN_POSITIONS = 3
    ENTRY_AMOUNT_SOL = 2.0
    STOP_LOSS_PCT = -0.05
    TAKE_PROFIT_Target1 = 0.10
    TP_Target1_Ratio = 0.5
    TRAILING_ACTIVATION = 0.05
    TRAILING_DROP = 0.03
    BUY_THRESHOLD = 0.85
    SELL_THRESHOLD = 0.45
```

几个细节值得注意：

- **代码注释说“翻倍出本”，配置却是 +10% 卖一半**（`portfolio.py:16` 的 `is_moonbag` 注释“是否已经翻倍出本”，`TAKE_PROFIT_Target1 = 0.10`）。注释与行为不一致，读代码容易误判；
- moonbag 状态一旦置位，就会跳过“再次止盈”和“AI 退出”，只剩止损/移动止盈管理剩余仓位；也就是说，+10% 卖一半后，如果价格一路阴跌回入场价，AI 信号再差也不会主动卖（直到 -5% 止损或回撤触发移动止盈）；由于最高价已高于入场 5%，从最高点回撤 3% 通常会先触发移动止盈，所以实际影响取决于路径；
- `pnl_pct` 的分母是 `pos.entry_price`，如果入场价因某种原因算出 0（例如 `expected_out` 为 0 或 decimals 异常），这里会 `ZeroDivisionError`，被 `run_loop` 的全局 `except` 捕获后每 30 秒重试，导致整个循环卡在报错上；
- `self.portfolio.update_price(token_addr, current_price)` 每次都会写一次 `portfolio_state.json`（`portfolio.py:37-42`），N 个持仓一轮写 N 次文件；而且是在判断卖出之前写，若随后 `_execute_sell` 失败（比如 RPC 错误），最高价已经更新、状态已落盘，可能影响后续移动止盈判断（影响不算大，但状态变更不是原子的）；
- `_fetch_live_price_sol` 返回 `0.0` 时直接 `continue`，意味着**价格获取失败时连止损/移动止盈都不会检查**；如果价格源在暴跌时不可用，仓位会失去保护。

### `_fetch_live_price_sol` 怎么定价

```python
# strategy_manager/runner.py:283-304
async def _fetch_live_price_sol(self, token_addr):
    try:
        # 1. 获取精度
        decimals = await get_mint_decimals(token_addr, self.trader.rpc.client)
        amount_1_unit = 10 ** decimals

        # 2. 询价: 1 Token -> ? SOL
        quote = await self.trader.jup.get_quote(
            input_mint=token_addr,
            output_mint=self.trader.config.SOL_MINT,
            amount_integer=amount_1_unit
        )

        if quote:
            out_lamports = int(quote['outAmount'])
            price_sol = out_lamports / 1e9
            return price_sol

    except Exception as e:
        logger.warning(f"Price fetch failed for {token_addr}: {e}")

    return 0.0
```

- 用 `1 Token -> SOL` 的 Jupiter 报价当价格，单位是 SOL/Token；与组合里的 `entry_price`（也是 SOL/Token）一致；
- 每次调用都先 `get_mint_decimals`（内部 2 次 RPC 请求，见第八篇），再发一次 Jupiter 报价；持仓 3 个时一轮最多 3 次 decimals + 3 次 quote，全部串行 `await`；
- 报价用默认滑点（`ExecutionConfig.DEFAULT_SLIPPAGE_BPS = 200`，即 2%），得到的 `outAmount` 是考虑路由后的预估值，不是成交价；
- 小市值代币 1 Token 的报价金额可能非常小（精度截断/价格冲击），作为“当前价”有噪音。

## 优秀代码：优先级规则的早退写法

### 源码

见 `monitor_positions` 的四个 `if ... continue` 段（`runner.py:125-149`）。

### 好在哪

- **显式优先级**：止损 → 首次止盈 → 移动止盈 → AI 退出；前一条命中后 `continue`，不会同一轮对同一仓位先卖一半又触发 AI 清仓；
- **每个分支都有清晰日志**：`!!!`、`😄`、`😠`、`🤖` 前缀让日志一眼能看是哪种退出原因，方便事后统计；
- **AI 退出只对非 moonbag 生效**：用 `if not pos.is_moonbag` 显式表达“让利润奔跑”的意图，而不是靠阈值隐式实现；
- **使用 `list(self.portfolio.positions.items())` 复制迭代**：循环体内可能调用 `_execute_sell` → `close_position` → `del self.positions[token]`，复制一份列表避免迭代中改字典抛 `RuntimeError`。

### 模式

**Priority Rule Chain（优先级规则链）**：把交易退出条件写成有序规则列表，每条规则“条件 + 动作 + 原因”，命中即执行并短路。相比“给每种信号算一个分数再加权投票”，规则链更容易审计、回测和解释（“这笔为什么卖？因为触发 StopLoss”）。

### 局限

- 阈值硬编码在类属性，不能按币种/波动率自适应；
- 没有把“退出原因”写进 `portfolio_state.json` 或任何审计日志文件（只有 stdout 日志），事后无法可靠统计每种退出规则的贡献；
- 未做“最小卖出数量/滑点保护”，`_execute_sell` 直接按比例卖。

### 骨架代码

```python
from dataclasses import dataclass
from typing import Callable

@dataclass(frozen=True)
class ExitRule:
    name: str
    should_exit: Callable[[Position, float, float], bool]   # (pos, price, score)
    sell_ratio: float = 1.0

RULES = [
    ExitRule("StopLoss",     lambda p, px, s: pnl(p, px) <= -0.05),
    ExitRule("TakeProfit",   lambda p, px, s: not p.is_moonbag and pnl(p, px) >= 0.10, 0.5),
    ExitRule("TrailingStop", lambda p, px, s: max_gain(p, px) > 0.05
                                          and drawdown(p, px) > 0.03),
    ExitRule("AIExit",       lambda p, px, s: not p.is_moonbag and 0 <= s < 0.45),
]

def decide_exit(pos: Position, price: float, score: float) -> ExitRule | None:
    for rule in RULES:
        if rule.should_exit(pos, price, score):
            return rule
    return None
```

## 扫描与入场

`scan_for_entries`（`runner.py:151-195`）的流程：

```python
async def scan_for_entries(self):
    if self._handle_stop_signal():
        return

    raw_signals = self.vm.execute(self.formula, self.loader.feat_tensor)
    if raw_signals is None: return

    latest_signals = raw_signals[:, -1]
    scores = torch.sigmoid(latest_signals).cpu().numpy()

    sorted_indices = scores.argsort()[::-1]
    idx_to_addr = {v: k for k, v in self.token_map.items()}

    for idx in sorted_indices:
        score = float(scores[idx])
        if score < StrategyConfig.BUY_THRESHOLD:
            break

        token_addr = idx_to_addr.get(idx)
        if not token_addr: continue
        if token_addr in self.portfolio.positions: continue

        liq_usd = self.loader.raw_data_cache['liquidity'][idx, -1].item()
        logger.info(f"🔍 | Inspecting {token_addr} | Score: {score:.2f} | Liq: ${liq_usd:.0f}")

        is_safe = await self.risk.check_safety(token_addr, liq_usd)
        if is_safe:
            if self._handle_stop_signal():
                return
            await self._execute_buy(token_addr, score)

            if self.portfolio.get_open_count() >= StrategyConfig.MAX_OPEN_POSITIONS:
                break
```

要点：

1. **整面板一次执行**：`vm.execute(formula, feat_tensor)` 返回 `[tokens, time]`，只取最后一列 `[:, -1]` 作为最新信号，再 `sigmoid` 到 `[0, 1]`；
2. **降序遍历 `argsort()[::-1]`**：因为分数从高到低，一旦 `score < 0.85` 就可以 `break`，后面更低的不必再看；
3. **跳过已持仓**：同一 token 不重复开仓；
4. **流动性取 `raw_data_cache['liquidity'][idx, -1]`**：即特征缓存里最新一根 K 线的流动性（受第二篇“历史回填”影响，这里的“最新”是相对可靠的快照，因为只有最后一根恰好是当前快照）；
5. **风控在买入前**：`RiskEngine.check_safety` 异步检查流动性 + 卖出报价；
6. **买入后检查仓位上限**：如果已经满 3 个就停止继续扫描。

细节问题：

- 签名 `_execute_buy(self, token_addr, score)` 的 `score` 参数在函数体里**没有被使用**（没有记录入场信号分）；
- `scores.argsort()[::-1]` 是升序排序后反转，同分时的顺序是稳定的反向；没有随机化/分散，容易在多个高分 token 中总是偏向排序靠前的；
- `raw_data_cache['liquidity'][idx, -1]` 的 `idx` 是特征张量的 token 下标，与 `token_map` 一致吗？`token_map` 在 `_build_token_mapping` 里由 `enumerate(self.loader.addresses)` 构建，`load_data` 里 `addresses` 是 SQL `SELECT address FROM tokens LIMIT 300` 的顺序，`pivot.reindex(columns=self.addresses)` 保证列顺序与 `addresses` 一致，所以下标一致；但 SQL 没有 `ORDER BY`，每次 `load_data` 重新查询时若表顺序变化（如 vacuum/更新），下标映射可能变，`token_map` 每轮重建，所以同一条公式对新旧 token 的分数语义不会错位，只是 token 集合/顺序不稳定；
- `await risk.check_safety` 对每个候选串行执行，如果前面有多个可买但余额不足，会逐个去询价，浪费请求；
- `scores` 来自 `raw_signals[:, -1]`，`feat_tensor` 是在 `run_loop` 里**本轮刚重建**的，所以用的是当前最新数据（但注意 `pipeline_sync` 只每 15 分钟一次，DB 里的数据本身可能延迟）。

## 买入与卖出的状态账

### `_execute_buy`

```python
# strategy_manager/runner.py:197-242（节选）
async def _execute_buy(self, token_addr, score):
    if self._handle_stop_signal():
        ...
        return

    balance = await self.trader.rpc.get_balance()
    amount_sol = self.risk.calculate_position_size(balance)

    if amount_sol <= 0:
        logger.warning("Insufficient balance for new entry.")
        return

    logger.info(f"🎉 | EXECUTING BUY: {token_addr} | Amt: {amount_sol} SOL")

    amount_lamports = int(amount_sol * 1e9)
    quote = await self.trader.jup.get_quote(
        input_mint=self.trader.config.SOL_MINT,
        output_mint=token_addr,
        amount_integer=amount_lamports
    )

    if not quote:
        logger.error("Failed to get quote for buy.")
        return

    tx_signature = await self.trader.buy(token_addr, amount_sol)

    if tx_signature: # Assuming buy returns Sig or True
        expected_out = int(quote['outAmount'])
        decimals = await get_mint_decimals(token_addr, self.trader.rpc.client)
        token_amount_ui = expected_out / (10 ** decimals)
        entry_price_sol = amount_sol / token_amount_ui if token_amount_ui > 0 else 0

        self.portfolio.add_position(
            token=token_addr,
            symbol=f"Meme_{token_addr[:4]}", # 暂时用简写，后续可查 Metadata
            price=entry_price_sol,
            amount=token_amount_ui,
            cost_sol=amount_sol
        )
        logger.success(f"+ | Position Added: {token_amount_ui:.2f} units @ {entry_price_sol:.6f} SOL")
```

流程拆开看：

1. `risk.calculate_position_size(balance)`：余额 ≥ `ENTRY_AMOUNT_SOL + 0.1`（2.1 SOL）就固定买 2 SOL，否则返回 0；
2. `quote = trader.jup.get_quote(SOL → token, 2 SOL 的 lamports)`：注意这里**没有传 `slippage_bps`**，用的是默认 200 bps；
3. `await trader.buy(token_addr, amount_sol)`：`SolanaTrader.buy` 内部会**再次**查余额（要求 ≥ 2.02 SOL）、**再次**取报价（这次显式传 `slippage_bps=500`，即 5%）、拿 swap 交易、签名、发送并确认；
4. 买入成功后，用**第一次报价**的 `outAmount` 估算得到多少 token（`expected_out / 10**decimals`），据此计算入场价 `entry_price_sol = 2.0 / token_amount_ui`，写入 `PortfolioManager`。

这里有几个值得推敲的点：

- **两次报价、两个滑点**：第一次用于计算“预计到手”和入场价（200 bps），第二次真正成交（500 bps）；两个报价之间市场可能变动，`expected_out` 与实际到账数量不一致是常态；用估算值记账会导致 `entry_price` 和 `amount_held` 都不是真实成交值；
- **实际成交数量**应该以链上成交后钱包余额变化（或解析交易日志）为准；当前实现把 `tx_signature` 是否非空当成成功，而 `send_and_confirm` 的确认问题在第八篇详述；
- **symbol 是 `Meme_{address 前 4 位}`**：看板上展示的是截断后的假名，不是真实代币符号（注释里写了“暂时用简写，后续可查 Metadata”）；
- `tx_signature` 为 truthy 但实际 tx 失败（链上 reverted/未确认）时，组合里会留下一个不存在的持仓，之后卖出会查链上余额为 0 并返回 False，卡在持仓列表里直到人工处理——没有对账机制；
- 如果 `token_amount_ui == 0`，入场价设为 0，随后 `monitor_positions` 计算 `pnl_pct = (price - 0) / 0` 会抛 `ZeroDivisionError`，整个循环每 30 秒重试失败一次，见前述。

### `_execute_sell`

```python
# strategy_manager/runner.py:244-264
async def _execute_sell(self, token_addr, ratio, reason):
    if self._handle_stop_signal():
        logger.warning("Sell skipped because STOP signal is active.")
        return

    pos = self.portfolio.positions.get(token_addr)
    if not pos: return

    logger.info(f"- | EXECUTING SELL: {token_addr} | Ratio: {ratio:.0%} | Reason: {reason}")

    success = await self.trader.sell(token_addr, percentage=ratio)

    if success:
        new_amount = pos.amount_held * (1.0 - ratio)

        if ratio > 0.98 or new_amount * pos.entry_price < 0.001:
            self.portfolio.close_position(token_addr)
        else:
            self.portfolio.update_holding(token_addr, new_amount)

        logger.success(f"o.O | Trade Completed: {reason}")
```

- `SolanaTrader.sell` 会**按链上实际余额**（`get_token_accounts_by_owner_json_parsed` 汇总所有该 mint 的 token account）乘以 `percentage` 来卖，而不是按组合里记录的 `pos.amount_held`——这是好的容错设计：就算记账数量有偏差，卖出仍以链上真实余额为准；
- 但本地状态 `amount_held` 的更新是按记录值乘 `(1 - ratio)`，如果链上实际卖出数量和记录不一致，`pos.amount_held` 会越来越偏；`ratio > 0.98` 或剩余价值小于 0.001 SOL 时直接删掉持仓；
- 没有把卖出原因/成交价/已实现盈亏写入状态，看板上的 PnL 只用入场价和最高价估算（见下一节）。

## 风控与组合管理

### RiskEngine

```python
# strategy_manager/risk.py:5-39
class RiskEngine:
    def __init__(self):
        self.config = StrategyConfig()
        self.jup = JupiterAggregator()

    async def check_safety(self, token_address, liquidity_usd):
        if liquidity_usd < 5000:
            logger.warning(f"[x] Risk: Liquidity too low (${liquidity_usd})")
            return False

        try:
            quote = await self.jup.get_quote(
                input_mint=token_address,
                output_mint="So11111111111111111111111111111111111111112",
                amount_integer=1000000,
                slippage_bps=1000
            )
            if not quote:
                logger.warning(f"[x] Risk: Cannot verify sell path (Honeypot?)")
                return False
        except Exception:
            return False

        return True

    def calculate_position_size(self, wallet_balance_sol):
        size = self.config.ENTRY_AMOUNT_SOL
        if wallet_balance_sol < size + 0.1:
            return 0.0
        return size

    async def close(self):
        await self.jup.close()
```

评价：

- **有独立风控模块**：把“能不能买”从“怎么买”里拆出来，未来扩充检查项（mint/freeze authority、持有人集中度、价格冲击、税率）有地方放；
- **卖出路径检查（卖出报价）**：用 `1,000,000` raw units 的 token→SOL quote 是否存在来模拟“能不能卖”，如果卖不出去（假币/蜜罐）通常返回 None 或异常 → 拒绝买入；思路方向正确；
- **仓位上限**：固定 2 SOL × 最多 3 个仓位 = 最大 6 SOL 敞口，没有再乘波动率或信号强度（`score` 没传进来）。

不足：

- 流动性阈值 5000 与训练/回测的 500,000、管线的 500,000 不一致（第六篇）；
- `amount_integer=1000000` 假定所有 token 都是 6 位小数；虽然大多数 Solana meme 币是 6 位，但 decimals 应通过 `get_mint_decimals` 获取，否则 9 位 decimals 的 token 报价金额会差 1000 倍；
- 只检查 quote 是否存在，没有检查价格冲击/滑点（`slippage_bps=1000` 给了 10% 宽容度，但没验证 `priceImpactPct` 字段或最小输出）；
- 没有检查 Solana 特有的风险：mint authority 是否放弃、freeze authority、Token-2022 扩展、持有人集中度、流动性池锁定、rugpull 历史等；
- `except Exception: return False` 把 Jupiter 网络故障也当成“不安全”拒绝买入——保守但会错过正常机会，且没有错误日志区分；
- `calculate_position_size` 用 `balance < size + 0.1` 检查，没有预留交易手续费/优先费/租金，2.02 SOL 的门槛比这里更严一点（见 `SolanaTrader.buy` 的 `balance < amount_sol + 0.02`，但链上真实费用可能更高）。

### PortfolioManager

`strategy_manager/portfolio.py:7-72`：

```python
@dataclass
class Position:
    token_address: str
    symbol: str
    entry_price: float     # 入场价格 (USD 或 SOL)
    entry_time: float      # 入场时间戳
    amount_held: float     # 当前持仓数量 (Token Units)
    initial_cost_sol: float # 初始投入 SOL
    highest_price: float   # 以此计算回撤
    is_moonbag: bool = False # 是否已经翻倍出本，剩下的让利润奔跑

class PortfolioManager:
    def __init__(self, state_file="portfolio_state.json"):
        self.state_file = state_file
        self.positions: Dict[str, Position] = {}
        self.load_state()

    def save_state(self):
        data = {k: asdict(v) for k, v in self.positions.items()}
        with open(self.state_file, 'w') as f:
            json.dump(data, f, indent=2)
```

- 用 dataclass + `asdict` + JSON 持久化，字段清晰，`load_state` 用 `Position(**v)` 反序列化；
- 不足：`save_state` 直接覆盖写（非原子），进程崩溃/并发写入可能留下半截 JSON；`load_state` 只处理 `FileNotFoundError`，文件损坏会直接抛异常；没有记录已实现盈亏、手续费、卖出记录；`update_price` 只要被调用就写盘（性能与闪存磨损问题）。

## 训练与实盘的六个不一致

| # | 项目 | 训练/回测 | 实盘 | 后果 |
|---|------|-----------|------|------|
| 1 | Token 数量 | `load_data()` 默认 `limit_tokens=500` | `load_data(limit_tokens=300)` | 特征归一化、流动性中位数等统计量不同；公式是在更大的池子上打分训练的 |
| 2 | Token 顺序 | 无 `ORDER BY` 的 `LIMIT 500` | 无 `ORDER BY` 的 `LIMIT 300` | 池子/顺序可能随表变化；`token_map` 每轮重建，副作用有限但不可复现 |
| 3 | 退出规则 | 信号 `≤ 0.85` 就平仓 | AI 退出阈值 `< 0.45`，另有止损 +10% 止盈 + 移动止盈 | 回测学到的持有时段与实盘不同 |
| 4 | 手续费/滑点 | 基础 0.6% + 冲击（≤5%） | Jupiter 报价 500 bps（5%）+ 真实 gas/优先费 | 实盘成本可能高于/低于回测 |
| 5 | 最小流动性/规模 | 500,000 USD、固定 1000 USD | Risk 5000 USD、固定 2 SOL | 实盘会买回测认为“不可交易”的低流动性币 |
| 6 | 信号时机 | 基于历史窗口全量归一化特征 | 每轮重建特征重新归一化 | 同一根 K 线的信号可能与训练时不同；`_run_inference` 用最新窗口重算，前视消除但仍存在分布差异 |

另外，实盘每 60 秒一轮、每 15 分钟同步一次数据管线，而训练用的 1 分钟 K 线在管线修复前可能根本不会更新（第二篇的 COPY 问题），所以“训练时见过的最近数据”和“实盘当前特征”可能相差数小时甚至数天。

## 骨架代码：更快、更稳的循环

一个改进版本的循环骨架，重点解决阻塞、价格获取失败时的风控、状态原子写入与异常分类：

```python
import asyncio
import json
import os
from pathlib import Path

async def run_loop(self):
    while True:
        try:
            if self.stop.consume():
                break
            cycle_start = asyncio.get_running_loop().time()

            if time.time() - self.last_sync > 900:
                await self.data_mgr.pipeline_sync_daily()
                self.last_sync = time.time()

            # 1) 重计算放到线程里，避免阻塞事件循环
            await asyncio.to_thread(self.loader.load_data, limit_tokens=300)
            await self._build_token_mapping()

            # 2) 价格并行获取；拿不到价格的仓位进入“保护模式”（只允许风控退出）
            await self.monitor_positions(parallel=True, fail_closed=True)

            if self.stop.consume():
                break
            if self.portfolio.get_open_count() < self.max_positions:
                await self.scan_for_entries()

            elapsed = asyncio.get_running_loop().time() - cycle_start
            await asyncio.sleep(max(10.0, 60.0 - elapsed))
        except asyncio.CancelledError:
            raise
        except Exception:
            logger.exception("cycle failed")
            await asyncio.sleep(30)
```

状态保存改成原子写：

```python
def save_state_atomic(path: str | Path, positions: dict) -> None:
    path = Path(path)
    tmp = path.with_suffix(path.suffix + ".tmp")
    with open(tmp, "w") as f:
        json.dump(positions, f, indent=2)
        f.flush()
        os.fsync(f.fileno())
    os.replace(tmp, path)          # 同目录下原子替换
```

## 本篇小结

- `StrategyRunner.run_loop` 每约 60 秒一轮：STOP 检查 → 每 15 分钟同步管线 → 同步重建特征（300 token）→ 监控持仓 → 未满 3 仓则扫描入场 → 休眠；单轮异常捕获后睡 30 秒。
- **好代码**：`STOP_SIGNAL` 哨兵文件实现跨进程协作取消（读失败也停、消费后写 `STOPPED`）；`monitor_positions` 的 `if ... continue` 优先级规则链（止损 → +10% 卖半仓 moonbag → 移动止盈 → AI 退出 < 0.45）；复制 `positions.items()` 安全迭代；卖出以链上实际余额为准。
- **状态机**：`OPEN`，触发止损/移动止盈/AI 退出 → `CLOSED`；涨 10% 卖半仓 → `MOONBAG`（不再受 AI 退出影响，只剩止损和移动止盈）。
- **问题**：同步 `load_data` 阻塞事件循环；价格获取失败时跳过止损检查；`expected_out` 是第一次报价的估算值（和实际 500 bps 成交不同）；入场价可能为 0 导致除零死循环；两次报价/两个滑点参数；组合 JSON 非原子写且每次更新价格都写盘；`symbol` 是地址前缀假名；风控门槛和训练不一致、缺 mint/freeze/持有人检查；没有对账、已实现盈亏和退出原因记录。
- 训练/实盘在 token 池、退出规则、成本、流动性门槛、特征重建方式上共有六处不一致（上表），实盘前应先统一或至少记录差异。

下一篇下钻到链上执行与安全：[（八）交易执行那一厘米——Jupiter、签名确认与安全审计](08-execution-and-security.md)。
