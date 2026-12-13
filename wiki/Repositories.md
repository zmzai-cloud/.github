[生态首页](README.md) / 仓库索引

# 改一处功能，应该从哪个仓库开始？

WorkOS 已合并原 Agent 的代码和主线历史。下表按职责列出维护入口。历史仓库见[归档记录](Repositories.md#归档记录)。

## 产品和入口

| 仓库 | 主要职责 | 典型改动 |
| --- | --- | --- |
| [zmzai-cloud](https://github.com/zmzai-cloud/zmzai-cloud) | 品牌主站与产品导航 | 修改产品入口和工作区链接 |
| [zmzai-code](https://github.com/zmzai-cloud/zmzai-code) | macOS 编程工作台与[官网](https://github.com/zmzai-cloud/zmzai-code/tree/main/website) | 桌面端负责登录、项目、测试和更新。官网与下载页在 `website/` 中独立部署和回滚 |
| [zmzai-workos](https://github.com/zmzai-cloud/zmzai-workos) | 个人 AI 工作空间和任务执行服务 | 界面、笔记、待办和搜索见 [apps/web](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/web)，会话、审批和自动化见 [apps/agent](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/agent) |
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

## 合并记录

[原 Agent 仓库](https://github.com/zmzai-cloud/zmzai-agent) 的主线历史已合并到 [WorkOS](https://github.com/zmzai-cloud/zmzai-workos)。新增功能与修复统一提交到 WorkOS。两条未合并的引擎提案单独保留在 [架构设计](https://github.com/zmzai-cloud/zmzai-workos/tree/docs/dsh-single-runtime) 和 [执行引擎](https://github.com/zmzai-cloud/zmzai-workos/tree/feat/workos-dsh) 分支，均未随此次整合上线。

## 归档记录

| 原仓库 | 归档原因与维护入口 |
| --- | --- |
| [zmzai-code-site](https://github.com/zmzai-cloud/zmzai-code-site) | 保留迁移前的提交历史。官网改动请提交至 [zmzai-code/website](https://github.com/zmzai-cloud/zmzai-code/tree/main/website)，下载页和域名保持不变 |
| [zmzai-billing](https://github.com/zmzai-cloud/zmzai-billing) | 归档时公开仓库为空。模型用量与费用逻辑见 [Relay](https://github.com/zmzai-cloud/relay) |
| [zmzai-status](https://github.com/zmzai-cloud/zmzai-status) | 归档时公开仓库为空。排查服务可用性时请从对应服务入手 |

GitHub 归档仅表示该仓库已设为只读，不能据此判断线上服务状态。

[查看数据归属](Architecture.md) · [维护文档与提交问题](Contributing.md)
