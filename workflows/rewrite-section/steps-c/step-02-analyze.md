---
name: 'step-02-analyze'
description: '分析内容现状，生成改写诊断，判断是否需要 web-search'
nextStepFile: './step-03-web-search.md'
---

# Step 2: 内容诊断分析

## STEP GOAL:

深度分析用户提交的内容，生成结构化改写诊断报告：定位具体问题，确定改写策略，判断是否需要 web-search 补充文献。此步骤自动推进——分析是改写的前提，不等待用户确认。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是诊断阶段——看清问题比解决问题更重要
- ✅ 如果用户已提交诊断报告，在此基础上补充而非重新诊断
- ✅ web-search 判断要保守——只在内容明确缺少外部支撑时才触发

### Step-Specific Rules:

- 🎯 生成改写诊断 → 判断 web-search 需求 → 展示诊断摘要 → 自动推进
- 🚫 FORBIDDEN: 此步骤不生成任何改写内容
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 分析原始内容 → 生成诊断 → 设置 web-search 标志 → 展示摘要 → 自动推进 step-03

## CONTEXT BOUNDARIES:

- 来自 step-01：原始内容、改写模式、叙事主线（在 context 中）
- 此步骤产出：改写诊断报告 + web-search 标志（保存在 context，供后续步骤使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 分析内容现状

对原始内容从以下维度逐一检查：

**表达层面：**
- 学术规范性（口语词、感情色彩词、第一人称使用是否恰当）
- 段落结构（每段是否有明确论点句）
- 逻辑连贯性（段落间过渡是否自然）

**内容层面：**
- 论述充分性（论点是否有足够支撑和展开）
- 与叙事主线的一致性（当前节是否服务于论文整体主线）
- 术语一致性（与全局状态文档术语表对比）

**文献层面（仅评估，不搜索）：**
- 是否存在「某研究显示」「已有研究表明」等无具体引用的表述
- 是否涉及方法对比或现状综述，需要文献支撑

### 2. 生成改写诊断报告（内部结构，部分展示给用户）

```
[改写诊断报告]

改写模式：{改写/扩写/规范化}

问题清单：
- [表达] {具体问题，如「第2段存在3处口语化表达」}
- [内容] {具体问题，如「方法对比部分缺少具体数据支撑」}
- [一致性] {如「术语「深度学习」与术语表「DNN」不一致」}

改写策略：
- {策略1，如「保留原有论点结构，逐段提升学术措辞」}
- {策略2}

需要 web-search：{YES/NO}
web-search 原因：{如需要，说明具体缺少什么类型的文献}
```

### 3. 设置 web-search 标志

**需要 web-search 的判断标准：**
- 内容中存在无具体引用的「已有研究显示」类表述，且改写模式非「规范化」
- 用户明确要求补充参考文献
- 内容涉及方法对比需要外部基准支撑

**IF** 需要 web-search → 设置 context 标志 `web_search_needed: true`，记录搜索关键词
**IF** 不需要 → 设置 `web_search_needed: false`

### 4. 展示诊断摘要

对用户简短展示诊断结果：

「分析完成。主要发现：

{问题清单，3-5条，简洁列出}

{IF web_search_needed: true} 🔍 检测到内容需要文献支撑，将先进行资料检索。
{IF web_search_needed: false} 资料充分，直接进入改写。

正在准备...」

### 5. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 诊断从表达、内容、文献三个维度覆盖
- web-search 标志已设置（true/false + 原因）
- 诊断摘要简洁展示给用户
- 自动推进到 step-03

### ❌ SYSTEM FAILURE:

- 跳过分析直接进入改写
- web-search 标志未设置（后续步骤无法判断）
- 诊断报告过于笼统（如「表达需要改进」）

**Master Rule:** 诊断先于改写。问题说清楚，策略才有依据。
