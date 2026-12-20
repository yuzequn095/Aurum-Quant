# Aurum Quant — Learning & Exploration Roadmap

> Version: 1.0.4 · Status: Accepted
> 本文是课程目录、知识依赖及学习进度的统一信息源。长期目标、教学原则及协作方式见 [LEARNING_CHARTER.md](./LEARNING_CHARTER.md)。  
> 本路线已完成审阅并由学习者确认接受；它仍是学习与探索路线，不是已承诺的工程 Milestone 计划。

## 1. Curriculum Goal — 课程目标

通过学习、研究实验与渐进式架构探索，建设一套个人可以实际使用的量化研究与交易系统，覆盖可信金融数据、策略研究与科学评估、历史回测、投资组合管理、风险控制、模拟交易执行及交易核算的完整生命周期，并为未来 ML、AI 及实盘交易保留合理扩展边界。

- **核心课程（Core）**：Phase 0–6，建立完整研究至模拟交易的知识与系统闭环。
- **扩展课程（Extension）**：Phase 7A–7B，金融机器学习及金融智能工具应用；可根据需求提前或延期，不构成核心课程完成条件。
- **专题选修（Electives）**：有明确研究动机后再深入的领域，不作为核心课程的完成条件。

初始研究场景暂定为美股、日频或较低频、以历史行情为起点的系统化投资。可先采用简单的多头策略和有限的资产范围降低实验复杂度，不代表未来策略只能如此。

## 2. Knowledge Map — 整体知识地图

以下是教学分类，而非预先规定的软件模块或部署架构。

| Layer | Knowledge Domain | 对应课程 |
| --- | --- | --- |
| Foundations | Financial Markets & Instruments — 金融市场、资产和交易机制 | Phase 0–1、6 |
| Foundations | Mathematics, Statistics & Financial Modeling — 概率统计、时间序列、金融建模及优化 | Phase 1–5、7 |
| Research | Market Data — 数据语义、获取、质量、存储和复现 | Phase 2 |
| Research | Alpha & Strategies — 收益来源、信号、因子和研究假设 | Phase 3 |
| Research | Backtesting & Evaluation — 模拟、基准、研究验证和实验管理 | Phase 4 |
| Research | Portfolio & Risk — 资金分配、核算、风险、优化与归因 | Phase 5 |
| Engineering | Trading Systems & Financial Infrastructure — 订单、执行、对账、状态、可靠性 | Phase 6 |
| Extension | Financial Machine Learning — 特征、预测、模型评估与风险 | Phase 7A |
| Extension | Financial AI Applications — 金融研究辅助、工具接入与监督 | Phase 7B |

```mermaid
flowchart TD
    P0[Phase 0: Orientation] --> P1[Phase 1: Foundations]
    P1 --> P2[Phase 2: Market Data]
    P1 --> P3[Phase 3: Alpha Research]
    P2 --> P3
    P2 --> P4[Phase 4: Backtesting]
    P3 --> P4
    P1 --> P5[Phase 5: Portfolio & Risk]
    P4 --> P5
    P4 --> P6[Phase 6: Trading Systems]
    P5 --> P6
    P3 --> M[Phase 7A: Financial ML]
    P4 --> M
    P4 --> A[Phase 7B: Financial AI Applications]
    P5 --> A
```

数学统计、研究偏差、金融风险与数据质量贯穿所有阶段。Phase 4 会提前学习必要的现金、持仓及成交核算，Phase 5 再深入组合理论与风险管理。Phase 7A/7B 不依赖完整交易系统，可在其研究基础成熟后分支探索。

## 3. Recommended Learning Sequence — 推荐学习顺序

| Phase | Title | Key Outcome | Status |
| --- | --- | --- | --- |
| 0 | Quantitative Finance Orientation | 建立行业、研究及系统全景 | Completed |
| 1 | Financial Markets & Quantitative Foundations | 理解金融语义、收益风险与必要数学 | Not Started |
| 2 | Market Data & Exploratory Research | 理解可信金融数据及其时间语义 | Not Started |
| 3 | Alpha Research & Strategy Modeling | 将经济假设转化为可检验的信号 | Not Started |
| 4 | Backtesting & Scientific Evaluation | 建立可复现、无明显研究偏差的实验方法 | Not Started |
| 5 | Portfolio Construction & Risk Management | 将研究信号转化为受约束的组合决策 | Not Started |
| 6 | Trading Systems & Execution Infrastructure | 建立可靠的模拟交易生命周期 | Not Started |
| 7A | Financial Machine Learning | 理解并评估金融预测模型 | Deferred / Extension |
| 7B | Financial AI Applications | 理解金融智能工具的价值与边界 | Deferred / Extension |

推荐采用 Spiral Learning（螺旋式学习）：先理解完整生命周期，再围绕同一研究问题逐步增加资产范围、数据复杂度、策略假设、执行约束和工程要求。表中的先后关系是建议而非严格串行限制，不预设每个 Phase 的完成日期。

### Status Convention — 状态约定

- `[ ]`：Not Started（未开始）或尚未完成；进入当前课程后，在第 8 节记录具体位置。
- `[x]`：Completed（已完成，并经过学习者确认）。
- Deferred：主动延期；Pending Review：等待范围决策；In Progress：正在学习。
- Lesson ID（如 2.3）用于会话交接及引用；调整目录时尽量保留既有 ID，避免历史引用失效。

## 4. Curriculum — 课程详细目录

每个 Lesson 的描述是知识覆盖范围，不代表必须在单次回答中讲完。Phase Session 根据理解程度拆分课程，主动将教材、论文及开源系统中的相关知识融入教学，无需学习者提前阅读。

### Phase 0 — Quantitative Finance Orientation（量化金融导论）

**目标：** 理解量化金融与量化交易的区别、行业分工、完整研究生命周期及系统全景。建立后续学习的共同词汇，不提前做技术选型。

- [x] **0.1 What Is Quantitative Finance** — 学科全景；数理金融、资产定价、系统化投资、量化交易、金融工程、风险及执行研究的关系。
- [x] **0.2 Anatomy of Financial Markets** — 市场参与者、交易所、券商、基金、做市商；价格与流动性如何形成。
- [x] **0.3 Anatomy of a Quantitative Strategy** — Universe、Data、Hypothesis、Signal、Portfolio、Risk、Execution、Evaluation；规则策略与统计模型。
- [x] **0.4 Sources of Return** — 风险溢价、Alpha/Beta、行为偏差、市场摩擦；主要策略家族与收益来源。
- [x] **0.5 Quantitative Research Lifecycle** — 从观察、假设、数据、实验到验证与反馈；程序正确不等于研究有效。
- [x] **0.6 Anatomy of a Quantitative System** — 数据、信号、目标仓位、订单、成交、现金与持仓的概念边界；研究、回测及交易环境的关系。
- [x] **0.7 From Personal Research to Institutional Trading** — 个人投资者与机构系统的规模、频率、成本、组织分工及架构 Trade-offs。

**Learning Mode：** 概念教学、案例分析、流程图、知识讨论。

**Knowledge Checkpoint：** 能够以自己的语言解释一套量化研究与交易系统如何工作，以及每个核心组件为什么存在。

**Engineering Opportunity：** 无。此阶段不需要正式开发或制定新 Milestone。

### Phase 1 — Financial Markets & Quantitative Foundations（金融市场与量化基础）

**目标：** 建立金融语义和必要数学工具，能够解释收益、风险及简单统计证据。金融与数学结合学习，不要求先修完整大学数学课程。

- [ ] **1.1 Financial Instruments & Market Mechanics** — 股票、ETF、债券、期货、期权的基本收益结构；交易时段、订单类型、报价、撮合、流动性、结算及做空基本概念。衍生品暂不深入定价。
- [ ] **1.2 Time Value of Money & Returns** — 简单与对数收益、复利、折现、CAGR、分红与总收益；TWR/MWR 的用途与差异。
- [ ] **1.3 Probability & Random Variables** — 概率、条件概率、期望、方差、概率分布；用随机变量理解金融收益。
- [ ] **1.4 Financial Risk & Dependence** — 波动率、回撤、尾部风险、协方差与相关性；分散投资的直觉，历史估计的局限。
- [ ] **1.5 Statistical Inference** — 抽样、估计量、标准误、置信区间、假设检验、统计与经济显著性；独立同分布假设及其局限。
- [ ] **1.6 Regression & Linear Algebra Foundations** — 简单与多元回归、残差、系数解释、矩阵与向量、协方差矩阵；相关与因果的区别。
- [ ] **1.7 Asset Pricing & Market Efficiency** — 无套利直觉、CAPM、风险溢价、有效市场假说、Alpha/Beta、因子暴露、基准选择。
- [ ] **1.8 Time-series Foundations** — 时间依赖、平稳性、自相关、滚动窗口、价格与收益序列的差异；金融时间序列常见特征。

**Learning Mode：** 数学直觉与推导、手算案例、虚构或小型历史数据练习。

**Knowledge Checkpoint：** 能够计算和解释收益率、波动率、回撤、相关性与 Beta，理解这些指标的假设，并识别简单统计误用。

**Engineering Opportunity：** 可选的金融计算实验；不因课程需要立即创建正式指标库。

### Phase 2 — Market Data & Exploratory Research（金融数据与探索性研究）

**目标：** 理解市场数据的业务含义、质量和时间语义，探索从原始数据到可信研究输入的最小系统。

- [ ] **2.1 Market Data Types & Sources** — OHLCV、Trade、Quote、Tick、Order Book、基本面及参考数据；数据粒度、来源、授权与限制。
- [ ] **2.2 Instrument Identity & Trading Calendars** — 股票代码与稳定标识、交易所、时区、交易日历、停牌、上市退市及历史 Universe。
- [ ] **2.3 Corporate Actions & Adjustments** — 拆股、分红、合并、原始价格与复权价格、总收益；研究价格和模拟成交价格的区别。
- [ ] **2.4 Temporal Semantics & Point-in-time Data** — Event Time、Publication Time、Availability Time、数据修订、As-of Join；防止前视偏差和幸存者偏差。
- [ ] **2.5 Data Ingestion & Normalization** — 批量获取、增量更新、补录、分页、限流、重试；原始数据与标准化数据的边界。
- [ ] **2.6 Data Quality & Reproducibility** — 缺失、重复、异常值、覆盖范围、校验、数据来源、版本、研究快照及可复现性。
- [ ] **2.7 Financial Data Storage & Access** — 文件与数据库、行式与列式、分区、索引、时间序列访问；在单机需求下比较方案。
- [ ] **2.8 Exploratory Data Analysis (EDA)** — 收益分布、滚动统计、自相关、资产相关性、异常检测；分析过程中区分发现与验证。

**Learning Mode：** 实际数据样本、数据质量实验、数据流与存储架构讨论。

**Knowledge Checkpoint：** 能够解释一条历史行情或财务记录在何时、以什么含义可用于研究；设计最小数据获取与校验流程。

**Engineering Opportunity A — Market Data Foundation：** 讨论历史数据获取、原始与标准化存储、数据质量及可复现读取。暂不预设供应商、数据库、实时流或分布式基础设施。

### Phase 3 — Alpha Research & Strategy Modeling（超额收益研究与策略建模）

**目标：** 理解市场规律的潜在经济来源，把研究假设转化为信号并设计初步实证检验。不以寻找“必赚钱策略”为目标。

- [ ] **3.1 Hypothesis-driven Research** — 可证伪假设、经济逻辑、零假设、研究问题与实验设计；探索性分析与确认性分析。
- [ ] **3.2 Signals, Features & Forward Returns** — Signal、Feature、Label、Forecast、Target Position 的区别；信息可得性、预测期限及时间对齐。
- [ ] **3.3 Momentum & Trend Following** — 横截面动量与时间序列趋势、回看期与持有期、经济解释、反转及失效情形。
- [ ] **3.4 Mean Reversion & Statistical Arbitrage** — 均值回归假设、相对定价、配对关系；相关与协整的区别及基础检验（深入专题按需）。
- [ ] **3.5 Fundamental & Factor Strategies** — Value、Quality、Size、Low Volatility 等；风险因子与预测因子、财务数据可得性、多因子组合。
- [ ] **3.6 Event-driven Research** — 财报等事件、事件窗口、异常收益和 Event Study 基础；信息发布时间与执行可行性。
- [ ] **3.7 Signal Evaluation** — 横截面与时间序列评估、IC/Rank IC、分组收益、信号衰减、换手率、统计显著性、成本敏感性。
- [ ] **3.8 From Signal to Strategy** — Universe、规则、信号到仓位的映射、持有与退出条件、简单权重和基准；形成明确可检验的策略规范。

**Learning Mode：** 原理教学、论文中的关键研究方法、简单数据实验及策略假设讨论。

**Knowledge Checkpoint：** 能独立定义一个可被证伪的研究假设、可计算信号、未来收益标签与评估标准，指出潜在偏差。

**Engineering Opportunity：** 可以建立轻量研究工作区与实验规范；暂不要求通用策略框架。动量作为第一个候选研究案例，不意味着预先认可其有效性。

### Phase 4 — Backtesting & Scientific Evaluation（回测与科学评估）

**目标：** 理解回测究竟在模拟什么、何时可信，以及两类常见回测方法的设计边界。

- [ ] **4.1 Backtesting as a Model of the Past** — 历史模拟、时间推进、信息集、决策与成交时点、假设及限制；基准策略与对照实验。
- [ ] **4.2 Vectorized Backtesting** — 向量化信号、仓位与收益计算；适用场景、计算效率、时间对齐及状态依赖的局限。
- [ ] **4.3 Trading Simulation & Accounting Basics** — 现金、持仓、订单、成交、费用、估值、盈亏及权益曲线的最小核算模型；现金与仓位约束。
- [ ] **4.4 Event-driven Backtesting** — 模拟时钟、事件序列、订单生命周期、模拟成交与状态更新；与向量化结果对照。
- [ ] **4.5 Transaction Costs & Execution Assumptions** — 佣金、买卖价差、滑点、流动性、部分成交、市场冲击、调仓时点、适用时的融资及借券成本。
- [ ] **4.6 Performance Metrics & Benchmarking** — 总收益、CAGR、Sharpe、Sortino、Drawdown、Turnover、相对收益、风险调整表现及指标局限。
- [ ] **4.7 Research Bias & Overfitting** — Look-ahead、Survivorship、Data Leakage、Selection Bias、Multiple Testing、参数搜索与过拟合；研究自由度。
- [ ] **4.8 Out-of-sample & Robustness Testing** — 时间顺序切分、Walk-forward、重叠标签、Bootstrap/Monte Carlo 基础、参数敏感性、不同市场状态及成本情景；避免反复窥视测试集。
- [ ] **4.9 Experiment Tracking & Reproducibility** — 数据快照、代码版本、策略参数、随机性、模拟配置、运行记录及结果比较。
- [ ] **4.10 Backtesting Architecture & Validation** — 数据、策略、模拟、核算、评价的职责边界；最小实现、测试不变量、手算用例、成熟引擎设计及替代方案比较。

**Learning Mode：** 受控模拟、正确与错误回测对照、数学验证、实验结果 Review、成熟引擎架构分析。

**Knowledge Checkpoint：** 能够设计并验证无明显前视偏差的最小回测，解释其收益和风险来源、成交假设与可信度；能够复现实验并解释失败结果。

**Engineering Opportunity B — Research & Backtesting Environment：** 讨论研究环境、回测引擎、评估及实验复现能力；不强求同时实现全部回测范式，优先以真实研究需求决定工程范围。

### Phase 5 — Portfolio Construction & Risk Management（投资组合与风险管理）

**目标：** 理解预测与投资决策的区别；从单资产研究演进至多资产的资金分配、风险约束、核算及再平衡。

- [ ] **5.1 Portfolio State & Accounting** — 现金、持仓、成本基础、已实现/未实现盈亏、市值、NAV、资金流与公司行为；真实账户、模拟持仓和目标组合的区别。
- [ ] **5.2 Asset Allocation & Portfolio Returns** — 资产权重、等权、市值权重、目标敞口、组合收益、时间加权和资金加权收益；基准组合。
- [ ] **5.3 Modern Portfolio Theory** — 协方差矩阵、分散投资、均值方差模型、有效前沿、无风险资产及模型假设。
- [ ] **5.4 Portfolio Optimization** — 目标函数、约束、凸优化直觉、估计误差、正则化；比较简单权重与优化权重，而非默认优化更好。
- [ ] **5.5 Position Sizing & Rebalancing** — 风险预算、波动率调整、持仓限制、目标仓位、调仓阈值、换手与交易成本。
- [ ] **5.6 Risk Exposure & Risk Models** — 总敞口、净敞口、杠杆、集中度、市场/行业/因子暴露、协方差和因子风险模型。
- [ ] **5.7 Tail Risk & Stress Testing** — VaR、Expected Shortfall、历史与假设情景、流动性风险、回撤限制；风险模型失效与相关性变化。
- [ ] **5.8 Performance & Risk Attribution** — 收益来自市场、因子还是个别选择；基本收益归因、风险贡献、成本归因及估计局限。
- [ ] **5.9 Portfolio & Risk Architecture** — 目标组合、组合核算、风险策略及再平衡的职责；交易前/交易后风险检查与状态不变量；研究系统和账户管理的边界。

**Learning Mode：** 数学推导、组合模拟、多资产回测、风险情景及领域建模。

**Knowledge Checkpoint：** 能从多个信号生成受约束的组合决策，解释组合权重与风险暴露，验证资金及持仓核算正确性。

**Engineering Opportunity C — Portfolio & Risk Analytics：** 讨论组合核算、资金分配、风险分析及风险约束。评估与原 Aurum 账户功能的联系，但不预先要求两个 Repository 集成。

### Phase 6 — Trading Systems & Execution Infrastructure（交易系统与执行基础设施）

**目标：** 将已定义的投资决策转化为可追踪、可恢复、风险受控的模拟交易。掌握金融业务对后端及分布式设计的实际约束。

- [ ] **6.1 Market Microstructure & Execution** — 订单簿、报价、价差、订单类型、撮合、交易时段、流动性及执行成本；交易与结算的区别；基本执行算法及适用场景。
- [ ] **6.2 Orders & Order Lifecycle (OMS)** — 订单标识、提交、接受、拒绝、部分成交、撤销、修改、终态与不确定状态；状态机及不变量。
- [ ] **6.3 Execution Management (EMS) & Broker Integration** — 订单路由、执行反馈、券商 API 语义、限流、认证；模拟与实盘环境的区别。
- [ ] **6.4 Event-driven Trading & Market Data Flow** — 市场事件、策略事件、订单与成交事件、调度、时钟；事件排序、重复、乱序及延迟；批处理与实时模式。
- [ ] **6.5 Trading State & Reconciliation** — 现金、持仓、订单、成交、券商状态、账本与快照；对账、差异处理和状态权威来源。
- [ ] **6.6 Idempotency, Failure & Recovery** — 超时、重试、重复下单、部分失败、断线重连、重启恢复、持久化及一致性；比较最小单机与分布式实现。
- [ ] **6.7 Trading Risk & Operational Controls** — 交易前限制、交易后监控、陈旧数据处理、异常停机、手动干预、凭据安全、日志审计及可观测性。
- [ ] **6.8 Paper Trading & Environment Boundaries** — 模拟券商、实时或回放行情、模拟成交限制、研究/回测/模拟环境复用与差异；不要将模拟盈利或成交质量视为实盘保证。
- [ ] **6.9 End-to-end Lifecycle & Architecture Review** — 串联数据、研究、组合、风险、订单、成交、核算及评价；故障演练、对账及可重复运行；个人系统向实盘演进的条件与额外风险。

**Learning Mode：** 状态机、时序图、故障注入、开源交易系统架构分析、模拟交易实验。

**Knowledge Checkpoint：** 能够独立设计可靠的模拟交易生命周期，并解释网络故障、订单重复、部分成交及状态不一致的处理原则。

**Engineering Opportunity D — Paper Trading Infrastructure：** 讨论模拟交易及完整研究到交易闭环；不要求实盘下单、大规模分布式系统或高频基础设施。

### Phase 7A — Financial Machine Learning（金融机器学习，扩展）

**目标：** 在可信的数据和研究方法基础上，研究统计学习如何改善信号、预测或风险估计，以及模型复杂度是否值得引入。可在 Phase 4 后分支开展，组合相关课题需相应 Phase 5 基础。

- [ ] **7A.1 ML Problem Formulation in Finance** — 预测收益、排名、分类、风险估计；低信噪比、非平稳性、数据依赖性、评价目标与可交易性。
- [ ] **7A.2 Financial Feature Engineering & Labeling** — 时间序列及横截面特征、预测期限、标签构造、归一化及特征可得时间；防止泄漏。
- [ ] **7A.3 Baseline Models & Regularization** — 线性及逻辑回归、正则化、偏差与方差；与简单规则策略和非 ML 基准比较。
- [ ] **7A.4 Nonlinear & Time-series Models** — 树模型、集成学习、传统时间序列模型及神经网络的适用条件；根据研究需求选择深度。
- [ ] **7A.5 Financial Model Validation** — 时间顺序验证、重叠样本、Purging/Embargo 的适用情况、调参、多重检验、模型漂移与成本后的策略表现。
- [ ] **7A.6 Model-to-Strategy & Lifecycle** — 将预测转化为信号和组合、模型版本、训练/推理边界、特征一致性、监控及可解释性；必要的 ML 系统扩展。

**Learning Mode：** 统计学习、基线对照实验、模型评估与架构边界讨论。

**Knowledge Checkpoint：** 能够判断某 ML 模型是否在可信实验中提供了超过简单基准的有意义增益，而不只比较训练或预测准确率。

**Engineering Opportunity E1（可选）— ML Research Capabilities：** 仅在具体模型或研究需求明确后设计特征、训练、推理及实验管理能力。

### Phase 7B — Financial AI Applications（金融 AI 应用，扩展）

**目标：** 理解 AI 如何帮助量化研究、证据整理和工具使用，而不是建设一个与金融需求无关的通用 Agent 平台。

- [ ] **7B.1 Financial Research Workflows & AI Use Cases** — 文献研究、假设生成、数据分析、实验编排、结果总结；确定性金融计算与概率性语言模型的边界。
- [ ] **7B.2 Research Tool Integration** — 数据、回测、风险分析及实验记录的工具接口；权限、可追溯性与研究结果复现。
- [ ] **7B.3 AI Evaluation & Human Oversight** — 幻觉、错误证据、研究泄漏、重复试验偏差、Agent Eval、人工审核和操作权限；不默认开放实盘下单。

**Learning Mode：** 金融应用案例、工具边界、评估和小型工作流实验。

**Knowledge Checkpoint：** 能够区分 AI 可以提高效率的研究步骤与必须由确定性工具和严格验证保证正确的步骤。

**Engineering Opportunity E2（可选）— Intelligent Research Integration：** 为成熟量化能力提供受控的研究工具接入。

**范围边界：** Aurum Quant 保留金融 AI 应用及量化系统接入知识。通用 Agent 记忆、模型通信、多 Agent 编排、长期任务调度及 General-purpose Agent Infrastructure 属于独立的深入专项学习方向，不在本路线中建设通用 Agent 平台。

## 5. Cross-cutting Learning Tracks — 并行学习主线

以下内容不另外设置需要全部完成的先修课程，按实际问题融入各 Lesson。

| 主线 | 重点及引入节点 |
| --- | --- |
| Probability & Statistics | Phase 1 基础；Phase 3–4 深入假设检验、相关性、估计误差、多重检验、非独立样本 |
| Time-series & Econometrics | Phase 1–3 平稳性、自相关、回归与滚动统计；Phase 4/7 验证与高级模型 |
| Linear Algebra & Optimization | Phase 1 基础矩阵；Phase 5 协方差矩阵、目标函数、约束与凸优化 |
| Simulation & Numerical Methods | Phase 4–5 模拟、Bootstrap、Monte Carlo、数值稳定性与可验证计算 |
| Scientific Research | Phase 0–7 全程：数据质量、经济逻辑、实验偏差、可复现性、负面结果 |
| Software Architecture | Phase 2 数据；Phase 4 模拟及评估；Phase 5 状态核算与风险；Phase 6 执行及可靠性 |
| Financial Safety & Data Governance | 全程：数据许可、凭据、安全边界、模拟假设、审计与风险控制 |

## 6. Research & Engineering Opportunities — 研究与工程机会

### 6.1 Progressive Research Thread

贯穿式研究问题：个人投资者能否使用公开可获得的美股历史数据，建立具有可信研究证据及明确风险约束的系统化投资策略？不预设策略能盈利或跑赢市场。

| Research Iteration | Learning Purpose | Suggested Phase |
| --- | --- | --- |
| R1 — Buy & Hold | 收益、风险指标、基准及价格语义 | 1–2 |
| R2 — Single-asset Strategy | 信号、时间对齐、简单回测及成本 | 3–4 |
| R3 — Multi-asset Research | 横截面排名、Universe、因子研究与多资产评估 | 3–4 |
| R4 — Portfolio Strategy | 资金分配、组合核算、约束、再平衡 | 5 |
| R5 — Robustness & Validation | 样本外、参数敏感性、市场状态、成本与统计验证；贯穿 R2–R4 | 4–5 |
| R6 — Paper Trading | 订单执行、成交、核算、状态恢复及对账 | 6 |
| R7 — ML / AI Extension（可选） | 验证模型或研究自动化的增量价值 | 7 |

这些研究迭代是建议的学习案例，不是正式 Milestone。允许根据数据质量或研究结果改变策略、缩减范围，或停止无证据支持的方向。

### 6.2 Candidate Engineering Objectives

| ID | Candidate | Learning Gate | 关键验证内容 |
| --- | --- | --- | --- |
| EO-A | Market Data Foundation | Phase 2：理解数据语义及质量 | 可复现数据获取、校验、时间对齐 |
| EO-B | Research & Backtesting Environment | Phase 4：理解回测及验证 | 时间推进、模拟与核算正确性、成本、基准、实验复现 |
| EO-C | Portfolio & Risk Analytics | Phase 5：理解资金分配与风险 | 组合目标、风险限制、核算不变量、再平衡 |
| EO-D | Paper Trading Infrastructure | Phase 6：理解订单与状态系统 | 订单与成交生命周期、故障恢复、风险检查及对账 |
| EO-E1 | ML Research Capabilities（可选） | Phase 7A：可靠的模型验证 | 特征时间语义、模型基准、样本外表现 |
| EO-E2 | Intelligent Research Integration（可选） | Phase 7B：明确金融 AI 需求 | 工具可验证性、结果追溯、权限与人工监督 |

进入工程目标前先确认：知识是否足够、需求是否真实且可复用、是否有更轻量的实验方案、如何验收。Coding Agent 负责根据实际 Repository 确定实现细节；本目录不指定技术栈、文件结构、接口或开发周期。

## 7. Deferred Topics & Reference Strategy — 延期专题与教学参考

### 7.1 Deferred / Elective Topics

| 专题 | 当前处理 | 重新引入条件 |
| --- | --- | --- |
| Derivatives Pricing & Hedging | 了解期权、期货基本机制；延期随机微积分、伊藤引理、Black-Scholes、PDE 等深入定价 | 出现衍生品策略或对冲研究需求 |
| Fixed Income & Interest Rate Models | 基础工具认知，不深入利率期限结构和债券模型 | 研究多资产配置、固定收益或利率风险 |
| Market Making & HFT | 理解流动性和订单簿基础；延期库存模型、低延迟工程 | 明确研究做市或高频策略 |
| Advanced Econometrics | 协整、波动率模型、贝叶斯等按需扩展 | 具体策略或风险模型需要 |
| Deep Learning & Reinforcement Learning | 非核心；先建立简单模型与可信评估 | 基线不足，且存在明确可验证任务 |
| Alternative Data | 暂缓昂贵或复杂的另类数据 | 基础市场数据不足以研究具体假设 |
| Distributed / Streaming Infrastructure | 暂不预建 Kafka、Spark、分布式数据库、复杂 Feature Store 等 | 单机资源、延迟或可靠性成为真实瓶颈 |
| General-purpose Agent Infrastructure | 作为独立的深入专项学习方向；Aurum Quant 仅保留金融应用与系统集成边界 | 明确跨领域的 Agent 系统需求后，在专项路线中开展 |
| Live Trading & Cloud Production | 核心课程只覆盖模拟交易；了解未来扩展条件 | 完整验证后由学习者另行决定，并评估安全、运营、合规及成本 |

### 7.2 Instructor Reference Pool（教师参考，不是学生阅读清单）

以下是此前讨论过的候选参考来源。教学 Agent 应在实际讲授具体 Lesson 时确认相关章节、论文、内容或当前技术文档的版本与可访问性，将知识融入教学并注明出处，不要求学习者提前阅读，不以无法核实的章节或引用充当证据。

| Reference | 用途 |
| --- | --- |
| Ernest P. Chan — *Quantitative Trading* | 个人量化研究、策略与回测导论 |
| Larry Harris — *Trading and Exchanges* | 市场微观结构、订单、流动性与执行成本 |
| MIT OCW — 15.401 Finance Theory I | 金融理论、资产定价与投资组合基础 |
| James et al. — *An Introduction to Statistical Learning* | 回归、统计学习、模型选择与评价 |
| Antti Ilmanen — *Expected Returns* | 风险溢价、因子与不同收益来源 |
| Fama & French — *Common Risk Factors in the Returns on Stocks and Bonds*；Kenneth R. French Data Library | 因子定价理论、实证数据及研究方法 |
| Bailey et al. — *The Probability of Backtest Overfitting* | 多重实验、策略选择与回测过拟合 |
| Marcos López de Prado — *Advances in Financial Machine Learning* | 金融模型验证、标签、回测偏差及进阶方法；需结合其他证据判断适用性 |
| Georgia Tech — CS 7646 Machine Learning for Trading | 数据分析、组合与机器学习应用 |
| QuantConnect LEAN | 量化引擎组件划分、研究至执行流程 |
| NautilusTrader | 事件驱动交易、状态、模拟与实盘环境边界 |

参考来源可增删，开源系统用于比较架构思想，不代表指定依赖或要求使用其框架。

## 8. Learning Progress & Session Handoff — 学习进度与会话交接

本节与课程目录中的复选框共同承担学习进度管理职责，不另建 `LEARNING_PROGRESS.md`。保持内容简洁，只保存下一位 Agent 必须知道的状态；详细笔记及实验结果可链接到 Repository 中相应文件。

### 8.1 Current Checkpoint — 当前检查点

| Field | Current State |
| --- | --- |
| Roadmap Version | 1.0.4 — Accepted |
| Governance Session | Phase 0 Session — Master Session handoff pending |
| Current Phase | Phase 0 — Quantitative Finance Orientation |
| Phase Status | Completed |
| Completed Lessons | 7 / 7 |
| Last Completed Lesson | 0.7 — From Personal Research to Institutional Trading |
| Knowledge Checkpoint | Completed — reviewed, with knowledge gaps documented |
| Next Phase | Phase 1 — Financial Markets & Quantitative Foundations |
| Phase 1 Status | Not Started |
| Next Lesson | 1.1 — Financial Instruments & Market Mechanics |
| Next Action | Return to Master Session for Phase 0 Completion Review |
| Active Engineering Objective | None |
| Research Experiments | None — conceptual examples only |
| Mentor Recommendation | Ready to Advance, with documented reinforcement topics |
| Blocking Learning Questions | None |
| Master Session Review | Pending |
| Open Governance Questions | 见第 8.2 节；保留至 Master Session Review |

#### Confirmed Learning Outcomes — 已确认学习成果

- **Lesson 0.1：** 建立了量化金融的学科全景：金融处理时间、不确定性与资源配置；Quantitative Finance、Mathematical Finance、Financial Engineering、Quantitative Trading 与自动化执行相互关联但不等同。系统化投资将主观判断转化为明确、可检验、可追溯的模型与规则；Prediction Objective 与 Investment Objective、Empirical Validity 与 System Correctness 必须分别评价，严谨的否定结果同样有效。Aurum Quant 需要并行培养 Scientific、Financial 与 Engineering Thinking。
- **Lesson 0.2：** 理解了市场的资本配置、价格发现、流动性、风险转移与信息聚合功能，以及 Primary/Secondary Market、Venue、Broker、Dealer、Counterparty 的职责差异。价格不等同于内在价值；Bid、Ask、Last、Mid、Adjusted 与 Execution Price 具有不同语义。成交和价格变化需结合交易主动性、报价、深度与信息解释；流动性包含 Tightness、Depth、Immediacy 与 Resiliency。Market Maker 承担库存、逆向选择与运营成本；Execution、Clearing、Settlement、Custody 以及 Signal、Target Position、Order、Fill、Position、Cash 均应保持清晰领域边界。建模深度由策略、资金规模、频率与研究目标决定。
- **Lesson 0.3：** 完整量化策略是具有目标、信息输入、决策规则、风险约束和评价机制的投资决策过程，而非单一预测模型。Universe、Data、Hypothesis、Signal、Portfolio、Risk、Execution 与 Evaluation 共同定义策略；Universe 本身会影响收益、风险、成本与可交易性，Dynamic Universe、Point-in-time Data 及当时的信息可得性决定历史研究是否有效。Feature、Factor Score/Return/Exposure、Label、Forecast、Signal、Portfolio Target 与 Order 具有不同语义；Signal 不等于目标组合或订单，正向 Signal 仍可能因调仓产生卖单，相同 Signal 也可因组合构建而产生不同收益和风险。Data Frequency、Signal Frequency、Forecast Horizon 与 Rebalancing Frequency 是不同时间维度；评价需区分 Signal、Strategy、Portfolio 与 Execution，并分别验证 Statistical Significance、Economic Significance 和 Tradability。Risk Management 覆盖组合、流动性、模型、执行与运营风险，不止止损。Rule-based、Statistical Model 和 ML 是可组合的方法，不是完整策略或必须对应独立软件模块。虚构的 Monthly Cross-sectional Momentum 案例仅用于串联 Universe、Feature、Signal、Target、Risk、Order、Fill、Cash、Position 与 NAV；QuantConnect LEAN 仅用于理解 Separation of Concerns，未选定框架、参数或证明策略有效。
- **Lesson 0.4：** 市场整体收益不必为零和，但相对基准的超额收益具有竞争性；潜在收益来源包括经济增长、风险补偿、信息优势、行为偏差、市场摩擦与金融中介服务，Luck 不是可靠的预期收益来源。Risk Premium 是预期补偿而非保证收益，并非所有风险都有正的市场补偿；Systematic 与 Idiosyncratic Risk、Beta 与总体风险、跑赢基准与模型依赖的 Alpha 均须区分。CAPM 与包含市场、规模、价值、动量等暴露的 Factor Model 是解释收益的基准但有假设与局限；单期风险调整后超额收益或正 Alpha 不能自动证明长期能力。EMH、Information Costs、Grossman–Stiglitz、Limits to Arbitrage 与 Joint Hypothesis Problem 共同说明市场竞争和异常收益解释的边界。Behavioral Finance 提供 Underreaction、Overreaction、Momentum 与 Reversal 的候选机制，但不是已证实的普遍规律；Cross-sectional/Time-series Momentum 和不同尺度下的 Mean Reversion 需区分，Statistical Arbitrage 通常也不是严格无风险套利。策略研究应同时检验 Economic Rationale、Empirical Evidence、Economic Value 与 Implementability，并考虑 Alpha Decay、Crowding、Regime Change、Capacity、Research Bias 与 Tail Risk。Momentum、Trend Following、Mean Reversion、Statistical Arbitrage/Pairs、Value & Quality、Event-driven、Carry 和 Market Making 仅完成概念介绍，尚未验证盈利能力或形成正式研究实验；个人投资者可能具有规模、期限和灵活性优势，但这不保证 Alpha。
- **Lesson 0.5：** 建立了从 Market Observation、Hypothesis、Data Preparation、Experimental Design、Signal Research、Strategy Backtesting、Validation 到 Research Decision 的完整研究生命周期，以及研究与模拟交易之间的反馈关系。System Correctness、Historical Performance、Empirical Validity、Economic Viability 与未来有效性不能相互替代；Hypothesis-driven/Data-driven、Exploratory/Confirmatory Research 也需区分，发现数据不能同时充当独立验证证据。Falsifiability、Null Hypothesis、Economic Rationale、Benchmark、Baseline 与 Ablation Study 用于形成可检验研究；Look-ahead、Survivorship、Overfitting、Multiple Testing 和 Research Degrees of Freedom 是主要风险。In-sample/Out-of-sample、Chronological Split、Walk-forward、Parameter Sensitivity 与 Robustness Testing 各有适用边界；Statistical Significance、Economic Significance 与 Tradability 需分别评价。Reproducibility、Experiment Tracking 和 Negative Results 支持 Advance、Revise、Reject 或 Defer 等研究决策。AI 可提高效率但不会自动增加独立证据，缺乏治理的自动化可能放大过拟合；Paper Trading 提供前向和运行流程证据，但不保证实盘表现。
- **Lesson 0.6：** 建立 Financial Decision Loop（Observe → Decide → Act → Update → Feedback），理解 Market Data、Research、Signal、Portfolio、Risk、OMS、EMS、Accounting、Evaluation 与 Monitoring 的职责，以及 Market Data → Feature → Signal → Portfolio Target → Order → Fill → Position/Cash 的领域边界。Desired State 与 Actual State 不同；Target Position、Current Position 和 Outstanding Orders 必须共同解释，正向 Signal 不一定产生买单，已提交订单也不等于成交。订单可部分成交且与 Fill 为一对多关系，现金、持仓与 NAV 应按实际金融事件更新。Investment Risk 与 Operational Risk 贯穿组合构建、交易前、执行中和交易后；Event/Command、Idempotency、Order Identity 与 Reconciliation 对可靠金融状态尤为重要。Research Evaluation、Investment Evaluation 与 Operational Monitoring，以及 Research、Backtesting、Paper、Live Trading 的目的、时钟、数据、执行和账户状态均须区分。Shared Core / Isolated State、Ports and Adapters、DDD 与 Event-driven Architecture 提供概念工具，但 Logical Modularity 不等于 Microservices；QuantConnect LEAN 与 NautilusTrader 仅作为成熟系统参考，未据此选择框架、语言、部署或正式架构。
- **Lesson 0.7：** 量化金融不等同于 HFT，高频也不是个人系统的必然演进方向。Capital Scale、Investment Horizon、Trading Frequency、Latency Sensitivity、Instrument Coverage、Operational Criticality 与 Organizational Complexity 是不同约束；Market Impact、Liquidity、Capacity、Turnover 与 Transaction Costs 共同决定策略经济性和系统要求。个人投资者、资产管理机构、对冲基金、自营交易公司和做市商具有不同业务目标，Research Assistance、Decision Support、Semi-automated 与 Automated Trading 也代表不同自主程度。理解了 Front/Middle/Back Office、Technology 及研究治理的职责；个人投资者可能具有规模、期限和灵活性优势，但不保证 Alpha。Institutional-grade Quality 不等于 Institutional-scale Infrastructure；Investment ROI、Learning ROI 与 Total Cost of Ownership 应分别考虑，架构应随已验证需求演进。机构架构示例不构成已批准的设计、技术选型或 Engineering Milestone。

以上是概念教学与学习者确认的课程覆盖成果，不表示已经通过正式能力考核，也不表示所有相关数学模型、研究方法、延伸内容或工程实现均已掌握。

#### Phase 0 Knowledge Checkpoint — 阶段知识检查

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

#### Phase 0 Completion Summary — 阶段完成总结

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

#### Deferred Knowledge Dependencies — 后续学习依赖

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

### 8.2 Ongoing Governance Questions — 持续观察问题

Learning Charter 与 Learning Roadmap 已完成审阅并接受，不再需要 Master Session v2 Review。Phase 0–6 为核心课程；Phase 7A 与 7B 为扩展课程，不构成核心毕业条件。Machine Learning Platform 与 General-purpose Agent Infrastructure 分别进入更深入的专项学习；Aurum Quant 保留金融 ML、金融 AI 应用及系统集成边界。以下问题用于后续持续观察与必要时调整，不是继续当前 Lesson 的前置条件：

- [ ] **Q1 — Curriculum Scope：** 核心课程是否存在遗漏、重复或过度深入的内容？Phase 0 与 Phase 1 的概览和正式教学边界是否合理？
- [ ] **Q2 — Sequence & Dependencies：** 推荐顺序是否适合有软件工程经验、尚无系统量化背景的学习者？是否应提前开展更小的端到端研究实验？
- [x] **Q3 — AI Boundary：** Financial AI Applications 保留为 Quant 扩展专题；通用 Agent 及相关基础设施作为独立的深入专项学习方向。
- [ ] **Q4 — Mathematics Depth：** 数学和统计知识是否足以支撑严谨研究，且不引入当前不必要的复杂度？
- [ ] **Q5 — Core System Boundary：** 核心终点已确认为完整模拟交易闭环；继续观察金融核算、数据治理、风险与运营可靠性的课程深度是否充分。
- [ ] **Q6 — Repository & Governance：** 两份核心文档、按 Phase 分会话、Roadmap 内记录进度的方式是否足够轻量且可持续？

### 8.3 Checkpoint Update Protocol — 更新协议

在 Lesson 完成、Phase 完成或切换 Session 时，根据学习者确认更新以下内容：

1. 更新对应 Lesson 复选框、Phase 状态和第 8.1 节当前检查点。
2. 记录关键 Mental Model、尚未解决的问题、需要复习的知识及实际研究结果；不将阅读或讨论过等同于已经掌握。
3. 记录已确认的 Engineering Objective、验收情况及相关文档或实验链接（如有）。
4. 记录路线变动及理由，保留重要的历史 Lesson ID；不虚构学习进度或 Repository 修改记录。
5. 说明下一位 Session 应从哪里开始、哪些先修知识已掌握、哪些问题仍需处理。

Phase 完成以 Knowledge Checkpoint 和学习者确认作为判断依据，而非课时、行数或是否完成所有候选开发。课程状态与工程状态分开记录。

Conceptual Teaching 是每个 Lesson 的核心。Open Discussion、思考题和单节 Lesson Knowledge Check 均为可选内容，不阻碍进入下一节 Lesson；学习者明确要求进入下一节 Lesson，即确认当前 Lesson 完成，无需额外考试或二次确认。该确认不等同于通过所有可选检查或掌握全部延伸内容，后续仍可回顾。Phase-level Knowledge Checkpoint、Completion Summary 与 Master Session Review 继续保留。Phase Session 应主动识别 Repository 同步节点，并提供可直接交给 Coding Agent 的更新 Prompt。

### 8.4 Handoff Log — 交接记录

#### Handoff 001 — Initial Curriculum Draft

- **Session:** Master v1
- **Status:** 初始路线及教学合作原则已讨论；核心课程尚未正式开始。
- **Confirmed Direction:** 独立 Aurum Quant Repository（暂定名）；以完整个人量化研究至模拟交易系统为目标；以学习价值及可信研究为先；教学直接整合外部参考；Roadmap 同时维护进度。
- **Draft Decisions:** Phase 0–6 为核心；Phase 7 为扩展；日频/较低频美股作为初始研究场景；通用 Agent Infrastructure 独立与否待审阅。
- **Engineering Status:** 无已批准的新 Engineering Objective；无本轮正式实验或实现记录。
- **Next Action:** 将本文件和 `LEARNING_CHARTER.md` 交由 Master Session v2 独立 Review，讨论修订，确认课程范围后开启 Phase 0 Session。

#### Handoff 002 — Phase 0 — Checkpoint after Lesson 0.2

- **Session:** Phase 0 Session
- **Status:** In Progress
- **Completed Lessons:** 0.1, 0.2
- **Key Learning Outcomes:** 量化金融学科全景、金融市场结构、价格形成、流动性及交易生命周期；相关内容为概念课程覆盖，不代表后续数学、研究或工程主题均已掌握。
- **Confirmed Decisions:** Open Discussion、思考题及单节 Knowledge Check 为可选内容；学习者明确进入下一 Lesson 即确认当前 Lesson 完成；Phase 0–6 为核心课程，Phase 7A/7B 为扩展课程；不再需要 Master Session v2 Review。
- **Engineering Status:** None
- **Research Status:** None — conceptual examples only
- **Blocking Questions:** None
- **Next Action:** Begin Lesson 0.3 — Anatomy of a Quantitative Strategy

#### Handoff 003 — Phase 0 — Checkpoint after Lesson 0.4

- **Session:** Phase 0 Session
- **Status:** In Progress
- **Completed Lessons:** 0.1–0.4
- **Key Learning Outcomes:** 量化策略的组成、研究与投资决策的区别、收益来源、Alpha/Beta、风险溢价、市场效率、行为金融、套利限制及主要策略家族。
- **Confirmed Decisions:** 沿用现有 Charter 与 Roadmap；无新增治理或课程范围决策。
- **Engineering Status:** None
- **Research Status:** None — conceptual examples only
- **Blocking Questions:** None
- **Next Action:** Begin Lesson 0.5 — Quantitative Research Lifecycle

#### Handoff 004 — Phase 0 — Checkpoint after Lesson 0.6

- **Session:** Phase 0 Session
- **Status:** In Progress
- **Completed Lessons:** 0.1–0.6
- **Key Learning Outcomes:** 科学研究生命周期、研究偏差与验证方法、研究可复现性、量化系统核心组件、金融领域模型、交易状态与核算、研究/回测/交易环境边界。
- **Confirmed Decisions:** 沿用现有 Charter 与 Roadmap；无新增课程范围或工程架构决策。
- **Engineering Status:** None
- **Research Status:** None — conceptual examples only
- **Blocking Questions:** None
- **Next Action:** Begin Lesson 0.7 — From Personal Research to Institutional Trading

#### Handoff 005 — Phase 0 Completion & Master Session Review

- **Session:** Phase 0 Session
- **Status:** Completed — Master Review Pending
- **Completed Lessons:** 0.1–0.7
- **Knowledge Checkpoint:** Completed and reviewed
- **Key Learning Outcomes:** 量化金融全景、市场机制、策略组成、收益来源、科学研究生命周期、量化系统架构及个人与机构系统的差异。
- **Knowledge Gaps:** Alpha/Beta、研究独立验证、交易状态管理及跨环境状态隔离。
- **Mentor Recommendation:** Ready to Advance with reinforcement topics.
- **Engineering Status:** None
- **Research Status:** None — conceptual examples only
- **Curriculum Changes:** None; teaching workflow changes already recorded in v1.0.1.
- **Next Action:** Return to Master Session for independent review before starting Phase 1.

未来每次交接可追加一个简短条目；较长的学习总结应另存为笔记并在这里链接，避免目录膨胀。

### 8.5 New Session Bootstrap Prompt — 新会话启动模板

```text
你是 Aurum Quant 的 Phase Session / 教学 Agent。

请先读取 Aurum Quant Repository 中最新的 LEARNING_CHARTER.md 和
LEARNING_ROADMAP.md（包括当前检查点、未解决问题、交接记录及必要的关联文档）。
以 Repository 中经确认的信息为 Source of Truth，不假设能完整恢复旧 Session。

确认当前 Phase、Lesson、已完成知识和下一步，遵循 Charter 的教学原则。
主动将经过核实的教材、论文、课程和开源系统知识融入教学，无需我提前阅读。
不要在理解领域问题之前直接制定开发任务，不默认写代码或修改 Repository。
如果存在文件访问限制、版本冲突或进度不一致，请明确指出。
根据最新检查点继续教学，并在合适的节点提供可写回 Roadmap 的更新。
```

## 9. Roadmap Revision History — 路线版本记录

| Version | Change | Status |
| --- | --- | --- |
| 1.0.4 | 完成 Phase 0 Lesson 0.7、Knowledge Checkpoint、Completion Summary 及 Master Session Handoff；记录复习主题并保持 Phase 1 未开始 | Accepted |
| 1.0.3 | 记录 Phase 0 Lesson 0.5–0.6 完成状态、核心学习成果、后续知识依赖及最新 Session Handoff | Accepted |
| 1.0.2 | 记录 Phase 0 Lesson 0.3–0.4 完成状态、核心学习成果、后续知识依赖及最新 Session Handoff | Accepted |
| 1.0.1 | 记录 Phase 0 Lesson 0.1–0.2 完成状态、教学流程调整、核心与扩展课程边界及最新 Session Handoff；移除 Master v2 Review 作为当前前置条件 | Accepted |
| 1.0.0 | 学习者确认接受 Learning Charter 与 Learning Roadmap；课程内容、Lesson 编号及架构原则保持不变 | Accepted |
| 0.1.0 | 建立初始知识地图、Phase/Lesson 目录、工程候选节点、扩展专题及内嵌进度管理 | Draft — pending Master v2 review |
