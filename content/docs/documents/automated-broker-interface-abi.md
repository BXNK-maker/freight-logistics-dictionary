---
title: "Automated Broker Interface (ABI)"
linkTitle: "自动报关行接口"
date: 2026-12-03
type: docs
subcategory: "单证与合规"
---

> 📖 分类：**单证** / 单证与合规　｜　Automated Broker Interface (ABI) = 自动报关行接口

## 定义
Automated Broker Interface（简称 ABI，中文通常译为“自动报关行接口”）是美国海关及边境保护局（CBP）开发的一套电子数据交换系统。该系统允许报关行、进口商、承运人及港口当局直接向海关传输进口货物的申报数据，实现海关通关流程的电子化和自动化。

## 详细说明
- 使用场景：广泛应用于美国进口货物的海关申报环节，特别是海关条目（Entry）数据的传输、关税计算与缴纳、以及货物放行状态的实时查询。
- 关键规则与运作：ABI 允许参与方在货物到达前通过系统提交电子数据，海关系统通常在几秒钟内就能返回放行或查验指令，极大地提高了清关效率。
- 实务注意事项：
  - 使用 ABI 传输数据要求报关行的软件必须通过 CBP 的认证和测试。
  - 数据传输必须准确无误，若商品编码（HTSUS）或申报价值错误，可能会触发系统自动扣货或稽查。
  - 该系统与 Automated Commercial Environment (ACE) 系统深度集成，是现代美国海关清关的核心技术支撑。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 自动报关行接口 | Automated Broker Interface (ABI) |
| 报关行 | Customs Broker |
| 电子数据交换 | Electronic Data Interchange (EDI) |
| 海关条目 | Customs Entry |
| 货物放行 | Cargo Release |

## 相关术语
- ACE (Automated Commercial Environment)
- HTSUS (Harmonized Tariff Schedule of the United States)
- ISF (Importer Security Filing)
- Customs Bond (海关担保/关税保证金)

## 常见误区
- 误区一：认为 ABI 是一个独立的商业清关软件。实际上，它只是 CBP 提供的一个通信接口标准，市面上各种商业报关软件都是通过接入这个接口来实现功能的。
- 误区二：认为通过 ABI 申报就等于货物已经完全放行。ABI 只能代表海关数据传输成功并完成初步审核，是否最终放行还需查看系统返回的具体状态代码（如 1C 放行指令）。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
