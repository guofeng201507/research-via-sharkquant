# Phase 5.1B–D | RSI、价格偏离与急跌状态对突破交易的边际贡献

**预注册方案，尚无历史检验结果。** 规则在获取本轮行情前冻结。基准见 [Phase 4.4](sharkquant_phase4_4.md)，独立超跌策略见 [Phase 5.1](sharkquant_phase5_1.md)。

## 样本与规则

SharkQuant get_klines，Binance 现货 USDT，UTC 4h。BTC 2020–2023 单列。BTC、ETH、SOL、BNB、XRP、ADA、LINK 取 2024-01-18 至 2026-12-12，最后两种为新增历史验证。每组独立运行，不拼接。先核验已有 V0 和 V22 净收益。

V0 收盘突破此前55根最高价，V22 另要求量超过前20根均量1.5倍、ATR14 超过此前20根均值。收盘跌破此前20根最低价或不高于成交价减入场信号 ATR 的两倍即退出。下根开盘成交，99% 仓位，单边费率 0.075% 加滑点 0.05%，期末按收盘平仓。ATR 规则沿用原策略。每个过滤器仅作用于入场，单独与各基准比较。

|过滤器|排除条件|
|---|---|
|R|信号收盘 RSI14 ≥ 80，涨跌分别从零递推|
|Z|收盘价 ≥ 此前20根均值 + 3 倍总体标准差|
|D|此前42根内出现收盘价下降超过前一根 ATR14 两倍|

## 判断逻辑

1. 按通过和排除分组，观察全部原始信号从次根开盘起持有 24、72、168 小时的扣费收益。报告均值、中位数和胜率。事件可重叠，仅描述，不作为独立交易。
2. 逐笔重放。记录净收益、回撤、笔数及滚动一年同时胜过持有和月定投的窗口数。每月空仓重启，沿用指标，现金零息。收益必须同时更高，回撤必须同时更浅。窗口重叠，不能解释成未来胜率。
3. 每个市场区间和基准内随机保留等量原始信号 10000 次，保留原退出和仓位互斥。对收益单侧尾比例做 Holm 校正，8 组 × 2 个基准 × 3 条规则，共 48 项。随机组不保证交易数、持仓时间或市场状态一致。额外报告实际保留量、分组样本量和两新增市场反例。只在收益增量、回撤、被动基准胜出数和随机对照共同支持时考虑升级，不按历史最佳重新切阈值。

## 实现检查

合成单次突破样本中，信号当根收盘 120，下一开盘 110，退出开盘 100。两个基准净收益均为 −9.224719%，与手工计算一致。R 和 Z 排除该信号，D 保留。截断到信号当根，两个基准均无成交。合成检查不能替代历史验证。

## JavaScript

每次输入一个市场区间的连续数组，字段为 time（秒）、open、high、low、close、volume。结果依次是 V0 和 V22，行依次为原版、R、Z、D。groups 为通过和排除两组，各含原始信号数及三个持有期的 [样本数, 均值%, 上中位数%, 正收益比例]。tail 是原始尾比例。将八组输出按顺序放入数组后调用 adjust。

```js
const testOverlay = (a)=>{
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
const A=1.0005*1.00075,F=.9995*.99925/A
let seed=20261215
const rand=()=>((seed=Math.imul(1664525,seed)+1013904223>>>0)/4294967296)
function simulate(pool,f,L,N,random=false){
 let left=0,u=1,peak=1,dd=0,end=L-1,count=0
 if(random)for(let e of pool)left+=+e.pass[f]
 function mark(v){peak=Math.max(peak,v);dd=Math.min(dd,v/peak-1)}
 for(let z=0;z<pool.length;z++){
  let e=pool[z],i=e.i
  if(random){if(rand()>=left/(pool.length-z))continue;left--}
  else if(f>=0&&!e.pass[f])continue
  if(i<=end||i>=N)continue
  let k=i
  while(k<N){let p=a[k].close
   if(!random)mark(u*(.01+.99*p/o[i]/A))
   k++;if(lo[k-1]||p<=o[i]*1.0005-2*atr[i-1])break
  }
  u*=.01+.99*F*(k==N?a[N-1].close:o[k])/o[i];end=k;count++;mark(u)
 }
 return [100*(u-1),100*dd,count]
}
function bench(L,N,m){
 let q=0,cash=1,p=1,d=0,u
 for(let i=L;i<N;i++){
  if(i==L||m>1&&month[i]!=month[i-1]){q+=1/m/A/o[i];cash-=1/m}
  u=cash+q*a[i].close*(i==N-1?F*A:1);p=Math.max(p,u);d=Math.min(d,u/p-1)
 }
 return [100*(u-1),100*d]
}
let ix=month.map((x,i)=>x!=month[i-1]?i:-1).filter(i=>i>=0)
return [events,events.filter(e=>e.v22)].map(pool=>{
 let rows=[-1,0,1,2].map(f=>{
  let [ret,dd,trades]=simulate(pool,f,0,n),wins=0,windows=0
  for(let j=1;j+12<ix.length;j++){
   let L=ix[j],N=ix[j+12],b=bench(L,N,1),c=bench(L,N,12)
   let [r,d]=simulate(pool,f,L,N);windows++
   if(r>Math.max(b[0],c[0])&&d>Math.max(b[1],c[1]))wins++
  }
  let row={ret,dd,trades,wins,windows}
  if(f<0)return row
  let dist=Array.from({length:10000},()=>simulate(pool,f,0,n,true)[0]).sort((a,b)=>a-b)
  row.tail=(1+dist.filter(x=>x>=ret-1e-8).length)/10001
  row.median=dist[5000]
  row.groups=[true,false].map(pass=>{
   let sub=pool.filter(e=>e.pass[f]==pass)
   return [sub.length,...[6,18,42].map(h=>{
    let r=sub.filter(e=>e.i+h<=n).map(e=>100*(F*o[e.i+h]/o[e.i]-1))
    return r.length?[r.length,mean(r),r.sort((a,b)=>a-b)[r.length>>1],mean(r.map(x=>+(x>0)))]:null
   })]
  })
  return row
 })
 return rows
})
}
function adjust(samples){
 const rows=samples.flat(2).filter(r=>r.tail!=null).sort((x,y)=>x.tail-y.tail)
 if(rows.length!==48)throw Error('expected 48 tests')
 let p=0
 rows.forEach((r,i)=>{p=Math.max(p,Math.min(1,r.tail*(rows.length-i)));r.holm=p})
 return samples
}
```
