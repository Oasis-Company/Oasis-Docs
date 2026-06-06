# QueueDesk

> **AI 驱动的团队内部服务台** -- 自动路由、优先排序和解决支持工单

[![TypeScript](https://img.shields.io/badge/TypeScript-90.7%25-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/QueueDesk)
[![PLpgSQL](https://img.shields.io/badge/PLpgSQL-9.3%25-336791?logo=postgresql&logoColor=white)](https://github.com/Oasis-Company/QueueDesk)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase&logoColor=white)](https://github.com/Oasis-Company/QueueDesk)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Oasis-Company/QueueDesk/blob/main/LICENSE)

---

## 📋 项目概述

QueueDesk 是一个 AI 驱动的团队内部服务台系统，旨在自动化处理团队内部的支持工单。通过 AI 智能分析，系统能够自动路由工单到合适的处理人、按优先级排序，并尝试自动解决常见问题，从而大幅减少人工干预。

> ⚠️ **极早期阶段** -- 当前仓库包含规划文档和 Supabase 配置，核心功能正在积极开发中。

## ✨ 功能特性

| 功能 | 描述 |
|------|------|
| 🤖 **AI 自动路由** | 基于工单内容智能分析，自动将工单分配给最合适的团队成员 |
| 📊 **优先排序** | 根据紧急程度、影响范围和工单类型自动计算优先级 |
| ✅ **自动解决** | 对常见重复性问题，AI 可直接生成解决方案并自动关闭工单 |
| 📈 **分析仪表板** | 实时追踪工单状态、团队负载和解决效率 |
| 🔔 **智能通知** | 基于优先级和上下文的精准通知推送 |

## 🛠 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端 | TypeScript | 类型安全的全栈开发 |
| 后端 | Supabase | PostgreSQL 数据库 + Auth + Realtime |
| 数据库 | PLpgSQL | 存储过程与触发器逻辑 |
| AI | OpenAI API | 工单分类、路由和自动解决 |
| 部署 | Vercel | 边缘函数 + 静态托管 |

## 📦 安装指南

### 前置条件

- Node.js 18+
- Supabase 账号
- OpenAI API Key

### 步骤

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/QueueDesk.git
cd QueueDesk

# 2. 安装依赖
npm install

# 3. 配置环境变量
cp .env.example .env.local
# 编辑 .env.local，填入你的 Supabase 和 OpenAI 配置

# 4. 启动 Supabase 本地开发环境
supabase start

# 5. 运行数据库迁移
supabase db push

# 6. 启动开发服务器
npm run dev
```

## 📂 目录结构

```
QueueDesk/
├── src/                  # TypeScript 源码
│   ├── app/             # 应用页面路由
│   ├── components/      # React 组件
│   ├── lib/             # 工具函数与 AI 逻辑
│   └── types/           # TypeScript 类型定义
├── supabase/            # Supabase 配置
│   ├── migrations/      # 数据库迁移文件
│   └── functions/       # Edge Functions
├── .env.example         # 环境变量模板
└── package.json
```

## 🔐 环境变量说明

参考 `.env.example` 文件，以下为关键配置项：

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 项目 URL | `https://xxx.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase 匿名密钥 | `eyJhbGci...` |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase 服务端密钥 | `eyJhbGci...` |
| `OPENAI_API_KEY` | OpenAI API 密钥 | `sk-...` |
| `OPENAI_MODEL` | 使用的模型 | `gpt-4o` |

## 🗺 开发路线图

- [x] 项目初始化与 Supabase 配置
- [ ] 工单 CRUD 基础功能
- [ ] AI 自动路由引擎
- [ ] 优先级排序算法
- [ ] 自动解决模块
- [ ] 团队管理仪表板
- [ ] 通知系统集成
- [ ] 多租户支持

## 🌿 与 Oasis 生态关系

QueueDesk 是 Oasis Company 内部基础设施的一部分，为团队提供高效的工单管理能力。作为 Oasisverse 基础设施层的组件，它与以下项目协同工作：

- **AME-ADMIN-AGENT** -- 管理员智能体可调用 QueueDesk API 进行工单管理
- **Oasis-Standard** -- 遵循 Oasis 统一的开发规范和代码标准
- **oasis-codex** -- 使用 OMX 工作流辅助 QueueDesk 的开发迭代

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/QueueDesk)
- 📄 [License: Apache-2.0](https://github.com/Oasis-Company/QueueDesk/blob/main/LICENSE)
