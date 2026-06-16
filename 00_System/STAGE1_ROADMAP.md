# MindVault Stage 1 Roadmap

## 定位

本文档定义 MindVault 白皮书第一阶段「数据流总线与绝对秩序化」的落地版本。

白皮书 Stage 1 的目标不是做一个普通笔记库，而是建立一条可以持续演化的数据流总线：

```text
多源信息采集 -> 原始资讯入库 -> 模型辅助清洗 -> 机器可读标注 -> 知识库对比分析 -> 多平台格式化输出
```

当前阶段的产物首先服务于个人学习、研究和分享，但最终目标仍然是个人外脑与可计算认知资产。

## 总体原则

### 文件即总线

所有核心数据必须以 Markdown、YAML frontmatter、JSON、CSV 等可迁移格式保存在本地。Obsidian 是人类交互层，不是数据锁定层。

### 先研究后生产

内容输出是研究系统的副产品。任何平台内容都必须能追溯到资讯来源、知识库条目、模型分析和人工判断。

### 资讯库与知识库分离

资讯库保存变化快、待验证、时效性强的信息。知识库只保存经过验证、沉淀后具备长期价值的信息。

### 隐私优先

家庭信息默认不进 Git、不进模型、不导出、不发布。其他个人经历类信息按隐私等级管理。

### 健康领域严谨处理

健身、营养学、养生相关内容必须标注证据等级和风险边界，只作为学习分享，不提供诊断、治疗或个体化医疗建议。

### 第一版自动化必须稳

第一版不追求全自动采集，而是先把结构、模板、质检、导出、报告和命令入口做稳。未来自动化只替换输入来源和模型调用，不推翻当前结构。

## 白皮书 Stage 1 完成度定义

### 版本划分

```text
Stage 1.0: 秩序化操作系统
Stage 1.1: 自动采集与半自动模型分析
Stage 1.2: 全自动数据流总线
```

### 完成度估算

| 版本 | 目标完成度 | 核心状态 |
| --- | ---: | --- |
| Stage 1.0 | 65%-75% | 本地结构、模板、脚本、质检、导出、Obsidian 工作流完成 |
| Stage 1.1 | 85%-90% | 主流公开源自动采集，模型分析半自动/API 可选 |
| Stage 1.2 | 100% | 端到端自动化，达到白皮书第一阶段完整闭环 |

## Stage 1.0: 第一版，秩序化操作系统

### 版本目标

建立一个稳定、可迭代、Obsidian 友好、跨模型可用的本地知识与资讯系统。

第一版落地后，用户每天可以把信息投入统一入口，由脚本和模板自动完成规范化、质检、报告骨架、上下文导出和内容草稿框架。

### 用户输入位置

```text
01_Inbox/
├── raw/                 # 未处理原始输入
├── urls/                # 纯链接清单
├── clips/               # 复制片段、引用、摘录
├── screenshots/         # 关键截图入口，默认不进 Git
└── manual-notes/        # 临时想法、灵感、主动观察
```

主动深挖任务放在：

```text
02_Intelligence/deep-dive-queue/
```

绝对私密信息放在：

```text
99_Private/
```

### 用户输出位置

```text
03_Knowledge/            # 长期知识沉淀
05_Content/              # 多平台内容草稿与发布记录
06_Reports/              # 日报、三日深挖、周报、月报
09_Exports/              # GPT/Gemini/Grok 可用上下文包
```

### 第一版目录结构

```text
MindVault/
├── 00_System/
│   ├── STAGE1_ROADMAP.md
│   ├── OPERATING_MANUAL.md
│   ├── PRIVACY_POLICY.md
│   └── MODEL_PROTOCOL.md
├── 01_Inbox/
│   ├── raw/
│   ├── urls/
│   ├── clips/
│   ├── screenshots/
│   └── manual-notes/
├── 02_Intelligence/
│   ├── daily/
│   ├── ai-frontier/
│   ├── pkms/
│   ├── fitness/
│   ├── nutrition/
│   ├── personal-ip/
│   ├── watchlist/
│   └── deep-dive-queue/
├── 03_Knowledge/
│   ├── concepts/
│   ├── claims/
│   ├── frameworks/
│   ├── papers/
│   ├── tools-products/
│   ├── people-orgs/
│   ├── protocols/
│   └── evergreen-notes/
├── 04_Maps/
│   ├── AI前沿.md
│   ├── 个人知识管理.md
│   ├── 健身.md
│   ├── 营养学.md
│   └── 个人IP.md
├── 05_Content/
│   ├── x/
│   ├── xiaohongshu/
│   ├── wechat/
│   ├── ideas/
│   └── published/
├── 06_Reports/
│   ├── daily-intelligence/
│   ├── deep-dives/
│   ├── weekly-review/
│   └── monthly-synthesis/
├── 07_Sources/
│   ├── papers/
│   ├── clips/
│   ├── screenshots/
│   └── links/
├── 08_Prompts/
│   ├── gpt/
│   ├── gemini/
│   ├── grok/
│   └── codex/
├── 09_Exports/
│   ├── platform_personas/
│   ├── gpt_context.md
│   ├── gemini_context.md
│   ├── grok_context.md
│   ├── daily_context.md
│   └── personal_style.md
├── 10_Templates/
├── 11_Schemas/
├── 12_Scripts/
├── 13_Config/
└── 99_Private/
```

### 第一版自动化范围

第一版必须自动做到：

- 创建标准化资讯条目。
- 创建标准化知识条目。
- 创建论文/文献笔记。
- 创建每日资讯报告。
- 创建三日专题深挖报告。
- 创建周报与月报骨架。
- 检查 YAML frontmatter 是否完整。
- 检查隐私字段是否缺失。
- 检查健康相关条目是否包含证据等级和风险边界。
- 检查可发布内容是否包含来源追溯。
- 生成 GPT/Gemini/Grok 可用上下文包。
- 生成不同平台的人格模板与内容草稿框架。
- 维护基础索引和主题地图入口。
- 将已处理 inbox 条目标记或移动到 processed/triage。

第一版仍然半自动的部分：

- Grok/X 前沿资讯发现。
- YouTube、Reddit、Google News 的精选判断。
- Gemini 深度搜索和论文验证。
- GPT/Gemini/Grok 的 API 调用。
- 截图截取和关键段落判断。
- 最终是否进入长期知识库。
- 最终内容是否发布。

### 第一版命令入口

统一命令入口为 Python 驱动的 `mindvault`：

```bash
./mindvault new-intel
./mindvault new-note
./mindvault new-paper
./mindvault daily
./mindvault deep-dive
./mindvault weekly
./mindvault monthly
./mindvault export-context
./mindvault check
./mindvault process-inbox
```

第一版命令以本地文件、模板和规则检查为主，不默认调用付费 API。

### 第一版 Obsidian 目标

当前阶段主界面为 Obsidian：

- Obsidian 负责阅读、连接、浏览、复盘。
- Markdown 负责长期数据主权。
- Python CLI 负责自动化入口。
- GitHub 私有仓库负责版本历史。

第一版应安装和配置：

- Daily Notes
- Templates
- Dataview
- Calendar
- Omnisearch
- Excalidraw，后置启用

插件不得成为核心数据格式依赖。

### 第一版元数据标准

所有核心笔记必须包含：

```yaml
---
title:
type: intel | source | concept | claim | paper | framework | report | content
status: raw | triaged | processed | evergreen | deprecated
domain:
created:
updated:
source_url:
published_at:
captured_at:
models_used:
tags:
entities:
related:
confidence: high | medium | low | speculative
privacy: public | shareable | private | local_only | secret
model_access: all_models | gpt_gemini | local_only | none
publishable: true | false
---
```

健康相关条目额外必须包含：

```yaml
evidence_level: meta_analysis | rct | cohort | mechanism | expert_opinion | anecdote | unknown
health_risk: none | low | medium | high
medical_boundary: education_only
```

### 第一版平台人格

第一版先建立 5 个平台人格：

- X: 前沿开发者视角
- X: 高认知趋势洞察视角
- 小红书: 科技健身跨界视角
- 小红书: 个人成长系统派视角
- 公众号: 长文研究员视角

每个平台人格必须定义：

- 目标读者
- 内容密度
- 语言风格
- 选题偏好
- 禁止表达
- 标题结构
- 结尾方式
- 可复用模板

### 第一版每日流程

每天 30-60 分钟：

```text
10-15 分钟: 收集 AI 前沿、多领域资讯和候选链接
10-20 分钟: 使用 Gemini/GPT/Grok 手动分析重点材料
10-15 分钟: 使用 Codex 或 mindvault 命令整理入库
10-15 分钟: 生成日报、内容草稿或深挖队列
```

每日必须产出：

- 今日原始资讯清单。
- 重点资讯可信度判断。
- 与既有知识库的关联。
- 多角度分析。
- 可沉淀知识点。
- 可发布内容角度。
- 后续追踪问题。

### 第一版三日深挖机制

每天进行多维度信息收集，每 3 天在新增信息基础上轮换深挖。

默认轮换领域：

```text
AI前沿 -> 健身 -> 营养学 -> 个人知识管理 -> 个人IP
```

用户可以随时主动发起某一主题的深挖链路，主动深挖优先级高于轮换机制。

### 第一版验收标准

第一版完成时，应满足：

- 新信息有统一入口。
- 长期知识和短期资讯清晰分离。
- 所有关键文件有机器可读元数据。
- 家庭信息和绝对私密内容被隔离。
- 截图默认不进 Git。
- 健康相关条目有证据等级。
- GPT/Gemini/Grok 可以通过导出上下文包使用 MindVault。
- 每日资讯报告可以稳定生成。
- 三日深挖报告可以稳定生成。
- 平台内容草稿可以从研究结果派生。
- 未来 API 自动化可以直接接入当前结构。

## Stage 1.1: 第二版，自动采集与半自动模型分析

### 版本目标

把低风险、公开、结构化的数据源接入自动采集，将人工输入压力降到最低。

### 自动采集范围

优先接入：

- arXiv
- Hacker News
- GitHub Trending
- Google News RSS
- YouTube 链接与字幕提取
- Reddit 指定 subreddit
- 特定博客 RSS
- 特定人物/机构公开页面

AI 前沿优先源：

- OpenAI
- Anthropic
- Google DeepMind
- xAI
- Meta AI
- Hugging Face
- Papers with Code
- Latent Space
- Simon Willison
- Andrej Karpathy
- arXiv cs.AI/cs.LG/cs.CL

健康领域优先源：

- PubMed
- Cochrane
- NIH
- WHO
- ACSM
- ISSN
- Examine
- 系统综述
- RCT
- 队列研究

### 第二版新增能力

- 自动拉取 RSS/API 数据。
- 自动去重。
- 自动按领域分类。
- 自动生成候选资讯池。
- 自动打初始标签。
- 自动生成每日候选摘要。
- 半自动调用 Gemini/GPT/Grok。
- 自动保存模型输出和来源引用。
- 自动将高价值条目送入深挖队列。
- 自动生成三日深挖候选主题。

### 第二版仍保留人工审核

- 是否采信模型判断。
- 是否进入永久知识库。
- 健康相关结论是否可发布。
- 是否使用平台内容草稿。
- 是否新增或修改主题地图。

### 第二版完成度

第二版完成后，白皮书 Stage 1 应达到 85%-90%。

主要未完成部分是 X/Grok 的高质量实时数据自动化、全模型 API 自动编排、自动内容发布和完全无人值守质检。

## Stage 1.2: 第三版，全自动数据流总线

### 版本目标

实现白皮书第一阶段的完整闭环：

```text
每日资讯抓取 -> 知识库对比分析 -> 多平台格式化输出
```

### 第三版完整能力

- 定时采集 X、arXiv、HN、GitHub、YouTube、Reddit、Google News、特定博主。
- 自动聚类同一事件的多个来源。
- 自动判断资讯新颖度、可信度和重要性。
- 自动与本地知识库进行对比。
- 自动发现知识冲突、过时内容和新增趋势。
- 自动调用 Grok 判断实时语境和 X 讨论强度。
- 自动调用 Gemini 进行论文、文献和长上下文深度验证。
- 自动调用 GPT/Codex 生成结构化笔记、报告和平台草稿。
- 自动更新主题地图、索引和上下文包。
- 自动生成每日资讯、三日深挖、周报、月报。
- 自动生成不同平台、不同人格的内容版本。
- 自动进行隐私、版权、健康风险和来源完整性检查。
- 自动将高风险内容标记为人工审核。

### 第三版 100% 验收标准

- 用户不需要手动复制粘贴常规资讯。
- 所有进入系统的信息都有来源、时间、隐私等级、可信度和处理状态。
- 所有健康相关结论都有证据等级和风险边界。
- 所有平台草稿都能追溯回原始来源和知识库条目。
- 系统可以自动指出新信息与既有知识库的关系。
- 系统可以自动发现冲突、过时和待深挖内容。
- 系统可以在无人值守状态下生成日报和候选内容。
- 人类主要负责审核、判断、修正和战略方向。

### 第三版后的下一阶段入口

完成 Stage 1.2 后，MindVault 将具备进入白皮书 Stage 2 的基础：

```text
结构化知识资产 -> 图谱化实体关系 -> GraphRAG -> 网状知识推理
```

## 当前第一版不是重复劳动

Stage 1.0 做的是未来自动化必须依赖的稳定接口：

- 目录结构。
- 元数据协议。
- 隐私协议。
- 证据等级协议。
- 资讯/知识分离协议。
- 平台人格协议。
- 上下文导出协议。
- 日报/周报/深挖报告协议。
- 命令行系统入口。

未来全自动替换的是人工采集和人工模型调用，不替换这些协议。

因此，Stage 1.0 是白皮书第一阶段的地基，不是临时方案。
