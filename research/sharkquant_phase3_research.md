# SharkQuant Phase 3 — v0.7.6

## Scope
BTC/USDT 4H, 2024-01-18 to 2026-12-12, 10000 USDT, binance_vip1_bnb. V1 and V10 unchanged. Both audit passed, 6360 equity points.

| Strategy | Job | Return % | MaxDD % | Sharpe | Cost USDT |
|---|---|---:|---:|---:|---:|
| V1 | 已隐去 | 22.756902 | -9.573162 | .950771 | 391.63442 |
| V10 | 已隐去 | 21.088561 | -8.919566 | .989259 | 296.82958 |

## Independent bootstrap
Circular moving blocks of log returns; 1092 periods (182 days), 10000 paths, LCG seed 20261214, initial equity included in peak, strict DD >10%.

| Strategy | Block days | Breach % | DD P95 % | Loss % | Median return % |
|---|---:|---:|---:|---:|---:|
| V1 | 7 | .86 | 8.03 | 29.53 | 3.20 |
| V1 | 14 | .69 | 7.82 | 32.73 | 2.71 |
| V1 | 30 | .75 | 7.84 | 35.84 | 2.29 |
| V10 | 7 | .49 | 7.19 | 29.43 | 2.84 |
| V10 | 14 | .29 | 6.94 | 33.37 | 2.40 |
| V10 | 30 | .26 | 6.84 | 36.66 | 1.69 |

Full horizon, 1000 paths, 14-day blocks: independent/native breach V1 34.8/35.1%, V10 22.3/23.0%; P95 DD V1 15.72/15.88%, V10 13.67/13.46%. Different seeds and RNGs; statistical cross-check not exact proof.

V1 independent equity, DD and commission match. Sharpe .950696 vs .950771, slippage 156.654435 vs 156.653768: minor convention differences unresolved.

## QA and limitations
QA-17: server 71 tools, client 65; schema lacks calendar block and threshold arguments despite successful calls. Historical resampling cannot capture unseen regimes, gaps, execution shocks or true out-of-sample performance. No new cost reruns or walk-forward tests yet. No orders, deployment or strategy start.