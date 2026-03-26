# Claude Code 工具调用系统深度分析

## 一、工具体系全景

Claude Code 拥有 **18+ 内置工具** 和无限扩展的 **MCP 外部工具**，统一遵循 `JSON 调用 → 沙盒执行 → 返回纯文本` 的接口规范。

### 1.1 工具分类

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

### 1.2 工具条件插入

工具定义位于 System Prompt 的 **Layer 3**，通过条件表达式按需注入：

```javascript
${AvailableTools.has('TodoWrite') ? todoWriteSchema : ''}
${AvailableTools.has('Task') ? taskSchema : ''}
${AvailableTools.has('WebSearch') ? webSearchSchema : ''}
```

这意味着不同场景下模型可用的工具集可能完全不同——取决于权限设置、已装插件、沙盒配置。

---

## 二、Hook 中间件链

每个工具执行都经过一条完整的 **Hook 中间件链**，这是 Claude Code 工具调用最核心的安全和扩展机制：

```
PreToolUse Hook → 权限检查 → 沙盒执行 → PostToolUse Hook
     │                                        │
     ├─ allow: 放行                           ├─ 审计输出
     ├─ block: 拦截（exit 2）                 └─ additionalContext 注入
     └─ 修改参数 (updatedInput)
```

### 2.1 完整的工具调用时序

```
用户提示 → [UserPromptSubmit Hook] → Claude 推理 → 工具调用决策
                                                         ↓
                                              [PreToolUse Hook] ←── 权限检查 (settings)
                                                  ↓ allow/deny/ask
                                              工具执行 (Bash/Write/Edit/Read/MCP等)
                                                  ↓
                                              [PostToolUse Hook]
                                                  ↓
                                              System Reminder 注入
                                                  ↓
                                              上下文压缩检查 (≈92%)
                                                  ↓
                                              Claude 继续推理
                                                  ↓
                                              [Stop Hook] ←── 可阻止退出
```

---

## 三、Hook 系统详解

### 3.1 九种 Hook 事件

| 事件 | 触发时机 | 用途 |
|------|---------|------|
| **PreToolUse** | 工具执行前 | 验证、修改参数、拦截 |
| **PostToolUse** | 工具执行后 | 反馈、日志、审计 |
| **UserPromptSubmit** | 用户提交输入 | 上下文增强、输入验证 |
| **Stop** | 主 Agent 准备停止 | 完整性检查、可阻止退出 |
| **SubagentStop** | 子 Agent 准备停止 | 子任务验证 |
| **SessionStart** | 会话开始 | 加载上下文、设置环境 |
| **SessionEnd** | 会话结束 | 清理、日志、状态保存 |
| **PreCompact** | 上下文压缩前 | 保留关键信息 |
| **Notification** | 通知发送时 | 日志、反应 |

### 3.2 两种 Hook 实现类型

#### Prompt-Based Hook（推荐）

使用 LLM 驱动的决策，支持自然语言推理：

```json
{
  "type": "prompt",
  "prompt": "Evaluate if this tool use is appropriate: $TOOL_INPUT",
  "timeout": 30
}
```

**支持事件**：Stop, SubagentStop, UserPromptSubmit, PreToolUse

**优势**：
- 上下文感知决策
- 无需 bash 脚本
- 更好的边缘情况处理
- 易于维护和扩展

#### Command Hook

执行 bash 命令，适合快速确定性验证：

```json
{
  "type": "command",
  "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/validate.sh",
  "timeout": 60
}
```

**适用场景**：
- 快速确定性验证
- 文件系统操作
- 外部工具集成
- 性能关键检查

### 3.3 Hook 输出格式

**PreToolUse 输出**：
```json
{
  "hookSpecificOutput": {
    "permissionDecision": "allow|deny|ask",
    "updatedInput": {"field": "modified_value"}
  },
  "systemMessage": "Explanation for Claude"
}
```

**Stop 输出**：
```json
{
  "decision": "approve|block",
  "reason": "Explanation",
  "systemMessage": "Additional context"
}
```

**通用输出**：
```json
{
  "continue": true,
  "suppressOutput": false,
  "systemMessage": "Message for Claude"
}
```

**退出码**：
- `0` — 成功（stdout 显示在 transcript）
- `2` — 阻塞错误（stderr 反馈给 Claude）
- 其他 — 非阻塞错误

### 3.4 Hook 配置格式

**Plugin hooks.json 格式**（需要 `hooks` 包装器）：
```json
{
  "description": "Validation hooks",
  "hooks": {
    "PreToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "${CLAUDE_PLUGIN_ROOT}/hooks/validate.sh"
      }]
    }]
  }
}
```

**Settings 格式**（直接在顶层）：
```json
{
  "PreToolUse": [{
    "matcher": "Write|Edit",
    "hooks": [{
      "type": "prompt",
      "prompt": "Validate file write safety."
    }]
  }]
}
```

### 3.5 Matcher 模式

| 模式 | 语法 | 说明 |
|------|------|------|
| 精确匹配 | `"Write"` | 仅匹配 Write 工具 |
| 多工具 | `"Read\|Write\|Edit"` | 匹配多个工具 |
| 通配符 | `"*"` | 匹配所有工具 |
| 正则表达式 | `"mcp__.*__delete.*"` | 匹配模式 |

### 3.6 Hook 执行特性

- **并行执行**：所有匹配的 hooks 并行运行
- **独立性**：hooks 之间不可见彼此输出
- **非确定性顺序**：不能依赖执行顺序
- **会话加载**：hooks 在会话启动时加载，运行期间修改不生效
- **超时默认**：Command hooks 60s，Prompt hooks 30s

---

## 四、Hookify 规则引擎

Hookify 是一个插件级的规则引擎，通过 Markdown + YAML frontmatter 定义规则，实现细粒度的工具调用拦截。

### 4.1 规则文件格式

规则存储在 `.claude/hookify.*.local.md` 文件中：

```markdown
---
name: block-rm-rf
enabled: true
event: bash
action: block
conditions:
  - field: command
    operator: regex_match
    pattern: "rm\\s+-rf"
---

⚠️ 危险命令被拦截！禁止执行 `rm -rf`。
```

### 4.2 规则数据结构

**Condition（条件）**：
- `field`：匹配字段 — `command`, `new_text`, `old_text`, `file_path`, `content`, `reason`, `transcript`, `user_prompt`
- `operator`：操作符 — `regex_match`, `contains`, `equals`, `not_contains`, `starts_with`, `ends_with`
- `pattern`：匹配模式

**Rule（规则）**：
- `name`：规则名称
- `enabled`：是否启用
- `event`：事件类型 — `bash`, `file`, `stop`, `all`, `prompt`
- `conditions`：条件列表（AND 逻辑）
- `action`：动作 — `warn`（警告）或 `block`（阻塞）
- `tool_matcher`：工具匹配覆盖
- `message`：Markdown 消息体

### 4.3 规则评估优先级

**阻塞规则（block）优先于警告规则（warn）**：

```python
# 规则引擎核心逻辑
if blocking_rules:
    # 阻塞操作 — 返回 deny/block
    return {"hookSpecificOutput": {"permissionDecision": "deny"}}
elif warning_rules:
    # 仅显示警告消息
    return {"systemMessage": combined_messages}
else:
    # 无匹配 — 允许操作
    return {}
```

### 4.4 字段提取逻辑

规则引擎根据工具类型智能提取字段：

| 工具 | 可用字段 |
|------|---------|
| **Bash** | `command` |
| **Write** | `content`, `file_path` |
| **Edit** | `new_string`, `old_string`, `file_path` |
| **MultiEdit** | 连接所有编辑的 `new_string`, `file_path` |
| **Stop** | `reason`, `transcript`（可读取文件） |
| **UserPromptSubmit** | `user_prompt` |

### 4.5 正则缓存

引擎使用 `@lru_cache(maxsize=128)` 缓存编译后的正则表达式，优化高频匹配性能。

---

## 五、安全模式检测

`security-guidance` 插件通过 PreToolUse Hook 检测 **9 种安全模式**：

| 规则名 | 检测内容 | 检测方式 |
|--------|---------|---------|
| `github_actions_workflow` | GitHub Actions 工作流注入 | 路径匹配 `.github/workflows/*.yml` |
| `child_process_exec` | 命令注入 | 子串 `child_process.exec`, `exec(` |
| `new_function_injection` | 代码注入 | 子串 `new Function` |
| `eval_injection` | eval 代码执行 | 子串 `eval(` |
| `react_dangerously_set_html` | XSS 攻击 | 子串 `dangerouslySetInnerHTML` |
| `document_write_xss` | XSS 攻击 | 子串 `document.write` |
| `innerHTML_xss` | XSS 攻击 | 子串 `.innerHTML =` |
| `pickle_deserialization` | 反序列化攻击 | 子串 `pickle` |
| `os_system_injection` | 系统命令注入 | 子串 `os.system` |

**关键机制**：
- 仅针对 `Edit`, `Write`, `MultiEdit` 工具
- 会话级警告去重（每个 file+rule 组合仅提醒一次）
- 状态持久化到 `~/.claude/security_warnings_state_{session_id}.json`
- 30 天自动清理旧状态文件（10% 概率触发）
- 首次触发时 `exit 2` 阻塞工具执行

---

## 六、权限与安全控制

### 6.1 权限控制层级

```
┌─ Settings 层 ────────────────────┐
│  permissions.allow               │ ← 允许的工具
│  permissions.ask                 │ ← 需确认的工具
│  permissions.deny                │ ← 禁止的工具
└──────────────────────────────────┘
         ▼
┌─ Sandbox 层 ─────────────────────┐
│  网络隔离                         │
│  命令沙盒                         │
│  文件系统限制                     │
└──────────────────────────────────┘
         ▼
┌─ Hook 层 ────────────────────────┐
│  PreToolUse 动态 allow/deny/ask  │
│  PostToolUse 审计反馈             │
└──────────────────────────────────┘
         ▼
┌─ Command 层 ─────────────────────┐
│  frontmatter allowed-tools 预授权│
└──────────────────────────────────┘
```

### 6.2 三种安全配置示例

**宽松模式 (settings-lax.json)**：
```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable"
  },
  "strictKnownMarketplaces": []
}
```

**严格模式 (settings-strict.json)**：
```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "ask": ["Bash"],
    "deny": ["WebSearch", "WebFetch"]
  },
  "allowManagedPermissionRulesOnly": true,
  "allowManagedHooksOnly": true,
  "sandbox": {
    "autoAllowBashIfSandboxed": false,
    "network": {
      "allowAllUnixSockets": false,
      "allowLocalBinding": false,
      "allowedDomains": []
    }
  }
}
```

**沙盒专用 (settings-bash-sandbox.json)**：
```json
{
  "allowManagedPermissionRulesOnly": true,
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "network": {
      "allowAllUnixSockets": false,
      "allowLocalBinding": false,
      "allowedDomains": []
    }
  }
}
```

---

## 七、MCP 工具集成

### 7.1 命名规范

```
mcp__plugin_<plugin-name>_<server-name>__<tool-name>
```

示例：
- `mcp__plugin_asana_asana__asana_create_task`
- `mcp__plugin_myplug_database__query`

### 7.2 工具发现

使用 `/mcp` 命令查看所有可用 MCP 服务器和工具。

### 7.3 预授权

在 Command frontmatter 中声明：

```markdown
---
allowed-tools: [
  "mcp__plugin_asana_asana__asana_create_task",
  "mcp__plugin_asana_asana__asana_search_tasks"
]
---
```

支持通配符：`"mcp__plugin_asana_asana__*"`

### 7.4 四种调用模式

1. **简单调用 + 验证** — 单次调用后检查结果
2. **顺序链式调用** — 按依赖关系串行
3. **批量操作** — 对多项相同操作
4. **错误处理** — 重试机制（max 3 attempts）

### 7.5 性能优化

- **批量请求**：使用带过滤条件的单次查询替代多次单项查询
- **结果缓存**：缓存昂贵操作的结果以复用
- **并行调用**：无依赖关系的工具自动并行

---

## 八、子代理（Sub-Agent）编排

### 8.1 架构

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

### 8.2 实际案例：feature-dev 7 阶段工作流

| 阶段 | 子代理 | 目的 |
|------|--------|------|
| Discovery | — | 理解需求、创建 TODO |
| Codebase Exploration | 2-3 个 code-explorer (并行) | 全面理解代码库 |
| Clarifying Questions | — | 识别歧义，不可跳过 |
| Architecture Design | 2-3 个 code-architect (并行) | 设计多方案 |
| Implementation | — | 等待用户批准后实施 |
| Quality Review | 3 个 code-reviewer (并行) | 简洁/DRY/正确性 |
| Summary | — | 总结成果 |

### 8.3 实际案例：code-review 多代理审查

9 步流程，涉及多种模型的 Agent：
1. **Haiku agent** — 检查 PR 状态
2. **Haiku agent** — 查找 CLAUDE.md 文件
3. **Sonnet agent** — 查看 PR 变更摘要
4. **4 个并行 agent** — 2 个 Sonnet（CLAUDE.md 合规）+ 2 个 Opus（bug 检测）
5. **验证子 agent** — 为每个发现的问题启动验证
6. 过滤未验证问题
7. 输出审查摘要
8. 准备评论列表
9. 使用 MCP 工具发布内联评论

### 8.4 Stop Hook 拦截：Ralph Wiggum 自循环

`ralph-wiggum` 插件展示了如何通过 Stop Hook 阻止退出并实现自循环：

```bash
# 状态文件: .claude/ralph-loop.local.md
# 终止条件:
#   1. 状态文件不存在 → 允许退出
#   2. 达到最大迭代次数 → 停止
#   3. 输出中包含 <promise>completion_promise</promise> → 停止

# 阻止退出并回传 prompt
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

## 九、环境变量

Hook 脚本中可用的环境变量：

| 变量 | 说明 |
|------|------|
| `$CLAUDE_PROJECT_DIR` | 项目根路径 |
| `$CLAUDE_PLUGIN_ROOT` | 插件目录（用于可移植路径） |
| `$CLAUDE_ENV_FILE` | 仅 SessionStart：持久化环境变量 |
| `$CLAUDE_CODE_REMOTE` | 远程运行时设置 |

---

## 十、Hook 开发最佳实践

### ✅ DO

- 使用 prompt-based hooks 处理复杂逻辑
- 使用 `${CLAUDE_PLUGIN_ROOT}` 保持路径可移植
- 验证所有输入
- 引用所有 bash 变量（`"$var"` 而非 `$var`）
- 设置合适的超时时间
- 返回结构化 JSON 输出

### ❌ DON'T

- 使用硬编码路径
- 信任未验证的用户输入
- 创建长时间运行的 hooks
- 依赖 hook 执行顺序
- 不可预测地修改全局状态
- 记录敏感信息

---

## 十一、关键设计洞察

1. **统一接口**：所有工具（内置 + MCP）遵循相同的 `JSON → 执行 → 纯文本` 接口
2. **Hook 中间件链**：每个工具调用都经过完整的安全检查链
3. **条件注入**：工具定义按需插入 System Prompt，不同场景工具集不同
4. **并行执行**：Hook 并行运行以减少延迟，但要求相互独立
5. **会话级绑定**：Hook 在会话启动时加载，运行中修改不生效
6. **深度限制**：子代理不能再生成子代理，防止递归爆炸
7. **权限层叠**：Settings → Sandbox → Hook → Command 四层权限控制
