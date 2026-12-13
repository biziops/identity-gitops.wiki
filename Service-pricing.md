# Service pricing · 应用定价与成本核算

[OpenAPI](https://biziops.github.io/identity-gitops/api/contracts/bifurcate-credit-ledger.json) · [Operator guide](https://github.com/biziops/identity-gitops/tree/main/operations/occupancy) · [Native calculator check](https://github.com/biziops/identity-gitops/blob/main/operations/live/service_check.py)

## Publish a tariff · 发布价目

POST `/v1/bifurcate/models` as the provider. Example for a calculator charging 100 internal Credit atoms per calculation. Replace owner_account with the provider's wallet UUID.

```json
{
  "owner_account": "<provider-wallet-uuid>",
  "name": "calculator",
  "revision": "1",
  "meter": "app.calculation",
  "measurement_unit": "calculation",
  "bundle_quantity": "1",
  "price_atoms": "100",
  "public": true
}
```

The immutable model ID identifies this offer. A model creates an available quota template. The user approves each subscription separately. Meter prefixes are reserved for independent applications (`app.`) and published organization software (`catalog.`). For the latter use the service reference as name, and the matching organization wallet. Publication in a software catalog alone does not authorize billing.

软件方自行设置计量单位、每组数量、价格和版本。费用按每次计量向上取整至 Credit 最小单位。上例每次运算收 100 个最小单位，与基础设施成本分开。独立应用通过模型 UUID 标识，不能凭同名应用获得其他商户的授权。

## Subscribe and measure · 订阅与计量

1. GET `/v1/bifurcate/models/{id}` and show the price and currency. Copy quota_resource to resource_ref. 消费者确认价格、有效期、额度、预算和是否授权服务方上报。
2. POST `/v1/bifurcate/quotas` with a stable Idempotency-Key. Bind the returned quota to the authenticated subscriber. 新版本应重新授权。
3. POST `/v1/bifurcate/measurements` for a successful operation with stable event ID, time interval, quantity and evidence digest. POST `/v1/bifurcate/measurements/{id}/settle`. 重试须复用原配额、事件 ID 和原始载荷。应用负责上报实际操作，禁止把用户任意指定的配额用于扣款。
4. The provider's model GET includes observations with subscriptions, measurements, quantity, settled_atoms, refunded_atoms and provider_net_atoms. Public readers receive no observer data. 消费者通过配额及其 reconciliation 接口查账。退款保留物理用量证据。

## Cost basis · 成本口径

Operator snapshots use customer-confirmed annual costs, weights and live allocatable CPU and RAM. Included nodes are excluded from additional cost. Pending or unlisted nodes can receive separate median-based estimates. Snapshots are hourly projections taken on demand. They do not authorize historical debits.

使用 effective_occupancy 查询去重结果。采集器切换时保留先确认的区间，仅对剩余时段按原始采样值积分。保留原始记录以供审计，不把申请量和实际消耗相加。估算与合同金额分列，设备成本不直接兑换为用户 Credit。
