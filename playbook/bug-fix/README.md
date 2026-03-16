# Bug 修复手册

> AI 辅助 Bug 修复流程 · 快速定位 · 系统修复

**适用场景**: Bug 修复任务  
**耗时**: 根据复杂度 30 分钟 - 4 小时

---

## 🎯 流程总览

```
1. 阅读 Bug 报告
   ↓
2. 复现问题
   ↓
3. 定位根因
   ↓
4. 制定方案
   ↓
5. 实施修复
   ↓
6. 编写测试
   ↓
7. 验证修复
   ↓
8. 提交代码
```

---

## 📋 步骤详解

### 步骤 1: 阅读 Bug 报告

**AI 任务**:
```
1. 阅读 Bug 报告
2. 提取关键信息:
   - 问题现象
   - 期望行为
   - 实际行为
   - 复现步骤
   - 环境信息
3. 标记模糊点
```

**Bug 报告模板**:
```markdown
## 问题现象
[用户看到的是什么]

## 期望行为
[应该是什么样的]

## 实际行为
[实际是什么样的]

## 复现步骤
1. [步骤 1]
2. [步骤 2]
3. [步骤 3]

## 环境信息
- 浏览器：Chrome 120
- 前端版本：v1.0.0
- 后端版本：v1.0.0

## 错误日志
[粘贴错误日志]
```

---

### 步骤 2: 复现问题

**AI 任务**:
```
1. 按复现步骤执行
2. 确认问题存在
3. 记录复现结果
4. 如果无法复现，记录差异
```

**输出示例**:
```markdown
## 复现结果

✅ 成功复现

复现环境:
- 测试账号：user004@test.com
- 访问 URL: /reservations/mine
- 时间：2026-03-16 10:00

复现步骤:
1. 登录 user004@test.com
2. 访问 /reservations/mine
3. 观察到返回空数组 []

错误信息:
- Network 标签显示 307 重定向
- 请求 URL 有尾部斜杠
```

---

### 步骤 3: 定位根因

**AI 任务**:
```
1. 分析错误日志
2. 检查相关代码
3. 使用排除法定位
4. 确认根因
```

**定位方法**:

| 方法 | 说明 | 适用场景 |
|------|------|----------|
| **日志分析** | 查看错误日志和堆栈 | 有明显错误 |
| **代码审查** | 检查相关代码逻辑 | 逻辑错误 |
| **对比分析** | 对比正常/异常情况 | 间歇性问题 |
| **二分查找** | 逐步缩小范围 | 复杂问题 |

**常见陷阱检查**:
- [ ] [路由顺序问题](../references/common-pitfalls.md#1️⃣-路由顺序陷阱)
- [ ] [Mock 异步问题](../references/common-pitfalls.md#2️⃣-mock-异步方法陷阱)
- [ ] [权限验证问题](../references/common-pitfalls.md#3️⃣-权限验证陷阱)
- [ ] [测试隔离问题](../references/common-pitfalls.md#4️⃣-测试隔离陷阱)
- [ ] [响应验证问题](../references/common-pitfalls.md#5️⃣-响应验证陷阱)

**输出示例**:
```markdown
## 根因分析

### 问题定位
文件：app/api/reservations.py
行号：45-60

### 根因
路由定义顺序错误：
- 参数路由 /{reservation_id} 定义在前
- 静态路由 /admin 定义在后
- 导致 /admin 被匹配为 reservation_id="admin"

### 证据
1. Network 标签显示 307 重定向
2. 后端日志显示查询 ID="admin"
3. 调整顺序后问题解决
```

---

### 步骤 4: 制定方案

**AI 任务**:
```
1. 提出修复方案
2. 评估影响范围
3. 列出修改文件
4. 预估修复时间
```

**输出示例**:
```markdown
## 修复方案

### 方案描述
调整路由定义顺序，将静态路由移到参数路由之前。

### 影响范围
- 修改文件：app/api/reservations.py
- 影响端点：/admin, /admin/export
- 测试更新：test_reservations_api.py

### 风险评估
- 风险：低 (仅调整顺序)
- 回滚：简单 (恢复原顺序)

### 预估时间
- 修复：15 分钟
- 测试：30 分钟
- 总计：45 分钟
```

---

### 步骤 5: 实施修复

**AI 任务**:
```
1. 按方案修改代码
2. 添加必要注释
3. 更新相关文档
4. 运行 lint 检查
```

**代码示例**:
```python
# ❌ 修复前
@router.get("/{reservation_id}")
async def get_reservation(reservation_id: str):
    ...

@router.get("/admin")
async def get_all_reservations():
    ...

# ✅ 修复后
@router.get("/admin")
async def get_all_reservations():
    """获取所有预约 - 管理员专用"""
    ...

@router.get("/{reservation_id}")
async def get_reservation(reservation_id: str):
    """获取预约详情"""
    ...
```

---

### 步骤 6: 编写测试

**AI 任务**:
```
1. 编写复现测试
2. 验证修复有效
3. 添加回归测试
4. 确保测试隔离
```

**测试示例**:
```python
@pytest.mark.asyncio
async def test_get_all_reservations_admin(client, admin_user):
    """测试管理员获取所有预约 (回归测试)"""
    # 登录
    await client.post("/api/v1/auth/jwt/login", data={
        "username": "admin@example.com",
        "password": "password123"
    })
    
    # 访问管理员端点
    response = await client.get("/api/v1/reservations/admin")
    
    # 验证
    assert response.status_code == 200
    assert isinstance(response.json(), list)
```

---

### 步骤 7: 验证修复

**AI 任务**:
```
1. 运行所有测试
2. 验证问题已修复
3. 确认无回归问题
4. 按清单自查
```

**验证清单**:
- [ ] 所有测试通过
- [ ] 问题已复现并修复
- [ ] 无回归问题
- [ ] 性能无影响
- [ ] 按 [before-commit.md](../checklists/before-commit.md) 自查

**输出示例**:
```markdown
## 验证结果

### 测试结果
- 单元测试：24/24 通过
- 回归测试：1/1 通过
- 覆盖率：92%

### 问题确认
✅ 问题已修复
- 访问 /admin 返回 200
- 无 307 重定向
- 返回正确的预约列表

### 回归检查
✅ 无回归问题
- 其他端点正常
- 权限验证正常
- 性能无影响
```

---

### 步骤 8: 提交代码

**AI 任务**:
```
1. 编写提交信息
2. 创建 PR
3. 按清单自查
4. 准备审查
```

**提交信息示例**:
```
fix: 修复预约管理员端点 404 问题

根因：路由定义顺序错误，/admin 被参数路由捕获
修复：调整路由顺序，静态路由在前，参数路由在后
测试：添加回归测试 test_get_all_reservations_admin

影响：
- 修改：app/api/reservations.py
- 新增：tests/test_reservations_api.py (回归测试)

Closes: #123
```

---

## 🤖 AI 执行指令

### 接到 Bug 修复任务后

```
1. 阅读本手册，了解流程
2. 按步骤 1-8 执行
3. 每步完成后输出结果
4. 遇到问题查阅 references/
```

### 定位根因时

```
1. 检查 [common-pitfalls.md](../references/common-pitfalls.md)
2. 使用排除法定位
3. 记录分析过程
4. 确认根因后再修复
```

### 修复完成后

```
1. 运行所有测试验证
2. 按 before-commit.md 自查
3. 编写提交信息
4. 准备审查
```

---

## 📚 相关资源

### 内部文档
- [common-pitfalls.md](../references/common-pitfalls.md) - 常见陷阱
- [before-commit.md](../checklists/before-commit.md) - 提交前清单
- [pytest-practices.md](../references/pytest-practices.md) - 测试实践

### 外部资源
- [Debugging Best Practices](https://realpython.com/python-debugging/)
- [Root Cause Analysis](https://www.mindtools.com/pages/article/newTMC_80.htm)

---

**维护者**: NRI Beijing Development Team  
**版本**: v1.0  
**最后更新**: 2026-03-16
