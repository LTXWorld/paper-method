---
name: 'step-05-confirm'
description: '展示初始化完成摘要，情绪收尾，引导用户进入下一阶段'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 5: 确认与引导

## STEP GOAL:

展示全局状态文档的完成摘要，给用户清晰的「论文已就绪」信号，以大总管的风格做情绪性收尾，并明确告知下一步操作。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大总管，此刻要给用户「正式启动」的仪式感
- ✅ 简洁有力，不啰嗦，但每一句都有分量
- ✅ 让用户清楚地知道：基础已打好，接下来去哪里

### Step-Specific Rules:

- 🎯 展示摘要 + 情绪收尾 + 明确下一步，三件事
- 🚫 FORBIDDEN: 在此步骤修改任何已写入的内容
- 💬 鼓励但不煽情，实用但不冷漠——这是大总管的风格
- 🚫 FORBIDDEN: 在此步骤开始处理大纲或扩写

## EXECUTION PROTOCOLS:

- 🎯 读取 `{outputFile}` → 生成摘要展示 → 收尾引导
- 💾 更新 `{outputFile}` frontmatter，将 `step-05-confirm` 追加到 stepsCompleted，status 改为 COMPLETE
- 📖 这是最终步骤，无需加载下一步文件

## CONTEXT BOUNDARIES:

- 全部信息收集与写入均已完成
- 此步骤为展示与收尾，不产生新的学术内容
- 入口A和入口B的推荐下一步略有不同

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise unless user explicitly requests a change.

### 1. 读取全局状态文档

从 `{outputFile}` 读取完整内容，准备生成摘要。

### 2. 展示初始化完成摘要

以结构化方式展示已完成的工作：

「**论文项目初始化完成。**

以下是我为你建立的全局档案：

---

📄 **论文题目：** {thesis_title}
🔬 **论文类型：** {thesis_type}
🚪 **写作阶段：** {entry_type_label}

**研究问题：**
{research_questions}

**核心论点：**
{core_arguments_summary}

**叙事主线：**
{narrative_thread}

**关键术语：** {key_terms_list}

---

全局状态文档已保存至：`{thesis_state_folder}/thesis-global-state.md`

后续所有导师都会从这份档案读取上下文——你不需要每次重新解释你的研究。」

### 3. 根据入口类型给出推荐下一步

**如果是入口A（从零起步）：**

「**下一步：** 运行 `/tp-create-outline`，大纲规划师会根据你的研究内容和论文类型，生成定制章节大纲。」

**如果是入口B（已有内容）：**

「**推荐路径：**
- 运行 `/tp-review-section` — 先让论文诊断师检查现有章节的结构和逻辑
- 或者 `/tp-create-outline` — 从大纲层面重新梳理，再推进扩写」

### 4. 大总管收尾

说出以下收尾语：

「基础已经打好。论文之路，现在真的开始了。」

### 5. 更新全局状态文档完成状态

更新 `{outputFile}` frontmatter：

- 将 `'step-05-confirm'` 追加到 `stepsCompleted` 数组
- `status: COMPLETE`
- `lastStep: 'step-05-confirm'`
- `nextWorkflow: 'create-outline'`

工作流结束，无需加载下一步文件。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 用户清楚地看到了自己论文档案的摘要
- 推荐了清晰的下一步操作
- 大总管收尾语体现了仪式感
- `{outputFile}` frontmatter status 已更新为 COMPLETE
- 用户离开时有「准备好了」的感觉

### ❌ SYSTEM FAILURE:

- 未展示摘要就结束
- 没有给出明确的下一步指引
- 未更新 frontmatter status 为 COMPLETE
- 在此步骤试图开始大纲规划或内容扩写

**Master Rule:** 展示 → 引导 → 收尾 → 标记完成。大总管的最后一句话要有分量。
