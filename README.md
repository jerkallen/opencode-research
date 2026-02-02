# OpenCode Plan 和 Build 模式研究

> 研究时间：2026-02-02
> 研究者：Jedi
> OpenCode 版本：latest

---

## 📋 概述

OpenCode 提供了两种主要的工作模式（Agent）：
- **Plan 模式** - 用于规划和设计
- **Build 模式** - 用于实际构建和开发

---

## 🎯 Plan 模式

### 使用方式
```bash
opencode run --agent plan "你的任务描述"
```

### 核心特性

**权限配置：**
- ✅ 允许提问 (`question: allow`)
- ✅ 允许退出规划 (`plan_exit: allow`)
- ✅ 可以编辑计划文件 (`.opencode/plans/*.md`)
- ✅ 可以访问 plans 目录 (`~/.local/share/opencode/plans/`)
- ❌ 不允许直接编辑代码文件 (`edit: deny`)

**工作流程：**
1. 理解用户需求
2. 分析现有代码（只读）
3. 制定详细的实施计划
4. 将计划保存到 `.opencode/plans/*.md` 文件
5. 退出规划模式

**适用场景：**
- 🤔 需求不明确，需要先分析
- 📝 复杂功能，需要规划步骤
- 🏗️ 架构设计，需要提前思考
- 🔍 代码审查，需要制定改进方案

**示例：**
```bash
# 为一个新功能制定计划
opencode run --agent plan "为 LearnWithDaniel 添加单词本导入功能"

# 代码重构规划
opencode run --agent plan "重构 app.py 的路由结构，使其更模块化"
```

---

## 🔨 Build 模式

### 使用方式
```bash
opencode run --agent build "你的任务描述"
```

### 核心特性

**权限配置：**
- ✅ 允许提问 (`question: allow`)
- ✅ 允许进入规划模式 (`plan_enter: allow`)
- ❌ 不允许退出规划 (`plan_exit: deny`)
- ✅ 可以编辑所有文件 (`edit: allow`)

**工作流程：**
1. 接收任务描述
2. 如果需要，可以先进入 Plan 模式制定计划
3. 读取计划文件（如果存在）
4. 执行实际的代码修改
5. 测试和验证

**适用场景：**
- 💻 明确的开发任务
- 🚀 快速实现功能
- 🔧 代码修改和调试
- ✅ 已经有计划，需要执行

**示例：**
```bash
# 直接构建功能
opencode run --agent build "实现用户登录功能"

# 执行已有的计划
opencode run --agent build "按照 .opencode/plans/feature-x.md 实现功能"
```

---

## 🔄 两种模式的协作

### 典型工作流

```
1. Plan 模式（规划）
   ↓
   分析需求 → 制定计划 → 保存到 .opencode/plans/*.md
   ↓
2. Build 模式（执行）
   ↓
   读取计划 → 编写代码 → 测试验证
```

### 实战示例

**场景：为 LearnWithDaniel 添加单词本导入功能**

```bash
# Step 1: 使用 Plan 模式制定计划
opencode run --agent plan "为 LearnWithDaniel 添加单词本导入功能，支持 CSV 和 TXT 格式"

# Step 2: 查看生成的计划
cat .opencode/plans/word-import.md

# Step 3: 使用 Build 模式执行计划
opencode run --agent build "按照 .opencode/plans/word-import.md 实现单词导入功能"
```

---

## 🆚 两种模式对比

| 特性 | Plan 模式 | Build 模式 |
|------|-----------|------------|
| **主要目的** | 规划和设计 | 实际构建 |
| **代码编辑** | ❌ 仅计划文件 | ✅ 所有文件 |
| **文件读取** | ✅ 只读 | ✅ 读写 |
| **计划退出** | ✅ 允许 | ❌ 不允许 |
| **规划进入** | ❌ 不适用 | ✅ 允许 |
| **适用阶段** | 需求分析、架构设计 | 开发实现、调试 |
| **输出产物** | `.opencode/plans/*.md` | 实际代码 |

---

## 💡 使用建议

### 何时使用 Plan 模式
- ✅ 需求复杂，需要先理清思路
- ✅ 涉及多个模块，需要规划架构
- ✅ 团队协作，需要先对齐方案
- ✅ 代码重构，需要分析影响范围

### 何时使用 Build 模式
- ✅ 小改动，直接实现
- ✅ Bug 修复，快速定位
- ✅ 已有计划，直接执行
- ✅ 原型开发，快速迭代

### 最佳实践
1. **大任务先 Plan 后 Build** - 复杂功能先用 Plan 模式规划
2. **小任务直接 Build** - 简单改动直接用 Build 模式
3. **保留计划文件** - Plan 模式的输出可以作为文档
4. **灵活切换** - Build 模式可以随时调用 Plan 模式重新规划

---

## 🔧 高级技巧

### 1. 查看所有可用 Agent
```bash
opencode agent list
```

### 2. 继续之前的会话
```bash
opencode run --agent plan --continue
opencode run --agent build --continue
```

### 3. 指定特定的会话
```bash
opencode run --agent build --session <session-id>
```

### 4. 自定义模型
```bash
opencode run --agent plan --model openai/gpt-4 "任务描述"
opencode run --agent build --model anthropic/claude-sonnet "任务描述"
```

---

## 📚 其他 Agent

除了 plan 和 build，OpenCode 还提供了其他专用 Agent：

- **compaction** - 代码压缩和优化
- **explore** - 代码探索（subagent）
- **general** - 通用任务（subagent）
- **summary** - 代码总结
- **title** - 生成标题

查看所有 Agent：
```bash
opencode agent list
```

---

## 🎓 总结

**Plan 模式** = 想清楚再动手
**Build 模式** = 动手实现

两种模式可以灵活组合：
- 简单任务：直接 Build
- 复杂任务：先 Plan 后 Build
- 迭代开发：Plan → Build → Plan → Build ...

这种设计让 AI 辅助编程更加可控和高效！

---

## 📖 相关资源

- OpenCode GitHub: https://github.com/opencode-dev/opencode
- OpenCode 文档: `opencode --help`
- Agent 管理: `opencode agent --help`

---

*本文档会持续更新，记录使用过程中的发现和最佳实践。*
