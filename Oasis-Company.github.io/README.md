# Oasis-Company.github.io

> **Oasis Company 组织官方主页** -- "Let's build the Oasisverse from here."

[![CSS](https://img.shields.io/badge/CSS-42.5%25-1572B6?logo=css3&logoColor=white)](https://github.com/Oasis-Company/Oasis-Company.github.io)
[![JavaScript](https://img.shields.io/badge/JavaScript-34.3%25-F7DF1E?logo=javascript&logoColor=black)](https://github.com/Oasis-Company/Oasis-Company.github.io)
[![HTML](https://img.shields.io/badge/HTML-23.2%25-E34F26?logo=html5&logoColor=white)](https://github.com/Oasis-Company/Oasis-Company.github.io)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-222222?logo=github&logoColor=white)](https://oasis-company.github.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Oasis-Company/Oasis-Company.github.io/blob/main/LICENSE)

---

## 📋 项目概述

Oasis-Company.github.io 是 **Oasis Company** 的 GitHub Pages 组织主页，也是 Oasisverse 的入口门户。页面展示 Oasis Company 的愿景、项目矩阵和生态布局，向访问者传递 "Let's build the Oasisverse from here" 的核心理念。

🌐 **在线访问**: [oasis-company.github.io](https://oasis-company.github.io)

## ✨ 页面特色

- 🌌 **沉浸式视觉** -- 深色主题配合动态背景，营造 Oasisverse 氛围
- 📊 **项目矩阵** -- 清晰展示 Oasis 生态中的所有项目及其关系
- 🔗 **生态导航** -- 一键跳转到各子项目仓库和文档
- ⚡ **零依赖** -- 纯原生 HTML/CSS/JS，加载极速，无框架开销
- 📱 **响应式设计** -- 适配各种屏幕尺寸

## 🛠 技术栈

| 技术 | 占比 | 说明 |
|------|------|------|
| CSS | 42.5% | 自定义样式系统，CSS 变量驱动的主题 |
| JavaScript | 34.3% | 原生 JS，动态内容加载与交互 |
| HTML | 23.2% | 语义化 HTML 结构 |

> 💡 **设计决策**: 本站采用纯原生技术栈（无 React/Vue/Svelte 等框架），确保 GitHub Pages 部署的极简性和极致加载性能。

## 🚀 部署方式

### GitHub Pages 自动部署

本仓库通过 GitHub Pages 自动部署，推送至 `main` 分支后自动生效：

```
GitHub Push → GitHub Actions → GitHub Pages CDN → https://oasis-company.github.io
```

### 部署配置

- **Source**: `main` 分支 `/ (root)`
- **Custom Domain**: 可配置自定义域名
- **HTTPS**: GitHub 自动提供 SSL 证书

## 📂 目录结构

```
Oasis-Company.github.io/
├── index.html            # 主页入口
├── css/
│   ├── style.css         # 主样式文件
│   ├── variables.css     # CSS 变量与主题定义
│   └── animations.css     # 动画与过渡效果
├── js/
│   ├── main.js           # 主逻辑脚本
│   └── projects.js        # 项目数据与渲染
├── assets/
│   ├── images/           # 图片资源
│   └── icons/            # 图标资源
└── README.md
```

## 📝 内容更新方法

### 更新项目列表

编辑 `js/projects.js` 中的项目数据数组：

```javascript
const projects = [
  {
    name: 'AMAR-Engine',
    description: '下一代 3D 引擎',
    url: 'https://github.com/Oasis-Company/AMAR-Engine',
    tier: 'A',
    tags: ['3D', 'Engine', 'Rendering']
  },
  // 添加新项目...
];
```

### 更新页面样式

修改 `css/variables.css` 中的 CSS 变量：

```css
:root {
  --color-primary: #6366f1;
  --color-bg-dark: #0a0a0f;
  --color-text: #e2e8f0;
  --font-heading: 'Inter', sans-serif;
}
```

### 添加新页面

1. 在根目录创建新的 `.html` 文件
2. 在 `css/` 中添加对应样式
3. 更新 `index.html` 中的导航链接

## 🎨 自定义说明

### 主题配置

本站使用 CSS 变量实现主题系统，可在 `css/variables.css` 中统一修改：

| 变量 | 用途 | 默认值 |
|------|------|--------|
| `--color-primary` | 主色调 | `#6366f1` |
| `--color-bg-dark` | 深色背景 | `#0a0a0f` |
| `--color-bg-card` | 卡片背景 | `#1a1a2e` |
| `--color-text` | 正文文字 | `#e2e8f0` |
| `--color-accent` | 强调色 | `#818cf8` |

### 添加动画

在 `css/animations.css` 中定义新的动画关键帧：

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

## 🌿 与 Oasis 生态关系

本站是 Oasisverse 的**门面入口**，连接所有 Oasis 子项目：

- 📊 展示 Oasis 完整的项目矩阵（A/B/C 三级分类）
- 🔗 提供到各子项目仓库、文档站和演示站的导航
- 🎨 视觉风格与 [Oasis-Company-Web-Templete](https://github.com/Oasis-Company/Oasis-Company-Web-Templete) 保持一致
- 📢 发布 Oasis Company 的最新动态和里程碑

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Oasis-Company.github.io)
- 🌐 [Live Site](https://oasis-company.github.io)
- 📄 [License: MIT](https://github.com/Oasis-Company/Oasis-Company.github.io/blob/main/LICENSE)
