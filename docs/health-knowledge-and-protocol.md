# OPL Health Knowledge 与 OPL Health Protocol

Owner: `opl-health-platform`
Purpose: `medical_knowledge_and_protocol_requirements_ssot`
State: `active_planning`
Machine boundary: 本文定义医学知识与临床规则的产品需求、来源边界和人工确认边界，不证明知识库已构建或通过审查，也不拥有规则运行时、临床决策 authority 或质量 verdict。

OPL Health Platform 通过 **OPL Health Knowledge** 组织专业资料与证据来源，通过 **OPL Health Protocol** 组织可复用、可审批、可追踪的临床与科研规则。

## OPL Health Knowledge（医学知识）

Knowledge 层把临床指南、专家共识、教材、综述与高质量文献、医院制度与科室规范、科研项目资料以及专病术语表和指标定义整理成可引用、可更新、可审查的医学知识包。

### 知识包记录与使用场景

每个医学知识包应记录：名称和适用科室、来源和引用方式、版本和更新时间、适用范围、维护负责人、审查记录。

| 场景 | 用法 |
| --- | --- |
| 专病智能体 | 提供疾病背景、诊疗路径、指标定义和输出依据 |
| 科研任务 | 提供文献证据、研究方案、变量口径和报告素材 |
| 质控与管理 | 提供制度、指标、流程和审查标准 |

### 来源绑定与 Framework 消费边界

Health 的知识需求复用 Framework 的[知识来源与记忆政策](https://github.com/gaofeng21cn/one-person-lab/blob/main/docs/policies/knowledge-source-and-memory-policy.md)和[知识来源接口](https://github.com/gaofeng21cn/one-person-lab/blob/main/docs/specs/knowledge-sources.md)。Framework 持有来源绑定、范围与版本校验、冻结上下文、消费回执及条件写回；Health 与医院指定负责人持有医学内容、审查和适用性判断。

| 资料类型 | 正文与维护责任 | Health 的消费方式 |
| --- | --- | --- |
| 产品方法与通用医学材料 | 对应能力包及医学内容负责人 | 引用包内知识 catalog 和已审阅版本 |
| 个人、团队、主题或项目知识 | 用户或机构批准的原库与维护者 | 通过获授权的来源登记与工作区绑定按需读取；已有 Obsidian 或 Markdown 目录可继续持有唯一可编辑正文 |
| 患者记录、医院数据库和原生业务资料 | 医院系统或其原生 provider | 由 [Tools 与 Deployment](health-tools-and-deployment.md) 取得获准的业务对象与来源引用；不因接入知识需求而迁入个人库 |

试点为每项知识需求写明用途、语义负责人、scope、必要性、有效期和写回负责人，再由获授权的控制面绑定实际来源。当前 Framework 的本地来源接口面向 Markdown；数据库与其他原生存储按各自公开接口消费，不能把文件挂载或一份摘要当作已具备相同知识授权与版本语义，缺少适配时在试点方案中记录所缺入口及 owner。

Agent 使用知识时保留本次接受版本与来源引用；必要来源失效或撤权时先处理缺口。正文修订通过原处编辑复核或提案、审阅、条件写回进入原源，临床知识的语义接受仍由医学负责人作出；消费回执和运行快照不是新的可编辑知识主库。

## OPL Health Protocol（临床规则）

Protocol 层把临床路径和诊疗流程、质控指标和管理口径、纳入/排除与分层规则、随访周期与异常提醒条件，以及科研筛选、数据核查和报告审查规则整理成结构化规则包。

### 规则包记录与规则类型

每个临床规则包应记录：规则名称、适用场景、规则依据、输入要求、输出格式、人工确认点、负责人和审查记录。

| 类型 | 说明 |
| --- | --- |
| 路径规则 | 组织诊疗、科研或质控流程 |
| 筛选规则 | 支持病例、文献、项目或数据筛选 |
| 分层规则 | 支持风险分层、优先级和任务分派 |
| 审查规则 | 检查引用、计算、格式、合规和交付质量 |

## 与共享底座的关系

Knowledge 与 Protocol 作为医疗智能体产品需求的一部分，不创建第二套知识凭证库、能力包注册表或运行账本；其通过 OPL Fabric 接入资源、OPL Workspace 消费能力以及 OPL Ledger 留存回执的跨层边界，统一遵循 [架构总览](architecture.md)。跨执行环境须明确来源访问、数据处理面和委派范围，不自动继承本机来源授权。
