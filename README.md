# 终端编程助手 · 终端 AI 编程 Agent

一个跑在终端里的 AI coding agent（Python + Textual TUI）：多轮对话、工具调用、读写文件、
执行命令、检索代码、管理任务、拉起子 Agent 与团队协作，自带权限审批与沙箱隔离。

- **Agent 运行时**：流式输出 + 工具调用循环，多工具并行、失败重试、token 用量统计、会话恢复；兼容 OpenAI / Anthropic 协议
- **20+ 内置工具**：Bash、Read / Write / Edit、Glob、Grep、Diff、任务清单、AskUser、技能加载 / 安装、子 Agent、Worktree、团队消息等
- **权限与沙箱**：Default / AcceptEdits / Plan / Bypass 四种模式 + 规则引擎 + 危险命令识别；Linux bubblewrap / macOS Seatbelt 隔离
- **上下文管理**：超长工具结果落盘回传预览，上下文达阈值自动压缩摘要并保存恢复快照；项目指令、自动记忆、会话持久化
- **扩展机制**：生命周期 Hooks（PreToolUse / PostToolUse / PreSend / 权限请求 / 压缩等）、Skills、MCP 动态接入
- **多 Agent 协作**：子 Agent + 团队模式（Coordinator / 邮箱 / 共享任务 / 成员注册），支持 tmux / iTerm2 / 同进程拉起，配合 Git Worktree 隔离工作区

## 技术栈

Python 3.11+ · Textual（TUI）· asyncio · Anthropic / OpenAI SDK · MCP · Git Worktree · Bubblewrap / Seatbelt

## 安装与运行

```bash
uv sync
cp .coding_agent/config.yaml.example .coding_agent/config.yaml   # 填 provider 与 api_key
uv run coding-agent
```

或安装为可执行命令：

```bash
pip install -e .
coding-agent
```

### 配置

`.coding_agent/config.yaml`（示例见 `.coding_agent/config.yaml.example`）：

```yaml
providers:
  - name: anthropic-official
    protocol: anthropic
    base_url: https://api.anthropic.com
    api_key: "your-api-key-here"
    model: claude-sonnet-4-20250514
    thinking: true

permission_mode: default

mcp_servers:
  - name: context7
    command: npx
    args: ["-y", "@upstash/context7-mcp"]
```

`protocol` 支持 `anthropic` / `openai`，任何 OpenAI 兼容端点（DeepSeek、通义、本地 vLLM / Ollama）都能接。
`permission_mode` 可选 `default` / `accept_edits` / `plan` / `bypass`。
`enable_coordinator_mode: true` 时 Team Lead 只做调度、不直接写代码。

## 目录结构

| 路径 | 说明 |
|---|---|
| `coding_agent/agent.py` | Agent 主循环：流式输出、工具分发、重试与中断 |
| `coding_agent/tools/` | 内置工具与实现（Bash / 文件 / 搜索 / 任务 / 技能 / 子 Agent / 团队 / Worktree） |
| `coding_agent/permissions/` | 权限模式、规则校验、危险命令、沙箱（bubblewrap / seatbelt） |
| `coding_agent/context/` | 上下文窗口、压缩摘要、恢复快照 |
| `coding_agent/memory/` | 项目指令与自动记忆 |
| `coding_agent/hooks/` | 生命周期 Hook 引擎与事件 |
| `coding_agent/mcp/` | MCP Client 管理与工具发现 |
| `coding_agent/agents/`、`coding_agent/teams/` | 子 Agent、Coordinator、团队消息与任务 |
| `coding_agent/skills/` | Skill 加载与安装 |
| `coding_agent/worktree/` | Git Worktree 隔离 |
| `coding_agent/commands/` | 斜杠命令（clear / compact / help / mcp / memory / permission 等） |
| `tests/` | 28 个测试文件、572 个测试函数 |

## 测试

```bash
uv run pytest -q
```

## 说明

- 工具结果超过阈值会写入磁盘并回传预览，避免长输出撑爆上下文
- 高危命令与写操作走权限确认；Bypass 模式仅建议在隔离环境使用
- 会话、记忆、日志都落在 `.coding_agent/` 下（默认不提交）
