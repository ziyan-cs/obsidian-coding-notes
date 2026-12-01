---
study_stage: backlog
review_due:
tags: [topic/api, topic/security]
---

> [!abstract] 本篇要点
> 授权必须在服务端针对“主体、动作、资源、上下文”逐次判断。API 安全的核心不是隐藏接口，而是让每个对象、字段和业务动作都有明确权限与资源上限。

# 授权模型

一次授权决策可以写成：`allow(subject, action, resource, context)`。只检查角色而不检查目标资源，会产生最常见的越权问题。

- RBAC：角色映射权限，适合职责稳定的后台系统。
- ABAC：结合主体、资源和环境属性，适合租户、组织、地域或风险条件复杂的系统。
- ACL：权限直接附着在资源上，表达精细，但大规模维护成本高。
- Relationship-based：根据资源关系图判断，例如群成员、文档所有者和组织上下级。

默认拒绝（default deny），权限检查靠近业务资源边界，并由可信服务端数据确定 tenant ID、owner ID 和 role。网关可以做粗粒度入口控制，但不能替代业务服务的对象级授权。

# 对象、字段与功能权限

典型错误请求：

```http
GET /api/orders/10002
Authorization: Bearer <user-A-token>
```

即使用户 A 已登录，服务端仍要确认订单 `10002` 是否属于 A，或 A 是否依据明确策略被授权访问该订单；同租户本身不必然代表授权。不要先按 ID 查询完整对象后再“希望调用方不会看到”。

需要分别检查：

- Object-level：能否访问这条订单、消息、文件或配置。
- Property-level：能否读取或修改 `role`、`price`、`owner_id` 等敏感字段。
- Function-level：普通用户能否调用管理、批量导出、退款或发布接口。
- Business flow：抢购、注册、验证码、评论等流程是否能被自动化滥用。

更新接口使用 allowlist 映射允许字段，不把请求 JSON 无条件绑定到数据库模型。响应 DTO 也应显式选择字段，避免过度暴露。

一个可执行的订单读取路径是：从可信认证上下文取得 `tenant_id` → 查询时限定 `WHERE id = ? AND tenant_id = ?` → 对操作类型再检查角色或资源关系 → 返回显式 DTO。跨租户 ID 应得到与不存在 ID 一致的对外响应，但内部审计可区分原因。缓存键也必须包含租户和权限相关维度；否则数据库查询正确，缓存仍会串租户。

# 输入与资源边界

输入校验用于确认数据满足业务与结构约束，不是靠黑名单寻找“危险字符串”。数据库使用参数化查询；输出到 HTML、Shell、日志或 URL 时按目标上下文编码或限制。

每个接口至少定义：

- body、header、URL 和上传文件的最大尺寸。
- 数组长度、分页上限、字符串长度、数值范围和嵌套深度。
- 超时、并发上限、速率限制与下游调用预算。
- 允许的 content type、HTTP method 和 schema 版本。

SSRF 防护不能只校验字符串前缀：应限制允许的 scheme/host/port，解析并检查所有 A/AAAA 结果，阻断环回、链路本地和内部网段；防止 DNS rebinding，确保实际连接使用的目标 IP 仍经过校验。默认禁用重定向，或对每一跳重新执行完整验证；再用网络层出口策略限制服务可访问范围。URL 解析与连接库的规范化行为也要纳入测试。

# Web 与 API 常见边界

- CORS 是浏览器跨源读取策略，不是认证或服务端访问控制。
- CSRF 利用浏览器自动携带凭据；使用 cookie 会话时需要 SameSite、CSRF token 或同源校验等组合措施。
- XSS 的主要防线是按输出上下文编码与安全 DOM API；严格 CSP 是纵深防御，不能替代正确输出处理。
- SQL injection 通过参数化查询和安全 ORM 用法防御，不依赖手写转义。
- 错误响应对客户端稳定，但内部日志应保留 request ID、根因和安全事件上下文；不要把堆栈、SQL 或密钥返回给客户端。
- 第三方 API 的响应同样不可信，需要 schema、大小、超时和内容校验。

# 安全测试矩阵

| 维度 | 至少覆盖的反例 |
| --- | --- |
| 身份 | 无 token、过期 token、错误 issuer/audience、被撤销会话 |
| 对象 | 访问别人的 ID、跨租户 ID、已删除或归档资源 |
| 字段 | 提交只允许管理员修改的字段、响应泄漏内部字段 |
| 功能 | 普通用户调用管理接口、绕过前端直接请求隐藏 API |
| 资源 | 超大 body、深层 JSON、慢上传、高并发和昂贵查询 |
| 外联 | SSRF 到 localhost、metadata endpoint、重定向后的内网地址 |

## 场景自测

选择一个“修改订单”接口，说明身份从哪里来、对象归属如何检查、允许修改哪些字段、怎样限制资源消耗，以及需要哪些负向测试。
官方参考：[OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/) · [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

## 可运行的授权决策模型

下例仅模拟策略，数据和身份均为可信测试夹具，不包含认证、数据库、网络、管理员授权或并发控制；不能直接用作生产授权。规则是同租户且本人可读，其他一律拒绝。

```python
def can_read(subject, order):
    return (subject is not None and order is not None
            and subject["tenant"] == order["tenant"]
            and subject["user"] == order["owner"])

alice = {"tenant": "school", "user": "alice"}
bob = {"tenant": "school", "user": "bob"}
order = {"tenant": "school", "owner": "alice"}
assert can_read(alice, order)
assert not can_read(bob, order)  # 同租户也不代表同一权限
assert not can_read({"tenant": "other", "user": "alice"}, order)
assert not can_read(None, order)
assert not can_read(alice, None)
print("授权模型正例和反例通过")
```

真实接口必须从服务端可信认证上下文取得主体、确认资源的真实归属，列表、导出、批量、缓存以及后台任务同样执行策略；管理员跨租户访问仅在明确授予且符合策略时允许并审计。相同对外响应可以降低对象枚举，但还需审查时序、缓存和响应大小等差异。

> [!question]- 场景自测参考答案
> 服务端认证得主体和租户；按租户及所有者/授权关系筛选订单，并分别检查修改动作；只映射业务允许字段，拒绝 `owner_id`、`role` 等；限制请求大小、频率、并发和查询预算。测试本人、同租户他人、跨租户、无凭据、敏感字段及批量绕过；状态码按接口约定且不能泄露对象是否存在。

SSRF 的允许目标若能预先确定，应采用严格允许列表；若业务必须访问任意公网地址，则需要不同的地址策略与出口隔离，不能假装已有固定 host 白名单。对 DNS 解析、代理、IPv4/IPv6 和重定向均应验证最终连接目标；HTTPS 仍需校验目标主机名和证书。参见 [OWASP SSRF 防护](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)。

# 考察题目

## 1. 动手题

为 `/users/{id}/orders/{order}` 写对象级授权测试，覆盖本人、他人和管理员。

> [!note]- 验收要点
> 服务端按实际资源关系判断，改 URL ID 或批量接口不能绕过授权。

## 2. 机制追问

接口只在前端隐藏“删除”按钮，为什么仍可能越权？

> [!note]- 参考答案
> 客户端可绕过，服务端必须按身份、资源和动作逐次授权；对象 ID、批量接口和字段级访问都要测试横向与纵向越权。

> 相关：[[09-epoll API and Trigger Modes (epoll API 与触发模式)]] · [[05-API Gateway (API 网关)]]
