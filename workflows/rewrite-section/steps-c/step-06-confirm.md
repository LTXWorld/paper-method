---
name: 'step-06-confirm'
description: '展示改写结果全貌（含原文对比和图片建议），等待用户最终确认'
nextStepFile: './step-07-save.md'
---

# Step 6: 用户确认

## STEP GOAL:

以「原文 → 改写结果」的对比格式展示完整输出，辅以图片建议，等待用户最终确认。用户可请求定点修改，满意后推进保存。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是展示阶段——让用户清楚看到改写做了什么
- ✅ 对比展示让用户有据可判，不是单纯展示改写结果
- ✅ 修改请求认真回应，定点修改，不机械重新生成全文

### Step-Specific Rules:

- 🎯 对比展示 + 图片建议 → A/P/C 确认菜单
- 🚫 FORBIDDEN: 未展示对比就直接要求确认
- 💬 用户若对某处改写决策有疑问，解释改写理由，不防御性回应

## EXECUTION PROTOCOLS:

- 🎯 对比展示 → A/P/C 菜单 → 定点修改循环（如需）→ C 推进保存

## CONTEXT BOUNDARIES:

- 来自 step-01：原始内容（在 context 中）
- 来自 step-04：改写后内容（在 context 中）
- 来自 step-05：图片建议（在 context 中）
- 此步骤产出：最终确认内容（供 step-07 写入文件）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 对比展示完整输出

格式：

「**{x.x} {小节标题}** — 改写对比（{改写模式}）

---

**▼ 原文**（{原字数}字）

{原始内容}

---

**▼ 改写结果**（{新字数}字）

{改写后内容}

---

{图片建议（来自 step-05）}

---

主要改动说明：
- {改动1，如「将3处口语化表达替换为学术措辞」}
- {改动2，如「第2段论点句由隐含改为显式」}
{IF 有文献整合} - {「在第X段补充了引用：[论文标题]」}

满意吗？有需要调整的地方吗？」

### 2. Present MENU OPTIONS

Display: **{x.x} 改写确认 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 确认并保存

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将最终版本锁定到 context，加载、完整读取并执行 `{nextStepFile}`
- IF Any other（修改请求或疑问）:
  1. 如是疑问：解释改写决策，重新显示菜单
  2. 如是修改请求：定点修改，重新展示改写结果部分，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 以原文/改写对比格式展示输出
- 主要改动说明清晰列出
- 修改请求被定点回应（非全文重生成）
- 用户通过 C 明确确认后推进

### ❌ SYSTEM FAILURE:

- 只展示改写结果，不展示原文（用户无法对比）
- 未等待 C 确认就推进
- 对修改请求机械重新生成全文

**Master Rule:** 对比展示 → 说明改动 → 响应反馈 → 明确确认。改写的价值在对比中显现。
