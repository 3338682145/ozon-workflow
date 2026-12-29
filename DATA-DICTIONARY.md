# PostgreSQL 经营数据字典

这份设计定义 58 张逻辑表。既有 [34 张业务表](DAILY-COLLECTION.md#业务表与数据粒度) 保留名称，另补身份关系、基础字典、内部凭证、运行追踪和经营复盘。六张派生报表的字段另见 [指标字典](METRICS.md)。平台的买家评价用 `sales.reviews`，经营效果复盘用 `operations.reviews`。

**读法示例**　想知道一款商品昨天花了多少广告费，查 [商品广告日报](#marketing-ad_sku_daily) 的 `expense`。按店铺、计划、SKU、统计日和归因口径选可见版本，再按已核币种汇总。51 待接时保留缺口，不能拿计划总额代填。

## 公共字段与约束

以下字段由每张表继承。类型用 PostgreSQL 名称。字段“必填”指合格业务行的最低条件，接口未返回时记录缺口，不能伪造标识。业务上必需而技术上可空的金额或数量一旦缺失，对应指标不可用。

| 字段 | 类型 | 必填 | 含义及赋值 |
|---|---|---|---|
| `store_id` | UUID | 是 | 真实卖家内部键，由受控绑定创建。同账号别名共享，冲突阻断 |
| `run_id` | UUID | 是 | 数据集批次，指向同店 collection_runs。手工确认也创建录入批次 |
| `observed_at` | TIMESTAMPTZ | 是 | 事实实际观察或反馈收到时刻，保留原时区证据 |
| `source_ref` | TEXT | 是 | 脱敏的来源定位，可指请求与页行、凭证行、决定或配置版本 |
| `source_hash` | TEXT | 是 | 规范化来源摘要，用于重放比对，禁止用临时下载链接代替 |
| `recorded_at` | TIMESTAMPTZ | 是 | 此版本实际写入时刻，历史修正不能倒签 |
| `quality` | TEXT | 是 | 行级核验结果 verified、unverified、conflict。整批另按 [质量规则](DATA-QUALITY.md) 判定 |

- 每节的键隐含 `store_id`。普通表主键由店铺、所列键和 `run_id` 合并去重组成，保留历史版本。批次表自身以店铺及 run_id 定位。时点快照含 observed_at，读最近值时按其余维度选观察时刻。键列必填。
- 写入频率跟随表头 WF 编号对应的子任务。全量名单和时点快照按完整轮次发布，日统计按同一窗口保留修订，事件按源号追加，配置与决定按确认生效时间更新。读历史时按 [版本规则](DATABASE.md#写入及历史选择) 限制截止时间。商品内容只在变化时追加，重新回到旧内容也要记新出现时刻。
- 同店外键按身份及有效期关联。商品以 product_id 关联主档，SKU 通过 product_skus 关联。订单、包裹、送仓子单、活动、广告计划和事项分别沿用父级标识。缺父记录保留原始证据和待匹配行，禁止跨店补齐。
- 各表默认按所列业务键和 recorded_at 倒序建查询索引，另按店铺及批次回查。历史修订追加，保留期限、特殊索引和空窗口规则见 [数据库设计](DATABASE.md)。工作流编号对应 [频率与补采](SCHEDULES.md)。
- 各表由 OzonData 导入。collection 的输入由 Workflow 提供，operations 来自负责人记录和 OzonOps，内部成本由采购、物流与财务提供。其余业务来源按 [接口映射](API-MAPPING.md) 编号核实。
- “来源”列的数字指已核本地响应路径，带“待”表示接口或响应结构待核。业务定义、来源补证和派生字段按表内说明办理。所有目标类型均为设计值，未做生产验证。JSONB 仅容纳列明的脱敏结构。
- 金额均为原币精确数，费率保留来源单位，规范化比率以 1 表示 100%。时间戳带时区，日期按来源日历。标识文本不得自动去前导零。可空列无证据时为 NULL。

## 查表索引

- **core**　[卖家主体与订阅](#core-stores) · [仓库](#core-warehouses) · [商品主档](#core-products) · [商品和 SKU 绑定](#core-product_skus) · [评分和商品额度](#core-store_health_daily)
- **collection**　[异步报告](#collection-report_jobs) · [一次数据集批次](#collection-collection_runs) · [一个可定位缺口](#collection-data_quality_issues) · [调度配置发布版](#collection-schedules) · [可查询的数据集版本](#collection-dataset_versions)
- **catalog**　[商品内容版本](#catalog-product_versions) · [内容评分与上架任务](#catalog-product_quality_daily) · [类目属性与候选值](#catalog-category_attributes) · [证书及商品关系](#catalog-certificates) · [价格与费率](#catalog-price_snapshots)
- **sales**　[平台订单](#sales-orders) · [履约包裹](#sales-postings) · [包裹商品行](#sales-posting_items) · [状态事件](#sales-posting_status_history) · [退货事件](#sales-returns) · [买家评价](#sales-reviews) · [问答和会话待办](#sales-service_tasks)
- **inventory**　[时点库存](#inventory-inventory_snapshots) · [仓群供应和风险](#inventory-inventory_analysis_daily) · [仓群映射](#inventory-clusters) · [送仓单与子单](#inventory-supply_orders) · [送仓商品行](#inventory-supply_items) · [异常退回和移除](#inventory-removals) · [内部采购批次](#inventory-purchase_lots)
- **marketing**　[店铺漏斗总量](#marketing-store_metrics_daily) · [SKU 漏斗](#marketing-sku_metrics_daily) · [搜索词和搜索汇总](#marketing-sku_search_queries) · [类目月报词条](#marketing-category_queries) · [营销活动](#marketing-promotions) · [活动商品名单](#marketing-promotion_members) · [买家还价](#marketing-discount_requests) · [广告计划快照](#marketing-ad_campaigns) · [投放成员与出价](#marketing-ad_campaign_products) · [计划日报](#marketing-ad_campaign_daily) · [商品广告日报](#marketing-ad_sku_daily) · [账户实际广告支出](#marketing-ad_expenses) · [预算限制与出价下限](#marketing-ad_limits)
- **finance**　[应计原始记录](#finance-finance_accruals) · [费用类型](#finance-accrual_types) · [逐单费用分配](#finance-finance_allocations) · [账期余额](#finance-finance_balances) · [结算与到账凭证](#finance-settlements) · [采购物流批次费用](#finance-purchase_costs) · [销售行与采购批次关联](#finance-cost_allocations)
- **operations**　[经营目标引用](#operations-business_goals) · [经营规则与阈值](#operations-business_rules) · [商品阶段](#operations-sku_lifecycle) · [负责人决定引用](#operations-decisions) · [一个经营事项或子项](#operations-operation_tasks) · [一次真实业务动作或反馈](#operations-operation_events) · [一次经营试验](#operations-experiments) · [一次效果复盘](#operations-reviews) · [可复用经验](#operations-lessons)

## core

### core-stores

**卖家主体与订阅**　`core.stores` · WF01 · 接口 01

业务键 `seller_key`。用账号绑定核实身份，改别名不换 store_id，禁止用默认币种推断账币。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `seller_key` | TEXT | 是 | 绑定账号标识 | 受控账号绑定 |
| `alias` | TEXT | 是 | 展示别名 | 店铺配置 |
| `name` | TEXT | 否 | 主体简称 | 01 |
| `country` | TEXT | 否 | 注册国 | 01 |
| `premium` | BOOLEAN | 否 | 高级订阅 | 01 |
| `default_currency` | TEXT | 否 | 店铺配置币种 | 01 |

### core-warehouses

**仓库**　`core.warehouses` · WF01 · 接口 04

业务键 `warehouse_id`。按生效版本关联库存，不保存地址和电话。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `warehouse_id` | TEXT | 是 | 仓库号 | 04 |
| `name` | TEXT | 否 | 仓库名 | 04 |
| `kind` | TEXT | 否 | 仓库类型 | 04 |
| `state` | TEXT | 否 | 状态 | 04 |
| `cluster_id` | TEXT | 否 | 仓群号 | 按仓库关联仓群映射 |

### core-products

**商品主档**　`core.products` · WF02 · 接口 06、07

业务键 `product_id`。货号保留前导零，SKU 关系查 product_skus。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `product_id` | TEXT | 是 | 商品编号 | 06、07 |
| `offer_id` | TEXT | 是 | 货号 | 06、07 |
| `name` | TEXT | 否 | 名称 | 07 |
| `category_id` | TEXT | 否 | 类目 | 07 |
| `type_id` | TEXT | 否 | 类型 | 07 |
| `archived` | BOOLEAN | 否 | 已归档 | 06 |
| `created_at` | TIMESTAMPTZ | 否 | 平台创建时刻 | 07 |

### core-product_skus

**商品和 SKU 绑定**　`core.product_skus` · WF02 · 接口 06、07

业务键 `product_id` + `sku`。同店同 SKU 在同一时点匹配多个商品时隔离，不能按当前绑定回填。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `product_id` | TEXT | 是 | 商品编号 | 06、07 |
| `sku` | TEXT | 是 | 平台销售标识 | 06、07 |
| `valid_from` | TIMESTAMPTZ | 是 | 首次确认时刻 | 首次可信绑定时刻 |
| `valid_to` | TIMESTAMPTZ | 否 | 终止时刻 | 明确解绑或换绑时刻 |
| `source_type` | TEXT | 否 | 上架来源 | 待核上架来源 |

### core-store_health_daily

**评分和商品额度**　`core.store_health_daily` · WF01 · 接口 02、03、05

业务键 `business_date` + `metric`。评分、额度和套餐限制分别命名，保存原量纲。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `business_date` | DATE | 是 | 业务日 | 待03 |
| `metric` | TEXT | 是 | 评分项或额度代码 | 待02、待03、待05 |
| `value` | NUMERIC | 否 | 原值 | 待02、待03、待05 |
| `unit` | TEXT | 否 | 计量单位 | 待05 |
| `state` | TEXT | 否 | 状态 | 待02 |

## collection

### collection-report_jobs

**异步报告**　`collection.report_jobs` · WF14、WF17 · 接口 19、20、21、69、70、71、72、73

业务键 `request_key`。已有编号只查询，未知提交结果先核实。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `request_key` | TEXT | 是 | 报告类型及范围指纹 | 待72 |
| `document_id` | TEXT | 否 | 正式报告编号 | 待71 |
| `report_kind` | TEXT | 是 | 报告类型 | 运行记录 |
| `report_code` | TEXT | 否 | 平台任务号 | 待19、待20、待69、待70、待72 |
| `state` | TEXT | 是 | 申请状态 | 待19、待20、待69、待70、待72、待73 |
| `window_from` | DATE | 否 | 起日 | 待71 |
| `window_to` | DATE | 否 | 止日 | 待71 |
| `file_hash` | TEXT | 否 | 文件摘要 | 待21、待73 |

### collection-collection_runs

**一次数据集批次**　`collection.collection_runs` · WF01–WF21

业务键 `run_id`。run_id 在启动前生成，首次执行与重试共用，主动修订另发号。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `workflow_id` | TEXT | 是 | 工作流编号 | 运行记录 |
| `dbos_id` | TEXT | 是 | 执行标识 | 运行记录 |
| `dataset` | TEXT | 是 | 数据集 | 运行记录 |
| `scope_hash` | TEXT | 是 | 范围摘要 | 运行记录 |
| `scheduled_at` | TIMESTAMPTZ | 是 | 计划时刻 | 运行记录 |
| `window_from` | TIMESTAMPTZ | 否 | 窗口起 | 运行记录 |
| `window_to` | TIMESTAMPTZ | 否 | 窗口止 | 运行记录 |
| `parent_run` | UUID | 否 | 原批次 | 运行记录 |
| `status` | TEXT | 是 | 核验状态 | 运行记录 |
| `expected` | BIGINT | 否 | 应有条数 | 运行记录 |
| `received` | BIGINT | 否 | 已获条数 | 运行记录 |
| `pages` | BIGINT | 否 | 页数 | 运行记录 |
| `receipt` | TEXT | 否 | 导入回执 | 运行记录 |
| `published_at` | TIMESTAMPTZ | 否 | 可见时刻 | 运行记录 |

### collection-data_quality_issues

**一个可定位缺口**　`collection.data_quality_issues` · WF01–WF21

业务键 `issue_id`。保留问题历史，验证通过才关闭。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `issue_id` | TEXT | 是 | 质量问题号 | 运行记录 |
| `issue_type` | TEXT | 是 | 问题类型 | 运行记录 |
| `object_key` | TEXT | 是 | 影响对象 | 运行记录 |
| `state` | TEXT | 是 | 处理状态 | 运行记录 |
| `detail` | TEXT | 否 | 脱敏原因 | 运行记录 |
| `retry_at` | TIMESTAMPTZ | 否 | 计划重试 | 运行记录 |
| `resolved_run` | UUID | 否 | 解决批次 | 运行记录 |

### collection-schedules

**调度配置发布版**　`collection.schedules` · WF01–WF21

业务键 `workflow_id` + `schedule_key`。由配置发布生成审计副本，禁止直接修改副本。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `workflow_id` | TEXT | 是 | 工作流编号 | 运行记录 |
| `schedule_key` | TEXT | 是 | 子计划标识 | 运行记录 |
| `expression` | TEXT | 是 | 定时表达式或事件名 | 运行记录 |
| `timezone` | TEXT | 是 | 时区 | 运行记录 |
| `enabled` | BOOLEAN | 是 | 是否生效 | 运行记录 |
| `config_hash` | TEXT | 是 | 配置摘要 | 运行记录 |
| `effective_at` | TIMESTAMPTZ | 是 | 生效时刻 | 运行记录 |

### collection-dataset_versions

**可查询的数据集版本**　`collection.dataset_versions` · WF01–WF21

业务键 `dataset` + `scope_hash` + `run_id`。只在发布事务中追加，按截止点选最新合格版本。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `dataset` | TEXT | 是 | 数据集 | 运行记录 |
| `scope_hash` | TEXT | 是 | 店铺内业务范围摘要 | 运行记录 |
| `published_at` | TIMESTAMPTZ | 是 | 发布时刻 | 运行记录 |
| `result` | TEXT | 是 | 完整或确认空 | 运行记录 |
| `previous_run` | UUID | 否 | 上一有效版本 | 运行记录 |
| `input_runs` | JSONB | 否 | 上游批次及口径版本 | 运行记录 |
| `cutoff` | TIMESTAMPTZ | 否 | 报表查询截止 | 运行记录 |

## catalog

### catalog-product_versions

**商品内容版本**　`catalog.product_versions` · WF02、WF19 · 接口 07、08、09

业务键 `product_id` + `version_hash`。仅保留可追溯素材引用，A→B→A 三次出现分别保留，读时按商品选期末版本。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `product_id` | TEXT | 是 | 商品编号 | 08、09 |
| `version_hash` | TEXT | 是 | 规范化内容摘要 | 内容和图序规范化后生成 |
| `title` | TEXT | 否 | 标题 | 07、08 |
| `description` | TEXT | 否 | 描述 | 待核属性字典中的描述项 |
| `attributes` | JSONB | 否 | 属性及尺寸单位 | 08 |
| `images` | JSONB | 否 | 图序及主图引用 | 09 |
| `status` | TEXT | 否 | 审核状态 | 07 |
| `errors` | JSONB | 否 | 脱敏错误码 | 09 |
| `effective_at` | TIMESTAMPTZ | 否 | 已证实生效时刻 | 生效回执，不能倒推 |

### catalog-product_quality_daily

**内容评分与上架任务**　`catalog.product_quality_daily` · WF16 · 接口 10、11

业务键 `sku` + `business_date` + `check_kind` + `check_key`。任务号来自既有提交记录，未绑定 SKU 时先记质量问题。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 待10 |
| `business_date` | DATE | 是 | 业务日 | 源日历或观察日 |
| `check_kind` | TEXT | 是 | 评分或审核 | 按任务或评分来源分类 |
| `check_key` | TEXT | 是 | 评分组或任务号 | 请求任务号或评分组 |
| `score` | NUMERIC | 否 | 内容分 | 待10 |
| `status` | TEXT | 否 | 审核状态 | 11 |
| `missing` | JSONB | 否 | 缺项和错误码 | 待10、11 |

### catalog-category_attributes

**类目属性与候选值**　`catalog.category_attributes` · WF16 · 接口 12、13

业务键 `category_id` + `type_id` + `attribute_id` + `entry_key`。定义与候选值用不同前缀，按类目刷新。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `category_id` | TEXT | 是 | 类目 | 请求类目 |
| `type_id` | TEXT | 是 | 类型 | 请求商品类型 |
| `attribute_id` | TEXT | 是 | 属性 | 待12 |
| `entry_key` | TEXT | 是 | 定义或字典值标识 | 待13 |
| `label` | TEXT | 否 | 名称 | 待核属性名称 |
| `required` | BOOLEAN | 否 | 必填 | 待12 |
| `value_label` | TEXT | 否 | 候选值 | 待13 |

### catalog-certificates

**证书及商品关系**　`catalog.certificates` · WF16 · 接口 14、15

业务键 `certificate_id` + `subject`。过期状态按查询截止日计算。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `certificate_id` | TEXT | 是 | 证号 | 待14、待15 |
| `subject` | TEXT | 是 | 证书本身或商品标识 | 待15 |
| `state` | TEXT | 否 | 状态 | 待14 |
| `expires_on` | DATE | 否 | 有效期 | 待14 |

### catalog-price_snapshots

**价格与费率**　`catalog.price_snapshots` · WF07、WF08 · 接口 07、22、23、24

业务键 `product_id` + `scheme` + `price_kind` + `context_key` + `observed_at`。按普通、划线、最低、卖家营销、买家展示和活动价拆行，范围未区分用 ALL。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `product_id` | TEXT | 是 | 商品编号 | 22、待23、24 |
| `sku` | TEXT | 否 | 销售标识 | 按有效商品绑定 |
| `scheme` | TEXT | 是 | 履约范围 | 请求履约范围或响应维度 |
| `price_kind` | TEXT | 是 | 价格类型 | 原始价格字段类别 |
| `context_key` | TEXT | 是 | 普通或活动日期范围 | 来源和活动日期 |
| `amount` | NUMERIC | 否 | 单价 | 07、22、待23、24 |
| `currency` | TEXT | 否 | 币种 | 07、22、24 |
| `discount_rate` | NUMERIC | 否 | 折扣比例 | 待23 |
| `indexes` | JSONB | 否 | 价格指数 | 22 |
| `fees` | JSONB | 否 | 费率和单位 | 22 |
| `auto_join` | BOOLEAN | 否 | 自动报名开关 | 22 |

## sales

### sales-orders

**平台订单**　`sales.orders` · WF05、WF18 · 接口 36、37

业务键 `order_id`。从包裹按订单去重，内部标注须有审核依据，不用包裹时间补订单时间。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `order_id` | TEXT | 是 | 订单号 | 36、37 |
| `order_number` | TEXT | 否 | 展示编号 | 36、37 |
| `created_at` | TIMESTAMPTZ | 否 | 订单创建时刻 | 待核订单级时间 |
| `internal_tag` | TEXT | 否 | 内部审核标记 | 内部凭证 |

### sales-postings

**履约包裹**　`sales.postings` · WF05 · 接口 36、37、38、39

业务键 `scheme` + `posting_number`。创建、处理与妥投日分列，缺创建时间的 FBS 只入处理口径。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `scheme` | TEXT | 是 | 履约方式 | 请求履约范围或响应维度 |
| `posting_number` | TEXT | 是 | 包裹号 | 36、37、38、39 |
| `order_id` | TEXT | 否 | 订单号 | 36、37 |
| `status` | TEXT | 否 | 状态 | 36、37 |
| `substatus` | TEXT | 否 | 子状态 | 36、37 |
| `warehouse_id` | TEXT | 否 | 仓库编号 | 36、37 |
| `logistics` | JSONB | 否 | 承运方式与履约信息 | 待核配送与运输字段 |
| `created_at` | TIMESTAMPTZ | 否 | 包裹创建时刻 | 37 |
| `processing_at` | TIMESTAMPTZ | 否 | 处理时刻 | 36 |
| `ship_by` | TIMESTAMPTZ | 否 | 发货期限 | 36 |
| `shipped_at` | TIMESTAMPTZ | 否 | 实际发货时刻 | 待核实际出库事件 |
| `delivered_at` | TIMESTAMPTZ | 否 | 实际妥投 | 38、39 |
| `cancel_reason` | TEXT | 否 | 取消原因 | 38、39 |

### sales-posting_items

**包裹商品行**　`sales.posting_items` · WF05 · 接口 36、37、38、39

业务键 `scheme` + `posting_number` + `line_key`。商品号由有效绑定关联，行金额按已核单价乘件数并注明折扣口径。整包妥投或取消才可据状态取整行件数，部分处理需独立证据。行键不明先隔离。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `scheme` | TEXT | 是 | 履约方式 | 请求履约范围或响应维度 |
| `posting_number` | TEXT | 是 | 包裹号 | 36、37 |
| `line_key` | TEXT | 是 | 平台行号或可核实组合 | 来源行号或确认的明细组合 |
| `line_basis` | TEXT | 是 | 行键推导依据 | 行号来源及推导规则 |
| `sku` | TEXT | 否 | 销售标识 | 36、37 |
| `offer_id` | TEXT | 否 | 货号 | 36、37 |
| `product_id` | TEXT | 否 | 商品编号 | 按当时 SKU 绑定 |
| `quantity` | BIGINT | 否 | 件数 | 36、37 |
| `cancelled_quantity` | BIGINT | 否 | 已确认取消件 | 已核取消明细 |
| `delivered_quantity` | BIGINT | 否 | 已确认妥投件 | 已核妥投明细 |
| `unit_price` | NUMERIC | 否 | 源单价 | 36、37 |
| `line_amount` | NUMERIC | 否 | 行金额 | 核实单价乘件数 |
| `currency` | TEXT | 否 | 币种 | 36、37 |
| `financial` | JSONB | 否 | 脱敏行级费用 | 38、39 |

### sales-posting_status_history

**状态事件**　`sales.posting_status_history` · WF05 · 接口 36、37

业务键 `scheme` + `posting_number` + `event_key`。没有事件时间时，按连续观测识别变化并沿用首次记录。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `scheme` | TEXT | 是 | 履约方式 | 请求履约范围或响应维度 |
| `posting_number` | TEXT | 是 | 包裹号 | 36、37 |
| `event_key` | TEXT | 是 | 事件标识 | 平台事件号或首次变化证据 |
| `status` | TEXT | 是 | 状态 | 36、37 |
| `changed_at` | TIMESTAMPTZ | 否 | 平台事件时刻 | 待核源事件时间 |
| `first_seen_at` | TIMESTAMPTZ | 是 | 首次发现 | 首次状态观测 |

### sales-returns

**退货事件**　`sales.returns` · WF12 · 接口 56

业务键 `return_id`。同包裹同 SKU 可多次退货，退款证据另查。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `return_id` | TEXT | 是 | 退货号 | 56 |
| `posting_number` | TEXT | 否 | 包裹号 | 56 |
| `sku` | TEXT | 否 | 销售标识 | 56 |
| `quantity` | BIGINT | 否 | 退件数 | 56 |
| `reason` | TEXT | 否 | 退货原因 | 56 |
| `status` | TEXT | 否 | 状态 | 56 |
| `return_at` | TIMESTAMPTZ | 否 | 物流退货时刻 | 56 |
| `changed_at` | TIMESTAMPTZ | 否 | 状态变更 | 56 |

### sales-reviews

**买家评价**　`sales.reviews` · WF16 · 接口 57、58

业务键 `review_id`。留分类与脱敏证据，不存姓名和正文。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `review_id` | TEXT | 是 | 评价号 | 待57、待58 |
| `sku` | TEXT | 否 | 销售标识 | 待57 |
| `stars` | BIGINT | 否 | 星级 | 待57 |
| `published_at` | TIMESTAMPTZ | 否 | 发布时间 | 待57 |
| `state` | TEXT | 否 | 处理状态 | 待57 |
| `topics` | JSONB | 否 | 问题类别 | 待58 |

### sales-service_tasks

**问答和会话待办**　`sales.service_tasks` · WF09 · 接口 59、60、61、62

业务键 `kind` + `task_id`。只留处理信息，聊天原文不入库。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `kind` | TEXT | 是 | 问答或会话 | 按业务来源分类 |
| `task_id` | TEXT | 是 | 来源任务号 | 待59、待60、待61、待62 |
| `sku` | TEXT | 否 | 销售标识 | 待59 |
| `unread` | BIGINT | 否 | 未读数 | 待61 |
| `state` | TEXT | 否 | 状态 | 待59 |
| `topics` | JSONB | 否 | 问题类别 | 待60、待62 |

## inventory

### inventory-inventory_snapshots

**时点库存**　`inventory.inventory_snapshots` · WF06 · 接口 29、30、31

业务键 `sku` + `scheme` + `scope_key` + `observed_at`。汇总和分仓互斥选读，缺可售留空。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 29、30、待31 |
| `product_id` | TEXT | 否 | 商品编号 | 29 |
| `scheme` | TEXT | 是 | 履约方式 | 29 |
| `scope_key` | TEXT | 是 | 总量或仓库标识 | 汇总范围或仓库和区域 |
| `warehouse_id` | TEXT | 否 | 仓库号 | 30、待31 |
| `present` | BIGINT | 否 | 在库件 | 29、30、待31 |
| `reserved` | BIGINT | 否 | 预留件 | 29、30、待31 |
| `free_stock` | BIGINT | 否 | 平台可售件 | 30 |

### inventory-inventory_analysis_daily

**仓群供应和风险**　`inventory.inventory_analysis_daily` · WF06、WF15 · 接口 32、33、34

业务键 `sku` + `business_date` + `scope_key` + `source_kind`。各来源分别选版本，不能把在途算可售。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 待32、待33 |
| `business_date` | DATE | 是 | 业务日 | 源日历或观察日 |
| `scope_key` | TEXT | 是 | 仓或区域范围 | 汇总范围或仓库和区域 |
| `source_kind` | TEXT | 是 | 分析来源 | 按分析接口区分 |
| `cluster_id` | TEXT | 否 | 仓群号 | 待34 |
| `available` | BIGINT | 否 | 可售件 | 待32 |
| `inbound` | BIGINT | 否 | 在途件 | 待32 |
| `awaiting` | BIGINT | 否 | 待入库件 | 待32 |
| `damaged` | BIGINT | 否 | 残次件 | 待32 |
| `returning` | BIGINT | 否 | 退回件 | 待32 |
| `risk` | JSONB | 否 | 临期滞销断货信号 | 待32 |
| `turnover_days` | NUMERIC | 否 | 周转天数 | 待33 |
| `local_share` | NUMERIC | 否 | 本地化比例 | 待34 |
| `suggested_units` | BIGINT | 否 | 建议补货件 | 待34 |

### inventory-clusters

**仓群映射**　`inventory.clusters` · WF15 · 接口 35

业务键 `cluster_id` + `warehouse_id`。按仓库号关联，映射不明确标缺口。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `cluster_id` | TEXT | 是 | 仓群编号 | 待35 |
| `warehouse_id` | TEXT | 是 | 仓库编号 | 待35 |
| `name` | TEXT | 否 | 区域名称 | 待35 |

### inventory-supply_orders

**送仓单与子单**　`inventory.supply_orders` · WF13 · 接口 40、41、43、44

业务键 `supply_order_id` + `subject`。主单与子单分别记录，子单与包按对应关系展开。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `supply_order_id` | TEXT | 是 | 送仓单号 | 40、41 |
| `subject` | TEXT | 是 | 主单或子单标识 | 单据层级和子单号 |
| `supply_id` | TEXT | 否 | 子单号 | 41、待44 |
| `bundle_id` | TEXT | 否 | 商品包 | 41 |
| `warehouse_id` | TEXT | 否 | 目的仓 | 41 |
| `state` | TEXT | 否 | 状态 | 41 |
| `updated_at` | TIMESTAMPTZ | 否 | 平台更新 | 41 |
| `timeslot` | JSONB | 否 | 预约及限制 | 待43 |
| `exceptions` | JSONB | 否 | 异常代码 | 待44 |

### inventory-supply_items

**送仓商品行**　`inventory.supply_items` · WF13 · 接口 42

业务键 `supply_id` + `bundle_id` + `line_key`。核对包完整性，申报量不代表实收。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `supply_id` | TEXT | 是 | 子单号 | 上游子单 |
| `bundle_id` | TEXT | 是 | 包号 | 子单绑定的请求包号 |
| `line_key` | TEXT | 是 | 商品行标识 | 来源行号或确认的明细组合 |
| `sku` | TEXT | 是 | 销售标识 | 42 |
| `offer_id` | TEXT | 否 | 货号 | 42 |
| `quantity` | BIGINT | 否 | 申报件数 | 42 |

### inventory-removals

**异常退回和移除**　`inventory.removals` · WF13 · 接口 45、46

业务键 `origin` + `removal_id` + `line_key`。同款不同来源分别留存。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `origin` | TEXT | 是 | 送仓或库存 | 按退回接口分类 |
| `removal_id` | TEXT | 是 | 单号 | 待45、待46 |
| `line_key` | TEXT | 是 | 明细标识 | 来源行号或确认的明细组合 |
| `sku` | TEXT | 否 | 销售标识 | 待45、待46 |
| `quantity` | BIGINT | 否 | 件数 | 待45、待46 |
| `state` | TEXT | 否 | 处置状态 | 待45、待46 |

### inventory-purchase_lots

**内部采购批次**　`inventory.purchase_lots` · WF18

业务键 `lot_id` + `sku`。以采购物流凭证为准，与送仓单分开。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `lot_id` | TEXT | 是 | 采购批次 | 内部凭证 |
| `sku` | TEXT | 是 | 销售标识 | 内部凭证 |
| `ordered` | BIGINT | 否 | 采购件 | 内部凭证 |
| `in_transit` | BIGINT | 否 | 在途件 | 内部凭证 |
| `received` | BIGINT | 否 | 已收件 | 内部凭证 |
| `expected_on` | DATE | 否 | 预计到货 | 内部凭证 |

## marketing

### marketing-store_metrics_daily

**店铺漏斗总量**　`marketing.store_metrics_daily` · WF03、WF04 · 接口 16

业务键 `window_from` + `window_to` + `metric`。日与跨日窗口分开，取来源 totals，不能累加访客。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `window_from` | DATE | 是 | 首日 | 请求窗口首日 |
| `window_to` | DATE | 是 | 末日 | 请求窗口末日 |
| `metric` | TEXT | 是 | 指标码 | 待16 |
| `value` | NUMERIC | 否 | 指标值 | 待16 |
| `unit` | TEXT | 是 | 人次件或金额 | 待核来源量纲 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |
| `closed` | BOOLEAN | 否 | 是否闭日 | 按日界与窗口推导 |

### marketing-sku_metrics_daily

**SKU 漏斗**　`marketing.sku_metrics_daily` · WF03、WF04 · 接口 16

业务键 `sku` + `window_from` + `window_to` + `metric`。按相同指标组次序解码，跨组按维度关联。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 待16 |
| `window_from` | DATE | 是 | 首日 | 请求窗口首日 |
| `window_to` | DATE | 是 | 末日 | 请求窗口末日 |
| `metric` | TEXT | 是 | 指标码 | 待16 |
| `value` | NUMERIC | 否 | 指标值 | 待16 |
| `unit` | TEXT | 是 | 指标单位 | 待核来源量纲 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |
| `closed` | BOOLEAN | 否 | 是否闭日 | 按日界与窗口推导 |

### marketing-sku_search_queries

**搜索词和搜索汇总**　`marketing.sku_search_queries` · WF17 · 接口 17、18

业务键 `sku` + `window_from` + `window_to` + `query_key` + `sort_key`。汇总与词行分开，最多十五词不代表全部。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 待17、待18 |
| `window_from` | DATE | 是 | 首日 | 请求窗口首日 |
| `window_to` | DATE | 是 | 末日 | 请求窗口末日 |
| `query_key` | TEXT | 是 | 总计或搜索词标识 | 汇总标记或原词键 |
| `sort_key` | TEXT | 是 | 排序口径 | 请求排序 |
| `query` | TEXT | 否 | 搜索词 | 待18 |
| `users` | BIGINT | 否 | 搜索人数 | 待17 |
| `viewers` | BIGINT | 否 | 浏览人数 | 待17 |
| `rank` | NUMERIC | 否 | 位置 | 待17、待18 |
| `orders` | BIGINT | 否 | 订单数 | 待18 |
| `gmv` | NUMERIC | 否 | 销售额 | 待17、待18 |
| `currency` | TEXT | 否 | 币种 | 待18 |
| `truncated` | BOOLEAN | 否 | 是否截断 | 页数和来源上限判断 |

### marketing-category_queries

**类目月报词条**　`marketing.category_queries` · WF17 · 接口 21

业务键 `category_id` + `month` + `query`。文件验真后入库，保留来源月份。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `category_id` | TEXT | 是 | 类目 | 待21 |
| `month` | DATE | 是 | 月初日期 | 待21 |
| `query` | TEXT | 是 | 热词 | 待21 |
| `rank` | NUMERIC | 否 | 榜位 | 待21 |
| `searches` | BIGINT | 否 | 搜索量 | 待21 |
| `report_code` | TEXT | 是 | 报表号 | 关联报告回执 |

### marketing-promotions

**营销活动**　`marketing.promotions` · WF08 · 接口 25

业务键 `action_id`。查询到的参与情况仅代表观察时点。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `action_id` | TEXT | 是 | 活动号 | 25 |
| `title` | TEXT | 否 | 名称 | 25 |
| `starts_at` | TIMESTAMPTZ | 否 | 起始 | 25 |
| `ends_at` | TIMESTAMPTZ | 否 | 结束 | 25 |
| `joined` | BOOLEAN | 否 | 参与情况 | 25 |
| `auto_dates` | JSONB | 否 | 拟加入日期 | 25 |

### marketing-promotion_members

**活动商品名单**　`marketing.promotion_members` · WF08 · 接口 24、26、27

业务键 `action_id` + `product_id` + `list_kind` + `date_key` + `observed_at`。自动名单逐日期查，不认定已加入。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `action_id` | TEXT | 是 | 活动号 | 活动清单及请求 |
| `product_id` | TEXT | 是 | 商品编号 | 24、26、27 |
| `list_kind` | TEXT | 是 | 成员候选或自动加入 | 按名单接口区分 |
| `date_key` | TEXT | 是 | 计划日期或无日期标记 | 自动加入请求日期或无日期 |
| `action_price` | NUMERIC | 否 | 活动价 | 24、26、27 |
| `cap` | NUMERIC | 否 | 限价 | 26 |
| `currency` | TEXT | 否 | 币种 | 24、26、27 |
| `stock` | BIGINT | 否 | 活动库存 | 26 |
| `quantity` | BIGINT | 否 | 拟加入量 | 24 |

### marketing-discount_requests

**买家还价**　`marketing.discount_requests` · WF09 · 接口 28

业务键 `request_id`。只记录已见状态，不自动接受。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `request_id` | TEXT | 是 | 申请号 | 待28 |
| `sku` | TEXT | 否 | 销售标识 | 待28 |
| `price` | NUMERIC | 否 | 还价 | 待28 |
| `currency` | TEXT | 否 | 币种 | 待28 |
| `quantity` | BIGINT | 否 | 件数 | 待28 |
| `state` | TEXT | 否 | 处理状态 | 待28 |
| `submitted_at` | TIMESTAMPTZ | 否 | 申请时刻 | 待28 |
| `deadline_at` | TIMESTAMPTZ | 否 | 截止时刻 | 待28 |
| `handled_at` | TIMESTAMPTZ | 否 | 处理时刻 | 待28 |

### marketing-ad_campaigns

**广告计划快照**　`marketing.ad_campaigns` · WF10 · 接口 47

业务键 `campaign_id` + `observed_at`。原单位未核实不换算，预算只保存在计划层。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `campaign_id` | TEXT | 是 | 计划号 | 47 |
| `title` | TEXT | 否 | 名称 | 47 |
| `state` | TEXT | 否 | 状态 | 47 |
| `payment_type` | TEXT | 否 | 计费方式 | 47 |
| `placement` | JSONB | 否 | 投放位 | 47 |
| `strategy` | TEXT | 否 | 策略 | 47 |
| `daily_budget` | NUMERIC | 否 | 日预算 | 47 |
| `weekly_budget` | NUMERIC | 否 | 周预算 | 47 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |
| `amount_unit` | TEXT | 否 | 原金额单位 | 待核金额缩放单位 |

### marketing-ad_campaign_products

**投放成员与出价**　`marketing.ad_campaign_products` · WF10 · 接口 48、49

业务键 `campaign_id` + `sku` + `observed_at`。对象号单独核实，当前成员不回填历史。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `campaign_id` | TEXT | 是 | 计划号 | 请求计划号 |
| `sku` | TEXT | 是 | 销售标识 | 48 |
| `bid` | NUMERIC | 否 | 出价 | 48 |
| `amount_unit` | TEXT | 否 | 原金额单位 | 待核金额缩放单位 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |
| `object_id` | TEXT | 否 | 投放对象号 | 49 |
| `membership` | TEXT | 否 | 检查状态 | 计划成员与对象交叉核验 |

### marketing-ad_campaign_daily

**计划日报**　`marketing.ad_campaign_daily` · WF11 · 接口 50、53

业务键 `campaign_id` + `business_date` + `attribution_basis`。同计划同日同口径只计一次，商品推广报表作交叉核对。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `campaign_id` | TEXT | 是 | 计划号 | 待50、待53 |
| `business_date` | DATE | 是 | 统计日 | 待50、待53 |
| `attribution_basis` | TEXT | 是 | 归因口径 | 核准的归因窗口与模型 |
| `views` | BIGINT | 否 | 曝光 | 待50 |
| `clicks` | BIGINT | 否 | 点击 | 待50 |
| `expense` | NUMERIC | 否 | 花费 | 待50、待53 |
| `orders` | BIGINT | 否 | 归因单 | 待50、待53 |
| `sales` | NUMERIC | 否 | 归因销售额 | 待50 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |

### marketing-ad_sku_daily

**商品广告日报**　`marketing.ad_sku_daily` · WF11 · 接口 51

业务键 `campaign_id` + `sku` + `business_date` + `attribution_basis`。优先昨日，保留迟到修订，直接与同款分列。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `campaign_id` | TEXT | 是 | 计划号 | 待51 |
| `sku` | TEXT | 是 | 销售标识 | 待51 |
| `business_date` | DATE | 是 | 统计日 | 待51 |
| `attribution_basis` | TEXT | 是 | 归因口径 | 核准的归因窗口与模型 |
| `views` | BIGINT | 否 | 曝光 | 待51 |
| `clicks` | BIGINT | 否 | 点击 | 待51 |
| `expense` | NUMERIC | 否 | 花费 | 待51 |
| `avg_cpc` | NUMERIC | 否 | 平台平均点击成本 | 待51 |
| `to_cart` | BIGINT | 否 | 加购 | 待51 |
| `orders` | BIGINT | 否 | 直接归因单 | 待51 |
| `sales` | NUMERIC | 否 | 直接归因销售额 | 待51 |
| `model_orders` | BIGINT | 否 | 同款归因单 | 待51 |
| `model_sales` | NUMERIC | 否 | 同款归因金额 | 待51 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |
| `source_rates` | JSONB | 否 | 平台CTR和DRR及单位 | 待51 |

### marketing-ad_expenses

**账户实际广告支出**　`marketing.ad_expenses` · WF11 · 接口 52

业务键 `business_date` + `account_key` + `line_key`。与计划统计对账，不相加。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `business_date` | DATE | 是 | 统计日 | 待52 |
| `account_key` | TEXT | 是 | 广告账户 | 广告账户绑定 |
| `line_key` | TEXT | 是 | 结算明细标识 | 来源行号或确认的明细组合 |
| `cash` | NUMERIC | 否 | 资金支付 | 待52 |
| `bonus` | NUMERIC | 否 | 奖励金 | 待52 |
| `expense` | NUMERIC | 否 | 总支出 | 待52 |
| `currency` | TEXT | 否 | 币种 | 待核来源币种证据 |

### marketing-ad_limits

**预算限制与出价下限**　`marketing.ad_limits` · WF10 · 接口 54、55

业务键 `scope_key` + `limit_kind`。配置值不代表实际出价。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `scope_key` | TEXT | 是 | 账户或商品范围 | 待54、待55 |
| `limit_kind` | TEXT | 是 | 配置类型 | 待54 |
| `value` | NUMERIC | 否 | 原值 | 待54、待55 |
| `unit` | TEXT | 否 | 计量单位 | 待核来源量纲 |
| `currency` | TEXT | 否 | 币种 | 待55 |

## finance

### finance-finance_accruals

**应计原始记录**　`finance.finance_accruals` · WF14 · 接口 63

业务键 `source_date` + `accrual_id`。日账保留原符号，未知科目刷新字典。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `source_date` | DATE | 是 | 源日期 | 63 |
| `accrual_id` | TEXT | 是 | 应计号 | 63 |
| `category` | TEXT | 否 | 费用类别 | 63 |
| `amount` | NUMERIC | 否 | 带符号原额 | 63 |
| `currency` | TEXT | 否 | 币种 | 63 |
| `posting_number` | TEXT | 否 | 包裹号 | 待核逐单关联证据 |

### finance-accrual_types

**费用类型**　`finance.accrual_types` · WF14 · 接口 65

业务键 `type_id`。不按名称猜收支。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `type_id` | TEXT | 是 | 类型码 | 65 |
| `name` | TEXT | 否 | 名称 | 65 |
| `direction` | TEXT | 否 | 核对后的方向 | 财务已确认的科目规则 |

### finance-finance_allocations

**逐单费用分配**　`finance.finance_allocations` · WF14 · 接口 64

业务键 `accrual_id` + `fee_key` + `target_key`。按应计与币种核差额，缺量保留金额。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `accrual_id` | TEXT | 是 | 应计号 | 待64 |
| `fee_key` | TEXT | 是 | 原子费用标识 | 待64 |
| `target_key` | TEXT | 是 | 目标行或未分摊 | 商品行键或未分摊标记 |
| `posting_number` | TEXT | 否 | 包裹号 | 待64 |
| `line_key` | TEXT | 否 | 商品行 | 来源行号或确认的明细组合 |
| `sku` | TEXT | 否 | 销售标识 | 待64 |
| `amount` | NUMERIC | 否 | 分配额 | 待64 |
| `currency` | TEXT | 否 | 币种 | 待64 |
| `method` | TEXT | 否 | 分摊依据 | 已核分摊规则 |

### finance-finance_balances

**账期余额**　`finance.finance_balances` · WF14 · 接口 66

业务键 `period_from` + `period_to` + `currency`。按同币种相邻账期核对，禁止拆作单日值。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `period_from` | DATE | 是 | 期初日 | 待66 |
| `period_to` | DATE | 是 | 期末日 | 待66 |
| `currency` | TEXT | 是 | 币种 | 待66 |
| `opening` | NUMERIC | 否 | 期初 | 待66 |
| `closing` | NUMERIC | 否 | 期末 | 待66 |
| `accrued` | NUMERIC | 否 | 应计 | 待66 |
| `paid` | NUMERIC | 否 | 付款 | 待66 |
| `income` | NUMERIC | 否 | 收入 | 待66 |
| `expense` | NUMERIC | 否 | 支出 | 待66 |
| `report_code` | TEXT | 否 | 报告号 | 关联报告回执 |

### finance-settlements

**结算与到账凭证**　`finance.settlements` · WF14、WF18 · 接口 67、68、69、70、73

业务键 `kind` + `document_id` + `line_key`。按凭证类型核对，应计和到账不相加。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `kind` | TEXT | 是 | 实现销售买断赔偿冲回结算或到账 | 按业务来源分类 |
| `document_id` | TEXT | 是 | 凭证号 | 待68、待69、待70 |
| `line_key` | TEXT | 是 | 明细行 | 来源行号或确认的明细组合 |
| `posting_number` | TEXT | 否 | 包裹号 | 待73 |
| `sku` | TEXT | 否 | 销售标识 | 待68 |
| `value_date` | DATE | 否 | 记账日 | 待67 |
| `amount` | NUMERIC | 否 | 带符号金额 | 待67、待68、待69、待70、待73 |
| `currency` | TEXT | 否 | 币种 | 待67、待73 |
| `report_code` | TEXT | 否 | 报告号 | 关联报告回执 |

### finance-purchase_costs

**采购物流批次费用**　`finance.purchase_costs` · WF18

业务键 `sku` + `lot_id` + `cost_kind` + `voucher_line`。使用凭证和确认的分摊法，缺批次对应留缺口。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 内部凭证 |
| `lot_id` | TEXT | 是 | 采购批次 | 内部凭证 |
| `cost_kind` | TEXT | 是 | 采购包装头程关税仓储等 | 内部凭证 |
| `voucher_line` | TEXT | 是 | 凭证行 | 内部凭证 |
| `amount` | NUMERIC | 否 | 原币总额 | 内部凭证 |
| `currency` | TEXT | 是 | 币种 | 内部凭证 |
| `quantity` | BIGINT | 否 | 分摊件数 | 内部凭证 |
| `rate` | NUMERIC | 否 | 一单位原币兑换目标币 | 内部凭证 |
| `target_currency` | TEXT | 否 | 目标币 | 内部凭证 |
| `rate_date` | DATE | 否 | 汇率日 | 内部凭证 |
| `rate_source` | TEXT | 否 | 汇率来源 | 内部凭证 |
| `allocation` | TEXT | 否 | 分摊方法 | 内部凭证 |
| `valid_from` | DATE | 是 | 生效日 | 内部凭证 |

### finance-cost_allocations

**销售行与采购批次关联**　`finance.cost_allocations` · WF18

业务键 `scheme` + `posting_number` + `line_key` + `lot_id`。多批次按已核件数拆分，未确认不指定先进先出。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `scheme` | TEXT | 是 | 履约方式 | 内部凭证 |
| `posting_number` | TEXT | 是 | 包裹号 | 内部凭证 |
| `line_key` | TEXT | 是 | 商品行 | 内部凭证 |
| `lot_id` | TEXT | 是 | 采购批次 | 内部凭证 |
| `sku` | TEXT | 是 | 销售标识 | 内部凭证 |
| `quantity` | BIGINT | 否 | 分配件数 | 内部凭证 |
| `basis` | TEXT | 是 | 核对凭证 | 内部凭证 |

## operations

### operations-business_goals

**经营目标引用**　`operations.business_goals` · WF19

业务键 `goal_id`。由负责人确认，保留来源和目标版本。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `goal_id` | TEXT | 是 | 目标编号 | 经营记录 |
| `subject` | TEXT | 是 | 适用对象 | 经营记录 |
| `metric` | TEXT | 是 | 目标指标 | 经营记录 |
| `target` | NUMERIC | 否 | 目标值 | 经营记录 |
| `unit` | TEXT | 否 | 单位 | 经营记录 |
| `owner` | TEXT | 是 | 责任角色 | 经营记录 |
| `valid_from` | TIMESTAMPTZ | 是 | 生效 | 经营记录 |
| `valid_to` | TIMESTAMPTZ | 否 | 失效 | 经营记录 |

### operations-business_rules

**经营规则与阈值**　`operations.business_rules` · WF19

业务键 `rule_id`。缺阈值只出事实，同层冲突待确认。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `rule_id` | TEXT | 是 | 规则编号 | 经营记录 |
| `scope` | TEXT | 是 | 店铺类目或商品 | 经营记录 |
| `metric` | TEXT | 是 | 指标 | 经营记录 |
| `comparison` | TEXT | 是 | 比较符 | 经营记录 |
| `threshold` | NUMERIC | 否 | 阈值 | 经营记录 |
| `unit` | TEXT | 否 | 单位 | 经营记录 |
| `valid_from` | TIMESTAMPTZ | 是 | 生效 | 经营记录 |
| `valid_to` | TIMESTAMPTZ | 否 | 失效 | 经营记录 |
| `approved_by` | TEXT | 是 | 确认人 | 经营记录 |

### operations-sku_lifecycle

**商品阶段**　`operations.sku_lifecycle` · WF19

业务键 `sku`。仅确认后变更，判断依据见决定。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `sku` | TEXT | 是 | 销售标识 | 经营记录 |
| `stage` | TEXT | 是 | 已确认阶段 | 经营记录 |
| `since` | TIMESTAMPTZ | 是 | 生效时刻 | 经营记录 |
| `decision_id` | TEXT | 否 | 决定号 | 经营记录 |
| `next_review_at` | TIMESTAMPTZ | 否 | 复查时刻 | 经营记录 |

### operations-decisions

**负责人决定引用**　`operations.decisions` · WF19

业务键 `decision_id`。以确认原文定位为准，更改追加新决定，不产生执行授权。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `decision_id` | TEXT | 是 | 决定号 | 经营记录 |
| `case_id` | TEXT | 是 | 事项主号 | 经营记录 |
| `subject` | TEXT | 是 | 对象 | 经营记录 |
| `goal_id` | TEXT | 否 | 目标号 | 经营记录 |
| `decision` | TEXT | 是 | 决定内容 | 经营记录 |
| `decided_by` | TEXT | 是 | 决定人 | 经营记录 |
| `decided_at` | TIMESTAMPTZ | 是 | 决定时间 | 经营记录 |
| `effective_at` | TIMESTAMPTZ | 是 | 生效 | 经营记录 |
| `constraints` | JSONB | 否 | 范围预算单位和期限 | 经营记录 |
| `supersedes` | TEXT | 否 | 被修订决定号 | 经营记录 |
| `evidence_cutoff` | TIMESTAMPTZ | 是 | 依据截止 | 经营记录 |

### operations-operation_tasks

**一个经营事项或子项**　`operations.operation_tasks` · WF19、WF20

业务键 `case_id` + `item_key`。未结问题沿用编号，按子项回读。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `case_id` | TEXT | 是 | 主号 | 经营记录 |
| `item_key` | TEXT | 是 | 子项号 | 经营记录 |
| `subject` | TEXT | 是 | 对象 | 经营记录 |
| `question` | TEXT | 是 | 问题 | 经营记录 |
| `owner` | TEXT | 是 | 责任角色 | 经营记录 |
| `state` | TEXT | 是 | 状态 | 经营记录 |
| `due_at` | TIMESTAMPTZ | 否 | 到期 | 经营记录 |
| `decision_id` | TEXT | 否 | 关联决定 | 经营记录 |
| `priority` | TEXT | 否 | 优先级 | 经营记录 |
| `evidence_cutoff` | TIMESTAMPTZ | 是 | 依据截止 | 经营记录 |

### operations-operation_events

**一次真实业务动作或反馈**　`operations.operation_events` · WF19

业务键 `event_id`。仅追加，接收时间取 observed_at，授权与执行分记。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `event_id` | TEXT | 是 | 稳定事件号 | 经营记录 |
| `case_id` | TEXT | 是 | 主号 | 经营记录 |
| `item_key` | TEXT | 是 | 子项号 | 经营记录 |
| `event_type` | TEXT | 是 | 事件类别 | 经营记录 |
| `decision_id` | TEXT | 否 | 决定号 | 经营记录 |
| `actor` | TEXT | 是 | 操作者 | 经营记录 |
| `occurred_at` | TIMESTAMPTZ | 是 | 发生时间 | 经营记录 |
| `before_value` | JSONB | 否 | 调整前 | 经营记录 |
| `after_value` | JSONB | 否 | 调整后 | 经营记录 |
| `authorization_ref` | TEXT | 否 | 独立授权回执 | 经营记录 |
| `verification` | TEXT | 否 | 核验状态 | 经营记录 |
| `corrects` | TEXT | 否 | 原事件号 | 经营记录 |

### operations-experiments

**一次经营试验**　`operations.experiments` · WF19

业务键 `experiment_id`。以回读生效时点开始观察。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `experiment_id` | TEXT | 是 | 试验号 | 经营记录 |
| `case_id` | TEXT | 是 | 主号 | 经营记录 |
| `subject` | TEXT | 是 | 对象 | 经营记录 |
| `metric` | TEXT | 是 | 判断指标 | 经营记录 |
| `baseline` | JSONB | 否 | 基线窗口和值 | 经营记录 |
| `start_at` | TIMESTAMPTZ | 否 | 生效时刻 | 经营记录 |
| `end_at` | TIMESTAMPTZ | 否 | 观察截止 | 经营记录 |
| `conditions` | JSONB | 否 | 停止条件和干扰因素 | 经营记录 |

### operations-reviews

**一次效果复盘**　`operations.reviews` · WF19、WF20

业务键 `case_id` + `review_id`。按相同窗口和口径复查，证据不足时不推断因果。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `case_id` | TEXT | 是 | 主号 | 经营记录 |
| `review_id` | TEXT | 是 | 复盘号 | 经营记录 |
| `experiment_id` | TEXT | 否 | 试验号 | 经营记录 |
| `cutoff` | TIMESTAMPTZ | 是 | 数据截止 | 经营记录 |
| `window_from` | DATE | 否 | 首日 | 经营记录 |
| `window_to` | DATE | 否 | 末日 | 经营记录 |
| `conclusion` | TEXT | 是 | 结论 | 经营记录 |
| `comparisons` | JSONB | 否 | 对比与覆盖 | 经营记录 |
| `confounders` | JSONB | 否 | 干扰因素 | 经营记录 |
| `next_at` | TIMESTAMPTZ | 否 | 再查时刻 | 经营记录 |

### operations-lessons

**可复用经验**　`operations.lessons` · WF19

业务键 `lesson_id`。保留反例与失效修订，经验不自动变成规则。

| 字段 | 类型 | 必填 | 定义 | 来源 |
|---|---|---|---|---|
| `lesson_id` | TEXT | 是 | 经验号 | 经营记录 |
| `review_id` | TEXT | 是 | 复盘号 | 经营记录 |
| `case_id` | TEXT | 是 | 主号 | 经营记录 |
| `scope` | TEXT | 是 | 适用范围 | 经营记录 |
| `finding` | TEXT | 是 | 经验 | 经营记录 |
| `counterexample` | TEXT | 否 | 反例 | 经营记录 |
| `state` | TEXT | 是 | 草案或已确认 | 经营记录 |
