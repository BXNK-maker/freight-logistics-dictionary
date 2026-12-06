---
title: "Single Sign-On"
linkTitle: "单点登录"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　Single Sign-On = 单点登录

## 定义

单点登录（英文全称：Single Sign-On，简称 SSO）是一种访问控制技术，允许用户使用单一的一组凭证（用户名和密码）在一次会话中安全地访问多个相互独立但相关的货运物流系统或平台。该技术有效避免了外贸和货代人员在操作不同业务系统时频繁登录的繁琐流程。

## 详细说明

- 使用场景：广泛应用于大型货代企业的内部综合业务系统（OMS）、仓储管理系统（WMS）、运输管理系统（TMS），以及外部对接的船公司订舱平台、海关单一窗口和跨境电商供应链协同系统。
- 关键规则与特性：用户在其中一个子系统完成身份验证后，无需在访问其他已授权系统时再次输入密码；系统底层采用集中式身份认证服务器，通过 Token（令牌）或 Cookie 传递用户的登录状态。
- 实务注意事项：由于 SSO 关联了多个核心业务系统，一旦账号被盗可能导致订舱、报关、财务等全链路数据泄露，因此必须强制开启多因素认证（MFA），并合理设置会话超时时间。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 单点登录 | Single Sign-On (SSO) |
| 身份验证 | Authentication |
| 访问控制 | Access Control |
| 多因素认证 | Multi-Factor Authentication (MFA) |

## 相关术语

- API (Application Programming Interface)
- TMS (Transportation Management System)
- WMS (Warehouse Management System)
- EDI (Electronic Data Interchange)

## 常见误区

- 误区一：认为单点登录就是“记住密码”功能。实际上，“记住密码”是将凭证保存在本地浏览器中，而 SSO 是一种基于服务器端的集中式身份验证架构。
- 误区二：认为只要部署了 SSO，所有系统就绝对安全。如果认证服务器遭到攻击或前端 Token 管理不善，反而会带来“一处失守、全线崩溃”的安全风险。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
