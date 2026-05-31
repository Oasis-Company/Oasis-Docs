# Getting Started with AME Rector

## Prerequisites

- **Node.js** 18+
- **npm** 9+

## UI Development

```bash
# Clone the repository
git clone https://github.com/Oasis-Company/AME-rector.git
cd AME-rector/ame-rector-ui

# Install dependencies
npm install

# Start development server
npm run dev
```

## AI Pipeline Setup

The `prepare/` directory contains Python-based AI dependencies:

### SpatialLM (Stage 2)

```bash
cd prepare/SpatialLM-main
conda create -n spatiallm python=3.11
conda activate spatiallm
poetry install
```

### SAM3 (Stage 1)

```bash
cd prepare/sam3-main
pip install -e .
```

## Running Inference

```bash
# Run SpatialLM inference directly
python inference.py \
  --point_cloud pcd/scene.ply \
  --output scene.json \
  --model_path manycore-research/SpatialLM1.1-Qwen-0.5B
```

## Design Philosophy

AME Rector follows the **"instrument, not an app"** philosophy:
- Components accumulate on a workbench rather than navigating between pages
- Monochromatic palette (black, white, light gray)
- Swiss precision design with micro-borders
- High-contrast sans-serif typography

## Next Steps

- 📖 Read the [Design Manifesto](https://github.com/Oasis-Company/AME-rector/blob/main/Design_Manifesto.md)
- 🔧 Explore [Tahoe](../Tahoe/) for the SpatialLM engine
- 🎯 Set up [OasisPCS](../OasisPCS/) for SAM3 segmentation
