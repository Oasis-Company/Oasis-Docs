# Contributing to Tahoe

> 感谢你对 Tahoe 的关注！本文档将帮助你快速上手并为项目做出贡献。

Tahoe 是 SpatialLM 的 AME Fork，专注于 3D LLM 结构化室内建模。基于 Python 3.10+，依赖 PyTorch、CUDA，使用 poetry/conda 进行包管理。

---

## 🛠️ 开发环境搭建 (Development Setup)

### 前置依赖

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| Python | 3.10+ | 运行时（推荐 3.11） |
| PyTorch | 2.0+ | 深度学习框架 |
| CUDA | 12.1+ | GPU 推理（必需） |
| Poetry | 1.7+ | Python 包管理 |
| Conda | 23.0+ | 环境管理（推荐） |

### 安装步骤

```bash
# 克隆仓库
git clone https://github.com/Oasis-Company/Tahoe.git
cd Tahoe

# 创建 Conda 环境
conda create -n tahoe python=3.11
conda activate tahoe

# 安装 PyTorch（根据 CUDA 版本选择）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# 使用 Poetry 安装项目依赖
poetry install

# 安装开发依赖
poetry install --with dev
```

### 验证安装

```bash
python -c "import torch; print(f'PyTorch {torch.__version__}, CUDA {torch.cuda.is_available()}')"
python -c "from tahoe import inference; print('Tahoe inference module OK')"
```

### 模型权重

```bash
# 下载预训练模型权重（需要 HuggingFace 账号）
huggingface-cli login
python scripts/download_model.py --model SpatialLM1.1-Llama-1B
```

---

## 📏 代码风格 (Code Style)

- **Python 标准**：遵循 PEP 8，使用 Python 3.10+ 特性
- **类型注解**：所有公共 API 必须包含 type hints

```python
from typing import Optional
import torch
import numpy as np

def run_inference(
    point_cloud: np.ndarray,
    model_path: str,
    output_format: str = "ame_json",
    device: str = "cuda:0",
    temperature: float = 0.7,
) -> dict[str, Any]:
    """运行 Tahoe 推理并返回结构化场景结果。"""
    ...
```

- **格式化工具**：`black` + `isort` + `ruff`

```bash
black tahoe/ tests/
isort tahoe/ tests/
ruff check tahoe/ tests/
```

- **命名约定**：
  - 类名：`PascalCase`（如 `SceneParser`）
  - 函数/变量：`snake_case`（如 `parse_ame_output()`）
  - 常量：`UPPER_SNAKE_CASE`（如 `MAX_TOKEN_LENGTH`）
  - AME 特有模块：`ame_` 前缀（如 `ame_json_validator.py`）

- **JSON Schema**：AME 输出格式变更必须同步更新 JSON Schema

```python
# AME JSON 输出示例
AME_OUTPUT_SCHEMA = {
    "type": "object",
    "properties": {
        "primitives": {"type": "array"},
        "materials": {"type": "array"},
        "layout": {"type": "object"},
    },
    "required": ["primitives"],
}
```

---

## 🧪 测试 (Testing)

项目使用 `pytest` 框架：

```bash
# 运行所有测试
pytest tests/ -v

# 运行特定模块
pytest tests/test_ame_json.py -v

# 运行推理测试（需要 GPU）
pytest tests/ -m "gpu" --timeout=300

# 带覆盖率报告
pytest tests/ --cov=tahoe --cov-report=term-missing
```

### 测试分类

| 标签 | 说明 | 运行方式 |
|------|------|----------|
| `unit` | 单元测试（快速，CPU） | `pytest -m unit` |
| `gpu` | GPU 推理测试 | `pytest -m gpu` |
| `json` | AME JSON 格式验证 | `pytest -m json` |
| `integration` | 端到端集成测试 | `pytest -m integration` |

### AME JSON 验证测试

```python
def test_ame_output_valid_json_schema():
    """测试：Tahoe 输出符合 AME JSON Schema 规范。"""
    result = run_inference(sample_cloud, model_path, output_format="ame_json")
    validate(instance=result, schema=AME_OUTPUT_SCHEMA)
```

---

## 📝 Conventional Commits 规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>(<scope>): <description>
```

### 常用 type 与 scope

| type | scope | 示例 |
|------|-------|------|
| `feat` | `inference` / `json` / `model` | `feat(json): add material property output fields` |
| `fix` | `parser` / `validation` | `fix(parser): handle malformed JSON from LLM output` |
| `perf` | `inference` / `memory` | `perf(inference): enable KV-cache for faster generation` |
| `refactor` | `core` / `pipeline` | `refactor(core): extract prompt template system` |
| `test` | `json` / `inference` | `test(json): add edge case validation tests` |

### 示例

```
feat(json): extend AME output with material properties

- Add material type, color, roughness fields to JSON schema
- Update prompt template to force material extraction
- Add validation tests for new fields

Closes #22
```

---

## 🔀 PR 流程 (Pull Request Process)

1. **Fork & Branch** — 从 `main` 创建特性分支

```bash
git checkout -b feat/material-extraction
```

2. **开发 & 测试** — 确保所有测试通过

```bash
pytest tests/ -v
```

3. **JSON Schema 同步** — 如涉及 AME 输出格式变更，同步更新 Schema 和验证测试

4. **提交** — 使用 Conventional Commits 格式

5. **创建 PR** — 填写 PR 模板：
   - **变更描述**：做了什么，为什么做
   - **AME 影响**：是否影响 AME JSON 输出格式
   - **测试方式**：如何验证（附测试数据/截图）
   - **关联 Issue**：`Closes #XX`

6. **Code Review** — 至少一位 Maintainer 审批后合并

---

## ⬆️ 上游同步 (Upstream Sync)

本项目是 [SpatialLM](https://github.com/manycore-research/SpatialLM) 的 Fork。同步上游时：

```bash
git remote add upstream https://github.com/manycore-research/SpatialLM.git
git fetch upstream
git merge upstream/main
# 解决冲突，保留 AME 特有修改
git push origin main
```

> **注意**：AME 特有修改集中在 `inference.py`、`tahoe.md` 和 `tahoe/` 目录，同步时请确保这些文件不被覆盖。

---

## 🎯 贡献方向 (Areas for Contribution)

| 方向 | 说明 | 难度 |
|------|------|------|
| 🔍 **新检测模式** | 扩展检测类别、支持自定义类别、多模态输入 | ⭐⭐⭐ |
| 📝 **AME JSON 输出格式扩展** | 新增字段、嵌套结构、Schema 版本管理 | ⭐⭐ |
| 🧠 **模型微调** | 针对特定场景类型微调、LoRA 适配、数据增强 | ⭐⭐⭐⭐ |
| ⚡ **推理优化** | KV-Cache、量化推理 (INT8/INT4)、批处理 | ⭐⭐⭐ |
| 📊 **Prompt 工程** | 改进 AME 强制 JSON 输出的 Prompt 模板 | ⭐⭐ |
| ✅ **验证逻辑** | JSON 自动修复、重试机制、Schema 版本兼容 | ⭐⭐ |

---

## ❓ 常见问题

如有任何问题，请在 [GitHub Issues](https://github.com/Oasis-Company/Tahoe/issues) 提交，或加入社区讨论频道。
