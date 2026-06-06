# Contributing to AME Rector

> 感谢你对 AME Rector 的关注！本文档将帮助你快速上手并为项目做出贡献。

AME Rector 是一个 TypeScript + Python 混合项目，基于 SAM3 + SpatialLM/Tahoe 构建场景理解管线。前端使用 Node.js，AI 推理管线使用 Python。

---

## 🛠️ 开发环境搭建 (Development Setup)

### 前端 (TypeScript / Node.js)

```bash
# 克隆仓库
git clone https://github.com/Oasis-Company/AME-rector.git
cd AME-rector

# 安装前端依赖
cd ame-rector-ui
npm install

# 启动开发服务器
npm run dev
```

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| Node.js | 18+ | 运行时 |
| npm / pnpm | 9+ | 包管理器 |
| TypeScript | 5.0+ | 类型系统 |

### AI 管线 (Python)

```bash
# 创建虚拟环境
cd ame-rector-pipeline
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt
pip install -e ".[dev]"
```

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| Python | 3.10+ | 运行时 |
| PyTorch | 2.0+ | 深度学习框架 |
| SAM3 | latest | Segment Anything Model 3 |
| CUDA | 11.8+ | GPU 推理（可选） |

---

## 📏 代码风格 (Code Style)

### TypeScript 前端

- **严格模式**：`tsconfig.json` 启用 `"strict": true`
- **命名约定**：
  - 组件：`PascalCase`（如 `SceneWorkbench`）
  - 工具函数/变量：`camelCase`（如 `parseSceneData()`）
  - 常量：`UPPER_SNAKE_CASE`（如 `MAX_RETRY_COUNT`）
  - 文件名：`kebab-case`（如 `scene-workbench.tsx`）
- **UI 设计原则**：遵循 [Design Manifesto](https://github.com/Oasis-Company/AME-rector/blob/main/Design_Manifesto.md)
  - 单色调色板 (Monochromatic palette)
  - 网格布局 (Grid-based layouts)
  - 微边框容器 (Micro-border containers)
  - 状态指示器组件 (State indicator components)

```typescript
// 组件示例
interface SceneWorkbenchProps {
  sceneData: SceneData;
  onPrimitiveSelect: (id: string) => void;
  isActive: boolean;
}

export function SceneWorkbench({ sceneData, onPrimitiveSelect, isActive }: SceneWorkbenchProps) {
  // ...
}
```

### Python AI 管线

- **类型注解**：所有公共函数使用 type hints
- **格式化**：遵循 `black` + `isort`

```bash
black ame-rector-pipeline/
isort ame-rector-pipeline/
```

```python
# 管线函数示例
def process_scene(
    point_cloud: np.ndarray,
    model_config: ModelConfig,
    device: str = "cuda:0",
) -> SceneResult:
    """处理点云并返回场景理解结果。"""
    ...
```

---

## 🧪 测试 (Testing)

### 前端测试

```bash
cd ame-rector-ui

# 运行单元测试
npm test

# 运行测试并生成覆盖率
npm run test:coverage

# E2E 测试
npm run test:e2e
```

### Python 管线测试

```bash
cd ame-rector-pipeline

# 运行所有测试
pytest tests/ -v

# 运行特定模块
pytest tests/test_pipeline.py -k "test_scene_parse"

# 带覆盖率报告
pytest tests/ --cov=ame_rector_pipeline --cov-report=html
```

---

## 📝 Conventional Commits 规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>(<scope>): <description>
```

### Scope 定义

| scope | 说明 | 示例 |
|-------|------|------|
| `ui` | 前端 UI 组件 | `feat(ui): add primitive inspector panel` |
| `pipeline` | AI 推理管线 | `feat(pipeline): integrate Tahoe inference endpoint` |
| `state` | 状态管理 | `fix(state): resolve scene loading race condition` |
| `config` | 配置文件 | `chore(config): update default model parameters` |

### 示例

```
feat(pipeline): add SAM3 segmentation stage

- Integrate SAM3 model for region proposal
- Add pre/post processing hooks
- Include integration test with sample point cloud

Closes #28
```

---

## 🔀 PR 流程 (Pull Request Process)

1. **Fork & Branch** — 从 `main` 创建特性分支

```bash
git checkout -b feat/primitive-inspector
```

2. **开发 & 自测** — 前端和管线分别测试

```bash
# 前端
cd ame-rector-ui && npm test

# 管线
cd ame-rector-pipeline && pytest tests/
```

3. **提交** — 使用 Conventional Commits 格式

4. **创建 PR** — 填写 PR 模板：
   - **变更描述**：做了什么，为什么做
   - **测试方式**：如何验证前端和管线变更
   - **关联 Issue**：`Closes #XX`
   - **UI 截图**：如有 UI 变更请附截图

5. **Code Review** — 前端和管线分别由对应 Maintainer 审批

6. **CI 检查** — PR 必须通过所有 CI 检查（lint、test、build）后方可合并

---

## 🎯 贡献方向 (Areas for Contribution)

| 方向 | 说明 | 难度 |
|------|------|------|
| 🗺️ **新域映射策略** | 实现新的语义到 Metaclass 的映射规则和策略模式 | ⭐⭐⭐ |
| 🎨 **UI 交互改进** | 新的 Workbench 面板、3D 可视化工具、拖拽交互 | ⭐⭐ |
| 🤖 **AI 管线优化** | 推理加速、批处理支持、模型缓存 | ⭐⭐⭐ |
| 🔄 **状态机扩展** | 新的处理阶段、错误恢复机制、状态持久化 | ⭐⭐⭐ |
| 📊 **可视化工具** | 点云渲染、基元高亮、场景对比视图 | ⭐⭐ |
| 🧪 **测试覆盖** | E2E 测试、管线集成测试、边界条件覆盖 | ⭐⭐ |

---

## ❓ 常见问题

如有任何问题，请在 [GitHub Issues](https://github.com/Oasis-Company/AME-rector/issues) 提交，或加入社区讨论频道。
