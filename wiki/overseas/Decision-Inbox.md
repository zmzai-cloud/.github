[生态首页](../README.md) / [出海](README.md) / 客户决策收件箱

# 客户决策收件箱 · Decision Inbox（暂名）

![本地原型，左侧为开发者收件箱收到选择后的状态，右侧为店主提交同一选择前的手机页面。](../assets/overseas-decision-inbox.png)

*图中是同一张确认单在两个时间点的状态。商品、店铺和人物都是虚构的。*

> Get client decisions while you’re offline. Show what changed, let your client choose, and give your coding agent a clear answer to work from.

跨时区接单的开发者发现一个只有客户能回答的问题。把差异、可选做法和影响放在一页里。客户无需注册，选择一种做法或要求澄清。开发者下次打开项目，能查到对方看到的版本、当时的决定和仍需人工核对的内容。

**账号边界**　[产品独立架构原则](Product-Independence.md#products)把开发者和客户分开。托管版由收件箱管理开发者账号映射、工作区角色和订阅权益，ZMZAI 登录仅作可选入口。客户的限时链接只适用于指定确认单和版本。本机原型尚无正式开发者登录与项目隔离。

## 一张单怎么走完

```mermaid
flowchart LR
  D["开发者准备差异和选项"] --> P["预览并分享限时链接"]
  P --> C{"客户查看本版"}
  C -->|提问| Q["开发者解释原问题"]
  Q --> C
  C -->|需要改范围| N["新建版本，旧链接失效"]
  N --> P
  C -->|暂缓或无答复| H["暂停工作"]
  C -->|明确选择| A["记录版本和决定"]
  A --> F["生成候选文件"]
  F --> R["开发者复核"]
  A -->|撤回| H
```

### 第一张确认单 · 商品目录更新

六月有 151 款商品。七月供应商清单只匹配到 128 款，另外 23 款没有对应记录。开发者能查出差异，店主才知道应该怎么处理。确认单只问这一个问题。

> **23 products are missing from this month’s catalog**
>
> July catalog · Version 3 · Sample data
>
> The supplier hasn’t said whether these products were discontinued. How should we handle them this month?
>
> - **Keep the current settings for all 23.** Only update prices for the 128 matching products.
> - **Mark them as unavailable.** Keep their pages visible, but stop accepting orders for them.
> - **Let me check each item first.** Pause this update until I’ve reviewed the list.
>
> This records your choice for version 3. Nothing goes live in your store.

| 操作 | 开发者应看到的结果 | 不能发生的事 |
| --- | --- | --- |
| 选择 A | 候选表有 128 条调价，23 款维持现状 | 因缺行删除商品 |
| 选择 B | 候选表有 128 条调价，23 款标为暂不可售 | 自动发布到店铺 |
| 选择 C | 进入待核对状态，等客户核对后发起新版 | 把「先等等」记成批准 |
| 客户追问 | 暂停，开发者解释后允许客户继续选择 | 将留言直接当作 Agent 指令 |
| 客户要求改变范围 | 保留历史，新建 v4 草稿时使 v3 链接失效 | 把旧版答案套到新版 |
| 重复提交、撤回或过期 | 一个版本只接受一次选择，撤回后停用原草稿，过期链接不能再作答 | 产生第二份相互冲突的有效决定 |

同一家店下月又少了商品，可以参考本月记录，但这次确认只适用于 v3。需要长期规则时，应另行明确适用范围和失效条件。

## 预演和正式确认之间的边界

客户先在[预演](Rehearse.md)里尝试保留一盏灯，只暂停另外 22 件。若客户希望据此执行，开发者应当核对例外、生成包含明确 SKU 的新版本，再请客户确认。旧版同意、预演链接、自由文本均不能直接启动执行。两个原型目前独立运行。

**下一项验收**　当前 A、B 两个分支能生成同名但内容不同的候选 CSV。计划在文件名与交付摘要中同时标注版本和选项，生成后逐项比对确认范围。发现错版就停止交付。

## 原型验证到哪里

**已在本机验证**。开发者新建或编辑草稿，预览、生成链接、查看收件箱及版本历史。客户在独立窗口查找商品、下载差异、提问、选择或撤回。两端能同步状态。商品案例可导出候选 CSV 和 Markdown，普通自定义问题生成文字工作说明。可切换中英文，自填内容保留原文。

**仍待验证**。原型用固定规则模拟 Agent，没有发送真实邮件、接入客户店铺或执行生产变更。演示链接仅在本机有效，持有链接不能证明回复者的身份。尚未提供托管服务、正式身份验证或生产级授权。

公开试用前先明确保存期限、删除方式、访问控制和最少数据范围。只展示经许可、已脱敏的差异。涉及付款、部署或其他高风险动作时，沿用客户原有授权流程。

## 谁值得邀请，为什么会付费

先找同时服务多位客户、替海外商店反复处理目录更新的独立开发者和小工作室。**付费方是开发者，答题的客户免费。** 关键假设是整理差异、解释选项、回找旧回复的总耗时，能比普通邮件明显减少。

| 已有做法 | 哪种情况下已经够用 | 需要验证的差别 |
| --- | --- | --- |
| [BriefGate](https://briefgate.dev/?lang=en) 收集材料 | 缺少文案、素材或项目输入 | 材料齐备后，还卡在哪个业务决定上？ |
| [ReplyFlow](https://www.replyflow.com/docs) 邮件批准 | 回一句同意或拒绝即可 | 客户是否要看证据，比较多个影响不同的选项？ |
| [Flatfile](https://flatfile.com/pricing/) 导入协作与审批 | 数据处理和确认都能在原工具里完成 | 有没有还要回到聊天窗口追问的例外？ |

这些产品只提供比较基准。若客户很少需要重复决定，或开发者整理确认单比发邮件更慢，就没有足够理由收月费。

## 首轮验证 · 两周共六小时

| 时间 | 开发者投入 | 行动 |
| --- | ---: | --- |
| 第 1–2 天 | 60 分钟 | 定向邀请 5 位开发者，各讲最近一次等客户拍板的经历 |
| 第 3–5 天 | 120 分钟 | 用原型演示，再将一条获准使用的脱敏问题做成确认单，记录制单时间 |
| 第 6–10 天 | 120 分钟 | 由开发者通过原有渠道把选项发给客户，注明版本，手工回填回复。记录追问与返工 |
| 第 11–14 天 | 60 分钟 | 询问第二次使用机会，向主动复用者提出一个月 $19 的付费试用，说明人工步骤 |

> When did you last have to stop work because only your client could answer a question? I’m testing a short decision page for developers working across time zones. If you have a redacted example, I can prepare one for you. You decide whether to send it. I’d like to know if it saves a round of follow-up.

**继续开发的试验门槛**。5 位开发者中，至少 3 位用于真实沟通，至少 2 位主动用于第二个问题，至少 1 位实际支付 $19 试用一个月。人数不足或尚无第二次机会，先延长观察。有人复用却无人付费，可以调整一次报价或服务范围再试。仍无人付费，或多次有机会却无人复用，就保留一份免费确认单模板，交互演示由[预演](Rehearse.md)维护。

**通过后再投入**。先看是否真的有人续费，再评估工作室 $49/月、只读 Agent 接口和订阅收款。按每月 3 小时人工支持预算，10 位付费用户平均每人 18 分钟，50 位平均只剩 3.6 分钟。若每单都离不开人工改写，按服务收费更可持续。

[填写试验记录](Reviews.md#experiment) · [回到路线图](README.md)
