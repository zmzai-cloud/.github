[生态首页](../README.md) / [出海](README.md) / 服务

# 从小单开始，交付可复查的结果

```mermaid
flowchart LR
  A["收到询价"] --> B{"能复现且可验收？"}
  B -->|否| C["补材料或缩小范围"]
  C --> B
  B -->|是| D["确认报价和期限"]
  D --> E["Agent 辅助处理"]
  E --> F["人工审查与独立复跑"]
  F --> G["交付证据和边界"]
  G --> H["复盘耗时与重复问题"]
```

起点是用 Lovable、Bolt 或 Cursor 做出 Web 应用，却卡在注册、构建或部署环节的独立创作者。先把一个影响真实使用的问题讲清楚。开发者本人负责验收和解释结果。

## 从一单到第二单

1. **首月**先用自有项目展示一次完整修复。用英文写清故障、改动、复跑和未覆盖项。在档期允许时争取隔夜交付，承诺以订单期限为准。
2. **第 2–3 个月**看哪些客户有稳定的重复维护需求，只向适合的人提供有限工时的月度服务。碰到等待客户做业务选择的情况，记录追问次数和实际用时。
3. **第二季度以后**把重复检查写成自己的交付脚本。若多个开发者都要反复等客户决定，按[收件箱试验](Decision-Inbox.md)检查是否值得开发。人工服务的复购与软件订阅分开记。

[2027 月度行动与调整条件](2027.md) · [填写实际结果](Reviews.md#monthly)

## Fiverr 三项服务草案

下表是计划中的美元报价。Basic 预留 24 小时，Standard 和 Premium 各预留 48 小时。每档含一次原范围内修订。开始前确认必需材料、可用权限、计时起点和验收标准。时间不足以完成复跑时，先调整范围或不接。

| 服务 | Basic | Standard | Premium |
| --- | --- | --- | --- |
| 应用救援 · 主推 | $99，一条流程中的一个可复现故障 | $149，同一流程两个相关症状，或一个构建、预览部署问题 | $249，同一核心流程最多三个相关问题，附端到端验证 |
| 从需求或 Figma 编写 Web 检查 | $100，一条流程，最多三项 | $180，两条流程，最多六项 | $250，三条流程，最多十项，含边界情况 |
| 清洗 CSV 或采集获准访问的公开数据 | $50，一万行、三条规则，或 25 页、五个字段 | $90，两万五千行、五条规则，或 100 页、八个字段 | $150，五万行、八条规则，或 200 页、十二个字段 |

数据任务每单选清洗或采集一种。采集限同一获准来源，前两档限一种版式，最高档最多两种。提供脚本、示例输出和运行方式，持续托管与定时执行另议。Web 检查服务按约定环境交付，发现的应用故障另行评估。

### 上架用英文标题

1. I will fix bugs and deployment issues in your Lovable, Bolt, or Cursor app
2. I will write automated web app tests from your spec or Figma design
3. I will write a Python script for CSV data cleaning or web scraping

### 前五单优惠

三项服务合计五个首次合作名额，每位买家限一次，仅用于符合 Basic 范围的订单。拟试价依次为 $89、$90、$45。优惠与评价完全独立。上架前按当时的类目、价格和账户资格核实可用性。

> I’m offering a founding-client rate on my first five orders across these three services. If this is your first order with me and the Basic package fits, message me on Fiverr before ordering. I’ll confirm the scope, price and delivery time.

## 下单前先拿到什么

| 任务 | 最少材料 | 验收例子 |
| --- | --- | --- |
| 救援 | 脱敏复现步骤、预期行为、获授权的代码或测试环境、启动说明 | 指定测试账号注册后能进入工作台 |
| 测试 | 只读需求或设计、应用入口、测试数据、浏览器和失败条件 | 邮箱格式错误时显示指定提示并阻止提交 |
| 数据 | 脱敏样本、字段定义、规则、期望输出，采集另需来源和许可 | 按订单号去重，冲突行进入异常清单 |

**范围确认用语**

> What happened, what did you expect, and how can we tell the fix worked? A short recording or a redacted example is enough to start. Please leave out passwords, production keys and real customer data.

**救援承诺**

> If I can't fix it, you don't pay. If I can’t deliver the agreed fix, I’ll explain what I found and request a cancellation and full refund through Fiverr.

承诺针对已确认的可复现问题。平台订单的取消与退款由平台处理。小单可以利用 UTC+8 夜间时差，避免承诺所有时区都能隔夜交付。

## 交付时把证据和结论分开

| 每单必写 | 注册故障示例，内容虚构 |
| --- | --- |
| 改了什么 | 修正注册成功后跳转工作台的条件 |
| 跑了什么 | 在测试环境提交表单，核对登录状态和落地页面 |
| 独立复跑 | 换干净会话重新执行，附第二次运行结果 |
| 未验证项 | 页面显示「已发送」只说明前台提示出现，邮件到达情况仍未知 |
| 买家如何复查 | 列出步骤、预期结果、需要的测试数据和撤销方式 |

> AI-assisted delivery, human-verified. I reviewed the patch and reran the checks in a fresh session. The app showed a confirmation message. I couldn’t verify delivery to the recipient’s inbox.

按每单实际记录改写，没执行的检查标为未执行。原始运行证据只交给对应客户。公开案例优先使用自己的项目或明确标注的虚构数据。

## 订单结束后

- **重复维护**。有持续需求时可试 $99/月人工维护，一款应用、每周手动检查一条约定流程、每月一次总结，含一次可在一小时内完成并验证的小修。额外需求先报价，不承诺全天候响应。
- **反复等客户决定**。记录问题、追问次数和被耽误的工作，作为[客户决策收件箱](Decision-Inbox.md)的候选场景。不要将平台订单、客户数据或付款带离其允许的渠道。
- **建立信誉**。把自有案例写成英文短文，用 GitHub README 链接到证据和交互样张。在 X 展示一次修复，在社区征求对交付方式的反馈。发布前核对社区规则。
- **每月复盘**。分别记录询价、成交、退款、实际到账、工具开销，以及沟通、开发、复跑和售后时间。私下用净收入除以商业总工时，再决定是否继续这类订单。

上架前复核 [创建 Gig](https://help.fiverr.com/hc/en-us/articles/360010451397-Creating-a-Gig)、[自定义报价](https://help.fiverr.com/hc/en-us/articles/360010559198-Creating-and-managing-custom-offers)和[社区标准](https://help.fiverr.com/hc/en-us/articles/37554441398929-Our-Community-Standards)，尤其是类目、交付期、凭据交接、AI 使用披露和退款流程。

[回到路线图](README.md) · [记录本月结果](Reviews.md)
