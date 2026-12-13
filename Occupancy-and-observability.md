# Occupancy and observability · 计量与观测

## Three types of evidence · 三类事实

| Stream | Meaning | Accounting |
|---|---|---|
| ResourceQuota | Instant capacity and used values from the cluster | No implicit pricing |
| Occupancy | Resource gauge integrated over an interval, measured in core-seconds or GiB-seconds | Evidence only |
| Measurements | Authorized consumption of a priced model against a quota | Follow the model and its original charge reference |

Namespace and claim requests may cover the same reservation. Workload usage describes observed consumption. Keep these dimensions separate. Do not add a snapshot to a time integral. Partially overlapping intervals are classified for review, and gaps are never imputed.

命名空间与资源申请可能描述同一份预留。工作负载实耗单独对账。快照、请求与实耗均不得直接合并计费。历史数据没有授权价格和额度，不追溯生成扣款。

## Delivery history · 投递边界

The earlier customer usage receiver was disabled during the supplier separation in [#205](https://github.com/biziops/identity-gitops/pull/205). Collection continued after delivery stopped. [#227](https://github.com/biziops/identity-gitops/pull/227) introduced a separate ResourceQuota path. An empty snapshot queue therefore cannot establish occupancy delivery.

The [collector](https://github.com/biziops/bifurcate/releases/tag/v0.4.4) now submits only eligible unpriced occupancy observations. The [receiver](https://github.com/biziops/identity-gitops/pull/276) authenticates the collector, verifies source bindings and canonical identities, rejects conflicting repeats and acknowledges the complete batch. Already accepted historical records stay with the original receiver. Keep customer evidence and reconciliation totals private.

旧接收端已有回执的记录不重放。新通道按事件 ID 确认整批回执，失败或部分确认时保留原记录。客户侧可在 [审计工具](https://github.com/biziops/identity-gitops/tree/main/operations/occupancy) 中核对积压、去重、重叠区间与账务关联。

## Private monitoring · 私有观测

Use the [customer guide](https://github.com/biziops/identity-gitops/tree/main/operations/observability/cluster) to extract individual examples from the installed ConfigMap. A monitoring administrator should copy only the relevant key. Do not publish the complete configuration. Collector and operator endpoints have different network scopes.

* Collector — use /metrics/health, watch readiness and the separate occupancy and quota pending counts.
* Operator — use the local [HOT CHECK exporter](https://github.com/biziops/identity-gitops/tree/main/operations/observability) for receipt freshness and acceptance.
* For remote monitoring, use a local vmagent or OpenTelemetry Collector with authenticated outbound delivery. Do not expose unauthenticated endpoints publicly.

客户端可分别选用 VictoriaMetrics 或 OpenTelemetry。请保留本地访问边界，通过认证加密转发，避免多个采集器向同一目的重复上报。队列深度和验收状态不是计费量。
