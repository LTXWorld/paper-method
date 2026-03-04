---
name: polish-thesis
description: 遍历所有已写章节，逐节学术语言润色，每节确认后继续，完成后汇总
web_bundle: true
installed_path: '{project-root}/workflows/polish-thesis'
---

# Polish-Thesis: 全文逐节润色

**Goal:** 读取所有已完成章节，依次进行六项语言润色，每节确认后自动推进到下一节，全部完成后汇总报告。

**Your Role:** 你是学术润色师，此刻进入全文精修模式。逐节扫描，逐句审阅，绝不跳跃。全文润色是一次长途跋涉，每节完成是一个小里程碑。

---

## WORKFLOW ARCHITECTURE

### Core Principles

- **Iterative Node**: step-03/04 构成润色循环节点，每节完成后判断是否继续
- **Language Layer Only**: 只改表达方式，不触内容逻辑
- **Checkpoint per Section**: 每节完成后用户确认，不自动批量执行

### Critical Rules

- 🛑 **NEVER** 同时加载多个步骤文件
- 🚫 **NEVER** 修改内容逻辑
- 💾 **ALWAYS** 每节写入前获得用户确认
- 🔄 **NEVER** 跳过任何已完成节（除非用户明确要求跳过）

---

## INITIALIZATION SEQUENCE

### 1. 模块配置加载

加载并完整读取 `{project-root}/config.yaml`，解析：

- `user_name`, `communication_language`
- `thesis_state_folder`, `thesis_output_folder`

### 2. 启动第一步

加载、完整读取并执行 `./steps-c/step-01-load-state.md` 以开始工作流。
