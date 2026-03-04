---
name: 'step-01-load-rq'
description: '读取全局状态文档，提取所有研究问题定义'
nextStepFile: './step-02-load-experiment.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 加载研究问题

## STEP GOAL:

读取全局状态文档，提取所有研究问题（RQ）的完整定义，建立检查基准。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- 🚫 FORBIDDEN: 不写入任何文件
- 📖 This step auto-proceeds — no user menu required
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## MANDATORY SEQUENCE

### 1. 读取全局状态文档

读取 `{stateFile}`，提取：

- 所有研究问题（RQ1、RQ2、RQ3...），含完整描述
- 核心论点与创新点
- 论文题目与研究目的

**IF** 无研究问题定义：

说：「全局状态文档中未找到研究问题（RQ）定义，无法进行闭环检查。

请先运行 `/tp-start` 完善研究问题定义。」
**STOP**。

### 2. 构建 RQ 检查矩阵（内部 context）

```
[RQ检查矩阵]
RQ1：{完整描述}  → 实验对应：待查  → 结论对应：待查
RQ2：{完整描述}  → 实验对应：待查  → 结论对应：待查
...
```

### 3. 告知用户并推进

说：「找到 {N} 个研究问题，开始加载实验和结论章节...」

自动推进到 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 所有 RQ 已提取（含完整描述）
- RQ 检查矩阵已建立
- 自动推进

### ❌ SYSTEM FAILURE:

- 无 RQ 时仍继续执行

**Master Rule:** RQ 是检查的起点，没有 RQ 就没有闭环检查。
