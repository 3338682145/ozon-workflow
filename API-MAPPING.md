# 接口到 PostgreSQL 的字段映射

沿用 [CLI 对照](CLI-COVERAGE.md) 的编号。查某个字段时，先按 [字段字典](DATA-DICTIONARY.md) 找表名，再在本页搜索表名。下列映射是新库设计。接口可调用、响应结构已知、数据已入库和日报可见分别验收。

## 读表方法

- “契约”取自 工作区快照 中操作的 HTTP 200 响应。每个箭头表示源字段到目标字段，数组按项目展开。源对象还要按备注转换、校验和脱敏。路径相对平台响应体，CLI 专用命令的投影需另做适配。没有实店核验标记。
- “待验”给出采集语义和目标列。需补真实请求、响应路径、单位、可空性及末页样本。50 有入口但契约缺少日报行。其余待验接口的开发分组见 [优先级清单](CLI-COVERAGE.md#优先级与-pr-拆分)。
- 操作 ID 下的参数是本地契约给出的顶层候选参数，专用网关会再限制。通用调用默认单页，自动翻页能力看 CLI 对照。所有行通过 run_id 关联店铺、来源、时点、窗口及校验结果。
- 本页列业务映射和关键字段，完整目标列在字典。未列源路径的扩展列须补证后才能发布。请求中回填的标识须与批次一致。创建报告需单独授权，轮询和下载不能自动重复创建。


## 店铺与仓库

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 01 | `POST /v1/seller/info`<br>P0 · WF01 | `SellerAPI_SellerInfo`<br>通用 | 契约<br>[`core.stores`](DATA-DICTIONARY.md#core-stores)<br>`company.name` → `name`<br>`company.country` → `country`<br>`subscription.is_premium` → `premium`<br>`company.currency` → `default_currency` | 真实卖家键来自绑定校验，不能从简称推断 |
| 02 | `POST /v1/rating/summary`<br>P0 · WF01 | 待接 · A6 | 待验 · 店铺评分、风险状态<br>[`core.store_health_daily`](DATA-DICTIONARY.md#core-store_health_daily)<br>`metric`<br>`value`<br>`state` | 按评分项拆行 |
| 03 | `POST /v1/rating/history`<br>P1 · WF01 | 待接 · B9 | 待验 · 评分项、历史日期和原值<br>[`core.store_health_daily`](DATA-DICTIONARY.md#core-store_health_daily)<br>`business_date`<br>`metric`<br>`value` | 日期按源日历 |
| 04 | `POST /v2/warehouse/list`<br>P1 · WF01 | `WarehouseListV2`<br>通用＋翻页<br>cursor、limit、warehouse_ids | 契约<br>[`core.warehouses`](DATA-DICTIONARY.md#core-warehouses)<br>`warehouses[].warehouse_id` → `warehouse_id`<br>`warehouses[].name` → `name`<br>`warehouses[].warehouse_type` → `kind`<br>`warehouses[].status` → `state` | cursor 到 has_next 为假 |
| 05 | `POST /v4/product/info/limit`<br>P2 · WF01 | 待接 · C1 | 待验 · 商品额度、剩余量及周期<br>[`core.store_health_daily`](DATA-DICTIONARY.md#core-store_health_daily)<br>`metric`<br>`value`<br>`unit` | 区分新增和更新额度 |

## 商品与资质

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 06 | `POST /v3/product/list`<br>P0 · WF02 | `ProductAPI_GetProductList`<br>通用＋翻页<br>filter、last_id、limit | 契约<br>[`core.products`](DATA-DICTIONARY.md#core-products)<br>`result.items[].product_id` → `product_id`<br>`result.items[].offer_id` → `offer_id`<br>`result.items[].archived` → `archived`<br>[`core.product_skus`](DATA-DICTIONARY.md#core-product_skus)<br>`result.items[].product_id` → `product_id`<br>`result.items[].sku` → `sku` | last_id 翻页并核对总数与归档范围 |
| 07 | `POST /v3/product/info/list`<br>P0 · WF02、WF07 | `ProductAPI_GetProductInfoList`<br>通用<br>offer_id、product_id、sku | 契约<br>[`core.products`](DATA-DICTIONARY.md#core-products)<br>`items[].id` → `product_id`<br>`items[].offer_id` → `offer_id`<br>`items[].name` → `name`<br>`items[].description_category_id` → `category_id`<br>`items[].type_id` → `type_id`<br>`items[].created_at` → `created_at`<br>[`core.product_skus`](DATA-DICTIONARY.md#core-product_skus)<br>`items[].id` → `product_id`<br>`items[].sku` → `sku`<br>[`catalog.product_versions`](DATA-DICTIONARY.md#catalog-product_versions)<br>`items[].name` → `title`<br>`items[].statuses.status` → `status`<br>[`catalog.price_snapshots`](DATA-DICTIONARY.md#catalog-price_snapshots)<br>`items[].price` → `amount`<br>`items[].currency_code` → `currency` | 同类标识分批，兼查 items[].sources[].sku 全部绑定，价格仅交叉核对 |
| 08 | `POST /v4/product/info/attributes`<br>P1 · WF02 | `ProductAPI_GetProductAttributesV4`<br>通用＋翻页<br>filter、last_id、limit、sort_by、sort_dir | 契约<br>[`catalog.product_versions`](DATA-DICTIONARY.md#catalog-product_versions)<br>`result[].id` → `product_id`<br>`result[].name` → `title`<br>`result[].attributes` → `attributes` | 合并尺寸单位及富文本，按 last_id 续查 |
| 09 | `POST /v2/product/pictures/info`<br>P1 · WF02 | `ProductAPI_ProductInfoPicturesV2`<br>通用<br>product_id | 契约<br>[`catalog.product_versions`](DATA-DICTIONARY.md#catalog-product_versions)<br>`items[].product_id` → `product_id`<br>`items[].photo` → `images`<br>`items[].errors` → `errors` | 主图另取 primary_photo，错误只留代码 |
| 10 | `POST /v1/product/rating-by-sku`<br>P1 · WF16 | 待接 · B9 | 待验 · SKU、内容分和缺项<br>[`catalog.product_quality_daily`](DATA-DICTIONARY.md#catalog-product_quality_daily)<br>`sku`<br>`score`<br>`missing` | 评分组分别保存 |
| 11 | `POST /v1/product/import/info`<br>P1 · WF16 | `ProductAPI_GetImportProductsInfo`<br>通用<br>task_id | 契约<br>[`catalog.product_quality_daily`](DATA-DICTIONARY.md#catalog-product_quality_daily)<br>`result.items[].status` → `status`<br>`result.items[].errors` → `missing` | task_id 取自请求，按 product_id 或货号绑定 SKU |
| 12 | `POST /v1/description-category/attribute`<br>P2 · WF16 | 待接 · C1 | 待验 · 属性、必填标志<br>[`catalog.category_attributes`](DATA-DICTIONARY.md#catalog-category_attributes)<br>`attribute_id`<br>`required` | 按类目和类型刷新 |
| 13 | `POST /v1/description-category/attribute/values`<br>P2 · WF16 | 待接 · C1 | 待验 · 字典值标识及名称<br>[`catalog.category_attributes`](DATA-DICTIONARY.md#catalog-category_attributes)<br>`entry_key`<br>`value_label` | 用 last_value_id 检查续查进度 |
| 14 | `POST /v1/product/certificate/list`<br>P2 · WF16 | 待接 · C2 | 待验 · 证号、状态和有效期<br>[`catalog.certificates`](DATA-DICTIONARY.md#catalog-certificates)<br>`certificate_id`<br>`state`<br>`expires_on` | 检查 page_count |
| 15 | `POST /v2/product/certificate/products/list`<br>P2 · WF16 | 待接 · C2 | 待验 · 证号和商品绑定<br>[`catalog.certificates`](DATA-DICTIONARY.md#catalog-certificates)<br>`certificate_id`<br>`subject` | 按 last_id 取完 |

## 漏斗与搜索

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 16 | `POST /v1/analytics/data`<br>P0 · WF03、WF04 | 待接 · A2 | 待验 · 规划取 result.totals 和 result.data 维度及指标数组<br>[`marketing.store_metrics_daily`](DATA-DICTIONARY.md#marketing-store_metrics_daily)<br>`metric`<br>`value`<br>[`marketing.sku_metrics_daily`](DATA-DICTIONARY.md#marketing-sku_metrics_daily)<br>`sku`<br>`metric`<br>`value` | 按请求顺序解码，分页与分组完整后发布 |
| 17 | `POST /v1/analytics/product-queries`<br>P1 · WF17 | 待接 · B2 | 待验 · 搜索人数、浏览、排名和金额<br>[`marketing.sku_search_queries`](DATA-DICTIONARY.md#marketing-sku_search_queries)<br>`sku`<br>`users`<br>`viewers`<br>`rank`<br>`gmv` | query_key 标记为汇总 |
| 18 | `POST /v1/analytics/product-queries/details`<br>P1 · WF17 | 待接 · B2 | 待验 · 搜索词和逐款成交指标<br>[`marketing.sku_search_queries`](DATA-DICTIONARY.md#marketing-sku_search_queries)<br>`sku`<br>`query`<br>`rank`<br>`orders`<br>`gmv`<br>`currency` | 保留排序、截断和页数 |
| 19 | `POST /api/v1/report/searchstat_analytics/search_queries`<br>P2 · WF17 | 待接 · C5 | 待验 · 申请回执和报表编号<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`report_code`<br>`state` | 卖家后台，仅获授权时创建 |
| 20 | `GET /api/v1/report/status/{code}`<br>P2 · WF17 | 待接 · C5 | 待验 · 热词报表生成状态<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`report_code`<br>`state` | 沿用已有 code |
| 21 | `GET /api/v1/report/download/{code}`<br>P2 · WF17 | 待接 · C5 | 待验 · 文件热词行和内容摘要<br>[`marketing.category_queries`](DATA-DICTIONARY.md#marketing-category_queries)<br>`category_id`<br>`month`<br>`query`<br>`rank`<br>`searches`<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`file_hash` | 核对月份类目与文件结构 |

## 价格与活动

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 22 | `POST /v5/product/info/prices`<br>P0 · WF07 | `ProductAPI_GetProductInfoPrices`<br>通用＋翻页<br>cursor、filter、limit | 契约<br>[`catalog.price_snapshots`](DATA-DICTIONARY.md#catalog-price_snapshots)<br>`items[].product_id` → `product_id`<br>`items[].price.price` → `amount`<br>`items[].price.currency_code` → `currency`<br>`items[].price_indexes` → `indexes`<br>`items[].commissions` → `fees`<br>`items[].price.auto_add_to_ozon_actions_list_enabled` → `auto_join` | 另拆 old_price、min_price、marketing_seller_price，cursor 翻页 |
| 23 | `POST /v1/product/prices/details`<br>P1 · WF07 | 待接 · B4 | 待验 · 商品、买家展示价及折扣<br>[`catalog.price_snapshots`](DATA-DICTIONARY.md#catalog-price_snapshots)<br>`product_id`<br>`amount`<br>`discount_rate` | 受限和空价分开 |
| 24 | `POST /v2/actions/auto-add/products/list`<br>P0 · WF07、WF08 | `ActionsAutoAddProductsListV2`<br>通用<br>action_id、auto_add_date、limit、offset | 契约<br>[`marketing.promotion_members`](DATA-DICTIONARY.md#marketing-promotion_members)<br>`products[].product_id` → `product_id`<br>`products[].action_price_to_auto_add.amount` → `action_price`<br>`products[].action_price_to_auto_add.currency` → `currency`<br>`products[].quantity_to_auto_add` → `quantity`<br>[`catalog.price_snapshots`](DATA-DICTIONARY.md#catalog-price_snapshots)<br>`products[].product_id` → `product_id`<br>`products[].website_prices.price.amount` → `amount`<br>`products[].website_prices.price.currency` → `currency` | 普通网站价按列映射，prices_by_schema 另按履约拆分，活动号与日期取自请求，offset 到 total |
| 25 | `GET /v1/actions`<br>P0 · WF08 | `Promos`<br>通用 | 契约<br>[`marketing.promotions`](DATA-DICTIONARY.md#marketing-promotions)<br>`result[].id` → `action_id`<br>`result[].title` → `title`<br>`result[].date_start` → `starts_at`<br>`result[].date_end` → `ends_at`<br>`result[].is_participating` → `joined`<br>`result[].auto_add_dates` → `auto_dates` | 按活动展开后续读取 |
| 26 | `POST /v2/actions/products`<br>P0 · WF08 | `ActionsProducts`<br>仅专用<br>action_id、last_id、limit | 契约<br>[`marketing.promotion_members`](DATA-DICTIONARY.md#marketing-promotion_members)<br>`products[].id` → `product_id`<br>`products[].action_price.amount` → `action_price`<br>`products[].action_price.currency` → `currency`<br>`products[].stock` → `stock`<br>`products[].max_action_price.amount` → `cap` | 专用成员网关，last_id 与唯一数双检 |
| 27 | `POST /v2/actions/candidates`<br>P1 · WF08 | `ActionsCandidates`<br>仅专用<br>action_id、last_id、limit | 契约<br>[`marketing.promotion_members`](DATA-DICTIONARY.md#marketing-promotion_members)<br>`products[].id` → `product_id`<br>`products[].action_price.amount` → `action_price`<br>`products[].action_price.currency` → `currency` | 专用候选网关，与已参与分开 |
| 28 | `POST /v2/actions/discounts-task/list`<br>P0 · WF09 | 待接 · A7 | 待验 · 还价号、报价、件数、状态、截止<br>[`marketing.discount_requests`](DATA-DICTIONARY.md#marketing-discount_requests)<br>`request_id`<br>`sku`<br>`price`<br>`currency`<br>`quantity`<br>`state`<br>`submitted_at`<br>`deadline_at`<br>`handled_at` | last_id 续查 |

## 库存与补货

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 29 | `POST /v4/product/info/stocks`<br>P0 · WF06 | `ProductAPI_GetProductInfoStocks`<br>通用＋翻页<br>cursor、filter、limit | 契约<br>[`inventory.inventory_snapshots`](DATA-DICTIONARY.md#inventory-inventory_snapshots)<br>`items[].product_id` → `product_id`<br>`items[].stocks[].sku` → `sku`<br>`items[].stocks[].shipment_type` → `scheme`<br>`items[].stocks[].present` → `present`<br>`items[].stocks[].reserved` → `reserved` | 按履约方式取汇总，不摊到仓 |
| 30 | `POST /v2/product/info/stocks-by-warehouse/fbs`<br>P0 · WF06 | `ProductAPI_GetProductInfoStocksByWarehouseFbsV2`<br>通用＋翻页<br>cursor、limit、offer_id、sku | 契约<br>[`inventory.inventory_snapshots`](DATA-DICTIONARY.md#inventory-inventory_snapshots)<br>`products[].sku` → `sku`<br>`products[].warehouse_id` → `warehouse_id`<br>`products[].present` → `present`<br>`products[].reserved` → `reserved`<br>`products[].free_stock` → `free_stock` | FBS 分仓检查 cursor 与 has_next |
| 31 | `POST /v1/product/info/stocks-by-warehouse/fbo`<br>P0 · WF06 | 待接 · A3 | 待验 · FBO 分仓、在库和预留<br>[`inventory.inventory_snapshots`](DATA-DICTIONARY.md#inventory-inventory_snapshots)<br>`sku`<br>`warehouse_id`<br>`present`<br>`reserved` | 核对每仓，未返回可售则留空 |
| 32 | `POST /v1/analytics/stocks`<br>P0 · WF06、WF15 | 待接 · A3 | 待验 · 分仓可售、在途、待入库和风险<br>[`inventory.inventory_analysis_daily`](DATA-DICTIONARY.md#inventory-inventory_analysis_daily)<br>`sku`<br>`available`<br>`inbound`<br>`awaiting`<br>`damaged`<br>`returning`<br>`risk` | 规划每批最多 100 个 SKU |
| 33 | `POST /v1/analytics/turnover/stocks`<br>P1 · WF15 | 待接 · B3 | 待验 · 商品及周转天数<br>[`inventory.inventory_analysis_daily`](DATA-DICTIONARY.md#inventory-inventory_analysis_daily)<br>`sku`<br>`turnover_days` | 保留平台口径 |
| 34 | `POST /v1/analytics/local-sale/clusters-items/info`<br>P1 · WF15 | 待接 · B3 | 待验 · 区域、本地化与建议补货<br>[`inventory.inventory_analysis_daily`](DATA-DICTIONARY.md#inventory-inventory_analysis_daily)<br>`cluster_id`<br>`local_share`<br>`suggested_units` | offset 核对总数 |
| 35 | `POST /v2/cluster/list`<br>P1 · WF15 | 待接 · B3 | 待验 · 仓群与仓库关系<br>[`inventory.clusters`](DATA-DICTIONARY.md#inventory-clusters)<br>`cluster_id`<br>`warehouse_id`<br>`name` | 周更并保留版本 |

## 订单与送仓

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 36 | `POST /v4/posting/fbs/list`<br>P0 · WF05 | `PostingFbsList`<br>通用＋翻页<br>cursor、filter、limit、sort_dir、translit、with | 契约<br>[`sales.orders`](DATA-DICTIONARY.md#sales-orders)<br>`postings[].order_id` → `order_id`<br>`postings[].order_number` → `order_number`<br>[`sales.postings`](DATA-DICTIONARY.md#sales-postings)<br>`postings[].order_id` → `order_id`<br>`postings[].posting_number` → `posting_number`<br>`postings[].status` → `status`<br>`postings[].substatus` → `substatus`<br>`postings[].analytics_data.warehouse_id` → `warehouse_id`<br>`postings[].in_process_at` → `processing_at`<br>`postings[].shipment_date` → `ship_by`<br>[`sales.posting_items`](DATA-DICTIONARY.md#sales-posting_items)<br>`postings[].posting_number` → `posting_number`<br>`postings[].products[].sku` → `sku`<br>`postings[].products[].offer_id` → `offer_id`<br>`postings[].products[].quantity` → `quantity`<br>`postings[].products[].price.amount` → `unit_price`<br>`postings[].products[].price.currency` → `currency`<br>[`sales.posting_status_history`](DATA-DICTIONARY.md#sales-posting_status_history)<br>`postings[].posting_number` → `posting_number`<br>`postings[].status` → `status` | FBS 按源时间查询，变化时间无证据时用首次观察列 |
| 37 | `POST /v3/posting/fbo/list`<br>P0 · WF05 | `PostingFboList`<br>通用＋翻页<br>cursor、filter、limit、sort_dir、translit、with | 契约<br>[`sales.orders`](DATA-DICTIONARY.md#sales-orders)<br>`postings[].order_id` → `order_id`<br>`postings[].order_number` → `order_number`<br>[`sales.postings`](DATA-DICTIONARY.md#sales-postings)<br>`postings[].order_id` → `order_id`<br>`postings[].posting_number` → `posting_number`<br>`postings[].status` → `status`<br>`postings[].substatus` → `substatus`<br>`postings[].analytics_data.warehouse_id` → `warehouse_id`<br>`postings[].created_at` → `created_at`<br>[`sales.posting_items`](DATA-DICTIONARY.md#sales-posting_items)<br>`postings[].posting_number` → `posting_number`<br>`postings[].products[].sku` → `sku`<br>`postings[].products[].offer_id` → `offer_id`<br>`postings[].products[].quantity` → `quantity`<br>`postings[].products[].price.amount` → `unit_price`<br>`postings[].products[].price.currency` → `currency`<br>[`sales.posting_status_history`](DATA-DICTIONARY.md#sales-posting_status_history)<br>`postings[].posting_number` → `posting_number`<br>`postings[].status` → `status` | FBO 包裹创建日，避免把包裹数当订单数 |
| 38 | `POST /v3/posting/fbs/get`<br>P1 · WF05、WF12 | `PostingAPI_GetFbsPostingV3`<br>通用<br>posting_number、with | 契约<br>[`sales.postings`](DATA-DICTIONARY.md#sales-postings)<br>`result.posting_number` → `posting_number`<br>`result.fact_delivery_date` → `delivered_at`<br>`result.cancellation.cancel_reason_id` → `cancel_reason`<br>[`sales.posting_items`](DATA-DICTIONARY.md#sales-posting_items)<br>`result.financial_data` → `financial` | FBS 补查，费用需脱敏且明确关联到商品行 |
| 39 | `POST /v2/posting/fbo/get`<br>P1 · WF05、WF12 | `PostingAPI_GetFboPosting`<br>通用<br>posting_number、translit、with | 契约<br>[`sales.postings`](DATA-DICTIONARY.md#sales-postings)<br>`result.posting_number` → `posting_number`<br>`result.fact_delivery_date` → `delivered_at`<br>`result.cancel_reason_id` → `cancel_reason`<br>[`sales.posting_items`](DATA-DICTIONARY.md#sales-posting_items)<br>`result.financial_data` → `financial` | FBO 补查，同包裹重复商品不得猜行 |
| 40 | `POST /v3/supply-order/list`<br>P0 · WF13 | `SupplyOrderList`<br>通用＋翻页<br>filter、last_id、limit、sort_by、sort_dir | 契约<br>[`inventory.supply_orders`](DATA-DICTIONARY.md#inventory-supply_orders)<br>`order_ids[]` → `supply_order_id` | 先存清单证据，按状态查到末页再补详情 |
| 41 | `POST /v3/supply-order/get`<br>P0 · WF13 | `SupplyOrderGet`<br>通用<br>order_ids | 契约<br>[`inventory.supply_orders`](DATA-DICTIONARY.md#inventory-supply_orders)<br>`orders[].order_id` → `supply_order_id`<br>`orders[].state` → `state`<br>`orders[].state_updated_date` → `updated_at`<br>`orders[].supplies[].supply_id` → `supply_id`<br>`orders[].supplies[].bundle_id` → `bundle_id`<br>`orders[].supplies[].storage_warehouse.warehouse_id` → `warehouse_id` | 核对请求集合、子单和包 |
| 42 | `POST /v1/supply-order/bundle`<br>P0 · WF13 | `SupplyOrderBundle`<br>仅专用<br>bundle_ids、is_asc、item_tags_calculation、last_id、limit、query、sort_field | 契约<br>[`inventory.supply_items`](DATA-DICTIONARY.md#inventory-supply_items)<br>`items[].sku` → `sku`<br>`items[].offer_id` → `offer_id`<br>`items[].quantity` → `quantity` | 专用导出，逐包检查 last_id、has_next、total_count 与清单 |
| 43 | `POST /v2/supply-order/timeslot/list`<br>P1 · WF13 | 待接 · B7 | 待验 · 预约时间和调整限制<br>[`inventory.supply_orders`](DATA-DICTIONARY.md#inventory-supply_orders)<br>`timeslot` | 按未结送仓单 |
| 44 | `POST /v1/supply-order/details`<br>P1 · WF13 | 待接 · B7 | 待验 · 异常子单及异常代码<br>[`inventory.supply_orders`](DATA-DICTIONARY.md#inventory-supply_orders)<br>`supply_id`<br>`exceptions` | 按需补查 |
| 45 | `POST /v1/removal/from-supply/list`<br>P2 · WF13 | 待接 · C3 | 待验 · 送仓退回单及处置明细<br>[`inventory.removals`](DATA-DICTIONARY.md#inventory-removals)<br>`removal_id`<br>`sku`<br>`quantity`<br>`state` | 来源限定为送仓 |
| 46 | `POST /v1/removal/from-stock/list`<br>P2 · WF13 | 待接 · C3 | 待验 · 库存移除及退回明细<br>[`inventory.removals`](DATA-DICTIONARY.md#inventory-removals)<br>`removal_id`<br>`sku`<br>`quantity`<br>`state` | 来源限定为库存 |

## 广告

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 47 | `GET /api/client/campaign`<br>P0 · WF10 | `ListCampaigns`<br>通用＋翻页<br>campaignIds、advObjectType、state、page、pageSize | 契约<br>[`marketing.ad_campaigns`](DATA-DICTIONARY.md#marketing-ad_campaigns)<br>`list[].id` → `campaign_id`<br>`list[].title` → `title`<br>`list[].state` → `state`<br>`list[].dailyBudget` → `daily_budget`<br>`list[].weeklyBudget` → `weekly_budget`<br>`list[].paymentType` → `payment_type`<br>`list[].placement` → `placement`<br>`list[].productAutopilotStrategy` → `strategy` | page 与 pageSize 翻页，预算单位待核实 |
| 48 | `GET /api/client/campaign/{campaignId}/v2/products`<br>P0 · WF10 | `GetProductsV2`<br>通用＋翻页<br>campaignId、page、pageSize | 契约<br>[`marketing.ad_campaign_products`](DATA-DICTIONARY.md#marketing-ad_campaign_products)<br>`products[].sku` → `sku`<br>`products[].bid` → `bid` | 逐计划分页，campaignId 取请求 |
| 49 | `GET /api/client/campaign/{campaignId}/objects`<br>P1 · WF10 | `ListCampaignObjects`<br>通用<br>campaignId | 契约<br>[`marketing.ad_campaign_products`](DATA-DICTIONARY.md#marketing-ad_campaign_products)<br>`list[].id` → `object_id` | 仅有对象号不能确定 SKU，未匹配留在批次证据 |
| 50 | `GET /api/client/statistics/daily/json`<br>P0 · WF11 | `GetCampaignDailyStats`<br>通用<br>campaignIds、dateFrom、dateTo | 待验 · 计划日 JSON 行<br>[`marketing.ad_campaign_daily`](DATA-DICTIONARY.md#marketing-ad_campaign_daily)<br>`campaign_id`<br>`business_date`<br>`views`<br>`clicks`<br>`expense`<br>`orders`<br>`sales` | 本地响应契约仅 contentType，按 business.py 核查原始行和金额单位 |
| 51 | `POST /api/client/statistics/products/sku`<br>P0 · WF11 | 待接 · A1 | 待验 · 计划、SKU、日期、直接与同款指标<br>[`marketing.ad_sku_daily`](DATA-DICTIONARY.md#marketing-ad_sku_daily)<br>`campaign_id`<br>`sku`<br>`business_date`<br>`views`<br>`clicks`<br>`expense`<br>`avg_cpc`<br>`to_cart`<br>`orders`<br>`sales`<br>`model_orders`<br>`model_sales`<br>`source_rates` | 昨日优先，核实历史窗口，禁止由计划总额分摊 |
| 52 | `GET /api/client/statistics/expense/json`<br>P1 · WF11 | 待接 · B1 | 待验 · 账户支出与奖励金消耗<br>[`marketing.ad_expenses`](DATA-DICTIONARY.md#marketing-ad_expenses)<br>`business_date`<br>`cash`<br>`bonus`<br>`expense` | 按日、账户、币种对账 |
| 53 | `GET /api/client/statistics/campaign/product/json`<br>P1 · WF11 | 待接 · B1 | 待验 · 推广计划统计与订单<br>[`marketing.ad_campaign_daily`](DATA-DICTIONARY.md#marketing-ad_campaign_daily)<br>`campaign_id`<br>`business_date`<br>`expense`<br>`orders` | 标明核对口径，不能叠加 |
| 54 | `GET /api/client/limits/list`<br>P2 · WF10 | 待接 · C4 | 待验 · 广告账户配置上限<br>[`marketing.ad_limits`](DATA-DICTIONARY.md#marketing-ad_limits)<br>`scope_key`<br>`limit_kind`<br>`value` | 配置限额与实际支出分列 |
| 55 | `POST /api/client/min/sku`<br>P2 · WF10 | 待接 · C4 | 待验 · SKU 最低出价及单位<br>[`marketing.ad_limits`](DATA-DICTIONARY.md#marketing-ad_limits)<br>`scope_key`<br>`value`<br>`currency` | 只读核限，不调整出价 |

## 退货与客服

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 56 | `POST /v1/returns/list`<br>P0 · WF12 | `returnsList`<br>通用<br>filter、last_id、limit | 契约<br>[`sales.returns`](DATA-DICTIONARY.md#sales-returns)<br>`returns[].id` → `return_id`<br>`returns[].posting_number` → `posting_number`<br>`returns[].product.sku` → `sku`<br>`returns[].product.quantity` → `quantity`<br>`returns[].return_reason_name` → `reason`<br>`returns[].visual.status.sys_name` → `status`<br>`returns[].logistic.return_date` → `return_at`<br>`returns[].visual.change_moment` → `changed_at` | 通用响应字段，专用命令未完整输出，日期过滤待验 |
| 57 | `POST /v2/review/list`<br>P0 · WF16 | 待接 · A8 | 待验 · 评价、商品、星级和处理状态<br>[`sales.reviews`](DATA-DICTIONARY.md#sales-reviews)<br>`review_id`<br>`sku`<br>`stars`<br>`published_at`<br>`state` | 只认 v2 管理接口 |
| 58 | `POST /v2/review/info`<br>P1 · WF16 | 待接 · B8 | 待验 · 评价问题及分类<br>[`sales.reviews`](DATA-DICTIONARY.md#sales-reviews)<br>`review_id`<br>`topics` | 脱敏后保留类别 |
| 59 | `POST /v1/question/list`<br>P1 · WF09 | 待接 · B8 | 待验 · 问题编号及未答状态<br>[`sales.service_tasks`](DATA-DICTIONARY.md#sales-service_tasks)<br>`task_id`<br>`sku`<br>`state` | 按 last_id 和 has_next 续查 |
| 60 | `POST /v1/question/info`<br>P1 · WF09 | 待接 · B8 | 待验 · 问题详情及类别<br>[`sales.service_tasks`](DATA-DICTIONARY.md#sales-service_tasks)<br>`task_id`<br>`topics` | 按需查询，剔除身份信息 |
| 61 | `POST /v3/chat/list`<br>P1 · WF09 | 待接 · B8 | 待验 · 会话标识和未读数<br>[`sales.service_tasks`](DATA-DICTIONARY.md#sales-service_tasks)<br>`task_id`<br>`unread` | cursor 续查 |
| 62 | `POST /v3/chat/history`<br>P2 · WF09 | 待接 · C6 | 待验 · 对话问题分类<br>[`sales.service_tasks`](DATA-DICTIONARY.md#sales-service_tasks)<br>`task_id`<br>`topics` | 不保存原文 |

## 财务结算

| 编号 | 接口与工作流 | CLI 操作及参数 | 字段映射 | 导入检查 |
|---|---|---|---|---|
| 63 | `POST /v1/finance/accrual/by-day`<br>P0 · WF14 | `GetFinanceAccrualByDay`<br>通用<br>date、last_id | 契约<br>[`finance.finance_accruals`](DATA-DICTIONARY.md#finance-finance_accruals)<br>`accruals[].accrual_id` → `accrual_id`<br>`accruals[].date` → `source_date`<br>`accruals[].accrued_category` → `category`<br>`accruals[].total_amount.amount` → `amount`<br>`accruals[].total_amount.currency` → `currency` | 日期固定，last_id 每日重置，保留原符号 |
| 64 | `POST /v1/finance/accrual/postings`<br>P0 · WF14 | 待接 · A4 | 待验 · 包裹商品及原子费用<br>[`finance.finance_allocations`](DATA-DICTIONARY.md#finance-finance_allocations)<br>`accrual_id`<br>`posting_number`<br>`sku`<br>`fee_key`<br>`amount`<br>`currency` | 每批规划不超过 200 个包裹，核对差额 |
| 65 | `POST /v1/finance/accrual/types`<br>P0 · WF14 | `GetFinanceAccrualTypes`<br>通用 | 契约<br>[`finance.accrual_types`](DATA-DICTIONARY.md#finance-accrual_types)<br>`accrual_types[].id` → `type_id`<br>`accrual_types[].name` → `name` | 遇未知费用类型刷新 |
| 66 | `POST /v1/finance/balance`<br>P0 · WF14 | 待接 · A4 | 待验 · 账期、期初、期末及币种<br>[`finance.finance_balances`](DATA-DICTIONARY.md#finance-finance_balances)<br>`period_from`<br>`period_to`<br>`opening`<br>`closing`<br>`currency`<br>`accrued`<br>`paid`<br>`income`<br>`expense` | 规划每段不超过 30 天，边界需实测 |
| 67 | `POST /v1/finance/realization/by-day`<br>P1 · WF14 | 待接 · B5 | 待验 · 每日实现销售及币种<br>[`finance.settlements`](DATA-DICTIONARY.md#finance-settlements)<br>`value_date`<br>`amount`<br>`currency` | 区分取消与未取货 |
| 68 | `POST /v1/finance/products/buyout`<br>P1 · WF14 | 待接 · B5 | 待验 · 买断凭证和商品金额<br>[`finance.settlements`](DATA-DICTIONARY.md#finance-settlements)<br>`document_id`<br>`sku`<br>`amount` | 不适用与零分开 |
| 69 | `POST /v1/finance/compensation`<br>P1 · WF14 | 待接 · B6 | 待验 · 赔偿报表申请及文件明细<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`report_code`<br>`state`<br>[`finance.settlements`](DATA-DICTIONARY.md#finance-settlements)<br>`document_id`<br>`amount` | 回执入任务，文件验真后入明细 |
| 70 | `POST /v1/finance/decompensation`<br>P1 · WF14 | 待接 · B6 | 待验 · 赔偿冲回申请及文件明细<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`report_code`<br>`state`<br>[`finance.settlements`](DATA-DICTIONARY.md#finance-settlements)<br>`document_id`<br>`amount` | 核对冲回方向 |
| 71 | `POST /v1/report/finance/realization/list`<br>P1 · WF14 | 待接 · B6 | 待验 · 正式报告清单与账期<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`document_id`<br>`window_from`<br>`window_to` | 报告编号和下载任务号分开记录在不同任务 |
| 72 | `POST /v1/report/finance/realization/number/posting/create`<br>P1 · WF14 | 待接 · B6 | 待验 · 逐包裹结算申请回执<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`request_key`<br>`report_code`<br>`state` | 申请需独立授权，结果未知先核实 |
| 73 | `POST /v1/report/info`<br>P1 · WF14 | 待接 · B6 | 待验 · 状态、文件元数据及后续结算文件<br>[`collection.report_jobs`](DATA-DICTIONARY.md#collection-report_jobs)<br>`state`<br>`file_hash`<br>[`finance.settlements`](DATA-DICTIONARY.md#finance-settlements)<br>`posting_number`<br>`amount`<br>`currency` | 查询只更新状态，文件校验后再解析明细 |

## 非平台来源

| 来源与任务 | 取值与核验 | 目标 |
|---|---|---|
| WF18 采购协同、物流单 | 采购批次、货号和 SKU、采购件数、已收件、实际在途、预计到货日分别核凭证 | `inventory.purchase_lots` |
| WF18 采购和运费凭证 | 费用种类、原币金额、分摊件数、汇率日期和来源，按批次及单据行记账 | `finance.purchase_costs` |
| WF18 出库和收款凭证 | 销售行与采购批次的已核数量、收款流水、原币和记账日 | `finance.cost_allocations`、`finance.settlements` |
| WF18 内部订单审核 | 店铺、订单号、标记、生效及记录时间 | `sales.orders.internal_tag` |
| WF19 负责人记录、动作回执 | 主号、决定、依据截止、条款、事件、核验和生效时间 | [经营记录](DECISIONS.md) |
| WF20、WF21 和调度器 | 发布回执、参数摘要、缺口及复查关联 | [采集与发布表](DATA-DICTIONARY.md#collection-collection_runs) |

以上内部输入按已有授权只读同步。未确认上游列名时使用脱敏样例确认，不从送仓数量倒推采购，不把平台付款当作银行到账。
