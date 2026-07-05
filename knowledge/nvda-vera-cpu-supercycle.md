---
name: nvda-vera-cpu-supercycle
description: NVIDIA Vera CPU进入市场→CPU Supercycle而非零和内卷，CPU:GPU从1:8→1:1，TAM从$64B→$120B
metadata: 
  node_type: memory
  type: reference
  originSessionId: 1e9c17c3-6e99-4d5e-a9b9-bff2f78c2ed3
---

# NVIDIA Vera CPU × CPU Supercycle 核心知识

## 一、Vera CPU关键数据

- 88核/176线程，Olympus ARM架构，227B晶体管，TSMC N3+CoWoS-R
- 2026年CPU收入visibility：$20B（超过AMD DC CPU $10-12B和Intel DC CPU $12-14B）
- 首批hand-deliver给Anthropic、OpenAI、SpaceXAI、OCI（2026/5/19）
- OCI承诺部署数十万颗Vera
- Q3 2026 Vera Rubin production shipment开始
- $20B拆解：standalone $5-8B + NVL72 bundle $12-15B

## 二、核心判断：CPU Supercycle，非零和内卷

**类比Google TPU对NVIDIA GPU的影响：TPU扩大AI计算TAM→NVIDIA GPU需求不降反升。同理Vera扩大CPU TAM→AMD/Intel CPU需求同样受益。**

- 三重证据：
  1. AMD CEO Lisa Su：CPU需求是"complementary"增长
  2. AMD上调server CPU TAM CAGR：18%→35%+，2030年$120B（此前$64B）
  3. CPU:GPU配比从1:8→1:1 = CPU需求增长4-8x
  4. CPU已出现短缺：lead time 6个月、价格累计涨30%

## 三、但Vera改变了CPU收入归属结构

- NVL72 bundle（36 Vera CPU/rack）：买GPU rack时自动把CPU钱也付了→AI workload的CPU配套从AMD/Intel转向NVIDIA
- AMD应对：Venice EPYC + MI450 Instinct做bundle
- 三星2nm产能对AMD bundle战略至关重要

## 四、Citrini编排层理论（Orchestration Plane）

核心论点："GPUs generate tokens; CPUs keep the agents moving."
- Agent用token比chatbot多10-30x
- CPU负责：scheduling/memory mgmt/OS/I/O/security/工具调用/sandbox
- "Agents make AI less like a calculator and more like an operating system."
- 编排层包含：PCIe/CXL芯片(ALAB/CRDO/RMBS)、SmartNIC(CSCO)、低延迟网络(ANET)

## 五、ARM AGI CPU（136核Neoverse V3）

- Meta dual-architecture：MTIA(加速器) + AGI CPU(orchestration)
- FY27 ~$90M → FY28 ~$910M → FY31目标$15B
- "incremental, not cannibalistic"

## 六、对主要标的的影响

- **NVDA**：HOLD（$223合理区间内，Vera是中期催化但$5.4T市值upside有限）
- **AMD**：HOLD（CPU supercycle受益但$414 YTD+97%已price-in；alpha在MI450 GPU ramp+三星产能）
- **Intel**：WATCH-bias-SELL（Xeon份额加速流失但CPU supercycle给Xeon续命；stock是foundry play非CPU recovery）
- **ARM**：HOLD（结构性受益但$237B估值极贵，$180以下可加仓）
- **A股映射**：澜起科技(688008) DDR5 RCD——每颗服务器CPU配8-12颗RCD，CPU:GPU从1:8→1:1直接倍增RCD需求，是最直接代理

## 七、失效触发器

- CPU supercycle证伪：CPU:GPU配比没有回升/Agentic AI增长不及预期→全体CPU maker重估
- Vera出货远低于预期→NVDA CPU narrative失效，但对AMD/Intel反而是正面
- 利率下行（D-从HARDENING回ALIGNED）→PE扩张空间打开
