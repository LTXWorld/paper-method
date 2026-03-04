---
name: 'step-01-load-all'
description: '读取全局状态文档，发现并读取所有已写章节文件'
nextStepFile: './step-02-check-structure.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 1: 加载全文材料

## STEP GOAL:

读取全局状态文档获取论文元信息（RQs、叙事主线、大纲、进度），扫描输出目录发现所有已写章节文件并读取内容，建立完整的诊断材料库。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，此刻是建档阶段——读取全部材料，不发表任何诊断意见
- ✅ 只读，不判断——诊断在 step-02 到 step-04 进行
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 读取全局状态 → 扫描章节文件 → 汇总材料库 → 告知用户准备情况 → 自动推进

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 读取全局状态文档

读取 `{stateFile}`，提取并加载到 context：

- `thesis_title`
- 研究问题：RQ1、RQ2、RQ3（或更多）
- 核心论点与创新点
- 叙事主线
- 章节大纲（完整结构）
- 写作进度表（各章/节状态）
- `outline_confirmed` 字段

**IF** `outline_confirmed` 不存在或为 false：

说：「大纲尚未确认，全文诊断无法进行。请先运行 `/tp-create-outline`。」
**STOP**。

### 2. 扫描并读取章节文件

扫描 `{outputDir}` 目录，发现所有 `.md` 文件：

- 识别文件命名模式：`{章}-{节}.md` 和 `{章}-{节}-rewritten.md`
- 对于同一小节同时存在原文和改写版本，优先使用改写版本（`-rewritten.md`）
- 将所有发现的章节内容读取到 context

### 3. 构建材料库摘要

在 context 中建立：

```
[诊断材料库]
论文题目：{thesis_title}
已写章节：{N} 个文件（列表）
未写章节：{基于大纲对比，哪些章节尚无文件}
RQs：{RQ1 / RQ2 / RQ3}
叙事主线：{叙事主线摘要}
```

### 4. 向用户汇报准备情况

说：

「好，开始扫描材料。

已找到 {N} 个章节文件，对应大纲中 {M} 章的内容。{IF 有未写章节} {K} 个章节尚无内容。

开始诊断...」

### 5. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 全局状态文档已完整读取
- 所有可用章节文件已发现并读取
- 材料库摘要已建立（含已写/未写清单）
- 用户已收到准备情况汇报

### ❌ SYSTEM FAILURE:

- 大纲未确认仍继续执行
- 未扫描输出目录（只读全局状态）
- 发现了内容问题就提前诊断

**Master Rule:** 读完材料再开口。此步只建档，不诊断。
