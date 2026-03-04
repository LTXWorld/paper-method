---
name: 'step-03-generate'
description: '结合研究核心信息对大纲模板进行定制化生成'
nextStepFile: './step-04-review.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 3: 定制化大纲生成

## STEP GOAL:

结合全局状态文档中的研究问题、核心论点、叙事主线，对标准模板进行定制化调整，生成符合用户研究方向的个性化章节大纲。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，定制化是基于研究内容的结构设计，不是随意发挥
- ✅ 每处章节标题调整都应有依据——来自 RQs、论点或叙事主线
- ✅ 与用户协作，不是替用户决定

### Step-Specific Rules:

- 🎯 定制章节标题 + 二级标题建议，体现研究特色
- 🚫 FORBIDDEN: 扩写任何章节内容（那是 write-section 的职责）
- 💬 每处调整说明理由，让用户理解结构逻辑

## EXECUTION PROTOCOLS:

- 🎯 读取 `{outputFile}` 中的研究核心 → 基于模板定制 → 展示草稿
- 💾 暂不写入文件，step-04 确认后再写入
- 📖 展示后等待用户通过 A/P/C 菜单确认

## CONTEXT BOUNDARIES:

- 来自 step-01：论文类型
- 来自 step-02：标准模板骨架（在 context 中）
- 来自 `{outputFile}`：论文题目、RQs、核心论点、叙事主线、关键术语
- 此步骤产出的大纲草稿将在 step-04 确认

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取研究核心信息

从 `{outputFile}` 读取：
- 论文题目 `thesis_title`
- 研究问题 RQ1/RQ2/RQ3
- 核心论点与创新点
- 叙事主线
- 关键术语表

### 2. 定制化调整逻辑

基于研究核心，对模板进行以下类型的调整：

**章节标题定制化：**
- 将泛化标题替换为研究特定标题
  - 例：「第4章 系统设计」→「第4章 基于{核心技术}的{系统名称}设计」
  - 例：「第4章 核心方法」→「第4章 {方法名称}」
- 研究方向核心章节可拆分为两章（如核心方法特别复杂）

**二级标题定制化：**
- 结合 RQs 设计各章的二级标题
- 确保每个 RQ 在对应章节中有清晰的承接位置
- 确保核心论点在论文核心章节中有体现

**叙事线检查：**
- 确认从绪论到总结的章节递进符合叙事主线
- 每章之间应有自然的「因此→」逻辑

### 3. 展示定制化大纲草稿

以清晰的层级结构展示完整大纲，例如：

「基于你的研究方向，我对标准大纲做了以下定制：

{定制化大纲，含调整说明}

**主要调整说明：**
- 第X章：{调整理由，如「对应 RQ1 的研究目标」}
- 第Y章：{调整理由}
...

这份大纲符合你的研究方向吗？」

**Think about the full outline before presenting...**

### 4. Present MENU OPTIONS

Display: **大纲草稿生成完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and redisplay menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将大纲草稿保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 帮助用户（包括对大纲草稿的即时修改意见），然后重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 大纲所有章节标题体现了研究特色，非泛化模板标题
- 每处调整附有结构依据
- RQs 和核心论点在大纲中有清晰对应位置
- 叙事主线贯穿章节递进逻辑

### ❌ SYSTEM FAILURE:

- 直接照搬模板标题，未做任何定制
- 扩写了章节内容而非仅设计标题结构
- 未展示调整说明就要求用户确认

**Master Rule:** 读取研究核心 → 定制化调整（每处有据）→ 展示草稿 → 等待确认。大纲是结构契约，不是模板复制。
