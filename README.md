# Thesis-Pilot

**为计算机方向研究生打造的中文毕业论文 AI 写作框架**

通过多 Agent 协作与全局上下文管理，让论文写作从碎片化走向完整叙事。

---

## 概览

Thesis-Pilot 由 5 个专职 AI Agent 和 12 个工作流组成，覆盖从选题确认到最终润色的完整写作流程。无需安装额外框架，clone 即可使用。

**核心设计原则**：
- 全局状态跨会话持久化，不丢失上下文
- 每个工作流职责单一，可独立调用
- 支持任意节点中断与恢复（P 暂停机制）
- 中文写作优先，针对翻译腔/AI 味专项优化

---

## 快速开始

### 前置条件

- [Claude Code](https://claude.ai/code)（需要可以读写本地文件的 AI 编辑器）

### 第一步：配置

编辑 `config.yaml`，修改你的名字和偏好：

```yaml
user_name: YourName          # 改为你的名字
communication_language: Chinese
default_thesis_type: engineering  # engineering / theoretical
```

### 第二步：启动 Agent

在 Claude Code 中，将 `agents/router-agent.md` 拖入上下文（或通过 @ 引用），然后输入：

```
/tp-start
```

系统会引导你输入论文题目、研究问题、方法论等核心信息，生成全局状态文档。

### 典型写作流程

```
/tp-start              # 1. 初始化论文
/tp-create-outline     # 2. 生成章节大纲
/tp-write-section 2.1  # 3. 逐节撰写内容
/tp-review-thesis      # 4. 全文结构诊断
/tp-polish-thesis      # 5. 批量学术润色
/tp-check-logic        # 6. 逻辑一致性检验
```

---

## Agent 一览

| Agent | 文件 | 职责 |
|-------|------|------|
| 大总管 | `agents/router-agent.md` | 任务路由、进度管理、会话入口 |
| 大纲规划师 | `agents/outline-agent.md` | 章节结构规划与调整 |
| 内容撰写师 | `agents/expand-agent.md` | 节内容生成与改写 |
| 论文诊断师 | `agents/review-agent.md` | 结构审查、逻辑检验 |
| 学术润色师 | `agents/polish-agent.md` | 语言风格与学术规范优化 |

---

## 工作流命令速查

### 初始化与规划

| 命令 | 工作流 | Agent | 说明 |
|------|--------|-------|------|
| `/tp-start` | thesis-init | 大总管 | 初始化论文，生成全局状态文档 |
| `/tp-create-outline` | create-outline | 大纲规划师 | 根据论文类型生成完整章节大纲 |
| `/tp-edit-outline` | edit-outline | 大纲规划师 | 修改已有大纲，含已完成节警告保护 |

### 内容撰写

| 命令 | 工作流 | Agent | 说明 |
|------|--------|-------|------|
| `/tp-write-section [x.x]` | write-section | 内容撰写师 | 撰写指定章节，含叙事主线注入与图片建议 |
| `/tp-rewrite-section` | rewrite-section | 内容撰写师 | 改写/扩写/规范化已有节内容，支持 web 检索 |

### 审查与诊断

| 命令 | 工作流 | Agent | 说明 |
|------|--------|-------|------|
| `/tp-review-thesis` | review-thesis | 论文诊断师 | 全文结构/连贯性/收尾诊断，输出分级报告 |
| `/tp-review-section [x.x]` | review-section | 论文诊断师 | 单节九项专项检查（结构/逻辑/内容各3项） |
| `/tp-check-logic` | check-logic | 论文诊断师 | 三向交叉检验：RQ ↔ 实验 ↔ 结论一致性 |

### 润色优化

| 命令 | 工作流 | Agent | 说明 |
|------|--------|-------|------|
| `/tp-polish-section [x.x]` | polish-section | 学术润色师 | 单节润色，六项清单（翻译腔/AI味/术语等） |
| `/tp-polish-thesis` | polish-thesis | 学术润色师 | 全文批量润色，支持中途暂停 |

### 进度与状态

| 命令 | 工作流 | Agent | 说明 |
|------|--------|-------|------|
| `/tp-show-progress` | show-progress | 大总管 | 可视化写作进度（✅📝🔄⏳⬜ + 百分比） |
| `/tp-status` | workflow-status | 全部共享 | 当前工作流执行状态（≤20行，轻量查询） |

---

## 项目结构

```
thesis-pilot/
├── agents/                    # 5 个专职 AI Agent
│   ├── router-agent.md        # 大总管（入口 Agent）
│   ├── outline-agent.md       # 大纲规划师
│   ├── expand-agent.md        # 内容撰写师
│   ├── review-agent.md        # 论文诊断师
│   └── polish-agent.md        # 学术润色师
├── workflows/                 # 12 个工作流
│   ├── thesis-init/
│   ├── create-outline/
│   ├── write-section/
│   ├── edit-outline/
│   ├── rewrite-section/
│   ├── review-thesis/
│   ├── review-section/
│   ├── polish-section/
│   ├── show-progress/
│   ├── check-logic/
│   ├── polish-thesis/
│   └── workflow-status/
├── memory/                    # 大总管跨会话记忆
│   └── router-agent-sidecar/
├── output/                    # 论文输出（.gitignore 已排除）
│   ├── thesis-state/          # 全局状态文档
│   └── thesis-artifacts/      # 各章节内容与报告
└── config.yaml                # 用户配置
```

---

## 配置说明

配置文件：`config.yaml`

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `user_name` | YourName | 用户名，用于 Agent 称呼 |
| `communication_language` | Chinese | 与 Agent 的对话语言 |
| `document_output_language` | Chinese | 输出文档语言 |
| `thesis_output_folder` | `output/thesis-artifacts` | 论文内容输出目录 |
| `thesis_state_folder` | `output/thesis-state` | 全局状态文档目录 |
| `default_thesis_type` | engineering | 论文类型（`engineering` / `theoretical`） |

---

## 工作流交互模式说明

每个工作流步骤有三种交互模式：

- **Auto**：自动执行，无需确认，适用于加载/读取类步骤
- **A/P/C**：执行后弹出菜单
  - `A` — 接受并继续
  - `P` — 暂停，保存当前状态，稍后继续
  - `C` — 提出修改意见，当前步骤重新执行
- **仅 C**：轻量确认，只能接受或修改

---

## 论文类型与大纲模板

`/tp-create-outline` 内置两套模板（位于 `workflows/create-outline/data/`）：

**工程型**（适合系统设计与实现类论文）：
第1章 绪论 → 第2章 相关工作 → 第3章 系统设计 → 第4章 系统实现 → 第5章 实验与评估 → 第6章 总结与展望

**理论型**（适合算法/模型/方法研究类论文）：
第1章 绪论 → 第2章 相关工作 → 第3章 问题建模 → 第4章 方法提出 → 第5章 理论分析 → 第6章 实验验证 → 第7章 总结与展望
