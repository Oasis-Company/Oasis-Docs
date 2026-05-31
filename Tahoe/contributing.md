# Contributing to Tahoe

## Development Setup

```bash
git clone https://github.com/Oasis-Company/Tahoe.git
cd Tahoe
conda create -n spatiallm python=3.11
conda activate spatiallm
poetry install
```

## AME-Specific Contributions

When contributing to Tahoe, prioritize:

- 🧬 **AME Domain Mapping** — New semantic domain definitions
- 📝 **Prompt Engineering** — Improved AME-forced JSON output prompts
- ✅ **Validation** — Enhanced JSON validation and auto-retry logic
- 🧪 **Testing** — AME output format compatibility tests

## Upstream Sync

This is a fork of [SpatialLM](https://github.com/manycore-research/SpatialLM). When syncing with upstream, preserve AME-specific modifications in `inference.py` and `tahoe.md`.

## Questions?

Open an issue on [GitHub](https://github.com/Oasis-Company/Tahoe/issues).
