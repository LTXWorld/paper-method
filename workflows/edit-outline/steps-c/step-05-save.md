---
name: 'step-05-save'
description: '将更新后大纲写回全局状态文档，大纲规划师收尾'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 5: 写回保存

## STEP GOAL:

将最终确认的更新后大纲写回全局状态文档的「章节结构」section，更新确认时间戳，完成本次局部修改。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，此刻是归档阶段——精确替换章节结构，不动其他 section
- ✅ 只替换「章节结构」section，其余内容（叙事主线、术语表、写作进度）一字不动
- ✅ 明确告知用户已写入，并给出下一步引导

### Step-Specific Rules:

- 🎯 替换「章节结构」section → 更新 frontmatter → 收尾
- 🚫 FORBIDDEN: 修改「章节结构」以外的任何 section
- 💬 告知写入完成，引导用户继续写作

## EXECUTION PROTOCOLS:

- 🎯 替换章节结构 → 更新 frontmatter → 大纲规划师收尾

## CONTEXT BOUNDARIES:

- 来自 step-04：最终确认的更新后大纲（在 context 中）
- 修改范围：仅 `{stateFile}` 的「章节结构」section

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 替换章节结构 Section

更新 `{stateFile}` 的「章节结构」section，用最终确认大纲替换原有内容：

```markdown
## 章节结构

> ✅ 大纲已更新（{today's date}）

{完整更新后大纲，含章节编号、标题和二级标题}
```

（注：只替换此 section，其余 section 保持不变）

### 2. 更新全局状态文档 frontmatter

在 `{stateFile}` frontmatter 中更新：

- `outline_last_edited: '{today's date}'`
- 追加 `stepsCompleted`：「edit-outline/{today's date}」

### 3. 大纲规划师收尾

说：

「**大纲已更新写入。**

{变动摘要，一句话，如「第3章标题已调整，新增3.3节占位」}

大纲结构仍然成立。继续扩写请运行 `/tp-write-section`，告诉内容撰写师你想写哪一节。」

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 「章节结构」section 已替换为更新后大纲
- 其余 section 未受影响
- frontmatter 已更新（outline_last_edited + stepsCompleted）
- 用户清楚知道下一步操作

### ❌ SYSTEM FAILURE:

- 修改了「章节结构」以外的 section
- 未更新 frontmatter 时间戳
- 未告知用户写入完成和下一步

**Master Rule:** 精确替换 → 更新时间戳 → 引导下一步。局部修改以局部写入结束。
