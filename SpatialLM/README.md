# SpatialLM

> **Training Large Language Models for Structured Indoor Modeling** — 3D LLM for point cloud understanding.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/SpatialLM)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://github.com/Oasis-Company/SpatialLM)
[![NeurIPS 2025](https://img.shields.io/badge/NeurIPS_2025-red)](https://github.com/manycore-research/SpatialLM)
[![Fork](https://img.shields.io/badge/Fork-informational)](https://github.com/manycore-research/SpatialLM)

---

## Overview

SpatialLM is a **3D large language model** that processes 3D point cloud data and generates structured 3D scene understanding — architectural elements (walls, doors, windows) and oriented object bounding boxes with 59 furniture categories. Accepted at **NeurIPS 2025**.

> This is an unmodified fork of the upstream [SpatialLM](https://github.com/manycore-research/SpatialLM) project. For AME-specific modifications, see [Tahoe](../Tahoe/).

## Key Features

- 🏠 **Structured Indoor 3D Reconstruction** — From point clouds
- 📐 **Layout Estimation** — Walls, doors, windows
- 🪑 **3D Object Detection** — 59 furniture categories
- 🎯 **User-Specified Categories** — Filter to specific types
- 📹 **Multi-Source Input** — Monocular video, RGBD, LiDAR

## Model Variants

| Model | Size | Backbone |
|-------|------|----------|
| SpatialLM1.1-Llama-1B | 1B | Llama |
| SpatialLM1.1-Qwen-0.5B | 0.5B | Qwen |

## Tech Stack

- **Language**: Python 3.11
- **ML**: PyTorch 2.4.1, CUDA 12.4
- **Point Cloud**: TorchSparse (v1.0), Sonata (v1.1)
- **LLM**: Hugging Face Transformers
- **Visualization**: Rerun

## Ecosystem Role

Provides 3D spatial understanding for Oasis's metaverse — converting real-world scans into structured 3D representations.

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/SpatialLM)
- 📄 [NeurIPS 2025 Paper](https://manycore-research.github.io/SpatialLM)
- 🏗️ [AME Version: Tahoe](../Tahoe/) — AME-specific modifications
