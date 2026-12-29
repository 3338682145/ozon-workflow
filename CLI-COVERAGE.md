# Ozon CLI 日常采集接口对照与贡献建议

截至 2026-12-29，仅对照 ozon-cli 源码快照 与 [日常采集方案](DAILY-COLLECTION.md)。**73 个接口有 28 个已有调用入口，45 个待接。P0 有 20 个已有入口，9 个待接。** 本次只做离线核对，店铺权限、线上字段与历史可查窗口仍须实测。

| 接口优先级 | 总数 | 通用可调 | 仅专用 | 已有入口 | 待接 |
|---|---:|---:|---:|---:|---:|
| P0 | 29 | 18 | 2 | 20 | 9 |
| P1 | 31 | 7 | 1 | 8 | 23 |
| P2 | 13 | 0 | 0 | 0 | 13 |
| 合计 | 73 | 25 | 3 | 28 | 45 |

**建议先做 A1、A2、A3。** 计划日报无法推回单个 SKU 的花费，先保住昨日商品广告明细。漏斗补齐日报分母，FBO 分仓和平台可售量补齐补货依据。已有的商品名册、价格、FBS 库存、订单、送仓、广告计划和应计可先做 Workflow 联调。

[优先级与 PR 拆分](#优先级与-pr-拆分) · [73 个接口逐条对照](#73-个接口逐条对照) · [核对依据](#核对依据)

## 优先级与 PR 拆分

下表每行可作为一个 Issue，标题、接口编号、受影响的 Workflow 和验收条件可直接用于起草。A、B、C 为本文编号。按接口在采集清单中的优先级排序，同级内按历史回补难度和经营影响建议先后。还价和评价在接口表列为 P0，虽然 WF09、WF16 整体为 P1，仍按 P0 排入。

### P0 · 7 个新增 Issue 覆盖 9 个缺口，另有 1 个增强

| 编号 | Issue 建议标题 | 接口编号 | 工作流 | PR 拆分与验收 |
|---|---|---|---|---|
| A1 | 按计划、SKU、日期采集 CPC 广告明细 | 51 | WF11 | 先在 `gateway.py` 为这一个 Performance POST 增加精确只读路由和请求校验，再补 `ads.py` 报表命令。用同计划两个 SKU、成员变更、窗口越界验收。昨日优先，不能把计划费用平摊到商品。 |
| A2 | 补 Seller 店铺汇总与 SKU 漏斗 | 16 | WF03、04 | 先接 `limit/offset` 分页，再分组请求指标，按相同窗口和维度合并。保留 `result.totals` 与 `result.data`。验证跨 SKU 访客去重、第二组失败、无权限时不填零。 |
| A3 | 补 FBO 分仓库存与可售风险 | 31、32 | WF06、15 | 拆成两个 PR。先在 `paging.py` 支持 FBO 分仓游标与 `has_next`，再按最多 100 个 SKU 一批查可售、在途和残次。验证重复游标、101 个 SKU、缺仓和缺可售量。 |
| A4 | 把逐日应计对到包裹费用和账期余额 | 64、66 | WF14 | 拆成两个 PR。逐单按最多 200 个包裹分批，保留原子费用和币种，检查漏单。余额按不超过 30 天切窗，验证首尾边界和期初期末衔接。缺数时不生成已对账标记。 |
| A5 | 让退货列表支持日期回补与状态追踪 | 56 | WF12 | 改 `records.py` 和 `test_records.py`。区分 `logistic_return_date` 与 `visual_status_change_moment`，保留原因、状态和事件时间。验证跨日边界、旧退货变更、同包裹同 SKU 两个退货 ID、断页续查。 |
| A6 | 读取店铺评分及处罚风险 | 02 | WF01 | 将评分摘要与店铺身份分开输出，核对主体和采集时间。用缺字段、未订阅和正常零值三组样例验收。可与首批并行。 |
| A7 | 获取待处理还价及截止时间 | 28 | WF09 | 在 `trade.py` 增加只读查询。按 `last_id` 续查，保留申请 ID、状态、报价、数量和截止时间。验证重复页和过期申请，不触发同意或拒绝。 |
| A8 | 按 v2 接入卖家评价列表 | 57 | WF16 | 按 `last_id` 和 `has_next` 采集评价 ID、SKU、星级、时间与处理状态。验证低星、空页仍有后页和权限不足，排除用户身份信息。 |

### P1 · 9 个 Issue 覆盖 23 个缺口

| 编号 | Issue 建议标题 | 接口编号 | 工作流 | PR 拆分与验收 |
|---|---|---|---|---|
| B1 | 核对广告账户支出和商品推广统计 | 52、53 | WF11 | 分别接入两个 GET。区分账户资金、奖励金与归因销售，以同一日期和计划核对，禁止跨报表累加。 |
| B2 | 补自店搜索汇总和逐词明细 | 17、18 | WF17 | 先汇总再明细。核对页数、SKU、关键词上限与币种，标出截断结果。 |
| B3 | 补仓群映射、区域销售与周转 | 33、34、35 | WF15 | 先仓群字典，再区域需求、周转。验证多仓群、分页和零销量。 |
| B4 | 获取买家展示价及折扣 | 23 | WF07 | 与卖家价分列，验证币种、无订阅及缺值。 |
| B5 | 核对每日实现销售和买断商品 | 67、68 | WF14 | 按销售日、来源、币种输出，验证取消、未取货与店铺不适用。 |
| B6 | 追踪正式结算和赔偿报表 | 69、70、71、72、73 | WF14 | 先接清单与已有 code 查询，再拆逐包裹报告申请、赔偿及冲回。区分申请和查询，防重复创建，测试超时续查和冲回方向。 |
| B7 | 补送仓预约与异常详情 | 43、44 | WF13 | 关联送仓单、子单和预约时段，验证未预约、已关闭与缺失子单。 |
| B8 | 补差评详情、问答和客服未读 | 58、59、60、61 | WF09、16 | 分评价、问答、会话三个 PR。按 ID 补查，验证游标和权限，脱敏后只留待办所需字段。 |
| B9 | 跟踪店铺历史评分与商品内容评分 | 03、10 | WF01、16 | 分店铺和 SKU 两个 PR。验证历史区间、缺项和评分对象，避免两类分数混用。 |

### P2 · 6 个 Issue 覆盖 13 个缺口

| 编号 | Issue 建议标题 | 接口编号 | 工作流 | PR 拆分与验收 |
|---|---|---|---|---|
| C1 | 缓存商品额度与类目属性字典 | 05、12、13 | WF02、16 | 额度独立查询。属性按类目与类型缓存，验证 `last_value_id` 停滞。 |
| C2 | 关联证书状态与适用商品 | 14、15 | WF16 | 证书按页核对，绑定关系按游标核对，验证到期与一证多品。 |
| C3 | 区分送仓退回和库存移除 | 45、46 | WF13 | 分来源留存单号和状态，同一 SKU 两条来源均保留。 |
| C4 | 查询广告限制及最低出价 | 54、55 | WF10 | 分别核准 GET 和只读 POST，验证价格单位、缺 SKU，不触发改价。 |
| C5 | 跟踪类目月度热词报表 | 19、20、21 | WF17 | 单列卖家后台适配，先确认访问方式。按类目、月份和 code 管理申请、轮询、下载，验证重复申请、过期和空文件。 |
| C6 | 按需读取脱敏会话历史 | 62 | WF09 | 按权限最小化读取，验证日志、经营表及 DBOS 步骤返回值均无正文和联系信息。 |

### 提 PR 时的边界

- **新增接口**先确认 operation ID、API、版本、请求与响应，再固定到 契约定义 和 契约快照。通用只读入口同步核对 权限表、网关、分页规则。新增命令同步更新机器帮助、示例和离线测试。A1 和 C4 的 Performance POST 需要单独审核，现有通用 POST 只允许 Seller。
- **报表申请**可能创建平台任务。B6、C5 分开处理申请、状态查询和下载，先确认副作用与授权，再决定开放哪种命令。C5 三条走卖家后台，单独评估适配位置。
- **Workflow 对接**由 CLI 输出业务行、来源及完整性。Workflow 负责调度、回补和幂等入库，DBOS 记录执行状态，PostgreSQL 业务表保存经营数据。分页截断、无权限、缺字段和确实为空分别记录。只有确认可续查才使用 `meta.next_params`，只有完成业务核验才推进采集水位。

## 73 个接口逐条对照

按清单首次出现顺序编号。用 HTTP 方法和实际路径去重，07 同时服务商品和价格，24 同时服务价格和营销，优先级取较高者。16 在漏斗正文中定义，按 P0 计一次。50 的契约路径为 `/api/client/statistics/daily`，网关发送前追加 `/json`。

- **通用**可用 `api call <操作 ID>`，默认取一页。标有 **通用＋翻页** 的 11 个支持 `--all`。其他 14 个按接口需要自行分批、翻页或走专用命令。
- **仅专用**的 26、27、42 通过受限业务入口读取，通用网关拒绝。表中命令省略启动前缀、店铺和必填参数，操作 ID 保留原始大小写。
- **待接**表示源码中没有匹配该请求的可调用入口。表内给出建议的 Issue 编号及用途。`analytics funnel/search/keywords` 和 `market reviews/qa` 有相关功能，不能据此认定已覆盖指定接口。

### 01 店铺与仓库身份（已有 2/5）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 01 | P0 | `POST /v1/seller/info` | 通用 | `SellerAPI_SellerInfo` | 按店铺取主体信息，启动时核对身份 |
| 02 | P0 | `POST /v1/rating/summary` | 待接 | — | A6 · 读取店铺评分及处罚风险 |
| 03 | P1 | `POST /v1/rating/history` | 待接 | — | B9 · 店铺各项评分历史 |
| 04 | P1 | `POST /v2/warehouse/list` | 通用＋翻页 | `WarehouseListV2` | `warehouse list` |
| 05 | P2 | `POST /v4/product/info/limit` | 待接 | — | C1 · 商品总量及新建、更新额度 |

### 02 商品主档与生命周期（已有 5/10）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 06 | P0 | `POST /v3/product/list` | 通用＋翻页 | `ProductAPI_GetProductList` | 全店名册用通用调用，核对归档范围和总数 |
| 07 | P0 | `POST /v3/product/info/list` | 通用 | `ProductAPI_GetProductInfoList` | `product get` 按标识查详情，全店从 06 分批取号 |
| 08 | P1 | `POST /v4/product/info/attributes` | 通用＋翻页 | `ProductAPI_GetProductAttributesV4` | `product get --full` 含属性 |
| 09 | P1 | `POST /v2/product/pictures/info` | 通用 | `ProductAPI_ProductInfoPicturesV2` | `image list --offer …` 查图，采处理错误需取通用响应 |
| 10 | P1 | `POST /v1/product/rating-by-sku` | 待接 | — | B9 · SKU 内容分、缺项与优化建议 |
| 11 | P1 | `POST /v1/product/import/info` | 通用 | `ProductAPI_GetImportProductsInfo` | `listing status --task-id …` 仅查已知任务 |
| 12 | P2 | `POST /v1/description-category/attribute` | 待接 | — | C1 · 按类目、类型查必填属性和字典要求 |
| 13 | P2 | `POST /v1/description-category/attribute/values` | 待接 | — | C1 · 字典值与 last_value_id 续查 |
| 14 | P2 | `POST /v1/product/certificate/list` | 待接 | — | C2 · 证书状态、有效期和总页数 |
| 15 | P2 | `POST /v2/product/certificate/products/list` | 待接 | — | C2 · 按 last_id 读取证书与商品绑定关系 |

### 03 流量与转化漏斗（已有 0/1）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 16 | P0 | `POST /v1/analytics/data` | 待接 | — | A2 · 店铺汇总与 SKU 曝光、访问、加购、下单、取消及妥投 |

### 04 搜索词与 SEO（已有 0/5）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 17 | P1 | `POST /v1/analytics/product-queries` | 待接 | — | B2 · 自店商品搜索人数、排名、转化和 GMV |
| 18 | P1 | `POST /v1/analytics/product-queries/details` | 待接 | — | B2 · 按 SKU 分页查搜索词、订单及金额 |
| 19 | P2 | `POST /api/v1/report/searchstat_analytics/search_queries` | 待接 | — | C5 · 按类目和月份申请热词报表 |
| 20 | P2 | `GET /api/v1/report/status/{code}` | 待接 | — | C5 · 按 code 轮询热词报表状态 |
| 21 | P2 | `GET /api/v1/report/download/{code}` | 待接 | — | C5 · 按 code 下载热词文件 |

### 05 价格、补贴与竞争力（已有 2/3）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 22 | P0 | `POST /v5/product/info/prices` | 通用＋翻页 | `ProductAPI_GetProductInfoPrices` | `price get` 或 `product get --full` |
| 23 | P1 | `POST /v1/product/prices/details` | 待接 | — | B4 · 获取买家展示价及折扣 |
| 24 | P0 | `POST /v2/actions/auto-add/products/list` | 通用 | `ActionsAutoAddProductsListV2` | `promo audit --action-id …` 按日期巡检，通用调用自管 offset |

### 06 营销活动与买家还价（已有 3/4）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 25 | P0 | `GET /v1/actions` | 通用 | `Promos` | `promo list` |
| 26 | P0 | `POST /v2/actions/products` | 仅专用 | `ActionsProducts` | `promo members --action-id …` 或 `promo audit` |
| 27 | P1 | `POST /v2/actions/candidates` | 仅专用 | `ActionsCandidates` | `promo candidates --action-id …` 或 `promo audit` |
| 28 | P0 | `POST /v2/actions/discounts-task/list` | 待接 | — | A7 · 按 last_id 取还价申请、报价和截止时间 |

### 07 库存、仓库与补货（已有 2/7）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 29 | P0 | `POST /v4/product/info/stocks` | 通用＋翻页 | `ProductAPI_GetProductInfoStocks` | `stock get` 或 `product get --full`，按履约方式汇总 |
| 30 | P0 | `POST /v2/product/info/stocks-by-warehouse/fbs` | 通用＋翻页 | `ProductAPI_GetProductInfoStocksByWarehouseFbsV2` | `stock warehouse --offer …` 查 FBS 分仓 |
| 31 | P0 | `POST /v1/product/info/stocks-by-warehouse/fbo` | 待接 | — | A3 · FBO 分仓在库与预留，核对 has_next 和 cursor |
| 32 | P0 | `POST /v1/analytics/stocks` | 待接 | — | A3 · 分仓可售、在途、待入库及滞销风险 |
| 33 | P1 | `POST /v1/analytics/turnover/stocks` | 待接 | — | B3 · 库存周转和预计覆盖天数 |
| 34 | P1 | `POST /v1/analytics/local-sale/clusters-items/info` | 待接 | — | B3 · 区域销量、本地化及建议补货 |
| 35 | P1 | `POST /v2/cluster/list` | 待接 | — | B3 · 区域与仓群映射 |

### 08 订单、销售与履约（已有 4/4）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 36 | P0 | `POST /v4/posting/fbs/list` | 通用＋翻页 | `PostingFbsList` | `order list --scheme fbs` |
| 37 | P0 | `POST /v3/posting/fbo/list` | 通用＋翻页 | `PostingFboList` | `order list --scheme fbo`，销售发运与送仓分开 |
| 38 | P1 | `POST /v3/posting/fbs/get` | 通用 | `PostingAPI_GetFbsPostingV3` | 通用按包裹查，`return reconcile --include posting-lines` 也会按需调用 |
| 39 | P1 | `POST /v2/posting/fbo/get` | 通用 | `PostingAPI_GetFboPosting` | 通用按包裹查，`return reconcile --include posting-lines` 也会按需调用 |

### 09 FBO 送仓与供应链（已有 3/7）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 40 | P0 | `POST /v3/supply-order/list` | 通用＋翻页 | `SupplyOrderList` | `supply export` 或 `fbo list` |
| 41 | P0 | `POST /v3/supply-order/get` | 通用 | `SupplyOrderGet` | `supply export` 或 `fbo list` 按单号补详情 |
| 42 | P0 | `POST /v1/supply-order/bundle` | 仅专用 | `SupplyOrderBundle` | `supply export` 逐包读取，核对清单和退出码 |
| 43 | P1 | `POST /v2/supply-order/timeslot/list` | 待接 | — | B7 · 未结送仓单预约时段和调整限制 |
| 44 | P1 | `POST /v1/supply-order/details` | 待接 | — | B7 · 异常送仓单及子单详情 |
| 45 | P2 | `POST /v1/removal/from-supply/list` | 待接 | — | C3 · 送仓异常退回与处置 |
| 46 | P2 | `POST /v1/removal/from-stock/list` | 待接 | — | C3 · 库存移除与退回 |

### 10 广告与归因（已有 4/9）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 47 | P0 | `GET /api/client/campaign` | 通用＋翻页 | `ListCampaigns` | `ads list` |
| 48 | P0 | `GET /api/client/campaign/{campaignId}/v2/products` | 通用＋翻页 | `GetProductsV2` | `ads products --campaign-id …` 专用命令校验 SKU/CPC |
| 49 | P1 | `GET /api/client/campaign/{campaignId}/objects` | 通用 | `ListCampaignObjects` | `ads objects --campaign-id …` 专用命令校验 SKU/CPC |
| 50 | P0 | `GET /api/client/statistics/daily/json` | 通用 | `GetCampaignDailyStats` | `ads stats` 按日期取计划日报，按计划分批可用通用调用 |
| 51 | P0 | `POST /api/client/statistics/products/sku` | 待接 | — | A1 · 昨日 CPC 计划内各 SKU 花费、点击和归因订单 |
| 52 | P1 | `GET /api/client/statistics/expense/json` | 待接 | — | B1 · 实际支出、账户资金和奖励金消耗 |
| 53 | P1 | `GET /api/client/statistics/campaign/product/json` | 待接 | — | B1 · 商品推广计划统计复核 |
| 54 | P2 | `GET /api/client/limits/list` | 待接 | — | C4 · 广告限制与额度 |
| 55 | P2 | `POST /api/client/min/sku` | 待接 | — | C4 · SKU 最低出价 |

### 11 退货、评价与客户服务（已有 1/7）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 56 | P0 | `POST /v1/returns/list` | 通用 | `returnsList` | `return list` 自带分页，日期与事件字段见 A5 |
| 57 | P0 | `POST /v2/review/list` | 待接 | — | A8 · 卖家评价 ID、SKU、星级、时间和处理状态 |
| 58 | P1 | `POST /v2/review/info` | 待接 | — | B8 · 按评价 ID 补查差评详情 |
| 59 | P1 | `POST /v1/question/list` | 待接 | — | B8 · 分页查询商品问题及未答状态 |
| 60 | P1 | `POST /v1/question/info` | 待接 | — | B8 · 按问题 ID 补查详情 |
| 61 | P1 | `POST /v3/chat/list` | 待接 | — | B8 · 按 cursor 取会话和未读状态 |
| 62 | P2 | `POST /v3/chat/history` | 待接 | — | C6 · 按需提取问题类别并脱敏 |

### 12 财务、结算与利润（已有 2/11）

| 编号 | 优先级 | 方法与路径 | 支持 | 操作 ID | 入口、限制或待接内容 |
|---|---|---|---|---|---|
| 63 | P0 | `POST /v1/finance/accrual/by-day` | 通用 | `GetFinanceAccrualByDay` | `finance accruals` 逐日翻页，数量缺失时检查完整性 |
| 64 | P0 | `POST /v1/finance/accrual/postings` | 待接 | — | A4 · 按包裹核对商品及原子费用 |
| 65 | P0 | `POST /v1/finance/accrual/types` | 通用 | `GetFinanceAccrualTypes` | `finance accruals --include types` 也可单查字典 |
| 66 | P0 | `POST /v1/finance/balance` | 待接 | — | A4 · 账期期初、期末、应计、付款和收支 |
| 67 | P1 | `POST /v1/finance/realization/by-day` | 待接 | — | B5 · 每日实现销售额 |
| 68 | P1 | `POST /v1/finance/products/buyout` | 待接 | — | B5 · 平台买断商品 |
| 69 | P1 | `POST /v1/finance/compensation` | 待接 | — | B6 · 申请赔偿报告 |
| 70 | P1 | `POST /v1/finance/decompensation` | 待接 | — | B6 · 申请赔偿冲回报告 |
| 71 | P1 | `POST /v1/report/finance/realization/list` | 待接 | — | B6 · 正式销售报告清单和编号 |
| 72 | P1 | `POST /v1/report/finance/realization/number/posting/create` | 待接 | — | B6 · 按编号申请逐包裹结算报告 |
| 73 | P1 | `POST /v1/report/info` | 待接 | — | B6 · 按 code 取异步报告状态和下载信息 |

## 核对依据

- 命令分派 的 `api call` 先检查 `gateway.approved`。契约中另有写入方法，所以不能用契约总数推断采集覆盖。活动名单走 trade.py 和 preflight.py 的成员读取，送仓包走 supply.py 的专用网关。
- 商品、订单和计划日报见 business.py，广告限定见 ads.py，图片处理见 listing.py，后台与市场查询见 seller.py。
- **A5 可离线复现**。records.py 已按退货 ID 翻页，但未投影原因、状态和事件时间。用 test_records.py 的 FakeGateway 调用 `return list --complete-days 1`，返回 `return_date_filter_not_verified`、`complete=false`，请求次数为 0。现有通用契约含两种日期过滤字段，接入前要验证边界。应计明细也应检查 `accrual_product_quantity_unknown`，缺件数时保留金额证据，暂停按件计算。

以下命令供拥有对应 CLI 源码的维护者离线复查。以下契约检查仅验证本地快照与源码的一致性，8 个测试模块共 283 项通过。

```sh
cd ozon-cli
python3.12 -B cli.py help --json
python3.12 -B cli.py --machine api check --against contracts.json
python3.12 -B -m unittest test_gateway test_ads test_business test_records test_trade test_preflight test_paging test_supply
```
