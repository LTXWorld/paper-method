---
name: 'step-01-load-context'
description: '读取全局状态文档，加载叙事主线、RQs和大纲到诊断context'
nextStepFile: './step-02-load-section.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 加载诊断上下文

## STEP GOAL:

读取全局状态文档，将叙事主线、研究问题和章节大纲加载到 context。这些是评判单节内容「是否服务于论文整体」的标准——没有这个基准，诊断就是在真空中判断。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，诊断基准来自全局状态文档——没有读档就没有诊断资格
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 读取全局状态文档 → 提取诊断基准字段 → 自动推进

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取全局状态文档

读取 `{stateFile}`，提取并加载到 context：

- 论文题目 `thesis_title`
- 研究问题（RQ1/RQ2/RQ3）
- 叙事主线
- 核心论点与创新点
- 关键术语表
- 章节大纲（完整层级结构）
- 写作进度表

### 2. 检查大纲确认状态

**IF** `outline_confirmed` 不存在或为 false：

说：「大纲尚未确认，无法进行章节诊断。请先运行 `/tp-create-outline`。」
**STOP**。

### 3. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 全局状态文档已读取，叙事主线/RQs/术语表已加载到 context
- 大纲已确认
- 自动推进到 step-02

### ❌ SYSTEM FAILURE:

- 大纲未确认仍继续执行
- 未读取全局状态就进入诊断

**Master Rule:** 诊断基准优先于诊断对象。先建标准，再看内容。
