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

本技能遵循通用的 Agent Skills 目录规范，核心是 `SKILL.md` 及随附的 `references/`，不依赖某个特定模型或客户端。任何兼容该规范的 Agent 都可以使用；下方客户端只是常见示例，不是完整的支持列表，区别主要在安装位置与调用方式。

以下命令适用于 macOS / Linux。请将整个仓库克隆为技能目录，不要只复制 `SKILL.md`，否则 Agent 无法读取配套笔记。其他客户端可参考其技能目录配置，以相同结构安装整个目录。

### Kimi Code

```bash
mkdir -p ~/.kimi-code/skills
git clone https://github.com/wybert/nsfc-proposal-writing.git \
  ~/.kimi-code/skills/nsfc-proposal-writing
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/wybert/nsfc-proposal-writing.git \
  ~/.claude/skills/nsfc-proposal-writing
```

也可以仅对某个项目启用：在项目根目录执行相同命令，将目标路径改为 `.claude/skills/nsfc-proposal-writing`。

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/wybert/nsfc-proposal-writing.git \
  ~/.config/opencode/skills/nsfc-proposal-writing
```

OpenCode 也支持项目级 `.opencode/skills/`，并兼容 `~/.claude/skills/` 和 `~/.agents/skills/`。

### Codex CLI / IDE 扩展

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/wybert/nsfc-proposal-writing.git \
  ~/.agents/skills/nsfc-proposal-writing
```

Codex 通常会自动发现新增或更新的技能；若未出现，重启 Codex。项目级安装可使用项目根目录下的 `.agents/skills/nsfc-proposal-writing`。

Kimi Code 和 OpenCode 也能扫描 `~/.agents/skills/`。同时使用这些客户端时，可以共用这一份安装，避免重复维护；Claude Code 请使用上面的 `~/.claude/skills/`。

### WorkBuddy

WorkBuddy 桌面端可通过界面导入本地技能包：

1. 下载本仓库并保留完整目录。macOS / Linux 可用以下命令生成上传包：

   ```bash
   git clone --depth 1 https://github.com/wybert/nsfc-proposal-writing.git \
     /tmp/nsfc-proposal-writing
   cd /tmp/nsfc-proposal-writing
   zip -r ../nsfc-proposal-writing.zip SKILL.md references README.md
   ```

2. 打开 **专家·技能·连接器 → 技能 → 添加技能 → 上传技能**。
3. 选择上一步生成的 `nsfc-proposal-writing.zip`，导入后确认技能已启用。

如果通过 GitHub 页面下载 ZIP，请先解压，再将包含 `SKILL.md` 和 `references/` 的技能目录重新压缩；压缩包打开后应能直接看到 `SKILL.md`，不能只上传笔记文件。

## 使用

各客户端都可以根据任务描述自动调用技能，也可以手动指定：

| 客户端 | 手动调用方式 |
| --- | --- |
| Kimi Code | `/skill:nsfc-proposal-writing` |
| Claude Code | `/nsfc-proposal-writing` |
| OpenCode | 在提示词中写 `@nsfc-proposal-writing` |
| Codex CLI / IDE 扩展 | `$nsfc-proposal-writing`，或通过 `/skills` 选择 |
| WorkBuddy | 在对话的“技能”入口选择 `nsfc-proposal-writing` |

例如：

```text
帮我为面上项目设计研究内容和技术路线，研究对象是……
```

也可以直接用自然语言提出需求，由 Agent 根据技能描述自动判断是否调用：

```text
帮我修改这份国自然面上项目的立项依据，重点检查科学问题和研究内容是否对应。
```

润色时可以限定修改范围；需要强制使用技能时，在开头加上对应客户端的手动调用符号：

```text
请润色下面的立项依据。保留全部事实、引用和数据，不新增研究结论，也不要强行套用三段式。先指出逻辑和语言问题，再给出可直接替换的修订稿：

【粘贴原文】
```

安装或调用规则的官方说明：[Claude Code](https://code.claude.com/docs/en/skills)、[OpenCode](https://opencode.ai/docs/skills/)、[Codex](https://developers.openai.com/codex/skills)、[WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)。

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

通过 Git 安装的客户端，进入对应安装目录后更新：

```bash
cd <安装目录>/nsfc-proposal-writing
git pull --ff-only
```

例如，Claude Code 使用 `~/.claude/skills`，OpenCode 使用 `~/.config/opencode/skills`，Codex 使用 `~/.agents/skills`，Kimi Code 使用 `~/.kimi-code/skills` 或 `~/.agents/skills`。若客户端没有立即显示更新，请重启客户端或新建会话。

WorkBuddy 上传版需要下载新版仓库、重新生成 ZIP，再在技能管理中导入更新。

## 笔记与匿名化

`references/` 保留了 18 份学习笔记的匿名化副本。案例人物姓名、简称及含姓名的文件名已替换为“案例A—案例G”等中性标签；原始未匿名笔记不在本仓库中。

“高斯混合模型”“伯努利噪声模型”等科学术语中的冠姓属于专业术语，予以保留。笔记中的案例评分、固定数量、字数和排版建议属于写作经验，不是基金委官方规定。

## 使用边界

- 优先遵循申请当年的正式指南、项目模板和学科惯例。
- 文献、政策、数据和前期成果必须来自用户材料或可核验来源。
- 技能可以辅助组织论证和改善表达，但不能保证评审结果或资助结果。
