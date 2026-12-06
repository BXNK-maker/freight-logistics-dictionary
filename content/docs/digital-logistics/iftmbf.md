---
title: "IFTMBF"
linkTitle: "EDIFACT确认预订报文"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　IFTMBF = EDIFACT确认预订报文

## 定义

IFTMBF 是国际货运与物流领域中 EDIFACT 标准下的“确认预订报文”（Instruction to Book / Booking Confirmation Message）的英文缩写。该报文通常由船公司或承运人发送给货运代理或托运人，用于正式确认先前提交的舱位预订请求已被接受。

## 详细说明

- 使用场景：当货代通过 EDI 系统向船公司发送订舱请求（IFTMIN）后，船公司系统审核通过会自动化回传 IFTMBF，标志着舱位正式锁定。
- 关键规则或数字：该报文严格遵循联合国 EDIFACT 电子数据交换标准，版本通常采用 D.96B 或更新的目录。报文中必须包含唯一的订舱号（Booking Number）、航次、Vessel/Voyage 信息以及截关时间（SI Cut-off / CY Cut-off）等核心航运数据。
- 实务注意事项：收到 IFTMBF 后，操作人员必须仔细核对其中的箱型箱量、运费条款及重要时间节点是否与客户原始委托一致，若有出入需及时与船公司沟通调整，切勿盲目放行后续的装箱作业。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 确认预订报文 | Booking Confirmation Message (IFTMBF) |
| 预订请求报文 | Booking Instruction Message (IFTMIN) |
| 订舱号 | Booking Number |
| 截关日 | Closing Date / Cut-off Time |

## 相关术语

- `IFTMIN（EDIFACT预订请求报文）`
- `IFTSTA（EDIFACT货物状态报文）`
- `EDIFACT（联合国行政、商业和运输电子数据交换）`
- `SI Cut-off（截补料时间）`

## 常见误区

- 误认为 IFTMBF 是货代发给船公司的订舱指令，实际上该报文的主要流向是承运人发给货代作为确认回执。
- 收到 IFTMBF 就等同于货物已经上船，忽略了这只是舱位预订确认，后续仍需完成报关、提单确认等关键流程。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
