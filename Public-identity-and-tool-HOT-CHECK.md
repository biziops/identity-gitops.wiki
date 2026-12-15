# Public identity and tool HOT CHECK · 公网身份与工具验收

[API inventory](https://github.com/biziops/identity-gitops/blob/main/api/contracts.json) · [Service changes](https://github.com/biziops/identity-gitops/pull/331) · [HOT CHECK runner](https://github.com/biziops/hotcheck/pull/5)

## Evidence and limits · 验证范围

| Check | Observed result |
| --- | --- |
| Administrator provisioning | Public MCP created a disposable unverified account, updated and read it back, then soft-deleted it. |
| Organization | Creation, rename, member addition, role change, removal and archive succeeded. Organization roles and resource permissions are separate. |
| Public HTTPS | A managed test host was created, narrowed to a health path and removed. The old path stopped serving after the update. |
| Self-service signup | The public challenge timed out. Confirmation, login, session readback and logout remain unverified. |
| Tool publication | Isolated SQL verified submission, registration, validation, independent approval, publication, activation, status and withdrawal. Isolated gateway sessions observed revision changes and denied cached calls after withdrawal. |
| Independent agents | The acceptance scenario is defined. A live handoff has not passed. |

## Acceptance · 验收条件

首次注册要使用专用邮箱，确认前拒绝登录，实际收取验证码并确认，登录后核对本人身份，退出后验证会话失效。管理员代建账号无法替代自主注册验证。

工具发布要求服务端解析当前组织和操作者，限制已绑定上游及受众。发布者提交不可变版本并申请注册，另一位有权限的管理者审批和发布。激活后由独立消费者在既有会话发现工具并执行随机挑战。撤销后同时复查工具列表和缓存调用，另外验证非授权组织拒绝访问。任何缺失项都保留为未验证。

## Candidate interface · 候选接口

The proposed Commerce operations are POST `/v1/catalog/tools` and POST `/v1/catalog/mcp`. The MCP tool is `bifurcate_catalog_action`. An authenticated caller sends `action` and `input`. The supported actions are submit, request, validate, approve, publish, activate, status and withdraw. Confirm deployment from the live OpenAPI and authenticated tool list before use. A code merge, migration artifact or green offline test alone does not establish production availability.

只记录脱敏结果。请勿把账号、验证码、凭据、组织映射、客户侧路由或原始日志写入 Wiki。
