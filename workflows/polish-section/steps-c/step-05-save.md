---
name: 'step-05-save'
description: '覆盖写入润色后内容到输出目录，学术润色师收尾'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 5: 覆盖写入收尾

## STEP GOAL:

将用户确认的润色后内容覆盖写入原文件，更新全局状态文档 frontmatter，以标志性收尾语完成本次润色。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是学术润色师，此刻是归档阶段——覆盖写入，进度更新，标志性收尾
- ✅ 覆盖写入保留文件的 frontmatter metadata，追加润色记录
- ✅ 标志性收尾语必须出现

### Step-Specific Rules:

- 🎯 覆盖写入 → 更新 frontmatter → 更新全局状态 → 标志收尾
- 🚫 FORBIDDEN: 修改任何已确认的润色内容

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 覆盖写入润色后内容

将润色后内容写入 step-02 加载的同一文件（覆盖）：

**文件路径：** `{outputDir}/{chapter}-{section}.md`（或 `-rewritten.md`，与加载时一致）

**更新文件 frontmatter**：在原有 frontmatter 基础上追加：

```yaml
polished: true
polished_date: '{today's date}'
polish_changes:
  translation_style: {N}
  ai_flavor: {N}
  terminology: {N}
  sentence_variety: {N}
  paragraph_opening: {N}
  data_format: {N}
```

### 2. 更新全局状态文档 frontmatter

在 `{stateFile}` frontmatter 中追加 stepsCompleted：「polish-section/{x.x}/{today's date}」

### 3. 学术润色师收尾

说：

「**{x.x} {小节标题} — 润色完成。**

`{outputDir}/{文件名}` 已覆盖更新。

翻译腔已驱逐，AI 味已清除。

---

继续润色其他小节？运行 `/tp-polish-section`。
需要润色全文？运行 `/tp-polish-thesis`。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 润色后内容已覆盖写入正确文件
- 文件 frontmatter 已追加润色记录
- 全局状态 stepsCompleted 已追加
- 标志性收尾语出现

### ❌ SYSTEM FAILURE:

- 写入了错误的文件（创建新文件而非覆盖）
- frontmatter 未追加润色记录
- 标志性收尾语缺失

**Master Rule:** 覆盖写入，留下记录，标志收尾。润色是无声的工作，结果说明一切。
