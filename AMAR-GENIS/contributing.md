# Contributing to AMAR-GENIS

> 感谢你对 AMAR-GENIS 的关注！本文档将帮助你快速上手并为项目做出贡献。

AMAR-GENIS 是 Genesis 引擎的 AME Fork，专注于物理模拟与 Metaclass 注入。基于 Python 3.10+，依赖 PyTorch 和 Genesis 框架。

---

## 🛠️ 开发环境搭建 (Development Setup)

### 前置依赖

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| Python | 3.10+ | 运行时 |
| PyTorch | 2.0+ | 深度学习框架 |
| Genesis | latest | 物理模拟引擎（上游） |
| CUDA | 11.8+ | GPU 加速（可选但推荐） |

### 安装步骤

```bash
# 克隆仓库
git clone https://github.com/Oasis-Company/AMAR-GENIS.git
cd AMAR-GENIS

# 创建 Conda 环境（推荐）
conda create -n amar-genis python=3.10
conda activate amar-genis

# 安装 PyTorch（根据 CUDA 版本选择）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# 以开发模式安装项目
pip install -e ".[dev]"
```

### 验证安装

```bash
python -c "import genesis; print(genesis.__version__)"
python -c "from amar_genis import MetaclassInjector; print('AME integration OK')"
```

---

## 📏 代码风格 (Code Style)

- **Python 版本**：遵循 PEP 8，使用 Python 3.10+ 特性（`match-case`、`type | None` 等）
- **类型注解**：所有公共函数和类必须包含 type hints

```python
# 使用 Python 3.10+ 语法
from typing import Optional

def create_simulation(
    scene_config: SceneConfig,
    physics_solver: str = "flexible",
    gpu_id: int = 0,
) -> Simulation:
    """创建物理模拟实例。"""
    ...
```

- **格式化工具**：使用 `black` + `isort` + `ruff`

```bash
# 格式化代码
black amar_genis/ tests/
isort amar_genis/ tests/

# Lint 检查
ruff check amar_genis/ tests/
```

- **命名约定**：
  - 类名：`PascalCase`（如 `MetaclassInjector`）
  - 函数/变量：`snake_case`（如 `inject_metaclass()`）
  - 常量：`UPPER_SNAKE_CASE`（如 `DEFAULT_SOLVER_TYPE`）
  - 私有属性：`_` 前缀（如 `_physics_world`）

---

## 🧪 测试 (Testing)

项目使用 `pytest` 框架：

```bash
# 运行所有测试
pytest tests/ -v

# 运行特定模块
pytest tests/test_metaclass_injection.py -v

# 运行带标签的测试
pytest tests/ -m "integration" --timeout=120

# 带覆盖率报告
pytest tests/ --cov=amar_genis --cov-report=term-missing
```

### 测试分类

| 标签 | 说明 | 运行方式 |
|------|------|----------|
| `unit` | 单元测试（快速） | `pytest -m unit` |
| `integration` | 集成测试（需要 GPU） | `pytest -m integration` |
| `physics` | 物理精度测试 | `pytest -m physics` |
| `slow` | 耗时较长的基准测试 | `pytest -m slow` |

### 测试命名规范

```python
def test_metaclass_injection_valid_config_creates_entity():
    """测试：有效配置注入 Metaclass 后正确创建实体。"""
    ...

def test_physics_solver_falling_object_correct_trajectory():
    """测试：自由落体物体轨迹符合物理规律。"""
    ...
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
| `feat` | `solver` / `metaclass` / `sim` | `feat(solver): add fluid dynamics solver` |
| `fix` | `physics` / `injection` | `fix(physics): resolve collision detection edge case` |
| `perf` | `sim` / `render` | `perf(sim): parallelize rigid body stepping` |
| `refactor` | `core` / `api` | `refactor(core): extract solver interface` |
| `test` | `physics` / `injection` | `test(physics): add joint constraint accuracy tests` |

### 示例

```
feat(metaclass): add dynamic property binding for physics materials

- Implement runtime property injection via Metaclass descriptors
- Support material property overrides per entity
- Add integration tests with Genesis scene

Closes #35
```

---

## 🔀 PR 流程 (Pull Request Process)

1. **Fork & Branch** — 从 `main` 创建特性分支

```bash
git checkout -b feat/fluid-solver
```

2. **开发 & 测试** — 确保所有测试通过

```bash
pytest tests/ -v
```

3. **上游兼容检查** — 确认变更不会破坏与上游 Genesis 的兼容性

```bash
# 检查上游变更
git remote add upstream https://github.com/Genesis-Embodied-AI/Genesis.git
git fetch upstream
git log upstream/main --oneline -10
```

4. **提交** — 使用 Conventional Commits 格式

5. **创建 PR** — 填写 PR 模板：
   - **变更描述**：做了什么，为什么做
   - **上游影响**：是否影响 Genesis 上游兼容性
   - **测试方式**：如何验证物理精度和性能
   - **关联 Issue**：`Closes #XX`

6. **Code Review** — 至少一位 Maintainer 审批后合并

---

## ⬆️ 上游同步 (Upstream Sync)

本项目是 [Genesis](https://github.com/Genesis-Embodied-AI/Genesis) 的 Fork。同步上游时：

```bash
git fetch upstream
git merge upstream/main
# 解决冲突，保留 AME 特有修改
git push origin main
```

> **注意**：AME 特有修改集中在 `amar_genis/` 目录，同步时请确保该目录的修改不被覆盖。

---

## 🎯 贡献方向 (Areas for Contribution)

| 方向 | 说明 | 难度 |
|------|------|------|
| 🌊 **新物理求解器** | 实现流体动力学、布料模拟、软体物理等新求解器 | ⭐⭐⭐⭐ |
| 🔗 **AME 集成改进** | 改进 Metaclass 到物理属性的绑定机制和运行时注入 | ⭐⭐⭐ |
| 💉 **Metaclass 注入优化** | 动态属性绑定、懒加载、批量注入性能优化 | ⭐⭐⭐ |
| 📊 **性能基准** | 建立物理模拟精度和性能的标准化基准测试 | ⭐⭐ |
| 🧪 **测试覆盖** | 物理精度测试、边界条件测试、回归测试 | ⭐⭐ |
| 📖 **文档** | 求解器使用教程、Metaclass 注入指南、API 参考 | ⭐ |

---

## ❓ 常见问题

如有任何问题，请在 [GitHub Issues](https://github.com/Oasis-Company/AMAR-GENIS/issues) 提交，或加入社区讨论频道。
