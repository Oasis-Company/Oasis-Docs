# ASI-Evolve

> **通用自主智能体框架** -- 闭环"知识 -> 假设 -> 实验 -> 分析"循环，AI 加速 AI

[![Python](https://img.shields.io/badge/Python-95.2%25-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/ASI-Evolve)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Oasis-Company/ASI-Evolve/blob/main/LICENSE)
[![Fork](https://img.shields.io/badge/Fork-of-GAIR--NLP-informational)](https://github.com/GAIR-NLP/ASI-Evolve)
[![Paper](https://img.shields.io/badge/Paper-arXiv_2026-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.xxxxx)

---

## 📋 项目概述

ASI-Evolve 是一个**通用自主智能体框架**，由上海交通大学 GAIR-NLP 团队开发。其核心思想是实现一个闭环的"**知识 -> 假设 -> 实验 -> 分析**"循环，让 AI 智能体能够自主地进行科学研究式的迭代优化，直到找到满意的解决方案。

Oasis Company fork 了此项目，用于为 Oasis 生态提供**自主研究和优化能力**。

> 📖 **论文**: Xu et al., "ASI-Evolve: AI Accelerates AI", 2026

## 🔄 核心循环

```
┌─────────────────────────────────────────────────────┐
│                    ASI-Evolve 核心循环                │
│                                                      │
│   📚 知识 ──→ 💡 假设 ──→ 🧪 实验 ──→ 📊 分析     │
│      ↑                                        │      │
│      └────────────────────────────────────────┘      │
│                  迭代直到收敛                          │
└─────────────────────────────────────────────────────┘
```

1. **Knowledge（知识）**: 从领域知识和已有研究中提取背景信息
2. **Hypothesis（假设）**: 基于知识生成可验证的假设
3. **Experiment（实验）**: 编写代码验证假设，收集实验数据
4. **Analysis（分析）**: 分析实验结果，决定下一步方向

## 🤖 三个 Agent 详解

| Agent | 职责 | 输入 | 输出 |
|-------|------|------|------|
| **Researcher** | 文献调研与知识收集 | 研究主题 | 结构化知识库 |
| **Engineer** | 代码实现与实验执行 | 假设 + 知识 | 实验代码 + 结果 |
| **Analyzer** | 结果分析与决策 | 实验结果 | 分析报告 + 下一步建议 |

### Researcher Agent
- 搜索和整理领域文献
- 构建结构化知识图谱
- 识别研究空白和机会

### Engineer Agent
- 根据假设编写实验代码
- 执行实验并收集数据
- 记录实验动机和配置

### Analyzer Agent
- 统计分析实验结果
- 比较不同假设的效果
- 决定是否继续迭代或终止

## 🧠 记忆系统

ASI-Evolve 配备两套互补的记忆系统：

### Cognition Store（认知存储）

| 特性 | 说明 |
|------|------|
| 底层 | FAISS 向量数据库 |
| 编码器 | Sentence-Transformers |
| 用途 | 存储领域知识、文献摘要、历史洞察 |
| 检索 | 语义相似度搜索 |

### Experiment Database（实验数据库）

| 特性 | 说明 |
|------|------|
| 存储内容 | 每次实验的动机、代码、结果、配置 |
| 用途 | 实验追溯、结果对比、经验积累 |
| 采样算法 | UCB1, Greedy, Random, MAP-Elites |

## 🛠 技术栈

| 技术 | 版本要求 | 用途 |
|------|----------|------|
| Python | 3.10+ | 核心开发语言 |
| OpenAI API | -- | LLM 推理（GPT-4 等） |
| FAISS | -- | 向量相似度搜索 |
| Sentence-Transformers | -- | 文本嵌入生成 |
| Jinja2 | -- | Prompt 模板渲染 |
| NumPy | -- | 数值计算 |
| Weights & Biases | 可选 | 实验追踪与可视化 |

## 📦 安装指南

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/ASI-Evolve.git
cd ASI-Evolve

# 2. 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# 3. 安装依赖
pip install -r requirements.txt

# 4. 配置 OpenAI API Key
export OPENAI_API_KEY="sk-your-key-here"
```

## ⚙️ 配置说明

编辑 `config.yaml`：

```yaml
# LLM 配置
llm:
  model: "gpt-4o"
  temperature: 0.7
  max_tokens: 4096

# 实验配置
experiment:
  max_steps: 40
  sample_n: 3
  sampling_algorithm: "ucb1"  # ucb1 | greedy | random | map-elites

# 记忆配置
memory:
  cognition_store:
    embedding_model: "all-MiniLM-L6-v2"
    faiss_index_type: "Flat"
  experiment_db:
    path: "./experiments/"
```

## 🚀 运行示例

```bash
# 运行推理调度器实验（40步，每步采样3次）
python main.py --experiment infer_scheduler --steps 40 --sample-n 3

# 运行自定义实验
python main.py --experiment my_experiment --config config.yaml

# 使用 W&B 追踪实验
python main.py --experiment infer_scheduler --wandb
```

## 📂 目录结构

```
ASI-Evolve/
├── cognition/              # 认知存储模块
│   ├── store.py           # FAISS 向量存储
│   └── embeddings.py      # 嵌入生成
├── database/              # 实验数据库
│   ├── experiments.py     # 实验记录管理
│   └── sampling.py        # 采样算法实现
├── pipeline/               # Agent 管道
│   ├── researcher.py      # Researcher Agent
│   ├── engineer.py        # Engineer Agent
│   └── analyzer.py        # Analyzer Agent
├── examples/               # 使用示例
├── experiments/            # 实验结果存储
├── main.py                 # 入口脚本
├── config.yaml             # 配置文件
└── requirements.txt        # Python 依赖
```

## 🔧 Oasis 自定义修改

Oasis Company 在上游基础上进行了以下适配：

- 🔌 **Oasis LLM 接入**: 支持通过 Oasis 内部 LLM 网关调用模型
- 📊 **实验结果集成**: 实验数据可同步至 Oasis 监控平台
- 🧩 **Agent 扩展**: 增加了针对 Oasis 生态特定任务的 Agent 技能

## 🌿 与 Oasis 生态关系

| 关联项目 | 关系 |
|----------|------|
| [oasis-codex](https://github.com/Oasis-Company/oasis-codex) | 使用 OMX 工作流辅助 ASI-Evolve 开发 |
| [Oasis_DGM](https://github.com/Oasis-Company/Oasis_DGM) | 自我改进理念与 DGM 互补 |
| [AgentSociety](https://github.com/Oasis-Company/AgentSociety) | 多 Agent 协作模式参考 |

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/ASI-Evolve)
- ⬆️ [Upstream: GAIR-NLP/ASI-Evolve](https://github.com/GAIR-NLP/ASI-Evolve)
- 📖 [Paper: ASI-Evolve](https://arxiv.org/abs/2505.xxxxx)
- 📄 [License: Apache-2.0](https://github.com/Oasis-Company/ASI-Evolve/blob/main/LICENSE)
