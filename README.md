# research-via-sharkquant
using sharkquant MCP:https://trade.sharkv2.com/mcp

用 SharkQuant 的历史行情和回测记录，研究加密资产策略的收益来源、回撤和跨市场表现。

## 研究目录

| 阶段 | 报告 |
|---|---|
| 1 | [BTC 突破策略 V0–V10 与年度对照](research/sharkquant_strategy_research.md) |
| 2 | [行情校验、ADX 与逐笔归因](research/sharkquant_phase2_research.md) |
| 3 | [区块重采样与回撤风险](research/sharkquant_phase3_research.md) |
| 4.1 | [突破择时与随机入场](research/sharkquant_phase4_alpha.md) |
| 4.2 | [退出机制消融与跨周期复核](research/sharkquant_phase4_2.md) |
| 4.3 | [V11–V17、成交量与分批退出](research/sharkquant_phase4_3.md) |
| 4.4 | [V18–V23、参数稳定性和过拟合](research/sharkquant_phase4_4.md) |
| 4.5 | [V0、V17、V18、V22 与买入持有、定投](research/sharkquant_phase4_5.md) |
| 5.1 | [均值回归、交易成本与 V22 组合对照](research/sharkquant_phase5_1.md) |
| 5.1B–D | [预注册方案与代码](research/sharkquant_phase5_1b_protocol.md) · [48 项过滤器检验结果](research/sharkquant_phase5_1b_results.md) |
| BTC 专项 | [V0、V22 对比持有与定投 · 滚动窗口及成本压力](research/sharkquant_btc_baseline_review.md) |
| 5.2 | [BTC 宏观投票、信号延迟与 V22 组合](research/sharkquant_phase5_2.md) |
| 5.3 | [BTC V22 宏观过滤与动态仓位稳健性](research/sharkquant_phase5_3.md) |
| 5.4 | [BTC 原生逐笔对账、周票时间差与执行压力](research/sharkquant_phase5_4.md) |
| 5.5 | [周调度与因子取数时间复核](research/sharkquant_phase5_5.md) |
| 5.7 | [BTC 组合、等敞口对照与滚动检验](research/sharkquant_phase5_7.md) · [V22、F、G 定义](research/sharkquant_phase5_7.md#reference) |
| 5.8 | [BTC 突破前波动率、V22 与 F 的增量检验](research/sharkquant_phase5_8.md) |

## 阅读说明

各报告保留研究当时的假设。第 3 阶段的 10% 回撤阈值仅用于历史压力测试，第 4 阶段起不按该阈值淘汰策略。最新比较关注同一笔本金能否同时获得更高净收益和更小回撤。

本目录只收录 Markdown 研究报告。内部任务标识已隐去。文中提及的复算包、生产测试记录和原始行情未随报告发布。历史模拟包含重复使用的样本，不能视为未来收益保证。
