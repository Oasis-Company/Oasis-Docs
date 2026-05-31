# OasisSDF

> **High-performance WebGPU SDF engine** — Compute shapes via GPU raymarching, not mesh loading.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/OasisSDF)
[![WebGPU](https://img.shields.io/badge/WebGPU-WGSL-blue)](https://github.com/Oasis-Company/OasisSDF)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/OasisSDF)
[![npm](https://img.shields.io/badge/npm-oasissdf-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com/package/oasissdf)

---

## Overview

OasisSDF is a **data-driven WebGPU SDF (Signed Distance Field) engine** for the next-generation web. It computes shapes via GPU raymarching instead of loading mesh models, enabling massive dynamic scenes with zero draw call overhead.

## Key Features

- 🚀 **10,000+ dynamic objects at 60+ FPS**
- 📦 **Under 40KB core bundle** — Zero external dependencies
- 🎯 **Single draw call rendering**
- 🔢 **Pure data-driven** — All object states in StorageBuffers
- 🧊 **Infinite procedural capabilities** — Resolution-independent, metaballs, real-time boolean ops
- ⚡ **Static WGSL shader kernel** — Zero runtime shader compilation
- 📐 **16-byte aligned memory protocol** — Strict TypeScript ↔ WGSL struct alignment

## Comparison

| Feature | Traditional Mesh | OasisSDF |
|---------|-----------------|----------|
| Draw calls | O(n) | **1** |
| Dynamic objects | Limited | **10,000+** |
| Boolean ops | Pre-computed | **Real-time** |
| Bundle size | 100KB+ | **<40KB** |
| Dependencies | Multiple | **Zero** |
| Resolution | Fixed | **Infinite** |

## Installation

```bash
npm install oasissdf
```

## Quick Start

```typescript
import { Engine, SDFObject } from 'oasissdf';

// Create engine
const engine = new Engine({
  canvas: document.getElementById('gl')
});

// Add objects
const sphere = new SDFObject({
  type: 1,        // Sphere
  pos: [0, 0, -5],
  radius: 1.0
});

const box = new SDFObject({
  type: 2,        // Box
  pos: [2, 0, -5],
  size: [1, 1, 1]
});

engine.addObject(sphere);
engine.addObject(box);

// Render
engine.render();
```

## Tech Stack

- **Language**: TypeScript
- **GPU**: WebGPU (WGSL shaders)
- **Build**: Vite
- **Testing**: Vitest
- **Dependencies**: None

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [AMAR-Engine](../AMAR-Engine/) | 3D rendering layer for AME |
| [Metaclass](../Metaclass/) | Object definitions rendered via SDF |
| [OasisOpenUSD](../OasisOpenUSD/) | Scene interchange format |

## Repository Structure

```
OasisSDF/
├── src/       # Core engine source
├── dist/      # Built output
├── docs/      # Documentation
├── examples/  # Example implementations
├── tests/     # Test suites
├── assets/    # Media assets
└── reports/   # Performance reports
```

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/OasisSDF)
- 📦 [npm Package](https://www.npmjs.com/package/oasissdf)
