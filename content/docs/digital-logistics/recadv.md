---
title: "RECADV"
linkTitle: "EDIFACT收货通知报文"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　RECADV = EDIFACT收货通知报文

## 定义

RECADV 是联合国标准电子数据交换（EDIFACT，Electronic Data Interchange for Administration, Commerce and Transport）中的收货通知报文，其英文全称为 Receiving Advice Message。该报文通常由买方、仓库或收货人发送给供应商或发货人，用于确认货物已经收到，并详细报告实收数量、货物状态及差异情况。

## 详细说明

- 使用场景：广泛应用于现代供应链管理、大型仓库收货确认以及零售商与供应商之间的自动化对账。当货物到达指定地点并完成卸货、清点后，系统会自动生成并发送此报文。
- 关键规则：RECADV 报文需要准确对应先期发货通知（DESADV），详细记录订单号、行项目、计划收货量与实际收货量的对比，若有破损或短少必须在报文中如实标明。
- 实务注意事项：货代和外贸人员需确保电子数据传输的及时性与准确性，因为 RECADV 是后续开具发票、财务结算以及处理货损索赔的重要法律与业务依据。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 收货通知报文 | Receiving Advice Message (RECADV) |
| 先期发货通知 | Despatch Advice (DESADV) |
| 实收数量 | Received Quantity |
| 货差报告 | Discrepancy Report |

## 相关术语

- `DESADV（先期发货通知报文）`
- `IFTMIN（货运指令报文）`
- `INVOIC（发票报文）`
- `EDI（电子数据交换）`

## 常见误区

- 误区一：认为 RECADV 就是纸质的收货回单。实际上它是结构化的电子数据报文，用于系统间自动对接，而非人工签署的纸面凭证。
- 误区二：混淆 RECADV 和 DESADV。DESADV 是发货前由卖方发出的备货与发货通知，而 RECADV 是收货后由买方发出的确认收货报文。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
