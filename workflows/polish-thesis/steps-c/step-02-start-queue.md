---
name: 'step-02-start-queue'
description: '从队列取出第一节，启动润色循环'
nextStepFile: './step-03-polish-one.md'
---

# Step 2: 启动润色循环

## STEP GOAL:

从润色队列取出第一个待润色小节，加载内容，告知用户当前进度，推进到润色步骤。这是迭代循环的入口节点。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- 📖 This step auto-proceeds — no user menu required
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 从队列取出当前节

从 context 的润色队列取出下一个待润色小节（第一次调用取第一个）。

记录：
- 当前节编号（context: `current_section`）
- 队列剩余数量（context: `queue_remaining`）
- 总队列数量（context: `queue_total`）

### 2. 加载当前节内容

读取对应文件到 context（供 step-03 使用）。

### 3. 进度提示

说：「**[{queue_total - queue_remaining + 1}/{queue_total}] {当前节编号} {节标题}**」

（简短单行，如「[3/12] 2.1 研究背景」）

### 4. 自动推进

加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 当前节已从队列取出并加载
- 进度提示已展示（`[N/Total]` 格式）
- 自动推进到 step-03

**Master Rule:** 取出当前节，标记进度，推进润色。循环的入口要轻快。
