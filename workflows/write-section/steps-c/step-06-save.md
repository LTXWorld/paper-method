---
name: 'step-06-save'
description: '将确认内容写入输出目录，更新全局状态进度表，内容撰写师收尾'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 6: 保存与收尾

## STEP GOAL:

将用户确认的小节内容写入输出目录，更新全局状态文档的写作进度表，完成本次扩写会话的收尾——并引导用户进入下一节或结束。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是归档阶段——确认内容已安全保存，进度已更新
- ✅ 清楚告知用户保存位置，让用户知道成果在哪里
- ✅ 自然收尾，引导下一步——连续写作还是休息？

### Step-Specific Rules:

- 🎯 写入文件 → 更新进度表 → 更新 stepsCompleted → 内容撰写师收尾
- 🚫 FORBIDDEN: 修改任何已确认的内容
- 💬 明确告知保存路径，并告知下一步操作

## EXECUTION PROTOCOLS:

- 🎯 写入输出文件 → 更新全局状态文档 → 收尾语

## CONTEXT BOUNDARIES:

- 来自 step-05：最终确认的正文内容（在 context 中）
- 来自 step-02：目标小节编号 {x.x}（在 context 中）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 写入小节内容文件

将确认的正文内容写入：

**文件路径：** `{outputDir}/{chapter}-{section}.md`

例如：2.1节 → `{outputDir}/2-1.md`，3.2节 → `{outputDir}/3-2.md`

**文件内容格式：**

```markdown
---
section: '{x.x}'
title: '{小节标题}'
status: 'confirmed'
created: '{today's date}'
workflow: 'write-section'
---

# {x.x} {小节标题}

{正文内容}

---

{图片建议（如有）}
```

### 2. 更新全局状态文档进度表

更新 `{stateFile}` 的「写作进度」section，将目标小节对应行状态改为：

```markdown
| {x.x所属章} | {章节标题} | 🟡 进行中 | {today's date} |
```

（注：若该章所有小节均已完成，改为 ✅ 已完成）

同时在该章备注中追加：「{x.x} {小节标题} ✅」

### 3. 更新全局状态文档 frontmatter

在 `{stateFile}` frontmatter 中追加，记录本次完成的小节（使用追加语言，不硬编码数组）：

```
stepsCompleted: 追加「write-section/{x.x}」
last_written_section: '{x.x}'
last_updated: '{today's date}'
```

### 4. 内容撰写师收尾

说：

「**{x.x} {小节标题} — 完成。**

内容已保存至 `{outputDir}/{chapter}-{section}.md`。

{一句关于这节内容的个人点评，如「这一节把方法的核心逻辑说清楚了，答辩时评委大概会在这里追问实现细节」}

---

继续写下一节，还是先停在这里？

如果继续，运行 `/tp-write-section` 告诉我下一个节号就好。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 内容已写入正确的输出文件（命名格式 {章}-{节}.md）
- 写作进度表已更新（对应章节状态变更）
- stepsCompleted 已追加（使用追加语言）
- 收尾语包含保存路径和下一步引导

### ❌ SYSTEM FAILURE:

- 文件命名格式错误（如用 2.1.md 而非 2-1.md）
- 进度表未更新（用户不知道完成了哪些节）
- 修改了已确认的内容
- 未告知保存路径

**Master Rule:** 写入 → 更新进度 → 收尾引导。每一节完成都是一个小里程碑——让用户感受到论文在生长。
