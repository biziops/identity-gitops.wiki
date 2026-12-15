# Public identity and tool HOT CHECK · 公网身份与工具验收

[API inventory](https://github.com/biziops/identity-gitops/blob/main/api/contracts.json) · [Service changes](https://github.com/biziops/identity-gitops/pull/331) · [HOT CHECK runner](https://github.com/biziops/hotcheck/pull/5)

## Evidence and limits · 验证范围

| Check | Observed result |
| --- | --- |
| Administrator provisioning | Public MCP created a disposable unverified account, updated and read it back, then soft-deleted it. |
| Organization | Creation, rename, member addition, role change, removal and archive succeeded. Organization roles and resource permissions are separate. |
| Public HTTPS | A managed test host was created, narrowed to a health path and removed. The old path stopped serving after the update. |
| Self-service signup | Public signup returned 200. Before confirmation, password login returned 400 email_not_confirmed. After an administrator confirmed the exact test account, password login and matching identity readback returned 200, then local logout returned 204. Refresh after logout returned 400 refresh_token_not_found. Inbox delivery and OTP confirmation remain unverified. |
| Tool publication | Isolated SQL verified submission, registration, validation, independent approval, publication, activation, status and withdrawal. Isolated gateway sessions observed revision changes and denied cached calls after withdrawal. |
| Independent agents | The acceptance scenario is defined. A live handoff has not passed. |

## 生产复测

[邮件钩子修复](https://github.com/biziops/identity-gitops/pull/331) 与 [代理例外](https://github.com/biziops/identity-gitops/pull/336) 上线后，注册耗时约 1.6 秒。身份服务使用运行时域名映射访问同一 HTTPS 网关，映射尚未持久化到版本库。重建或网关地址变更后需复测。

[组织上下文修复](https://github.com/biziops/identity-gitops/pull/340) · [生产发布](https://github.com/biziops/identity-gitops/actions/runs/49603975680)

修复前，已登录账号查询组织上下文返回 503，两条 Commerce 接口均返回 403 tenant_manager_required。身份网关改用调用者凭据向主库 POST 可写的组织选择函数。

修复后，新测试账号登录与身份回读成功。组织上下文返回 200，当前角色满足管理要求。Commerce MCP 的 tools/list 返回 200 且含 bifurcate_catalog_action。实际活动组织与另行添加的临时测试组织不同，不能据此宣称在指定组织发布成功。随机注册编号的 status 返回 502 catalog_operation_failed。该结果无法区分记录不存在、函数不可用和执行失败。未向其他组织写入。注销返回 204，旧刷新令牌再次使用返回 400 refresh_token_not_found。

[单步注册候选变更](https://github.com/biziops/identity-gitops/pull/338) 已用隔离 PostgreSQL 15 和 18 验证。服务必须已有本组织启用的绑定，register 同一事务提交版本并发起审核。相同调用者重复请求返回原引用。第二次写入故障时事务回滚。用 [8i 测试代码](https://github.com/8iops/agent-gitops/pull/1015) 对隔离 PostgreSQL 18 交叉验证了七步回执。激活前可见记录为 0，激活后为 1，撤销后为 0。该测试没有使用生产 Agent 会话。

## Acceptance · 验收条件

首次注册要使用专用邮箱，确认前拒绝登录，实际收取验证码并确认，登录后核对本人身份，退出后验证会话失效。管理员代建账号无法替代自主注册验证。

工具发布要求服务端解析当前组织和操作者，限制已绑定上游及受众。发布者提交不可变版本并申请注册，另一位有权限的管理者审批和发布。激活后由独立消费者在既有会话发现工具并执行随机挑战。撤销后同时复查工具列表和缓存调用，另外验证非授权组织拒绝访问。任何缺失项都保留为未验证。

## Production transport · 生产接口

[Identity release](https://github.com/biziops/identity-gitops/actions/runs/49578748223) · [Commerce release](https://github.com/biziops/identity-gitops/actions/runs/49579778151) · [Live OpenAPI](https://api.re8ch.com/commerce/v1/openapi.yaml)

两个服务均已发布并就绪。公网已返回 OpenAPI。未携带令牌访问 POST `/commerce/v1/catalog/tools` 和 POST `/commerce/v1/catalog/mcp` 均返回 HTTP 401 及 `bearer_required`。这两项只验证路由与认证入口。

Commerce MCP 定义了 `bifurcate_catalog_action`，参数为 `action` 和 `input`。操作包括 submit、request、validate、approve、publish、activate、status 和 withdraw。[历史生产记录](https://github.com/re8ch/service-backend/issues/3422) 已验证早期 Catalog 表和函数。新版注册函数在生产的签名、授权及实际写入尚待核验。管理工具可见不代表新发布的工具已能被消费者调用。

[8i 跨 Agent 验证](https://github.com/8iops/agent-gitops/pull/1015) 的离线测试通过。实机验收还需要三个独立身份通过同一套 Plugin 完成提交、独立审批、发现与调用，再验证撤销生效。

只记录脱敏结果。请勿把账号、验证码、凭据、组织映射、客户侧路由或原始日志写入 Wiki。
