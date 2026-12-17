# Phase 5.16 | BTC 长期持仓和两种宏观过滤如何组合？

2026-12-17 · [规则](sharkquant_phase5_14c.md) · [反证检验](sharkquant_phase5_15.md)

**优先跟踪纯 F 与 F/A 各半。** F 的滚动双胜 34/49，混合 33/49，A 32/49。加入初始 25% BTC 持有后依次降至 30、29、28 窗。早期长期持有收益最高，近期持有拖累策略。没有任何固定配比在两个完整样本都严格双胜。结果不支持据此调整实盘。

## 数据与假设

SharkQuant MCP get_klines，Binance BTC/USDT 现货，2020-09-22 至 2026-12-12 前共 13,632 根 4h，FNV32 4c6e63da。早期 [2020-11-01,2024-01-01)，近期 [2024-01-18,2026-12-12)，UTC。各期独立空仓启动，240 根预热，29 天宏观滞后，V22 以次根开盘成交。单边手续费 7.5 bp、滑点 5 bp。现金零息，末根清仓。F 为四票取二，A 为 NFCI 和 DFII10 至少一票，入场 99%。F 的部分底层宏观数据仍可能修订。

长期仓在首根开盘买入，剩余资金投入 F、A 或 M（F 与 A 各半）。均为初始本金比例，分账户独立复利，不再平衡。0% 长期仓仍通过策略持有 BTC。定投按自然月等分初始本金。滚动 12 个月从下月开始逐月重置，要求可见第 13 个月开盘。双胜指收益和最大回撤均严格优于买入持有及定投，早 26、近 23 窗。窗口重叠。

## 信号与成交归因

|期间|周票同意 / 有效周|V22 候选均放行 / 仅 F / 仅 A / 均拒绝|共同入场 / 仅 F / 仅 A|共同交易连乘收益|仅 F|仅 A|
|---|---:|---:|---:|---:|---:|---:|
|早期|150/166|67 / 6 / 9 / 34|20 / 1 / 5|83.87%|51.95%|38.59%|
|近期|110/152|70 / 8 / 14 / 19|19 / 5 / 8|130.68%|−6.61%|−8.26%|

周票同意含共同拒绝。候选信号不排除已持仓；实际交易按入场时间配对，入场相同则退出相同。各组按交易后净值倍数连乘，不可直接相加。早期 F 唯一独有入场是 2020-12-16，A 在同轮上涨稍晚参与。近期共同交易是事后交集，不能直接当成双信号策略。

### 分歧明细

|期间|策略|入场 UTC（小时）|该笔账户净收益 %|
|---|---|---|---:|
|早|F|2020-12-16T16:00|51.95|
|早|A|2020-12-27T00:00|18.72|
|早|A|2021-09-03T16:00|-7.86|
|早|A|2023-09-14T16:00|-1.90|
|早|A|2023-10-23T04:00|18.15|
|早|A|2023-12-01T12:00|9.30|
|近|F|2024-09-23T04:00|0.06|
|近|F|2025-01-20T08:00|-4.73|
|近|F|2025-05-19T00:00|-2.89|
|近|F|2025-05-21T16:00|-3.18|
|近|F|2025-07-09T20:00|4.20|
|近|A|2024-07-15T04:00|4.31|
|近|A|2024-09-17T16:00|-3.00|
|近|A|2024-09-19T04:00|3.62|
|近|A|2025-01-06T16:00|-4.30|
|近|A|2025-01-17T16:00|-2.72|
|近|A|2025-03-19T20:00|-0.50|
|近|A|2025-07-14T08:00|-2.55|
|近|A|2026-09-03T20:00|-3.06|

## 组合回放

各期为净收益 / 最大回撤（%），回撤按 4h 收盘及清仓计。H 为持有。

|策略|初始长期仓 %|早期|近期|双胜早 + 近|
|---|---:|---:|---:|---:|
|H|100|205.84 / -77.04|9.51 / -66.30|—|
|定投|—|44.89 / -50.29|-36.79 / -60.04|—|
|F|0|179.39 / -41.91|115.43 / -15.01|20 + 14|
|F|25|186.00 / -41.01|88.95 / -23.22|18 + 12|
|F|50|192.61 / -55.41|62.47 / -36.56|14 + 11|
|F|75|199.22 / -67.89|35.99 / -52.67|4 + 5|
|A|0|154.83 / -41.88|111.64 / -17.34|18 + 14|
|A|25|167.58 / -43.55|86.11 / -23.11|16 + 12|
|A|50|180.33 / -59.87|60.58 / -37.67|11 + 11|
|A|75|193.08 / -70.20|35.04 / -53.14|2 + 5|
|M|0|167.11 / -41.90|113.53 / -15.97|19 + 14|
|M|25|176.79 / -41.37|87.53 / -23.17|17 + 12|
|M|50|186.47 / -57.49|61.52 / -37.12|12 + 11|
|M|75|196.15 / -69.02|35.52 / -52.91|2 + 5|

## 配对区块 Monte Carlo

每个历史区间分别生成 10,000 条 365 天路径。以 28 天为一块，随机圆形抽取持有、F、A 同日期的日净值倍率，三条曲线独立复利再按初始权重加总。表内每格为早 / 近，单位 %。最大回撤第 5 百分位越负表示尾部损失越深。日末回撤与 4h 回撤不同。模拟保留块内相关性，不重新生成信号或成交，跨块可能拼接不同持仓状态。结果只反映给定历史环境下的压力情景，不是未来概率。定投依赖投入进度，未用于平稳日收益重采样。

|策略与长期仓 %|期末收益 P5|最大回撤 P5|期末亏损占比|回撤至少 30% 占比|
|---|---:|---:|---:|---:|
|H|-54.08 / -56.71|-70.85 / -67.45|31.17 / 47.11|87.41 / 77.89|
|F0|-19.20 / -9.00|-37.41 / -18.82|18.65 / 14.13|17.78 / 0.07|
|F25|-20.63 / -16.88|-38.83 / -25.51|18.95 / 23.11|21.72 / 1.05|
|F50|-28.29 / -28.15|-46.74 / -38.26|23.30 / 32.98|49.11 / 22.84|
|F75|-39.86 / -41.64|-58.00 / -52.74|27.25 / 41.13|76.30 / 57.50|
|A0|-19.46 / -9.52|-38.50 / -19.50|18.53 / 15.25|19.97 / 0.07|
|A25|-21.16 / -16.88|-39.86 / -25.92|19.00 / 23.73|24.50 / 1.26|
|A50|-28.40 / -28.27|-47.46 / -38.61|23.28 / 33.58|51.27 / 23.68|
|A75|-40.12 / -41.70|-58.38 / -52.70|27.69 / 41.42|76.82 / 57.93|
|M0|-18.07 / -8.57|-37.35 / -18.06|17.68 / 14.16|17.77 / 0.05|
|M25|-20.13 / -16.48|-39.08 / -25.34|18.64 / 23.36|22.29 / 0.97|
|M50|-28.13 / -27.98|-46.95 / -38.26|23.27 / 33.14|50.03 / 23.07|
|M75|-40.04 / -41.55|-58.22 / -52.79|27.34 / 41.32|76.47 / 57.68|

## 复算

用 [5.14B](sharkquant_phase5_14b.md) 的 hex 字符串和 UTC 升序 bars，按上述两段日期调用 history(bars,hex,start,end)，对返回值的 daily 调用 mc。信号计算沿用 [5.12](sharkquant_phase5_12.md)。

~~~js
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
function history(bars,hex,start,end,cost=1){
 const a=bars.filter(x=>x.time>=Date.parse(start)/1000-240*14400&&x.time<Date.parse(end)/1000)
 const {entries,lo,atr}=signals(a),mo=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
 const buy=(1+.00075*cost)*(1+.0005*cost),sell=(1-.00075*cost)*(1-.0005*cost)
 function gates(i){
 let h=hex[Math.floor((a[i-1].time-29*86400-Date.parse("2020-09-04T16:00Z")/1000)/604800)]
 if(!h)throw Error("week")
 let v=parseInt(h,16)
 return [v.toString(2).split('1').length>=3,(v&6)>0]
 }
 function run(b,e){
 let trades=[[],[]],votes=[0,0,0,0],months=new Set(mo.slice(b,e)).size
 function path(m){
 let cash=1,q=0,stop=0,x=[],prior
 function exit(p){cash+=q*p*sell;q=0;if(m<2)trades[m].at(-1).gain=cash/prior-1}
 for(let i=b;i<e;i++){
 let p=a[i].open
 if(m>=2){
 if(i==b||(m==3&&mo[i]!=mo[i-1])){let c=m==2?1:1/months;cash-=c;q+=c/(p*buy)}
 }else{
 let go=false
 if(i>b&&entries.has(i)){let g=gates(i);if(!m)votes[+g[0]+2*g[1]]++;go=!q&&g[m]}
 if(q&&(lo[i-1]||a[i-1].close<=stop))exit(p)
 if(go){prior=cash;trades[m].push({t:new Date(a[i].time*1000).toISOString().slice(0,13)});q=.99*cash/(p*buy);cash*=.01;stop=p*(1+.0005*cost)-2*atr[i-1]}
 }
 x.push(cash+q*a[i].close)
 }
 if(q)exit(a[e-1].close);x.push(cash);return x
 }
 let f=path(0),u=path(1),h=path(2),d=path(3),rows={}
 function calc(k,x){
 let peak=1,dd=0
 for(let v of x){peak=Math.max(peak,v);dd=Math.min(dd,v/peak-1)}
 rows[k]={r:100*(x.at(-1)-1),d:100*dd}
 }
 calc('H',h);calc('DCA',d)
 for(let [m,y] of [['F',f],['A',u],['M',f.map((v,i)=>(v+u[i])/2)]]){
 for(let w of [0,25,50,75])calc(m+w,y.map((v,i)=>v*(1-w/100)+h[i]*w/100))
 }
 const daily=[h,f,u].map(x=>{let z=[1];for(let i=5;i<x.length-1;i+=6)z.push(i==x.length-2?x.at(-1):x[i]);return z.slice(1).map((v,i)=>v/z[i])})
 return {rows,votes,trades,daily}
 }
 const main=run(240,a.length),p=mo.flatMap((v,i)=>i>=240&&mo[i-1]!=v?[i]:[])
 for(let x of Object.values(main.rows))x.pass=0
 for(let j=0;j+12<p.length;j++){
 const o=run(p[j],p[j+12]).rows
 for(let [k,x] of Object.entries(o))if(x.r>Math.max(o.H.r,o.DCA.r)+1e-7&&x.d>Math.max(o.H.d,o.DCA.d)+1e-7)main.rows[k].pass++
 }
 return main
}
function mc(daily){
 let seed=20261218,N=daily[0].length,results={}
 let keys=['H',...['F','A','M'].flatMap(m=>[0,25,50,75].map(v=>m+v))]
 for(let k of keys)results[k]=[]
 let w=keys.map(k=>k=='H'?1:Number(k.slice(1))/100)
 for(let trial=0;trial<10000;trial++){
 let h=1,f=1,a=1,i,peak=keys.map(()=>1),dd=keys.map(()=>0),u=[]
 for(let j=0;j<365;j++){
 if(j%28==0){seed=(Math.imul(1664525,seed)+1013904223)>>>0;i=Math.floor(seed*N/4294967296)}
 h*=daily[0][i];f*=daily[1][i];a*=daily[2][i];i=(i+1)%N
 for(let k=0;k<keys.length;k++){
 let v=w[k]*h+(1-w[k])*(k<=4?f:k<=8?a:(f+a)/2)
 peak[k]=Math.max(v,peak[k]);dd[k]=Math.min(dd[k],v/peak[k]-1);u[k]=v
 }
 }
 keys.forEach((k,j)=>results[k].push([u[j]-1,dd[j]]))
 }
 for(let k of keys){
 let x=results[k],p=x.filter(v=>v[0]<0).length/100,q=x.filter(v=>v[1]<=-.3).length/100
 x.sort((a,b)=>a[0]-b[0]);let r=x[499][0]*100
 x.sort((a,b)=>a[1]-b[1]);results[k]=[r,x[499][1]*100,p,q]
 }
 return results
}
~~~
