# AMAR-GENIS

> **Physics simulation backbone** for the AMAR Engine — A fork of the Genesis physics engine.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/AMAR-GENIS)
[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](https://github.com/Oasis-Company/AMAR-GENIS)
[![Fork](https://img.shields.io/badge/Fork-of-Genesis-informational)](https://github.com/Genesis-Embodied-AI/Genesis)

---

## Overview

AMAR-GENIS is a **fork of the Genesis physics engine**, customized to serve as the physics simulation backbone of the AMAR Engine ecosystem. It provides real-time physical simulation for reconstructed virtual worlds, enforcing AME's Metaclass-based physical laws.

## Key Features

- ⚡ **Ultra-Fast Simulation** — Over 43 million FPS for Franka arm on RTX 4090
- 🌍 **Universal Physics** — Rigid bodies, liquids, gases, deformable objects, thin-shell objects, granular materials
- 💻 **Cross-Platform** — Linux, macOS, Windows; CPU, NVIDIA, AMD, Apple Metal
- 🎨 **Photo-Realistic Rendering** — Native ray-tracing via LuisaRender
- 🧮 **Differentiability** — MPM solver and Tool Solver support differentiability
- 🤖 **Robot Compatibility** — Robotic arms, legged robots, drones, soft robots

## Physics Solvers

| Solver | Type | Description |
|--------|------|-------------|
| Rigid Body | Rigid | Standard rigid body dynamics |
| MPM | Material Point | Deformable materials, fluids |
| SPH | Smoothed Particle | Fluid simulation |
| FEM | Finite Element | Elastic deformation |
| PBD | Position-Based | Real-time constraints |
| Stable Fluid | Grid-based | Smoke, fire simulation |

## AME Integration

AMAR-GENIS integrates with the AME ecosystem through:

- **Physical Handle Binding** — Links physical entities to AME metaclass definitions
- **Real-Time Metaclass Injection** — Parses metaclass tags to change physical constants without restarting
- **Topological Mutation** — Supports 3DGS dynamic flow mutations

## Tech Stack

- **Language**: Python (with C++/CUDA backends via Taichi)
- **Compute**: CPU, NVIDIA GPU (CUDA), AMD GPU (ROCm/HIP), Apple Metal
- **Rendering**: LuisaRender (ray-tracing), PyRender (rasterization)
- **License**: Apache 2.0

## Quick Start

```bash
# Install via pip
pip install genesis-world

# Or from source
git clone https://github.com/Oasis-Company/AMAR-GENIS.git
cd AMAR-GENIS
pip install -e ".[dev]"
```

```python
import genesis as gs
gs.init(backend=gs.gpu)
```

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [AMAR-Engine](../AMAR-Engine/) | Central orchestrator — sends physical entity definitions |
| [AME-Scanner](../AME-Scanner/) | Provides spatial data for physics binding |
| [Metaclass](../Metaclass/) | Defines physical properties via composition |

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/AMAR-GENIS)
- 📖 [Genesis Documentation](https://genesis-world.readthedocs.io)
- ⬆️ [Upstream: Genesis](https://github.com/Genesis-Embodied-AI/Genesis)
