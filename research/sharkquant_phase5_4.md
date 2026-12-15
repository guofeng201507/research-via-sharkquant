# Phase 5.4 | BTC 原生回测对账与执行压力

2026-12-15 · [Phase 5.3](sharkquant_phase5_3.md) 的全区间数字采用区间内初始化。本文采用区间前 140 根 4h K 线预热，初始空仓。结果仅为历史模拟。

**先核对宏观投票的时间，再评估上线。** 原生 V22 与研究回放的差异已定位。F、G 的归档票回放也能逐笔复现，但 4h 动态读取版本另有冷启动和周票时间差。以下是近期历史结果。收益和回撤单位为 %。

|来源|F 收益 / 回撤|G 收益 / 回撤|
|---|---|---|
|归档日线票，含启动前投票|106.89 / −15.27|73.04 / −9.16|
|归档日线票，去掉启动前投票|75.10 / −15.27|60.32 / −9.88|
|4h 直接读票，启动后积累|75.92 / −14.96|63.67 / −9.88|

原生动态版每周五 16:00 UTC 记录一次因子，按实际时间戳满 29 天后用于信号。启动前没有 g.scores 历史，缺分跳过。第一阶段只改变有无历史票，第二阶段固定同样的冷启动，改为 4h 读票。两阶段影响依赖此顺序。

单独原生诊断回测记录 152 周，按同一信号时间与 [Phase 5.3](sharkquant_phase5_3.md) 日线归档比对，67 周不同。4h 值与下一周日线值在 151 个可比较周全部一致，末周无下一周对照。按这组实测值及缺失时跳过重放，与原生动态 F 的 23 笔、G 的 32 笔进出时间全部相符。尚不能区分周调度、数据可用时刻和历史版本对齐差异，也无法据此认定哪条序列泄漏。不可直接把下一周的历史值用作可交易信号。

纸面前向跟踪尚未启动。本轮只进行历史回测和研究复算。

## 原生逐笔核对

BTC/USDT 现货，UTC 4h，早期 2020-01-01 至 2023-12-31，近期 2024-01-18 至 2026-12-12。Binance 数据由 SharkQuant get_klines 获取。单边手续费 7.5 bp、滑点 5 bp。V 是 V22，F 为 26 周投票延迟四周后至少 0.5 才入场，G 用该分值缩放仓位。F、G 主表使用上轮归档周票，不能直接代替在线因子验证。

近期首次分歧在 2024-01-29 16:00 UTC 开盘的信号 K 线。冷启动 ATR 为 524.8434，高于前 20 根 ATR 均值 524.4974，20:00 进入。预热后为 526.2006，低于 527.8852，首笔延至 01-30 04:00，02-01 04:00 退出，02-08 00:00 再入，03-15 04:00 退出。原来的单笔 +57.66% 变为 V/F 的 −3.69%、+52.92%，G 第二笔为 +39.69%。其余交易时间一致。

补足预热后，近期 V、F、G 分别与平台原版和两次归档投票原生回放逐笔对齐 36、22、34 笔，进出时间全匹配，单笔复利因子最大绝对差小于 0.00000003。早期为本地逻辑复算，未做早期原生逐笔对账。近期 V 的 91.31% 修正为 78.71%，F 的 121.47% 修正为 106.89%，G 的 102.78% 修正为 73.04%。

## 组合和延迟成交

每格为累计净收益 % / 最大回撤 %。mix 指 3、4、5 周三个入场权重取均值，共享单一持仓。延迟指在下一开盘基础上，买卖均额外推迟相应根数，挂起期间不重发。原始笔数及滚动年度双胜次数按无额外延迟计。双胜要求收益和回撤都严格优于持有及月度定投。每月空仓重启，窗口开始前预热 140 根。早期 35 窗，近期 23 窗。

|区间|版本|原始|加 4h|加 8h|加 12h|笔数|双胜|
|---|---|---|---|---|---|---|---|
|早期|V|505.94 / -42.42|493.66 / -33.58|477.58 / -42.96|546.30 / -36.15|40|17|
|早期|F|533.89 / -42.42|623.97 / -33.58|717.42 / -40.45|759.40 / -32.87|28|20|
|早期|G|256.61 / -34.91|298.51 / -29.47|355.63 / -38.49|385.66 / -31.58|30|13|
|早期|Fmix|483.14 / -42.42|580.55 / -33.58|671.25 / -40.45|717.96 / -32.87|30|20|
|早期|Gmix|260.03 / -34.75|304.99 / -28.37|371.00 / -37.06|400.61 / -30.28|30|14|
|近期|V|78.71 / -22.71|95.24 / -20.24|80.86 / -23.25|62.99 / -25.52|36|11|
|近期|F|106.89 / -15.27|137.96 / -15.98|116.88 / -19.95|95.25 / -19.88|22|14|
|近期|G|73.04 / -9.16|83.05 / -10.27|72.08 / -12.96|61.69 / -13.25|34|13|
|近期|Fmix|101.20 / -15.16|126.45 / -16.92|105.66 / -20.67|92.42 / -20.40|28|14|
|近期|Gmix|81.77 / -10.23|93.54 / -11.15|80.85 / -13.83|70.46 / -13.89|36|13|

## 随机漏单

按每个可执行的入场信号独立随机遗漏，仍能捕捉后续信号。每档 1,000 次，显示累计净收益百分数的 P5 / P50 / P95。未模拟连续断线或退出失败。

|区间|版本|漏 5%|漏 10%|漏 20%|
|---|---|---|---|---|
|早期|V|395.63 / 497.42 / 561.99|343.11 / 472.40 / 578.76|291.05 / 440.16 / 594.74|
|早期|F|403.41 / 533.89 / 592.38|366.29 / 513.12 / 613.03|304.90 / 465.37 / 620.82|
|早期|G|205.37 / 256.24 / 283.49|190.82 / 249.98 / 295.17|160.84 / 234.63 / 302.91|
|早期|Fmix|388.75 / 478.55 / 531.06|360.93 / 467.87 / 560.26|299.38 / 430.84 / 560.94|
|早期|Gmix|210.97 / 260.03 / 288.06|201.85 / 254.01 / 297.27|174.21 / 240.11 / 304.42|
|近期|V|63.98 / 78.71 / 89.91|57.49 / 77.73 / 92.05|48.14 / 75.24 / 98.52|
|近期|F|88.65 / 106.89 / 114.81|82.02 / 105.06 / 117.34|73.14 / 101.14 / 120.05|
|近期|G|59.74 / 72.92 / 78.15|57.29 / 72.07 / 79.73|50.52 / 69.11 / 80.65|
|近期|Fmix|86.47 / 101.20 / 108.90|77.18 / 100.21 / 111.09|68.85 / 95.26 / 113.10|
|近期|Gmix|71.63 / 81.77 / 86.88|63.36 / 80.61 / 88.37|58.08 / 78.09 / 90.04|

## 一年期蒙特卡洛

每组 5,000 条路径，14 天循环区块抽取 UTC 日收盘收益，合成 365 天。回撤为带符号日末回撤，P5 为较差尾部。条件于所选历史区间，未重新生成信号或模拟结构变化。以下数字均为百分数。

|区间|版本|收益 P5|收益 P50|回撤 P5|回撤 P50|回撤深于 20% 的路径占比|
|---|---|---|---|---|---|---|
|早期|V|-13.16|54.74|-35.94|-21.05|54.52|
|早期|F|-10.66|53.86|-34.76|-19.61|48.08|
|早期|G|-8.66|35.78|-27.99|-14.95|25.08|
|早期|Fmix|-9.49|52.37|-33.36|-19.17|45.08|
|早期|Gmix|-8.75|35.82|-28.14|-15.49|24.66|
|近期|V|-15.97|19.19|-25.38|-14.02|16.90|
|近期|F|-7.49|25.82|-18.78|-10.19|3.28|
|近期|G|-5.55|18.26|-13.41|-7.46|0.16|
|近期|Fmix|-7.88|23.96|-18.08|-9.95|2.82|
|近期|Gmix|-5.55|19.34|-13.88|-7.69|0.20|

## 预热后的信号延迟复核

|周|早期 F|早期 G|近期 F|近期 G|
|---|---|---|---|---|
|0|585.96 / -42.42|332.16 / -35.39|46.76 / -17.59|58.89 / -12|
|1|472.55 / -42.42|294.06 / -34.42|56.27 / -26.16|64.85 / -11.77|
|2|439.73 / -42.42|289.71 / -36.4|92.58 / -20.54|70.59 / -11.47|
|3|362.01 / -42.42|208.12 / -32.08|107.86 / -14.96|95.24 / -9.89|
|4|533.89 / -42.42|256.61 / -34.91|106.89 / -15.27|73.04 / -9.16|
|5|553.44 / -42.42|321.09 / -37.23|70.92 / -20.91|77.12 / -12.11|
|6|352.42 / -42.42|247.11 / -37.9|83.92 / -14.53|80.51 / -10.67|
|7|220.18 / -42.42|158.16 / -39.84|29.48 / -29.44|19.59 / -15.03|
|8|267.2 / -42.42|179.57 / -34.68|52.01 / -23.09|48.03 / -15.99|
|9|364.56 / -42.42|158.43 / -31.72|42.6 / -28.99|38.51 / -15.59|
|10|379.7 / -42.42|220.38 / -36.34|43.63 / -27.13|24.24 / -12.85|
|11|483.6 / -42.42|227.93 / -40.58|101.95 / -12.28|44.32 / -8.32|
|12|401.88 / -42.42|265.39 / -40.58|68.79 / -14.56|28.24 / -11.16|

## 复算

下方三段 Python 分别是归档回放、动态读取和读票诊断。仅供历史测试，前两者 params.mode 传 F 或 G。归档串为 Phase 5.3 数据。动态诊断实测从 2024-01-19 16:00 UTC 起每周一个字符，值为分数乘 4。

~~~text
44333243322121000111111101222212313333221000111121122211112333332232122223323334433332332322221111022232322233331111221222221111122213222232111100010001
~~~

~~~python
"""BTC Phase 5.4 historical vote replay only
BTC/USDT spot. Volume and ATR expansion on a 55-bar breakout.
"""

def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="4h", fields=["open", "high", "low", "close", "volume"])
    context.set_warmup(140)
    context.set_metadata(direction_mode="long_only", strategy_family="trend")
    g.entry_atr = 0.0


def handle_data(context, data):
    bars = get_history(140, "4h", ["high", "low", "close", "volume"], g.symbol)
    if len(bars) < 56:
        return
    close = float(bars["close"].iloc[-1])
    position = get_position(g.symbol)
    if float(position.amount or 0.0) > 0:
        lower = float(bars["low"].iloc[-21:-1].min())
        if close < lower or close <= float(position.avg_cost) - 2.0 * g.entry_atr:
            order_target_percent(g.symbol, 0.0, reason="v22_channel_or_fixed_atr_exit")
        return

    upper = float(bars["high"].iloc[-56:-1].max())
    volume_mean = float(bars["volume"].iloc[-21:-1].mean())
    if close <= upper or float(bars["volume"].iloc[-1]) <= 1.5 * volume_mean:
        return

    true_ranges = []
    for i in range(1, len(bars)):
        high = float(bars["high"].iloc[i])
        low = float(bars["low"].iloc[i])
        previous = float(bars["close"].iloc[i - 1])
        true_ranges.append(max(high - low, abs(high - previous), abs(low - previous)))

    # Each ATR uses its own trailing 120 bars, including the preceding close.
    values = []
    for end in range(len(true_ranges) - 20, len(true_ranges) + 1):
        start = max(0, end - 119)
        atr = true_ranges[start]
        for j in range(start + 1, end):
            atr = (13.0 * atr + true_ranges[j]) / 14.0
        values.append(atr)
    if values[-1] > sum(values[:-1]) / 20.0:
        # Archived weekly measurements, historical backtest only.
        tape = "11111223231133334344444343322122222222222233422232344444422433223344444434444332222223334333342222331322232321222322212112000000000000000000000000000000001121000000000013223222343322222443334344323223212222111222111211022332443444433324332212100011111110122221231333322100011112112221111233333223212222332333443333233232222111102223232223333111122122222111112221322223211110001000"
        index = int((context.current_dt.timestamp() - 1567785600 - 86400 - 4 * 604800) // 604800)
        if index < 0 or index >= len(tape):
            return
        vote = int(tape[index]) / 4.0
        weight = (1.0 if vote >= 0.5 else 0.0) if context.params.get("mode", "F") == "F" else vote
        if weight <= 0.0:
            return
        g.entry_atr = values[-1]
        order_target_percent(g.symbol, 0.99 * weight, reason="v22_volume_atr_breakout")

~~~

~~~python
"""BTC 5.4 forward weekly vote validation
BTC/USDT spot. Volume and ATR expansion on a 55-bar breakout.
"""

def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="4h", fields=["open", "high", "low", "close", "volume"])
    context.set_warmup(140)
    context.set_metadata(direction_mode="long_only", strategy_family="trend")
    g.entry_atr = 0.0
    g.scores = {}


def handle_data(context, data):
    now = int(context.current_dt.timestamp())
    if (now - 1567785600) % 604800 == 0:
        g.scores[str(now)] = float(factor("liquidity_vote_26w", g.symbol))
        old = str(now - 8 * 604800)
        if old in g.scores:
            del g.scores[old]
    bars = get_history(140, "4h", ["high", "low", "close", "volume"], g.symbol)
    if len(bars) < 56:
        return
    close = float(bars["close"].iloc[-1])
    position = get_position(g.symbol)
    if float(position.amount or 0.0) > 0:
        lower = float(bars["low"].iloc[-21:-1].min())
        if close < lower or close <= float(position.avg_cost) - 2.0 * g.entry_atr:
            order_target_percent(g.symbol, 0.0, reason="v22_channel_or_fixed_atr_exit")
        return

    upper = float(bars["high"].iloc[-56:-1].max())
    volume_mean = float(bars["volume"].iloc[-21:-1].mean())
    if close <= upper or float(bars["volume"].iloc[-1]) <= 1.5 * volume_mean:
        return

    true_ranges = []
    for i in range(1, len(bars)):
        high = float(bars["high"].iloc[i])
        low = float(bars["low"].iloc[i])
        previous = float(bars["close"].iloc[i - 1])
        true_ranges.append(max(high - low, abs(high - previous), abs(low - previous)))

    # Each ATR uses its own trailing 120 bars, including the preceding close.
    values = []
    for end in range(len(true_ranges) - 20, len(true_ranges) + 1):
        start = max(0, end - 119)
        atr = true_ranges[start]
        for j in range(start + 1, end):
            atr = (13.0 * atr + true_ranges[j]) / 14.0
        values.append(atr)
    if values[-1] > sum(values[:-1]) / 20.0:
        cutoff = now - 86400 - 4 * 604800
        stamp = cutoff - (cutoff - 1567785600) % 604800
        if str(stamp) not in g.scores:
            return
        vote = g.scores[str(stamp)]
        weight = (1.0 if vote >= 0.5 else 0.0) if context.params.get("mode", "F") == "F" else vote
        if weight <= 0.0:
            return
        g.entry_atr = values[-1]
        order_target_percent(g.symbol, 0.99 * weight, reason="v22_volume_atr_breakout")

~~~

~~~python
"""BTC 5.4 forward weekly vote validation
BTC/USDT spot. Volume and ATR expansion on a 55-bar breakout.
"""

def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.set_benchmark(g.symbol)
    context.subscribe(frequency="4h", fields=["open", "high", "low", "close", "volume"])
    context.set_warmup(140)
    context.set_metadata(direction_mode="long_only", strategy_family="trend")
    g.entry_atr = 0.0
    g.scores = {}


def handle_data(context, data):
    now = int(context.current_dt.timestamp())
    if (now - 1567785600) % 604800 == 0:
        g.scores[str(now)] = float(factor("liquidity_vote_26w", g.symbol))
        vote = g.scores[str(now)]
        held = float(get_position(g.symbol).amount or 0) > 0
        order_target_percent(g.symbol, 0.0 if held else 0.1, reason="vote_" + str(int(4*vote)))

~~~

JavaScript 输入 a 为含区间前 140 根预热的升序 OHLCV 数组，time 为 UTC 秒。tape 为上轮 380 字符周票。执行 stress(make(a,tape), type)，type 取 V、F、G、Fmix、Gmix。

~~~js



const signals = (a)=>{
const n=a.length, mean=x=>x.reduce((s,v)=>s+v,0)/x.length
const o=a.map(x=>x.open).concat(a[n-1].close), month=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
let tr=[],atr=[],events=[],shock=-1000,lo=[],gain=0,loss=0
for(let j=1;j<n;j++){
 const x=a[j],p=a[j-1].close,d=x.close-p
 gain=(gain*13+Math.max(d,0))/14;loss=(loss*13+Math.max(-d,0))/14
 tr[j]=Math.max(x.high-x.low,Math.abs(x.high-p),Math.abs(x.low-p))
 let m=Math.max(1,j-118),v=tr[m];for(let k=m+1;k<=j;k++)v=(13*v+tr[k])/14
 atr[j]=v
 if(j>1&&d< -2*atr[j-1])shock=j
 if(j<55)continue
 const b=a.slice(j-20,j),mu=mean(b.map(y=>y.close)),sd=Math.sqrt(mean(b.map(y=>(y.close-mu)**2)))
 lo[j]=x.close<Math.min(...b.map(y=>y.low))
 if(j+1>=n||x.close<=Math.max(...a.slice(j-55,j).map(y=>y.high)))continue
 events.push({i:j+1,v22:x.volume>1.5*mean(b.map(y=>y.volume))&&v>mean(atr.slice(j-20,j)),pass:[gain<.8*(gain+loss),x.close-mu<3*sd,j-shock>42]})
}
if(a.some((x,i)=>i&&x.time-a[i-1].time!==14400||!(x.low>0&&x.high>=Math.max(x.open,x.close)&&x.low<=Math.min(x.open,x.close)&&x.volume>=0)))throw Error('bad bars')
return {atr,lo,entries:new Set(events.filter(e=>e.v22).map(e=>e.i)),month}
}

function make(a,tape){
 const {entries,atr,lo}=signals(a)
 function run(type,delay=0,omit=0,rand=Math.random,begin=140){
   let cash=1,qty=0,stop=0,peak=1,dd=0,buy=-1,sell=-1,size=0,entry=0,initial=1
   const trades=[],curve=[]
   function mark(x){peak=Math.max(peak,x);dd=Math.min(dd,x/peak-1)}
   function close(i,price){
     cash+=qty*price*.9995*.99925
     trades.push([a[entry].time,a[i].time,cash/initial])
     qty=0
     sell=-1
     mark(cash)
   }
   for(let i=begin;i<a.length;i++){
     const b=a[i]
     if(sell===i)close(i,b.open)
     else if(buy===i){
       initial=cash
       entry=i
       qty=cash*size/(b.open*1.0005*1.00075)
       cash*=1-size
       buy=-1
     }
     mark(cash+qty*b.close)
     if(qty>0&&sell<0&&(lo[i]||b.close<=a[entry].open*1.0005-2*stop))sell=i+1+delay
     if(!qty&&buy<0&&entries.has(i+1)){
       let weight=0
       for(const lag of type.endsWith("mix")?[3,4,5]:[4]){
         const v=Number(tape[Math.floor((b.time-1567785600-86400-lag*604800)/604800)])/4
         weight+=type==="V"?1:type.startsWith("F")?+(v>=.5):v
       }
       size=.99*weight/(type.endsWith("mix")?3:1)
       if(size>0&&(!omit||rand()>=omit)){buy=i+1+delay;stop=atr[i]}
     }
     if(i===a.length-1&&qty)close(i,b.close)
     if((i-begin)%6===5)curve.push(cash+qty*b.close)
   }
   return {ret:100*(cash-1),dd:dd*100,trades,curve}
 }
 return run
}function stress(run,type){
 let seed=20261215
 const rand=()=>((seed=Math.imul(1664525,seed)+1013904223>>>0)/4294967296)
 const quant=(a,p)=>a.sort((x,y)=>x-y)[Math.floor(a.length*p)]
 const main=run(type)
 const delays=[0,1,2,3].map(d=>{const r=run(type,d);return [r.ret,r.dd,r.trades.length]})
 const miss=[.05,.1,.2].map(rate=>{
   const sims=Array.from({length:1000},()=>run(type,0,rate,rand).ret)
   return [quant(sims,.05),quant(sims,.5),quant(sims,.95)]
 })
 const daily=main.curve.map((x,i)=>x/(main.curve[i-1]||1))
 const returns=[],drawdowns=[]
 for(let s=0;s<5000;s++){
   let u=1,peak=1,dd=0
   for(let i=0;i<365;i+=14){
     const start=Math.floor(rand()*daily.length)
     for(let j=0;j<14&&i+j<365;j++){
       u*=daily[(start+j)%daily.length]
       peak=Math.max(peak,u)
       dd=Math.min(dd,u/peak-1)
     }
   }
   returns.push(100*(u-1));drawdowns.push(100*dd)
 }
 return {delays,miss,mc:[quant(returns,.05),quant(returns,.5),quant(drawdowns,.05),quant(drawdowns,.5),drawdowns.filter(x=>x < -20).length/50]}
}
~~~
