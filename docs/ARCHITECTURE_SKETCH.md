# FFDE-Exchange 系统架构草图（v0.1）

与 [FUNCTIONAL_DESIGN.md](./FUNCTIONAL_DESIGN.md) 配套，描述 MVP 阶段推荐的服务划分与数据流，供研发立项参考。

## 1. 逻辑架构

```mermaid
flowchart TB
  subgraph clients [客户端]
    WEB[Web App]
    ADMIN[运营后台]
  end

  subgraph gateway [接入层]
    API[API Gateway / BFF]
  end

  subgraph services [应用服务]
    IAM[身份与权限]
    PROF[档案服务]
    DEM[需求服务]
    MAT[撮合服务]
    BID[投标服务]
    ENG[项目协作服务]
    PAY[支付适配器]
    MSG[消息服务]
    REP[评价与信用]
  end

  subgraph data [数据层]
    PG[(PostgreSQL)]
    REDIS[(Redis)]
    OSS[(对象存储)]
    ES[(Search 可选)]
  end

  subgraph external [外部系统]
    SIGN[电子签]
    PAYGW[支付渠道]
    GIT[Git Provider]
    SMS[短信/邮件]
  end

  WEB --> API
  ADMIN --> API
  API --> IAM & PROF & DEM & MAT & BID & ENG & PAY & MSG & REP
  IAM & PROF & DEM & MAT & BID & ENG & REP --> PG
  IAM & MAT --> REDIS
  ENG --> OSS
  MAT --> ES
  PAY --> PAYGW
  ENG --> SIGN
  ENG --> GIT
  IAM --> SMS
```

## 2. 服务边界说明

| 服务 | 职责 | 主要表/实体 |
|------|------|-------------|
| **IAM** | 注册登录、RBAC、企业域、审计 | users, orgs, roles, audit_logs |
| **Profile** | FDE/小队档案、技能矩阵、案例 | profiles, skills, cases, squads |
| **Demand** | 需求 CRUD、状态机、模板 | demands, demand_templates |
| **Matching** | 评分、推荐、订阅规则 | match_scores, subscriptions |
| **Bid** | 投标、对比、中标 | proposals, awards |
| **Engagement** | 项目、里程碑、任务、文件元数据 | projects, milestones, tasks, files |
| **Payment** | 托管单、放款事件（适配器模式） | escrows, payouts |
| **Message** | 站内信、项目频道 | channels, messages |
| **Reputation** | 评价、信用分、举报 | reviews, credits, reports |

MVP 可采用**模块化单体**（单仓库多 package），减少分布式事务；撮合与支付状态变更使用 Outbox 或本地事务即可。

## 3. 核心 API 分组（REST 示意）

```
/api/v1/auth/*
/api/v1/orgs/*
/api/v1/profiles/*
/api/v1/demands/*
/api/v1/matching/recommendations
/api/v1/proposals/*
/api/v1/projects/*
/api/v1/projects/:id/milestones
/api/v1/projects/:id/tasks
/api/v1/projects/:id/files
/api/v1/escrows/*
/api/v1/reviews/*
/api/v1/admin/*
```

## 4. 撮合服务伪代码

```python
def score(demand: Demand, profile: Profile) -> float:
    skill = weighted_jaccard(demand.required_skills, profile.skills)
    industry = 1.0 if demand.industry in profile.industries else 0.3
    avail = availability_overlap(demand.start_date, profile.calendar)
    budget = budget_fit(demand.budget_range, profile.rate_range)
    rep = normalize(profile.credit_score)
    compliance = compliance_checklist_pass_rate(demand, profile)
    risk = profile.risk_flags_penalty()
    return (
        0.35 * skill + 0.15 * industry + 0.15 * avail
        + 0.10 * budget + 0.15 * rep + 0.10 * compliance - risk
    )
```

## 5. 部署与环境

| 环境 | 用途 |
|------|------|
| dev | 本地 / 预览 |
| staging | 集成测试、支付沙箱 |
| prod | 生产，独立 DB 与 OSS bucket |

建议容器化（Docker）+ 单区域 K8s 或 PaaS（如 Railway/Fly/阿里云 ACK 视合规选型）。

## 6. 安全要点

- 项目文件预签名 URL，短 TTL
- 企业间数据严格 `org_id` 行级隔离
- 管理端操作 MFA + 操作日志不可篡改（append-only 表或 WORM 存储）

---

*升版时请与功能设计文档版本号对齐。*
