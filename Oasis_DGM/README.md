# Oasis_DGM

> **Darwin Godel Machine** -- 开放式自我改进智能体，迭代修改自身代码并用编码基准验证

[![Python](https://img.shields.io/badge/Python-55.6%25-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/Oasis_DGM)
[![Shell](https://img.shields.io/badge/Shell-44.3%25-4EAA25?logo=gnu-bash&logoColor=white)](https://github.com/Oasis-Company/Oasis_DGM)
[![Docker](https://img.shields.io/badge/Docker-Supported-2496ED?logo=docker&logoColor=white)](https://github.com/Oasis-Company/Oasis_DGM)
[![Fork](https://img.shields.io/badge/Fork-of-dgm-informational)](https://github.com/jennyzzt/dgm)
[![Paper](https://img.shields.io/badge/Paper-arXiv_2505.22954-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.22954)

---

## 📋 项目概述

Oasis_DGM 是 **Darwin Godel Machine (DGM)** 的 Oasis fork。DGM 是一个开放式自我改进智能体系统，其核心理念源自 Sakana AI 的研究 -- 智能体能够**迭代修改自身的代码**，并通过**编码基准测试**（Coding Benchmarks）来实证验证每次修改的效果。

> 📖 **论文**: Zhang et al., "Darwin Godel Machine: Open-Ended Self-Improving Code Agent", arXiv:2505.22954, 2025

## 🔄 自我改进循环

```
┌──────────────────────────────────────────────────────┐
│              Darwin Godel Machine 循环                │
│                                                       │
│  🧠 当前代码版本                                      │
│       │                                               │
│       ▼                                               │
│  💡 生成改进提案（修改自身代码）                        │
│       │                                               │
│       ▼                                               │
│  🧪 在编码基准上测试改进版本                            │
│       │                                               │
│       ▼                                               │
│  📊 对比结果：改进 > 当前？                             │
│       │                                               │
│    ┌──┴──┐                                            │
│   Yes    No                                           │
│    │      │                                           │
│    ▼      ▼                                           │
│  ✅ 采纳   ❌ 丢弃                                     │
│  新版本   保持现状                                     │
│    │      │                                           │
│    └──┬──┘                                            │
│       │                                               │
│       ▼                                               │
│  🔄 继续迭代...                                       │
└──────────────────────────────────────────────────────┘
```

## ✨ 核心特性

| 特性 | 描述 |
|------|------|
| 🔄 **自我修改** | Agent 能够分析自身代码并提出改进方案 |
| ✅ **实证验证** | 每次修改都在真实编码基准上验证效果 |
| 🐳 **Docker 沙箱** | 安全的代码执行环境，隔离不可信代码 |
| 📊 **SWE-bench** | 在真实软件工程任务上评估改进效果 |
| 🌐 **Polyglot Benchmark** | 多语言编程能力基准测试 |
| 📈 **开放式进化** | 无预设上限，持续自我改进 |

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| Python 3.10+ | 核心框架 |
| Docker | 安全代码执行沙箱 |
| Shell | 构建与部署脚本 |
| OpenAI API | LLM 推理（代码生成与改进） |
| SWE-bench | 软件工程基准测试 |
| Polyglot Benchmark | 多语言编程基准 |

## 📦 安装指南

### 方式一：Docker（推荐）

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/Oasis_DGM.git
cd Oasis_DGM

# 2. 构建 Docker 镜像
docker build -t oasis-dgm .

# 3. 运行容器
docker run -it \
  -e OPENAI_API_KEY="sk-your-key-here" \
  -v ./results:/app/results \
  oasis-dgm
```

### 方式二：Python venv

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/Oasis_DGM.git
cd Oasis_DGM

# 2. 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# 3. 安装依赖
pip install -r requirements.txt

# 4. 配置 API Key
export OPENAI_API_KEY="sk-your-key-here"
```

## 🚀 运行方法

### SWE-bench 评估

```bash
# 在 SWE-bench 上运行自我改进循环
python DGM_outer.py \
  --benchmark swebench \
  --max-iterations 10 \
  --output ./results/swebench/
```

### Polyglot Benchmark

```bash
# 在多语言基准上运行
python DGM_outer.py \
  --benchmark polyglot \
  --languages python,javascript,rust \
  --max-iterations 10 \
  --output ./results/polyglot/
```

### 自定义任务

```bash
# 使用自定义代码库进行自我改进
python DGM_outer.py \
  --custom-repo ./my-project \
  --test-command "pytest tests/" \
  --max-iterations 5
```

## 📂 目录结构

```
Oasis_DGM/
├── DGM_outer.py           # 外层循环 -- 管理自我改进迭代
├── DGM_inner.py           # 内层循环 -- 代码修改与验证
├── agent/                  # Agent 核心
│   ├── coder.py           # 代码生成与修改
│   ├── evaluator.py       # 基准测试评估器
│   └── improver.py        # 改进提案生成器
├── sandbox/               # Docker 沙箱
│   ├── Dockerfile         # 沙箱镜像定义
│   └── executor.py        # 安全代码执行器
├── benchmarks/             # 基准测试配置
│   ├── swebench/          # SWE-bench 配置
│   └── polyglot/          # Polyglot Benchmark 配置
├── results/                # 实验结果输出
├── requirements.txt         # Python 依赖
└── scripts/                # 辅助脚本
```

## ⚠️ 安全警告

> **重要**: DGM 会自动修改和执行代码，存在潜在安全风险。

- 🐳 **始终使用 Docker 沙箱** 运行自我改进循环
- 🔒 **不要在生产环境** 中运行未经充分验证的改进版本
- 📋 **审查每次代码修改**，确保改进提案的安全性
- 🚫 **限制网络访问**，防止生成的代码执行恶意操作
- 💾 **定期备份**，保存每个已知良好的版本

## 🌿 与 Oasis 生态关系

| 关联项目 | 关系 |
|----------|------|
| [ASI-Evolve](https://github.com/Oasis-Company/ASI-Evolve) | 互补的自我改进理念 -- ASI 偏研究，DGM 偏代码 |
| [oasis-codex](https://github.com/Oasis-Company/oasis-codex) | OMX 工作流可编排 DGM 的改进循环 |
| [oasis-claw-code](https://github.com/Oasis-Company/oasis-claw-code) | Rust 运行时可作为 DGM 沙箱的替代方案 |
| [Oasis-Standard](https://github.com/Oasis-Company/Oasis-Standard) | DGM 改进生成的代码遵循 Oasis 标准 |

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Oasis_DGM)
- ⬆️ [Upstream: jennyzzt/dgm](https://github.com/jennyzzt/dgm)
- 📖 [Paper: arXiv:2505.22954](https://arxiv.org/abs/2505.22954)
- 📄 [License](https://github.com/Oasis-Company/Oasis_DGM/blob/main/LICENSE)
