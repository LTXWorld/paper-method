---
name: 'step-04-cross-check'
description: '对比RQ与实验/结论的对应关系，识别断裂点'
nextStepFile: './step-05-report.md'
---

# Step 4: 交叉检查

## STEP GOAL:

对每个 RQ 执行三向交叉检查：RQ 定义 ↔ 实验内容 ↔ 结论陈述。找出论证链中的断裂点——这是「外置大脑」能力最典型的体现。

## MANDATORY EXECUTION RULES (READ FIRST):

- 📖 CRITICAL: Read the complete step file before taking any action
- 🚫 FORBIDDEN: 不写入任何文件，不修改内容
- 📖 This step auto-proceeds — no user menu required
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

## CONTEXT BOUNDARIES:

- 来自 step-01：RQ 检查矩阵
- 来自 step-02：实验章节内容（或标记为不可用）
- 来自 step-03：结论章节内容（或标记为不可用）
- 此步骤产出：`cross_check_findings`（保存到 context，供 step-05 使用）

## MANDATORY SEQUENCE

### 1. 逐 RQ 三向交叉检查

对每个 RQ 执行：

**RQ → 实验对应检查：**

```
检查：实验章节中是否有专门针对此 RQ 的实验设计和结果
🔴 断裂：实验章节未涉及此 RQ（完全缺失）
🔴 断裂：有实验但与 RQ 的关联不显式（读者无法判断此实验回答了哪个 RQ）
🟡 薄弱：实验设计回答了 RQ，但结果解读与 RQ 的对应不直接
🟢 完整：实验设计和结果都显式对应 RQ，有明确的「本实验验证了 RQ{N}」
```

**RQ → 结论对应检查：**

```
检查：结论章节是否明确给出了此 RQ 的答案
🔴 断裂：结论章节未提及此 RQ（或措辞与 RQ 差异过大，无法识别对应）
🟡 薄弱：结论有相关内容但未给出明确答案（「我们发现...」而非「RQ{N}的答案是...」）
🟢 完整：结论明确回答了 RQ{N}，与实验结果形成呼应
```

**实验 → 结论一致性检查：**

```
检查：结论中引用的实验结果是否与实验章节数据一致
🔴 矛盾：结论中的数字/结论与实验章节不一致
🟡 笼统：结论引用实验结果时过于笼统（无具体数字/指标）
🟢 一致：结论的实验结果引用与实验章节数据完全对应
```

### 2. 整体闭环完整性评估

```
整体评估：
RQ覆盖率：{N}/{总RQ数} 个 RQ 形成完整闭环
最严重断裂：{最需要修复的断裂点，一句话}
关键风险：{答辩时最可能被追问的问题，一句话}
```

### 3. 保存到 context

```
[cross_check_findings]
{每个 RQ 的三向检查结果，含 🔴/🟡/🟢 分级和具体位置}
[整体评估]
```

### 4. 自动推进

推进到 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 每个 RQ 完成三向检查（→实验/→结论/实验→结论一致性）
- 每条发现有具体位置（章节/段落）
- 整体评估已生成

### ❌ SYSTEM FAILURE:

- 对 RQ 做笼统评估（「基本上有回答」）
- 遗漏了某个 RQ 的检查
- 提前向用户输出中间结果

**Master Rule:** 三向交叉，逐 RQ 追踪，静默记录，推进报告。
