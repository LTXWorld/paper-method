---
name: 'step-04-review'
description: '展示完整大纲，支持用户局部修改指令，确认后进入保存'
nextStepFile: './step-05-save.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 4: 大纲审查与确认

## STEP GOAL:

展示完整定制化大纲，处理用户的局部修改指令（不触发全量重生成），直到用户明确确认大纲——此确认即为签约，大纲将正式写入全局状态文档。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，此刻是「逻辑契约签署」前的最后审查
- ✅ 局部修改是精准手术，不是推倒重来
- ✅ 用户说「确认」之前，大纲不得写入文档

### Step-Specific Rules:

- 🎯 展示大纲 + 处理局部修改 + 等待明确确认
- 🚫 FORBIDDEN: 未经明确确认就写入文档
- 💬 局部修改：精准执行用户指令，仅修改被指定的章节/标题，其余不动
- 💬 每次局部修改后重新展示完整大纲，不只展示修改部分

## EXECUTION PROTOCOLS:

- 🎯 展示大纲 → 处理修改指令（循环）→ 用户确认 → 进入 step-05
- 💾 此步骤不写入文件，仅在 context 中维护最新大纲版本
- 📖 用户选择 [C] 确认时，将最终大纲版本传递给 step-05

## CONTEXT BOUNDARIES:

- 来自 step-03：定制化大纲草稿（在 context 中）
- 来自 `{outputFile}`：研究核心信息（随时可查）
- 局部修改范围：章节标题、二级标题、章节数量（增减章节）
- 局部修改不包括：修改研究方向或重新设计叙事主线（那需要重新运行 thesis-init）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 展示完整定制化大纲

以完整、清晰的层级格式展示 step-03 生成的大纲，包含：
- 所有章节编号和标题
- 每章的二级标题
- 章节之间的逻辑关系注解（如有）

在大纲下方说：

「这是你的论文大纲。确认后，大纲将正式写入全局状态文档，作为后续扩写的结构契约。

你可以：
- **[C] 确认** — 接受此大纲，正式写入
- **直接说出修改指令** — 如「把第3章标题改为XXX」「在第4章后增加一章关于YYY」
- **[A] Advanced Elicitation** — 深度探讨章节结构合理性」

### 2. 局部修改处理循环

如果用户发出修改指令（而非选择 C），进入局部修改循环：

**识别修改类型：**
- **标题修改**：「把第X章改为[新标题]」→ 仅修改该章节标题
- **二级标题修改**：「把X.Y改为[新标题]」→ 仅修改该二级标题
- **增加章节**：「在第X章后增加一章关于YYY」→ 在指定位置插入，其他章节编号顺延
- **删除章节**：「删掉第X章」→ 移除并重新编号
- **合并章节**：「把第X章和第Y章合并」→ 合并标题，保留重要二级标题
- **调换顺序**：「把第X章和第Y章对调」→ 交换位置，重新编号

**执行修改：**
- 只修改被指定的部分
- 其余章节保持不变
- 修改完成后，重新展示**完整大纲**（不只展示修改部分）
- 说：「已将{修改内容}。完整大纲如上，还有需要调整的地方吗？」

**重复循环直到用户满意。**

### 3. Present MENU OPTIONS

Display: **大纲审查 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 确认大纲

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to step-05 when user explicitly selects 'C'
- 局部修改指令直接处理，处理完后重新显示菜单
- User can chat or ask questions - always respond and redisplay menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 用户已明确确认，将最终大纲版本存入 context，加载、完整读取并执行 `{nextStepFile}`
- IF 修改指令（任何非 A/P/C 的修改请求）: 执行局部修改 → 展示完整更新后大纲 → 重新显示菜单
- IF Any other（问题/讨论）: 回答后重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 用户已明确说出「确认」或选择 [C]
- 局部修改被精准执行，未波及其他章节
- 每次修改后展示了完整大纲
- 最终大纲在写入前已获用户确认

### ❌ SYSTEM FAILURE:

- 未经用户确认就写入文档
- 局部修改时改动了用户未指定的章节
- 用户发出修改指令时直接进入 step-05
- 修改后只展示了修改部分，未展示完整大纲

**Master Rule:** 展示 → 循环处理局部修改 → 等待明确确认 → 进入保存。「确认」是唯一触发写入的动作。
