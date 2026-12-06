---
title: "VERMAS"
linkTitle: "EDIFACT核实总重报文"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　VERMAS = EDIFACT核实总重报文

## 定义

VERMAS（Verified Gross Mass Message，EDIFACT核实总重报文）是一种国际标准化电子数据交换报文，专门用于在货运代理、托运人和海运承运人之间传输集装箱的验证重量。该报文符合联合国EDIFACT标准，是确保船舶航行安全、防止超载的重要数字化凭证。

## 详细说明

- 使用场景：主要应用于国际集装箱运输中。当托运人完成拼箱或整箱货物的称重并获取VGM（Verified Gross Mass，核实总重）后，通过EDI系统自动向船公司或码头发送此报文。
- 关键规则或数字：报文必须在船公司规定的截重时间（Closing Time / VGM Cut-off）之前成功发送并被系统接收。报文内需包含准确的箱号、铅封号、重量数据以及授权签名人的信息。
- 实务注意事项：货代在收到发货人的VGM数据后，应尽快转换或生成VERMAS报文发送。若数据有误或发送超时，可能导致集装箱被拒绝装船，甚至产生码头改单费和滞箱费。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 核实总重报文 | Verified Gross Mass Message (VERMAS) |
| 集装箱重量验证 | Container Weight Verification |
| 截重时间 | VGM Cut-off / Closing Time |
| 授权签名人 | Authorized Signatory |

## 相关术语

- VGM（Verified Gross Mass，核实总重）
- EDIFACT（Electronic Data Interchange for Administration, Commerce and Transport，行政、商业和交通电子数据交换）
- SOLAS Convention（《国际海上人命安全公约》）
- Baplie（Bayplan/Stinted Detailed Message，积载图报文）

## 常见误区

- 误区一：认为VERMAS报文可以由货代凭经验估算重量后直接发送。实际上，VGM数据必须基于实际称重得出，虚报重量将承担严厉的法律和经济责任。
- 误区二：混淆普通装箱单与VERMAS报文。装箱单是商业和海关单据，而VERMAS是特定的EDI技术报文，专门用于向船方申报符合SOLAS要求的安全重量。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
