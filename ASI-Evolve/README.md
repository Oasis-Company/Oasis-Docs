# ASI-Evolve

> **Autonomous research framework** — Closes the loop between knowledge, hypothesis, experiment, and analysis.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/ASI-Evolve)
[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](https://github.com/Oasis-Company/ASI-Evolve)
[![Fork](https://img.shields.io/badge/Fork-informational)](https://github.com/GAIR-NLP/ASI-Evolve)

---

## Overview

A fork of **ASI-Evolve** — a general agentic framework that autonomously iterates through knowledge, hypothesis, experiment, and analysis until it finds solutions.

## Key Features

- 🤖 **Three-Agent Loop** — Researcher → Engineer → Analyzer
- 🧠 **Cognition Store** — Domain knowledge injection via FAISS embeddings
- 📊 **Experiment Database** — Every trial stored with motivation, code, result
- 🎯 **Sampling Algorithms** — UCB1, greedy, random, MAP-Elites

## Quick Start

```bash
pip install -r requirements.txt
python main.py --experiment infer_scheduler --steps 40 --sample-n 3
```

## Ecosystem Role

Provides autonomous research and optimization capabilities for Oasis systems.

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/ASI-Evolve)
- ⬆️ [Upstream: ASI-Evolve](https://github.com/GAIR-NLP/ASI-Evolve)
