# AlphaGPT 源码阅读（八）：交易执行那一厘米——Jupiter、签名确认与安全审计

> 基于 [imbue-bit/AlphaGPT](https://github.com/imbue-bit/AlphaGPT) 源码分析。快照 `d851f22`，2026-06-12，Apache License 2.0。
> 系列：AlphaGPT 源码阅读（8/10）。
> 说明：执行层依赖 Solana RPC、Jupiter API 与私钥，本文静态阅读，未签名、未发送任何交易。安全审计中所有疑似凭证均已脱敏，不转载原始值。

## 目录

- [一句话概括](#一句话概括)
- [生活比喻：外卖下单的一整套动作](#生活比喻外卖下单的一整套动作)
- [执行链路全图](#执行链路全图)
- [ExecutionConfig：私钥与 RPC 配置](#executionconfig私钥与-rpc-配置)
- [JupiterAggregator：报价、组装、签名](#jupiteraggregator报价组装签名)
- [优秀代码：VersionedTransaction 签名与组装](#优秀代码versionedtransaction-签名与组装)
- [优秀代码：Quote → Swap 两阶段交易](#优秀代码quote--swap-两阶段交易)
- [SolanaTrader：买入与卖出](#solanatrader买入与卖出)
- [QuickNodeClient：确认为什么会“假成功”](#quicknodeclient确认为什么会假成功)
- [Token 精度与 Token-2022](#token-精度与-token-2022)
- [安全审计清单](#安全审计清单)
- [骨架代码：可靠的发送与确认](#骨架代码可靠的发送与确认)
- [本篇小结](#本篇小结)

## 一句话概括

`execution/` 把“信号”变成链上交易：`JupiterAggregator` 负责向 Jupiter 询价（quote）并换取可签名的 `VersionedTransaction`；`ExecutionConfig` 负责从环境变量加载私钥；`QuickNodeClient` 负责发交易、确认和查余额；`SolanaTrader` 把这些拼成 `buy` / `sell` 两个门面方法。

整条链路代码不长（5 个文件、274 行），但交易系统最贵的 bug 往往就在“确认”这一厘米上：代码把“交易已发送”和“交易已确认成功”混为一谈。这一篇先读懂链路，再做一次安全审计。

## 生活比喻：外卖下单的一整套动作

在链上交易像在外卖平台下一单：

1. **询价**（`get_quote`）：问商家“我用 2 SOL 换这个币，大概能给我多少？走哪条路线？”
2. **下单**（`get_swap_tx`）：让平台把订单打成一张标准订单（一笔未签名的交易），平台把它的钱包地址（userPublicKey）填好；
3. **签字**（`deserialize_and_sign`）：用自己的私钥在订单上签名；
4. **交给骑手**（`send_transaction`）：把签好名的订单发给区块链网络；
5. **等商家接单确认**（`confirm_transaction`）：订单被区块确认才算真正成交。

AlphaGPT 的代码前四步都做了，第五步只是“喊了一声”`confirm_transaction`，没有检查回执，就宣布“Transaction Confirmed”；如果网络拥堵或交易失败，程序仍然当作成功，接下来按“预计到手数量”记入持仓。这是下一节要重点看的可靠性问题。

## 执行链路全图

```mermaid
sequenceDiagram
    participant SR as StrategyRunner
    participant ST as SolanaTrader
    participant J as JupiterAggregator
    participant R as QuickNodeClient
    participant SOL as Solana

    SR->>ST: buy(token, amount_sol)
    ST->>R: get_balance()
    R-->>ST: SOL 余额（异常时返回 0.0）
    ST->>J: get_quote(SOL→token, lamports, slippage=500)
    J-->>ST: quoteResponse（含 outAmount）
    ST->>J: get_swap_tx(quoteResponse)
    J-->>ST: base64 VersionedTransaction
    ST->>ST: deserialize_and_sign(b64)
    ST->>R: send_and_confirm(txn)
    R->>SOL: send_transaction(txn)
    SOL-->>R: signature
    R->>SOL: confirm_transaction(signature)
    SOL-->>R: 确认状态（返回值被忽略）
    R-->>ST: signature 或 None
    ST-->>SR: True / False
    Note over SR: True → 用第一次 quote 的 expected_out 记账
```

卖出链路多了两步：先用 `get_token_accounts_by_owner_json_parsed` 查钱包里该 mint 的所有 token account 并汇总实际余额，再按百分比计算卖出数量，其余 quote → swap → 签名 → 发送相同。

## ExecutionConfig：私钥与 RPC 配置

```python
# execution/config.py:8-38
class ExecutionConfig:
    RPC_URL = os.getenv("QUICKNODE_RPC_URL", "填入RPC地址")
    _PRIV_KEY_STR = os.getenv("SOLANA_PRIVATE_KEY", "")
    _PAYER_KEYPAIR = None

    DEFAULT_SLIPPAGE_BPS = 200 # bps

    PRIORITY_LEVEL = "High"

    SOL_MINT = "So11111111111111111111111111111111111111112"
    USDC_MINT = "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"

    @classmethod
    def has_private_key(cls):
        return bool(cls._PRIV_KEY_STR)

    @classmethod
    def get_payer_keypair(cls):
        if cls._PAYER_KEYPAIR is not None:
            return cls._PAYER_KEYPAIR
        if not cls._PRIV_KEY_STR:
            raise ValueError("Missing SOLANA_PRIVATE_KEY in .env")
        try:
            cls._PAYER_KEYPAIR = Keypair.from_base58_string(cls._PRIV_KEY_STR)
        except Exception:
            cls._PAYER_KEYPAIR = Keypair.from_bytes(json.loads(cls._PRIV_KEY_STR))
        return cls._PAYER_KEYPAIR

    @classmethod
    def get_wallet_address(cls):
        return str(cls.get_payer_keypair().pubkey())
```

优点：

- **不把私钥写进代码**：通过 `SOLANA_PRIVATE_KEY` 环境变量注入，模块顶部 `load_dotenv()`；符合“凭证不落仓库”的基本原则；
- **兼容两种常见格式**：先尝试 base58 字符串（Phantom 等钱包导出格式），失败再按 JSON 字节数组（Solana CLI `solana-keygen` 生成的 `id.json` 格式）解析；
- **惰性缓存 Keypair**：`_PAYER_KEYPAIR` 只在第一次 `get_payer_keypair()` 时构造，避免每次调用重新解析；
- **明确报错缺失**：没有私钥时抛 `ValueError("Missing SOLANA_PRIVATE_KEY in .env")`，不会静默生成随机密钥。

问题：

- **默认 RPC URL 是占位符 `"填入RPC地址"`**，没有在启动时校验；错误要等到第一次 `get_balance()` 才暴露，且 `get_balance` 还会把异常吞成 `0.0`（见后文）；
- `PRIORITY_LEVEL = "High"` 和 `has_private_key()` 都定义了但没被使用（`jupiter.py` 里直接写死 `"prioritizationFeeLamports": "auto"`）；
- 私钥只从环境变量读，**没有方案支持 KMS/HSM/单独签名服务**；对真金白银的热钱包来说，任何能读环境变量的进程都能拿走私钥；
- `except Exception` 后用 `json.loads` 兜底：如果 base58 解析失败且字符串不是合法 JSON，会在 `json.loads` 处抛 `JSONDecodeError`（不是原始错误），排查方向可能被误导；更好的做法是先判断字符串格式再选择解析方式；
- `.env` 被上游 `.gitignore` 忽略，这是对的；但仓库没有 `.env.example` 告诉用户需要哪些变量（`CATREADME.md` 也提到“缺少 .env 模板”）。

## JupiterAggregator：报价、组装、签名

```python
# execution/jupiter.py:7-68
class JupiterAggregator:
    def __init__(self):
        self.base_url = "https://quote-api.jup.ag/v6"
        self.session = None

    async def _get_session(self):
        if self.session is None:
            self.session = aiohttp.ClientSession()
        return self.session

    async def get_quote(self, input_mint, output_mint, amount_integer, slippage_bps=None):
        session = await self._get_session()
        slippage = slippage_bps if slippage_bps else ExecutionConfig.DEFAULT_SLIPPAGE_BPS
        url = f"{self.base_url}/quote"
        params = {
            "inputMint": input_mint,
            "outputMint": output_mint,
            "amount": str(amount_integer),
            "slippageBps": str(slippage),
            "onlyDirectRoutes": "false",
            "asLegacyTransaction": "false"
        }
        async with session.get(url, params=params) as resp:
            if resp.status != 200:
                text = await resp.text()
                logger.error(f"Jupiter Quote Error: {text}")
                return None
            return await resp.json()

    async def get_swap_tx(self, quote_response):
        session = await self._get_session()
        url = f"{self.base_url}/swap"
        payload = {
            "quoteResponse": quote_response,
            "userPublicKey": ExecutionConfig.get_wallet_address(),
            "wrapAndUnwrapSol": True,
            "computeUnitPriceMicroLamports": "auto",
            "prioritizationFeeLamports": "auto"
        }
        async with session.post(url, json=payload) as resp:
            if resp.status != 200:
                text = await resp.text()
                logger.error(f"Jupiter Swap API Error: {text}")
                return None
            data = await resp.json()
            return data.get("swapTransaction")

    async def close(self):
        if self.session:
            await self.session.close()

    @staticmethod
    def deserialize_and_sign(b64_tx_str):
        try:
            tx_bytes = base64.b64decode(b64_tx_str)
            txn = VersionedTransaction.from_bytes(tx_bytes)
            signature = ExecutionConfig.get_payer_keypair().sign_message(txn.message.to_bytes())
            txn = VersionedTransaction.populate(txn.message, [signature])
            return txn
        except Exception as e:
            logger.error(f"Signing Error: {e}")
            raise
```

逐项看：

- **懒加载 aiohttp ClientSession**：第一次请求时创建，之后复用连接；`close()` 在 `StrategyRunner.shutdown()` → `trader.close()` 中调用；
- **`get_quote`**：参数 `onlyDirectRoutes=false` 允许多跳路由，`asLegacyTransaction=false` 请求 versioned transaction（v0），便于使用 address lookup table 降低交易大小和费用；
- **`get_swap_tx`**：请求 Jupiter 把 quote 打包成待签名交易；`wrapAndUnwrapSol=True` 让 SOL 自动包装/解包（用户钱包不需要预先有 wSOL）；优先费设置为 `"auto"`，让 Jupiter 根据网络状况估算 `computeUnitPriceMicroLamports` 和 `prioritizationFeeLamports`；
- **无超时/重试**：`aiohttp` 未传 `ClientTimeout`，默认 5 分钟总超时；对 HTTP 5xx/429 没有重试，只返回 `None`；
- **错误日志打印完整响应体**：`text = await resp.text()` 可能较长，且 Jupiter 的错误信息可能包含内部细节；生产环境应该截断/结构化；
- **`base_url` 写死 `quote-api.jup.ag/v6`**：API 版本更新或切换端点需要改源码；应读环境变量；
- **每次 `get_swap_tx` 都调用 `ExecutionConfig.get_wallet_address()`**：依赖全局类状态（私钥），不利于多钱包/多账户场景。

### 签名做了什么

`deserialize_and_sign` 的四步：

1. `base64.b64decode(b64_tx_str)`：Jupiter 返回的 `swapTransaction` 是 base64 编码的序列化交易；
2. `VersionedTransaction.from_bytes(tx_bytes)`：反序列化为 Solana v0 交易对象；`txn.message` 是消息体（不含签名）；
3. `ExecutionConfig.get_payer_keypair().sign_message(txn.message.to_bytes())`：用付款人私钥对**消息字节**签名（Ed25519）；私钥对象来自 `solders`；
4. `VersionedTransaction.populate(txn.message, [signature])`：把消息和签名组装回完整交易对象（`populate` 需要签名列表与消息要求的签名者数量/顺序一致；对 Jupiter swap 而言，付款人是唯一签名者）。

这里假设只有付款人一个签名者；如果将来交易需要多个签名（如多签钱包、部分 Token-2022 操作），`[signature]` 就不够了。另外，任何私钥签名前都应该**核对交易内容**（程序 id、接收地址、金额、滑点），当前代码完全信任 Jupiter 返回的交易——如果 Jupiter API 被劫持或返回恶意交易（比如把 SOL 转给攻击者），用户会直接签掉。生产级系统会解析 `Message` 的指令做白名单校验，或在本地构造交易而非让第三方组装。

## 优秀代码：VersionedTransaction 签名与组装

### 源码

见上文的 `JupiterAggregator.deserialize_and_sign`（`execution/jupiter.py:58-68`）。

### 好在哪

- **直接对消息字节签名**：Solana 的交易签名对象是 `Message` 的序列化字节（`txn.message.to_bytes()`），不是整个交易或 Base64 字符串；这里用法正确；
- **`VersionedTransaction.populate` 保持了消息不变**：不是手动拼签名，而是用消息和签名重新构造，避免破坏 v0 消息的版本字节/地址表引用；
- **异常记录后重抛**：与很多地方“吞异常返回 None”不同，这里 `logger.error` 后 `raise`，让调用方（`SolanaTrader.buy/sell`）能区分“签名失败”并中止；
- **静态方法**：`deserialize_and_sign` 不依赖 `self` 状态，可以直接对任意交易做签名，便于测试（mock 出 base64 交易）。

### 模式

**Transaction Signer（交易签名器）**：把“字节 → 对象 → 签名 → 组装”封装成纯函数/静态方法，和网络询价解耦。好的签名器应该再做一件事：**在签名前校验消息**（program ids、账户列表、指令数据），这里没有做，属于可改进点。

### 骨架代码

```python
import base64
from solders.transaction import VersionedTransaction

def sign_versioned_tx(b64_tx: str, keypair) -> VersionedTransaction:
    """反序列化 Jupiter 返回的 base64 v0 交易，用单一付款人签名。"""
    raw = base64.b64decode(b64_tx, validate=True)
    msg_tx = VersionedTransaction.from_bytes(raw)

    # 可选但强烈建议：签名前检查程序白名单、收款地址、金额上限
    # verify_swap_message(msg_tx.message, expected_owner=keypair.pubkey(), allowed_programs={...})

    sig = keypair.sign_message(msg_tx.message.to_bytes())
    return VersionedTransaction.populate(msg_tx.message, [sig])
```

## 优秀代码：Quote → Swap 两阶段交易

### 源码

```python
# execution/jupiter.py:17-52（节选）
async def get_quote(self, input_mint, output_mint, amount_integer, slippage_bps=None):
    session = await self._get_session()
    slippage = slippage_bps if slippage_bps else ExecutionConfig.DEFAULT_SLIPPAGE_BPS
    url = f"{self.base_url}/quote"
    params = {
        "inputMint": input_mint,
        "outputMint": output_mint,
        "amount": str(amount_integer),
        "slippageBps": str(slippage),
        "onlyDirectRoutes": "false",
        "asLegacyTransaction": "false"
    }
    async with session.get(url, params=params) as resp:
        if resp.status != 200:
            text = await resp.text()
            logger.error(f"Jupiter Quote Error: {text}")
            return None
        return await resp.json()
```

### 好在哪

- **把“询价”和“组装交易”拆成两步**：`get_quote` 是只读操作，可以被 `RiskEngine`、`StrategyRunner._execute_buy` 复用（检查流动性、计算 expected_out），而 `get_swap_tx` 只在实际下单时调用；如果报价阶段就失败，不会浪费一次 swap 请求；
- **参数语义明确**：`inputMint/outputMint/amount` 使用字符串格式（避免大整数在前端/JSON 精度丢失），`slippageBps` 明确用 bps 单位；
- **响应状态检查**：非 200 时把错误文本打到日志再返回 `None`，比直接 `resp.json()` 抛异常更可控。

### 模式

**Two-Phase Quote/Execution（两阶段报价-执行）**：常见于 DEX 聚合器、支付网关、跨链桥；先拿“可执行的报价凭证”，再带着凭证请求构造交易。

### 局限

- 报价有有效期（通常几十秒），代码不检查 quote 的 `expireAt`/区块高度；如果从报价到 swap 间隔过长（例如前面的 RPC 调用慢），Jupiter 会返回过期错误；
- 没校验 `priceImpactPct`、路由、最小输出；滑点参数在不同调用点不一致（默认 200、买入 500、风控 1000）；
- 未设置 HTTP 超时与重试；Jupiter 限流（429）时直接失败；
- 没做“滑点加倍或拆分订单”的退避。

### 骨架代码

```python
import aiohttp

class JupiterClient:
    def __init__(self, base_url: str, timeout_s: float = 10.0):
        self.base_url = base_url.rstrip("/")
        self.timeout = aiohttp.ClientTimeout(total=timeout_s)
        self._session: aiohttp.ClientSession | None = None

    async def _session_get(self) -> aiohttp.ClientSession:
        if self._session is None or self._session.closed:
            self._session = aiohttp.ClientSession(timeout=self.timeout)
        return self._session

    async def quote(self, *, input_mint: str, output_mint: str, amount: int,
                    slippage_bps: int) -> dict:
        session = await self._session_get()
        params = {"inputMint": input_mint, "outputMint": output_mint,
                  "amount": str(amount), "slippageBps": str(slippage_bps)}
        async with session.get(f"{self.base_url}/quote", params=params) as resp:
            resp.raise_for_status()
            quote = await resp.json()
        if float(quote.get("priceImpactPct", 0)) > 0.02:     # 2% 价格冲击上限
            raise ValueError(f"price impact too high: {quote['priceImpactPct']}")
        return quote
```

## SolanaTrader：买入与卖出

`execution/trader.py:10-103` 是交易门面：

```python
# execution/trader.py:18-48
async def buy(self, token_address: str, amount_sol: float, slippage_bps=500):
    logger.info(f"Executing BUY: {amount_sol} SOL -> {token_address}")
    balance = await self.rpc.get_balance()
    if balance < amount_sol + 0.02:
        logger.warning(f"Insufficient SOL balance: {balance}. Needed: {amount_sol + 0.02}")
        return False
    amount_lamports = int(amount_sol * 1e9)
    quote = await self.jup.get_quote(
        input_mint=ExecutionConfig.SOL_MINT,
        output_mint=token_address,
        amount_integer=amount_lamports,
        slippage_bps=slippage_bps
    )
    if not quote:
        logger.error("No quote found.")
        return False
    out_amount = int(quote['outAmount'])
    logger.info(f"Quote received. Est. Output: {out_amount} raw units.")
    b64_tx = await self.jup.get_swap_tx(quote)
    if not b64_tx:
        return False
    try:
        txn = self.jup.deserialize_and_sign(b64_tx)
    except Exception as e:
        logger.error(f"Signing failed: {e}")
        return False
    sig = await self.rpc.send_and_confirm(txn)
    if sig:
        logger.success(f"BUY Successful: {token_address} | Tx: {sig}")
        return True
    return False
```

```python
# execution/trader.py:50-99（节选）
async def sell(self, token_address: str, percentage: float = 1.0, slippage_bps=500):
    logger.info(f"Executing SELL: {percentage*100}% of {token_address} -> SOL")
    raw_balance = 0
    try:
        wallet_pubkey = Pubkey.from_string(ExecutionConfig.get_wallet_address())
        mint_pubkey = Pubkey.from_string(token_address)
        opts = TokenAccountOpts(
            program_id=self.TOKEN_PROGRAM_ID,
            mint=mint_pubkey
        )
        resp = await self.rpc.client.get_token_accounts_by_owner_json_parsed(
            wallet_pubkey,
            opts
        )
        if resp.value:
            for account_info in resp.value:
                amount_str = account_info.account.data.parsed['info']['tokenAmount']['amount']
                raw_balance += int(amount_str)
        logger.info(f"Token Balance Found: {raw_balance} raw units")
        if raw_balance == 0:
            logger.warning(f"No balance found for {token_address}, skipping sell.")
            return False
        sell_amount = int(raw_balance * percentage)
        if sell_amount == 0:
            logger.warning("Sell amount is 0 (too small percentage?)")
            return False
    except Exception as e:
        logger.error(f"Failed to fetch token balance: {e}")
        return False
    quote = await self.jup.get_quote(
        input_mint=token_address,
        output_mint=ExecutionConfig.SOL_MINT,
        amount_integer=sell_amount,
        slippage_bps=slippage_bps
    )
    ...
    b64_tx = await self.jup.get_swap_tx(quote)
    ...
    try:
        txn = self.jup.deserialize_and_sign(b64_tx)
        sig = await self.rpc.send_and_confirm(txn)
        if sig:
            logger.success(f"SELL Successful: {token_address} | Tx: {sig}")
            return True
    except Exception as e:
        logger.error(f"Sell execution failed: {e}")
    return False
```

好的地方：

- **卖出按链上实际余额**：`get_token_accounts_by_owner_json_parsed` 汇总该 owner 下所有该 mint 的 token account，避免只查第一个账户/记账偏差；甚至钱包有多个同 mint 账户（ATA + 额外账户）也能汇总；
- **买入前二次检查余额**：虽然 `StrategyRunner` 也检查过，`SolanaTrader.buy` 再检查 `amount_sol + 0.02` 的 SOL 缓冲，减小余额不足失败；
- **失败路径返回 `False`**：买入/卖出门面统一返回布尔，调用方（StrategyRunner）在处理成功/失败路径上清楚；
- **`get_token_accounts_by_owner_json_parsed` 用 `TokenAccountOpts(program_id=..., mint=...)`**：同时按 owner + mint 过滤，减少返回账户数。

问题：

- `buy` 里的 `out_amount` 只打印日志，没用于最小输出校验；滑点由 Jupiter quote 的 `slippageBps=500` 控制（5% 已经比较宽）；
- `sell` 只认经典 SPL Token program（`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`，`trader.py:16`），**不支持 Token-2022**（`TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`）；如果 meme 币使用 Token-2022 扩展（如转账税、transfer hook），`get_token_accounts_by_owner_json_parsed` 用错 program_id 会查不到余额 → 永远卖不出去；
- `get_mint_decimals`（`execution/utils.py:5-17`）每次调用都先 `get_account_info` 再 `get_account_info_json_parsed`（两次 RPC 查询），并且异常/账户不存在都回退 6；对 SOL 直接返回 9；频繁调用（每个持仓每轮价格查询都调一次）可以缓存；
- 所有外部调用都没有超时/重试（依赖 aiohttp 默认超时），RPC 节点短暂抖动会直接失败；
- 交易构建交给 Jupiter，本地不校验消息内容（见上节）；
- `buy` 里 `slippage_bps` 默认 500（5%）与 `StrategyRunner._execute_buy` 第一次报价的 200 bps（`JupiterAggregator.get_quote` 默认）不一致；`RiskEngine` 检查又用 1000 bps；
- 没有“最小交易额/粉尘处理”：如果 token 余额太小，`sell_amount` 可能为 0，直接跳过卖出，持仓永远留着；
- `TOKEN_PROGRAM_ID` 在 `__init__` 硬编码字符串转 `Pubkey`，每次构造 trader 解析一次（开销可忽略），但缺少 Token-2022 常量。

## QuickNodeClient：确认为什么会“假成功”

```python
# execution/rpc_handler.py:6-37
class QuickNodeClient:
    def __init__(self):
        self.client = AsyncClient(ExecutionConfig.RPC_URL, commitment=Confirmed)

    async def get_balance(self):
        try:
            resp = await self.client.get_balance(ExecutionConfig.get_payer_keypair().pubkey())
            return resp.value / 1e9
        except Exception as e:
            logger.error(f"Failed to get balance: {e}")
            return 0.0

    async def get_token_balance(self, mint_address: str):
        pass

    async def send_and_confirm(self, txn, max_retries=3):
        try:
            signature = await self.client.send_transaction(
                txn,
                opts=None
            )
            logger.info(f"Transaction Sent: {signature.value}")
            sig_str = str(signature.value)
            await self.client.confirm_transaction(signature.value)
            logger.success(f"Transaction Confirmed: https://solscan.io/tx/{sig_str}")
            return sig_str
        except Exception as e:
            logger.error(f"Transaction Failed: {e}")
            return None

    async def close(self):
        await self.client.close()
```

问题清单：

1. **`max_retries=3` 参数完全未使用**：函数没有重发、没有轮询重试、没有退避；
2. **`confirm_transaction` 的返回值没有检查**：Solana 的 `confirm_transaction` 在超时或未确认时可能返回 `False`（或抛出异常，取决于 solana-py 版本/参数）；这里无论结果如何都会执行下一行 `logger.success("Transaction Confirmed ...")` 并返回签名；
3. **`send_transaction` 没有传 `max_retries` 等选项**：`opts=None` 使用默认；没有 `skip_preflight` 控制，网络拥堵时预检可能拖慢/失败；
4. **没有确认超时/重发策略**：交易上链后，如果短时间内没确认（blockhash 过期、被丢弃），应当重新获取 blockhash 并重发或查询状态；这里直接返回，调用方会把持仓记上；
5. **`get_balance` 异常返回 `0.0`**：RPC 不可用、429、超时都会被伪装成“余额为 0”，然后 `RiskEngine.calculate_position_size` 返回 0、买卖被跳过，日志只显示“Insufficient balance”，故障被掩盖；
6. **`get_token_balance` 是 `pass` 空实现**：死代码，实际 token 余额查询在 `SolanaTrader.sell` 里另写了一遍；
7. **`commitment=Confirmed`**：构造客户端时设了 Confirmed，对读取余额/发送确认的默认 commitment 有影响；但 `confirm_transaction` 是否使用这个 commitment 取决于 solana-py 实现，代码没有显式传 commitment 参数，行为不够显式。

### 为什么这在交易里很危险

`StrategyRunner._execute_buy` 的逻辑是：

```python
tx_signature = await self.trader.buy(token_addr, amount_sol)
if tx_signature:
    # 用 quote 的 expected_out 记账，写入 portfolio_state.json
```

`SolanaTrader.buy` 只要 `send_and_confirm` 返回非空签名就返回 True；而 `send_and_confirm` 只要 `send_transaction` 成功、`confirm_transaction` 没有抛异常就返回签名（即使确认结果是 False）。于是：

- 交易被网络丢弃或执行失败（滑点超限、程序报错、blockhash 过期）时，系统仍以为买到了 → 持仓列表出现幽灵仓位；
- 因为记账用的是 `quote['outAmount']` 而不是实际成交数量，即使交易成功，数量也可能和实际到账不一致；
- 下一次 `monitor_positions` 会尝试查价格、算 PnL；卖出时按链上真实余额查，余额为 0 则跳过，幽灵仓位永远留着，占满 `MAX_OPEN_POSITIONS`，策略停止开新仓。

修正：返回值区分 `sent` / `confirmed` / `finalized` / `failed` / `unknown`，并且在确认成功之前不要写入组合；启动时做对账（查钱包所有 token 账户余额，与 `portfolio_state.json` 对齐）。

## Token 精度与 Token-2022

`execution/utils.py:5-17`：

```python
async def get_mint_decimals(mint_str: str, client: AsyncClient) -> int:
    if mint_str == ExecutionConfig.SOL_MINT:
        return 9
    try:
        pubkey = Pubkey.from_string(mint_str)
        resp = await client.get_account_info(pubkey)
        if resp.value is None:
            return 6
        resp_parsed = await client.get_account_info_json_parsed(pubkey)
        decimals = resp_parsed.value.data.parsed['info']['decimals']
        return int(decimals)
    except Exception:
        return 6
```

- 先 `get_account_info` 判断账户存在，再 `get_account_info_json_parsed` 取 decimals——两次 RPC 请求；其实直接一次 json parsed 判空即可；
- 账户不存在/异常时**默认 6 位小数**：Solana 上大多数 SPL meme 币是 6 位，所以大多数时候猜对；但一旦遇到非 6 位代币，`_execute_buy` 的 `token_amount_ui = expected_out / 10**decimals` 和 `_fetch_live_price_sol` 的 `amount_1_unit = 10**decimals` 都会算错，导致持仓数量、入场价和定价全部偏差；
- `get_account_info_json_parsed` 对 Token-2022 账户的解析路径也是 `info.decimals`，但它是按账户 JSON 解析的，通常能取到；真正的 Token-2022 问题在 `trader.sell` 查询 token account 时限定经典 program id；
- **缓存**：一个 token 的 decimals 是不变的（mint 创建后不可改），可以在 `StrategyRunner` 里缓存 `{mint: decimals}`，避免每轮为每个持仓重复两次 RPC。

## 安全审计清单

这一节把前面散落的凭证、注入和可靠性问题集中成一张审计表。按风险从高到低：

| 风险 | 位置 | 现状 | 建议 |
|------|------|------|------|
| **高：公开仓库硬编码 Tushare token** | `times.py:13` | `TS_TOKEN` 直接赋值为硬编码字符串（本文不转载原值） | 视为已泄露并立即轮换；改用环境变量读取；检查 git 历史与所有 fork |
| **高：交易确认结果未校验** | `rpc_handler.py:21-34` | 忽略 `confirm_transaction` 返回值、未使用 `max_retries`、确认失败也返回签名 | 确认成功/失败/超时分离；仅在 confirmed 后更新持仓；启动对账 |
| **高：私钥暴露在只读看板进程** | `dashboard/data_service.py:22-32` | 看板为了得到钱包地址读取 `SOLANA_PRIVATE_KEY` 并解析 Keypair | 看板只读 `WALLET_ADDRESS` 公钥；私钥只存在于交易进程/签名服务 |
| **中：签名前不校验交易内容** | `jupiter.py:58-68` | 完全信任 Jupiter 返回的 `swapTransaction`，直接签名 | 解析 Message，校验程序 id、收款人、金额、滑点上限、账户表 |
| **中：SQL 字符串拼接** | `model_core/data_loader.py:17-29`、`dashboard/data_service.py:62-70` | `LIMIT {limit_tokens}`、`IN ('addr1','addr2')`、`LIMIT {limit}` 直接 f-string 拼接 | 参数化查询：SQLAlchemy `text()` + `bindparam`，asyncpg `ANY($1::text[])` |
| **中：默认弱凭证与配置重复** | `model_core/config.py:7`、`data_pipeline/config.py:6-12`、`dashboard/data_service.py:12-17` | 默认 `postgres/password`，各自拼 DSN，`ModelConfig.DB_URL` 忽略 `DB_PORT` | 统一 settings 模块；启动时校验 `.env` 必填项；不提供弱默认密码 |
| **中：错误被静默吞掉** | `rpc_handler.py:14-16`、`rpc_handler.py:32-34`、`jupiter.py:29-34`、`vm.py:38-39` 等 | 网络异常返回 `0.0`/`None`/`False`，调用方难区分故障和业务拒绝 | 分类异常（网络/限流/业务/确认失败）；记录结构化日志并告警；金额相关路径 fail-closed |
| **中：热钱包私钥明文在 `.env`** | `execution/config.py:10,28-34` | 环境变量注入，无 KMS/签名服务分离，无最小余额隔离 | 专用小额热钱包；KMS/HSM 或多签/独立 signer 服务；定期提走利润 |
| **中：风控门槛与滑点过宽** | `risk.py:10-28`、`trader.py:18,50` | 流动性 5000 阈值、风控报价 1000 bps、买入 500 bps；无价格冲击上限、无 mint/freeze authority 检查 | 统一阈值；校验 `priceImpactPct`；加 mint/freeze/持有人/Token-2022 检查；限制单笔和总敞口 |
| **低：无 HTTP 超时/重试** | `jupiter.py:12-52`、`rpc_handler.py:8-34` | aiohttp/solana 客户端未显式设置总超时；429/5xx 无退避 | 显式 `ClientTimeout`、指数退避、幂等重试（注意签名交易重发语义） |
| **低：日志可能含敏感/冗长数据** | `jupiter.py:31-33,48-50` | 记录完整上游错误响应文本 | 截断、脱敏、结构化；禁止记录私钥/环境变量 |
| **低：依赖未锁版本** | `requirements.txt` | 全部 `>=` 宽范围，无 lock/hash；`pyproject`/打包配置缺失 | `uv lock`/`pip-tools` 锁定版本与哈希；CI 安装固定依赖 |
| **信息：`.env` 忽略与仓库隔离** | 上游 `.gitignore`；本知识库 `.gitignore` | 上游忽略 `.env`；本仓库已忽略 `source-read/AlphaGPT`（添加于本次阅读） | 保持；提交前用 secret 扫描检查 |

### 关于 `times.py` 中的硬编码 token

`times.py:13` 的 `TS_TOKEN` 是一个看起来像真实 Tushare API token 的字符串。由于仓库是公开的、该值已经进入上游源码，**它应被视为已泄露**：即使本地 clone 被 `.gitignore` 排除、笔记里不转载原值，也无法撤回已经公开的历史。正确的处理是：

1. 到 Tushare 控制台撤销/重置这个 token；
2. 把代码改为 `os.getenv("TUSHARE_TOKEN")`，缺失时直接报错；
3. 如果 fork 了这个仓库，清掉自己 fork 里的字符串并轮换；仅做 `git rm` 而不清历史是不够的（历史 commit 仍可检出）。

本系列笔记不会复制该 token 的值；如果你把笔记发给别人，也不应该附上原仓库的 `times.py`。

### 关于看板的私钥读取

```python
# dashboard/data_service.py:22-32
def _get_wallet_address(self):
    try:
        from solders.keypair import Keypair
        pk_str = os.getenv("SOLANA_PRIVATE_KEY", "")
        if "[" in pk_str:
            kp = Keypair.from_bytes(json.loads(pk_str))
        else:
            kp = Keypair.from_base58_string(pk_str)
        return str(kp.pubkey())
    except Exception:
        return "Unknown"
```

看板只需要钱包的**公钥地址**来查余额，却把整把私钥载入进程做 `pubkey()` 推导。Streamlit 应用、依赖库、任何能访问该进程环境变量的代码/调试器都可能拿到私钥。改进非常直接：在 `.env` 里加 `WALLET_ADDRESS`（公钥），看板只读它；或者在交易进程启动时把公钥写入状态文件/配置供看板读取，私钥永远不进入看板进程。

### 关于 SQL 拼接

`model_core/data_loader.py:17-29`：

```python
top_query = f"""
SELECT address FROM tokens
LIMIT {limit_tokens}
"""
...
addr_str = "'" + "','".join(self.addresses) + "'"
data_query = f"""
SELECT time, address, open, high, low, close, volume, liquidity, fdv
FROM ohlcv
WHERE address IN ({addr_str})
ORDER BY time ASC
"""
```

这里的 `limit_tokens` 来自内部调用（默认 500 或 300），`addresses` 来自数据库的 `tokens` 表，当前没有直接的用户输入注入点；但这是典型的“今天安全、明天危险”的写法——只要有人把 API 参数传进 `limit_tokens`，或代币地址来源被污染，就会成为注入点。按项目的数据库规范，所有 SQL 都应参数化：

```python
from sqlalchemy import text

def load_ohlcv(conn, addresses: list[str], limit_tokens: int):
    sql = text("""
        SELECT time, address, open, high, low, close, volume, liquidity, fdv
        FROM ohlcv
        WHERE address = ANY(:addresses)
        ORDER BY time ASC
    """)
    return conn.execute(sql, {"addresses": addresses}).fetchall()
```

（用 `text()` + `bindparam`；若用 asyncpg 直接执行则在 SQL 里写 `ANY($1::text[])`。）`dashboard/data_service.py:62-70` 的 `LIMIT {limit}` 同理。

## 骨架代码：可靠的发送与确认

把“发送—确认”写成一个显式状态机，是交易执行层最值得先做的事：

```python
import asyncio
from enum import Enum

class TxState(str, Enum):
    CONFIRMED = "confirmed"
    FAILED = "failed"          # 链上执行失败（err != None）
    TIMEOUT = "timeout"        # 超时未确认，状态未知
    DROPPED = "dropped"        # blockhash 过期/网络丢失

async def send_and_confirm(client, txn, *, timeout_s: float = 30.0,
                           poll_s: float = 1.0, commitment: str = "confirmed") -> dict:
    """返回 {state, signature, err}，调用方只在 CONFIRMED 时更新持仓。"""
    sent = await client.send_transaction(txn, opts={"maxRetries": 3})
    sig = sent.value
    deadline = asyncio.get_running_loop().time() + timeout_s

    while asyncio.get_running_loop().time() < deadline:
        # get_signature_statuses 返回该签名在链上的状态与 err
        status = await client.get_signature_statuses([sig], search_transaction_history=True)
        info = status.value[0]
        if info is not None:
            if info.err is not None:
                return {"state": TxState.FAILED, "signature": str(sig), "err": info.err}
            if info.confirmation_status in ("confirmed", "finalized"):
                return {"state": TxState.CONFIRMED, "signature": str(sig), "err": None}
        await asyncio.sleep(poll_s)
    return {"state": TxState.TIMEOUT, "signature": str(sig), "err": None}
```

调用侧配合：

```python
result = await send_and_confirm(rpc.client, txn)
if result["state"] is not TxState.CONFIRMED:
    logger.error("trade not confirmed: {}", result)
    return None           # 不更新 Portfolio，让下一轮/对账处理

# 只有确认成功后才记账；数量最好来自链上余额差或解析交易日志，而不是 quote 的 outAmount
```

其他几处对应修正：

```python
# 1) 失败快：配置启动时校验
def validate_execution_config(cfg):
    if not cfg.RPC_URL or "填入" in cfg.RPC_URL:
        raise RuntimeError("QUICKNODE_RPC_URL is not configured")
    if not cfg.get_payer_keypair():
        raise RuntimeError("SOLANA_PRIVATE_KEY is required")

# 2) 余额查询区分失败与 0
async def get_balance(client, pubkey):
    resp = await client.get_balance(pubkey)      # 不 catch 成 0.0；让调用方决定降级
    return resp.value / 1e9

# 3) decimals 缓存 + 一次 RPC
async def mint_decimals_cached(mint: str, client, cache: dict[str, int]) -> int:
    if mint not in cache:
        info = await client.get_account_info_json_parsed(Pubkey.from_string(mint))
        if info.value is None:
            raise ValueError(f"mint account not found: {mint}")
        cache[mint] = int(info.value.data.parsed["info"]["decimals"])
    return cache[mint]
```

## 本篇小结

- 执行链路：`StrategyRunner` → `SolanaTrader` → `JupiterAggregator.get_quote` → `get_swap_tx` → `deserialize_and_sign` → `QuickNodeClient.send_and_confirm`；卖出先用 `get_token_accounts_by_owner_json_parsed` 按链上实际余额汇总，比按记账数量卖更可靠。
- **好代码**：`ExecutionConfig` 从环境变量读私钥并兼容 base58/JSON 字节数组；`deserialize_and_sign` 对消息字节正确签名并经 `VersionedTransaction.populate` 组装；quote 与 swap 分两阶段，询价可复用；卖出按链上真实余额、支持多 token account 汇总。
- **确认漏洞**：`send_and_confirm` 忽略 `confirm_transaction` 返回值、忽略 `max_retries`、没有超时/重发；返回签名就当作成功，导致幽灵持仓；`get_balance` 把 RPC 异常伪装成 0；`buy` 用第一次报价估算到账数量记账；`sell` 仅支持经典 Token program，Token-2022 可能卖不掉；`get_mint_decimals` 双 RPC + 默认 6 有风险。
- **安全审计**：最严重的是 `times.py:13` 公开硬编码 Tushare token（不转载，需撤销轮换）；其次是确认结果未检查、看板进程读取私钥、签名前不校验交易、SQL 字符串拼接、默认弱凭证、大面积吞异常、风控滑点过宽。
- 上线前最低要求：确认成功才记账、启动时对账、看板不碰私钥、参数化 SQL、显式超时/重试、状态原子写入。

下一篇看仓库里的另外两份研究脚本：[（九）研究脚本里的另一半——times.py 的语法掩码与 LoRD 的格罗金实验](09-research-scripts.md)。
