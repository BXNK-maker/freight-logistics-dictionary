---
title: "Stop Credit"
linkTitle: "停止赊账"
date: 2026-12-05
type: docs
subcategory: "结算与信用管理"
---

> 📖 分类：**物流金融** / 结算与信用管理　｜　Stop Credit = 停止赊账

## 定义
Stop Credit（停止赊账）是指物流公司或货运代理人在客户的信用额度耗尽、账龄超期或财务风险过高时，暂停为其提供账期服务的风险管控措施。在此状态下，客户必须采用现付方式（如CASH、电汇前付）才能继续订舱或放货。

## 详细说明
- 使用场景：通常发生在客户的应收账款超过信用期限（如发票开具后30天、60天未付款），或者累计未结清账款突破了财务部门核定的信用额度（Credit Limit）时。
- 关键规则或数字：一旦触发该机制，系统会自动锁死该客户代码（Customer Code），所有新订单无法完成审批；部分公司允许在客户支付部分历史欠款（Aging Balance）后手动恢复（Release Credit）。
- 实务注意事项：操作部在收到销售或财务的Stop Credit通知后，必须立即停止接收新委托，并对已到港但未放单的货物扣货（Hold Cargo），直到财务确认收到款项（Clear Funds）。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 停止赊账 | Stop Credit / Credit Hold |
| 信用额度 | Credit Limit |
| 账龄超期 | Overdue Invoice / Aging Overdue |
| 现付/现结 | Cash in Advance / Cash on Delivery |
| 信用恢复 | Credit Release |

## 相关术语
- `Credit Limit（信用额度）`
- `Aging Report（账龄分析报告）`
- `Cash in Advance（预付款/现付）`
- `Release Cargo（放货）`
- `Bad Debt（坏账）`

## 常见误区
- 误区一：认为Stop Credit只是针对新订单，不影响正在运输中的老货物。实际上，为保障风险，未放单的旧货物通常也会被一并扣留。
- 误区二：认为只要汇款凭证（TT Copy）出来就可以解除状态。严格来说，必须等资金实际到账（Clear Funds）并由财务系统确认后，才能恢复正常授信。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
