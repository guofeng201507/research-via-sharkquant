# Phase 5.1 | 现货超跌后买入能否补充趋势策略？

2026-12-15 · SharkQuant 历史模拟

**结论**　暂不纳入组合。M3 在 ETH、XRP 盈利，在 BTC 的两段历史都因交易成本转亏。75% V22 + 25% M3 在 150 个滚动窗口中有 76 次同时跑赢两项被动基准并降低回撤，现金对照有 77 次。次数接近，不能据此推断现金显著更好。原 127 个窗口的 V22 双胜次数仍为 67。

## 研究设计

用 SharkQuant MCP get_klines 返回的 Binance USDT 现货 4h OHLCV 独立计算，共 40,566 根，时间戳连续。早期 BTC 为 UTC 2020-01-01 至 2023-12-31，其余五组为 2024-01-18 至 2026-12-12。XRP 为本轮新增历史市场。未独立验证交易所行情。V22 及基准沿用 [Phase 4.5](sharkquant_phase4_5.md)。前五组 V22 收益与回撤复现至小数点后两位。

- M1 当前收盘 RSI14 < 30，涨跌分别从零开始按 1/14 递推。
- M2 收盘价低于前 20 根收盘均值减两个总体标准差。
- M3 收盘价较上根收盘下跌超过上一根 ATR14 的两倍。
- 空仓时满足条件即触发，无需等待反穿。第 56 根起判断，次根开盘投入 99%，6 根后开盘清仓，无止损，不叠仓。仅统计完整持有期，末端若恰好到期则按末根收盘。单边费用 7.5 bp、滑点 5 bp，现金零息。按 4h 收盘估算回撤，未覆盖盘中极值。
- 组合初始 75% V22 和 25% 另一策略或现金，独立复利，不再平衡。V22 采用放量、ATR 扩张的 55 根突破及通道或固定 ATR 退出。被动组本金期初全部到位，首根开盘一次买入或分月等额买入，期末卖出。

## 累计净收益 / 最大回撤（%）

|策略|BTC 2020–23|BTC 2024–26|ETH|SOL|BNB|XRP|
|---|---|---|---|---|---|---|
|买入持有|486.20 / -77.03|11.06 / -66.30|-42.52 / -73.34|-44.22 / -81.08|45.02 / -69.22|36.42 / -80.31|
|月定投|112.93 / -66.28|-35.90 / -60.04|-43.41 / -64.76|-53.90 / -68.06|-26.28 / -63.08|-24.94 / -75.84|
|V22|421.91 / -42.42|91.31 / -22.71|71.71 / -44.30|9.87 / -51.21|2.65 / -35.54|136.91 / -52.53|
|M1 RSI|-34.24 / -54.95|-46.21 / -51.89|-47.96 / -50.14|5.61 / -24.37|-19.48 / -36.48|16.58 / -29.50|
|M2 Z-score|-60.01 / -65.75|-50.18 / -53.35|-63.93 / -67.38|-32.33 / -62.17|-59.55 / -66.54|3.86 / -41.39|
|M3 急跌|-12.52 / -27.55|-10.12 / -26.57|18.46 / -24.08|-17.22 / -30.27|-10.75 / -30.82|50.96 / -24.50|
|V22 + M1|307.88 / -36.79|56.93 / -22.07|41.79 / -44.20|8.81 / -43.77|-2.88 / -30.29|106.83 / -46.05|
|V22 + M2|301.43 / -41.11|55.94 / -23.50|37.80 / -44.90|-0.68 / -45.40|-12.90 / -34.62|103.65 / -47.11|
|V22 + M3|313.31 / -39.39|65.95 / -18.67|58.40 / -41.14|3.10 / -45.81|-0.70 / -32.25|115.43 / -44.14|
|V22 + 现金|316.44 / -38.96|68.48 / -19.78|53.78 / -39.97|7.41 / -42.16|1.99 / -28.69|102.69 / -48.70|

## 滚动一年

每月从空仓起步，沿用历史指标。每段从第二个自然月起，需能观察第 13 个月首根。早期 35 个窗口，其余每组各 23 个。双胜要求收益严格高于两个基准且最大回撤严格小于两者。对 V22 及现金组合的比较要求收益更高且回撤不更深。窗口重叠、币种相关，频率不等于未来胜率。

|策略|双胜 / 150|优于 V22|优于现金组合|
|---|---:|---:|---:|
|V22|76|—|0|
|M1 RSI|56|29|21|
|M2 Z-score|28|9|5|
|M3 急跌|65|51|46|
|V22 + M1|72|37|48|
|V22 + M2|63|17|18|
|V22 + M3|76|52|59|
|V22 + 现金|77|56|—|

## 成本与随机对照

收益单位为 %。相关系数取与 V22 的 UTC 日简单收益。固定交易次数和间隔，把全部持有期沿开盘到开盘收益环平移，尾比例为不低于原净收益的偏移占比。含原路径，未匹配市场状态。最小尾比例为 XRP M3 的 2.97%，18 项 Holm 校正后为 53.49%，没有通过 5% 门槛。循环边界及非平稳性限制统计解释。

|样本|信号|笔数|零成本|净收益|双倍成本|相关系数|尾比例 %|
|---|---|---:|---:|---:|---:|---:|---:|
|BTC 2020–23|M1|120|-11.51|-34.24|-51.14|-0.074|76.88|
|BTC 2020–23|M2|245|-26.66|-60.01|-78.19|0.126|88.69|
|BTC 2020–23|M3|71|4.29|-12.52|-26.62|0.028|57.42|
|BTC 2024–26|M1|80|-34.44|-46.21|-55.88|0.006|97.99|
|BTC 2024–26|M2|189|-20.46|-50.18|-68.79|0.052|79.17|
|BTC 2024–26|M3|66|5.83|-10.12|-23.67|-0.008|40.09|
|ETH|M1|91|-34.82|-47.96|-58.45|0.015|89.65|
|ETH|M2|179|-43.82|-63.93|-76.84|0.047|88.36|
|ETH|M3|64|38.79|18.46|1.10|0.050|8.30|
|SOL|M1|86|30.66|5.61|-14.64|-0.002|19.84|
|SOL|M2|199|10.74|-32.33|-58.65|0.009|35.13|
|SOL|M3|40|-8.60|-17.22|-25.02|-0.037|61.65|
|BNB|M1|73|-3.53|-19.48|-32.79|-0.019|61.56|
|BNB|M2|168|-38.70|-59.55|-73.31|0.035|94.84|
|BNB|M3|54|2.01|-10.75|-21.92|0.004|49.98|
|XRP|M1|84|43.53|16.58|-5.30|-0.001|18.07|
|XRP|M2|197|69.12|3.86|-36.22|0.016|19.12|
|XRP|M3|44|68.33|50.96|35.38|0.004|2.97|

## 复算

传入按时间升序、区间完整的单币种 4h 数组，字段为 time（秒）、open、high、low、close、volume。m 按首张表顺序返回收益与回撤，counts 依次为窗口总数、双胜数、优于 V22 数、优于现金组合数。extra 按 M1–M3 返回交易数、零成本收益、双倍成本收益、相关系数、尾比例（小数）。

```js
const phase51 = (a)=>{
const n=a.length, mean=x=>x.reduce((s,v)=>s+v,0)/x.length
const o=a.map(x=>x.open).concat(a[n-1].close), month=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
let tr=[],atr=[],signals=[[],[],[],[]],lo=[],gain=0,loss=0
for(let j=1;j<n;j++){
 const x=a[j],p=a[j-1].close,d=x.close-p
 gain=(gain*13+Math.max(d,0))/14;loss=(loss*13+Math.max(-d,0))/14
 tr[j]=Math.max(x.high-x.low,Math.abs(x.high-p),Math.abs(x.low-p))
 let m=Math.max(1,j-118),v=tr[m];for(let k=m+1;k<=j;k++)v=(13*v+tr[k])/14
 atr[j]=v
 if(j<55)continue
 const b=a.slice(j-20,j),mu=mean(b.map(y=>y.close)),sd=Math.sqrt(mean(b.map(y=>(y.close-mu)**2)))
 lo[j]=x.close<Math.min(...b.map(y=>y.low))
 const tests=[x.close>Math.max(...a.slice(j-55,j).map(y=>y.high))&&x.volume>1.5*mean(b.map(y=>y.volume))&&v>mean(atr.slice(j-20,j)),gain<.3*(gain+loss),x.close<mu-2*sd,d< -2*atr[j-1]]
 tests.forEach((test,k)=>{if(test)signals[k].push(j+1)})
}
function run(id,L,N,c=1){
 const A=(1+.0005*c)*(1+.00075*c),F=(1-.0005*c)*(1-.00075*c)/A
 let eq=[],u=1,t=[],end=L-1
 if(id<0){
  let cash=1,q=0,m=id==-1?1:new Set(month.slice(L,N)).size
  for(let j=L;j<N;j++){
   if(j==L||m>1&&month[j]!=month[j-1]){q+=1/m/A/o[j];cash-=1/m}
   eq.push(cash+q*a[j].close*(j==N-1?F*A:1))
  }
 }else{
 for(let i of signals[id]){
  if(i<=end||i>=N)continue
  let k=i
  if(id){k=i+6;if(k>N)break}
  else while(k<N){let price=a[k].close;k++;if(lo[k-1]||price<=o[i]*(1+.0005*c)-2*atr[i-1])break}
  while(eq.length<i-L)eq.push(u)
  for(let j=i;j<k;j++)eq.push(u*(.01+.99*a[j].close/A/o[i]))
  u*=.01+.99*F*o[k]/o[i];end=k;t.push(i)
 }
 while(eq.length<N-L)eq.push(u)
 eq[eq.length-1]=u
 }
 return {eq,t}
}
function metrics(eq){let p=1,d=0;for(let x of eq){p=Math.max(p,x);d=Math.min(d,x/p-1)}return [100*(eq.at(-1)-1),100*d]}
function windowStats(L,N){
 const base=[-1,-2,0,1,2,3].map(id=>run(id,L,N))
 let curves=base.map(z=>z.eq)
 for(let i=3;i<=5;i++)curves.push(curves[2].map((x,j)=>.75*x+.25*curves[i][j]))
 curves.push(curves[2].map(x=>.75*x+.25))
 return {m:curves.map(metrics),base}
}
let {m,base}=windowStats(0,n),months=month.map((x,i)=>x!=month[i-1]?i:-1).filter(i=>i>=0),counts=m.map(()=>[0,0,0,0])
for(let i=1;i+12<months.length;i++){
 let z=windowStats(months[i],months[i+12]).m
 z.forEach(([r,d],j)=>{let b=counts[j];b[0]++;b[1]+=+(r>Math.max(z[0][0],z[1][0])&&d>Math.max(z[0][1],z[1][1]));b[2]+=+(r>z[2][0]&&d>=z[2][1]-1e-10);b[3]+=+(r>z[9][0]&&d>=z[9][1]-1e-10)})
}
function daily(eq){return eq.filter((x,i)=>i%6==5).map((x,i,b)=>x/(b[i-1]||1)-1)}
function cor(x,y){let u=mean(x),v=mean(y);return mean(x.map((z,i)=>(z-u)*(y[i]-v)))/Math.sqrt(mean(x.map(z=>(z-u)**2))*mean(y.map(z=>(z-v)**2)))}
let extra=[]
for(let id=1;id<=3;id++){
 let {t,eq}=base[id+2],F=.9995*.99925/1.0005/1.00075
 let paths=Array.from({length:n},(_,j)=>Math.log(.01+.99*F*(j+6<=n?o[j+6]/o[j]:o[n]/o[j]*o[j+6-n]/o[0])))
 let dist=Array.from({length:n},(_,s)=>t.reduce((z,i)=>z+paths[(i+s)%n],0))
 extra.push([t.length,metrics(run(id,0,n,0).eq)[0],metrics(run(id,0,n,2).eq)[0],cor(daily(base[2].eq),daily(eq)),dist.filter(x=>x>=dist[0]-1e-10).length/n])
}
return {m,counts,extra}
}
```
