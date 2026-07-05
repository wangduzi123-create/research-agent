---
name: nightly-x-pipeline
description: 每晚夜报的完整三阶段流程，缺一不可
metadata: 
  node_type: memory
  type: feedback
  originSessionId: f5daba48-3e8d-4130-98cb-1c474ea42bb7
---

每晚夜报（nightly-x-pipeline）的完整三阶段流程，顺序固定不可跳过：

1. **X 推文抓取+分析**：`cd src && PYTHONIOENCODING=utf-8 python3 x_feed.py` → `python3 x_analyzer.py --json`
2. **外资研报导入+交叉验证**：`cd src && PYTHONIOENCODING=utf-8 python3 research_db.py add "D:\外资研报"`（自动去重）→ `python3 research_db.py context --recent 3` 获取近 3 天加权摘要。**当日无新增研报直接跳过此步**，不影响质量评估，不要标注"缺失"。去 D 盘拉取，不是本地 research/raw/ 缓存。
3. **全球股价新高验证**：`cd src && python3 global_leader_screener.py --market ALL --high-pct 3 --top 30 --json`。台/韩/日/美全覆盖。**美股数据取决于 API 是否已出当日收盘价**，未出则标注"美股待更新"。
4. **优先级评估 + 综合输出完整报告**：三层交叉验证（X Feed × 研报 × 股价）→ 优先级评分 → 投资级结论 → IMA 笔记入库

## 优先级系统（v1.1.0）

笔记开头根据推文频率+信号验证度输出当日优先级：
- 🔴 P0 关键日：>=15条高信号 + 三重共振 — 立即看
- 🟠 P1 活跃日：8-14条 + 双重验证 — 值得细看
- 🟡 P2 常规日：3-7条 + 交叉验证 — 正常浏览
- 🟢 P3 平淡日：1-2条 + 无验证 — 快速扫过
- ⚪ P4 空窗日：0条或无有效信号 — 可跳过

评分公式：推文量(-1~+2) + 验证度(0~+3) + 信号类型多样性(0~+1) → 0~6分映射到P0~P4

## 自检清单（每次跑完自查）

- [ ] x_feed.py 抓了？ x_analyzer.py 分析了？
- [ ] D:\外资研报 add 了？ context 看了？
- [ ] global_leader_screener.py --market ALL 跑了？股价新高读了？
- [ ] 优先级评分算了吗？三层交叉写进笔记了？
- [ ] IMA 入库了？

阶段 1 无推文→终止。阶段 2 无新增研报→跳过不纠结。其余步骤不可跳过。
已固化为 skill：`/nightly-pipeline`，Cron 每晚 21:07 自动触发。

**Why:** 用户 2026-06-02 指出漏掉步骤 2 和 3，强调三阶段缺一不可。2026-06-04 新增优先级评分系统，避免平淡日浪费时间。

**How to apply:** 每次用户说"晚上跑一遍""夜报""跑X信息流""今天有什么新消息"时，严格按 1→2→3→4 顺序执行。**四个步骤必须全部跑完，不允许跳过任何一个。** 用户不应也不需要提醒。

**注意**：独立的 X Pipeline（x_feed → x_analyzer → 深度提炼笔记）与夜报阶段1完全重叠，属于冗余。以后只跑 `/nightly-pipeline` 即可，不要再单独跑 X Pipeline。2026-06-04 确认。

相关：[[两层分析]] [[研报用法]]
