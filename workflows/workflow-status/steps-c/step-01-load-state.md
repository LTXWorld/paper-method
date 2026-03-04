---
name: 'step-01-load-state'
description: '读取全局状态文档，判断当前写作阶段'
nextStepFile: './step-02-render-status.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 读取当前状态

## STEP GOAL:

读取全局状态文档，判断当前所处的写作阶段，提取上下文摘要，为快速展示做准备。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Step-Specific Rules:

- 🚫 FORBIDDEN: 不写入任何文件
- 📖 This step auto-proceeds — no user menu required

## MANDATORY SEQUENCE

### 1. 读取全局状态文档

读取 `{stateFile}`，提取：

- `thesis_title`
- `outline_confirmed`
- `last_written_section`（最近写作的小节）
- `last_updated`
- 写作进度表（已完成节数 vs 总节数）
- stepsCompleted（已完成的工作流记录）

### 2. 判断当前写作阶段

根据状态字段判断阶段：

```
阶段判断逻辑：
- 无全局状态文档 → 「未初始化」
- 有状态文档但 outline_confirmed 不存在 → 「初始化完成，待规划大纲」
- outline_confirmed: true，无任何内容文件 → 「大纲已确认，待开始扩写」
- 有内容文件，< 50% 节完成 → 「扩写进行中（早期）」
- 有内容文件，≥ 50% 节完成 → 「扩写进行中（后期）」
- 所有节均有内容文件 → 「扩写完成，进入审查/润色阶段」
```

### 3. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 当前阶段已判断
- 上下文摘要已提取
- 自动推进

### ❌ SYSTEM FAILURE:

- 写入了任何文件

**Master Rule:** 只读，判断阶段，推进展示。
