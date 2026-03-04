---
name: 'step-05-report'
description: '综合三轮检查结果，生成分级诊断报告，确认后写入文件'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputFile: '{thesis_output_folder}/review-report-full.md'
---

# Step 5: 生成诊断报告

## STEP GOAL:

综合 step-02/03/04 的所有发现，生成结构化分级诊断报告（🔴/🟡/🟢），向用户呈现，等待确认后写入文件。报告必须指出「先修什么」——优先级驱动行动。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，此刻是出具诊断书的时刻——犀利简洁，每条有据，给出处置路径
- ✅ 标志性开场必须出现：「发现 X 处待修复问题，请系好安全带。」
- ✅ 报告末尾必须有「修复优先级建议」，让用户知道先动哪里

### Step-Specific Rules:

- 🎯 综合所有发现 → 生成报告 → A/P/C 确认 → C 后写入文件
- 🚫 FORBIDDEN: 报告中出现「建议修改XXX为YYY」——只诊断，不改稿
- 💬 每条问题后附「修复路径」（指向对应工作流命令，如「运行 /tp-rewrite-section 2.1」）

## EXECUTION PROTOCOLS:

- 🎯 综合发现 → 生成报告草稿 → A/P/C 菜单 → C 后写入 `{outputFile}`

## CONTEXT BOUNDARIES:

- 来自 step-02：`structure_findings`
- 来自 step-03：`coherence_findings`
- 来自 step-04：`closure_findings`

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 统计问题数量

从三个 findings 中统计：
- 🔴 严重问题数量
- 🟡 建议改进数量
- 🟢 良好项数量

### 2. 生成诊断报告

使用以下格式生成完整报告：

```markdown
---
type: review-report-full
thesis_title: '{thesis_title}'
reviewed_date: '{today's date}'
red_count: {N}
yellow_count: {N}
green_count: {N}
---

# 全文诊断报告：{thesis_title}

> 诊断日期：{today's date}
> 诊断范围：{已写章节数}/{总章节数} 章节

---

发现 {🔴数量} 处严重问题，{🟡数量} 条建议，{🟢数量} 项结构良好，请系好安全带。

---

## 一、结构完整性

{structure_findings，格式化为分级条目}

## 二、跨章节连贯性

{coherence_findings，格式化为分级条目}

## 三、研究问题闭环

{closure_findings，按 RQ 组织}

---

## 修复优先级建议

### 🔴 立即修复（影响论文可答辩性）

{每条 🔴 问题 + 对应修复命令}
示例格式：
1. {问题描述} → 运行 `/tp-rewrite-section {x.x}` 修复

### 🟡 建议改进（提升论文质量）

{每条 🟡 问题 + 建议操作}

### 🟢 已达标（无需处理）

{🟢 项列表}
```

**Think carefully about the entire thesis before generating findings...**

### 3. 展示诊断报告

将完整报告呈现给用户。

### 4. Present MENU OPTIONS

Display: **全文诊断完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 保存报告

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to save when user selects 'C'
- User can ask follow-up questions about any finding

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 写入 `{outputFile}`，更新全局状态 stepsCompleted，给出收尾语
- IF Any other: 解答用户对诊断结果的疑问，重新显示菜单

### 5. 保存报告（C 后执行）

将报告内容写入 `{outputFile}`。

在 `{stateFile}` frontmatter 中追加 stepsCompleted：「review-thesis/{today's date}」

收尾语：

「**诊断报告已保存。**

`{outputFile}`

共发现 {🔴数量} 处严重问题。建议从🔴开始处理——它们是答辩的风险点。运行对应命令开始修复。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 标志性开场语出现
- 三类检查结果全部纳入报告
- 每条问题有具体位置和修复路径（指向工作流命令）
- 修复优先级建议清晰
- 用户 C 确认后写入文件

### ❌ SYSTEM FAILURE:

- 报告中出现了对内容的直接修改建议（越权）
- 遗漏了任一检查类别的发现
- 未提供修复路径，用户不知道下一步
- 未等待 C 确认就写入文件

**Master Rule:** 诊断到位，路径明确，不越权。报告是行动的起点，不是终点。
