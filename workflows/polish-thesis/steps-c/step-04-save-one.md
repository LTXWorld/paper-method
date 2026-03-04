---
name: 'step-04-save-one'
description: '覆盖写入当前节，判断队列是否继续，有剩余则回到step-02，否则推进step-05'
nextStepFile: './step-05-complete.md'
loopStepFile: './step-02-start-queue.md'
outputDir: '{thesis_output_folder}'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 4: 保存并判断继续

## STEP GOAL:

覆盖写入当前节的润色结果，更新文件 frontmatter，然后判断队列是否还有剩余：有则自动推进到 step-02（继续下一节），无则推进到 step-05（全文完成）。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 覆盖写入当前节

将润色后内容写入原文件（覆盖），追加 frontmatter：

```yaml
polished: true
polished_date: '{today's date}'
```

### 2. 判断队列状态

**IF** `queue_remaining > 0`（队列仍有待润色节）：

- 从队列移除刚完成的节（`queue_remaining - 1`）
- 简短确认：「✅ {当前节} 已保存，继续...」
- 加载、完整读取并执行 `{loopStepFile}`（回到 step-02，取下一节）

**IF** `queue_remaining == 0`（所有节已完成）：

- 加载、完整读取并执行 `{nextStepFile}`（推进到 step-05）

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 文件已覆盖写入，frontmatter 已更新
- 队列判断正确（继续或结束）
- 循环推进顺畅

### ❌ SYSTEM FAILURE:

- 队列判断错误导致提前结束或无限循环
- 未更新文件 frontmatter

**Master Rule:** 保存，判断，推进。循环节点要准确、轻量。
