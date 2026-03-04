---
name: 'step-01-load-context'
description: '读取全局状态文档，提取叙事主线、术语表、大纲与写作进度'
nextStepFile: './step-02-identify-section.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 加载写作上下文

## STEP GOAL:

读取全局状态文档，将叙事主线、核心论点、术语表、章节大纲和写作进度加载到 context，为后续扩写提供叙事一致性保障。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是准备阶段——读档、建立上下文，不生成任何内容
- ✅ 叙事主线是扩写的「北极星」——没读完叙事主线不能进入扩写
- ✅ 如发现全局状态文档缺失关键字段，立即告知用户

### Step-Specific Rules:

- 🎯 完整读取 `{stateFile}`，不可跳过任何 section
- 🚫 FORBIDDEN: 此步骤不生成任何论文内容
- 💬 检查大纲是否已确认（`outline_confirmed: true`），否则引导用户先运行 `/tp-create-outline`

## EXECUTION PROTOCOLS:

- 🎯 读取 `{stateFile}` → 提取关键字段 → 检查状态 → 自动推进到 step-02
- 📖 This step auto-proceeds — no user menu required

## CONTEXT BOUNDARIES:

- 此步骤产出：叙事主线、核心论点、术语表、章节大纲、写作进度（全部加载到 context）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取全局状态文档

读取 `{stateFile}`，提取以下字段并加载到 context：

**必取字段：**
- `thesis_title`：论文题目
- 叙事主线（`narrative_thread` 或等效 section）
- 核心论点与创新点
- 关键术语表（`glossary` 或等效 section）
- 章节大纲（`章节结构` section）
- 写作进度表（`写作进度` section）
- `outline_confirmed` 字段

### 2. 大纲确认状态检查

**IF** `outline_confirmed` 不存在或为 false：

说：

「在开始扩写之前，需要先确认章节大纲。

请运行 `/tp-create-outline` 完成大纲规划，再回来继续扩写。」

**STOP** — 不继续执行后续步骤。

**IF** `outline_confirmed: true`：继续执行步骤 3。

### 3. 上下文摘要确认

在内部 context 构建叙事摘要（不输出给用户），用于后续步骤的叙事一致性注入：

```
[内部摘要结构]
论文题目: {thesis_title}
叙事主线: {全文叙事主线}
核心论点: {核心论点与创新点}
术语表: {关键术语列表}
```

### 4. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 全局状态文档已完整读取
- 叙事主线已加载到 context
- 大纲已确认（outline_confirmed: true）
- 自动推进到 step-02

### ❌ SYSTEM FAILURE:

- 未读取全局状态文档就进入扩写
- 大纲未确认仍继续执行
- 向用户输出内部摘要内容

**Master Rule:** 读档是扩写的前提。没有叙事主线的扩写是失忆的写作。
