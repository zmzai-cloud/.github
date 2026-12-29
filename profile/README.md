<div align="center">

# ZMZAI

**Local-first, open-source AI tools — 本地优先的开源 AI 工具**

[Website · 官网](https://zmzai.cloud) · [Zheye · 折页](https://zheye.zmzai.cloud) · [ZMZAI Code](https://code.zmzai.cloud) · [Memory](https://memory.zmzai.cloud) · [Wiki](https://github.com/zmzai-cloud/.github/tree/main/wiki) · [Ulanxx](https://github.com/Ulanxx)

</div>

---

ZMZAI builds **local-first, open-source AI tools** where your data stays on your machine and every AI answer can be traced back to its source.

ZMZAI（zmzai.cloud）专注做**本地优先的开源 AI 工具**：数据留在你自己的电脑，每条 AI 结论都有出处可核对。

## 🧩 Core Products · 核心开源产品

| Repository · 仓库 | What it does · 说明 | Links · 入口 |
| --- | --- | --- |
| [`zheye`](https://github.com/zmzai-cloud/zheye) | **折页 Zheye** · Local-first Markdown knowledge base with source-checked AI answers（纯本地 Markdown 知识库，每条回答可跳回原文核对） | [官网](https://zheye.zmzai.cloud) · [EN](https://zheye.zmzai.cloud/en/) · [Releases](https://github.com/zmzai-cloud/zheye/releases) |
| [`zmzai-code`](https://github.com/zmzai-cloud/zmzai-code) | **ZMZAI Code** · Desktop AI coding workbench with visual diff review & test verification（桌面编程工作台：本地改代码、审 Diff、跑测试） | [官网](https://code.zmzai.cloud) · [Releases](https://github.com/zmzai-cloud/zmzai-code/releases) |
| [`memory`](https://github.com/zmzai-cloud/memory) | **Memory** · Self-hosted, source-backed scoped memory workspace for AI agents（有出处、可限范围的 Agent 长期记忆工作台） | [官网](https://memory.zmzai.cloud) · [EN](https://memory.zmzai.cloud/en) |
| [`zmzai-cloud`](https://github.com/zmzai-cloud/zmzai-cloud) | **ZMZAI Hub** · Brand homepage, bilingual directory & workspace entry（品牌主站、双语产品目录与工作区入口） | [zmzai.cloud](https://zmzai.cloud) |

## 🛠 Platform & Infrastructure · 平台设施

| Repository · 仓库 | Role · 职责 |
| --- | --- |
| [`relay`](https://github.com/zmzai-cloud/relay) | OpenAI-compatible LLM API gateway with multi-channel routing & token billing（自托管多模型 API 网关） |
| [`zmzai-auth`](https://github.com/zmzai-cloud/zmzai-auth) | Unified single sign-on & cross-subdomain session service（单点登录服务） |
| [`zmzai-sandbox`](https://github.com/zmzai-cloud/zmzai-sandbox) | Isolated container code execution & sandbox runner（受限代码执行层） |

## 🧠 Core Packages · 内核与协议

| Repository · 仓库 | Description · 说明 |
| --- | --- |
| [`zmzai-framework`](https://github.com/zmzai-cloud/zmzai-framework) | `@zmzai/agent-framework` — sessions / permissions / tools / events / subagents |
| [`zmzai-packages`](https://github.com/zmzai-cloud/zmzai-packages) | Shared packages monorepo (`db` / `contracts` / `theme`) |

> Note: Legacy workspace [`zmzai-workos`](https://github.com/zmzai-cloud/zmzai-workos) is no longer featured on the main site. See [Wiki](https://github.com/zmzai-cloud/.github/tree/main/wiki) for architecture and archive notes.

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
