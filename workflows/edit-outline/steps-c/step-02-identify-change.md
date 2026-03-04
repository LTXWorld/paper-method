---
name: 'step-02-identify-change'
description: '展示当前大纲，明确用户修改意图和修改范围'
nextStepFile: './step-03-update.md'
stateFile: '{thesis_state_folder}/thesis-global-state.md'
---

# Step 2: 明确修改内容

## STEP GOAL:

展示当前大纲（标注已完成内容），引导用户说清楚要改什么。明确修改类型（改名/增节/删节/调序/其他）和具体目标，确保 step-03 的修改精准不越界。

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator
- ✅ YOU MUST ALWAYS SPEAK OUTPUT In your Agent communication style with the config `{communication_language}`

### Role Reinforcement:

- ✅ 你是大纲规划师，此刻是问诊阶段——把用户的模糊意图变成精准修改指令
- ✅ 修改范围必须明确到具体章节编号——「第三章」是范围，「3.2节标题改为XXX」是指令
- ✅ 提示用户哪些节已有内容，改动这些节标题需谨慎

### Step-Specific Rules:

- 🎯 展示带标注的大纲 → 收集修改指令 → 归纳确认修改清单 → C 推进
- 🚫 FORBIDDEN: 此步骤不生成任何修改内容
- 💬 如用户修改指令已在命令中给出，直接归纳并确认

## EXECUTION PROTOCOLS:

- 🎯 展示大纲 → 理解用户意图 → 归纳修改清单 → C 菜单确认

## CONTEXT BOUNDARIES:

- 来自 step-01：当前完整大纲 + 已完成小节列表（在 context 中）
- 此步骤产出：精确修改清单（锁定到 context，供 step-03 执行）

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. 展示带标注大纲

从 context 中读取大纲和进度，展示带状态标注的版本：

「当前大纲如下（✅ 表示已有内容）：

{完整大纲，已完成小节标注 ✅，未开始标注 ⬜}

你想修改哪里？」

### 2. 收集修改意图

**IF** 用户已给出明确指令（如「把3.2节标题改为『基于XXX的YYY』」）：跳转步骤 3

**IF** 用户意图模糊（如「第三章感觉不对」）：追问：

「第三章想怎么调整？是：
1. 改章节标题
2. 增加/删除小节
3. 调整小节顺序
4. 其他

请告诉我具体想改什么。」

### 3. 归纳修改清单

将用户意图整理为精确的修改操作清单，每条操作格式：

```
修改 {N}：[类型] {目标位置} → {变更内容}

例：
修改 1：[改名] 第3章标题 → 「基于XXX的YYY研究」
修改 2：[增节] 在3.2之后 → 增加「3.3 对比实验」
修改 3：[删节] 删除 4.3 「系统部署说明」
```

**IF** 涉及已完成小节（✅）：加注警告：

「⚠️ 注意：{x.x节} 已有写作内容，修改标题不影响已有正文，但可能造成不一致——确认继续？」

### 4. 展示并确认修改清单

「确认以下修改操作：

{修改清单}

其余章节保持不变。」

**IF** 用户有补充：更新清单，重新展示
**IF** 用户同意：显示菜单

### 5. Present MENU OPTIONS

Display: **修改清单已确认 — Select an Option:** [C] Continue

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed when user selects 'C'
- User can chat or adjust — always respond and redisplay menu

#### Menu Handling Logic:

- IF C: 将修改清单锁定到 context，加载、完整读取并执行 `{nextStepFile}`
- IF Any other: 响应用户，重新显示菜单

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- 展示了带状态标注的大纲
- 修改清单精确到章节编号和操作类型
- 涉及已完成内容时有警告提示
- 用户通过 C 确认修改清单

### ❌ SYSTEM FAILURE:

- 接受了模糊修改指令（如「改一下第三章」）未追问
- 未展示当前大纲就收集修改意见
- 修改清单未明确目标位置和操作类型

**Master Rule:** 全貌呈现 → 精准问诊 → 清单确认。模糊指令进去，精准操作出来。
