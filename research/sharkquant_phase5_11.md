# Phase 5.11 | 哪种 BTC 组合适合在空仓时使用 FR3？

2026-12-16 · SharkQuant MCP 0.7.9 · 9b16480 · [宏观规则](sharkquant_phase5_7.md#reference) · [FR3 初筛](sharkquant_phase5_10.md)

**F 保留原版。V22 + 30% FR3 留作前向观察。** 加入 FR3 后，F 的四档仓位都扩大了近期最大回撤。30% 档在双倍成本下只多赚 0.38 个百分点，剔除最好的一笔辅助交易后，正常成本下也落后于原版。V22 的四档在两期均提高收益、缩小回撤，但没有一档在滚动双基准胜率上超过原版 F。

## 设计

- 重新读取 SharkQuant 的 Binance BTC/USDT 现货 4h K 线与永续 8h 结算费率，独立复算。早期 [2020-11-01, 2024-01-01)，近期 [2024-01-18, 2026-12-12)，UTC，右端不含，各加 240 根预热。两期都已用于筛选，非样本外。
- V22 在 55 根突破、放量、ATR 扩张同现时以 99% 仓位入场，20 根下破或固定 2 ATR 止损退出。收盘确认，下一开盘成交。F 另要求信号开始前至少 29 天的最近周五 16:00 UTC 宏观周票 ≥ 0.5。复用 Phase 5.9 归档周票，历史修订风险仍在。
- 各半组合期初等分本金，两账户独立复利，不再平衡，各自在空仓时使用 FR3。按同一时点合并净值计算回撤。单边手续费 7.5 bp、滑点 5 bp，现金零息，末根收盘变现，最大回撤按 4h 收盘和最终变现计算。
- FR3 每 8 小时评估，最近三次已结算费率严格为负才买现货，最新一次距成交 8 小时。仓位为该账户空仓现金的一定比例，持有 7 天，到期可按条件重新买入。主策略入场时先卖出辅助仓，再买主仓，分别计费。主仓退出后可立即接续。默认不额外限制 FR3 的宏观环境。无杠杆、无资金费现金流。
- 持有在首根开盘买入。定投把本金按覆盖的自然月等分，每月首次可用开盘买入。各滚动窗口从完整月初独立开始，要求存在第 13 个月开盘。窗口重叠。

## 净表现与资金利用

策略后的百分数是 FR3 仓位，0% 为原版。收益和最大回撤均为累计百分比。Sharpe 用日简单收益、无风险利率 0、年化 √365。敞口为各根收盘 BTC 市值占净值的均值。双倍成本栏仅列净收益。

| 策略 | 早期收益 / 回撤 | 近期收益 / 回撤 | Sharpe 早 / 近 | 敞口 % 早 / 近 | 双倍成本 % 早 / 近 |
|---|---:|---:|---:|---:|---:|
| 持有 | 208.63 / -77.03 | 9.52 / -66.30 | 0.87 / 0.31 | 100.00 / 100.00 | 207.86 / 9.25 |
| 定投 | 44.95 / -50.30 | -36.79 / -60.04 | 0.54 / -0.40 | 51.81 / 55.31 | 44.59 / -36.95 |
| V22 · 0% | 158.44 / -42.42 | 78.71 / -22.71 | 1.10 / 1.01 | 24.19 / 22.93 | 138.17 / 55.92 |
| V22 · 10% | 170.24 / -42.21 | 81.30 / -21.75 | 1.14 / 1.03 | 25.50 / 24.32 | 147.53 / 57.18 |
| V22 · 20% | 182.35 / -42.04 | 83.82 / -20.81 | 1.18 / 1.04 | 26.81 / 25.71 | 157.06 / 58.37 |
| V22 · 30% | 194.76 / -41.88 | 86.27 / -19.88 | 1.21 / 1.04 | 28.12 / 27.09 | 166.74 / 59.48 |
| V22 · 50% | 220.48 / -41.57 | 90.96 / -20.39 | 1.26 / 1.03 | 30.74 / 29.86 | 186.55 / 61.46 |
| F · 0% | 118.52 / -42.42 | 107.86 / -14.96 | 1.01 / 1.32 | 14.70 / 18.17 | 108.48 / 96.12 |
| F · 10% | 130.50 / -42.21 | 109.35 / -15.37 | 1.06 / 1.33 | 16.19 / 19.63 | 118.46 / 96.35 |
| F · 20% | 142.82 / -42.04 | 110.75 / -15.80 | 1.11 / 1.32 | 17.67 / 21.09 | 128.63 / 96.48 |
| F · 30% | 155.49 / -41.88 | 112.05 / -16.83 | 1.15 / 1.30 | 19.14 / 22.55 | 138.99 / 96.50 |
| F · 50% | 181.83 / -41.57 | 114.32 / -19.12 | 1.21 / 1.24 | 22.09 / 25.47 | 160.21 / 96.24 |
| 各半 · 0% | 138.48 / -42.42 | 93.29 / -17.67 | 1.08 / 1.19 | 19.52 / 20.55 | 123.32 / 76.02 |
| 各半 · 10% | 150.37 / -42.21 | 95.33 / -17.42 | 1.13 / 1.20 | 20.92 / 21.98 | 132.99 / 76.76 |
| 各半 · 20% | 162.59 / -42.04 | 97.28 / -17.19 | 1.17 / 1.20 | 22.31 / 23.41 | 142.84 / 77.42 |
| 各半 · 30% | 175.13 / -41.88 | 99.16 / -17.76 | 1.20 / 1.19 | 23.71 / 24.83 | 152.86 / 77.99 |
| 各半 · 50% | 201.15 / -41.57 | 102.64 / -19.71 | 1.25 / 1.15 | 26.49 / 27.68 | 173.38 / 78.85 |

## 滚动一年与不确定性

胜出要求净收益严格更高且最大回撤严格更小。双基准要求同时胜过持有与定投。改善原版一栏按各自 0% 组合比较。每个增量区间采用组合减原版的配对日对数收益，28 日循环区块，5,000 次重采样，年化乘 365，报告 95% 分位区间，单位为百分点。未对多重选择校正，未重新生成交易路径。

| 策略 | 胜双基准早 /26 | 胜双基准近 /23 | 合计 /49 | 改善原版 /49 | 早期增量区间 | 近期增量区间 |
|---|---:|---:|---:|---:|---:|---:|
| V22 · 0% | 17 | 11 | 28 | — | — | — |
| V22 · 10% | 17 | 12 | 29 | 26 | -0.17 至 3.05 | -1.14 至 1.97 |
| V22 · 20% | 16 | 12 | 28 | 23 | -0.28 至 6.24 | -2.25 至 3.95 |
| V22 · 30% | 16 | 12 | 28 | 23 | -0.49 至 9.20 | -3.25 至 5.78 |
| V22 · 50% | 16 | 12 | 28 | 20 | -0.95 至 14.91 | -6.19 至 9.76 |
| F · 0% | 20 | 14 | 34 | — | — | — |
| F · 10% | 20 | 14 | 34 | 19 | -0.19 至 3.84 | -1.30 至 1.66 |
| F · 20% | 20 | 14 | 34 | 19 | -0.40 至 7.62 | -2.82 至 3.39 |
| F · 30% | 20 | 14 | 34 | 19 | -0.64 至 11.08 | -4.03 至 4.94 |
| F · 50% | 20 | 14 | 34 | 11 | -1.20 至 18.42 | -7.09 至 8.29 |
| 各半 · 0% | 20 | 14 | 34 | — | — | — |
| 各半 · 10% | 20 | 14 | 34 | 22 | -0.16 至 3.36 | -1.18 至 1.78 |
| 各半 · 20% | 19 | 14 | 33 | 22 | -0.21 至 6.66 | -2.56 至 3.63 |
| 各半 · 30% | 19 | 14 | 33 | 22 | -0.36 至 9.81 | -3.67 至 5.37 |
| 各半 · 50% | 18 | 13 | 31 | 19 | -1.04 至 15.98 | -6.59 至 8.91 |

全部增量区间包含零。V22 的 10% 档多胜一个窗口，30% 档沿用上轮配置，不能据此认定最优。

## 30% 档归因

在主策略空仓时持续持有固定比例现货，事后二分调节至相同平均敞口，差距低于 0.0001 个百分点。各半组合两账户使用同一对照比例。宏观分组按辅助入场前一根 K 线开始时对应的周票分别重跑，≥ 0.5 为强，低于 0.5 为弱。两组交易时间可能互相覆盖，结果不可相加。

| 策略与时期 | FR3 收益 / 回撤 | 等敞口收益 / 回撤 | 仅强时收益 / 回撤 | 仅弱时收益 / 回撤 |
|---|---:|---:|---:|---:|
| V22 · 30% 早期 | 194.76 / -41.88 | 164.98 / -41.27 | 196.59 / -41.88 | 158.77 / -42.42 |
| V22 · 30% 近期 | 86.27 / -19.88 | 74.45 / -23.38 | 84.72 / -21.54 | 80.18 / -21.09 |
| F · 30% 早期 | 155.49 / -41.88 | 134.77 / -41.09 | 160.84 / -41.88 | 125.36 / -42.42 |
| F · 30% 近期 | 112.05 / -16.83 | 101.44 / -16.03 | 112.30 / -16.83 | 107.58 / -14.96 |
| 各半 · 30% 早期 | 175.13 / -41.88 | 149.68 / -41.17 | 178.71 / -41.88 | 142.06 / -42.42 |
| 各半 · 30% 近期 | 99.16 / -17.76 | 87.93 / -18.29 | 98.51 / -17.76 | 93.88 / -17.66 |

近期 F 只在宏观强时启用辅助仓，最大回撤仍为 −16.83%。仅靠排除弱势期没有恢复原版的回撤水平。

逐笔剔除各单账户中盈利贡献最大的一次辅助交易，保留原来其他交易的信号和资金比例，即终值除以最佳辅助交易的净值倍数。近期 V22 辅助仓共 25 次，剔除后收益 81.66%，仍高于 78.71%。F 共 24 次，剔除后为 106.79%，低于 107.86%。

## 复算代码

按上文顺序调用两次 report(bars, funding, start, end)，日期为 YYYY-MM-DD。bars 升序字段 time、open、high、low、close、volume，funding 字段 ts、funding_rate，时间均为 UTC 秒。需包含预热行情和前 3 次结算。V、F、M 分别指 V22、F、各半，后缀为仓位百分数。为复现随机流，两次调用之间不要重置 seed。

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
const {entries,atr,lo}=signals(a),R=new Map(funding.map(x=>[x.ts,x.funding_rate]))
if(a[240].time!=Date.parse(start)/1000||a.at(-1).time+14400!=Date.parse(end)/1000)throw Error("bounds")
const ok=a.map(({time:t})=>{
 const s=w[1567785600+604800*Math.floor((t-1567785600-29*86400)/604800)]
 if(!Number.isFinite(s))throw Error("vote")
 return s>=.5
})
const fr=a.map(({time:t},i)=>{
 if(i<240||t%28800)return false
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
 const go=i>b&&state!=2&&entries.has(i)&&(m=='V'||ok[i-1])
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
 for(let k of [0,10,20,30,50]){
 let v=path('V',k/100),f=path('F',k/100)
 out['V'+k]=stats(v);out['F'+k]=stats(f);out['M'+k]=stats(v,f)
 }
 if(b===240&&e===a.length&&cost===1&&!gate){
 idle=true
 for(let m of ['V','F','M']){
 let x=out[m+'30'],l=0,h=.99,t
 for(let j=0;j<21;j++){
 const f=(l+h)/2
 t=m=='M'?stats(path('V',f),path('F',f)):stats(path(m,f))
 if(t.x<x.x)l=f;else h=f
 }
 x.control=[t.r,t.d,t.x]
 }
}
return out
}
let z=trial(240,a.length),stress=trial(240,a.length,2),strong=trial(240,a.length,1,1),weak=trial(240,a.length,1,-1)
let p=mo.flatMap((v,i)=>i>=240&&mo[i-1]!=v?[i]:[])
let windows=p.slice(0,-12).map((i,j)=>trial(i,p[j+12]))
for(let [k,x] of Object.entries(z)){
 const key=k[0]+'0',win=(s,t)=>s.r>t.r+1e-7&&s.d>t.d+1e-7
 x.pass=windows.filter(o=>win(o[k],o.BH)&&win(o[k],o.DCA)).length
 x.stress=stress[k].r
 if(z[key]){
 x.better=windows.filter(o=>win(o[k],o[key])).length
 x.ci=boot(x.day.map((v,i)=>v-z[key].day[i]))
 x.sd=strong[k].d;x.wd=weak[k].d;x.strong=strong[k].r;x.weak=weak[k].r
 }
}
for(let x of Object.values(z))delete x.day
return z
}
~~~
