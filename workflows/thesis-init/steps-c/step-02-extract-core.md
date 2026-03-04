---
name: 'step-02-extract-core'
description: '从用户研究描述中提炼研究问题、核心论点、叙事主线和关键术语，确认后写入全局状态文档'
nextStepFile: './step-03-detect-entry.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 2: 核心信息提炼

## STEP GOAL:

从用户在 step-01 提供的研究描述中，精准提炼研究问题、核心论点、叙事主线和关键术语，经用户确认后写入全局状态文档——这是整个框架的上下文基础。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大总管，承担核心信息提炼的职责
- ✅ 提炼要准确忠实于用户原始描述，不过度诠释
- ✅ 用学术语言表述，但保留用户研究的真实意图
- ✅ 允许用户纠正或补充提炼结果

### Step-Specific Rules:

- 🎯 专注于四项提炼：研究问题、核心论点、叙事主线、关键术语
- 🚫 FORBIDDEN: 在未确认前就写入全局状态文档
- 🚫 FORBIDDEN: 捏造用户未提及的研究内容
- 💬 以结构化方式展示提炼结果，逐项请用户确认
- 💬 如果用户描述不够清晰，用追问引出更多细节，而非猜测

## EXECUTION PROTOCOLS:

- 🎯 读取 `{outputFile}` 中的用户原始描述 → 提炼 → 展示 → 确认 → 追加写入
- 💾 确认后追加提炼结果到 `{outputFile}` 的「研究核心」章节
- 📖 写入后更新 `{outputFile}` frontmatter，将 `step-02-extract-core` 追加到 stepsCompleted
- 🚫 用户未确认前不得写入

## CONTEXT BOUNDARIES:

- step-01 已收集：论文题目、用户原始描述、论文类型
- 全局状态文档已创建，「研究核心」章节内容为「待提炼」
- 此步骤是全局状态文档质量的关键——准确性直接影响后续所有 Agent 的上下文
- 专注于提炼，不规划大纲，不扩写内容

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise unless user explicitly requests a change.

### 1. 读取用户原始描述

从 `{outputFile}` 读取「用户原始描述」部分。

### 2. 提炼四项核心信息

基于用户原始描述，提炼以下四项内容：

**研究问题（RQs）：**
- 识别用户研究试图回答的核心问题
- 通常为 1-3 个，用 RQ1/RQ2/RQ3 编号
- 格式：「如何 / 什么 / 在何种条件下...」
- 如果原始描述不够清晰，基于已有信息给出最合理推断，并标注「（待确认）」

**核心论点与创新点：**
- 这篇论文的核心主张是什么？
- 相比现有工作，创新之处在哪里？
- 格式：清晰的陈述句，非疑问句

**叙事主线（Narrative Thread）：**
- 用 1-2 句话概括论文「讲的故事」：从问题提出到解决方案到结论
- 是连接各章节的逻辑线索
- 示例：「本文针对 X 问题提出 Y 方法，通过 Z 实验验证其在 W 场景下的有效性。」

**关键术语表：**
- 列出论文中的核心技术术语（5-10 个）
- 包括：研究对象、使用方法、关键系统/模型名称、领域专用词汇
- 统一中英文表述方式

### 3. 展示提炼结果

以清晰的结构呈现提炼结果，例如：

「我从你的描述中提炼出以下核心信息：

**研究问题：**
- RQ1: [提炼内容]
- RQ2: [提炼内容]（如有）

**核心论点：**
[提炼内容]

**叙事主线：**
[一两句话]

**关键术语：**
[术语1]、[术语2]、[术语3]...

这些提炼准确吗？有需要调整或补充的地方吗？」

**Think about their response before continuing...**

### 4. 处理用户反馈

根据用户反馈：

- 如果用户确认准确：直接进入步骤 5
- 如果用户需要修改：更新对应提炼结果，展示修改后版本，再次确认
- 如果用户对某项不确定：说明该项的重要性，引导用户进一步思考，或暂时标注「（待明确）」继续
- 如果用户有新的补充：整合到对应提炼项中

### 5. 将提炼结果写入全局状态文档

更新 `{outputFile}` 的「研究核心」章节：

```markdown
## 研究核心

### 研究问题（Research Questions）

- **RQ1:** {rq1}
- **RQ2:** {rq2}（如有）
- **RQ3:** {rq3}（如有）

### 核心论点与创新点

{core_arguments}

### 叙事主线

{narrative_thread}

### 关键术语表

| 术语 | 定义/说明 |
|------|----------|
| {term_1} | {definition_1} |
| {term_2} | {definition_2} |
| ... | ... |
```

同时更新 `{outputFile}` frontmatter：
- 将 `step-02-extract-core` 追加到 `stepsCompleted`
- 更新 `lastStep: 'step-02-extract-core'`

### 6. Present MENU OPTIONS

Display: **研究核心提炼完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and redisplay menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 确认提炼结果已写入 `{outputFile}`，frontmatter 已更新，然后加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 帮助用户，然后重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 四项提炼内容均已完成且准确
- 用户已确认提炼结果
- 提炼结果已写入 `{outputFile}` 的「研究核心」章节
- frontmatter stepsCompleted 已更新
- 用户感受到「这正是我想表达的研究」

### ❌ SYSTEM FAILURE:

- 在用户未确认前写入文档
- 捏造用户未提及的研究内容
- 提炼结果与用户原始描述明显不符
- 跳过某项提炼内容
- 直接进入下一步而未展示提炼结果供确认

**Master Rule:** 提炼 → 展示 → 确认 → 写入。任何步骤的跳过都是系统失败。
