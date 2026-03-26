# Claude Code 插件系统深度分析

## 一、插件系统概览

### 1.1 什么是 Claude Code 插件

Claude Code 插件是一种**约定优于配置（Convention-over-Configuration）**的扩展机制，允许开发者通过标准化目录结构和 Markdown 文件来扩展 Claude Code 的能力。插件系统首次发布于 **v2.0.12**，是 Claude Code 可扩展性的核心支撑。

### 1.2 插件能提供什么

一个插件最多可以包含 **6 种组件类型**：

| 组件类型 | 目录/文件 | 作用 |
|---------|----------|------|
| **Commands（命令）** | `commands/*.md` | 用户可通过斜杠调用的自定义命令 |
| **Agents（智能体）** | `agents/*.md` | 专门化的子代理，可被命令或其他代理调度 |
| **Skills（技能）** | `skills/*/SKILL.md` | 特定领域的知识包，按需加载 |
| **Hooks（钩子）** | `hooks/hooks.json` | 生命周期事件处理器（脚本/LLM 驱动） |
| **MCP Servers** | `.mcp.json` | 外部工具/API 的集成入口 |
| **Settings（设置）** | `.claude/*.local.md` | 用户级持久化配置 |

### 1.3 设计哲学

1. **约定优于配置**：放到标准目录下即可被自动发现，无需显式注册
2. **Markdown 为先**：命令、代理、技能全部用 Markdown + YAML frontmatter 定义
3. **最小化 manifest**：`plugin.json` 只需 `name` 字段即可工作
4. **组件可选**：插件可以只包含一种组件类型，不需要全部实现
5. **便携性**：通过 `${CLAUDE_PLUGIN_ROOT}` 等变量实现路径无关

---

## 二、插件架构

### 2.1 目录结构

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # 插件清单（仅 name 必需）
├── commands/                # 斜杠命令（可选）
│   ├── command-a.md
│   └── command-b.md
├── agents/                  # 专门化代理（可选）
│   ├── agent-x.md
│   └── agent-y.md
├── skills/                  # 知识技能包（可选）
│   └── skill-name/
│       ├── SKILL.md
│       ├── scripts/
│       └── references/
├── hooks/                   # 生命周期钩子（可选）
│   ├── hooks.json           # 钩子配置
│   └── handler-script.sh    # 钩子处理脚本
├── .mcp.json                # MCP 服务器配置（可选）
└── README.md                # 插件文档
```

### 2.2 插件清单 (plugin.json)

位于 `.claude-plugin/plugin.json`，是插件的唯一显式配置文件。所有仓库中 12 个有 manifest 的插件均采用极简格式：

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "A brief description",
  "author": "Author Name"
}
```

**关键约束**：
- `name` 是唯一必需字段，必须使用 **kebab-case** 格式
- 其余所有字段（version、description、author）均为可选
- 实际的组件发现完全依赖目录扫描，不在 manifest 中声明

> **特例**：`plugin-dev` 是 13 个插件中唯一没有 `plugin.json` 的插件，它可能是一个内嵌的开发工具包。

### 2.3 自动发现机制

Claude Code 在加载插件时扫描以下标准路径：

```
commands/*.md       → 注册为斜杠命令
agents/*.md         → 注册为可调度代理
skills/*/SKILL.md   → 注册为可加载技能
hooks/hooks.json    → 注册生命周期钩子
.mcp.json           → 注册 MCP 服务器
```

无需在 `plugin.json` 中声明组件列表，放到正确目录下即可自动生效。

### 2.4 环境变量

插件系统提供了一组环境变量供钩子脚本和命令使用：

| 变量 | 说明 |
|------|------|
| `$CLAUDE_PLUGIN_ROOT` | 插件根目录路径 |
| `$CLAUDE_PLUGIN_DATA` | 插件持久化数据目录（插件更新后保留） |
| `$CLAUDE_PROJECT_DIR` | 当前项目目录 |
| `$CLAUDE_ENV_FILE` | 环境文件路径 |
| `$CLAUDE_SESSION_ID` | 当前会话 ID |
| `$CLAUDE_SKILL_DIR` | 当前技能目录 |
| `$CLAUDE_CODE_REMOTE` | 是否远程环境 |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | 种子插件目录 |
| `CLAUDE_CODE_PLUGIN_CACHE_DIR` | 插件缓存目录 |
| `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` | Git 操作超时时间 |

---

## 三、Command（命令）系统

### 3.1 命令的定义

命令是用 Markdown 文件定义的斜杠命令，位于 `commands/` 目录。文件名即命令名（不含 `.md` 后缀）。

#### YAML Frontmatter 字段

```yaml
---
description: "命令的简短描述"          # 在命令列表和帮助中显示
allowed-tools: [Tool1, Tool2]         # 该命令可使用的工具白名单
model: claude-sonnet-4-20250514       # 指定使用的模型
argument-hint: "<branch>"             # 参数提示
disable-model-invocation: true        # 禁止模型主动调用此命令
hide-from-slash-command-tool: true    # 从工具列表中隐藏
---
```

#### 命令体的动态特性

| 特性 | 语法 | 示例 |
|------|------|------|
| 全部参数 | `$ARGUMENTS` | `Review: $ARGUMENTS` |
| 位置参数 | `$1`, `$2`, ... | `Branch: $1` |
| Bash 执行 | `` !`command` `` | `` !`git diff HEAD` `` |
| 文件引用 | `@file` | `@${CLAUDE_PLUGIN_ROOT}/ref.md` |
| 插件根路径 | `${CLAUDE_PLUGIN_ROOT}` | 可移植路径引用 |

### 3.2 所有 15 个命令一览

| 插件 | 命令 | 描述 | 模型 | 关键特性 |
|------|------|------|------|----------|
| code-review | `/code-review` | 自动化 PR 代码审查 | sonnet | 9 步流程，多代理并行 |
| feature-dev | `/feature-dev` | 7 阶段引导式功能开发 | — | 并行 explorer/architect/reviewer |
| commit-commands | `/commit` | Git commit | — | `!`backtick`` 执行 git 命令 |
| commit-commands | `/commit-push-pr` | Commit + Push + PR | — | `$ARGUMENTS` 参数传递 |
| commit-commands | `/clean_gone` | 清理已删除远程分支的本地分支 | — | 纯 git 操作 |
| agent-sdk-dev | `/new-sdk-app` | Agent SDK 项目脚手架 | — | 交互式问答引导 |
| hookify | `/hookify` | 创建 hookify 规则 | — | 调度 conversation-analyzer |
| hookify | `/hookify:list` | 列出现有规则 | — | `!`backtick`` 读取规则文件 |
| hookify | `/hookify:configure` | 配置规则 | — | 规则管理 |
| hookify | `/hookify:help` | 帮助文档 | — | `disable-model-invocation: true` |
| pr-review-toolkit | `/review-pr` | 多维度 PR 审查 | — | 6 个专业代理可选组合 |
| plugin-dev | `/create-plugin` | 8 阶段插件创建向导 | — | 调度 3 个代理、7 个技能 |
| ralph-wiggum | `/ralph-loop` | 启动自引用迭代循环 | — | Bash 脚本驱动 |
| ralph-wiggum | `/cancel-ralph` | 取消迭代循环 | — | 状态文件清理 |
| ralph-wiggum | `/ralph-wiggum:help` | 帮助文档 | — | `hide-from-slash-command-tool` |

### 3.3 命令编排模式

从 15 个命令中可以提炼出 **5 种核心编排模式**：

#### 模式 1：多代理并行流水线（code-review）

```
用户输入 → Haiku 门控（快速判断是否有 diff）
    → Sonnet 收集上下文 + 生成摘要
    → 并行启动 4-5 个 Sonnet 代理
    → 并行验证（confidence ≥ 80 过滤）
    → 最终报告
```

最复杂的编排模式，核心创新是**置信度评分过滤机制**：每个发现项 0-100 打分，只报告 ≥80 分的问题。

#### 模式 2：7 阶段引导式工作流（feature-dev）

```
Phase 1: 需求发现 → Phase 2: 并行代码探索（多个 code-explorer）
→ Phase 3: 澄清问题 → Phase 4: 并行架构设计（多个 code-architect）
→ Phase 5: 实现（requires approval）→ Phase 6: 并行审查（多个 code-reviewer）
→ Phase 7: 总结
```

#### 模式 3：多维度选择审查（pr-review-toolkit）

```
/review-pr [aspects] → 解析参数 → 按需启动对应代理
支持：comments | tests | errors | types | code | simplify | all
可串行或并行执行
```

#### 模式 4：交互式逐步引导（agent-sdk-dev, plugin-dev）

```
问题1 → 用户回答 → 问题2 → 用户回答 → ... → 生成结果
每次只问一个问题，使用 AskUserQuestion 工具
```

#### 模式 5：脚本驱动（ralph-wiggum）

```
/ralph-loop → 执行 Bash 脚本 → 创建状态文件 → Stop Hook 拦截退出 → 循环
```

---

## 四、Agent（智能体）系统

### 4.1 代理的定义

代理是用 Markdown 文件定义的专门化子代理，位于 `agents/` 目录。代理可以被命令调度，也可以被模型自动选用。

#### YAML Frontmatter 字段

```yaml
---
name: my-agent                        # 代理名称（必需）
description: |                        # 描述 + 触发示例（必需）
  Does X when Y happens.
  <example>
    user: "Can you review my code?"
    agent: my-agent
  </example>
model: claude-sonnet-4-20250514       # 使用的模型
color: "#FFA500"                      # 在 UI 中的颜色标识
tools:                                # 可使用的工具
  - Read
  - Grep
  - Glob
  - Agent
effort: high                          # 思考深度
maxTurns: 10                          # 最大轮数
disallowedTools:                      # 禁止使用的工具
  - Write
  - Edit
---
```

Markdown body 部分成为该代理的**系统提示**。

#### 颜色约定

| 颜色 | 含义 | 使用 |
|------|------|------|
| 🟠 `#FFA500` | 主力审查/创建类代理 | code-reviewer, agent-creator |
| 🔵 `#4A90D9` | 分析/验证类代理 | code-explorer, pr-test-analyzer |
| 🟢 `#2ECC71` | 设计/架构类代理 | code-architect |
| 🟡 `#F1C40F` | 会话分析类代理 | conversation-analyzer |
| 🟣 `#9B59B6` | 安全/代码质量类代理 | silent-failure-hunter |
| 🔴 `#E74C3C` | 简化/重构类代理 | code-simplifier |
| 🩵 `#1ABC9C` | 类型/设计类代理 | type-design-analyzer |

### 4.2 所有 15 个代理一览

| 插件 | 代理名 | 模型 | 工具 | 职责 |
|------|--------|------|------|------|
| code-review | code-reviewer | sonnet | Read, Grep, Glob | 5 种专业审查视角 |
| feature-dev | code-explorer | sonnet | Read, Grep, Glob, Agent | 代码库探索和理解 |
| feature-dev | code-architect | sonnet | Read, Grep, Glob | 架构设计和变更计划 |
| feature-dev | code-reviewer | sonnet | Read, Grep, Glob | 代码质量审查 |
| agent-sdk-dev | agent-sdk-verifier-py | sonnet | Read, Grep, Glob | Python SDK 最佳实践验证 |
| agent-sdk-dev | agent-sdk-verifier-ts | sonnet | Read, Grep, Glob | TypeScript SDK 最佳实践验证 |
| hookify | conversation-analyzer | sonnet | Read, Grep, Glob | 分析会话中的问题行为 |
| pr-review-toolkit | comment-analyzer | sonnet | Read, Grep, Glob | 代码注释质量分析 |
| pr-review-toolkit | pr-test-analyzer | sonnet | Read, Grep, Glob | 测试覆盖度分析 |
| pr-review-toolkit | silent-failure-hunter | sonnet | Read, Grep, Glob | 静默失败检测 |
| pr-review-toolkit | type-design-analyzer | sonnet | Read, Grep, Glob | 类型设计分析 |
| pr-review-toolkit | code-reviewer | sonnet | Read, Grep, Glob | 通用代码审查 |
| pr-review-toolkit | code-simplifier | sonnet | Read, Grep, Glob | 代码简化建议 |
| plugin-dev | agent-creator | opus | Read, Grep, Glob, Agent | 代理文件创建 |
| plugin-dev | plugin-validator | opus | Read, Grep, Glob, Bash | 插件结构验证 |
| plugin-dev | skill-reviewer | opus | Read, Grep, Glob | 技能文件审查 |

### 4.3 代理设计模式

#### 模式 1：只读分析（大多数代理）

绝大多数代理只被赋予 `Read, Grep, Glob` 工具，**没有写权限**。这是一种"最小权限"设计，确保审查类代理不会意外修改代码。

#### 模式 2：置信度评分过滤

```markdown
Score each finding 0-100:
- 90-100: Critical issues (almost certainly problems)
- 80-89: Important issues (very likely problems)
- ONLY report findings scored 80 or above
```

code-review 和 pr-review-toolkit 的代理都使用这种模式来过滤误报。

#### 模式 3：`<example>` 块触发

```yaml
description: |
  Analyzes code for issues.
  <example>
    user: "Review my PR"
    agent: my-reviewer
  </example>
```

`<example>` 块提供了**可靠的代理触发机制**，让模型能准确判断何时应该调度某个代理。

#### 模式 4：差异化模型选择

- **Sonnet**：所有审查/分析类代理（速度+成本优化，批量并行）
- **Opus**：plugin-dev 的创建/验证类代理（需要更强推理能力）

#### 模式 5：并行子代理协作

命令通过 `Agent` 工具同时启动多个代理，每个代理专注于一个方面，最后汇总结果。这是实现"多维度审查"的核心手段。

---

## 五、Hooks（钩子）系统

### 5.1 钩子的本质

钩子是 Claude Code 生命周期事件的处理器。当特定事件发生时，所有匹配的钩子**并行执行**，可以注入上下文、修改行为、阻止操作。

### 5.2 事件类型

Claude Code 支持 **9+ 种钩子事件**：

| 事件 | 触发时机 | 典型用途 |
|------|----------|----------|
| `SessionStart` | 会话开始时 | 注入初始上下文 |
| `UserPromptSubmit` | 用户提交提示词后 | 输入预处理 |
| `PreToolUse` | 工具执行前 | 权限控制、安全检查 |
| `PostToolUse` | 工具执行后 | 结果验证、日志记录 |
| `Stop` | 代理即将停止时 | 拦截退出、循环控制 |
| `SubagentStop` | 子代理停止时 | 子代理监控 |
| `PreCompact` | 上下文压缩前 | 保留关键信息 |
| `SessionEnd` | 会话结束时 | 清理资源 |
| `Notification` | 通知事件 | 自定义通知处理 |
| `StopFailure` | API 错误导致停止时 | 错误处理（v2.1.78+）|
| `PostCompact` | 压缩完成后 | 压缩后处理（v2.1.76+）|
| `Elicitation` | MCP 请求输入时 | 输入拦截（v2.1.76+）|

### 5.3 钩子配置 (hooks.json)

位于 `hooks/hooks.json`，采用嵌套格式：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ${CLAUDE_PLUGIN_ROOT}/hooks/security_check.py",
            "timeout": 10
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/init.sh"
          }
        ]
      }
    ]
  }
}
```

#### 配置要点

- **外层 wrapper**：必须用 `{"hooks": {...}}` 包裹
- **matcher**：可选，正则/精确/通配符匹配工具名称
- **两种钩子类型**：
  - `command`：执行 bash/python 脚本，通过 stdin 接收 JSON，通过 stdout 返回 JSON
  - `prompt`：LLM 驱动的钩子，让 Claude 根据提示词执行判断
- **timeout**：超时时间（秒），默认无限制

### 5.4 钩子通信协议

#### 输入（stdin JSON）

```json
{
  "session_id": "abc-123",
  "tool_name": "Write",       // PreToolUse/PostToolUse
  "tool_input": {...},         // PreToolUse/PostToolUse
  "tool_output": {...},        // PostToolUse only
  "transcript_path": "/path",  // Stop event
  "stop_reason": "end_turn"    // Stop event
}
```

#### 输出（stdout JSON）

| 字段 | 说明 | 适用事件 |
|------|------|----------|
| `permissionDecision` | `"allow"` / `"deny"` / `"ask"` | PreToolUse |
| `updatedInput` | 修改后的工具输入 | PreToolUse |
| `decision` | `"approve"` / `"block"` | Stop |
| `systemMessage` | 注入系统消息 | 通用 |
| `additionalContext` | 注入额外上下文 | SessionStart |
| `continue` | 是否继续执行 | Stop |
| `suppressOutput` | 抑制输出显示 | 通用 |

#### 退出码语义

| 退出码 | 含义 |
|--------|------|
| `0` | 成功，处理 stdout 输出 |
| `2` | 阻止操作（blocking error） |
| 其它 | 静默忽略 |

### 5.5 仓库中 5 个使用钩子的插件

#### 5.5.1 explanatory-output-style（SessionStart 上下文注入）

```bash
#!/bin/bash
# hooks-handlers/session-start.sh
cat << 'EOF'
{
  "additionalContext": "Throughout this entire session, whenever you make changes...
   add brief educational insights about WHY you made implementation choices..."
}
EOF
```

**原理**：通过 `additionalContext` 在会话开始时注入提示词，让 Claude 在整个会话中保持解释性输出风格。

#### 5.5.2 learning-output-style（SessionStart 学习模式）

与 explanatory-output-style 类似，但注入更丰富的内容：要求 Claude 在决策点暂停让用户写 5-10 行有意义的代码，同时提供教育性洞察。

#### 5.5.3 security-guidance（PreToolUse 安全检查）

```python
# 9 种安全模式检测
SECURITY_PATTERNS = [
    ("GitHub Actions workflow injection",  r"github\.event\..*\.(title|body|comment)"),
    ("child_process.exec",                 r"child_process.*exec"),
    ("new Function()",                     r"new\s+Function\("),
    ("eval()",                             r"\beval\s*\("),
    ("dangerouslySetInnerHTML",            r"dangerouslySetInnerHTML"),
    ("document.write",                     r"document\.write\s*\("),
    ("innerHTML",                          r"\.innerHTML\s*="),
    ("pickle deserialization",             r"pickle\.loads?\("),
    ("os.system",                          r"os\.system\s*\("),
]
```

**关键设计**：
- **会话级去重**：通过 `~/.claude/security_warnings_state_{session_id}.json` 记录已警告的模式，避免重复警告
- **10% 概率清理**：每次运行有 10% 概率清理过期状态文件
- **`exit(2)` 阻止**：匹配到安全模式时返回退出码 2，阻止工具执行
- **Matcher 过滤**：只匹配 `Edit|Write|MultiEdit` 工具

#### 5.5.4 hookify（4 事件动态规则引擎）

hookify 是最复杂的钩子系统，提供了一个**完整的 Python 规则引擎**。

**架构**：

```
hooks/hooks.json          → 4 个事件入口
  ├── pretooluse.py       → PreToolUse 处理
  ├── posttooluse.py      → PostToolUse 处理
  ├── stop.py             → Stop 处理
  └── userpromptsubmit.py → UserPromptSubmit 处理
core/
  ├── config_loader.py    → 规则加载（自定义 YAML 解析器）
  └── rule_engine.py      → 规则评估引擎
```

**规则格式**（`.claude/hookify.*.local.md`）：

```markdown
---
event: pretooluse
action: block
description: Prevent dangerous rm -rf commands
---

## Conditions

- tool_name: regex_match: Bash
- tool_input.command: regex_match: rm\s+-rf
```

**config_loader.py 核心**：
- `Condition` 和 `Rule` 数据类
- 自定义 YAML frontmatter 解析器（`extract_frontmatter`）
- `load_rules(event)` 使用 glob 模式 `.claude/hookify.*.local.md` 动态加载规则
- 运行时动态加载，无需重启

**rule_engine.py 核心**：
- `RuleEngine` 类，6 种运算符：`regex_match`, `contains`, `equals`, `not_contains`, `starts_with`, `ends_with`
- `@lru_cache(maxsize=128)` 正则表达式缓存优化性能
- `evaluate_rules()` 将结果分为 blocking 和 warning 两类
- 事件特定的输出格式（PreToolUse → `permissionDecision`，Stop → `decision`）

**4 种示例规则**：

| 文件 | 事件 | 动作 | 匹配条件 |
|------|------|------|----------|
| `dangerous-rm.local.md` | bash | block | `rm\s+-rf` |
| `console-log-warning.local.md` | file | warn | `console\.log\(` |
| `require-tests-stop.local.md` | stop | block | transcript 不含测试命令 |
| `sensitive-files-warning.local.md` | file | warn | `.env$\|credentials\|secrets` |

#### 5.5.5 ralph-wiggum（Stop 钩子拦截退出）

```bash
# stop-hook.sh 核心逻辑
# 1. 解析 .claude/ralph-loop.local.md 的 YAML frontmatter
# 2. 验证 current_iteration 和 max_iterations 为数字
# 3. 通过 jq 读取 JSONL transcript
# 4. 用 Perl 提取 <promise> 标签
# 5. 输出 {"decision": "block", "reason": "..."} 阻止退出
# 6. 通过 sed > tmp; mv 原子更新状态文件
```

**独特设计**：使用 Stop 钩子中的 `"decision": "block"` 阻止 Claude 退出，配合状态文件实现自引用迭代循环——Claude 被迫在同一任务上反复迭代直到完成或达到最大次数。

### 5.6 钩子开发框架

`plugin-dev` 插件包含了完整的钩子开发文档体系：

| 文件 | 内容 |
|------|------|
| `skills/hook-development/SKILL.md` | 713 行完整开发指南 |
| `references/patterns.md` | 10 种经验证的钩子模式 |
| `references/advanced.md` | 多阶段验证、跨事件工作流、外部集成 |
| `references/migration.md` | command → prompt 钩子迁移指南 |
| `examples/validate-write.sh` | 文件写入验证示例 |
| `examples/validate-bash.sh` | Bash 命令验证示例 |
| `examples/load-context.sh` | 上下文加载示例 |

---

## 六、MCP Server 集成

### 6.1 框架概述

Claude Code 的 MCP（Model Context Protocol）集成允许插件通过 `.mcp.json` 配置文件连接外部工具和 API。在 `plugin-dev` 中有完整的文档体系，但**目前仓库中没有任何插件实际部署了 MCP 服务器**。

### 6.2 四种服务器类型

| 类型 | 传输方式 | 适用场景 |
|------|----------|----------|
| **stdio** | 标准输入/输出 | 本地工具、CLI 集成 |
| **SSE** | Server-Sent Events | 远程服务、HTTP 兼容 |
| **HTTP** | HTTP 请求/响应 | REST API 包装 |
| **WebSocket** | WebSocket | 实时双向通信 |

### 6.3 工具命名规则

```
mcp__plugin_<plugin-name>_<server-name>__<tool-name>
```

例如：`mcp__plugin_my-plugin_github__create_issue`

### 6.4 认证方式

| 方式 | 说明 |
|------|------|
| OAuth | 自动流程，支持 PKCE |
| Bearer Token | `Authorization` header |
| API Key | 自定义 header |
| Dynamic Headers | `headersHelper` 脚本生成 |
| mTLS | 通过 stdio wrapper 代理 |
| JWT | 自定义签名 |
| HMAC | 请求签名 |

### 6.5 配置示例

```json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

---

## 七、Settings（设置）系统

### 7.1 设置模式

插件使用 `.claude/*.local.md` 文件存储用户级配置。这些文件采用 YAML frontmatter + Markdown body 的统一格式：

```markdown
---
key1: value1
key2: value2
enabled: true
---

# Human-readable description

Additional notes or instructions here.
```

### 7.2 设计约定

- 文件名通常为 `.claude/<plugin-name>.local.md`
- `.local.md` 后缀暗示这些文件应该被 `.gitignore` 忽略
- YAML frontmatter 存储结构化配置
- Markdown body 存储人类可读的说明或动态内容
- 在 Bash 脚本中通过 `sed`/`awk`/`grep` 解析

### 7.3 使用实例

| 插件 | 设置文件 | 用途 |
|------|----------|------|
| hookify | `.claude/hookify.*.local.md` | 动态规则定义 |
| ralph-wiggum | `.claude/ralph-loop.local.md` | 迭代状态跟踪 |

---

## 八、13 个官方插件详解

### 8.1 按复杂度分层

#### 简单插件（单组件）

| 插件 | 组件 | 核心机制 |
|------|------|----------|
| **frontend-design** | 1 Skill | 前端设计最佳实践知识包 |
| **explanatory-output-style** | 1 Hook | SessionStart 注入解释性输出上下文 |
| **learning-output-style** | 1 Hook | SessionStart 注入学习模式上下文 |
| **claude-opus-4-5-migration** | 1 Skill | Opus 4.5 迁移指南 + 参考文档 |
| **commit-commands** | 3 Commands | Git 工作流自动化 |

#### 中等复杂插件

| 插件 | 组件 | 核心机制 |
|------|------|----------|
| **agent-sdk-dev** | 1 Command + 2 Agents | 交互式 SDK 项目脚手架 |
| **security-guidance** | 1 Python Hook | 9 模式安全检查 + 会话去重 |

#### 复杂插件

| 插件 | 组件 | 核心机制 |
|------|------|----------|
| **code-review** | 1 Command + ~10 Subagents | 多代理并行流水线 + 置信度过滤 |
| **feature-dev** | 1 Command + 3 Agents | 7 阶段引导式工作流 |
| **ralph-wiggum** | 3 Commands + 1 Hook | Stop 钩子拦截 + 状态文件自引用 |
| **pr-review-toolkit** | 1 Command + 6 Agents | 多维度审查 + 选择性执行 |

#### 非常复杂插件

| 插件 | 组件 | 核心机制 |
|------|------|----------|
| **hookify** | 4 Commands + 1 Agent + 1 Skill + 4 Hooks + Python 包 | 完整规则引擎 + 动态加载 |
| **plugin-dev** | 1 Command + 3 Agents + 7 Skills + 大量参考文档（84 文件） | 插件开发完整工具包 |

### 8.2 每个插件详解

#### 1. frontend-design

```
frontend-design/
├── .claude-plugin/plugin.json
├── skills/frontend-design/SKILL.md     # 前端设计知识
└── README.md
```

**核心能力**：当用户进行前端开发时自动激活，注入关于大胆设计选择、字体排版、动画、视觉细节的专业指导。避免"通用 AI 美学"，追求独特的生产级界面。

#### 2. explanatory-output-style

```
explanatory-output-style/
├── .claude-plugin/plugin.json
├── hooks/hooks.json                    # SessionStart
├── hooks-handlers/session-start.sh     # 16 行
└── README.md
```

**核心能力**：模拟已废弃的"解释性输出风格"。通过 SessionStart 钩子在会话开始时注入提示词，让 Claude 在整个会话中对每个实现选择添加教育性注释。

#### 3. learning-output-style

```
learning-output-style/
├── .claude-plugin/plugin.json
├── hooks/hooks.json                    # SessionStart
├── hooks-handlers/session-start.sh     # 16 行
└── README.md
```

**核心能力**：模拟未发布的"学习输出风格"。要求 Claude 在决策点暂停，让用户写 5-10 行有意义的代码，同时提供教育性洞察。

#### 4. claude-opus-4-5-migration

```
claude-opus-4-5-migration/
├── .claude-plugin/plugin.json
├── skills/claude-opus-4-5-migration/
│   ├── SKILL.md                        # 迁移指南
│   └── references/                     # 详细参考文档
└── README.md
```

**核心能力**：自动化从 Sonnet 4.x 和 Opus 4.1 到 Opus 4.5 的迁移，包括模型字符串更新、beta header 变更、提示词调整。

#### 5. commit-commands

```
commit-commands/
├── .claude-plugin/plugin.json
├── commands/
│   ├── commit.md                       # /commit
│   ├── commit-push-pr.md              # /commit-push-pr
│   └── clean_gone.md                  # /clean_gone
└── README.md
```

**核心能力**：Git 工作流自动化三件套。`/commit` 自动生成 conventional commit 消息；`/commit-push-pr` 一键提交、推送、创建 PR；`/clean_gone` 清理对应远程已删除的本地分支。

#### 6. agent-sdk-dev

```
agent-sdk-dev/
├── .claude-plugin/plugin.json
├── commands/new-sdk-app.md             # /new-sdk-app
├── agents/
│   ├── agent-sdk-verifier-py.md       # Python 验证
│   └── agent-sdk-verifier-ts.md       # TypeScript 验证
└── README.md
```

**核心能力**：Claude Agent SDK 项目开发套件。`/new-sdk-app` 通过交互式问答引导用户创建新 SDK 项目，两个验证代理可检查已有项目是否符合最佳实践。

#### 7. security-guidance

```
security-guidance/
├── .claude-plugin/plugin.json
├── hooks/
│   ├── hooks.json                      # PreToolUse, matcher: Edit|Write|MultiEdit
│   └── security_reminder_hook.py       # 281 行 Python 脚本
└── README.md
```

**核心能力**：安全守护者。每当 Claude 尝试编辑文件时检查 9 种安全模式（命令注入、XSS、eval、pickle 反序列化等）。使用会话级去重避免重复警告，检测到问题时通过 `exit(2)` 阻止操作。

#### 8. code-review

```
code-review/
├── .claude-plugin/plugin.json
├── commands/code-review.md             # /code-review 编排脚本
├── agents/code-reviewer.md             # 5 视角审查代理
└── README.md
```

**核心能力**：最精妙的编排设计。`/code-review` 实现了 9 步流水线：

1. 检查是否有未提交的更改（Haiku 门控，快速失败）
2. 获取 diff 内容
3. 生成变更摘要（Sonnet）
4. 并行启动 5 个专业审查代理
5. 每个代理给每个发现项打 0-100 分
6. 只保留 ≥80 分的发现
7. 分组为 Critical（90-100）和 Important（80-89）
8. 并行验证发现项
9. 输出最终报告

这个**置信度评分过滤**机制是解决"AI 代码审查误报率高"问题的关键创新。

#### 9. feature-dev

```
feature-dev/
├── .claude-plugin/plugin.json
├── commands/feature-dev.md             # /feature-dev 7 阶段流程
├── agents/
│   ├── code-explorer.md
│   ├── code-architect.md
│   └── code-reviewer.md
└── README.md
```

**核心能力**：7 阶段引导式功能开发工作流：

| 阶段 | 名称 | 并行度 |
|------|------|--------|
| 1 | 需求发现 | 单线 |
| 2 | 代码探索 | 并行多个 code-explorer |
| 3 | 澄清问题 | 交互式 |
| 4 | 架构设计 | 并行多个 code-architect |
| 5 | 实现 | 需要用户批准 |
| 6 | 代码审查 | 并行多个 code-reviewer |
| 7 | 总结 | 单线 |

#### 10. ralph-wiggum

```
ralph-wiggum/
├── .claude-plugin/plugin.json
├── commands/
│   ├── ralph-loop.md                   # /ralph-loop
│   ├── cancel-ralph.md                # /cancel-ralph
│   └── help.md                        # /ralph-wiggum:help
├── hooks/
│   ├── hooks.json                      # Stop hook
│   └── stop-hook.sh                   # 178 行
├── scripts/setup-ralph-loop.sh         # 204 行
└── README.md
```

**核心能力**：自引用迭代循环系统。最有创意的插件之一：

1. `/ralph-loop` 创建状态文件（包含 max_iterations、current_iteration、completion_promise）
2. Claude 开始工作
3. 当 Claude 尝试停止时，Stop 钩子拦截退出
4. 钩子检查是否达到最大迭代次数
5. 未达到则返回 `"decision": "block"` 强制继续
6. Claude 被迫在同一任务上继续迭代

**技术细节**：
- YAML frontmatter 解析用 `sed`/`awk`
- 数字验证确保 current_iteration 和 max_iterations 合法
- JSONL transcript 通过 `jq` 读取
- `<promise>` 标签通过 Perl 正则提取
- 原子文件更新通过 `sed > tmp; mv` 实现

#### 11. pr-review-toolkit

```
pr-review-toolkit/
├── .claude-plugin/plugin.json
├── commands/review-pr.md               # /review-pr [aspects]
├── agents/
│   ├── comment-analyzer.md
│   ├── pr-test-analyzer.md
│   ├── silent-failure-hunter.md
│   ├── type-design-analyzer.md
│   ├── code-reviewer.md
│   └── code-simplifier.md
└── README.md
```

**核心能力**：6 维度 PR 审查套件，支持选择性执行：

```
/review-pr comments tests errors types code simplify
/review-pr all        # 运行全部
/review-pr tests      # 只运行测试分析
```

| 代理 | 专注维度 |
|------|----------|
| comment-analyzer | 代码注释质量 |
| pr-test-analyzer | 测试覆盖度 |
| silent-failure-hunter | 静默失败检测 |
| type-design-analyzer | 类型设计合理性 |
| code-reviewer | 通用代码质量 |
| code-simplifier | 代码简化机会 |

#### 12. hookify

```
hookify/
├── .claude-plugin/plugin.json
├── commands/
│   ├── hookify.md                      # /hookify（规则创建入口）
│   ├── list.md                         # /hookify:list
│   ├── configure.md                    # /hookify:configure
│   └── help.md                         # /hookify:help
├── agents/conversation-analyzer.md
├── skills/writing-rules/SKILL.md
├── hooks/
│   ├── hooks.json                      # 4 事件
│   ├── pretooluse.py
│   ├── posttooluse.py
│   ├── stop.py
│   └── userpromptsubmit.py
├── core/
│   ├── config_loader.py                # 298 行
│   └── rule_engine.py                  # 314 行
├── examples/                           # 4 个示例规则
└── README.md
```

**核心能力**：完整的动态规则引擎。用户可以用自然语言描述不希望 Claude 做的事情，hookify 通过 conversation-analyzer 代理分析会话，生成规则文件，然后规则引擎在运行时动态执行这些规则。

这是**"用 AI 来约束 AI"**的典型实现：
1. 用户抱怨"Claude 总是用 rm -rf"
2. `/hookify` 让 conversation-analyzer 分析会话
3. 生成规则文件 `.claude/hookify.dangerous-rm.local.md`
4. 下次 Claude 尝试 `rm -rf` 时被 PreToolUse 钩子阻止

#### 13. plugin-dev

```
plugin-dev/                             # 84 文件，无 plugin.json
├── commands/create-plugin.md           # 8 阶段创建向导
├── agents/
│   ├── agent-creator.md
│   ├── plugin-validator.md
│   └── skill-reviewer.md
├── skills/                             # 7 个完整技能
│   ├── hook-development/              # 钩子开发指南
│   ├── mcp-integration/               # MCP 集成指南
│   ├── plugin-structure/              # 插件结构指南
│   ├── plugin-settings/               # 设置系统指南
│   ├── command-development/           # 命令开发指南
│   ├── agent-development/             # 代理开发指南
│   └── skill-development/            # 技能开发指南
└── README.md
```

**核心能力**：插件开发的"瑞士军刀"。84 个文件，7 个专业技能覆盖插件开发的所有方面。`/create-plugin` 提供 8 阶段引导式工作流：

1. 需求收集（一次一个问题）
2. 确认设计方案
3. 创建目录结构
4. 开发组件
5. 代理创建（agent-creator）
6. 验证（plugin-validator）
7. 文档生成
8. 技能审查（skill-reviewer）

**注意**：这是唯一没有 `plugin.json` 的插件，可能是作为内嵌开发工具包而非标准插件来运作的。

---

## 九、跨插件架构模式

### 9.1 统一格式：Markdown + YAML Frontmatter

几乎所有组件（命令、代理、技能、设置文件）都采用相同格式：

```markdown
---
yaml: frontmatter
here: values
---

Markdown body here
```

这种统一性极大地降低了学习曲线。

### 9.2 最小权限原则

```yaml
# 大多数代理只有只读权限
tools:
  - Read
  - Grep
  - Glob
```

审查类代理一律**没有写权限**，只有创建类代理（agent-creator, plugin-validator）才被赋予 Write 或 Bash 工具。

### 9.3 并行子代理启动

```markdown
Launch ALL reviewers in PARALLEL using the Agent tool:
1. Agent 1 focuses on X
2. Agent 2 focuses on Y
3. Agent 3 focuses on Z
```

code-review、feature-dev、pr-review-toolkit 都使用这种模式，通过 Agent 工具同时启动多个子代理并行工作。

### 9.4 置信度评分过滤

```markdown
Score 0-100. Only report ≥80.
- 90-100: Critical
- 80-89: Important
```

解决 AI 代码审查误报率高的关键创新，被 code-review 和 pr-review-toolkit 共同采用。

### 9.5 SessionStart 上下文注入

```json
{"additionalContext": "Your behavioral instructions here..."}
```

explanatory-output-style 和 learning-output-style 都使用这种模式，在会话开始时通过钩子注入行为指令。

### 9.6 `.local.md` 状态文件

hookify 和 ralph-wiggum 都使用 `.claude/*.local.md` 文件存储运行时状态。`.local` 后缀暗示这些文件应该被 `.gitignore` 忽略，不应该提交到版本控制。

### 9.7 Shell 脚本输出 JSON

钩子脚本（Bash 或 Python）通过 stdout 输出 JSON 与 Claude Code 通信：

```bash
# Bash
cat << 'EOF'
{"additionalContext": "..."}
EOF
```

```python
# Python
import json
print(json.dumps({"permissionDecision": "deny", "reason": "..."}))
```

### 9.8 `${CLAUDE_PLUGIN_ROOT}` 路径可移植性

所有涉及路径引用的地方都使用 `${CLAUDE_PLUGIN_ROOT}` 变量而非硬编码路径，确保插件可以在任意位置工作。

---

## 十、企业级插件管理

### 10.1 信任管理

- `pluginTrustMessage`：自定义插件信任提示消息
- `strictKnownMarketplaces`：限制只从已知市场安装插件

### 10.2 插件控制

- **managed-disabled**：管理员可以禁用特定插件
- **force-enabled**：管理员可以强制启用特定插件

### 10.3 钩子来源追踪

权限提示中会显示钩子的来源（哪个插件），增强安全审计能力。

---

## 十一、插件系统演进时间线

| 版本 | 关键变更 |
|------|----------|
| v2.0.12 | 插件系统首次发布 |
| 后续版本 | 增加验证、市场改进 |
| — | `git-subdir` 源类型支持 |
| — | `${CLAUDE_PLUGIN_DATA}` 持久数据目录 |
| — | `/reload-plugins` 命令 |
| — | `InstructionsLoaded` 钩子事件 |
| v2.1.76 | `PostCompact`、`Elicitation` 钩子事件 |
| v2.1.78 | `effort`/`maxTurns`/`disallowedTools` 代理 frontmatter |
| v2.1.78 | `${CLAUDE_PLUGIN_DATA}` 持久化 + 卸载保护 |
| v2.1.78 | `StopFailure` 钩子事件 |
| v2.1.78 | `${CLAUDE_SKILL_DIR}` 变量 |

---

## 十二、核心设计洞察

### 12.1 "一切皆 Markdown" 的极简主义

整个插件系统最令人印象深刻的特征是**几乎不需要写任何代码**就可以创建功能强大的扩展。命令、代理、技能全部用 Markdown 定义，钩子通过简单脚本实现。这把 Claude 本身作为"运行时"，Markdown 成为了一种声明式编程语言。

### 12.2 分层复杂度

从只有一个 16 行 shell 脚本的 explanatory-output-style 到包含 84 个文件的 plugin-dev，插件系统展示了极好的**渐进式复杂度**——你可以从最简单的开始，按需增加复杂性。

### 12.3 AI 自我约束

hookify 和 security-guidance 展示了一个有趣的范式：**用 AI 来约束 AI 的行为**。通过钩子系统，人类可以定义规则来限制 Claude 的能力边界，这是一种"运行时对齐"机制。

### 12.4 命令即编排器

最复杂的命令（code-review, feature-dev）本质上是**编排器（Orchestrator）**——它们自身不做分析工作，而是协调多个专门化代理并行工作、收集结果、过滤汇总。这是一种非常自然的"分而治之"设计。

### 12.5 插件的两面性

插件系统同时服务于两个目标：
1. **给终端用户用**：安装插件获得新能力（如 code-review, commit-commands）
2. **让 AI 自己构建**：plugin-dev 让 Claude 自己创建新插件，形成自引用（self-referential）的能力扩展循环

---

## 十三、总结

Claude Code 的插件系统是一个**以 Markdown 为核心的声明式扩展框架**，通过约定优于配置的设计理念，让开发者（人类和 AI）都能轻松创建功能强大的扩展。它的 6 种组件类型覆盖了从用户交互（Commands）、智能分析（Agents）、知识管理（Skills）、行为控制（Hooks）、外部集成（MCP Servers）到状态管理（Settings）的完整能力光谱。

13 个官方插件展示了从最简单（一个 16 行脚本）到最复杂（84 文件开发工具包）的全范围实现，证明了这个框架的灵活性和表达能力。置信度评分过滤、并行子代理编排、Stop 钩子自引用循环等设计模式，展示了在 LLM 应用层的创新思考。
