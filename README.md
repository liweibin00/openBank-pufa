# 开放银行平台 (Open Banking Platform)

## 项目概述

本项目是基于 **PSD2 / 开放银行标准** 构建的金融开放平台，提供安全、合规、可扩展的 API 服务，使第三方金融服务商（TPP）能够在用户授权下访问银行账户数据、发起支付指令并获取金融产品信息。

## 技术栈

| 层级 | 技术选型 |
|------|---------|
| 后端框架 | Spring Boot 3.x + Spring Security 6 |
| 认证授权 | OAuth 2.0 + OpenID Connect + FAPI |
| 数据库 | MySQL 8.0 + Redis 7.0 |
| API 文档 | OpenAPI 3.0 (Swagger) |
| 消息队列 | Kafka |
| 容器化 | Docker + Kubernetes |
| 前端 | React 18 + TypeScript + Ant Design |
| 监控 | Prometheus + Grafana |

## 目录结构

```
open-banking/
├── docs/
│   ├── product/          # 产品经理文档
│   │   ├── PRD.md        # 产品需求文档
│   │   ├── user-story.md # 用户故事
│   │   └── wireframe.md  # 原型说明
│   ├── pm/               # 项目管理文档
│   │   ├── project-plan.md    # 项目计划
│   │   ├── risk-register.md   # 风险管理
│   │   └── sprint-backlog.md  # Sprint Backlog
│   └── architecture/     # 架构设计文档
├── backend/              # Spring Boot 后端
├── frontend/             # React 前端
└── deploy/               # 部署配置
```

## 快速启动

```bash
# 后端启动
cd backend
mvn spring-boot:run

# 前端启动
cd frontend
npm install && npm start
```

## API 接口概览

- **账户信息服务 (AIS)** - `/api/v1/accounts`
- **支付发起服务 (PIS)** - `/api/v1/payments`
- **资金确认服务 (CBPII)** - `/api/v1/funds`
- **OAuth 授权** - `/oauth/authorize`, `/oauth/token`

## 合规标准

- 中国人民银行《商业银行应用程序接口安全管理规范》
- ISO 20022 金融消息标准
- FAPI (Financial-grade API) 安全规范
- OpenID Connect Core 1.0

---
*版本: v1.0.0 | 更新时间: 2026-05-31*
