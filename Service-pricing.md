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

## Read the live book · 在线查看账本

* [Personal register / 个人账本](https://catalog.re8ch.com/#book) — choose a Credit unit and switch between available and reserved balances. A reserve transfers value between the two registers. Match both legs by transaction ID. Actual spend from escrow appears under reserved. Browse the entire selected register via 20-split cursor pages with running balances and total count.
* [Organization services / 组织服务](https://catalog.re8ch.com/#services) — choose a membership to inspect its published software, platform services and active public application tariffs. The selector is local to this page. It does not change the active organization used for purchases or management. Each currency has its own totals. Unsettled services remain visible.
* [Account definition / 会计科目](https://github.com/biziops/account-books/blob/41a1ffe5309befb611c29ef64b7fe7992329721c/books/bifurcate-software/book.json) — 4110 records gross usage revenue and 4910 reversals. Net receipts deduct refunds and retained platform fees. No invented expense allocations or conversion rates.

页面从经授权的 Catalog 读取当前账本快照，打开时和手动刷新时查询，前台约每 30 秒自动更新。可用与预留账户分别显示，每次预留对应两条划转分录。个人页面按账户每页查询 20 条分录，可追溯完整历史。组织按币种分列，净入账不含尚未归属到服务的基础设施支出，不代表利润。界面切换组织不会改动 User Hub 全局身份。退出会清除本页会话。

### Operating statements / 经营报表

Select an organization and a closed reporting window. The [account-books calculator](https://github.com/biziops/account-books/blob/main/tools/statements.py) defines the book-level reports. Catalog scopes them to the records available to the member.

* 损益按期初 Credit 购入价折算已结算收入，扣除退款、平台费及可归集的设备、网络、存储成本。固定线路按 Pod 发送量分摊，包含内网。存储后端成本按对象池占用与卷申请量分配。缺价时只列暂估，未归集不等于零。分摊不会触发扣款。
* 资产负债表显示组织 Credit 子账。期初加本期变动等于期末可用与预留合计。企业其他资产和负债不在该子账内。
* 现金流量表仅列资金池凭证，按原币最小单位列示。内部额度划转不计现金。成本窗口由运营方导入，页面刷新不会生成新窗口。
