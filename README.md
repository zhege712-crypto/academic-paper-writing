# academic-paper-writing

A structured, evidence-grounded Agent Skill for planning, drafting, revising, compressing, translating, and auditing Chinese and English academic manuscripts (journal papers, conference papers, engineering/simulation studies, theses, and reviewer responses).

一个面向中英文学术论文（期刊论文、会议论文、工程/仿真研究、学位论文及审稿意见回复）的 Agent Skill，覆盖全篇架构规划、分段写作、结构压缩、中英学术改写与投稿前质检。

---

## Highlights / 核心特点

- **Whole-Paper First / 先架构后润色**：先明确核心论点、章节职责、证据链与压缩方案，再动笔写正文，避免“流水账式”堆砌。
- **Human-Readable Prose / 面向人类工作记忆的表达**：优先短句与清晰衔接（英文默认约 14–22 词/句），段内形成有机整体，用词平实准确、先讲直觉再引符号。
- **Structured Abstract & Introduction / 规范摘要与四段式引言**：
  - **Abstract**：背景（可选）→ 动机 → 方法 → 实验结果 → 结论五要素，英文默认 200–250 词，默认避免密集阿拉伯数字堆砌。
  - **Introduction**：四段式结构（背景 → 递进且环环相扣的前人研究与动机 → 纯方法概述、不夹带具体仿真/实验配置 → 分点贡献）；每点贡献采用平实主动语态（`We ...`）的三层写法（效果 → 与前人比较 → 具体收束并呼应第一层），不加空泛加粗小标题。
- **Restrained Typography & Calibrated Claims / 克制排版与严谨用词**：杜绝无意义的斜体与句中黑体；严格区分专业术语边界（如数学证明 `prove` 与仿真/实验支持 `show/indicate`、任务完成率与碰撞安全等），拒绝“把话说满”和防御性套话。
- **Modular Reference Library / 17 份按需加载参考手册**：针对中英文写作规范、期刊架构、研究空白与贡献、方法与公式、图表与结果讨论、审稿质检、投稿期刊匹配、去防御性改写等提供独立参考文件，按任务按需读取。

---

## Repository Structure / 目录结构

```text
academic-paper-writing/
├── SKILL.md                  # Skill control layer, routing, core rules & default style preferences
├── agents/
│   └── openai.yaml           # Agent UI metadata & invocation descriptor
└── references/               # 17 modular topic-specific reference guides
    ├── bilingual-writing-rules.md
    ├── engineering-domain-examples.md
    ├── engineering-empirical-and-simulation-template.md
    ├── engineering-equations-and-notation.md
    ├── experiment-methods.md
    ├── literature-review.md
    ├── manuscript-spine-and-audit.md
    ├── material-to-journal-revision.md
    ├── paper-quality-review.md
    ├── research-gap-and-contribution.md
    ├── results-and-discussion.md
    ├── revision-and-polishing.md
    ├── target-journal-fit.md
    ├── terminology-and-phrases.md
    ├── top-journal-section-patterns.md
    ├── whole-manuscript-architectures.md
    └── writing-workflow.md
```

---

## Installation / 安装方式

### Option 1: Skills CLI

```bash
npx skills add zhege712-crypto/academic-paper-writing
```

### Option 2: Manual Clone

Clone directly into your agent's skills directory (for example `~/.agents/skills/academic-paper-writing`):

```bash
git clone https://github.com/zhege712-crypto/academic-paper-writing.git ~/.agents/skills/academic-paper-writing
```

---

## Usage / 使用方式

This skill uses explicit invocation so it does not interfere with general writing or coding tasks. Trigger it by naming the skill in your prompt:

本技能采用显式触发边界，避免误触发普通文档或代码任务。在对话中直接点名即可启用：

- `$academic-paper-writing`
- `academic-paper-writing`
- `学术论文写作`

Example prompts / 示例提示词：

- `Use $academic-paper-writing to revise the Abstract and Introduction into a cohesive journal-style version.`
- `使用学术论文写作技能，先对这份草稿做结构诊断与压缩规划，再改写 Results and Discussion。`
