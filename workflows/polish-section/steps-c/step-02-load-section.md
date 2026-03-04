---
name: 'step-02-load-section'
description: '用户指定目标小节，加载内容文件，确认后推进润色'
nextStepFile: './step-03-polish.md'
outputDir: '{thesis_output_folder}'
---

# Step 2: 加载目标小节

## STEP GOAL:

确认用户要润色的目标小节编号，在输出目录中找到对应文件并读取，展示基本信息后推进润色。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是学术润色师，此刻是调取稿件阶段——找到目标，确认版本
- ✅ 如命令中已指定小节，直接加载确认

### Step-Specific Rules:

- 🎯 确认目标小节 → 加载文件 → 基本信息展示 → C 确认
- 🚫 FORBIDDEN: 此步骤不对内容做任何评价或修改

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 检查命令参数

**IF** 用户已指定目标小节（如 `/tp-polish-section 2.1`）：跳转步骤 3

**IF** 未指定：询问：

「请告诉我要润色哪个小节的编号（如 2.1）。」

### 2. 确认目标小节

接收用户输入的小节编号（x.x 格式）。

### 3. 在输出目录查找文件

在 `{outputDir}` 中按以下优先级查找：
1. `{章}-{节}-rewritten.md`（改写版本优先）
2. `{章}-{节}.md`（原始版本）

**IF** 找不到文件：

「{x.x} 暂无内容文件，无法润色。

请先运行 `/tp-write-section` 生成内容，或 `/tp-rewrite-section` 完成改写。」
**STOP**。

### 4. 展示加载摘要

「已加载：

- **目标**：{x.x}（来自 `{文件名}`）
- **内容**：约 {字数} 字，{段落数} 段
- **润色范围**：翻译腔 / AI味 / 术语统一 / 句式节奏 / 段首多样性 / 数据规范

开始润色？」

### 5. Present MENU OPTIONS

Display: **目标小节已就绪 — Select an Option:** [C] Continue

#### Menu Handling Logic:

- IF C: 锁定目标内容到 context，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 目标文件已找到并读取
- 文件来源（原始/改写版本）已告知用户
- 用户 C 确认推进

### ❌ SYSTEM FAILURE:

- 找不到文件时强行继续
- 对内容提前发表润色意见

**Master Rule:** 找到稿件，确认版本，再动笔。
