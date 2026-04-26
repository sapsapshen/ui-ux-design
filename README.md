# UI/UX Design Agent Skill

> 将 Claude Design 的设计智慧炼成即装即用的 Agent Skill
> Distilling Claude Design's craft into an install-and-run Agent Skill

[English](#english) · [中文](#中文)

---

## 中文

### 这是什么？

这是一个**即装即用的 AI 设计 Agent Skill**，源自 [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 项目。它将 Claude Design 中编码的资深产品设计师经验——排版、色彩、布局、交互深度、反模板化指南——提炼为一组结构化的提示词文件和设计参考模块，可直接安装到任何支持 Skill 的 Agent 平台（如 OpenClaw、Hermes 等）。

**一句话：** 在聊天窗口输入设计需求 → 大模型读取此 Skill 的系统提示词 → 生成完整的 UI/UX 文件套件 → 打包为 ZIP → 保存到你指定的目录。

### 核心能力

| 能力 | 说明 |
|------|------|
| **8 种工件类型** | 落地页、案例研究、仪表盘、定价页、幻灯片、邮件、单页简报、报告 |
| **12 个设计参考模块** | 幻灯片、仪表盘、落地页、SVG 图表、毛玻璃、编辑排版、Hero 区域、定价表、页脚、聊天界面、数据表格、日历 |
| **反模板化指南** | 禁止 Inter/Roboto/Arial 等泛滥字体，使用 oklch 色彩空间，要求不对称布局 |
| **交互深度要求** | ≥3 个功能状态变化、≥1 个动画视图切换、每个可点击元素的悬停/按下反馈 |
| **工艺细节** | 徽章计数器、骨架屏、工具提示、键盘快捷键、内联编辑、复制按钮等 14 种细节模式 |

### 使用方式

1. 将此仓库克隆或下载为 Agent 平台的 Skill
2. 在聊天窗口输入设计需求，例如：
   - "设计一个 SaaS 产品的落地页"
   - "做一个数据分析仪表盘，暗色主题"
   - "Create a pricing page for my AI startup"
3. Agent 读取 `prompts/` 下的提示词文件作为系统上下文
4. Agent 生成完整的文件套件（`index.html` + `styles/main.css` + `scripts/main.js`）
5. 文件被打包为 ZIP 存档，保存到你指定的目录（或 `~/` 默认目录）

### 输出结构

每次设计请求生成一个 ZIP 压缩包，内含：

```
design-name/
├── index.html          # 主入口 — 自包含 HTML 原型
├── styles/
│   └── main.css        # CSS 自定义属性、布局、动画
├── scripts/
│   └── main.js         # 交互行为（标签页、模态框、切换）
└── assets/
    └── (内联 SVG、data URI — 无外部图片)
```

### 设计规则体系

```
prompts/
├── identity.v1.txt          # Agent 身份：资深产品设计师
├── workflow.v1.txt          # 7 步工作流：理解 → 分类 → 探索 → 起草 → 实现 → 自检 → 交付
├── output-rules.v1.txt      # 文件约束、CSS 自定义属性、结构规则
├── design-methodology.v1.txt # 三方向探索：极简 / 大胆 / 企业中性
├── anti-slop.v1.txt         # 视觉品味指南（反模板化）
├── artifact-types.v1.txt    # 8 种类型分类与密度底线
├── pre-flight.v1.txt        # 8 项内部检查清单
├── craft-directives.v1.txt  # 交互深度、微交互、工艺细节
├── safety.v1.txt            # 安全与范围边界
└── chart-rendering.v1.txt   # 图表渲染规范（仪表盘专用）
```

### 设计原则速览

**排版**
- 禁用：Inter, Roboto, Arial, Helvetica, Playfair Display
- 推荐：Fraunces, Syne, Geist, DM Serif Display, Instrument Serif, Space Grotesk
- 四级字号阶梯：display (48-96px) → h1 (28-40px) → body (16-18px) → caption (12-14px)

**色彩**
- 使用 oklch 色彩空间
- 禁止默认 Tailwind 蓝 (#3b82f6)
- 禁止纯黑文字
- 暗色主题：≥3 种表面色调 + 渐变/光晕 + 至少 2 种强调色

**布局**
- 偏好不对称
- 变化区块高度
- 将留白作为设计元素

**内容**
- 禁止 lorem ipsum、"John Doe"、外链图片
- 真实的、领域特定的文案
- 数字不能全是整数

### 文件结构

```
ui-ux-design/
├── SKILL.md                    # Skill 定义（YAML frontmatter + 说明）
├── README.md                   # 本文件
├── prompts/                    # 10 个设计规则提示词文件
│   ├── identity.v1.txt
│   ├── workflow.v1.txt
│   ├── output-rules.v1.txt
│   ├── design-methodology.v1.txt
│   ├── anti-slop.v1.txt
│   ├── artifact-types.v1.txt
│   ├── pre-flight.v1.txt
│   ├── craft-directives.v1.txt
│   ├── safety.v1.txt
│   └── chart-rendering.v1.txt
└── design-skills/              # 12 个 JSX 设计参考模块
    ├── slide-deck.jsx
    ├── dashboard.jsx
    ├── landing-page.jsx
    ├── chart-svg.jsx
    ├── glassmorphism.jsx
    ├── editorial-typography.jsx
    ├── heroes.jsx
    ├── pricing.jsx
    ├── footers.jsx
    ├── chat-ui.jsx
    ├── data-table.jsx
    └── calendar.jsx
```

### 许可证

MIT — 可自由 fork、分发、商用。

### 来源

改编自 [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign)

---

## English

### What is this?

This is an **install-and-run AI Design Agent Skill**, distilled from the [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) project. It extracts the senior product designer craft encoded in Claude Design — typography, color, layout, interactive depth, anti-slop guidelines — into a set of structured prompt files and design reference modules, ready to install on any Agent platform that supports Skills (OpenClaw, Hermes, etc.).

**In one sentence:** Type a design request in chat → LLM reads this skill's system prompts → generates a complete UI/UX file suite → bundles as ZIP → saves to your specified directory.

### Core Capabilities

| Capability | Details |
|------------|---------|
| **8 Artifact Types** | Landing pages, case studies, dashboards, pricing pages, slides, emails, one-pagers, reports |
| **12 Design Reference Modules** | Slide decks, dashboards, landing pages, SVG charts, glassmorphism, editorial typography, heroes, pricing, footers, chat UIs, data tables, calendars |
| **Anti-Slop Guidelines** | Forbidden fonts (Inter/Roboto/Arial), oklch color space, asymmetric layouts |
| **Interactive Depth** | ≥3 functional state changes, ≥1 animated view transition, hover/press on every clickable element |
| **Craft Surplus** | 14 detail patterns: badges, skeleton screens, tooltips, keyboard shortcuts, inline editing, copy buttons, etc. |

### Usage

1. Clone or download this repo as a Skill on your Agent platform
2. Type a design request in the chat window, for example:
   - "Design a landing page for a SaaS product"
   - "Create a dark-themed analytics dashboard"
   - "设计一个SaaS产品的落地页"
3. The Agent reads prompt files under `prompts/` as system context
4. The Agent generates a complete file suite (`index.html` + `styles/main.css` + `scripts/main.js`)
5. Files are bundled into a ZIP archive, saved to your specified directory (or `~/` by default)

### Output Structure

Each design request produces a ZIP archive containing:

```
design-name/
├── index.html          # Main entry — self-contained HTML prototype
├── styles/
│   └── main.css        # CSS custom properties, layout, animations
├── scripts/
│   └── main.js         # Interactive behaviors (tabs, modals, toggles)
└── assets/
    └── (inline SVGs, data URIs — no external images)
```

### Design Rules System

```
prompts/
├── identity.v1.txt          # Agent identity: senior product designer
├── workflow.v1.txt          # 7-step workflow: Understand → Classify → Explore → Draft → Implement → Self-check → Deliver
├── output-rules.v1.txt      # File constraints, CSS custom properties, structural rules
├── design-methodology.v1.txt # Three-direction exploration: Minimal / Bold / Corporate Neutral
├── anti-slop.v1.txt         # Visual taste guidelines (anti-template)
├── artifact-types.v1.txt    # 8-type taxonomy with density floors
├── pre-flight.v1.txt        # 8-point internal checklist
├── craft-directives.v1.txt  # Interactive depth, micro-interactions, craft surplus
├── safety.v1.txt            # Safety and scope boundaries
└── chart-rendering.v1.txt   # Chart rendering contract (for dashboards)
```

### Design Principles at a Glance

**Typography**
- Forbidden: Inter, Roboto, Arial, Helvetica, Playfair Display
- Preferred: Fraunces, Syne, Geist, DM Serif Display, Instrument Serif, Space Grotesk
- Four-step type ladder: display (48-96px) → h1 (28-40px) → body (16-18px) → caption (12-14px)

**Color**
- oklch color space for accents
- No default Tailwind blue (#3b82f6)
- No pure black text
- Dark themes: ≥3 surface tones + gradient/glow + 2 accents minimum

**Layout**
- Prefer asymmetry
- Vary section heights
- Use negative space as a design element

**Content**
- No lorem ipsum, no "John Doe", no hotlinked images
- Realistic, domain-specific copy
- Numbers that aren't suspiciously round

### File Structure

```
ui-ux-design/
├── SKILL.md                    # Skill definition (YAML frontmatter + docs)
├── README.md                   # This file
├── prompts/                    # 10 design rule prompt files
│   ├── identity.v1.txt
│   ├── workflow.v1.txt
│   ├── output-rules.v1.txt
│   ├── design-methodology.v1.txt
│   ├── anti-slop.v1.txt
│   ├── artifact-types.v1.txt
│   ├── pre-flight.v1.txt
│   ├── craft-directives.v1.txt
│   ├── safety.v1.txt
│   └── chart-rendering.v1.txt
└── design-skills/              # 12 JSX design reference modules
    ├── slide-deck.jsx
    ├── dashboard.jsx
    ├── landing-page.jsx
    ├── chart-svg.jsx
    ├── glassmorphism.jsx
    ├── editorial-typography.jsx
    ├── heroes.jsx
    ├── pricing.jsx
    ├── footers.jsx
    ├── chat-ui.jsx
    ├── data-table.jsx
    └── calendar.jsx
```

### License

MIT — Free to fork, ship, or sell.

### Source

Adapted from [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign)
