---
title: "EDI Standard"
linkTitle: "EDI标准"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　EDI Standard = EDI标准

## 定义

EDI标准（Electronic Data Interchange Standard）是指在计算机与计算机之间进行结构化商务数据自动交换时所必须遵循的统一格式与协议。在国际货运与外贸领域，它规范了买方、卖方、船公司、货代及海关之间电子单证的数据结构，使不同系统能够无缝识别和处理信息。


## 详细说明

- 使用场景：广泛应用于班轮订舱（Booking）、提单确认（Shipping Instructions）、海关舱单申报（Manifest）、进出口状态跟踪（Status Message）以及费用结算等环节。
- 关键规则或数字：国际上最常用的EDI标准包括联合国推荐的UN/EDIFACT（主要用于欧洲和亚洲）以及北美主导的ANSI X12。主流报文如EDIFACT的IFTMIN（订舱）和IFTSTA（状态）是现代智慧物流的基础。
- 实务注意事项：各家船公司或海外代理对接EDI时，往往会有特定的定制化要求（Mapping Guideline），微小的标点或字段错位都会导致报文解析失败，因此上线前必须经过严格的联调测试。


## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 电子数据交换标准 | EDI Standard |
| 报文类型 / 结构 | Message Type / Structure |
| 数据映射 | Data Mapping |
| 报文解析 | Message Parsing |


## 相关术语

- `UN/EDIFACT（联合国行政、商业和运输电子数据交换标准）`
- `ANSI X12（美国国家标准学会X12标准）`
- `API（应用程序接口）`
- `Manifest（舱单）`
- `Booking Confirmation（订舱确认）`


## 常见误区

- 误认为只要发了电子邮件或Excel表格就是使用了EDI：真正的EDI是系统与系统之间的点对点结构化数据自动传输，不需要人工干预解析。
- 认为所有船公司的EDI标准完全统一：实际上虽然底层协议一致，但各航运公司在具体字段的启用和必填项上常有差异，需要单独做数据适配。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
