# Phase 5.14B | BTC 四张宏观票，哪一张可以去掉？

2026-12-17 · [前一阶段](sharkquant_phase5_14.md) · [原函数](sharkquant_phase5_12.md)

**保留 F 的四票取二作为前瞻对照。** 没有一项剔除能同时提高两段收益。移除净流动性是唯一两段收益都下降的情形。近期看似可删的广义美元，在早期删掉后收益由 179.39% 降至 26.94%。这只是历史策略路径差异，不能当成因果贡献或相加。

## 逐项剔除

原 F 为 V22 入场前要求不少于 2/4 票。剔除后需 2/3，保持至少半数。其余条件、预热、29 天滞后、止损及手续费完全冻结。早期 [2020-11-01,2024-01-01)，近期 [2024-01-18,2026-12-12)，UTC。收益、回撤、平均敞口以 % 计，双倍为双倍交易成本的累计收益。双胜指滚动十二个月中，收益和回撤同时胜过持有和定投，早 26 窗，近 23 窗。窗口重叠。

|时期|剔除项|收益|最大回撤|敞口|入场数|双胜|双倍|
|---|---|---:|---:|---:|---:|---:|---:|
|早期|无|179.39|-41.91|17.01|21|20|165.23|
|早期|净流动性|120.84|-38.48|14.16|17|20|111.73|
|早期|NFCI|100.21|-37.77|11.13|12|12|94.35|
|早期|10年实际利率|111.01|-41.91|14.66|20|19|100.82|
|早期|广义美元|26.94|-41.88|12.46|18|13|21.41|
|近期|无|115.43|-15.01|19.12|24|14|103.28|
|近期|净流动性|99.31|-15.45|15.72|18|12|90.88|
|近期|NFCI|126.07|-9.95|14.55|14|14|118.67|
|近期|10年实际利率|127.26|-15.01|17.84|21|14|116.04|
|近期|广义美元|128.97|-11.46|15.39|17|14|119.83|

## 区分票数门槛与因子作用

逐项剔除只会改变恰有两票且被删项赞成时的准入。它也提高了通过比例，故单独检验门槛。0 票即 V22。每期独立空仓启动，路径互斥，不能通过收益相减还原单笔贡献。

|最低票数|早期收益|早期回撤|近期收益|近期回撤|早 / 近入场|合计双胜 / 49|
|---|---:|---:|---:|---:|---:|---:|
|0|172.37|-41.91|69.92|-25.75|38 / 37|26|
|1|212.41|-41.91|85.21|-21.87|26 / 34|30|
|2|179.39|-41.91|115.43|-15.01|21 / 24|34|
|3|22.73|-37.77|124.76|-9.95|12 / 11|26|
|4|-22.78|-31.19|52.91|-9.95|6 / 1|23|

探索性仅允许恰好两票（将下方准入条件改为 s===.5），早期 +225.47% / −30.53%（14 次入场），近期 +0.40% / −22.41%（16 次）。近期三票改善主要伴随交易减少，早期则错失大量收益。四票近期只进场一次。未做多重比较校正，禁止据此追选近期最优参数。

## 数据审计

- get_klines 重取 Binance BTC/USDT 现货 4h，13,632 根，FNV32 4c6e63da。主线收益与 5.14A 一致。
- MCP 0.9.0，提交只记录因子的日线回测，首次 factor.macroUnavailable，原样重试成功，job 4fa86129c12c45e680e41884c5a2ddd1。周日取值对应此前周五，327 个周掩码各自的票数与冻结序列全部吻合。
- explain_factor(liquidity_vote_26w, history_weeks=52)，从 2026-11-27 起每向前 364 天取一页，共 7 页、364 周。dataHash 6b5d4bd550371943。重叠 326 周，四项值分别按含当周的 26 周中位数重算，1,304 项阈值在 1e-7 内一致，方向票、掩码、总分无差异。最后一个回测周不在明细覆盖内，不参与 29 天滞后入场。
- 七页均无回退。WALCL、WTREGEN、NFCI、DFII10 采用首次发布，RRPONTSYD 和 DTWEXBGS 采用最终序列。净流动性为 WALCL 减 WTREGEN 减 RRPONTSYD（统一单位）。日期精度不能证明盘中发布时间，最终序列仍有修订风险。当前仅能确认计算和对齐，尚未通过全量历史版本审计。
- 下一阶段先对比剔除两项含最终值的因子后，仅保留 NFCI 与实际利率的 1/2 和 2/2 两种固定规则；须与等敞口基线比较。不要把本样本当成独立验证集。

## 复现

source 取 5.12 最后一段 JS，从 const votes 至 report 结束；bars 同 5.13。周掩码从 2020-09-04 起，十六进制由高到低分别为净流动性、NFCI、实际利率、广义美元。净流动性不低于中位数记 1，其他不高于记 1。以下只对已审核的冻结代码执行。ab 的 tr 为入场数。早期和近期分别传入日期字符串。

~~~js
const hex="ffff33fdd99ddffffffdffffddccccccdddfddddfc666ee2eaaabaea8caaeaaa8a88a0000000000000000000000000000000084c400000000004d55d5557f7755555ffbbbf7ffdcd99d515555444ccc444c440ccddcff7ffffeeecfbd664c40004444444026666237277776640004444c44ccc44446bbbbb99b319959bb3bbbffb77737767666622220555d5d555777b88889919999988888ccc4d5555dc44880008000"
const mask=Object.fromEntries([...hex].map((v,i)=>[88+i,parseInt(v,16).toString(2).padStart(4,'0')]))
function ab(source,bars,mask,start,end){
 const code=source.replace('return s>=.5',`if(t<Date.parse(start)/1000-14400)return s>=.5
 const m=mask[Math.floor((t-1567785600-29*86400)/604800)+(1567785600-Date.parse('2018-12-28T16:00Z')/1000)/604800]
 if(m==null||m.split('').reduce((a,b)=>a+Number(b),0)!=4*s)throw Error("vote mismatch")
 return m.split('').reduce((a,b,i)=>a+(i==drop?0:Number(b)),0)>=2`).replace('q=.99*c/(p*buy)','tr++;q=.99*c/(p*buy)')
 const run=Function('mask','drop',code+';return report')
 return [-1,0,1,2,3].map(d=>run(mask,d)(bars,null,start,end).F)
}
function sensitivity(source,bars,start,end){
return [0,1,2,3,4].map(n=>{
let report=Function(source.replace("return s>=.5","return s>="+n/4).replace("q=.99*c/(p*buy)","tr++;q=.99*c/(p*buy)")+";return report")()
let x=report(bars,null,start,end).F
return [n,x.r,x.d,x.x,x.tr,x.pass,x.stress]})}
~~~

### 采样策略

~~~python
def initialize(context):
    g.symbol = "Crypto:BTC/USDT@spot"
    context.set_universe([g.symbol])
    context.subscribe(frequency="1d")
    context.set_warmup(60)

def handle_data(context, data):
    if context.current_dt.weekday() != 6:
        return
    mask = 0
    for name in ["net_liquidity","nfci","real_yield","broad_dollar"]:
        mask = 2 * mask + int(factor("liquidity_vote_" + name + "_26w",g.symbol))
    context.record_signal("mask",mask,symbol=g.symbol)
    context.log(str(context.current_dt)+" mask="+str(mask))
~~~
