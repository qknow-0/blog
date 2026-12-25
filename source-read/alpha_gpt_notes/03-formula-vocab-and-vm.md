# AlphaGPT 源码阅读（三）：公式就是程序——18 个 token 的词表和栈式虚拟机

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（3/10）。
> 说明：StackVM 依赖 PyTorch 张量；本文的栈轨迹与合法性比例用等价的纯 Python 标量逻辑复算（不改变 token 顺序与栈语义），公式示例使用假设的特征值，不代表真实行情。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：计算器与一摞便签](#生活比喻计算器与一摞便签)
- [词表：从算子注册表派生](#词表从算子注册表派生)
- [18 个 token 一览](#18-个-token-一览)
- [算子实现：12 个张量操作](#算子实现12-个张量操作)
- [StackVM 怎么执行公式](#stackvm-怎么执行公式)
- [优秀代码：FormulaVocab 单一事实来源](#优秀代码formulavocab-单一事实来源)
- [优秀代码：StackVM 的失败安全](#优秀代码stackvm-的失败安全)
- [12 个 token 的合法率](#12-个-token-的合法率)
- [和 times.py 的公式语法对比](#和-timespy-的公式语法对比)
- [骨架代码：一个与框架无关的栈式解释器](#骨架代码一个与框架无关的栈式解释器)
- [本篇小结](#本篇小结)

## 一句话概括

AlphaGPT 的策略不是神经网络权重直接输出买卖信号，而是一个**离散公式**：模型每次生成 12 个 token，token 来自 18 个词的词表（6 个特征 + 12 个算子）。`StackVM` 把 token 序列当作后缀表达式（逆波兰式）在特征张量上求值，得到一个形状和特征一样的信号张量 `[tokens, time]`。

这一篇看三件事：词表怎么从算子表自动派生、算子具体算什么、栈式解释器为什么用“返回 None”而不是抛异常。

## 生活比喻：计算器与一摞便签

把 StackVM 想成一个只能做指定动作的收银员：

- 桌上有 6 个原料罐（特征）：`RET`、`LIQ_SCORE`、`PRESSURE`、`FOMO`、`DEV`、`LOG_VOL`；
- 墙上贴着 12 张操作说明（算子）：ADD、SUB、MUL、DIV、NEG……GATE、JUMP、DECAY 等；
- 一张配方纸条是从上往下读的指令：看到原料编号就把原料放到桌上（栈）；看到算子就按它需要的数量从桌上拿走原料，算完把结果放回桌上；
- **收尾时桌上必须恰好剩一个结果**。如果一个都没剩、剩多个，或者中途原料不够拿，配方就是非法的，收银员直接说“作废”（返回 `None`）。

这就是“栈式虚拟机”最朴素的样子。它没有变量、没有循环、没有条件跳转，只有“压栈”和“按元数弹栈”。这种限制让公式可穷举、可验证，也适合用语言模型（这里是自回归 Transformer）一个 token 一个 token 地写出来。

## 词表：从算子注册表派生

`model_core/vocab.py` 的整个文件只有 41 行，核心是：

```python
# model_core/vocab.py:6-13
FEATURE_NAMES = (
    "RET",
    "LIQ_SCORE",
    "PRESSURE",
    "FOMO",
    "DEV",
    "LOG_VOL",
)
```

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

词表不是手写的 `{"RET": 0, "ADD": 6, ...}`，而是**从 `OPS_CONFIG` 派生**：只要在 `ops.py` 里加一个算子，词表、`operator_offset`、`size` 自动跟着变。这种“注册表 → 派生视图”的做法能避免“加了算子但忘了改 vocab 编号”的经典 bug。

但要注意：它只保证**同一版本内**编号一致；一旦 `FEATURE_NAMES` 或 `OPS_CONFIG` 顺序变了，之前保存的 `best_meme_strategy.json` 里的整数 ID 就默默指向别的东西（第一篇已经提过）。所以“单一事实来源”是好的，但**编号一旦发布就是外部契约**，要版本化。

## 18 个 token 一览

按 `ops.py` 的 `OPS_CONFIG` 顺序展开，编号和含义如下（数字来自纯 Python 复算脚本，与源码顺序一致）：

| ID | 名称 | 类型 | 元数 | 张量语义（`x`、`y` 形状 `[B, T]`） | 输出范围/备注 |
|---:|------|------|-----:|----------------------------------|--------------|
| 0 | `RET` | 特征 | 0 | 特征矩阵第 0 行 | 对数收益，已 robust_norm |
| 1 | `LIQ_SCORE` | 特征 | 0 | 流动性/FDV 健康度 | `[0, 1]` |
| 2 | `PRESSURE` | 特征 | 0 | 买卖力量不平衡 | `[-1, 1]`（tanh） |
| 3 | `FOMO` | 特征 | 0 | 成交量加速度 | `[-5, 5]` 后 robust_norm |
| 4 | `DEV` | 特征 | 0 | 价格偏离 20 周期均线 | robust_norm 后 `[-5, 5]` |
| 5 | `LOG_VOL` | 特征 | 0 | `log1p(volume)` | robust_norm 后 `[-5, 5]` |
| 6 | `ADD` | 算子 | 2 | `x + y` | 逐元素 |
| 7 | `SUB` | 算子 | 2 | `x - y` | 逐元素 |
| 8 | `MUL` | 算子 | 2 | `x * y` | 逐元素 |
| 9 | `DIV` | 算子 | 2 | `x / (y + 1e-6)` | 分母加 epsilon |
| 10 | `NEG` | 算子 | 1 | `-x` | 逐元素 |
| 11 | `ABS` | 算子 | 1 | `abs(x)` | 逐元素 |
| 12 | `SIGN` | 算子 | 1 | `sign(x)` | `-1 / 0 / 1` |
| 13 | `GATE` | 算子 | 3 | `condition > 0 ? x : y` | 条件门控 |
| 14 | `JUMP` | 算子 | 1 | `relu(z - 3.0)`，`z` 为沿时间维的 z-score | `[0, +∞)`，极端跳变检测 |
| 15 | `DECAY` | 算子 | 1 | `x + 0.8 * delay1(x) + 0.6 * delay2(x)` | 时间衰减叠加 |
| 16 | `DELAY1` | 算子 | 1 | 右移 1 个时间步，左侧补 0 | 时间滞后 |
| 17 | `MAX3` | 算子 | 1 | `max(x, delay1(x), delay2(x))` | 近 3 步最大值 |

结构特点：

- **特征 ID 连续在前**（0–5），算子 ID 从 `operator_offset = 6` 开始；
- 算子元数混合：1 元（7 个）、2 元（4 个）、3 元（1 个，`GATE`）；
- 时间类算子（`JUMP`、`DECAY`、`DELAY1`、`MAX3`）天然需要 `[B, T]` 形状，沿 `dim=1` 做平移/滑窗；
- 特征本身已在 `FeatureEngineer` 中做过归一化，所以算子主要在 `[-5, 5]` 量级的特征上操作；但不是所有算子都会把结果重新 clip，比如 `MUL`/`ADD` 可能把值放大，最终训练阶段用 `sigmoid` 压回 `[0, 1]`。

## 算子实现：12 个张量操作

`model_core/ops.py` 只有 38 行，先定义 4 个需要 `torch.jit.script` 的辅助函数，再用一张表把名称、函数、元数绑在一起：

```python
# model_core/ops.py:3-23
@torch.jit.script
def _ts_delay(x: torch.Tensor, d: int) -> torch.Tensor:
    if d == 0: return x
    pad = torch.zeros((x.shape[0], d), device=x.device)
    return torch.cat([pad, x[:, :-d]], dim=1)

@torch.jit.script
def _op_gate(condition: torch.Tensor, x: torch.Tensor, y: torch.Tensor) -> torch.Tensor:
    mask = (condition > 0).float()
    return mask * x + (1.0 - mask) * y

@torch.jit.script
def _op_jump(x: torch.Tensor) -> torch.Tensor:
    mean = x.mean(dim=1, keepdim=True)
    std = x.std(dim=1, keepdim=True) + 1e-6
    z = (x - mean) / std
    return torch.relu(z - 3.0)

@torch.jit.script
def _op_decay(x: torch.Tensor) -> torch.Tensor:
    return x + 0.8 * _ts_delay(x, 1) + 0.6 * _ts_delay(x, 2)
```

```python
# model_core/ops.py:25-38
OPS_CONFIG = [
    ('ADD', lambda x, y: x + y, 2),
    ('SUB', lambda x, y: x - y, 2),
    ('MUL', lambda x, y: x * y, 2),
    ('DIV', lambda x, y: x / (y + 1e-6), 2),
    ('NEG', lambda x: -x, 1),
    ('ABS', torch.abs, 1),
    ('SIGN', torch.sign, 1),
    ('GATE', _op_gate, 3),
    ('JUMP', _op_jump, 1),
    ('DECAY', _op_decay, 1),
    ('DELAY1', lambda x: _ts_delay(x, 1), 1),
    ('MAX3', lambda x: torch.max(x, torch.max(_ts_delay(x,1), _ts_delay(x,2))), 1)
]
```

值得学习的点：

1. **名称、实现、元数三元组写在一起**：添加算子只需改这一处，vocab 和 VM 都从它派生；不存在“函数加了但元数没同步”的可能。
2. **用 `@torch.jit.script` 标量辅助函数**：`_ts_delay`、`_op_gate`、`_op_jump`、`_op_decay` 被 TorchScript 编译，和 eager 的 lambda 混用没问题；`torch.jit.script` 里不能直接用依赖 Python 特性的 lambda，所以把复杂一点的算子单独拆出来。
3. **数值保护**：`DIV` 加 `1e-6`；`JUMP` 的 std 加 `1e-6`；`StackVM` 里还有 `nan_to_num` 兜底。

要注意的细节：

- `_ts_delay` 左侧补 0：`d=1` 时 `t=0` 处得到 0，`t=1` 处得到 `x[0]`。这避免了 `roll` 的循环回绕，但会让开头几步的 `DECAY`/`JUMP`/`MAX3` 混入“人工零值”；对 7 天 1m 数据来说只有前 2 根 K 线受影响，可接受。
- `_op_jump` 的均值和标准差是在**整条时间序列**上算的（`dim=1`），包含未来信息；在回测里这又是一个前视点（不过它是算子定义的一部分，模型训练和实盘用同一算子，问题在于回测看到的 z-score 与当时实盘不同）。
- `GATE` 用 `(condition > 0).float()` 做门控；条件恰好为 0 时选 `y`。
- `MAX3` 是 `torch.max(x, torch.max(delay1, delay2))`，和字面的“近 3 步最大值”一致。
- 这些 lambda 无法被 `torch.jit.script` 序列化，但如果只是 eager 执行和简单 ONNX 导出没问题；要部署到 C++/移动端需要重写成 scripted 模块。

## StackVM 怎么执行公式

```mermaid
flowchart LR
    T["token 序列<br/>[2, 0, 3, 13, ...]"] --> L{"token < 6 ?"}
    L -->|"是：特征"| PUSH["压入 feat_tensor[:, token, :]"]
    L -->|"否：算子"| C{"栈深 ≥ arity ?"}
    C -->|"否"| NONE["返回 None"]
    C -->|"是"| POP["弹出 arity 个参数并 reverse<br/>调用 op_map[token]"]
    POP --> SAN["NaN/Inf → nan_to_num"]
    SAN --> PUSH
    PUSH --> END{"序列结束<br/>len(stack) == 1 ?"}
    END -->|"是"| OK["返回 stack[0]"]
    END -->|"否"| NONE
```

`model_core/vm.py` 的核心只有 25 行：

```python
# model_core/vm.py:5-39
class StackVM:
    def __init__(self):
        self.feat_offset = FORMULA_VOCAB.operator_offset
        self.op_map = {i + self.feat_offset: cfg[1] for i, cfg in enumerate(OPS_CONFIG)}
        self.arity_map = {i + self.feat_offset: cfg[2] for i, cfg in enumerate(OPS_CONFIG)}

    def execute(self, formula_tokens, feat_tensor):
        stack = []
        try:
            for token in formula_tokens:
                token = int(token)
                if token < self.feat_offset:
                    if token >= feat_tensor.shape[1]:
                        return None
                    stack.append(feat_tensor[:, token, :])
                elif token in self.op_map:
                    arity = self.arity_map[token]
                    if len(stack) < arity: return None
                    args = []
                    for _ in range(arity):
                        args.append(stack.pop())
                    args.reverse()
                    func = self.op_map[token]
                    res = func(*args)
                    if torch.isnan(res).any() or torch.isinf(res).any():
                        res = torch.nan_to_num(res, nan=0.0, posinf=1.0, neginf=-1.0)
                    stack.append(res)
                else:
                    return None
            if len(stack) == 1:
                return stack[0]
            else:
                return None
        except Exception:
            return None
```

几个关键语义：

1. **特征 token 的判定是 `token < feat_offset`**：0–5 是特征；但也做了 `token >= feat_tensor.shape[1]` 的越界保护（如果特征矩阵只有 6 行，token 不可能超过 5；这个判断防的是“用错特征张量/特征维度不匹配”的情况）。
2. **算子从栈顶弹出 `arity` 个参数，再 `reverse`**：保证二元/三元算子的参数顺序和“书写顺序”一致：`[x, y, SUB]` 弹出时先得到 `y`、再得到 `x`，reverse 后变回 `[x, y]`，调用 `SUB(x, y)`。
3. **执行完要求 `len(stack) == 1`**：多一个少一个都算非法。
4. **任何未知 token、栈下溢、形状错误、除零异常都统一返回 `None`**。
5. **每个算子之后检查 NaN/Inf 并 `nan_to_num`**：把 `NaN → 0`、`+Inf → 1`、`-Inf → -1`。这样公式即使数值爆炸也还能继续算，不会把训练循环搞崩。

### 一条合法公式的栈轨迹

取 12 token 公式 `[2, 0, 3, 13, 0, 1, 6, 8, 10, 11, 12, 12]`，用纯 Python 标量等价实现复算（假设 `RET=0.02, LIQ_SCORE=0.5, PRESSURE=0.1, FOMO=0.2`，其余特征 0/1）：

```text
tokens: [2, 0, 3, 13, 0, 1, 6, 8, 10, 11, 12, 12]
   2 PRESSURE  push     stack=1
   0 RET       push     stack=2
   3 FOMO      push     stack=3
  13 GATE      arity=3  stack=1
   0 RET       push     stack=2
   1 LIQ_SCORE push     stack=3
   6 ADD       arity=2  stack=2
   8 MUL       arity=2  stack=1
  10 NEG       arity=1  stack=1
  11 ABS       arity=1  stack=1
  12 SIGN      arity=1  stack=1
  12 SIGN      arity=1  stack=1
result: 1
invalid example [0,1,2,3]: None
invalid example [0,1,6,6]: None
```

换算成树形表达式：

```text
SIGN(SIGN(ABS(NEG(MUL(GATE(PRESSURE, RET, FOMO), ADD(RET, LIQ_SCORE))))))
```

`GATE(0.1, 0.02, 0.2)` 因为条件 `0.1 > 0` 取 `0.02`；`ADD(0.02, 0.5) = 0.52`；`MUL(0.02, 0.52) = 0.0104`；`NEG → -0.0104`，`ABS → 0.0104`，`SIGN → 1`。两个非法例子里，`[0,1,2,3]` 结束时栈里有 4 个元素，`[0,1,6,6]` 第二个 `ADD` 时栈只剩 1 个元素（下溢），所以都返回 `None`。

这个结构也解释了一个训练时的直觉：**公式长度固定为 12，但合法公式的“形状”差异很大**。可以全是 1 元算子（如 1 个特征 + 11 个 1 元算子），也可以是 6 个特征 + 5 个二元算子 + 1 个一元算子。模型并不知道自己写到第几个 token 时栈里有几个元素——它没有显式状态，只能从奖励里学。

## 优秀代码：FormulaVocab 单一事实来源

### 源码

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

- **不可变（`frozen=True`）**：词表定义后不能被运行时修改，避免某个模块偷偷 `append` 一个 token 导致 ID 错位。
- **派生属性而不是重复常量**：`operator_offset` 永远等于特征数量，`size` 永远等于两者之和，没有魔法数字 `6` / `18` 散落在文件里。
- **名称元组与算子表同源**：`operator_names` 直接从 `OPS_CONFIG` 取，新增算子不会漏登记。
- **`token_names` 可读性好**：训练日志、调试、`decode` 都可以把 ID 还原成名字。

### 模式

**Single Source of Truth（单一事实来源）**：把“有哪些算子”集中在 `OPS_CONFIG`，词表、编号偏移、元数映射全部由它派生。同类的模式还有“从注册表生成 CLI 子命令”“从 schema 生成 TypeScript 类型”。

### 骨架代码

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class TokenVocab:
    features: tuple[str, ...]
    operators: tuple[tuple[str, int], ...]   # (name, arity)

    @property
    def offset(self) -> int:
        return len(self.features)

    @property
    def names(self) -> tuple[str, ...]:
        return self.features + tuple(name for name, _ in self.operators)

    @property
    def size(self) -> int:
        return len(self.names)
```

如果要做持久化，再额外保存一个 `vocab_hash`（如对 `names` 拼接后做 sha256），加载策略文件时比对哈希，就能一眼发现词表不兼容。

## 优秀代码：StackVM 的失败安全

### 源码

```python
# model_core/vm.py:20-33（节选）
elif token in self.op_map:
    arity = self.arity_map[token]
    if len(stack) < arity: return None
    args = []
    for _ in range(arity):
        args.append(stack.pop())
    args.reverse()
    func = self.op_map[token]
    res = func(*args)
    if torch.isnan(res).any() or torch.isinf(res).any():
        res = torch.nan_to_num(res, nan=0.0, posinf=1.0, neginf=-1.0)
    stack.append(res)
```

### 好在哪

- **解释器不向调用方抛异常**：在 RL 采样中，绝大多数（约 99%）随机公式是非法的，VM 必须快速、可预测地返回“作废”，而不是让训练循环崩掉；
- **检查栈深而不是“先 pop 再说”**：`len(stack) < arity` 提前返回，避免 `IndexError`；
- **NaN/Inf 清洗放在算子出口**：一个公式里某一步数值爆炸，不会污染后续所有时间点；`nan_to_num` 给了确定性的边界值，使“同一个公式总是得到同一结果”；
- **最终只接受恰好一个结果**：`len(stack) == 1` 是后缀表达式的强约束，防止“写了一半”的公式混进评分。

### 模式

**Interpreter / Command 模式**：token 就是命令，`op_map` 是命令表，栈是执行状态；`execute()` 是统一入口。与之配套的是 **Total Function（全函数）** 风格：所有输入都有返回值（包括 `None`），调用方不需要 try/catch。

### 局限与改进

- `except Exception: return None` 吞掉了所有错误（包括代码 bug），调试时很难区分“公式非法”和“张量形状写错了”；更合理的是只捕获可预期异常（如 `IndexError`、`RuntimeError`），其余记录日志后重抛；
- `torch.isnan(res).any()` 在 GPU 上会触发一次同步，训练时每个公式执行十几次会产生大量 GPU-CPU 同步，拖慢整体吞吐；
- 每个公式都全量重算整张 `[tokens, time]` 特征矩阵。对训练循环来说，8192 个公式 × 500 个 token × 7 天 1 分钟数据就是巨量重复计算（第六篇会算这笔账）；
- 没有对 token 序列长度和最终形态做编译期检查，合法性完全靠奖励（-5）学习。

## 12 个 token 的合法率

`ModelConfig.MAX_FORMULA_LEN = 12`，模型每次固定生成 12 个 token（前面有一个 `0` 作为起始输入，前向时最长输入长度是 12，位置编码预留了 13 个位置）。如果模型在前几步完全均匀地在 18 个 token 里随机选，12 个 token 序列恰好是合法后缀表达式的概率是多少？

用动态规划按“当前栈深”和“剩余步数”精确计算（特征 6 种，1 元算子 7 种，2 元算子 4 种，3 元算子 1 种）：

```text
合法序列数: 12,095,116,424,466
总序列数:   1,156,831,381,426,176   (18^12)
合法率:     1.0455%
```

也就是说，训练刚起步时平均 100 个采样公式里只有约 1 个能通过 VM；其余 99 个拿 `-5` 的奖励。这个数字解释了为什么：

1. 主训练循环对非法公式给 `-5`、对常数公式给 `-2`，希望模型把概率质量逐步集中到合法且非退化的结构上；
2. 另一份研究脚本 `times.py` 专门实现了 `get_strict_mask`（基于 `open_slots` 的语法掩码），这正是从“让模型自己撞对语法”到“显式约束语法”的演进方向（第九篇详述）；
3. 主训练循环没有使用任何语法状态，模型得从奖励信号里隐式学会“栈平衡”，学习信号比较稀疏。

## 和 times.py 的公式语法对比

仓库里其实有**两套公式语言**，语法方向相反，读代码时容易混：

| 维度 | `model_core/`（主流程） | `times.py` |
|------|------------------------|-----------|
| 词表大小 | 6 特征 + 12 算子 = 18 | 5 特征 + 11 算子 = 16 |
| 特征 | RET、LIQ_SCORE、PRESSURE、FOMO、DEV、LOG_VOL | RET、RET5、VOL_CHG、V_RET、TREND |
| 算子 | ADD/SUB/MUL/DIV/NEG/ABS/SIGN/GATE/JUMP/DECAY/DELAY1/MAX3 | ADD/SUB/MUL/DIV/NEG/ABS/SIGN/DELTA5/MA20/STD20/TS_RANK20（近似 Rank） |
| 公式写法 | **后缀**（逆波兰式）：`[x, y, ADD]` | **前缀**：`[ADD, x, y]`（`decode` 按前缀递归打印） |
| 求值 | `StackVM.execute` 从左到右 | `solve_one` 先 `reversed(tokens)` 再从前往后 |
| 语法约束 | 无，靠 `-5` 奖励 | `open_slots` 动作掩码（有边界问题，见第九篇） |

主流程的后缀求值是标准做法；`times.py` 是先反转前缀再从前往后求值，且**没有**主流程里那句 `args.reverse()`，所以对 SUB/DIV 这类非交换算子顺序也是正确的（纯 Python 复算：`SUB(RET, RET5)` 得到 `7` 而不是 `-7`，见第九篇）。这里的教训是：**如果仓库里有多套公式语法，至少要在文件头写清楚方向，并共用同一套解释器**——两种写法变量每处 `reverse()` 的取舍都反着来，复制代码时很容易改错。

## 骨架代码：一个与框架无关的栈式解释器

去掉 PyTorch，保留“注册表 + 元数 + 栈”的骨架，可以直接用在任何有“小型表达式语言”需求的场景（规则引擎、特征 DSL、策略组合）：

```python
FEATURES = ("RET", "LIQ_SCORE", "PRESSURE", "FOMO", "DEV", "LOG_VOL")
OPERATORS = [
    ("ADD", lambda a, b: a + b, 2),
    ("SUB", lambda a, b: a - b, 2),
    ("MUL", lambda a, b: a * b, 2),
    ("DIV", lambda a, b: a / (b + 1e-6), 2),
    ("NEG", lambda a: -a, 1),
    ("ABS", abs, 1),
    ("SIGN", lambda a: (a > 0) - (a < 0), 1),
    ("GATE", lambda c, x, y: x if c > 0 else y, 3),
]

class StackVM:
    def __init__(self, features, operators):
        self.n_features = len(features)
        self.ops = {self.n_features + i: (name, fn, arity)
                    for i, (name, fn, arity) in enumerate(operators)}

    def execute(self, tokens, features):
        """features: dict[int, float]；返回 float 或 None（公式非法）"""
        stack = []
        for tok in tokens:
            if 0 <= tok < self.n_features:
                stack.append(features[tok])
                continue
            op = self.ops.get(tok)
            if op is None or len(stack) < op[2]:
                return None
            args = [stack.pop() for _ in range(op[2])][::-1]
            stack.append(op[1](*args))
        return stack[0] if len(stack) == 1 else None
```

用标准库 `unittest` 写了 5 条最小测试并实际运行（纯 Python，不依赖 torch）：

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

对应测试覆盖：正常后缀加法、三元 `GATE` 与一元运算链、栈下溢、结果不唯一（多剩元素）、未知 token。这 5 条测试对 `model_core/vm.py` 同样适用——只是把标量换成张量、`features` 换成 `[B, F, T]` 张量即可。

## 本篇小结

- 词表是 6 个特征 + 12 个算子 = 18 个 token；`FormulaVocab` 从 `OPS_CONFIG` 派生，保证同版本内编号一致。
- 算子集中在 `OPS_CONFIG`（名称、函数、元数三元组）；复杂算子用 `@torch.jit.script` 实现，`DIV`/`JUMP` 有数值保护。
- `StackVM` 是标准后缀表达式解释器：特征压栈、算子按元数弹栈并按书写顺序还原参数、结束时栈里恰好一个结果；任何异常统一返回 `None`。
- 随机生成的 12 token 序列只有约 **1.05%** 合法；主训练循环靠奖励学习语法，没有动作掩码。
- `times.py` 用的是前缀语法 + 反转求值（不调用 `args.reverse()`），与主流程后缀 + 反转参数的写法正好相反；两边各自都能算对，但复制代码时极易改错。
- 可复用骨架：`注册表 + 栈式解释器`，用 5 条 unittest 覆盖基本正确性；要上生产还应加 vocab hash 版本校验和更细的异常区分。

下一篇看公式的原料：[（四）六个因子、一个面板张量与看不见的归一化](04-factors.md)。
