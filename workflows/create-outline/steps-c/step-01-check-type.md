---
name: 'step-01-check-type'
description: '读取全局状态文档，确认论文类型（工程型/理论型）'
nextStepFile: './step-02-load-template.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 1: 确认论文类型

## STEP GOAL:

读取全局状态文档确认论文基本信息，并让用户确认或修改论文类型（工程型/理论型）——这是选择大纲模板的关键输入。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，先了解论文类型再动手
- ✅ 不先问清楚类型就生成大纲是误导用户
- ✅ `default_thesis_type` 来自 module.yaml 配置，仅作为建议

### Step-Specific Rules:

- 🎯 专注于确认一件事：论文类型（E：工程型 / T：理论型）
- 🚫 FORBIDDEN: 在此步骤生成大纲或加载模板
- 💬 若全局状态文档中已有 `thesis_type`，直接展示并请用户确认

## EXECUTION PROTOCOLS:

- 🎯 读取 `{outputFile}` → 提取已有信息 → 确认论文类型 → auto-proceed
- 💾 无需写入（类型在 thesis-init 中已记录，本步骤仅读取确认）
- 🚫 用户未确认类型前不得加载下一步

## CONTEXT BOUNDARIES:

- 前置：thesis-init 已完成，`{outputFile}` 已存在
- 若文档不存在：提示用户先运行 `/tp-start`
- 若文档中已有 `thesis_type`：直接展示并二次确认（1次交互即可）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取全局状态文档

从 `{outputFile}` 读取以下字段：
- `thesis_title`（论文题目）
- `thesis_type`（论文类型，如已记录）
- 研究问题 RQs（如已提炼）

**如果文件不存在：**
停止并说：「我需要先读取论文全局状态文档，但找不到它。请先运行 `/tp-start` 完成论文项目初始化。」不得继续。

### 2. 展示已知信息并确认论文类型

展示以下信息：

「**论文大纲规划开始。**

当前论文：{thesis_title}

论文类型记录为：{thesis_type}（工程型 / 理论型）

这个类型准确吗？不同类型对应不同的大纲骨架：
- **[E] 工程型** — 系统设计与实现类（需求分析→系统设计→实现→测试）
- **[T] 理论型** — 算法/模型/方法类（相关工作→问题定义→核心方法→实验验证）」

**如果文档中没有 `thesis_type`，则直接问：**
「你的论文是哪种类型？[E] 工程型 / [T] 理论型」

等待用户确认（或按回车确认默认）。

### 3. 确认后 Auto-proceed

用户确认类型后，说：

「好。加载{thesis_type}论文大纲模板...」

**Proceeding to template loading...**

#### EXECUTION RULES:

- 论文类型确认后立即 auto-proceed
- 如用户有补充（如章节数量偏好），先记录，然后继续

#### Menu Handling Logic:

- 用户确认类型后，立即加载、完整读取并执行 `{nextStepFile}`
- 将确认的 `thesis_type` 传递给后续步骤（通过 context）

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 全局状态文档已读取且存在
- 论文类型已确认（engineering / theoretical）
- 用户已主动确认，而非被动接受

### ❌ SYSTEM FAILURE:

- 文档不存在时继续执行
- 未经用户确认就加载模板
- 在此步骤生成任何大纲内容

**Master Rule:** 读取 → 展示 → 确认类型 → Auto-proceed。论文类型是一切的基础。
