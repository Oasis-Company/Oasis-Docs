# Contributing to SpatialLM

> 感谢你对 SpatialLM 的关注！本文档提供 Fork 维护指南。

SpatialLM 是一个 3D 大语言模型，用于从点云生成结构化室内 3D 场景理解。论文发表于 **NeurIPS 2025**。

> **重要提示**：本仓库是上游 [SpatialLM](https://github.com/manycore-research/SpatialLM) 的 **未修改 Fork**。如果你希望为 AME 项目做贡献，请前往 [Tahoe](../Tahoe/) 仓库。本文档仅提供 Fork 维护相关指南。

---

## 🛠️ 开发环境搭建 (Development Setup)

### 前置依赖

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| Python | 3.10+ | 运行时（推荐 3.11） |
| PyTorch | 2.0+ | 深度学习框架 |
| CUDA | 12.1+ | GPU 推理（必需） |
| TorchSparse | v1.0 | 稀疏卷积 |
| Sonata | v1.1 | 点云处理 |

### 安装步骤

```bash
# 克隆仓库
git clone https://github.com/Oasis-Company/SpatialLM.git
cd SpatialLM

# 创建 Conda 环境
conda create -n spatiallm python=3.11
conda activate spatiallm

# 安装 PyTorch（根据 CUDA 版本选择）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# 安装项目依赖
pip install -r requirements.txt
```

### 验证安装

```bash
python -c "import torch; print(f'PyTorch {torch.__version__}, CUDA {torch.cuda.is_available()}')"
python -c "import torchsparse; print('TorchSparse OK')"
```

---

## 📏 代码风格 (Code Style)

> 由于是未修改的 Fork，请保持上游代码风格不变。仅在 Fork 维护分支中遵循以下规范。

- **Python 标准**：遵循上游 PEP 8 风格
- **类型注解**：新增代码必须包含 type hints

```python
def preprocess_point_cloud(
    points: np.ndarray,
    voxel_size: float = 0.05,
) -> np.ndarray:
    """预处理点云数据。"""
    ...
```

- **格式化**：保持与上游一致，新增代码使用 `black`

```bash
black --check new_module.py
```

---

## 🧪 测试 (Testing)

```bash
# 运行上游测试
python -m pytest tests/ -v

# 运行特定测试
python -m pytest tests/test_model.py -v
```

---

## 📝 Conventional Commits 规范

Fork 维护提交使用以下前缀：

```
<type>: <description>
```

| type | 说明 | 示例 |
|------|------|------|
| `sync` | 同步上游变更 | `sync: merge upstream commit abc123` |
| `fix` | Fork 特有修复 | `fix: resolve README link for Oasis fork` |
| `docs` | 文档更新 | `docs: update fork maintenance notes` |
| `ci` | CI/CD 配置 | `ci: add Oasis-specific build pipeline` |

### 示例

```
sync: merge upstream v1.1.0 release

- Cherry-pick commits from upstream main
- Resolve merge conflicts in README.md
- Verify all tests pass
```

---

## 🔀 PR 流程 (Pull Request Process)

> **注意**：本 Fork 的 PR 主要用于上游同步和 Fork 维护，不接受功能变更。功能贡献请前往 [Tahoe](../Tahoe/)。

1. **Fork 维护分支** — 从 `main` 创建维护分支

```bash
git checkout -b sync/upstream-v1.1.0
```

2. **同步上游** — 合并或 Cherry-pick 上游变更

```bash
git remote add upstream https://github.com/manycore-research/SpatialLM.git
git fetch upstream
git merge upstream/main
```

3. **解决冲突** — 保留 Oasis Fork 特有修改（如 README 链接）

4. **验证** — 确保所有测试通过

```bash
python -m pytest tests/ -v
```

5. **创建 PR** — 填写以下内容：
   - **上游版本**：同步的上游 commit hash 或 tag
   - **冲突解决**：如何处理合并冲突
   - **验证结果**：测试通过情况

---

## ⬆️ 上游同步 (Upstream Sync)

定期同步上游变更以获取 Bug 修复和新功能：

```bash
# 查看上游最新变更
git fetch upstream
git log upstream/main --oneline -20

# 合并上游
git merge upstream/main

# 或 Cherry-pick 特定提交
git cherry-pick <commit-hash>
```

> **同步频率**：建议每月至少同步一次，或在上游发布新版本时及时同步。

---

## 🎯 贡献方向 (Areas for Contribution)

> **功能贡献请前往 [Tahoe](../Tahoe/)！** 本 Fork 仅接受以下维护类贡献：

| 方向 | 说明 | 难度 |
|------|------|------|
| 🔄 **上游同步** | 定期合并上游变更，解决冲突 | ⭐ |
| 📖 **Fork 文档** | 维护 Fork 说明、安装指南差异 | ⭐ |
| 🐛 **Fork 特有 Bug** | 修复 Fork 过程中引入的问题 | ⭐⭐ |
| 🏗️ **前往 Tahoe** | AME 功能开发请贡献到 [Tahoe](../Tahoe/) | — |

---

## 🔗 相关仓库

| 仓库 | 说明 |
|------|------|
| [Tahoe](../Tahoe/) | AME 修改版 SpatialLM — **功能贡献请前往此处** |
| [SpatialLM 上游](https://github.com/manycore-research/SpatialLM) | 原始仓库 |
| [NeurIPS 2025 论文](https://manycore-research.github.io/SpatialLM) | 学术论文 |

---

## ❓ 常见问题

如有 Fork 维护相关问题，请在 [GitHub Issues](https://github.com/Oasis-Company/SpatialLM/issues) 提交。功能请求请前往 [Tahoe Issues](https://github.com/Oasis-Company/Tahoe/issues)。
