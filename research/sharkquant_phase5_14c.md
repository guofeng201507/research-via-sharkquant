# Phase 5.14C | BTC 的两项初值过滤和分档仓位

2026-12-17 · [四项票据及历史来源](sharkquant_phase5_14b.md) · [计算函数](sharkquant_phase5_12.md) · [成本与行情](sharkquant_phase5_13.md)

**保留 F 为研究基线，A 作为更少依赖最终值的对照。** A 在近期保留大部分收益，但两期均未超过 F。D 在近期降低回撤，早期同敞口下输给固定仓位。没有充分证据替换 F。这里检验信号依赖，无法把策略差异全部归因于历史修订。

## 冻结设计

沿用 13,632 根 Binance BTC/USDT 现货 4h（FNV32 4c6e63da）和 5.14B 的 327 个周掩码。早期 [2020-11-01,2024-01-01)，近期 [2024-01-18,2026-12-12)，UTC。各独立空仓起步，240 根预热，信号棒起点前至少 29 天的最近周五 16:00 标签，次根开盘交易。单边手续费 7.5 bp、滑点 5 bp，空仓零息，末根变现。无 FR3、无杠杆。

- V 为 V22，F 为原四票至少两票。A 和 B 只读 NFCI 与 DFII10 两张首次发布票，A 至少一票，B 两票。前三种过滤及 V 通过时入场比例 99%。初值取自上轮快照；未独立核验每个历史发布时间。
- D 以四项赞成数 0–4 分配 0%、25%、50%、75%、99%。只在新入场定仓，不进行持仓中调仓。所有版本共用 V22 出场。O 为四票至少一票，供分离定仓效果使用。

## 主结果

收益、最大回撤、平均敞口、双倍成本净收益均为 %。Sharpe 基于日简单收益、零无风险利率、年化 365 天。12 月滚动双胜要求同时比持有和月定投收益高且回撤小，早 26 窗、近 23 窗，窗口重叠。

|时期|版本|净收益|最大回撤|平均敞口|Sharpe|入场|双倍成本|双胜|
|---|---|---:|---:|---:|---:|---:|---:|---:|
|早期|V|172.37|-41.91|27.04|1.10|38|152.39|16/26|
|早期|F|179.39|-41.91|17.01|1.23|21|165.23|20/26|
|早期|A|154.83|-41.88|20.05|1.11|25|139.53|18/26|
|早期|B|-30.60|-37.76|5.20|-0.53|12|-32.63|10/26|
|早期|D|68.80|-31.87|11.67|0.90|26|62.68|13/26|
|近期|V|69.92|-25.75|23.87|0.93|37|57.07|10/23|
|近期|F|115.43|-15.01|19.12|1.37|24|103.28|14/23|
|近期|A|111.64|-17.34|20.93|1.32|27|98.23|14/23|
|近期|B|88.28|-12.12|8.85|1.48|8|84.84|12/23|
|近期|D|82.13|-9.54|14.01|1.47|34|75.41|13/23|

持有早 / 近累计收益 205.84% / 9.51%，定投 44.89% / −36.79%。五个版本早期均未跑赢持有。F 双胜 34/49，A 32/49，V 和 D 均 26/49，B 22/49。B 近期仅八次入场，早期亏损，不能按近期 Sharpe 排名选用。

## 等敞口归因

每段用二分法事后调整对照入场比例至平均敞口相同，不用于交易。比较列为候选减对照的年化日对数收益差及 95% 区间（百分点），配对 28 天圆形区块 5,000 次，每对重置种子 20261216。多重比较未修正。仓位匹配系数未在重采样中重估。固定 F 无法无杠杆匹配 A 的较高敞口，A 仅匹配 V。

|时期|候选 / 对照|对照入场 %|对照收益 %|对照回撤 %|增量|下限|上限|
|---|---|---:|---:|---:|---:|---:|---:|
|早期|A / V|71.43|116.19|-33.93|5.19|-9.43|18.75|
|早期|B / V|17.42|23.92|-11.19|-18.30|-38.69|-2.94|
|早期|D / V|40.21|59.65|-22.38|1.76|-7.16|9.59|
|早期|D / F|65.09|106.17|-31.84|-6.32|-13.81|0.52|
|早期|D / O|51.80|92.70|-27.07|-4.18|-10.58|1.07|
|近期|A / V|86.03|61.07|-22.82|9.41|0.93|17.98|
|近期|B / V|34.96|25.01|-10.07|14.11|-0.51|33.47|
|近期|D / V|56.35|40.28|-15.66|9.00|3.92|14.92|
|近期|D / F|70.85|78.16|-10.93|0.76|-2.90|4.37|
|近期|D / O|57.96|48.69|-13.54|6.99|2.44|12.28|

D 与 O 的交易时点相同（早 26、近 34 次）。近期 D 对 O 有优势，但相对等敞口 F 增量区间跨零，早期 D 相比 O 收益更低、回撤更深。A 相对原 F 两段增量区间分别为 [−22.95, 14.56]、[−8.70, 6.99]，不能据此认定等效。以上均为历史探索，下一步冻结 F 与 A 做逐周前瞻记录，保留每次信号的时间、来源版本和入场分歧。

## 复算

source 为 5.12 最后一段 JS，从 const votes 至 report 末尾，限使用已审核的冻结源码。mask 取 5.14B 的 hex 解码对象，bars 为上述升序行情。分别以两段日期字符串调用 test。返回 v、f、one 依次为匹配 V、F、O 的对照，ci 为相对原 F 的区间。

~~~js
function test(source,bars,mask,start,end){
 const src=source.replace('return s>=.5',`
 if(t<Date.parse(start)/1000)return 0
 const j=Math.floor((t-29*86400-Date.parse('2018-12-28T16:00Z')/1000)/604800)
 const m=mask[j]
 if(!m||[...m].map(Number).reduce((x,y)=>x+y)!==4*s)throw Error('mask')
 let count=Number(m[1])+Number(m[2])
 return {O:Number(s>0),V:1,F:Number(s>=.5),A:Number(count>=1),B:Number(count===2),D:Math.min(.99,s)/.99}[mode]*size`)
 .replace('q=.99*c/(p*buy);c*=.01','let pct=m=="V"?.99:ok[i-1];tr++;q=pct*c/(p*buy);c*=1-pct')
 .replace('let z=trial','if(fast)return trial(240,a.length).F;let z=trial')
 .replace('for(let x of Object.values(z))delete x.day','')
 const engine=Function('mask','mode','size','fast',src+';return {report,boot}')
 const run=(mode,size=.99,fast=false)=>engine(mask,mode,size,fast).report(bars,null,start,end)
 const out={},base=run('F')
 for(const mode of ['V','F','A','B','O','D']){
 let x=run(mode).F
 function compare(y){return engine(mask,mode,0,true).boot(x.day.map((v,i)=>v-y.day[i]))}
 function match(k){
 if(x.x>out[k].x+1e-6)return null
 let l=0,h=.99,y
 for(let j=0;j<21;j++){let mid=(l+h)/2;y=run(k,mid,true);if(y.x<x.x)l=mid;else h=mid}
 if(Math.abs(y.x-x.x)>.001)throw Error('match')
 return [(l+h)*50,y.r,y.d,...compare(y)]
 }
 out[mode]={...x,ci:compare(base.F),vsV:compare(base.V)}
 if(mode!='V')out[mode].v=match('V')
 if(mode=='D'||mode=='B'||mode=='A')out[mode].f=match('F')
 if(mode=='D')out[mode].one=match('O')
 delete out[mode].day
 }
 return {BH:base.BH.r,DCA:base.DCA.r,...out}
}
~~~
