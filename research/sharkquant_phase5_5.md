# Phase 5.5 | BTC 宏观投票的周调度与数据时间

2026-12-16，新加坡。SharkQuant MCP 0.7.7，网关报告构建 3b87c3e。对 [Phase 5.4](sharkquant_phase5_4.md) 进行回测接口黑盒复核。后端源码行及原始宏观发布时刻尚未核实。

**此前将回调标记时间当成因子取数时间，导致两条序列的比较错位。** 相同 K 线开始时间下，日线和 4h 的 304 对读数全部一致。周调度在开盘阶段只能看到前一根已完成日线。handle_data 在当前 K 线完成后看到该根，context.current_dt 仍是其开始时间。两条路径的可见信息与订单执行时刻不同。这与 Strategy API 调度约定一致。

## 三组对照

BTC/USDT 现货，2024-01-18 至 2026-12-12。三次历史回测记录 context.current_dt、get_history 返回的末根时间和四倍投票值。记录载体为模拟成交 reason，初始 10,000，盈亏不参与分析。时间均为 UTC。

|比较|一致数|
|---|---:|
|日线周调度与日线 handle_data 按同一回调标记配对|85/152|
|日线周调度与日线 handle_data 按末根 K 线时间配对|152/152|
|日线周调度与 4h handle_data 按末根 K 线时间配对|152/152|
|日线 handle_data 与 4h handle_data 按末根 K 线时间配对|304/304|
|周五 16:00 的 4h 读数与下周周调度读数|151/151|

4h 共 760 次记录。各周周四 00:00 和 16:00 的分值一致，周五 00:00、16:00 与周六 00:00 一致。67 个变分周在周四 16:00 与周五 00:00 两个采样点之间发生变化，未精确定位生效秒。与前轮归档的周调度和 4h 周五 16:00 两条序列均逐周复现。

## 首次分歧

|回调|标记时间|末根开始时间|票值|模拟成交时间|
|---|---|---|---:|---|
|日线周调度|02-02 16:00|02-01 16:00|1.00|02-02 16:00|
|日线 handle_data|02-02 16:00|02-02 16:00|0.75|02-03 16:00|
|4h handle_data|02-02 16:00|02-02 16:00|0.75|02-02 20:00|

日期为 2024 年。相同开始时间仅用于核对因子值，策略执行必须再核对收盘和可用时间。上一轮 F、G 使用的日线归档天然包含上一周的票，不能直接套用到 4h 的四周延迟。建议分别记录 bar_open、bar_close、decision_time、factor_as_of、release_time 与 fill_time，按决策时已发布的最后一条值取数。用周四数据复现周调度语义时仍应验证其可用时间。不得用下周归档值回填当周。宏观数据的初值、修订和发布时间仍需源头审计。

## 复现代码

三个独立的测量脚本。按相同起止日期运行，用 get_job 分页读取 executions，reason 依次为回调秒、末根秒、票数。仅用于回测。

~~~python
"""Weekly vote clock sched"""
def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.subscribe(frequency="1d")
    context.set_warmup(60)
    context.set_metadata(direction_mode="long_only")
    run_weekly(measure, weekday=5)

def measure(context, data=None):
    now = int(context.current_dt.timestamp())
    offset = (now - 1567785600) % 604800

    bars = get_history(2, "1d", ["close"], g.symbol)
    stamp = int(bars.index[-1].timestamp())
    vote = float(factor("liquidity_vote_26w", g.symbol))
    held = float(get_position(g.symbol).amount or 0) > 0
    tag = str(now) + "_" + str(stamp) + "_" + str(int(vote * 4))
    order_target_percent(g.symbol, 0.0 if held else 0.1, reason=tag)
~~~

~~~python
"""Weekly vote clock day"""
def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.subscribe(frequency="1d")
    context.set_warmup(60)
    context.set_metadata(direction_mode="long_only")


def handle_data(context, data=None):
    now = int(context.current_dt.timestamp())
    offset = (now - 1567785600) % 604800
    if offset not in [0, 28800, 518400, 547200, 460800]:
        return
    bars = get_history(2, "1d", ["close"], g.symbol)
    stamp = int(bars.index[-1].timestamp())
    vote = float(factor("liquidity_vote_26w", g.symbol))
    held = float(get_position(g.symbol).amount or 0) > 0
    tag = str(now) + "_" + str(stamp) + "_" + str(int(vote * 4))
    order_target_percent(g.symbol, 0.0 if held else 0.1, reason=tag)
~~~

~~~python
"""Weekly vote clock four"""
def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.subscribe(frequency="4h")
    context.set_warmup(60)
    context.set_metadata(direction_mode="long_only")


def handle_data(context, data=None):
    now = int(context.current_dt.timestamp())
    offset = (now - 1567785600) % 604800
    if offset not in [0, 28800, 518400, 547200, 460800]:
        return
    bars = get_history(2, "4h", ["close"], g.symbol)
    stamp = int(bars.index[-1].timestamp())
    vote = float(factor("liquidity_vote_26w", g.symbol))
    held = float(get_position(g.symbol).amount or 0) > 0
    tag = str(now) + "_" + str(stamp) + "_" + str(int(vote * 4))
    order_target_percent(g.symbol, 0.0 if held else 0.1, reason=tag)
~~~