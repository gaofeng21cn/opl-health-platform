# OPL Health Platform 文档索引

Owner: `opl-health-platform`
Purpose: `docs_index`
State: `active_index`
Machine boundary: 本索引只导航人读产品规划。运行状态、发布状态、模型接入、资源调度、账单、证据存储和负责人回执仍归对应 OPL Cloud、OPL App、OPL Framework、领域仓及其真实实现面。

本索引按唯一主题导航。产品阶段与试点缺口见路线图，文档维护和退役规则只在根 [AGENTS.md](../AGENTS.md) 维护。

## 核心入口

- [路线图与当前差距](./roadmap.md)：唯一维护试点状态、剩余决策和进入实现的条件。
- [产品定位与目标运营模型](./product-positioning.md)：面向医院五类角色的产品定位、品牌矩阵、协作工作面与第一阶段目标链路。
- [架构总览](./architecture.md)：Health 医疗行业层与 OPL Cloud（Console BFF / gRPC / Serve / Gateway / Fabric / Ledger）、OPL App、OPL Framework 的边界、能力映射与试点待明确问题。

## 行业能力层

| 主题 | 权威文档 | 唯一职责 |
| --- | --- | --- |
| 医学知识与临床规则 | [Knowledge 与 Protocol](./health-knowledge-and-protocol.md) | 知识来源、版本、Framework 知识绑定、临床规则与人工确认边界 |
| 医疗工具与医院部署 | [Tools 与 Deployment](./health-tools-and-deployment.md) | Connect 授权、院内系统工具需求、实例选择边界与医院部署路径 |
| 医疗智能体、模板与审查 | [Agents、模板与 Review](./health-agents-and-review.md) | 智能体生命周期、专病模板结构、医学审查合规与人工责任边界 |

## 试点与场景

- [场景地图](./scenario-map.md)：对比 3 类代表场景，并摘要后置对照场景（质控、随访）的核心边界。
- [专病科研助手](./scenarios/specialty-research-assistant.md)：第一试点建议的详细输入、工作流、人工确认与交付规格。
