# 产品定位与目标运营模型

Owner: `opl-health-platform`
Purpose: `product_positioning_and_operating_model`
State: `active_planning`
Machine boundary: 本文定义 OPL Health Platform 的用户、品牌边界、目标角色与协作方式，不证明任何功能、医院组织、权限、运行、医疗质量或商业交付已经就绪。

OPL Health Platform 是面向医院的医疗元智能体平台，也是 OPL Health 医疗产品线的主平台。它为医院提供一套可治理的医疗智能体体系：把医学知识、临床规则、院内工具和专病流程组织成可部署、可审查、可交付的系统，并让医院内五类角色在同一能力体系下协作。

> **对外一句话**：OPL Health Platform 是面向医院的医疗元智能体平台，帮助医院把医学知识、临床规则、专病流程、院内工具和 AI 能力组织成可部署、可审查、可交付的医疗智能体系统。

## 面向对象与角色分工

| 角色 | 在平台中做什么 | 核心关注点 | 平台价值 |
| --- | --- | --- | --- |
| 医院管理者 | 建设院级医疗 AI 能力、查看用量和风险 | 安全、私有化、审计、成本、责任边界 | 建设院级医疗 AI 能力底座 |
| 科室负责人 | 沉淀专病流程、科研流程和质控要求 | 专科价值、复用能力、审查质量 | 把科室经验沉淀成可复用智能体 |
| 医生和研究者 | 在工作空间中完成文献、病历、科研、质控、随访和报告任务 | 专业准确性、效率、可交付物 | 在受控工作空间中完成专业任务 |
| 信息化团队 | 接入院内系统、配置权限、部署资源和审计策略 | 数据边界、系统稳定性、权限、运维 | 统一接入和管理医疗 AI 应用 |
| AI 团队 | 设计、测试、发布和迭代医疗智能体 | 生命周期、测试、版本、运行反馈 | 用统一生命周期管理医疗智能体 |

## 品牌矩阵

| 层级 | 名称 | 说明 |
| --- | --- | --- |
| 医疗品牌线 | OPL Health | 面向医疗机构的 OPL 产品族 |
| 主平台 | OPL Health Platform | 面向医院的医疗元智能体平台 |
| 构建工具 | OPL Health Studio | 医疗智能体、知识包、规则包和专病流程的构建入口 |
| 接入能力 | OPL Health Connect | 院内系统、数据库、文献源和工具接入 |
| 应用集合 | OPL Health Apps | 面向具体科室和场景的智能体应用 |
| 通用底座 | OPL Cloud | 工作空间、控制台、资源、能力交付、计量和证据能力 |

第一阶段先把 OPL Health Platform 作为主平台落清楚。Studio、Connect 和 Apps 作为规划中的产品面保留命名，随着真实场景逐步产品化。

### 能力品牌

| 能力 | 定位 | 权威文档 |
| --- | --- | --- |
| OPL Health Knowledge | 医学知识包和专业资料来源 | [Knowledge 与 Protocol](health-knowledge-and-protocol.md) |
| OPL Health Protocol | 临床规则、路径、指标和审查规则 | [Knowledge 与 Protocol](health-knowledge-and-protocol.md) |
| OPL Health Tools | 院内系统、数据源、文献源和专业工具 | [Tools 与 Deployment](health-tools-and-deployment.md) |
| OPL Health Agents | 可治理、可部署、可复查的医疗智能体与专病模板 | [Agents、模板与 Review](health-agents-and-review.md) |
| OPL Health Review | 医学审查、证据记录和交付质量控制 | [Agents、模板与 Review](health-agents-and-review.md) |
| OPL Health Deployment | 医院私有化、专有云、混合部署和试点路径 | [Tools 与 Deployment](health-tools-and-deployment.md) |

## 目标运营方式与工作面

```text
医院场景定义
-> 医学知识与临床规则沉淀
-> 医疗工具与数据接入
-> 医疗智能体设计与测试
-> 管理端审批
-> 工作空间启用
-> 医生或研究者使用
-> 审查和交付记录
-> 版本改进
```

- **医生与研究者工作面（Workspace）**：打开项目或专病任务，选择已批准的医疗智能体，提供资料或任务目标，查看进度、产物与审查反馈，并接收报告、表格、图表或质控结果。
- **管理者与信息化团队工作面（Console）**：管理组织、用户、科室和权限；审批知识包、规则包、工具包和智能体版本；配置工作空间、资源、连接器和审查策略；查看用量、审计、风险和交付记录。账户和工作空间管理通过 OPL Cloud 公开产品接口消费，医院多角色治理与医疗审批须由试点定义并验证，不能视为现成能力。
- **AI 团队构建工作面**：把场景需求转成医疗智能体蓝图，绑定 Knowledge、Protocol、Tools 与审查要求，设计测试与失败案例，提交管理端审批并根据运行反馈持续改进。

## 第一阶段最小闭环目标

第一阶段先跑通一个科室或专病科研场景，验证后再扩展更多专病、工具与医院级管理能力：

```text
一个明确场景
-> 一个知识包 -> 一个规则包 -> 一个工具包 -> 一个医疗智能体
-> 一个工作空间任务 -> 一份审查记录 -> 一个可交付结果
```
