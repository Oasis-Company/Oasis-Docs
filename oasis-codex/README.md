# oasis-codex

> **OMX (Oh My codeX)** -- OpenAI Codex CLI 的多智能体编排工作流层

[![TypeScript](https://img.shields.io/badge/TypeScript-91.3%25-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/oasis-codex)
[![Rust](https://img.shields.io/badge/Rust-4.8%25-000000?logo=rust&logoColor=white)](https://github.com/Oasis-Company/oasis-codex)
[![MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Oasis-Company/oasis-codex/blob/main/LICENSE)
[![Fork](https://img.shields.io/badge/Fork-of-oh-my-codex-informational)](https://github.com/Yeachan-Heo/oh-my-codex)
[![Version](https://img.shields.io/badge/v0.11.11-9333ea)](https://github.com/Oasis-Company/oasis-codex)

---

## 📋 项目概述

oasis-codex 是 **oh-my-codex (OMX)** 的 Oasis fork。OMX 是一个构建在 OpenAI Codex CLI 之上的**多智能体编排工作流层**，通过角色关键词（Role Keywords）、工作流技能（Workflow Skills）和持久化状态管理，将单个 Codex CLI 会话升级为一个完整的 AI 开发团队协作系统。

> 📌 **当前版本**: v0.11.11 | **上游提交数**: 1182+

## ✨ 核心功能

| 功能 | 描述 |
|------|------|
| 🎭 **角色关键词** | 通过 `$architect`、`$executor` 等关键词快速切换 AI 角色 |
| 🔧 **工作流技能** | `$plan`、`$ralph`、`$team` 等预设工作流编排 |
| 💾 **持久化状态** | `.omx/` 目录管理计划、日志和记忆 |
| 👥 **团队运行时** | tmux + git worktree 协调多 Agent 并行工作 |
| 📊 **Operator 面板** | `omx doctor`、`omx hud --watch`、`omx explore` |
| 🔌 **MCP SDK** | Model Context Protocol 工具扩展支持 |

## 🎭 角色关键词列表

| 关键词 | 角色 | 描述 |
|--------|------|------|
| `$architect` | 架构师 | 系统设计、技术选型、架构评审 |
| `$executor` | 执行者 | 代码实现、Bug 修复、重构 |
| `$reviewer` | 审查者 | Code Review、质量检查 |
| `$debugger` | 调试者 | 问题诊断、错误追踪 |
| `$deep-interview` | 深度面试官 | 深度需求分析、上下文挖掘 |
| `$researcher` | 研究员 | 技术调研、方案对比 |
| `$writer` | 文档作者 | 文档编写、README 生成 |

## 🔧 工作流技能详解

### `$plan` -- 项目规划

```bash
$plan "Build a REST API with authentication"
```
生成完整的项目计划，包括架构设计、任务分解和里程碑。

### `$ralph` -- 拉尔夫模式

```bash
$ralph "Refactor the database layer"
```
系统化的重构工作流，自动分析影响范围并生成重构计划。

### `$team` -- 团队协作

```bash
$team "Implement user authentication and dashboard"
```
启动多 Agent 团队模式，自动分配任务给不同角色的 Agent。

### `$deep-interview` -- 深度需求分析

```bash
$deep-interview "We need a real-time notification system"
```
通过多轮对话深入挖掘需求，生成详细的需求文档。

## 📂 .omx/ 目录结构

```
.omx/
├── plan.md               # 当前项目计划
├── memory/               # 持久化记忆
│   ├── context.md        # 上下文快照
│   └── decisions.md      # 关键决策记录
├── logs/                 # 会话日志
│   └── session-*.log     # 各会话的完整日志
├── state.json            # 当前状态（进度、任务等）
└── config/               # OMX 配置
    └── roles/            # 自定义角色定义
```

## 🛠 技术栈

| 技术 | 占比 | 用途 |
|------|------|------|
| TypeScript | 91.3% | 核心框架，CLI 工具 |
| Rust | 4.8% | 性能关键模块 |
| Node.js | -- | 运行时环境 |
| tmux | -- | 多 Agent 会话管理 |
| git worktree | -- | 多分支并行开发 |
| MCP | -- | 工具扩展协议 |

## 📦 安装指南

```bash
# 1. 安装 OpenAI Codex CLI
npm install -g @openai/codex

# 2. 安装 OMX
npm install -g oh-my-codex

# 3. 初始化 OMX
omx setup

# 4. 配置 API Key
export OPENAI_API_KEY="sk-your-key-here"
```

## 🚀 快速开始

```bash
# 启动 OMX（高自主模式）
omx --madmax --high

# 使用角色关键词
$architect Design a microservices architecture for our platform

# 使用工作流技能
$plan "Build a real-time chat application"

# 查看系统状态
omx doctor

# 启动 HUD 监控
omx hud --watch
```

## 🔧 常见操作

| 命令 | 用途 |
|------|------|
| `omx setup` | 初始化 OMX 配置 |
| `omx doctor` | 检查系统健康状态 |
| `omx hud --watch` | 实时监控 Agent 活动 |
| `omx explore` | 浏览项目上下文 |
| `omx status` | 查看当前任务进度 |
| `omx reset` | 重置当前会话状态 |

## 👥 团队运行时

OMX 的团队模式通过 tmux 和 git worktree 实现多 Agent 并行工作：

```
┌─────────────────────────────────────────────┐
│              OMX Team Runtime                │
│                                              │
│  tmux session                                │
│  ├── window-0: $architect (设计)            │
│  ├── window-1: $executor (实现)              │
│  ├── window-2: $reviewer (审查)              │
│  └── window-3: $debugger (调试)              │
│                                              │
│  git worktree                                │
│  ├── main/         (主分支)                  │
│  ├── feat-auth/    (认证功能)                │
│  └── feat-api/     (API 开发)               │
└─────────────────────────────────────────────┘
```

## 🌿 与 Oasis 生态关系

oasis-codex 是 Oasis 开发工具链的核心组件：

| 关联项目 | 关系 |
|----------|------|
| [oasis-claw-code](https://github.com/Oasis-Company/oasis-claw-code) | Claw Code 可作为 OMX 的 Agent 运行时 |
| [ASI-Evolve](https://github.com/Oasis-Company/ASI-Evolve) | OMX 工作流编排 ASI 的研究循环 |
| [AgentSociety](https://github.com/Oasis-Company/AgentSociety) | 多 Agent 模式参考 |
| [Oasis-Standard](https://github.com/Oasis-Company/Oasis-Standard) | OMX 生成的代码遵循 Oasis 标准 |
| [QueueDesk](https://github.com/Oasis-Company/QueueDesk) | 使用 OMX 辅助开发迭代 |

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/oasis-codex)
- ⬆️ [Upstream: oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)
- 📄 [License: MIT](https://github.com/Oasis-Company/oasis-codex/blob/main/LICENSE)
