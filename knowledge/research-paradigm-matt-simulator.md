---
name: research-paradigm-matt-simulator
description: Matt Simulator投研Agent的核心方法论——ABM仿真、基线优先、分歧即发现、方向性下注
metadata: 
  node_type: memory
  type: reference
  originSessionId: 1e9c17c3-6e99-4d5e-a9b9-bff2f78c2ed3
---

# Matt Simulator 研究范式全解

## 一、核心设计哲学

Matt Simulator 是一个基于ABM（Agent-Based Modeling，基于主体的建模）的投研Agent系统。核心理念：**不让分析师拍数字，而是构建异质agent世界，让产业结果从agent互动中内生涌现。**

## 二、十大方法论要素

### 1. 结构优先（Structure First）
每份报告严格遵循固定结构：§0目标→§1基线→§2机制链→§3情景→§4赢家/输家→§5分歧报告→§6回放验证→§7方向性下注→§8失效触发器→§9已知边界。

### 2. 基线优先（Baseline-First）
所有假设必须带provenance标签（anchored/historical_fit/judgment），注明来源质量（高/中/低置信）。不允许无源假设。

### 3. 机制链（Mechanism Chain）
核心交付物不是结论本身，而是"从基线到结论的因果链"。每个结论必须能被追溯到具体机制（M1/M2/M3...），机制之间必须逻辑自洽。

### 4. 分歧即发现（Divergence as Finding）
模型输出与人工共识不一致时，**不静默调整模型**——而是将分歧作为finding输出。分歧不是bug，是潜在的超额收益来源。关键分歧在Divergence Report中显式标注为model_hotter或model_colder。

### 5. 多情景仿真（Multi-Scenario Simulation）
至少三个情景（base/upside/downside），每个情景有明确的概率权重和触发条件。不是"乐观/基准/悲观"的随意赋值，而是由具体事件驱动的路径分叉。

### 6. ABM引擎（Agent-Based Modeling）
构建异质agent（买方、卖方、材料供应商），每个agent按自身约束（产能、成本、客户关系）自主决策。技术路径份额、价格、景气全部内生涌现，不设exposure map。

### 7. 可信度评分（Confidence Scoring）
每家公司根据过去3年的公开承诺兑现率（matched/missed/overdelivered）打分0-1。可信度直接影响仿真中的份额噪声幅度——低可信度公司的份额波动更大。历史连续miss的公司（三安0.40、AAOI 0.60、MXL 0.55）被审计降权。

### 8. 方向性下注（Directional Call）
每份报告必须给出明确的方向判断——BUY/HOLD/AVOID——并附上具体的falsifier（失效触发器）。出现falsifier即转向。不允许"取决于"式的模糊结论。

### 9. 回放验证（Replay Validation）
用历史周期的已知方向检验模型的竞争+定价机制是否合理。比如检验"CN双雄份额↑ + ASP↓ + 龙头保持盈利"这个模式是否在400G→800G周期成立。回放通过才算机制验证通过。

### 10. 防作弊护栏（Anti-Pattern Guards）
显式禁止：循环推理（权重折半）、供需双重计算（NVIDIA作为分发通道必须扣除）、为对齐输出而调参（assert_no_prior_fitting）、未经验证的外推（初始置信度上限0.40-0.55）。

## 三、与个人四层AI投研框架的对比

| 维度 | Matt Simulator | 贾国枢四层框架 |
|------|---------------|---------------|
| 核心方法 | ABM仿真+结构动力学 | 四层嵌套（周期→情绪→趋势→估值） |
| 输出形式 | 产业推演+方向性下注 | 市场情绪Dashboard+四象限选股 |
| 数据驱动 | 产业链拓扑+财务拆段+管理层审计 | 全市场数据自动采集+量化指标 |
| 情景处理 | 3情景×60路径=180条trajectory | 情绪分位数+估值分位数二维矩阵 |
| 互补性 | Matt更重供给端产业博弈 | 个人系统更重需求端市场定价 |

## 四、可迁移到个人Agent的关键要素

1. **Confidence Scoring机制**：给每个数据源打可信度分，低可信度的信息被审计降权
2. **Divergence Report**：系统输出与市场共识不一致时，显式标注而非静默修正
3. **Falsifier触发器**：每个方向判断必须附失效条件，出现即转向
4. **Baseline Provenance**：所有假设标注来源质量，区分anchored/judgment
5. **Replay Validation**：用历史周期检验机制有效性
6. **业务拆段（Segment Decomposition）**：把公司业务强制拆分为core/adjacent/irrelevant/optional四类，避免"伪映射"

## 五、Matt Simulator的已知边界

- grade分级：draft（研究基线）/ production（replay-validated）/ research/draft（未确认cornerstone）
- 公司级EPS分解需要dimensional_cli_v1接力（ABM runner只出方向/份额/利润弹性）
- 不处理估值（PE/DCF），只处理产业方向
- 仿真24个月窗口，超出窗口的长期趋势仅做定性判断
