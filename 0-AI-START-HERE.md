# AI 快速入口

> 接到任务后，从这里开始

**最后更新**: 2026-03-16  
**适用对象**: AI 助手

---

## 🎯 我接到一个任务，从哪里开始？

### 场景 1: 新功能开发

```
1. 阅读需求文档
   ↓
2. 确认需求 (15-30 分钟)
   → checklists/before-development.md
   ↓
3. 编写设计文档
   → templates/design-doc-template.md
   ↓
4. 准备设计评审
   → checklists/design-review.md
   ↓
5. 开始编码
   → playbook/new-feature/README.md
   ↓
6. 提交前自查
   → checklists/before-commit.md
```

**快速链接**:
- [需求确认清单](./checklists/before-development.md)
- [设计文档模板](./templates/design-doc-template.md)
- [新功能开发手册](./playbook/new-feature/README.md)

---

### 场景 2: Bug 修复

```
1. 阅读 Bug 报告
   ↓
2. 定位问题
   → playbook/bug-fix/README.md
   ↓
3. 检查常见陷阱
   → references/common-pitfalls.md
   ↓
4. 修复问题
   ↓
5. 编写测试
   ↓
6. 提交前自查
   → checklists/before-commit.md
```

**快速链接**:
- [Bug 修复手册](./playbook/bug-fix/README.md)
- [常见陷阱](./references/common-pitfalls.md)
- [提交前检查清单](./checklists/before-commit.md)

---

### 场景 3: 代码审查

```
1. 阅读 PR 描述
   ↓
2. 按清单审查
   → checklists/code-review.md
   ↓
3. 检查常见陷阱
   → references/common-pitfalls.md
   ↓
4. 输出审查意见
```

**快速链接**:
- [代码审查清单](./checklists/code-review.md)
- [常见陷阱](./references/common-pitfalls.md)
- [PR 模板](./templates/pr-template.md)

---

### 场景 4: 事故响应

```
1. 确认事故级别 (P0/P1/P2)
   ↓
2. 立即响应
   → playbook/incident/README.md
   ↓
3. 定位根因
   ↓
4. 修复问题
   ↓
5. 事故复盘
   → templates/post-mortem.md
```

**快速链接**:
- [事故响应手册](./playbook/incident/README.md)
- [事故复盘模板](./templates/post-mortem.md)

---

## 🔍 我遇到问题了，去哪里查？

| 问题类型 | 去这里 | 快速操作 |
|----------|--------|----------|
| **需求不明确** | [before-development.md](./checklists/before-development.md) | 按清单逐项确认 |
| **不知道怎么写设计** | [design-doc-template.md](./templates/design-doc-template.md) | 按模板填空 |
| **代码有问题** | [common-pitfalls.md](./references/common-pitfalls.md) | 检查 5 个核心陷阱 |
| **测试失败** | [pytest-practices.md](./references/pytest-practices.md) | 检查 Mock/隔离 |
| **不知道是否完成** | [before-commit.md](./checklists/before-commit.md) | 按清单自查 |
| **API 设计问题** | [api-design.md](./templates/api-design-template.md) | 按规范检查 |
| **权限验证问题** | [authentication-gotchas.md](./references/authentication-gotchas.md) | 检查依赖注入 |

---

## 📋 我现在在哪个阶段？

### 工作流程总览

```
Requirement → Design → Develop → Testing → Ops
     ↓           ↓          ↓          ↓         ↓
  需求确认    设计评审    编码实现    测试执行   监控复盘
     ↓           ↓          ↓          ↓         ↓
  before-    design-    before-    test-     post-
  development doc       commit     execution mortem
```

**详细流程**: [workflow/README.md](./workflow/README.md)

---

## 🤖 AI 执行原则

### 1. 按流程执行

```
✅ 明确当前阶段
✅ 使用该阶段的模板
✅ 按该阶段的清单自查
✅ 输出该阶段的交付物
```

### 2. 按清单验证

```
✅ 清单是强制的，不是可选的
✅ 每项都必须可验证
✅ 不模糊、不主观
✅ 有明确的是/否判断
```

### 3. 按模板输出

```
✅ 模板保证标准化
✅ 示例指导什么是好的输出
✅ 结构化减少遗漏
✅ 格式统一便于审查
```

### 4. 从错误学习

```
✅ 犯错后记录到 errors/
✅ 分析是否需要更新文档
✅ 更新相关模板/清单
✅ 同样的错误不犯第二次
```

---

## 📚 文档结构说明

```
knowhow-for-ai/
├── 0-AI-START-HERE.md    ← 你在这里 (快速入口)
├── workflow/              ← 工作流程 (主导航)
│   ├── requirement/       ← 需求阶段
│   ├── design/            ← 设计阶段
│   ├── develop/           ← 开发阶段
│   ├── testing/           ← 测试阶段
│   └── ops/               ← 运维阶段
├── playbook/              ← 场景手册 (AI 速查)
│   ├── bug-fix/           ← Bug 修复
│   ├── new-feature/       ← 新功能
│   ├── code-review/       ← 代码审查
│   └── incident/          ← 事故响应
├── templates/             ← 模板库 (按模板输出)
├── checklists/            ← 检查清单 (按清单验证)
└── references/            ← 参考资料 (人类阅读 + AI 参考)
```

---

## 🚀 快速开始

### 第一次使用

```
1. 阅读本文件 (你正在做)
2. 了解工作流程 → workflow/README.md
3. 熟悉常用模板 → templates/
4. 掌握检查清单 → checklists/
```

### 接到任务后

```
1. 判断任务类型 (新功能/Bug 修复/审查/事故)
2. 点击对应场景的快速链接
3. 按流程执行
4. 按清单验证
```

### 遇到问题时

```
1. 查看上方的"问题类型"表格
2. 点击对应链接
3. 按文档指导执行
```

---

## 📊 常用文档 TOP 5

| 排名 | 文档 | 使用频率 |
|------|------|----------|
| 1 | [before-development.md](./checklists/before-development.md) | 🔴 高 |
| 2 | [before-commit.md](./checklists/before-commit.md) | 🔴 高 |
| 3 | [common-pitfalls.md](./references/common-pitfalls.md) | 🟡 中 |
| 4 | [design-doc-template.md](./templates/design-doc-template.md) | 🟡 中 |
| 5 | [code-review.md](./checklists/code-review.md) | 🟡 中 |

---

## 🔄 文档更新

**版本**: v1.0  
**创建日期**: 2026-03-16  
**维护者**: NRI Beijing Development Team

**更新日志**:
- v1.0 (2026-03-16): 初始版本，基于 knowhow repo 重构

**如何改进本手册**:
1. 执行过程中发现问题 → 记录到 errors/
2. 分析是否需要更新文档 → 提出修改建议
3. 更新相关模板/清单 → 提交 PR
4. 持续改进 → 每周回顾

---

**开始执行任务吧！** 🚀

有任何问题，随时查阅上方链接或询问人类同事。
