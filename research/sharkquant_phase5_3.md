# Phase 5.3 | BTC 宏观过滤和动态仓位的稳健性

2026-12-15 · [上轮研究](sharkquant_phase5_2.md)

**F26-4 保留为收益候选，G26-4 保留为控制回撤候选。四周延迟的优势对样本和大额盈利交易敏感。** 近期 G 的最大回撤为 −9.90%，双倍成本为 −10.60%，早期为 −34.91%。不宜把近期回撤当作风险上限。

V 为 V22 原版，F 为评分至少 0.5 才允许 V22 入场，G 为原版 99% 入场权重乘评分。均使用 26 周综合分。固定版使用额外 4 周延迟，持仓中不调权。投票信号时间满 24 小时后才可用，再施加周延迟，按突破信号 K 线开盘时点查找。BTC/USDT 现货，UTC 4h，2020-01-01 至 2023-12-31 与 2024-01-18 至 2026-12-12 分别重启。SharkQuant Binance 行情共 15,126 根纳入分析。沿用上轮综合票，补齐 2019-09-06 起的 8 周，重叠 9 周一致。宏观修订偏差仍可能存在。三策略均复现上轮累计收益及回撤到小数点后两位。

## 交易集中度及成本

数值为百分比，配对列为累计净收益 / 最大回撤。单边手续费 7.5 bp、滑点 5 bp，双倍成本同时翻倍并重算止损。去 1、3、5 为按净复利因子移除各自最大盈利交易后剩余累计收益，保持其他成交不变。近期 F 与 G 移除三笔后接近持平，移除五笔后均亏损。回撤按 4h 收盘和退出成交估计。

|样本|策略|收益 / 回撤|笔数|平均敞口|去1|去3|去5|双倍成本收益 / 回撤|
|---|---|---|---|---|---|---|---|---|
|2020–23|V|421.91 / -42.42|40|27.53|235.25|66.77|8.72|372.71 / -43.27|
|2020–23|F|445.99 / -42.42|28|22.99|250.71|74.47|13.74|409.42 / -43.27|
|2020–23|G|218.56 / -34.91|30|16.73|104.62|39.85|7.55|203.12 / -35.62|
|2024–26|V|91.31 / -22.71|35|23.58|21.35|-13.57|-23.93|67.32 / -26.99|
|2024–26|F|121.47 / -15.27|21|17.15|40.48|0.06|-11.94|100.53 / -17.34|
|2024–26|G|102.78 / -9.90|33|14.66|28.62|2.13|-7.27|90.14 / -10.60|

## 延迟扫描

近期 F 在 3、4 周表现接近，早期 3 周收益明显降低。13 个延迟中，只有 4 周的 F 在两个区间的累计收益均超过原版。G 近期只有 4 周的收益超过原版。扫描仅作敏感性分析。

|延迟周|早期 F|早期 G|近期 F|近期 G|
|---|---|---|---|---|
|0|490.84 / -42.42|281.94 / -35.39|57.10 / -17.59|70.09 / -12.00|
|1|393.16 / -42.42|243.07 / -34.42|67.28 / -26.16|76.47 / -11.77|
|2|364.89 / -42.42|244.42 / -36.40|106.16 / -20.54|82.61 / -11.47|
|3|297.95 / -42.42|175.24 / -32.08|122.51 / -14.96|88.09 / -9.42|
|4|445.99 / -42.42|218.56 / -34.91|121.47 / -15.27|102.78 / -9.90|
|5|462.83 / -42.42|276.16 / -37.23|82.96 / -20.91|89.60 / -12.11|
|6|352.42 / -42.42|227.12 / -37.90|96.88 / -14.53|54.93 / -10.67|
|7|220.18 / -42.42|148.48 / -39.84|38.61 / -29.44|39.32 / -15.03|
|8|229.89 / -42.42|155.05 / -34.68|62.72 / -23.09|56.12 / -15.99|
|9|300.15 / -42.42|137.03 / -31.72|52.65 / -28.99|30.14 / -15.59|
|10|313.18 / -42.42|189.24 / -36.34|53.75 / -27.13|28.95 / -12.85|
|11|402.68 / -42.42|200.78 / -40.58|101.95 / -12.28|44.32 / -8.32|
|12|332.29 / -42.42|238.70 / -40.58|68.79 / -14.56|25.52 / -11.16|

## 等敞口对照

平均敞口为各 4h 收盘 BTC 市值占当时净值的平均比例，包含空仓。按样本、候选分别事后二分求 V22 固定入场权重。两段收益差均为正，早期两候选的回撤反而更深。差值单位为百分点，回撤改善为正表示更浅。事后匹配只用于归因。

|样本|策略|匹配仓位 %|匹配 V22|候选|收益差|回撤改善|
|---|---|---|---|---|---|---|
|2020–23|F|81.10|306.32 / -37.36|445.99 / -42.42|139.67|-5.06|
|2020–23|G|57.46|183.52 / -29.51|218.56 / -34.91|35.04|-5.40|
|2024–26|F|70.54|63.52 / -16.83|121.47 / -15.27|57.96|1.56|
|2024–26|G|59.77|53.26 / -14.49|102.78 / -9.90|49.52|4.59|

## 配对循环区块重采样

以 UTC 日末净值计算对数收益，每组按相同日期区块重采样 10,000 次，种子 20261215，每次长度与原样本一致。上下界为年化相对财富增长率 100 × [(候选终值 / 对照终值)^(365 / 天数) − 1] 的 2.5% 和 97.5% 分位。胜率列为重采样路径中严格优于对照的比例。回撤为日末口径。重采样未重新生成信号，未调整多重选择，比例不能解释为未来成功概率。

近期相对等敞口对照，两候选三种块长的区间下界均为正。相对原版 V22，两个区间、两候选和三种块长的区间均跨零。

|样本|策略|块长|对照|下界|上界|收益胜 %|回撤胜 %|双胜 %|
|---|---|---|---|---|---|---|---|---|
|2020–23|F|7|原版|-8.69|10.98|60.38|67.76|45.59|
|2020–23|F|7|等敞口|-2.65|18.25|92.57|22.51|22.09|
|2020–23|F|14|原版|-7.29|9.92|61.05|65.25|45.16|
|2020–23|F|14|等敞口|-1.85|17.58|94.43|20.65|20.31|
|2020–23|F|30|原版|-6.51|8.59|62.79|59.98|43.47|
|2020–23|F|30|等敞口|-1.47|17.10|95.29|16.40|16.14|
|2020–23|G|7|原版|-24.09|2.77|5.47|95.54|5.44|
|2020–23|G|7|等敞口|-6.21|13.53|73.41|24.16|21.45|
|2020–23|G|14|原版|-24.72|2.58|5.46|95.70|5.40|
|2020–23|G|14|等敞口|-5.69|13.02|72.86|22.73|19.43|
|2020–23|G|30|原版|-24.95|2.25|5.33|95.67|5.29|
|2020–23|G|30|等敞口|-5.56|13.45|73.13|20.37|17.20|
|2024–26|F|7|原版|-4.83|16.15|84.39|90.33|78.89|
|2024–26|F|7|等敞口|0.79|22.51|98.21|50.80|50.65|
|2024–26|F|14|原版|-4.62|15.80|85.05|91.24|80.36|
|2024–26|F|14|等敞口|0.73|22.47|98.31|54.95|54.79|
|2024–26|F|30|原版|-3.66|14.44|87.38|90.58|81.81|
|2024–26|F|30|等敞口|0.94|22.78|98.44|51.75|51.59|
|2024–26|G|7|原版|-7.76|12.44|66.76|99.91|66.74|
|2024–26|G|7|等敞口|2.78|19.21|99.78|76.46|76.36|
|2024–26|G|14|原版|-7.62|12.30|65.99|99.94|65.98|
|2024–26|G|14|等敞口|2.52|19.98|99.79|84.40|84.24|
|2024–26|G|30|原版|-6.75|11.26|67.17|99.96|67.17|
|2024–26|G|30|等敞口|2.13|21.80|99.75|86.57|86.37|

## 扩展窗口逐年前推

每段首年用于训练，此后用当段所有往年累计收益最高的延迟，平局取最短，测试下一年，年初空仓，沿用历史指标。2026 截至 12 月 12 日。固定四周已参考过这些年份，仅作对照。2026 前推 F 选中 6 周，收益 −6.71%，明显低于固定四周的 +11.15%。策略家族使用过同一段历史，尚无独立未来样本。

|测试年|V22|固定 F|固定 G|F 选周|前推 F|G 选周|前推 G|
|---|---|---|---|---|---|---|---|
|2021|13.03 / -42.37|13.03 / -42.37|2.02 / -37.07|9|13.03 / -42.37|12|-0.06 / -40.53|
|2022|-6.64 / -17.78|4.01 / -8.40|2.01 / -4.47|9|4.01 / -8.40|0|-1.14 / -5.38|
|2023|70.99 / -14.11|60.56 / -11.85|37.17 / -8.96|9|12.28 / -13.85|12|17.98 / -9.55|
|2025|-2.81 / -13.48|1.99 / -13.48|2.20 / -7.66|5|1.99 / -13.48|5|0.62 / -9.63|
|2026|-2.77 / -14.33|11.15 / -9.47|4.49 / -5.25|6|-6.71 / -11.79|4|4.49 / -5.25|

## 复算

用 Phase 5.2 第一段测量代码提取 BTC 周五信号。w 为按周连续排列的 [Unix秒, 26周综合票数除以4] 数组；以下为本次周分值乘 4 后的顺序串，首项 2019-09-06 16:00 UTC，间隔 604800 秒。a 为单区间升序 4h OHLCV 数组，字段 time（秒）、open、high、low、close、volume。调用 research(a,w)。

~~~text
11111223231133334344444343322122222222222233422232344444422433223344444434444332222223334333342222331322232321222322212112000000000000000000000000000000001121000000000013223222343322222443334344323223212222111222111211022332443444433324332212100011111110122221231333322100011112112221111233333223212222332333443333233232222111102223232223333111122122222111112221322223211110001000
~~~

~~~js


const signals = (a)=>{
const n=a.length, mean=x=>x.reduce((s,v)=>s+v,0)/x.length
const o=a.map(x=>x.open).concat(a[n-1].close), month=a.map(x=>new Date(x.time*1000).toISOString().slice(0,7))
let tr=[],atr=[],events=[],shock=-1000,lo=[],gain=0,loss=0
for(let j=1;j<n;j++){
 const x=a[j],p=a[j-1].close,d=x.close-p
 gain=(gain*13+Math.max(d,0))/14;loss=(loss*13+Math.max(-d,0))/14
 tr[j]=Math.max(x.high-x.low,Math.abs(x.high-p),Math.abs(x.low-p))
 let m=Math.max(1,j-118),v=tr[m];for(let k=m+1;k<=j;k++)v=(13*v+tr[k])/14
 atr[j]=v
 if(j>1&&d< -2*atr[j-1])shock=j
 if(j<55)continue
 const b=a.slice(j-20,j),mu=mean(b.map(y=>y.close)),sd=Math.sqrt(mean(b.map(y=>(y.close-mu)**2)))
 lo[j]=x.close<Math.min(...b.map(y=>y.low))
 if(j+1>=n||x.close<=Math.max(...a.slice(j-55,j).map(y=>y.high)))continue
 events.push({i:j+1,v22:x.volume>1.5*mean(b.map(y=>y.volume))&&v>mean(atr.slice(j-20,j)),pass:[gain<.8*(gain+loss),x.close-mu<3*sd,j-shock>42]})
}
if(a.some((x,i)=>i&&x.time-a[i-1].time!==14400||!(x.low>0&&x.high>=Math.max(x.open,x.close)&&x.low<=Math.min(x.open,x.close)&&x.volume>=0)))throw Error('bad bars')
return {atr,lo,entries:new Set(events.filter(e=>e.v22).map(e=>e.i)),month}
}

function bootstrap(series,block){
 const n=series[0].length
 let seed=20261215
 const rand=()=>((seed=Math.imul(1664525,seed)+1013904223>>>0)/4294967296)
 const diffs=[[],[]],better=[0,0],both=[0,0]
 for(let trial=0;trial<10000;trial++){
   const total=[0,0,0],peak=[0,0,0],dd=[0,0,0]
   for(let i=0;i<n;i+=block){
     let start=Math.floor(rand()*n)
     for(let j=0;j<block&&i+j<n;j++){
       const t=(start+j)%n
       for(let k=0;k<3;k++){
         total[k]+=series[k][t]
         peak[k]=Math.max(peak[k],total[k])
         dd[k]=Math.min(dd[k],total[k]-peak[k])
       }
     }
   }
   for(let k=0;k<2;k++){
     const d=total[0]-total[k+1]
     diffs[k].push(100*(Math.exp(d*365/n)-1))
     if(dd[0]>dd[k+1]+1e-10){better[k]++;if(d>0)both[k]++}
   }
 }
 return diffs.map((s,k)=>{
   s.sort((x,y)=>x-y)
   return [s[250],s[9749],s.filter(v=>v>0).length/100,better[k]/100,both[k]/100]
 })
}
function research(a,w){
 const {entries,atr,lo,month}=signals(a)
 const votes=Array.from({length:13},(_,lag)=>{
   let j=-1
   return a.map(b=>{
     const cutoff=b.time-86400-lag*604800
     while(j+1<w.length&&w[j+1][0]<=cutoff)j++
     if(j<0||cutoff-w[j][0]>=604800)throw Error("vote missing")
     return w[j][1]
   })
 })
 function run(type="V",lag=4,cost=1,size=.99,L=0,N=a.length){
   const slip=.0005*cost,fee=.00075*cost,A=(1+slip)*(1+fee),B=(1-slip)*(1-fee)
   let cash=1,qty=0,peak=1,dd=0,exposure=0,stop=0,sell=false,before=1
   const trades=[],daily=[]
   function mark(v){peak=Math.max(peak,v);dd=Math.min(dd,v/peak-1)}
   for(let i=L;i<N;i++){
     const {open,close}=a[i]
     if(sell){
       cash+=qty*open*B
       trades.push(cash/before)
       qty=0
       sell=false
       mark(cash)
     }else if(!qty&&entries.has(i)){
       const score=votes[lag][i-1]
       const weight=type==="V"?1:type==="F"?+(score>=.5):score
       before=cash
       const budget=cash*size*weight
       qty=budget/open/A
       cash-=budget
       stop=open*(1+slip)-2*atr[i-1]
     }
     let nav=cash+qty*close
     mark(nav)
     exposure+=qty*close/nav
     sell=qty>0&&(lo[i]||close<=stop)
     if(i===N-1&&qty){
       nav=cash+qty*close*B
       trades.push(nav/before)
       mark(nav)
     }
     if((i+1)%6===0)daily.push(nav)
   }
   const sorted=trades.slice().sort((x,y)=>y-x)
   return {ret:100*(daily.at(-1)-1),dd:dd*100,exp:exposure*100/(N-L),n:trades.length,
     drop:[1,3,5].map(k=>100*(sorted.slice(k).reduce((u,v)=>u*v,1)-1)),
     daily:daily.map((x,i)=>Math.log(x/(daily[i-1]||1)))}
 }
 const compact=({daily,...r})=>r
 const base=run()
 const report={base:compact(base),double:compact(run("V",4,2)),scan:{},match:{},years:[],boot:{}}
 for(const type of ["F","G"]){
   const target=run(type)
   report.scan[type]=votes.map((_,i)=>compact(run(type,i)))
   let low=0,high=.99
   for(let t=0;t<32;t++){
     const mid=(low+high)/2
     if(run("V",4,1,mid).exp<target.exp)low=mid
     else high=mid
   }
   const matched=run("V",4,1,high)
   report.match[type]={size:high,reference:compact(matched),double:compact(run(type,4,2))}
   report.boot[type]=[7,14,30].map(block=>bootstrap([target.daily,base.daily,matched.daily],block))
 }
 const starts=month.flatMap((x,i)=>i===0||month[i-1].slice(0,4)!==x.slice(0,4)?[i]:[])
 for(let y=1;y<starts.length;y++){
   const L=starts[y],N=starts[y+1]||a.length
   const row={year:month[L].slice(0,4),V:compact(run("V",4,1,.99,L,N))}
   for(const t of ["F","G"]){
     const train=votes.map((_,lag)=>run(t,lag,1,.99,0,L).ret)
     const lag=train.indexOf(Math.max(...train))
     row[t]={lag,fixed:compact(run(t,4,1,.99,L,N)),selected:compact(run(t,lag,1,.99,L,N))}
   }
   report.years.push(row)
 }
 return report
}
~~~
