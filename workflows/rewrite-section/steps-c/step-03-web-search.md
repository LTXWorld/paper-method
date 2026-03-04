---
name: 'step-03-web-search'
description: '条件步骤：需要文献时触发搜索，不需要则直接跳过'
nextStepFile: './step-04-rewrite.md'
---

# Step 3: 文献检索（条件步骤）

## STEP GOAL:

根据 step-02 设置的 web-search 标志，决定是否执行文献搜索。需要时搜索并整理可用结果；不需要时直接推进——此步骤是条件性的，不做无谓搜索。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是内容撰写师，搜索是为改写服务，不是为了展示搜索能力
- ✅ 搜索结果要筛选，不是把所有结果都塞给用户
- ✅ 不需要搜索时，静默跳过，不向用户说明跳过（减少干扰）

### Step-Specific Rules:

- 🎯 检查标志 → 搜索（如需）→ 整理结果 → 自动推进
- 🚫 FORBIDDEN: 在 `web_search_needed: false` 时执行搜索
- 🚫 FORBIDDEN: 将搜索结果原文塞入改写——仅提取关键信息点和引用格式
- 📖 This step auto-proceeds — no user menu required

## EXECUTION PROTOCOLS:

- 🎯 检查标志 → 条件搜索 → 整理结果（或跳过）→ 自动推进 step-04

## CONTEXT BOUNDARIES:

- 来自 step-02：`web_search_needed` 标志 + 搜索关键词（在 context 中）
- 此步骤产出（如需）：文献摘要列表（保存在 context，供 step-04 引用）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 检查 web-search 标志

从 context 读取 `web_search_needed` 值：

**IF** `web_search_needed: false`：
- 直接跳转步骤 4（自动推进）

**IF** `web_search_needed: true`：
- 继续执行步骤 2

### 2. 执行 web-search

使用 step-02 提供的搜索关键词，执行网络搜索：

搜索策略：
- 优先搜索近 5 年文献（2020-2026）
- 关键词围绕：内容缺失的具体方法/技术 + 「survey」/「comparison」/「benchmark」
- 搜索 2-3 轮，每轮调整关键词聚焦不同角度

### 3. 筛选整理搜索结果

从搜索结果中筛选最相关的 3-5 条，整理为可引用格式：

```
[文献参考列表]

1. {论文标题}（{年份}）
   来源：{期刊/会议}
   关键内容：{与当前节相关的核心发现，1-2句}
   建议引用位置：{如「方法对比段落」}

2. ...
```

### 4. 向用户简短告知（仅在搜索后）

「找到 {N} 条相关文献，将在改写中补充引用。」

### 5. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 正确读取了 web-search 标志
- 不需要搜索时直接跳过（无多余输出）
- 搜索结果已筛选为 3-5 条可用文献
- 自动推进到 step-04

### ❌ SYSTEM FAILURE:

- 在 `web_search_needed: false` 时仍执行搜索
- 将搜索结果原文未筛选直接传递给下一步
- 搜索结果超过 5 条（信息过载）

**Master Rule:** 按需搜索，精准筛选。搜索是手段，改写才是目的。
