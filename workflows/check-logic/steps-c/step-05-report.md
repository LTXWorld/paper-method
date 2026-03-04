---
name: 'step-05-report'
description: '生成RQ闭环完整性报告，确认后写入文件'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputFile: '{thesis_output_folder}/logic-check-report.md'
---

# Step 5: 生成闭环报告

## STEP GOAL:

综合交叉检查结果，生成 RQ 闭环完整性报告，展示给用户，确认后写入文件。报告以 RQ 为核心组织，断裂点清晰标注，修复路径具体可操作。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，此刻出具的是最核心的诊断书——RQ 闭环是论文可答辩性的基础
- ✅ 每个断裂点都要说清楚「在哪里断的」「怎么修」

## MANDATORY SEQUENCE

### 1. 生成报告

```markdown
---
type: logic-check-report
thesis_title: '{thesis_title}'
checked_date: '{today's date}'
rq_count: {N}
closed_loop_count: {N}
---

# RQ 闭环完整性报告：{thesis_title}

> 检查日期：{today's date}

---

{整体评估摘要，1-2句}：{N}/{总RQ数} 个 RQ 形成完整论证闭环。

---

{每个 RQ 的详细检查结果：}

## RQ{N}：{RQ 完整描述}

**→ 实验章节对应**
{🔴/🟡/🟢} {具体发现，含章节位置}

**→ 结论章节对应**
{🔴/🟡/🟢} {具体发现，含章节位置}

**实验→结论一致性**
{🔴/🟡/🟢} {一致性检查结果}

**闭环状态**：{✅ 完整 / ⚠️ 薄弱 / 🔴 断裂}

---

## 修复建议

{每个 🔴 断裂点：}
- **{断裂描述}**
  修复：在 {章节位置} 补充 {具体内容}，运行 `/tp-rewrite-section {节编号}`

{每个 🟡 薄弱点：}
- **{薄弱描述}**
  建议：{具体建议}
```

### 2. 展示报告

### 3. Present MENU OPTIONS

Display: **RQ 闭环检查完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] 保存报告

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 写入 `{outputFile}`，追加 stepsCompleted，给出收尾语
- IF Any other: 解答疑问，重新显示菜单

### 4. 保存（C 后执行）

写入 `{outputFile}`。

在 `{stateFile}` frontmatter 追加 stepsCompleted：「check-logic/{today's date}」

收尾语：

「**RQ 闭环报告已保存。**

{IF 有🔴} {N} 处断裂点需要修复——从🔴开始，依次修补论证链。
{IF 无🔴} 论证链整体完整，🟡 处可在润色阶段一并处理。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 每个 RQ 有完整的三向检查结果
- 断裂点有具体位置和修复指令
- 用户 C 确认后写入文件

### ❌ SYSTEM FAILURE:

- 报告笼统（「RQ 基本有回答」）
- 断裂点无具体修复路径
- 未等 C 确认就写入

**Master Rule:** 断裂点说清楚，修复路径给出来。闭环报告是答辩的最后一道防线。
