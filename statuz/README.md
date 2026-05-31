# statuz

> **AI Agent Runtime Status Protocol** — The situated alignment layer for AI agents and their human principals.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/statuz)
[![npm](https://img.shields.io/badge/npm-@statuz/statuz-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com/package/@statuz/statuz)
[![VS Code](https://img.shields.io/badge/VS_Code-Extension-007ACC?logo=visualstudiocode&logoColor=white)](https://open-vsx.org/extension/statuz)
[![Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue)](https://github.com/Oasis-Company/statuz)
[![Commits](https://img.shields.io/badge/Commits-27+-blue)](https://github.com/Oasis-Company/statuz/commits/main)

---

## Overview

**Memory lets an AI remember the past. Statuz lets an AI understand where it stands, what matters now, and when human direction must be renewed.**

Statuz provides an open, verifiable, extensible stack for expressing **who an agent is, what it is doing, what progress has been made, what relations exist, and when human direction is needed**. It is the missing "situated alignment layer" between memory, tools, skills, projects, and multi-agent systems.

> Statuz is **not** a memory database — it is a compact runtime status protocol.

---

## 📊 Repository Stats

| Metric | Value |
|--------|-------|
| **Version** | 0.5.0 |
| **Commits** | 27+ |
| **License** | Apache-2.0 |
| **Maintainer** | ceaserzhao ([@zbbsdsb](https://github.com/zbbsdsb)) from Oasis Company |

## Three-Layer Architecture

```
┌─────────────────────────────────────┐
│  statuz SYN (Working Draft)         │  Human Governance
│  When to request human direction    │
├─────────────────────────────────────┤
│  statuz niche (Working Draft)       │  Ecological Positioning
│  Where the agent stands in the      │
│  ecosystem, what changes affect it   │
├─────────────────────────────────────┤
│  statuz Core (0.5.0, Stable)        │  Runtime Status
│  Identity, role, goal, progress,    │
│  relations, next_action             │
└─────────────────────────────────────┘
```

## Six Primitives

| Primitive | Description |
|-----------|-------------|
| **identity** | Who the agent is |
| **role** | What the agent does |
| **goal** | What the agent is trying to achieve |
| **progress** | How far along the agent is |
| **relations** | How the agent connects to others |
| **next_action** | What the agent will do next |

## Packages

| Package | Description |
|---------|-------------|
| `@statuz/cli` | CLI tools for init, validate, resume |
| `@statuz/sdk-ts` | TypeScript SDK for programmatic access |
| `@statuz/mcp-server` | MCP (Model Context Protocol) integration |
| VS Code Extension | In-editor validation and tree view |

## Installation

```bash
# Full package
npm install -g @statuz/statuz

# Individual packages
npm install -g @statuz/cli
npm install @statuz/sdk-ts
npm install @statuz/mcp-server
```

## CLI Reference

```bash
# Initialize a new agent status
statuz init --agent dev-agent --project my-ai-project

# Validate status file
statuz validate .statuz/statuz.yaml

# Resume from a status file
statuz resume .statuz/statuz.yaml
```

## Status File Format

```yaml
# .statuz/statuz.yaml
identity:
  name: dev-agent
  version: "1.0"
role: code-assistant
goal: implement authentication module
progress:
  completed: 3
  total: 5
  percentage: 60
relations:
  - agent: team-lead
    type: reports-to
next_action: write unit tests for login endpoint
```

## Ecosystem Role

Statuz provides the **agent runtime governance layer** for the Oasis ecosystem. It gives AI agents operating within AME self-awareness, progress tracking, multi-agent coordination, and human direction capabilities.

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/statuz)
- 📦 [npm Package](https://www.npmjs.com/package/@statuz/statuz)
- 📖 [Specification](https://github.com/Oasis-Company/statuz/blob/main/SPEC.md)
- 🗺️ [Roadmap](https://github.com/Oasis-Company/statuz/blob/main/ROADMAP.md)
