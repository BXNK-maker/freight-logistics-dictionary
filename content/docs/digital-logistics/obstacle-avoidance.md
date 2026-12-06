---
title: "obstacle avoidance"
linkTitle: "避障"
date: 2026-12-06
type: docs
subcategory: "物流科技与数字化"
---

> 📖 分类：**物流数字化** / 物流科技与数字化　｜　obstacle avoidance = 避障

## 定义

避障是指移动机器人、自动导引车（AGV）、自主移动机器人（AMR）以及无人机等智能物流设备，在运行过程中通过传感器实时感知前方障碍物并自主调整轨迹、绕过障碍直至安全到达目的地的技术。该技术是现代智慧物流仓储和无人化运输的核心安全保障。

## 详细说明

- 使用场景：广泛应用于自动化立体仓库（AS/RS）中的堆垛机与穿梭车、厂内物料搬运的AGV/AMR、室外园区物流无人车以及最后一公里的无人配送。
- 关键规则或数字：现代物流机器人的避障系统通常分为三层防御：减速区（通常在距离障碍物1.5米至3米处触发）、急停区（通常在0.5米至1米以内触发）以及碰撞保护（机械防撞条作为最后底线）。感知响应时间通常要求在毫秒级以内。
- 实务注意事项：在复杂的货代与仓储现场，光线明暗变化、地面反光或透明物体（如塑料薄膜包裹的货物）可能会干扰激光雷达（LiDAR）或视觉传感器的判断。必须定期清洁传感器镜头，并对设备的避障算法与硬件进行安全测试，以防止设备碰撞货物或撞伤人员。

## 中英对照

| 中文表达 | 英文表达 |
| :--- | :--- |
| 避障 | Obstacle Avoidance |
| 激光雷达 | LiDAR (Light Detection and Ranging) |
| 自主移动机器人 | AMR (Autonomous Mobile Robot) |
| 自动导引车 | AGV (Automated Guided Vehicle) |

## 相关术语

- AGV (Automated Guided Vehicle)
- AMR (Autonomous Mobile Robot)
- LiDAR (Light Detection and Ranging)
- SLAM (Simultaneous Localization and Mapping)

## 常见误区

- 认为避障功能可以完全替代人工监管：实际上，智能设备的避障系统存在盲区和极端环境失效的可能，仓库现场仍需设置安全围栏和人员安全培训。
- 混淆避障与路径规划：避障是设备在局部遇到突发阻碍时的即时反应（Reactive Behavior），而路径规划是从起点到终点的全局路线计算（Global Path Planning），两者既有区别又需协同工作。

---

*本词条由 AI 生成初稿、经人工审核后发布，仅供学习参考，不构成法律或商务建议。*
