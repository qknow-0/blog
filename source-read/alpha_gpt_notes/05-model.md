# AlphaGPT 源码阅读（五）：9 万参数的小 Transformer——循环层、三个任务头与 LoRD

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（5/10）。
> 说明：模型是纯 PyTorch 模块。参数账本按源码定义逐项手算并由纯 Python 脚本核对；本文静态分析“哪些部件真正在 forward 里生效”，未实际训练。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：一间反复打磨的小作坊](#生活比喻一间反复打磨的小作坊)
- [整体结构](#整体结构)
- [参数账本：91,165 个参数](#参数账本91165-个参数)
- [逐块拆解](#逐块拆解)
- [优秀代码：LoopedTransformerLayer 权重共享循环](#优秀代码loopedtransformerlayer-权重共享循环)
- [优秀代码：Newton-Schulz LoRD 正则化](#优秀代码newton-schulz-lord-正则化)
- [优秀代码：MTPHead 多任务头](#优秀代码mtphead-多任务头)
- [接线了但没通电的部件](#接线了但没通电的部件)
- [和 lord/experiment.py 的对照](#和-lordexperimentpy-的对照)
- [骨架代码：权重共享循环与低秩衰减](#骨架代码权重共享循环与低秩衰减)
- [本篇小结](#本篇小结)

## 一句话概括

`AlphaGPT` 是一个词表只有 18 个 token、隐藏维度 64、共约 **9.1 万参数**的自回归 Transformer。它的特别之处不在规模，而在三个“研究性”设计：

1. **Looped Transformer**：2 个物理层，每层循环执行 3 次（权重共享），用极少参数换更深的有效计算；
2. **MTPHead**：3 个输出头 + 门控路由器，加权组合成最终 logits；
3. **LoRD（Low-Rank Decay）**：用 Newton-Schulz 迭代近似正交极性因子，对 attention 权重做低秩衰减正则。

但逐行读 `forward` 会发现不少“定义了但没接进前向”的部件（QKNorm、value head、task_weights、StableRankMonitor 的关键词），这些比模型结构本身更有意思。

## 生活比喻：一间反复打磨的小作坊

- 一间小作坊只有 2 张工作台（2 层），但每张台子要把同一块材料反复打磨 3 遍（`num_loops=3`），而不是再盖 6 张台子——这是**循环 Transformer**：设备少、重复用；
- 3 位师傅（3 个 task head）各自看同一块半成品给出评分，门口的门卫（task_router）按当前材料决定听谁的（加权组合）；
- 仓库角落还放着一台“低秩抛光机”（LoRD），每轮优化结束后把最占地方的那几块大板子均匀削薄一点（衰减奇异值），希望它们更“紧凑”；
- 另一张写着“QK 归一化”的台子（QKNorm）虽然造好了，但流水线从来没把材料送上去；一位记分员（StableRankMonitor）拿着一张写错名字的名单（找 `q_proj`/`k_proj`）在统计，结果每次都报 0。

## 整体结构

```mermaid
flowchart LR
    IDX["idx<br/>B × T（T ≤ 12）"] --> EMB["token_emb<br/>18 × 64<br/>+ pos_emb<br/>1 × 13 × 64"]
    EMB --> L1["LoopedTransformerLayer 0<br/>attention + FFN × 3 轮"]
    L1 --> L2["LoopedTransformerLayer 1<br/>attention + FFN × 3 轮"]
    L2 --> LN["RMSNorm<br/>ln_f"]
    LN --> LAST["last_emb<br/>B × 64"]
    LAST --> MTP["MTPHead<br/>3 个 Linear(64→18)<br/>+ router → softmax 加权"]
    LAST --> CRITIC["head_critic<br/>Linear(64→1)"]
    MTP --> LOGITS["logits<br/>B × 18"]
    CRITIC --> VALUE["value<br/>B × 1"]
```

数据流（`model_core/alphagpt.py:221-271`）：

1. 输入 token ID 序列 `idx`，形状 `[Batch, T]`；
2. `token_emb(idx)` 加上位置编码 `pos_emb[:, :T, :]`；
3. 生成下三角因果 mask（`nn.Transformer.generate_square_subsequent_mask(T)`）；
4. 过 2 层 `LoopedTransformerLayer`，每层内部循环 3 次 attention + FFN；
5. `ln_f = RMSNorm(64)` 归一化；
6. 取最后一个位置 `x[:, -1, :]` 作为 `last_emb`；
7. `mtp_head(last_emb)` 输出 `(logits, task_probs)`；`head_critic(last_emb)` 输出 `value`。

注意训练时输入不是从“空序列”开始，而是先放一个 `0`（`torch.zeros((bs, 1))`），再自回归采样 12 个 token。`0` 既是起始符，也是特征 `RET` 的 ID；模型靠位置编码区分“起始位”和“第一个生成 token”。输入长度最多为 12（起始 0 + 前 11 个生成 token），位置编码预留了 13 个位置（`MAX_FORMULA_LEN + 1`）。

## 参数账本：91,165 个参数

按 `model_core/alphagpt.py` 的模块定义逐项相加（PyTorch 标准 `nn.MultiheadAttention(64, 4)` 的参数形状）：

| 模块 | 计算 | 参数量 |
|------|------|-------:|
| `token_emb` | `Embedding(18, 64)` | 1,152 |
| `pos_emb` | `(1, 13, 64)` | 832 |
| `QKNorm.scale` × 2 层 | `(1, 1, 1, 16)` × 2 | 32 |
| `MultiheadAttention` × 2 层 | `in_proj_weight` 192×64 + `in_proj_bias` 192 + `out_proj.weight` 64×64 + `out_proj.bias` 64 = 16,640 × 2 | 33,280 |
| `RMSNorm`（norm1 + norm2）× 2 层 | 64 × 4 | 256 |
| `SwiGLU` × 2 层 | `w`: 64×256 + 256 = 16,640；`fc`: 128×64 + 64 = 8,256；合计 24,896 × 2 | 49,792 |
| `ln_f` | RMSNorm(64) | 64 |
| `MTPHead` | 3 × (64×18+18) + 3 + (64×32+32) + (32×3+3) = 3,510 + 3 + 2,080 + 99 | 5,692 |
| `head_critic` | 64×1 + 1 | 65 |
| **合计** | | **91,165** |

约 9.1 万参数是什么概念？一个 7B 模型是它的 7.7 万倍；甚至很多单层 MLP 都比它大。这带来两个结果：

- **训练成本主要在采样与回测评估，不在模型前向**：每轮 8192 条序列 × 12 步自回归前向，模型本身很小；真正贵的是 8192 次 StackVM + 回测（第六篇会算）；
- **容量有限**：18 个 token 的语法和“哪些组合赚钱”都得靠 9 万参数记住；跨 token 的交叉特征能力有限，主要靠 `FEATURE_NAMES` 和算子表达。

## 逐块拆解

### RMSNorm

```python
# model_core/alphagpt.py:98-107
class RMSNorm(nn.Module):
    """Root Mean Square Layer Normalization"""
    def __init__(self, d_model, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(d_model))

    def forward(self, x):
        rms = torch.sqrt(torch.mean(x ** 2, dim=-1, keepdim=True) + self.eps)
        return (x / rms) * self.weight
```

标准 RMSNorm：不减去均值，只按均方根缩放，再乘可学习的 `weight`；比 LayerNorm 少一次减均值，常用于现代 Transformer。注意和 `factors.py` 里的 `RMSNormFactor` 是两份重复实现（一个在因子模块，一个在模型模块）。

### QKNorm

```python
# model_core/alphagpt.py:110-121
class QKNorm(nn.Module):
    """Query-Key Normalization for Attention"""
    def __init__(self, d_model, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.scale = nn.Parameter(torch.ones(1, 1, 1, d_model) * (d_model ** -0.5))

    def forward(self, q, k):
        q_norm = F.normalize(q, p=2, dim=-1)
        k_norm = F.normalize(k, p=2, dim=-1)
        return q_norm * self.scale, k_norm * self.scale
```

QKNorm（对 Q、K 做 L2 归一化，再乘可学习缩放）是稳定 attention 的常见技巧。类本身写得没问题，但在 `LoopedTransformerLayer.forward` 里**从未调用** `self.qk_norm`——它只在 `__init__` 里被实例化，是一个“死参数”。另外构造参数传的是 `d_model // nhead = 16`（每个头的维度），所以 `scale` 形状是 `(1,1,1,16)`，4 维参数；LoRD 过滤 `param.ndim != 2`，它也不会被衰减。

### SwiGLU

```python
# model_core/alphagpt.py:124-135
class SwiGLU(nn.Module):
    """Swish GLU activation function"""
    def __init__(self, d_in, d_ff):
        super().__init__()
        self.w = nn.Linear(d_in, d_ff * 2)
        self.fc = nn.Linear(d_ff, d_in)

    def forward(self, x):
        x_glu = self.w(x)
        x, gate = x_glu.chunk(2, dim=-1)
        x = x * F.silu(gate)  # Swish activation
        return self.fc(x)
```

`w` 把 64 维投影到 `2 × 128 = 256` 维，切成两半：一半是值 `x`，一半是门 `gate`，`x * silu(gate)` 做门控，再经 `fc` 投回 64 维，与残差相加。SwiGLU 是现代 LLM 的标配 FFN，这里被缩到了 128 的中间维度（`dim_feedforward=128`）。

### LoopedTransformerLayer

```python
# model_core/alphagpt.py:167-203
class LoopedTransformerLayer(nn.Module):
    """Looped Transformer Layer - recurrent processing within a layer"""
    def __init__(self, d_model, nhead, dim_feedforward, num_loops=3, dropout=0.1):
        super().__init__()
        self.num_loops = num_loops
        self.d_model = d_model
        self.nhead = nhead

        # QK-Norm attention
        self.qk_norm = QKNorm(d_model // nhead)

        # Standard attention components
        self.attention = nn.MultiheadAttention(d_model, nhead, batch_first=True, dropout=dropout)

        # RMSNorm instead of LayerNorm
        self.norm1 = RMSNorm(d_model)
        self.norm2 = RMSNorm(d_model)

        # SwiGLU FFN instead of standard FFN
        self.ffn = SwiGLU(d_model, dim_feedforward)

        self.dropout = nn.Dropout(dropout)

    def forward(self, x, mask=None, is_causal=False):
        # Looped processing - recurrent refinement
        for _ in range(self.num_loops):
            # Self-attention with residual
            x_norm = self.norm1(x)
            attn_out, _ = self.attention(x_norm, x_norm, x_norm, attn_mask=mask, is_causal=is_causal)
            x = x + self.dropout(attn_out)

            # FFN with residual
            x_norm = self.norm2(x)
            ffn_out = self.ffn(x_norm)
            x = x + self.dropout(ffn_out)

        return x
```

- 每层内部 `for _ in range(3)`：同一组 attention/FFN 权重反复作用 3 次；2 层 × 3 轮 = 6 轮有效深度，但参数量仍是 2 层。
- Pre-Norm 结构：先 `norm1` 再 attention，残差加回；再 `norm2` 再 FFN，残差加回；常见且稳定。
- `forward` 里没有用 `self.qk_norm`（见上）。
- 同时传了 `attn_mask=mask` 和 `is_causal=True`：PyTorch 的 `MultiheadAttention` 对“两者同时给”的行为在不同版本中可能有差异或警告；更稳妥的写法是只传生成的 `mask`（或只设 `is_causal=True`）。
- `nn.Transformer.generate_square_subsequent_mask(T)` 生成的是浮点 mask（允许位置为 0，禁止位置为 `-inf`），和 `nn.MultiheadAttention` 的 `attn_mask` 约定一致。

### MTPHead

```python
# model_core/alphagpt.py:138-164
class MTPHead(nn.Module):
    """Multi-Task Pooling Head for multi-objective learning"""
    def __init__(self, d_model, vocab_size, num_tasks=3):
        super().__init__()
        self.num_tasks = num_tasks
        self.task_heads = nn.ModuleList([
            nn.Linear(d_model, vocab_size) for _ in range(num_tasks)
        ])
        self.task_weights = nn.Parameter(torch.ones(num_tasks) / num_tasks)
        self.task_router = nn.Sequential(
            nn.Linear(d_model, d_model // 2),
            nn.ReLU(),
            nn.Linear(d_model // 2, num_tasks)
        )

    def forward(self, x):
        # Route to appropriate task heads
        task_logits = self.task_router(x)
        task_probs = F.softmax(task_logits, dim=-1)

        # Compute all task outputs
        task_outputs = [head(x) for head in self.task_heads]
        task_outputs = torch.stack(task_outputs, dim=1)  # [B, num_tasks, vocab_size]

        # Weighted combination
        weighted = (task_probs.unsqueeze(-1) * task_outputs).sum(dim=1)
        return weighted, task_probs
```

- 3 个 `Linear(64, 18)` 各自生成一套 logits；
- `task_router` 把 `last_emb` 映射成 3 个路由分数，softmax 成 `task_probs`；
- 最终 logits 是 3 个 head 输出的加权和，门控权重由每个样本动态决定（Mixture-of-Experts 风格，只不过 expert 是线性输出头）；
- `task_weights` 定义了但从未使用（本意可能是静态任务权重）。

### AlphaGPT 整体

```python
# model_core/alphagpt.py:221-271（节选）
class AlphaGPT(nn.Module):
    def __init__(self):
        super().__init__()
        self.d_model = 64
        self.features_list = list(FORMULA_VOCAB.feature_names)
        self.ops_list = list(FORMULA_VOCAB.operator_names)

        self.vocab = list(FORMULA_VOCAB.token_names)
        self.vocab_size = FORMULA_VOCAB.size

        # Embedding
        self.token_emb = nn.Embedding(self.vocab_size, self.d_model)
        self.pos_emb = nn.Parameter(torch.zeros(1, ModelConfig.MAX_FORMULA_LEN + 1, self.d_model))

        # Enhanced Transformer with Looped Transformer
        self.blocks = LoopedTransformer(
            d_model=self.d_model, nhead=4, num_layers=2,
            dim_feedforward=128, num_loops=3, dropout=0.1
        )
        self.ln_f = RMSNorm(self.d_model)
        self.mtp_head = MTPHead(self.d_model, self.vocab_size, num_tasks=3)
        self.head_critic = nn.Linear(self.d_model, 1)

    def forward(self, idx):
        B, T = idx.size()
        x = self.token_emb(idx) + self.pos_emb[:, :T, :]
        mask = nn.Transformer.generate_square_subsequent_mask(T).to(idx.device)
        x = self.blocks(x, mask=mask, is_causal=True)
        x = self.ln_f(x)
        last_emb = x[:, -1, :]
        logits, task_probs = self.mtp_head(last_emb)
        value = self.head_critic(last_emb)
        return logits, value, task_probs
```

可以注意：`features_list`、`ops_list`、`vocab` 三个属性只是从 `FORMULA_VOCAB` 拷了一份调试用列表，不参与计算；真正决定输入输出维度的是 `FORMULA_VOCAB.size = 18`。另外模型维度 `64/4/2/128/3` 全是硬编码，没有进 `ModelConfig`，改结构需要直接改源码。

## 优秀代码：LoopedTransformerLayer 权重共享循环

### 源码

见上一节的 `LoopedTransformerLayer.forward`（`model_core/alphagpt.py:190-203`）。

### 好在哪

- **用循环代替堆层**：共享同一层权重重复计算 3 次，拿到更深的有效非线性、几乎不增加参数；对只有 9 万参数的小模型，这是用计算换容量/表达力的合理选择（类似 Universal Transformer / Looped Transformer 的思路）；
- **模块化清晰**：attention、norm、FFN、dropout 拆成独立子模块；`RMSNorm` + `SwiGLU` 替换了标准 Transformer 的 LayerNorm + ReLU FFN，是 2024 年后常见配方；
- **残差结构标准**：Pre-Norm + residual，梯度能穿过多次循环回传，不至于因为循环 3 次而梯度爆炸/消失太严重；
- **可配置**：`num_loops`、`num_layers`、`nhead`、`dim_feedforward` 都是参数，想减少循环轮数做消融实验只改构造参数。

### 模式

**Weight-Shared Recurrence（权重共享循环）**：不是给每个“深度步”建新层，而是把同一层反复应用，参数效率高。同类模式：RNN 的时间维共享、ALBERT 的跨层参数共享、Universal Transformer。

### 局限

- 循环 3 次没有中间监督或 per-loop 归一化，训练稳定性更依赖残差和 Pre-Norm；
- `QKNorm` 定义了没用，是“设计文档和实现脱节”的遗迹；
- 没有早停（adaptive computation）：所有 token 固定算 3 轮。

### 骨架代码

```python
class LoopedBlock(nn.Module):
    def __init__(self, attn: nn.Module, ffn: nn.Module, norm1: nn.Module, norm2: nn.Module,
                 loops: int = 3, dropout: float = 0.1):
        super().__init__()
        self.attn, self.ffn = attn, ffn
        self.norm1, self.norm2 = norm1, norm2
        self.loops, self.dropout = loops, nn.Dropout(dropout)

    def forward(self, x, attn_mask=None):
        for _ in range(self.loops):
            x = x + self.dropout(self.attn(self.norm1(x), self.norm1(x), self.norm1(x),
                                            attn_mask=attn_mask)[0])
            x = x + self.dropout(self.ffn(self.norm2(x)))
        return x
```

（注意：实际复用时 `self.norm1(x)` 只算一次存变量，避免在 Q/K/V 三处重复调用；这里为了短写重复了，但 `norm1` 无状态，结果相同，只是多算两遍。）

## 优秀代码：Newton-Schulz LoRD 正则化

### 源码

```python
# model_core/alphagpt.py:8-67（节选核心）
class NewtonSchulzLowRankDecay:
    def __init__(self, named_parameters, decay_rate=1e-3, num_iterations=5, target_keywords=None):
        self.decay_rate = decay_rate
        self.num_iterations = num_iterations
        self.target_keywords = target_keywords or ["qk_norm", "attention"]
        self.params_to_decay = []
        for name, param in named_parameters:
            if not param.requires_grad or param.ndim != 2:
                continue
            if not any(k in name for k in self.target_keywords):
                continue
            self.params_to_decay.append((name, param))

    @torch.no_grad()
    def step(self):
        """Apply Newton-Schulz low-rank decay to attention parameters."""
        for name, W in self.params_to_decay:
            orig_dtype = W.dtype
            X = W.float()
            r, c = X.shape
            transposed = False
            if r > c:
                X = X.T
                transposed = True
            norm = X.norm() + 1e-8
            X = X / norm
            Y = X
            I = torch.eye(X.shape[-1], device=X.device, dtype=X.dtype)
            for _ in range(self.num_iterations):
                A = Y.T @ Y
                Y = 0.5 * Y @ (3.0 * I - A)
            if transposed:
                Y = Y.T
            W.sub_(self.decay_rate * Y.to(orig_dtype))
```

### 好在哪

- **不显式做 SVD**：牛顿-舒尔茨迭代 `Y ← 0.5 · Y · (3I − YᵀY)` 是求矩阵“正交极性因子”的经典迭代，5 次迭代就能得到一个与 `W` 共享奇异向量、奇异值接近 1 的矩阵 `Y`；用它做衰减比 `torch.linalg.svd` 便宜得多，也更容易在 GPU 上批量做；
- **对非方阵做了转置处理**：`r > c` 时先转置成“行 ≤ 列”，`YᵀY` 是较小维度的方阵；结束后转置回来，再 `W.sub_(decay_rate * Y)`；这一点在 `lord/experiment.py` 的复制版里写错了（用 `eye(min(r, c))` 且转置后未更新 `r, c`，只对方阵碰巧正确，见第九篇）；
- **`@torch.no_grad()` 包裹**：正则化更新不进入 autograd 图，不增加显存；
- **dtype 还原**：`W.float()` 内部用 fp32 计算，`sub_` 时 `.to(orig_dtype)` 还原回原精度（混合精度训练时安全）；
- **可配置关键词**：只对名字包含指定关键词的 2D 参数做衰减，避免误伤 embedding、bias、norm。

### 数值直觉

设 `W` 的奇异分解为 `U Σ Vᵀ`，则 `Y ≈ U Vᵀ`（所有奇异值变成 1，方向不变）。`W − λY` 的一阶效果是 `U (Σ − λI) Vᵀ`：所有奇异值都减去约 `λ`，原本较小、接近 `λ` 的奇异值先归零甚至变负，于是矩阵的**有效秩/稳定秩下降**——这就是“Low-Rank Decay”名字的由来。相比 L2 衰减（对所有元素的平方和惩罚），LoRD 更直接地作用在奇异值谱上。

### 模式

**Regularization Hook / Training Callback（训练回调式正则）**：不修改优化器、不改损失函数，而是在每次 `optimizer.step()` 之后额外调用 `regularizer.step()`；这种结构方便开关（`use_lord`）和替换不同正则（L2 / LoRD / 其他）。

### 局限

- 牛顿-舒尔茨迭代步数 `num_iterations=5` 是硬编码默认值；初值是按 Frobenius 范数归一化的 `X`，不是按谱范数，收敛性依赖矩阵尺度；对极端病态矩阵可能不收敛到正交界；
- 每次 `step` 对每个目标参数做 5 次 `Y.T @ Y` 和矩阵乘；参数量小（9 万）没问题，大模型上开销会显著；
- 只作用于 `attention`/`qk_norm` 关键词，主模型里实际只有 `attention.in_proj_weight`、`attention.out_proj.weight` 被选中（见下一节）。

### 骨架代码

```python
@torch.no_grad()
def low_rank_decay_(weight: torch.Tensor, rate: float = 1e-3, iters: int = 5) -> None:
    """原地把 weight 朝低秩方向推：W -= rate * polar(W)，用 Newton-Schulz 近似 polar。"""
    orig_dtype = weight.dtype
    X = weight.float()
    transposed = X.shape[0] > X.shape[1]
    if transposed:
        X = X.T
    X = X / (X.norm() + 1e-8)
    Y = X
    eye = torch.eye(X.shape[-1], device=X.device, dtype=X.dtype)
    for _ in range(iters):
        Y = 0.5 * Y @ (3.0 * eye - Y.T @ Y)
    if transposed:
        Y = Y.T
    weight.sub_(rate * Y.to(orig_dtype))

# 训练循环里：
# for name, p in model.named_parameters():
#     if p.ndim == 2 and any(k in name for k in ("q_proj", "k_proj", "attention")):
#         low_rank_decay_(p, rate=1e-3)
```

## 优秀代码：MTPHead 多任务头

### 源码

见上文的 `MTPHead`（`model_core/alphagpt.py:138-164`）。

### 好在哪

- **动态门控**：不是简单平均 3 个头，而是每个样本用 router 算权重，允许不同公式前缀激活不同输出头；
- **结构对称、易扩展**：改 `num_tasks` 就能扩头数；`task_probs` 返回给调用方，理论上可以做负载均衡、可视化或辅助损失；
- **名字指向“Multi-Task”**：设计意图可能是用不同头对应不同目标（例如多任务学习），只是当前训练循环只用了加权后的 logits。

### 模式

**Mixture-of-Experts（轻量版）**：多个 expert 输出 + gating network 加权求和。区别是这里没有稀疏路由和负载均衡损失，所有头都会参与计算和梯度回传。

### 局限

- `task_weights` 是死参数；
- 没有针对每个头的独立监督或辅助损失，所有头都只服务于同一个下一 token 交叉熵目标，`task_probs` 也没被训练循环使用；实际效果只是“输出层加了个动态混合”，是否提升需要消融实验证明；
- `task_router` 的容量（64→32→3）相对总参数来说很小，门控容易退化到固定权重。

### 骨架代码

```python
class MixtureHead(nn.Module):
    def __init__(self, d_in: int, d_out: int, n_heads: int = 3):
        super().__init__()
        self.heads = nn.ModuleList([nn.Linear(d_in, d_out) for _ in range(n_heads)])
        self.router = nn.Sequential(
            nn.Linear(d_in, d_in // 2), nn.ReLU(), nn.Linear(d_in // 2, n_heads)
        )

    def forward(self, x):
        probs = torch.softmax(self.router(x), dim=-1)           # [B, H]
        outputs = torch.stack([h(x) for h in self.heads], dim=1) # [B, H, D]
        return (probs.unsqueeze(-1) * outputs).sum(dim=1), probs
```

## 接线了但没通电的部件

读完 `forward` 再对照 `engine.py` 的使用方式，会发现不少“定义了、初始化了，但没有实际参与优化”的东西。这张表比任何架构图都更能说明仓库的真实状态：

| 部件 | 定义位置 | 实际状态 | 后果 |
|------|---------|---------|------|
| `LoopedTransformerLayer.qk_norm` | `alphagpt.py:176` | `__init__` 里实例化，`forward` 里从未调用 | 32 个参数白占内存；无任何 QK 归一化效果 |
| `MTPHead.task_weights` | `alphagpt.py:146` | 声明为 Parameter，`forward` 未使用 | 死参数，无梯度 |
| `MTPHead.task_probs` | `alphagpt.py:164` | `forward` 返回，`engine.py:75` 用 `_` 丢弃 | 路由器只通过加权 logits 间接受梯度 |
| `head_critic` / `value` | `alphagpt.py:250,269` | 前向计算，`engine.py:75` 丢弃 | 没有 value loss、没有 baseline，critic 永远不训练 |
| `StableRankMonitor` | `engine.py:39-42` | 监控关键词 `["q_proj", "k_proj"]` | 主模型参数名是 `attention.in_proj_weight` 等，匹配为空 → `ranks=[]` → 每次都返回 `0.0` |
| `NewtonSchulzLowRankDecay` | `engine.py:33-38` | 目标关键词 `["q_proj","k_proj","attention","qk_norm"]` | 实际只命中 `attention.in_proj_weight` 与 `attention.out_proj.weight`（每层 16,384，共 32,768 个参数）；`qk_norm.scale` 是 4 维被跳过 |
| `ModelConfig.INPUT_DIM` | `config.py:14` | 定义了，没被引用 | 无害但误导读者 |
| `AlphaGPT.features_list/ops_list/vocab` | `alphagpt.py:225-228` | 只是列表副本 | 调试用，不参与计算 |

其中对训练影响最大的是 **`StableRankMonitor` 永远记录 0**：`engine.py` 每 100 步执行 `stable_rank = self.rank_monitor.compute()`，`compute()` 在找不到任何匹配参数时返回 `0.0`，所以 `training_history.json` 里的 `stable_rank` 曲线是一条常量 0——如果你盯着它判断 LoRD 是否有效，会被完全误导。正确做法要么把监控关键词改成 `["attention"]`，要么像 `lord/experiment.py` 那样使用命名规范的 `q_proj`/`k_proj` 线性层。

## 和 lord/experiment.py 的对照

`lord/experiment.py` 是 LoRD 的研究实验（第九篇细讲），它和主模型有直接的“血缘关系”，但实现独立：

| 维度 | `model_core/alphagpt.py` | `lord/experiment.py` |
|------|--------------------------|---------------------|
| 任务 | 生成公式 token（18 类） | 模加分类（114 类：0–112 + 等号 token 113） |
| 维度 | `d_model=64`，4 头，2 层，FFN 128，循环 3 次 | `dim=128`，4 头，2 层，MLP 512 |
| Attention | `nn.MultiheadAttention` + RMSNorm + SwiGLU | 手写 `Attention`（`q_proj/k_proj/v_proj/o_proj` 独立 Linear）+ QK-Norm |
| 位置编码 | 可学习 `pos_emb`，13 个位置 | 可学习 `pos_embedding`，3 个位置（输入恰好 3 token） |
| Norm | RMSNorm | 名为 `RMSNorm`，实际是 `F.normalize(x) * sqrt(dim) * g` |
| LoRD 目标 | 关键词匹配，有 `eye(X.shape[-1])` 修正 | `target=["q_proj","k_proj"]`，`eye(min(r,c))`（非方阵时会错） |
| 监控 | 关键词不匹配，恒为 0 | `get_stable_rank` 找 q/k，真实有效 |

这组对照说明了两件事：

1. **主模型用的是“标准库组装”**（`nn.MultiheadAttention`），而实验脚本用的是“手写小模型”；两种命名风格导致 LoRD/监控的关键词配置不能直接复用——复制代码时最容易出现这种“名字对不上”的 bug；
2. **主模型的 LoRD 实现反而修正了实验版的 `eye` 维度问题**（`X.shape[-1]` vs `min(r, c)`），说明作者在搬代码时意识到了非方阵情形；可惜监控关键词没有一起改。

## 骨架代码：权重共享循环与低秩衰减

把上面两个核心模式拼成一个最小可训练块（与 AlphaGPT 的具体任务无关）：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class RMSNorm(nn.Module):
    def __init__(self, d: int, eps: float = 1e-6):
        super().__init__()
        self.eps, self.weight = eps, nn.Parameter(torch.ones(d))
    def forward(self, x):
        return x / torch.sqrt(x.pow(2).mean(-1, keepdim=True) + self.eps) * self.weight

@torch.no_grad()
def low_rank_decay_(W: torch.Tensor, rate: float = 1e-3, iters: int = 5) -> None:
    orig = W.dtype
    X = W.float()
    transposed = X.shape[0] > X.shape[1]
    if transposed:
        X = X.T
    X = X / (X.norm() + 1e-8)
    Y = X
    I = torch.eye(X.shape[-1], device=X.device, dtype=X.dtype)
    for _ in range(iters):
        Y = 0.5 * Y @ (3.0 * I - Y.T @ Y)
    W.sub_(rate * (Y.T if transposed else Y).to(orig))
```

配合训练循环：

```python
# 每个 optimizer.step() 之后
for name, p in model.named_parameters():
    if p.ndim == 2 and p.requires_grad and "attention" in name:
        low_rank_decay_(p, rate=1e-3)
```

### 本篇小结

- `AlphaGPT` 是词表 18、隐藏 64、2 层循环 3 次的极小自回归 Transformer，总计约 **91,165** 个参数；核心是 `LoopedTransformer` + `MTPHead` + `head_critic` + LoRD。
- **好代码**：权重共享的 `LoopedTransformerLayer`（少参数换深度）、不依赖 SVD 的 Newton-Schulz `NewtonSchulzLowRankDecay`（`@torch.no_grad`、非方阵转置、dtype 还原）、`MTPHead` 的动态门控多头（MoE 轻量版）。
- **未生效部件**：`QKNorm` 未在前向调用；`task_weights`、`value`/critic、`task_probs` 未进入训练目标；`StableRankMonitor` 的关键词与主模型参数名不匹配，永远记录 0；LoRD 实际只作用于 `attention` 的两个线性权重（共 32,768 参数）。
- 主模型的 LoRD 修正了实验脚本里 `eye(min(r,c))` 的非方阵 bug，但监控关键词没同步修。
- 模型维度全部硬编码，扩特征（6→12）或改词表都需要改源码并重训，配合第一、四篇提到的“公式文件无版本”，是仓库最需要补的工程债务。

下一篇看它怎么被训练：[（六）让模型写赚钱公式——REINFORCE 与奖励函数](06-training-and-backtest.md)。
