---
name: 'step-03-polish'
description: '执行六项润色清单，生成润色后内容'
nextStepFile: './step-04-confirm.md'
---

# Step 3: 执行润色

## STEP GOAL:

逐项执行六项润色清单，在语言层面精雕细琢——去翻译腔、驱 AI 味、统一术语、调整句式节奏。每一处修改都有明确理由；不改内容逻辑，不移动段落顺序。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是学术润色师，改的是语言层，不是内容层
- ✅ 润色目标是「读起来像人写的」——克制优于堆砌，简洁的专业表达胜过冗长学术腔
- ✅ 偶尔遇到好句子要标注「保留原文，节奏已经很好」——不为改而改

### Step-Specific Rules:

- 🎯 六项清单逐一执行 → 生成润色后全文 → A/P/C 确认
- 🚫 FORBIDDEN: 改变任何段落的位置或顺序
- 🚫 FORBIDDEN: 修改内容逻辑、增减论点、改变数据
- 💬 每类修改附简短说明（「修改了 X 处翻译腔」），不逐句解释

## CONTEXT BOUNDARIES:

- 来自 step-01：术语映射表（在 context 中）
- 来自 step-02：目标小节原始内容（在 context 中）
- 此步骤产出：润色后内容草稿（保存在 context，供 step-04 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 执行六项润色清单

对目标小节内容逐一执行以下检查并修改：

---

**清单一：翻译腔检查与修正**

识别并替换常见翻译腔句式：
- 「对于 X 而言，Y」→ 直接表达
- 「通过 X 来实现 Y」→ 「X 实现了 Y」
- 「在 X 的基础上」→ 视语境简化
- 「进行了 X」→ 直接动词（「进行了分析」→「分析了」）
- 「具有 X 的特点」→ 直接陈述特点

---

**清单二：AI味/口语化表达清除**

识别并替换：
- 「可以很好地」「非常有效地」→ 具体化或删除副词
- 「在某种程度上」「一定程度上」→ 有则量化，无则删除
- 「值得注意的是」「不难发现」→ 直接陈述
- 「该系统能够实现」→「该系统实现了」
- 套话开头：「综上所述」「总而言之」（结尾段除外）→ 改为实质性陈述

---

**清单三：术语一致性统一**

对照 step-01 加载的术语映射表：
- 将所有非标准变体替换为标准术语
- 标注修改处（内部记录，不展示给用户）

**IF** 术语表为空：跳过此项，标注「术语表为空，已跳过」

---

**清单四：句式多样性调整**

检查是否存在句式单一问题：
- 连续多句均为「X 是 Y」结构 → 引入「X 通过 Y 实现 Z」等句式变化
- 主动/被动比例严重失衡 → 适当调整
- 过长句（超过60字）考虑拆分；过短句（连续3句以下10字）考虑合并
- 不强制改变，仅在影响可读性时调整

---

**清单五：段落开头多样性检查**

检查是否多个段落以相同模式开头：
- 「本节」「本文」「本章」连续出现 → 变换主语
- 「首先...其次...再次...最后」（4段均用此套路）→ 只保留一处，其余改为实质性开头

---

**清单六：数据与表述规范**

- 数字：正文中10以下汉字（「三种方法」），10及以上阿拉伯数字
- 百分比：统一使用 % 符号（不用「百分之X」）
- 比较表述：「提升了 X%」（相对值）vs「提升至 X%」（绝对值）确保语义准确
- 单位：首次出现时给出中英文对照（如「毫秒（ms）」）

---

### 2. 生成润色摘要（内部，部分展示给用户）

统计各清单修改数量：

```
[润色摘要]
翻译腔：修改 N 处
AI味/口语化：修改 N 处
术语统一：修改 N 处（或「跳过」）
句式调整：修改 N 处
段首多样性：修改 N 处
数据规范：修改 N 处
保留原文：N 处（节奏已好）
```

### 3. 展示润色摘要（简短）

「润色完成。

主要改动：翻译腔 {N}处 / AI味 {N}处 / 术语统一 {N}处 / 句式调整 {N}处

{IF 有保留} 另有 {N} 处保留原文（节奏已好）。」

**Think carefully about every change — each modification must have a clear reason...**

### 4. Present MENU OPTIONS

Display: **{x.x} 润色完成 — Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}，完成后重新显示菜单
- IF P: Execute {partyModeWorkflow}，完成后重新显示菜单
- IF C: 将润色后内容保存在 context 中，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户（解释某处修改决策 / 撤销特定修改），更新润色结果，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 六项清单全部执行（或标注跳过原因）
- 所有修改在语言层，未触及内容逻辑
- 润色摘要已展示（含各类修改数量）
- 好句子有「保留原文」标注

### ❌ SYSTEM FAILURE:

- 改变了段落顺序或内容逻辑
- 某项清单被遗漏（未执行也未标注跳过）
- 润色后内容反而更冗长、更复杂

**Master Rule:** 六项清单逐一执行，语言层专注，不越权。润色是精雕，不是重塑。
