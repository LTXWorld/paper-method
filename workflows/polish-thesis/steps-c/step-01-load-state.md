---
name: 'step-01-load-state'
description: '读取全局状态文档，建立待润色队列，加载术语表'
nextStepFile: './step-02-start-queue.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 1: 建立润色队列

## STEP GOAL:

读取全局状态文档和输出目录，建立「待润色」章节队列（按章节顺序排列），加载术语表，向用户展示润色计划，等待确认后启动。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- 🚫 FORBIDDEN: 不写入任何文件
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 扫描已有内容文件

扫描 `{outputDir}`，按章节编号顺序收集所有内容文件（优先 `-rewritten.md`）。

过滤规则：
- 跳过诊断报告文件（`review-report-*.md`、`logic-check-report.md`）
- 跳过已有 `polished: true` frontmatter 的文件（已润色，可选跳过）

### 2. 建立润色队列

```
[润色队列]
待润色：{N} 个小节
顺序：{列出所有待润色文件，如「1-1.md, 1-2.md, 2-1.md...」}
已润色（可跳过）：{M} 个小节
```

### 3. 加载术语表

读取 `{stateFile}` 的术语表，建立术语映射（与 polish-section step-01 相同逻辑）。

### 4. 展示润色计划

「全文润色计划：

待润色：{N} 个小节（按章节顺序）
{IF 有已润色节} 已润色 {M} 节将跳过（可输入「全部重润」覆盖）

预计每节需要你确认一次。

开始？」

**IF** 无内容文件：

「暂无已写章节内容。请先运行 `/tp-write-section` 生成内容。」
**STOP**。

### 5. Present MENU OPTIONS

Display: **润色队列已就绪 — Select an Option:** [C] 开始润色

#### Menu Handling Logic:

- IF C: 锁定队列到 context，加载、完整读取并执行 `{nextStepFile}`
- IF 「全部重润」: 将已润色节也加入队列，重新显示菜单
- IF Any other: 响应用户，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 润色队列已建立（按章节顺序）
- 术语表已加载
- 用户 C 确认后推进

**Master Rule:** 建好队列，定好顺序，确认启动。全文润色是有序的逐节扫描。
