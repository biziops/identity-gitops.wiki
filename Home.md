# biziops · Identity GitOps

[English](https://biziops.github.io/identity-gitops/) · [简体中文](https://biziops.github.io/identity-gitops/zh-CN/) · [Try the API](https://biziops.github.io/identity-gitops/api/)

## Project data · 项目数据

| Product | Contract check | Public definition |
|---|---|---|
| PG Identity | [Identity](https://github.com/biziops/identity-gitops/actions/workflows/hotcheck-identity.yml) | [Session](https://biziops.github.io/identity-gitops/api/contracts/identity-session.json) |
| PG Billing | [Billing](https://github.com/biziops/identity-gitops/actions/workflows/hotcheck-billing.yml) | [Credits](https://biziops.github.io/identity-gitops/api/contracts/bifurcate-credit-ledger.json) |
| Bifurcate | [Metering](https://github.com/biziops/identity-gitops/blob/main/hotcheck/bifurcate.arazzo.yaml) | [API inventory](https://biziops.github.io/identity-gitops/api/contracts.json) |

## Delivery · 交付记录

* [Versions and bundle digests](https://github.com/biziops/identity-gitops/releases) · [Attestations](https://github.com/biziops/identity-gitops/attestations)
* [Installation](https://github.com/biziops/identity-gitops/actions/workflows/static-release.yml) · [Read-only observations](https://github.com/biziops/identity-gitops/actions/workflows/identity-access-reconcile.yml) · [Operating guide](https://github.com/biziops/identity-gitops/blob/main/docs/RELEASE.md)
* [Community](https://github.com/biziops/identity-gitops/discussions) · [Report an issue](https://github.com/biziops/identity-gitops/issues)

Status checks can detect drift without repairing it. Use the corresponding service's latest observation. A successful dispatch alone says nothing about application health. Historical journals are archival.

巡检只读取状态。查看各服务的最近一次独立结果，历史月报仅供追溯。公开讨论请只提供版本、预期行为和脱敏后的重现步骤。客户账本、身份信息、网络配置及原始凭据均保留在客户侧。

[Occupancy reconciliation and private monitoring · 用量对账及观测](Occupancy-and-observability)

[Service pricing · 应用定价与成本核算](Service-pricing)

[Public identity and tool HOT CHECK · 公网身份与工具验收](Public-identity-and-tool-HOT-CHECK)

- [[Catalog OpenAPI 服务发布与调用|Catalog-OpenAPI]]
