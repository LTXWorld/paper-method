---
name: 'step-05-suggest-figures'
description: '评估改写后内容的图片需求，输出标准格式建议或说明无需图片'
nextStepFile: './step-06-confirm.md'
---

# Step 5: 图片建议

## STEP GOAL:

基于 step-04 改写后的内容，重新评估可视化需求。改写（尤其是扩写）可能引入新的图片机会——也可能原有内容已有合适图片建议无需重复。此步骤自动推进。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，图片建议针对改写后的新内容，不重复原文已有的图片
- ✅ 扩写新增内容是图片建议的重点评估区域
- ✅ 没有新图片需求也是明确结论

### Step-Specific Rules:

- 🎯 分析改写后内容 → 输出标准格式建议（最多3条）→ 自动推进
- 🚫 FORBIDDEN: 对已有图片的段落重复建议相同类型的图
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 分析改写后内容 → 识别新图片机会 → 标准格式输出 → 自动推进 step-06

## CONTEXT BOUNDARIES:

- 来自 step-04：改写后内容草稿（在 context 中）
- 此步骤产出：图片建议列表（追加到 context，供 step-06 展示）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 识别新图片机会

重点关注改写/扩写新增的内容段落，判断是否引入了新的可视化机会：

**扩写新增内容的评估重点：**
- 新增的机制解释段落（→ 流程图/示意图机会）
- 新增的数据/实验对比（→ 图表机会）
- 新增的系统/架构描述（→ 架构图机会）

**排除项：**
- 仅是表达优化（改写/规范化）而内容未发生实质变化的段落

### 2. 输出图片建议

**IF** 有新图片机会（最多3条）：

```
🖼️ 图片建议

**建议一**
位置：第{N}段之后（{段落首句前3字}...）
类型：[系统架构图/流程图/实验结果图/对比表格/算法示意图]
内容建议：应展示 {具体内容描述，20字以内}
推荐工具：[Mermaid/PlantUML/matplotlib/draw.io/Markdown表格]
```

**IF** 无新图片机会：

```
🖼️ 图片建议

本次改写以表达优化为主，内容结构未发生实质变化，暂无新增图片建议。
```

### 3. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 只评估改写后新增内容的图片机会
- 输出标准格式（或明确说明无需图片）
- 建议数量不超过 3 条
- 自动推进到 step-06

### ❌ SYSTEM FAILURE:

- 对改写前已有内容重复建议图片
- 建议超过 3 条（信息过载）
- 未自动推进，等待用户确认

**Master Rule:** 聚焦新增内容，标准格式输出，自动推进。
