# 新功能开发手册

> AI 辅助新功能开发流程 · 从需求到上线

**适用场景**: 新功能开发任务  
**耗时**: 根据复杂度 4 小时 - 2 天

---

## 🎯 流程总览

```
1. 需求确认
   ↓
2. 设计评审
   ↓
3. 编码实现
   ↓
4. 测试编写
   ↓
5. 代码审查
   ↓
6. 部署上线
```

---

## 📋 步骤详解

### 步骤 1: 需求确认

**AI 任务**:
```
1. 阅读需求文档
2. 按 before-development.md 确认需求
3. 输出需求理解
4. 与产品经理对齐
```

**使用清单**: [checklists/before-development.md](../checklists/before-development.md)

**输出示例**:
```markdown
## 需求理解

### 问题陈述
用户无法撤回待一级审批的预约，必须联系管理员删除。

### 用户故事
作为一般用户，我想要撤回待一级审批的预约，以便修正错误信息。

### 验收标准
- [ ] 用户可以撤回状态为"pending_node1"的预约
- [ ] 撤回后状态变为"withdrawn"
- [ ] 已审批的预约不可撤回
- [ ] 非本人不可撤回

### 技术方案
- API: PATCH /reservations/{id}/withdraw
- 权限：get_current_user
- 数据：新增 withdrawn_at 字段

## 人类确认
- [ ] 产品经理确认：_______
- [ ] 技术负责人确认：_______
```

---

### 步骤 2: 设计评审

**AI 任务**:
```
1. 按 design-doc-template.md 编写 Design Doc
2. 提供替代方案分析
3. 按 design-review.md 自查
4. 准备评审材料
```

**使用模板**: [templates/design-doc-template.md](../templates/design-doc-template.md)

**使用清单**: [checklists/design-review.md](../checklists/design-review.md)

**输出示例**:
```markdown
# Design Doc: 预约撤回功能

## 1. 概述
[问题陈述 + 目标 + 非目标]

## 2. 技术方案
[架构设计 + API 设计 + 数据模型]

## 3. 替代方案
[方案 A + 方案 B + 最终选择]

## 4. 测试策略
[单元测试 + 集成测试]

## 5. 风险评估
[技术风险 + 缓解措施]

## 6. 实施计划
[阶段 1 + 阶段 2]
```

---

### 步骤 3: 编码实现

**AI 任务**:
```
1. 按 Design Doc 编码
2. 遵循代码规范
3. 添加必要注释
4. 考虑边界条件
```

**编码原则**:
```
✅ 遵循 DRY (无重复代码)
✅ 遵循 SRP (函数职责单一)
✅ 命名清晰易懂
✅ 注释适当
✅ 错误处理完整
```

**常见陷阱检查**:
- [ ] [路由顺序](../references/common-pitfalls.md#1️⃣-路由顺序陷阱)
- [ ] [权限验证](../references/common-pitfalls.md#3️⃣-权限验证陷阱)

**输出示例**:
```python
# app/api/reservations.py

@router.patch("/{reservation_id}/withdraw")
async def withdraw_reservation(
    reservation_id: str,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> ReservationResponse:
    """
    撤回预约 - 仅预约用户本人可撤回待一级审批的预约
    
    Args:
        reservation_id: 预约 ID
        current_user: 当前登录用户
        db: 数据库会话
        
    Returns:
        撤回后的预约信息
        
    Raises:
        403: 无权撤回 (非本人/已审批)
        404: 预约不存在
    """
    # 1. 查询预约
    result = await db.execute(
        select(Reservation).where(Reservation.id == reservation_id)
    )
    reservation = result.scalar_one_or_none()
    
    if not reservation:
        raise HTTPException(status_code=404, detail="预约不存在")
    
    # 2. 权限验证 - 仅本人可撤回
    if reservation.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="无权撤回")
    
    # 3. 状态验证 - 仅待一级审批可撤回
    if reservation.status != "pending_node1":
        raise HTTPException(
            status_code=403,
            detail="仅待一级审批的预约可撤回"
        )
    
    # 4. 更新状态
    reservation.status = "withdrawn"
    reservation.withdrawn_at = datetime.now()
    
    await db.commit()
    await db.refresh(reservation)
    
    return reservation
```

---

### 步骤 4: 测试编写

**AI 任务**:
```
1. 编写单元测试
2. 编写集成测试
3. Mock 外部依赖
4. 验证测试隔离
```

**使用实践**: [references/pytest-practices.md](../references/pytest-practices.md)

**测试示例**:
```python
# tests/test_reservations_api.py

class TestWithdrawReservation:
    """预约撤回功能测试"""
    
    @pytest.mark.asyncio
    async def test_withdraw_success(self, client, general_user, test_reservation):
        """测试撤回成功"""
        # 登录
        await client.post("/api/v1/auth/jwt/login", data={
            "username": "user@example.com",
            "password": "password123"
        })
        
        # 撤回预约
        response = await client.patch(
            f"/api/v1/reservations/{test_reservation.id}/withdraw"
        )
        
        # 验证
        assert response.status_code == 200
        data = response.json()
        assert data["status"] == "withdrawn"
        assert "withdrawn_at" in data
    
    @pytest.mark.asyncio
    async def test_withdraw_non_owner(self, client, general_user, test_reservation):
        """测试非本人无权撤回"""
        # 登录其他用户
        await client.post("/api/v1/auth/jwt/login", data={
            "username": "other@example.com",
            "password": "password123"
        })
        
        # 尝试撤回
        response = await client.patch(
            f"/api/v1/reservations/{test_reservation.id}/withdraw"
        )
        
        # 验证
        assert response.status_code == 403
    
    @pytest.mark.asyncio
    async def test_withdraw_approved(self, client, general_user, approved_reservation):
        """测试已审批的预约不可撤回"""
        # 登录
        await client.post("/api/v1/auth/jwt/login", data={
            "username": "user@example.com",
            "password": "password123"
        })
        
        # 尝试撤回
        response = await client.patch(
            f"/api/v1/reservations/{approved_reservation.id}/withdraw"
        )
        
        # 验证
        assert response.status_code == 403
```

---

### 步骤 5: 代码审查

**AI 任务**:
```
1. 按 before-commit.md 自查
2. 创建 PR
3. 准备审查材料
4. 回答审查问题
```

**使用清单**: [checklists/before-commit.md](../checklists/before-commit.md)

**使用模板**: [templates/pr-template.md](../templates/pr-template.md)

**输出示例**:
```markdown
## PR: 实现预约撤回功能

### 变更内容
- 新增 PATCH /reservations/{id}/withdraw 端点
- 添加撤回权限验证
- 新增 withdrawn_at 字段
- 编写单元测试 (覆盖率 92%)

### 自查结果
- [x] 所有测试通过 (24/24)
- [x] 测试覆盖率 92%
- [x] 无 lint 错误
- [x] 路由顺序正确
- [x] 权限验证到位
- [x] Mock 正确 (异步函数包装)
- [x] 测试隔离 (autouse fixture)

### 审查重点
请重点审查:
1. 撤回权限验证逻辑
2. 状态流转是否正确
3. 测试覆盖是否充分

### 测试说明
运行测试：
```bash
uv run pytest tests/test_reservations_api.py::TestWithdrawReservation -v
```
```

---

### 步骤 6: 部署上线

**AI 任务**:
```
1. 准备发布说明
2. 监控关键指标
3. 验证功能正常
4. 收集用户反馈
```

**发布说明示例**:
```markdown
## 发布说明 v1.1.0

### 新增功能
- 预约撤回功能
  - 用户可以撤回待一级审批的预约
  - 撤回后状态变为"withdrawn"
  - 可重新编辑并提交

### 数据库变更
- reservations 表新增 withdrawn_at 字段
- 自动迁移，无需手动操作

### 监控指标
- 撤回次数统计
- 撤回 API 响应时间
- 撤回 API 错误率

### 回滚方案
- 代码回滚：git revert <commit>
- 数据库：无需回滚 (字段可选)
```

---

## 🤖 AI 执行指令

### 接到新功能任务后

```
1. 阅读本手册，了解流程
2. 从步骤 1 开始执行
3. 每步完成后输出结果
4. 获得人类批准后再进入下一步
```

### 编码过程中

```
1. 按 Design Doc 实现
2. 遇到问题查阅 references/
3. 按清单自查
4. 及时同步进度
```

### 提交前

```
1. 按 before-commit.md 全面自查
2. 确保测试覆盖充分
3. 准备审查材料
4. 等待人类审查
```

---

## 📚 相关资源

### 内部文档
- [before-development.md](../checklists/before-development.md) - 需求确认
- [design-doc-template.md](../templates/design-doc-template.md) - 设计文档
- [before-commit.md](../checklists/before-commit.md) - 提交前清单
- [common-pitfalls.md](../references/common-pitfalls.md) - 常见陷阱

### 外部资源
- [Google Engineering Practices](https://github.com/google/eng-practices)
- [Stripe API Design](https://stripe.com/docs/api)

---

**维护者**: NRI Beijing Development Team  
**版本**: v1.0  
**最后更新**: 2026-03-16
