# SharkQuant Phase 4.2 | 突破与退出归因
2026-12-14 · 历史模拟 · 不设回撤淘汰线

V0 在三组主要样本中均超过相同退出的随机入场中位数，但尾比例为 11.73%–19.14%。保留为研究基准。固定持有一天在两段 BTC 中值得进一步检验，ETH 未重复。14 天方案的原区间高收益没有跨期重现。下一轮冻结 1 天、V0 和仅通道退出，在更多标的及未观察区间验证，避免按最高收益选参。

## 方法
SharkQuant get_klines，Crypto，Binance 现货 4h UTC。BTC/USDT 2020–2023 为 8766 根，BTC/USDT 与 ETH/USDT 原区间各 6360 根，均连续。仅 BTC 原区间按任务 已隐去 核对，86 次成交时点完全一致。其他均为独立模拟。BTC 后段保留历史指标，空仓开始，与原区间重叠。早期数据为回溯验证。不同资产可能相关，未外部核验行情。

突破此前 55 根最高价，次根开盘投入 99%，单边手续费 0.075%、滑点 0.05%，现金零息。V0 收盘跌破前 20 根最低价或触及入场均价减信号 ATR14 的 2 倍，下一开盘清仓。Channel 仅通道退出，ATR 仅固定止损，数字为固定持有根数（6/18/42/84 对应 1/3/7/14 天），无其他退出。退出后允许后续信号重新入场，故消融反映整套规则变化。动态退出末端按最后收盘清仓，固定持有只允许完整交易。回撤按持仓收盘和退出净值估算，未覆盖盘中极值。持仓占比按可交易时间计。与 4.1 相比，末端清仓、ATR 初始化及随机数取法统一调整，模拟频率略有变化。

每组随机 10000 次。固定持有组随机抽取不重叠的入场组合，完全匹配笔数及持有时长。V0 和 Channel 在空仓时按交易笔数除以空仓根数的概率随机入场，使用各自退出，未强制匹配敞口。尾比例为达到或超过实测净收益的模拟比例，未校正多重检验，不能解释成 Alpha 为零的概率。下表除笔数和规则外均为百分数。

## BTC 2024-01-18 至 2026-12-12

|规则|笔数|累计净收益|最大回撤|持仓占比|随机中位数|尾比例|
|---|---:|---:|---:|---:|---:|---:|
|V0|43|73.72|-28.1|31|23.95|14.56|
|Channel|39|71.78|-25.46|33.79|25.88|16.38|
|ATR|1|11.95|-66.07|99.9|—|—|
|6|98|17.57|-18.99|9.33|-20.24|4.28|
|18|72|9.88|-31.93|20.56|-14.15|22.21|
|42|52|66.74|-24.75|34.64|-8.56|5.6|
|84|37|109.13|-23.6|49.3|-1.98|2.68|

## BTC 2025-01-01 至 2026-12-12

|规则|笔数|累计净收益|最大回撤|持仓占比|随机中位数|尾比例|
|---|---:|---:|---:|---:|---:|---:|
|V0|28|-3.4|-26.01|26.56|-16.89|23.51|
|Channel|25|-0.02|-24.05|28.79|-15.49|20.93|
|ATR|9|-31.06|-47.92|74.29|—|—|
|6|57|-0.37|-16.93|8.02|-17.22|13.27|
|18|43|-20|-27.94|18.14|-20.23|49.45|
|42|31|5.53|-24.75|30.52|-25.06|10.85|
|84|24|1.77|-23.6|47.26|-31.25|9.53|

## BTC 2020-01-01 至 2023-12-31

|规则|笔数|累计净收益|最大回撤|持仓占比|随机中位数|尾比例|
|---|---:|---:|---:|---:|---:|---:|
|V0|55|286.04|-43.25|32.78|98.99|11.73|
|Channel|53|283.2|-49.5|36.85|102|12.87|
|ATR|3|400.49|-76.94|96.83|—|—|
|6|139|82.8|-25.98|9.58|-16.41|1.84|
|18|104|23.05|-44.45|21.49|9.37|41.18|
|42|75|179.11|-47.2|36.17|50.9|17.64|
|84|59|101.61|-62.14|56.9|119.37|54.85|

## ETH 2024-01-18 至 2026-12-12

|规则|笔数|累计净收益|最大回撤|持仓占比|随机中位数|尾比例|
|---|---:|---:|---:|---:|---:|---:|
|V0|41|51.61|-47.81|27.7|5.01|19.14|
|Channel|36|43.49|-45.74|31.36|2.03|21.16|
|ATR|9|-41.56|-70.07|81.47|—|—|
|6|91|-1.9|-24.73|8.66|-22.83|22.07|
|18|64|-7.72|-45.7|18.27|-21.22|36.05|
|42|46|33.48|-40.19|30.65|-21.82|15.14|
|84|36|-39.46|-62.57|47.97|-25.97|64.44|

## 复算 JavaScript
输入按时间升序的 OHLC 数组，后段 off=2094，其余默认。check 保持 false。第一函数输出全部策略与固定期随机结果，第二函数输出动态退出随机结果。
```js
const fixedTest=(a,off=56,check=false)=>{
let n=a.length,o=a.map(x=>x.open),f=[],en=[],lo=[],tr=a.map((x,j)=>Math.max(x.high-x.low,Math.abs(x.high-a[j-1]?.close),Math.abs(x.low-a[j-1]?.close))),seed=20261214,R=()=>((seed=Math.imul(1664525,seed)+1013904223>>>0)/4294967296);
o.push(a.at(-1).close)
for(let j=55;j<n;j++){
let v=tr[Math.max(1,j-118)];for(let k=Math.max(1,j-118)+1;k<=j;k++)v=(13*v+tr[k])/14;f[j]=v
en[j]=a[j].close>Math.max(...a.slice(j-55,j).map(x=>x.high));lo[j]=a[j].close<Math.min(...a.slice(j-20,j).map(x=>x.low))}
let out=[],factor=.9995*.99925/1.0005/1.00075,ret=(j,k)=>.01+.99*factor*o[k]/o[j]
for(let h of ['V0','Channel','ATR',6,18,42,84]){
let t=[],u=1,b=0,peak=1,dd=0,stops=0,mark=x=>{peak=Math.max(peak,x);dd=Math.min(dd,x/peak-1)}
for(let j=off;j<n;j++){
if(!en[j-1]||typeof h=='number'&&j+h>n)continue
let k=j,stop=o[j]*1.0005-2*f[j-1]
while(k<n){let x=a[k].close;mark(u*(.01+.99*x/o[j]/1.0005/1.00075));k++
if(typeof h=='number'?k-j==h:(h!='ATR'&&lo[k-1])||(h!='Channel'&&x<=stop)){if(h=='V0'&&!lo[k-1])stops++;break}}
u*=ret(j,k);mark(u);b+=k-j;t.push(j,k);j=k}
if(check&&h=='V0'){let e=load('e0').map(([x])=>(x-a[0].time)/14400);text([t.length,e.length,t.filter((v,i)=>v!=e[i]).length,stops])}
let row=[h,t.length/2,u-1,dd,b/(n-off)]
if(typeof h=='number'){
let m=t.length/2,d=[],size=n-off+1-m*h
for(let l=0;l<10000;l++){let s=new Set(),w=1;while(s.size<m)s.add(Math.floor(R()*size));let j=0;for(let x of [...s].sort((a,b)=>a-b)){let k=off+x+h*j++;w*=ret(k,k+h)}d.push(w-1)}
row.push(d.sort((a,b)=>a-b)[5000],d.filter(x=>x>=u-1).length/10000)}
out.push(row.map((x,i)=>i<2?x:+(100*x).toFixed(2)))}
return out}
const dynamicTest=(a,off=56,check=false)=>{
let n=a.length,o=a.map(x=>x.open),f=[],en=[],lo=[],tr=a.map((x,j)=>Math.max(x.high-x.low,Math.abs(x.high-a[j-1]?.close),Math.abs(x.low-a[j-1]?.close))),seed=20261214,R=()=>((seed=Math.imul(1664525,seed)+1013904223>>>0)/4294967296);
o.push(a.at(-1).close)
for(let j=55;j<n;j++){
let v=tr[Math.max(1,j-118)];for(let k=Math.max(1,j-118)+1;k<=j;k++)v=(13*v+tr[k])/14;f[j]=v
en[j]=a[j].close>Math.max(...a.slice(j-55,j).map(x=>x.high));lo[j]=a[j].close<Math.min(...a.slice(j-20,j).map(x=>x.low))}
let out=[],factor=.9995*.99925/1.0005/1.00075,ret=(j,k)=>.01+.99*factor*o[k]/o[j]
for(let h of ['V0','Channel']){
let t=[],u=1,b=0,peak=1,dd=0,stops=0,mark=x=>{peak=Math.max(peak,x);dd=Math.min(dd,x/peak-1)}
for(let j=off;j<n;j++){
if(!en[j-1]||typeof h=='number'&&j+h>n)continue
let k=j,stop=o[j]*1.0005-2*f[j-1]
while(k<n){let x=a[k].close;mark(u*(.01+.99*x/o[j]/1.0005/1.00075));k++
if(typeof h=='number'?k-j==h:(h!='ATR'&&lo[k-1])||(h!='Channel'&&x<=stop)){if(h=='V0'&&!lo[k-1])stops++;break}}
u*=ret(j,k);mark(u);b+=k-j;t.push(j,k);j=k}
if(check&&h=='V0'){let e=load('e0').map(([x])=>(x-a[0].time)/14400);text([t.length,e.length,t.filter((v,i)=>v!=e[i]).length,stops])}
let row=[h,t.length/2,u-1,dd,b/(n-off)]
if(typeof h=='number'){
let m=t.length/2,d=[],size=n-off+1-m*h
for(let l=0;l<10000;l++){let s=new Set(),w=1;while(s.size<m)s.add(Math.floor(R()*size));let j=0;for(let x of [...s].sort((a,b)=>a-b)){let k=off+x+h*j++;w*=ret(k,k+h)}d.push(w-1)}
row.push(d.sort((a,b)=>a-b)[5000],d.filter(x=>x>=u-1).length/10000)}
let q=t.length/2/(n-off-b),d=[],ex=[]
for(let j=off;j<n;j++){let k=j;while(k<n&&!lo[k]&&(h=='Channel'||a[k].close>o[j]*1.0005-2*f[j-1]))k++;ex[j]=Math.min(k+1,n)}
for(let l=0;l<10000;l++){let w=1;for(let j=off;j<n;){j+=Math.floor(Math.log(1-R())/Math.log(1-q));if(j>=n)break;w*=ret(j,ex[j]);j=ex[j]+1}d.push(w-1)}
row.push(d.sort((a,b)=>a-b)[5000],d.filter(x=>x>=u-1).length/10000)
out.push(row.map((x,i)=>i<2?x:+(100*x).toFixed(2)))}
return out}
```