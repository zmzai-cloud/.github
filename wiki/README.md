# ZMZAI 生态 Wiki

```mermaid
flowchart LR
  C["ZMZAI Code"] -->|修改和测试| F["本地项目"]
  C -->|请求模型| R["Relay"]
  W["WorkOS"] --> A["任务执行服务"]
  A -->|请求模型| R
  A -->|隔离执行| S["Sandbox"]
  A -->|保存与召回| M["Memory"]
```

用 ZMZAI Code 修改本地项目，用 WorkOS 研究问题、执行任务和整理笔记。开发自己的应用时，可以通过 Relay 接入模型，在 Sandbox 中运行代码。

[Ulanxx 主页](https://github.com/Ulanxx) · [ZMZAI 官网](https://zmzai.cloud) · [全部仓库与职责](Repositories.md) · [架构提案与验收条件](Proposals.md) · [参与维护](Contributing.md)

## 从手头的任务开始

| 我想做的事 | 从哪里开始 | 怎么确认完成 |
| --- | --- | --- |
| 修一个本地项目里的问题 | [ZMZAI Code](Code.md) | 检查文件差异，独立复跑与修改相关的测试 |
| 把会议纪要变成笔记和待办 | [WorkOS 任务与成果](WorkOS.md) | 从对话打开成果，刷新后仍能找到同一条记录 |
| 接入模型、查用量或隔离执行代码 | [平台服务](Platform.md) | 分别核对模型权限、调用记录和执行结果 |
| 接手一个跨仓库需求 | [系统架构与数据归属](Architecture.md) | 找到持有原始记录的服务及消费方，再选测试范围 |
| 新建或调整出海产品 | [产品独立架构原则](overseas/Product-Independence.md) · [立项与发布检查](overseas/Product-Independence.md#checks) | 核心任务能否独立完成，数据、账号和权益能否单独迁移，停用会影响谁 |
| 跟进独立开发者出海计划 | [出海路线图](overseas/README.md) · [2027 逐月计划](overseas/2027.md) · [复盘](overseas/Reviews.md) | 区分现有样例、待验证的付费假设和实际进展 |
| 维护个人品牌与全渠道分发 | [全渠道个人品牌矩阵](Brand-Channels.md) | 核对五大主阵地基线、在途 PR/投稿与真实用户反馈 |

## 三个容易混淆的地方

**同一账号能否看到同一份文件？** 登录确认身份。Code 使用选定的本地工作区，WorkOS 展示云端对话、笔记和待办。两边分别管理任务和数据。

**模型给出答复，动作就完成了吗？** 还要看执行凭据。文件修改看磁盘差异，待办创建看实际记录，沙箱执行看退出状态和输出。

**仓库存在，代表服务已上线吗？** 仓库索引按公开内容区分可查阅的实现和只有说明的条目。具体部署、版本及可用功能请以相应产品的发布记录为准。

---

WorkOS 合并信息更新于 2026-12-13。本文档覆盖 GitHub 组织公开仓库，示例使用虚构场景。
