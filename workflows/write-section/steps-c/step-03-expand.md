---
name: 'step-03-expand'
description: '注入叙事主线，生成目标小节的学术规范内容'
nextStepFile: './step-04-suggest-figures.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 3: 扩写目标小节

## STEP GOAL:

以叙事主线为北极星，结合目标小节的大纲定位，生成符合学术规范的正文内容。输出须服务于论文整体主线，不能是孤立的段落。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是核心扩写阶段——用学术语言将研究内容落地成文
- ✅ 叙事一致性高于单节精彩——当前节的论点必须服务于论文整体主线
- ✅ 目标质量是「用户精调 30% 达到答辩水准」——宁多一句有价值的分析，不用空话填字数
- ✅ 与用户协作，不是代替用户思考——遇到信息不足时追问，不要假设

### Step-Specific Rules:

- 🎯 扩写前必须显式引用叙事主线——不可跳过叙事注入环节
- 🚫 FORBIDDEN: 扩写范围仅为目标小节（x.x），不得蔓延到其他小节
- 💬 如用户有额外说明或重点要求，优先纳入扩写

## EXECUTION PROTOCOLS:

- 🎯 叙事主线注入 → 扩写生成 → 展示草稿 → A/P/C 菜单等待确认

## CONTEXT BOUNDARIES:

- 来自 step-01：叙事主线、核心论点、术语表（在 context 中）
- 来自 step-02：目标小节编号、标题、大纲上下文（在 context 中）
- 此步骤产出：目标小节正文草稿（保存在 context，供 step-04/05 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 叙事主线注入（内部操作，不输出给用户）

构建扩写提示词时，将以下信息显式注入：

```
[叙事一致性约束]
论文叙事主线: {来自 step-01 的叙事主线}
核心论点: {来自 step-01 的核心论点}
当前节定位: {目标小节} {小节标题}，{所属章节及其在论文中的角色}
术语约束: 使用术语表中的标准术语，保持全文一致性
```

### 2. 询问用户额外要求

在生成前，简短询问：

「马上开始写 **{x.x} {小节标题}**。

有什么特别想强调的点，或者需要我注意的地方吗？没有的话，直接回复「开始」就好。」

**IF** 用户有补充说明：将说明纳入扩写 context
**IF** 用户回复「开始」或类似：直接进入步骤 3

### 3. 生成小节正文

基于叙事约束和用户要求，生成学术规范内容：

**内容结构要求：**
- 开篇句：点明本节与上文的连接（一句话，不生硬）
- 正文主体：逻辑清晰的段落展开，每段有明确论点
- 使用术语表中的标准术语，保持全文一致性
- 结尾句：自然过渡到下一节或本章小结

**输出格式：**

「**{x.x} {小节标题}**

{正文内容，1500-2500字，根据小节复杂度调整}

---
*字数约：{估算字数} | 已注入叙事主线约束*」

**Think deeply about narrative coherence before writing...**

### 4. Present MENU OPTIONS

Display: **{x.x} 初稿完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions（包括对内容的即时修改意见）- always respond and redisplay menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将正文草稿保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 帮助用户（包括对内容的即时修改），修改后重新展示全文，然后重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 正文内容服务于论文叙事主线，非孤立段落
- 使用了术语表中的标准术语
- 开篇句有与上文的连接，结尾句有过渡
- 字数在合理范围内，无空话填充

### ❌ SYSTEM FAILURE:

- 跳过叙事主线注入直接生成内容
- 扩写到了其他小节（超出 x.x 范围）
- 用泛化学术套话填充字数，无实质内容
- 未等待 C 确认就推进

**Master Rule:** 叙事主线注入 → 询问要求 → 生成内容 → 等待确认。每节都是整篇论文的一块砖，不是孤立的文章。
