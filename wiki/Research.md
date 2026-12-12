[生态首页](README.md) / Arena 与 Data

# 如何复现一次策略回测

```mermaid
flowchart LR
  P["固定标的、区间和交易规则"] --> Q{"选择行情"}
  Q -->|仿真| S["固定随机种子"]
  Q -->|历史| D["Data 拉取日线"]
  D --> C["对齐日历并保存快照"]
  S --> E["Arena 仿真引擎"]
  C --> E
  E --> F["决策、成交与风险指标"]
```

[Arena](https://github.com/zmzai-cloud/zmzai-arena)负责策略实验、回测、排行和明细展示。[Data](https://github.com/zmzai-cloud/zmzai-data)统一提供 A 股与加密资产的日线和报价。使用历史行情进行回测仍然是模拟交易。

## 比较两次运行之前

| 固定项 | 要记录什么 | 为什么 |
| --- | --- | --- |
| 行情 | 来源、标的、实际起止日、快照或仿真种子 | 不同输入会改变策略收到的信号 |
| 时间范围 | 期望区间与最终可用区间 | 行情不足时，最终区间可能缩短 |
| 交易规则 | 初始资金、费用、滑点与成交限制 | 同一次决策可能得到不同的成交结果 |
| 策略 | 版本、参数、输入数据和决策记录 | 区分策略变化与行情变化 |

例如，比较 A 股和全天候交易标的时，两者的交易日历可能不同。Arena 在历史行情模式下对齐日期并处理空缺，再将结果固定成一次回测的输入。遇到某日价格与上一日相同，先检查该日是否有原始行情。

## 排查一次结果变化

1. 用同一输入重放，找到第一条出现差异的日期。
2. 若行情不同，先查 [Data 客户端](https://github.com/zmzai-cloud/zmzai-arena/blob/main/src/lib/data-client.ts)和快照。仿真行情则检查随机种子。
3. 行情相同时，对照策略决策和[撮合引擎](https://github.com/zmzai-cloud/zmzai-arena/blob/main/src/sim/engine.ts)的成交记录。
4. 成交相同但展示不同，再查[结果组装](https://github.com/zmzai-cloud/zmzai-arena/blob/main/src/lib/backtest-assemble.ts)和[排行榜](https://github.com/zmzai-cloud/zmzai-arena/blob/main/src/components/Leaderboard.tsx)。

[全部仓库](Repositories.md) · [如何提交可复现的问题](Contributing.md)
