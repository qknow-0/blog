# AlphaGPT 源码阅读（四）：六个因子、一个面板张量与看不见的归一化

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（4/10）。
> 说明：特征工程模块是纯 PyTorch 张量运算，本文静态阅读源码，并用算术估算张量尺寸；未在 GPU 上实际运行。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：体检报告与全年级排名](#生活比喻体检报告与全年级排名)
- [面板张量：数据在内存里长什么样](#面板张量数据在内存里长什么样)
- [六个主特征逐个拆](#六个主特征逐个拆)
- [优秀代码：MemeIndicators 向量化指标](#优秀代码memeindicators-向量化指标)
- [优秀代码：FeatureEngineer 的共享入口](#优秀代码featureengineer-的共享入口)
- [局限](#局限)
- [三个时间轴陷阱](#三个时间轴陷阱)
- [备选的 12 因子系统为什么没接线](#备选的-12-因子系统为什么没接线)
- [骨架代码：因果版特征归一化](#骨架代码因果版特征归一化)
- [本篇小结](#本篇小结)

## 一句话概括

`FeatureEngineer` 把 `CryptoDataLoader` 准备好的 7 个 `[tokens, time]` 原始面板（open/high/low/close/volume/liquidity/fdv）压成 6 个特征，堆成形状 `[tokens, 6, time]` 的张量；`StackVM` 用 `feat_tensor[:, token, :]` 按第二个维度取特征，因此**特征顺序就是 token ID 0–5**。训练目标和实盘推理都读这张张量。

这一篇把六个因子的公式拆开，再重点讨论三个容易被忽略的时间轴问题：`torch.roll` 的循环回绕、全样本归一化的前视、以及零填充带来的开头偏差。

## 生活比喻：体检报告与全年级排名

想象学校给学生出一份“运动能力评估报告”：

- **原始测量**（`ohlcv` + `liquidity` + `fdv`）：身高、体重、肺活量、50 米跑成绩、出勤率；
- **六项指标**（`MemeIndicators`）：BMI、肺活量体重比、短跑爆发力、心率恢复加速度、身高偏离同龄均值的程度、锻炼时长；
- **标准分**（`robust_norm`）：把每项指标减去中位数、再除以 MAD（中位数绝对偏差），限制在 ±5 分以内。

问题出在最后一步：如果老师用**整个学期**（包括期末考试之后的数据）的中位数和 MAD 来给开学第一周的分数做标准化，那么“开学第一周的标准分”其实偷看了未来的全年级分布。这就是 AlphaGPT 的 `robust_norm` 正在做的事。

## 面板张量：数据在内存里长什么样

```mermaid
flowchart LR
    DB[("tokens / ohlcv")] --> PIVOT["pivot: [tokens, time] × 7 列"]
    PIVOT --> IND["MemeIndicators<br/>6 个指标"]
    IND --> NORM["robust_norm<br/>median / MAD（全时间轴）"]
    NORM --> STACK["torch.stack(dim=1)"]
    STACK --> FEAT["feat_tensor<br/>[tokens, 6, time]"]
    FEAT --> VM["StackVM<br/>feat_tensor[:, token, :]"]
    PIVOT --> TARGET["target_ret<br/>log(open[t+2] / open[t+1])"]
```

`CryptoDataLoader.load_data`（`model_core/data_loader.py:15-51`）先把 SQL 查出的长表按 `time` 为行、`address` 为列做 pivot：

```python
# model_core/data_loader.py:31-35
def to_tensor(col):
    pivot = df.pivot(index='time', columns='address', values=col)
    pivot = pivot.reindex(columns=self.addresses)
    pivot = pivot.fillna(method='ffill').fillna(0.0)
    return torch.tensor(pivot.values.T, dtype=torch.float32, device=ModelConfig.DEVICE)
```

转置后每个原始列变成 `[tokens, time]`，7 列放在 `raw_data_cache` 字典里：

```text
raw_data_cache:
  open/high/low/close/volume/liquidity/fdv : [tokens, time]

feat_tensor = FeatureEngineer.compute_features(raw_data_cache)
  → [tokens, 6, time]

target_ret:
  → [tokens, time]   # log(open[t+2] / (open[t+1] + 1e-9))，最后两列置 0
```

这样排列的原因是 `StackVM` 的索引方式：

```python
# model_core/vm.py:19
stack.append(feat_tensor[:, token, :])
```

`token` 作为第二个维度（特征维）的下标，0 是 `RET`、1 是 `LIQ_SCORE`……索引出来是 `[tokens, time]`。这要求**特征顺序与 `FEATURE_NAMES` 严格一致**——`torch.stack([...], dim=1)` 的数组顺序就是 token 顺序。

三个维度分别表示：

| 维度 | 含义 | 谁在变 |
|------|------|--------|
| 第 0 维 `tokens` | 候选代币（训练最多 500，实盘最多 300） | 每次 `load_data(limit_tokens=...)` |
| 第 1 维 `features` | 6 个特征（= vocab 的 0–5） | 固定，与 `FEATURE_NAMES` 绑定 |
| 第 2 维 `time` | 按 1 分钟 K 线排列的时间 | 由 `HISTORY_DAYS` 与交易所覆盖决定 |

### 张量有多大

假设每个 token 都拿到完整 7 天、1 分钟一根的 K 线：`7 × 24 × 60 = 10,080` 个时间点。按 float32（4 字节）估算：

| 对象 | 训练（500 token） | 实盘（300 token） |
|------|------------------:|------------------:|
| 单个 `[tokens, time]` 张量 | 500×10080×4 = 20.16 MB | 300×10080×4 = 12.10 MB |
| 7 个原始面板 | 141.12 MB | 84.67 MB |
| 6 个特征面板 | 120.96 MB | 72.58 MB |
| `target_ret` | 20.16 MB | 12.10 MB |
| **合计（约）** | **282.24 MB** | **169.34 MB** |

这还没算 pandas `pivot` 阶段的 DataFrame：宽表每列是 `[time, tokens]` 的 float64，单列就是 500×10080×8 = 40.32 MB，7 列加中间副本会更高。实盘循环每 60 秒重新 `load_data(limit_tokens=300)` 一次，这 170 MB 左右的张量每次都要重建并上传到 `ModelConfig.DEVICE`（有 GPU 时是 GPU），这是 `StrategyRunner` 中一个非常重的同步步骤（第七篇详述）。

另外 `fillna(method='ffill')` 在 pandas 2.2 起已被弃用（新版本应写 `pivot.ffill()`）；如果某代币上市晚、前几分钟没有数据，`ffill` 之后接 `fillna(0.0)` 会把缺失段填成 0，`liquidity=0` 在回测中会被 `is_safe` 直接过滤。

## 六个主特征逐个拆

定义在 `model_core/factors.py:158-193`，每个特征的公式、来源与归一化方式如下（`c/o/h/l/v/liq/fdv` 分别是 close/open/high/low/volume/liquidity/fdv 张量，形状 `[tokens, time]`）：

| # | 特征名 | 代码公式 | 金融含义 | 公式后处理 | 大致范围 |
|---|--------|---------|---------|-----------|---------|
| 0 | `RET` | `log(c / (roll(c,1) + 1e-9))` | 1 周期对数收益 | `robust_norm` | 归一化后 `[-5, 5]` |
| 1 | `LIQ_SCORE` | `clamp(liq / (fdv + 1e-6) * 4, 0, 1)` | 流动性相对 FDV 的健康度；比值 25% 即封顶 1 | 无额外归一化 | `[0, 1]` |
| 2 | `PRESSURE` | `tanh(3 * (c - o) / (h - l + 1e-9))` | K 线实体占振幅的比例，近似买压/卖压 | 无额外归一化 | `[-1, 1]` |
| 3 | `FOMO` | `clamp((v - v_prev)/(v_prev + 1) - Δ前值, -5, 5)` | 成交量变化率的再变化，衡量追涨情绪加速 | `robust_norm` | 归一化后 `[-5, 5]` |
| 4 | `DEV` | `(c - MA20(c)) / (MA20(c) + 1e-9)` | 价格偏离 20 周期均线的程度 | `robust_norm` | 归一化后 `[-5, 5]` |
| 5 | `LOG_VOL` | `log1p(v)` | 对数成交量，压缩量级 | `robust_norm` | 归一化后 `[-5, 5]` |

几个实现细节：

- `RET` 的对数收益用 `c / (roll(c, 1) + 1e-9)`；`roll` 把最后一个时间点卷到第一个位置，所以 `t=0` 的“前一个 close”是**最后一天**的 close（见后面的时间轴陷阱）。
- `LIQ_SCORE` 系数 `4.0` 是一种硬编码先验：流动性达到 FDV 的 25% 就认为“非常健康”。
- `PRESSURE` 不看成交量，只看蜡烛实体方向和上下影线；叫“买卖力量”是近似，不是真实的 taker buy/sell volume。
- `FOMO` 的 `window=5` 参数在函数体里没有使用（`fomo_acceleration(volume, window=5)`），实际只用 `roll(1)` 和 `roll(1)` 的差分。
- `DEV` 用零填充的 `unfold(1, 20, 1)` 计算 MA20，前 19 根的均线被零值拉低，因此前 19 根的 `dev` 会异常偏大（随后被 `robust_norm` 的 ±5 截断）。
- `LOG_VOL` 先 `log1p` 再 median/MAD 归一化；成交量分布通常重尾，这样比直接 z-score 稳。

### robust_norm 到底做了什么

```python
# model_core/factors.py:178-182
def robust_norm(t):
    median = torch.nanmedian(t, dim=1, keepdim=True)[0]
    mad = torch.nanmedian(torch.abs(t - median), dim=1, keepdim=True)[0] + 1e-6
    norm = (t - median) / mad
    return torch.clamp(norm, -5.0, 5.0)
```

- 对每个 token 沿时间维（`dim=1`）求**整个序列**的中位数 `median` 和中位数绝对偏差 `mad`；
- `norm = (t - median) / mad`，再截断到 `[-5, 5]`；
- 相比 `(x - mean) / std`，median/MAD 对极端值（拉盘、砸盘那几根 K 线）更不敏感；`nanmedian` 还允许输入里有 NaN。

## 优秀代码：MemeIndicators 向量化指标

### 源码

```python
# model_core/factors.py:19-45（节选，保留 4 个主流程使用的指标）
class MemeIndicators:
    @staticmethod
    def liquidity_health(liquidity, fdv):
        ratio = liquidity / (fdv + 1e-6)
        return torch.clamp(ratio * 4.0, 0.0, 1.0)

    @staticmethod
    def buy_sell_imbalance(close, open_, high, low):
        range_hl = high - low + 1e-9
        body = close - open_
        strength = body / range_hl
        return torch.tanh(strength * 3.0)

    @staticmethod
    def fomo_acceleration(volume, window=5):
        vol_prev = torch.roll(volume, 1, dims=1)
        vol_chg = (volume - vol_prev) / (vol_prev + 1.0)
        acc = vol_chg - torch.roll(vol_chg, 1, dims=1)
        return torch.clamp(acc, -5.0, 5.0)

    @staticmethod
    def pump_deviation(close, window=20):
        pad = torch.zeros((close.shape[0], window-1), device=close.device)
        c_pad = torch.cat([pad, close], dim=1)
        ma = c_pad.unfold(1, window, 1).mean(dim=-1)
        dev = (close - ma) / (ma + 1e-9)
        return dev
```

### 好在哪

- **全程张量运算，没有 Python 循环**：一次处理 `[tokens, time]` 全部数据，GPU 上一条算子就能算完一个因子；
- **输入输出形状稳定**：所有方法接收相同形状的列张量、返回同样 `[tokens, time]`，方便 `torch.stack` 拼接；
- **指标有界**：`clamp`/`tanh` 把大部分指标限制在固定范围，避免原始成交量的数量级（几美元到几百万美元）直接喂给后面的算子和归一化；
- **命名直接对应金融含义**：`liquidity_health`、`buy_sell_imbalance`、`pump_deviation` 一眼能看出在测什么，便于组会讨论；
- **rolling window 用 `unfold` 而不是 Python `for`**：`c_pad.unfold(1, window, 1)` 生成滑动窗口视图，最后 `mean(dim=-1)`，性能比逐时刻循环好得多。

### 模式

**Vectorized Feature Transform（向量化特征变换）**：把每条时间序列当作张量的一行，指标写成纯函数 `Tensor -> Tensor`，通过 `torch.stack` 组合成特征面板。与之配套的是 **Static Method Feature Library**（`MemeIndicators` 只有静态方法，不持有状态，方便复用和测试）。

### 骨架代码

```python
import torch

def rolling_mean(x: torch.Tensor, window: int) -> torch.Tensor:
    """对 [B, T] 的每个序列做末尾对齐的滑动均值；左端补 0。"""
    pad = torch.zeros((x.shape[0], window - 1), device=x.device, dtype=x.dtype)
    padded = torch.cat([pad, x], dim=1)
    return padded.unfold(1, window, 1).mean(dim=-1)

def liquidity_health(liquidity: torch.Tensor, fdv: torch.Tensor, cap: float = 0.25) -> torch.Tensor:
    return torch.clamp(liquidity / (fdv + 1e-6) / cap, 0.0, 1.0)

def robust_norm_global(x: torch.Tensor, clip: float = 5.0) -> torch.Tensor:
    median = torch.nanmedian(x, dim=1, keepdim=True)[0]
    mad = torch.nanmedian(torch.abs(x - median), dim=1, keepdim=True)[0] + 1e-6
    return torch.clamp((x - median) / mad, -clip, clip)
```

注意最后一个 `robust_norm_global` 是**对全程做统计**的版本，正是下面要讨论的陷阱；生产骨架应改成只看过去窗口。

## 优秀代码：FeatureEngineer 的共享入口

### 源码

```python
# model_core/factors.py:158-193
class FeatureEngineer:
    INPUT_DIM = len(FEATURE_NAMES)

    @staticmethod
    def compute_features(raw_dict):
        c = raw_dict['close']
        o = raw_dict['open']
        h = raw_dict['high']
        l = raw_dict['low']
        v = raw_dict['volume']
        liq = raw_dict['liquidity']
        fdv = raw_dict['fdv']

        ret = torch.log(c / (torch.roll(c, 1, dims=1) + 1e-9))
        liq_score = MemeIndicators.liquidity_health(liq, fdv)
        pressure = MemeIndicators.buy_sell_imbalance(c, o, h, l)
        fomo = MemeIndicators.fomo_acceleration(v)
        dev = MemeIndicators.pump_deviation(c)
        log_vol = torch.log1p(v)

        def robust_norm(t):
            median = torch.nanmedian(t, dim=1, keepdim=True)[0]
            mad = torch.nanmedian(torch.abs(t - median), dim=1, keepdim=True)[0] + 1e-6
            norm = (t - median) / mad
            return torch.clamp(norm, -5.0, 5.0)

        features = torch.stack([
            robust_norm(ret),
            liq_score,
            pressure,
            robust_norm(fomo),
            robust_norm(dev),
            robust_norm(log_vol)
        ], dim=1)

        return features
```

### 好在哪

- **训练与实盘共用同一函数**：`CryptoDataLoader.load_data` 和 `StrategyRunner` 都调用 `FeatureEngineer.compute_features`，特征定义只有一处，不会出现“训练用 A 公式、线上用 B 公式”的经典漂移；
- **显式读取 7 个原始列**：缺字段会立刻 `KeyError`，比 `.get(..., 0)` 更好排查上游缺列；
- **固定返回 6 维**：`torch.stack([... 6 项 ...], dim=1)`，与 `FEATURE_NAMES` 长度一致；`ModelConfig.INPUT_DIM = FORMULA_VOCAB.feature_count` 也引用同一常量；
- **输入输出契约清晰**：`raw_data: dict[str, Tensor[B,T]] -> Tensor[B,6,T]`，一个纯函数，方便在 notebook 里复现。

### 模式

**Shared Feature Function（共享特征入口）**：把特征计算收敛成一个无状态纯函数，训练、回测、实盘都调它。这个模式本身很好；问题不在组织方式，而在函数里隐含的时间依赖（下一节）。

### 局限

- `robust_norm` 在 `FeatureEngineer` 里嵌套定义了一份，`AdvancedFactorEngineer.robust_norm` 又作为方法定义了一份（代码重复，见后文）；
- 任何特征顺序变化都会改变 `torch.stack` 的通道顺序，所以修改这个列表等同于修改 token 编号（需要重训并升版本）；
- 没有对输出做 `nan_to_num`，上游若有 NaN 会一路带进 `torch.nanmedian`（`nanmedian` 可以跳过 NaN，但 `fomo` 的 `NaN` 经过减法后仍可能留下 NaN）。

## 三个时间轴陷阱

### 陷阱一：`torch.roll` 的循环回绕

`torch.roll(c, 1, dims=1)` 的效果是把最后一个元素移到最前面：

```text
c        = [c0, c1, c2, ..., c_{T-1}]
roll(c,1)= [c_{T-1}, c0, c1, ..., c_{T-2}]
```

因此 `RET[0] = log(c0 / c_{T-1})`，也就是用**最后一天**的收盘价当作“第 0 天之前的价格”。`FOMO`（`roll(v,1)` 两次）、`AdvancedFactorEngineer` 里的 `volatility_clustering`、`momentum_reversal`、`relative_strength` 也有同样的问题。影响范围：

- 对于 10,080 根 K 线，只有 `t=0`（以及 `FOMO` 的 `t=0,1`）受影响，统计占比很小，不会显著改变训练结果；
- 但这是**结构性的前视**，在回测/单元测试里应该被消除；若把 `HISTORY_DAYS` 缩短（例如只取最近 60 根做线上推理），边界占比会变大；
- 反例是 `ops.py` 的 `_ts_delay`，它用“左侧补 0”而不是 roll，明确避免了回绕；`data_loader` 的 `target_ret` 用 `roll(op, -1)` 后把最后两列置 0，也正确处理了边界。

修正：用 `torch.cat([zeros_like(c[:, :1]), c[:, :-1]], dim=1)`（shift 1）代替 `roll`，并接受首值 0/NaN。

### 陷阱二：全样本 `robust_norm` 的前视

`robust_norm(t)` 对每个 token 沿 `dim=1`（整条时间轴）计算中位数和 MAD：

```text
median_i = median_t( t[i, 0..T-1] )
mad_i    = median_t( |t[i, t] - median_i| )
norm[i, t] = clamp( (t[i, t] - median_i) / mad_i, -5, 5 )
```

`norm[i, t]` 的值依赖 `t[i, 0..T-1]` 全体——也就是说，回测第 `t` 根 K 线时用到了未来 `T-t` 根的信息。这和“用今天的流动性回填历史”是同一类问题，只是更隐蔽，因为它发生在特征计算内部。

此外还有**线上漂移**：实盘每轮重新调用 `load_data`，随着新 K 线进来，整个 7 天窗口的 median/MAD 会变化，同一根历史 K 线的特征值会随之改变；训练时模型见过的是“某个完整窗口”的归一化结果，线上看到的是“每次滑动的窗口”结果，分布不完全一致。

修正思路：

1. **训练时**：用训练区间（前 80%）的 median/MAD 拟合并保存 scaler，对训练/验证/测试统一变换；或使用**因果滚动**统计（只看 `t` 之前 `W` 根）；
2. **实盘时**：加载训练时保存的 scaler（或在线只保留最近窗口的滚动统计），不要每轮重算全历史；
3. 写一条测试：扰动未来 K 线，断言过去时刻的特征不变。当前的 `robust_norm` 会失败，这正好是一张“防前视回归测试”。

### 陷阱三：零填充与窗口对齐

- `pump_deviation`（`window=20`）用 19 个零在左边补齐，前 19 根的 MA20 被零拉低 → `dev` 偏大（之后 robust_norm 截断到 ±5，实际上前 19 根几乎都是 ±5 饱和值）；
- `volatility_clustering`（`window=10`）、`momentum_reversal`（`window=5`）、`relative_strength`（`window=14`）同样左补零；
- 对 10,080 根序列占比 < 0.2%，不影响大局；但如果以后把窗口缩短或做短序列回测，需要显式屏蔽 warm-up 区间（返回 NaN 并在评分时跳过）。

另外 `target_ret` 的对齐值得肯定：

```python
# model_core/data_loader.py:46-50
op = self.raw_data_cache['open']
t1 = torch.roll(op, -1, dims=1)
t2 = torch.roll(op, -2, dims=1)
self.target_ret = torch.log(t2 / (t1 + 1e-9))
self.target_ret[:, -2:] = 0.0
```

特征在 `t` 时刻使用 `close[t]`（收盘后可得），目标收益是 `log(open[t+2]/open[t+1])`（下一根开盘买入、再下一根开盘卖出），**信号与成交时间错开一根 K 线**，避免了“用同一根 K 线的 close 成交”的经典前视。最后两列通过 `[:, -2:] = 0.0` 清掉 `roll` 的回绕值，这个边界处理是对的（对比因子里直接 `roll(c,1)` 没处理）。

## 备选的 12 因子系统为什么没接线

`model_core/factors.py` 后半部分还有一套更复杂的 `AdvancedFactorEngineer`（`factors.py:95-155`），把特征扩展到 12 维：

| 附加特征 | 计算（`compute_advanced_features`） | 归一化 |
|---------|--------------------------------------|--------|
| `vol_cluster` | 对数收益平方的 10 周期滚动均值开根号 | `robust_norm` |
| `momentum_rev` | 5 周期收益率之和与前值异号则为 1，否则 0 | 无（0/1） |
| `rel_strength` | 类似 RSI：14 周期平均涨幅/平均跌幅，映射到 `[-1, 1]` | `robust_norm` |
| `hl_range` | `(high - low) / close` | `robust_norm` |
| `close_pos` | `(close - low) / (high - low)` | 无（`[0,1]`） |
| `vol_trend` | 成交量相对前值的变化率 | `robust_norm` |

同时还有：

- `RMSNormFactor` 类（`factors.py:7-16`）被 `AdvancedFactorEngineer.__init__` 实例化成 `self.rms_norm = RMSNormFactor(1)`，但 `compute_advanced_features` 从未使用；
- `AdvancedFactorEngineer.robust_norm` 与 `FeatureEngineer` 内部的 `robust_norm` 是两份重复实现；
- `vocab.py` 的 `FEATURE_NAMES` 只有 6 个，`CryptoDataLoader` 只调用 `FeatureEngineer.compute_features`，所以这 12 维特征**完全没有接入主流程**。

如果要启用它，不是改一个函数调用就完事：

1. 把 `FEATURE_NAMES` 扩成 12 个名字，并同步 `FeatureEngineer`（或改用 `compute_advanced_features`）；
2. `FORMULA_VOCAB.feature_count` 从 6 变成 12，所有算子 ID 整体后移 6；
3. 已训练的 `best_meme_strategy.json` 全部失效（旧 ID 会指向新特征/新算子），必须重新训练并给策略文件加版本号；
4. `AdvancedFactorEngineer` 里不少因子直接复用了 `torch.roll` 和全样本归一化，前视问题比 6 因子版本更多，需要一起修。

这也解释了仓库里为什么有两套：实验性的 12 因子可能因为效果或复杂度没有启用，但代码留在仓库里容易让读者误以为它是生效的。本系列以实际接入的 `FeatureEngineer`（6 维）为准。

## 骨架代码：因果版特征归一化

如果要保留 6 个因子但消除前视，可以这样改（`x: [tokens, time]`）：

```python
import torch

def causal_robust_norm(x: torch.Tensor, window: int = 240, clip: float = 5.0) -> torch.Tensor:
    """只用当前时刻及之前 window 根 K 线的 median/MAD 做归一化。
    对 [B, T]：先把序列 pad 成 [B, T+window-1] 的滑窗，再 unfold。
    """
    B, T = x.shape
    pad = torch.zeros((B, window - 1), device=x.device, dtype=x.dtype)
    padded = torch.cat([pad, x], dim=1)
    windows = padded.unfold(1, window, 1)           # [B, T, window]
    med = torch.nanmedian(windows, dim=-1).values   # [B, T]
    mad = torch.nanmedian(torch.abs(windows - med.unsqueeze(-1)), dim=-1).values + 1e-6
    return torch.clamp((x - med) / mad, -clip, clip)

def shift1(x: torch.Tensor) -> torch.Tensor:
    """t 时刻取 t-1 的值；首元素补 0，避免 roll 的循环回绕。"""
    out = torch.zeros_like(x)
    out[:, 1:] = x[:, :-1]
    return out

def ret_feature(close: torch.Tensor, eps: float = 1e-9) -> torch.Tensor:
    return torch.log(close / (shift1(close) + eps))
```

要点：

- 用 `shift1` 而不是 `roll` 处理“上一时刻”，首元素留 0（或 NaN + mask），不引入未来值；
- 用**因果滑窗**（当前及之前 `window` 根）代替全样本 median/MAD；窗口开头仍是补零，可以用 warm-up mask 在评分时剔除；
- 线上和线下使用同一 `window`（或保存训练期 scaler），并在模型/策略 JSON 里记录 `feature_version`、`window`。

## 本篇小结

- 数据在内存里是 7 个 `[tokens, time]` 原始面板，经 `FeatureEngineer` 变成 `[tokens, 6, time]` 特征面板；token 0–5 对应 `RET/LIQ_SCORE/PRESSURE/FOMO/DEV/LOG_VOL`。
- 主特征是向量化、有界的：对数收益、流动性/FDV、蜡烛实体占比、量能加速度、20 周期均线偏离、对数成交量；median/MAD 归一化对极端值稳健。
- **好代码**：`MemeIndicators` 纯张量静态方法、`FeatureEngineer.compute_features` 训练/实盘共享、`torch.stack` 统一面板布局、target 用下一根开盘到再下一根开盘避免同 bar 前视。
- **三个陷阱**：`torch.roll` 在 `t=0` 回绕取到最后一根；`robust_norm` 用整条时间轴（含未来）做中位数/MAD，既前视又造成线上重算漂移；多个滚动窗口左补零导致前 N 根失真。
- 12 维 `AdvancedFactorEngineer` 未接线，还带未使用的 `RMSNormFactor` 和重复的 `robust_norm`；启用会改变 token 编号，必须版本化并重训。
- 任何特征顺序或数量变化都会破坏旧 `best_meme_strategy.json` 的语义，这是第一篇“公式契约无版本”的具体体现。

下一篇看写公式的模型：[（五）9 万参数的小 Transformer——循环层、三个任务头与 LoRD](05-model.md)。
