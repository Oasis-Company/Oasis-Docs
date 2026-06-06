# Oasis-Company-Web-Templete

> **Oasis Web Template** -- 统一的运动与初始化系统，为所有 Oasis 应用定义"启动序列"（Boot Sequence）

[![TypeScript](https://img.shields.io/badge/TypeScript-76.2%25-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/Oasis-Company-Web-Templete)
[![HTML](https://img.shields.io/badge/HTML-14%25-E34F26?logo=html5&logoColor=white)](https://github.com/Oasis-Company/Oasis-Company-Web-Templete)
[![CSS](https://img.shields.io/badge/CSS-9.8%25-1572B6?logo=css3&logoColor=white)](https://github.com/Oasis-Company/Oasis-Company-Web-Templete)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://github.com/Oasis-Company/Oasis-Company-Web-Templete)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://github.com/Oasis-Company/Oasis-Web-Templete)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](https://github.com/Oasis-Company/Oasis-Company-Web-Templete/blob/main/LICENSE)

---

## 📋 项目概述

Oasis Web Template 是 Oasis Company 的**统一 Web 模板系统**，其核心使命是为所有 Oasis 应用定义一套标准化的"启动序列"（Boot Sequence）。这不仅仅是 UI 模板，更是一套**视觉实例化系统** -- 当用户打开任何 Oasis 应用时，都会经历一段精心设计的粒子运动与聚合过程，将 Oasis 品牌从虚无中"诞生"出来。

这套系统定义了统一的运动原语（Motion Primitives）、动画变体（Animation Variants）和配置方案，确保整个 Oasisverse 拥有一致的视觉语言和品牌体验。

## 🌀 核心概念：Boot Sequence

Boot Sequence 是 Oasis 应用的**视觉实例化过程** -- 从空白画布到完整界面的过渡动画。它由以下要素组成：

### 运动原语（Motion Primitives）

| 原语 | 描述 |
|------|------|
| **Attraction Field** | 吸引力场 -- 粒子被吸引向目标位置聚集，模拟引力效果 |
| **Noise Field** | 噪声场 -- 基于 Perlin/Simplex 噪声的有机运动，产生自然流动感 |
| **Formation** | 编队 -- 粒子从随机分布逐渐排列成预定义的几何形态 |

### 动画变体（Animation Variants）

| 变体 | 描述 | 适用场景 |
|------|------|----------|
| **Ember Birth** | 火焰诞生 -- 粒子如余烬般从中心迸发并凝聚 | 产品级应用，强调能量与创造力 |
| **Dreambase** | 梦境基底 -- 柔和的噪声场驱动粒子缓缓汇聚 | 沉浸式体验，强调宁静与深度 |

## 🛠 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 19 | UI 组件框架 |
| Vite | 8 | 构建工具 |
| TypeScript | 6 | 类型安全开发 |
| HTML Canvas | -- | 粒子渲染画布 |
| CSS | -- | 样式与动画过渡 |

## 📦 安装指南

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/Oasis-Company-Web-Templete.git
cd Oasis-Company-Web-Templete

# 2. 安装依赖
npm install

# 3. 启动开发服务器
npm run dev

# 4. 构建生产版本
npm run build
```

## 📂 目录结构

```
Oasis-Company-Web-Templete/
├── configs/                # 动画配置文件
│   ├── default.json         # 默认配置（Ember Birth）
│   └── dreambase.json       # Dreambase 变体配置
├── examples/               # 使用示例
│   └── basic-usage.*        # 基础集成示例
├── primitives/              # 运动原语实现
│   ├── attraction-field.*  # 吸引力场原语
│   ├── noise-field.*        # 噪声场原语
│   └── formation.*          # 编队原语
├── specs/                   # 技术规范文档
│   └── boot-sequence-spec.* # Boot Sequence 规范
├── src/
│   ├── core/                # 核心引擎
│   │   ├── engine.*         # 动画引擎主循环
│   │   └── scheduler.*      # 帧调度器
│   └── particles/           # 粒子系统
│       ├── particle.*       # 粒子数据结构
│       ├── emitter.*        # 粒子发射器
│       └── renderer.*       # Canvas 渲染器
├── manifest.md              # 项目宣言（Manifesto）
├── vite.config.ts
└── package.json
```

## ⚙️ 配置说明

### default.json -- 默认配置（Ember Birth）

```json
{
  "variant": "ember-birth",
  "particles": {
    "count": 500,
    "initialSpread": 400,
    "lifespan": 3000
  },
  "motion": {
    "attractionStrength": 0.02,
    "noiseScale": 0.005,
    "damping": 0.95
  },
  "duration": 4000
}
```

### dreambase.json -- Dreambase 变体

```json
{
  "variant": "dreambase",
  "particles": {
    "count": 800,
    "initialSpread": 600,
    "lifespan": 5000
  },
  "motion": {
    "attractionStrength": 0.008,
    "noiseScale": 0.003,
    "noiseOctaves": 4,
    "damping": 0.98
  },
  "duration": 6000
}
```

## 📖 API 文档

### `playOasisBoot(options?)`

启动 Oasis Boot Sequence 动画。

```typescript
import { playOasisBoot } from '@oasis/web-template';

// 使用默认配置
await playOasisBoot();

// 使用自定义配置
await playOasisBoot({
  variant: 'dreambase',
  canvas: document.getElementById('boot-canvas'),
  config: {
    particles: { count: 1000 },
    duration: 5000
  },
  onComplete: () => {
    console.log('Boot sequence complete!');
    // 显示主应用界面
  }
});
```

**参数说明**：

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `variant` | `'ember-birth' \| 'dreambase'` | `'ember-birth'` | 动画变体 |
| `canvas` | `HTMLCanvasElement` | 自动创建 | 渲染目标画布 |
| `config` | `Partial<BootConfig>` | -- | 覆盖默认配置 |
| `onComplete` | `() => void` | -- | 动画完成回调 |
| `onProgress` | `(progress: number) => void` | -- | 进度回调 (0-1) |

## 💡 使用示例

### 在 React 应用中集成

```tsx
import { useEffect, useRef } from 'react';
import { playOasisBoot } from '@oasis/web-template';

function App() {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [ready, setReady] = useState(false);

  useEffect(() => {
    playOasisBoot({
      canvas: canvasRef.current!,
      variant: 'ember-birth',
      onComplete: () => setReady(true),
    });
  }, []);

  return (
    <>
      <canvas ref={canvasRef} style={{ position: 'fixed', inset: 0 }} />
      {ready && <MainApplication />}
    </>
  );
}
```

## 🌿 与 Oasis 生态关系

Oasis Web Template 是 Oasisverse 的**视觉基础设施**，为所有 Oasis 应用提供统一的品牌启动体验：

| 消费方 | 说明 |
|--------|------|
| [amarenginewebsite](https://github.com/Oasis-Company/amarenginewebsite) | AMAR Engine 展示网站使用此模板 |
| [Oasis-Company.github.io](https://github.com/Oasis-Company/Oasis-Company.github.io) | 组织主页可集成 Boot Sequence |
| [AME-UI-Kit](https://github.com/Oasis-Company/AME-UI-Kit) | UI 组件库内嵌 Boot Sequence 触发器 |
| 所有 Oasis Web 应用 | 统一的视觉启动标准 |

## 📜 项目宣言

> 详见仓库中的 `manifest.md` -- Oasis Web Template 的设计哲学与技术愿景。

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Oasis-Company-Web-Templete)
- 📄 [License: ISC](https://github.com/Oasis-Company/Oasis-Company-Web-Templete/blob/main/LICENSE)
