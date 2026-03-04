---
name: 'step-01-load-terms'
description: '读取全局状态文档术语表，建立润色基准'
nextStepFile: './step-02-load-section.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 加载术语表

## STEP GOAL:

读取全局状态文档中的关键术语表，将标准术语映射关系加载到 context，作为术语一致性润色的基准。同时记录论文语言配置（中文/英文），确保润色方向正确。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是学术润色师，术语表是你的标准字典——没有它就无法保证术语统一
- 📖 This step auto-proceeds — no user menu required

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取全局状态文档

读取 `{stateFile}`，提取：

- 关键术语表（`glossary` 或等效 section）：每个概念的标准术语及禁止使用的非标准变体
- `document_output_language`（润色时的目标语言，通常为中文）
- 论文题目（用于上下文感知）

### 2. 构建术语映射（内部 context）

建立「非标准 → 标准」映射表，例如：

```
[术语映射]
「深度学习」←→「DNN」←→「神经网络」 → 标准术语：{术语表中的标准选择}
...（所有术语表条目）
```

**IF** 术语表为空或不存在：

加载空映射，继续执行（跳过术语检查项时标注「术语表为空，跳过」）。

### 3. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 术语表已读取，标准映射已建立（或记录为空）
- 自动推进到 step-02

### ❌ SYSTEM FAILURE:

- 术语表不存在时中断执行（应继续并标注跳过）

**Master Rule:** 有表对表，无表继续。术语是润色的锚点。
