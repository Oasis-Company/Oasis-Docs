# oasis-claw-code

> **Claw Code 清洁室重写** -- Rust + Python 双语言 Agent 编排运行时，MCP + LSP 原生支持

[![Rust](https://img.shields.io/badge/Rust-92.9%25-000000?logo=rust&logoColor=white)](https://github.com/Oasis-Company/oasis-claw-code)
[![Python](https://img.shields.io/badge/Python-7.1%25-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/oasis-claw-code)
[![Fork](https://img.shields.io/badge/Fork-of-claw-code-informational)](https://github.com/ultraworkers/claw-code)

---

## 📋 项目概述

oasis-claw-code 是 **Claw Code** 的清洁室重写（Clean-Room Rewrite）版本。Claw Code 是一个开源的 Agent 编排运行时（Agent Harness），提供 MCP（Model Context Protocol）工具编排、插件系统和交互式 REPL。

Oasis Company 的清洁室重写将核心架构迁移到 **Rust**，以获得更好的性能、内存安全和并发能力，同时保留 **Python** 工作区用于快速原型和脚本集成。

## 🏗 项目背景：清洁室重写动机

| 动机 | 说明 |
|------|------|
| **性能** | Rust 原生性能，消除 Python GIL 瓶颈 |
| **内存安全** | Rust 所有权系统保证无数据竞争 |
| **并发** | async/await 原生支持高并发 Agent 调度 |
| **类型安全** | 强类型系统减少运行时错误 |
| **部署简化** | 单一二进制文件，无 Python 运行时依赖 |
| **LSP 支持** | 原生 Language Server Protocol 集成 |

## 🦀 Rust 架构：7 个 Crate 详解

```
oasis-claw-code/
├── crates/
│   ├── api-client/          # API 客户端
│   ├── runtime/             # 运行时核心
│   ├── tools/               # 工具系统
│   ├── commands/            # 命令系统
│   ├── plugins/             # 插件框架
│   ├── compat-harness/      # 兼容性适配层
│   ├── claw-cli/            # CLI 入口
│   ├── server/              # HTTP 服务器
│   └── lsp/                 # LSP 实现
├── python/                   # Python 工作区
└── Cargo.toml               # Rust 工作空间配置
```

### 各 Crate 详解

| Crate | 职责 | 关键依赖 |
|-------|------|----------|
| **api-client** | LLM API 调用客户端（OpenAI、Anthropic 等） | reqwest, serde |
| **runtime** | Agent 运行时核心 -- 生命周期管理、消息循环、状态机 | tokio, async-trait |
| **tools** | 内置工具集 -- 文件操作、Shell 执行、代码搜索 | tokio, serde_json |
| **commands** | CLI 命令解析与路由 | clap |
| **plugins** | 插件加载、注册和生命周期管理 | libloading, serde |
| **compat-harness** | 与上游 claw-code 的兼容性适配层 | -- |
| **claw-cli** | 终端 CLI 入口，交互式 REPL | crossterm, rustyline |
| **server** | Axum HTTP 服务器，提供 REST/WebSocket API | axum, tower |
| **lsp** | Language Server Protocol 实现，IDE 集成 | tower-lsp |

### 架构图

```
┌──────────────────────────────────────────────────────┐
│                   claw-cli (REPL)                     │
│                        │                              │
│              ┌─────────┴─────────┐                   │
│              │      runtime       │                   │
│              │  (Agent 生命周期)  │                   │
│              └─────────┬─────────┘                   │
│                        │                              │
│         ┌──────────────┼──────────────┐             │
│         │              │              │              │
│    ┌────┴────┐   ┌────┴────┐   ┌────┴────┐        │
│    │  tools   │   │ plugins │   │api-client│        │
│    └─────────┘   └─────────┘   └─────────┘        │
│         │              │              │              │
│    ┌────┴──────────────┴──────────────┴────┐        │
│    │           server (Axum HTTP)          │        │
│    └───────────────────────────────────────┘        │
│                        │                              │
│              ┌─────────┴─────────┐                   │
│              │    lsp (LSP)       │                   │
│              └───────────────────┘                   │
└──────────────────────────────────────────────────────┘
```

## 🐍 Python 工作区

Python 工作区提供快速原型和脚本集成能力：

```
python/
├── src/
│   ├── main.py           # Python 入口
│   └── plugins/          # Python 插件
└── pyproject.toml
```

```bash
# Python 工作区使用
python3 -m src.main summary

# 作为 Rust 运行时的插件
# Python 脚本可通过 plugins crate 加载
```

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| Rust | 核心运行时（92.9%） |
| Python | 脚本与插件（7.1%） |
| Tokio | 异步运行时 |
| Axum | HTTP 服务器 |
| Tower-LSP | Language Server Protocol |
| Clap | CLI 参数解析 |
| MCP | Model Context Protocol |
| serde | 序列化/反序列化 |

## 📦 快速开始

### Rust 构建

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/oasis-claw-code.git
cd oasis-claw-code

# 2. 构建 Release 版本
cargo build --release

# 3. 运行
./target/release/claw-cli

# 4. 启动 HTTP 服务器
./target/release/claw-cli serve --port 8080
```

### Python 使用

```bash
# 安装 Python 依赖
pip install -e python/

# 运行 Python 入口
python3 -m src.main summary
```

## 🔄 一致性检查点

清洁室重写过程中，通过 `compat-harness` crate 确保与上游 claw-code 的行为一致性：

| 检查项 | 说明 |
|--------|------|
| **API 兼容** | 工具调用接口与上游一致 |
| **协议兼容** | MCP 消息格式完全兼容 |
| **行为等价** | 相同输入产生相同输出 |
| **性能基准** | Rust 版本性能不低于上游 |

## 🔗 与 oh-my-codex 集成

oasis-claw-code 可作为 [oasis-codex (OMX)](https://github.com/Oasis-Company/oasis-codex) 的底层 Agent 运行时：

```bash
# 在 OMX 中配置 claw-code 作为运行时
omx config set runtime claw-code
omx config set runtime.path ./target/release/claw-cli

# 启动 OMX 团队模式，底层使用 claw-code 运行时
$team "Build the authentication module"
```

| OMX 层 | Claw Code 层 | 说明 |
|--------|-------------|------|
| 角色关键词 | Agent 配置 | `$architect` 映射到 claw-code Agent |
| 工作流技能 | 工具编排 | `$plan` 映射到 claw-code 工具链 |
| `.omx/` 状态 | 运行时状态 | OMX 状态同步到 claw-code 运行时 |
| MCP SDK | MCP 原生 | 共享 MCP 工具生态 |

## 🌿 与 Oasis 生态关系

| 关联项目 | 关系 |
|----------|------|
| [oasis-codex](https://github.com/Oasis-Company/oasis-codex) | OMX 使用 claw-code 作为 Agent 运行时 |
| [Oasis_DGM](https://github.com/Oasis-Company/Oasis_DGM) | claw-code 的沙箱能力可用于 DGM 代码执行 |
| [Oasis-Standard](https://github.com/Oasis-Company/Oasis-Standard) | 代码遵循 Oasis 统一标准 |
| [AME-Scanner](https://github.com/Oasis-Company/AME-Scanner) | LSP 集成可辅助代码分析 |

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/oasis-claw-code)
- ⬆️ [Upstream: ultraworkers/claw-code](https://github.com/ultraworkers/claw-code)
- 📄 [License](https://github.com/Oasis-Company/oasis-claw-code/blob/main/LICENSE)
