---
name: cpu-wafer-agentic-knowledge
description: CPU产业链ABM仿真核心发现——Agentic AI推升CPU需求，但晶圆分配向加速器倾斜，形成结构性CPU短缺
metadata: 
  node_type: memory
  type: reference
  originSessionId: 1e9c17c3-6e99-4d5e-a9b9-bff2f78c2ed3
---

# CPU产业链推演核心知识（来源：Matt Simulator ABM仿真）

## 一、一句话结论

未来一年GPU/加速器在领先制程晶圆上继续压倒CPU（accel:CPU晶圆比2.6→4.7），但CPU需求斜率因LLM Agent化上修最快——形成"想要更多CPU却造不出"的结构性CPU短缺。矛盾爆发点定位在2027下半年（agent_surge路径提前至2027Q3）。

## 二、核心机制链（5个机制）

- M1（WTP分配）：稀缺下晶圆按WTP water-filling分配，GPU/ASIC先满足，消费→x86被挤出
- M2（供给刚性）：TSMC纪律性capex（弹性0.10）+ 6季建产滞后 → 12mo窗口内供给几乎无法响应
- M3（Agent拐点）：LLM Agent化抬升CPU需求，但CPU WTP低于加速器 → 需求涨、晶圆抢不到 → CPU缺口爆发
- M4（Intel自有fab缓冲）：Intel 18A在稀缺下提供相对韧性
- M5（消费蓄水池）：消费是最低WTP的产能蓄水池，被持续挤出，晶圆流向服务器/加速器

## 三、领先制程晶圆分配（核心输出）

| 晶圆份额 | 2026Q2 | 12mo(2027Q2) | 24mo(2028Q2) |
|---------|--------|-------------|-------------|
| GPU | 28% | 35.5% | 45.5% |
| ASIC | 17% | 23.2% | 31.8% |
| Grace-host(Arm-AI) | 6% | 7.3% | 6.7% |
| Arm-cloud | 5% | 5.7% | 3.3%（被饿） |
| x86(TSMC部分) | 8% | 4.7% | 1.8% |
| 消费 | 36% | 23.6% | 10.4% |
| **AI硅片合计** | 51% | **66%** | **84%** |
| **accel:CPU实配比** | ~1.9 | **2.6** | **4.7** |

## 四、需求侧配比 vs 供给侧实配——核心分歧

- 需求侧：CPU:GPU attach比从1:4-1:8向1:1-1:2移动（TrendForce）
- 供给侧：领先制程实配accel:CPU反而从2.6升到4.7
- **差额=CPU供给缺口**——这是最重要的非显然结论
- 人锚描述的是"每GPU想要更多CPU"，模型给出的是"供给约束后的实配晶圆向加速器移动"
- 两者不矛盾，差额正是CPU供给缺口

## 五、CPU四路径份额演进（24mo p50）

- Grace/Vera(Arm-AI主机)：31%→38%，份额赢家（随加速器增长+高WTP受保护）
- x86(Intel+AMD)：43%→43%，韧性者（Intel 18A自有fab撑住，AMD TSMC-N2被晶圆挤压）
- Arm-cloud(Graviton/Axion/Cobalt)：26%→19%，需求赢家供给输家（demand_idx 142 vs output 72）
- 国产(海光/鲲鹏/龙芯)：与TSMC领先制程脱钩，不参与此瓶颈，是独立避险位

## 六、供给瓶颈拐点场景

- tight(紧张度≥1.10)：2027-Q2（100%概率）
- acute(≥1.20，矛盾爆发)：2027-Q4（100%概率，agent_surge提前至2027-Q3）
- **100%路径最终进入acute**——供给结构性，需求降温只推迟1-2季，不取消

## 七、Winner/Loser（24mo，内生逐firm）

- Broadcom/Marvell(ASIC)：output_idx 205，最大volume赢家（最快需求+高WTP）
- NVIDIA：165，CPU路径赢家(Grace-host)+GPU主场
- Hyperscaler-Arm：164，Arm-cloud volume+自研ASIC
- AMD：136，x86份额夺取+稀缺溢价，但全TSMC暴露受限
- Intel：89（份额↓），margin 1.28（自有fab缓冲=稀缺下相对韧性）
- Ampere：72，最被晶圆饿的CPU厂

## 八、方向性下注

**买"领先制程稀缺+绑定加速器的算力"，对冲"全TSMC暴露的纯CPU"。**
- 买/超配：TSMC(稀缺=定价权)、NVDA(CPU路径赢家×GPU主场)、AVGO/MRVL(ASIC volume)、ARM(IP受益)
- 配对：long AMD（产品赢家）+ 用Intel做"瓶颈提前爆发"的尾部对冲
- 警惕/减：纯商用、全TSMC暴露、低分配优先级的独立Arm(Ampere类)
- 国产(海光/鲲鹏/龙芯)：与TSMC脱钩，独立避险位
