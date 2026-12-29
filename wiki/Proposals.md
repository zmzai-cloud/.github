[生态首页](README.md) / 架构提案

# 云端 Agent 单引擎提案

> **历史提案 · 2026-12-12**　[原 Agent PR #3](https://github.com/zmzai-cloud/zmzai-agent/pull/3) 只包含设计规格和架构图。此页保留当时的评审范围，两条提案分支未随 [WorkOS 合并](Repositories.md#合并记录)上线。旧版维护见[系统架构](Architecture.md)。

[WorkOS 设计分支](https://github.com/zmzai-cloud/zmzai-workos/tree/docs/dsh-single-runtime) · [WorkOS 执行引擎分支](https://github.com/zmzai-cloud/zmzai-workos/tree/feat/workos-dsh)

[阅读完整规格](https://github.com/zmzai-cloud/zmzai-agent/blob/90a0a37da9929464823541f4fb2edd1cf8aae869/docs/superpowers/specs/2026-12-12-dsh-single-runtime-design.md) · [放大目标架构图](https://github.com/zmzai-cloud/zmzai-agent/blob/90a0a37da9929464823541f4fb2edd1cf8aae869/docs/superpowers/specs/dsh-architecture.png)

## 要决定什么

提案提出时，云端 Agent 承担两类工作。一类是管理会话、历史、任务状态、工具权限和业务成果，另一类是驱动模型与工具反复执行。提案希望把第二类工作交给统一的执行引擎，让业务记录由产品持有。桌面和云端各自在自己的环境中运行，分别管理文件权限和会话。

影响范围包括 WorkOS、[任务会话](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/agent/app/api/quill/sessions/route.ts)、[任务 API](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/agent/app/api/v1/tasks/route.ts)、[自动化](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/agent/lib/automation-execution.ts)和[并行研究](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/agent/lib/wide-research.ts)。只验证一个聊天窗口不足以说明其他入口已经可以切换。

## 如何判断能否继续

| 阶段 | 需要看到的证据 |
| --- | --- |
| A　验证运行时 | 两个隔离会话可并发接收增量回复，取消其中一个不影响另一个。重开后能接续上下文，模型调用和用量可以核对 |
| B　独立保存产品记录 | 旧链接、历史搜索、审批和导出记录可逐项核对，中途恢复不会重复写入 |
| C　验证 WorkOS | 一次会议生成一篇笔记、两条待办。刷新、断线、重试后仍分别为一条和两条。审批期间的修改冲突可见 |
| D　覆盖其他调用方 | 项目文件、执行环境、成果下载、自动化和研究任务分别有回归样本 |
| E　清理与演练 | 干净构建可独立运行，旧引擎依赖已移除，切换失败时能恢复任务状态 |

## 评审时关注的取舍

统一引擎可以减少两套执行逻辑的维护工作，同时也让更多入口依赖同一套恢复机制。最值得先验证的是取消、故障恢复、权限隔离与重复操作。若关键能力缺失，应保留现有生产实现，先在隔离环境补齐证据。

规格合并、代码合并和生产切换是三个不同的节点。更新本页时，请分别附上对应的评审、测试和发布记录。
