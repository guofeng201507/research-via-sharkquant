# SharkQuant Phase 4.1 | BTC 突破信号归因
2026-12-14 · 研究记录 · 不设回撤淘汰线

## 决策
保留 V0 为对照。现有数据尚不能把收益归因到 55 根突破入场。下一轮固定入场后替换退出机制，并在独立市场复核。未做前向验证或交易。

## 随机入场
BTC/USDT Binance 4h，UTC 2024-01-18 至 2026-12-12。6360 根连续 K 线。V0 的 86 次成交时点全部由独立实现复现。99% 资金，单边佣金 7.5 bp、滑点 5 bp。前 55 根预热，突破前 55 根高点后次根开盘买入，收盘跌破前 20 根低点或入场成交价减 2 倍信号时 ATR14 后次根开盘退出。随机组只替换入场，空仓时按固定概率触发，概率为实际交易数除以可用空仓根数。末尾未平仓按最后开盘价强平，可能比持有至收盘略有差异。每段 10000 次，种子 20261214。

|区间|V0 净收益|随机中位数|达到 V0|交易数与持仓时间均在实际 ±20% 内的路径数|匹配中位数|匹配后达到 V0|
|---|---:|---:|---:|---:|---:|---:|
|全段|73.72%|24.58%|14.80%|5002|43.34%|24.43%|
|2025 起|−3.40%|−16.57%|23.84%|3929|−7.51%|40.34%|

后段保留原有指标预热。匹配使用事后持仓时长，可能偏向长趋势，属敏感性分析。比例是历史条件下的模拟频率，不能解释为真实 Alpha 存在概率。

## 整体择时与成本
保持交易次序、时长和间隔，沿开盘到开盘的对数收益序列循环平移所有可能偏移，最后一根用收盘。尾比例含原路径，未校正多重比较。固定成交时点重算成本，未模拟成本反馈改变止损。下列收益和尾比例均为百分数。

|版本|交易数|原收益|平移中位数|平移达到原收益|双倍成本|三倍成本|
|---|---:|---:|---:|---:|---:|---:|
|V0|43|73.72|-7.56|3.57|56.18|40.41|
|V1|43|22.76|-0.32|2.88|18.83|15.03|
|V3|59|65.95|-11.20|4.76|43.40|23.92|
|V4|36|35.58|-7.22|13.85|24.02|13.45|
|V6|33|68.25|-6.53|4.25|55.05|42.89|
|V7|55|40.86|-11.35|7.99|22.93|7.28|
|V10|33|21.09|-0.51|3.60|18.09|15.18|
|V9|40|16.63|-16.49|17.11|5.63|-4.32|
|V5|41|-0.68|-16.16|31.38|-10.26|-18.92|

V5、V9 从 2024-05-12 开始，仅彼此比较。V2 动态仓位原收益 26.99%，43 笔，暂不套用固定比例平移。V8 为年度切片。V0 在 2025 起平移尾比例 18.26%。序列可能非平稳，循环边界为人工拼接。历史窗口已参与筛选，平移结果仅用于探索。ADX 缩短持仓，无法据此确认增量收益。全部结果来自平台历史数据，未外部验证行情。

## 复算函数
JavaScript。load('ohl') 返回 6360 根按时间升序的 OHLC，load('e'+i) 返回对应版本按成交顺序的 [UTC秒,参考价] 数组。前者来自 get_klines，后者来自 get_job executions。随机函数传 0 或 2094，平移函数传版本号和可选起点索引。平移返回版本、笔数、收益、中位数、尾比例、两倍及三倍成本收益、持仓时间占比。

```js
const randomEntry = (off=0)=>{
let a=load('ohl'),n=a.length,o=a.map(x=>x.open),e=load('e0').map(([t])=>(t-a[0].time)/14400),atr=0,lo=[],ex=[],f=[],en=[],seed=20261214,R=()=>((seed=Math.imul(seed,1664525)+1013904223>>>0)+.5)/4294967296;
for(let j=0;j<n;j++){let x=a[j],c=a[j-1]?.close||x.open;atr+=(Math.max(x.high,c)-Math.min(x.low,c)-atr)/Math.min(14,j+1);lo.push(x.close<Math.min(...a.slice(Math.max(0,j-20),j).map(z=>z.low)));en.push(x.close>Math.max(...a.slice(Math.max(0,j-55),j).map(z=>z.high)));f.push(atr)}
for(let j=56;j<n;j++){let k=j;while(k<n-1&&!lo[k]&&a[k].close>=o[j]*1.0005-2*f[j-1])k++;ex[j]=Math.min(k+1,n-1)}
let actual=[];for(let j=56;j<n-1;j++)if(en[j-1]){actual.push(j,ex[j]);j=ex[j]}
let t=e.filter(x=>x>=off),h=t.reduce((s,x,j)=>s+(j%2?x:-x),0),b=Math.max(56,off),q=t.length/2/(n-b-h),ret=(j,k)=>.01+.99*o[k]/o[j]*.9995*.99925/1.0005/1.00075,base=t.reduce((s,x,j)=>j%2?s*ret(t[j-1],x):s,1)-1,d=[],all=[];
for(let l=0;l<10000;l++){let u=1,m=0,g=0;for(let j=b;j<n-1;){j+=Math.floor(Math.log(R())/Math.log(1-q));if(j>=n-1)break;let k=ex[j];u*=ret(j,k);m++;g+=k-j;j=k+1}all.push(u-1);if(Math.abs(m-t.length/2)<=.2*t.length/2&&Math.abs(g-h)<=.2*h)d.push(u-1)}
return [actual.length,actual.filter((x,j)=>x!=e[j]).length,base,...[all,d].map(v=>[v.length,v.sort((a,b)=>a-b)[v.length>>1],v.filter(x=>x>=base).length/v.length])]}
const shift = (i,start=0)=>{
let a=load('ohl'),e=load('e'+i),off=start||([5,9].includes(+i)?690:0),p=a.slice(off).map(x=>Math.log(x.open));p.push(Math.log(a.at(-1).close));let n=p.length-1,r=p[n]-p[0];p=p.concat(p.slice(1).map(x=>x+r));let t=e.map(([x])=>(x-a[0].time)/14400-off),pairs=[];for(let j=0;j<t.length;j+=2)if(t[j]>=0)pairs.push([t[j],t[j+1]]);
let run=(k,c=1,w=[1,10].includes(+i)?.3:.99)=>pairs.reduce((s,[x,y])=>s*(1-w+w*Math.exp(p[y+k]-p[x+k])*(1-.0005*c)*(1-.00075*c)/((1+.0005*c)*(1+.00075*c))),1)-1;
let v=run(0),dist=Array.from({length:n},(_,k)=>run(k)).sort((x,y)=>x-y);return [i,pairs.length,v,dist[Math.floor(n/2)],dist.filter(x=>x>=v-1e-10).length/n,run(0,2),run(0,3),pairs.reduce((s,[x,y])=>s+y-x,0)/n].map(x=>+Number(x).toFixed(5))}
```
