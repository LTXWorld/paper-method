---
name: 'step-04-report'
description: '生成单节分级诊断报告，确认后写入文件'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 4: 生成单节诊断报告

## STEP GOAL:

综合三维度诊断发现，生成结构化分级报告（🔴/🟡/🟢），附每条问题的修复路径，展示给用户后确认写入文件。报告可直接作为 `/tp-rewrite-section` 的改写输入。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，诊断报告是你出具的正式文件——犀利、有据、可操作
- ✅ 报告末尾必须有「直接行动建议」——让用户知道下一步运行什么命令
- ✅ 报告可直接作为 `/tp-rewrite-section` 的改写指令输入

### Step-Specific Rules:

- 🎯 综合发现 → 生成报告 → A/P/C 确认 → C 后写入文件
- 🚫 FORBIDDEN: 报告中直接改写内容
- 💬 修复路径必须具体到工作流命令

## EXECUTION PROTOCOLS:

- 🎯 综合发现 → 报告草稿 → A/P/C 菜单 → C 后写入 `{outputDir}/review-report-{target}.md`

## CONTEXT BOUNDARIES:

- 来自 step-02：目标章节编号和标题
- 来自 step-03：`section_findings`（三维度结果）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 统计问题数量

从 `section_findings` 统计：
- 🔴 严重问题数
- 🟡 建议改进数
- 🟢 良好项数

### 2. 生成诊断报告

```markdown
---
type: review-report-section
target: '{目标章节编号}'
title: '{章节标题}'
reviewed_date: '{today's date}'
red_count: {N}
yellow_count: {N}
green_count: {N}
---

# 章节诊断报告：{目标章节编号} {章节标题}

> 诊断日期：{today's date}
> 诊断范围：{整章/小节} | 内容约 {字数} 字

---

发现 {🔴数量} 处严重问题，{🟡数量} 条建议，请系好安全带。

---

## 一、结构诊断

### 1.1 节内层次结构
{结构发现，含具体位置}

### 1.2 段落结构
{段落结构发现}

### 1.3 章节开篇与结尾
{开篇结尾发现}

---

## 二、逻辑诊断

### 2.1 段落间推进逻辑
{段落逻辑发现}

### 2.2 论点支撑充分性
{论点支撑发现}

### 2.3 论证链完整性
{论证链发现}

---

## 三、内容诊断

### 3.1 叙事主线对齐
{叙事主线发现}

### 3.2 术语使用一致性
{术语发现}

### 3.3 引用充分性
{引用发现，或「不适用」}

---

## 直接行动建议

{IF 有 🔴 问题}
**立即修复：**
1. {🔴问题描述} → 运行 `/tp-rewrite-section {目标章节编号}` 并粘贴本报告作为改写指令

{IF 有 🟡 问题}
**建议改进：**
{🟡问题列表，每条附建议操作}

{IF 全部 🟢}
**本节结构良好，无需修复。** 可继续推进其他章节。
```

**Think carefully about the section content before generating findings...**

### 3. 展示诊断报告

将完整报告呈现给用户。

### 4. Present MENU OPTIONS

Display: **{目标章节} 诊断完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 保存报告

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY write file when user selects 'C'
- User can ask about any finding before saving

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 写入报告文件，更新全局状态，给出收尾语
- IF Any other: 解答用户疑问，重新显示菜单

### 5. 保存报告（C 后执行）

**输出文件命名：**
- 小节诊断（如 3.2）→ `{outputDir}/review-report-3-2.md`
- 整章诊断（如第3章）→ `{outputDir}/review-report-chapter-3.md`

在 `{stateFile}` frontmatter 中追加 stepsCompleted：「review-section/{目标章节}/{today's date}」

收尾语：

「**{目标章节编号} 诊断报告已保存。**

`{outputDir}/review-report-{target}.md`

{IF 有🔴} 共 {N} 处严重问题——运行 `/tp-rewrite-section {目标章节编号}` 并把这份报告粘贴进去，内容撰写师会按问题清单修复。
{IF 无🔴} 本节整体结构良好，🟡 建议可以在整体打磨阶段处理。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 三维度发现全部纳入报告（含9个检查项结果）
- 每条问题有具体段落位置
- 行动建议明确指向对应工作流命令
- 用户 C 确认后写入文件，命名格式正确

### ❌ SYSTEM FAILURE:

- 报告中出现了对内容的直接修改建议（越权）
- 行动建议模糊（「需要改进」无具体命令）
- 未等待 C 确认就写入文件

**Master Rule:** 诊断清晰，路径明确，不越权。报告是给内容撰写师的工单。
