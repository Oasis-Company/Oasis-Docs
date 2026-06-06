# OasisDepthseeker

> **Depth Anything V2** -- 单目深度估计基础模型，从单张图片/视频生成高质量深度图

[![Python](https://img.shields.io/badge/Python-99.5%25-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/OasisDepthseeker)
[![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-red)](https://depth-anything-v2.github.io)
[![License](https://img.shields.io/badge/License-Apache_2.0%20/%20CC--BY--NC--4.0-blue.svg)](https://github.com/Oasis-Company/OasisDepthseeker)
[![Fork](https://img.shields.io/badge/Fork-of-DepthAnything-informational)](https://github.com/DepthAnything/Depth-Anything-V2)
[![Paper](https://img.shields.io/badge/Paper-arXiv_2406.09414-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2406.09414)

---

## 📋 项目概述

OasisDepthseeker 是 **Depth Anything V2** 的 Oasis fork，这是一个更强大的单目深度估计（Monocular Depth Estimation）基础模型。它能够从单张图片或视频帧中生成高质量的相对深度图和度量深度图，支持 4 种不同规模的模型，从小型 24.8M 参数到巨型 1.3B 参数。

Oasis Company 将此模型集成到 **AME-Scanner** 中，为 Oasisverse 的 3D 重建和空间理解提供深度感知能力。

> 📖 **论文**: Yang et al., "Depth Anything V2", NeurIPS 2024, arXiv:2406.09414

## 📏 四个模型对比

| 模型 | 参数量 | 精度 | 速度 | 适用场景 |
|------|--------|------|------|----------|
| **Small** | 24.8M | 基础 | 极快 | 移动端、实时推理 |
| **Base** | 93.6M | 良好 | 快 | 边缘设备、一般用途 |
| **Large** | 347M | 优秀 | 中等 | 桌面端、高质量需求 |
| **Giant** | 1.3B | 最优 | 慢 | 服务器端、研究用途 |

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| Python | 核心框架 |
| PyTorch | 深度学习训练与推理 |
| Hugging Face Transformers | 模型分发与加载 |
| Gradio | 交互式 Web 演示 |
| OpenCV | 图像/视频 I/O 处理 |

## 📦 安装指南

```bash
# 1. 克隆仓库
git clone https://github.com/Oasis-Company/OasisDepthseeker.git
cd OasisDepthseeker

# 2. 安装依赖
pip install -r requirements.txt

# 3. （可选）安装 Transformers 支持
pip install transformers
```

## 🚀 Python API 使用

### 相对深度估计

```python
import torch
from depth_anything_v2.dpt import DepthAnythingV2

# 选择模型
model = DepthAnythingV2(
    model_size="large",        # small | base | large | giant
    encoder="vitl",           # vits | vitb | vitl | vitg
    local_hub=True,
)

# 加载预训练权重
model.load_state_dict(torch.load("checkpoints/depth_anything_v2_vitl.pth"))
model.eval()

# 推理
from PIL import Image
import numpy as np

image = Image.open("input.jpg")
depth = model.infer_image(image)  # 返回 numpy depth map
```

### 使用 Transformers

```python
from transformers import pipeline

depth_estimator = pipeline(
    "depth-estimation",
    model="depth-anything/Depth-Anything-V2-Large-hf"
)

result = depth_estimator("input.jpg")
depth_map = result["depth"]  # PIL Image
```

## 🖼 图片推理

```bash
# 使用 Small 模型
python run.py \
  --encoder vitl \
  --model-size large \
  --img-path assets/examples/ \
  --outdir output/ \
  --pred-only
```

## 🎥 视频推理

```bash
# 视频深度估计
python run_video.py \
  --encoder vitl \
  --model-size large \
  --video-path input.mp4 \
  --outdir output_video/
```

## 🖥 Gradio 演示

```bash
# 启动交互式 Web 界面
python app.py
```

访问 `http://localhost:7860` 即可使用 Web 界面上传图片/视频进行深度估计。

## 📊 度量深度微调

如需在自定义数据集上微调度量深度（Metric Depth）：

```bash
python train.py \
  --model-size large \
  --encoder vitl \
  --data-path ./metric_depth_data/ \
  --epochs 20 \
  --batch-size 4 \
  --lr 1e-4 \
  --output-dir ./finetuned_model/
```

## 📏 DA-2K 基准

Depth Anything V2 引入了 **DA-2K** 评估基准：

| 特性 | 说明 |
|------|------|
| 规模 | 2,000+ 高质量标注样本 |
| 覆盖 | 多样化场景（室内、室外、物体、自然） |
| 用途 | 评估单目深度估计模型质量 |
| 标注类型 | 度量深度 + 相对排序 |

## 🤝 社区支持列表

以下项目/团队使用了 Depth Anything V2：

| 项目 | 用途 |
|------|------|
| **AME-Scanner** (Oasis) | 3D 扫描与空间重建中的深度感知 |
| **3D Gaussian Splatting** | 结合深度图进行场景重建 |
| **Instant NGP / NeRF** | 提供深度先验加速训练 |
| **SLAM 系统** | 单目视觉里程计的深度输入 |
| **自动驾驶** | 环境感知与距离估计 |

## 🌿 与 Oasis 生态关系

OasisDepthseeker 是 Oasis 3D 感知管线的关键组件：

| 关联项目 | 集成方式 |
|----------|----------|
| [AME-Scanner](https://github.com/Oasis-Company/AME-Scanner) | 核心集成 -- 为 3D 扫描提供深度估计 |
| [OasisSDF](https://github.com/Oasis-Company/OasisSDF) | 深度图辅助 SDF 生成 |
| [OasisOpenUSD](https://github.com/Oasis-Company/OasisOpenUSD) | 深度信息转换为 USD 场景表示 |
| [AMAR-Engine](https://github.com/Oasis-Company/AMAR-Engine) | 深度数据用于引擎中的场景理解 |

## 🔗 链接

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/OasisDepthseeker)
- 🌐 [Project Page](https://depth-anything-v2.github.io)
- ⬆️ [Upstream: DepthAnything/Depth-Anything-V2](https://github.com/DepthAnything/Depth-Anything-V2)
- 📖 [Paper: arXiv:2406.09414](https://arxiv.org/abs/2406.09414)
- 🤗 [Hugging Face Models](https://huggingface.co/depth-anything)
- 📄 [License: Apache-2.0 / CC-BY-NC-4.0](https://github.com/Oasis-Company/OasisDepthseeker/blob/main/LICENSE)
