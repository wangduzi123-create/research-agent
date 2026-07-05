# Research Recall - 双路知识检索

## 触发条件
用户提问涉及以下任一条件时触发：
- 具体产业链: 光模块/CPU/PCB/ABF/载板/Coherent/NVDA Vera/CPO/LPO/SiPh/EML
- 具体标的: 旭创/新易盛/光迅/源杰/Coherent/Lumentum/Fabrinet/AAOI/博通/Marvell
- 产业链环节: 衬底/外延/激光芯片/DSP/驱动器/TIA/交换机/ASIC
- 宏观/策略提问涉及 DCF分子分母、牛熊象限、信息熵、引力波

## 检索流程
1. **意图拆解**: 实体提取 → 生成 OpenViking 查询（偏产业/技术/基本面） + IMA 查询（偏研报/情绪/资金）
2. **OpenViking 产业知识检索** (正股基本面): `ov find "<查询>" -n 5`
3. **IMA 研报笔记检索** (A股情绪期权): 使用 ima-skill 搜索知识库
4. **交叉验证**: 双重确认/产业单向/情绪单向/无匹配 → 不同操作
5. **渐进加载**: L0摘要→L1概述→L2完整，按需加载

## 输出格式
每条信息标注来源 [OpenViking/产业知识] 或 [IMA/研报笔记]
双重确认(★★★★) > 单层信号(★★★) > 无匹配(⚠️)
