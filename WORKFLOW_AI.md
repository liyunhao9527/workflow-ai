# WorkFlow AI

> 企业级 AI 项目协作平台
> 技术栈：React + NestJS + PostgreSQL + AI + Monorepo

---

# 1. 项目介绍

WorkFlow AI 是一个面向企业团队的 AI 驱动协作平台。

目标：

打造一个类似：

- Jira（项目管理）
- Notion（知识库）
- 飞书（协作）
- ChatGPT Enterprise（企业 AI）

结合的全栈 SaaS 产品。

核心能力：

- 企业空间管理
- 项目管理
- 任务协作
- 文档管理
- 文件中心
- AI 知识库
- 数据分析
- 权限系统
- 实时通知

---

# 2. 技术架构

## Monorepo

项目结构：

```
workflow-ai

├── apps
│
│── web
│   └── Next.js 用户端
│
│── admin
│   └── React 管理后台
│
│── api
│   └── NestJS 后端服务
│
│── worker
│   └── 后台任务服务
│
│
├── packages
│
│── ui
│   └── 公共组件库
│
│── database
│   └── Prisma 数据层
│
│── types
│   └── 公共类型定义
│
│── config
│   └── 项目配置
│
│── eslint
│   └── 代码规范
│
└── docker
    └── 基础设施配置
```

---

# 3. 技术选型

## 前端

### Web

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- TanStack Query
- Zustand

负责：

- 用户端
- 项目管理
- AI交互
- 文档系统

---

### Admin

- React
- Vite
- Ant Design

负责：

- 用户管理
- 企业管理
- 系统配置
- 数据统计

---

# 后端

## API

NestJS

技术：

- NestJS
- TypeScript
- Prisma
- PostgreSQL
- Redis
- JWT
- WebSocket
- BullMQ

负责：

- 业务接口
- 权限控制
- AI服务
- 文件服务
- 实时通信

---

# 数据库

PostgreSQL

ORM:

Prisma

主要表：

```
User

Organization

Member

Role

Permission

Project

Task

Document

File

Message

AuditLog
```

---

# 基础设施

## Redis

用途：

- 缓存
- Session
- 消息队列
- 限流

---

## MinIO

用途：

对象存储：

- 图片
- PDF
- Word
- 附件

---

## Docker

部署：

```
Nginx

↓

Frontend

↓

Nest API

↓

PostgreSQL

↓

Redis

↓

MinIO
```

---

# 4. 核心功能模块

# 4.1 用户中心

功能：

- 注册
- 登录
- Token刷新
- 用户资料
- Avatar

认证：

JWT + Refresh Token

---

# 4.2 企业空间

支持多租户。

结构：

```
User

↓

Organization

↓

Members

↓

Roles

↓

Permissions
```

功能：

- 创建企业
- 邀请成员
- 成员管理
- 角色管理

---

# 4.3 RBAC权限系统

角色：

```
Owner

Admin

Member

Guest
```

权限：

例如：

```
project:create

project:update

task:delete

file:download
```

---

# 4.4 项目管理

类似 Jira。

功能：

- 创建项目
- 项目成员
- 任务管理
- Kanban 看板
- 标签
- 优先级
- 截止时间

任务：

```
Task

title

description

status

priority

assignee

deadline
```

---

# 4.5 AI任务助手

能力：

用户：

```
创建一个用户登录功能
```

AI生成：

```
任务：

实现用户登录


包含：

1. 页面开发

2. API接口

3. Token处理

4. 测试
```

技术：

- LLM API
- Function Calling
- Agent

---

# 4.6 AI知识库

企业文件：

```
PDF

Word

Markdown

产品文档
```

流程：

```
文件

↓

解析

↓

文本切片

↓

Embedding

↓

向量数据库

↓

AI回答
```

技术：

- RAG
- pgvector
- Vector Database

---

# 4.7 文档系统

类似 Notion。

功能：

- Markdown编辑
- 在线编辑
- 自动保存
- 历史版本

高级：

- 多人协作编辑
- 实时同步

---

# 4.8 文件中心

功能：

- 上传
- 下载
- 删除
- 预览
- 权限控制

支持：

- 图片
- PDF
- Word
- Excel

---

# 4.9 实时通知

技术：

WebSocket

场景：

- 评论通知
- @用户
- 任务变更
- 系统消息

---

# 4.10 操作日志

记录：

```
用户

操作

时间

对象
```

例如：

```
Leo 修改任务状态

Todo -> Done
```

---

# 4.11 数据分析

Dashboard：

统计：

- 用户数量
- 项目数量
- 任务完成率
- AI调用次数

技术：

- ECharts

---

# 4.12 埋点系统

类似友盟。

前端：

```
track(
 "create_task"
)
```

记录：

```
事件

用户

时间

页面
```

用途：

分析用户行为。

---

# 4.13 Admin后台

功能：

用户：

- 查询
- 禁用

企业：

- 查看
- 管理

AI：

- Token统计
- 调用次数

---

# 5. 开发阶段

# Phase 1 基础版本

目标：

完成 SaaS 基础架构。

功能：

- Monorepo搭建
- 登录注册
- 用户系统
- 企业空间
- RBAC
- 项目管理

---

# Phase 2 企业能力

增加：

- 文件系统
- 文档系统
- WebSocket
- 消息通知
- 操作日志

---

# Phase 3 AI能力

增加：

- AI助手
- AI任务生成
- 企业知识库
- RAG

---

# Phase 4 生产级能力

增加：

- Docker部署
- CI/CD
- 监控
- 日志
- 性能优化

---

# 6. 目标能力覆盖

完成该项目后掌握：

## React

- 状态管理
- 组件设计
- 工程化
- 权限路由
- 大型应用架构

## NestJS

- Module设计
- Controller
- Service
- Middleware
- Guard
- WebSocket
- Queue

## 数据库

- 表设计
- 事务
- 索引
- 查询优化

## 企业能力

- SaaS多租户
- RBAC
- 文件系统
- 审计日志

## AI应用

- LLM调用
- RAG
- Agent
- 向量检索

---

# 项目目标

打造一个真实企业级全栈项目。

不仅用于学习：

React + NestJS

同时作为：

- 技术作品
- 面试项目
- 全栈能力展示项目
- AI应用实践项目

```

```
