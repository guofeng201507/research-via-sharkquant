# Phase 5.5 | BTC 宏观投票的周调度与数据时间

2026-12-16，新加坡。SharkQuant MCP 0.7.7，网关报告构建 3b87c3e。对 [Phase 5.4](sharkquant_phase5_4.md) 进行回测接口黑盒复核。已按该部署版本核对回测、实盘会话和宏观因子源码。原始宏观发布时刻仍待核验。

**此前将回调标记时间当成因子取数时间，导致两条序列的比较错位。** 相同 K 线开始时间下，日线和 4h 的 304 对读数全部一致。周调度在开盘阶段只能看到前一根已完成日线。handle_data 在当前 K 线完成后看到该根，context.current_dt 仍是其开始时间。两条路径的可见信息与订单执行时刻不同。这与 Strategy API 调度约定一致。

## 对 Phase 5.4 的更正

**定性：Phase 5.4 的配对方法有误。已复现的 67 次分歧均符合平台文档规定的回测时序。** 当时用相同的回调标记比较不同阶段的决策，误把 151/151 的跨周吻合当作平台周票错位的证据。按末根可见 K 线起点重新配对后，日线与 4h 的 304 对读数全部一致。参见[部署版本的时序约定](https://github.com/guofeng201507/sharkquant/blob/3b87c3e67aec0c676e86f76fbf8526e75817b9b3/docs/trading/STRATEGY_DEV_GUIDE.md#L398)。

- **历史结果的适用范围**。保留 Phase 5.4 各路径的原始收益。表中的“四周”是研究脚本对采样时间施加的额外延迟。日线周调度与 4h 收盘路径可能从不同周票起算，历史差额不能直接归因于平台错误或宏观传导周期。后续同口径比较应固定决策时刻、输入可见性、冷启动历史和成交规则。
- **待验证项**。按同一索引取得相同值，仅证明取值一致。周五日内是否已经发布所有输入，需要查源数据的发布时间及修订版本。持仓重启时能否恢复入场 ATR 和周票缓存，需要独立的重启测试。两项均不能从本次时钟实验得出结论。

## 源码核验

以下行号对应构建 3b87c3e，路径相对于 backend_api_python/app/services/。

- strategy_v2/runtime.py 2212、2230–2237、2267–2276 与 strategy_v2/data.py 274–280：开盘调度排除当前 K 线，收盘处理纳入当前 K 线。回调标记相同，所见数据截止不同。
- strategy_v2/runtime.py 569–585 与 factors/registry.py 448–454、493–500：综合票和分项均按可见 frame 的最后一个索引取数。
- factors/macro_liquidity_signal.py 276–285、358–369：按周五生成序列，以末根时间的 UTC 日期选择不晚于该日的最新周票。周四与周五分别匹配上周和本周。无需对整个因子统一平移一周。
- 同文件 47–67、225–255：发布日期只精确到日，部分序列使用当日最终值或初值请求失败时回退。周五日内决策能否获得同日全部输入仍需逐源核验。
- strategy_v2/runtime.py 2176–2181：预热数据可供查询，策略回调只遍历测试区间，启动前的周票缓存需另行初始化。2904–2935：实盘调度使用独立时钟，handle_data 在新 K 线到达时运行。不能仅按回调时钟对齐实盘和回测。
- strategy_v2/runtime.py 2872–2875、3211–3218、3242–3246：策略状态快照和恢复需要显式启用。依赖入场 ATR 或历史投票的策略应验证持仓重启和冷启动。

## 三组对照

BTC/USDT 现货，2024-01-18 至 2026-12-12。三次历史回测记录 context.current_dt、get_history 返回的末根时间和四倍投票值。记录载体为模拟成交 reason，初始 10,000，盈亏不参与分析。时间均为 UTC。

|比较|一致数|
|---|---:|
|日线周调度与日线 handle_data 按同一回调标记配对|85/152|
|日线周调度与日线 handle_data 按末根 K 线时间配对|152/152|
|日线周调度与 4h handle_data 按末根 K 线时间配对|152/152|
|日线 handle_data 与 4h handle_data 按末根 K 线时间配对|304/304|
|周五 16:00 的 4h 读数与下周周调度读数|151/151|

4h 共 760 次记录。各周周四 00:00 和 16:00 的分值一致，周五 00:00、16:00 与周六 00:00 一致。有 67 周的周四 16:00 与周五 00:00 两个 K 线起点对应的评分不同。采样点只标识 K 线起点，不能据此推断数据实际发布的时刻。与前轮归档的周调度和 4h 周五 16:00 两条序列均逐周复现。

## 首次出现不同读数的回调

|回调|标记时间|末根开始时间|票值|模拟成交时间|
|---|---|---|---:|---|
|日线周调度|02-02 16:00|02-01 16:00|1.00|02-02 16:00|
|日线 handle_data|02-02 16:00|02-02 16:00|0.75|02-03 16:00|
|4h handle_data|02-02 16:00|02-02 16:00|0.75|02-02 20:00|

日期为 2024 年。相同开始时间仅用于核对因子值，策略执行必须再核对收盘和可用时间。上一轮 F、G 使用的日线归档天然包含上一周的票，不能直接套用到 4h 的四周延迟。建议分别记录 bar_open、bar_close、decision_time、factor_as_of、release_time 与 fill_time，按决策时已发布的最后一条值取数。用周四数据复现周调度语义时仍应验证其可用时间。不得用下周归档值回填当周。宏观数据的初值、修订和发布时间仍需源头审计。

## MCP 复核要点

在 0.7.7 上，先读取 `get_strategy_authoring_contract(sections=["system_contract"])` 的回调时序，再核对 `get_factor` 的 `input_semantics`、`availability` 和 `caveats`。默认 starter 摘要未完整说明上述区别。回测对账时需同时采集回调阶段、标记时间和最后可见 K 线索引。成交记录的 signal_time 不能单独证明当时可用的宏观数据版本。

建议 MCP 默认摘要增加结构化时序说明，回测按需提供逐次决策记录，包含 callback、current_dt、decision_time、last_visible_bar_open、last_visible_bar_close、factor_as_of、release_time、release_precision、vintage、fallback_used 和 earliest_fill_time。只有日期时 release_time 留空并注明精度。以上为接口建议，现有复现实验仍使用下方脚本。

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