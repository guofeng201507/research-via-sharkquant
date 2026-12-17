# Phase 5.12 | BTC 的突破、宏观过滤和负费率信号能否跨币种复用？

> 2026-12-17 更新：本页保留历史结果和复算代码。最新主表请使用 [Binance 复算及 Phase 5.13](sharkquant_phase5_13.md)，宏观过滤的敏感性见 [Phase 5.14A](sharkquant_phase5_14.md)。旧版行情来源未锁定，勿用于排名。

2026-12-16 · SharkQuant MCP 0.7.9 · 初版 9b16480，补测 da47d2a · [冻结规则](sharkquant_phase5_11.md) · [独立 FR3](sharkquant_phase5_10.md)

## 回填复验 · 2026-12-16 约 14:33–14:38 UTC

**资金费率两次读取一致。现货行情未通过重复读取检验，以下历史收益表仅保留作版本对照，暂停据此排名。** 本次核查 SOL、BNB，未重验 BTC、ETH。构建 da47d2a，MCP 0.7.9。两轮以同样的请求从结束时间向前分页，按时间升序对齐。资金费率逐条比对时间、数值和结算间隔，SOL 6,774 条、BNB 6,699 条全部一致。BNB 的 3,374 条零值仍需与上游核对。

| 币种 | 4h 根数 | 收盘价不同 | 成交量不同 | 行情 A / B 校验值 | 费率校验值 |
|---|---:|---:|---:|---|---|
| SOL | 13,632 | 10,005 | 11,400 | bde85a83 / c841e669 | cd430dbe |
| BNB | 13,632 | 11,626 | 12,119 | cc4f53c2 / 800c4be6 | fe89a334 |

使用下文原代码，仅替换现货输入。两轮时间戳均连续，V22 不读取费率，净收益差异足以影响结论。

| V22 累计净收益 | 早期 A | 早期 B | 近期 A | 近期 B |
|---|---:|---:|---:|---:|
| SOL | 3200.27% | 2611.91% | −2.58% | −3.32% |
| BNB | 711.81% | 574.61% | +5.14% | −9.96% |

**最小复现。** get_klines 传 market=Crypto、symbol=SOL/USDT 或 BNB/USDT、timeframe=4h、limit=300、before_time=1797033600。比较 2026-12-11 20:00 UTC 起始的已收盘 K 线。SOL 收盘价 / 成交量从 57.31 / 187775.57 变为 57.33 / 1006907.11，BNB 从 445.81 / 693.72 变为 445.79 / 11315.17。首次与后续 300 根中分别有 180 和 297 根收盘价不同，后续三次整页彼此一致。首次未保留逐页来源。

**排查建议。** 构建 da47d2a 的 markets.py 第 61 行附近按默认交易所生成 venue，crypto.py 第 724–752 行允许未获得行情时切换来源。实际来源需查请求日志，不能凭上述差异确认切换。研究接口应支持锁定 Binance 现货并关闭跨所回退，逐页返回实际来源、是否回退和数据版本。复测时固定输入快照，确认逐根一致后再发布排名。

校验值采用 FNV-1a 32 位，仅用于排查输入变化。时间为 UTC，行情 [2020-09-22, 2026-12-12)，费率 [2020-10-31, 2026-12-12)，不含右端点。

~~~js
function fingerprint(rows,kind){
 let h=2166136261
 for(const x of rows){
 const values=kind==='bar'?[x.time,x.open,x.high,x.low,x.close,x.volume]:[x.ts,x.funding_rate,x.funding_interval_hours]
 for(const ch of JSON.stringify(values)+'\n')h=Math.imul(h^ch.charCodeAt(0),16777619)
 }
 return (h>>>0).toString(16).padStart(8,'0')
}
~~~

## 原报告结论（待复核）

**没有一种规则在三个币种上都稳定领先。** F 在 BNB 的两段都提高了 V22 收益，在 SOL 的两段都降低了收益。ETH 上，本币 FR3 加入 V22 后两段都提高了收益、缩小了回撤。SOL、BNB 的本币 FR3 均未复现这一优势。三个币种近期的增量置信区间均包含零。

## 覆盖与口径

- 通过 get_klines 读取 Binance 现货 4h 数据，短页沿最早时间补取，校验连续性及价量范围。早期 [2020-11-01, 2024-01-01)，近期 [2024-01-18, 2026-12-12)，UTC 左闭右开，各预热 240 根。独立模拟，不调参。三个币种的部分行情在更早研究中用过，且币种之间相关，不能视作独立样本外检验。
- get_funding_rate_history 回填后，15 个币种与策略配对全部完成，共 30 个时期检验。ETH 沿用初版。SOL 和 BNB 各读取 13,632 根连续 4h 行情（含预热及两期之间的间隔），主检验与 BTC 费率对照共用同批行情。
- Binance 费率覆盖起点分别为 SOL 2020-09-13 16:00、BNB 2020-02-10 08:00 UTC。实际校验 [2020-10-31, 2026-12-12)，SOL 6,774 条，BNB 6,699 条。各记录间隔与报告的结算周期一致，固定 8h 网格无缺口。BNB 有 3,374 条零费率，按原值保留，严格小于零才计负。未独立核验上游零值。
- V22 收盘突破此前 55 根最高价，量超过此前 20 根均量 1.5 倍，ATR14 超过此前 20 个 ATR 均值。次根开盘投入 99%，跌破此前 20 根最低价或触及固定 2 ATR 收盘止损后次根开盘退出。F 额外要求宏观周票 ≥ 0.5，取信号开始前至少 29 天的最近周五 16:00 UTC 标签。沿用此前归档周票，保留宏观数据历史修订风险。各半指期初资金平分给 V22、F，独立复利，不再平衡。
- 主检验 FR3 只在此前 8、16、24 小时三个固定时点的费率均为负时买入现货，最近一次结算距成交 8h，持有 7 天，到期可按条件重新开仓。独立策略使用 99% 资金。组合仅在 V22 空仓时使用 30%，主策略入场前卖出辅助仓，分别计费。费率只作信号。
- 单边手续费 7.5 bp、滑点 5 bp，双倍测试两者同时翻倍。每期独立空仓起步，现金零息，末根收盘变现。最大回撤按 4h 收盘及最终变现计算。持有在首根开盘买入，定投按覆盖自然月等分本金，每月首次开盘买入。
- 逐月独立启动滚动 12 个月试验，需看到第 13 个月开盘。双基准胜出要求同时比持有和定投收益更高且回撤绝对值更小。早期 26 窗，近期 23 窗。窗口重叠，不能当作独立胜率。

## 主检验

前两栏为累计净收益 % / 最大回撤 %，双倍成本仅列累计净收益 %。滚动计数依次为早期与近期。

| 币种 | 规则 | 早期 | 近期 | 双倍成本早 / 近 | 胜双基准早 / 近 | 合计 |
|---|---|---:|---:|---:|---:|---:|
| ETH | 持有 | 489.08 / -81.12 | -42.85 / -73.34 | 487.61 / -42.99 | 0 / 0 | 0/49 |
| ETH | 定投 | 42.03 / -60.02 | -43.74 / -64.76 | 41.68 / -43.88 | 0 / 0 | 0/49 |
| ETH | V22 | 44.14 / -45.86 | 71.71 / -44.30 | 34.82 / 59.23 | 11 / 13 | 24/49 |
| ETH | F | 20.98 / -42.50 | 105.72 / -40.52 | 15.14 / 92.89 | 11 / 17 | 28/49 |
| ETH | 各半 | 32.56 / -42.86 | 88.71 / -41.17 | 24.98 / 76.06 | 11 / 15 | 26/49 |
| ETH | FR3 | 279.74 / -46.34 | 21.17 / -48.46 | 248.23 / 11.94 | 12 / 11 | 23/49 |
| ETH | V22 + 30% FR3 | 121.21 / -37.93 | 104.15 / -41.13 | 101.41 / 84.60 | 15 / 16 | 31/49 |
| SOL | 持有 | 6447.46 / -96.60 | -44.01 / -81.08 | 6431.11 / -44.15 | 0 / 0 | 0/49 |
| SOL | 定投 | 744.34 / -94.40 | -53.72 / -68.06 | 742.23 / -53.84 | 0 / 0 | 0/49 |
| SOL | V22 | 2263.36 / -43.55 | 9.87 / -51.21 | 2092.21 / 1.26 | 15 / 17 | 32/49 |
| SOL | F | 2039.52 / -43.55 | -8.61 / -54.60 | 1919.26 / -14.16 | 15 / 9 | 24/49 |
| SOL | 各半 | 2151.44 / -43.55 | 0.63 / -51.40 | 2005.73 / -6.45 | 15 / 12 | 27/49 |
| SOL | FR3 | 129.29 / -80.05 | -82.10 / -89.98 | 98.14 / -84.68 | 5 / 0 | 5/49 |
| SOL | V22 + 30% FR3 | 2619.63 / -44.24 | -17.24 / -62.00 | 2318.63 / -26.98 | 14 / 8 | 22/49 |
| BNB | 持有 | 991.08 / -72.44 | 43.74 / -69.22 | 988.36 / 43.38 | 0 / 0 | 0/49 |
| BNB | 定投 | 85.31 / -60.75 | -26.94 / -63.08 | 84.85 / -27.12 | 0 / 0 | 0/49 |
| BNB | V22 | 685.71 / -43.67 | 2.65 / -35.54 | 639.21 / -5.87 | 21 / 9 | 30/49 |
| BNB | F | 831.71 / -43.67 | 17.60 / -32.92 | 791.89 / 11.09 | 22 / 11 | 33/49 |
| BNB | 各半 | 758.71 / -43.67 | 10.12 / -34.23 | 715.55 / 2.61 | 22 / 10 | 32/49 |
| BNB | FR3 | 72.64 / -60.92 | 37.67 / -28.71 | 45.54 / 27.82 | 6 / 7 | 13/49 |
| BNB | V22 + 30% FR3 | 659.00 / -44.49 | 1.15 / -34.30 | 579.69 / -8.96 | 17 / 8 | 25/49 |

早期三个币种持有的收益均超过各自所有已测规则，主动策略的优势集中在回撤。近期 SOL 的 F 虽跑赢两个被动基准，仍亏损 8.61%。BNB 近期持有收益 43.74%，高于 F 的 17.60%。跨币种累计滚动双胜次数为 V22 86/147、F 85/147、各半 85/147、独立 FR3 41/147、V22 + 30% FR3 78/147。该计数不等于组合回报。

## SOL 与 BNB 补测

| 币种与时期 | 辅助入场 | 剔除最佳辅助交易后收益 % | 等敞口对照收益 / 回撤 % | 年化对数收益增量及 95% 区间（百分点） |
|---|---:|---:|---:|---:|
| SOL 早期 | 56 | 2321.22 | 3502.18 / -42.42 | 4.43 [-13.01, 21.98] |
| SOL 近期 | 59 | -20.98 | 5.77 / -54.15 | -9.77 [-26.77, 4.88] |
| BNB 早期 | 66 | 612.54 | 744.75 / -41.51 | -1.09 [-11.97, 9.80] |
| BNB 近期 | 25 | -2.57 | 5.72 / -34.04 | -0.51 [-6.25, 4.95] |

等敞口与区间计算同下文 ETH。两币四段的组合净收益均低于等敞口对照。SOL 近期加入本币 FR3 后，净收益由 +9.87% 降至 −17.24%，最大回撤从 −51.21% 扩大至 −62.00%。BNB 近期独立 FR3 盈利 37.67%，但只在 V22 空仓时使用，组合净收益从 2.65% 降至 1.15%。

**结算频率敏感性。** SOL 有 98 条 2h、3 条 4h 和 6,673 条 8h 记录。额外 75 个网格外时点集中在 2022-11-09 20:00 至 11-18 06:00 UTC。保持每 8 小时决策及 8 小时延迟，改取截至决策前 8 小时的实际最后三次结算，早期独立 FR3 收益由 129.29% 变为 130.20%，组合由 2,619.63% 变为 2,629.85%，近期不变。

**版本核对。** [初版](https://github.com/guofeng201507/research-via-sharkquant/blob/77d552709fa23162993f62797e166f8688348f57/research/sharkquant_phase5_12.md)早期 V22 收益为 SOL 2,399.06%、BNB 659.99%，补测为 2,263.36%、685.71%。近期 V22 两者均复现。V22 不读资金费率，不能将差异归因于费率回填。旧版未保存逐根行情快照，差异来源未确定。本报告采用本次同批次对照。

## ETH 本币费率的增量检验

- 将 V22 空仓期固定持有现货的比例事后二分调整至与 FR3 组合相同的平均市值敞口。早期对照收益 / 回撤为 67.89% / −40.15%，近期为 61.93% / −46.44%。FR3 组合均更好。匹配仅作归因。
- 两期分别有 35 和 31 次辅助入场。剔除最大辅助盈利交易的净值倍数，其他信号不变，两期净收益为 96.00% 和 96.25%，均高于原版 V22。
- 对组合减 V22 的配对日对数收益差做 28 天循环区块重采样，5,000 次，年化乘 365。早期增量 13.52 个百分点，95% 区间 [1.13, 26.44]，近期增量 5.96 个百分点，区间 [−4.37, 15.87]。未校正多重检验，未重建交易路径。

## 探索性对照：统一使用 BTC 费率

以 BTC 的连续三次负费率触发各币种的现货交易。本表单独检验市场共同信号。其余规则与主检验一致。

| 币种 | 规则 | 早期 | 近期 | 双倍成本早 / 近 | 胜双基准早 / 近 | 合计 |
|---|---|---:|---:|---:|---:|---:|
| ETH | FR3 | 59.24 / -29.52 | -7.36 / -41.13 | 49.32 / -13.56 | 10 / 11 | 21/49 |
| ETH | V22 + 30% FR3 | 61.41 / -38.75 | 78.90 / -44.41 | 48.25 / 62.29 | 11 / 15 | 26/49 |
| SOL | FR3 | 144.37 / -53.31 | -24.48 / -53.78 | 129.14 / -29.54 | 11 / 11 | 22/49 |
| SOL | V22 + 30% FR3 | 2677.84 / -42.51 | 20.02 / -46.81 | 2430.08 / 8.47 | 17 / 18 | 35/49 |
| BNB | FR3 | 20.04 / -29.63 | -17.59 / -38.29 | 12.56 / -23.11 | 16 / 5 | 21/49 |
| BNB | V22 + 30% FR3 | 748.05 / -43.67 | 4.35 / -32.09 | 682.37 / -6.30 | 23 / 9 | 32/49 |

BTC 费率独立策略近期在三个币种都亏损。作为辅助仓时，SOL 的双基准胜出窗口从 32 增至 35，本币信号则降至 22。BNB 采用 BTC 信号为 32，本币为 25。ETH 则以本币 31 胜过 BTC 信号的 26。不能据此为每个币种事后挑选最优信号。

## 复算

按 ETH、SOL、BNB 顺序，每币先早后近调用 report(bars, funding, start, end)。bars 升序包含 time、open、high、low、close、volume。funding 为含 ts 与 funding_rate 的升序记录，无覆盖传 null。时间为 UTC 秒，起止参数为日期字符串。探索性对照重置 seed 后全部传 BTC 费率。V、F、M、R、C 对应 V22、F、各半、独立 FR3 和 V22 加 30% FR3。pass 为双胜窗口数，stress 为双倍成本收益。

~~~js




const votes = "01222222332332333222222122212212322111112232311333343444443433221222222222222334222323444444224332233444444344443322222233343333422223313222323212223222121120000000000000000000000000000000011210000000000132232223433222224433343443232232122221112221112110223324434444333243322121000111111101222212313333221000111121122211112333332232122223323334433332332322221111022232322233331111221222221111122213222232111100010001"
const w = Object.fromEntries([...votes].map((v,i)=>[Date.parse("2018-12-28T16:00:00Z")/1000+i*604800,Number(v)/4]))

const signals = (a)=>{
const n=a.length, mean=x=>x.reduce((s,v)=>s+v,0)/x.length
let tr=[],atr=[],events=[],lo=[]
for(let j=1;j<n;j++){
 const x=a[j],p=a[j-1].close
 tr[j]=Math.max(x.high-x.low,Math.abs(x.high-p),Math.abs(x.low-p))
 let m=Math.max(1,j-118),v=tr[m];for(let k=m+1;k<=j;k++)v=(13*v+tr[k])/14
 atr[j]=v
 if(j<55)continue
 const b=a.slice(j-20,j)
 lo[j]=x.close<Math.min(...b.map(y=>y.low))
 if(j+1>=n||x.close<=Math.max(...a.slice(j-55,j).map(y=>y.high)))continue
 events.push({i:j+1,v22:x.volume>1.5*mean(b.map(y=>y.volume))&&v>mean(atr.slice(j-20,j))})
}
if(a.some((x,i)=>i&&x.time-a[i-1].time!==14400||!(x.low>0&&x.high>=Math.max(x.open,x.close)&&x.low<=Math.min(x.open,x.close)&&x.volume>=0)))throw Error('bad bars')
return {all:new Set(events.map(e=>e.i)),atr,lo,entries:new Set(events.filter(e=>e.v22).map(e=>e.i))}
}


 let seed=20261216
 function boot(x){
 const n=x.length,bl=28,sums=[0],ret=[]
 for(let i=0;i<n+bl;i++)sums.push(sums[i]+x[i%n])
 for(let i=0;i<5000;i++){
 let sum=0
 for(let j=0;j<n;j+=bl){
 seed=(Math.imul(1664525,seed)+1013904223)>>>0
 let k=Math.floor(seed/4294967296*n)
 sum+=sums[k+Math.min(bl,n-j)]-sums[k]
 }
 ret.push(sum*36500/n)
 }
 ret.sort((a,b)=>a-b)
 return [sums[n]*36500/n,ret[125],ret[4874]]
 }

function report(bars,funding,start,end){
const a=bars.filter(x=>x.time>=Date.parse(start)/1000-240*14400&&x.time<Date.parse(end)/1000)
const {entries,atr,lo}=signals(a),R=new Map((funding||[]).map(x=>[x.ts,x.funding_rate]))
if(a[240].time!=Date.parse(start)/1000||a.at(-1).time+14400!=Date.parse(end)/1000)throw Error("bounds")
const ok=a.map(({time:t})=>{
 const s=w[1567785600+604800*Math.floor((t-1567785600-29*86400)/604800)]
 if(!Number.isFinite(s))throw Error("vote")
 return s>=.5
})
const fr=a.map(({time:t},i)=>{
 if(!funding||i<240||t%28800)return false
 let r=[1,2,3].map(k=>R.get(t-k*28800))
 if(!r.every(Number.isFinite))throw Error("funding")
 return r.every(x=>x<0)
})
const mo=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
function trial(b,e,cost=1,gate=0,idle=false){
 const buy=(1+.00075*cost)*(1+.0005*cost),sell=(1-.00075*cost)*(1-.0005*cost)
 function path(m,f){
 let q=0,c=1,state=0,stop=0,until=0,rows=[],tr=0,ratios=[],prior=1
 const exit=p=>{c+=q*p*sell;if(state==1)ratios.push(c/prior);q=state=0}
 const months=new Set(mo.slice(b,e)).size
 for(let i=b;i<e;i++){
 const {open:p,close:z}=a[i]
 if(m=='BH'||m=='DCA'){
 if(i==b||m=='DCA'&&mo[i]!=mo[i-1]){let cash=m=='BH'?1:1/months;q+=cash/(p*buy);c-=cash}
 }else{
 const go=m!="R"&&i>b&&state!=2&&entries.has(i)&&(m=='V'||ok[i-1])
 if(state==2&&(lo[i-1]||a[i-1].close<=stop))exit(p)
 if(state==1&&(go||i>=until))exit(p)
 if(go){state=2;stop=p*(1+.0005*cost)-2*atr[i-1];q=.99*c/(p*buy);c*=.01}
 else if(!state&&f&&(idle||fr[i])&&(!gate||ok[i-1]==(gate>0))){
 prior=c;state=1;until=idle?e:i+42;tr++;q=f*c/(p*buy);c*=1-f
 }
 }
 rows.push([c+q*z,q*z])
 }
 exit(a[e-1].close);rows.push([c,0]);rows.tr=tr;rows.best=Math.max(1,...ratios);return rows
 }
 function stats(x,y=x){
 let peak=1,d=0,ex=0,last=1,day=[],u
 for(let i=0;i<x.length;i++){
 u=(x[i][0]+y[i][0])/2;peak=Math.max(peak,u);d=Math.min(d,u/peak-1)
 ex+=(x[i][1]+y[i][1])/(2*u)
 if((i+1)%6==0){let v=i==x.length-2?(x[i+1][0]+y[i+1][0])/2:u;day.push(Math.log(v/last));last=v}
 }
 const mu=day.reduce((s,v)=>s+Math.expm1(v),0)/day.length
 const sd=Math.sqrt(day.reduce((s,v)=>s+(Math.expm1(v)-mu)**2,0)/(day.length-1))
 return {omit:x===y?100*(u/x.best-1):null,r:100*(u-1),d:100*d,x:100*ex/(x.length-1),sh:Math.sqrt(365)*mu/sd,day,tr:x==y?x.tr:x.tr+y.tr}
 }
 const out={BH:stats(path('BH')),DCA:stats(path('DCA'))}

 let v=path('V',0),f=path('F',0)
 out.V=stats(v);out.F=stats(f);out.M=stats(v,f)
 if(funding){out.R=stats(path('R',.99));out.C=stats(path('V',.30))}
 if(funding&&b===240&&e===a.length&&cost===1){
 idle=true
 let l=0,h=.99,t
 for(let j=0;j<22;j++){
 const f=(l+h)/2
 t=stats(path('V',f))
 if(t.x<out.C.x)l=f;else h=f
 }
 out.C.control=[t.r,t.d,t.x]
}
return out
}
let z=trial(240,a.length),stress=trial(240,a.length,2)
let p=mo.flatMap((v,i)=>i>=240&&mo[i-1]!=v?[i]:[])
let windows=p.slice(0,-12).map((i,j)=>trial(i,p[j+12]))
for(let [k,x] of Object.entries(z)){
 const win=(s,t)=>s.r>t.r+1e-7&&s.d>t.d+1e-7
 x.pass=windows.filter(o=>win(o[k],o.BH)&&win(o[k],o.DCA)).length
 x.n=windows.length
 x.stress=stress[k].r
 x.better=windows.filter(o=>win(o[k],o.V)).length
 if(['F','M','C'].includes(k))x.ci=boot(x.day.map((v,i)=>v-z.V.day[i]))
}
for(let x of Object.values(z))delete x.day
return z
}
~~~
