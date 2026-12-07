# AKShare 源码阅读（十一）：期货与期权的数据从哪里来，怎么用——以沪金 au 为例

> 基于 [akfamily/akshare](https://github.com/akfamily/akshare) 源码分析。快照 `0aa4d48`，v1.20.74，2026-12-04，MIT License。
> 系列：AKShare 源码阅读（11/11）。
> 实测环境：Python 3.14.6 + AKShare 1.20.74。实时行情为 2026-12-07 收盘后快照，交易所日频/期权数据为 2026-12-04。数据仅用于演示接口，不构成投资建议。

## 目录

- [一句话：au 的数据不是一个接口](#一句话au-的数据不是一个接口)
- [生活比喻：官方仓库与二手市场](#生活比喻官方仓库与二手市场)
- [先分清 au 的七种写法](#先分清-au-的七种写法)
- [数据源地图](#数据源地图)
- [期货：六类数据](#期货六类数据)
  - [合约与规格](#合约与规格)
  - [实时行情与主力](#实时行情与主力)
  - [历史日线](#历史日线)
  - [结算、保证金、手续费](#结算保证金手续费)
  - [持仓、仓单、库存](#持仓仓单库存)
  - [基差与展期](#基差与展期)
- [期权：从合约月份到 T 型报价](#期权从合约月份到-t-型报价)
  - [月份与合约](#月份与合约)
  - [T 型报价](#t-型报价)
  - [交易所日行情与 Delta](#交易所日行情与-delta)
  - [隐含波动率](#隐含波动率)
  - [合约信息、手续费、保证金](#合约信息手续费保证金)
  - [历史行情](#历史行情)
- [把整条链路串起来](#把整条链路串起来)
- [优秀代码 1：主力合约怎么选出来的](#优秀代码-1主力合约怎么选出来的)
- [优秀代码 2：上期所日行情的标准化](#优秀代码-2上期所日行情的标准化)
- [优秀代码 3：T 型报价的拼接](#优秀代码-3t-型报价的拼接)
- [七个实测坑](#七个实测坑)
- [局限与建议](#局限与建议)

## 一句话：au 的数据不是一个接口

沪金期货和沪金期权的数据，分散在**上海期货交易所的官方文件**和**新浪、东方财富、九期网、唯爱、生意社、99 期货、openctp 等站点**里。AKShare 做的是把每一类数据分别包装成一个函数，而不是提供一个"au 全量数据"的 API。

按问题分类：

| 你想知道什么 | 首选接口 | 上游 |
|-------------|---------|------|
| 有哪些 au 合约、什么时候到期 | `futures_contract_info_shfe` | 上期所 |
| 合约规格（元/克、1000 克/手、最小变动） | `futures_contract_detail_em` | 东方财富 |
| 现在各合约什么价、持仓多少 | `futures_zh_realtime_sina` | 新浪 |
| 哪个是主力合约 | `futures_main_contract_sina` | 新浪 |
| 日线历史 | `futures_daily_shfe` / `futures_zh_daily_sina` / `futures_main_sina` | 上期所 / 新浪 |
| 结算价、保证金比例 | `futures_settle_shfe` | 上期所 |
| 实际手续费、每手保证金 | `futures_fee_9qihuo` | 九期网 |
| 会员成交/多空持仓排名 | `futures_rank_table_shfe` / `futures_hold_pos_sina` | 上期所 / 新浪 |
| 注册仓单、库存 | `futures_receipt` / `futures_inventory_em` | 上期所 / 东方财富 |
| 基差、展期收益率 | `futures_spot_price` / `futures_roll_yield` | 生意社 / 上期所 |
| 期权有哪些月份、T 型报价 | `option_commodity_contract_sina` / `option_commodity_contract_table_sina` | 新浪 |
| 期权日行情、Delta | `option_hist_shfe` | 上期所 |
| 期权隐含波动率 | `option_vol_shfe` | 上期所 |
| 期权合约信息 | `option_contract_info_ctp` | openctp |
| 期权手续费、保证金 | `option_fee_9qihuo` / `option_margin` | 九期网 / 唯爱期货 |

## 生活比喻：官方仓库与二手市场

把上期所想成**官方仓库**：结算价、保证金、仓单、合约参数以它为准，但它的数据是给"业务系统"准备的——文件格式固定、接口不友好、部分页面还有反爬。

新浪、东方财富、九期网这些是**二手市场**：它们把官方数据和自己的行情拼在一起，字段更全、调用更方便，但会限流、改版、偶尔写错字段名。

一个实用的原则：

- **影响资金和风控的数字**（结算价、保证金比例、仓单）优先用交易所官方接口；
- **看行情和做研究**（实时价、日线、T 型报价、手续费参考）可以用聚合接口；
- **跨源比较之前**先核对日期、合约、单位——同名"库存"在 99 期货和东方财富可能是不同频率、不同口径。

## 先分清 au 的七种写法

au 在不同接口里的"名字"完全不同，这是新手最容易卡住的地方：

| 写法 | 含义 | 出现的地方 |
|------|------|-----------|
| `au2702` | 上期所黄金期货合约（2027 年 2 月） | 交易所、CTP、东方财富 |
| `AU2702` | 同一个合约的大写形式 | 新浪的合约代码 |
| `AU0` | 新浪"黄金连续"，镜像当前主力合约 | `futures_zh_daily_sina`、`futures_main_sina` |
| `aum` / `aus` | 东财沪金主连 / 次主连 | `futures_hist_em` |
| `au2702C800` / `au2702P800` | 黄金看涨 / 看跌期权，行权价 800 元/克 | 期权接口 |
| `hj_qh` | 新浪黄金品种标识 | `futures_symbol_mark` |
| `黄金` / `黄金期权` / `沪金期权` | 中文品种名 | 新浪实时、期权行情、唯爱保证金 |

先查映射，再调接口：

```python
import akshare as ak

mark = ak.futures_symbol_mark()
print(mark[mark["symbol"] == "黄金"])
```

```text
        exchange symbol  mark
 上海期货交易所     黄金 hj_qh
```

注意：新浪的品种标识是 `hj_qh`（"黄金"的拼音首字母），不是 `au`；合约代码才是 `AU2702`。

东财的期货历史用另一套映射：

```python
print(
    ak.futures_hist_table_em().query("合约代码 in ['aum', 'aus', 'au2702']")
)
```

```text
 市场简称 合约中文代码   合约代码
 上期所 沪金2702 au2702
 上期所   沪金主连    aum
 上期所  沪金次主连    aus
```

## 数据源地图

```mermaid
flowchart LR
    subgraph EX["交易所官方"]
        SHFE["上期所 SHFE<br/>期货 + 黄金期权"]
        DCE["大商所 DCE<br/>瑞数反爬，多接口暂不可用"]
        CZCE["郑商所 CZCE<br/>zip / 定宽文本"]
        CFFEX["中金所 CFFEX"]
        GFEX["广期所 GFEX"]
        INE["上期能源 INE"]
    end

    subgraph AGG["聚合与专业站点"]
        SINA["新浪财经<br/>实时 / 日线 / 持仓 / 期权 T 型"]
        EM["东方财富<br/>历史 / 库存 / 合约详情"]
        Q9["九期网<br/>手续费"]
        WA["唯爱期货<br/>期权保证金"]
        PP["生意社<br/>现货与基差"]
        N99["99 期货<br/>库存"]
        CTP["openctp<br/>期权合约信息"]
    end

    subgraph API["AKShare 接口"]
        F1["futures_daily_shfe<br/>futures_settle_shfe<br/>futures_contract_info_shfe<br/>futures_warehouse_receipt_shfe"]
        F2["futures_zh_realtime_sina<br/>futures_main_contract_sina<br/>futures_zh_daily_sina<br/>futures_hold_pos_sina"]
        F3["option_hist_shfe<br/>option_vol_shfe"]
        F4["futures_fee_9qihuo<br/>option_fee_9qihuo<br/>option_margin"]
        F5["futures_spot_price"]
        F8["futures_roll_yield"]
        F9["futures_inventory_em<br/>futures_inventory_99<br/>futures_contract_detail_em"]
        F6["option_commodity_contract_sina<br/>option_commodity_contract_table_sina"]
        F7["option_contract_info_ctp"]
    end

    SHFE --> F1
    SHFE --> F3
    SHFE --> F8
    SINA --> F2
    SINA --> F6
    Q9 --> F4
    WA --> F4
    PP --> F5
    EM --> F9
    N99 --> F9
    CTP --> F7
```

## 期货：六类数据

### 合约与规格

第一步永远是搞清楚"有哪些合约、每个合约的规则是什么"。

上期所的合约信息：

```python
contracts = ak.futures_contract_info_shfe(date="20261204")
print(
    contracts[contracts["合约代码"].str.startswith("au")]
    .head(3)[["合约代码", "上市日", "到期日", "最后交割日", "挂牌基准价", "交易日"]]
)
```

```text
  合约代码        上市日        到期日      最后交割日   挂牌基准价        交易日
au2612 2025-11-18 2026-12-15 2026-12-16  943.70 2026-12-04
au2701 2026-10-16 2027-01-15 2027-01-18  889.74 2026-12-04
au2702 2026-01-16 2027-02-15 2027-02-16 1048.24 2026-12-04
```

接口返回全部 au 合约（这次是 8 个，au2612 到 au2712）。`挂牌基准价` 是合约上市时的参考价，不是当前价。

合约的详细规格在东财：

```python
detail = ak.futures_contract_detail_em(symbol="AU2612")
print(
    detail[
        detail["item"].isin(
            ["报价单位", "交易单位", "最小变动价格",
             "最初交易保证金", "跌涨停板幅度", "交易时间",
             "最后交易日", "上市交易所"]
        )
    ].to_string(index=False)
)
```

```text
   item                                         value
   报价单位                                      元(人民币)/克
   交易单位                                       1000克/手
   交易时间 上午9:00-11:30,下午13:30-15:00,下午21:00-次日2:30(夜盘)
   上市交易所                                       上海期货交易所
最初交易保证金                                       合约价值的4%
 跌涨停板幅度                                   上一交易日结算价±3%
  最后交易日    合约月份的15日(遇国家法定节假日顺延,春节月份等最后交易日交易所可另行调整并通知)
 最小变动价格                                       0.02元/克
```

这张表解释了 au 的四个关键单位：**报价元/克、合约 1000 克/手、最小变动 0.02 元/克、最后交易日是合约月 15 日**。`最初交易保证金 4%` 是合约文本里的初始值，**不是当前实际保证金**——实际比例见后面的 `futures_settle_shfe`（这次是 16%）。

### 实时行情与主力

按品种拿全部合约的实时行情：

```python
gold = ak.futures_zh_realtime_sina(symbol="黄金")
print(gold[["symbol", "name", "trade", "volume", "position"]])
```

```text
symbol   name  trade  volume  position
   AU0   黄金连续 809.12  436846    160566
AU2702 黄金2702 809.12  436846    160566
AU2704 黄金2704 811.14   59504     71709
AU2706 黄金2706 813.02    7171     32818
AU2708 黄金2708 814.76    2552     18400
AU2710   黄金连续 816.98    2309      9101
AU2701 黄金2701 808.00    9980      5475
AU2712 黄金2712 819.46    1636      3481
AU2612 黄金2612 807.06    1674      3348
```

这里有三个值得注意的点：

1. `AU0` 和 `AU2702` 的 `trade / volume / position` 完全一致——连续合约只是主力合约的镜像，不是独立资产；
2. `AU2710` 的 `name` 被上游写成"黄金连续"，但它是真实合约，**不要用 name 判断连续/真实，用 symbol**；
3. 返回顺序按持仓量排序（接口默认 `sort=position`），不是按月份，也不是按主力顺序。

主力合约可以单独查：

```python
main = ak.futures_main_contract_sina(symbol="shfe")
print(main[main["合约"].str.startswith("AU")])
```

```text
    合约
AU2702
```

`futures_display_main_sina()` 则给出"连续代码"和交易所的映射：

```text
symbol exchange name
   AU0     shfe 黄金连续
```

单合约的实时行情用：

```python
print(ak.futures_zh_contract_realtime_sina(
    symbol="AU2702", market="CF", adjust="0"
))
```

```text
symbol   time  open   high    low  current_price  bid_price  ask_price  buy_vol  sell_vol     hold  volume  avg_price  last_close  last_settle_price
黄金2702 150000 784.8 816.86 780.66         809.12     809.02      809.2        3         5 160566.0  436846      803.1      809.12             802.34
```

注意 `symbol` 参数这里要传 `AU2702`，不是中文"黄金"；`market="CF"` 表示商品期货。

### 历史日线

官方口径的上期所日行情：

```python
daily = ak.futures_daily_shfe(date="20261204")
print(
    daily[daily["variety"] == "AU"][
        ["symbol", "open", "high", "low", "close",
         "settle", "volume", "open_interest", "turnover"]
    ]
)
```

```text
symbol    open    high     low   close  settle  volume open_interest     turnover
AU2612  802.84  810.66   781.6   782.7     801    2994          3864   239823.060
AU2701  804.26  811.18  782.12  783.42  801.46    9012          5382   722284.322
AU2702   806.5  812.32  782.88  784.26  802.34  455701        158853 36562759.126
AU2704   808.6   814.4  784.94  786.32  804.74   68180         71737  5486798.368
AU2706     810   816.4     787  788.48  808.26   10465         32133   845847.970
AU2708   812.1   818.1  788.88  790.18  805.58    1752         18385   141137.904
AU2710  815.18  820.14  791.28  792.66   808.9    1198          9090    96908.576
AU2712  819.22  822.32  793.52  794.74   809.2     841          3278    68053.726
```

这是最"硬"的一份数据：每个合约、交易所结算价、成交额、持仓量都有。缺点是要按日期逐日抓，而且上期所非交易日/无数据时可能返回空表。

新浪的连续/单合约日线：

```python
print(ak.futures_zh_daily_sina(symbol="AU0").tail(3))
```

```text
      date  open   high    low  close  volume   hold  settle
2026-12-03 782.0 793.22 779.48 791.62  370587 166287  785.50
2026-12-04 806.5 812.32 782.88 784.26  455701 158853  802.34
2026-12-07 784.8 816.86 780.66 809.12  436846 160566  803.10
```

把 12-04 的这一行和官方日行情对上：`close=784.26`、`settle=802.34`、`volume=455701`、`open_interest=158853`，和 **AU2702** 完全一致。也就是说：

> `AU0` 的"连续"数据会随主力切换而变；用它做历史回测时，必须先确认每个日期对应的真实合约。

另一个接口 `futures_main_sina(symbol="AU0", start_date=..., end_date=...)` 返回同样数据，但列名是中文（日期、开盘价、最高价、最低价、收盘价、成交量、持仓量、动态结算价）。

东财也有期货历史（`futures_hist_em`，主连代码 `aum`/`aus`），但它走 push2 行情服务器，属于会限流的那一类：

```text
ak.futures_hist_em(symbol="aum", ...)  # rate_limit: eastmoney_push2
```

实测调用国际黄金 `futures_global_hist_em(symbol="GC00Y")` 会直接抛：

```text
Push2RateLimitError: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多...
```

所以做 au 日线，优先用上期所官方接口或新浪；东财作为备选，并准备好切换。

### 结算、保证金、手续费

上期所的结算参数：

```python
settle = ak.futures_settle_shfe(date="20261204")
print(
    settle[settle["variety"] == "au"][
        ["symbol", "settle_price", "spec_long_margin_ratio",
         "hedge_long_margin_ratio", "trade_fee_ratio", "close_today_fee_ratio"]
    ]
)
```

```text
symbol  settle_price  spec_long_margin_ratio  hedge_long_margin_ratio  trade_fee_ratio  close_today_fee_ratio
au2612        801.00                    0.16                     0.15              0.0                    0.0
au2701        801.46                    0.16                     0.15              0.0                    0.0
au2702        802.34                    0.16                     0.15              0.0                    0.0
au2704        804.74                    0.16                     0.15              0.0                    0.0
au2706        808.26                    0.16                     0.15              0.0                    0.0
au2708        805.58                    0.16                     0.15              0.0                    0.0
au2710        808.90                    0.16                     0.15              0.0                    0.0
au2712        809.20                    0.16                     0.15              0.0                    0.0
```

**当前投机保证金 16%，套保 15%**；`trade_fee_ratio=0` 不代表免费，而是手续费按"元/手"收，不按比例收，比例字段自然是 0。

实际手续费和每手保证金看九期网：

```python
fee = ak.futures_fee_9qihuo(symbol="上海期货交易所")
print(
    fee[fee["合约代码"].astype(str).str.startswith("au")][
        ["合约名称", "合约代码", "现价", "保证金-买开",
         "保证金-每手", "手续费标准-开仓-元", "备注"]
    ].head(6)
)
```

```text
  合约名称   合约代码     现价  保证金-买开   保证金-每手 手续费标准-开仓-元   备注
黄金2612 au2612 801.00      16 128160.0         20  NaN
黄金2702 au2702 802.34      16 128374.4         20 主力合约
黄金2704 au2704 804.74      16 128758.4         10  NaN
黄金2706 au2706 808.26      16 129321.6         20  NaN
黄金2708 au2708 805.58      16 128892.8         10  NaN
黄金2710 au2710 808.90      16 129424.0         10  NaN
```

这里的 `symbol` 必须传**交易所名称**，不是"黄金"。传错品种名不会报错，可能返回别的交易所/品种的数据；拿到结果后要按 `合约代码.startswith("au")` 再过滤一次。

### 持仓、仓单、库存

会员多单排名（新浪，按合约）：

```python
print(ak.futures_hold_pos_sina(
    symbol="多单持仓", contract="AU2612", date="20261204"
).head(5))
```

```text
 名次 会员简称  多单持仓  比上交易增减
  1 华泰期货   393   -15.0
  2 方正中期   165    -6.0
  3 国泰君安   120   -18.0
  4 宏源期货    90     0.0
  5 中信期货    69   -36.0
```

交易所口径的完整排名用 `futures_rank_table_shfe(date="20261204", symbols="AU")`（这次返回 105 行、12 列，包含成交量、多单、空单三个榜）；汇总版用 `futures_rank_sum("20261204", "AU")`：

```text
symbol variety vol_top20 long_open_interest_top20 short_open_interest_top20
AU2612      AU    3573.0                   1572.0                    1671.0
AU2702      AU  692609.0                  92140.0                   41469.0
AU2704      AU  110582.0                  27785.0                    7310.0
AU2706      AU   14586.0                  16862.0                    7699.0
AU2708      AU    3148.0                  16832.0                     696.0
    AU      AU  824498.0                 155191.0                   58845.0
```

`symbol="AU"` 的那一行是**品种汇总**，其他行是单合约；分析主力时不要把它和 AU2702 混在一起。

仓单和库存：

```python
print(ak.futures_receipt(start_date="20261204", end_date="20261204", symbols="AU"))
print(ak.futures_inventory_em(symbol="沪金").tail(3))
```

```text
var  receipt  receipt_chg     date
 AU   119892            0 20261204

        日期     库存  增减
2026-12-03 119892 0.0
2026-12-04 119892 0.0
2026-12-07 119892 0.0
```

上期所仓单日报 `futures_warehouse_receipt_shfe("20261204")` 也能查到黄金仓单 119892、增减 0。三家数字一致，但**单位口径要分别看**：东财库存接口只写"库存"，仓单接口写"各品种的交易单位"，99 期货的库存历史更长（`futures_inventory_99("黄金")` 返回 981 行、从 2008 年开始，列为日期/收盘价/库存），频率与东财的近 60 个交易日日频不同。跨源比较前先确认"手/千克/克/吨"。

### 基差与展期

基差接口来自生意社：

```python
basis = ak.futures_spot_price(date="20261204", symbols="AU")
print(basis)
```

实测这次返回空表，并连续告警：

```text
UserWarning: 2026-12-04日生意社数据连接失败[错误信息:list.index(x): x not in list]，第1次尝试，最多5次
...
UserWarning: 2026-12-04日生意社数据连接失败, 如果当前交易日是 2018-09-12, 由于生意社源数据缺失, 无法访问, 否则为重复访问已超过5次，您的地址被网站墙了，请保存好返回数据，稍后从该日期起重试
```

这不是接口写错，而是**基差数据源本身不稳定**：生意社的页面结构、访问频率限制都会影响结果。做 au 基差时要准备备用方案（自己用现货价和期货结算价算，或换用其他现货数据源）。

不依赖现货的期限结构指标是展期收益率：

```python
print(ak.futures_roll_yield(date="20261204", symbol="AU"))
```

```text
 roll_yield near_by deferred
  -0.015739  AU2702   AU2704
```

近月 AU2702 结算价 802.34，远月 AU2704 结算价 804.74，远月更高（contango），展期收益率为负——对多头移仓是成本。`futures_roll_yield_bar` 可以一次看多个品种或多个合约的期限结构。

## 期权：从合约月份到 T 型报价

### 月份与合约

```python
print(ak.option_commodity_contract_sina(symbol="黄金期权"))
```

```text
 序号     合约
  1 au2701
  2 au2702
  3 au2704
  4 au2708
  5 au2706
```

返回顺序不是按月份排序的（2708 在 2706 前面），用之前先 `sort_values("合约")`。合约代码是 `标的月份`，不是完整期权代码；完整代码由"月份 + C/P + 行权价"组成，例如 `au2702C800`。

### T 型报价

给定月份，拿看涨/看跌两边的报价：

```python
t_quote = ak.option_commodity_contract_table_sina(
    symbol="黄金期权", contract="au2702"
)
print(
    t_quote[(t_quote["行权价"] >= 792) & (t_quote["行权价"] <= 816)][
        ["行权价", "看涨合约-看涨期权合约", "看涨合约-最新价",
         "看涨合约-持仓量", "看跌合约-看跌期权合约",
         "看跌合约-最新价", "看跌合约-持仓量"]
    ]
)
```

```text
 行权价 看涨合约-看涨期权合约  看涨合约-最新价  看涨合约-持仓量 看跌合约-看跌期权合约  看跌合约-最新价  看跌合约-持仓量
 792  au2702C792     43.14     129.0  au2702P792     24.84       223
 800  au2702C800     37.36    2146.0  au2702P800     28.78      1384
 808  au2702C808     34.00     300.0  au2702P808     32.30       230
 816  au2702C816     30.22     224.0  au2702P816     36.44        97
```

这就是标准的 T 型报价：中间是行权价，左边看涨、右边看跌。行权价间隔这次是 8 元/克（不同月份、不同标的价格下会变化）。

### 交易所日行情与 Delta

T 型报价是新浪的实时视图；如果要历史/结算口径，用上期所官方文件：

```python
quotes = ak.option_hist_shfe(symbol="黄金期权", date="20261204")
print(
    quotes[quotes["合约代码"].str.match(r"au2702[CP](792|800|808|816)")][
        ["合约代码", "开盘价", "最高价", "最低价", "收盘价",
         "结算价", "成交量", "持仓量", "德尔塔"]
    ]
)
```

```text
      合约代码    开盘价    最高价    最低价   收盘价   结算价  成交量  持仓量       德尔塔
au2702C792  36.88  45.04  29.14 29.40 41.96  135  139  0.566655
au2702C800     35  40.34  25.88 25.94 37.94 3909 2521  0.532151
au2702C808     32  36.04  22.78 22.78 34.22  328  291  0.497845
au2702C816  27.28  32.04  19.98 19.98 30.66  276  232  0.463685
au2702P792  25.94  37.68  24.86 37.00 31.64  196  215 -0.431645
au2702P800     30   42.5  28.28 41.34 35.60  548 1316 -0.466143
au2702P808  33.02  47.22   32.2 46.20 39.86  191  199 -0.500448
au2702P816    37  52.44   36.5 51.60 44.30   94   86 -0.534623
```

上期所的期权日行情文件同时给出 Settlement、Delta 和成交量/持仓量；`option_hist_shfe` 一次返回该品种所有合约（这次 710 行、15 列）。注意它的实现会捕获所有异常并返回空表（后面"坑"里会讲），所以拿到空表时要先检查日期和品种。

### 隐含波动率

```python
vol = ak.option_vol_shfe(symbol="黄金期权", date="20261204")
print(vol)
```

```text
  合约系列    成交量   持仓量  持仓量变化        成交额  行权量     隐含波动率
au2701 188932 36929    348 149678.140    0  0.341944
au2702  40546 35901   1351  58888.286    0  0.302532
au2704   2883  7886   -276   6512.568    0  0.289806
au2706    450  1374     96   1311.976    0  0.274573
au2708     53   856     14    115.170    0   0.28764
    小计 232864 82946   1533 216506.140    0
```

这里最后一行是"小计"汇总，不是合约系列；做期限结构图之前必须过滤掉，否则会把汇总当成年化波动率的一个点。

### 合约信息、手续费、保证金

openctp 的期权合约信息适合做合约字典：

```python
ctp = ak.option_contract_info_ctp()
print(
    ctp[ctp["品种ID"] == "au_o"][
        ["交易所ID", "合约ID", "合约名称", "合约乘数", "最小变动价位",
         "最后交易日", "标的合约ID", "期权类型", "行权价"]
    ].head(6)
)
```

```text
交易所ID        合约ID        合约名称  合约乘数  最小变动价位      最后交易日 标的合约ID 期权类型    行权价
 SHFE au2701C1000 au2701C1000  1000    0.02 2026-12-25 au2701    1 1000.0
 SHFE au2701C1008 au2701C1008  1000    0.02 2026-12-25 au2701    1 1008.0
 SHFE au2701C1016 au2701C1016  1000    0.02 2026-12-25 au2701    1 1016.0
 SHFE au2701C1024 au2701C1024  1000    0.02 2026-12-25 au2701    1 1024.0
 SHFE au2701C1032 au2701C1032  1000    0.02 2026-12-25 au2701    1 1032.0
 SHFE au2701C1040 au2701C1040  1000    0.02 2026-12-25 au2701    1 1040.0
```

`品种ID` 是 `au_o`（黄金期权），不是 `au`；`期权类型` 的 1/2 是看涨/看跌编码，具体含义以 CTP 文档为准。这个接口返回 28,298 行，涵盖多个交易所，使用前先按交易所和品种过滤。

九期网的手续费：

```python
option_fee = ak.option_fee_9qihuo(symbol="黄金期权")
print(
    option_fee[option_fee["期权品种"].astype(str).str.startswith("黄金期权2702")][
        ["期权品种", "现价", "成交量", "权利金", "开仓", "平今",
         "手续费(开+平)", "每跳净利/元"]
    ].head(4)
)
```

```text
                      期权品种   现价  成交量   权利金   开仓 平今 手续费(开+平)  每跳净利/元
黄金期权27021000 (au2702C1000) 1.10 5194 1100元 2.1元 0元     2.1元    17.9
黄金期权27021008 (au2702C1008) 0.90   16  900元 2.1元 0元     2.1元    17.9
黄金期权27021016 (au2702C1016) 0.76    7  760元 2.1元 0元     2.1元    17.9
黄金期权27021024 (au2702C1024) 0.62   19  620元 2.1元 0元     2.1元    17.9
```

唯爱期货的保证金：

```python
margin = ak.option_margin(symbol="沪金期权")
print(
    margin[["合约标的", "合约代码", "结算价", "交易乘数",
            "买方权利金", "卖方保证金", "开仓手续费"]].head(3)
)
```

```text
    合约标的       合约代码    结算价  交易乘数  买方权利金    卖方保证金  开仓手续费
沪金au2701 au2701C592 209.46  1000 209460 337693.6      2
沪金au2701 au2701C600 201.46  1000 201460 329693.6      2
沪金au2701 au2701C608 193.46  1000 193460 321693.6      2
```

注意这里的中文名是**"沪金期权"**，不是"黄金期权"。传"黄金期权"会得到 `IndexError: index 0 is out of bounds for axis 0 with size 0`——接口页面只认它自己的品种名。

### 历史行情

单个期权合约的日线：

```python
print(ak.option_commodity_hist_sina(symbol="au2701C1000").tail(3))
```

```text
      date  open  high  low  close  volume
2026-12-03  0.24  0.36 0.24   0.30     998
2026-12-04  0.54  0.80 0.28   0.32    6235
2026-12-07  0.28  0.68 0.28   0.50    6415
```

必须用**仍在交易**的合约。拿已到期的 `au2612C608` 调用，上游返回空字符串，接口抛：

```text
DataParsingError: 无法解析上游返回的数据：Expecting value: line 1 column 1 (char 0)；附近内容：''
```

先用 `option_commodity_contract_sina` 或 `option_contract_info_ctp` 确认合约还在交易，再取历史。

## 把整条链路串起来

```mermaid
flowchart LR
    A["futures_symbol_mark<br/>黄金 → hj_qh"] --> B["futures_zh_realtime_sina<br/>列出 au 合约"]
    B --> C["futures_main_contract_sina<br/>主力 AU2702"]
    C --> D["futures_daily_shfe<br/>官方日行情"]
    C --> E["futures_settle_shfe<br/>保证金 / 结算"]
    C --> F["futures_rank_table_shfe<br/>持仓排名"]
    E --> G["futures_fee_9qihuo<br/>手续费 / 每手保证金"]
    D --> H["futures_roll_yield<br/>期限结构"]
    C --> I["option_commodity_contract_sina<br/>期权月份"]
    I --> J["option_commodity_contract_table_sina<br/>T 型报价"]
    I --> K["option_hist_shfe<br/>日行情 / Delta"]
    I --> L["option_vol_shfe<br/>隐含波动率"]
    J --> M["option_margin / option_fee_9qihuo<br/>保证金 / 手续费"]
```

一条最小可用的 au 研究链路（示意，未做异常处理）：

```python
import akshare as ak
import pandas as pd

DATE = "20261204"

# 1. 主力与合约
main = ak.futures_main_contract_sina(symbol="shfe")
main_au = main[main["合约"].str.startswith("AU")].iloc[0, 0]

# 2. 官方日行情（只保留 au）
daily = ak.futures_daily_shfe(date=DATE)
au_daily = daily[daily["variety"] == "AU"]

# 3. 结算参数与实际费用
settle = ak.futures_settle_shfe(date=DATE)
au_settle = settle[settle["variety"] == "au"]

# 4. 期权：月份 → T 型报价 → 隐波
months = ak.option_commodity_contract_sina(symbol="黄金期权")
t_quote = ak.option_commodity_contract_table_sina(
    symbol="黄金期权", contract="au2702"
)
vol = ak.option_vol_shfe(symbol="黄金期权", date=DATE)
vol = vol[vol["合约系列"] != "小计"]

print(main_au)
print(au_daily[["symbol", "close", "settle", "volume", "open_interest"]])
print(au_settle[["symbol", "settle_price", "spec_long_margin_ratio"]])
print(t_quote.head(3))
print(vol.head(3))
```

## 优秀代码 1：主力合约怎么选出来的

### 源码

```python
# akshare/futures/futures_zh_sina.py:160-185
def _pick_main_contract(data_df: pd.DataFrame) -> str | None:
    """
    从某个品种的合约行情中选出主力合约
    新浪以“连续”行（如 PS0）镜像主力合约，取与其字段一致最多的真实合约；
    没有“连续”行的品种（如 10 年期国债期货）取持仓量最大的合约
    """
    is_continuous = data_df["symbol"].str.fullmatch(r"[A-Za-z]+0")
    real_df = data_df[~is_continuous]
    if real_df.empty:
        return None
    if is_continuous.any():
        continuous = data_df[is_continuous].iloc[0]
        field_list = [
            item
            for item in data_df.columns
            if item not in ("symbol", "exchange", "name")
        ]
        score = real_df[field_list].eq(continuous[field_list]).sum(axis=1)
        return real_df.loc[score.idxmax(), "symbol"]
    position = pd.to_numeric(real_df["position"], errors="coerce").fillna(0)
    return real_df.loc[position.idxmax(), "symbol"]
```

### 好在哪

- **不依赖上游直接告诉你主力是谁**：新浪的连续行是主力镜像，但没有 `is_main` 字段；代码用"哪一行和连续行字段最像"反推真实合约；
- **有兜底**：没有连续行的品种，直接取持仓量最大；
- **排除了连续行本身**：否则 `AU0` 自己会出现在候选里；
- **字段比较排除了 symbol/exchange/name**：这三列本来就不应该相等。

这次运行 `futures_main_contract_sina("shfe")` 得到 `AU2702`，正好对应 `AU0` 实时行的价格/成交量/持仓量。

### 模式

**镜像匹配（mirror matching）**：上游提供一个"汇总/连续"视图但不给外键时，用多个业务字段的相等性，从明细里反推出它对应哪一条。

### 骨架代码

```python
def pick_main(contracts: list[dict], continuous: dict | None = None) -> str | None:
    real = [c for c in contracts if not c["symbol"].endswith("0")]
    if not real:
        return None
    if continuous is not None:
        fields = [k for k in real[0] if k not in ("symbol", "exchange", "name")]
        return max(
            real,
            key=lambda c: sum(c.get(f) == continuous.get(f) for f in fields),
        )["symbol"]
    return max(real, key=lambda c: c.get("position") or 0)["symbol"]
```

注意：字段相等比较对浮点数很敏感。新浪之所以能用，是因为连续行就是复制主力的值；如果上游改成"最后成交价差一个 tick"，这个算法就会退化。代码里没有容差，是建立在"上游镜像"这个前提上的。

## 优秀代码 2：上期所日行情的标准化

### 源码

```python
# akshare/futures/futures_daily_bar.py:496-525（节选）
df = pd.DataFrame(
    [
        row
        for row in json_data["o_curinstrument"]
        if row["DELIVERYMONTH"] not in ["小计", "合计"]
        and row["DELIVERYMONTH"] != ""
    ]
)
try:
    df["variety"] = df["PRODUCTGROUPID"].str.upper().str.strip()
except KeyError:
    df["variety"] = (
        df["PRODUCTID"].str.upper().str.split("_", expand=True)
        .iloc[:, 0].str.strip()
    )
df["symbol"] = df["variety"] + df["DELIVERYMONTH"]
df["date"] = day.strftime("%Y%m%d")
df["VOLUME"] = df["VOLUME"].apply(lambda x: 0 if x == "" else x)
try:
    df["turnover"] = df["TURNOVER"].apply(lambda x: 0 if x == "" else x)
except KeyError:
    df["turnover"] = np.nan
df = df.rename(columns=cons.SHFE_COLUMNS)
df = df[~df["symbol"].str.contains("efp")]
df = df[cons.OUTPUT_COLUMNS]
df = df.reset_index(drop=True)
return df
```

### 好在哪

- **先清洗再命名**：剔除"小计/合计/空交割月"，再构造 `symbol`；
- **兼容两种上游字段**：优先 `PRODUCTGROUPID`，不存在时从 `PRODUCTID` 按 `_` 切；
- **空字符串成交量转 0**：上期所的无成交合约给空字符串，直接 `to_numeric` 会变 NaN，而业务上应该是 0；
- **剔除 EFP**：`efp` 是期转现行，不是普通合约行情；
- **统一到固定输出列**：下游不用关心上游有多少个英文字段。

### 模式

**先过滤、再派生、后投影（filter → derive → project）**：原始行 → 业务行 → 标准列。每一步只做一件事，顺序不能反——先按位置命名再过滤，就会把"小计"映射进错误的列。

### 骨架代码

```python
def normalize_rows(rows, subtotal_names, efp_marker):
    rows = [r for r in rows if r["month"] not in subtotal_names and r["month"]]
    for r in rows:
        r["symbol"] = f'{r["product"].upper()}{r["month"]}'
    rows = [r for r in rows if efp_marker not in r["symbol"]]
    return [
        {
            "symbol": r["symbol"],
            "date": r["date"],
            "close": float(r["close"] or 0),
            "volume": int(r["volume"] or 0),
            "open_interest": int(r["open_interest"] or 0),
        }
        for r in rows
    ]
```

## 优秀代码 3：T 型报价的拼接

### 源码

```python
# akshare/option/option_commodity_sina.py:91-112（节选）
up_df = pd.DataFrame(data_json["result"]["data"]["up"])
down_df = pd.DataFrame(data_json["result"]["data"]["down"])
temp_df = pd.concat([up_df, down_df], axis=1)
temp_df.columns = [
    "看涨合约-买量",
    "看涨合约-买价",
    "看涨合约-最新价",
    "看涨合约-卖价",
    "看涨合约-卖量",
    "看涨合约-持仓量",
    "看涨合约-涨跌",
    "行权价",
    "看涨合约-看涨期权合约",
    "看跌合约-买量",
    "看跌合约-买价",
    "看跌合约-最新价",
    "看跌合约-卖价",
    "看跌合约-卖量",
    "看跌合约-持仓量",
    "看跌合约-涨跌",
    "看跌合约-看跌期权合约",
]
```

### 好在哪

- **一行 `concat(axis=1)` 拼出 T 型**：新浪把看涨、看跌拆成两个等长列表，行权价在两边都有；
- **列名把方向写进前缀**：`看涨合约-最新价` / `看跌合约-最新价`，避免后续 pivot 时混淆；
- **数值统一 `to_numeric`**：上游有 `"-"`、空字符串、`None`，全部转 NaN。

### 风险

这个实现**假设看涨表和看跌表的行数、行序完全一致**，且行权价列在两边的值相同。`pd.concat(axis=1)` 不会做任何对齐校验；如果某一侧缺一行，51 行 + 50 行会静默错位，价格和行权价就对不上了。

更稳的写法是先断言，或者按行权价 merge：

```python
assert len(up_df) == len(down_df)
assert (up_df["行权价"].astype(float) == down_df["行权价"].astype(float)).all()
```

或者：

```python
merged = up_df.merge(down_df, on="行权价", how="outer", validate="one_to_one")
```

**模式：把"上游两表平行"这种隐含假设写成断言**，否则一次上游改版就会产出错误但"看起来正常"的 T 型表。

## 七个实测坑

1. **`futures_fee_9qihuo` 的 `symbol` 是交易所，不是品种**。传"上海期货交易所"，再用 `合约代码.startswith("au")` 过滤；传"黄金"可能拿到别的品种的数据而不报错。
2. **`option_margin` 的中文名是"沪金期权"**。传"黄金期权"会 `IndexError`；先用 `option_margin_symbol()` 查可用名称。
3. **`option_vol_shfe` 返回里带"小计"行**。做期限结构、画图、求均值前必须 `df[df["合约系列"] != "小计"]`。
4. **过期期权合约取不到历史**。`option_commodity_hist_sina("au2612C608")` 返回空文本并抛 `DataParsingError`；换成仍在交易的 `au2701C1000` 正常。
5. **新浪实时行的 `name` 字段会错**。`AU2710` 被标成"黄金连续"；判断连续/真实合约只看 `symbol` 是否以 `0` 结尾。
6. **东财 push2 会限流**。`futures_global_hist_em("GC00Y")` 实测直接抛 `Push2RateLimitError`；`futures_hist_em` 也在 `rate_limit: eastmoney_push2` 清单里。au 日线优先官方或新浪。
7. **不同来源的"库存"不是同一个数**。东财是近 60 个交易日日频，99 期货是 2008 年以来的长历史（频率与东财不同），仓单日报是逐日"手/交易单位"；先统一频率和单位，再比较。

补充两个边界：

- 大商所（DCE）全站启用瑞数反爬，`futures_daily_dce`、`futures_position_rank_dce`、`option_hist_dce` 等接口目前会返回 412 或空表；这不是 AKShare 的 bug，是上游拒绝程序访问。
- 上期所的 `futures_daily_shfe` 对 404 静默返回空表、对其他错误给警告；期权的 `option_hist_shfe` 则把所有异常都吞成空表。拿到空表时先区分"非交易日/无数据"和"接口坏了"。

## 局限与建议

**局限：**

- 这些接口没有统一 schema：有的返回中文列名（`futures_main_sina`），有的英文（`futures_zh_daily_sina`），有的用 `au2702`、有的用 `AU2702`、有的用 `aum`；
- 单位不统一：期货报价元/克、合约 1000 克/手；期权权利金也是元/克 × 1000；库存/仓单的"手/千克/克"要逐个确认；
- 实时、日频、期权数据来自不同日期和不同上游，拼表前必须对齐交易日；
- 上期所期权接口部分异常被吞掉，静默空表会误导；
- 生意社基差源不稳定，实测失败并触发重试告警；DCE 接口因反爬不可用；
- 数据只用于研究，不能直接作为交易指令；结算、保证金、交割规则以交易所最新公告为准。

**建议：**

1. 先查映射（`futures_symbol_mark`、`futures_hist_table_em`、`option_margin_symbol`），不要硬编码中文名或大小写；
2. 权威数字（结算价、保证金、仓单）优先官方接口，聚合接口做交叉校验；
3. 每次取数带上日期，并把日期写进结果；不要把 12-04 的日频和 12-07 的实时混在一张表里；
4. 对会限流的源（东财 push2、生意社、DCE）做缓存、退避和备用源；
5. 对期权链先过滤"小计"、先确认合约未到期，再做 IV/Delta 分析。

以 au 为例，最小的研究闭环是：**合约规格 → 官方日行情 → 结算/保证金 → 持仓/库存 → 期权 T 型报价与隐波 → 展期收益率**。数据来源分散不是缺陷，而是这个市场的真实结构；AKShare 只是把每条通路分别铺好，选择哪条、怎么核对，仍然要由使用者负责。
