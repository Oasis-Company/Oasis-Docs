# oasisbio-models

> **OasisBio AI 模型资源仓库** — 为 OasisBio 身份理解基础设施提供机器学习模型支持。

[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/oasisbio-models)
[![Status: Placeholder](https://img.shields.io/badge/Status-Placeholder-yellow)](https://github.com/Oasis-Company/oasisbio-models)

---

## 📋 概述 / Overview

`oasisbio-models` 是 [OasisBio](https://github.com/Oasis-Company/OasisBio) 的配套模型资源仓库，专门用于存放、管理和分发 OasisBio 平台所需的各类 AI 模型。作为 OasisBio 身份理解基础设施的核心组件，本仓库承载着让机器"真正理解用户"的关键模型资产。

> ⚠️ **Placeholder** — 本仓库目前处于规划阶段，模型资源尚未上传。欢迎关注后续更新。

---

## 🎯 预期用途 / Intended Use Cases

本仓库计划为 OasisBio 平台的以下核心能力提供模型支持：

### Nuwa AI 蒸馏模型

Nuwa AI 是 OasisBio 的认知框架蒸馏系统，负责将用户的身份上下文转化为 AI 可理解的结构化表示。本仓库将存放：

- **身份蒸馏模型 (Identity Distillation Model)** — 将用户 Bio 数据蒸馏为高维语义向量
- **上下文压缩模型 (Context Compression Model)** — 压缩冗长的身份信息为精简的上下文摘要
- **认知框架映射模型 (Cognitive Framework Mapper)** — 将用户特征映射到标准化的认知框架中

### 身份验证模型

- **身份一致性验证模型 (Identity Consistency Verifier)** — 验证身份信息的内部一致性
- **伪造检测模型 (Spoof Detection Model)** — 检测虚假或低质量的身份数据
- **跨平台身份匹配模型 (Cross-Platform Identity Matcher)** — 在不同平台间匹配同一用户的身份

### 辅助模型

- **标签推荐模型 (Tag Suggestion Model)** — 基于身份内容自动推荐标签
- **关系推断模型 (Relationship Inference Model)** — 推断身份之间的潜在关系
- **世界上下文理解模型 (World Context Understanding Model)** — 理解用户所处的环境上下文

---

## 📁 规划中的模型类型 / Planned Model Categories

| 模型类型 | 描述 | 格式 | 状态 |
|---------|------|------|------|
| `nuwa/distill` | Nuwa AI 身份蒸馏核心模型 | ONNX / GGUF | 🔜 规划中 |
| `nuwa/compress` | 上下文压缩模型 | ONNX / GGUF | 🔜 规划中 |
| `auth/consistency` | 身份一致性验证模型 | ONNX | 🔜 规划中 |
| `auth/spoof-detect` | 伪造检测模型 | ONNX | 🔜 规划中 |
| `nlp/tag-suggest` | 标签推荐模型 | ONNX / GGUF | 🔜 规划中 |
| `nlp/relation` | 关系推断模型 | ONNX | 🔜 规划中 |
| `embeddings/identity` | 身份语义嵌入模型 | SafeTensors / GGUF | 🔜 规划中 |

---

## 🔗 与 OasisBio 主仓库的关系 / Relationship with OasisBio

```
┌─────────────────────────────────────────────────────────┐
│                    OasisBio 生态系统                       │
├─────────────────────┬───────────────────────────────────┤
│   OasisBio (主仓库)  │   oasisbio-models (本仓库)         │
│                     │                                   │
│  · Next.js 应用      │  · AI 模型文件                    │
│  · REST API (53路由) │  · 模型配置文件                   │
│  · Nuwa 蒸馏管线     │  · 预训练权重                     │
│  · OAuth 2.0 Provider│  · Tokenizer 资源                │
│  · Character Editor  │  · 评估基准数据集                 │
│  · Supabase 数据层   │  · 模型文档与使用说明             │
├─────────────────────┴───────────────────────────────────┤
│              数据流: 模型 ←→ OasisBio API                  │
│              OasisBio 通过 API 调用本仓库中的模型           │
└─────────────────────────────────────────────────────────┘
```

| 关系维度 | 说明 |
|---------|------|
| **依赖方向** | OasisBio 主仓库依赖本仓库提供的模型资源 |
| **集成方式** | 通过 Nuwa API (`/api/nuwa/*`) 调用模型推理 |
| **版本同步** | 模型版本与 OasisBio API 版本保持兼容 |
| **部署模式** | 模型可本地部署或通过 API 端点远程调用 |

---

## 📂 规划目录结构 / Planned Directory Structure

```
oasisbio-models/
├── README.md                   # 本文档
├── LICENSE                     # MIT License
├── models/
│   ├── nuwa/
│   │   ├── distill/            # 身份蒸馏模型
│   │   │   ├── model.onnx      # ONNX 格式模型
│   │   │   ├── config.json     # 模型配置
│   │   │   └── tokenizer/      # Tokenizer 文件
│   │   └── compress/           # 上下文压缩模型
│   ├── auth/
│   │   ├── consistency/        # 身份一致性验证
│   │   └── spoof-detect/       # 伪造检测
│   ├── nlp/
│   │   ├── tag-suggest/         # 标签推荐
│   │   └── relation/           # 关系推断
│   └── embeddings/
│       └── identity/            # 身份语义嵌入
├── configs/
│   └── model-registry.json     # 模型注册表
├── benchmarks/
│   └── identity-eval/          # 评估基准
└── docs/
    ├── model-cards/            # 每个模型的 Model Card
    └── deployment/             # 部署指南
```

---

## 🤝 相关仓库 / Related Repositories

| 仓库 | 描述 | 链接 |
|------|------|------|
| [OasisBio](https://github.com/Oasis-Company/OasisBio) | 身份上下文基础设施主仓库 | 核心依赖 |
| [Oermos](https://github.com/Oasis-Company/Oermos) | 类型安全的 API 客户端层 | 生态组件 |
| [OasisWaker](https://github.com/Oasis-Company/OasisWaker) | 去中心化网络贡献者 | 生态组件 |

---

## 📄 许可证 / License

本项目基于 [MIT License](https://opensource.org/licenses/MIT) 开源。

模型权重可能附带独立的模型许可证，具体请参阅各模型目录下的 `LICENSE` 或 `MODEL_CARD` 文件。

---

## 🔗 链接 / Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/oasisbio-models)
- 🔗 [OasisBio 主仓库](https://github.com/Oasis-Company/OasisBio)
- 🌐 [OasisBio Live Site](https://oasisbio.oasiscompany.org)
