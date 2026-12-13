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

## Release verification · 发布核验

Use the [collector release](https://github.com/biziops/bifurcate/releases/tag/v0.4.4), [observability bundle](https://github.com/biziops/identity-gitops/releases/tag/observability-ai-v1.0.3) and [payment intake](https://github.com/biziops/identity-gitops/releases/tag/payments-v1.0.2) together. Keep a ready API replica during a cold image pull. Check the active image digest and completed rollout before repeating independent observation and HOT CHECK. A healthy previous replica can satisfy an availability probe.

新版本切换时保留就绪副本。确认新镜像摘要和滚动更新完成，再做独立巡检与 HOT CHECK。使用[只读核验脚本](https://github.com/biziops/identity-gitops/blob/main/operations/occupancy/audit.py)的 `--after` 模式比对事件 ID、原始内容与扣款记录。分别检查两个队列。历史接收端已确认的记录留在原处，重叠区间单独复核，不自动转账或补扣。

The [cutover import](https://github.com/biziops/identity-gitops/blob/main/operations/occupancy/cutover-re8ch.sql) retains only the prior confirmed end time per matching stream. The reconciliation view also marks intervals overlapping that boundary for review. Collector replay is capped at 1,000 events per cycle on this deployment. Check the live queue alongside exported gauges, which refresh at cycle boundaries.

切换时仅保留同一客户、资源和计量项的旧流截止时间。跨边界重叠和新流内部重叠统一标记为 `overlap_review`。本次部署每轮最多加载 1,000 条占用记录。指标按轮次刷新，核验时同时查看持久队列和数据库回执。

Use [service pricing and cost attribution](Service-pricing) for the effective interval view and application subscription flow.
