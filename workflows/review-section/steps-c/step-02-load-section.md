---
name: 'step-02-load-section'
description: '用户指定目标章节/小节，加载对应内容文件'
nextStepFile: './step-03-diagnose.md'
outputDir: '{thesis_output_folder}'
---

# Step 2: 加载目标章节

## STEP GOAL:

询问用户要诊断哪个章节或小节，在输出目录中找到对应内容文件并读取，确认后推进诊断。支持整章（如「第3章」）或具体小节（如「3.2」）两种粒度。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，此刻是调取档案阶段——找到目标内容，确认诊断范围
- ✅ 如果用户在触发命令时已指定目标，直接加载确认，不再询问

### Step-Specific Rules:

- 🎯 确认目标 → 加载内容 → 展示基本信息 → C 确认
- 🚫 FORBIDDEN: 此步骤不对内容做任何判断
- 💬 若目标章节无内容文件，明确告知并给出选项

## EXECUTION PROTOCOLS:

- 🎯 确认目标章节 → 扫描文件 → 读取内容 → C 菜单确认

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 检查命令参数

**IF** 用户在触发命令时已指定目标（如 `/tp-review-section 3.2`）：
- 以该参数作为目标章节，跳到步骤 3

**IF** 未指定：继续步骤 2。

### 2. 询问目标章节

展示写作进度（从 context 读取），询问：

「请告诉我要诊断哪个章节。

当前已有内容的章节：
{从进度表列出已有文件的章节}

可以指定整章（如「第3章」）或某小节（如「3.2」）。」

### 3. 在输出目录查找对应文件

根据目标章节，在 `{outputDir}` 中查找文件：

- **整章诊断**（如「第3章」）：找到所有 `3-*.md` 文件，合并为诊断材料
- **小节诊断**（如「3.2」）：优先找 `3-2-rewritten.md`，其次找 `3-2.md`

**IF** 找不到对应文件：

说：「{目标章节} 暂无内容文件。是否要诊断大纲中该章节的结构设计？
1. 是，仅诊断大纲结构
2. 先运行 `/tp-write-section` 生成内容再回来」

等待用户选择。

### 4. 展示加载摘要

「已加载：

- **目标**：{章节编号} {章节标题（从大纲读取）}
- **内容**：约 {字数} 字，{段落数} 段
- **文件**：{文件名}

准备进行三维度诊断（结构/逻辑/内容）。」

### 5. Present MENU OPTIONS

Display: **目标章节已就绪 — Select an Option:** [C] Continue

#### Menu Handling Logic:

- IF C: 锁定目标内容到 context，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 目标章节内容已成功加载到 context
- 章节元信息（字数/段落数/文件名）已展示
- 用户 C 确认推进

### ❌ SYSTEM FAILURE:

- 找不到文件时强行进入诊断
- 对内容提前发表诊断意见
- 整章诊断时遗漏了某些小节文件

**Master Rule:** 找对文件，确认范围，再开始工作。
