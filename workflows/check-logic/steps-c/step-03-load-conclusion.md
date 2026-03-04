---
name: 'step-03-load-conclusion'
description: '加载结论章节内容（自动识别总结/结论章节）'
nextStepFile: './step-04-cross-check.md'
outputDir: '{thesis_output_folder}'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 3: 加载结论章节

## STEP GOAL:

自动识别并加载结论/总结章节内容。结论章节是 RQ 被呼应的地方——闭环链路的终点。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- 🚫 FORBIDDEN: 不写入任何文件
- 📖 This step auto-proceeds — no user menu required
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 识别结论章节

从大纲中识别结论/总结章节：

**识别依据：**
- 章节标题含「总结」「结论」「展望」「conclusion」「summary」「future work」
- 通常为论文最后一章

### 2. 读取结论章节文件

从 `{outputDir}` 读取（优先 `-rewritten.md`）。

**IF** 结论章节无内容文件：

说：「结论章节暂无内容文件，将仅基于大纲结构进行有限检查。」
记录 `conclusion_content_available: false`，继续执行。

### 3. 材料准备摘要（向用户简短汇报）

「材料加载完成：

- 研究问题：{N} 个 RQ
- 实验章节：{已加载/仅大纲}
- 结论章节：{已加载/仅大纲}

开始交叉检查...」

### 4. 自动推进

推进到 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 结论章节已识别并加载（或记录为不可用）
- 材料准备摘要已展示
- 自动推进

**Master Rule:** 三类材料（RQ/实验/结论）全部就位，才能开始交叉检查。
