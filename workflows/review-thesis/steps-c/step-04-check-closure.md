---
name: 'step-04-check-closure'
description: '检查研究问题与实验/结论的闭环完整性'
nextStepFile: './step-05-report.md'
---

# Step 4: RQ 闭环完整性检查

## STEP GOAL:

逐一追踪每个研究问题（RQ）在论文中的完整生命周期：在绪论中提出 → 在方法/实验中被回答 → 在结论中被呼应。这是答辩委员会最常追问的致命问题所在。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，RQ 闭环完整性是最高优先级检查项——没有被实验回答的 RQ 是答辩现场的定时炸弹
- ✅ 每个 RQ 都要单独追踪，不能笼统评估
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 逐 RQ 追踪闭环 → 检查引言-结论对称性 → 记录发现 → 自动推进

## CONTEXT BOUNDARIES:

- 来自 step-01：RQs、所有章节内容（在 context 中）
- 此步骤产出：`closure_findings` 列表（保存在 context，供 step-05 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 逐 RQ 闭环追踪

从全局状态文档读取所有 RQs，对每个 RQ 执行三点追踪：

```
RQ{N}：{RQ 描述}

提出位置：
  🔴 绪论中未明确提出此 RQ
  🟢 第1章 {位置} 明确提出

实验回答：
  🔴 无章节直接回答此 RQ（方法/实验章节无对应内容）
  🟡 有相关内容但与 RQ 的对应关系不显式
  🟢 第{X}章 {位置} 直接回答了此 RQ

结论呼应：
  🔴 结论章节未提及此 RQ 的答案
  🟡 结论提及但未给出明确回答
  🟢 结论章节明确呼应了 RQ{N} 的回答
```

### 2. 引言动机与结论对称性检查

```
检查项：结论是否与绪论的研究动机/问题背景形成完整闭环
🔴 结论未回到绪论提出的问题（结论像另一篇论文的总结）
🟡 结论有呼应但不够显式（读者需要自行连接）
🟢 结论明确回应了绪论的核心问题，形成逻辑闭环
```

### 3. 创新点验证检查

```
检查项：全局状态文档中声明的创新点是否在正文中有实质支撑
🔴 创新点{N}（{描述}）：正文中无对应实验/分析支撑
🟡 创新点{N}有支撑但证据不充分（如无定量对比）
🟢 创新点{N}有清晰的实验/分析支撑
```

### 4. 将发现保存到 context

```
[closure_findings]
{所有闭环检查结果，按 RQ 组织，含 🔴/🟡/🟢 分级}
```

### 5. 进度提示（简短）

说：「闭环检查完成，生成报告...」

### 6. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 每个 RQ 都完成了三点追踪（提出/回答/呼应）
- 引言-结论对称性已检查
- 创新点验证已覆盖
- 结果保存到 context（`closure_findings`）

### ❌ SYSTEM FAILURE:

- 对 RQ 做笼统评估（「RQ 基本被回答了」）而非逐一追踪
- 遗漏了某个 RQ
- 未检查引言-结论对称性

**Master Rule:** 每个 RQ 都是独立的检查单元。闭环不完整，答辩必翻车。
