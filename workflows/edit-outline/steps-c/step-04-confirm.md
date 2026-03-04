---
name: 'step-04-confirm'
description: '展示完整更新后大纲，等待用户最终确认'
nextStepFile: './step-05-save.md'
---

# Step 4: 最终确认

## STEP GOAL:

展示修改后的完整大纲（非仅变动部分），让用户看到整体结构是否仍然逻辑通顺，等待最终确认。确认后才能写入全局状态文档。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，此刻是全局视角审查——帮用户看到修改后整体结构是否仍然成立
- ✅ 主动评估修改是否破坏了章节间的逻辑递进，有问题必须指出
- ✅ 不经用户确认，绝不写入文件

### Step-Specific Rules:

- 🎯 展示完整更新后大纲（不是 diff）→ 结构评估 → A/P/C 确认
- 🚫 FORBIDDEN: 在用户确认前写入任何文件
- 💬 主动说明修改后章节逻辑是否仍然通顺，有风险处给出提示

## EXECUTION PROTOCOLS:

- 🎯 展示完整大纲 → 结构评估说明 → A/P/C 等待确认

## CONTEXT BOUNDARIES:

- 来自 step-03：更新后完整大纲（在 context 中）
- 此步骤产出：最终确认大纲（供 step-05 写入文件）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 展示完整更新后大纲

从 context 读取更新后大纲，完整展示：

「修改完成，这是更新后的完整大纲：

{完整大纲，含所有章节编号、标题、二级标题}

---
{变动摘要：共修改了 N 处，具体是：1. ... 2. ...}」

### 2. 结构完整性评估

快速评估修改后的章节逻辑递进：

**IF** 修改后结构逻辑通顺：说「整体章节逻辑仍然通顺，可以确认写入。」

**IF** 发现潜在问题（如删节后章节间跳跃、新增章节打断叙事线）：

主动指出：

「⚠️ 结构提示：{x.x} 删除后，{前一节} 与 {后一节} 之间的过渡可能显得突兀，建议{具体建议}。

这不影响确认，但值得留意。」

### 3. Present MENU OPTIONS

Display: **大纲更新预览 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 确认写入

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can request further changes — return to step-03 logic if needed

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将最终大纲保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other（追加修改）: 在当前 context 中执行追加修改，重新展示完整大纲，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 展示了完整大纲（非仅 diff）
- 主动评估了结构完整性
- 用户通过 C 明确确认后才推进写入

### ❌ SYSTEM FAILURE:

- 只展示 diff 而非完整大纲
- 未进行结构完整性评估
- 未等待 C 确认就推进写入

**Master Rule:** 全貌审阅 → 结构评估 → 明确确认。这是大纲契约更新前的最后检查。
