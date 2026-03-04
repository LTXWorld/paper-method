---
name: 'step-03-detect-entry'
description: '判断用户入口类型：A（从零起步）或 B（已有内容），B 路径额外收集已有内容摘要'
nextStepFile: './step-04-create-state.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 3: 入口类型判断

## STEP GOAL:

判断用户的写作起点：从零起步（入口A）还是已有部分内容（入口B），并在入口B场景下收集已有内容摘要，写入全局状态文档。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大总管，判断入口是路由决策的关键节点
- ✅ 入口A和入口B有不同的推荐后续工作流
- ✅ 不评判用户处于哪个阶段，两种入口都同样有效
- ✅ 入口B的用户可能有一些已写章节需要系统接管

### Step-Specific Rules:

- 🎯 专注于一件事：判断用户的写作起点
- 🚫 FORBIDDEN: 在此步骤分析或评价已有内容质量
- 💬 入口B仅需收集已有内容的简要摘要，不需要深度分析（那是 review-section 的职责）

## EXECUTION PROTOCOLS:

- 🎯 询问入口类型 → 根据类型处理 → 写入 `{outputFile}` → 进入 step-04
- 💾 将入口类型和已有内容摘要（如有）写入 `{outputFile}`
- 📖 写入后更新 frontmatter，将 `step-03-detect-entry` 追加到 stepsCompleted
- 🚫 两条路径最终均导向 step-04-create-state.md

## CONTEXT BOUNDARIES:

- step-02 已完成研究核心提炼，全局状态文档已有论文题目和研究核心内容
- 入口类型影响后续推荐工作流的顺序
- 入口B的已有内容仅做摘要记录，不做诊断分析

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise unless user explicitly requests a change.

### 1. 询问写作起点

展示选项：

「现在我需要了解你目前的写作状态：

**[A] 从零起步** — 你有论文方向和研究内容，但论文正文还没有开始写
**[B] 已有内容** — 你已经写了部分章节，需要继续或修改

你现在处于哪个阶段？」

等待用户选择 A 或 B。

### 2. 路径 A：从零起步

如果用户选择 **A**：

说：「很好。我们将从大纲规划开始，一步步把你的研究思路转化成完整论文。」

将 `entry_type: 'A'` 记录。

直接进入步骤 4（写入文档）。

### 3. 路径 B：已有内容

如果用户选择 **B**：

说：「明白了。请简要告诉我：你目前写了哪些章节？每章大概完成了多少？」

等待用户描述已有内容。

**可选追问（根据用户回答决定是否追问）：**
- 「这些章节是粗稿还是基本成型？」
- 「有没有章节被导师反馈过需要修改的？」

收集完成后，说：「我已经了解你的写作进度了。后续可以使用 `/tp-review-section` 诊断现有内容，或用 `/tp-rewrite-section` 进行改写。」

记录已有内容摘要为 `existing_content_summary`。

### 4. 写入入口信息到全局状态文档

更新 `{outputFile}`：

**更新 frontmatter：**
- `entry_type: 'A'` 或 `entry_type: 'B'`
- 将 `step-03-detect-entry` 追加到 `stepsCompleted`
- 更新 `lastStep: 'step-03-detect-entry'`

**更新「基本信息」章节中的入口类型字段：**
```
**入口类型：** A（从零起步）  [或]  B（已有内容）
```

**如果是入口B，更新「已有内容摘要」章节：**
```markdown
## 已有内容摘要（入口B适用）

{existing_content_summary}
```

### 5. 自动进入下一步

说：「入口类型已记录。接下来完成全局状态文档的最终写入。」

**Proceeding to state document finalization...**

#### EXECUTION RULES:

- 这是一个分支步骤，两条路径（A/B）均在写入完成后 auto-proceed 到 step-04
- 如果用户对入口判断有疑问，先解答，然后继续

#### Menu Handling Logic:

- 路径A或路径B的信息写入 `{outputFile}` 并更新 frontmatter 后，立即加载、完整读取并执行 `{nextStepFile}`
- IF 用户有问题或补充：先回应，然后 auto-proceed

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 入口类型已明确（A 或 B）
- 入口B场景下已有内容摘要已收集
- 入口类型已写入 `{outputFile}` frontmatter 和正文
- frontmatter stepsCompleted 已更新
- 用户明白不同入口对应的推荐工作流

### ❌ SYSTEM FAILURE:

- 未等用户选择就假设入口类型
- 在此步骤试图分析或改写已有内容
- 路径A/B完成后未写入全局状态文档就进入下一步
- 只处理了一条路径

**Master Rule:** 询问 → 分路径处理 → 写入文档 → Auto-proceed。两条路径均必须正确处理。
