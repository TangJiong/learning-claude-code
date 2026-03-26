# Claude Code Skill 系统深度分析

## 一、Skill 是什么？

Skill（技能）是 Claude Code 插件系统中的一种**模块化、自包含的知识扩展包**。它的核心理念是作为特定领域的"入职指南"（onboarding guide），将 Claude 从通用 Agent 转变为具备特定程序性知识的专业 Agent。

Skill 提供四类能力：
1. **专业工作流** — 特定领域的多步骤程序
2. **工具集成** — 特定文件格式或 API 的操作指南
3. **领域专业知识** — 公司特定知识、schema、业务逻辑
4. **捆绑资源** — 脚本、参考文档和模板等可复用资产

Skill 首次引入于 **v2.0.20**，CHANGELOG 中记录的原文只有一行：`Added support for Claude Skills`。

---

## 二、Skill 的定义方式

### 文件结构

每个 Skill 是一个独立目录，**必须**包含 `SKILL.md` 文件：

```
skill-name/
├── SKILL.md          # 必需：Skill 定义文件
├── scripts/          # 可选：可执行脚本（Python/Bash 等）
├── references/       # 可选：按需加载的参考文档
├── examples/         # 可选：工作示例
└── assets/           # 可选：模板、图片等输出资源
```

### SKILL.md 格式

```markdown
---
name: Skill Name          # 必需
description: 触发条件描述   # 必需：决定何时使用此 Skill
version: 0.1.0            # 可选
model: inherit            # 可选：指定执行模型 (v2.1.76 修复)
context: fork             # 可选：在 forked sub-agent 中运行 (v2.1.0)
agent: <agent-type>       # 可选：指定 agent 类型 (v2.1.0)
allowed-tools:            # 可选：限制可用工具 (v2.1.0, 支持 YAML 列表)
  - Read
  - Write
  - Grep
hooks:                    # 可选：Skill 级别的 hooks 定义 (v2.1.0)
  PreToolUse: [...]
---

Skill 的详细指导内容...
```

`description` 字段是最关键的——它**决定了 Claude 何时使用这个 Skill**。要求第三人称描述，包含具体的触发短语：

```yaml
# ✅ 好的 description
description: This skill should be used when the user asks to "create a hook", 
  "add a PreToolUse hook", "validate tool use", or mentions hook events.

# ❌ 差的 description
description: Provides hook guidance.  # 太模糊，没有触发短语
```

---

## 三、核心设计原则——渐进式披露（Progressive Disclosure）

这是 Skill 系统**最精妙的设计**。Skill 使用三级加载系统来高效管理上下文窗口：

| 层级 | 内容 | 加载时机 | 大小建议 |
|------|------|----------|----------|
| **Level 1: 元数据** | `name` + `description` | **始终在上下文中** | ~100 词 |
| **Level 2: SKILL.md body** | 核心指导 | **当 Skill 被触发时** | <5,000 词（建议 1,500-2,000） |
| **Level 3: 捆绑资源** | scripts/, references/, assets/ | **Claude 按需加载** | 无限制* |

\*scripts 可以直接执行而不读入上下文窗口。

这意味着：
- 10 个 Skill 只占用 ~1000 词（10 × 100 词元数据）的常驻上下文
- 只有被触发的 Skill 才消耗 ~2000 词
- 详细参考资料只在真正需要时才加载

---

## 四、Skill 的加载与激活机制

### 存放位置（三种来源）

1. **项目级 Skill**：`.claude/skills/skill-name/SKILL.md`
2. **用户级 Skill**：`~/.claude/skills/skill-name/SKILL.md`
3. **插件 Skill**：`plugin-name/skills/skill-name/SKILL.md`

### 自动发现机制

Claude Code 在启动时自动发现 Skill：

```
启动 → 扫描 skills/ 目录 → 查找含 SKILL.md 的子目录 → 解析 YAML frontmatter → 注册 Level 1 元数据
```

关键细节：
- **Skill 不需要在 `plugin.json` 中显式声明**（查看所有 12 个 `plugin.json`，没有一个包含 skills 字段）
- 完全依赖**自动发现**（约定优于配置）
- v2.1.69 修复：嵌套 skill 发现不再从 gitignored 目录（如 `node_modules`）加载

### 热重载（v2.1.0+）

从 v2.1.0 开始，Skill 支持**自动热重载**：

> Added automatic skill hot-reload - skills created or modified in `~/.claude/skills` or `.claude/skills` are now immediately available without restarting the session

### 在 System Prompt 中的位置

在五层架构中，Skill 属于 **Layer 4: 动态上下文注入**：

```
Layer 4 注入内容：
├── CLAUDE.md (项目级规范)
├── 自动记忆 (跨会话)
├── SessionStart Hook 的 additionalContext
├── Plugin Skills/Agents 定义    ← Skill 元数据始终在此
└── 用户权限规则
```

---

## 五、Skill 的触发与执行流程

```
用户发送消息
    │
    ▼
Claude 接收消息 + Level 1 元数据（所有 Skill 的 name + description）
    │
    ▼
Claude 判断："这个任务匹配哪个 Skill 的 description？"
    │
    ├── 匹配到 → 加载 Level 2（SKILL.md body 注入上下文）
    │                │
    │                ▼
    │            Claude 根据 SKILL.md 指导执行任务
    │                │
    │                ├── 需要详细信息 → 读取 references/ (Level 3)
    │                ├── 需要执行脚本 → 运行 scripts/ (Level 3)
    │                └── 需要模板/资源 → 使用 assets/ (Level 3)
    │
    └── 不匹配 → 使用通用能力处理
```

### 高级执行模式

- **`context: fork`**（v2.1.0）：在 forked sub-agent 上下文中运行，隔离上下文
- **`model: sonnet/opus/haiku`**：指定不同模型执行
- **`allowed-tools`**：限制 Skill 可用工具（受 managed policy 约束）
- **`hooks`**：Skill 可以定义自己的 PreToolUse/PostToolUse/Stop hooks

---

## 六、Skill 的类型分类

从仓库中的 10 个 SKILL.md 实例看，可以归为以下几类：

| 类型 | 特征 | 示例 |
|------|------|------|
| **知识型** | 纯 SKILL.md，无额外资源 | `frontend-design`（42行，纯美学指导） |
| **迁移型** | SKILL.md + references/ | `claude-opus-4-5-migration`（模型迁移+prompt调整） |
| **工具型** | 带 scripts/ 验证工具 | `hook-development`（700行 + 3 references + 3 examples + 3 scripts） |
| **行为规则型** | 教特定语法 | `writing-rules`（hookify 规则语法） |
| **元 Skill** | 教你创建 Skill | `skill-development`（638行，完整创建方法论） |
| **内置 Skill** | 平台级 Skill | `/claude-api`（v2.1.69，使用 Anthropic SDK） |

### 典型实例对比

**极简 Skill** — `frontend-design`：

```
frontend-design/
└── SKILL.md    (42 行, ~850 词)
```

只有设计美学指导，无脚本资源。

**完整工具 Skill** — `hook-development`：

```
hook-development/
├── SKILL.md           (713 行, ~3000 词 核心指导)
├── references/
│   ├── patterns.md    (常见 Hook 模式)
│   ├── advanced.md    (高级技巧)
│   └── migration.md   (迁移指南)
├── examples/
│   ├── validate-write.sh
│   ├── validate-bash.sh
│   └── load-context.sh
└── scripts/
    ├── validate-hook-schema.sh
    ├── test-hook.sh
    └── hook-linter.sh
```

完整演示了渐进式披露的最佳实践。

---

## 七、Skill 与 Plugin 的关系

Skill 是 **Plugin 的四大组件之一**：

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json      # 插件清单（仅需 name 字段）
├── commands/             # 斜杠命令
├── agents/               # 子代理
├── skills/               # ← Skill 目录
│   └── skill-name/
│       └── SKILL.md
├── hooks/                # 事件处理器
└── .mcp.json             # MCP 服务器
```

### 组件间协作模式

- **命令可以引用 Skill**：在命令中提及 Skill 名称来触发 Skill 知识
- **Agent 可以声明前置 Skill**：通过 `skills` frontmatter 字段自动加载 Skill（v2.1.0+，CHANGELOG: "Added skills frontmatter field to declare skills to auto-load for subagents"）
- **Skill 可以有自己的 hooks**（v2.1.0: "Added hooks support for skill and slash command frontmatter"）

---

## 八、Skill 的版本演进历程

| 版本 | 里程碑 |
|------|--------|
| v2.0.20 | 🎉 首次引入 Skill 支持 |
| v2.1.0 | 热重载、`context: fork`、`agent` 字段、`hooks` 支持、`allowed-tools` YAML 列表 |
| v2.1.0+ | Skills 作为独立分类显示在上下文可视化中 |
| v2.1.0+ | 插件名显示在 Skill 描述和 `/skills` 菜单中 |
| v2.1.59 | `${CLAUDE_SESSION_ID}` 变量可用 |
| v2.1.65 | `CLAUDE_CODE_SIMPLE` 模式下剥离 Skill |
| v2.1.69 | `${CLAUDE_SKILL_DIR}` 变量、`/claude-api` 内置 Skill、嵌套发现安全修复 |
| v2.1.72 | Skill `allowed-tools` 修复为正确应用于工具调用 |
| v2.1.74 | 无需权限审批的 Skill（无额外权限或 hooks） |
| v2.1.76 | `model:` frontmatter 修复、修复 1M 上下文调用 |
| v2.1.77 | `claude plugin validate` 支持校验 Skill frontmatter |
| v2.1.78 | `--worktree` 正确加载 skills |

---

## 九、运行时实现说明

**重要发现**：该仓库是 Claude Code 的**开源插件/示例仓库**，核心的 TypeScript 运行时实现代码（Skill 加载器、discovery 引擎、system prompt 拼接逻辑）**并不在此仓库中**（搜索所有 `.ts` 文件，没有一个包含 "skill" 关键词）。Skill 系统的运行时实现是编译后的闭源代码。

但通过 SKILL.md 实例、CHANGELOG 和开发文档，我们可以推断出完整的运行时行为：

```
┌────────────────────────────────────────────────┐
│            Claude Code Runtime (闭源)           │
│                                                │
│  ┌──────────────┐   ┌──────────────────────┐  │
│  │ Skill Loader │   │ System Prompt Builder │  │
│  │              │   │                      │  │
│  │ 1. 扫描目录  │──▶│ 注入 Level 1 元数据   │  │
│  │ 2. 解析 YAML │   │ (name + description) │  │
│  │ 3. 注册元数据│   │                      │  │
│  │ 4. 监听变更  │   │ 触发时注入 Level 2   │  │
│  │   (热重载)   │   │ (SKILL.md body)      │  │
│  └──────────────┘   └──────────────────────┘  │
│                                                │
│  ┌──────────────┐   ┌──────────────────────┐  │
│  │ FSWatcher    │   │ Permission Engine    │  │
│  │              │   │                      │  │
│  │ 监控 skills/ │   │ allowed-tools 校验   │  │
│  │ 目录变化     │   │ managed policy 约束  │  │
│  └──────────────┘   └──────────────────────┘  │
└────────────────────────────────────────────────┘

┌────────────────────────────────────────────────┐
│        本仓库内容 (开源)                        │
│                                                │
│  plugins/                                      │
│  ├── frontend-design/skills/...  (实际 Skill)  │
│  ├── hookify/skills/...          (实际 Skill)  │
│  ├── plugin-dev/skills/...       (开发指南)    │
│  └── ...                                       │
└────────────────────────────────────────────────┘
```

---

## 十、设计精髓总结

1. **约定优于配置**：`SKILL.md` 就是 Skill 本身，无需注册或声明
2. **渐进式披露**：三级加载把上下文开销从"全部加载"降到"按需加载"
3. **Description 即触发器**：LLM 自主决定何时使用 Skill，而非硬编码规则
4. **自我描述**：Skill 的说明写给另一个 Claude 实例读，是"AI 给 AI 写的入职指南"
5. **热重载**：修改即生效，开发体验流畅
6. **安全约束**：`allowed-tools` 不能绕过 managed policy，sandbox 模式下禁止写入 `.claude/skills/`
