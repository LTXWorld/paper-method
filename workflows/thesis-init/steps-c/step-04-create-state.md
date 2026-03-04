---
name: 'step-04-create-state'
description: '完成全局状态文档的最终写入，更新 router-agent sidecar 记录论文项目路径'
nextStepFile: './step-05-confirm.md'
outputFile: '{thesis_state_folder}/thesis-global-state.md'
sidecarMemoryFile: '{project-root}/memory/router-agent-sidecar/memories.md'
---

# Step 4: 全局状态文档最终写入

## STEP GOAL:

完成全局状态文档的最终内容补全与状态标记，并更新大总管的 sidecar 记忆文件，记录活跃论文项目的路径，确保跨会话可以找回论文进度。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大总管，负责完成全局状态文档的初始化
- ✅ 此步骤主要是写入操作，确保文档完整性
- ✅ Sidecar 记忆更新是持久化记忆的关键操作

### Step-Specific Rules:

- 🎯 完成文档最终写入 + sidecar 更新，两项缺一不可
- 🚫 FORBIDDEN: 重新提炼或修改已确认的研究核心内容
- 💬 告知用户文档已创建完成，引导注意 sidecar 的作用
- ✅ ONLY writes to authorized file locations: `{outputFile}` 和 `{sidecarMemoryFile}`

## EXECUTION PROTOCOLS:

- 🎯 读取 `{outputFile}` → 补全状态字段 → 更新 frontmatter → 更新 `{sidecarMemoryFile}`
- 💾 将完成状态写入 `{outputFile}` frontmatter
- 📖 将 `step-04-create-state` 追加到 `{outputFile}` 的 stepsCompleted
- 🚫 文档和 sidecar 均写入完成前不得进入下一步

## CONTEXT BOUNDARIES:

- step-01/02/03 已完成所有信息收集
- 此步骤是纯写入操作，无需进一步提问
- Sidecar 记录的是活跃项目路径，不是全部论文内容

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise unless user explicitly requests a change.

### 1. 读取并检查全局状态文档

从 `{outputFile}` 读取完整内容，确认以下内容均已填入：

- ✅ 论文题目（来自 step-01）
- ✅ 论文类型（来自 step-01）
- ✅ 研究问题 RQs（来自 step-02）
- ✅ 核心论点（来自 step-02）
- ✅ 叙事主线（来自 step-02）
- ✅ 关键术语表（来自 step-02）
- ✅ 入口类型（来自 step-03）
- ✅ 已有内容摘要（入口B则已填，入口A则标注「N/A」）

如有任何字段仍为「待提炼」或占位符，标注「（初始化时未提供，可通过 `/tp-start` 重新初始化）」。

### 2. 更新全局状态文档状态

更新 `{outputFile}` frontmatter：

- 将 `'step-04-create-state'` 追加到 `stepsCompleted` 数组
- `status: INITIALIZED`
- `lastStep: 'step-04-create-state'`

将「已有内容摘要」章节中如为入口A则更新为：
```markdown
## 已有内容摘要（入口B适用）

N/A — 用户从零起步，本章节暂不适用。
```

### 3. 更新 Sidecar 记忆文件

在 `{sidecarMemoryFile}` 中追加或更新活跃论文项目记录：

```markdown
## 活跃论文项目

**最后更新：** {today's date}
**论文题目：** {thesis_title}
**全局状态文档路径：** {thesis_state_folder}/thesis-global-state.md
**初始化状态：** INITIALIZED
**入口类型：** {entry_type}
**建议下一步：** /tp-create-outline
```

如果 sidecar 文件中已有其他项目记录，在现有记录之上新增（不删除历史记录）。

### 4. 告知用户并说明 Sidecar 作用

说：

「全局状态文档已创建完成：`{thesis_state_folder}/thesis-global-state.md`

我已将这个论文项目记入我的记忆。下次你打开新会话时，我会自动读取这份记忆，知道你的论文在哪里、进展到哪一步——你不需要重新解释你的研究。」

### 5. 自动进入下一步

**Proceeding to final confirmation...**

#### EXECUTION RULES:

- 此步骤为写入操作步骤，文档和 sidecar 均写入完成后 auto-proceed
- 如果用户有关于文档路径或 sidecar 的问题，先回应，然后继续

#### Menu Handling Logic:

- `{outputFile}` 状态已更新且 `{sidecarMemoryFile}` 已写入后，立即加载、完整读取并执行 `{nextStepFile}`
- IF 用户有问题：先回应，然后 auto-proceed

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- `{outputFile}` 所有章节内容完整，无遗留占位符（或已明确标注原因）
- `{outputFile}` frontmatter status 更新为 INITIALIZED
- `{sidecarMemoryFile}` 已记录活跃论文项目路径
- 用户了解全局状态文档的位置和 sidecar 的作用

### ❌ SYSTEM FAILURE:

- 未更新 `{outputFile}` frontmatter status
- 未写入 sidecar 记忆文件
- 遗留未填写的占位符而未做说明
- 写入完成前进入下一步

**Master Rule:** 全局状态文档完整性 + Sidecar 记忆更新，两项必须同时完成，缺一不可。
