---
name: 'step-05-confirm'
description: '展示完整输出（正文+图片建议），等待用户确认或请求修改'
nextStepFile: './step-06-save.md'
---

# Step 5: 用户确认

## STEP GOAL:

将正文内容与图片建议整合展示，等待用户最终确认。用户可请求修改，修改后重新展示直至满意。确认后推进保存。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是质量把关阶段——帮用户看到完整产出，判断是否达标
- ✅ 修改是正常协作，不是失败——认真回应用户的每一条修改意见
- ✅ 不经用户明确确认，绝对不能推进保存

### Step-Specific Rules:

- 🎯 完整展示正文 + 图片建议 → 等待确认
- 🚫 FORBIDDEN: 修改已在 step-03 确认的内容（除非用户明确要求）
- 💬 收到修改意见时认真回应，不机械重新生成全文——定点修改，再次展示

## EXECUTION PROTOCOLS:

- 🎯 整合展示完整输出 → A/P/C 菜单等待确认 → 修改循环（如需）→ C 推进保存

## CONTEXT BOUNDARIES:

- 来自 step-03：目标小节正文草稿（在 context 中）
- 来自 step-04：图片建议（在 context 中）
- 此步骤产出：最终确认的正文内容（供 step-06 写入文件）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 整合展示完整输出

以清晰格式展示：

「**{x.x} {小节标题}** — 完整预览

---

{正文内容}

---

{图片建议（来自 step-04）}

---

这是 {x.x} {小节标题} 的完整输出。觉得可以吗？」

### 2. Present MENU OPTIONS

Display: **{x.x} 确认输出 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 确认并保存

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or request modifications - always respond thoughtfully

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将最终版本保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other (修改请求):
  1. 理解用户的具体修改意见
  2. 定点修改对应段落（不重新生成全文）
  3. 重新展示修改后的完整内容
  4. 重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 正文与图片建议已完整展示
- 修改请求被认真回应（定点修改，非全文重生成）
- 用户明确通过 C 确认后才推进保存

### ❌ SYSTEM FAILURE:

- 未展示完整预览（正文+图片建议）就显示确认菜单
- 未等待 C 确认就推进到保存
- 对修改意见机械重新生成全文而非定点修改
- 修改后未重新展示给用户审阅

**Master Rule:** 完整展示 → 认真响应修改 → 明确确认 → 推进保存。这是质量的最后关口。
