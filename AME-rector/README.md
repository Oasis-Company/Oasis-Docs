# AME Rector

> **Understand the world, reconstruct the world** — Scene understanding and reconstruction for AMAR Engine.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/AME-rector)
[![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)](https://github.com/Oasis-Company/AME-rector)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/AME-rector)

---

## Overview

AME Rector is the **scene understanding and reconstruction component** of the AMAR Engine. It processes 3D point clouds using SAM3 (segment anything) and SpatialLM to generate structured scene layouts — walls, doors, windows, objects — and feeds them into the AME Information Pool.

## Processing Pipeline

```
3D Point Cloud
      │
      ▼
┌─────────────────┐
│  Stage 1: SAM3  │  Point cloud segmentation
└────────┬────────┘
         ▼
┌─────────────────┐
│  Stage 2: Tahoe │  Layout prediction (SpatialLM)
│  (SpatialLM)    │
└────────┬────────┘
         ▼
┌─────────────────┐
│  AME Semantic   │  Domain mapping
│  Domain Mapping │
└────────┬────────┘
         ▼
  Information Pool
  (Structured JSON)
```

## Key Features

- **Two-Stage Pipeline**: SAM3 segmentation → SpatialLM layout prediction
- **Information Pool Integration**: Outputs structured scene data with AME semantic domain mapping
- **AME Workbench UI**: Component-based interface following the "instrument, not an app" philosophy
- **State Machine**: Precise state tracking (Idle → Input Ready → Configured → Processing → Done/Error)

## Tech Stack

- **UI**: React + Vite + TypeScript
- **AI**: SpatialLM (3D LLM), SAM3 (segmentation model)
- **License**: MIT

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [AMAR-Engine](../AMAR-Engine/) | Central orchestrator |
| [AME-Scanner](../AME-Scanner/) | Provides 3DGS input data |
| [Tahoe](../Tahoe/) | Stage 2 layout prediction engine |
| [OasisPCS](../OasisPCS/) | SAM3 segmentation model |
| [SpatialLM](../SpatialLM/) | 3D understanding model |

## Repository Structure

```
AME-rector/
├── ame-rector-ui/       # React+Vite frontend
│   └── src/             # UI source code
├── prepare/
│   ├── SpatialLM-main/  # Bundled SpatialLM dependency
│   └── sam3-main/       # Bundled SAM3 dependency
├── Design_Manifesto.md  # UI design philosophy
└── component_Interaction_manifesto.md  # Interaction design spec
```

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/AME-rector)
- 🎨 [Design Manifesto](https://github.com/Oasis-Company/AME-rector/blob/main/Design_Manifesto.md)
