<div align="center">

# ZMZAI

**Local-first, open-source AI tools — 本地优先的开源 AI 工具**

[Website · 官网](https://zmzai.cloud) · [Zheye · 折页](https://zheye.zmzai.cloud) · [ZMZAI Code](https://code.zmzai.cloud) · [Memory](https://memory.zmzai.cloud) · [Wiki](https://github.com/zmzai-cloud/.github/tree/main/wiki) · [Ulanxx](https://github.com/Ulanxx)

</div>

---

ZMZAI builds **local-first, open-source AI tools** for checking sources, reviewing code changes and managing what AI agents remember.

ZMZAI 专注做**本地优先的开源 AI 工具**，帮助你核对原文、审查代码改动和管理 Agent 的长期记忆。

## 🧩 Core Products · 核心开源产品

| Repository · 仓库 | What it does · 说明 | Links · 入口 |
| --- | --- | --- |
| [`zheye`](https://github.com/zmzai-cloud/zheye) | **折页 Zheye** · Local-first Markdown knowledge base with source-checked AI answers（本地优先的 Markdown 知识库，可跳回原文核对引用） | [官网](https://zheye.zmzai.cloud) · [EN](https://zheye.zmzai.cloud/en/) · [Releases](https://github.com/zmzai-cloud/zheye/releases) |
| [`zmzai-code`](https://github.com/zmzai-cloud/zmzai-code) | **ZMZAI Code** · Desktop AI coding workbench with visual diff review & test verification（桌面编程工作台：本地改代码、审 Diff、跑测试） | [官网](https://code.zmzai.cloud) · [Releases](https://github.com/zmzai-cloud/zmzai-code/releases) |
| [`memory`](https://github.com/zmzai-cloud/memory) | **Memory** · Self-host the open-source workspace or sign in to ZMZAI’s hosted service（有出处、可限范围的 Agent 长期记忆工作台，可自托管或登录使用托管服务） | [托管服务](https://memory.zmzai.cloud) · [EN](https://memory.zmzai.cloud/en) · [部署与数据边界](https://github.com/zmzai-cloud/.github/blob/main/wiki/Platform.md#memory) |
| [`zmzai-cloud`](https://github.com/zmzai-cloud/zmzai-cloud) | **ZMZAI Hub** · Brand homepage, bilingual directory & workspace entry（品牌主站、双语产品目录与工作区入口） | [zmzai.cloud](https://zmzai.cloud) |

## 🛠 Platform & Infrastructure · 平台设施

| Repository · 仓库 | Role · 职责 |
| --- | --- |
| [`relay`](https://github.com/zmzai-cloud/relay) | OpenAI-compatible LLM API gateway with multi-channel routing & token billing（自托管多模型 API 网关） |
| [`zmzai-auth`](https://github.com/zmzai-cloud/zmzai-auth) | Unified single sign-on & cross-subdomain session service（单点登录服务） |
| [`zmzai-sandbox`](https://github.com/zmzai-cloud/zmzai-sandbox) | Isolated container code execution & sandbox runner（受限代码执行层） |

## 🧠 Shared Packages · 共享包

| Repository · 仓库 | Description · 说明 |
| --- | --- |
| [`zmzai-packages`](https://github.com/zmzai-cloud/zmzai-packages) | Independently versioned [db](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/db), [contracts](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/contracts) and [theme](https://github.com/zmzai-cloud/zmzai-packages/tree/main/packages/theme) packages（数据模型、事件契约与可选品牌组件，分别发版） |

> WorkOS is off the main site and receives legacy maintenance only. See the [repository index](https://github.com/zmzai-cloud/.github/blob/main/wiki/Repositories.md) for maintenance paths and archive notes.

## 🏗 Tech Stack · 技术栈

- **Languages**: TypeScript · Rust (Tauri)
- **Web**: Next.js · Tailwind v4 · Radix UI
- **i18n**: Shared `zmzai_lang` cookie across `*.zmzai.cloud` + `Accept-Language` fallback
- **Design**: Shared ZMZAI brand identity with product-specific UX tailored to each task

## 📮 Contact · 联系

- 📧 mifindxuan@gmail.com
- 🌐 [zmzai.cloud](https://zmzai.cloud) · [blog.zmzai.cloud](https://blog.zmzai.cloud)

<div align="center">

<sub>Local-first, open-source AI tools.</sub>

</div>
