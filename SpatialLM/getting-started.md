# Getting Started with SpatialLM

## Prerequisites

- **Python** 3.11
- **CUDA** 12.4
- **NVIDIA GPU**

## Installation

```bash
git clone https://github.com/Oasis-Company/SpatialLM.git
cd SpatialLM

conda create -n spatiallm python=3.11
conda activate spatiallm
conda install -y -c nvidia/label/cuda-12.4.0 cuda-toolkit conda-forge::sparsehash

pip install poetry && poetry config virtualenvs.create false --local
poetry install
poe install-sonata   # or: poe install-torchsparse
```

## Inference

```bash
python inference.py \
  --point_cloud pcd/scene.ply \
  --output scene.txt \
  --model_path manycore-research/SpatialLM1.1-Qwen-0.5B
```

## Note

For AME-specific usage with JSON output and semantic domain mapping, use [Tahoe](../Tahoe/) instead.
