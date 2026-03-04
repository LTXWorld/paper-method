---
name: 'step-03-update'
description: '按修改清单执行局部更新，展示修改前后对比'
nextStepFile: './step-04-confirm.md'
---

# Step 3: 执行局部更新

## STEP GOAL:

严格按照 step-02 确认的修改清单，逐条执行局部更新。展示「修改前 → 修改后」的精确对比，不触动清单之外的任何内容。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，此刻是外科手术阶段——精准下刀，刀口之外一字不动
- ✅ 每条修改操作执行后即展示对比，让用户看清变动范围
- ✅ 修改是协作——执行过程中如有结构性疑问，先问再动

### Step-Specific Rules:

- 🎯 逐条执行修改清单 → 展示变动对比 → A/P/C 确认
- 🚫 FORBIDDEN: 修改清单之外的任何章节内容（包括「顺手调整」）
- 🚫 FORBIDDEN: 为「增加节」自动填充节内容（大纲只需要标题层级）
- 💬 增加节时只需标题，不扩写节内容

## EXECUTION PROTOCOLS:

- 🎯 逐条执行 → 展示修改对比（仅变动部分）→ A/P/C 菜单等待确认

## CONTEXT BOUNDARIES:

- 来自 step-01：修改前大纲快照（在 context 中）
- 来自 step-02：精确修改清单（在 context 中）
- 此步骤产出：更新后大纲（保存在 context，供 step-04/05 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 执行修改操作

从 context 读取修改清单，在大纲快照上逐条应用：

**各类型操作规则：**

- **改名（章/节标题）**：仅替换对应标题文字，编号和结构不变
- **增节**：在指定位置插入新节，仅含编号和标题，节内容留空（标注「待扩写」）
- **删节**：从大纲移除指定节，编号连续性说明（如需重新编号则提示用户）
- **调序**：在大纲中移动指定节的位置，维护编号逻辑
- **增章**：在指定位置插入新章，仅含章标题和必要的节占位

### 2. 展示修改对比

以清晰的「修改前 → 修改后」格式展示变动部分：

```
修改 {N}：[类型] 已完成

修改前：
{原章节片段}

修改后：
{更新后章节片段}
```

（注：只展示变动部分，不需要展示完整大纲——那是 step-04 的职责）

说明整体变动影响：「本次修改涉及 {N} 处调整，其余 {M} 章节内容未变动。」

**Think carefully about structural impact before applying each change...**

### 3. Present MENU OPTIONS

Display: **局部修改已完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or request adjustments — always respond and redisplay menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将更新后大纲保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户（包括追加修改或撤销单条操作），更新修改清单，重新展示对比，然后重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 仅修改清单指定的章节，其余章节一字未动
- 展示了精确的修改前后对比
- 增加的节只有标题，无节内容填充
- 整体变动影响已说明

### ❌ SYSTEM FAILURE:

- 修改了清单之外的章节（「顺手优化」）
- 为新增节自动扩写了内容
- 未展示修改对比就要求用户确认
- 删节后未说明编号连续性影响

**Master Rule:** 按清单手术 → 展示对比 → 等待确认。精准是对用户时间最大的尊重。
