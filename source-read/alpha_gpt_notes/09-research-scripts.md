# AlphaGPT 源码阅读（九）：研究脚本里的另一半——times.py 的语法掩码与 LoRD 的格罗金实验

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（9/10）。
> 说明：`times.py` 依赖 Tushare、PyTorch、pandas、matplotlib；`lord/experiment.py` 依赖 PyTorch、matplotlib、seaborn。两脚本都未在本地实跑；文中的掩码行为与前缀求值用等价的纯 Python 标量逻辑复算，结果在文中标明。`times.py` 中的疑似 Tushare token 已脱敏，不转载。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：实验室里的两台样机](#生活比喻实验室里的两台样机)
- [两份脚本在仓库里的位置](#两份脚本在仓库里的位置)
- [times.py：A 股 ETF 版 AlphaGPT](#timespya-股-etf-版-alphagpt)
- [数据与特征：全样本归一化与 Open-to-Open](#数据与特征全样本归一化与-open-to-open)
- [词表与模型](#词表与模型)
- [优秀代码：open_slots 语法引导掩码](#优秀代码open_slots-语法引导掩码)
- [掩码的边界：二元算子会留空槽](#掩码的边界二元算子会留空槽)
- [求值顺序：反转前缀其实是对的](#求值顺序反转前缀其实是对的)
- [训练与 Sortino 奖励](#训练与-sortino-奖励)
- [严格 OOS 复盘](#严格-oos-复盘)
- [lord/experiment.py：LoRD 的格罗金实验](#lordexperimentpylord-的格罗金实验)
- [实验设置与指标](#实验设置与指标)
- [重复实现与差异](#重复实现与差异)
- [三个模型版本对比](#三个模型版本对比)
- [骨架代码：修正后的可行掩码](#骨架代码修正后的可行掩码)
- [本篇小结](#本篇小结)

## 一句话概括

仓库里除了主流程，还有两份**独立研究脚本**：

- `times.py`（468 行，单文件）：把 AlphaGPT 的思路搬到 A 股 ETF（`511260.SH`）日线择时上，带一个简化的 Transformer + actor/critic、REINFORCE 训练、基于 `open_slots` 的 Polish notation 动作掩码，以及 80/20 时间切分的样本外复盘；
- `lord/experiment.py`（379 行，单文件）：用经典的 modular addition（模 113 加法）做 grokking 实验，对比 L2 正则与 LoRD 低秩衰减在学习速度、稳定秩、奇异值谱和 attention 模式上的差异，是主模型 LoRD 正则的“来源/验证脚本”。

它们都不被主流程 import，模型和训练逻辑是复制而不是复用 `model_core` 的；但读它们能理解“主流程为什么这样写”，也能发现复制过程中产生的新问题。

## 生活比喻：实验室里的两台样机

主流程像是已经装上流水线的原型车；`times.py` 和 `lord/experiment.py` 是车间角落里的两台**台架样机**：

- `times.py` 是“换一种燃料和赛道”的样机：同样的“生成公式”想法，换到 ETF 日线数据，还加了一个语法约束装置（`open_slots` 掩码），想让模型别写出不合语法的公式；
- `lord/experiment.py` 是“单独测试零件”的样机：拿最简单的模加法任务把 LoRD 零件拆下来单独跑，对比 L2 零件，画出学习曲线、稳定秩、奇异值谱和 attention 热图，看它到底有没有用。

两台样机都有独立管路（复制粘贴的代码），没有接回主流水线；好处是实验失败不影响主流程，坏处是主流程修了 bug 后样机里的旧代码可能仍保留旧缺陷（例如 `Newtonschulz` 里的 `eye` 维度）。

## 两份脚本在仓库里的位置

- 两个文件都不被 `model_core`、`data_pipeline`、`strategy_manager`、`execution` 导入；
- 依赖列在 `requirements-optional.txt`：`matplotlib>=3.7.0`、`seaborn>=0.12.0`、`tushare>=1.2.89`；不装这些不影响主流程，但运行脚本前要装；
- `times.py` 顶部硬编码了疑似 Tushare token（`times.py:13`），本文不转载；`DataEngine.load()` 需要联网或读取缓存 `data_cache_final.parquet`；
- `lord/experiment.py` 完全离线，只需要 PyTorch、matplotlib、seaborn，适合作为学习 LoRD / grokking 的入口；
- 两个脚本都从仓库根目录运行：`python times.py`、`python lord/experiment.py --mode mechanism`。

## times.py：A 股 ETF 版 AlphaGPT

### 基本配置

`times.py:13-26` 的全局配置：

| 配置 | 值 | 说明 |
|------|----|------|
| `TS_TOKEN` | 硬编码字符串（脱敏） | 疑似真实 Tushare token；**安全风险**，见第八篇 |
| `INDEX_CODE` | `'511260.SH'` | 上证 10 年期国债 ETF（注释里举例 `159934.SZ` 是另一只 ETF） |
| `START_DATE` / `END_DATE` | `20150101` / `20240101` | `END_DATE` 定义了但 `DataEngine.load` 未使用；实际取数是 `START_DATE → TEST_END_DATE`，切分按 `split_idx = int(len(df) * 0.8)` |
| `TEST_END_DATE` | `20250101` | 拉取数据到此时刻；`split_idx = int(len(df) * 0.8)` 做 80/20 时间切分 |
| `BATCH_SIZE` | 1024 | RL 每轮采样公式数 |
| `TRAIN_ITERATIONS` | 400 | 训练轮数 |
| `MAX_SEQ_LEN` | 8 | 公式最多 8 个 token |
| `COST_RATE` | 0.0005 | 每次换手 5 bps（注释说 ETF/IC 期货费率低，取万五偏保守） |
| `DATA_CACHE_PATH` | `data_cache_final.parquet` | 数据缓存文件 |

### 数据与特征：全样本归一化与 Open-to-Open

`DataEngine.load()`（`times.py:103-185`）流程：

1. 若 `data_cache_final.parquet` 存在直接读；否则用 `ts.pro_api(TS_TOKEN)` 拉 `511260.SH` 日线：先试 `pro.fund_daily`（ETF），失败再 `pro.index_daily`；成功则写 parquet 缓存；
2. 对 `open/high/low/close/vol` 做 `pd.to_numeric(..., errors='coerce').ffill().bfill()`；
3. 计算 5 个特征（`times.py:137-154`）：

| 特征 | 计算 | 归一化 |
|------|------|--------|
| `RET` | `(close[t] - close[t-1]) / (close[t-1] + 1e-6)` | `robust_norm` |
| `RET5` | `close.pct_change(5)` | `robust_norm` |
| `VOL_CHG` | `vol / vol.rolling(20).mean() - 1` | `robust_norm` |
| `V_RET` | `ret * (vol_chg + 1)` | `robust_norm` |
| `TREND` | `close / close.rolling(60).mean() - 1` | `robust_norm` |

`robust_norm`（`times.py:157-162`）把**整个序列**的 median/MAD 算出来并 clip 到 `[-5, 5]`，与主流程 `FeatureEngineer` 相同的全样本前视问题（第四篇）：2015 年的特征使用了 2024 年的中位数和 MAD 做标准化。另外 `fillna` 的 `bfill` 会把未来值向前填，也是前视。

目标收益（`times.py:173-178`）：

```python
open_tensor = torch.from_numpy(open_).to(DEVICE)
open_t1 = torch.roll(open_tensor, -1)
open_t2 = torch.roll(open_tensor, -2)

self.target_oto_ret = (open_t2 - open_t1) / (open_t1 + 1e-6)
self.target_oto_ret[-2:] = 0.0
```

这是 `open[t+1] → open[t+2]` 的**简单收益率**（不是主流程的对数收益），`[-2:]` 清掉 `roll` 的回绕值；信号与成交错开至少一根 bar，避免同 bar 前视。但 `robust_norm` 仍使用全量数据统计。

`split_idx = int(len(df) * 0.8)`：前 80% 用于训练评分，后 20% 用于 `final_reality_check` 的样本外复盘。

### 词表与模型

- 特征 5 个（`FEATURES`，`times.py:74`）；
- 算子 11 个（`OPS_CONFIG`，`times.py:60-72`）：`ADD/SUB/MUL/DIV/NEG/ABS/SIGN/DELTA5/MA20/STD20/TS_RANK20`。注意：

  - `DIV` 的分母保护写成 `y + 1e-6 * torch.sign(y)`（`times.py:64`），比主流程的 `y + 1e-6` 更对称（负数分母不会被推向 0）；
  - `STD20` 和 `TS_RANK20` 都指向 `_ts_zscore(x, 20)`，注释说 `TS_RANK20` 是“近似 Rank”，实际就是 z-score；
  - 时间操作符用 `unfold(1, d, 1)` 滚动窗口 + 左补零，与主流程 `ops.py` 相似。

- 词表大小 = 5 + 11 = 16；
- `AlphaGPT`（`times.py:81-101`）比主流程简单：
  - `nn.TransformerEncoderLayer(d_model=64, nhead=4, dim_feedforward=128, batch_first=True, norm_first=True)` × 2 层；
  - `LayerNorm` + `head_actor`（输出 16 类 logits）+ `head_critic`（输出 1 个值）；
  - 没有 LoopedTransformer、MTPHead、SwiGLU、QKNorm；
  - 起始输入同样是 `torch.zeros((B, 1))`（0 既是特征 `RET` 又是 BOS），`MAX_SEQ_LEN = 8`。

- `DeepQuantMiner.solve_one`（`times.py:214-239`）把序列**反转**后按操作数元数弹栈求值；`decode`（`times.py:363-374`）则按**前缀**递归把 token 还原成可读表达式字符串。这一点下一节展开。

## 优秀代码：open_slots 语法引导掩码

```mermaid
flowchart TB
    START["初始 open_slots = 1"] --> STEP["每一步按掩码选 token"]
    STEP --> FEAT["特征：k = 0<br/>open_slots ← open_slots - 1"]
    STEP --> OP["算子：k 元<br/>open_slots ← open_slots - 1 + k"]
    FEAT --> DONE{"open_slots == 0 ?"}
    OP --> DONE
    DONE -->|"是：公式已完成"| PAD["剩余步强制 token 0<br/>delta = 0"]
    DONE -->|"否：还需要子表达式"| NEXT["继续下一步"]
    PAD --> NEXT
```

### 源码

```python
# times.py:195-212
def get_strict_mask(self, open_slots, step):
    # 严格的 Action Masking，确保生成合法的 Polish Notation 树
    B = open_slots.shape[0]
    mask = torch.full((B, VOCAB_SIZE), float('-inf'), device=DEVICE)
    remaining_steps = MAX_SEQ_LEN - step

    done_mask = (open_slots == 0)
    mask[done_mask, 0] = 0.0 # Pad with first feature

    active_mask = ~done_mask
    # 如果剩余步数不够填坑了，必须选 Feature (arity=0)
    must_pick_feat = (open_slots >= remaining_steps)

    mask[active_mask, :len(FEATURES)] = 0.0
    can_pick_op_mask = active_mask & (~must_pick_feat)
    if can_pick_op_mask.any():
        mask[can_pick_op_mask, len(FEATURES):] = 0.0
    return mask
```

以及每步的槽位更新（`times.py:315-333`）：

```python
for step in range(MAX_SEQ_LEN):
    logits, val = self.model(curr_inp)
    mask = self.get_strict_mask(open_slots, step)
    dist = Categorical(logits=(logits + mask))
    action = dist.sample()

    log_probs.append(dist.log_prob(action))
    tokens.append(action)
    curr_inp = torch.cat([curr_inp, action.unsqueeze(1)], dim=1)

    is_op = action >= len(FEATURES)
    delta = torch.full((B,), -1, device=DEVICE)
    arity_tens = torch.zeros(VOCAB_SIZE, dtype=torch.long, device=DEVICE)
    for k,v in OP_ARITY_MAP.items(): arity_tens[k] = v
    op_delta = arity_tens[action] - 1
    delta = torch.where(is_op, op_delta, delta)
    delta[open_slots==0] = 0
    open_slots += delta
```

### 思路好在哪

- **用“待填槽位”跟踪语法进度**：初始 `open_slots = 1`（需要一个表达式）。选一个特征（arity 0）消耗 1 个槽位（`delta = -1`）；选一个 arity `k` 的算子消耗 1 个槽位、产生 `k` 个子槽位（`delta = k - 1`）。这样生成的是**前缀表达式**（算子在前、操作数在后），而不是主流程的后缀；
- **不合法 token 的 logits 置 `-inf`**：`logits + mask` 后经 `Categorical` 采样，非法 token 概率严格为 0；
- **剩余步数不足时强制选特征**：`must_pick_feat = open_slots >= remaining_steps` 是一个简化版的“步数可行性”检查；下面会看到它对元数 ≥ 2 的算子不够严格；
- **已完成的序列用特征 0 填充**：`done_mask` 的行只允许 token 0（`RET`），配合 `delta[open_slots == 0] = 0`，槽位不再变化；求值时反转序列会让这些 pad 位于栈底，最后留在栈顶的仍是公式结果；
- **把语法约束放在采样层**：不需要让模型靠 `-5`/`-1` 奖励去悟栈平衡，有效样本率大幅提高；这是“语法引导解码（grammar-guided decoding）”的典型思路。

### 模式

**Grammar-Guided Decoding via Slot Accounting（槽位记账式语法掩码）**：把表达式语法编译成“当前还需要几个子表达式”的整数状态，每一步根据状态和剩余步数屏蔽非法 token。同类用法：JSON schema 约束解码、SQL 语法生成、代码补全的 grammar masking。

### 和主流程的对比

主流程 `engine.py` 没有动作掩码：随机 12 token 序列只有约 1.05% 是合法后缀表达式（第三篇）。`times.py` 把“语法正确性”从奖励学习变成硬约束，是更成熟的设计方向；只是 `get_strict_mask` 的可行性条件还不完整。

## 掩码的边界：二元算子会留空槽

`get_strict_mask` 的注释写“确保生成合法的 Polish Notation 树”，但条件 `open_slots >= remaining_steps` 只对 1 元算子（net 0）充分，对 2 元算子不够：它只检查“当前槽位是否已经多到必须填特征”，没有检查“选了算子后新增的槽位是否能在剩余步数里填完”。

用纯 Python 复算 `times.py` 的槽位与掩码逻辑，取 `MAX_SEQ_LEN=8`，序列 `[9, 9, 9, 9, 9, 9, 5, 0]`（9 是 `NEG`，1 元；5 是 `ADD`，2 元；0 是特征 `RET`）：

```text
step=0 tok= 9 open_slots=1 remaining=8 allowed=True
step=1 tok= 9 open_slots=1 remaining=7 allowed=True
step=2 tok= 9 open_slots=1 remaining=6 allowed=True
step=3 tok= 9 open_slots=1 remaining=5 allowed=True
step=4 tok= 9 open_slots=1 remaining=4 allowed=True
step=5 tok= 9 open_slots=1 remaining=3 allowed=True
step=6 tok= 5 open_slots=1 remaining=2 allowed=True
step=7 tok= 0 open_slots=2 remaining=1 allowed=True
final open_slots = 1
```

每一步都被掩码允许，但最终还剩 1 个槽位没填 → 序列不是完整表达式 → `solve_one` 在 ADD 处发现栈不够抛出 `ValueError`，被 `except` 捕获后返回 `None`，拿到默认 `-1` 奖励。原因在第 6 步（`remaining_steps=2`）：`open_slots=1 < 2`，掩码允许选 `ADD`（arity 2），槽位变成 2；第 7 步只剩 1 步，只能选特征填掉一个，留下一个空槽。

正确的可行性条件（见后面的骨架代码）：选择元数为 `k` 的 token 后，新槽位 `slots' = open_slots - 1 + k`，必须满足 `0 <= slots' <= remaining_steps - 1`；若 `remaining_steps == 1`，则只能选 `k == 0` 的特征且要求 `open_slots == 1`。按这个条件，第 6 步 `open_slots=1` 时 `k=2` 会导致 `slots'=2 > 1`，应被屏蔽。

用纯 Python 动态规划枚举 `MAX_SEQ_LEN=8` 的所有允许序列（5 个特征、7 个一元、4 个二元）：原掩码共允许 150,931,780 条序列，其中 45,752,980 条以 `open_slots == 1` 结束（不完整，约占 30%）；把条件收紧为 `slots' <= remaining_steps - 1` 后，允许序列数为 105,178,800 条，全部以 `open_slots == 0` 结束，不会再产生上面这种半成品。

另外，训练时 `rewards = torch.full((B,), -1.0)` 是非法公式的默认惩罚，而 `backtest` 里合法公式 `mu < 0` 时会被改成 `-2.0`、换手过高再 `-1.0`，可到 `-3.0`——**非法公式（-1）比合法亏损公式（-2/-3）得分更高**。这和主流程 `engine.py` 的“非法 -5 高于低活跃 -10”是同一类奖励排序问题：模型可能更愿意输出非法但“和大家差不多”的公式。建议把格式奖励与收益奖励分开，或保证非法惩罚不高于所有合法结果的下界。

## 求值顺序：反转前缀其实是对的

`times.py` 生成的是**前缀**表达式（`[ADD, x, y]`，`decode` 按前缀递归打印），而 `solve_one` 是先 `reversed(tokens)` 再从左到右处理（`times.py:214-239`）：

```python
def solve_one(self, tokens):
    stack = []
    try:
        # 倒序解析 (Reverse Polish like)
        for t in reversed(tokens):
            if t < len(FEATURES):
                stack.append(self.engine.feat_data[t])
            else:
                arity = OP_ARITY_MAP[t]
                if len(stack) < arity: raise ValueError
                args = [stack.pop() for _ in range(arity)]
                func = OP_FUNC_MAP[t]
                if arity == 2: res = func(args[0], args[1])
                else: res = func(args[0])

                if torch.isnan(res).any(): res = torch.nan_to_num(res)
                stack.append(res)

        if len(stack) >= 1:
            final = stack[-1]
            # 过滤掉常数因子
            if final.std() < 1e-4: return None
            return final
    except:
        return None
    return None
```

初看容易觉得“反转之后操作数顺序会不会反了”，但它的推导是自洽的：

- 前缀 `[op, left, right]` 反转成 `[right, left, op]`；
- 处理 `right` 子树得到 `R` 入栈，再处理 `left` 子树得到 `L` 入栈，此时栈为 `[R, L]`（栈顶是 `L`）；
- `args = [stack.pop(), stack.pop()]` 依次弹出 `L`、`R`，得到 `args = [L, R]`；
- 直接 `func(args[0], args[1])` 就是 `func(L, R)`——**不需要 `args.reverse()`**。

对比主流程 `StackVM.execute` 处理的是**后缀** `[left, right, op]`：栈为 `[L, R]`（栈顶是 `R`），pop 得到 `[R, L]`，所以主流程必须 `args.reverse()` 还原成 `[L, R]`。两者的 `reverse()` 取舍正好相反，但都是正确的。

用纯 Python 标量复算验证（特征值设为 `RET=10, RET5=3`；token 5=ADD、6=SUB、8=DIV）：

```text
tokens [5, 0, 1] decode = ADD(RET,RET5) | solve_one = 13.0
tokens [6, 0, 1] decode = SUB(RET,RET5) | solve_one = 7.0
tokens [8, 0, 1] decode = DIV(RET,RET5) | solve_one = 3.3333333333333335
tokens [8, 1, 0] decode = DIV(RET5,RET) | solve_one = 0.3
```

`SUB(RET, RET5)` 得到 `7`（不是 `-7`），`DIV(RET, RET5)` 得到 `10/3`（不是 `0.3`），顺序正确。

真正的注意点：

- **两套约定容易在复制代码时混淆**：若有人把主流程 `vm.py` 的 `args.reverse()` 复制进 `times.py`，SUB/DIV 就会算反；反过来把 `times.py` 的写法搬进后缀求值器，也会算反。仓库里同时存在两套方向，应当在 `OPS_CONFIG` 旁注明“前缀/后缀”，最好共用同一套解释器；
- `solve_one` 末尾判断 `len(stack) >= 1` 而非 `== 1`：对完整的公式，`stack` 只有一个结果，配合 `done_mask` 的填充 token（反转后位于栈底）也仍取到最后的公式结果；但若序列非法留有多个运算结果（比如两个独立表达式），它会静默取 `stack[-1]`，不报错；
- `except:` 没有指定异常类型，会把代码 bug 也吞成 `None`。

## 训练与 Sortino 奖励

`DeepQuantMiner.train`（`times.py:304-362`）与主流程结构一致，但细节不同：

| 维度 | 主流程 `engine.py` | `times.py` |
|------|-------------------|-----------|
| batch × steps | 8192 × 1000 | 1024 × 400 |
| 公式长度 | 12 | 8 |
| 动作掩码 | 无 | `open_slots` 掩码（不完整） |
| 采样时模型 | `train()` 未显式切换，dropout 生效 | 同左（未调用 eval） |
| 非法奖励 | -5 | -1（默认值），合法亏损最低可到 -3 |
| 评分 | `MemeBacktest` 中位数 fitness | Sortino 类指标（见下） |
| 优势 | `(r - mean) / (std + 1e-5)` | `r - mean`（不除标准差） |
| 更新 | 每次一步，无梯度裁剪 | 每次一步，无梯度裁剪 |
| 模型保存 | 只存最优公式 token | 只在内存保存 `best_formula_tokens`，不写文件 |

`DeepQuantMiner.backtest`（`times.py:252-303`）的评分逻辑：

```python
sig = torch.tanh(f)
pos = torch.sign(sig)

turnover = torch.abs(pos - torch.roll(pos, 1))
if turnover.numel() > 0:
    turnover[0] = 0.0
...
pnl = pos * target - turnover * COST_RATE
...
mu = pnl.mean()
std = pnl.std() + 1e-6
downside_returns = pnl[pnl < 0]
if downside_returns.numel() > 5:
    down_std = downside_returns.std() + 1e-6
    sortino = mu / down_std * 15.87
else:
    sortino = mu / std * 15.87

# 惩罚项
if mu < 0: sortino = -2.0
if turnover.mean() > 0.5: sortino -= 1.0
if (pos == 0).all(): sortino = -2.0
rewards[i] = sortino
return torch.clamp(rewards, -3, 5)
```

几个显著区别：

1. **仓位是 `±1` 而不是 `{0, 1}`**：`tanh(f)` 的值域是 `(-1, 1)`，`sign(tanh(f))` 几乎总是 `±1`（除非 `f == 0`），所以模型实际上一直在做多/做空满仓，没有“空仓”选项（`(pos == 0).all()` 几乎不会发生），只靠换手成本惩罚过度交易；
2. **Sortino 年化**：`mu / down_std * 15.87`（`sqrt(252) ≈ 15.87`），把日频均值/标准差年化；只对收益为负的部分求波动，衡量下行风险；
3. **评分只看前 80% 数据**（`target = self.engine.target_oto_ret[:split]`），后 20% 留给 `final_reality_check`；
4. **奖励截断 `[-3, 5]`**，避免单个极端公式产生过大梯度；
5. **非法 -1 vs 合法亏损 -2/-3** 的排序问题；此外 `torch.clamp(rewards, -3, 5)` 会把低于 -3 的也压到 -3，进一步压缩差异；
6. 训练循环里每步都 `for k, v in OP_ARITY_MAP.items(): arity_tens[k] = v` 重新构建 arity 张量（虽然每次循环都重复），小问题但可以提到公共张量；`seqs` 不 `detach`（`tokens` 本身是采样结果，`log_probs` 保留图，`seqs` 仅用于解码，不参与梯度），无影响。

## 严格 OOS 复盘

`final_reality_check`（`times.py:376-462`）用后 20% 数据做样本外评估：

1. `decode()` 把 `best_formula_tokens` 转成可读公式字符串；
2. `factor_all = miner.solve_one(best_formula_tokens)` 在整个数据上求该公式的因子值，再切出 `test_factors = factor_all[split:]`；
3. 信号 `signal = np.tanh(test_factors)`，仓位 `position = np.sign(signal)`；
4. 换手与每日收益：

   ```python
   turnover = np.abs(position - np.roll(position, 1))
   turnover[0] = 0
   daily_ret = position * test_ret - turnover * COST_RATE
   ```

5. 绩效指标：

   ```python
   equity = (1 + daily_ret).cumprod()
   total_ret = equity[-1] - 1
   ann_ret = equity[-1] ** (252/len(equity)) - 1
   vol = np.std(daily_ret) * np.sqrt(252)
   sharpe = (ann_ret - 0.02) / (vol + 1e-6)
   dd = 1 - equity / np.maximum.accumulate(equity)
   max_dd = np.max(dd)
   calmar = ann_ret / (max_dd + 1e-6)
   ```

6. 打印日期范围、年化收益、年化波动、Sharpe、最大回撤、Calmar，并画净值曲线保存到 `strategy_performance.png`。

值得肯定的是：有明确的时间切分、样本外复盘、交易成本、完整的风险指标（年化收益/波动/最大回撤/Calmar）和可视化输出；这比主流程连 train/val 都不分的做法严谨。

但这段复盘有几个值得指出的问题：

- **全样本归一化泄漏**：`DataEngine.load` 里的 `robust_norm` 用了整个序列（含测试段）的 median/MAD，测试集的“标准化参数”来自未来；
- **年化基准日频细节**：`ann_ret = equity[-1] ** (252/len(equity)) - 1` 假设一年 252 个交易日，合理；但期间可能有停牌/缺失日（`ffill` 填充后按交易日数算）需要确认数据已经对齐；
- **基准标签错配**：`bench_ret = test_ret` 实际是同一个 ETF 的 Open-to-Open 收益（买入持有基准），但图例写成了 `Benchmark (CSI 300)`；`511260.SH` 是国债 ETF，不是沪深 300；
- **限价/停牌检查没有实现**：注释说“检查涨跌停/停牌”，变量 `raw_close`、`raw_open_next` 定义了但没有参与过滤，最后自己注释承认“这里做个简单近似/稍微错位”；
- **`rolling_mean_factor` 计算了但未使用**：`rolling_mean_factor = pd.Series(test_factors).rolling(3).mean()...` 后没有用于信号，属于死代码；
- **`total_ret` 计算后没有打印**：打印的是年化收益，`total_ret` 未被使用；
- **短样本年化放大**：若测试集长度较短，`equity[-1] ** (252/len)-1` 会放大估计；应当报告样本长度和置信区间/分年表现；
- **没有滑点/冲击模型**：只有 5 bps 固定成本，ETF 真实交易还有买卖价差、冲击成本；但作为日频择时原型，固定成本是可接受的简化；
- **没有统计显著性检验**（t 统计量、bootstrap）。

总体来说，`times.py` 的研究流程比主流程更完整（OOS、风险指标、可视化），但受限于全局归一化和缺少停牌处理。

## lord/experiment.py：LoRD 的格罗金实验

## 实验设置与指标

### 任务与动机

主流程的 LoRD 正则（第五篇）来自这个脚本的实验。它选了一个经典 study 任务：**modular addition**——给定 `(i, j, p)`，预测 `(i + j) mod p`；取质数 `p = 113`，输入共 `113 × 113 = 12,769` 个样本，随机打乱后按 `train_frac` 切分训练/验证。这类小模型在小数据上长时间训练会出现 **grokking** 现象：训练损失早已降到接近 0，验证准确率却会在很久之后突然跳到接近 100%。

`lord/experiment.py` 想验证的假设是：LoRD 作为低秩正则，可能通过压低 attention QK 权重的有效秩，加快 grokking 或改变模型的泛化机制。

### 模型与训练

- `ModelConfig`（`lord/experiment.py:59-66`）：`vocab_size=114`（数字 0–112 共 113 个 + 等号 token `p=113`）、`dim=128`、`depth=2`、`heads=4`、`mlp_dim=512`、`use_qk_norm=True`；
- `Transformer`（`:108-136`）：
  - `nn.Embedding(114, 128)` + 可学习 `pos_embedding`（长度 3，因为输入恰好 `[i, j, eq]`）；
  - 每层：`RMSNorm → Attention → 残差`、`RMSNorm → MLP(SiLU) → 残差`；
  - 最后一层后 `norm_final`，取 `x[:, -1, :]`（等号位置的输出）经 `lm_head` 预测结果类别；
  - 注意力没有 causal mask（3 个 token 的全注意力，等号 token 也能看到 i/j，是合适的）；
- `Attention`（`:76-106`）：手写 `q_proj/k_proj/v_proj/o_proj` 四个 `Linear(128, 128)`，Q/K 上可选 RMSNorm，然后 reshape 成 4 头做点积 attention；
- `RMSNorm`（`:68-74`）：

  ```python
  class RMSNorm(nn.Module):
      def __init__(self, dim):
          super().__init__()
          self.scale = dim ** 0.5
          self.g = nn.Parameter(torch.ones(dim))
      def forward(self, x):
          return F.normalize(x, dim=-1) * self.scale * self.g
  ```

  这是 RMSNorm 的等价写法：`F.normalize(x) * sqrt(dim) = x / (||x|| / sqrt(dim)) = x / RMS(x)`，再乘可学习 `g`；省略了 eps 的平滑作用（`F.normalize` 内置的 1e-12 只在零向量时生效）；
- `ModularAdditionDataset`（`:138-148`）：`random.seed(42); random.shuffle(data)` 固定切分；`train_frac` 控制训练集比例（默认 0.5，网格搜索 0.3–0.8）；
- `train_run`（`:160-236`）：
  - 基线 `L2`：`AdamW(model.parameters(), lr=1e-3, weight_decay=decay_val)`，所有参数做普通 L2；
  - 实验 `LowRank`：把 `q_proj`/`k_proj` 参数拆出，`weight_decay=0.0`，其余 `weight_decay=0.1`；同时用 `NewtonSchulzLowRankDecay(decay_rate=decay_val, target_keywords=["q_proj", "k_proj"])` 在每步 `optimizer.step()` 后做 LoRD；
  - 训练 `batch_size=512`，验证 `1024`，每 200 步评估一次验证准确率和 `get_stable_rank(model)`；
  - 验证准确率 `> 0.99` 连续两次就提前停止；
  - 返回 `max_val_acc, history, model`，`history = {'step', 'val_acc', 'rank'}`。

### 三个实验模式

1. **phase_diagram**（`:238-273`）：在 `train_frac ∈ {0.3, 0.4, 0.5, 0.6, 0.7, 0.8}` × `decay_rate ∈ {1e-4, 5e-4, 1e-3, 5e-3, 1e-2, 5e-2}` 的网格上，分别跑 L2（`rate * 10` 缩放对齐）和 LowRank，画两张热力图（验证准确率 vs 衰减强度 vs 训练数据比例），保存 `phase_diagram.png`；`--mode phase_diagram` 时强制 `steps=2500`；
2. **mechanism**（`:275-363`，默认）：在 `train_frac=0.5` 下训练 L2（0.1）和 LowRank（0.005）两个模型，画 4 组图：
   - 验证准确率曲线（Grokking Speed）；
   - QK 参数的稳定秩演化（`sum(σ²) / max(σ)²`，即前文 StableRank 定义）；
   - 第一层 `q_proj` 的奇异值谱（归一化后 log 坐标）；
   - 第一层 head 0 的注意力模式热图（手工算 `Q K^T / sqrt(head_dim)` 后 softmax）；
   保存 `mechanism_analysis.png`；
3. 命令行：`--mode {phase_diagram,mechanism}`、`--steps`（默认 4000）、`--device`（默认 CUDA 可用则 CUDA，否则 CPU）。

实验的原始想法很有价值：**用合成任务的可控性和可解释指标（准确率、稳定秩、奇异值谱、attention 图）来验证一个正则化方法的作用机制**，而不是只在真实任务上看最终分数。这也是主流程引入 LoRD 的动机来源。

## 重复实现与差异

`lord/experiment.py` 和 `model_core/alphagpt.py` 里各有一份 `NewtonSchulzLowRankDecay`，逐行对比可以发现：

| 细节 | `model_core/alphagpt.py` | `lord/experiment.py` |
|------|--------------------------|----------------------|
| 保存的参数 | `(name, param)` 列表，支持关键词过滤 | 只保存 `param`，在构造时已过滤 |
| 过滤条件 | 关键词 + `requires_grad` + `ndim == 2` | 同上，但 `target_keywords` 为空时会匹配全部 2D |
| 转置后 `eye` 大小 | `torch.eye(X.shape[-1], ...)` | `torch.eye(min(r, c), device=X.device)`（没有 `dtype=X.dtype`） |
| 非方阵行为 | 正确（转置后 `X` 形状 `(c, r)`，`Y.T @ Y` 是 `(r, r)`，`X.shape[-1] == r`） | **有 bug**：若原始 `r > c`，转置后变量 `r, c` 没更新，`min(r, c) = c`，但 `Y.T @ Y` 是 `(r, r)`，`I` 是 `(c, c)`，形状不匹配 |
| `@torch.no_grad()` | 有 | 有 |
| dtype 还原 | `Y.to(orig_dtype)` | `Y.to(orig_dtype)` |

实验脚本里恰好所有目标权重（`q_proj/k_proj` 都是 `Linear(128, 128)`）都是方阵，所以这个 bug 没有触发；主流程里的 `attention.in_proj_weight` 形状 `(192, 64)` 是非方阵，转置后必须用 `X.shape[-1]` 而不是 `min(r, c)`，主流程版本修掉了这个问题。这再次说明“复制实现”的危险：同一段代码在两个地方漂移，一个修了一个没修。

另外实验里的 `RMSNorm` 写法与主流程 `RMSNorm` 不同但等价（见上）；实验里的 attention 没有 causal mask（符合任务），主流程有 causal mask；实验里的 `q_proj/k_proj` 命名规范使 LoRD 能正确命中，主流程用 `nn.MultiheadAttention` 的内部命名导致监控匹配不到（第五篇）。

## 三个模型版本对比

仓库里一共有三套独立的模型/训练实现：

| 维度 | `model_core/` 主流程 | `times.py` | `lord/experiment.py` |
|------|---------------------|-----------|---------------------|
| 任务 | 生成公式（18 类 token） | 生成公式（16 类 token） | 模加法分类（114 类） |
| 数据 | Birdeye meme 币 1m OHLCV | Tushare ETF 日线 | 合成数据 `(i+j) mod 113` |
| 输入 | token 序列（BOS 0 + 最多 12；后缀求值） | token 序列（BOS 0 + 最多 8；前缀求值） | 3 token `[i, j, eq]` |
| 模型 | LoopedTransformer + MTPHead + SwiGLU + QKNorm（未用） | `TransformerEncoderLayer` + LayerNorm + actor/critic | 手写 Transformer + QK-Norm + MLP(SiLU) |
| 公式方向 | 后缀（postfix） | 前缀（prefix） | 无（直接分类） |
| 语法约束 | 无，奖励学习 | `open_slots` 掩码（不完整） | 固定长度 3，无需掩码 |
| 训练 | REINFORCE + batch 归一化 advantage | REINFORCE（减均值不除标准差） | 监督交叉熵 |
| 奖励/损失 | `MemeBacktest` median fitness | Sortino 类 + 换手惩罚 | 交叉熵；评估验证准确率 |
| 正则 | LoRD（关键词 attention/qk_norm） | AdamW weight_decay=1e-5 | L2 vs LoRD（q_proj/k_proj）|
| 持久化 | `best_meme_strategy.json` + history | 仅内存 | 无（仅画图） |

三套实现共享“小 Transformer + 生成/预测离散 token”的思路，但代码没有复用：词表、生成方向、奖励、正则、模型结构全部独立。对研究仓库来说这能快速试错，但成本是每修一个 bug 要改三处，且很容易在复制时引入漂移（`eye` 维度就是例子）。合理的方向是把通用的 `StackVM`/语法掩码/Transformer block 抽成共享模块，论文式实验脚本只保留任务与奖励配置。

## 骨架代码：修正后的可行掩码

把 `times.py` 的掩码条件改成“选择后槽位必须在剩余步数内可填完”：

```python
def feasible_mask(open_slots: int, remaining_steps: int,
                  arities: list[int]) -> list[bool]:
    """arities: 每个 token 的元数，特征为 0，算子为 1/2/3。
    remaining_steps 含当前步。返回允许选择的 token 列表。
    """
    n = len(arities)
    if open_slots == 0:
        return [i == 0 for i in range(n)]          # 已结束：只允许 pad 特征 0

    allowed = [False] * n
    for i, k in enumerate(arities):
        slots_after = open_slots - 1 + k
        # 选完后还剩 remaining_steps - 1 步，每一步最多填 1 个槽位
        if 0 <= slots_after <= remaining_steps - 1:
            allowed[i] = True
    return allowed

# 对应的槽位更新（与 times.py 相同）：
# if open_slots == 0: delta = 0
# elif tok < n_features: delta = -1
# else: delta = arity[tok] - 1
```

按这个条件（特征 5 个、1 元算子 7 个、2 元算子 4 个、`MAX_SEQ_LEN=8`）枚举，允许的序列数为 105,178,800 条，全部以 `open_slots == 0` 结束，不会出现半成品（原掩码的 150,931,780 条中有 45,752,980 条不完整）。

如果要同时支持前缀和后缀两种生成方向，建议只保留一种，或者在 `OPS_CONFIG` 旁明确标注方向，并为求值器写覆盖 SUB/DIV/GATE 的单元测试：

```python
# 前缀求值（times.py 的 solve_one 等价写法，已验证 SUB/DIV 顺序）
def eval_prefix(tokens, features, ops, feats, arity):
    stack = []
    for t in reversed(tokens):
        if t < len(feats):
            stack.append(features[t])
        else:
            k = arity[t]
            if len(stack) < k:
                raise ValueError("underflow")
            args = [stack.pop() for _ in range(k)]   # 前缀反转后：先弹出左操作数
            stack.append(ops[t](*args))
    if len(stack) != 1:
        raise ValueError("invalid formula")
    return stack[0]
```

（这里的前提是 `ops` 的 callable 按 `args[0], args[1]` 的顺序接收左、右操作数；和主流程的后缀求值器相比，少一次 `args.reverse()`。）

## 本篇小结

- 仓库里有两份独立研究脚本：`times.py`（A 股 ETF 择时，单文件 468 行）和 `lord/experiment.py`（模 113 加法的 grokking / LoRD 实验，379 行），都不被主流程引用。
- `times.py` 的亮点：**用 `open_slots` 槽位记账做前缀语法的动作掩码**，把语法正确性从奖励学习变成采样约束；有 80/20 时间切分的样本外复盘和年化收益/波动/Sharpe/最大回撤/Calmar 指标。
- `times.py` 的问题：掩码条件 `open_slots >= remaining_steps` 对 2 元算子不充分（纯 Python 复算的 `[9×6, 5, 0]` 例子每一步都被允许却最终留下 1 个空槽）；全样本 `robust_norm` 导致前视；非法公式奖励 -1 高于合法亏损公式 -2/-3；OOS 脚本中基准标签写成 CSI 300 但实际是 ETF 自身收益；限价/停牌检查是未实现的占位；`rolling_mean_factor`、`total_ret`、`raw_close/raw_open_next` 等死代码。
- 求值顺序：`times.py` 的“反转前缀 + 不 `reverse()` 参数”是**正确的**（纯 Python 复算 `SUB(RET, RET5)=7`、`DIV(RET, RET5)=3.333`）；主流程的“后缀 + `args.reverse()`”也是正确的；两套约定相反，复制代码时极易改错，应统一或写明方向并加测试。
- `lord/experiment.py` 用模 113 加法的 grokking 实验对比 L2 与 LoRD，画学习速度、稳定秩、奇异值谱、attention 热图，是该正则的想法来源；其 `NewtonSchulzLowRankDecay` 的 `eye(min(r, c))` 在非方阵输入时有形状 bug（实验中恰好都是 128×128 方阵），主流程已修正为 `eye(X.shape[-1])`。
- 三个模型版本（主流程 / `times.py` / `lord/experiment.py`）互不复用，各有各的词表、训练和评估；共享抽取与统一公式方向是后续值得做的工程整理。

下一篇收尾：[（十）模式提炼、测试缺口与上线前检查清单](10-code-patterns-and-review.md)。
