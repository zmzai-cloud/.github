[生态首页](README.md) / 仓库索引

# 改一处功能，应该从哪个仓库开始？

截至 2026-12-12，组织有 **18 个公开仓库**。下表按维护职责编排。16 个有可读的仓库内容，其中包括组织主页和本文档。另 2 个只有公开说明。

## 产品和入口

| 仓库 | 主要职责 | 典型改动 |
| --- | --- | --- |
| [zmzai-cloud](https://github.com/zmzai-cloud/zmzai-cloud) | 品牌主站与产品导航 | 修改产品入口和工作区链接 |
| [zmzai-code](https://github.com/zmzai-cloud/zmzai-code) | macOS 编程工作台 | 处理本机项目、登录、桌面更新和测试输出 |
| [zmzai-code-site](https://github.com/zmzai-cloud/zmzai-code-site) | Code 官网与使用指南 | 核对安装包版本、下载链接和校验值 |
| [zmzai-workos](https://github.com/zmzai-cloud/zmzai-workos) | 个人工作空间 | 查看上下文、搜索、笔记、待办和来源关系 |
| [zmzai-agent](https://github.com/zmzai-cloud/zmzai-agent) | 云端会话、任务与工具编排 | 排查运行状态、审批、记忆、Quill 与自动化 |
| [muzhi](https://github.com/zmzai-cloud/muzhi) | 知识产品、注册和会员运营 | 维护课程内容、订单与权益 |
| [zmzai-arena](https://github.com/zmzai-cloud/zmzai-arena) | 投研策略实验 | 维护仿真、回测和排行 |

## 平台服务

| 仓库 | 主要职责 | 典型改动 |
| --- | --- | --- |
| [zmzai-auth](https://github.com/zmzai-cloud/zmzai-auth) | 统一登录与会话处理 | 修复登录回跳、退出和跨站身份 |
| [relay](https://github.com/zmzai-cloud/relay) | 模型网关、路由和计费 | 管理模型访问、调用用量与渠道 |
| [zmzai-sandbox](https://github.com/zmzai-cloud/zmzai-sandbox) | 受限代码执行 | 维护隔离环境、执行输出和运行状态 |
| [zmzai-data](https://github.com/zmzai-cloud/zmzai-data) | 行情数据服务 | 处理日线、报价、缓存和数据源差异 |

## 共享组件与组织文档

| 仓库 | 主要职责 | 修改时同时检查 |
| --- | --- | --- |
| [zmzai-framework](https://github.com/zmzai-cloud/zmzai-framework) | 当前公开的 Agent 运行框架 | 调用方采用的版本、会话、权限与事件行为 |
| [zmzai-db](https://github.com/zmzai-cloud/zmzai-db) | 用户、账号与会话数据模型 | 新旧读写方是否兼容 |
| [zmzai-contracts](https://github.com/zmzai-cloud/zmzai-contracts) | 计量、追踪事件与字段约定 | 事件发送方和接收方能否处理同一份数据 |
| [zmzai-theme](https://github.com/zmzai-cloud/zmzai-theme) | 视觉规范与组件 | 业务应用的实际引用版本和页面表现 |
| [.github](https://github.com/zmzai-cloud/.github) | 组织简介与这套 Wiki | 首页、章节导航和仓库链接 |

## 只有仓库说明的条目

[zmzai-billing](https://github.com/zmzai-cloud/zmzai-billing) 描述计量和权益服务，[zmzai-status](https://github.com/zmzai-cloud/zmzai-status) 描述健康探测和状态展示。核对时两者的公开仓库均为空。这里仅记录公开范围，不能据此判断部署状态。当前可读的模型用量和费用实现见 [Relay](https://github.com/zmzai-cloud/relay)。

[查看数据归属](Architecture.md) · [维护文档与提交问题](Contributing.md)
