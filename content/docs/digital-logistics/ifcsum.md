---
title: "IFCSUM"
linkTitle: "EDIFACT货运汇总报文"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　IFCSUM = EDIFACT货运汇总报文

## 定义

IFCSUM 是国际货运与物流领域中一个重要的电子数据交换标准，其英文全称为 Forwarding and Consolidation Summary Message（EDIFACT货运汇总报文）。它是由联合国电子商务和贸易简化促进会（UN/CEFACT）制定的一种标准报文格式，主要用于在货运代理人、承运人、托运人及海关之间以电子化方式传输集运货物及运输订单的汇总信息。

## 详细说明

- 使用场景：广泛应用于海运拼箱、空运集货及多式联运中。当货代需要将多票散货合并为一整箱（FCL/LCL）并向船公司或监管部门发送舱单及拼箱明细时，通常会使用 IFCSUM 报文。
- 关键规则：该报文基于 EDIFACT（联合国行政、商业和运输电子数据交换）语法规则编写，包含报头、详细的货物描述、运输路线、集装箱信息及报尾，确保不同IT系统之间的数据无缝对接。
- 实务注意事项：发送 IFCSUM 前必须核对好拼箱货物的实际重量、体积及唛头，一旦报文传输的数据与现场实际装箱不符，极易导致目的港清关延误或海关罚款。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 货运汇总报文 | Forwarding and Consolidation Summary Message (IFCSUM) |
| 电子数据交换 | Electronic Data Interchange (EDI) |
| 拼箱货物 | Less than Container Load (LCL) |
| 运输订单 | Transport Order |

## 相关术语

- EDIFACT（联合国行政、商业和运输电子数据交换标准）
- BAPLIE（舱位配载图报文）
- CUSCAR（海关舱单报文）
- IFTMIN（货运指令报文）

## 常见误区

- 误区一：认为 IFCSUM 是某种具体的商业发票或装箱单。实际上它是一种后台系统之间对接的结构化电子数据报文，人工很难直接阅读原始文本。
- 误区二：混淆 IFCSUM 与 CUSCAR。IFCSUM 侧重于货代与承运人之间的集运业务汇总，而 CUSCAR 专门用于向海关申报舱单数据。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
