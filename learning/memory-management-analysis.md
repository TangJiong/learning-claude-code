# Claude Code Memory 管理机制深度分析

## 一、Memory 体系全景

Claude Code 的记忆体系是一个多层次、多渠道的信息持久化和注入系统，确保 Agent 在单次会话、跨会话、跨项目等不同维度上都能保持上下文连续性。

```
┌──────────────── 持久化层（跨会话） ────────────────┐
│                                                      │
│  📄 CLAUDE.md        ← 项目级编码规范 / 架构说明     │
│  🧠 Auto-Memory      ← 自动记忆（调试经验/命令偏好） │
│  ⚙️ Plugin Settings   ← .claude/plugin-name.local.md │
│                                                      │
└──────────────────────────────────────────────────────┘
                    ▼
┌──────────────── 会话注入层 ───────────────────────────┐
│                                                        │
│  🚀 SessionStart Hook  ← additionalContext 注入       │
│  📦 System Prompt L4    ← 动态上下文拼接              │
│  🔧 PreCompact Hook    ← 压缩前保留关键信息           │
│                                                        │
└────────────────────────────────────────────────────────┘
                    ▼
┌──────────────── 回合内机制 ───────────────────────────┐
│                                                        │
│  📋 System Reminder    ← TODO/Git/Hook 结果注入       │
│  🗜️ Context Compaction ← wU2 压缩器 (≈92% 阈值)      │
│  🔄 Session Resume     ← --resume / --continue        │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 二、CLAUDE.md — 项目级持久记忆

### 2.1 核心定位

CLAUDE.md 是 Claude Code 最基础的持久记忆机制，位于项目根目录或特定子目录中，包含：

- 编码标准和架构说明
- 项目特定的检查清单
- 团队约定和最佳实践
- 构建/测试/部署命令

### 2.2 在系统中的位置

CLAUDE.md 在 System Prompt 的 **Layer 4（动态上下文注入）** 中被加载：

```javascript
// 伪代码
const systemPrompt = `
  ${modelContext}                    // Layer 1
  ${coreSystemPrompt}               // Layer 2
  ${toolDefinitions}                // Layer 3
  ${await loadClaudeMd()}           // Layer 4: CLAUDE.md
  ${await loadMemories()}           // Layer 4: 自动记忆
  ${await runSessionStartHooks()}   // Layer 4: Hook 注入
  ${await loadPluginSkills()}       // Layer 4: 插件技能
`;
```

### 2.3 多处引用

- Agent 创建系统提示词明确要求：**"Consider any project-specific context from CLAUDE.md files"**
- 生成型 Agent 模式要求：**"Follows project conventions (check CLAUDE.md)"**
- code-review 命令查找所有相关 CLAUDE.md 文件用于合规性审查
- 跨 git worktree 共享（v2.1.63+）

---

## 三、Auto-Memory — 自动记忆

### 3.1 功能演进

| 版本 | 功能 |
|------|------|
| **v2.1.59** | 首次引入 — "Claude automatically saves useful context to auto-memory. Manage with `/memory`" |
| **v2.1.63** | 跨 git worktree 共享 — "Project configs & auto memory now shared across git worktrees of the same repository" |
| **v2.1.74** | 自定义存储目录 — "Added `autoMemoryDirectory` setting to configure a custom directory for auto-memory storage" |
| **v2.1.74** | 记忆膨胀检测 — `/context` 命令识别 context-heavy tools、memory bloat 和 capacity warnings |

### 3.2 核心机制

Claude 在会话过程中自动保存有用的上下文信息，包括：

- **调试经验**：成功解决问题的方法和模式
- **命令偏好**：项目特定的构建、测试、部署命令
- **架构理解**：代码库结构和设计决策
- **项目约定**：命名规范、代码风格等

这些记忆在后续会话中自动加入 System Prompt 的 Layer 4，实现跨会话的知识传递。

### 3.3 管理方式

- `/memory` — 管理自动记忆内容
- `/context` — 查看上下文使用情况，包含记忆膨胀检测
- `autoMemoryDirectory` 设置 — 自定义存储位置

---

## 四、上下文压缩（Context Compaction）

### 4.1 触发条件

当上下文使用率达到 **≈92%** 时，压缩器（混淆代号 `wU2`）自动触发：

```typescript
// Agent Loop 伪代码
if (contextUsage() > 0.92) {
  messages = await compress(messages);  // wU2 压缩器
}
```

### 4.2 压缩策略

压缩器的工作方式：**总结旧对话 → 保留最近交换 + 关键决策**

- 保留最新的交互内容
- 保留关键决策和结论
- 总结早期的探索和讨论
- 保留图像以便复用 prompt cache

### 4.3 相关 Hook 事件

| Hook | 时机 | 用途 |
|------|------|------|
| **PreCompact** | 压缩前 | 添加需要在压缩中保留的关键信息 |
| **PostCompact** (v2.1.76) | 压缩后 | 压缩完成后的后续处理 |

### 4.4 已修复的压缩问题

从 CHANGELOG 中收集的关键修复：

| 问题 | 修复 |
|------|------|
| Token 估算过高导致过早压缩 | 修正了 thinking 和 tool_use 块的计数 |
| 自动压缩连续失败后无限重试 | 添加 3 次尝试的断路器 |
| 长时间会话中进度消息幸存于压缩 | 修复内存增长问题 |
| 压缩后丢失 prompt cache | 改进压缩以保留图像 |
| 恢复已压缩会话时产生序言 | 不再产生 recap preamble |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` 被忽略 | 修复压缩期间的输出限制 |
| 后台 agent 完成通知缺少路径 | 修复压缩后的结果恢复 |
| deferred tools 丢失 schema | 修复压缩后参数类型错误 |

---

## 五、SessionStart Hook — 记忆注入的核心渠道

### 5.1 机制说明

SessionStart Hook 在会话开始时执行，是向系统提示词注入额外上下文的主要渠道：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "注入的上下文内容..."
  }
}
```

**特殊能力**：可通过 `$CLAUDE_ENV_FILE` 持久化环境变量：
```bash
echo "export PROJECT_TYPE=nodejs" >> "$CLAUDE_ENV_FILE"
```

### 5.2 与 CLAUDE.md 的关系

来自 `explanatory-output-style` 插件 README 的说明：

> SessionStart Hook 模式大致等同于 CLAUDE.md，但**更灵活**且允许**通过插件分发**。

关键区别：
- SessionStart Hooks **添加到**默认系统提示词
- 子代理（Subagents）**替换**系统提示词
- 涉及软件开发以外的任务，更适合表达为子代理

### 5.3 实际案例：Learning Output Style

通过 SessionStart Hook 注入"学习模式"指令：

```bash
#!/usr/bin/env bash
cat << 'EOF'
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "You are in 'learning' output style mode...
    
## Learning Mode Philosophy
Instead of implementing everything yourself, identify opportunities 
where the user can write 5-10 lines of meaningful code that shapes 
the solution..."
  }
}
EOF
exit 0
```

**核心行为**：
- 在决策点请求用户贡献 5-10 行有意义的代码
- 聚焦：业务逻辑、错误处理策略、算法选择、数据结构决策
- 不请求贡献：样板代码、显而易见的实现、配置代码、简单 CRUD

### 5.4 实际案例：Explanatory Output Style

注入"解释模式"指令，提供教育性洞察：

```bash
#!/usr/bin/env bash
cat << 'EOF'
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "You are in 'explanatory' output style mode...
    
## Insights
Before and after writing code, provide brief educational 
explanations about implementation choices using:
\"`★ Insight ─────────────────────────────────────`
[2-3 key educational points]
`─────────────────────────────────────────────────`\""
  }
}
EOF
exit 0
```

### 5.5 上下文加载示例

`load-context.sh` 示例展示了如何检测项目类型并设置环境：

```bash
#!/bin/bash
cd "$CLAUDE_PROJECT_DIR" || exit 1

if [ -f "package.json" ]; then
  echo "📦 Node.js project detected"
  echo "export PROJECT_TYPE=nodejs" >> "$CLAUDE_ENV_FILE"
  if [ -f "tsconfig.json" ]; then
    echo "export USES_TYPESCRIPT=true" >> "$CLAUDE_ENV_FILE"
  fi
elif [ -f "Cargo.toml" ]; then
  echo "🦀 Rust project detected"
  echo "export PROJECT_TYPE=rust" >> "$CLAUDE_ENV_FILE"
fi
```

---

## 六、System Reminder — 回合间记忆刷新

### 6.1 注入时机

每个工具执行后，Agent Loop 不仅将工具结果加入消息历史，还会**动态注入 System Reminder**。

### 6.2 Reminder 类型

| 类型 | 内容 | 目的 |
|:-----|:-----|:-----|
| **TODO 列表状态** | 当前任务进度 | 防止模型在长对话中遗忘目标 |
| **文件修改通知** | Git 状态变化、新增诊断 | 保持对代码库当前状态的感知 |
| **Hook 结果反馈** | 成功/失败/阻塞 + additionalContext | 将 Hook 信息传递给模型 |
| **Token 用量警告** | 上下文压缩通知、预算限制 | 触发 Compressor |
| **计划模式提醒** | 5 阶段/迭代式 | 约束模型在计划模式下的行为 |

### 6.3 设计意义

System Reminder 是 Claude Code 防止"长对话遗忘"的关键机制。在一个复杂任务中，模型可能经历数十轮工具调用，如果没有持续的上下文刷新，很容易偏离原始目标或忘记中间状态。

---

## 七、会话管理

### 7.1 会话恢复

Claude Code 支持两种会话恢复模式：

- `--resume` — 恢复指定会话，继续之前的对话
- `--continue` — 继续最近的会话

会话数据存储在本地，包含完整的消息历史、工具调用记录和元数据。

### 7.2 性能优化

从 CHANGELOG 中的改进：

| 版本 | 改进 |
|------|------|
| v2.1.77 | `--resume` 大型会话加载速度提升 45%，内存减少 ~100-150MB |
| v2.1.78 | 改进大型会话（>5MB）的恢复，修复子代理历史截断 |
| v2.1.74 | 跳过 skill listing 重复注入，每次恢复节省 ~600 tokens |

---

## 八、插件设置持久化（.local.md 模式）

### 8.1 核心模式

插件设置存储在 `.claude/plugin-name.local.md` 文件中：

```markdown
---
enabled: true
setting1: value1
numeric_setting: 42
---

# Additional Context
可包含任务描述、额外指令、提示词等
```

**关键特性**：
- **位置**：项目根目录的 `.claude/` 下
- **结构**：YAML frontmatter（结构化配置）+ Markdown body（自由内容）
- **生命周期**：用户管理，不应提交到 git（应加入 `.gitignore`）
- **读取方式**：通过 hooks、commands、agents 读取
- **修改后需重启** Claude Code 才能生效

### 8.2 真实案例：multi-agent-swarm

```markdown
---
agent_name: auth-implementation
task_number: 3.5
pr_number: 1234
coordinator_session: team-leader
enabled: true
dependencies: ["Task 3.4"]
---

# Task: Implement Authentication
Build JWT-based authentication for the REST API.
```

**用途**：Stop Hook 中读取配置，向协调者发送通知：
```bash
COORDINATOR=$(echo "$FRONTMATTER" | grep '^coordinator_session:' | sed 's/coordinator_session: *//')
tmux send-keys -t "$COORDINATOR" "Agent $AGENT_NAME completed task" Enter
```

### 8.3 真实案例：ralph-wiggum

```markdown
---
iteration: 1
max_iterations: 10
completion_promise: "All tests passing and build successful"
---

Fix all the linting errors in the project.
Make sure tests pass after each fix.
```

**用途**：Stop Hook 中读取迭代状态，控制循环、更新计数器：
```bash
# 原子更新迭代计数
TEMP_FILE="${RALPH_STATE_FILE}.tmp.$$"
sed "s/^iteration: .*/iteration: $NEXT_ITERATION/" "$RALPH_STATE_FILE" > "$TEMP_FILE"
mv "$TEMP_FILE" "$RALPH_STATE_FILE"
```

### 8.4 共同模式

| 模式 | 说明 |
|------|------|
| **Quick Exit** | `if [[ ! -f "$STATE_FILE" ]]; then exit 0; fi` |
| **Enabled Flag** | `enabled: true/false` 控制启停 |
| **原子更新** | `sed > temp.$$` + `mv` 防止写入中断 |
| **引号处理** | `sed 's/^"\\(.*\\)"$/\\1/'` 兼容 YAML 引号 |
| **Frontmatter 解析** | `sed -n '/^---$/,/^---$/{ /^---$/d; p; }'` |
| **Body 提取** | `awk '/^---$/{i++; next} i>=2'` |

---

## 九、记忆体系设计原则

1. **分层存储** — 不同类型的记忆存储在不同层级（项目级/会话级/回合级）
2. **条件注入** — 记忆通过模板字面量条件拼接，按需加载
3. **自动衰减** — 上下文压缩机制防止记忆无限膨胀
4. **可扩展性** — 通过 Hook 系统，插件可以注入任意上下文
5. **持久化优先** — CLAUDE.md 和 Auto-Memory 确保知识不因会话结束而丢失
6. **人类可控** — 用户可以通过 `/memory`、`.local.md` 等方式管理记忆
7. **安全隔离** — `.local.md` 不提交到 git，插件数据隔离

---

## 十、完整记忆生命周期图

```mermaid
sequenceDiagram
    participant Disk as 持久存储
    participant Init as 初始化
    participant SP as System Prompt
    participant Loop as Agent Loop
    participant Comp as 压缩器

    Disk->>Init: 加载 CLAUDE.md
    Disk->>Init: 加载 Auto-Memory
    Disk->>Init: 加载 Plugin Settings
    Init->>Init: 触发 SessionStart Hook
    Init->>SP: 注入 additionalContext
    SP->>Loop: 组装完成 → 启动循环
    
    loop 每个工具调用回合
        Loop->>Loop: 执行工具
        Loop->>Loop: 注入 System Reminder (TODO/Git/Hook)
        Loop->>Comp: 检查上下文使用率
        alt > 92%
            Loop->>Loop: 触发 PreCompact Hook
            Comp->>Loop: 压缩消息历史
            Loop->>Loop: 触发 PostCompact Hook
        end
    end
    
    Loop->>Disk: Auto-Memory 保存
    Loop->>Loop: 触发 SessionEnd Hook
```
