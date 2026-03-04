---
name: 'step-02-render'
description: '生成章节完成状态进度视图，直接展示在对话中'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 2: 渲染进度视图

## STEP GOAL:

基于 step-01 建立的节级状态映射，生成规范格式的进度视图，直接展示给用户，并附下一步建议。不写入任何文件。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Step-Specific Rules:

- 🚫 FORBIDDEN: 不写入任何文件
- 💬 进度视图展示后，给出一条具体的下一步建议

## MANDATORY SEQUENCE

### 1. 生成进度视图

按以下格式展示（图标含义：✅ 已完成/润色，📝 已写未润色，🔄 已改写，⏳ 待写，⬜ 大纲章节待扩写）：

```
📊 Thesis-Pilot 写作进度

论文：{thesis_title}
最后更新：{last_updated}

{章节列表，例如：}
第一章 {章节标题}         ✅ 已完成（已润色）
  1.1 {小节标题}          ✅
  1.2 {小节标题}          📝 已写
  1.3 {小节标题}          ⏳ 待写
第二章 {章节标题}         🔄 进行中
  2.1 {小节标题}          🔄 已改写
  2.2 {小节标题}          ⏳ 待写
第三章 {章节标题}         ⬜ 未开始
...

总体进度：{已写节数}/{总节数} 节（{百分比}%）
字数估算：约 {总字数} 字
```

**IF** 大纲未确认：

「📊 Thesis-Pilot 写作进度

大纲尚未确认，暂无章节进度。

运行 `/tp-create-outline` 开始规划大纲。」

### 2. 给出下一步建议（一条）

根据当前进度状态，给出一条最具体的建议：

- 有 ⏳ 待写节：「建议运行 `/tp-write-section {下一个待写节编号}` 继续扩写。」
- 所有节已写但有未润色：「建议运行 `/tp-polish-section {最近写的节}` 开始润色。」
- 进度达到 80%+：「建议运行 `/tp-review-thesis` 进行全文诊断。」
- 全部完成：「运行 `/tp-polish-thesis` 进行全文润色，或 `/tp-review-thesis` 做最终审查。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 进度视图格式规范，图标使用正确
- 总体进度（节数/百分比）已计算
- 附一条具体下一步建议
- 未写入任何文件

### ❌ SYSTEM FAILURE:

- 写入了文件
- 下一步建议过于泛化（「继续写作」）

**Master Rule:** 清晰展示现状，给出明确下一步。地图的价值在于指路。
