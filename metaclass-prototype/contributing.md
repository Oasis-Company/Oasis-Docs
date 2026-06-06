# Contributing to Metaclass Prototype

> 感谢你对 Metaclass Prototype 的关注！本文档将帮助你快速上手并为项目做出贡献。

Metaclass Prototype 是 Metaclass 概念的跨语言参考实现，展示标准化对象定义如何在不同编程语言中实现一致的交互行为。目前支持 C++、Java、Python、Rust、Swift、TypeScript 六种语言。

---

## 🛠️ 开发环境搭建 (Development Setup)

### 通用步骤

```bash
# 克隆仓库
git clone https://github.com/Oasis-Company/metaclass-prototype.git
cd metaclass-prototype
```

### 各语言环境

#### C++

```bash
cd cpp/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
cmake --build .
```

| 依赖 | 最低版本 |
|------|----------|
| GCC / Clang / MSVC | C++17 支持 |
| CMake | 3.18+ |

#### Java

```bash
cd java/
javac Metaclass.java Grass.java Water.java Main.java
java Main
```

| 依赖 | 最低版本 |
|------|----------|
| JDK | 17+ |

#### Python

```bash
cd Python/
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

| 依赖 | 最低版本 |
|------|----------|
| Python | 3.10+ |

#### Rust

```bash
cd rust/
cargo build
cargo run
```

| 依赖 | 最低版本 |
|------|----------|
| Rust | 1.70+ |
| Cargo | latest |

#### Swift

```bash
cd Swift/
swift build
swift run
```

| 依赖 | 最低版本 |
|------|----------|
| Swift | 5.9+ |

#### TypeScript

```bash
cd typescript/
npm install
npm run build
npm start
```

| 依赖 | 最低版本 |
|------|----------|
| Node.js | 18+ |
| TypeScript | 5.0+ |

---

## 📏 代码风格 (Code Style)

### 通用原则

- **一致性优先**：所有语言实现必须遵循相同的 Metaclass 接口语义
- **最小实现**：每个语言实现应保持简洁，仅展示核心概念
- **文档注释**：每个公共 API 必须包含语言原生风格的文档注释

### 各语言规范

#### C++

```cpp
// 命名：PascalCase 类名，camelCase 方法
class Grass : public Metaclass {
public:
    void interact(const Metaclass& other) override;
    float getHeight() const;
};
```

#### Java

```java
// 命名：PascalCase 类名，camelCase 方法
public class Grass implements Metaclass {
    @Override
    public void interact(Metaclass other) { ... }
}
```

#### Python

```python
# 命名：PascalCase 类名，snake_case 方法
class Grass(Metaclass):
    def interact(self, other: "Metaclass") -> None:
        ...
```

#### Rust

```rust
// 命名：PascalCase 类名，snake_case 方法
impl Grass {
    pub fn interact(&self, other: &dyn Metaclass) { ... }
}
```

#### Swift

```swift
// 命名：PascalCase 类名，camelCase 方法
class Grass: Metaclass {
    func interact(with other: Metaclass) { ... }
}
```

#### TypeScript

```typescript
// 命名：PascalCase 类名，camelCase 方法
class Grass implements Metaclass {
  interact(other: Metaclass): void { ... }
}
```

---

## 🧪 测试 (Testing)

### 各语言测试命令

```bash
# C++
cd cpp/build && ctest --output-on-failure

# Java
cd java/ && ./gradlew test

# Python
cd Python/ && pytest tests/ -v

# Rust
cd rust/ && cargo test

# Swift
cd Swift/ && swift test

# TypeScript
cd typescript/ && npm test
```

### 跨语言一致性测试

确保所有语言实现产生一致的输出：

```bash
# 运行所有语言实现并比较输出
python scripts/verify_consistency.py --all-languages
```

### 测试命名规范

```
test_<对象名>_<行为>_<预期结果>
```

例如：`test_grass_interact_with_water_increases_height`

---

## 📝 Conventional Commits 规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>(<lang>): <description>
```

### Scope 定义（按语言）

| scope | 语言 | 示例 |
|-------|------|------|
| `cpp` | C++ | `feat(cpp): add Sand metaclass implementation` |
| `java` | Java | `fix(java): resolve interact method null pointer` |
| `python` | Python | `feat(python): add type annotations to all classes` |
| `rust` | Rust | `fix(rust): resolve borrow checker issue in interact` |
| `swift` | Swift | `feat(swift): add protocol conformance for Sand` |
| `ts` | TypeScript | `feat(ts): add interface definitions for new objects` |
| `core` | 跨语言 | `docs(core): update Metaclass specification` |

### 示例

```
feat(python,ts): add Sand metaclass with erosion behavior

- Implement Sand class in Python and TypeScript
- Add erosion interaction with Water
- Include consistency tests across all languages

Closes #15
```

---

## 🔀 PR 流程 (Pull Request Process)

1. **Fork & Branch** — 从 `main` 创建特性分支

```bash
git checkout -b feat/sand-metaclass
```

2. **多语言实现** — 新增 Metaclass 对象需在所有支持的语言中实现

3. **一致性验证** — 确保所有语言实现输出一致

```bash
python scripts/verify_consistency.py --all-languages
```

4. **提交** — 使用 Conventional Commits 格式，标注涉及的语言 scope

5. **创建 PR** — 填写 PR 模板：
   - **变更描述**：新增了什么 Metaclass / 对象
   - **语言覆盖**：哪些语言已实现
   - **一致性验证**：跨语言测试结果
   - **关联 Issue**：`Closes #XX`

6. **Code Review** — 至少一位 Maintainer 审批后合并

---

## 🎯 贡献方向 (Areas for Contribution)

| 方向 | 说明 | 难度 |
|------|------|------|
| 🌍 **新语言实现** | 添加 Go、Kotlin、C# 等新语言的 Metaclass 实现 | ⭐⭐⭐ |
| 📊 **性能基准** | 建立跨语言性能基准测试（创建/交互/序列化） | ⭐⭐ |
| 🧪 **测试覆盖** | 为每种语言实现增加边界条件和交互测试 | ⭐⭐ |
| 📖 **文档改进** | 各语言实现的 README、API 文档、设计说明 | ⭐ |
| 🔗 **AMAR-Engine 集成测试** | 验证各语言实现与 AMAR-Engine 的互操作性 | ⭐⭐⭐ |
| 🆕 **新 Metaclass 对象** | 添加 Sand、Fire、Stone 等新的 Metaclass 定义 | ⭐⭐ |
| 🔄 **序列化格式** | 实现跨语言统一的 JSON/MessagePack 序列化 | ⭐⭐⭐ |

---

## 🔗 生态关联

| 仓库 | 关系 |
|------|------|
| [Metaclass](../Metaclass/) | 理论协议规范 |
| [AMAR-Engine](../AMAR-Engine/) | 实现 Metaclass 的引擎 |
| [OasisSDF](../OasisSDF/) | 渲染 Metaclass 对象 |

---

## ❓ 常见问题

如有任何问题，请在 [GitHub Issues](https://github.com/Oasis-Company/metaclass-prototype/issues) 提交，或加入社区讨论频道。
