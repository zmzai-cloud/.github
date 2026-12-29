[生态首页](README.md) / 个人品牌渠道

# 牧之 zmzai · 全渠道个人品牌矩阵

更新日期：2026-12-29。记录个人品牌的公开阵地、当前基线、内容分工与维护节奏，统一导向 `zmzai.cloud` 与开源组织 `zmzai-cloud`。

```mermaid
flowchart LR
  D["国内流量<br/>小红书 / B 站 / 阮一峰周刊"] --> G["GitHub<br/>zmzai-cloud 核心开源仓"]
  O["海外分发<br/>X / Dev.to / Reddit / Awesome Lists / HN"] --> G
  B["Blog & 官网<br/>SEO / 英文长文 / 交互案例"] --> G
  G --> P["产品体验<br/>Zheye / ZMZAI Code / Memory"]
```

## 一、核心主阵地（5 个）

| 渠道 | 账号 / 入口 | 基线快照（2026-12-29） | 定位与内容分工 |
| --- | --- | --- | --- |
| **GitHub** | [`Ulanxx`](https://github.com/Ulanxx) · [`zmzai-cloud`](https://github.com/zmzai-cloud) | 个人 81 粉；主推 `zheye`（★1）、`zmzai-code`（★1）、`memory`（★0） | 核心开源资产池。保持 10 秒首屏体验（动图/对比表/快速开始）、中英 README、License 与 Topics 完整；每周维护 Issues/PR 与版本更新 |
| **小红书** | `843218766` · [主页](https://www.xiaohongshu.com/user/profile/5d63fb73000000000101aa85) | 1,615 粉 | 国内主力拉新盘。主打有趣开源项目、AI 实战与「手搓」系列，前 3 秒直接展示真实效果 |
| **哔哩哔哩** | [UID `250183372`](https://space.bilibili.com/250183372) | 193 粉；已设《OpenSpec》为新访客代表作 | 技术深度与口碑阵地。聚焦 AI 产品实操、开源拆解与编程挑战，优先在 18:00–20:30 发布 |
| **X** | [`@Ulanxuan`](https://x.com/Ulanxuan) | 1 粉；资料与品牌头图已更新 | 海外 Build in Public 窗口。保持全英文表达，主帖以原生视频/图为主，外链放在首条自回复；日常坚持高价值英文技术回复 |
| **Blog & 主站** | [blog.zmzai.cloud](https://blog.zmzai.cloud) · [zmzai.cloud](https://zmzai.cloud) | Blog 82 个索引页；主站已完成中英切换并主推 Zheye | 长期搜索流量入口与产品承接页。沉淀中英文工程长文、开源教程、交互案例与对比内容 |

## 二、海外与开源分发渠道

| 渠道 | 当前进度（2026-12-29） | 后续维护动作 |
| --- | --- | --- |
| **Dev.to** | 已发布 [Zheye 英文介绍文](https://dev.to/ulanxx/why-i-built-a-local-first-markdown-notebook-where-every-ai-claim-links-to-its-source-10ci)（含 1000×420 封面图），已回应首条关于过期引用的技术评论 | 重要英文长文与大版本更新同步交叉发布 |
| **Reddit** | 已启动首批破冰分享 | 遵守各版规、主动披露作者身份，及时真诚回复评论 |
| **Awesome Lists** | 已提交 2 个 PR：[`tehtbl/awesome-note-taking#256`](https://github.com/tehtbl/awesome-note-taking/pull/256) · [`mundimark/awesome-markdown-editors#404`](https://github.com/mundimark/awesome-markdown-editors/pull/404) | 跟进维护者 Review 意见直至合入 |
| **阮一峰《科技爱好者周刊》** | 已提交自荐：[`ruanyf/weekly#16345`](https://github.com/ruanyf/weekly/issues/16345) | 关注周五周刊收录情况与读者反馈 |
| **Hacker News** | 新号 `Show HN` 受 `showlim` 临时限制，处于养号期 | 前 10 天每天参与 1–2 条纯技术讨论（0 广告、0 外链），熟悉社区后再择机发 `Show HN` |

## 三、核心产品入口（已打通中英文切换）

- **折页 Zheye**（海外首发核心）：[`zheye.zmzai.cloud`](https://zheye.zmzai.cloud/en/) · [`zmzai-cloud/zheye`](https://github.com/zmzai-cloud/zheye)（MIT）
- **ZMZAI Code**（桌面 AI 编程工作台）：[`code.zmzai.cloud`](https://code.zmzai.cloud) · [`zmzai-cloud/zmzai-code`](https://github.com/zmzai-cloud/zmzai-code)（Apache-2.0）
- **Memory**（有出处的长期记忆工作台）：[`memory.zmzai.cloud`](https://memory.zmzai.cloud/en) · [`zmzai-cloud/memory`](https://github.com/zmzai-cloud/memory)（Apache-2.0）
- **配套服务**：[`relay.zmzai.cloud`](https://relay.zmzai.cloud) · [`auth.zmzai.cloud`](https://auth.zmzai.cloud/login) · [`games.zmzai.cloud`](https://games.zmzai.cloud/)

## 四、主推项目与社区反馈池

- **近期来自真实用户的需求信号**：
  - [Zheye Issue #2](https://github.com/zmzai-cloud/zheye/issues/2)：Linux 官方版本与 **AppImage** 安装包支持。
  - Dev.to 评论建议：引用段落保存内容哈希，并在源文被编辑后显式提示「source changed since citation」。

## 五、运营原则

1. **真实优先**：禁止购买 Stars、假粉、互刷和虚假互动；所有数据标注采集时间与来源。
2. **一题多改**：同一选题复用研究与素材，但按平台语境重新创作（X 英文短平快、小红书直观低门槛、B 站完整实操、Blog 深度可检索）。
3. **人工把关**：所有对外发布、回复、资料修改与开源 PR 均逐条确认并主动披露作者身份。
4. **隐私边界**：本 Wiki 仅记录公开账号、公开指标与运营原则，不存放账号凭据、私信或内部配置。
