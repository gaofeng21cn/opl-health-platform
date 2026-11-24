# 架构总览与 Cloud 能力使用边界

Owner: `opl-health-platform`
Purpose: `health_industry_architecture_and_cloud_boundary`
State: `active_planning`
Machine boundary: 本文只定义 Health 医疗行业层的人读架构边界及对 OPL Cloud、App、Framework 的产品消费需求，不负责声明其机器合同、运行、部署、账单、调度或发布状态。

OPL Health Platform 采用“医疗行业层 + OPL Cloud 通用底座”的分层结构，不再另选或自建第二套通用云平台。

```text
医院用户与管理团队
        │
        ▼
OPL Health Platform（医疗行业层）
├─ 医学知识与临床规则（Knowledge / Protocol）
├─ 医疗工具与医院部署（Tools / Deployment）
└─ 医疗智能体、专病模板与审查（Agents / Templates / Review）
        │
        ▼ 仅通过公开产品与契约接口消费
OPL Cloud（通用底座，one-person-lab-cloud 单根 Go 模块）
├─ Console UI / Console BFF（/api/v2/* 账户、策略、MCP 与工作空间入口）
├─ OPL Workspace & OPL Serve（在线工作空间、能力包交付与运行入口）
├─ OPL Gateway（模型接入、密钥、路由与用量）
├─ OPL Fabric（计算、存储、环境、连接器与资源调度）
└─ OPL Ledger（任务回执、对账证据与来源引用）
```

## Owner 分工边界

**OPL Health Platform 负责医疗行业能力。** 本仓记录医疗产品需求、能力包、审查策略、部署模型和 Cloud 能力引用关系，不接管通用运行时、工作空间执行、资源调度、模型网关、账单、证据存储或发布状态。只有真实试点形成稳定、重复的结构后，才考虑抽取机器可读合同。

**OPL Cloud 负责通用平台能力。** `gaofeng21cn/one-person-lab-cloud` 统一以单根 Go module（`module opl-cloud`）提供 gRPC owner 服务与 `packages/contracts/`（`proto/` 与 Go 合同）公开边界，具体源码拓扑与保留路径见 [Cloud 当前实现架构](https://github.com/gaofeng21cn/one-person-lab-cloud/blob/main/docs/implementation-architecture.md)。公开发布和实例运行状态以其发布负责人和 Instance 回执为准，本仓不保存跨仓可用性快照。

| 边界域 | OPL Cloud 公开能力 | OPL Health Platform 如何扩展 |
| --- | --- | --- |
| 账户与工作空间 | Console BFF 与对应 gRPC owner（含保留迁移中的 Control Plane 过渡入口，非永久第二写入者）提供账户、策略、配额与工作空间入口 | 定义医院、科室、项目、医疗审批与工作空间展示规则；不假设多角色医疗组织已开箱即用 |
| 能力交付与运行入口 | OPL Serve、Capability / Build / Runtime Control 提供可验证的能力版本与交付运行面 | 医疗智能体绑定 Knowledge / Protocol / Tools / Review 后交由原生载体与产品/运行 owner 提供入口 |
| 模型接入 | OPL Gateway 提供统一的模型接入、路由和用量抽象 | 定义医疗场景允许使用的模型、科室与任务额度归属及敏感任务策略 |
| 资源与连接环境 | OPL Fabric 管理计算、存储、环境、连接器和实际资源状态（以所选 Provider 合同为准） | 映射获准医学资料、医疗工具与院内资源；明确医院自持与 OPL 托管边界 |
| 回执与来源 | OPL Ledger 保存回执、对账证据和调用方提供的来源引用 | Health 与医院持有医学审查规则、审查结论和继续授权，Ledger 不替代医学决定 |
| 服务协作 | Cloud 持有通用服务边界、公开接口和数据 authority | 医疗层只通过公开接口消费，不直连 Fabric/Ledger 数据库，不跨服务写入或复制通用状态 |

**OPL Framework 和 OPL Meta Agent（OMA）负责智能体构建基础。** OMA 支持医疗智能体的语义设计、评估与改进；OPL Framework 持有通用 runtime、Package 发现、carrier 委托和 installed aggregation；研究流程、医学质量判断与产物权威归领域实现和医院负责人。医疗 Agent 与原生应用共同遵循 Framework 的 [Agent 原生应用标准](https://github.com/gaofeng21cn/one-person-lab/blob/main/docs/policies/agent-native-app-policy.md)：知识来源绑定复用 Framework，连接授权复用 Connect，原库、原生 provider 和医院继续持有正文、凭证与医疗决定；具体消费要求分别归 [Knowledge 与 Protocol](health-knowledge-and-protocol.md) 和 [Tools 与 Deployment](health-tools-and-deployment.md)。是否使用标准智能体载体或提供 UI 由任务需要决定。

## 第一试点的 Cloud 消费与待明确问题

推荐第一试点（[专病科研助手](scenarios/specialty-research-assistant.md)）按如下最小链路串联，先以真实场景压测平台设计，再进入具体合同和实现（质控与随访见[场景地图](scenario-map.md)）：

```text
医疗场景定义 -> Knowledge / Protocol / Tools 能力包 -> OMA 辅助设计医疗智能体包
-> 管理端审批 -> Workspace / Serve 启用 -> 任务运行 -> 医疗业务保存审查决定，Ledger 保存回执与来源引用
```

进入试点设计时，Health 侧须逐项明确并记录以下问题（对应版本与接口支持以其 owner 公开合同与运行结果核验）：

- **Workspace 展示与交互**：专病科研项目空间展示哪些信息；医生、研究者、审查人分别看到哪些入口；任务、资料、产物和审查反馈如何组织。
- **Console 治理与审批**：医院管理员、科室管理员、医生、研究者、审查专家与 AI 运维如何分工；能力包、智能体版本与 Workspace 权限如何审批；科室级试点的用量、额度与风险如何呈现。
- **Fabric 资源映射与跨环境委派**：第一试点需要哪些文献、资料库、统计与报告工具；哪些由医院持有、哪些由 OPL 托管；跨执行环境时如何明确来源访问、数据处理面和委派范围（Fabric 挂载和 Console 权限不替代知识来源 grant、Connect grant 或医疗批准）。
- **Ledger 与医学审查衔接**：哪些任务回执和来源引用进入 Ledger；医学审查记录由哪个医疗业务负责人或系统持有，如何引用 Ledger 回执而不把医学决定交给通用证据服务。
- **Gateway 用量归属**：模型用量如何归属到医院、科室、Workspace、智能体和任务，第一阶段需要哪些模型策略与预算控制。
