---
name: 'step-07-save'
description: '将确认内容写入输出目录，更新全局状态，内容撰写师收尾'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 7: 保存与收尾

## STEP GOAL:

将用户确认的改写内容写入输出目录（文件命名加 `-rewritten` 后缀），更新全局状态文档进度表，完成本次改写会话的收尾。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是归档阶段——内容安全落盘，进度有据可查
- ✅ 原文文件（如有）不被覆盖——改写结果是单独文件
- ✅ 引导用户下一步：继续改写其他节，还是去审阅整体？

### Step-Specific Rules:

- 🎯 写入改写结果文件 → 更新进度表 → 收尾
- 🚫 FORBIDDEN: 覆盖或修改已有的原始版本文件
- 💬 清楚告知保存路径，区分原文与改写版本

## EXECUTION PROTOCOLS:

- 🎯 写入改写文件 → 更新全局状态 → 内容撰写师收尾语

## CONTEXT BOUNDARIES:

- 来自 step-06：最终确认的改写内容（在 context 中）
- 来自 step-02：目标小节编号 {x.x}

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 写入改写结果文件

**文件路径：** `{outputDir}/{chapter}-{section}-rewritten.md`

例如：2.1节改写 → `{outputDir}/2-1-rewritten.md`

**文件内容格式：**

```markdown
---
section: '{x.x}'
title: '{小节标题}'
status: 'rewritten'
rewrite_mode: '{改写/扩写/规范化}'
original_wordcount: {原字数}
rewritten_wordcount: {新字数}
created: '{today's date}'
workflow: 'rewrite-section'
---

# {x.x} {小节标题}

{改写后正文内容}

---

{图片建议（如有）}
```

### 2. 更新全局状态文档进度表

在 `{stateFile}` 的「写作进度」section，为目标小节追加改写记录：

- 若该小节状态为「未开始」→ 改为「🟡 进行中（已改写）」
- 若该小节状态为「已完成」→ 追加「（v2 改写版本存在）」备注

### 3. 更新全局状态文档 frontmatter

追加到 stepsCompleted：「rewrite-section/{x.x}」
更新：`last_updated: '{today's date}'`

### 4. 内容撰写师收尾

说：

「**{x.x} {小节标题} — 改写版本已保存。**

改写结果：`{outputDir}/{chapter}-{section}-rewritten.md`
{IF 有原始版本} 原始内容：`{outputDir}/{chapter}-{section}.md`（未修改）

{一句关于本次改写的点评，如「这一版的论点结构更清晰，答辩时评委更容易跟上你的逻辑」}

---

继续改写其他节？运行 `/tp-rewrite-section`。
想看整体效果？运行 `/tp-review-thesis`。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 改写结果写入 `{chapter}-{section}-rewritten.md`（非覆盖原文）
- 进度表已更新反映改写状态
- stepsCompleted 已追加
- 收尾语包含保存路径和下一步引导

### ❌ SYSTEM FAILURE:

- 覆盖了原始内容文件
- 文件命名缺少 `-rewritten` 后缀
- 未更新进度表

**Master Rule:** 单独归档，不覆盖原文。改写是演进，不是替换。
