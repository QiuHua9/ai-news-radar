---
name: ai-news-radar
description: 每日资讯雷达。每日搜集AI技术动态和财经市场信息（政策/A股/港美股/产业链/研报），合并生成综合简报。每3天额外搜集论文并深度解读。触发：/skill:ai-news-radar
---

# 每日资讯雷达

收集 AI 技术动态和财经市场信息，过滤垃圾内容，生成综合简报。报告包含交叉信号（技术↔资本联动）和售电业务高亮。

## 架构

```
每日触发
  ├─ /impression off
  ├─ parallel × 10 collector (deepseek-v4-pro, 各 ≤5 次 MCP 调用)
  │    ├─ AI方向(5): general / models / tools / agent / opensource
  │    └─ 财经方向(5): policy / a-stock / us-hk / industry-chain / research
  │         each: 搜索(content_size=high) → 过滤 → 溯源一手来源 → 写入文件
  │
  ├─ [论文周期日] ai-news-papers (deepseek-v4-pro, 下载≤5篇PDF)
  │
  ├─ finance-pm (glm-5.2) ← 10份collector输出
  │    └─ 合并去重 → 分类 → 识别交叉信号 → 售电高亮 → 生成报告
  │
  ├─ [论文周期日] ai-news-paper-analyst (glm-5.1) → 深度解读
  │
  ├─ pandoc → HTML (self-contained, 侧边目录, toc-depth=3)
  └─ /impression on
```

## 输出目录

```
~/Desktop/ai-news/
├── reports/每日简报-YYYY-MM-DD.md + .html   # 综合报告
├── raw/YYYY-MM-DD/                           # AI 各 collector 原始输出
├── finance/raw/YYYY-MM-DD/                   # 财经各 collector 原始输出
├── papers/YYYY-MM-DD/                        # 论文 PDF（每3天）
└── index.md                                  # 索引
```

## 执行流程

**第一步：禁用 impression**

执行 `/impression off`，关闭当前 session 的蒸馏功能，保留原始信息给 collector 和 PM 处理。

### Step 0: 环境准备

```bash
DATE=$(date +%Y-%m-%d)
mkdir -p ~/Desktop/ai-news/raw/$DATE
mkdir -p ~/Desktop/ai-news/finance/raw/$DATE
mkdir -p ~/Desktop/ai-news/papers/$DATE
```

读取 `~/Desktop/ai-news/index.md`，判断今天是否为论文周期日（距离上次论文搜集 ≥3 天）。

### Step 1: 并行搜集——每日 collector（10个）

使用 `subagent` 的 **parallel** 模式，同时 dispatch 10 个 collector（MAX_PARALLEL_TASKS=10）。

task 构造模板：
```
今天是 {DATE}。
请搜索今天（过去24小时）的最新信息（search_recency_filter=oneDay）。
将结果保存到指定路径。
```

| agent | 保存路径 |
|-------|---------|
| ai-news-general | ~/Desktop/ai-news/raw/{DATE}/general.md |
| ai-news-models | ~/Desktop/ai-news/raw/{DATE}/models.md |
| ai-news-tools | ~/Desktop/ai-news/raw/{DATE}/tools.md |
| ai-news-agent | ~/Desktop/ai-news/raw/{DATE}/agent.md |
| ai-news-opensource | ~/Desktop/ai-news/raw/{DATE}/opensource.md |
| finance-policy | ~/Desktop/ai-news/finance/raw/{DATE}/policy.md |
| finance-a-stock | ~/Desktop/ai-news/finance/raw/{DATE}/a-stock.md |
| finance-us-hk | ~/Desktop/ai-news/finance/raw/{DATE}/us-hk.md |
| finance-industry-chain | ~/Desktop/ai-news/finance/raw/{DATE}/industry-chain.md |
| finance-research | ~/Desktop/ai-news/finance/raw/{DATE}/research.md |

`agentScope` 设为 `"user"`。

### Step 2: 论文搜集（仅论文周期日）

如果距离上次论文搜集 ≥3 天，额外 dispatch：
- `ai-news-papers` → `~/Desktop/ai-news/raw/{DATE}/papers.md`，下载 PDF（≤5篇）到 `~/Desktop/ai-news/papers/{DATE}/`

### Step 3: 检查结果

读取所有输出文件确认内容非空。个别文件缺失不阻塞流程，PM 阶段标注缺失方向。

### Step 4: PM 汇总

使用 `subagent` **single** 模式调用 `finance-pm`，传入所有 collector 文件路径。

PM 会：合并去重 → 分类组织（财经/AI/售电/交叉信号）→ 生成报告 → 保存到 `~/Desktop/ai-news/reports/每日简报-{DATE}.md`

### Step 5: 论文深度解读（仅论文周期日）

使用 `subagent` **single** 模式调用 `ai-news-paper-analyst`（glm-5.1）：
- 输入：`~/Desktop/ai-news/papers/{DATE}/` 中的 PDF + `papers.md` 元数据
- 输出：`~/Desktop/ai-news/raw/{DATE}/paper-analysis.md`

### Step 6: 生成 HTML 版本

```bash
pandoc ~/Desktop/ai-news/reports/每日简报-{DATE}.md \
  -o ~/Desktop/ai-news/reports/每日简报-{DATE}.html \
  --standalone \
  --metadata title="每日简报 {DATE}" \
  --css ../report-style.css \
  --self-contained \
  --toc --toc-depth=3
open ~/Desktop/ai-news/reports/每日简报-{DATE}.html
```

CSS（`~/Desktop/ai-news/report-style.css`）内联到 HTML 中（`--self-contained`），文件可独立传输。

### Step 7: 收尾

1. 确认报告已生成：`ls -la ~/Desktop/ai-news/reports/每日简报-{DATE}.md`
2. 统计论文下载（仅论文周期日）：`ls ~/Desktop/ai-news/papers/{DATE}/ 2>/dev/null | wc -l`
3. 更新 `~/Desktop/ai-news/index.md`
4. 向用户展示报告摘要（路径 + 重点条目数 + 交叉信号 + 售电🔔条目）
5. 执行 `/impression on`，恢复 session 蒸馏功能

## 报告结构

```
📋 目录（pandoc --toc，侧边栏）
💰 财经板块
  ├─ 政策与宏观
  ├─ A股市场
  ├─ 港美股市场
  ├─ 产业链动态
  └─ 机构观点
🤖 AI 技术板块
  ├─ 重大事件 / 模型技术 / 工具产品 / Agent / 开源
🔔 售电业务相关（高亮汇总）
🔗 交叉信号（技术↔资本联动）
📄 精选论文（每3天）
```

## 输出规范

- **报告语言**：中英混合，生僻术语加中文解释
- **报告风格**：混合（🔥: 5-8句 / 📌: 3-5句 / 💬: 2-3句）
- **条目顺序**：标题 → 内容 → 影响 → `*日期 · [来源](URL)*`（来源末尾斜体弱化）
- **去重**：同一条新闻多方向收录时合并
- **来源**：每条必须附完整一手来源URL，无一手来源的直接排除
- **交叉信号**：标注技术与资本之间的可验证关联
- **售电高亮**：电价/电力市场/新能源/储能/需求响应等加🔔标记
- **论文**：每3天，最多5篇PDF，glm-5.1深度解读

## MCP 额度控制

- 每个 collector 上限 5 次 MCP 调用（搜索≤3 + webReader≤2）
- 搜索时 `content_size: "high"` 减少二次阅读
- webReader 仅用于🔥级条目确认一手来源
- 10个collector合计约 50 次调用/天

## 异常处理

- 搜索工具不可用：报告错误，不继续执行
- 部分 collector 失败：继续执行 PM，报告中标注缺失方向
- PM 失败：保留各 collector 的 raw 输出，告知用户可手动查看
- 论文下载失败：记录失败 URL，报告中标注
