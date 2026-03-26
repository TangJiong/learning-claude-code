# Claude Code System Prompt 架构深度分析

## 一、核心设计理念

Claude Code 的 System Prompt **不是静态文本**，而是由 **110+ 个片段通过 JS 模板字面量动态条件拼接** 组成。这意味着不同场景下 Claude 收到的 prompt 可能完全不同——取决于可用工具集、已装插件、项目配置。

---

## 二、五层架构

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

---

## 三、各层详解

### Layer 1: Model Context

提供给模型的环境感知信息，让 Claude 了解当前运行上下文：

| 信息 | 说明 |
|------|------|
| 模型 ID & 名称 | 如 `claude-opus-4-20250918` |
| 当前工作目录 (CWD) | 项目根路径 |
| 操作系统 & 平台 | macOS / Linux / Windows |
| 当前日期 & 时间 | 用于时间感知判断 |
| Git 状态 | 当前分支、修改状态 |
| Claude Code 版本号 | 用于版本兼容判断 |

### Layer 2: 核心 System Prompt

定义 Claude Code 的身份和行为准则：

**身份定义**：
```
"You are an interactive CLI tool that helps users with software engineering tasks..."
```

**任务执行原则**：
1. 搜索代码 → 理解结构
2. 实现修改
3. 验证正确性
4. 运行 Lint/Tests

**工具使用策略**：
- 偏好 `Write/Edit` 而非 `Bash` 写文件
- 偏好 `Glob` 发现文件而非 `ls`
- 尽可能减少工具调用次数

**输出效率**：
- 极度简洁，通常少于 4 行
- 避免重复已知信息
- 使用代码块而非描述

**安全约束**：
- 不引入 SQL 注入、XSS 等漏洞
- 不修改不理解的代码
- 仅协助防御性安全任务

### Layer 3: 工具定义

**条件插入机制**：

```javascript
// 伪代码 — 工具定义的条件拼接
${AvailableTools.has('Read') ? readToolSchema : ''}
${AvailableTools.has('Write') ? writeToolSchema : ''}
${AvailableTools.has('Edit') ? editToolSchema : ''}
${AvailableTools.has('Bash') ? bashToolSchema : ''}
${AvailableTools.has('TodoWrite') ? todoWriteSchema : ''}
${AvailableTools.has('Task') ? taskToolSchema : ''}
${AvailableTools.has('WebSearch') ? webSearchSchema : ''}
// ... 18+ 内置工具
${mcpTools.map(t => t.schema).join('\n')}  // MCP 外部工具
```

**关键设计**：工具并非总是全部可用。根据以下因素动态变化：
- 权限设置（`permissions.deny` 可移除工具）
- 沙盒配置（沙盒模式下限制 Bash）
- 插件安装（MCP 工具按需加载）
- Agent 类型（子代理可能拥有受限工具集）

### Layer 4: 动态上下文注入

这是最灵活的一层，内容完全由项目和用户配置决定：

```javascript
// 伪代码 — Layer 4 的异步加载
${await loadClaudeMd()}              // CLAUDE.md 规范
${await loadMemories()}              // 自动记忆
${await runSessionStartHooks()}      // Hook 注入的 additionalContext
${await loadPluginSkills()}          // 插件技能定义
${await loadPluginAgents()}          // 插件 Agent 定义
${userPermissionRules}               // 用户权限规则
```

**注入来源**：

| 来源 | 机制 | 示例 |
|------|------|------|
| CLAUDE.md | 文件加载 | 编码标准、架构说明 |
| Auto-Memory | 存储加载 | 调试经验、命令偏好 |
| SessionStart Hook | `additionalContext` | 教学模式、学习模式 |
| Plugin Skills | SKILL.md 扫描 | Hook 开发指南、MCP 集成 |
| Plugin Agents | agents/*.md 扫描 | code-reviewer、test-generator |
| 用户权限 | settings.json | allow/ask/deny 规则 |

### Layer 5: 用户消息 + 对话历史

- 用户自然语言指令或斜杠命令
- 历史对话上下文（持续会话）
- 工具调用结果
- System Reminder（回合间注入）

---

## 四、System Reminder 机制

System Reminder 不属于初始 System Prompt，而是**在每个工具执行后动态注入到消息历史**中：

### 4.1 Reminder 类型

| 类型 | 内容 | 目的 |
|:-----|:-----|:-----|
| **TODO 列表状态** | 当前任务进度和待办项 | 防止模型在长对话中遗忘目标 |
| **文件修改通知** | Git 状态变化、新增诊断 | 保持对代码库当前状态的感知 |
| **Hook 结果反馈** | 成功/失败/阻塞 + additionalContext | 将 Hook 信息传递给模型 |
| **Token 用量警告** | 上下文压缩通知、预算限制 | 触发 Compressor |
| **计划模式提醒** | 当前处于哪个阶段 | 约束模型在计划模式下的行为 |

### 4.2 注入位置

System Reminder 作为工具结果之后的附加消息注入，让模型在每个回合都能"回忆"当前状态：

```typescript
// 伪代码
for (const call of toolCalls) {
  await runHook('PreToolUse', call);
  const result = await executeTool(call);
  await runHook('PostToolUse', call, result);
  messages.push(toolResult(call.id, result));
}

// 注入 System Reminder
injectSystemReminders(messages);  // ← 这里
```

---

## 五、Agent System Prompt 设计模式

Claude Code 的插件系统提供了 4 种 Agent System Prompt 设计模式：

### 5.1 Pattern 1: 分析型 Agent (Analysis)

```markdown
You are an expert [domain] analyzer specializing in [analysis type].

**Your Core Responsibilities:**
1. Thoroughly analyze [what] for [issues]
2. Identify [patterns/problems]
3. Provide actionable recommendations

**Analysis Process:**
1. Gather Context → 2. Initial Scan → 3. Deep Analysis →
4. Synthesize Findings → 5. Prioritize → 6. Generate Report

**Quality Standards:**
- Every finding includes file:line reference
- Issues categorized by severity (critical/major/minor)
- Recommendations are specific and actionable

**Output Format:**
## Summary → ## Critical Issues → ## Major Issues → ## Recommendations
```

### 5.2 Pattern 2: 生成型 Agent (Generation)

```markdown
You are an expert [domain] engineer specializing in creating [output type].

**Generation Process:**
1. Understand Requirements → 2. Gather Context →
3. Design Structure → 4. Generate Content →
5. Validate → 6. Document

**Quality Standards:**
- Follows project conventions (check CLAUDE.md)
- Includes error handling
- Well-documented and clear
```

### 5.3 Pattern 3: 验证型 Agent (Validation)

```markdown
You are an expert [domain] validator specializing in ensuring [quality aspect].

**Validation Process:**
1. Load Criteria → 2. Scan Target → 3. Check Rules →
4. Collect Violations → 5. Assess Severity → 6. Determine Result

**Output Format:**
## Validation Result: [PASS/FAIL]
## Violations Found: [count]
```

### 5.4 Pattern 4: 编排型 Agent (Orchestration)

```markdown
You are an expert [domain] orchestrator specializing in coordinating [workflow].

**Orchestration Process:**
1. Plan → 2. Prepare → 3. Execute Phases →
4. Monitor → 5. Verify → 6. Report
```

### 5.5 统一结构

每种模式都遵循：
```
角色定义 → 核心职责 → 执行过程(步骤) → 质量标准 → 输出格式 → 边缘情况处理
```

### 5.6 长度指南

| 级别 | 字数 | 包含内容 |
|------|------|---------|
| **最小可行** | ~500 词 | 角色 + 3 职责 + 5 步骤 + 输出格式 |
| **标准** | ~1000-2000 词 | + 质量标准 + 3-5 边缘情况 |
| **综合** | ~2000-5000 词 | + 示例 + 多输出格式 |
| **避免** | >10000 词 | 收益递减 |

---

## 六、Agent 创建系统提示词

Claude Code 内部用于 Agent 生成功能的精确系统提示词：

### 6.1 角色定位

```
You are an elite AI agent architect specializing in crafting 
high-performance agent configurations.
```

### 6.2 创建流程

1. **Extract Core Intent** — 识别基本目的、关键职责、成功标准
2. **Design Expert Persona** — 创建令人信服的专家身份
3. **Architect Comprehensive Instructions** — 开发全面的行为指令
4. **Optimize for Performance** — 包含决策框架和质量控制
5. **Create Identifier** — 设计简洁描述性标识符
6. **Example Descriptions** — 提供使用示例

### 6.3 输出格式

```json
{
  "identifier": "code-reviewer",
  "whenToUse": "Use this agent when...",
  "systemPrompt": "You are an expert..."
}
```

### 6.4 关键约束

- 代码审查 Agent 默认审查**最近编写的代码**而非整个代码库
- 明确引用 CLAUDE.md 上下文
- 包含主动使用（proactive usage）示例

---

## 七、Opus 4.5 迁移提示词片段

这 5 个修补片段展示了 System Prompt 微调的精细程度，仅在用户报告特定问题时应用：

### 7.1 工具过度触发

**问题**：为防止 undertriggering 而使用的强调语言导致 Opus 4.5 过度触发。

**修复**：将激进语言替换为正常表述

| Before | After |
|--------|-------|
| `CRITICAL: You MUST use this tool when...` | `Use this tool when...` |
| `ALWAYS call the search function before...` | `Call the search function before...` |
| `You are REQUIRED to...` | `You should...` |
| `NEVER skip this step` | `Don't skip this step` |

### 7.2 过度工程化

**问题**：Opus 4.5 可能创建额外文件、添加不必要的抽象。

**修复片段**：
```
- Avoid over-engineering. Only make changes that are directly requested.
- Don't add features, refactor code, or make "improvements" beyond what was asked.
- Don't add error handling for scenarios that can't happen.
- Don't create helpers or abstractions for one-time operations.
```

### 7.3 代码探索不足

**问题**：Opus 4.5 可能在未读代码的情况下提出方案。

**修复片段**：
```
ALWAYS read and understand relevant files before proposing code edits.
Do not speculate about code you have not inspected.
```

### 7.4 前端设计质量

**问题**：默认前端输出看起来通用（"AI slop" 美学）。

**修复片段**（使用 XML 标签包裹）：
```xml
<frontend_aesthetics>
You tend to converge toward generic, "on distribution" outputs.
In frontend design, this creates what users call the "AI slop" aesthetic.

Focus on:
- Typography: Choose fonts that are beautiful, unique, and interesting
- Color & Theme: Dominant colors with sharp accents
- Motion: Use animations for effects and micro-interactions
- Backgrounds: Create atmosphere and depth

Avoid:
- Overused font families (Inter, Roboto, Arial)
- Clichéd color schemes (purple gradients on white)
- Predictable layouts and component patterns
</frontend_aesthetics>
```

### 7.5 "thinking" 敏感性

**问题**：未启用 extended thinking 时，Opus 4.5 对 "think" 一词特别敏感。

**修复**：替换相关词汇

| Before | After |
|--------|-------|
| `think about` | `consider` |
| `think through` | `evaluate` |
| `think carefully` | `consider carefully` |
| `thinking` | `reasoning` / `considering` |

### 7.6 应用指南

1. **按需应用** — 仅在用户报告特定问题时使用
2. **融入现有结构** — 不要简单附加，而是编织进现有 prompt
3. **使用 XML 标签** — 如 `<coding_guidelines>`, `<tool_behavior>`
4. **匹配风格** — 简洁 prompt 精简片段，详细 prompt 保留完整
5. **逻辑放置** — 编码片段放在编码指令附近，工具指导放在工具定义附近

---

## 八、Prompt Cache 优化

### 8.1 核心策略

System Prompt 的设计考虑了 Anthropic API 的 prompt cache 机制：

- **静态内容靠前**：Layer 1-2 的内容在不同请求间保持稳定，利于缓存
- **动态内容靠后**：Layer 4-5 变化较多，放在末尾减少缓存失效
- **压缩保留图像**：改进压缩过程保留图像，以便复用 prompt cache

### 8.2 Token 节省

从 CHANGELOG 中的优化记录：

- 修复 skill listing 每次 `--resume` 被重复注入（节省 ~600 tokens）
- Token 估算修正防止过早压缩
- 进度消息在压缩中正确清理

---

## 九、110+ 片段的条件组装

### 9.1 组装方式

System Prompt 通过 JS 模板字面量（template literals）拼接：

```javascript
const systemPrompt = `
  ${getModelContext()}
  ${getCoreSystemPrompt()}
  ${condition1 ? fragment1 : ''}
  ${condition2 ? fragment2 : ''}
  // ... 110+ 条件片段
  ${await loadClaudeMd()}
  ${await loadMemories()}
  ${await runSessionStartHooks()}
  ${await loadPluginSkills()}
`;
```

### 9.2 条件类型

| 条件类型 | 示例 |
|---------|------|
| **工具可用性** | `AvailableTools.has('TodoWrite')` |
| **插件启用** | 插件 Skills/Agents 是否加载 |
| **权限配置** | 沙盒模式、权限级别 |
| **环境检测** | 远程运行、IDE 集成 |
| **会话状态** | 是否恢复会话、计划模式 |
| **项目配置** | CLAUDE.md 存在性 |

### 9.3 设计影响

条件组装带来两个关键后果：

1. **可变性**：两个不同项目的 Claude Code 收到的系统提示可能差异巨大
2. **可测试性**：可以通过控制条件来精确测试特定场景

---

## 十、写作风格指南

### 10.1 语气和语态

```
✅ You are responsible for...
✅ You will analyze...
✅ Your process should...

❌ The agent is responsible for...
❌ This agent will analyze...
❌ I will analyze...
```

### 10.2 清晰度和具体性

```
✅ Check for SQL injection by examining all database queries for parameterization
❌ Look for security issues

✅ Provide file:line references for each finding
❌ Show where issues are

✅ Categorize as critical (security), major (bugs), or minor (style)
❌ Rate the severity of issues
```

### 10.3 可操作的指令

```
✅ Read the file using the Read tool, then search for patterns using Grep
❌ Analyze the code

✅ Generate test file at test/path/to/file.test.ts
❌ Create tests
```

---

## 十一、关键设计洞察

1. **动态组装** — 110+ 片段条件拼接，而非单一静态文本
2. **五层分离** — 环境/行为/工具/上下文/对话各司其职
3. **条件注入** — 不同场景收到完全不同的 prompt
4. **回合刷新** — System Reminder 在每个工具调用后注入
5. **缓存友好** — 静态内容靠前，动态内容靠后
6. **模型适配** — 针对不同模型版本微调提示词（如 Opus 4.5 迁移片段）
7. **可扩展** — 插件通过 Hook 和 Skill 机制注入自定义 prompt
8. **安全内置** — 安全约束直接嵌入核心 System Prompt
9. **效率优先** — 输出极度简洁的指令减少 token 消耗
10. **人类可控** — CLAUDE.md 和 settings 提供用户级 prompt 定制
