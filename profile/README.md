<div align="center">

# 知末智云

**自托管 AI 产品系统 — 内核 · 平台 · 产品**

[官网](https://zmzai.cloud) · [Lectern 工作台](https://lectern.zmzai.cloud) · [muzhi 知识站](https://muzhi.zmzai.cloud)

</div>

---

知末智云（zmzai.cloud）是一套可独立部署的自托管 AI 产品系统，长成三层：**内核**负责会话、权限、工具与协议，**平台**负责模型、身份、执行与结算，**产品**把能力交付到桌面和浏览器。所有产品共享同一套身份、数据模型与视觉语言。

## 🧩 产品

| 仓库 | 说明 | 角色 |
|------|------|------|
| [`zmzai-cloud`](https://github.com/zmzai-cloud/zmzai-cloud) | 产品矩阵主站与工作区入口 | 🏠 主站 |
| [`zmzai-lectern`](https://github.com/zmzai-cloud/zmzai-lectern) | 桌面 Agent 工作台（Web / Electron 同构） | 🖥 工作台 |
| [`zmzai-agent`](https://github.com/zmzai-cloud/zmzai-agent) | Agent 编排、审批与工具执行工作台 | 🤖 智能体 |
| [`zmzai-arena`](https://github.com/zmzai-cloud/zmzai-arena) | AI 投研竞技场 — 仿真回测 · 排行榜 · 赛季对决 | 🏟 竞技场 |
| [`muzhi`](https://github.com/zmzai-cloud/muzhi) | 牧之 · 自托管知识付费站与内容交付 | 📚 知识站 |
| [`zmzai-data`](https://github.com/zmzai-cloud/zmzai-data) | 统一行情服务（A 股 + 加密日线 / 报价） | 📈 行情 |
| [`zmzai-workos`](https://github.com/zmzai-cloud/zmzai-workos) | 个人工作台方向（产品占位 / 视觉底盘） | 💼 工作面 |
| [`zmzai-lectern-site`](https://github.com/zmzai-cloud/zmzai-lectern-site) | Lectern 官网与下载页 | 🌐 官网 |

## 🧠 内核与协议

| 仓库 | 说明 |
|------|------|
| [`zmzai-framework`](https://github.com/zmzai-cloud/zmzai-framework) | [@zmzai/agent-framework](https://www.npmjs.com/package/@zmzai/agent-framework) `v0.19.9` — sessions / permissions / tools / events / subagents |
| [`zmzai-theme`](https://github.com/zmzai-cloud/zmzai-theme) | [@zmzai/theme](https://www.npmjs.com/package/@zmzai/theme) `v0.9.16` — 全品牌设计系统 · 53 组件 |
| [`zmzai-db`](https://github.com/zmzai-cloud/zmzai-db) | 产品线共享的 Mongoose 数据模型包 |
| [`zmzai-contracts`](https://github.com/zmzai-cloud/zmzai-contracts) | 生态共享事件契约（usage.recorded / span.closed） |
| [`zmzai-bridge-protocol`](https://github.com/zmzai-cloud/zmzai-bridge-protocol) | 桌面端 ↔ 云端 wire contract |

## 🛠 平台设施

| 仓库 | 说明 | 角色 |
|------|------|------|
| [`relay`](https://github.com/zmzai-cloud/relay) | 自托管 LLM API 中转站 — OpenAI 兼容 · 多渠道路由 · 按 token 计费 | 🔄 模型 |
| [`zmzai-auth`](https://github.com/zmzai-cloud/zmzai-auth) | 产品线单点登录服务 | 🔐 鉴权 |
| [`zmzai-sandbox`](https://github.com/zmzai-cloud/zmzai-sandbox) | 受限代码执行层与 Sandbox Runner | 📦 沙箱 |
| [`zmzai-billing`](https://github.com/zmzai-cloud/zmzai-billing) | 计量计费中台 — usage 账本 + entitlement + Paddle | 💰 结算 |
| [`zmzai-bridge`](https://github.com/zmzai-cloud/zmzai-bridge) | 云端桥接端点 — 反向隧道终结 + 会话路由 | 🌉 桥接 |
| [`zmzai-client`](https://github.com/zmzai-cloud/zmzai-client) | Electron 桌面桥 — 本机执行端点 + 审批 + 审计 | 💻 客户端 |
| [`zmzai-status`](https://github.com/zmzai-cloud/zmzai-status) | 全站状态页 — 健康探测 + 翻转告警 | 📡 状态 |

## 🏗 技术栈

- **语言**：TypeScript（全栈）
- **前端**：Next.js · Radix UI · Tailwind v4 · framer-motion
- **字体**：MiSans
- **设计语言**：纯白 + 墨黑 + 洋红点睛
- **部署**：GitHub Actions 构建 + 产物直传 + 服务器秒切

## 📮 联系

- 📧 mifindxuan@gmail.com
- 🌐 [zmzai.cloud](https://zmzai.cloud)

<div align="center">

<sub>知其末梢，智在云端。</sub>

</div>
