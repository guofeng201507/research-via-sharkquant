# Phase 5.2 | BTC 宏观流动性与 Donchian V22

2026-12-15 · SharkQuant 历史研究

**保留原版 V22 比较基准。** 48 个宏观配置中，17 个在两个全区间各自同时超过买入持有、定投的收益且回撤更浅。没有配置在两段都同时提高 V22 的收益并降低回撤。窗口重叠且多次使用同一行情，结果仅用于提出假设。

- 26 周宏观仓和 V22 各半，早期收益比 V22 高 75.00 个百分点，回撤浅 3.82 个百分点。近期收益少 5.30 个百分点，回撤深 2.37 个百分点。持有涨超 20% 的窗口里，两者都仅双胜 2/27。
- 用 26 周评分缩放 V22 仓位，近期收益 70.09%，最大回撤 −12.00%，同期半仓 V22 加现金为 45.66% / −15.72%。早期缩放版收益高于半仓对照，回撤也更深。半仓对照不等同于精确匹配敞口。
- 26 周入场门槛在四种延迟下双胜 31、31、32、34 次。近期收益从无额外延迟时的 57.10% 到延迟四周时的 121.47%，表明结果受信息时点影响。不能据此选择四周为最佳参数。
- 单独使用 26 周 NFCI，早期累计收益 1428.52%，近期却只有 42.31%，近期 23 个窗口中双胜 0 次。26 周评分剔除广义美元，近期收益和回撤均改善，早期两者均变差。

## 验证与限制

SharkQuant 两个只用于测量的日线回测分别记录投票与阈值检查，模拟成交的 reason 承载读数，测量交易的盈亏不参与策略比较。2019-11-01 至 2026-12-11 共 372 个连续周五，信号时间 16:00 UTC。两种周期的 744 个综合评分全部等于四个二元分项的均值。2,976 次分项比较中，2,964 次非相等比较全部符合净流动性高于阈值、其余三项低于阈值投 1。12 次相等（实际利率 11 次、NFCI 1 次）对应的实际票全部为 1。未观察到其余两项相等时的行为。这里使用平台阈值，未从原始 FRED 序列独立复算滚动中位数。

先等待信号时间满 24 小时，再施加额外周延迟。V22 使用信号 K 线开盘时已经可用的评分。平台声明部分数据可能回退到最终修订值，RRPONTSYD、DTWEXBGS 使用零发布延迟的最终序列。延迟检验无法排除修订偏差，未逐期验证原始发布日期和历史版本。

## 实验规则

在读取历史投票结果前固定以下规则。区间沿用 BTC 2020–23、2024-01-18 至 2026-12-12，UTC 4h，各自重启。复用 Phase 5.1B–D 原版 V22，单边费率 7.5 bp，滑点 5 bp。现金零息，末根收盘退出。

- A 以 SharkQuant 日线测量策略记录每周 26W、52W 综合评分和四个分项，检查等权关系和日期覆盖。测量交易仅承载分值。
- B 信号日结束后才使用该周读数，额外滞后 0、1、2、4 周。区间首根及之后每月首根开盘按可用最新评分调至相应仓位。
- C–E 分项单独持仓、四票等权、逐一剔除后余下三票等权，均比较 26W 和 52W。
- F–H V22 仅在评分 ≥ 0.5 时允许开仓，或按评分乘原 99% 入场仓位，持仓期间沿用原退出。另测宏观与 V22 初始各半、各自复利，对照半仓 V22 加现金。两种周期、四种延迟均测。
- 记录累计净收益、收盘最大回撤、滚动 12 个月同时胜过持有和定投的次数。按月重启，沿用历史指标。仅做探索性比较，事后行情分组不作为交易条件。


## 两个完整区间及滚动结果

BTC/USDT Binance 现货 4h 来自 get_klines。2020-01-01 至 2023-12-31 共 8,766 根，2024-01-18 至 2026-12-12 共 6,360 根。两个区间独立复算。原版 V22 净收益、回撤、双胜与 [BTC 专项](sharkquant_btc_baseline_review.md) 一致。双胜要求净收益和回撤两项各自严格优于两种被动基准。被动基准自身双胜列记 0。强涨分组按同一窗口持有净收益事后划分。

M 为宏观月调，F 为 V22 入场门槛，G 为 V22 仓位缩放，H 为宏观和 V22 各半。数字为周期及附加延迟周数。Half 为半仓 V22 加现金。only 为单项，omit 为剔除，0 至 3 顺序为净流动性、NFCI、10 年实际利率、广义美元。区间列依次为净收益 % / 最大回撤 % / 双胜窗口数。

|配置|2020–23|2024–26|双胜合计|强涨双胜|
|---|---:|---:|---:|---:|
|Hold|486.20 / -77.03 / 0/35|11.06 / -66.30 / 0/23|—|—|
|DCA|112.93 / -66.28 / 0/35|-35.90 / -60.04 / 0/23|—|—|
|V22|421.91 / -42.42 / 17/35|91.31 / -22.71 / 11/23|28/58|2/27|
|Half|210.96 / -33.50 / 13/35|45.66 / -15.72 / 11/23|24/58|0/27|
|M26-0|571.91 / -46.51 / 16/35|80.72 / -34.08 / 9/23|25/58|0/27|
|F26-0|490.84 / -42.42 / 20/35|57.10 / -17.59 / 11/23|31/58|3/27|
|G26-0|281.94 / -35.39 / 14/35|70.09 / -12.00 / 11/23|25/58|0/27|
|H26-0|496.91 / -38.60 / 18/35|86.01 / -25.08 / 11/23|29/58|2/27|
|M26-1|726.71 / -56.03 / 23/35|51.11 / -38.22 / 7/23|30/58|7/27|
|F26-1|393.16 / -42.42 / 20/35|67.28 / -26.16 / 11/23|31/58|3/27|
|G26-1|243.07 / -34.42 / 13/35|76.47 / -11.77 / 10/23|23/58|0/27|
|H26-1|574.31 / -33.20 / 20/35|71.21 / -26.49 / 11/23|31/58|3/27|
|M26-2|636.87 / -46.51 / 20/35|88.93 / -28.46 / 12/23|32/58|5/27|
|F26-2|364.89 / -42.42 / 20/35|106.16 / -20.54 / 12/23|32/58|3/27|
|G26-2|244.42 / -36.40 / 15/35|82.61 / -11.47 / 12/23|27/58|0/27|
|H26-2|529.39 / -34.01 / 20/35|90.12 / -21.55 / 11/23|31/58|3/27|
|M26-4|792.95 / -56.03 / 22/35|90.88 / -32.34 / 8/23|30/58|8/27|
|F26-4|445.99 / -42.42 / 20/35|121.47 / -15.27 / 14/23|34/58|3/27|
|G26-4|218.56 / -34.91 / 13/35|102.78 / -9.90 / 13/23|26/58|0/27|
|H26-4|607.43 / -33.20 / 21/35|91.09 / -22.90 / 10/23|31/58|4/27|
|26only0|491.55 / -56.03 / 7/35|107.55 / -29.31 / 10/23|17/58|0/27|
|26omit0|570.42 / -43.34 / 18/35|67.49 / -40.15 / 7/23|25/58|2/27|
|26only1|1428.52 / -56.03 / 11/35|42.31 / -54.52 / 0/23|11/58|0/27|
|26omit1|391.95 / -43.34 / 12/35|89.91 / -33.03 / 9/23|21/58|0/27|
|26only2|131.54 / -56.03 / 14/35|98.76 / -34.45 / 10/23|24/58|5/27|
|26omit2|774.56 / -50.65 / 14/35|71.04 / -36.20 / 9/23|23/58|1/27|
|26only3|478.95 / -49.14 / 11/35|41.89 / -50.05 / 6/23|17/58|0/27|
|26omit3|566.48 / -56.03 / 13/35|90.44 / -29.10 / 10/23|23/58|0/27|
|M52-0|439.10 / -43.80 / 12/35|21.89 / -39.12 / 7/23|19/58|0/27|
|F52-0|333.55 / -42.42 / 13/35|102.91 / -15.65 / 12/23|25/58|0/27|
|G52-0|184.79 / -38.86 / 14/35|41.78 / -11.24 / 11/23|25/58|0/27|
|H52-0|430.51 / -37.53 / 14/35|56.60 / -24.10 / 11/23|25/58|0/27|
|M52-1|588.07 / -45.56 / 12/35|35.18 / -39.01 / 8/23|20/58|0/27|
|F52-1|281.66 / -42.42 / 13/35|127.11 / -13.99 / 13/23|26/58|0/27|
|G52-1|192.79 / -39.88 / 14/35|68.88 / -10.21 / 11/23|25/58|0/27|
|H52-1|504.99 / -39.28 / 15/35|63.25 / -24.47 / 11/23|26/58|1/27|
|M52-2|529.88 / -44.39 / 11/35|52.58 / -32.58 / 8/23|19/58|0/27|
|F52-2|244.60 / -42.42 / 13/35|122.11 / -16.22 / 12/23|25/58|0/27|
|G52-2|225.81 / -39.88 / 14/35|67.19 / -11.48 / 12/23|26/58|0/27|
|H52-2|475.90 / -38.46 / 14/35|71.95 / -23.21 / 11/23|25/58|0/27|
|M52-4|452.35 / -51.52 / 12/35|61.69 / -32.34 / 10/23|22/58|1/27|
|F52-4|355.67 / -42.42 / 14/35|90.95 / -16.87 / 11/23|25/58|0/27|
|G52-4|209.19 / -38.21 / 14/35|73.82 / -9.67 / 12/23|26/58|0/27|
|H52-4|437.13 / -37.66 / 15/35|76.50 / -22.40 / 11/23|26/58|1/27|
|52only0|565.21 / -56.03 / 7/35|3.98 / -52.13 / 9/23|16/58|0/27|
|52omit0|383.65 / -39.48 / 13/35|21.52 / -40.68 / 3/23|16/58|1/27|
|52only1|294.58 / -54.11 / 10/35|44.22 / -46.51 / 0/23|10/58|0/27|
|52omit1|464.76 / -43.34 / 18/35|11.38 / -41.58 / 8/23|26/58|6/27|
|52only2|459.09 / -56.03 / 14/35|39.68 / -38.49 / 9/23|23/58|12/27|
|52omit2|403.58 / -54.11 / 10/35|12.63 / -42.93 / 8/23|18/58|0/27|
|52only3|264.48 / -54.11 / 10/35|-25.78 / -53.83 / 1/23|11/58|0/27|
|52omit3|481.78 / -53.07 / 13/35|39.07 / -34.50 / 10/23|23/58|1/27|

## 复算

如下 Python 分别用于平台日线回测，日期 2019-11-01 至 2026-12-12。把第一项模拟成交中的 signal_time 转成 Unix 秒作为 time，reason 去掉 votes_ 后逐字符转数值除以 4 作为数组 v，按时间升序组成 weekly。JavaScript 函数 study(a, weekly) 中 a 是单区间 4h OHLCV，时间单位为秒。输出依次为收益、回撤、双胜、总窗口、强涨双胜。

~~~python
"""BTC Phase 5.2 weekly vote measurement"""
def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.subscribe(frequency="1d")
    context.set_warmup(60)
    context.set_metadata(direction_mode="long_only")
    run_weekly(measure, weekday=5)

def measure(context, data=None):
    votes = []
    votes.append(str(int(round(4 * float(factor("liquidity_vote_26w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_52w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_net_liquidity_26w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_net_liquidity_52w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_nfci_26w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_nfci_52w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_real_yield_26w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_real_yield_52w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_broad_dollar_26w", g.symbol))))))
    votes.append(str(int(round(4 * float(factor("liquidity_vote_broad_dollar_52w", g.symbol))))))
    held = float(get_position(g.symbol).amount or 0) > 0
    order_target_percent(g.symbol, 0.0 if held else 0.1, reason="votes_" + "".join(votes))

~~~

~~~python
"""BTC Phase 5.2 weekly threshold check"""
def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.subscribe(frequency="1d")
    context.set_warmup(60)
    context.set_metadata(direction_mode="long_only")
    run_weekly(measure, weekday=5)

def measure(context, data=None):
    checks = []
    value = float(factor("liquidity_vote_net_liquidity_26w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_net_liquidity_26w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_net_liquidity_26w", g.symbol, output="vote"))
    expected = value > threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_net_liquidity_52w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_net_liquidity_52w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_net_liquidity_52w", g.symbol, output="vote"))
    expected = value > threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_nfci_26w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_nfci_26w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_nfci_26w", g.symbol, output="vote"))
    expected = value < threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_nfci_52w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_nfci_52w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_nfci_52w", g.symbol, output="vote"))
    expected = value < threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_real_yield_26w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_real_yield_26w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_real_yield_26w", g.symbol, output="vote"))
    expected = value < threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_real_yield_52w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_real_yield_52w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_real_yield_52w", g.symbol, output="vote"))
    expected = value < threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_broad_dollar_26w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_broad_dollar_26w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_broad_dollar_26w", g.symbol, output="vote"))
    expected = value < threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    value = float(factor("liquidity_vote_broad_dollar_52w", g.symbol, output="value"))
    threshold = float(factor("liquidity_vote_broad_dollar_52w", g.symbol, output="threshold"))
    vote = float(factor("liquidity_vote_broad_dollar_52w", g.symbol, output="vote"))
    expected = value < threshold
    checks.append("T" if value == threshold else ("Y" if vote == float(expected) else "N"))
    held = float(get_position(g.symbol).amount or 0) > 0
    order_target_percent(g.symbol, 0.0 if held else 0.1, reason="checks_" + "".join(checks))

~~~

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

function study(a,weekly){
 const {atr,lo,entries,month}=signals(a)
 const A=1.0005*1.00075,B=.9995*.99925
 const ix=month.map((m,i)=>m!==month[i-1]?i:-1).filter(i=>i>=0)
 const dates=[0,1,2,4].map(lag=>{
   let j=-1
   return a.map(bar=>{
     const cutoff=bar.time-86400-lag*604800
     while(j+1<weekly.length&&weekly[j+1].time<=cutoff) j++
     if(j<0||cutoff-weekly[j].time>=604800)throw Error("vote coverage "+bar.time)
     return weekly[j].v
   })
 })
 function run(L,N){
   const out={}
   function collect(key,curve){
     let peak=1,dd=0
     for(const value of curve){peak=Math.max(peak,value);dd=Math.min(dd,value/peak-1)}
     out[key]=[(curve.at(-1)-1)*100,dd*100]
     return curve
   }
   function monthly(key,weight){
     let cash=1,qty=0,curve=[]
     const months=ix.filter(i=>i>=L&&i<N).length
     for(let i=L;i<N;i++){
       const {open,close}=a[i]
       if(i===L||month[i]!==month[i-1]){
         const held=qty*open, equity=cash+held
         const target=key==="DCA"?held+1/months/A:weight(i)*equity
         const change=key==="DCA"?target-held:(target-held)/(1+weight(i)*(target>=held?A-1:B-1))
         cash-=change*(change>=0?A:B)
         qty+=change/open
       }
       curve.push(cash+qty*close*(i===N-1?B:1))
     }
     return collect(key,curve)
   }
   function trend(key,size){
     let cash=1,qty=0,stop=0,sell=false,curve=[],peak=1,dd=0
     function mark(x){peak=Math.max(peak,x);dd=Math.min(dd,x/peak-1)}
     for(let i=L;i<N;i++){
       const {open,close}=a[i]
       if(sell){
         cash+=qty*open*B
         qty=0
         mark(cash)
         sell=false
       }else if(!qty&&entries.has(i)){
         const budget=cash*.99*size(i)
         qty=budget/open/A
         cash-=budget
         stop=open*1.0005-2*atr[i-1]
       }
       curve.push(cash+qty*close)
       mark(curve.at(-1))
       sell=qty>0&&(lo[i]||close<=stop)
     }
     curve[curve.length-1]=cash+qty*a[N-1].close*B
     mark(curve.at(-1))
     collect(key,curve)
     out[key][1]=dd*100
     return curve
   }
   monthly("Hold",()=>1)
   monthly("DCA",()=>0)
   const base=trend("V22",()=>1)
   collect("Half",base.map(v=>(v+1)/2))
   for(const w of [0,1]){
     const prefix=w?"52":"26"
     for(const [k,lag] of [0,1,2,4].entries()){
       const vote=i=>dates[k][i][w]
       const id=prefix+"-"+lag
       const macro=monthly("M"+id,vote)
       trend("F"+id,i=>+(vote(i-1)>=.5))
       trend("G"+id,i=>vote(i-1))
       collect("H"+id,base.map((x,i)=>(x+macro[i])/2))
     }
     for(const j of [0,1,2,3]){
       const sub=i=>dates[0][i][2+2*j+w]
       monthly(prefix+"only"+j,sub)
       monthly(prefix+"omit"+j,i=>(4*dates[0][i][w]-sub(i))/3)
     }
   }
   return out
 }
 const full=run(0,a.length),windows=[]
 for(let j=1;j+12<ix.length;j++) windows.push(run(ix[j],ix[j+12]))
 return Object.fromEntries(Object.keys(full).map(key=>{
   const wins=windows.filter(r=>r[key][0]>Math.max(r.Hold[0],r.DCA[0])+1e-8&&r[key][1]>Math.max(r.Hold[1],r.DCA[1])+1e-8)
   return [key,[...full[key],wins.length,windows.length,wins.filter(r=>r.Hold[0]>20).length]]
 }))
}
~~~
