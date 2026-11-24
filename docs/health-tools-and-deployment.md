# OPL Health Tools 与 OPL Health Deployment

Owner: `opl-health-platform`
Purpose: `medical_tools_and_hospital_deployment_ssot`
State: `active_planning`
Machine boundary: 本文定义医疗工具、外部服务连接授权及医院部署规划的产品需求，不证明连接器、院内接口、环境或安全合规能力已经实现或通过验收。

OPL Health Platform 通过 **OPL Health Tools** 规范院内系统、文献与分析工具的授权接入，通过 **OPL Health Deployment** 规划适应医院安全、数据与算力边界的部署路径。

## OPL Health Tools（医疗工具）

Tools 层把 HIS/EMR/LIS/PACS 等院内系统、指南与文献库、结构化数据库与对象存储、统计/图表/报告工具以及科室内部接口组织成可授权、可审计的工具包。每个工具包应记录：工具名称、数据范围、权限要求、可执行动作、输入输出格式、调用记录要求、负责人和审批记录。

| 层级 | 示例 | 目标 |
| --- | --- | --- |
| 数据工具 | 数据库、文件、对象存储 | 提供受控数据访问 |
| 医学工具 | 指南库、文献库、术语库 | 提供专业资料来源 |
| 分析工具 | 统计、图表、报告生成 | 支持科研和质控交付 |
| 系统工具 | HIS、EMR、LIS、PACS | 对接院内业务系统 |

### Connect 授权与调用边界

医疗 Agent 和 App 的外部服务连接复用 Framework 的 [OPL Connect 连接授权接口](https://github.com/gaofeng21cn/one-person-lab/blob/main/docs/specs/connection-authorization.md)，字段和调用边界以[连接授权合同](https://github.com/gaofeng21cn/one-person-lab/blob/main/contracts/opl-framework/connection-authorization-contract.json)为准。

| 层 | 负责人 | Health 侧的设计要求 |
| --- | --- | --- |
| 凭证与原生数据 | provider 或原生系统 owner | 保留原有凭证存储、OAuth 续期、账号切换和业务数据权威；向消费者提供受控调用入口 |
| 连接、授权与调用 | Framework Connect | 引用 provider/account 连接，声明所需 capability，由可信 Host 绑定实际已安装消费者并按 grant 调用 |
| 医疗操作与审查 | 医院及领域 owner | 定义数据范围、可执行动作、医生确认和业务回读；连接 grant 不替代临床操作批准 |

所需连接、capability、风险、结果引用和缺失 provider 必须在试点方案中具体列明。Agent 与按需打开的 UI 使用同一领域入口，不各存一份账户、grant 或凭证；页面和模型上下文只接收脱敏连接及结果。每次调用按公共合同复核安装身份、grant、连接 revision 和 capability；结果未知时先由原 provider 查询，不自动重复写入。模型账号沿用 Gateway 公开入口，设备登录沿用设备 provider 的公开入口；现有 provider 不支持的院内接口仍是待适配需求，由原 owner 与首个医疗消费者共同验证。

## OPL Health Deployment（医院部署）

### 实例选择边界

OPL Health Platform 不另建部署系统，而是沿用 OPL Cloud 的可移植安装和实例边界：Cloud 发布通用产品，具体实例负责选择 Provider、配置工作空间域名和镜像，并完成部署、回滚与验收。可用 Provider 及前置条件以 [Cloud 安装说明](https://github.com/gaofeng21cn/one-person-lab-cloud/blob/main/docs/installation.md) 和实例的实际合同为准，本仓不另维护 Provider 白名单或部署默认值。医院须补充主机、存储、网络、密钥、隔离和运维要求；任何 Kubernetes、虚拟机、GPU 或高性能计算方案都须由对应 adapter 与实例验证后才能写成可用能力。

### 目标部署形态与接入对象

下表描述医疗产品希望覆盖的部署目标（不代表当前 OPL Cloud 已完成全部形态）：

| 模式 | 适用场景 | 特点 |
| --- | --- | --- |
| 院内私有化 | 数据敏感、内网要求强、医院具备基础设施 | 系统和数据主要留在院内 |
| 专有云 | 医院希望托管运行，同时要求专属资源和隔离策略 | 平衡运维效率和资源隔离 |
| 混合部署 | 模型、计算、存储或系统分布在不同环境 | 按任务和数据边界组合资源 |
| 科室试点 | 单科室、单专病、单科研团队先行 | 小范围验证价值和流程 |

部署接入对象包括：医院账号与组织结构、权限/审计/安全系统、HIS/EMR/LIS/PACS、文献/指南/科研数据库、院内对象存储/文件系统/数据库、受支持的 Linux Docker 主机或已适配的云端工作节点，以及经真实需求和 Fabric 适配验证后的虚拟机、GPU 或高性能计算资源。

### 医院工作入口与部署记录

医院管理者和信息化团队通过管理面配置组织、权限、资源、能力引用、智能体版本和审查策略；医生与研究者通过工作空间进入获批项目、处理审查反馈并接收交付物。

每个部署方案应记录：部署范围、数据边界、系统接入清单、计算和存储资源、模型和工具策略、账号/权限/审计要求、试点场景与验收标准，以及医院负责人、科室负责人、数据责任人、人工审查人、退出条件和不进入本轮的系统范围。

## 与共享底座的关系

Tools 与 Deployment 只把通用能力映射为医院接入与部署需求，不复制底层连接器、权限调度或部署实现。资源挂载和账户权限不替代知识读取权、Connect grant 或医疗批准，跨环境执行路径须由对应 owner 定义委派边界；OPL Cloud、App 与 Framework 的总边界见 [架构总览](architecture.md)。
