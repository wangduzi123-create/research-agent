# Research Agent - 投资研究系统

## 系统架构：六 Agent 协作体系

| Agent | 职责 | 频率 |
|-------|------|------|
| 宏观分析师 | DCF分子/分母象限判断 | 季度 |
| 策略分析师 | 牛熊阶段+信息熵板块结构+引力波 | 月/周 |
| 情绪分析师 | SCI量化+冰冰小美体系 | 每日 |
| 基本面分析师 | 五任务管道: 信号识别→第一性原理/价格验证→外部变量校准→双轨排序→标的落地 | 事件驱动 |
| 技术面分析师 | 多时间级别K线形态识别（通道/旗形/三角/楔形） | 按需/每日 |
| 风控复核 | 七维负面信息检索 | 按需 |

调用方式: 宏观→策略→(基本面|情绪|技术面)→风控

## 核心方法论: Matt Simulator 十大范式
1. ABM仿真 — 多主体建模，涌现性发现
2. 基线优先 — 事件前共识 = 定价锚
3. 分歧即发现 — 预测 vs 实际的 delta = 信号
4. 方向性下注 — 不追求精确价格，追求方向+置信度
5. 可信度评分 — 每条声明附带置信度评估
6. 机制链 — 因果链可独立验证，防止循环推理
7. 情景推演 — base/upside/downside × 概率权重
8. 失败触发器 — 每条判断附带具体 falsifier
9. 双轨排序 — 基本面质量 × 情绪温度 = 二维排序
10. 跟踪节点 — 关键时间/事件的验证清单

## 两层分析框架
- **外层（正股基本面）**: 外资研报→全球产业链映射→OpenViking结构化知识
- **内层（A股情绪/期权）**: IMA知识库→研报笔记→冰冰小美情绪指标→SCI量化

## 知识库 (knowledge/)
工业链环节覆盖:
- `optical-1p6t-industry-knowledge.md` — 1.6T光模块(EML/SiPh/LPO/CPO)
- `optical-fiber-industry-knowledge.md` — 光纤产业链
- `cpu-wafer-agentic-knowledge.md` — CPU晶圆ABM仿真
- `nvda-vera-cpu-supercycle.md` — NVDA Vera CPU超级周期
- `pcb-abf-substrate-knowledge.md` — PCB+ABF载板

## 模板 (templates/)
- `event-commentary-template.md` — §0-§10事件点评模板
- `company-deep-dive-template.md` — §0-§10公司深度报告模板

## 盘后流程: Nightly Pipeline (三阶段)
1. X推文抓取+分析 → 高信号推文提取
2. 外资研报导入+交叉验证
3. 全球股价新高验证（台/韩/日/美全覆盖）
4. 优先度评估(P0-P4) + 三层交叉验证 → IMA笔记入库

## AI 行为指令
- 任何涉及产业链/标的/宏观的问题，必须先检索知识库再回答
- 两层分析缺一不可（正股基本面 + A股情绪期权）
- 每一条分析结论标注信息来源和置信度
- 方向性判断必须附带失败触发器（falsifier）
- 优先度 P0/P1 必须立即处理，P3/P4 可快速扫过

## 依赖服务 (需手动启动)
- OpenViking: `openviking-server` → http://127.0.0.1:1933
- IMA 知识库: 通过 ima-skill 调用
