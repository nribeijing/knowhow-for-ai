# 工作流程

> 从需求到运维的完整流程 · AI 执行指南

**最后更新**: 2026-03-16  
**适用对象**: AI 助手

---

## 📊 流程总览

```
Requirement → Design → Develop → Testing → Ops
     ↓           ↓          ↓          ↓         ↓
  需求确认    设计评审    编码实现    测试执行   监控复盘
```

| 阶段 | AI 任务 | 使用模板 | 使用清单 | 交付物 |
|------|--------|----------|----------|--------|
| **需求** | 确认需求 | [任务描述](./templates/task-description-template.md) | [before-development](./checklists/before-development.md) | 需求理解 + 验收标准 |
| **设计** | 编写 Design Doc | [design-doc](./templates/design-doc-template.md) | [design-review](./checklists/design-review.md) | Design Doc + API 规范 |
| **开发** | 编码 + 测试 | [PR](./templates/pr-template.md) | [before-commit](./checklists/before-commit.md) | 代码 + 测试 |
| **测试** | 执行测试 | [测试报告](./templates/test-report-template.md) | [test-execution](./checklists/test-execution.md) | 测试报告 |
| **运维** | 监控 + 复盘 | [post-mortem](./templates/post-mortem.md) | [incident](./checklists/incident-response.md) | 监控报告 + 改进措施 |

---

## 📋 阶段详解

### 阶段 1: 需求分析 (Requirement)

**AI 任务**:
```
1. 阅读需求文档
2. 按 before-development.md 逐项确认
3. 输出需求理解 (问题陈述 + 用户故事 + 验收标准)
4. 识别风险点
```

**使用清单**: [checklists/before-development.md](./checklists/before-development.md)

**交付物示例**:
```markdown
## 问题陈述
用户无法撤回待一级审批的预约，必须联系管理员删除。

## 用户故事
作为一般用户，我想要撤回待一级审批的预约，以便修正错误信息。

## 验收标准
- [ ] 用户可以撤回状态为"pending_node1"的预约
- [ ] 撤回后状态变为"withdrawn"
- [ ] 已审批的预约不可撤回
```

**详细指南**: [workflow/requirement/README.md](./requirement/README.md)

---

### 阶段 2: 设计 (Design)

**AI 任务**:
```
1. 按 design-doc-template.md 编写 Design Doc
2. 提供至少 2 个替代方案分析
3. 按 design-review.md 自查
4. 准备评审材料
```

**使用模板**: [templates/design-doc-template.md](./templates/design-doc-template.md)

**使用清单**: [checklists/design-review.md](./checklists/design-review.md)

**交付物示例**:
```markdown
# Design Doc: 预约撤回功能

## 1. 问题陈述
用户无法撤回待一级审批的预约...

## 2. 目标
1. 用户可以撤回状态为"pending_node1"的预约
2. 撤回操作响应时间 < 500ms
...
```

**详细指南**: [workflow/design/README.md](./design/README.md)

---

### 阶段 3: 开发 (Develop)

**AI 任务**:
```
1. 按 Design Doc 编码
2. 编写单元测试 (覆盖率 >80%)
3. 按 before-commit.md 自查
4. 创建 PR
```

**使用模板**: [templates/pr-template.md](./templates/pr-template.md)

**使用清单**: [checklists/before-commit.md](./checklists/before-commit.md)

**交付物示例**:
```markdown
## PR: 实现预约撤回功能

### 变更内容
- 新增 PATCH /reservations/{id}/withdraw 端点
- 添加撤回权限验证
- 编写单元测试 (覆盖率 92%)

### 自查结果
- [x] 所有测试通过 (24/24)
- [x] 无 lint 错误
- [x] 路由顺序正确
```

**详细指南**: [workflow/develop/README.md](./develop/README.md)

---

### 阶段 4: 测试 (Testing)

**AI 任务**:
```
1. 运行自动化测试
2. 记录测试结果
3. 分析失败原因
4. 修复问题
```

**使用清单**: [checklists/test-execution.md](./checklists/test-execution.md)

**交付物示例**:
```markdown
## 测试报告

### 测试结果
- 单元测试：24/24 通过
- 集成测试：12/12 通过
- 覆盖率：92%

### 失败分析
无失败
```

**详细指南**: [workflow/testing/README.md](./testing/README.md)

---

### 阶段 5: 运维 (Ops)

**AI 任务**:
```
1. 监控关键指标
2. 响应告警
3. 分析根因
4. 提出改进措施
```

**使用模板**: [templates/post-mortem.md](./templates/post-mortem.md)

**交付物示例**:
```markdown
## 事故复盘

### 时间线
- 10:00 - 发现 API 500 错误
- 10:05 - 定位为数据库连接超时
- 10:30 - 修复完成

### 根因
连接池配置过小

### 改进措施
- [ ] 增加连接池大小
- [ ] 添加连接超时告警
```

**详细指南**: [workflow/ops/README.md](./ops/README.md)

---

## 🤖 AI 执行原则

### 1. 顺序执行

```
✅ 完成当前阶段后再进入下一阶段
✅ 每个阶段都有明确的交付物
✅ 交付物通过验证后才能继续
```

### 2. 按清单验证

```
✅ 每个阶段结束时按清单自查
✅ 清单是强制的，不是可选的
✅ 不模糊、不主观
```

### 3. 按模板输出

```
✅ 使用标准模板保证一致性
✅ 参考示例理解什么是好的输出
✅ 结构化减少遗漏
```

### 4. 从错误学习

```
✅ 犯错后记录到 errors/
✅ 分析是否需要更新文档
✅ 同样的错误不犯第二次
```

---

## 📚 相关资源

### 场景手册
- [Bug 修复](../playbook/bug-fix/README.md)
- [新功能开发](../playbook/new-feature/README.md)
- [代码审查](../playbook/code-review/README.md)
- [事故响应](../playbook/incident/README.md)

### 模板库
- [任务描述](../templates/task-description-template.md)
- [设计文档](../templates/design-doc-template.md)
- [PR](../templates/pr-template.md)
- [事故复盘](../templates/post-mortem.md)

### 检查清单
- [需求确认](../checklists/before-development.md)
- [设计评审](../checklists/design-review.md)
- [提交前](../checklists/before-commit.md)

### 参考资料
- [常见陷阱](../references/common-pitfalls.md)
- [FastAPI 经验](../references/fastapi-lessons.md)
- [Pytest 实践](../references/pytest-practices.md)

---

**维护者**: NRI Beijing Development Team  
**版本**: v1.0  
**最后更新**: 2026-03-16
