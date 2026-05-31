# Getting Started with Tahoe

## Prerequisites

- **Python** 3.11
- **CUDA** 12.4
- **NVIDIA GPU** (for inference)

## Installation

```bash
git clone https://github.com/Oasis-Company/Tahoe.git
cd Tahoe

# Create conda environment
conda create -n spatiallm python=3.11
conda activate spatiallm

# Install CUDA toolkit
conda install -y -c nvidia/label/cuda-12.4.0 cuda-toolkit conda-forge::sparsehash

# Install dependencies
pip install poetry && poetry config virtualenvs.create false --local
poetry install

# Install point cloud encoder
poe install-sonata   # v1.1 (recommended)
# or: poe install-torchsparse  # v1.0
```

## Quick Start

```bash
# Run inference on a point cloud
python inference.py \
  --point_cloud pcd/scene.ply \
  --output scene.json \
  --model_path manycore-research/SpatialLM1.1-Qwen-0.5B
```

## Model Variants

| Model | Size | Backbone |
|-------|------|----------|
| SpatialLM1.1-Qwen-0.5B | 0.5B | Qwen |
| SpatialLM1.1-Llama-1B | 1B | Llama |

## AME-Specific Output

Tahoe outputs AME-compatible JSON:

```json
{
  "original_min": [0.0, 0.0, 0.0],
  "original_max": [10.0, 3.0, 8.0],
  "layout": [
    {
      "type": "wall",
      "bbox": [...],
      "ame_domain": "Architecture.Structural.Wall"
    },
    {
      "type": "furniture",
      "category": "sofa",
      "bbox": [...],
      "ame_domain": "Furniture.Seating.Sofa"
    }
  ]
}
```

## Next Steps

- 📖 Read the [AME integration guide](https://github.com/Oasis-Company/Tahoe/blob/main/tahoe.md)
- 🔧 Connect with [AME-rector](../AME-rector/) for the full pipeline
- 📊 Visualize results with [Rerun](https://rerun.io/)
