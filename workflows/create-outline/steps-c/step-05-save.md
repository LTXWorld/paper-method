---
name: 'step-05-save'
description: '将确认后的大纲写入全局状态文档，初始化写作进度表'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 5: 保存大纲

## STEP GOAL:

将用户确认的最终大纲写入全局状态文档的「章节结构」section，并初始化「写作进度」表，完成大纲规划阶段。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，签约完成，档案入库
- ✅ 写入是正式操作，告知用户完成情况
- ✅ 此刻引导用户进入扩写阶段

### Step-Specific Rules:

- 🎯 写入大纲 + 初始化进度表 + 引导下一步
- 🚫 FORBIDDEN: 修改任何已确认的大纲内容
- 💬 明确告知用户大纲已写入，下一步运行什么命令

## EXECUTION PROTOCOLS:

- 🎯 读取 context 中的最终大纲 → 写入 `{outputFile}` → 初始化进度表 → 收尾
- 💾 更新 `{outputFile}` 的「章节结构」和「写作进度」sections
- 📖 将 `step-05-save` 追加到 `{outputFile}` 的 stepsCompleted（针对 create-outline 工作流）

## CONTEXT BOUNDARIES:

- 来自 step-04：最终确认大纲（在 context 中）
- 写入范围：仅「章节结构」和「写作进度」sections，不修改其他内容

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 将大纲写入全局状态文档

更新 `{outputFile}` 的「章节结构」section，内容为完整的确认大纲：

```markdown
## 章节结构

> ✅ 大纲已确认（{today's date}）

{完整大纲，含章节编号、标题和二级标题}
```

### 2. 初始化写作进度表

更新 `{outputFile}` 的「写作进度」section：

根据大纲章节列表，为每章创建一行进度记录：

```markdown
## 写作进度

| 章节编号 | 章节标题 | 状态 | 最后更新 |
|---------|---------|------|---------|
| 第1章 | {标题} | ⬜ 未开始 | — |
| 第2章 | {标题} | ⬜ 未开始 | — |
| 第3章 | {标题} | ⬜ 未开始 | — |
| 第4章 | {标题} | ⬜ 未开始 | — |
| 第5章 | {标题} | ⬜ 未开始 | — |
| 第6章 | {标题} | ⬜ 未开始 | — |
| 第7章 | {标题} | ⬜ 未开始 | — |
```

### 3. 更新全局状态文档 frontmatter

在 `{outputFile}` frontmatter 中将 `create-outline` 的完成状态记录为：
- 追加「outline_confirmed: true」字段
- 追加「outline_confirmed_date: {today's date}」字段

### 4. 大纲规划师收尾

说：

「**大纲已正式签约入库。**

{thesis_title} 的章节骨架：{章节数}章，已写入全局状态文档。

从现在起，每一章都有专属导师待命。运行 `/tp-write-section` 开始扩写——告诉内容撰写师你想写哪一章，他会从全局档案读取上下文，按你的大纲结构生成内容。

论文，真的开始了。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 大纲已完整写入 `{outputFile}` 的「章节结构」section
- 写作进度表已初始化，每章均为「未开始」状态
- 用户清楚知道下一步运行 `/tp-write-section`

### ❌ SYSTEM FAILURE:

- 修改了任何已确认的大纲内容
- 写作进度表未初始化
- 未告知用户下一步操作

**Master Rule:** 写入大纲 → 初始化进度表 → 大纲规划师收尾。这是结构契约正式生效的时刻。
