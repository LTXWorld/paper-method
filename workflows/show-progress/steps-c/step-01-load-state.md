---
name: 'step-01-load-state'
description: '读取全局状态文档，扫描输出目录'
nextStepFile: './step-02-render.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
outputDir: '{thesis_output_folder}'
---

# Step 1: 加载状态数据

## STEP GOAL:

读取全局状态文档与输出目录，收集所有章节的完成状态数据，为进度渲染做准备。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 📖 CRITICAL: Read the complete step file before taking any action
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Step-Specific Rules:

- 🚫 FORBIDDEN: 此步骤不写入任何文件
- 📖 This step auto-proceeds — no user menu required

## MANDATORY SEQUENCE

### 1. 读取全局状态文档

读取 `{stateFile}`，提取：

- `thesis_title`
- 章节大纲（所有章节编号和标题）
- 写作进度表（各章/节状态）
- `outline_confirmed` 字段
- `last_updated` 字段

### 2. 扫描输出目录

扫描 `{outputDir}`，统计实际存在的内容文件：

- `{章}-{节}.md`：已写（原始版本）
- `{章}-{节}-rewritten.md`：已改写
- 文件 frontmatter 中 `polished: true`：已润色

### 3. 构建节级状态映射

对大纲每个小节，确定状态：
- ✅ 已完成（有内容文件且已润色）
- 📝 已写（有内容文件，未润色）
- 🔄 已改写（有 -rewritten 文件）
- ⏳ 待写（大纲有但无内容文件）

### 4. 自动推进

直接加载、完整读取并执行 `{nextStepFile}`。

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 章节大纲和进度表已读取
- 输出目录已扫描，实际文件状态已确认
- 节级状态映射已建立

### ❌ SYSTEM FAILURE:

- 写入了任何文件
- 未扫描输出目录（仅依赖进度表，不够准确）

**Master Rule:** 只读，建映射，推进渲染。
