# ZMZAI 生态 Wiki

```mermaid
flowchart LR
  Z["折页 Zheye"] -->|核对引用| N["本地 Markdown 原文"]
  C["ZMZAI Code"] -->|修改和测试| F["本地项目"]
  C -->|请求模型| R["Relay"]
  M["Memory"] -->|自托管| L["自管实例与数据"]
  M -->|使用托管服务| H["登录后按授权范围读写"]
  Z -. 主动同步 .-> H
```

用折页回到原文核对引用，用 ZMZAI Code 修改并测试本地项目，用 Memory 管理有出处、可限定范围的长期记忆。

[Ulanxx 主页](https://github.com/Ulanxx) · [ZMZAI 官网](https://zmzai.cloud) · [全部仓库与职责](Repositories.md) · [参与维护](Contributing.md)

## 从手头的任务开始

| 我想做的事 | 从哪里开始 | 怎么确认完成 |
| --- | --- | --- |
| 核对一条 AI 回答的依据 | [折页 Zheye](overseas/Products.md#zheye) | 从引用跳回本地原文，确认结论和原文一致 |
| 修一个本地项目里的问题 | [ZMZAI Code](Code.md) | 检查文件差异，独立复跑与修改相关的测试 |
| 查看 Agent 记住了什么 | [Memory 自托管与托管服务](Platform.md#memory) | 选对实例，核对检索范围和每条记忆的出处 |
| 接入模型、查用量或隔离执行代码 | [平台服务](Platform.md) | 分别核对模型权限、调用记录和执行结果 |
| 接手一个跨仓库需求 | [系统架构与数据归属](Architecture.md) | 找到持有原始记录的服务及消费方，再选测试范围 |
| 新建或调整出海产品 | [产品独立架构原则](overseas/Product-Independence.md) · [立项与发布检查](overseas/Product-Independence.md#checks) | 核心任务能否独立完成，数据、账号和权益能否单独迁移，停用会影响谁 |
| 跟进独立开发者出海计划 | [出海路线图](overseas/README.md) · [2027 逐月计划](overseas/2027.md) · [复盘](overseas/Reviews.md) | 区分现有样例、待验证的付费假设和实际进展 |
| 维护个人品牌与全渠道分发 | [全渠道个人品牌矩阵](Brand-Channels.md) | 核对五大主阵地基线、在途 PR/投稿与真实用户反馈 |

## 三个容易混淆的地方

**同一账号能否看到同一份文件？** 登录确认身份。折页的本地笔记、Code 选定的本地项目与 Memory 实例中的记忆分别管理。登录后不会自动共享本地文件。

**模型给出答复，动作就完成了吗？** 还要看执行凭据。文件修改看磁盘差异，记忆写入看目标实例的记录，沙箱执行看退出状态和输出。

**仓库存在，代表服务已上线吗？** 仓库索引按公开内容区分可查阅的实现和只有说明的条目。具体部署、版本及可用功能请以相应产品的发布记录为准。

---

**历史维护**　旧版 WorkOS 已撤出主站，仅作历史维护。可查阅[任务与会话回放](WorkOS.md)和[引擎提案与验收条件](Proposals.md)。原 Agent 和共享包的迁移去向见[合并与归档记录](Repositories.md#合并记录)。
