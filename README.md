# KnowHow for AI

> AI 工作手册 · 流程化 · 指令化 · 可执行

**创建日期**: 2026-03-16  
**定位**: AI 助手的工作手册  
**目标**: 帮助 AI 理解流程、执行节点、使用模板、按清单验证

---

## 🚀 快速开始

### AI 助手，从这里开始

**第一步**: 阅读 [0-AI-START-HERE.md](./0-AI-START-HERE.md)

这是你的快速入口，包含：
- 📍 任务场景导航 (新功能/Bug 修复/审查/事故)
- 🔍 问题快速查找表
- 📋 工作流程总览
- 🤖 AI 执行原则

---

## 📋 文档结构

```
knowhow-for-ai/
├── 0-AI-START-HERE.md    ← 从这里开始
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

## 🎯 核心原则

### 1. 流程化

```
✅ 按工作流组织 (Requirement → Design → Develop → Testing → Ops)
✅ 每个阶段有明确输入/输出
✅ 每个阶段有对应的模板/清单
```

### 2. 指令化

```
✅ 告诉 AI"做什么→怎么做→输出什么"
✅ 步骤化、可执行
✅ 减少理解成本，增加执行效率
```

### 3. 模板化

```
✅ 结构化模板保证一致性
✅ 示例指导什么是好的输出
✅ 减少遗漏，提高质量
```

### 4. 清单化

```
✅ 清单是强制的，不是可选的
✅ 每项都可验证 (是/否判断)
✅ 便于 AI 自查和验证
```

---

## 📖 常用文档

### 工作流程
- [workflow/README.md](./workflow/README.md) - 完整工作流程

### 检查清单
- [before-development.md](./checklists/before-development.md) - 需求确认清单
- [design-review.md](./checklists/design-review.md) - 设计评审清单
- [before-commit.md](./checklists/before-commit.md) - 提交前检查清单

### 模板
- [design-doc-template.md](./templates/design-doc-template.md) - 设计文档模板
- [pr-template.md](./templates/pr-template.md) - PR 模板
- [post-mortem.md](./templates/post-mortem.md) - 事故复盘模板

### 参考资料
- [common-pitfalls.md](./references/common-pitfalls.md) - AI 常见陷阱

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

## 📊 工作流程总览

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

## 🔄 文档更新

### 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| v1.0 | 2026-03-16 | 初始版本，基于 knowhow repo 重构 |

### 如何改进本手册

1. **执行过程中发现问题** → 记录到 `errors/`
2. **分析是否需要更新文档** → 提出修改建议
3. **更新相关模板/清单** → 提交 PR
4. **持续改进** → 每周回顾

---

## 📚 相关资源

### 外部参考
- [Google Engineering Practices](https://github.com/google/eng-practices)
- [Amazon Working Backwards](https://www.aboutamazon.com/news/workplace/an-amazonian-way-of-working)
- [Stripe API Design](https://stripe.com/docs/api)

---

**维护者**: NRI Beijing Development Team  
**创建日期**: 2026-03-16  
**最后更新**: 2026-03-16  
**版本**: v1.0
