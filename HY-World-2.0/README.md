# HY-World-2.0

> **Multi-Modal World Model** — Reconstructing, generating, and simulating 3D worlds.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/HY-World-2.0)
[![Fork](https://img.shields.io/badge/Fork-of-HY-World-informational)](https://github.com/Tencent-Hunyuan/HY-World-2.0)

---

## Overview

A fork of Tencent's **HY-World 2.0** — a multi-modal world model that produces real 3D assets (meshes/3DGS) from text, images, or video.

## Key Features

- 🌍 **World Generation** — Text/image to 3D world (panorama, trajectory, expansion, composition)
- 🔄 **World Reconstruction** — Multi-view/video to 3D via WorldMirror 2.0
- 🎮 **Interactive Exploration** — Character exploration with physics
- 📊 **Gradio Demo** — Interactive web visualization

## Tech Stack

- **Language**: Python 3.10
- **ML**: PyTorch 2.4.0, CUDA 12.4, FlashAttention
- **UI**: Gradio
- **Models**: Hugging Face Diffusers

## Quick Start

```bash
conda create -n hyworld python=3.10
conda activate hyworld
pip install -r requirements.txt

# World Reconstruction
python -m hyworld2.worldrecon.pipeline --input_path path/to/images

# Gradio Demo
python -m hyworld2.worldrecon.gradio_app
```

## Ecosystem Role

Core AI/3D generation — powers Oasis's ability to generate and reconstruct 3D environments.

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/HY-World-2.0)
- 🌐 [HY-World Website](https://3d-models.hunyuan.tencent.com/world/)
- ⬆️ [Upstream: HY-World-2.0](https://github.com/Tencent-Hunyuan/HY-World-2.0)
