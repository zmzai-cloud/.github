[生态首页](README.md) / WorkOS 任务与成果

# 一次对话如何留下可继续使用的成果

```mermaid
sequenceDiagram
  participant U as 用户
  participant W as WorkOS
  participant A as 执行服务
  U->>W: 提交会议纪要
  W->>A: 创建任务或继续会话
  opt 操作需要批准
    A-->>W: 发起审批
    W->>U: 展示变更范围
    U->>W: 批准或拒绝
    W->>A: 返回决定
  end
  opt 允许执行
    A->>W: 请求写入笔记或待办
    W->>W: 校验归属、版本和重复请求
    W-->>A: 返回结果或冲突
  end
  A-->>W: 更新运行记录
  W-->>U: 显示成果或需要处理的问题
```

[工作台](https://workos.zmzai.cloud) · [WorkOS 前端](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/web) · [执行服务](https://github.com/zmzai-cloud/zmzai-workos/tree/main/apps/agent)

## 一个入口，三种工作方式

从[今日](https://workos.zmzai.cloud/dashboard)或[对话](https://workos.zmzai.cloud/conversations)开始。选「对话」整理笔记和待办，选「执行」处理附件与多步任务，选「研究」比较资料和核对来源。已有对话可以打开任务视图，再回到笔记视图。

[任务](https://workos.zmzai.cloud/tasks) · [研究](https://workos.zmzai.cloud/tasks/research) · [项目](https://workos.zmzai.cloud/projects) · [成果](https://workos.zmzai.cloud/artifacts) · [自动化](https://workos.zmzai.cloud/automations)

原 Agent 网站中的任务、项目和分享链接保留对应标识并跳转至 WorkOS。已有 API 客户端继续使用原地址。前端和执行服务在同一仓库维护，分别部署。

## 从一次会议开始

> 把下面的纪要整理成一篇名为「试用回访」的笔记，创建两条待办「整理反馈」和「核对复现步骤」。没有明确说到的日期请留空。

在对话里打开成果，再到笔记和待办列表分别核对。接着刷新页面，确认仍指向相同记录。下次可以从成果回到原对话，继续补充缺失信息。

| 操作 | 正常行为 | 出错时先看 |
| --- | --- | --- |
| 明确要求创建笔记或待办 | 按请求创建，展示对应成果 | [动作记录](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/web/lib/domain/actions.ts) |
| 改写已有内容 | 默认需要确认，具体取决于权限规则 | [审批界面](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/web/components/workos-approval.tsx) |
| 审批期间另一处改过笔记 | 核对版本，避免覆盖较新的正文 | [动作测试](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/web/lib/domain/actions.test.ts) |
| 断线后重连 | 恢复已收到的回复，重复的写入请求应指向原结果 | [事件适配](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/web/lib/agent-event-adapter.ts) |

Agent 管理对话、运行和审批。WorkOS 持有笔记和待办，使用同一轮运行与工具调用的标识识别重复请求。刷新页面和重新发起一个新任务是两件事，新任务可能再次创建内容。

## 搜索为什么有时只返回两组结果

全局搜索同时查询笔记、待办和对话。如果对话服务暂时不可用，仍应能打开已找到的笔记和待办。界面会指出失败的来源，恢复后可以按原关键词重试。只有三组都查询成功且均为空时，才能确认没有结果。

复测时还可快速切换两次关键词，检查迟到的旧响应会不会覆盖最新结果。参见[搜索实现](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/web/lib/domain/search.ts)、[页面展示](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/web/components/search-view.tsx)和[修复记录](https://github.com/zmzai-cloud/zmzai-workos/commit/eb45255dd2ae52ab1d3e3c96acb4ce26782103c0)。

[架构与数据归属](Architecture.md) · [模型调用和沙箱](Platform.md)
