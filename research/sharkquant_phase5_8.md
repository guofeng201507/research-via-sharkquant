# Phase 5.8 | BTC 突破前的波动率能否改善 V22？

2026-12-16 · [Phase 5.7 策略定义](sharkquant_phase5_7.md#reference) · SharkQuant MCP 0.7.8 · 构建 324dfb0

**保留 V22 和 F，暂不增加波动率过滤。** 只在短期波动率较低时入场，近期有改善，早期却错失趋势。按滚动一年同时胜过持有和定投的标准，过滤前后都是 28/58。探索性追加的 F + 低波动组合近期表现突出，但两段合计从 F 的 34/58 降至 32/58。

## 数据可用性

检查了 74 个工具和 list_factors 返回的 792 项定义，并核对[行情接口源码](https://github.com/guofeng201507/sharkquant/blob/324dfb0f96fc461e9f26ec68d477b354c7e26f01/backend_api_python/app/routes/agent_v1/markets.py)。当前接口没有找到可验证的 BTC 历史资金费率、未平仓量或带到期日的交割合约与现货配对序列。三项待测，不能据此判断其预测能力。永续合约价格差无法直接替代交割合约年化基差。补数时需保留交易所、合约标识、观测与可用时间、费率结算周期、持仓量单位以及交割到期时间。

本次仅使用 get_klines 的 Binance BTC/USDT 现货 4h 行情和上轮冻结的宏观周票，独立计算，无平台原生组合回测。早期为 [2020-01-01, 2024-01-01)，近期为 [2024-01-18, 2026-12-12)，UTC，右端不含。分别计 8,766、6,360 根，另各取 240 根预热，检查时间连续和价量范围。V22、F、持有及定投均复现上轮结果。

## Reference

对信号 K 线 i，用 i−1 截止的 42 和 180 个 4h 对数收益计算总体标准差。比值小于 1 表示最近 7 天波动小于近 30 天，称为相对低波动。排除信号 K 线，避免当根突破放大波动指标。这里没有判断波动率在长期历史中所处的百分位。

- V 为 V22，55 根突破、1.5 倍放量和 ATR 扩张同时满足，投入 99%。跌破此前 20 根低点或收盘触及固定 2 ATR 止损后退出。
- L 只在相对低波动时执行 V22。H 只在比值 ≥ 1 时执行，作为方向对照。拒绝入场后仍检查之后的新信号，L 和 H 的成交不能简单相加。
- S 在相对低波动时投入 99%，其余投入 49.5%。仅决定入场资金，不调节已有持仓。
- F 为 V22 加宏观评分 ≥ 0.5，取信号开始前至少 29 天的最近周五 16:00 UTC 标签。FL 在 F 上叠加 L，属于查看首轮结果后追加的探索性检验，沿用历史宏观数据可能修订的限制。

初始 10,000 USDT，空仓、现金零息，单边手续费 7.5 bp、滑点 5 bp，信号次根开盘成交，末根收盘变现。回撤依据收盘及最终清算净值，不含盘中极值。BH 首根开盘全额买入，DCA 按覆盖自然月等分本金，每月首次可用开盘买入。

## 一、独立预测检验

从首根计分 K 线开始，每隔 42 根取一次信号，比较次根开盘至再过 42 根开盘的 BTC 毛收益，不依赖 V22。每个起点内各观测期不重叠。

| 时期 | 低波动样本 | 低波动周均收益 | 较高波动样本 | 较高波动周均收益 | 更换起点后低波动占优 |
|---|---:|---:|---:|---:|---:|
| 早期 | 132 | 0.94% | 76 | 1.89% | 3/42 |
| 近期 | 98 | 0.26% | 53 | 0.34% | 32/42 |

将采样起点平移 0 至 41 根，低波动组减较高波动组的平均周收益差，中位数早期为 −1.34 个百分点，近期为 +0.48 个百分点。近期首个起点的方向与多数起点不同。42 个起点共享行情，不能当作独立检验。未发现跨期稳定的方向预测能力。

## 二、增量价值和成本

各格为累计净收益 % / 最大回撤 %。双倍成本将手续费和滑点同时翻倍。

| 策略 | 早期 | 近期 | 早期双倍成本 | 近期双倍成本 | 入场次数早 / 近 |
|---|---:|---:|---:|---:|---:|
| BH | 486.20 / -77.03 | 11.06 / -66.30 | 484.74 / -77.03 | 10.78 / -66.30 | 1 / 1 |
| DCA | 112.93 / -66.28 | -35.90 / -60.04 | 112.40 / -66.28 | -36.06 / -60.05 | 48 / 36 |
| V | 505.94 / -42.42 | 78.71 / -22.71 | 448.80 / -43.27 | 55.92 / -26.99 | 40 / 36 |
| L | 328.82 / -42.42 | 91.35 / -17.52 | 294.20 / -43.27 | 69.44 / -21.50 | 34 / 30 |
| H | 225.89 / -23.60 | 43.71 / -17.21 | 211.68 / -23.79 | 39.16 / -18.23 | 18 / 13 |
| S | 387.71 / -42.42 | 82.28 / -20.12 | 346.55 / -43.27 | 60.42 / -24.26 | 40 / 36 |
| F | 362.01 / -42.42 | 107.86 / -14.96 | 333.20 / -43.27 | 96.12 / -17.21 | 26 / 24 |
| FL | 287.52 / -42.42 | 129.04 / -10.94 | 266.97 / -43.27 | 119.33 / -11.70 | 22 / 18 |

## 三、滚动窗口及等敞口对照

从每段第二个自然月开始逐月移动，要求可看到第 13 个月开盘。每窗独立持有 12 个月，重置本金和持仓，保留历史指标。胜出要求净收益更高且最大回撤绝对值更小，差距 ≤ 0.0000001 个百分点按相同处理。双基准要求同时优于 BH 和 DCA。

| 策略 | 早期双基准 /35 | 近期双基准 /23 | 合计 /58 | 胜等敞口对照早 / 近 |
|---|---:|---:|---:|---:|
| V | 17 | 11 | 28 | — |
| L | 15 | 13 | 28 | 0 / 9 |
| H | 16 | 11 | 27 | 7 / 0 |
| S | 15 | 13 | 28 | 0 / 9 |
| F | 20 | 14 | 34 | — |
| FL | 18 | 14 | 32 | 6 / 15 |

L、H、S 对照为固定仓位 V22，FL 对照为固定仓位 F。每段及每窗按每根收盘 BTC 市值占净值的均值匹配，包含空仓。固定入场比例在 0–99% 二分拟合，只作事后归因。误差小于 0.0001 个百分点。下表是完整时期的对照。

| 策略 | 平均敞口 % 早 / 近 | 对照入场 % 早 / 近 | 早期对照收益 / 回撤 % | 近期对照收益 / 回撤 % |
|---|---:|---:|---:|---:|
| L | 24.93 / 20.16 | 86.61 / 86.34 | 401.27 / -38.99 | 68.32 / -20.15 |
| H | 15.03 / 10.37 | 50.02 / 43.00 | 171.27 / -26.69 | 33.20 / -10.69 |
| S | 25.59 / 21.19 | 89.14 / 91.04 | 421.48 / -39.71 | 72.18 / -21.11 |
| FL | 18.74 / 15.47 | 90.86 / 83.32 | 316.54 / -40.20 | 88.20 / -12.72 |

**FL 的近期优势不能外推。** 相对原始 F，近期 21/23 个窗口收益和回撤同时改善，早期仅 1/35。相对等敞口 F，近期 15/23，早期 6/35。近期全段 FL 仅 18 次入场，且滚动窗口高度重叠，样本已反复用于研究。暂不晋级，后续可冻结规则做前向观察。

## 复算代码

输入 a 为按时间升序的上述 4h 数组，含 240 根预热，字段 time 为 UTC 秒，另含 open、high、low、close、volume。votes 为从 2018-12-28 开始的四倍周票。r、d、x、f 的单位是 %，分别为收益、回撤、平均敞口、对照入场比例。t 为买入次数。

~~~js

const votes = "01222222332332333222222122212212322111112232311333343444443433221222222222222334222323444444224332233444444344443322222233343333422223313222323212223222121120000000000000000000000000000000011210000000000132232223433222224433343443232232122221112221112110223324434444333243322121000111111101222212313333221000111121122211112333332232122223323334433332332322221111022232322233331111221222221111122213222232111100010001"
const w = Object.fromEntries([...votes].map((v,i)=>[Date.parse("2018-12-28T16:00:00Z")/1000+i*604800,Number(v)/4]))
const simulate = (a)=>{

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
return {atr,lo,entries:new Set(events.filter(e=>e.v22).map(e=>e.i))}
}

const {entries,lo,atr}=signals(a),month=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
const log=a.map((x,i)=>i?Math.log(x.close/a[i-1].close):0)
function rv(i,n){
 const v=log.slice(i-n,i),mu=v.reduce((x,y)=>x+y,0)/n
 return Math.sqrt(v.reduce((s,x)=>s+(x-mu)**2,0)/n)
}
const ratio=a.map((x,i)=>i<181?null:rv(i,42)/rv(i,180))
const weekly={L:[],H:[]}
for(let i=240;i+43<a.length;i+=42){
 const r=100*(a[i+43].open/a[i+1].open-1)
 weekly[ratio[i]<1?'L':'H'].push(r)
}
function test(b,e,fee=.00075,slip=.0005){
 const months=new Set(month.slice(b,e)).size, buy=(1+fee)*(1+slip),sell=(1-fee)*(1-slip)
 function run(m,f=.99){
  let q=0,c=1,stop=0,next=0,out=[],tr=0
  for(let i=b;i<e;i++){
   let x=a[i],price=x.open,r=0
   if(next<0){c+=q*price*sell;q=0}
   if(next>0)r=next*c
   if(m=='BH'&&i==b)r=1
   if(m=='DCA'&&(i==b||month[i]!=month[i-1]))r=1/months
   if(r>0){q+=r/(price*buy);c-=r;tr++;stop=price*(1+slip)-2*atr[i-1]}
   next=0
   if(m!='BH'&&m!='DCA'){
    if(q>0){if(lo[i]||x.close<=stop)next=-1}
    else if(entries.has(i+1)){
     const low=ratio[i]<1
     const t=1567785600+604800*Math.floor((x.time-1567785600-29*86400)/604800)
     if(!Number.isFinite(w[t]))throw Error("missing vote")
     next=f*({V:1,L:+low,H:+!low,S:low?1:.5,F:+(w[t]>=.5),FL:+(low&&w[t]>=.5)}[m])
    }
   }
   out.push([c+q*x.close,q*x.close])
  }
  out.push([c+q*a[e-1].close*sell,0]);out.tr=tr;return out
 }
 function stats(p){
  let peak=1,dd=0,exp=0
  for(let [u,h] of p){peak=Math.max(peak,u);dd=Math.min(dd,u/peak-1);exp+=h/u}
  return {r:(p.at(-1)[0]-1)*100,d:dd*100,x:100*exp/(p.length-1),t:p.tr}
 }
 const z={}
 for(const m of ['V','BH','DCA','L','H','S','F','FL']){
  const u=stats(run(m));z[m]=u
  if(['L','H','S','FL'].includes(m)){
   const base=m=='FL'?'F':'V'
   let lo=0,hi=.99
   for(let i=0;i<21;i++){
    let mid=(lo+hi)/2
    if(stats(run(base,mid)).x<u.x)lo=mid;else hi=mid
   }
   u.f=100*hi;u.ctrl=stats(run(base,hi))
  }
 }
 return z
}
let p=month.map((x,i)=>i>240&&x!=month[i-1]?i:0).filter(Boolean)
return {weekly,full:test(240,a.length),stress:test(240,a.length,.0015,.001),windows:p.slice(0,-12).map((i,j)=>test(i,p[j+12]))}
}
const countWins = (rows,m)=>{let n=0,s=[0,0,0,0,0],gap=[];for(let o of rows){let a=o[m],b=a.ctrl,win=t=>a.r>t.r+1e-7&&a.d>t.d+1e-7;s[0]+=+(win(o.BH)&&win(o.DCA));s[1]+=+win(o.V);if(b&&Math.abs(a.x-b.x)<.0001){n++;s[2]+=+win(b);s[3]+=+(a.r>b.r+1e-7);s[4]+=+(a.d>b.d+1e-7);gap.push(a.r-b.r)}}return [...s,n]}

function offsets(a){
 const r=a.map((x,i)=>i?Math.log(x.close/a[i-1].close):0)
 function dev(i,n){let b=r.slice(i-n,i),u=b.reduce((s,v)=>s+v,0)/n;return Math.sqrt(b.reduce((s,v)=>s+(v-u)**2,0)/n)}
 const diff=[]
 for(let j=0;j<42;j++){
  const buckets=[[],[]]
  for(let i=240+j;i+43<a.length;i+=42)
   buckets[+(dev(i,42)>=dev(i,180))].push(100*(a[i+43].open/a[i+1].open-1))
  const means=buckets.map(b=>b.reduce((s,x)=>s+x,0)/b.length)
  diff.push(means[0]-means[1])
 }
 return diff
}
// const result = simulate(a)
// offsets(a) returns 42 weekly mean differences in percentage points.
// countWins(result.windows, "FL") returns counts vs both passive benchmarks,
// V22, matched control, matched return, matched drawdown, and matched sample size.
~~~
