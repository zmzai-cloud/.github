[生态首页](README.md) / 系统架构

# 谁负责执行，谁保存结果

```mermaid
flowchart LR
  C["ZMZAI Code"] -->|读写与测试| F["用户选定的项目"]
  C -->|模型请求| R["Relay"]
  W["WorkOS"] -->|新建或续聊| A["WorkOS 执行服务"]
  A -->|请求模型| R
  A -->|按需执行| S["Sandbox"]
  A -->|工具请求| T["WorkOS 业务接口"]
  T -->|校验并保存| N["笔记与待办"]
  W -->|读取成果| N
  A -->|会话与执行记录| H["任务历史"]
  A -. 可选召回与保存 .-> M["工作区记忆"]
```

> 本页描述现有生态的依赖关系。新出海产品按[产品独立架构原则](overseas/Product-Independence.md)选择需要的服务，默认独立管理身份映射、业务数据与订阅权益。

箭头表示请求或写入方向。图中省略身份校验和返回值。行情及回测有独立的[数据路径](Research.md)。

## 沿着原始记录排查

| 发生了什么 | 首先核对 | 再看哪一侧 |
| --- | --- | --- |
| Code 报告已经修复 | 本机工作区的文件差异、实际运行的命令 | 测试覆盖的版本、退出状态和失败输出 |
| WorkOS 对话断开 | Agent 保存的运行状态与会话记录 | WorkOS 如何重放消息和显示进度 |
| 对话说已建待办，但列表里找不到 | WorkOS 的动作记录和待办实体 | Agent 的工具请求是否完成、是否需要审批 |
| 命令已执行，结果页仍在等待 | Sandbox 的执行状态和输出 | Agent 是否收到并记录结果，界面是否已同步 |
| 对一次操作的费用有疑问 | Relay 的模型请求与用量记录 | 同一任务是否包含多次模型调用 |
| 回测图表和预期不同 | Arena 保存的输入和成交明细 | Data 提供的日期覆盖、标的和行情快照 |

## 三种不同的上下文

**运行中的上下文**由执行引擎组织，用于决定下一步请求哪些工具。云端 Agent 当前公开实现通过 [Framework 装配入口](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/agent/framework/server/context.ts)组织运行能力。桌面端有独立的[启动入口](https://github.com/zmzai-cloud/zmzai-code/blob/main/muzhi-start.mjs)。

**会话与成果**可以在任务结束后继续打开。云端会话、运行记录和审批由 Agent 管理。WorkOS 管理笔记、待办和动作记录。重新显示一段消息无需重新执行一次工具。

**长期记忆**为后续会话补充相关背景。Agent 的[可选记忆机制](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/agent)按工作区分开召回和保存。记忆服务不可用时，对话仍可继续。查当前待办是否完成，应回到 WorkOS 读取实际状态。

## 改动跨越多个仓库时

以“允许用户在对话中修改已有笔记”为例。先在 WorkOS 明确所有权和版本冲突的处理，再在 Agent 检查工具和审批，最后回到 WorkOS 确认刷新后成果一致。只改变消息样式时，通常只需检查展示与事件适配。

[云端单引擎提案（评审中）](Proposals.md) · [查看一次完整对话](WorkOS.md) · [按组件找代码](Repositories.md)
