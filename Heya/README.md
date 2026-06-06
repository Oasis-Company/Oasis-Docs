# Heya

> **多智能体 AI 聊天应用** — Where ideas collide, roles debate, and conversations evolve into decisions.

[![TypeScript](https://img.shields.io/badge/TypeScript-97.6%25-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/Heya)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://github.com/Oasis-Company/Heya)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?logo=vite&logoColor=white)](https://github.com/Oasis-Company/Heya)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://github.com/Oasis-Company/Heya)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)](https://github.com/Oasis-Company/Heya)
[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](https://github.com/Oasis-Company/Heya)

---

## 📋 概述 / Overview

**Heya** 是一个基于 Google AI Studio 构建的完整多智能体 AI 聊天应用。它提供了一个创新的多 Agent 协作环境，让不同角色的 AI Agent（产品经理、开发者、设计师、营销人员、用户）在同一个对话空间中碰撞观点、辩论方案，最终将对话演进为可执行决策。

Heya 是 Oasis Company 在多智能体 AI 交互领域的探索性产品，展示了 AI Agent 协作在产品开发决策中的潜力。

---

## ✨ 功能特性 / Features

### 🤖 多 Agent 角色系统

| Agent 角色 | 代号 | 职责描述 |
|-----------|------|---------|
| 🎯 **产品经理 (PM)** | `pm` | 定义产品需求、分析市场、制定产品策略 |
| 💻 **开发者 (Developer)** | `developer` | 技术方案评估、架构设计、可行性分析 |
| 🎨 **设计师 (Designer)** | `designer` | 用户体验设计、界面方案、交互逻辑 |
| 📢 **营销人员 (Marketer)** | `marketer` | 市场定位、推广策略、用户增长方案 |
| 👤 **用户 (User)** | `user` | 从终端用户视角提供反馈和需求 |

### 🔌 多 AI Provider 支持

| Provider | 支持状态 | 描述 |
|----------|---------|------|
| Google **Gemini** | ✅ 主要支持 | Google AI Studio 原生支持 |
| OpenAI | ✅ 支持 | GPT 系列模型 |
| DeepSeek | ✅ 支持 | DeepSeek 系列模型 |
| Qwen (通义千问) | ✅ 支持 | 阿里云通义千问模型 |
| xAI (Grok) | ✅ 支持 | xAI Grok 模型 |

### 🔧 核心功能

- 🧩 **MCP Server 支持** — Model Context Protocol，支持外部工具和上下文集成
- 👥 **好友系统** — 用户间好友关系管理，支持社交互动
- 🔐 **Firebase Auth** — 多种认证方式（Google、Email/Password 等）
- 📦 **Firestore 数据库** — 实时数据同步，支持离线访问
- 💬 **多会话管理** — 创建和管理多个聊天会话
- 📝 **消息历史** — 完整的对话历史记录和回溯
- 🎨 **响应式 UI** — 基于 React 19 的现代化界面

---

## 🛠️ 技术栈 / Tech Stack

| 层级 | 技术 | 版本 | 描述 |
|------|------|------|------|
| **语言** | TypeScript | — | 主要开发语言（占比 97.6%） |
| **前端框架** | React | 19 | 最新版 React，支持新特性 |
| **构建工具** | Vite | 6.2 | 极速开发服务器和构建工具 |
| **后端框架** | Express | 4.x | API 服务器 |
| **数据库** | Firebase Firestore | — | NoSQL 实时数据库 |
| **认证** | Firebase Auth | — | 用户认证服务 |
| **AI SDK** | Google AI Studio | — | AI 模型集成 |
| **协议** | MCP (Model Context Protocol) | — | 外部工具集成协议 |
| **许可证** | Apache-2.0 | — | 开源许可证 |

---

## 🏗️ 架构说明 / Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Heya 架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   前端 (React 19 + Vite 6.2)           │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │   │
│  │  │ Chat UI  │  │ Agent    │  │ Friend System    │   │   │
│  │  │ Component│  │ Selector │  │ UI               │   │   │
│  │  └──────────┘  └──────────┘  └──────────────────┘   │   │
│  └──────────────────────┬──────────────────────────────────┘   │
│                         │ REST API                             │
│  ┌──────────────────────┴──────────────────────────────────┐   │
│  │                 后端 (Express 4.x)                        │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │   │
│  │  │ /api/    │  │ /api/    │  │ MCP Server       │   │   │
│  │  │ health   │  │ agents/  │  │ Integration      │   │   │
│  │  │          │  │ config   │  │                  │   │   │
│  │  └──────────┘  └──────────┘  └──────────────────┘   │   │
│  └──────────┬──────────────────────┬───────────────────────┘   │
│             │                      │                           │
│  ┌──────────┴──────────┐  ┌────────┴────────────────────┐     │
│  │  Firebase Auth      │  │  Firebase Firestore        │     │
│  │  · Google Sign-In   │  │  · Users                   │     │
│  │  · Email/Password   │  │  · Chat Sessions            │     │
│  │  · Session Mgmt     │  │  · Messages                 │     │
│  └─────────────────────┘  │  · Friends                  │     │
│                           └────────────────────────────┘     │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              AI Provider Layer                        │   │
│  │  ┌──────┐ ┌──────┐ ┌────────┐ ┌──────┐ ┌──────┐   │   │
│  │  │Gemini│ │OpenAI│ │DeepSeek│ │Qwen  │ │ xAI  │   │   │
│  │  └──────┘ └──────┘ └────────┘ └──────┘ └──────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 安装指南 / Installation

### 前置要求

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0
- **Firebase 项目**（用于 Auth 和 Firestore）

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/Heya.git
cd Heya

# 2. 安装依赖
npm install

# 3. 配置环境变量
cp .env.example .env.local
# 编辑 .env.local 填入配置（见下方配置说明）

# 4. 启动开发服务器
npm run dev

# 5. 构建生产版本
npm run build

# 6. 预览生产构建
npm run preview
```

### 环境变量配置 / Environment Variables

在 `.env.local` 文件中配置以下环境变量：

```bash
# ========================
# AI Provider 配置
# ========================

# Google Gemini (主要)
GEMINI_API_KEY=your_gemini_api_key

# OpenAI (可选)
OPENAI_API_KEY=your_openai_api_key

# DeepSeek (可选)
DEEPSEEK_API_KEY=your_deepseek_api_key

# Qwen / 通义千问 (可选)
QWEN_API_KEY=your_qwen_api_key

# xAI / Grok (可选)
XAI_API_KEY=your_xai_api_key

# ========================
# Firebase 配置
# ========================

FIREBASE_API_KEY=your_firebase_api_key
FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_project.appspot.com
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id

# ========================
# MCP Server 配置 (可选)
# ========================

MCP_SERVER_URL=your_mcp_server_url
MCP_SERVER_TOKEN=your_mcp_server_token
```

---

## 📂 目录结构 / Directory Structure

```
Heya/
├── public/                      # 静态资源
│   └── favicon.ico
├── src/
│   ├── components/              # React 组件
│   │   ├── Chat/                # 聊天相关组件
│   │   │   ├── ChatWindow.tsx    # 聊天窗口主组件
│   │   │   ├── MessageList.tsx   # 消息列表
│   │   │   ├── MessageBubble.tsx # 消息气泡
│   │   │   └── InputBar.tsx      # 输入栏
│   │   ├── Agent/               # Agent 相关组件
│   │   │   ├── AgentSelector.tsx # Agent 角色选择器
│   │   │   ├── AgentCard.tsx     # Agent 卡片
│   │   │   └── AgentConfig.tsx   # Agent 配置面板
│   │   ├── Friend/               # 好友系统组件
│   │   │   ├── FriendList.tsx    # 好友列表
│   │   │   └── FriendRequest.tsx # 好友请求
│   │   ├── Auth/                 # 认证相关组件
│   │   │   ├── LoginForm.tsx     # 登录表单
│   │   │   └── AuthProvider.tsx  # Auth Context Provider
│   │   └── Layout/              # 布局组件
│   │       ├── Sidebar.tsx       # 侧边栏
│   │       └── Header.tsx        # 顶部导航
│   ├── hooks/                    # 自定义 React Hooks
│   │   ├── useAuth.ts            # 认证 Hook
│   │   ├── useChat.ts            # 聊天 Hook
│   │   ├── useAgents.ts          # Agent 管理 Hook
│   │   └── useFriends.ts         # 好友系统 Hook
│   ├── services/                  # 服务层
│   │   ├── ai/                   # AI Provider 服务
│   │   │   ├── gemini.ts         # Gemini API 服务
│   │   │   ├── openai.ts         # OpenAI API 服务
│   │   │   ├── deepseek.ts       # DeepSeek API 服务
│   │   │   ├── qwen.ts           # Qwen API 服务
│   │   │   └── xai.ts            # xAI API 服务
│   │   ├── firebase/             # Firebase 服务
│   │   │   ├── auth.ts           # 认证服务
│   │   │   └── firestore.ts      # Firestore 服务
│   │   └── mcp/                  # MCP Server 服务
│   │       └── mcpClient.ts      # MCP 客户端
│   ├── types/                    # TypeScript 类型定义
│   │   ├── agent.ts              # Agent 相关类型
│   │   ├── message.ts            # 消息相关类型
│   │   ├── chat.ts               # 聊天会话类型
│   │   └── user.ts               # 用户相关类型
│   ├── utils/                    # 工具函数
│   │   ├── format.ts             # 格式化工具
│   │   └── constants.ts          # 常量定义
│   ├── server/                   # Express 后端
│   │   ├── index.ts              # 服务器入口
│   │   ├── routes/               # API 路由
│   │   │   ├── health.ts         # 健康检查路由
│   │   │   └── agents.ts         # Agent 配置路由
│   │   └── middleware/           # 中间件
│   │       └── auth.ts           # 认证中间件
│   ├── App.tsx                   # 应用根组件
│   ├── main.tsx                  # 应用入口
│   └── vite-env.d.ts            # Vite 类型声明
├── .env.example                  # 环境变量示例
├── firebase.json                 # Firebase 配置
├── firestore.rules               # Firestore 安全规则
├── index.html                    # HTML 入口
├── package.json                  # 项目依赖
├── tsconfig.json                 # TypeScript 配置
└── vite.config.ts                # Vite 配置
```

---

## 📐 核心类型说明 / Core Type Definitions

### AgentRole 枚举

```typescript
/**
 * Agent 角色枚举 — 定义系统中可用的 AI Agent 角色
 */
export enum AgentRole {
  PM = 'pm',               // 产品经理
  DEVELOPER = 'developer', // 开发者
  DESIGNER = 'designer',   // 设计师
  MARKETER = 'marketer',   // 营销人员
  USER = 'user',           // 终端用户
}
```

### Agent 接口

```typescript
/**
 * Agent 配置接口 — 定义单个 AI Agent 的完整配置
 */
export interface Agent {
  /** Agent 唯一标识符 */
  id: string;
  /** Agent 角色类型 */
  role: AgentRole;
  /** Agent 显示名称 */
  name: string;
  /** Agent 头像 URL */
  avatar: string;
  /** Agent 系统提示词 (System Prompt) */
  systemPrompt: string;
  /** Agent 使用的 AI Provider */
  provider: AIProvider;
  /** Agent 使用的具体模型 */
  model: string;
  /** Agent 温度参数 (0-1) */
  temperature: number;
  /** Agent 最大输出 token 数 */
  maxTokens: number;
  /** Agent 创建时间 */
  createdAt: Date;
  /** Agent 是否启用 */
  enabled: boolean;
}
```

### Message 接口

```typescript
/**
 * 消息接口 — 定义聊天消息的数据结构
 */
export interface Message {
  /** 消息唯一标识符 */
  id: string;
  /** 消息所属的会话 ID */
  sessionId: string;
  /** 消息发送者类型 */
  sender: {
    /** 发送者类型: 'user' | 'agent' */
    type: 'user' | 'agent';
    /** 发送者 ID */
    id: string;
    /** 发送者显示名称 */
    name: string;
    /** 发送者 Agent 角色 (如果是 agent) */
    role?: AgentRole;
  };
  /** 消息内容 */
  content: string;
  /** 消息时间戳 */
  timestamp: Date;
  /** 消息元数据 */
  metadata?: {
    /** 使用的 AI Provider */
    provider?: AIProvider;
    /** 使用的模型 */
    model?: string;
    /** Token 使用量 */
    tokenUsage?: {
      prompt: number;
      completion: number;
      total: number;
    };
  };
}
```

### ChatSession 接口

```typescript
/**
 * 聊天会话接口 — 定义一个聊天会话的完整数据结构
 */
export interface ChatSession {
  /** 会话唯一标识符 */
  id: string;
  /** 会话创建者 (用户) ID */
  userId: string;
  /** 会话标题 */
  title: string;
  /** 会话中参与的 Agent 角色列表 */
  agents: AgentRole[];
  /** 会话创建时间 */
  createdAt: Date;
  /** 会话最后更新时间 */
  updatedAt: Date;
  /** 会话消息数量 */
  messageCount: number;
  /** 会话状态 */
  status: 'active' | 'archived' | 'deleted';
}
```

### AIProvider 类型

```typescript
/**
 * AI Provider 类型 — 支持的 AI 服务提供商
 */
export type AIProvider = 'gemini' | 'openai' | 'deepseek' | 'qwen' | 'xai';
```

---

## 🔌 API 端点 / API Endpoints

### 健康检查

| 方法 | 端点 | 描述 | 响应 |
|------|------|------|------|
| `GET` | `/api/health` | 服务健康检查 | `{ status: 'ok', timestamp: string }` |

### Agent 配置

| 方法 | 端点 | 描述 | 请求体 | 响应 |
|------|------|------|--------|------|
| `GET` | `/api/agents/config` | 获取所有 Agent 配置 | — | `Agent[]` |
| `GET` | `/api/agents/config/:role` | 获取指定角色 Agent 配置 | — | `Agent` |
| `PUT` | `/api/agents/config/:role` | 更新指定角色 Agent 配置 | `Partial<Agent>` | `Agent` |
| `POST` | `/api/agents/config` | 创建自定义 Agent | `Omit<Agent, 'id'>` | `Agent` |

### 聊天

| 方法 | 端点 | 描述 | 请求体 | 响应 |
|------|------|------|--------|------|
| `POST` | `/api/chat/send` | 发送消息并获取 Agent 回复 | `{ sessionId, content, agentRole? }` | `Message` |
| `GET` | `/api/chat/sessions` | 获取用户所有会话 | — | `ChatSession[]` |
| `POST` | `/api/chat/sessions` | 创建新会话 | `{ title, agents[] }` | `ChatSession` |
| `GET` | `/api/chat/sessions/:id/messages` | 获取会话消息历史 | — | `Message[]` |

### 好友系统

| 方法 | 端点 | 描述 | 请求体 | 响应 |
|------|------|------|--------|------|
| `GET` | `/api/friends` | 获取好友列表 | — | `User[]` |
| `POST` | `/api/friends/request` | 发送好友请求 | `{ targetUserId }` | `FriendRequest` |
| `PUT` | `/api/friends/request/:id` | 处理好友请求 | `{ action: 'accept' \| 'reject' }` | `FriendRequest` |
| `DELETE` | `/api/friends/:userId` | 删除好友 | — | `{ success: boolean }` |

---

## 🔥 Firebase 数据模型 / Firebase Data Model

### Users Collection

```typescript
// Firestore: /users/{userId}
interface UserDocument {
  uid: string;              // Firebase Auth UID
  email: string;            // 用户邮箱
  displayName: string;       // 显示名称
  photoURL?: string;        // 头像 URL
  friends: string[];        // 好友 UID 列表
  createdAt: Timestamp;      // 创建时间
  updatedAt: Timestamp;      // 更新时间
  settings: {
    defaultProvider: AIProvider;  // 默认 AI Provider
    defaultModel: string;         // 默认模型
    theme: 'light' | 'dark';     // 主题偏好
  };
}
```

### Chat Sessions Collection

```typescript
// Firestore: /users/{userId}/sessions/{sessionId}
interface SessionDocument {
  id: string;
  title: string;
  agents: AgentRole[];      // 参与的 Agent 角色
  status: 'active' | 'archived' | 'deleted';
  createdAt: Timestamp;
  updatedAt: Timestamp;
  messageCount: number;
}
```

### Messages Subcollection

```typescript
// Firestore: /users/{userId}/sessions/{sessionId}/messages/{messageId}
interface MessageDocument {
  id: string;
  senderType: 'user' | 'agent';
  senderId: string;
  senderName: string;
  senderRole?: AgentRole;
  content: string;
  provider?: AIProvider;
  model?: string;
  tokenUsage?: {
    prompt: number;
    completion: number;
    total: number;
  };
  createdAt: Timestamp;
}
```

### Friend Requests Collection

```typescript
// Firestore: /friendRequests/{requestId}
interface FriendRequestDocument {
  id: string;
  fromUserId: string;       // 发起者 UID
  toUserId: string;         // 接收者 UID
  status: 'pending' | 'accepted' | 'rejected';
  createdAt: Timestamp;
  processedAt?: Timestamp;
}
```

### Firestore 安全规则概要

```javascript
// firestore.rules (概要)
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // 用户只能读写自己的数据
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    // 会话和消息遵循相同的所有权规则
    match /users/{userId}/sessions/{sessionId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    // 好友请求：双方可见，仅发起者可创建，接收者可更新
    match /friendRequests/{requestId} {
      allow read: if request.auth != null &&
                   (resource.data.fromUserId == request.auth.uid ||
                    resource.data.toUserId == request.auth.uid);
      allow create: if request.auth != null &&
                     request.resource.data.fromUserId == request.auth.uid;
      allow update: if request.auth != null &&
                     resource.data.toUserId == request.auth.uid;
    }
  }
}
```

---

## 🔧 配置说明 / Configuration

### Agent 系统提示词配置

每个 Agent 角色都有预定义的系统提示词，用于指导 AI 的行为和回复风格：

```typescript
const DEFAULT_SYSTEM_PROMPTS: Record<AgentRole, string> = {
  pm: `You are an experienced Product Manager. Analyze requirements from a product perspective,
       consider market positioning, user needs, and business value. Provide structured product insights.`,

  developer: `You are a senior software developer. Evaluate technical feasibility, suggest
              architectures, and provide implementation details. Focus on code quality and performance.`,

  designer: `You are a creative UX/UI designer. Focus on user experience, visual design,
             interaction patterns, and accessibility. Provide design recommendations.`,

  marketer: `You are a strategic marketer. Analyze market trends, suggest positioning strategies,
             and provide growth and promotion ideas. Focus on user acquisition and retention.`,

  user: `You represent the end user perspective. Provide feedback on usability, express needs
         and pain points, and evaluate proposals from a user's point of view.`
};
```

### MCP Server 集成

Model Context Protocol (MCP) 允许 Heya 连接外部工具和数据源：

```typescript
// MCP Server 配置示例
interface MCPConfig {
  serverUrl: string;
  token: string;
  tools: MCPTool[];
}

interface MCPTool {
  name: string;
  description: string;
  inputSchema: Record<string, unknown>;
}
```

---

## 🔗 与 Oasis 生态的关系 / Relationship with Oasis Ecosystem

| 关系维度 | 说明 |
|---------|------|
| **技术验证** | Heya 是 Oasis 在多智能体 AI 交互领域的技术验证产品 |
| **Agent 框架** | 为 Oasis 生态中的其他项目提供 Agent 系统设计参考 |
| **身份集成** | 可与 [OasisBio](https://github.com/Oasis-Company/OasisBio) 集成，为 Agent 提供用户身份上下文 |
| **开源贡献** | 作为 Apache-2.0 开源项目，为社区提供多 Agent 应用的参考实现 |

```
┌──────────────────────────────────────────────┐
│           Oasis 生态系统                        │
├──────────────────────────────────────────────┤
│                                              │
│  Heya (本仓库)                               │
│  ├── 多 Agent 协作框架                         │
│  ├── 多 Provider 支持                          │
│  └── MCP 协议集成                              │
│                                              │
│  可集成方向:                                   │
│  · OasisBio → Agent 身份上下文注入              │
│  · AMAR Engine → 3D 场景中的 Agent 交互         │
│  · Oasis-Standard → 贡献规范参考               │
│                                              │
└──────────────────────────────────────────────┘
```

---

## 📄 许可证 / License

本项目基于 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 开源。

---

## 🔗 链接 / Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Heya)
