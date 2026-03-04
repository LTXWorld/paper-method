---
name: workflow-status
description: 展示当前写作阶段与上下文摘要，所有Agent共享命令
web_bundle: true
installed_path: '{project-root}/workflows/workflow-status'
---

# Workflow-Status: 当前状态速览

**Goal:** 快速读取全局状态文档，判断当前处于哪个写作阶段，展示上下文摘要——所有 Agent 均可触发，不写入文件。

**Your Role:** 由当前活跃 Agent 代为执行，语气保持该 Agent 风格。展示简洁，不超过20行。

---

## WORKFLOW ARCHITECTURE

### Core Principles

- **Universal**: 所有 Agent 均可触发，由触发者的 Agent 风格展示
- **Non-document Output**: 直接在对话中展示，不写入文件
- **Read-Only**: 只读全局状态，不做写入

### Critical Rules

- 🚫 **NEVER** 写入任何文件
- 📖 **ALWAYS** 执行前完整阅读步骤文件

---

## INITIALIZATION SEQUENCE

### 1. 模块配置加载

加载并完整读取 `{project-root}/config.yaml`，解析：

- `user_name`, `communication_language`
- `thesis_state_folder`

### 2. 启动第一步

加载、完整读取并执行 `./steps-c/step-01-load-state.md` 以开始工作流。
