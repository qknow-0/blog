# AlphaGPT 源码阅读（六）：让模型写赚钱公式——REINFORCE 与奖励函数

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（6/10）。
> 说明：训练依赖 PyTorch、PostgreSQL 与完整 OHLCV 数据，本文未实际运行训练。合法性概率与玩具回测用等价的纯 Python 逻辑复算，结果在文中标明。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：厨师学校的盲考](#生活比喻厨师学校的盲考)
- [训练闭环](#训练闭环)
- [采样与策略梯度](#采样与策略梯度)
- [优秀代码：批量归一化 advantage 的 REINFORCE](#优秀代码批量归一化-advantage-的-reinforce)
- [奖励从哪来：MemeBacktest](#奖励从哪来memebacktest)
- [优秀代码：向量化回测评分](#优秀代码向量化回测评分)
- [把公式翻译成规则](#把公式翻译成规则)
- [奖励函数的六个偏差](#奖励函数的六个偏差)
- [算得过来吗：一次训练的成本估算](#算得过来吗一次训练的成本估算)
- [骨架代码：可复现的训练循环](#骨架代码可复现的训练循环)
- [本篇小结](#本篇小结)

## 一句话概括

训练循环（`model_core/engine.py`）是一个标准的 **REINFORCE** 变体：模型对每个 batch 自回归采样 12 个 token 的公式 → `StackVM` 在特征面板上解释 → `MemeBacktest` 给每个公式一个 fitness 分数 → 用 batch 内归一化的分数作为 advantage → 最大化高奖励公式的 log 概率 → AdamW 更新 → LoRD 正则步进。

奖励函数完全由 `MemeBacktest.evaluate` 定义（`model_core/backtest.py:9-29`）：这是一个向量化的小型回测器，包含信号阈值、流动性过滤、滑点、换手成本、大回撤惩罚和活跃度门槛。它决定了模型会学出什么行为——所以这一篇一半讲训练，一半讲“分数是怎么算出来的”。

## 生活比喻：厨师学校的盲考

- 学生（`AlphaGPT`）每轮写 8192 份菜谱（公式），不看答案；
- 测试厨房（`StackVM` + `MemeBacktest`）按菜谱做出来，给每份打分（fitness）；
- 老师不告诉学生“盐放多了”还是“火候不够”，只告诉全班平均分和每份菜谱相对平均分高多少（batch-normalized advantage）；
- 高于平均的菜谱，下次写得更多的概率变大；低于平均的，概率变小；
- 厨房有一把很硬的尺子：如果菜谱根本做不出来（公式非法），直接扣 5 分；如果做出来但 500 个摊位里没有一个愿意按它交易（不活跃），直接扣 10 分——**做不出来反而比做出来但没交易得分高**，这是下一节要说的奖励偏差。

## 训练闭环

```mermaid
flowchart TB
    A["AlphaGPT<br/>batch = 8192"] -->|"自回归采样 12 步<br/>Categorical(logits)"| B["formulas<br/>8192 × 12 token"]
    B --> C["StackVM.execute<br/>对每个公式作用于 feat_tensor<br/>[tokens, 6, time]"]
    C -->|"None（非法公式）"| R1["reward = -5"]
    C -->|"res.std() < 1e-4"| R2["reward = -2"]
    C -->|"合法且非常数"| D["MemeBacktest.evaluate<br/>[tokens, time] → fitness"]
    D --> R3["reward = median(score)"]
    R1 --> ADV["adv = (r - mean(r)) / (std(r) + 1e-5)"]
    R2 --> ADV
    R3 --> ADV
    ADV --> LOSS["loss = -mean( Σ_t logπ(a_t | a_<t) · adv )"]
    LOSS --> OPT["AdamW.step()"]
    OPT --> LORD["LoRD.step()<br/>（仅 use_lord=True）"]
    LORD --> A
```

主循环在 `model_core/engine.py:59-153`：

```python
# model_core/engine.py:67-83（采样）
for step in pbar:
    bs = ModelConfig.BATCH_SIZE
    inp = torch.zeros((bs, 1), dtype=torch.long, device=ModelConfig.DEVICE)

    log_probs = []
    tokens_list = []

    for _ in range(ModelConfig.MAX_FORMULA_LEN):
        logits, _, _ = self.model(inp)
        dist = Categorical(logits=logits)
        action = dist.sample()

        log_probs.append(dist.log_prob(action))
        tokens_list.append(action)
        inp = torch.cat([inp, action.unsqueeze(1)], dim=1)

    seqs = torch.stack(tokens_list, dim=1)
```

```python
# model_core/engine.py:85-125（评分、优势、更新）
rewards = torch.zeros(bs, device=ModelConfig.DEVICE)

for i in range(bs):
    formula = seqs[i].tolist()

    res = self.vm.execute(formula, self.loader.feat_tensor)

    if res is None:
        rewards[i] = -5.0
        continue

    if res.std() < 1e-4:
        rewards[i] = -2.0
        continue

    score, ret_val = self.bt.evaluate(res, self.loader.raw_data_cache, self.loader.target_ret)
    rewards[i] = score

    if score.item() > self.best_score:
        self.best_score = score.item()
        self.best_formula = formula
        tqdm.write(f"[!] New King: Score {score:.2f} | Ret {ret_val:.2%} | Formula {formula}")

# Normalize rewards
adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)

loss = 0
for t in range(len(log_probs)):
    loss += -log_probs[t] * adv

loss = loss.mean()

# Gradient step
self.opt.zero_grad()
loss.backward()
self.opt.step()

# Apply Low-Rank Decay regularization
if self.use_lord:
    self.lord_opt.step()
```

## 采样与策略梯度

### 策略是什么

策略 `π_θ` 是 `AlphaGPT` 在每一步给出的 18 类 token 分布。给定前文 `a_<t`，模型输出 logits，经 `Categorical` 采样 `a_t`。整条 12 token 公式的概率是各步条件概率的乘积：

```text
π_θ(formula) = Π_{t=1..12} π_θ(a_t | a_<t)
```

`log_probs[t]` 是每一步的 `log π_θ(a_t | a_<t)`，保留在计算图中；`loss.backward()` 会沿 12 步的图回传。

### 目标函数

REINFORCE 的梯度估计：

```text
∇J(θ) ≈ E_{formula ~ π_θ}[ Σ_t ∇ log π_θ(a_t | a_<t) · A(formula) ]
```

代码里的 loss 是这个目标的负值：

```python
loss = -mean_batch( Σ_t log_probs[t] * adv[batch] )
```

其中 `adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)`。用 batch 均值作为 baseline、再除以 batch 标准差做尺度归一化，是一种常见且有效的降方差技巧（POMO、GRPO 之类的“组相对优势”思路的简化版）：它不改变最优策略（减一个与动作无关的常数不改变期望梯度），但能稳定梯度尺度。

### 和“标准 PPO/GRPO”的差别

| 特性 | AlphaGPT `engine.py` | 典型 PPO / GRPO |
|------|---------------------|-----------------|
| 目标 | 原始 REINFORCE + batch 归一化 | clipped ratio / KL 约束 |
| Baseline | batch 内均值，无学习值函数 | value head 或 group baseline |
| 参考模型 KL | 无 | 有（KL penalty 或参考模型） |
| 熵正则 | 无 | 通常有 entropy bonus |
| 单次更新 | 采样一次、更新一次 | 同一批数据多 epoch、多 minibatch |
| 稀疏性 | 12 token 公式，奖励在整条序列末端 | token 级/奖励模型 |

模型里虽然定义了 `head_critic` 并返回 `value`，但训练循环用 `_` 丢弃，`value` 没有参与 loss，所以它不是 actor-critic，只是“带了没用到的 value head 的 REINFORCE”。

### 采样细节

- 起始输入是 `torch.zeros((bs, 1), dtype=torch.long)`，即 token `0`（`RET`）充当 BOS；
- 每步调用 `self.model(inp)` 时没有传 `eval()`/`train()` 切换；模型里 `dropout=0.1` 在采样时处于训练模式（默认），带来随机性；
- 没有动作掩码、没有温度、没有 top-k/top-p；所有 18 个 token 都有概率被选中；
- `Categorical(logits=logits)` 在 logits 未做数值稳定处理时由 PyTorch 内部用 log_softmax 实现；
- 没有设置随机种子，同一份数据两次训练轨迹不可复现。

## 优秀代码：批量归一化 advantage 的 REINFORCE

### 源码

```python
# model_core/engine.py:108-124
# Normalize rewards
adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)

loss = 0
for t in range(len(log_probs)):
    loss += -log_probs[t] * adv

loss = loss.mean()

# Gradient step
self.opt.zero_grad()
loss.backward()
self.opt.step()

# Apply Low-Rank Decay regularization
if self.use_lord:
    self.lord_opt.step()
```

### 好在哪

- **极简却完整的策略梯度**：采样（rollout）→ 打分（reward）→ 归一化优势（advantage）→ 对数概率加权（policy loss）→ 反向传播 → 正则步进，六步齐全；
- **batch 归一化代替额外 value network**：对 9 万参数的小模型来说，省掉一个 critic 及它的训练损失，代码量少、行为直观；`+ 1e-5` 防止全同奖励时除以 0；
- **梯度的符号正确**：`adv > 0` 时 loss 项为负，最小化 loss 等价于增大 `log π(a_t)`；`adv < 0` 时压低概率；
- **LoRD 放在 `opt.step()` 之后**：不影响 AdamW 的梯度计算，只是对参数做一次无梯度投影/衰减，顺序符合“先优化、再正则”的直觉；
- **训练历史与最优公式落盘**：`training_history.json` 记录 `avg_reward`、`best_score`、`stable_rank`，`best_meme_strategy.json` 记录公式 token，便于事后复盘（虽然只存公式不存权重）。

### 模式

**REINFORCE with Batch-Normalized Advantage（批次归一化优势的策略梯度）**：核心结构“采样轨迹 → 标量奖励 → 减均值除标准差 → 对数概率加权求和”。如果你要训练的是“离散结构生成”（公式、SQL、DSL、树），这个骨架几乎可以直接搬。

### 可改进之处

- 把 `for t` 循环改成张量运算：`loss = -(torch.stack(log_probs, dim=1).sum(dim=1) * adv).mean()`，少一次 Python 循环，梯度图更清晰；
- `loss = 0` 起手会把 `0` 变成 Python int，第一次 `+=` 后才变成 Tensor；直接初始化为 `torch.zeros((), device=...)` 更干净；
- `adv` 的值依赖整个 batch，包括非法公式的 `-5` 和低活跃的 `-10`，这些异常值会拉低均值、扭曲其他公式的相对优势（见“奖励函数的六个偏差”）；
- 无 entropy bonus：早期容易塌缩到少数合法模板；可以加 `-β * entropy`；
- 无 value baseline / 无 PPO clip：训练不稳定时没有约束手段；
- 没有把模型权重存盘（只存公式），无法继续训练或换数据微调。

### 骨架代码

```python
def reinforce_step(model, optimizer, batch_size, seq_len, step_fn, device):
    """通用 REINFORCE 骨架：step_fn(formula_tokens) -> float reward。"""
    inp = torch.zeros((batch_size, 1), dtype=torch.long, device=device)
    log_probs = []
    for _ in range(seq_len):
        logits, _ = model(inp)
        dist = torch.distributions.Categorical(logits=logits)
        action = dist.sample()
        log_probs.append(dist.log_prob(action))
        inp = torch.cat([inp, action.unsqueeze(1)], dim=1)

    formulas = inp[:, 1:].tolist()                      # 去掉 BOS
    rewards = torch.tensor([step_fn(f) for f in formulas],
                           dtype=torch.float32, device=device)
    adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)

    lp = torch.stack(log_probs, dim=1).sum(dim=1)       # [B]
    loss = -(lp * adv).mean()
    optimizer.zero_grad()
    loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    optimizer.step()
    return rewards.mean().item()
```

## 奖励从哪来：MemeBacktest

`model_core/backtest.py` 只有 29 行，但它是整个系统的“价值观”所在。完整代码：

```python
# model_core/backtest.py:3-29
class MemeBacktest:
    def __init__(self):
        self.trade_size = 1000.0
        self.min_liq = 500000.0
        self.base_fee = 0.0060

    def evaluate(self, factors, raw_data, target_ret):
        liquidity = raw_data['liquidity']
        signal = torch.sigmoid(factors)
        is_safe = (liquidity > self.min_liq).float()
        position = (signal > 0.85).float() * is_safe
        impact_slippage = self.trade_size / (liquidity + 1e-9)
        impact_slippage = torch.clamp(impact_slippage, 0.0, 0.05)
        total_slippage_one_way = self.base_fee + impact_slippage
        prev_pos = torch.roll(position, 1, dims=1)
        prev_pos[:, 0] = 0
        turnover = torch.abs(position - prev_pos)
        tx_cost = turnover * total_slippage_one_way
        gross_pnl = position * target_ret
        net_pnl = gross_pnl - tx_cost
        cum_ret = net_pnl.sum(dim=1)
        big_drawdowns = (net_pnl < -0.05).float().sum(dim=1)
        score = cum_ret - (big_drawdowns * 2.0)
        activity = position.sum(dim=1)
        score = torch.where(activity < 5, torch.tensor(-10.0, device=score.device), score)
        final_fitness = torch.median(score)
        return final_fitness, cum_ret.mean().item()
```

输入形状：

| 参数 | 形状 | 含义 |
|------|------|------|
| `factors` | `[tokens, time]` | `StackVM` 用一个公式在所有 token 所有时间上的输出 |
| `raw_data` | 字典，`raw_data['liquidity']` 是 `[tokens, time]` | 流动性（来自管线，有快照回填问题，见第二篇） |
| `target_ret` | `[tokens, time]` | 下一根开盘到再下一根开盘的对数收益，最后两列为 0 |

输出：

- `final_fitness`：所有 token 的 `score` 的**中位数**，作为该公式的 reward；
- `cum_ret.mean().item()`：所有 token 累计净收益的均值，只用于“New King”日志展示。

## 优秀代码：向量化回测评分

### 源码

即上面的 `MemeBacktest.evaluate`（`model_core/backtest.py:9-29`）。

### 好在哪

- **无循环的全张量回测**：一次处理所有 token × 所有时间点，几十毫秒内完成对一个公式的评估（相对 8192 公式/步，仍是大头，但比 Python 循环快几个数量级）；
- **把真实交易成本前置到奖励里**：滑点与换手成本都在评分中，模型不会只学“高收益信号”，还要学“别频繁换手”；
- **成本模型简单可解释**：
  - 信号：`position = (sigmoid(factors) > 0.85) * (liquidity > 500,000)`；
  - 冲击成本：`trade_size / liquidity`（1000 美元订单相对流动性的比例），限制在 `[0, 0.05]`；
  - 单边成本：`0.006 + impact_slippage`（0.6% 基础费率 + 冲击）；
  - 换手：`|position_t - position_{t-1}|`（开仓 1 次、平仓 1 次各计一次成本）；
  - 净收益：`position * target_ret - turnover * cost`；
- **风险惩罚**：单根 K 线净收益 `< -0.05` 记为一次大回撤，每次扣 2.0 分；`activity < 5`（整个 7 天窗口里持仓不足 5 根 K 线）直接判 -10 分，防止公式输出“永远不交易”的退化解；
- **用中位数抗极端值**：不是用所有 token 的平均分，而是取中位数，避免个别暴涨币主导整个公式的评分（但见下节的副作用）；
- **一行 `torch.where` 处理活跃度阈值**：`torch.where` 保持设备一致，不做 Python 分支。

### 模式

**Vectorized Backtest as Reward Function（向量化回测即奖励函数）**：把“回测”写成纯张量函数，返回一个可微/不可微的标量给 RL 训练用；这是把“策略研究”和“模型训练”连接起来的关键模式。同类用法也出现在自动机器学习、量化因子挖掘（AlphaGen、AutoAlpha 等）。

### 局限

- 固定 `trade_size = 1000.0`（美元）与实盘按 SOL 计价的仓位没有关系；
- `min_liq = 500000.0` 与实盘 `RiskEngine` 的 5000、数据管线的 500000 不一致；
- `base_fee = 0.0060` 与 `ModelConfig.BASE_FEE = 0.005` 不一致，且 `ModelConfig.BASE_FEE` 没被引用；
- `signal > 0.85` 对应 `sigmoid` 的 logit 阈值约为 `ln(0.85/0.15) = 1.7346`，这个阈值在实盘买入同样使用（`BUY_THRESHOLD=0.85`），但实盘 AI 退出阈值是 0.45，回测没有对应的退出滞回；
- `target_ret` 是 `log(open_{t+2}/open_{t+1})`，而 `tx_cost` 是普通比例，小值近似可以接受但严格来说量纲不一致（对数收益 vs 简单成本）；
- 没有最大回撤、波动率、夏普等整体风险指标，只有单 bar 的大回撤计数；
- 回测没有划分训练/验证集，所有数据都用于奖励，容易过拟合。

### 用量纲写清楚

把公式里的每个量写成文字，方便对照：

```text
sigmoid(factors)            ∈ (0, 1)         信号强度
position[t]                 ∈ {0, 1}         是否持仓（信号强 且 流动性够）
impact[t] = clamp(1000 / liquidity[t], 0, 0.05)
one_way_cost[t] = 0.006 + impact[t]
turnover[t] = |position[t] - position[t-1]|  （position[-1] = 0）
net_pnl[t] = position[t] * target_ret[t] - turnover[t] * one_way_cost[t]
cum_ret = Σ_t net_pnl[t]                     单 token 在整个窗口的累计净收益
big_dd = Σ_t 1[net_pnl[t] < -0.05]
score = cum_ret - 2 * big_dd                 activity < 5 时改为 -10
fitness = median_over_tokens(score)
```

## 把公式翻译成规则

为了更直观地理解 `MemeBacktest` 在“奖励什么”，可以把它看成给模型立了以下规矩：

| 行为 | 奖励/惩罚 | 后果 |
|------|----------|------|
| 写出非法公式 | -5 | 语法要学对 |
| 写出恒定输出（`res.std() < 1e-4`） | -2 | 不能输出常数 |
| 有效公式，但 500 个 token 中位数不活跃（<5 根 K 线持仓） | -10 | 必须真正交易 |
| 每笔开仓/平仓 | 每次扣 0.6% + 冲击（最多 5.5%） | 减少换手、偏好高流动性币 |
| 单 bar 净收益 < -5% | 每次 -2 | 回避闪崩 |
| 累计净收益为正 | 加分 | 追求收益 |
| 最终分数取 token 中位数 | 一半 token 不活跃则中位数直接 -10 | 见下文偏差 |

一个反直觉的点：**“非法公式”得 -5 分，比“合法但完全不交易的公式”的 -10 分高**。在训练早期，大多数采样都非法/不活跃时，batch 归一化后“合法的低活跃公式”可能得到负 advantage，而“非法但和大家一样的公式”反而接近 0 advantage——模型会先学会写语法，还是先学会“别写出合法却没人交易的公式”？这取决于两类样本的比例。这个奖励排序值得在训练前就重新设计。

## 奖励函数的六个偏差

### 偏差一：非法公式（-5）比合法但不活跃（-10）更高

`engine.py:92-97` 对非法公式给 `-5`，`backtest.py:27` 对 `activity < 5` 给 `-10`。在 RL 里模型只关心相对排序；如果某轮 batch 里有大量 `-10` 的合法公式，那么 `-5` 的非法公式反而拥有正 advantage，模型会被鼓励去写非法公式。更合理的做法是让所有“无效/失败”类别的惩罚**不高于**任何“有效但表现差”的公式，或者把“格式奖励”和“收益奖励”分开加权（例如格式分 + 收益分）。

### 偏差二：中位数在多数 token 不活跃时塌缩

`fitness = torch.median(score)` 是对 500 个 token 的 `score` 取中位数。如果某个公式在超过一半的 token 上 `activity < 5`（在 1 分钟 K 线、阈值 0.85 下不罕见），那么中位数就等于 `-10`，和具体收益无关——**奖励退化成常数，advantage 全为 0，没有梯度**。

用一个 3 token × 8 bar 的玩具例子（纯 Python 复算，按 `MemeBacktest` 同样的规则，仅把张量换成标量列表）说明：

```text
A: position=[1,1,1,1,1,1,0,0] activity=6 cum_ret=+0.0060 big_dd=0 score=+0.0060
B: position=[0,0,0,0,0,0,0,0] activity=0 cum_ret=+0.0000 big_dd=0 score=-10.0000
C: position=[1,1,1,0,0,0,0,0] activity=3 cum_ret=-0.0120 big_dd=0 score=-10.0000
median score: -10
```

模拟参数：三个 token 的 `factors` 分别为前 6/6/3 个 bar 大于 0.85（其余为 -2）；A、C 流动性 1,000,000，B 为 400,000（低于 `min_liq` 直接不持仓）；`target_ret` 为 `[0.001, -0.002, 0.003, 0.004, -0.006, 0.02, 0.001, 0.001]`；`trade_size=1000`、`base_fee=0.006`。A 的 6 根持仓使 `cum_ret` 为 +0.006（开盘/平仓各付 0.007），但 C 只活跃 3 根直接 -10，B 不活跃也 -10，中位数就看不出 A 的好坏。

改进：只对“至少一半 token 可交易”的公式计算分数；或者分别汇报 `median` 和“活跃 token 比例”，把不活跃比例作为单独惩罚而非 `-10` 硬阈值；也可以把奖励改成“按活跃 token 的条件均值 + 活跃率系数”。

### 偏差三：训练回测与实盘退出规则不一致

- 回测：`position = (signal > 0.85) * is_safe`，信号降到 0.85 以下那天（下一根 bar）就退出；
- 实盘（`strategy_manager/runner.py:145-149`）：非 moonbag 持仓的 AI 退出阈值是 `SELL_THRESHOLD = 0.45`，并且还有止损（-5%）、首次止盈（+10% 卖一半）、移动止盈（最高 +5% 后回撤 3%）；
- 也就是说，回测里模型学到的是“信号跌破 0.85 就跑”，实盘里却会一直持有到跌破 0.45 或触发止损——同一个公式在两边会有完全不同的交易路径和收益。训练目标应当复现实盘的退出逻辑，或者让实盘使用回测的规则。

### 偏差四：三套配置阈值漂移

| 参数 | 回测 `MemeBacktest` | 主配置 `ModelConfig` | 实盘 `StrategyConfig` / `RiskEngine` |
|------|--------------------|----------------------|-------------------------------------|
| 最小流动性 | `500000.0` | `MIN_LIQUIDITY = 5000.0`（未引用） | `RiskEngine` 硬编码 `5000`；管线 `500000` |
| 基础费率 | `0.0060` | `BASE_FEE = 0.005`（未被引用） | 实际由 Jupiter 成交滑点决定（买入默认 500 bps = 5%） |
| 单笔规模 | `trade_size = 1000.0`（USD） | `TRADE_SIZE_USD = 1000.0`（未引用） | `ENTRY_AMOUNT_SOL = 2.0` |
| 信号阈值 | `0.85` | — | 买 `0.85`，卖 `0.45` |
| 手续费率 | 0.6% + 冲击 | 0.5%（未使用） | Jupiter 报价滑点参数 + 真实链上费用 |

改配置时只改了一处，训练和实盘就会对“什么算好公式”产生分歧。

### 偏差五：前视与数据泄漏

- 特征 `robust_norm` 用整条时间轴的中位数/MAD（第四篇）；
- 算子 `_op_jump` 用整段时间 z-score；
- 历史 `liquidity`/`fdv` 用当前 trending 快照回填（第二篇）；
- 回测用全部 7 天数据打分，没有训练/验证切分，`best_score` 是 in-sample 成绩；
- `target_ret` 本身对齐正确（open-to-open 未来一根），但以上四点仍会系统性高估公式表现。

### 偏差六：缺少统计显著性与极端值处理

- 一个公式在 500 个 token 上的中位数为正，不代表换一批 token 也好；没有 bootstrap、没有按时间切分的 walk-forward；
- `big_drawdowns` 统计的是单 bar 净收益 `< -5%` 的次数，对 1 分钟频率来说极少触发（除非闪崩），罚 2 分可能几乎从不生效；对日频数据才会频繁；
- 没有考虑流动性冲击随仓位变化（固定 1000 美元），也没有考虑无法成交（涨停/跌停/滑点超限）；
- `cum_ret.mean().item()` 只是日志展示，不参与 fitness；fitness 只有中位数，容易被“半数不活跃”卡死。

## 算得过来吗：一次训练的成本估算

`ModelConfig` 默认：

- `BATCH_SIZE = 8192`
- `TRAIN_STEPS = 1000`
- `MAX_FORMULA_LEN = 12`
- 每个 token 7 天 1m ≈ `10,080` 根 K 线（按满覆盖估算）
- 训练 token 数 `limit_tokens=500`（`CryptoDataLoader.load_data` 默认值）

每个训练步要做：

1. **自回归采样**：12 次模型前向，输入 batch 8192、长度 1→12；模型只有 9 万参数，计算量不大，但有 12 次串行依赖；
2. **8192 次 StackVM 执行**：每个公式最多 12 个算子，每个算子作用在 `[500, 10080]` 的 504 万个元素上；
3. **8192 次 `MemeBacktest.evaluate`**：每个公式做十余个同样规模的逐元素张量运算；
4. **8192 次 `seqs[i].tolist()`**：每次把 GPU 上的 12 个 token 拷回 CPU（同步点）。

粗算每步的逐元素操作量：

```text
单个公式一次 StackVM：约 12 个算子 × 500 × 10080 ≈ 6.0 × 10^7 元素运算
单步 8192 个公式：    8192 × 6.0 × 10^7 ≈ 4.9 × 10^11 元素运算（仅 VM，不含回测）
1000 步：              ≈ 4.9 × 10^14 元素运算
```

再加上 8192 × 1000 = 819 万次 Python 层 VM 调用、819 万次 `.tolist()` 同步、819 万次回测调用。即便 GPU 很快，Python 循环和 GPU-CPU 同步也会成为瓶颈；如果是 CPU 训练（`ModelConfig.DEVICE` 在没有 CUDA 时是 CPU），更是不可行。

这不是说代码“不能跑”，而是说**按默认配置跑完整训练不现实**。实际使用需要：

- 降低 `BATCH_SIZE`（如 256/512）、减少 `TRAIN_STEPS` 试跑；
- 缩短时间窗或 token 数；
- 把 8192 次 Python 循环改为批量向量化（难度较大，因为每个公式结构不同）；
- 先去重公式再执行（RL 早期重复公式很多）；
- 对 VM 结果按 `(formula, feat_version)` 缓存；
- 用采样/并行回测（多进程）替代逐条循环。

仓库没有提供这些默认值之外的配置入口（`ModelConfig` 全是类属性，只能改源码），实际跑之前要先掂量算力。

## 骨架代码：可复现的训练循环

一个更稳的最小骨架（加入了格式奖励分离、梯度裁剪、模型保存、种子设置）：

```python
import random
import torch
import torch.nn.functional as F

def seed_all(seed: int = 42):
    random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)

FORMAT_REWARD = -1.0       # 非法公式：与收益奖励解耦，且不低于有效但差的公式
MIN_ACTIVITY = 5

def train_loop(model, optimizer, sample_fn, eval_fn, steps: int, device: str):
    seed_all()
    best = {"score": float("-inf"), "formula": None}
    for step in range(steps):
        formulas, log_probs = sample_fn(model, device)          # [B, L], list of [B]
        rewards = []
        for formula in formulas:
            valid, fitness = eval_fn(formula)                   # (bool, float)
            if not valid:
                rewards.append(FORMAT_REWARD)
            elif fitness is None:                               # 常数/不活跃
                rewards.append(0.0)                             # 不低于非法
            else:
                rewards.append(fitness)
        rewards = torch.tensor(rewards, dtype=torch.float32, device=device)
        adv = (rewards - rewards.mean()) / (rewards.std() + 1e-5)
        lp = torch.stack(log_probs, dim=1).sum(dim=1)
        loss = -(lp * adv).mean() - 0.01 * entropy_bonus(log_probs)  # 可选熵正则
        optimizer.zero_grad(set_to_none=True)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()
        # 记录最佳有效公式（带版本元数据），并把模型权重存盘以便续训
        # for f, r in zip(formulas, rewards.tolist()):
        #     ...
    return best
```

（`sample_fn`、`eval_fn`、`entropy_bonus` 是按上面 AlphaGPT 逻辑抽出的接口；这里只展示训练循环的骨架与修正原则。）

## 本篇小结

- 训练是 **REINFORCE + batch 归一化 advantage**：8192 条 12 token 公式 → VM 执行 → `MemeBacktest` 打分 → `(r-mean)/std` → `-Σ logπ·adv` → AdamW → LoRD。模型里的 `value`/critic 没有被使用，不是 actor-critic。
- `MemeBacktest` 的评分规则：信号 `sigmoid > 0.85` 且流动性 > 500k 才持仓；成本 = 0.6% 基础费 + `clamp(1000/liq, 0, 0.05)` 冲击，按换手收取；单 bar 净收益 < -5% 每次扣 2；持仓不足 5 根 K 线判 -10；最终对 token 取中位数。
- **好代码**：简洁完整的策略梯度和 `torch.where` 风险惩罚、无循环的向量化回测、把交易成本写进奖励。
- **六个偏差**：非法 (-5) 高于低活跃 (-10)、中位数塌缩、训练与实盘退出阈值不一致（0.85 vs 0.45）、阈值多处漂移、全样本归一化/流动性回填带来的前视、缺少样本外与统计检验。
- 成本：按默认配置约 819 万次公式评估、单步约 5×10^11 逐元素运算，Python 循环 + GPU 同步是瓶颈；默认参数仅适合演示，实跑必须缩减规模或批量化。
- 建议：分离格式奖励与收益奖励、用活跃 token 条件均值代替全局中位数、统一训练/实盘规则、切分 train/val、保存模型权重与随机种子、把 `best_meme_strategy.json` 升级为带版本元数据的对象。

下一篇看拿这个公式去做交易的部分：[（七）实盘循环——扫描、持仓状态机与风控的边界](07-strategy-runner.md)。
