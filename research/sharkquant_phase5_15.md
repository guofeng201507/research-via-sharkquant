# Phase 5.15 | BTC 宏观过滤能否跑赢随机择时？

2026-12-17 · [冻结策略](sharkquant_phase5_14c.md) · [宏观周票](sharkquant_phase5_14b.md) · [原始信号与成本](sharkquant_phase5_12.md)

**近期有择时迹象，早期未复现。保留 F 和 A 做前瞻比较，不根据本轮换冠军。** A 的近期条件排名更高，但绝对收益低于 F，两个随机对照分布不同。不能据此判定 A 优于 F。

## 数据和检验

重新读取 SharkQuant Binance BTC/USDT 现货 4h，13,632 根，FNV32 4c6e63da。早期 [2020-11-01,2024-01-01)，近期 [2024-01-18,2026-12-12)，UTC。240 根预热，分段空仓，99% 入场，手续费与滑点单边 7.5 和 5 bp，末根清仓。V22 不过滤，F 为四票至少二，A 为 NFCI 或 10 年实际利率通过。周五 16:00 UTC 周票距信号棒开盘至少 29 天。四组真实路径均复现 5.14C。行情来自 MCP，模拟独立计算。

主统计量为累计净收益。连续段置换将允许和禁止入场的连续周段分别随机排列，保留首状态、通过周数及两类持续期分布。散周置换只保留通过周数。每次都重跑交易路径，拒绝实际入场次数不匹配者。每组保留 10,000 次有放回模拟，不要求唯一，不匹配持仓天数。单侧 p=(不低于真实收益的次数+1)/10001。条件置换检验依赖可交换性，交易次数本身受行情影响，不能作因果推断。

|时期|策略|入场|收益 %|最大回撤 %|连续段中位收益 %|连续段 p|Holm 四项|散周 p|循环错位 p|反向收益 %|
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|早期|F|21|179.39|-41.91|138.45|0.25577|0.51155|0.27437|0.10843|-2.51|
|早期|A|25|154.83|-41.88|131.37|0.34367|0.51155|0.38616|0.20482|27.34|
|近期|F|24|115.43|-15.01|60.84|0.01670|0.05009|0.02520|0.01974|-24.92|
|近期|A|27|111.64|-17.34|63.45|0.00580|0.02320|0.03810|0.01974|-19.48|

连续段对照中同时达到真实收益且回撤不更深的占比依次为 25.27%、22.24%、1.18%、0.52%，仅作描述。循环错位以周为单位，穷举含原始位置的 166 / 152 个偏移，不强求相同交易次数。近期两策略均为 3/152，原始位置并非唯一最佳。反向仅将允许与禁止互换，仍只做多。

以连续段为主要对照，四项 Holm 校正后近期 A 低于 0.05，F 为 0.050095，结论对抽样波动敏感。若将三类对照全部纳入 12 项 Holm 校正，最小调整值为 0.06959，均不通过。检验族为本轮分析口径，未覆盖此前筛选策略的全部试验，也未事前注册。历史区间已反复使用，F 部分序列仍为修订值。

## 逐年固定规则重放

每年独立重启，保留指标预热，非重新拟合或新样本外。2024 从 1 月 18 日起，2026 截止 12 月 12 日前。与连续持仓切年的收益不同。无参数拟合，因此未做滚动寻优。

|年|V22 %|F %|A %|
|---|---:|---:|---:|
|2021|-5.04|7.59|-0.86|
|2022|-12.82|0.00|0.00|
|2023|70.09|34.25|70.09|
|2024|87.17|92.79|102.00|
|2025|-5.55|-0.47|-3.74|
|2026|-3.88|12.27|8.84|

2023 年 F 落后 V22，A 与 V22 持平。2025 两个过滤器都亏损，但损失较少。下一步固定规则，按未来周票留档并记录所有 V22 候选信号的放行分歧与成交，避免继续用同一历史挑选参数。

## 复算

调用 study(bars,hex,signals)，bars 按 UTC 升序，hex 来自 5.14B，signals 来自 5.12。为加速模拟，预计算每次潜在入场的独立出场、净值高低点及回撤，按持仓互斥规则拼接。区间键须包含起止日期，避免 2024 部分年度与近期共用起点。随机种子固定，按下列顺序运行。

~~~js
function study(bars,hex,signals){
let seed=20261217
function rand(n){seed=(Math.imul(1664525,seed)+1013904223)>>>0;return Math.floor(seed*n/4294967296)}
const shuffle=a=>{a=a.slice();for(let i=a.length-1;i;i--){let j=rand(i+1);[a[i],a[j]]=[a[j],a[i]]}return a}
const weekly=t=>Math.floor((t-29*86400-Date.parse("2020-09-04T16:00Z")/1000)/604800)
const buy=1.00075*1.0005,sell=.99925*.9995
function period(start,end,full){
const s=Date.parse(start)/1000,e=Date.parse(end)/1000,a=bars.filter(x=>x.time>=s-240*14400&&x.time<e)
if(a[240].time!==s||a.at(-1).time+14400!==e)throw Error("bounds")
const {atr,lo,entries}=signals(a),base=weekly(s),n=weekly(e-28800)-base+1
const events=[]
for(let i of entries){
 if(i<=240)continue
 let p=a[i].open,stop=p*1.0005-2*atr[i-1],j=i,peak=1,low=1,dd=0
 const mark=x=>{peak=Math.max(peak,x);low=Math.min(low,x);dd=Math.min(dd,x/peak-1)}
 while(j<a.length){mark(.01+.99*a[j].close/(p*buy));j++;if(lo[j-1]||a[j-1].close<=stop)break}
 const net=.01+.99*(j<a.length?a[j].open:a.at(-1).close)*sell/(p*buy)
 mark(net);events.push({i,j,peak,low,dd,net,k:weekly(a[i-1].time)-base})
}
function sim(g){
 let u=1,peak=1,d=0,tr=0,last=0
 for(let x of events)if(x.i>last&&g[x.k]){
 d=Math.min(d,x.dd,u*x.low/peak-1);peak=Math.max(peak,u*x.peak);u*=x.net;last=x.j;tr++
 }
 return {r:100*(u-1),d:d*100,tr}
}
let result={V:sim(Array(n).fill(1))}
for(let mode of ['F','A']){
 const g=Array.from({length:n},(_,i)=>{
 if(!hex[base+i])throw Error('week')
 let v=parseInt(hex[base+i],16)
 return Number(mode==='A'?(v&6)>0:v.toString(2).split('1').length>=3)})
 let real=sim(g),obj={real,inv:sim(g.map(v=>1-v)),n}
 result[mode]=obj
 if(!full)continue
 const runs=[[],[]]
 for(let i=0;i<n;){let j=i+1;while(j<n&&g[j]===g[i])j++;runs[g[i]].push(j-i);i=j}
 function placebo(){
 let off=shuffle(runs[0]),on=shuffle(runs[1]),arr=[],state=g[0]
 while(arr.length<n){let len=(state?on:off).pop();for(let i=0;i<len;i++)arr.push(state);state=1-state}
 return arr
 }
 function cmp(rows,c){
 const count=fn=>rows.filter(fn).length
 const rs=rows.map(x=>x.r).sort((a,b)=>a-b)
 return {N:rows.length,p:(count(x=>x.r>=real.r-1e-8)+c)/(rows.length+c),median:rs[Math.floor(rs.length/2)],joint:count(x=>x.r>=real.r-1e-8&&x.d>=real.d-1e-8)/rows.length}
 }
 let shifted=g.map((_,i)=>sim(g.slice(i).concat(g.slice(0,i))))
 obj.shift=cmp(shifted,0)
 obj.near=[-4,-2,-1,1,2,4].map(k=>shifted[(n+k)%n].r)
 for(let kind of ['runs','iid']){
 let rows=[],tries=0
 while(rows.length<10000&&tries++<5000000){
 let y=sim(kind==='runs'?placebo():shuffle(g))
 if(y.tr===real.tr)rows.push(y)
 }
 obj[kind]={...cmp(rows,1),tries}
 }
}
return result
}
let periods=[['2020-11-01','2024-01-01'],['2024-01-18','2026-12-12']].map(d=>period(...d,true))
let years=[2021,2022,2023,2024,2025,2026].map(y=>period(y===2024?'2024-01-18':y+'-01-01',y===2026?'2026-12-12':(y+1)+'-01-01',false))
return {periods,years}
}
~~~
