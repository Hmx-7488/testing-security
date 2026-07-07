---
name: backend-testing-security-audit
description: |
  后端功能测试与安全审计工具包。覆盖：按业务重要性排列高风险功能、设计三类测试用例（正常/边界/异常）、
  一键回归测试、测试有效性验证（故意引入错误确认失败）、八维度安全攻防测试（越权/认证/注入/绕过/泄露/刷接口）。
  适用场景：CRM系统、订单管理系统、任何FastAPI/Python后端项目。
---

# 后端测试与安全审计 Skill

## ⚠️ 重要原则

- **只读代码，不动源码**：审查代码时只读取，不修改项目源文件。所有测试脚本独立存放在测试目录。
- **先分析后动手**：必须先完整审查后端代码，理清所有接口、角色、权限模型，再执行测试。
- **算结果，不看返回码**：验证的核心不是接口返回 200，而是计算出的金额、状态、权限判断是否正确。

---

## Phase 0: 项目侦察（必须先执行）

在开始任何测试之前，必须完成以下侦察步骤：

### 0.1 识别项目结构
- 找到后端入口文件
- 列出所有路由/API端点
- 识别中间件（认证、CORS、限流等）
- 找到数据库模型定义

### 0.2 绘制权限矩阵
从代码中提取所有角色及对应权限，输出如下表格：

```
| 接口 | admin | reviewer | cs | leader | agent | 未登录 |
|------|-------|----------|----|--------|-------|--------|
| GET /api/orders/   | 全部 | 全部 | 全部 | 本组 | 自己 | 401 |
| POST /api/orders/  | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| PUT /api/orders/{id} | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| POST /api/orders/{id}/review | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| POST /api/orders/{id}/assign | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| POST /api/orders/{id}/status  | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| POST /api/orders/{id}/urgency | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| POST /api/orders/{id}/outsource | ✅ | ✅ | ✅(cs_manager) | ❌ | ❌ | ❌ |
| PUT /api/orders/{id}/pre-docking | ✅ | ❌ | ✅(cs_manager) | ✅ | ❌ | ❌ |
```

### 0.3 绘制状态机
```
pending_audit → pending_assign, rejected
pending_assign → group_assigning, rejected
group_assigning → leader_accepted, pending_assign
leader_accepted → dispatched, pending_assign
dispatched → configuring, in_progress
configuring → in_progress
in_progress → ended, paused, paused_sys, waiting_asset, terminated
paused → in_progress, terminated
paused_sys → in_progress, terminated
waiting_asset → asset_escalated, in_progress, terminated
asset_escalated → waiting_asset, in_progress, terminated
rejected/ended/completed/cancelled/terminated → (终态，不可转)
```

---

## Phase 1: 功能风险清单（按业务重要性排序）

### 🔴 P0 - 一旦出错直接造成金钱损失或权限失控

| # | 功能 | 接口 | 出错后果 | 风险类型 |
|---|------|------|---------|---------|
| 1 | 用户登录/认证 | POST /api/auth/login | 攻击者伪造身份，获取任意用户权限 | 权限 |
| 2 | JWT Token验证 | 所有需认证接口 | Token伪造或过期不拦截 → 全系统裸奔 | 权限 |
| 3 | 审核订单(通过/驳回) | POST /api/orders/{id}/review | 越权审核 → 未审核订单进入投放 | 权限+租金 |
| 4 | 订单金额修改 | PUT /api/orders/{id} | budget/consumed/balance被篡改 | 数据+租金 |
| 5 | 角色权限控制 | require_role() | agent执行admin操作 → 提权 | 权限 |
| 6 | 订单数据越权 | GET /api/orders/{id} | agent查别人订单 → 客户数据泄露 | 数据 |
| 7 | 用户管理 | /api/users/* | 创建admin账号、修改密码 | 权限 |

### 🟡 P1 - 出错造成数据错误或业务流程中断

| # | 功能 | 接口 | 出错后果 |
|---|------|------|---------|
| 8 | 订单分配 | POST /api/orders/{id}/assign | 订单分给不存在/已禁用的人 |
| 9 | 订单状态流转 | POST /api/orders/{id}/status | 跳过必要状态 → 流程混乱 |
| 10 | 外派订单 | POST /api/orders/{id}/outsource | 外派后数据不一致 |
| 11 | 前置对接 | PUT /api/orders/{id}/pre-docking | 对接信息错误 |
| 12 | 紧急程度修正 | POST /api/orders/{id}/urgency | 任何人可修改 → 标记失效 |
| 13 | 订单创建 | POST /api/orders/ | 订单号重复 → 数据冲突 |

### 🟢 P2 - 出错影响体验但不阻断核心业务

| # | 功能 | 接口 |
|---|------|------|
| 14 | 订单列表查询 | GET /api/orders/ |
| 15 | 操作日志 | GET /api/orders/{id}/logs |
| 16 | NLP字段 | /api/nlp-fields/* |
| 17 | 产品管理 | /api/products/* |
| 18 | Dashboard | /api/dashboard/* |

---

## Phase 2: 关键功能测试用例设计

### 2.1 登录认证 TC-AUTH

| 编号 | 场景 | 输入 | 预期 | 验证点 |
|------|------|------|------|--------|
| TC-AUTH-001 | 正常登录 | admin+正确密码 | code=0, token可解码 | token包含正确user_id和role |
| TC-AUTH-002 | 错误密码 | admin+错误密码 | 401 | detail="用户名或密码错误" |
| TC-AUTH-003 | 禁用用户 | status=0的用户 | 403 | detail="用户已被禁用" |
| TC-AUTH-004 | 空输入 | username="",password="" | 422 | 参数校验 |
| TC-AUTH-005 | SQL注入 | "admin' OR '1'='1" | 401 | 不被注入绕过 |
| TC-AUTH-006 | 超长输入 | 10000字符 | 422或401 | 不崩溃 |
| TC-AUTH-007 | 并发登录 | 50并发同账号 | 全部返回token | 无500错误 |

### 2.2 审核订单 TC-REVIEW (P0)

| 编号 | 场景 | 输入 | 预期 | 验证点 |
|------|------|------|------|--------|
| TC-REVIEW-001 | 正常通过 | action="approve" | status→pending_assign | reviewer_id正确, OrderLog记录 |
| TC-REVIEW-002 | 正常驳回 | action="reject", reason="不全" | status→rejected | reject_reason正确 |
| TC-REVIEW-003 | 重复审核 | 已审核订单再次审核 | 400 | "订单状态不是待审核" |
| TC-REVIEW-004 | agent越权 | agent token审核 | 403 | 角色限制生效 |
| TC-REVIEW-005 | 未登录 | 无token | 401 | 认证生效 |
| TC-REVIEW-006 | 驳回无原因 | action="reject"无reason | 422 | "驳回原因不能为空" |
| TC-REVIEW-007 | 非法action | action="delete" | 422 | 参数校验 |

### 2.3 订单金额 TC-AMOUNT (P0)

| 编号 | 场景 | 输入 | 预期 | 验证点 |
|------|------|------|------|--------|
| TC-AMOUNT-001 | 正常设budget | budget=10000.00 | 200 | 回读budget=10000.00精确匹配 |
| TC-AMOUNT-002 | 精确小数 | consumed=5000.50 | 200 | consumed=5000.50精确匹配 |
| TC-AMOUNT-003 | budget=0 | budget=0 | 200 | budget=0(可能合法) |
| TC-AMOUNT-004 | 负数⚠️ | budget=-1, consumed=-500 | 应拒绝或忽略 | 🔴若接受→财务数据被污染 |
| TC-AMOUNT-005 | 极大值 | budget=999999999999.99 | 200 | 无精度丢失 |
| TC-AMOUNT-006 | 并发更新 | 10并发改consumed | 最终一致 | 无死锁 |
| TC-AMOUNT-007 | agent改他人 | agent_A改agent_B订单 | 应403 | 🔴若无校验→数据越权 |
| TC-AMOUNT-008 | 偷改balance | balance=0 | 应忽略 | balance=budget-consumed |

### 2.4 状态流转 TC-STATUS

| 编号 | 场景 | 预期 |
|------|------|------|
| TC-STATUS-001 | pending_audit→pending_assign | 200 |
| TC-STATUS-002 | pending_audit→in_progress(跳过) | 400 不合法 |
| TC-STATUS-003 | ended→in_progress(终态不可转) | 400 |
| TC-STATUS-004 | status="" | 422 |
| TC-STATUS-005 | status="hacked" | 400 |

### 2.5 订单分配 TC-ASSIGN

| 编号 | 场景 | 预期 |
|------|------|------|
| TC-ASSIGN-001 | 正常分配给agent | 200, assigned_to正确 |
| TC-ASSIGN-002 | 分配给不存在用户(99999) | 404 |
| TC-ASSIGN-003 | 分配给admin(非agent) | 400 |
| TC-ASSIGN-004 | 终态订单分配 | 400 |

### 2.6 紧急程度 TC-URGENCY (⚠️无角色限制)

| 编号 | 场景 | 预期 |
|------|------|------|
| TC-URGENCY-001 | 正常修正 | 200, source="manual" |
| TC-URGENCY-002 | 无原因 | 422 |
| TC-URGENCY-003 | 非法值 | 422 |
| TC-URGENCY-004 | 🔴agent修改 | 应限制但代码中未限制 |

### 2.7 外派 TC-OUTSOURCE

| 编号 | 场景 | 预期 |
|------|------|------|
| TC-OUTSOURCE-001 | 正常外派(pending_assign) | 200, status→dispatched |
| TC-OUTSOURCE-002 | 非pending_assign | 409 |
| TC-OUTSOURCE-003 | 空团队名 | 422 |

---

## Phase 3: 一键回归测试

### 测试目录结构
```
crm-system/backend/tests/
├── conftest.py              # fixtures
├── test_auth.py             # 登录认证
├── test_orders_review.py    # 审核(P0)
├── test_orders_amount.py    # 金额(P0)
├── test_orders_status.py    # 状态流转
├── test_orders_assign.py    # 分配
├── test_orders_urgency.py   # 紧急程度
├── test_orders_outsource.py # 外派
├── test_permissions.py      # 权限矩阵(P0)
└── test_security.py         # 安全攻防(P0)
```

### 一键运行命令
```bash
# 进入后端目录
cd D:\develop\job\telegram-bot\crm-system\backend

# 运行全部测试
python -m pytest tests/ -v --tb=short

# 只跑P0高风险
python -m pytest tests/ -v -m "p0" --tb=short

# 生成HTML报告
python -m pytest tests/ -v --html=report.html --self-contained-html

# 快速冒烟
python -m pytest tests/test_auth.py tests/test_orders_review.py tests/test_orders_amount.py -v
```

### 结果解读
- **通过**: `tests/xxx.py::test_name PASSED`
- **失败**: `FAILED` + 红色AssertionError
- **最终统计**: `X passed, Y failed in Z seconds`
- 退出码: 0=全部通过, 非0=有失败

---

## Phase 4: 测试有效性验证

### 验证方法
在测试代码中用 mock 故意注入错误值，确认对应测试用例变红失败。

```python
def test_verify_can_detect_bug(self, client, admin_token, test_order, mocker):
    """故意把balance算错，验证测试能发现"""
    order_id = test_order["id"]
    # 设置 budget=10000, consumed=3000 → balance 应为 7000
    client.put(f"/api/orders/{order_id}",
        json={"budget": 10000, "consumed": 3000},
        headers={"Authorization": f"Bearer {admin_token}"})
    
    # 用 mock 注入错误计算逻辑
    mocker.patch('app.api.orders._crm_order_fields', 
        return_value={"balance": 0})  # 故意错误

    resp = client.get(f"/api/orders/{order_id}",
        headers={"Authorization": f"Bearer {admin_token}"})
    order = resp.json()["data"]
    # 此时 balance=0(mock)≠7000(正确) → 断言应失败
    assert order["balance"] == order["budget"] - order["consumed"], \
        "❌ 测试应失败：检测到balance计算错误！"
```

### 验证清单
| 验证项 | 方法 |
|--------|------|
| 金额测试能发现计算错误 | mock balance=0, 确认test_balance_consistency FAIL |
| 权限测试能发现越权 | mock require_role 为 pass, 确认test_permissions FAIL |
| 认证测试能发现绕过 | 移除token校验, 确认test_no_token FAIL |
| 状态机测试能发现非法跳转 | 允许跳过状态, 确认test_status_skip FAIL |

---

## Phase 5: 安全攻防测试（8大攻击面）

### 5.1 数据越权(IDOR)
逐接口把 order_id/user_id 改成别人的，用低权限token访问：
- `GET /api/orders/{别人的id}` — agent token
- `PUT /api/orders/{别人的id}` — agent token  
- `GET /api/orders/{别人的id}/logs` — agent token
- `POST /api/orders/{别人的id}/status` — agent token
- `POST /api/orders/{别人的id}/urgency` — agent token (🔴已知无限制)

### 5.2 功能越权
用低权限token调用高权限接口：
- agent/leader → `POST /api/orders/` (创建)
- agent → `POST /api/orders/{id}/review` (审核)
- agent → `POST /api/orders/{id}/assign` (分配)
- agent → `POST /api/orders/{id}/outsource` (外派)
- agent → `PUT /api/orders/{id}/pre-docking` (前置对接)

### 5.3 身份认证
- 不带 Authorization header
- 带 `Bearer fake.token.here`
- 带过期token
- 篡改JWT payload中的sub/role

### 5.4 字段提权
在请求body中额外塞入：
- `"role": "admin"` — 尝试提权
- `"total_amount": 0` — 金额归零
- `"unit_price": -999.99` — 负价格
- `"consumed": -100000` — 负消费
- `"status": "ended"` — 直接跳到终态
- `"is_outsourced": 0` — 取消外派标记

### 5.5 注入攻击
在所有文本输入点尝试：
- SQL注入: `admin' OR '1'='1`, `'; DROP TABLE--`
- XSS: `<script>alert(1)</script>`, `<img onerror=alert(1) src=x>`
- 路径遍历: `../../etc/passwd`
- Unicode混淆: 全角字符绕过长度限制

### 5.6 绕过前端
- 直接调API，不经过前端页面
- 发送前端不允许的状态值
- 跳过前端的分步表单，直接提交

### 5.7 敏感信息泄露
检查每个接口返回：
- 是否包含 password/hashed_password
- 是否暴露其他用户的 phone/email
- 错误消息是否泄露token/内部路径
- 响应头是否包含 Server/版本信息

### 5.8 资源滥用
- 100并发登录请求
- 100并发订单创建
- 超大page参数(page=999999)
- 超长keyword(10000字符)

---

## Phase 6: 审计报告格式

```
================================================================
          后端安全审计报告 — {项目名}
          测试时间: {timestamp}
================================================================

一、发现的问题清单

🔴 高风险 (P0):
1. [类型] 接口 — 描述
   复现: curl/请求内容
   响应: 实际响应
   后果: 业务影响
   建议: 修复方案

🟡 中风险 (P1): ...
🟢 低风险 (P2): ...

================================================================
二、测试统计
- 总测试数: X, 通过: Y, 失败: Z
- 安全漏洞: N (高风险X, 中风险Y, 低风险Z)
================================================================
```

---

## 执行清单

1. ✅ Phase 0: 读取所有路由/模型/安全代码 → 输出权限矩阵+状态机
2. ✅ Phase 1: 输出功能风险排序
3. ✅ Phase 2: 为P0功能设计测试用例
4. ✅ Phase 3: 生成pytest测试文件 + 一键运行命令
5. ✅ Phase 4: mock注入验证测试有效性
6. ✅ Phase 5: 8维度安全攻防测试
7. ✅ Phase 6: 输出完整审计报告

**绝对规则**:
- 测试脚本写入 tests/ 目录
- 不修改项目源码
- 金额验证必须"写入→回读→比对"
- 权限测试必须用不同角色token逐个尝试
- 每个漏洞必须记录完整请求/响应复现步骤
