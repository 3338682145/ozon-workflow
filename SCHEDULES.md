# DBOS 调度与补采清单

**设计配置，全部默认关闭。** 北京时间 Asia/Shanghai 触发，业务日 D 按 Europe/Moscow 划分。北京 05:00 进入新的莫斯科自然日。日期型参数遵循来源日历，时间戳窗口内部用左闭右开。D−1 表示最近完整业务日。提早或延迟执行都沿用原定窗口，当前状态始终记实际观察时刻。

## 21 个工作流

接口号可查 [输入与列映射](API-MAPPING.md)。输出列写主要数据表简称，完整命名见 [字段字典](DATA-DICTIONARY.md)。每个子任务按接口可用性独立开关。调度表描述目标能力，已知缺口见 [CLI 覆盖](CLI-COVERAGE.md)。

| 编号 | 北京时间与触发方式 | 输入与前置条件 | 输出 | 失败处理与回补 |
|---|---|---|---|---|
| WF01 | 05:10 全检，每次启动前核身份 | 01–05，店铺绑定。03 每周一，05 按需 | stores、warehouses、store_health_daily | 错店停止该店。评分受限只阻断评分 |
| WF02 | 05:20 全量，其余每小时 :20 检查变化 | 06–09，WF01 通过 | products、product_skus、product_versions | 失页不发布新名册。无可靠增量时重扫标识并按变化补详情 |
| WF03 | 每小时 :10、:40 | 16，今日至本次观察，账号有剩余额度 | store_metrics_daily、sku_metrics_daily 当日版 | 闭日优先，限额时跳过并记覆盖，不能当作全天 |
| WF04 | 06:00、13:00、18:00 | 16，昨日、近 7 个闭日、D−1 所在月月初至 D−1 | 两类漏斗闭日和区间版 | 分组缺项重查相同窗口，去重访客单独查区间 |
| WF05 | 每小时 :00、:15、:30、:45 | 36–39，FBS、FBO 分开查询 | orders、postings、posting_items、posting_status_history | 补近 3 个闭日及早期未结单，查询两端各扩 2 天后按实际事件归日 |
| WF06 | :05、:35 总量和 FBS，:05 同取 FBO | 29–32，WF02 范围及仓库映射 | inventory_snapshots、inventory_analysis_daily | 分仓缺失不影响总量留证。历史快照缺口保留 |
| WF07 | 每小时 :12，已授权调价前后 | 07、22–24，商品和活动名册 | price_snapshots | 缺价保留上个时点，24 与 WF08 同范围共享结果 |
| WF08 | 每小时 :18，06:18 附候选 | 24–27，活动清单与未来日期 | promotions、promotion_members | 逐活动、日期核页数和唯一数，历史名单不能推算 |
| WF09 | 每小时 :02、:17、:32、:47，问答在 :02 | 28、59–62，62 按需并脱敏 | discount_requests、service_tasks | 权限受限单列，按未处理编号复查，不自动回复 |
| WF10 | 每小时 :25，限制和底价按需 | 47–49、54–55，广告账户映射 | ad_campaigns、ad_campaign_products、ad_limits | 成员不明保留计划，不重建过去出价 |
| WF11 | 06:30、12:00、18:00 | 50–53，WF10 计划范围，商品日报优先昨日 | ad_campaign_daily、ad_sku_daily、ad_expenses | 计划重采近 7 闭日。商品窗口外记录缺口，不合成历史 |
| WF12 | 07:00、18:00 | 56，38–39 按需关联包裹 | returns、关联证据 | 计划补近 30 日及旧未结件。日期筛选未验证时禁止宣称覆盖 |
| WF13 | 07:30、16:00 | 40–44，45–46 按需 | supply_orders、supply_items、removals | 核对全包，补未结及近 90 天更新的已结单 |
| WF14 | 08:00、18:00，正式报告按账期 | 63–68，69–73 按适用性和授权 | finance_accruals、accrual_types、finance_allocations、finance_balances、settlements、report_jobs | 每日回查近 7 日，每周 30 日。游标失效从当日首轮重取，先查已有报告号 |
| WF15 | 08:20，周一先刷新仓群 | 32–35，WF05、06、13 和采购凭证 | clusters、inventory_analysis_daily、补货依据 | 缺日销、可售或补货参数只列事实 |
| WF16 | 08:30，评价每小时 :42，改卡后复查 | 10–15、57–58，11 需任务号，12–15 每周一及变更时 | product_quality_daily、category_attributes、certificates、sales.reviews | 评价增量和周期总数复核，旧版评价不填 v2 缺口 |
| WF17 | 08:40，每月 1 日另查上月已授权类目报表 | 17–21，搜索窗口截至 D−3 的 7 天 | sku_search_queries、category_queries、report_jobs | 明细截断留标记，生成未知禁止再申请 |
| WF18 | 08:50，凭证修订时补录 | 采购、物流、财务、批次分摊和订单审核记录 | purchase_lots、purchase_costs、cost_allocations、settlements、orders 标记 | 缺凭证不估成零，重算受影响销售行 |
| WF19 | 事件到达、到期复查，09:00 汇总 | 负责人确认、回执、WF02 版本及既有事项 | operations 各项记录、商品变化引用 | 同主号追加新证据，逾期保留原截止，不自动重发动作 |
| WF20 | 09:15、18:30，每月 1 日附上月汇总 | WF01–19 的已发布版本和缺口，先核到期事项 | 六类经营报表、operation_tasks、operations.reviews | 部分可用仍出报，未结算标暂估。晚报以新截止复查 |
| WF21 | 23:30，每周一 02:00 深度复核 | 各批次回执、质量缺口、订单广告财务历史 | data_quality_issues、回补批次、复核结果 | 按可回查窗口补采，快照只记漏点，禁止循环补采自身 |

## 调度配置如何维护

拟用一份 `schedules.yaml` 管理基础时刻和店铺覆盖项。下例是拟议的项目输入格式，尚未注册到 DBOS。每个计划只配置一种触发方式，按流程和子任务命名。多时刻分批配置以免小时与分钟交叉组合。

```yaml
timezone: Asia/Shanghai
business_timezone: Europe/Moscow
defaults:
  enabled: false
schedules:
  - workflow: WF05
    key: postings
    cron: "*/15 * * * *"
  - workflow: WF11
    key: morning
    cron: "30 6 * * *"
  - workflow: WF11
    key: refresh
    cron: "0 12,18 * * *"
  - workflow: WF19
    key: feedback
    event: operation_recorded
  - workflow: WF20
    key: morning
    cron: "15 9 * * *"
  - workflow: WF20
    key: evening
    cron: "30 18 * * *"
```

- 修改频率时预览下一周各店的实际触发时间、业务日期、接口预算及与旧任务的冲突。发布后在 schedules 表记配置摘要、时区和生效时间。旧任务须先核对交接，单个范围只能有一个正式调度方。
- 同账号别名共用限流队列。Analytics 首版沿用 [采集方案](DAILY-COLLECTION.md#回补与限流) 的 135 秒起始间隔，翻页和重试均计入。队列先保昨日短窗口，再保闭日，最后处理实时分析和深度回补。
- 同店同范围重叠时先查原回执，合并重复触发。外部读取、分页、导入、回读分别留步骤证据。DBOS 只传摘要和引用。调度时间到不代表数据已齐，WF20 固定截止时间，读取可用数据和缺口。
- 机器休眠或离线后先对照计划和回执。可重查的统计补缺失窗口，多个遗漏的实时快照只补当前一次。人工回补指定店铺、工作流、数据集、起止日、原因和原批次。暂停只阻止新触发，已启动批次先核实提交状态。
- 未开通业务、未接接口和执行失败分别展示。到期复查只唤醒判断，负责人未确认前继续保留事项。
