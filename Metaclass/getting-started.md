# 🚀 Getting Started with Metaclass

> **Inverse the universe** — 认知-物理统一场论框架的快速入门指南。

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/Metaclass)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/Metaclass)

---

## 📋 前置条件 (Prerequisites)

| 依赖项 | 最低版本 | 说明 |
|--------|---------|------|
| **Node.js** | 18+ | 运行时环境 |
| **TypeScript** | 5.0+ | 编译器 |
| **npm** | 9+ | 包管理器 |

> 💡 **提示**：推荐使用 [nvm](https://github.com/nvm-sh/nvm) 管理 Node.js 版本，确保环境一致性。

## 📦 安装步骤 (Installation)

### 1. 克隆仓库

```bash
git clone https://github.com/Oasis-Company/Metaclass.git
cd Metaclass
```

### 2. 安装依赖

```bash
npm install
```

### 3. 构建项目

```bash
npm run build
```

### 4. 验证安装

```bash
npm test
```

安装成功后，你将看到所有测试通过，确认 Metaclass 核心模块已正确加载。

---

## 🧠 核心概念 (Core Concepts)

### Metaclass vs Class

传统面向对象编程 (OOP) 依赖 **继承 (Inheritance)** 来复用行为，而 Metaclass 采用 **属性组合 (Property Composition)** 来定义对象。

| 特性 | Class (传统) | Metaclass |
|------|-------------|-----------|
| 复用机制 | 继承链 (Inheritance Chain) | 属性组合 (Property Composition) |
| 耦合度 | 高 — 子类强依赖父类 | 低 — 属性独立定义 |
| 多态方式 | 接口 / 抽象类 | Distinction 兼容性 |
| 扩展性 | 需修改继承树 | 自由组合新属性 |
| 本体论基础 | 固定分类 | 动态演化 (Evolutionary Ontology) |

### Property Composition (属性组合)

属性组合是 Metaclass 的核心范式。对象不是"属于"某个类，而是"拥有"一组可组合的属性。

```typescript
// ❌ 传统方式：通过继承定义
class Liquid extends Matter {
  viscosity: number;
  temperature: number;
}

class Water extends Liquid {
  freezing: number;
  evaporation: number;
}

// ✅ Metaclass 方式：通过属性组合定义
const Water = Metaclass.compose({
  name: "Water",
  properties: ["state", "temperature", "flow", "evaporation", "freezing"]
});
```

### Ontological Field (本体论场)

Metaclass 的底层模型基于 **Ground Continuum**（基态连续场）概念：

- **Ground Continuum**：未分化的连续场，作为一切的基础状态
- **Distinction Operator**：当压缩模型对场进行分区时，对象从中涌现
- **Persistent Pattern**：存在性由在区分框架下的时间稳定性定义
- **Compression Compatibility**：基于 MDL (Minimum Description Length) 的真理相对性

```
Ground Continuum
    │
    ├── Distinction: "hydrodynamic_flow" → Liquid
    │       └── Properties: viscosity, temperature, flow
    │
    ├── Distinction: "rigid_structure" → Solid
    │       └── Properties: hardness, elasticity, shape
    │
    └── Distinction: "container" → Container
            └── Properties: volume, capacity, contents
```

---

## 💻 代码示例 (Code Examples)

### 1. 定义 Distinction

```typescript
import { Distinction, Metaclass } from '@oasis/metaclass';

// 定义一个 Distinction — 描述"什么是液体"
const LiquidDistinction = new Distinction({
  name: "hydrodynamic_flow",
  description: "物质以流体形式存在，具有粘性和温度属性",
  compress: (groundState) => {
    // 从基态连续场中提取流体特征
    return {
      viscosity: groundState.resistance,
      temperature: groundState.thermalEnergy,
      flow: groundState.movementVector
    };
  },
  encode: (pattern) => {
    // 将模式编码回场表示
    return {
      fluidSignature: pattern.viscosity * pattern.temperature,
      flowDirection: pattern.flow
    };
  }
});

// 注册到 Metaclass 系统
Metaclass.register(LiquidDistinction);
```

### 2. 创建实例

```typescript
// 创建一个 Water 实例
const water = Metaclass.create("Water", {
  state: "liquid",
  temperature: 25.0,
  flow: { x: 0.5, y: 0.0, z: -0.3 },
  evaporation: 0.02,
  freezing: 0.0
});

// 访问属性
console.log(water.temperature); // 25.0
console.log(water.state);       // "liquid"

// 修改属性 — Metaclass 支持时间稳定性追踪
water.temperature = 100.0;
console.log(water.state); // "gas" (自动演化)
```

### 3. 组合属性

```typescript
// 定义基础 Distinction
const ContainerDistinction = new Distinction({
  name: "container",
  compress: (ground) => ({ volume: ground.space, capacity: ground.maxSpace }),
  encode: (pattern) => ({ space: pattern.volume })
});

Metaclass.register(ContainerDistinction);

// 通过组合创建新对象
const Glass = Metaclass.compose("Container", "Liquid", {
  name: "Glass",
  // 可添加组合后的自定义行为
  onCompose: (properties) => {
    return {
      ...properties,
      transparency: 0.95,
      fragility: 0.7
    };
  }
});

// Glass 同时拥有 Container 和 Liquid 的所有属性
const myGlass = Glass.create({
  volume: 300,
  capacity: 500,
  viscosity: 1.0,
  temperature: 20.0
});
```

---

## 🔗 与 AMAR-Engine 的集成 (AMAR-Engine Integration)

Metaclass 是 AMAR-Engine 的本体论基础。以下展示如何在 AMAR-Engine 项目中使用 Metaclass。

### 1. 初始化 AMAR-Engine 项目

```bash
ame init my-virtual-world
cd my-virtual-world
```

### 2. 注册 Metaclass 到 Engine

```typescript
import { AMEEngine } from '@oasis/amar-engine';
import { Metaclass, Distinction } from '@oasis/metaclass';

// 初始化引擎
const engine = new AMEEngine();

// 定义并注册 Distinction
const LiquidDistinction = new Distinction({
  name: "hydrodynamic_flow",
  compress: (ground) => ({
    viscosity: ground.resistance,
    temperature: ground.thermalEnergy
  }),
  encode: (pattern) => ({
    fluidSignature: pattern.viscosity * pattern.temperature
  })
});

// 通过引擎注册
engine.metaclass.register(LiquidDistinction);

// 在引擎中组合对象
engine.metaclass.compose("Container", "Liquid", {
  name: "Glass",
  render: { type: "transparent", opacity: 0.95 }
});
```

### 3. 使用 CLI 快速注册

```bash
# 通过 AMAR-Engine CLI 注册 Metaclass
ame metaclass register Container --properties "volume,capacity,contents"
ame metaclass register Liquid --properties "viscosity,temperature,color"

# 组合 Metaclass
ame metaclass compose Container Liquid --name Glass
```

### 4. 生成 AEID 标识

```bash
ame aeid generate
# 输出: aeid:oasis:7f3a2b1c-4d5e-6f7a-8b9c-0d1e2f3a4b5c
```

---

## ❓ 常见问题 (FAQ)

### Q: Metaclass 和传统 OOP 的 Class 有什么区别？

**A:** Class 依赖继承链来复用代码，子类与父类之间存在强耦合。Metaclass 使用属性组合 (Property Composition)，每个属性独立定义，对象通过组合不同属性来构建，实现了真正的解耦和动态演化。

### Q: 为什么选择 TypeScript 作为主要实现语言？

**A:** TypeScript 的类型系统天然适合表达 Metaclass 的 Distinction 和 Property 模型。类型接口可以精确描述属性组合的约束，而泛型系统支持灵活的组合模式。同时，TypeScript 生态与 AMAR-Engine 无缝集成。

### Q: Metaclass 如何处理对象演化？

**A:** Metaclass 基于 Compression Compatibility (MDL) 来判断对象的稳定性。当环境变化导致现有 Distinction 不再兼容时，对象会自动演化到新的本体论状态。例如，温度升高到 100°C 的 Water 会自动转变为 Gas 状态。

### Q: 可以在不使用 AMAR-Engine 的情况下独立使用 Metaclass 吗？

**A:** 可以。Metaclass 是一个独立的理论框架和协议，可以在任何 TypeScript 项目中使用。AMAR-Engine 提供了完整的引擎集成，但 Metaclass 核心库本身是零依赖的。

### Q: 如何定义自己的 Distinction？

**A:** 创建一个 `Distinction` 实例，提供 `name`、`compress`（从基态提取特征）和 `encode`（将模式编码回场）三个核心方法，然后通过 `Metaclass.register()` 注册即可。详见 [README.md](README.md) 中的 Conceptual API 部分。

---

## 📚 下一步 (Next Steps)

- 📖 阅读完整的 [架构概览](README.md#architecture)
- 🔬 查看 [metaclass-prototype](../metaclass-prototype/) 跨语言参考实现
- 🎮 配置 [AMAR-Engine](../AMAR-Engine/) 进行引擎集成
- 🧪 探索 `experiments/` 目录中的实验性实现
- 🤝 阅读 [贡献指南](contributing.md) 参与项目开发
