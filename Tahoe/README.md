# Tahoe

> **Semantic understanding layer** for AMAR Engine — A fork of SpatialLM with AME-specific modifications.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/Tahoe)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://github.com/Oasis-Company/Tahoe)
[![Fork](https://img.shields.io/badge/Fork-of-SpatialLM-informational)](https://github.com/manycore-research/SpatialLM)

---

## Overview

Tahoe is a **fork of SpatialLM** customized for the AMAR Engine ecosystem. It is a 3D large language model that processes 3D point cloud data and generates structured 3D scene understanding — including architectural elements (walls, doors, windows) and oriented object bounding boxes with semantic categories.

## AME-Specific Modifications

Tahoe adds critical AME integrations on top of the upstream SpatialLM:

| Feature | Description |
|---------|-------------|
| **AME-Forced JSON Output** | Modified prompt engineering ensures the model outputs only valid JSON |
| **AME Semantic Domain Mapping** | Injects AME domain definitions (e.g., `Furniture.Seating.Sofa`) |
| **Coordinate System Completion** | Adds `original_min`/`original_max` coordinate bounds |
| **JSON Validation with Auto-Retry** | Validates output and retries with stricter prompts on failure |
| **Deterministic Generation** | `temperature=0.0`, `do_sample=False` for consistent outputs |

## Key Features

- 🏠 **Structured 3D Scene Understanding** — Detects walls, doors, windows, and 59 furniture categories
- 📦 **Multiple Detection Modes** — Structured reconstruction, layout estimation, 3D object detection
- 🎯 **User-Specified Categories** — Filter detection to specific furniture types
- 🎥 **Zero-Shot Video Reconstruction** — Works with point clouds from monocular RGB video

## Tech Stack

- **Language**: Python 3.11
- **ML**: PyTorch 2.4.1, CUDA 12.4
- **Point Cloud**: TorchSparse (v1.0), Sonata (v1.1)
- **LLM Backends**: Llama-1B, Qwen-0.5B
- **Visualization**: Rerun

## CLI Reference

```bash
# Basic inference
python inference.py \
  --point_cloud pcd/scene.ply \
  --output scene.json \
  --model_path manycore-research/SpatialLM1.1-Qwen-0.5B

# Object detection with specific categories
python inference.py \
  --point_cloud pcd/scene.ply \
  --output scene.json \
  --model_path manycore-research/SpatialLM1.1-Qwen-0.5B \
  --detect_type object \
  --category bed nightstand

# Architectural elements only
python inference.py \
  --point_cloud pcd/scene.ply \
  --output scene.json \
  --detect_type arch

# Visualization
python visualize.py \
  --point_cloud pcd/scene.ply \
  --layout scene.json \
  --save scene.rrd
```

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [AMAR-Engine](../AMAR-Engine/) | LLM API Path in Triple-Path Architecture |
| [AME-rector](../AME-rector/) | Stage 2 of the processing pipeline |
| [AME-Scanner](../AME-Scanner/) | Receives spatial data from Scanner |
| [SpatialLM](../SpatialLM/) | Upstream project (unmodified fork) |

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Tahoe)
- 📖 [AME Integration Guide](https://github.com/Oasis-Company/Tahoe/blob/main/tahoe.md)
- ⬆️ [Upstream: SpatialLM](https://github.com/manycore-research/SpatialLM)
