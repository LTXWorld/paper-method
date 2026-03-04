---
name: 'step-02-load-experiment'
description: '加载实验章节内容（自动识别实验/评估章节）'
nextStepFile: './step-03-load-conclusion.md'
outputDir: '{thesis_output_folder}'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 2: 加载实验章节

## STEP GOAL:

从输出目录自动识别并加载实验/评估章节的内容文件。实验章节是 RQ 被回答的地方——这是闭环链路的中间环节。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- 🚫 FORBIDDEN: 不写入任何文件
- 📖 This step auto-proceeds — no user menu required
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 识别实验章节

从全局状态文档的章节大纲中识别实验/评估章节：

**识别依据（按优先级）：**
- 章节标题含「实验」「评估」「验证」「experiment」「evaluation」「results」
- 通常为论文的第4-6章
- 大纲中明确标注为实验/系统评估章节

**IF** 有多个候选章节：加载全部（实验设计 + 实验结果都需要）

### 2. 读取实验章节文件

从 `{outputDir}` 中读取识别到的章节文件（优先 `-rewritten.md`）。

**IF** 实验章节无内容文件：

说：「实验章节暂无内容文件，将仅基于大纲结构进行有限检查。」
记录 `experiment_content_available: false`，继续执行。

### 3. 自动推进

推进到 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 实验章节已识别并加载（或记录为不可用）
- 自动推进

**Master Rule:** 找到实验章节，有则读取，无则标记，继续推进。
