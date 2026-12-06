# 数据与归因

## 三组数据回答三个问题

| 数据源 | 字段举例 | 适合回答 |
| --- | --- | --- |
| B 站公开数据、创作中心及广告后台 | 曝光、播放、播放留存、互动、广告点击、实际花费 | 什么内容被看到、看下去、引发了有效讨论？ |
| Steam UTM Analytics | Total Visits、Trusted Visits、Tracked Visits、愿望单添加、购买 | 哪些获准直达入口带来了 Steam 可观测动作？ |
| Steamworks 整体报表 | 愿望单添加、删除、从愿望单购买，以及地区报表可提供的字段 | 中国市场在传播期有什么变化？有哪些同期因素？ |

报告中把自然内容、付费推广、媒体送测和官号投稿标明。对同一 BV 同时报公开累计播放和广告后台播放时注明口径，避免相加。统计互动率时写出计入哪些行为、除以播放还是曝光；同一活动的共同观察窗口用上线后 24 小时、7 天或合同约定值。后台可见字段由数据权限与该次投放产品决定。

## UTM 怎样命名和验收

Steamworks 支持符合条件的商品或促销页 UTM 链接，要求包含 `utm_source` 或 `utm_campaign`。用一页台账预先分配名称。示例（`APP_ID` 和 `UID` 需替换）

```text
https://store.steampowered.com/app/APP_ID/?utm_source=bilibili&utm_medium=creator_paid&utm_campaign=game_launch_cn&utm_content=uidUID_video01
```

| 字段 | 用法 | 示例 |
| --- | --- | --- |
| `utm_source` | 平台来源 | `bilibili` |
| `utm_medium` | 来源类型 | `owned`、`creator_paid`、`creator_earned`、`paid_media` |
| `utm_campaign` | 项目及节点 | `game_launch_cn`、`game_demo_cn` |
| `utm_content` | 创作者与稿件或广告位 | `uid123_video01`、`uid123_boost01` |

每个可区别的实际入口分配稳定的组别。样本小的活动优先保留来源与波次，Steam 会隐藏未达到最低访问阈值的明细组合。正式上线前由有「查看营销流量数据」权限的一方用 Steamworks 的 UTM 链接测试工具验证，同时完成真实用户路径测试。测试流量按台账记录；没有可用直链的稿件将 UTM 一栏标为不适用。 [Steamworks UTM Analytics](https://partner.steamgames.com/doc/marketing/utm_analytics?l=english)

## Steam 的归因窗口和盲区

- `Total Visits` 是带 UTM 参数的总访问。`Trusted Visits` 剔除了 Steam 识别的机器人流量。`Tracked Visits` 是 Steam 能跟踪并关联到已登录用户的访问，异常访问会被排除。用后台字段原名和对应分母。
- Steam 将点击后 **72 小时**内符合条件的动作计为 UTM 转化，转换数据在访问后约 **4 天**定稿。结案时在最后纳入归因的访问日之后留足四天，跨版本重导数据时记录提取时间。
- Steam 可归因的来源包含愿望单添加、购买，以及符合其定义的激活。基础游戏页的 UTM 报告目前不把独立 Demo 和不包含本体的 DLC 下载视为该本体页的转化。Demo 传播用试玩数据与本体愿望单变化并排回看，先确认目标 AppID 和报表口径。
- 看完 B 站视频后手动搜索、换浏览器、改用 Steam 客户端搜索的玩家，其动作可能无法接回该次访问。B 站以中文受众为目标，也不能据此推定所有 UTM 转化都来自中国地区。若项目另有地区汇总维度，把它作为独立观察项。

来源 [Steamworks UTM Analytics](https://partner.steamgames.com/doc/marketing/utm_analytics?l=english) · [Steam 愿望单](https://partner.steamgames.com/doc/marketing/wishlist)

## 如何写进客户报告

1. 先讲实际交付和费用，例如稿件数、UP 主名单、上线时间、自然和付费投入。用已约定的分母比较相同形式、相同观察窗口的内容。
2. 再讲链接和转化。例如假设某入口花费 ¥6,000，Steam 记录 800 次 `Tracked Visits` 和 120 次归因愿望单添加。按该口径，观测添加率为 15%，每个观测到的愿望单成本为 ¥50。只按分子覆盖的预算范围解释结果；当归因添加为零或缺失时，成本标记为不可计算。
3. 最后解释整体走势。在 Steamworks 的销售与激活报告中查看愿望单报表，并在地区销售报告核实可用的地区数据。写明数据时区、日期、地区及字段。用愿望单存量比较时记录期初、期末和报表口径，同时关注删除及购买带来的变化。把新品节、折扣、站内流量和同期渠道一起标在时间线上。活动前后的趋势差异包含各项同期因素。 [Steamworks 愿望单报表](https://partner.steamgames.com/doc/marketing/wishlist/reporting)

使用[投放与复盘表](../templates/campaign-report.md)保存预算口径、链接数据、时间窗口和证据。
