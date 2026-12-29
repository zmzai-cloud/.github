[生态首页](README.md) / 仓库索引

# 改一处功能，应该从哪个仓库开始？

先按职责找代码。共享包见[共享组件与组织文档](#共享组件与组织文档)，旧版 WorkOS 和原 Agent 见[合并记录](#合并记录)，只读仓库见[归档记录](#归档记录)。

## 产品和入口

| 仓库 | 主要职责 | 典型改动 |
| --- | --- | --- |
| [zmzai-cloud](https://github.com/zmzai-cloud/zmzai-cloud) | 品牌主站、双语产品目录与工作区入口 | 修改产品入口、国际化文案和工作区链接 |
| [zheye](https://github.com/zmzai-cloud/zheye) | 折页 Zheye · 本地优先开源知识库 | 本地 Markdown 笔记、双向链接、原文引用核对和桌面打包 |
| [zmzai-code](https://github.com/zmzai-cloud/zmzai-code) | 桌面编程工作台与[官网](https://github.com/zmzai-cloud/zmzai-code/tree/main/website) | 桌面端负责登录、项目、测试和更新。官网与下载页在 `website/` 中独立部署和回滚 |
| [memory](https://github.com/zmzai-cloud/memory) | 可自托管的开源 Agent 长期记忆工作台 | 核对记忆来源、检索范围和访问权限。先区分[自托管实例与 ZMZAI 托管服务](Platform.md#memory) |

## 平台服务

| 仓库 | 主要职责 | 典型改动 |
| --- | --- | --- |
| [zmzai-auth](https://github.com/zmzai-cloud/zmzai-auth) | 统一登录与会话处理 | 修复登录回跳、退出和跨站身份 |
| [relay](https://github.com/zmzai-cloud/relay) | 模型网关、路由和计费 | 管理模型访问、调用用量与渠道 |
| [zmzai-sandbox](https://github.com/zmzai-cloud/zmzai-sandbox) | 受限代码执行 | 维护隔离环境、执行输出和运行状态 |

## Ulanxx 生态

[Arena 回测](https://github.com/Ulanxx/zmzai-arena/tree/main/apps/web)和 [Data 行情](https://github.com/Ulanxx/zmzai-arena/tree/main/apps/data)在同一仓库维护，分别部署。排查输入和成交结果见[回测复现](Research.md)。[Muzhi](https://github.com/Ulanxx/muzhi) 负责课程与会员权益。

## 共享组件与组织文档

[zmzai-packages](https://github.com/zmzai-cloud/zmzai-packages) 集中维护三个共享包。每个包保留自己的包名、版本和发布节奏。按需选用，出海产品的身份、数据与权益仍按[独立架构原则](overseas/Product-Independence.md)管理。

| 维护路径 | 主要职责 | 修改时同时检查 |
| --- | --- | --- |
| [packages/db](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/db) | 现有应用的用户、账号与会话数据模型 | 新旧读写方是否兼容 |
| [packages/contracts](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/contracts) | 计量、追踪事件与字段约定 | 发送方和接收方能否处理同一份数据 |
| [packages/theme](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/theme) | 可选的品牌资源与组件 | 引用版本、可访问性和产品自身的交互设计 |
| [.github](https://github.com/zmzai-cloud/.github) | 组织简介与这套 Wiki | 首页、章节导航和仓库链接 |

## 合并记录

- **2026-12-14 · 共享包**　DB、Contracts、Theme 的提交历史已并入 [zmzai-packages](https://github.com/zmzai-cloud/zmzai-packages)，三个旧仓库均为只读归档。
- **2026-12-13 · WorkOS 与 Agent**　[原 Agent 仓库](https://github.com/zmzai-cloud/zmzai-agent)的主线历史已并入 [WorkOS](https://github.com/zmzai-cloud/zmzai-workos)。旧版 WorkOS 已撤出主站，仅保留[历史维护与会话回放](WorkOS.md)。前端见 [apps/web](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/web)，执行服务见 [apps/agent](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/agent)。[两条引擎提案分支](Proposals.md)未随此次整合上线。

## 归档记录

| 原仓库 | 归档原因与维护入口 |
| --- | --- |
| `zmzai-db`、`zmzai-contracts`、`zmzai-theme` | 统一在 [zmzai-packages 对应子目录](#共享组件与组织文档)维护 |
| `zmzai-agent`、`zmzai-framework` | 旧 Agent 与运行框架仅供历史追溯。旧版执行服务见 [WorkOS 合并记录](#合并记录) |
| `zmzai-data` | 历史已并入 Arena，行情服务在 [apps/data](https://github.com/Ulanxx/zmzai-arena/tree/main/apps/data) 维护 |
| [zmzai-code-site](https://github.com/zmzai-cloud/zmzai-code-site) | 保留迁移前的提交历史。官网改动请提交至 [zmzai-code/website](https://github.com/zmzai-cloud/zmzai-code/tree/main/website) |
| [zmzai-billing](https://github.com/zmzai-cloud/zmzai-billing) | 归档时公开仓库为空。模型用量与费用逻辑见 [Relay](https://github.com/zmzai-cloud/relay) |
| [zmzai-status](https://github.com/zmzai-cloud/zmzai-status) | 归档时公开仓库为空。排查服务可用性时请从对应服务入手 |

GitHub 归档仅表示该仓库已设为只读，不能据此判断线上服务状态。

[查看数据归属](Architecture.md) · [维护文档与提交问题](Contributing.md)
