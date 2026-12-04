---
title: "Customs Release Message"
linkTitle: "海关放行报文"
date: 2026-12-04
type: docs
subcategory: "单证与合规"
---

> 📖 分类：**单证** / 单证与合规　｜　Customs Release Message = 海关放行报文

## 定义

Customs Release Message（海关放行报文）是海关在对进出口货物完成查验、审核并准予放行后，通过电子数据交换（EDI）系统向港口、码头、货代或收发货人发送的官方电子通知。它是货物可以合法提离或装运的电子凭证，标志着海关监管程序的正式结束。

## 详细说明

- 使用场景：广泛应用于海运、空运及陆运的进出口通关环节。当报关单完成审单、缴税及查验（如有）并海关做出放行决定后，系统自动或由海关官员触发生成该报文。
- 关键规则与数据：该报文通常包含海关放行时间、放行指令代码、提单号（B/L Number）、集装箱号以及报关单号等核心信息。码头和堆场系统（TOS）通过接收此报文自动解锁提货限制。
- 实务注意事项：在无纸化通关环境下，码头通常不接受纸质放行条，物流企业必须确保系统成功接收并解析该报文，否则卡车无法进港提货。若遇到系统延迟未收到报文，需及时联系报关行或海关技术支持排查EDI传输故障。

## 中英对照

| 英文表达 | 中文翻译 |
| :--- | :--- |
| Customs Release Message | 海关放行报文 |
| Electronic Data Interchange (EDI) | 电子数据交换 |
| Customs Clearance | 清关 / 海关放行 |
| Customs Hold / Customs Stop | 海关查验暂扣 / 海关扣货 |
| Delivery Order (D/O) | 提货单 |

## 相关术语

- Customs Declaration（海关申报）
- Electronic Customs Clearance（电子报关）
- Bill of Lading (B/L)（提单）
- Delivery Order (D/O)（小提单 / 提货单）
- Port Terminal Operating System (TOS)（港口码头操作系统）

## 常见误区

- 误区一：认为拿到海关打印的纸质报关单就等于有了海关放行报文。实际上，纸质单证不等同于电子放行指令，码头系统以海关发送的官方电子报文为准。
- 误区二：认为海关放行报文等于货物可以直接装船或提走。虽然海关放行了，但如果未结清码头费、船公司费用或未拿到船公司的设备交接单（EIR），货物依然无法实际流转。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
