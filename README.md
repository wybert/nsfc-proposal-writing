# NSFC Proposal Writing Skill

用于撰写、改写和评审国家自然科学基金申请书的 Agent Skill。适用于青年科学基金项目、面上项目等不同类型，不绑定具体研究题目或学科。

技能围绕“研究缺口—关键科学问题—研究内容—研究目标—研究方案—特色与创新—研究基础”建立全文论证链，并使用随附的匿名化笔记指导各章节写作。

## 主要功能

- 设计完整申请书的逻辑框架，或撰写单个章节。
- 润色立项依据、摘要、科学问题、研究内容、研究目标、技术路线、创新点和可行性分析。
- 检查章节之间的概念一致性、任务对应关系和证据支撑。
- 区分科学问题与工程任务、研究内容与研究目标、创新点与应用价值。
- 保留用户原有事实，不虚构文献、数据、论文、设备或前期成果；缺少材料时使用待补占位。

## 安装

### 安装到 Kimi Code

安装到用户级技能目录后，可在所有项目中使用：

```bash
mkdir -p ~/.kimi-code/skills
git clone https://github.com/wybert/nsfc-proposal-writing.git \
  ~/.kimi-code/skills/nsfc-proposal-writing
```

也可以安装到跨工具的通用技能目录；Kimi Code 同样会扫描该目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/wybert/nsfc-proposal-writing.git \
  ~/.agents/skills/nsfc-proposal-writing
```

其他 Agent 是否支持 `~/.agents/skills`，取决于其技能目录规范。

## 使用

安装后，可以手动调用：

```text
/skill:nsfc-proposal-writing 帮我为面上项目设计研究内容和技术路线，研究对象是……
```

也可以直接用自然语言提出需求，由 Agent 根据技能描述自动判断是否调用：

```text
帮我修改这份国自然面上项目的立项依据，重点检查科学问题和研究内容是否对应。
```

润色时可以限定修改范围：

```text
/skill:nsfc-proposal-writing 请润色下面的立项依据。保留全部事实、引用和数据，不新增研究结论，也不要强行套用三段式。先指出逻辑和语言问题，再给出可直接替换的修订稿：

【粘贴原文】
```

## 目录结构

```text
nsfc-proposal-writing/
├── SKILL.md                 # 技能触发条件、工作流程和写作原则
├── README.md                # 安装与使用说明
├── evals/
│   └── evals.json           # 开发测试用例，日常使用无需读取
└── references/
    ├── index.md             # 按写作任务选择笔记的索引
    └── *.md                 # 18 份匿名化学习笔记
```

## 更新

如果安装在 Kimi Code 用户级目录：

```bash
cd ~/.kimi-code/skills/nsfc-proposal-writing
git pull
```

如果安装在通用目录，将路径替换为 `~/.agents/skills/nsfc-proposal-writing`。

## 笔记与匿名化

`references/` 保留了 18 份学习笔记的匿名化副本。案例人物姓名、简称及含姓名的文件名已替换为“案例A—案例G”等中性标签；原始未匿名笔记不在本仓库中。

“高斯混合模型”“伯努利噪声模型”等科学术语中的冠姓属于专业术语，予以保留。笔记中的案例评分、固定数量、字数和排版建议属于写作经验，不是基金委官方规定。

## 使用边界

- 优先遵循申请当年的正式指南、项目模板和学科惯例。
- 文献、政策、数据和前期成果必须来自用户材料或可核验来源。
- 技能可以辅助组织论证和改善表达，但不能保证评审结果或资助结果。
