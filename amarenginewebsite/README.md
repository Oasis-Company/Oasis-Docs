# amarenginewebsite

> **AMAR Engine 官方展示网站** -- 下一代 3D 引擎的营销与展示门户

[![TypeScript](https://img.shields.io/badge/TypeScript-86.1%25-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/amarenginewebsite)
[![CSS](https://img.shields.io/badge/CSS-13.1%25-1572B6?logo=css3&logoColor=white)](https://github.com/Oasis-Company/amarenginewebsite)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)](https://amarenginewebsite.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Oasis-Company/amarenginewebsite/blob/main/LICENSE)

---

## 📋 项目概述

amarenginewebsite 是 **AMAR Engine** 的官方营销与展示网站，向开发者和创作者展示 AMAR Engine 的核心能力、技术特性和应用场景。网站部署在 Vercel 上，提供流畅的浏览体验和现代化的视觉设计。

🌐 **在线访问**: [amarenginewebsite.vercel.app](https://amarenginewebsite.vercel.app)

## ✨ 网站特色

- 🎨 **现代化 UI 设计** -- 精心打造的视觉体验，突出 AMAR Engine 的技术美学
- ⚡ **极速加载** -- Vercel Edge Network 全球加速分发
- 📱 **响应式布局** -- 完美适配桌面端和移动端
- 🎬 **交互式演示** -- 内嵌 AMAR Engine 实时渲染效果展示
- 🌍 **国际化就绪** -- 多语言支持架构

## 🛠 技术栈

| 技术 | 占比 | 用途 |
|------|------|------|
| TypeScript | 86.1% | 核心开发语言，类型安全 |
| CSS | 13.1% | 样式系统与动画 |
| HTML | 0.8% | 页面结构 |
| Vite | -- | 构建工具，极速 HMR |
| React | -- | UI 组件框架 |
| Tailwind CSS | -- | 原子化 CSS 框架 |
| Vercel | -- | 部署平台，Edge Functions |

## 🚀 部署信息

网站通过 **Vercel** 进行持续部署：

- **域名**: [amarenginewebsite.vercel.app](https://amarenginewebsite.vercel.app)
- **部署方式**: Git Push 自动触发 Vercel 构建
- **CDN**: Vercel Edge Network 全球节点
- **SSL**: 自动 HTTPS 证书管理

## 💻 本地开发

### 前置条件

- Node.js 18+
- npm 或 pnpm

### 步骤

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/amarenginewebsite.git
cd amarenginewebsite

# 2. 安装依赖
npm install

# 3. 启动开发服务器
npm run dev

# 4. 构建生产版本
npm run build

# 5. 预览生产构建
npm run preview
```

## 📂 页面结构

```
amarenginewebsite/
├── src/
│   ├── pages/           # 页面路由
│   │   ├── index.*      # 首页 -- 引擎概览与核心特性
│   │   ├── features.*   # 特性页 -- 详细技术介绍
│   │   └── showcase.*   # 展示页 -- 案例与演示
│   ├── components/      # 可复用组件
│   │   ├── Hero.*       # 首屏大图组件
│   │   ├── Navbar.*     # 导航栏
│   │   └── Footer.*     # 页脚
│   ├── assets/          # 静态资源（图片、视频）
│   └── styles/          # 全局样式
├── public/              # 公共静态文件
├── index.html           # HTML 入口
├── vite.config.ts       # Vite 配置
└── package.json
```

## 🔗 与 AMAR Engine 主仓库关系

| 仓库 | 关系 | 说明 |
|------|------|------|
| [AMAR-Engine](https://github.com/Oasis-Company/AMAR-Engine) | 核心引擎 | AMAR Engine 主仓库，包含引擎核心代码 |
| [AMAR-GENIS](https://github.com/Oasis-Company/AMAR-GENIS) | 生成式模块 | AMAR Engine 的生成式 AI 扩展 |
| **amarenginewebsite** | 展示网站 | 本仓库，AMAR Engine 的对外展示门户 |

本网站是 AMAR Engine 生态的"门面"，负责向外部开发者、创作者和合作伙伴展示引擎能力。网站中嵌入的演示效果直接调用 AMAR Engine 的渲染能力。

## 🌿 与 Oasis 生态关系

作为 Oasis Company 旗下 AMAR Engine 产品线的官方展示网站，本仓库遵循：

- **Oasis-Company-Web-Templete** -- 使用 Oasis 统一的 Web 模板和 Boot Sequence 动效系统
- **Oasis-Standard** -- 遵循 Oasis 统一的代码规范和工程标准
- **AME-UI-Kit** -- 复用 AME UI 组件库中的设计组件

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/amarenginewebsite)
- 🌐 [Live Demo](https://amarenginewebsite.vercel.app)
- 📄 [License: MIT](https://github.com/Oasis-Company/amarenginewebsite/blob/main/LICENSE)
