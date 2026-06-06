# Oasis-Standard

> **Oasis 贡献指南与开发规范** — "Don't know how to contribute to Oasis? Come here."

[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](https://github.com/Oasis-Company/Oasis-Standard)
[![Status: Placeholder](https://img.shields.io/badge/Status-Placeholder-yellow)](https://github.com/Oasis-Company/Oasis-Standard)

---

## 📋 概述 / Overview

欢迎来到 **Oasis Standard** — Oasis Company 的官方贡献指南与开发规范仓库。无论你是初次贡献的新人还是经验丰富的开发者，这里都提供了参与 Oasis 生态建设所需的一切规范和指南。

> ⚠️ **Placeholder** — 本仓库目前处于规划阶段，规范文档正在逐步完善中。以下内容描述了 Oasis 生态贡献的规范标准。

---

## 🚀 贡献流程 / Contribution Workflow

### 总体流程

```
🔍 发现项目 → 📖 阅读仓库 README → 🍴 Fork 仓库 → 🌿 创建分支
→ 💻 编写代码 → ✅ 通过检查 → 📝 编写文档 → 📤 提交 PR → 🔀 Code Review → 🎉 合并
```

### Step 1：选择项目

浏览 [Oasis Company GitHub Organization](https://github.com/Oasis-Company) 下的仓库，选择你感兴趣的项目。每个仓库的 README 中应包含项目概述和入门指南。

### Step 2：Fork 与分支

```bash
# Fork 目标仓库后克隆到本地
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 创建功能分支
git checkout -b feat/your-feature-name

# 或创建修复分支
git checkout -b fix/issue-description
```

### Step 3：开发与提交

```bash
# 开发完成后暂存更改
git add .

# 提交（遵循 Conventional Commits 规范）
git commit -m "feat(scope): add new feature description"
```

### Step 4：提交 Pull Request

1. 推送分支到你的 Fork：`git push origin feat/your-feature-name`
2. 在 GitHub 上创建 Pull Request
3. 填写 PR 模板（见下方）
4. 等待 Code Review

---

## 📝 Commit 约定 / Conventional Commits

Oasis 生态统一采用 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

### 格式

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

### Type 类型

| Type | 描述 | 对应语义化版本 |
|------|------|--------------|
| `feat` | 新功能 | MINOR |
| `fix` | Bug 修复 | PATCH |
| `docs` | 文档变更 | — |
| `style` | 代码格式（不影响逻辑） | — |
| `refactor` | 重构（非新功能、非修复） | — |
| `perf` | 性能优化 | PATCH |
| `test` | 测试相关 | — |
| `build` | 构建系统或外部依赖 | — |
| `ci` | CI/CD 配置 | — |
| `chore` | 其他杂项 | — |
| `revert` | 回滚提交 | — |

### 示例

```bash
feat(oasisbio): add nuwa distillation pipeline endpoint
fix(oasisbio): resolve oauth token refresh race condition
docs(standard): add contribution guidelines
refactor(heyabot): extract agent config into separate module
test(oasisbio): add integration tests for context API
```

### Scope 常用值

| Scope | 对应仓库/模块 |
|-------|-------------|
| `oasisbio` | OasisBio 主仓库 |
| `oasisbio-models` | 模型资源仓库 |
| `heyabot` | Heya 多智能体应用 |
| `amar` | AMAR Engine |
| `standard` | 本仓库（规范） |
| `core` | 核心共享库 |
| `docs` | 文档站点 |

---

## 📋 Pull Request 模板 / PR Template

提交 PR 时请使用以下模板：

```markdown
## 📝 变更描述 / Description

[简要描述本次 PR 的变更内容和目的]

## 🔗 关联 Issue / Related Issue

Closes #<issue-number>

## 📊 变更类型 / Change Type

- [ ] feat (新功能)
- [ ] fix (Bug 修复)
- [ ] docs (文档)
- [ ] style (格式)
- [ ] refactor (重构)
- [ ] perf (性能)
- [ ] test (测试)
- [ ] chore (杂项)

## ✅ 检查清单 / Checklist

- [ ] 代码通过所有现有测试
- [ ] 已添加必要的测试
- [ ] 已更新相关文档
- [ ] 遵循 Conventional Commits 规范
- [ ] 无合并冲突

## 📸 截图 / Screenshots (如适用)

[添加截图以展示变更效果]

## 💬 备注 / Notes

[其他需要 Reviewer 注意的事项]
```

---

## 🐛 Issue 模板 / Issue Template

### Bug Report

```markdown
## 🐛 Bug 描述 / Bug Description

[清晰描述 Bug 的表现]

## 📋 复现步骤 / Steps to Reproduce

1. [步骤 1]
2. [步骤 2]
3. [步骤 3]

## 📄 期望行为 / Expected Behavior

[描述期望的正确行为]

## 🖥️ 环境信息 / Environment

- OS: [操作系统]
- Node.js: [版本]
- Browser: [浏览器及版本]
- Repository/Branch: [仓库/分支]

## 📎 附加信息 / Additional Info

[日志、截图等]
```

### Feature Request

```markdown
## 💡 功能描述 / Feature Description

[描述你希望添加的功能]

## 🎯 动机 / Motivation

[为什么需要这个功能？解决什么问题？]

## 📐 建议方案 / Proposed Solution

[你建议的实现方式]

## 🔄 替代方案 / Alternatives

[你考虑过的其他方案]
```

---

## 💻 代码规范 / Code Style Guidelines

### 通用规范

| 规范 | 标准 |
|------|------|
| **缩进** | 2 空格（不使用 Tab） |
| **行宽** | 最大 120 字符 |
| **尾随空格** | 禁止 |
| **尾随逗号** | TypeScript/JavaScript: ES5 风格（多行时添加） |
| **分号** | TypeScript/JavaScript: 必须使用 |
| **引号** | TypeScript/JavaScript: 单引号 `'` |
| **命名** | camelCase (变量/函数), PascalCase (类/组件), UPPER_SNAKE (常量) |

### TypeScript 规范

```typescript
// ✅ 推荐：使用 interface 定义数据结构
interface UserBio {
  id: string;
  name: string;
  abilities: Ability[];
}

// ✅ 推荐：使用 type 定义联合类型
type AgentRole = 'pm' | 'developer' | 'designer' | 'marketer' | 'user';

// ❌ 避免：使用 any
// ✅ 推荐：使用 unknown 或具体类型
function processData(data: unknown): Result {
  // ...
}
```

### 文件命名

| 类型 | 命名规范 | 示例 |
|------|---------|------|
| 组件文件 | PascalCase | `AgentCard.tsx` |
| 工具函数 | camelCase | `formatMessage.ts` |
| 常量文件 | UPPER_SNAKE | `API_ENDPOINTS.ts` |
| 类型定义 | PascalCase | `AgentTypes.ts` |
| 测试文件 | camelCase + `.test` | `agentCard.test.ts` |
| 样式文件 | camelCase | `agentCard.module.css` |

---

## 📖 文档标准 / Documentation Standards

### README 要求

每个仓库的 README 应包含以下部分：

| 部分 | 必需 | 描述 |
|------|------|------|
| 项目标题与描述 | ✅ | 一句话概括项目用途 |
| Badges | 推荐 | License、Status、Language 等 |
| 概述 | ✅ | 详细的项目介绍 |
| 功能特性 | ✅ | 核心功能列表 |
| 技术栈 | ✅ | 使用的技术和工具 |
| 安装指南 | ✅ | 如何安装和运行 |
| 使用示例 | 推荐 | 代码示例或截图 |
| 目录结构 | 推荐 | 项目文件组织 |
| 贡献指南 | ✅ | 如何参与贡献 |
| 许可证 | ✅ | 开源许可证 |
| 链接 | ✅ | GitHub、文档站点等 |

### 代码注释

```typescript
/**
 * 将用户 Bio 数据蒸馏为 AI 可理解的上下文向量
 *
 * @param bio - 用户 Bio 数据对象
 * @param options - 蒸馏配置选项
 * @returns 蒸馏后的上下文向量
 * @throws {DistillationError} 当蒸馏过程失败时抛出
 *
 * @example
 * const vector = await distillBio(userBio, { precision: 'high' });
 */
export async function distillBio(
  bio: UserBio,
  options: DistillOptions
): Promise<ContextVector> {
  // ...
}
```

---

## 🤝 社区行为准则 / Code of Conduct

### 我们的承诺

Oasis 社区致力于为每个人提供友好、安全、包容的参与体验。无论性别、性别认同、性取向、残疾、外貌、体型、种族、年龄、宗教信仰，我们都欢迎你的参与。

### 行为标准

**应当做的：**
- ✅ 尊重所有参与者
- ✅ 接受建设性批评
- ✅ 关注对社区最有利的事情
- ✅ 对不同经验和观点保持开放

**不应当做的：**
- ❌ 使用性化语言或 imagery
- ❌ 发起人身攻击或侮辱性评论
- ❌ 骚扰或恐吓他人
- ❌ 发布未经授权的私人信息
- ❌ 其他不专业的行为

### 举报

如果你遇到违反行为准则的情况，请通过以下方式举报：
- 在相关 Issue/PR 中使用 `@maintainer` 标记维护者
- 或发送邮件至 Oasis 团队

---

## 📌 当前状态 / Current Status

| 项目 | 状态 |
|------|------|
| **README** | ✅ 已完善（本文档） |
| **LICENSE** | ✅ Apache-2.0 |
| **PR 模板** | 🔜 待创建 `.github/PULL_REQUEST_TEMPLATE.md` |
| **Issue 模板** | 🔜 待创建 `.github/ISSUE_TEMPLATE/` |
| **CODEOWNERS** | 🔜 待创建 |
| **EditorConfig** | 🔜 待创建 `.editorconfig` |
| **Prettier 配置** | 🔜 待创建 `.prettierrc` |
| **ESLint 配置** | 🔜 待创建 `eslint.config.js` |

---

## 🔗 链接 / Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Oasis-Standard)
- 🔗 [Oasis Organization](https://github.com/Oasis-Company)
- 📖 [Conventional Commits](https://www.conventionalcommits.org/)
