# OasisPCS

> **SAM 3** — Segment Anything with Concepts. Unified foundation model for promptable segmentation.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/OasisPCS)
[![Fork](https://img.shields.io/badge/Fork-of-SAM3-informational)](https://github.com/facebookresearch/sam3)

---

## Overview

A fork of Meta's **SAM 3** (Segment Anything with Concepts) — a unified foundation model that detects, segments, and tracks objects using text or visual prompts. Handles 270K+ unique concepts.

## Key Features

- 🎯 **Open-Vocabulary Segmentation** — Text prompts, points, boxes, masks
- 🔍 **Exhaustive Instance Segmentation** — Any concept
- 🎥 **Video Tracking** — Object detection and tracking
- 📊 **SA-CO Benchmark** — 270K concepts
- 🔄 **SAM 3.1 Object Multiplex** — Shared-memory multi-object tracking

## Quick Start

```bash
conda create -n sam3 python=3.12 && conda activate sam3
pip install torch==2.10.0 torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -e .
```

```python
from sam3.model_builder import build_sam3_image_model
from sam3.model.sam3_image_processor import Sam3Processor

model = build_sam3_image_model()
processor = Sam3Processor(model)
inference_state = processor.set_image(image)
output = processor.set_text_prompt(state=inference_state, prompt="YOUR_TEXT_PROMPT")
```

## Ecosystem Role

Provides visual understanding and segmentation for 3D reconstruction and scene understanding.

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/OasisPCS)
- 🌐 [Meta AI SAM](https://ai.meta.com/sam3/)
- ⬆️ [Upstream: SAM 3](https://github.com/facebookresearch/sam3)
