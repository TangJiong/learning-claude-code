# Claude Code 任务处理时序全景分析

## 一、High Level 概览：一个任务的完整生命周期

Claude Code 的核心是一个**单线程 Agent 循环**（混淆代号 `nO`），设计哲学极其简洁。一个任务从发起到完成，经历以下 5 个主要阶段：

```mermaid
flowchart TD
    A["🟢 用户输入<br/>自然语言 / 斜杠命令"] --> B["📦 System Prompt 动态组装<br/>110+ 个片段条件拼接"]
    B --> C["🧠 Claude API 评估 & 决策<br/>生成文本 和/或 工具调用"]
    C --> D{有工具调用?}
    D -->|YES| E["🔧 工具执行<br/>PreToolUse → 沙盒执行 → PostToolUse"]
    E --> F["📋 结果反馈<br/>工具结果 + System Reminder 注入<br/>+ 上下文压缩检查(≈92%)"]
    F --> C
    D -->|NO| G["✅ 返回最终文本<br/>Stop Hook → 输出给用户"]

    style A fill:#10b981,color:#fff
    style B fill:#f97316,color:#fff
    style C fill:#3b82f6,color:#fff
    style E fill:#8b5cf6,color:#fff
    style F fill:#06b6d4,color:#fff
    style G fill:#10b981,color:#fff
```

**核心公式**：`while(tool_call) → execute tool → feed results → repeat` — 当模型返回纯文本（无工具调用）时，循环自然终止。

---

## 二、层层深入：各阶段关键模块

### 阶段 1：启动与初始化

用户通过 CLI 运行 `claude` 命令，系统开始初始化流程：

| 步骤 | 关键模块/函数 | 说明 |
|------|-------------|------|
| 命令行解析 | CLI Entry（`bin/claude`） | 解析 `--resume`, `--model`, `--plugin-dir` 等参数 |
| 环境收集 | `getEnvironmentDetails()` | 收集 CWD、OS、Git 状态、日期、模型版本 |
| 会话恢复 | Session Manager | 处理 `--resume` / `--continue` 的会话加载 |
| 插件加载 | Plugin Manager | 从 `.claude/settings.json` 和 marketplace 加载插件 |
| Hook 触发 | **`SessionStart`** Hook | 会话开始时触发，可注入 `additionalContext` |

`SessionStart` Hook 的实际案例——`explanatory-output-style` 插件通过它注入教学模式指令：

```bash
#!/usr/bin/env bash
# Output the explanatory mode instructions as additionalContext
cat << 'EOF'
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "You are in 'explanatory' output style mode..."
  }
}
EOF
exit 0
```

---

### 阶段 2：System Prompt 动态组装

这是 Claude Code 最核心的设计之一。System Prompt 不是静态文本，而是**由 110+ 个片段通过 JS 模板字面量动态条件拼接**：

```
┌─ Layer 1: Model Context ───────────────────────┐
│  模型 ID、CWD、OS、日期、Git 状态、版本号      │
└────────────────────────────────────────────────┘
         ▼
┌─ Layer 2: 核心 System Prompt ──────────────────┐
│  身份定义 → "You are an interactive CLI tool"   │
│  任务执行原则 → 搜索→实现→验证→Lint            │
│  工具使用策略 → 偏好 Write/Edit/Glob            │
│  输出效率 → 极度简洁，少于4行                   │
│  安全约束 → 不引入注入/XSS                      │
└────────────────────────────────────────────────┘
         ▼
┌─ Layer 3: 工具定义 (条件插入) ─────────────────┐
│  18+ 内置工具的 JSON Schema                     │
│  ${AvailableTools.has('TodoWrite') ? ... : ''}  │
│  ${AvailableTools.has('Task') ? ... : ''}       │
│  MCP 外部工具定义                                │
└────────────────────────────────────────────────┘
         ▼
┌─ Layer 4: 动态上下文注入 ──────────────────────┐
│  CLAUDE.md (项目级规范)                          │
│  自动记忆 (跨会话)                               │
│  SessionStart Hook 的 additionalContext          │
│  Plugin Skills/Agents 定义                       │
│  用户权限规则                                    │
└────────────────────────────────────────────────┘
         ▼
┌─ Layer 5: 用户消息 + 对话历史 ─────────────────┐
│  用户自然语言指令 / 斜杠命令                     │
│  历史对话上下文（如果是持续会话）                 │
└────────────────────────────────────────────────┘
```

**关键洞察**：条件组装意味着不同场景下 Claude 收到的 prompt 可能完全不同——取决于可用工具集、已装插件、项目配置。

---

### 阶段 3：Agent Loop 主循环（核心调度）

这是架构的心脏，由几个关键内部模块协同工作：

| 模块（混淆代号） | 职责 | 说明 |
|:----------------|:-----|:-----|
| **`nO`** — Master Agent Loop | 主循环调度 | `while(tool_call) → execute → feed → repeat` |
| **`h2A`** — Async Dual-buffer Queue | 异步消息队列 | 暂停/恢复支持，允许用户中途插入指令（实时转向） |
| **`wU2`** — Compressor | 上下文压缩 | 当上下文使用≈92%时自动触发，总结旧对话保留关键决策 |
| **StreamGen** | 流式输出管理 | 管理响应的逐行流式生成 |
| **ToolEngine & Scheduler** | 工具编排调度 | 编排工具调用、对模型查询排队 |

**主循环的伪代码逻辑**：

```typescript
// Master Agent Loop (nO) 简化伪代码
async function agentLoop(messages: Message[]) {
  while (true) {
    // 1. 调用 Claude API
    const response = await claude.messages.create({
      system: assembleSystemPrompt(),  // 动态组装
      messages: messages,
      tools: getAvailableTools(),
    });
    
    // 2. 处理响应中的文本内容
    for (const block of response.content) {
      if (block.type === 'text') {
        streamToUser(block.text);
      }
    }
    
    // 3. 检查是否有工具调用
    const toolCalls = response.content.filter(b => b.type === 'tool_use');
    if (toolCalls.length === 0) {
      // 无工具调用 → 运行 Stop Hook → 循环终止
      await runHook('Stop');
      break;
    }
    
    // 4. 执行每个工具调用
    for (const call of toolCalls) {
      await runHook('PreToolUse', call);       // 前置钩子
      const result = await executeTool(call);   // 沙盒执行
      await runHook('PostToolUse', call, result); // 后置钩子
      messages.push(toolResult(call.id, result));
    }
    
    // 5. 注入 System Reminder
    injectSystemReminders(messages);  // TODO状态、Git变更、诊断
    
    // 6. 上下文压缩检查
    if (contextUsage() > 0.92) {
      messages = await compress(messages);  // wU2 压缩器
    }
  }
}
```

---

### 阶段 4：工具执行层

工具遵循统一接口：**JSON 调用 → 沙盒执行 → 返回纯文本**

```
┌──────────── 工具分类 ────────────┐
│                                   │
│  📖 读取与发现:                   │
│    Read/View · LS · Glob · Grep   │
│                                   │
│  ✏️ 代码编辑:                     │
│    Edit · Write · MultiEdit       │
│                                   │
│  ⚡ 执行:                         │
│    Bash (沙盒 + 风险分级)         │
│                                   │
│  🌐 网络:                         │
│    WebSearch · WebFetch            │
│                                   │
│  🤖 编排:                         │
│    Agent/Task · TodoWrite          │
│    AskUserQuestion · SendMessage   │
│                                   │
│  📋 规划:                         │
│    EnterPlanMode · ExitPlanMode    │
│                                   │
│  🔌 外部 (MCP):                   │
│    mcp__servername__toolname       │
└───────────────────────────────────┘
```

每个工具执行时都经过 **Hook 中间件链**：

```
PreToolUse Hook → 权限检查 → 沙盒执行 → PostToolUse Hook
     │                                        │
     ├─ allow: 放行                           ├─ 审计输出
     ├─ block: 拦截（exit 2）                 └─ additionalContext 注入
     └─ 修改参数
```

实际的 `PreToolUse` Hook 案例——`security-guidance` 插件检测 9 种安全模式：

```python
SECURITY_PATTERNS = [
    {
        "ruleName": "github_actions_workflow",
        "path_check": lambda path: ".github/workflows/" in path
        and (path.endswith(".yml") or path.endswith(".yaml")),
        # ... GitHub Actions 注入检测
    },
    {
        "ruleName": "child_process_exec",
        "substrings": ["child_process.exec", "exec(", "execSync("],
        # ... 命令注入检测
    },
    # ... eval, innerHTML, pickle, os.system 等 9 种模式
]
```

---

### 阶段 5：子代理（Sub-Agent）编排

当任务复杂时，主 Agent 可通过 `Agent/Task` 工具生成子代理，每个子代理拥有**独立上下文**但**共享文件系统**：

```
┌──────────── 主 Agent ─────────────┐
│  完整 System Prompt + 所有工具     │
└──────────┬──────┬──────┬─────────┘
           │      │      │
    Agent Tool  Agent  Agent
           │      │      │
     ┌─────┴─┐ ┌──┴──┐ ┌┴──────┐
     │Explore│ │Plan │ │Task   │
     │只读   │ │纯文本│ │完整   │
     │工具集 │ │规划  │ │工具集 │
     └───────┘ └─────┘ └───────┘
           │      │      │
           └──────┼──────┘
                  ▼
         结果返回主 Agent
```

**关键约束**：子代理有深度限制，不能再生成自己的子代理，防止递归爆炸。

`feature-dev` 插件的 7 阶段工作流就是多子代理编排的典范：

> **Actions**:
> 1. Launch 2-3 code-explorer agents in parallel. Each agent should:
>    - Trace through the code comprehensively
>    - Target a different aspect of the codebase
>    - Include a list of 5-10 key files to read
> 2. Once the agents return, read all files identified by agents to build deep understanding
> 3. Present comprehensive summary of findings and patterns discovered

---

### 阶段 6：回合间的 System Reminder 注入

每个工具执行后，循环不仅将工具结果加入消息历史，还会**动态注入 System Reminder**：

| Reminder 类型 | 内容 | 目的 |
|:-------------|:-----|:-----|
| TODO 列表状态 | 当前任务进度 | 防止模型在长对话中遗忘目标 |
| 文件修改通知 | Git 状态变化、新增诊断 | 保持对代码库当前状态的感知 |
| Hook 结果反馈 | 成功/失败/阻塞 + additionalContext | 将 Hook 信息传递给模型 |
| Token 用量警告 | 上下文压缩通知、预算限制 | 触发 Compressor |
| 计划模式提醒 | 5 阶段/迭代式 | 约束模型在计划模式下的行为 |

---

### 阶段 7：循环终止与 Stop Hook

当模型决定不再调用工具（返回纯文本），触发 **Stop Hook**：

- 默认行为：循环自然终止，输出最终文本给用户
- **可被拦截**：`ralph-wiggum` 插件的 Stop Hook 就展示了如何通过返回 `{"decision": "block"}` 来阻止退出，将相同 prompt 重新喂入实现自循环：

```bash
# Not complete - continue loop with SAME PROMPT
NEXT_ITERATION=$((ITERATION + 1))

# Extract prompt (everything after the closing ---)
PROMPT_TEXT=$(awk '/^---$/{i++; next} i>=2' "$RALPH_STATE_FILE")

# Output JSON to block the stop and feed prompt back
jq -n \
  --arg prompt "$PROMPT_TEXT" \
  --arg msg "$SYSTEM_MSG" \
  '{
    "decision": "block",
    "reason": $prompt,
    "systemMessage": $msg
  }'
```

---

## 三、总结：完整时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant CLI as CLI / IDE
    participant Init as 初始化模块
    participant SP as System Prompt 组装器
    participant Loop as Agent Loop (nO)
    participant API as Claude API
    participant Hook as Hook 系统
    participant Tool as 工具引擎
    participant Comp as 压缩器 (wU2)

    U->>CLI: 输入任务指令
    CLI->>Init: 解析参数 + 环境收集
    Init->>Hook: 触发 SessionStart Hook
    Hook-->>SP: 注入 additionalContext
    Init->>SP: 加载 CLAUDE.md + 记忆 + 插件
    SP->>Loop: 组装完成 → 启动主循环
    
    loop Agent Loop
        Loop->>API: 发送 system + messages + tools
        API-->>Loop: 流式响应 (文本 + 工具调用)
        
        alt 有工具调用
            Loop->>Hook: PreToolUse Hook
            Hook-->>Loop: allow / block / 修改参数
            Loop->>Tool: 沙盒执行工具
            Tool-->>Loop: 工具结果
            Loop->>Hook: PostToolUse Hook
            Loop->>Loop: 注入 System Reminder
            Loop->>Comp: 检查上下文使用率
            alt > 92%
                Comp-->>Loop: 压缩后的消息历史
            end
        else 纯文本响应
            Loop->>Hook: Stop Hook
            alt Hook 返回 block
                Hook-->>Loop: 继续循环 (如 ralph-wiggum)
            else 允许退出
                Loop-->>CLI: 最终文本 + Token 统计
            end
        end
    end
    
    CLI-->>U: 输出结果
```

---

## 四、三个关键设计原则

1. **简约** — 单线程循环，而非复杂的多 Agent 争夺控制权
2. **可控** — 权限系统 + Hook 拦截 + Plan 模式确保人类可以随时介入
3. **可组合** — Plugin 系统 + CLAUDE.md + 条件注入使功能可以灵活扩展
