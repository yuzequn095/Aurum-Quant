# Phase 0 — Completion Summary

> 本文件保存 Phase 0 结束时的详细学习记录。当前进度、下一步及治理状态以 [Learning Roadmap](../../LEARNING_ROADMAP.md) 为准。
>
> 下文中的 Mentor Recommendations 是 Master Review 前的历史记录；后续审查结论见 Roadmap 的 Handoff Log。

<a id="confirmed-learning-outcomes"></a>

## Confirmed Learning Outcomes — 已确认学习成果

- **Lesson 0.1：** 建立了量化金融的学科全景：金融处理时间、不确定性与资源配置；Quantitative Finance、Mathematical Finance、Financial Engineering、Quantitative Trading 与自动化执行相互关联但不等同。系统化投资将主观判断转化为明确、可检验、可追溯的模型与规则；Prediction Objective 与 Investment Objective、Empirical Validity 与 System Correctness 必须分别评价，严谨的否定结果同样有效。Aurum Quant 需要并行培养 Scientific、Financial 与 Engineering Thinking。
- **Lesson 0.2：** 理解了市场的资本配置、价格发现、流动性、风险转移与信息聚合功能，以及 Primary/Secondary Market、Venue、Broker、Dealer、Counterparty 的职责差异。价格不等同于内在价值；Bid、Ask、Last、Mid、Adjusted 与 Execution Price 具有不同语义。成交和价格变化需结合交易主动性、报价、深度与信息解释；流动性包含 Tightness、Depth、Immediacy 与 Resiliency。Market Maker 承担库存、逆向选择与运营成本；Execution、Clearing、Settlement、Custody 以及 Signal、Target Position、Order、Fill、Position、Cash 均应保持清晰领域边界。建模深度由策略、资金规模、频率与研究目标决定。
- **Lesson 0.3：** 完整量化策略是具有目标、信息输入、决策规则、风险约束和评价机制的投资决策过程，而非单一预测模型。Universe、Data、Hypothesis、Signal、Portfolio、Risk、Execution 与 Evaluation 共同定义策略；Universe 本身会影响收益、风险、成本与可交易性，Dynamic Universe、Point-in-time Data 及当时的信息可得性决定历史研究是否有效。Feature、Factor Score/Return/Exposure、Label、Forecast、Signal、Portfolio Target 与 Order 具有不同语义；Signal 不等于目标组合或订单，正向 Signal 仍可能因调仓产生卖单，相同 Signal 也可因组合构建而产生不同收益和风险。Data Frequency、Signal Frequency、Forecast Horizon 与 Rebalancing Frequency 是不同时间维度；评价需区分 Signal、Strategy、Portfolio 与 Execution，并分别验证 Statistical Significance、Economic Significance 和 Tradability。Risk Management 覆盖组合、流动性、模型、执行与运营风险，不止止损。Rule-based、Statistical Model 和 ML 是可组合的方法，不是完整策略或必须对应独立软件模块。虚构的 Monthly Cross-sectional Momentum 案例仅用于串联 Universe、Feature、Signal、Target、Risk、Order、Fill、Cash、Position 与 NAV；QuantConnect LEAN 仅用于理解 Separation of Concerns，未选定框架、参数或证明策略有效。
- **Lesson 0.4：** 市场整体收益不必为零和，但相对基准的超额收益具有竞争性；潜在收益来源包括经济增长、风险补偿、信息优势、行为偏差、市场摩擦与金融中介服务，Luck 不是可靠的预期收益来源。Risk Premium 是预期补偿而非保证收益，并非所有风险都有正的市场补偿；Systematic 与 Idiosyncratic Risk、Beta 与总体风险、跑赢基准与模型依赖的 Alpha 均须区分。CAPM 与包含市场、规模、价值、动量等暴露的 Factor Model 是解释收益的基准但有假设与局限；单期风险调整后超额收益或正 Alpha 不能自动证明长期能力。EMH、Information Costs、Grossman–Stiglitz、Limits to Arbitrage 与 Joint Hypothesis Problem 共同说明市场竞争和异常收益解释的边界。Behavioral Finance 提供 Underreaction、Overreaction、Momentum 与 Reversal 的候选机制，但不是已证实的普遍规律；Cross-sectional/Time-series Momentum 和不同尺度下的 Mean Reversion 需区分，Statistical Arbitrage 通常也不是严格无风险套利。策略研究应同时检验 Economic Rationale、Empirical Evidence、Economic Value 与 Implementability，并考虑 Alpha Decay、Crowding、Regime Change、Capacity、Research Bias 与 Tail Risk。Momentum、Trend Following、Mean Reversion、Statistical Arbitrage/Pairs、Value & Quality、Event-driven、Carry 和 Market Making 仅完成概念介绍，尚未验证盈利能力或形成正式研究实验；个人投资者可能具有规模、期限和灵活性优势，但这不保证 Alpha。
- **Lesson 0.5：** 建立了从 Market Observation、Hypothesis、Data Preparation、Experimental Design、Signal Research、Strategy Backtesting、Validation 到 Research Decision 的完整研究生命周期，以及研究与模拟交易之间的反馈关系。System Correctness、Historical Performance、Empirical Validity、Economic Viability 与未来有效性不能相互替代；Hypothesis-driven/Data-driven、Exploratory/Confirmatory Research 也需区分，发现数据不能同时充当独立验证证据。Falsifiability、Null Hypothesis、Economic Rationale、Benchmark、Baseline 与 Ablation Study 用于形成可检验研究；Look-ahead、Survivorship、Overfitting、Multiple Testing 和 Research Degrees of Freedom 是主要风险。In-sample/Out-of-sample、Chronological Split、Walk-forward、Parameter Sensitivity 与 Robustness Testing 各有适用边界；Statistical Significance、Economic Significance 与 Tradability 需分别评价。Reproducibility、Experiment Tracking 和 Negative Results 支持 Advance、Revise、Reject 或 Defer 等研究决策。AI 可提高效率但不会自动增加独立证据，缺乏治理的自动化可能放大过拟合；Paper Trading 提供前向和运行流程证据，但不保证实盘表现。
- **Lesson 0.6：** 建立 Financial Decision Loop（Observe → Decide → Act → Update → Feedback），理解 Market Data、Research、Signal、Portfolio、Risk、OMS、EMS、Accounting、Evaluation 与 Monitoring 的职责，以及 Market Data → Feature → Signal → Portfolio Target → Order → Fill → Position/Cash 的领域边界。Desired State 与 Actual State 不同；Target Position、Current Position 和 Outstanding Orders 必须共同解释，正向 Signal 不一定产生买单，已提交订单也不等于成交。订单可部分成交且与 Fill 为一对多关系，现金、持仓与 NAV 应按实际金融事件更新。Investment Risk 与 Operational Risk 贯穿组合构建、交易前、执行中和交易后；Event/Command、Idempotency、Order Identity 与 Reconciliation 对可靠金融状态尤为重要。Research Evaluation、Investment Evaluation 与 Operational Monitoring，以及 Research、Backtesting、Paper、Live Trading 的目的、时钟、数据、执行和账户状态均须区分。Shared Core / Isolated State、Ports and Adapters、DDD 与 Event-driven Architecture 提供概念工具，但 Logical Modularity 不等于 Microservices；QuantConnect LEAN 与 NautilusTrader 仅作为成熟系统参考，未据此选择框架、语言、部署或正式架构。
- **Lesson 0.7：** 量化金融不等同于 HFT，高频也不是个人系统的必然演进方向。Capital Scale、Investment Horizon、Trading Frequency、Latency Sensitivity、Instrument Coverage、Operational Criticality 与 Organizational Complexity 是不同约束；Market Impact、Liquidity、Capacity、Turnover 与 Transaction Costs 共同决定策略经济性和系统要求。个人投资者、资产管理机构、对冲基金、自营交易公司和做市商具有不同业务目标，Research Assistance、Decision Support、Semi-automated 与 Automated Trading 也代表不同自主程度。理解了 Front/Middle/Back Office、Technology 及研究治理的职责；个人投资者可能具有规模、期限和灵活性优势，但不保证 Alpha。Institutional-grade Quality 不等于 Institutional-scale Infrastructure；Investment ROI、Learning ROI 与 Total Cost of Ownership 应分别考虑，架构应随已验证需求演进。机构架构示例不构成已批准的设计、技术选型或 Engineering Milestone。

以上是概念教学与学习者确认的课程覆盖成果，不表示已经通过正式能力考核，也不表示所有相关数学模型、研究方法、延伸内容或工程实现均已掌握。

<a id="knowledge-checkpoint"></a>

## Phase 0 Knowledge Checkpoint — 阶段知识检查

学习者完成了覆盖全部七节 Lesson 的开放式问题。以下为实际评估记录，不使用虚构的考试分数；Mentor 已解释主要缺口，但尚未通过独立复测确认其完全消除。

| Lesson | Assessment |
| --- | --- |
| 0.1 | 正确理解量化金融不以实际交易为必要条件。 |
| 0.2 | 正确理解限价单未成交的原因；需进一步区分做市商、券商和交易场所的职责。 |
| 0.3 | 认识到 Feature、Signal、Backtesting 与仓位的重要性；完整策略规范仍需深化。 |
| 0.4 | 认识到历史收益的偶然性及风险的重要性；尚未充分说明 Beta、因子暴露与 Alpha 的关系。 |
| 0.5 | 正确识别 Survivorship Bias；未主动识别 Multiple Testing、Backtest Overfitting 及独立验证要求。 |
| 0.6 | 考虑到 Market Impact 与成交不确定性；未正确计算扣除未成交订单后的剩余交易需求，对跨环境共享逻辑与状态隔离仍不确定。 |
| 0.7 | 正确识别个人与机构系统在资金规模、延迟及复杂度上的差异；具体架构优先级仍可深化。 |

<a id="completion-summary"></a>

## Phase 0 Completion Summary — 阶段完成总结

Phase 0 的七节课程和 Knowledge Checkpoint 已完成，并由学习者确认。完成状态表示已经建立量化金融、市场、策略、收益、研究和系统的共同词汇与全景认知，不表示所有数学、实证研究或工程能力均已掌握。Phase 1 尚未开始；Phase Session 建议带着以下主题继续强化，由 Master Session 独立审查是否进入下一阶段。

| Reinforcement Topic | Follow-up |
| --- | --- |
| Alpha/Beta、风险溢价、因子暴露及收益归因 | Phase 1.4、1.6、1.7 |
| Multiple Testing、统计推断及独立验证 | Phase 1.5、4.7、4.8 |
| Target Position、Outstanding Order、Fill 与 Actual Position | Phase 5.1、6.2–6.6 |
| 完整策略定义及评价标准 | Phase 3.7–3.8 |
| 券商、交易所、做市商职责 | Phase 1.1、6.1 |
| Shared Logic / Isolated State | Phase 4.10、6.9 |
| 参数敏感性、执行成本与容量 | Phase 4–6 |

关键纠正包括：历史收益率较高不等于 Alpha 较高；增加实验数量不等于增加独立证据；目标 200 股、实际 140 股且存在有效未成交买单 40 股时，剩余未覆盖需求为 20 股；订单提交不改变实际持仓，Fill 才产生相应持仓变化；不同环境可以共享领域语义和核心逻辑，但不得共享可变金融状态。

**Mentor Recommendations for Master Session：** 保留 Phase 0–6 核心课程和 Phase 7 扩展边界，暂不调整核心顺序；Phase 1 增加实际金融计算与指标解释练习；后续研究继续使用简单、可解释的贯穿案例；逐步增加 Phase-level Knowledge Checkpoint 的应用题；延续当前 Repository 治理并控制 Roadmap 增长。Phase Session 建议进入 Phase 1，但这些建议尚未通过 Master Review，不构成已生效的课程修改。

<a id="deferred-knowledge-dependencies"></a>

## Deferred Knowledge Dependencies — 后续学习依赖

| Phase 0 已介绍的主题 | 正式学习节点 |
| --- | --- |
| Financial instruments and market mechanics | Phase 1.1 |
| Returns and time value of money | Phase 1.2 |
| Risk, correlation, covariance and tail risk | Phase 1.4 |
| Statistical inference, experiment design, hypothesis testing and economic rationale | Phase 1.5, 3.1 |
| Regression, coefficients and residuals | Phase 1.6 |
| CAPM, Alpha/Beta, risk premium and market efficiency | Phase 1.7 |
| Time-series dependence and stationarity | Phase 1.8 |
| Market data and price semantics | Phase 2 |
| Historical Universe and point-in-time data | Phase 2.2, 2.4 |
| Feature, Signal, Label and Forecast | Phase 3.2 |
| Cross-sectional momentum and trend following | Phase 3.3 |
| Mean reversion, statistical arbitrage and cointegration | Phase 3.4 |
| Fundamental and factor strategies | Phase 3.5 |
| Event-driven research | Phase 3.6 |
| Signal evaluation and strategy specification | Phase 3.7–3.8 |
| Execution assumptions and transaction costs | Phase 4.5 |
| Performance metrics and benchmarking | Phase 4.6 |
| Research bias and multiple testing | Phase 4.7 |
| Out-of-sample validation and walk-forward testing | Phase 4.8 |
| Experiment tracking and reproducibility | Phase 4.9 |
| Backtesting architecture and validation | Phase 4.10 |
| Portfolio accounting | Phase 5.1 |
| Portfolio construction and optimization | Phase 5.2–5.5 |
| Target portfolio and risk boundaries | Phase 5.5, 5.9 |
| Factor exposure, tail risk and return attribution | Phase 5.6–5.8 |
| Market microstructure and execution | Phase 6.1 |
| Order lifecycle and execution management | Phase 6.2–6.3 |
| Event-driven trading and state management | Phase 6.4–6.6 |
| Operational risk and paper trading boundaries | Phase 6.7–6.8 |
| End-to-end system architecture | Phase 6.9 |
| Financial Machine Learning | Phase 7A |

这些依赖沿用现有课程，不新增 Lesson，也不表示对应后续课程已经完成。

Carry、复杂衍生品定价和高频做市目前仅作为收益机制的概念介绍，不因此扩展核心课程范围。

[返回 Learning Roadmap](../../LEARNING_ROADMAP.md)
