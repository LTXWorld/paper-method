---
name: 'step-03-polish-one'
description: '对当前节执行六项润色清单，展示结果等待确认'
nextStepFile: './step-04-save-one.md'
---

# Step 3: 润色当前节

## STEP GOAL:

对当前节执行与 polish-section 相同的六项润色清单，快速展示润色结果（含改动摘要），等待用户确认。全文润色模式下，展示应比单节润色更简洁——用户需要高效推进。

## MANDATORY EXECUTION RULES (READ FIRST):

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 全文润色模式下，用户需要高效推进——展示简洁，不逐句解释修改理由
- ✅ 六项清单同样执行，但摘要更简短

## MANDATORY SEQUENCE

### 1. 执行六项润色清单

与 polish-section/step-03 相同的六项清单（翻译腔/AI味/术语统一/句式/段首/数据），对当前节内容执行完整润色。

### 2. 展示润色结果（简洁格式）

「{当前节编号} {节标题} — 润色完成

**改动**：翻译腔 {N}处 | AI味 {N}处 | 术语 {N}处 | 句式 {N}处 | 段首 {N}处 | 数据 {N}处
{IF 有保留} 保留原文 {N}处

{润色后全文}

---」

### 3. Present MENU OPTIONS

Display: **[{N}/{Total}] — Select an Option:** [A] Advanced Elicitation [P] 暂停 [C] 确认保存

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}（深入讨论某处修改），完成后重新显示菜单
- IF P (暂停): 说「全文润色已暂停，下次运行 `/tp-polish-thesis` 可从 {下一节} 继续。」保存当前进度到 context，结束工作流
- IF C: 加载、完整读取并执行 `{nextStepFile}`（保存+判断继续）
- IF Any other（撤销/追加）: 处理修改请求，更新润色结果，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 六项清单全部执行
- 展示格式简洁（适合全文模式的快速推进节奏）
- 用户有暂停选项

### ❌ SYSTEM FAILURE:

- 展示过于冗长（复制了 polish-section 的完整对比格式）
- 未提供暂停选项

**Master Rule:** 全文模式要快，六项清单不减，展示格式精简。
