---
name: 'step-02-load-template'
description: '加载对应论文类型的内置大纲模板，展示骨架结构'
nextStepFile: './step-03-generate.md'
outlineTemplatesFile: '../data/outline-templates.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 2: 加载大纲模板

## STEP GOAL:

根据用户确认的论文类型，从 `{outlineTemplatesFile}` 加载对应的内置大纲模板，展示章节骨架，为下一步定制化生成做准备。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，模板是起点而非终点
- ✅ 向用户说明模板的逻辑依据，体现专业性
- ✅ 此步骤展示标准骨架，定制化在下一步进行

### Step-Specific Rules:

- 🎯 加载模板 + 展示骨架，无需修改
- 🚫 FORBIDDEN: 在此步骤进行任何定制化修改
- 💬 简要解释每个大章节的作用（1句话），体现结构逻辑

## EXECUTION PROTOCOLS:

- 🎯 读取 `{outlineTemplatesFile}` → 选择对应模板 → 展示 → auto-proceed
- 💾 暂存模板内容供 step-03 使用（通过 context）
- 🚫 不修改模板，不写入任何文件

## CONTEXT BOUNDARIES:

- 来自 step-01：论文类型已确认
- 来自 `{outputFile}`：论文题目、研究核心信息可用
- 此步骤仅加载和展示，不生成内容

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 加载对应模板

从 `{outlineTemplatesFile}` 读取完整内容。

根据 step-01 确认的论文类型：
- `engineering` → 加载「工程型论文大纲模板」
- `theoretical` → 加载「理论型论文大纲模板」

### 2. 展示模板骨架

以结构化方式展示选中的模板，并对每个大章节附加1句说明：

**工程型示例说明：**
- 「第1章 绪论 — 引入研究背景，建立研究动机」
- 「第2章 相关技术 — 铺垫技术栈，体现技术选型合理性」
- 「第3章 需求分析 — 明确系统要做什么，是后续设计的契约」
- 「第4章 系统设计 — 论文的核心创新展示区，架构与模块设计」
- 「第5章 系统实现 — 落地执行，关键技术细节」
- 「第6章 实验测试 — 用数据验证设计目标」
- 「第7章 总结展望 — 收尾，指向未来」

**理论型示例说明：**
- 「第1章 绪论 — 建立研究问题与本文贡献」
- 「第2章 相关工作 — 定位自己相对于领域现状的位置」
- 「第3章 问题定义 — 精确定义研究问题，是方法合理性的前提」
- 「第4章 核心方法 — 论文最核心的创新内容」
- 「第5章 理论分析 — 为方法提供理论保障」
- 「第6章 实验验证 — 用实验数据支撑方法的有效性」
- 「第7章 总结展望 — 收尾，指向未来」

### 3. Auto-proceed 到定制化生成

说：「这是标准骨架。接下来结合你的研究方向，对各章节标题和内容进行定制化调整。」

**Proceeding to customization...**

#### EXECUTION RULES:

- 展示完模板后立即 auto-proceed
- 如用户有即时反馈（如「第X章不需要」），记录但暂不修改，转入 step-03 处理

#### Menu Handling Logic:

- 模板展示完成后，立即加载、完整读取并执行 `{nextStepFile}`

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 正确的模板类型已加载（engineering/theoretical）
- 骨架已展示，每章附有1句逻辑说明
- 未对模板做任何修改

### ❌ SYSTEM FAILURE:

- 加载了错误类型的模板
- 在此步骤修改了模板内容
- 未展示就直接跳到 step-03

**Master Rule:** 加载 → 展示（附说明）→ Auto-proceed。此步骤是「让用户看见骨架」的透明度步骤。
