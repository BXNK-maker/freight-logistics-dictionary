---
title: "COPARN"
linkTitle: "EDIFACT集装箱通告报文"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　COPARN = EDIFACT集装箱通告报文

## 定义

COPARN 是 Container Announcement Message（集装箱通告报文）的缩写，是联合国标准 EDIFACT 报文的一种，主要用于货运代理人或发货人向集装箱码头、堆场或承运人预先通告集装箱进场或出场的详细信息。该报文通过电子数据交换（EDI）技术实现系统间的自动化对接，省去了纸质交接单据的繁琐流程。

## 详细说明

- 使用场景：通常由货代或车队在重箱进场（Gate-in）或空箱提领（Gate-out）前发送给码头或堆场，以便码头提前做好装卸和堆存计划。
- 关键规则与数字：基于 UN/EDIFACT 标准传输，报文结构严格遵循国际电商与运输联合会制定的语法规则，通常包含订舱号、箱号、铅封号、危险品等级（如有）、集装箱尺寸类型及预计进出场时间等核心字段。
- 实务注意事项：发送 COPARN 的数据必须与实际进场集装箱的信息完全一致，尤其是箱号和铅封号，否则会导致码头闸口系统报错而无法顺利进闸。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 集装箱通告报文 | Container Announcement Message (COPARN) |
| 电子数据交换 | Electronic Data Interchange (EDI) |
| 订舱号 | Booking Number |
| 箱号 | Container Number |
| 进场通知 | Gate-in Notice |

## 相关术语

- COPRIN（集装箱进出场确认报文）
- COREOR（集装箱释放指令）
- BAPLIE（舱位计划报文）
- EDIFACT（电子数据交换用于行政、商业和运输）
- EDI（电子数据交换）

## 常见误区

- 认为 COPARN 就是提单：COPARN 只是物流环节中的操作性通告报文，与物权凭证的提单（Bill of Lading）没有任何关系。
- 以为发送了 COPARN 就等于完成了报关：COPARN 属于码头操作层面的数据预报，不能替代海关的舱单申报或报关单放行指令。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
