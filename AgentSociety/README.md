# AgentSociety

> **LLM Agent 社会模拟框架** -- 用于社会科学研究和实验设计的现代平台

[![Python](https://img.shields.io/badge/Python-72.5%25-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/AgentSociety)
[![TypeScript](https://img.shields.io/badge/TypeScript-25.8%25-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/AgentSociety)
[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Oasis-Company/AgentSociety/blob/main/LICENSE)
[![Fork](https://img.shields.io/badge/Fork-of-Tsinghua-informational)](https://github.com/tsinghua-fib-lab/AgentSociety)
[![Paper](https://img.shields.io/badge/Paper-arXiv_2502.08691-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.08691)

---

## 📋 项目概述

AgentSociety 是由清华大学 FIB 实验室开发的 **LLM Agent 社会模拟框架**，用于社会科学研究和实验设计。该框架提供了一个灵活的环境系统，支持创建和管理智能 Agent 在模拟环境中的交互行为。

Oasis Company fork 了此项目，用于 Oasisverse 中的**多 Agent 社会模拟**和**群体智能研究**。

> 📖 **论文**: Piao et al., "AgentSociety: Simulating Human Society with LLM Agents", arXiv:2502.08691, 2025

## 🔄 v1 vs v2 对比

| 特性 | v1（遗留） | v2（推荐） |
|------|-----------|-----------|
| 设计理念 | 城市模拟（类 Smallville） | 现代 LLM 原生 |
| Agent 架构 | 固定角色模板 | 灵活环境系统 |
| 推理模式 | 单一模式 | ReAct / Plan-Execute / Code Generation |
| 研究技能 | 无 | 文献搜索、假设生成、实验设计 |
| 实验回放 | 无 | SQLite 全量回放 |
| MCP 支持 | 无 | Model Context Protocol |
| 前端 | 无 | React 管理界面 |
| 工具链 | 基础 Python | Docker + uv + VSCode 扩展 |
| 状态 | 维护模式 | 活跃开发 |

> ⚠️ **推荐使用 v2**，v1 为遗留的城市模拟版本，仅做兼容性维护。

## ✨ v2 核心特性

### 🧠 推理模式

| 模式 | 描述 | 适用场景 |
|------|------|----------|
| **ReAct** | 推理-行动交替循环 | 通用任务求解 |
| **Plan-Execute** | 先规划再执行 | 复杂多步任务 |
| **Code Generation** | 生成并执行代码 | 数据分析、计算任务 |

### 🔬 研究技能

AgentSociety v2 内置了面向科研场景的专业技能：

- 📚 **文献搜索** -- 自动检索相关学术文献
- 💡 **假设生成** -- 基于已有知识提出研究假设
- 🧪 **实验设计** -- 规划实验方案和变量控制
- 📊 **结果分析** -- 统计分析和结论提取

### 📊 实验回放

- 基于 **SQLite** 的全量状态记录
- 支持任意时间点的状态回溯
- Agent 决策过程的完整审计追踪
- 便于复现和分析模拟结果

### 🔌 MCP 支持

通过 Model Context Protocol 实现工具扩展：

```python
# 注册自定义 MCP 工具
agent.register_tool("custom_analyzer", analyzer_mcp_server)
```

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| Python | 后端核心，Agent 逻辑 |
| TypeScript | 前端管理界面（React） |
| Docker | 容器化部署 |
| uv | 现代 Python 包管理器 |
| SQLite | 实验数据存储 |
| MCP | 工具扩展协议 |

## 📦 安装指南

### 方式一：pip 安装（推荐）

```bash
pip install agentsociety2
```

### 方式二：Docker 部署

```bash
# 拉取镜像
docker pull ghcr.io/tsinghua-fib-lab/agentsociety:latest

# 启动容器
docker run -it ghcr.io/tsinghua-fib-lab/agentsociety:latest
```

### 方式三：从源码安装

```bash
git clone https://github.com/Oasis-Company/AgentSociety.git
cd AgentSociety

# 使用 uv 安装
uv pip install -e .

# 或使用 pip
pip install -e .
```

## 🚀 快速开始

```python
from agentsociety import AgentSociety

# 初始化模拟环境
society = AgentSociety(
    model="gpt-4o",
    reasoning_mode="react",  # react | plan_execute | code_generation
)

# 创建 Agent
agent = society.create_agent(
    name="Researcher",
    role="social_scientist",
    skills=["literature_search", "hypothesis_generation"]
)

# 运行模拟
result = agent.run(task="Analyze the impact of social media on political polarization")
print(result)
```

## 📂 目录结构

```
AgentSociety/
├── agentsociety2/          # v2 核心代码
│   ├── core/               # 核心引擎
│   │   ├── agent.py        # Agent 基类
│   │   ├── environment.py  # 环境系统
│   │   └── reasoning/       # 推理模式实现
│   ├── skills/             # 研究技能
│   ├── tools/              # 内置工具集
│   ├── mcp/                # MCP 协议支持
│   └── replay/             # 实验回放系统
├── frontend/               # React 前端管理界面
├── vscode-extension/       # VSCode 开发扩展
├── docker/                 # Docker 配置
├── examples/               # 使用示例
├── experiments/            # 实验数据
└── pyproject.toml          # 项目配置
```

## 🎮 VSCode 扩展

AgentSociety 提供了 VSCode 扩展，支持：

- Agent 行为可视化调试
- 实验配置 GUI 编辑器
- 实时日志和状态监控
- 一键启动模拟实验

## 🌿 Oasis 使用场景

Oasis Company 将 AgentSociety 应用于以下场景：

| 场景 | 说明 |
|------|------|
| **虚拟社区模拟** | 模拟 Oasisverse 中虚拟用户的社会行为 |
| **产品策略验证** | 通过 Agent 模拟测试产品决策的社会影响 |
| **多 Agent 协作** | 与 [oasis-codex](https://github.com/Oasis-Company/oasis-codex) 的团队模式互补 |
| **群体智能研究** | 结合 [ASI-Evolve](https://github.com/Oasis-Company/ASI-Evolve) 进行自主优化 |

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/AgentSociety)
- 📖 [Documentation](https://agentsociety2.readthedocs.io)
- ⬆️ [Upstream: tsinghua-fib-lab/AgentSociety](https://github.com/tsinghua-fib-lab/AgentSociety)
- 📖 [Paper: arXiv:2502.08691](https://arxiv.org/abs/2502.08691)
- 📄 [License: Apache-2.0](https://github.com/Oasis-Company/AgentSociety/blob/main/LICENSE)
