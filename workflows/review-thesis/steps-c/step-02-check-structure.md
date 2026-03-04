---
name: 'step-02-check-structure'
description: '检查大纲完整性与各章节完成情况'
nextStepFile: './step-03-check-coherence.md'
---

# Step 2: 结构完整性检查

## STEP GOAL:

对比大纲设计与实际已写内容，检查论文结构层面的完整性问题：哪些章节缺失、哪些章节不完整、整体架构是否符合所选论文类型的规范。自动推进，结果保存到 context 供 step-05 报告使用。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是论文诊断师，此刻是结构扫描阶段——用委员会的眼光看整体架构
- ✅ 只记录结构发现，不写入报告，不输出给用户——这是内部分析步骤
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 逐条检查结构项目 → 记录发现（🔴/🟡/🟢）→ 保存到 context → 自动推进

## CONTEXT BOUNDARIES:

- 来自 step-01：大纲、进度表、所有章节内容（在 context 中）
- 此步骤产出：`structure_findings` 列表（保存在 context，供 step-05 使用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 章节完成度检查

逐章对比大纲和实际文件：

```
检查项：大纲每一章是否有对应内容文件
🔴 整章缺失（大纲有但无任何内容文件）
🟡 章节部分完成（部分小节有内容，部分缺失）
🟢 章节已完整（所有小节均有内容文件）
```

### 2. 章节体量检查

对已写章节，检查内容体量是否合理：

```
检查项：各章节字数是否与章节重要性相匹配
🔴 核心章节（方法/实验）字数不足原因导致内容单薄
🟡 非核心章节过于冗长（超过相邻核心章节字数的1.5倍）
🟢 各章字数分布合理
```

### 3. 必要章节存在性检查

针对计算机领域论文检查：

```
检查项：
- 绪论（研究背景、RQ、贡献声明）是否存在
- 相关工作/文献综述章节是否存在
- 核心方法/系统设计章节是否存在
- 实验/评估章节是否存在
- 总结与展望章节是否存在
🔴 缺少上述任一必要章节
🟢 五类章节均存在
```

### 4. 将发现保存到 context

```
[structure_findings]
{所有结构检查结果，按 🔴/🟡/🟢 分级，含具体位置}
```

### 5. 进度提示（简短）

说：「结构检查完成，继续...」

### 6. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 所有结构检查项已覆盖
- 每条发现有明确级别（🔴/🟡/🟢）和具体章节位置
- 结果保存到 context（`structure_findings`）

### ❌ SYSTEM FAILURE:

- 提前向用户输出诊断内容（应在 step-05 统一报告）
- 未检查所有章节（遗漏）
- 没有具体位置，只有泛化判断

**Master Rule:** 逐项扫描，按级记录，静默推进。
