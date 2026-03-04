---
name: 'step-05-complete'
description: '全文润色完成，汇总报告，学术润色师标志性收尾'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 5: 全文润色完成

## STEP GOAL:

统计全文润色总改动数，展示汇总报告，以标志性收尾语完成全文润色工作流。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 汇总润色数据

从 context 中汇总各节的改动统计：

- 共润色节数
- 总计各类改动数（翻译腔/AI味/术语/句式/段首/数据）
- 总字数变化

### 2. 展示汇总报告

「**全文润色完成。**

共完成 {N} 个小节的润色：

| 改动类型 | 总计 |
|---------|------|
| 翻译腔 | {N} 处 |
| AI味/口语 | {N} 处 |
| 术语统一 | {N} 处 |
| 句式调整 | {N} 处 |
| 段首多样性 | {N} 处 |
| 数据规范 | {N} 处 |
| 保留原文 | {N} 处 |

全文字数：{原} → {润色后}（净变化 {+/-N} 字）

翻译腔已驱逐，AI 味已清除。」

### 3. 更新全局状态文档

在 `{stateFile}` frontmatter 追加 stepsCompleted：「polish-thesis/{today's date}」

### 4. 引导下一步

「---

全文语言层已完成精修。

建议下一步：运行 `/tp-review-thesis` 进行最终结构审查，确保答辩前的全局质量。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 汇总数据完整（各类改动总计）
- 标志性收尾语出现
- stepsCompleted 已追加
- 提供了下一步建议

### ❌ SYSTEM FAILURE:

- 未汇总各类改动数据
- 标志性收尾语缺失

**Master Rule:** 汇总数据，标志收尾，引向下一阶段。全文润色的完成是一个重要里程碑。
