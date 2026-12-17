# QQQ Q2｜MA200 在不同市场阶段的表现

2026-12-18 新加坡 · SharkQuant 原生历史研究 · 仅研究，未部署或交易

## 结论

三段历史中，MA200 加 50% 底仓只有在 2000 年 4 月至 2009 年底同时提高了相对两项基准的年化收益并缩小了最大回撤，但该段仍亏损约 26%。2010–2016 年，两项指标均逊于两项基准。2017 年起的选型窗口内，50% 底仓改善了相对买入持有的回撤，代价是年化少 0.76 个百分点。不能把 Q1 的排序外推为长期结论。

2010–2016 年是关键反例。50% 底仓期末为 183,357 美元，比买入持有少 71,875 美元，累计交易成本约 1,908 美元。即使考虑费用的复利效应，也要单独研究减仓期间错过的行情。纯 MA200 在 2010、2011、2012 年分别成交 15、15、12 次。上下 1% 缓冲带把 50% 底仓在整个窗口的成交从 61 次降到 29 次，年化仍比买入持有低 4.71 个百分点。

## 设计与限制

- E 为 2000-04-03 至 2009-12-31，B 为 2010-01-01 至 2016-12-31，C 为 2017-01-01 至 2026-12-15。每段重置 100,000 美元及信号，不能拼成一条连续持仓曲线。E 和 B 属于回看式跨时期检验，C 参与过选型。过滤规则均属探索性测试。
- 初始 E 计划从 2000-01-01 开始。平台归一化预热需要 1998-12-15 起的行情，可用起点为 1999-03-10，故统一顺延到 4 月，未纳入 2000 年一季度。失败任务另列。
- 数字 0 表示一次买入，1 表示首年分 12 次各买 8,300 美元，均用期初资金，按整股成交。4、8、9 分别是 MA200 在弱势时调到 0%、50%、75%。强势时调到 100%。只在状态变化时再平衡，实际仓位会漂移。
- 单边佣金 1 bp 和滑点 4 bp，cost 同时加倍。日线收盘产生信号，下个交易日开盘执行。未计额外现金利息，未确认分红复权方式，结果只代表本次行情口径。C 的五个基准和候选逐项回读 Q1 存量任务、请求源码和成交记录，没有重复提交。
- 附加测试聚焦 Q1 选出的 50% 底仓。数字后缀表示简单均线长度。two 要求连续两天收盘处于各自均线同侧才改变状态，初始未确认时持底仓。band 需要收盘高于均线 101% 才加仓，回落到均线 99% 或以下减仓，初始在区间内持底仓。

## 敏感性

C 窗口中 150、180、200 日均线年化介于 17.34% 和 17.57%，220 和 250 日降至 15.93% 和 15.86%。不据此重新选参。双倍成本年化减少 0.12 个百分点。band 在三段均减少交易并小幅改善年化和回撤，仍未解决 B 的落后。two 在 B 的回撤更大，在 E 的收益更低。下一步优先分解每段减仓造成的避损、错失上涨及交易摩擦。

## 原生结果

|编号|年化 %|最大回撤 %|Sharpe|成交|成本 USD|期末 USD|日线数|Job ID|
|---|---:|---:|---:|---:|---:|---:|---:|---|
|E-0|-8.05|-81.14|-0.080|1|49.97|44158.55|2452|45e7fcf89c3a4c57aa92bdc73b0f3c82|
|E-1|-5.03|-73.95|-0.027|12|49.57|60470.13|2452|44ec140aa852422aa6d5bd19d9590095|
|E-4|0.14|-49.51|0.091|79|2783.37|101363.97|2452|c7db62ae13fa47efa2af5a2785d47b47|
|E-8|-2.99|-62.77|-0.049|79|1203.04|74384.57|2452|5f7dee40289c4f069ece8ee9cd570aee|
|E-9|-5.20|-72.14|-0.083|79|557.64|59404.37|2452|8bd5114a4fcb4e2599f035017e25daab|
|B-0|14.35|-16.36|0.863|1|49.98|255231.90|1762|9070fa49c47940309c6dc0b7ec1c3001|
|B-1|14.05|-16.31|0.898|12|49.64|250578.85|1762|a5fc4f1fc4a74c7f95c2e4ab5a6888b9|
|B-4|3.90|-24.57|0.337|61|3169.71|130658.27|1762|7b018a5f0d1a4f89b9dd55bbc30aa37e|
|B-8|9.06|-17.41|0.650|61|1908.23|183357.20|1762|b5ea88c54b874fe2b88a4c986a49ac0d|
|B-9|11.69|-16.38|0.770|61|1065.98|216523.33|1762|10db1c49f276460f886dd2ed8d299e11|
|C-0|18.10|-35.61|0.839|1|49.98|523178.16|2502|4936d156191f4926bc18c2b1dd7b55e6|
|C-1|16.30|-35.48|0.778|12|49.43|449105.34|2502|1472e3eb2a87491db4efe4eeabc00db0|
|C-4|16.40|-23.19|0.978|38|4268.26|453046.57|2502|29708046617249649048f3663223406e|
|C-8|17.34|-25.62|0.953|38|2321.83|490635.85|2502|c30143cb4ed04e03ae051a572ad9b275|
|C-9|17.73|-30.55|0.900|38|1223.70|507178.34|2502|6bbdab793ff74b8fa9f7b5d54a5672dd|
|B-8-band|9.64|-17.10|0.686|29|959.58|190257.53|1762|4fa380fdb6ef4df29a7ab21feff8d844|
|B-8-two|9.24|-18.11|0.657|37|1142.87|185401.27|1762|bffaa7e7144b403582837530dd1715b8|
|E-8-band|-2.85|-62.05|-0.039|41|675.75|75414.96|2452|f6f33619088847049b9478621848de3d|
|E-8-two|-3.05|-62.25|-0.051|43|691.01|73956.84|2452|2b32d669fb584b72897c6f1ba55e2da5|
|C-8-150|17.45|-25.58|0.971|56|3646.11|495033.45|2502|c1c16101741147b19303e95e73484a21|
|C-8-180|17.57|-25.57|0.969|42|3005.57|500071.15|2502|86fbe6fa6ad54b41a28b081fec9bb7e8|
|C-8-220|15.93|-28.40|0.884|56|3397.62|434969.28|2502|af713d1e7a294717a1508f1dafe4bc74|
|C-8-250|15.86|-30.06|0.876|52|3187.74|432288.87|2502|215d059c460d4997a0f1732628030a1d|
|C-8-cost|17.22|-25.77|0.947|38|4614.10|485566.33|2502|462b17440cec40a58b48c8d5b535c8b8|
|C-8-two|17.37|-25.15|0.943|20|1342.25|492070.12|2502|21b74d335eb04900b284e08a70b6d93a|
|C-8-band|17.52|-25.58|0.959|22|1428.04|498105.14|2502|1365cfed9d6544b1aa919568714d1799|

初始 A 组失败任务（未计入结果）为 0bea89c790204f359e3e434452354dba、afe48c1c1e8041f0a5f2729bcc1c4287、8ffd340a0f1540c991284915eb8daa0c、c8d5c8edf9cf4b28a44485cabcc95176、5a947d6059a54c86a40f35f4341faee5。

## 复现

[Q1 源码与参数](qqq_q1_trend_20261217.md)。复现时按编号选择下列代码，替换对应日期和成本，为新请求提供独立幂等键。其余公共参数如下。

```json
{
  "initial_capital": 100000,
  "commission": 0.0001,
  "slippage": 0.0004,
  "start_date": "2017-01-01",
  "end_date": "2026-12-15",
  "execution_delay_bars": 0
}
```

### 0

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    if g.last == -1:
        order_target_percent(g.symbol, 1.0, reason="hold")
        g.last = 1
```

### 1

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    m = context.current_dt.month
    if m != g.month and g.n < 12:
        order_value(g.symbol, 8300.0, reason="monthly")
        g.month = m
        g.n += 1
```

### 4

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(200).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0, reason="regime")
        g.last = state
```

### 8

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(200).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```

### 9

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(200).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.75 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.75, reason="regime")
        g.last = state
```

### 8-150

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(152)
    g.last = -1
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(151, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 151:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(150).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```

### 8-180

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(182)
    g.last = -1
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(181, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 181:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(180).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```

### 8-220

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(222)
    g.last = -1
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(221, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 221:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(220).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```

### 8-250

```python
PERSIST_RUNTIME_STATE = True

def initialize(context):
    g.symbol = "USStock:QQQ"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="1d")
    context.set_metadata(direction_mode="long_only")
    context.set_warmup(252)
    g.last = -1
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(251, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 251:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(250).mean())
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```

### 8-two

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    on = p > float(c.tail(200).mean())
    prev = float(c.iloc[-2]) > float(c.iloc[:-1].tail(200).mean())
    if on != prev and g.last != -1:
        return
    state = 1 if on and prev else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```

### 8-band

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
    g.month = -1
    g.n = 0

def handle_data(context, data):
    b = get_history(201, "1d", ["high", "low", "close"], g.symbol)
    if len(b) < 201:
        return
    c = b["close"]
    p = float(c.iloc[-1])
    ma = float(c.tail(200).mean())
    on = p > ma * (0.99 if g.last == 1 else 1.01)
    state = 1 if on else 0
    if state != g.last:
        if on or g.last == 1 or 0.5 > 0:
            order_target_percent(g.symbol, 1.0 if on else 0.5, reason="regime")
        g.last = state
```
