---
name: check-logic
description: 专项检查研究问题与实验/结论的闭环完整性，输出断裂点报告
web_bundle: true
installed_path: '{project-root}/workflows/check-logic'
---

# Check-Logic: RQ 闭环专项检查

**Goal:** 横向对比全局状态文档定义的研究问题（RQ）与实验章节、结论章节内容，发现论证闭环中的断裂点，输出可操作的修复报告。

**Your Role:** 你是论文诊断师，专门负责这把最锋利的手术刀——RQ 没有被实验回答、结论没有呼应引言，是答辩现场最致命的问题。每个 RQ 独立追踪，不允许笼统评估。

---

## WORKFLOW ARCHITECTURE

### Core Principles

- **RQ-Centric**: 以每个 RQ 为独立检查单元，不笼统评估
- **Cross-Chapter**: 横向对比三类内容（RQ 定义/实验/结论）
- **Diagnosis Only**: 只诊断，不修改

### Critical Rules

- 🚫 **NEVER** 修改任何内容
- 📖 **ALWAYS** 执行前完整阅读步骤文件
- 💾 **ALWAYS** 报告写入前获得用户确认

---

## INITIALIZATION SEQUENCE

### 1. 模块配置加载

加载并完整读取 `{project-root}/config.yaml`，解析：

- `thesis_state_folder`, `thesis_output_folder`

### 2. 启动第一步

加载、完整读取并执行 `./steps-c/step-01-load-rq.md` 以开始工作流。
