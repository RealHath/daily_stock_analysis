# 本仓库变更日志（Fork 本地）

本文件只记录 **本 fork 相对上游 [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) 的本地变更**。

> 上游的 `docs/CHANGELOG.md` 保持与上游完全一致、**不做本地修改**，以降低同步上游时的冲突面。
> 上游自身的版本变更请看 [CHANGELOG.md](CHANGELOG.md)。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
变更细节、判定口径、验证数据与回滚方式见 [二次开发变更记录](fork-customizations.md)。

## [Unreleased]

### 修复

- 修复合并上游后 CI offline 测试分片收集失败：上游 `ccea8a11` 移除 LiteLLM 时删除了 `tests/litellm_stub.py`，而 fork 两个独有测试（`test_score_anchor_and_data_gap.py`、`test_tushare_realtime_volume_unit.py`）仍 import 它，导致 `ModuleNotFoundError` 中断收集。移除这两处失效的 stub 引用（项目已无 litellm 运行时依赖）。
- 修复 CI `test_config_registry` 契约测试：`.env.example` 中 fork 的 `SCREENING_STRATEGY`/`RECOMMEND_PRICE_MAX`/`RECOMMEND_TOP_N` 为活跃赋值但未在官方配置注册表登记。改为注释形式（与其他 fork 变量一致），不影响 GitHub Actions Variables 的使用方式。
- 修复 CI `test_system_config_api` 6 个用例 500 错误：fork 独有字段 `REPORT_REVIEW_NEUTRAL_BAND_PCT`（提交 `8166b94e` 引入）的 `data_type` 误写为非法值 `"float"`，合法值应为 `"number"`（对照官方同类字段 `BACKTEST_NEUTRAL_BAND_PCT`）。此前误判为上游 bug，实际上游无此字段。

### 变更

- 合并上游 54 个提交（`106f4c66..88b577ea`），解决 `data_provider/tushare_fetcher.py` 成交量单位冲突：保留 fork 的「股」归一化 + 上游的价格校验/NaN 处理健壮性改进。
- 推荐邮件「策略一览」改为以官方策略元数据为单一数据源：运行时从 `list_strategies()` 读取官方 YAML 的策略名/分类，按 `risk_profile` 分组；口语化描述优先、官方新增策略回退官方描述；官方 API 异常时回退本地兜底表。消除与上游 10 套官方策略的重复维护。
- 多策略推荐邮件末尾新增「🔁 多策略重合榜」：统计被 2 套及以上策略同时选中的股票，展示名称/现价/命中套数/命中策略，按命中数降序、同数按最高分降序。统计口径与各策略正文展示的榜单完全一致（价格过滤后 Top N），超价股不参与；仅多策略且确有重合时出现，单策略或无重合时不渲染。
- 精简 AI 推荐邮件：删除「引擎原始榜（不限价）」，每套策略只展示一份榜单——设置 `RECOMMEND_PRICE_MAX` 时为「推荐列表（≤ N 元）」，未设置时为全量「推荐列表」；「策略一览」标题下新增价格筛选说明（`RECOMMEND_PRICE_MAX=N`）。邮件长度约为原来的一半。

### 修复

- 修复 CI 失败：upstream 新增 `check_english_logs.py`（运行时日志禁止中文），本 fork 的定制代码有 16 处中文 logger 文本触发检查，导致 `backend-tests (1/3)` 的 deterministic 步骤失败（测试尚未运行即中断）。已将全部 16 处改为英文，涉及 `src/daily_recommendation.py`（11 处，含移除日志参数里的中文邮件标题变量）、`src/analyzer.py`（评分锚定 2 处）、`data_provider/base.py` 与 `tushare_fundamental_adapter.py`（Tushare provider 3 处）、`main.py`（推荐邮件异常 1 处）。仅改日志文本，不动业务逻辑与邮件内容；本地 `check_english_logs` 已 0 违规。
- 优化 AI 推荐邮件重复信息：当 `RECOMMEND_PRICE_MAX` 筛选后名单与原始榜完全一致（按股票代码与顺序比对）时，不再把同样的入选理由/因子/现价完整渲染两遍，合并为单个「推荐列表（原始榜 = 价格筛选榜）」并附一行说明；两榜不同（有候选超过价格上限）或不限价时保持原有双榜/单榜格式不变。已确认限价逻辑本身正确：`original = candidates[:top_n]` 不做价格过滤，限价只作用于价格榜；榜单相同是因为候选价格本来就都低于上限（如 4.64 / 12.32 / 43.11 元）。
- 修复 AI 推荐邮件在默认配置下永远不发送的 bug：`main.py` 中推荐邮件调用原先被 `merge_notification`（合并推送开关，默认 `false` 且 workflow 未透传）门控，导致即使 `SCREENING_ENABLED=true` 也不会发推荐邮件。现改为仅受 `--no-notify` 控制，与合并推送开关解耦；推荐邮件自身的开关仍由 `SCREENING_ENABLED` 决定。同时为推荐生成/发送的异常日志补充堆栈（`exc_info=True`），便于定位真实错误；workflow 新增透传 `SCREENING_SNAPSHOT_CACHE_TTL_SEC`、`SNAPSHOT_FALLBACK_MAX_AGE_HOURS` 两个缓存调优变量。

### 新功能

- 每日新增独立邮件「今日 AI 推荐 Top N」：复用已有选股引擎（`ScreeningService`）从全 A 股筛选，AI 重排给出入选理由/市场观点/组合风险，渲染风格与现有报告一致（emoji + 分级标题 + 加粗标签）。以独立邮件发送（标题「🤖 AI 智能推荐 - 日期」），不与个股/大盘主报告混合，复用现有 SMTP 配置与收件人。邮件同时展示两份列表：① 引擎原始榜（策略默认价，不限用户价格上限）② 价格筛选榜（≤ `RECOMMEND_PRICE_MAX`，如 50 元）；未设价格上限时退回单列表。完全 fail-open——选股失败或两份列表均无候选则跳过该邮件，原主报告照常发送。新增 `src/daily_recommendation.py`，`main.py` 推送后独立调用。开关与参数：`SCREENING_ENABLED=true` 开启、`SCREENING_STRATEGY`（默认 `balanced_alpha`）、`RECOMMEND_PRICE_MAX`（价格上限，如 `50`）、`RECOMMEND_TOP_N`（默认 5），workflow `env:` 与 `.env.example` 均已透传/说明。两份列表共用一次选股结果（多取 Top N×4 候选），价格过滤在结果层做，不改动筛选引擎代码。支持多策略：`SCREENING_STRATEGY` 可用英文逗号分隔多套策略（如 `dual_low,quality_value,balanced_alpha`），一次运行循环执行、同一封邮件按策略分段展示，各带自己的原始榜/价格榜/市场观点/组合风险；多策略共用 5 分钟行情快照缓存，单套失败独立跳过，只填 1 套时邮件格式与原来完全一致。多策略邮件首部附「策略一览」表格：按稳健型/均衡型/激进型三类列出全部 10 套策略的中文名与一句话含义，并标记本次运行的策略，方便对照切换；单策略邮件不含该表格。
- 新增可切换的 A 股基本面 provider：`FUNDAMENTAL_PROVIDER=tushare` 时改用 Tushare Pro 财务接口（`fina_indicator` / `income` / `cashflow` / `dividend` / `forecast` / `express` / `top10_holders` / `stk_holdernumber` / `moneyflow` / `top_list`）聚合成长性/业绩分红/机构/资金流/龙虎榜，绕开在海外 IP 被限流的东财接口；默认仍为 `akshare`，原链路零改动。新 provider 不设独立超时，与 AkShare 共用 `FUNDAMENTAL_STAGE_TIMEOUT_SECONDS` / `FUNDAMENTAL_FETCH_TIMEOUT_SECONDS` 预算，且保持 fail-open 与相同返回结构；workflow `env:` 已透传该变量，Settings 配置即可生效。
- 邮件报告标题追加「（基本面）（技术面）」标注：改 `report_language.py` 中文 `dashboard_title`，一处覆盖 Python fallback 与 Jinja 模板、Markdown 与企业微信渠道，方便非专业用户一眼识别报告包含的分析维度。

### 修复

- GitHub Actions workflow（`00-daily-analysis.yml`）透传基本面超时与东财补丁变量：此前 `FUNDAMENTAL_STAGE_TIMEOUT_SECONDS`、`FUNDAMENTAL_FETCH_TIMEOUT_SECONDS`、`ENABLE_EASTMONEY_PATCH` 虽已在 Settings 配置，但 workflow 的 `env:` 未引用，导致运行时始终使用默认值（8s / 8s / false），基本面聚合因预算耗尽而全部降级为「数据缺失」。现按 `vars. || secrets. || 默认值` 模式补上引用，Settings 中的配置方可生效。

## [2026-11-18]

### 新功能

- 提示词新增「评分锚定」：`sentiment_score` 以确定性技术面评分（`trend_analysis.signal_score`）为基线，允许区间 ±10；越界会被截断到边界，并在 `dashboard.score_anchor` 记录「系统分 / 模型原始分 / 调整幅度 / 是否截断」，同时写 WARNING 日志。四个提示词变体（legacy / 标准 × 中英）均已接入。
- 提示词新增「本轮数据缺口」段落：把基本面各分块（估值/成长/业绩/机构/资金流/龙虎榜/板块）、筹码、盘中估算行情、市场结构缺失字段、新闻缺失等显式列进提示词，并要求写入 `dashboard.phase_decision.data_limitations`、缺失维度的结论必须写明「数据不足，无法判断」、`confidence_level` 不得为「高」。数据齐全时该段落不输出（零回归）。
- 报告新增「🧮 评分说明」小节：在「核心结论」之后展示**最终评分 / 技术面基线 / 实际调整幅度 / 调整依据**，被截断时额外说明「模型原评分 X 分超出允许区间，已收敛为 Y 分」。只呈现结果与原因，不暴露内部字段名。

- 每日报告新增「复盘对照」：按可配置窗口回验最近 N 次历史判断的实际涨跌与方向正确性，并在报告尾部汇总命中率；价格或历史不足时降级为「待观察」，不阻断推送（`REPORT_REVIEW_N` 默认 `0` = 关闭、`REPORT_REVIEW_HORIZON_DAYS` 默认 `3`、`REPORT_REVIEW_NEUTRAL_BAND_PCT` 默认 `1.0`）。提交 `8166b94e`。
- GitHub Actions 每日分析新增数据库持久化：分析结束后合并 SQLite WAL 并把 `data/stock_analysis.db` 提交回仓库，使回测、复盘对照与策略自适应权重可以跨运行累积样本。提交 `8166b94e`。

### 修复

- 实时行情成交量统一归一为「股」，修复 `UnifiedRealtimeQuote.volume` 契约被违反导致的量比 100 倍偏差：Tushare Pro `quotation`（`vol` 为手）与 AkShare 东财现货（`成交量` 为手）此前直接把原值写入按「股」口径使用的字段，覆盖日线后被判成「缩量上涨」；实盘样例（002832）量比由 0.0117 修正为 1.17、技术评分 62 → 66。新增 `realtime_types.normalize_realtime_volume_to_shares()` 用「成交额 / 价格」反推股数做交叉校验，上游口径变化时自动纠正，无法校验时退回源口径声明。提交 `936aa00a`。

### 文档

- 新增 [本仓库二次开发变更记录](fork-customizations.md)：汇总改动范围、判定口径、真实环境验证数据、风险与回滚方式，以及同步上游时的冲突面说明。提交 `a5e9f6e2`。
- 新增本文件，用于隔离本地变更记录，避免修改上游 `docs/CHANGELOG.md`。提交 `--`。
