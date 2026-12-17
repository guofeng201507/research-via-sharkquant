# QQQ Q4 · 提前买回与熊市保护

2026-12-18 新加坡。仅历史研究，未部署或交易。[Q2 原始规则与基准](qqq_q2_robustness_20261218.md) · [Q3 成交归因](qqq_q3_attribution_20261218.md)

## 实验设计

SharkQuant 原生回测 6 种买回方式 × 3 个窗口，复用各窗口原始对照和双基准。E 为 2000-04-03 至 2009-12-31，B 为 2010-01-01 至 2016-12-31，C 为 2017-01-01 至 2026-12-15。每段独立使用 100,000 美元，整股、无杠杆。佣金 1 bp、滑点 4 bp 均为单边模型假设，收盘决策、下个交易日开盘成交。没有额外加入利息或股息，行情复权口径尚未核实。窗口已参加选型，不能当作独立样本外测试。

- BH 为一次买入，DCA 为首年每月 8,300 美元共 12 次。ref 为 MA200 ±1% 缓冲带，收盘价降至当日均线的 99% 或以下时调至 50%，升至 101% 以上时恢复满仓。仅在目标变动时交易，非连续保持固定权重。
- MA20 在减仓信号后首次从下方或相等上穿当日 SMA20 时恢复满仓。S75 同时点只恢复到 75%，长期趋势转强才补满。
- R5、R8、R10 分别在收盘价从减仓信号日（含）以来的最低收盘价反弹至少 5%、8%、10% 时恢复满仓。T20 在减仓信号后第 20 个交易日收盘发出恢复信号。所有变体在原规则先恢复时都按原规则买回。
- 为隔离买回时机，每个弱势阶段最多提前恢复一次。即使之后继续下跌，也要先越过长期上轨再跌至下轨才能重新减仓。这一限制是本次实验设计，结论不适用于允许二次减仓的规则。

## 结论

保留 ref 为对照，六个变体均不升级。B 的所有变体提高收益，最高 R5 年化 11.84%，仍低于买入持有 14.35% 和首年分批 14.05%。E 的所有变体均降低收益且扩大回撤。C 的 T20 年化改善约 0.30 个百分点，最大回撤幅度扩大约 8.84 个百分点。S75 相对原对照在 E、C 均同时损失收益和回撤保护。2008 年 MA20 和 S75 的年度收益略有改善，不能外推为全周期效果。

以 R5 为例，2000-09-12 减仓，2000-09-21 买回，下一次卖出在 2001-12-14。2022-01-21 减仓后于 02-01 买回。提前恢复的风险在于短暂反弹后仍可能长期满仓。后续若检验二次减仓，应控制重复交易次数，并把这种改变作为新的策略假设。

## 原生任务

|编号|年化 %|最大回撤 %|Sharpe|成交|成本 USD|期末 USD|日线数|Job ID|
|---|---:|---:|---:|---:|---:|---:|---:|---|
|E_ref|-2.85|-62.05|-0.039|41|675.75|75414.96|2452|f6f33619088847049b9478621848de3d|
|E_MA20|-6.33|-82.31|-0.050|41|515.72|52878.95|2452|3eaead62df1d4bbbb3f9b03771ca0f44|
|E_R5|-8.32|-83.05|-0.101|41|502.59|42909.95|2452|51723dcf33704a16b363f8e935c41a88|
|E_R8|-7.61|-82.12|-0.091|41|506.98|46239.36|2452|4500c5cac7c348129f5f8a6affdd8b70|
|E_R10|-8.14|-82.50|-0.112|41|497.28|43716.15|2452|c3dc1a8d604448ef99d71a7f89dfa048|
|E_S75|-4.44|-73.60|-0.058|53|590.51|64232.69|2452|62983521a52a4f1bbdc9c010626857d8|
|E_T20|-6.54|-82.18|-0.044|41|522.07|51736.09|2452|412b2e6548564594ba4442cfde1e08da|
|B_ref|9.64|-17.10|0.686|29|959.58|190257.53|1762|4fa380fdb6ef4df29a7ab21feff8d844|
|B_MA20|11.81|-19.58|0.783|29|1024.28|218197.49|1762|5b479b9c155444638316e5025c16aa09|
|B_R5|11.84|-17.06|0.777|29|1029.68|218581.81|1762|4c80b7d5c146499599eee05c8f0fabae|
|B_R8|10.48|-17.79|0.720|29|986.46|200584.97|1762|88e6f79af4e14b0799ef73232ffba0fe|
|B_R10|10.23|-17.11|0.709|29|978.98|197479.17|1762|93e74d7986ef43dc8e26ecd6c8ab9e50|
|B_S75|10.72|-18.37|0.738|39|991.00|203688.72|1762|d2aac8690c594e779a8e8ba84b626568|
|B_T20|11.66|-16.88|0.784|29|1014.19|216070.60|1762|402450e92b2646ba8c2c9f152f4f9857|
|C_ref|17.52|-25.58|0.959|22|1428.04|498105.14|2502|1365cfed9d6544b1aa919568714d1799|
|C_MA20|16.92|-35.55|0.828|23|1550.00|473401.48|2502|31586857c5e84b2a8c943bdd5118f155|
|C_R5|17.80|-36.05|0.850|23|1602.25|509982.37|2502|ceeae3ead49e4dc2ab660ec706163a94|
|C_R8|17.76|-35.53|0.863|23|1606.84|508164.33|2502|71170bb5206345f2a0815853b0d65868|
|C_R10|17.86|-34.77|0.895|23|1626.08|512725.92|2502|ee59e70cb3324b3bb21d8e801dd63bca|
|C_S75|17.23|-29.43|0.899|28|1489.18|486207.12|2502|ae08de0edb3f431eb8203893fb6a906c|
|C_T20|17.81|-34.42|0.877|22|1446.40|510685.72|2502|8f0c112c9f1b4dc28fbdf6279f3800d8|
|E_BH|-8.05|-81.14|-0.080|1|49.97|44158.55|2452|45e7fcf89c3a4c57aa92bdc73b0f3c82|
|E_DCA|-5.03|-73.95|-0.027|12|49.57|60470.13|2452|44ec140aa852422aa6d5bd19d9590095|
|B_BH|14.35|-16.36|0.863|1|49.98|255231.90|1762|9070fa49c47940309c6dc0b7ec1c3001|
|B_DCA|14.05|-16.31|0.898|12|49.64|250578.85|1762|a5fc4f1fc4a74c7f95c2e4ab5a6888b9|
|C_BH|18.10|-35.61|0.839|1|49.98|523178.16|2502|4936d156191f4926bc18c2b1dd7b55e6|
|C_DCA|16.30|-35.48|0.778|12|49.43|449105.34|2502|1472e3eb2a87491db4efe4eeabc00db0|

## 危机期核对

对 18 个实验、3 个 ref、3 个 BH，按原生成交重建收盘净值。初始现金减买入金额、加卖出金额、扣佣金，持股按 get_klines 日收盘计价，成交价已含滑点。三个窗口日线分别 2452、1762、2502 根。所有实验的卖出日期与对应 ref 逐笔一致。重算期末误差小于 0.01 美元，最大回撤误差小于 0.000001 个百分点。年度收益从上年末收盘净值算起，年度最大回撤以该值为起始高点，仓位跨年延续。2000 年从 4 月 3 日初始资金算起。差值为相对 ref 的百分点，正数表示改善。

|年份|规则|区间收益 %|区间最大回撤 %|收益差|回撤差|
|---|---|---:|---:|---:|---:|
|2000|BH|-43.67|-47.70|-8.70|-9.84|
|2000|ref|-34.97|-37.87|0.00|0.00|
|2000|MA20|-47.32|-51.09|-12.35|-13.22|
|2000|R5|-48.82|-52.49|-13.86|-14.62|
|2000|R8|-46.18|-50.03|-11.21|-12.17|
|2000|R10|-47.32|-51.09|-12.35|-13.22|
|2000|S75|-41.43|-44.78|-6.46|-6.92|
|2000|T20|-46.42|-50.26|-11.46|-12.39|
|2008|BH|-41.89|-50.04|-14.83|-18.99|
|2008|ref|-27.06|-31.05|0.00|0.00|
|2008|MA20|-25.71|-37.63|1.36|-6.59|
|2008|R5|-35.86|-46.99|-8.79|-15.94|
|2008|R8|-31.78|-42.83|-4.72|-11.79|
|2008|R10|-32.55|-42.82|-5.48|-11.78|
|2008|S75|-26.55|-34.22|0.51|-3.17|
|2008|T20|-29.94|-41.83|-2.87|-10.78|
|2022|BH|-33.07|-35.24|-11.68|-12.33|
|2022|ref|-21.39|-22.91|0.00|0.00|
|2022|MA20|-33.00|-35.18|-11.61|-12.27|
|2022|R5|-33.52|-35.68|-12.13|-12.77|
|2022|R8|-32.98|-35.16|-11.59|-12.25|
|2022|R10|-32.19|-34.39|-10.80|-11.48|
|2022|S75|-27.18|-29.03|-5.79|-6.11|
|2022|T20|-31.83|-34.05|-10.44|-11.14|

## Strategy API V2 复现

各窗口使用相同源码，参数见上文。submit_backtest 的 execution_delay_bars 为 0，重跑新实验使用新的幂等键。

### MA20

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(202)
    g.last = -1
    g.trend = -1
    g.age = 0
    g.low = 0.0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.trend == 1 else 1.01)
    target = g.last
    if on:
        target = 1.0
    elif g.trend != 0:
        target = 0.5
        g.low = p
        g.age = 0
    elif g.last == 0.5:
        g.age += 1
        g.low = min(g.low, p)
        if p > float(c.tail(20).mean()) and float(c.iloc[-2]) <= float(c.iloc[:-1].tail(20).mean()):
            target = 1.0
    g.trend = 1 if on else 0
    if target != g.last:
        order_target_percent(g.symbol, target, reason="q4_" + str(target))
        g.last = target
```

### R5

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(202)
    g.last = -1
    g.trend = -1
    g.age = 0
    g.low = 0.0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.trend == 1 else 1.01)
    target = g.last
    if on:
        target = 1.0
    elif g.trend != 0:
        target = 0.5
        g.low = p
        g.age = 0
    elif g.last == 0.5:
        g.age += 1
        g.low = min(g.low, p)
        if p >= g.low * 1.05:
            target = 1.0
    g.trend = 1 if on else 0
    if target != g.last:
        order_target_percent(g.symbol, target, reason="q4_" + str(target))
        g.last = target
```

### R8

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(202)
    g.last = -1
    g.trend = -1
    g.age = 0
    g.low = 0.0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.trend == 1 else 1.01)
    target = g.last
    if on:
        target = 1.0
    elif g.trend != 0:
        target = 0.5
        g.low = p
        g.age = 0
    elif g.last == 0.5:
        g.age += 1
        g.low = min(g.low, p)
        if p >= g.low * 1.08:
            target = 1.0
    g.trend = 1 if on else 0
    if target != g.last:
        order_target_percent(g.symbol, target, reason="q4_" + str(target))
        g.last = target
```

### R10

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(202)
    g.last = -1
    g.trend = -1
    g.age = 0
    g.low = 0.0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.trend == 1 else 1.01)
    target = g.last
    if on:
        target = 1.0
    elif g.trend != 0:
        target = 0.5
        g.low = p
        g.age = 0
    elif g.last == 0.5:
        g.age += 1
        g.low = min(g.low, p)
        if p >= g.low * 1.1:
            target = 1.0
    g.trend = 1 if on else 0
    if target != g.last:
        order_target_percent(g.symbol, target, reason="q4_" + str(target))
        g.last = target
```

### S75

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(202)
    g.last = -1
    g.trend = -1
    g.age = 0
    g.low = 0.0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.trend == 1 else 1.01)
    target = g.last
    if on:
        target = 1.0
    elif g.trend != 0:
        target = 0.5
        g.low = p
        g.age = 0
    elif g.last == 0.5:
        g.age += 1
        g.low = min(g.low, p)
        if p > float(c.tail(20).mean()) and float(c.iloc[-2]) <= float(c.iloc[:-1].tail(20).mean()):
            target = 0.75
    g.trend = 1 if on else 0
    if target != g.last:
        order_target_percent(g.symbol, target, reason="q4_" + str(target))
        g.last = target
```

### T20

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(202)
    g.last = -1
    g.trend = -1
    g.age = 0
    g.low = 0.0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.trend == 1 else 1.01)
    target = g.last
    if on:
        target = 1.0
    elif g.trend != 0:
        target = 0.5
        g.low = p
        g.age = 0
    elif g.last == 0.5:
        g.age += 1
        g.low = min(g.low, p)
        if g.age >= 20:
            target = 1.0
    g.trend = 1 if on else 0
    if target != g.last:
        order_target_percent(g.symbol, target, reason="q4_" + str(target))
        g.last = target
```
