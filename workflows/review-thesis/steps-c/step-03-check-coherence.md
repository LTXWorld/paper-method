---
name: 'step-03-check-coherence'
description: '检查跨章节逻辑连贯性、论点递进与术语一致性'
nextStepFile: './step-04-check-closure.md'
---

# Step 3: 跨章节连贯性检查

## STEP GOAL:

从跨章节视角检查论文逻辑连贯性：章节间的论点是否递进有序、过渡是否自然、术语是否全文统一。这是单看一章发现不了的问题。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，跨章节视角是你的核心武器——在全局对比中找到单节看不出的问题
- ✅ 只记录连贯性发现，不输出给用户——静默积累，step-05 统一呈现
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 逐项检查连贯性 → 记录发现 → 保存到 context → 自动推进

## CONTEXT BOUNDARIES:

- 来自 step-01：所有章节内容、叙事主线、术语表（在 context 中）
- 此步骤产出：`coherence_findings` 列表（保存在 context，供 step-05 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 章节间论点递进检查

审读相邻章节的首尾内容，检查逻辑承接：

```
检查项：每章结尾是否为下一章做了铺垫/过渡
🔴 相邻章节之间存在逻辑断层（上章结论与下章引入不相关）
🟡 过渡生硬（仅「第X章介绍了...，第Y章将...」机械式过渡）
🟢 章节间有自然的「因此→」逻辑
```

### 2. 叙事主线一致性检查

将叙事主线与各章核心论点对比：

```
检查项：各章核心论点是否服务于论文整体叙事主线
🔴 某章内容偏离叙事主线（与论文主旨无关的内容占据章节主体）
🟡 某章与叙事主线的连接不显式（读者需要推断）
🟢 各章核心论点与叙事主线显式对齐
```

### 3. 术语一致性检查

提取各章节中关键技术术语，与全局状态文档术语表对比：

```
检查项：关键术语在全文中是否一致使用
🔴 同一概念在不同章节用了不同术语（如「深度学习」vs「神经网络」vs「DNN」混用）
🟡 术语表中有标准术语，但某章节使用了非标准变体
🟢 全文术语统一，与术语表一致
```

### 4. 第二章功能有效性检查（相关工作/文献综述）

```
检查项：相关工作章节是否为本文方法提供了充分的对比基础
🔴 相关工作与本文方法无直接对比关系（选题偏差）
🟡 相关工作覆盖面不足，缺少与本文最直接竞争的工作
🟢 相关工作有效支撑了本文创新点的定位
```

### 5. 将发现保存到 context

```
[coherence_findings]
{所有连贯性检查结果，按 🔴/🟡/🟢 分级，含具体章节位置}
```

### 6. 进度提示（简短）

说：「连贯性检查完成，继续...」

### 7. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 四类连贯性检查项全部覆盖
- 每条发现有具体章节位置（如「第2章末尾到第3章开头的过渡」）
- 结果保存到 context（`coherence_findings`）

### ❌ SYSTEM FAILURE:

- 向用户输出中间诊断结果（应静默推进）
- 只检查相邻章节，忽略跨章节的长距离不一致
- 术语检查遗漏了核心技术概念

**Master Rule:** 跨章阅读，全局对比，静默记录，自动推进。
