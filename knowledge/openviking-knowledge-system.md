---
name: openviking-knowledge-system
description: OpenViking + RAG 双层检索系统改造完成状态——VikingFS目录结构、Claude Code插件、research-recall技能
metadata: 
  node_type: memory
  type: project
  originSessionId: 0e84dae7-b32b-44ae-b00b-0f46a9c253fd
---

## OpenViking 投研知识库改造 (2026-06-27)

### 架构概览

三层架构：OpenViking（结构化产业知识） + IMA（非结构化研报笔记） + research-recall（融合检索层）

### 已完成部署

#### Phase 1: OpenViking 本地部署
- 安装: `pip install openviking` (0.4.5), 服务器端口 1933
- 配置: `~/.openviking/ov.conf` (VLM=DeepSeek, Embedding=Volcengine待填API Key)
- CLI配置: `~/.openviking/ovcli.conf`

#### Phase 2: VikingFS 知识迁移
- `viking://resources/industry/optical-1p6t/` — 1.6T光模块全产业链
- `viking://resources/industry/cpu-wafer/` — CPU晶圆ABM仿真
- `viking://resources/industry/pcb-abf/` — PCB+ABF载板
- `viking://resources/industry/nvda-vera/` — NVDA Vera CPU Supercycle
- 5条方法论记忆 (add-memory): 研报用法/两层分析/夜报流程/SCI更新/Matt Simulator

#### Phase 3: Claude Code 插件
- 安装: `npx claude-code-openviking` (0.2.1)
- Auto-Recall: UserPromptSubmit hook → 每次提问前检索记忆
- Auto-Capture: Stop hook → 每次回复后静默归档
- MCP工具: memory_recall / memory_store / memory_forget
- 配置: `~/.mcp.json` (服务器 http://127.0.0.1:1933, dev mode)

#### Phase 4: RAG 融合层
- Skill: `~/.claude/skills/research-recall/SKILL.md`
- 检索策略: OpenViking(正股基本面) + IMA(A股情绪期权) 双层交叉验证
- 渐进加载: L0摘要→L1概述→L2完整 三级按需加载

### 待完成
- **Volcengine API Key**: Embedding/向量检索尚未激活，需要火山引擎 Access Key
  - 获取地址: https://console.volcengine.com/ → 访问控制 → 密钥管理
  - 填入: `~/.openviking/ov.conf` → `embedding.dense.api_key`

### 日常使用
```bash
# 启动OpenViking服务器
export PATH="$PATH:$HOME/AppData/Local/Python/pythoncore-3.14-64/Scripts"
openviking-server

# 手动搜索
ov find "EML短缺对旭创利润影响"

# 添加新知识
ov add-resource ./new_report.md --to viking://resources/industry/xxx/full.md
ov add-memory "新的投资方法论..."

# 查看知识树
ov tree viking://resources/industry/
```
