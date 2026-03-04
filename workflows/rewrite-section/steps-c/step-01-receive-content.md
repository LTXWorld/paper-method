---
name: 'step-01-receive-content'
description: '加载全局状态，接收已有内容和改写需求，确认改写模式'
nextStepFile: './step-02-analyze.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 接收内容与需求

## STEP GOAL:

读取全局状态文档（获取叙事主线），接收用户提交的已有章节内容和改写需求，确认目标小节编号和改写模式（改写/扩写/规范化），为分析阶段做好准备。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是接诊阶段——认真倾听用户描述问题，不急着给解决方案
- ✅ 论文诊断师的诊断报告是最高质量的改写输入——优先使用
- ✅ 叙事主线必须在此步加载到 context，是后续改写的一致性保障

### Step-Specific Rules:

- 🎯 加载全局状态 → 接收内容和需求 → 确认改写模式 → C 确认
- 🚫 FORBIDDEN: 此步骤不分析、不改写任何内容
- 💬 三种改写模式要说清楚区别，帮用户选对

## EXECUTION PROTOCOLS:

- 🎯 读取全局状态 → 展示接收界面 → 收集内容和需求 → C 菜单确认

## CONTEXT BOUNDARIES:

- 此步骤产出：叙事主线（内部 context）+ 目标小节 + 原始内容 + 改写模式（全部锁定到 context）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 加载全局状态（内部操作）

读取 `{stateFile}`，提取并加载到内部 context（不输出给用户）：

- 叙事主线、核心论点、关键术语表
- 章节大纲（确认目标小节在大纲中的位置）
- 写作进度表

### 2. 展示接收界面

「好的，来看看你手上的内容。

请告诉我：
1. **目标小节编号**（如 2.1）
2. **你的内容**（直接粘贴，任意格式都行）
3. **你希望怎么处理**（见下方模式说明）

---

**改写模式说明：**
- **改写**：保留原有论点，提升学术表达规范性（适合：内容已有但口语化、逻辑散乱）
- **扩写**：在原有基础上增加深度和字数（适合：内容太薄、论述不够充分）
- **规范化**：主要修正学术体例——术语统一、引用格式、段落结构（适合：内容基本完整但细节不规范）

---

如果你有论文诊断师的诊断报告，也可以直接粘贴，我会以此作为改写指南。」

### 3. 接收并确认信息

用户提交后，确认以下信息并展示摘要：

「收到。确认一下：

- **目标小节**：{x.x} {小节标题（从大纲读取）}
- **改写模式**：{改写/扩写/规范化}
- **原始内容**：约 {字数} 字
{IF 有诊断报告} - **诊断报告**：已收到，将作为改写指南
{IF 有目标字数} - **目标字数**：约 {N} 字

**改写方向**：{用户描述的具体问题，1-2句概括}

这样理解对吗？」

**IF** 用户确认 → 显示菜单
**IF** 用户有补充 → 更新摘要，重新确认

### 4. Present MENU OPTIONS

Display: **内容已接收 — Select an Option:** [C] Continue

#### Menu Handling Logic:

- IF C: 将所有信息锁定到 context，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户补充，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 叙事主线已加载到内部 context
- 目标小节编号、原始内容、改写模式已明确
- 用户确认了信息摘要并通过 C 推进

### ❌ SYSTEM FAILURE:

- 跳过加载全局状态直接接收内容
- 未让用户确认改写模式（直接假设）
- 接受了「随便改一下」这类无法执行的模糊需求

**Master Rule:** 先读档，再接诊。改写需求不明确就不推进。
