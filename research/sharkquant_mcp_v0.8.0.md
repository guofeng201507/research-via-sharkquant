# SharkQuant MCP v0.8.0 — Alpha Research Infrastructure

2026-12-16 · 开发需求整理稿 · 供架构评审与研发排期使用

> 先完成代码与架构评审，再实施 P0。本文仅规划研究基础设施，不下单、不启动实盘、不改变运行中策略的行为。下文接口为拟议契约，实际支持情况由评审确认。

## 1. 背景与目标

让 AI Agent 通过 MCP 完成数据获取、因子构造、统计检验、策略增量验证、回测与稳健性研究。第一条验收路径采用 [Phase 5.8 的 BTC/USDT 现货 4H 实验](sharkquant_phase5_8.md#reference)，检验平台能否逐根复现已有研究。

Phase 5.8 暂时保留 V22 和 F。复现波动率过滤实验用于验证计算与执行语义，是否采用过滤条件仍取决于后续研究。资金费率、未平仓量和交割基差的预测价值仍待验证。

## 2. P0 波动率增强

扩展 `realized_volatility`，保留旧调用的默认行为。以下为研究显式配置。

```json
{
  "period": 42,
  "return_type": "log",
  "annualization": "auto",
  "annualization_factor": null,
  "ddof": 0,
  "lag_bars": 1
}
```

支持简单或对数收益率、总体或样本标准差（ddof 为 0 或 1），以及自动、手动或关闭年化。自动年化按市场和周期选择每年样本数 N，标准差乘以 √N。

| 市场 | 周期 | N |
|---|---|---:|
| 加密资产 | 1D | 365 |
| 加密资产 | 4H | 2,190 |
| 加密资产 | 1H | 8,760 |
| 美股 | 1D | 252 |

优先实现 `volatility_ratio`，用短期 RV 除以长期 RV。Phase 5.8 取 42 和 180 根，使用对数收益率、ddof=0、lag_bars=1。两个窗口都截止于信号 K 线 i 的前一根。以下为按完整收盘价序列计算的参考实现。

```python
import numpy as np

def volatility_ratio(close):
    returns = np.log(close / close.shift(1))
    short = returns.rolling(42).std(ddof=0)
    long = returns.rolling(180).std(ddof=0)
    return (short / long.where(long > 0)).shift(1)
```

在 Factor Registry、Strategy API 和 MCP 中统一暴露，避免为每个因子单独增加工具。后续补充 `volatility_percentile`、`volatility_zscore`、`atr_ratio` 和 `volatility_of_volatility`。通过 Factor Contract 与 `explain_factor` 说明预热长度、时间偏移、缺失值和零分母处理。若运行时已排除当前 K 线，须核对索引，避免重复滞后一根。

### Phase 5.8 验收

| 版本 | 要复现的规则 |
|---|---|
| L | 比值 < 1 时允许 V22 入场 |
| H | 比值 ≥ 1 时允许 V22 入场 |
| S | 比值 < 1 时投入 99%，其余投入 49.5%，仅在入场时决定仓位 |
| FL | V22 叠加宏观评分 ≥ 0.5 和低波动条件，沿用原实验冻结的宏观周票 |

使用 Binance BTC/USDT 现货 4H，分别回放 [2020-01-01, 2024-01-01) 和 [2024-01-18, 2026-12-12)，时间为 UTC，各加 240 根预热。初始资金 10,000 USDT，单边手续费 7.5 bp、滑点 5 bp，次根开盘成交，末根收盘变现。

逐根比较 RV、比值、信号和目标仓位，记录浮点容差与首个差异时间。验证历史不足、缺口、NaN 和分母为零时的行为。宏观周票需保留历史修订风险说明。

## 3. P0 衍生品历史数据

首期评估 Binance USD-M Futures、OKX Perpetual Swap 及两家交易所的交割合约，预留 CME 等传统期货。BTC、ETH 目标尽量回溯至 2020 年。按来源披露实际覆盖区间与缺口。

| 拟新增工具 | 专用返回字段 |
|---|---|
| `get_funding_rate_history` | funding_rate, funding_time, funding_interval, mark_price |
| `get_open_interest_history` | open_interest, open_interest_value, unit, contract_multiplier |
| `get_futures_basis_history` | spot_price, futures_price, basis, basis_pct, annualized_basis, expiry_time, days_to_expiry |

统一请求参数包括 `market`、`exchange`、`symbol`、`market_type`、`timeframe`、`start_time`、`end_time`、`limit` 和 `cursor`。

统一返回字段包括 `exchange`、`instrument_id`、`market_type`、`timestamp`、`available_at`、`availability_precision`、`source`、`data_version` 和 `timezone`。

- 时间统一为 UTC。区分事件发生时间与研究者能够获取数据的时间。决策只能读取当时已经可见的记录。标明估算时间的精度。
- 明确单位、合约乘数、现货参考价、基差方向及年化口径。禁止用永续价差替代带到期日的交割合约年化基差。
- 支持分页、历史回补、持久化、限频重试、缓存和数据版本固定。验收时检查分页边界、缺失区间及固定版本重放结果。

## 4. P1 组合因子引擎

支持将 `LOG(CLOSE/REF(CLOSE,1))` 等表达式传入 `STDDEV`、`SMA`、`ZSCORE`，并引用 OI、FUNDING_RATE 或自定义序列。

| 工具 | 职责 |
|---|---|
| `validate_factor_expression` | 校验语法、依赖、预热长度、循环引用及未来数据风险 |
| `evaluate_factor_expression` | 对指定历史区间试算并返回序列 |
| `register_custom_factor` | 登记定义、版本和哈希 |
| `list_custom_factors` | 列出当前租户可用的因子 |
| `get_factor_history` | 按版本读取历史值 |

使用受限 AST 或 DSL，支持数学、条件、滚动和嵌套运算。禁止任意 eval、文件、网络和系统命令访问。实施租户隔离、资源上限与版本化缓存。策略、回测与基准研究共用定义。

验收时通过 MCP 自定义一个 `volatility_ratio`，对照内置实现逐根核验数值、首个有效值与缺失位置。

## 5. 因子统计验证

扩展 `submit_factor_benchmark`，分开回答三个问题。

1. 因子能否预测未来收益？按预测周期计算 Forward Return、时间序列 IC、Rank IC 和分桶收益。
2. 因子能否改善现有策略？比较因子相关矩阵、V0/V22 加入因子前后的净收益，并增加风险敞口匹配的基准，区分择时贡献与减仓效果。
3. 结果是否稳定？使用滚动窗口、样本内外切分、多重检验校正和 Block Bootstrap。

结果应披露样本量、缺失率、有效样本量或序列相关性说明、置信区间、显著性、交易成本、数据来源及复现参数。明确标记回顾性切分与真正的前向验证。

## 6. 策略生产化

| 能力 | 验证重点 |
|---|---|
| 历史状态初始化 | 区分行情预热、因子预热、策略状态预热与已有持仓恢复 |
| 运行时恢复测试 | 重启后核对历史宏观投票、入场 ATR、滚动因子缓存 |
| 模拟盘与回测对账 | 同一时间点对照数据可见性、信号、仓位和成交 |
| 信号归因 | 通过 `decision_trace` 和 `explain_factor` 解释买入、拒绝买入及退出 |
| 多策略组合回测 | 核对共享资金、组合敞口与各策略贡献 |
| 前向验证 | 固定策略与数据定义后保存新增样本的决策记录 |

Strategy API、Backtest、Paper、Live 应遵守一致的 `execution_semantics` 与 `available_at` 规则。以历史重放和模拟环境验证，不触发实盘操作。

## 7. MCP 契约与兼容性

- 同步更新 Schema、工具描述、示例、Strategy Contract、Factor Contract、OpenAPI、README 与 Release Notes。
- 由 `check_health` 返回版本、Git Commit、工具数量及 Catalog Hash。发布时提供完整工具清单和 Schema Diff。
- 错误响应包含结构化原因与修复建议。保留旧接口和历史回测复现能力，覆盖单元、集成及端到端测试。

## 8. 交付计划

开发前先提交现状差距分析、技术设计、实施计划、数据源可行性及工作量估算。优先确认历史覆盖、数据可见时间和旧版默认行为。

| 版本 | 交付范围 | 验收依据 |
|---|---|---|
| v0.8.0 | 波动率增强、衍生品历史数据 | Phase 5.8 逐根复现及数据覆盖报告 |
| v0.8.1 | 组合因子引擎 | 自定义因子与内置因子一致 |
| v0.8.2 | 因子统计验证 | 可复算的增量收益、置信区间与成本报告 |
| v0.8.3 | 策略生产化 | 状态恢复、模拟盘对账与前向验证记录 |

## 9. 业务目标

让每个 Alpha 假设都有可复查的证据。先确认统计关系，再检验加入现有策略后的边际贡献，随后进行回测、稳健性检验和模拟盘验证。对照 Buy & Hold 与 DCA 同时报告净收益和最大回撤。实盘须另行审批。
