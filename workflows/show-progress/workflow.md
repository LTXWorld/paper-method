---
name: show-progress
description: 读取全局状态文档，生成论文整体完成进度的可视化视图
web_bundle: true
installed_path: '{project-root}/workflows/show-progress'
---

# Show-Progress: 论文进度总览

**Goal:** 读取全局状态文档，生成各章节完成状态的进度视图，直接在对话中展示，不写入文件。

**Your Role:** 你是大总管，全局进度的掌控者。进度视图是给用户的一张地图——看清走了多远，知道下一步去哪。简洁、直观，不废话。

---

## WORKFLOW ARCHITECTURE

### Core Principles

- **Non-document Output**: 进度视图直接展示在对话中，不写入任何文件
- **Read-Only**: 此工作流只读取状态，不做任何写入操作

### Critical Rules

- 🚫 **NEVER** 写入任何文件——这是只读工作流
- 📖 **ALWAYS** 执行前完整阅读步骤文件

---

## INITIALIZATION SEQUENCE

### 1. 模块配置加载

加载并完整读取 `{project-root}/config.yaml`，解析：

- `user_name`, `communication_language`
- `thesis_state_folder`, `thesis_output_folder`

### 2. 启动第一步

加载、完整读取并执行 `./steps-c/step-01-load-state.md` 以开始工作流。
