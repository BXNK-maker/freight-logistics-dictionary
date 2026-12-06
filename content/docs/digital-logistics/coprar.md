---
title: "COPRAR"
linkTitle: "EDIFACT装卸指令报文"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　COPRAR = EDIFACT装卸指令报文

## 定义

COPRAR 是联合国贸易数据和行政、商业、运输电子数据交换（EDIFACT）标准中的装卸指令报文，其英文全称为 Container Discharge and Loading Order Message。该报文主要用于航运公司、船代与码头营运人之间，以电子化方式传输集装箱的装船和卸船指令。

## 详细说明

- 使用场景：在班轮到达港口之前或期间，船公司或其代理向码头（CY/CT）发送 COPRAR 报文，明确指示哪些集装箱需要卸船，哪些集装箱需要装船及其具体贝位。
- 关键规则或数字：报文基于 UN/EDIFACT 标准格式，通过专用的 EDI 网络或 API 接口进行点对点传输，确保数据结构化且机器可读，从而大幅减少人工录入错误。
- 实务注意事项：发送方必须确保报文中的箱号（Container Number）、封铅号（Seal Number）、贝位信息（Bay Plan Position）及危险品等级（如有）绝对准确，任何微小差错都可能导致码头装卸混乱、压箱甚至船舶配载安全事故。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 装卸指令报文 | COPRAR (Container Discharge and Loading Order Message) |
| 装船指令 | Loading Order |
| 卸船指令 | Discharge Order |
| 贝位计划 | Bay Plan |
| 码头营运人 | Terminal Operator |

## 相关术语

- COPARN（集装箱预告报文）
- BAPLIE（贝位图报文）
- EDIFACT（电子数据交换标准）
- EDI（电子数据交换）

## 常见误区

- 认为 COPRAR 是货主发给货代的托运单：实际上它是船公司与码头之间关于船舶装卸作业的专业指令，与普通货主的订舱无关。
- 混淆 COPRAR 和 COPARN：COPRAR 侧重于码头实际的装卸作业指令，而 COPARN 侧重于集装箱进出闸口的预告和计划安排。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
