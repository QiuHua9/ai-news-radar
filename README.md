# AI News Radar — pi 资讯雷达 Skill

每日自动搜集 AI 技术动态 + 财经市场信息，过滤垃圾内容，生成综合简报。

专为 [pi coding agent](https://github.com/mariozechner/pi-coding-agent) 设计。

## 功能

- **每日搜集**：10 个方向并行（5 AI + 5 财经）
- **AI 方向**：通用事件 / 大模型 / 工具产品 / Agent / 开源动态
- **财经方向**：政策 / A股 / 港美股 / 产业链 / 机构研报
- **交叉信号**：自动识别技术动态与资本市场的联动关系
- **售电高亮**：与售电业务强关联的信息加🔔标记
- **论文周期**：每3天搜集精选论文，下载PDF并深度解读
- **报告输出**：Markdown + HTML（侧边目录，样式内联可独立传输）

## 依赖

- pi coding agent
- GLM Coding Plan MCP（glm-search / glm-reader / glm-zread / glm-vision）
- pandoc（生成 HTML）
- PyMuPDF（论文PDF文本提取）
- 模型：deepseek-v4-pro（collector）/ glm-5.2（PM）/ glm-5.1（论文解读）

## 目录结构

```
agents/                  # 14 个 agent 定义
├── ai-news-*.md × 7     # AI collector + papers + paper-analyst + pm
└── finance-*.md × 6     # 财经 collector × 5 + pm
skills/
└── ai-news-radar/
    └── SKILL.md         # skill 入口和工作流定义
assets/
└── report-style.css     # HTML 报告样式（侧边目录布局）
docs/
└── subagent-patch.md    # subagent 扩展修改记录
```

## 安装

```bash
# 1. 拷贝 agent 文件到 pi agent 目录
cp agents/*.md ~/.pi/agent/agents/

# 2. 拷贝 skill
cp -r skills/ai-news-radar ~/.pi/agent/skills/

# 3. 拷贝 CSS（报告输出目录需与此路径匹配，或自行修改 SKILL.md 中的路径）
mkdir -p ~/Desktop/ai-news
cp assets/report-style.css ~/Desktop/ai-news/

# 4. 修改 subagent 扩展的并行上限（见 docs/subagent-patch.md）

# 5. 安装 PyMuPDF（论文解读用）
pip3 install PyMuPDF

# 6. 安装 pandoc（HTML 生成）
brew install pandoc
```

## 使用

在 pi 中执行：

```
/skill:ai-news-radar
```

## 输出

```
~/Desktop/ai-news/
├── reports/每日简报-YYYY-MM-DD.md + .html
├── raw/YYYY-MM-DD/                # AI collector 原始输出
├── finance/raw/YYYY-MM-DD/        # 财经 collector 原始输出
├── papers/YYYY-MM-DD/             # 论文 PDF（每3天）
└── index.md                       # 索引
```

## 配置

所有路径默认基于 `~/Desktop/ai-news/`。如需修改，更新 `SKILL.md` 和各 agent 中的路径。

## License

MIT
