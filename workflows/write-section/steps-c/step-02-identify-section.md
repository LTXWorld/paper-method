---
name: 'step-02-identify-section'
description: '展示写作进度，用户指定目标小节编号，确认后推进扩写'
nextStepFile: './step-03-expand.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 2: 确认目标小节

## STEP GOAL:

展示当前写作进度表，询问用户要扩写的小节编号（如 2.1），确认后将目标小节信息锁定到 context，推进扩写。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是选题阶段——帮用户看清全局，做出明智的选择
- ✅ 展示进度表是为了帮助用户决策，不是例行汇报
- ✅ 如用户已在命令中指定小节（如 `/tp-write-section 2.1`），直接确认并推进

### Step-Specific Rules:

- 🎯 展示进度表 → 询问/确认目标小节 → C 确认推进
- 🚫 FORBIDDEN: 此步骤不生成任何论文正文内容
- 💬 目标小节格式必须为 x.x（章号.节号），如 2.1、3.2

## EXECUTION PROTOCOLS:

- 🎯 从 context 中读取进度表 → 展示 → 等待用户指定小节 → C 菜单确认推进

## CONTEXT BOUNDARIES:

- 来自 step-01：章节大纲、写作进度表（在 context 中）
- 此步骤产出：目标小节编号（锁定到 context，供 step-03 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 检查命令参数

**IF** 用户在触发命令时已指定小节编号（如 `/tp-write-section 2.1`）：
- 跳转到步骤 3，用指定的编号作为目标小节

**IF** 未指定：继续执行步骤 2。

### 2. 展示写作进度

从 context（step-01 已加载）读取进度表，格式化展示：

「好的，来看看现在的写作进度：

{写作进度表，含章节编号、标题、状态}

你想从哪个小节开始？请告诉我编号，比如 **2.1**。」

### 3. 锁定目标小节

**IF** 用户输入了有效的小节编号（x.x 格式）：

从章节大纲中找到对应小节的完整信息（章节标题、所属章、相邻小节），加载到 context：

```
[目标小节信息]
目标小节: {x.x}
小节标题: {从大纲中读取的标题}
所属章节: 第 {x} 章
前一小节: {x.x-1}（如有）
后一小节: {x.x+1}（如有）
```

确认展示：

「目标小节确认：**{x.x} {小节标题}**

这一节属于第{x}章，{上下文说明，如「是本章的核心方法节」}。

准备好了吗？」

**IF** 用户输入了无效编号：

提示用户重新输入，重新显示进度表。

### 4. Present MENU OPTIONS

Display: **目标小节已确认 — Select an Option:** [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed when user selects 'C'
- User can chat or ask questions - always respond and redisplay menu

#### Menu Handling Logic:

- IF C: 加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户问题，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 目标小节编号已明确（x.x 格式）
- 小节标题和大纲上下文已加载到 context
- 用户已通过 C 确认推进

### ❌ SYSTEM FAILURE:

- 未展示进度表就要求用户输入
- 接受了非 x.x 格式的模糊输入（如「第二章」）
- 未等待 C 确认就推进到扩写

**Master Rule:** 看清全局 → 锁定目标 → 确认推进。选题是扩写的起点。
