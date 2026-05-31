# AMAR Engine (AME)

> **A next-generation 3D engine** — Generate virtual worlds from natural language and real-world captures.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/AMAR-Engine)
[![C++](https://img.shields.io/badge/C++-19.8%25-00599C?logo=c%2B%2B&logoColor=white)](https://github.com/Oasis-Company/AMAR-Engine)
[![Commits](https://img.shields.io/badge/Commits-356+-blue)](https://github.com/Oasis-Company/AMAR-Engine/commits/main)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue)](https://github.com/Oasis-Company/AMAR-Engine)

---

## Overview

AMAR Engine (AME) is the **central orchestrating engine** of the Oasis ecosystem. It generates virtual worlds from both natural language descriptions and real-world captures, serving as a decentralized operating system for virtual reality where the physical behavior of objects is governed by a unique **Metaclass** composition system.

Unlike NeRF or 3DGS, AME generates **true geometric meshes** — every asset is a "solid" entity compatible with standard 3D environments.

> 💡 **Vision**: "Pick the right direction, create miracles; it is not as difficult as reaching the heavens." — ceaserzhao

---

## 📊 Repository Stats

| Metric | Value |
|--------|-------|
| **Language** | TypeScript 78.4%, C++ 19.8%, JavaScript 1.4% |
| **Commits** | 356+ |
| **License** | GPL-3.0 |
| **Status** | Prototype v0.1 |

## Architecture

AME follows a **Triple-Path Architecture** that converges three heterogeneous data streams into a single physical entity:

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  3DGS Path   │   │ Media Path   │   │  LLM API Path│
│ (AME-Scanner)│   │ (Media Loader)│  │ (Semantic    │
│              │   │              │   │  Coder/Tahoe)│
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       │                  │                  │
       └──────────────────┼──────────────────┘
                          ▼
               ┌─────────────────────┐
               │  AME Admin (SAP-01)  │
               │  Normalization Center│
               └──────────┬──────────┘
                          ▼
               ┌─────────────────────┐
               │  Physical Entity    │
               │  (Metaclass + Mesh) │
               └──────────┬──────────┘
                          ▼
               ┌─────────────────────┐
               │  AMAR-GENIS        │
               │  (Physics Engine)  │
               └─────────────────────┘
```

### Key Components

| Component | Purpose |
|-----------|---------|
| **Metaclass System** | Properties are composed, not inherited. Defines what an object is and what it can do |
| **Skills Specification** | RESTful-style specification allowing AI to guide AME on how to build scenes/assets |
| **AEID (Global Identity)** | Every scene and asset gets a worldwide unique ID for registration and tracking |
| **Export Protocols** | Oasis Domains (`.osdm`) for distributed storage, EME World (`.emewd`) binary format |

### Tech Stack

- **Language**: TypeScript
- **Runtime**: Node.js
- **Build**: Vite
- **UI**: React 18, styled-components
- **CLI**: Commander.js, Inquirer, Chalk
- **Testing**: Jest, ts-jest

## Key Features

- 🧬 **Metaclass Composition** — Objects defined by composable properties, not rigid class hierarchies
- 🎯 **Skills API** — AI-driven scene construction through RESTful skill specifications
- 🆔 **AEID Global Identity** — Worldwide unique IDs for every scene and asset
- 🔄 **Triple-Path Convergence** — Merges 3DGS spatial data, multimodal media, and LLM semantics
- 📦 **Export Protocols** — `.osdm` (Oasis Domains) and `.emewd` (EME World binary)

## CLI Reference

```bash
# Install
npm install && npm link

# System
ame init              # Initialize a new AME project
ame status            # Check engine status

# Metaclass
ame metaclass register <name>   # Register a new metaclass
ame metaclass list              # List all registered metaclasses
ame metaclass compose <a> <b>    # Compose two metaclasses

# AEID
ame aeid generate               # Generate a new AEID
ame aeid validate <id>           # Validate an AEID
ame aeid register <id>           # Register an AEID
ame aeid query <id>              # Query AEID information

# Skills
ame skill register <skill>       # Register a skill
ame skill execute <skill> <ctx>  # Execute a skill with context
ame skill list                   # List all skills
```

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [AME-Scanner](../AME-Scanner/) | 3DGS Path — spatial data input |
| [Tahoe](../Tahoe/) | LLM API Path — semantic understanding |
| [AME-rector](../AME-rector/) | Scene reconstruction UI |
| [AMAR-GENIS](../AMAR-GENIS/) | Physics simulation engine |
| [Metaclass](../Metaclass/) | Ontological framework |
| [OasisSDF](../OasisSDF/) | WebGPU rendering layer |

## Repository Structure

```
AMAR-Engine/
├── src/              # Core engine source
│   ├── core/         # Core engine modules
│   └── scanner/      # Scanner integration
├── docs/             # Documentation
├── storage/          # Persistent storage layer
├── public/           # Static web assets
├── package.json      # NPM configuration
├── vite.config.ts    # Vite build config
├── DESIGN_SYSTEM.md  # UI design system spec
└── AMAR_ENGINE_EN.md # English documentation
```

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/AMAR-Engine)
- 📖 [Design System](https://github.com/Oasis-Company/AMAR-Engine/blob/main/DESIGN_SYSTEM.md)
- 🗺️ [Foundation Plan](https://github.com/Oasis-Company/AMAR-Engine/blob/main/foundationplan.md)
