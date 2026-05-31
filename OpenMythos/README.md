# OpenMythos

> **Theoretical reconstruction of the Claude Mythos architecture** — Recurrent-Depth Transformer.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/OpenMythos)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/OpenMythos)
[![Fork](https://img.shields.io/badge/Fork-informational)](https://github.com/kyegomez/OpenMythos)

---

## Overview

A fork of **OpenMythos** — a theoretical implementation of the Claude Mythos model architecture (Recurrent-Depth Transformer). Supports switchable MLA/GQA attention and sparse MoE with routed and shared experts.

## Key Features

- 🔄 **Recurrent-Depth Transformer** — Looped transformer architecture
- 🎭 **Three-Stage Design** — Prelude, Recurrent Block (looped T times), Coda
- 🔀 **Switchable Attention** — MLA or GQA
- 🧩 **Sparse MoE** — Routed and shared experts
- 📏 **1B–1T Parameters** — Pre-configured model variants

## Quick Start

```bash
pip install open-mythos
```

```python
from open_mythos import mythos_7b, OpenMythos
cfg = mythos_7b()
model = OpenMythos(cfg)
logits = model(ids, n_loops=4)
```

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/OpenMythos)
- ⬆️ [Upstream: OpenMythos](https://github.com/kyegomez/OpenMythos)
