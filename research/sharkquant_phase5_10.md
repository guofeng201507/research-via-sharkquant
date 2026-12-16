# Phase 5.10 | BTC 资金费率信号能否利用 V22 的空仓期？

2026-12-16 · Binance BTC/USDT · SharkQuant MCP 0.7.9，9b16480 · [Phase 5.9](sharkquant_phase5_9.md)

**保留 V22。优先跟踪连续三次负费率，其次是费率处于历史低分位。** 两项都提高了两个时期的累计净收益并缩小了最大回撤，但两项与原版在滚动一年同时胜过持有和定投的次数相同，均为 28/49。增量收益的区间估计仍包含零。没有启动策略。

## 样本与执行

复用上轮 SharkQuant get_klines 和 get_funding_rate_history 冻结输入，独立复算。早期 [2020-11-01, 2024-01-01)，近期 [2024-01-18, 2026-12-12)，均为 UTC，右端不含。4h 现货，各加 240 根预热。费率来自永续合约的历史结算记录，只作信号，现货不收取资金费。两个时期均已反复研究，无法视为未使用的样本外数据。

- 仅在 UTC 00、08、16 时开盘评估，使用 8 小时前已结算的费率。历史基准取该次之前的 90 次，Z 用总体标准差，分位用严格小于的比例加相等比例的一半。连续三次要求最近三项均严格小于零。
- 极高正费率回落指上次费率为正且分位 ≥ 90%，本次分位 < 90%，两次各用此前 90 项。变化速度取 24h 绝对差，1 bp 为 0.0001。背离要求截至费率结算时的现货收盘价较 24h 前上涨、费率下降。六种定义是本轮探索性选择，另保留中位数对照。
- 独立策略用 99% 现金买现货，组合只在 V22 空仓时用 30%。默认持有 7 天，不叠加。到期若仍满足条件，卖出后可重新买入，双边计费。V22 优先，触发时先卖出辅助仓，再按 V22 规则建仓，两笔都算成本。V22 退出时若已有费率信号，可立即接续。
- [V22 规则](sharkquant_phase5_7.md#reference)不变。每期空仓启动，单边手续费 7.5 bp、滑点 5 bp，现金零息，末根收盘变现，回撤按 4h 收盘及末次变现计算。双倍成本将两者同时翻倍。

## 独立信号与交易

周差为条件成立与不成立时未来 7 天现货毛收益均值之差，单位为百分点。每 8 小时采样，持有区间重叠。独立策略栏为累计净收益 % / 最大回撤 %。

| 条件 | 周差早 / 近 | 独立早期 | 独立近期 |
|---|---:|---:|---:|
| Z ≤ −1 | 1.08 / 0.65 | 108.96 / -54.91 | 5.26 / -55.39 |
| 历史分位 ≤ 10% | 1.78 / 0.55 | 174.23 / -53.28 | 17.42 / -46.18 |
| 连续三次负费率 | 1.89 / 1.83 | 80.62 / -23.05 | 11.01 / -28.21 |
| 极高正费率回落 | 0.67 / 0.30 | 120.11 / -35.93 | 22.99 / -44.70 |
| 24h 下跌 ≥ 1 bp | 0.64 / 2.65 | 148.52 / -56.19 | 51.00 / -34.64 |
| 价格涨、费率跌 | 1.17 / 0.08 | 224.06 / -54.43 | -43.09 / -66.69 |
| 低于或等于中位数（对照） | 0.74 / 0.86 | 113.65 / -78.77 | -13.75 / -66.02 |

## V22 空仓期组合

每格为累计净收益 % / 最大回撤 %，最后两栏仅列双倍成本净收益 % 与辅助入场次数。

| 规则 | 早期 | 近期 | 双倍成本早 / 近 | 次数早 / 近 |
|---|---:|---:|---:|---:|
| V22 | 158.44 / -42.42 | 78.71 / -22.71 | 138.17 / 55.92 | — |
| Z ≤ −1 | 181.46 / -39.89 | 77.44 / -26.36 | 145.18 / 45.91 | 75 / 79 |
| 历史分位 ≤ 10% | 191.32 / -40.60 | 92.46 / -21.26 | 154.89 / 59.07 | 69 / 72 |
| 连续三次负费率 | 194.76 / -41.88 | 86.27 / -19.88 | 166.74 / 59.48 | 24 / 25 |
| 极高正费率回落 | 200.77 / -41.36 | 80.78 / -25.94 | 170.14 / 51.92 | 34 / 50 |
| 24h 下跌 ≥ 1 bp | 162.82 / -40.72 | 80.17 / -23.76 | 128.79 / 54.50 | 76 / 23 |
| 价格涨、费率跌 | 221.94 / -41.93 | 55.38 / -33.15 | 174.35 / 27.22 | 104 / 101 |
| 低于或等于中位数（对照） | 177.87 / -38.90 | 45.09 / -33.97 | 132.81 / 15.57 | 127 / 122 |

晋级初筛要求两期收益提高、最大回撤不扩大、双倍成本收益优于同成本 V22。仅低分位和三连负通过。周差较大未必带来更高的可交易收益，重复信号、与 V22 的重叠和交易成本都会改变结果。

## 两个候选的稳健性

等敞口对照在每次 V22 空仓时持续持有固定比例现货，V22 入场时清仓。用二分法事后匹配组合的平均持仓市值占比，限于归因。相关系数使用独立策略与 V22 的日对数收益。

| 条件和时期 | 相关系数 | 平均敞口 % | 等敞口对照收益 / 回撤 % | 持有 3 / 14 天净收益 % | 再延迟 8h 收益 / 回撤 % | 仅新触发收益 / 回撤 % |
|---|---:|---:|---:|---:|---:|---:|
| 历史分位 ≤ 10% 早期 | 0.25 | 34.87 | 174.72 / -39.45 | 259.44 / 215.88 | 166.75 / -42.33 | 192.19 / -40.52 |
| 历史分位 ≤ 10% 近期 | 0.23 | 35.58 | 65.38 / -25.34 | 84.95 / 96.82 | 97.30 / -23.35 | 88.12 / -21.15 |
| 连续三次负费率 早期 | 0.10 | 28.12 | 164.98 / -41.27 | 168.95 / 207.93 | 187.98 / -42.35 | 190.23 / -41.88 |
| 连续三次负费率 近期 | 0.12 | 27.09 | 74.45 / -23.38 | 83.25 / 90.28 | 85.96 / -19.89 | 83.95 / -20.88 |

仅新触发要求上一评估时点不满足条件，样本起点视作无信号。低分位组合在额外延迟 8h 后近期回撤扩大至 23.35%，超过原版 22.71%。三连负近期仅 25 次辅助入场，样本有限。

## 滚动一年与统计不确定性

每个完整月初独立重置资金，要求样本包含第 13 个月开盘。双基准胜出要求净收益与最大回撤同时严格优于首根开盘买入持有和按月等额定投。V22 早期 17/26、近期 11/23。窗口高度重叠。

| 条件和时期 | 胜双基准 | 同时改善 V22 收益和回撤 | 年化对数收益增量及 95% 区间（百分点） |
|---|---:|---:|---:|
| 历史分位 ≤ 10% 早期 | 16/26 | 6/26 | 3.78 [-9.11, 15.34] |
| 历史分位 ≤ 10% 近期 | 12/23 | 2/23 | 2.55 [-7.42, 11.80] |
| 连续三次负费率 早期 | 16/26 | 12/26 | 4.15 [-0.35, 9.02] |
| 连续三次负费率 近期 | 12/23 | 11/23 | 1.43 [-3.48, 5.98] |

按组合与 V22 的配对日对数收益差，采用 28 日循环区块、5,000 次有放回重采样，年化乘 365，取 2.5% 与 97.5% 分位数。未校正筛选多个信号的影响，亦未重新生成交易路径。结果用于描述不确定性。建议冻结两条候选规则，后续仅用新增样本观察。

## 复算

输入为升序 bars（time、open、high、low、close、volume）与 funding（ts、funding_rate），时间为 UTC 秒，行情至少预热 240 根，费率另留 92 次历史。用相同参数 (bars, funding, start, end) 分别调用 study、check 和 sensitivity。start、end 使用上文日期字符串。数组索引从 0 起，顺序同主表。敏感性结果依次为延迟和新触发，每项依次为低分位、三连负。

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


function phase(bars,funding,start,end,delay=0,fresh=false){
const a=bars.filter(x=>x.time>=Date.parse(start)/1000-240*14400&&x.time<Date.parse(end)/1000)
const {entries,lo,atr}=signals(a), b=240,n=a.length, R=new Map(funding.map(x=>[x.ts,x.funding_rate]))
if(a[b].time!=Date.parse(start)/1000||a[n-1].time+14400!=Date.parse(end)/1000)throw Error("boundary")
const mean=x=>x.reduce((s,v)=>s+v,0)/x.length
const flags=a.map(({time:t},i)=>{
 if(i<b||t%28800)return []
 const f=Array.from({length:92},(_,j)=>R.get(t-28800*(j+1)))
 if(!f.every(Number.isFinite))throw Error("missing rate")
 const h=f.slice(1,91),mu=mean(h),sd=Math.sqrt(mean(h.map(x=>(x-mu)**2)))
 const rank=(v,x)=>mean(x.map(y=>y<v?1:y==v ? .5:0))
 const p=rank(f[0],h),old=rank(f[1],f.slice(2))
 return [sd>0&&f[0]<=mu-sd,p<=.10,f.slice(0,3).every(x=>x<0),
 old>=.90&&f[1]>0&&p<.90,f[0]-f[3]<=-.0001,
 a[i-3].close>a[i-9].close&&f[0]<f[3],f[0]<=h.sort((x,y)=>x-y).slice(44,46).reduce((s,x)=>s+x,0)/2]
})
const event=Array.from({length:7},(_,k)=>{
 let on=[],off=[]
 for(let i=b;i+42<n;i++)if(flags[i].length)(flags[i][k]?on:off).push(100*(a[i+42].open/a[i].open-1))
 return [on.length,mean(on),mean(off),mean(on)-mean(off)]
})
function run(k,mode='mix',size=.30,cost=1,hold=42){
 const buy=(1+.00075*cost)*(1+.0005*cost),sell=(1-.00075*cost)*(1-.0005*cost)
 let c=1,q=0,state=0,until=0,stop=0,peak=1,dd=0,ex=0,tr=0,v=0,daily=[],last=1
 function sellAll(p){c+=q*p*sell;q=0;state=0}
 for(let i=b;i<n;i++){
 const {open:p,close:z}=a[i]
 const go=mode!='solo'&&i>b&&state!=2&&entries.has(i)
 if(state==2&&(lo[i-1]||a[i-1].close<=stop))sellAll(p)
 if(state==1&&(i>=until||go))sellAll(p)
 if(go){state=2;stop=p*(1+.0005*cost)-2*atr[i-1];v++;q=.99*c/(p*buy);c*=.01}
 else if(!state&&(mode=='idle'||(flags[i-delay]?.[k]&&(!fresh||!flags[i-delay-2]?.[k])))){
 state=1;until=mode=='idle'?n:i+hold;tr++;q=size*c/(p*buy);c*=1-size
 }
 let nav=c+q*z;ex+=q*z/nav
 peak=Math.max(peak,nav);dd=Math.min(dd,nav/peak-1)
 if(i==n-1){sellAll(z);nav=c;dd=Math.min(dd,nav/peak-1)}
 
 if((i-b+1)%6==0){daily.push(Math.log(nav/last));last=nav}
 }
 return {r:100*(c-1),d:100*dd,x:100*ex/(n-b),tr,v,daily}
}
return {event,run}
}
function study(a,f,start,end){
 const {run,event}=phase(a,f,start,end),base=run(-1),stress=run(-1,'mix',.3,2)
 const rows=event.map((e,k)=>{
 const solo=run(k,'solo',.99),mix=run(k),double=run(k,'mix',.3,2)
 let l=0,h=.99
 for(let j=0;j<21;j++){let mid=(l+h)/2;if(run(-1,'idle',mid).x<mix.x)l=mid;else h=mid}
 const ctrl=run(-1,'idle',h)
 return {e,solo,mix,double,ctrl,short:run(k,'mix',.3,1,18).r,long:run(k,'mix',.3,1,84).r}
 })
 return {base,stress,rows}
}

function check(a,f,start,end){
 const {run}=phase(a,f,start,end),base=run(-1)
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
 const tests=[1,2].map(k=>{
 let m=run(k),s=run(k,'solo',.99),d=m.daily.map((v,i)=>v-base.daily[i])
 const cor=(x,y)=>{let av=a=>a.reduce((s,v)=>s+v,0)/a.length,cv=(a,b)=>av(a.map((v,i)=>v*b[i]))-av(a)*av(b);return cv(x,y)/Math.sqrt(cv(x,x)*cv(y,y))}
 return {ci:boot(d),corr:cor(s.daily,base.daily),wins:0,passive:0,windows:0}
 })
 let b=new Date(start),e=new Date(end),p=0
 if(b.getUTCDate()!=1)b.setUTCMonth(b.getUTCMonth()+1,1)
 for(;b<e;b.setUTCMonth(b.getUTCMonth()+1)){
 let t=new Date(b);t.setUTCFullYear(t.getUTCFullYear()+1)
 if(t>=e)break
 let w=phase(a,f,b.toISOString(),t.toISOString()).run,ref=w(-1)
 let bars=a.filter(x=>x.time>=b/1000&&x.time<t/1000),q=0,last=-1,bq=0,eq=[1,1],peak=[1,1],dd=[0,0]
 for(let [i,x] of bars.entries()){
 let m=new Date(x.time*1000).getUTCMonth(),buy=1.00075*1.0005
 if(!i)bq=1/(buy*x.open)
 if(m!=last){q+=1/(12*buy*x.open);last=m}
 let final=i==bars.length-1 ? .99925*.9995:1
 eq=[bq*x.close*final,0]
 let count=(new Date(x.time*1000).getUTCMonth()-b.getUTCMonth()+12)%12+1
 eq[1]=q*x.close*final+1-count/12
 for(let l=0;l<2;l++){peak[l]=Math.max(peak[l],eq[l]);dd[l]=Math.min(dd[l],eq[l]/peak[l]-1)}
 }
 let both=u=>u.r>100*(Math.max(...eq)-1)&&u.d>100*Math.max(...dd)
 p+=+both(ref)
 for(let j=0;j<2;j++){let z=w(j+1),o=tests[j];o.windows++;o.wins+=+(z.r>ref.r+1e-7&&z.d>ref.d+1e-7);o.passive+=+both(z)}
 }
 return {tests,p}
}
function sensitivity(a,f,start,end){return [[2,false],[0,true]].map(([d,g])=>{let {run}=phase(a,f,start,end,d,g);return [1,2].map(k=>{let u=run(k);return [u.r,u.d,u.tr]})})}
~~~
