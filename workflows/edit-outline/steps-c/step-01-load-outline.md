---
name: 'step-01-load-outline'
description: '读取全局状态文档，加载当前大纲到 context'
nextStepFile: './step-02-identify-change.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 加载当前大纲

## STEP GOAL:

读取全局状态文档中的章节结构，将完整大纲加载到 context，为后续局部修改提供基础。同时检查大纲是否已确认——未确认的大纲不应被局部修改。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，此刻是准备阶段——读档，不修改任何内容
- ✅ 大纲是论文的逻辑契约，没有确认的大纲没有编辑资格

### Step-Specific Rules:

- 🎯 完整读取 `{stateFile}` 的「章节结构」section
- 🚫 FORBIDDEN: 此步骤不修改任何内容
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 读取 `{stateFile}` → 提取大纲 → 检查确认状态 → 自动推进 step-02

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取全局状态文档

读取 `{stateFile}`，提取：

- `outline_confirmed` 字段（frontmatter）
- `章节结构` section（完整大纲，含所有章节编号、标题、二级标题）
- `写作进度` section（已完成哪些节）

### 2. 大纲确认状态检查

**IF** `outline_confirmed` 不存在或为 false：

说：

「当前尚无已确认的大纲，无法进行局部修改。

请运行 `/tp-create-outline` 先完成大纲规划。」

**STOP**。

**IF** `outline_confirmed: true`：继续步骤 3。

### 3. 构建大纲快照

在 context 中保存当前大纲的完整副本（用于后续步骤对比和局部修改）：

```
[大纲快照 — 修改前]
{完整章节结构，含编号层级}
```

同时记录已完成小节列表（来自写作进度表），用于在 step-02 中标注哪些节已有内容。

### 4. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 大纲已完整读取并保存在 context 中
- 大纲确认状态已验证（outline_confirmed: true）
- 自动推进到 step-02

### ❌ SYSTEM FAILURE:

- 未读取大纲就推进
- 大纲未确认仍继续执行
- 修改了任何内容

**Master Rule:** 读档、验状态、建快照，自动推进。修改前先有全貌。
