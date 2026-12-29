[生态首页](README.md) / 账号、内容与平台服务

# 从账号到模型，再到执行结果

```mermaid
flowchart LR
  U["用户"] -->|访问课程| M["Muzhi · Ulanxx"]
  U -->|注册与登录| A["Auth"]
  A --> D["共享账号模型"]
  M --> P["课程与会员权益"]
  A -->|回到来源应用| W["已登录的应用"]
  W -->|请求模型| R["Relay"]
  R --> L["用量与余额记录"]
  W -->|需要云端执行| S["Sandbox"]
  S --> O["执行状态与输出"]
```

登录、课程访问、模型使用和工具执行分别有自己的检查步骤。排查时先找到失败的那一步，避免让用户反复登录或重复发起任务。

## 内容与会员

[Muzhi 牧之](https://github.com/Ulanxx/muzhi)负责知识内容、课程、会员、订单及访问权益。以一门包含免费试读与会员章节的课程为例，发布后依次用访客、普通账号和已获授权的账号访问同一章节，检查可见范围，再核对已获授权用户能否正常打开交付内容。

[Auth](https://github.com/zmzai-cloud/zmzai-auth)负责注册、登录、退出和返回来源站点。[zmzai-packages 中的 DB 包](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/db)提供用户、账号、会话等共享数据模型。登录成功后，课程访问仍取决于对应权益，模型调用仍取决于模型权限与可用额度。

上述共享账号模型用于已接入的生态应用。出海产品按[独立架构原则](overseas/Product-Independence.md)决定是否接入 ZMZAI 登录，自行管理会话与权限，不直接读写全局用户表或共享会话表，也不依赖父域 Cookie。

<a name="memory"></a>
## Memory 自托管与托管服务

| 使用方式 | 谁管理数据和访问 | 排查入口 |
| --- | --- | --- |
| [开源自托管](https://github.com/zmzai-cloud/memory) | 部署者管理自己的实例、访问权限、存储和备份 | 按该实例的配置核对服务地址、访问身份和检索范围 |
| [ZMZAI 托管服务](https://memory.zmzai.cloud) | ZMZAI 运行服务。读写个人记忆时登录，按授权范围访问托管端的数据 | 核对登录账号、目标工作区和记忆来源 |

同一客户端连接不同实例时，先确认数据写到了哪里。自托管实例里的记录不会因登录托管服务自动迁移。以[折页](overseas/Products.md#zheye)为例，本地读写与引用核对无需登录，使用 ZMZAI 云端模型或主动同步时再登录。记忆同步不能替代原文备份。

## 模型和费用

[Relay](https://github.com/zmzai-cloud/relay)提供兼容 OpenAI 的入口、模型目录、多渠道路由和用量结算。客户端按调用者权限获取可用模型。模型渠道故障与用户额度不足需要分开排查。

- **模型列表为空**　确认当前账号和使用的调用身份，再检查该身份允许使用的模型。
- **有模型但请求失败**　保留时间、模型、状态码和脱敏后的请求标识，分别检查额度、服务响应和上游渠道。
- **一次任务出现多条用量**　拆开查看每次请求的输入、输出和缓存计量。一次任务可能先分析文件、再调用工具、最后汇总结果。遇到重复扣费疑问，应按请求记录核对。
- **看不到结果但已发生用量**　先确认请求已结束还是客户端中途断开。查到运行状态前不要反复提交。

开发入口包括[通用模型请求](https://github.com/zmzai-cloud/relay/blob/main/app/api/v1/chat/completions/route.ts)、[云端 Agent 调用](https://github.com/zmzai-cloud/relay/blob/main/app/api/internal/agent/chat/route.ts)和[用量展示](https://github.com/zmzai-cloud/relay/blob/main/components/billing-panel.tsx)。

## 隔离执行

[Sandbox](https://github.com/zmzai-cloud/zmzai-sandbox)接收受限执行请求，在临时环境里运行代码，返回标准输出、错误输出和状态。排查“模型说运行了，但没有结果”时，依次检查 Agent 是否发起工具调用、执行环境是否启动、命令是否完成、结果是否返回会话。

Code 在本机工作区运行的测试，与这里的云端执行具有不同的文件和依赖环境。要复现实验，请同时记录执行位置、代码版本、依赖和实际命令。

[执行接口](https://github.com/zmzai-cloud/zmzai-sandbox/blob/main/app/api/v1/runs/route.ts) · [运行环境实现](https://github.com/zmzai-cloud/zmzai-sandbox/blob/main/lib/opensandbox-provider.ts) · [云端调用方](https://github.com/zmzai-cloud/zmzai-workos/blob/main/apps/agent/lib/sandbox-execution.ts)
