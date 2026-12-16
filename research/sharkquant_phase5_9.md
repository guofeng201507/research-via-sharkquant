# Phase 5.9 | Binance 衍生品因子能否改善 BTC 突破策略？

2026-12-16 · SharkQuant MCP 0.7.9 · 构建 9b16480 · [策略与成本](sharkquant_phase5_7.md#reference) · [上轮实验](sharkquant_phase5_8.md)

**保留 V0、V22 和 F 原规则。** 15 组主检验、24 组窗口敏感性检验均未达到晋级标准。本轮没有启动 Bybit 对照，无法判断 Bybit 的增量价值。

最值得跟踪的是 V22 加 1 日 OI 增长过滤。近期回撤缩小 6.15 个百分点，收益少 3.52 个百分点。平均持仓敞口从 22.93% 降至 20.47%。将原 V22 的每次入场仓位事后调到 87.68% 以匹配敞口，其收益和回撤为 69.43% / −20.43%，过滤版为 75.19% / −16.56%。早期等敞口对照为 89.24% / −30.87%，过滤版收益较高但回撤更大。等敞口匹配只用于归因。

## 实验口径

- 只读调用 get_klines、get_funding_rate_history 和 get_open_interest_history，独立计算。Binance BTC/USDT 现货 4h 执行，永续数据只作信号。复用 Phase 5.8 冻结的宏观周票，仍有历史修订风险。
- 早期 [2020-11-01, 2024-01-01)，近期 [2024-01-18, 2026-12-12)，均为 UTC 左闭右开，各加 240 根预热。早期从 OI 开始覆盖后的完整月份取样，保证价格预热。各段独立空仓启动，收益按本金归一化。手续费 7.5 bp、滑点 5 bp，均为单边。双倍成本同时翻倍。
- V0 收盘突破前 55 根最高价，V22 另需成交量与 ATR 扩张，F 在 V22 上要求宏观评分 ≥ 0.5。过滤仅限制新入场，次根开盘买入 99%。跌破前 20 根低点或触及固定 2 ATR 收盘止损，下一开盘卖出。末根收盘清算。定投按覆盖自然月等分本金。
- 以信号 K 线开始时刻为界，用严格早于该时刻的最近一次 8h 已结算费率，不高于此前 90 次中位数即为低费率。OI 取前一 UTC 日 00:00 快照，与再往前 1 日的快照比较。价格用同两时点的现货开盘价。OI 和价格均要求严格上升。此处采用保守日频滞后，未验证实时可见时间。
- OI 缺失或为零时，涉及 OI 的规则禁止入场，独立检验剔除。两期各影响 24 根 4h 信号。3 日、7 日补测只改变 OI 和价格的比较跨度。
- 晋级要求在两期都比各自原策略净收益更高、最大回撤不扩大，且双倍成本下仍有净收益优势。仅晋级的 OI 组合再比较两所聚合与共识。历史样本已重复使用，未做真正的前向验证。

## 独立预测能力

每 42 根采样，从次根开盘到 42 根后开盘。表中为满足条件组减其余有效样本组的平均周收益差，取 42 种采样起点的中位数，单位为百分点。括号内为正差起点数。各起点高度重叠，不代表独立显著性检验。

| 条件 | 早期 | 近期 |
|---|---:|---:|
| 资金费率偏低 | 0.82 (30/42) | 0.82 (39/42) |
| OI 增加 | 1.00 (30/42) | -0.77 (12/42) |
| 价格上涨且 OI 增加 | 1.19 (24/42) | -1.24 (7/42) |
| 低费率且 OI 增加 | 1.11 (34/42) | 0.48 (30/42) |
| 三项同时满足 | 0.80 (30/42) | -0.12 (20/42) |

低费率的周收益差方向较稳定，但限定在突破入场时未带来稳定收益改善。OI 单独使用的方向跨期反转。

## 主检验

每格为累计净收益 % / 最大回撤 %。滚动栏要求 12 个月内收益与回撤同时胜过持有和定投。取样本内完整自然月月初，要求有第 13 个月开盘，早期 26 窗、近期 23 窗。窗口重叠。

| 策略 | 早期 | 近期 | 双倍成本早期 | 双倍成本近期 | 入场早 / 近 | 滚动胜出早 / 近 |
|---|---:|---:|---:|---:|---:|---:|
| 持有 | 208.63 / -77.03 | 9.52 / -66.30 | 207.86 / -77.03 | 9.25 / -66.30 | 1 / 1 | 0 / 0 |
| 定投 | 44.95 / -50.30 | -36.79 / -60.04 | 44.59 / -50.29 | -36.95 / -60.05 | 38 / 36 | 0 / 0 |
| V0 | 152.94 / -43.25 | 73.72 / -28.10 | 130.42 / -46.15 | 41.16 / -35.29 | 45 / 43 | 13 / 10 |
| V0 + 资金费率偏低 | 131.24 / -54.07 | 51.82 / -27.86 | 118.31 / -55.41 | 39.56 / -31.69 | 31 / 34 | 17 / 10 |
| V0 + OI 增加 | 164.07 / -40.59 | 43.38 / -26.93 | 149.65 / -41.75 | 14.56 / -39.70 | 30 / 40 | 13 / 9 |
| V0 + 价格上涨且 OI 增加 | 205.32 / -36.46 | 59.06 / -22.60 | 191.53 / -37.40 | 29.64 / -32.97 | 26 / 32 | 13 / 10 |
| V0 + 低费率且 OI 增加 | 199.53 / -41.72 | 46.67 / -22.78 | 190.28 / -42.58 | 37.19 / -25.50 | 20 / 27 | 15 / 10 |
| V0 + 三项同时满足 | 246.19 / -32.94 | 58.49 / -19.46 | 238.00 / -33.60 | 49.71 / -21.04 | 17 / 23 | 14 / 10 |
| V22 | 158.44 / -42.42 | 78.71 / -22.71 | 138.17 / -43.27 | 55.92 / -26.99 | 33 / 36 | 17 / 11 |
| V22 + 资金费率偏低 | 161.46 / -45.58 | 71.02 / -19.64 | 148.83 / -46.25 | 60.57 / -22.95 | 20 / 26 | 17 / 12 |
| V22 + OI 增加 | 163.41 / -34.69 | 75.19 / -16.56 | 152.55 / -35.49 | 62.86 / -20.06 | 17 / 30 | 16 / 11 |
| V22 + 价格上涨且 OI 增加 | 181.44 / -28.18 | 60.37 / -13.31 | 171.18 / -28.71 | 52.44 / -15.73 | 15 / 21 | 14 / 11 |
| V22 + 低费率且 OI 增加 | 155.58 / -35.94 | 67.27 / -16.43 | 148.71 / -36.41 | 60.18 / -18.37 | 11 / 18 | 15 / 11 |
| V22 + 三项同时满足 | 173.13 / -28.62 | 49.13 / -14.35 | 166.45 / -28.97 | 44.59 / -16.34 | 10 / 13 | 14 / 10 |
| F | 118.52 / -42.42 | 107.86 / -14.96 | 108.48 / -43.27 | 96.12 / -17.21 | 19 / 24 | 20 / 14 |
| F + 资金费率偏低 | 105.66 / -45.58 | 85.27 / -12.00 | 98.65 / -46.25 | 77.86 / -14.15 | 14 / 17 | 18 / 13 |
| F + OI 增加 | 110.54 / -34.69 | 97.57 / -11.60 | 104.88 / -35.49 | 88.27 / -13.43 | 11 / 20 | 17 / 11 |
| F + 价格上涨且 OI 增加 | 115.71 / -28.18 | 62.46 / -11.54 | 110.43 / -28.71 | 56.73 / -12.60 | 10 / 15 | 14 / 10 |
| F + 低费率且 OI 增加 | 102.09 / -35.94 | 79.39 / -12.00 | 98.13 / -36.41 | 74.36 / -12.73 | 8 / 12 | 15 / 11 |
| F + 三项同时满足 | 115.97 / -28.62 | 47.58 / -12.35 | 112.26 / -28.97 | 44.15 / -13.95 | 7 / 10 | 14 / 10 |

## 窗口敏感性

| V22 + OI 增加 | 早期 | 近期 |
|---|---:|---:|
| 1 日 | 163.41 / -34.69 | 75.19 / -16.56 |
| 3 日 | 166.50 / -34.45 | 47.40 / -28.38 |
| 7 日 | 127.50 / -32.18 | 62.41 / -22.71 |

## 旧报告截止日核对

近期截至 12 月 12 日 00:00 UTC 不含，共 6,354 根，持有 +9.52%，定投 −36.79%。将截止日改为 12 月 13 日 00:00 UTC 不含，共 6,360 根，复现 Phase 5.8 表中的 +11.06% 与 −35.90%。V22 和 F 两个截止日结果相同。跨报告比较需先统一终点。

## 复算代码

将三组升序数组传给 research(bars, funding, interest, 1, h)。bars 从 2020-08-25 起取 4h 现货，funding 从 2020-08-01 或更早取 8h 费率，interest 从 2020-09-01 取 1d OI。时间均为 UTC 秒。h 取 1、3、7。A、V、F 对应 V0、V22、F。后缀 0–4 按独立预测表顺序。r、d、x、t 分别为收益率、回撤、敞口和入场次数，前三者单位为 %。ind 依次记录无效信号根数、收益差中位数、正差起点数和平均通过样本数。

~~~js


const votes = "01222222332332333222222122212212322111112232311333343444443433221222222222222334222323444444224332233444444344443322222233343333422223313222323212223222121120000000000000000000000000000000011210000000000132232223433222224433343443232232122221112221112110223324434444333243322121000111111101222212313333221000111121122211112333332232122223323334433332332322221111022232322233331111221222221111122213222232111100010001"
const w = Object.fromEntries([...votes].map((v,i)=>[Date.parse("2018-12-28T16:00:00Z")/1000+i*604800,Number(v)/4]))
const simulate = (a,flags)=>{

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

const {all,entries,lo,atr}=signals(a),month=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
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
    else if((m[0]=='A'?all:entries).has(i+1)){
     
     const t=1567785600+604800*Math.floor((x.time-1567785600-29*86400)/604800)
     if(!Number.isFinite(w[t]))throw Error("missing vote")
     next=f*(m[0]!='F'||w[t]>=.5)*(m.length===1||flags[i][+m[1]]===true)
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
 for(const m of ['BH','DCA',...['A','V','F'].flatMap(m=>[m,...[0,1,2,3,4].map(i=>m+i)])]){
  const u=stats(run(m));z[m]=u
  if(m.length==2&&m!='BH'&&b===240&&e===a.length){
   const base=m[0]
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
let p=month.map((x,i)=>i>=240&&x!=month[i-1]?i:0).filter(Boolean)
return {full:test(240,a.length),stress:test(240,a.length,.0015,.001),windows:p.slice(0,-12).map((i,j)=>test(i,p[j+12]))}
}

function research(bars,funding,interest,lag=1,h=1){
const sim=simulate, rates=Object.fromEntries(funding.map(x=>[x.ts,x.funding_rate])),oi=Object.fromEntries(interest.map(x=>[x.ts,x.open_interest])),prices=Object.fromEntries(bars.map(x=>[x.time,x.open])),D=86400,mean=x=>x.reduce((a,b)=>a+b,0)/x.length
return [["2020-11-01","2024-01-01"],["2024-01-18","2026-12-12"]].map(([start,end])=>{
let a=bars.filter(x=>x.time>=Date.parse(start)/1000-240*14400&&x.time<Date.parse(end)/1000)
let flags=a.map(({time:t})=>{
let day=Math.floor(t/D)*D,u=day-lag*D,v=u-h*D, ok=oi[u]>0&&oi[v]>0,up=oi[u]>oi[v],mom=prices[u]>prices[v]
let k=Math.floor((t-1)/28800)*28800,history=Array.from({length:90},(_,j)=>rates[k-(j+1)*28800]).sort((a,b)=>a-b),good=history.every(Number.isFinite)&&Number.isFinite(rates[k]),cheap=rates[k]<=(history[44]+history[45])/2
return [good?cheap:null,ok?up:null,ok?up&&mom:null,ok&&good?cheap&&up:null,ok&&good?cheap&&up&&mom:null]
})
let out=sim(a,flags);
out.ind=flags[0].map((_,k)=>{let dif=[],n=[];for(let j=0;j<42;j++){let groups=[[],[]];for(let i=240+j;i+43<a.length;i+=42)if(flags[i][k]!=null)groups[+flags[i][k]].push(100*(a[i+43].open/a[i+1].open-1));dif.push(mean(groups[1])-mean(groups[0]));n.push(groups[1].length)}dif.sort((a,b)=>a-b);return [flags.slice(240).filter(f=>f[k]==null).length,(dif[20]+dif[21])/2,dif.filter(x=>x>0).length,mean(n)]})
return out})}
~~~
