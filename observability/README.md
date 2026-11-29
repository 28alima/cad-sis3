# Practice 8 – Observability (SIS 2 order service)

Stack: `cad-sis2`, region ap-southeast-2. Everything below is created by the SAM template.

- Custom metrics: namespace `CAD/Orders`, metrics `OrdersCreated`, `DuplicateOrders` (EMF, dimension `Service`)
- Alarm: `sis2-orders-failed` (AWS/States ExecutionsFailed > 0, 1 min) → SNS `sis2-alarms` → e-mail
- Dashboard: `sis2-orders` (traffic, errors, latency p95, saturation, alarm)
- Tracing: X-Ray active tracing on Lambda and Step Functions
- Budget: `cad-monthly`, $10/month, e-mail at 50% and 100%
- Log retention: 14 days on `/aws/lambda/sis2-*`

## Saved Logs Insights query `sis2/orders-by-result`

Log group: `/aws/lambda/sis2-create-order`

```
fields @timestamp, msg, orderId
| filter ispresent(msg)
| stats count(*) as n by msg
| sort n desc
```

## Dashboard JSON

Full export: [dashboard.json](dashboard.json) (`aws cloudwatch get-dashboard --dashboard-name sis2-orders`).
