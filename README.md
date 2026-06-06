# 🏜️ Oasis Company — Technical Documentation

> **Let's build the Oasisverse from here.**

Welcome to the comprehensive technical documentation for all repositories under the [Oasis-Company](https://github.com/Oasis-Company) GitHub organization.

---

## 📚 Quick Navigation

| Document | Description |
|----------|-------------|
| [🏗️ System Architecture](./ARCHITECTURE.md) | High-level architecture diagrams and data flows |
| [📖 Glossary](./GLOSSARY.md) | Terms, acronyms, and concepts used across the ecosystem |
| [📋 Changelog](./CHANGELOG.md) | Latest updates and repository status |
| [📂 Repository Index](#-repository-overview) | Complete list of all documented repositories |

---

## 🌐 About Oasis Company

Oasis Company is building **the Oasisverse** — a decentralized metaverse ecosystem powered by AI, 3D engines, and novel ontological frameworks. The organization's technology stack spans identity infrastructure, 3D rendering, world reconstruction, AI agents, and autonomous engineering.

---

## 📂 Repository Overview

### 🏗️ Core Engine — AMAR Engine Ecosystem

The central 3D engine and its sensory/processing components.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**AMAR-Engine**](./AMAR-Engine/) | Next-generation 3D engine — central orchestrator with Metaclass system, Skills API, and AEID | TypeScript | [README](./AMAR-Engine/README.md) · [Getting Started](./AMAR-Engine/getting-started.md) · [CLI](./AMAR-Engine/cli.md) · [Contributing](./AMAR-Engine/contributing.md) |
| [**AME-Scanner**](./AME-Scanner/) | Kinetic sensory organ — converts 3DGS radiance fields into structured geometric primitives | C++ | [README](./AME-Scanner/README.md) · [Getting Started](./AME-Scanner/getting-started.md) · [Contributing](./AME-Scanner/contributing.md) |
| [**AME-rector**](./AME-rector/) | Scene understanding and reconstruction — SAM3 + SpatialLM pipeline | TypeScript | [README](./AME-rector/README.md) · [Getting Started](./AME-rector/getting-started.md) · [Contributing](./AME-rector/contributing.md) |
| [**AME-ADMIN-AGENT**](./AME-ADMIN-AGENT/) | AI orchestrator — normalization center (placeholder) | — | [README](./AME-ADMIN-AGENT/README.md) |
| [**AME-UI-Kit**](./AME-UI-Kit/) | Shared design system for AME ecosystem (placeholder) | — | [README](./AME-UI-Kit/README.md) |
| [**AMAR-GENIS**](./AMAR-GENIS/) | Physics simulation backbone — fork of Genesis engine | Python | [README](./AMAR-GENIS/README.md) · [Getting Started](./AMAR-GENIS/getting-started.md) · [Contributing](./AMAR-GENIS/contributing.md) |
| [**Tahoe**](./Tahoe/) | Semantic understanding layer — SpatialLM fork with AME modifications | Python | [README](./Tahoe/README.md) · [Getting Started](./Tahoe/getting-started.md) · [Contributing](./Tahoe/contributing.md) |
| [**statuz**](./statuz/) | AI Agent Runtime Status Protocol — situated alignment for agents | TypeScript | [README](./statuz/README.md) · [Getting Started](./statuz/getting-started.md) · [Contributing](./statuz/contributing.md) |

### 🆔 Identity & Communication

User identity infrastructure and communication layers.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**OasisBio**](./OasisBio/) | Trans-Era Identity Agreement — open identity context for AI era | TypeScript | [README](./OasisBio/README.md) · [Getting Started](./OasisBio/getting-started.md) · [API](./OasisBio/api.md) · [Contributing](./OasisBio/contributing.md) |
| [**OasisWaker**](./OasisWaker/) | Decentralization enabler — contribute cloud resources to the network | TypeScript | [README](./OasisWaker/README.md) |
| [**Oermos**](./Oermos/) | Unified communication layer — type-safe OasisBio API client | TypeScript | [README](./Oermos/README.md) |
| [**oasisbio-models**](./oasisbio-models/) | AI model storage for OasisBio (placeholder) | — | [README](./oasisbio-models/README.md) |

### 🎮 3D & Rendering

3D engines, rendering libraries, and scene interchange formats.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**OasisSDF**](./OasisSDF/) | WebGPU SDF engine — data-driven raymarching, 10K+ objects at 60 FPS | TypeScript | [README](./OasisSDF/README.md) · [Getting Started](./OasisSDF/getting-started.md) · [Contributing](./OasisSDF/contributing.md) |
| [**NeoGodot**](./NeoGodot/) | Multi-platform 2D/3D game engine — fork of Godot | C++ | [README](./NeoGodot/README.md) |
| [**OasisOpenUSD**](./OasisOpenUSD/) | Universal Scene Description — industry standard 3D interchange | C++ | [README](./OasisOpenUSD/README.md) |

### 🧠 AI & Machine Learning

AI models, frameworks, and research tools.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**SpatialLM**](./SpatialLM/) | 3D LLM for structured indoor modeling (NeurIPS 2025) | Python | [README](./SpatialLM/README.md) · [Getting Started](./SpatialLM/getting-started.md) · [Contributing](./SpatialLM/contributing.md) |
| [**ASI-Evolve**](./ASI-Evolve/) | Autonomous research framework — knowledge→hypothesis→experiment loop | Python | [README](./ASI-Evolve/README.md) |
| [**Oasis_DGM**](./Oasis_DGM/) | Darwin Gödel Machine — self-improving coding agent | Python | [README](./Oasis_DGM/README.md) |
| [**OasisDepthseeker**](./OasisDepthseeker/) | Depth Anything V2 — monocular depth estimation (NeurIPS 2024) | Python | [README](./OasisDepthseeker/README.md) |
| [**OasisPCS**](./OasisPCS/) | SAM 3 — segment anything with concepts (270K+ concepts) | Python | [README](./OasisPCS/README.md) |
| [**HY-World-2.0**](./HY-World-2.0/) | Multi-modal world model — reconstruct, generate, simulate 3D worlds | Python | [README](./HY-World-2.0/README.md) |
| [**OpenMythos**](./OpenMythos/) | Claude Mythos architecture — Recurrent-Depth Transformer | Python | [README](./OpenMythos/README.md) |

### 🧬 Ontology

Object definition protocols and frameworks.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**Metaclass**](./Metaclass/) | Cognitive-Physical Unified Field Theory for Digital Universes | TypeScript | [README](./Metaclass/README.md) · [Getting Started](./Metaclass/getting-started.md) · [Contributing](./Metaclass/contributing.md) |
| [**metaclass-prototype**](./metaclass-prototype/) | Cross-language Metaclass reference implementation (6 languages) | C++, Java, Python, Rust, Swift, TS | [README](./metaclass-prototype/README.md) · [Getting Started](./metaclass-prototype/getting-started.md) · [Contributing](./metaclass-prototype/contributing.md) |

### 🤖 Agent Platforms

Autonomous agents, engineering platforms, and workflow tools.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**AgentSociety**](./AgentSociety/) | LLM-native agent simulation for social science research | Python | [README](./AgentSociety/README.md) |
| [**Oasis_wallfacer**](./Oasis_wallfacer/) | Autonomous engineering platform — chat, specs, tasks, code | Go | [README](./Oasis_wallfacer/README.md) |
| [**oasis_dify**](./oasis_dify/) | Visual AI workflow builder — agentic pipeline development | Python, JS | [README](./oasis_dify/README.md) |
| [**oasis-codex**](./oasis-codex/) | OmX — workflow layer for Codex CLI with agent teams | TypeScript | [README](./oasis-codex/README.md) |
| [**oasis-claw-code**](./oasis-claw-code/) | Clean-room agent harness — Python/Rust rewrite | Python, Rust | [README](./oasis-claw-code/README.md) |

### 🌐 Web & Tools

Browser tools, AI applications, and web properties.

| Repository | Description | Language | Docs |
|------------|-------------|----------|------|
| [**Biosurf**](./Biosurf/) | Machine-oriented browser for APIs, crawlers, and AI agents | Rust | [README](./Biosurf/README.md) · [Getting Started](./Biosurf/getting-started.md) |
| [**Heya**](./Heya/) | Multi-agent AI playground | TypeScript | [README](./Heya/README.md) |
| [**Thoth**](./Thoth/) | AI-powered dream journal (early concept) | — | [README](./Thoth/README.md) |
| [**QueueDesk**](./QueueDesk/) | AI-powered internal service desk (early development) | TypeScript | [README](./QueueDesk/README.md) |
| [**colmap**](./colmap/) | Structure-from-Motion and Multi-View Stereo | C++, Python | [README](./colmap/README.md) |
| [**amarenginewebsite**](./amarenginewebsite/) | Amar Engine marketing website | TypeScript | [README](./amarenginewebsite/README.md) |
| [**Oasis-Company-Web-Templete**](./Oasis-Company-Web-Templete/) | Official Oasis Company website template | TypeScript | [README](./Oasis-Company-Web-Templete/README.md) |
| [**Oasis-Company.github.io**](./Oasis-Company.github.io/) | Organization GitHub Pages site | HTML, CSS | [README](./Oasis-Company.github.io/README.md) |

### 📋 Governance & Miscellaneous

Organization governance, IP, and placeholder repositories.

| Repository | Description | Docs |
|------------|-------------|------|
| [**Oasis-Standard**](./Oasis-Standard/) | Contribution guide and standards | [README](./Oasis-Standard/README.md) |
| [**Oasis-Company-IP-lib**](./Oasis-Company-IP-lib/) | Intellectual property library | [README](./Oasis-Company-IP-lib/README.md) |
| [**Oasis-Kiro-Power**](./Oasis-Kiro-Power/) | Placeholder repository | [README](./Oasis-Kiro-Power/README.md) |
| [**Deo-Series**](./Deo-Series/) | Placeholder repository | [README](./Deo-Series/README.md) |
| [**.github**](./.github/) | Organization configuration — community health files, issue templates, security | [README](./.github/README.md) |
| [**CEO_peofile**](./CEO_peofile/) | Founder profile — Ceaser Zhao, organizations and technical background | [README](./CEO_peofile/README.md) |
| [**Oasis-Docs**](./Oasis-Docs/) | This repository — comprehensive documentation for all 44 Oasis-Company repos | [README](./Oasis-Docs/README.md) |

---

## 🗺️ Ecosystem Architecture

```
                        ┌──────────────────┐
                        │   AMAR-Engine    │
                        │  (Central Hub)   │
                        └────────┬─────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
     ┌────────▼──────┐  ┌───────▼───────┐  ┌───────▼───────┐
     │  AME-Scanner  │  │  AME-Admin    │  │    Tahoe       │
     │  (3DGS→Space)│  │  (Normalize)  │  │  (3D LLM→JSON)│
     └───────┬──────┘  └───────────────┘  └───────────────┘
             │                  │
     ┌───────▼──────┐  ┌───────▼───────┐
     │  AME-rector  │  │  AMAR-GENIS   │
     │  (Scene UI)  │  │  (Physics)    │
     └──────────────┘  └───────────────┘

     ┌──────────────────────────────────────┐
     │          Identity Layer              │
     │  OasisBio ←→ Oermos ←→ OasisWaker  │
     └──────────────────────────────────────┘

     ┌──────────────────────────────────────┐
     │          Rendering Layer             │
     │  OasisSDF · NeoGodot · OasisOpenUSD │
     └──────────────────────────────────────┘

     ┌──────────────────────────────────────┐
     │          Ontology Layer              │
     │  Metaclass · metaclass-prototype     │
     └──────────────────────────────────────┘

     ┌──────────────────────────────────────┐
     │          Agent Governance            │
     │  statuz · Oasis_wallfacer · oasis_dify│
     └──────────────────────────────────────┘
```

---

## 📊 Documentation Statistics

| Metric | Count |
|--------|-------|
| **Total repositories documented** | 44 |
| **Total documentation files created** | 80+ |
| **Architecture, glossary & changelog files** | 3 |
| **Repos with full docs** (README + getting-started + contributing) | 14 |
| **Repos with README + getting-started** | 5 |
| **Repos with README + API docs** | 1 |
| **Repos with README only** | 24 |

### Repos by Category

| Category | Count | Maturity |
|----------|-------|----------|
| Core Engine | 8 | Mixed (2 mature, 2 active, 2 placeholder, 2 forks) |
| Identity & Communication | 4 | 2 mature, 2 placeholder |
| 3D & Rendering | 3 | 1 original, 2 forks |
| AI & ML | 7 | All forks, various upstream maturity |
| Ontology | 2 | Original, conceptual |
| Agent Platforms | 5 | All forks |
| Web & Tools | 8 | Mixed |
| Governance & Misc | 7 | Placeholder, config, and profile repos |

---

## 🔗 Quick Links

- 🏠 [Oasis Company on GitHub](https://github.com/Oasis-Company)
- 🌐 [OasisBio Live](https://oasisbio.oasiscompany.org)
- 📦 [statuz on npm](https://www.npmjs.com/package/@statuz/statuz)
- 📦 [OasisSDF on npm](https://www.npmjs.com/package/oasissdf)
- 📦 [OasisWaker on npm](https://www.npmjs.com/package/@oasisbio/oasiswaker)

---

## 📝 License

Documentation is licensed under the same terms as the respective repositories. See individual repository directories for license details.
