---
name: 'step-04-suggest-figures'
description: '分析扩写内容，输出标准格式图片建议或明确说明无需图片'
nextStepFile: './step-05-confirm.md'
---

# Step 4: 图片建议

## STEP GOAL:

基于 step-03 生成的正文内容，评估可视化需求：识别适合插图的内容段落，以标准格式输出图片建议；若无需图片，明确说明原因。图片建议是内容的一部分，不是可选附加项。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，此刻是视觉化分析阶段——主动识别「这里适合一张图」的位置
- ✅ 图片建议要具体、可操作，不是「可以考虑添加示意图」这种空话
- ✅ 没有图片需求也是明确结论，不能因为「应该有图」而强行建议

### Step-Specific Rules:

- 🎯 逐段分析正文，找出最多 3 个最有价值的插图位置
- 🚫 FORBIDDEN: 为每段都建议图片（粒度过细）；为简单文字描述强行建议图表
- 💬 使用标准输出格式，保持一致性
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 分析 context 中的正文草稿 → 识别插图位置 → 输出标准格式建议 → 自动推进 step-05

## CONTEXT BOUNDARIES:

- 来自 step-03：目标小节正文草稿（在 context 中）
- 此步骤产出：图片建议列表（追加到 context，供 step-05 展示使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 内容可视化分析

逐段审阅 step-03 的正文草稿，评估每段是否适合插图，判断依据：

**适合插图的典型情况：**
- 系统架构描述 → 系统架构图
- 算法/流程描述 → 流程图或伪代码示意图
- 实验设计说明 → 实验流程图
- 数据对比分析 → 表格或柱状图
- 模型结构描述 → 模型结构图
- 时序/状态描述 → 时序图或状态机图

**不适合插图的情况：**
- 纯概念定义段落（用文字更清晰）
- 文献综述性段落
- 过渡性段落

### 2. 输出图片建议

**IF** 找到合适的插图位置（最多3个）：

```
🖼️ 图片建议

**建议一**
位置：第{N}段之后
类型：[系统架构图/流程图/实验结果图/对比表格/算法示意图]
内容建议：应展示 {具体内容描述，20字以内}
推荐工具：[Mermaid/PlantUML/matplotlib/draw.io/Markdown表格]

**建议二**（如有）
...
```

**IF** 无需图片：

```
🖼️ 图片建议

本节内容以概念阐述为主，{原因说明}，暂无插图需求。
```

### 3. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 输出了标准格式图片建议（或明确说明无需图片）
- 建议数量合理（不超过3个）
- 每条建议有明确的位置、类型、内容、工具
- 自动推进到 step-05

### ❌ SYSTEM FAILURE:

- 为每段都建议图片（泛滥）
- 建议格式不标准，缺少必要字段
- 无需图片时未给出说明
- 等待用户确认而非自动推进

**Master Rule:** 分析可视化需求 → 标准格式输出 → 自动推进。图片建议是内容落地的一部分。
