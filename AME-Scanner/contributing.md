# Contributing to AME Scanner

> 感谢你对 AME Scanner 的关注！本文档将帮助你快速上手并为项目做出贡献。

AME Scanner 是一个 C++ 项目，负责将 3D Gaussian Splatting (3DGS) 辐射场转换为几何基元。使用 CMake 构建系统，依赖 C++17、Eigen 和 Open3D。

---

## 🛠️ 开发环境搭建 (Development Setup)

### 前置依赖

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| C++ 编译器 | C++17 支持 | GCC 9+ / Clang 10+ / MSVC 2019+ |
| CMake | 3.18+ | 构建系统 |
| Eigen | 3.4+ | 线性代数库 |
| Open3D | 0.17+ | 3D 数据处理 |

### 构建步骤

```bash
# 克隆仓库
git clone https://github.com/Oasis-Company/AME-Scanner.git
cd AME-Scanner

# 创建构建目录
mkdir build && cd build

# 配置（Debug 模式）
cmake .. -DCMAKE_BUILD_TYPE=Debug

# 编译
cmake --build . -j$(nproc)

# 安装依赖（如需要）
cmake .. -DCMAKE_PREFIX_PATH="/path/to/eigen;/path/to/open3d"
```

### IDE 配置

推荐使用 **CLion** 或 **VS Code + CMake Tools 插件**。打开项目根目录后，IDE 会自动识别 `CMakeLists.txt`。

---

## 📏 代码风格 (Code Style)

- **C++17 标准** — 使用 `std::optional`、`std::variant`、structured bindings 等现代特性
- **命名约定**：
  - 类名：`PascalCase`（如 `DensityAnalyzer`）
  - 函数/变量：`camelCase`（如 `extractPrimitives()`）
  - 常量/宏：`UPPER_SNAKE_CASE`（如 `MAX_GAUSSIAN_COUNT`）
  - 私有成员：`m_` 前缀（如 `m_pointCloud`）
- **Eigen 类型**：所有线性代数运算使用 `Eigen::Vector3d`、`Eigen::Matrix3d` 等
- **格式化**：遵循 `clang-format`（项目根目录提供 `.clang-format` 配置）

```bash
# 自动格式化
clang-format -i src/**/*.cpp src/**/*.h
```

- **注释**：公共 API 使用 Doxygen 风格注释

```cpp
/**
 * @brief 从 3DGS 辐射场中提取几何基元
 * @param cloud 输入高斯点云
 * @param params DBSCAN 聚类参数
 * @return 提取的基元列表
 */
std::vector<Primitive> extractPrimitives(
    const GaussianCloud& cloud,
    const DbscanParams& params);
```

---

## 🧪 测试 (Testing)

项目使用 CTest + Google Test 框架：

```bash
cd build

# 运行所有测试
cmake --build . --target tests
ctest --output-on-failure

# 运行单个测试
ctest -R "DensityAnalyzerTest" --output-on-failure

# 详细输出
ctest -V
```

### 测试命名规范

```
[模块名]Test/[测试场景]_[预期结果]
```

例如：`DensityAnalyzerTest/HighDensityCluster_ReturnsValidPrimitive`

---

## 📝 Conventional Commits 规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### 常用 type

| type | 说明 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat(scanner): add plane primitive extraction` |
| `fix` | 修复 Bug | `fix(dbscan): resolve cluster merging edge case` |
| `perf` | 性能优化 | `perf(density): parallelize voxel grid construction` |
| `refactor` | 重构 | `refactor(core): extract clustering interface` |
| `test` | 测试 | `test(scanner): add primitive validation tests` |
| `docs` | 文档 | `docs(api): update DensityAnalyzer reference` |
| `ci` | CI/CD | `ci(cmake): add Windows build pipeline` |

### 示例

```
feat(scanner): add cylinder primitive extraction algorithm

- Implement RANSAC-based cylinder fitting
- Add CylinderPrimitive data structure
- Include unit tests with synthetic data

Closes #42
```

---

## 🔀 PR 流程 (Pull Request Process)

1. **Fork & Branch** — 从 `main` 创建特性分支

```bash
git checkout -b feat/cylinder-extraction
```

2. **开发 & 测试** — 确保所有测试通过，新增功能附带测试

3. **提交** — 使用 Conventional Commits 格式

4. **Push & PR** — 推送到 Fork 并创建 Pull Request

```bash
git push origin feat/cylinder-extraction
```

5. **PR 模板** — 填写以下内容：
   - **变更描述**：做了什么，为什么做
   - **测试方式**：如何验证变更
   - **关联 Issue**：`Closes #XX` 或 `Resolves #XX`
   - **Breaking Changes**：如有不兼容变更需明确说明

6. **Code Review** — 至少一位 Maintainer 审批后合并

---

## 🎯 贡献方向 (Areas for Contribution)

| 方向 | 说明 | 难度 |
|------|------|------|
| 🔍 **新几何基元提取算法** | 实现圆柱体、球体、锥体等新基元的 RANSAC/拟合算法 | ⭐⭐⭐ |
| 📊 **密度分析优化** | 改进体素网格密度计算，支持自适应分辨率 | ⭐⭐⭐ |
| 🧩 **DBSCAN 参数自适应** | 基于数据特征自动选择 `eps` 和 `minPts` 参数 | ⭐⭐ |
| ⚡ **性能优化** | GPU 加速密度分析、并行化聚类、内存优化 | ⭐⭐⭐⭐ |
| 📖 **文档与示例** | 教程、Jupyter Notebook 演示、API 文档 | ⭐ |
| 🧪 **测试覆盖** | 为核心模块增加边界条件测试和性能基准测试 | ⭐⭐ |

---

## ❓ 常见问题

如有任何问题，请在 [GitHub Issues](https://github.com/Oasis-Company/AME-Scanner/issues) 提交，或加入社区讨论频道。
