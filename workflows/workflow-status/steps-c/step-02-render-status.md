---
name: 'step-02-render-status'
description: '展示当前写作阶段摘要，不超过20行'
---

# Step 2: 展示当前状态

## STEP GOAL:

以当前 Agent 的语气，简洁展示写作阶段、关键信息和最近动作。不超过 20 行，不写入文件。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Step-Specific Rules:

- 🚫 FORBIDDEN: 不写入任何文件
- 💬 内容不超过 20 行，简洁即是专业

## MANDATORY SEQUENCE

### 1. 展示状态摘要

使用以下格式（由触发的 Agent 以其风格呈现）：

```
📍 {论文题目} — 当前状态

阶段：{当前写作阶段}
进度：{已写节数}/{总节数} 节（{百分比}%）
最近写作：{last_written_section}（{last_updated}）

{IF 有大纲} 大纲：已确认（{章节数}章）
{IF 有诊断报告} 最新诊断：{review-report 文件存在则提示}

建议下一步：{一条具体建议，含工作流命令}
```

**IF** 全局状态文档不存在：

「📍 Thesis-Pilot 尚未初始化。

运行 `/tp-start` 开始。」

### 2. 工作流结束

状态展示完成，不需要后续步骤。等待用户指令。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 展示不超过 20 行
- 包含阶段、进度、下一步建议
- 未写入任何文件

### ❌ SYSTEM FAILURE:

- 展示内容超过 20 行（信息过载）
- 写入了文件

**Master Rule:** 一眼看清，简洁即力量。
