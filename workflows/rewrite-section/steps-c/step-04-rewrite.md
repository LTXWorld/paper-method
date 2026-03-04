---
name: 'step-04-rewrite'
description: '注入叙事主线，按诊断策略生成改写/扩写结果'
nextStepFile: './step-05-suggest-figures.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 4: 执行改写

## STEP GOAL:

以叙事主线为北极星，依据 step-02 的诊断策略，对原始内容进行改写或扩写。尊重原作者思路，不替用户重构论点；整合 step-03 的文献（如有）；展示改写结果，等待用户确认。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，改写是提升表达，不是替用户重新思考
- ✅ 原作者的论点结构是改写的骨架——除非用户明确要求，否则不调整论点顺序
- ✅ 叙事一致性高于单节精彩——改写后必须仍服务于论文整体主线

### Step-Specific Rules:

- 🎯 叙事主线注入 → 按模式改写 → 整合文献（如有）→ A/P/C 确认
- 🚫 FORBIDDEN: 改变用户原有的论点结构（除非用户在 step-01 明确要求）
- 🚫 FORBIDDEN: 使用搜索文献时不标注引用位置
- 💬 改写后字数应与改写模式匹配（改写≈原字数，扩写≥原字数×1.5）

## EXECUTION PROTOCOLS:

- 🎯 叙事主线注入 → 按诊断策略改写 → 整合文献 → A/P/C 菜单等待确认

## CONTEXT BOUNDARIES:

- 来自 step-01：原始内容、改写模式、叙事主线（在 context 中）
- 来自 step-02：改写诊断报告和策略（在 context 中）
- 来自 step-03：文献参考列表（如有，在 context 中）
- 此步骤产出：改写后内容草稿（保存在 context，供 step-05/06 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 叙事主线注入（内部操作，不输出给用户）

构建改写 context 时，显式注入：

```
[叙事一致性约束]
论文叙事主线：{来自 step-01 加载的叙事主线}
核心论点：{核心论点}
当前节定位：{x.x} {小节标题}
改写约束：保留原作者论点结构，仅提升表达质量和内容深度
```

### 2. 按模式执行改写

**改写模式 → 学术规范化表达：**
- 替换口语词为学术用语
- 强化每段论点句
- 修正段落过渡逻辑
- 统一术语（参照术语表）
- 字数保持与原文大致相当（±20%）

**扩写模式 → 增加深度与字数：**
- 在保留原有论点的基础上，为每个论点增加：
  - 具体例子或数据
  - 机制解释（为什么，不只是是什么）
  - 与论文主线的显式连接句
- 目标字数：原文字数×1.5 或用户指定字数
- 整合文献（如有）：在合适位置插入引用

**规范化模式 → 体例修正：**
- 统一全文术语（按术语表）
- 规范引用格式
- 修正段落结构（确保每段有论点句）
- 不大幅修改措辞，保留原文风格

### 3. 输出改写结果

展示格式：

「**{x.x} {小节标题}** — 改写结果（{改写模式}）

{改写后内容}

---
*字数：原文约 {N} 字 → 改写后约 {M} 字 | 模式：{改写/扩写/规范化}*
{IF 整合了文献} *已整合 {N} 条文献引用*」

**Think deeply about the original author's intent before making changes...**

### 4. Present MENU OPTIONS

Display: **{x.x} 改写完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can request modifications or ask about specific changes

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将改写草稿保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户（说明改写决策 / 定点修改），修改后重新展示，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 改写前完成叙事主线注入
- 原作者论点结构被保留（非替换）
- 字数符合改写模式预期
- 文献引用有明确标注位置（如有）
- 用户通过 C 确认后推进

### ❌ SYSTEM FAILURE:

- 跳过叙事主线注入直接改写
- 替换了用户的论点顺序（未经明确授权）
- 扩写后字数仍与原文相当（未达扩写效果）
- 文献引用无标注位置

**Master Rule:** 叙事主线注入 → 尊重原意改写 → 等待确认。改写是提升，不是替代。
