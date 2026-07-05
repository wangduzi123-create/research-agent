---
name: sci-update-workflow
description: SCI 日常更新用 sentiment_quant.py --live（quotes端点），sci_trend.py 仅限历史回填
metadata: 
  node_type: memory
  type: feedback
  originSessionId: df854003-5db2-4b40-99ea-2e4f2292b0d6
---

SCI 日常更新必须使用 `sentiment_quant.py --live`（mootdx `quotes()` 端点），**禁止用 `sci_trend.py` 更新当天数据**。

**Why:** 两个脚本都用 mootdx（通达信），但端点不同：
- `sci_trend.py` 用 `bars()` K 线历史 → 以日K的 close/open/pre_close 自算涨跌停，一字板、跌停计数严重失真（5/29 一字跌 30 vs 真实值 1）
- `sentiment_quant.py --live` 用 `quotes()` 实时行情 → price/last_close/open 字段更准确，跌停 53 vs 用户看到 55

`sci_trend.py` 只适合一次性回填历史（因为没有历史 `quotes()` 快照），日常绝对不要用。

**完整日常更新流程（4步）：**

1. `python src/sentiment_quant.py --live` — 实时行情 → 快照 JSON + sci_latest.png + dashboard（run_sci 内置调用）
2. 检查 CSV/JSON 是否更新到最新日期，未更新则用快照数据手动补入 `state/sci_trend_2026.csv` 和 `.json`
3. `python src/dashboard.py` — HTML 看板（如果 run_sci 没调用到）
4. `python src/sci_excel_template.py` — Excel 模板

**数据质量底线**：一字跌停数（one_word_down）是检验数据准确性的关键指标，如果 >10 要怀疑数据污染。

**How to apply:** 当用户说"更新 SCI"时，跑 sentiment_quant.py --live + 补齐 CSV + Excel 模板。不要跑 sci_trend.py。
