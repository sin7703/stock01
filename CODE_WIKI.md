# InStock 量化交易系统 - Code Wiki

> 面向开发者的深度代码手册。本文档从**架构设计、目录结构、核心模块、设计模式、数据流、数据库、调度流程、扩展开发**八个维度，完整剖析 InStock 的技术实现路径。

---

## 一、项目概览

### 1.1 项目定位
InStock 是一套 **A 股数据抓取 → 指标计算 → K 线形态识别 → 策略选股 → 回测验证 → 可视化展示 → 自动交易** 的全栈量化研究平台。

**关键词**：东方财富爬虫、TA-Lib 32 指标、61 种 K 线形态、CYQ 筹码分布、10 种内置选股策略、Tornado Web、Bokeh 交互 K 线、easytrader 自动打新。

### 1.2 技术栈全景图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Presentation (Web 可视化层)                        │
│   Tornado 6.x (异步 Web) · Bokeh 3.x (交互图) · jQuery + Bootstrap 3    │
│   SpreadJS (表格商业控件) · Ace Admin (后台模板)                         │
├─────────────────────────────────────────────────────────────────────────┤
│                        Orchestration (调度编排层)                         │
│   Job 批处理 (7步流水线) · ClockEngine (时钟事件) · EventEngine (事件)  │
│   cron + Supervisor (进程守护) · ThreadPoolExecutor (三层并发)          │
├─────────────────────────────────────────────────────────────────────────┤
│                        Core Logic (核心逻辑层)                            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────────┐  │
│  │ Indicator  │  │  Pattern   │  │  Strategy  │  │  CYQ 筹码分布    │  │
│  │ 32项技术指 │  │ 61种K线形 │  │ 10种选股策 │  │ 三角衰减算法     │  │
│  │ 标计算     │  │ 态识别     │  │ 略引擎     │  │ (210日周期)      │  │
│  └────────────┘  └────────────┘  └────────────┘  └──────────────────┘  │
│  ┌────────────────────┐  ┌──────────────────────────────────────────┐   │
│  │ Backtest 回测引擎  │  │ Risk (注意: 当前未实现,需自行扩展)       │   │
│  │ 1~100日收益率统    │  │  止损/止盈/仓位/熔断/滑点/手续费         │   │
│  └────────────────────┘  └──────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────┤
│                        Data Layer (数据接入层)                            │
│   eastmoney_fetcher (Cookie+代理池+重试) · 13个 crawling 模块           │
│   新浪财经(交易日历/龙虎榜) · 历史K线 gzip 本地缓存                      │
├─────────────────────────────────────────────────────────────────────────┤
│                        Storage (持久化层)                                 │
│   MySQL 8 / MariaDB · PyMySQL + SQLAlchemy 2.x · torndb (Tornado直连)   │
│   25+ 业务表 · 元数据驱动表结构定义                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                        Trade Execution (交易执行层 — Windows Only)       │
│   easytrader 0.23.x · GUI自动化(同花顺客户端) · OCR验证码识别            │
│   MainEngine + StrategyTemplate · 策略热重载 (watch file)               │
├─────────────────────────────────────────────────────────────────────────┤
│                        Infra Libs (基础设施)                              │
│   singleton_type (线程安全单例元类) · trade_time (A 股交易日历)         │
│   crypto_aes (AES 加密) · Logbook 日志 · run_template (批处理模板)      │
│   arrow (时间) · pandas 2.x + numpy 2.x + TA-Lib 0.6                    │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 运行时三大进程

| 进程角色 | 启动脚本 | 端口/日志 | 职责 |
|---------|---------|----------|------|
| **Web 展示** | `instock/bin/run_web.sh` | `9988` · `stock_web.log` | HTTP 服务、可视化查询、交互K线 |
| **数据批处理** | `instock/bin/run_job.sh` | `stock_execute_job.log` | 每日 7 步流水线抓取/计算/回测 |
| **自动交易** | `instock/bin/run_trade.bat` | `stock_trade.log` | Windows 下 easytrader 交易引擎 (打新 10:00) |

进程守护配置参见 [supervisord.conf](file:///workspace/supervisor/supervisord.conf#L1-L40)。

---

## 二、目录结构导航

```
/workspace/
├── instock/                          # 主代码包 (Python Package)
│   ├── __init__.py
│   │
│   ├── bin/                          # ═══【启动脚本】═══
│   │   ├── run_web.sh/.bat           # Web 服务启动 (Tornado :9988)
│   │   ├── run_job.sh/.bat           # 每日批处理全量流水线
│   │   ├── run_trade.bat             # 自动交易 (Windows Only)
│   │   ├── run_cron.sh               # 容器内 cron 守护
│   │   └── restart_web.sh            # Web 热重启
│   │
│   ├── config/                       # ═══【配置文件】═══
│   │   ├── proxy.txt                 # HTTP 代理池 (ip:port 或 user:pw@ip:port)
│   │   ├── eastmoney_cookie.txt      # 东方财富 Cookie (反爬)
│   │   └── trade_client.json         # 券商账户 (明文, 实盘需加密)
│   │
│   ├── core/                         # ═══【核心计算层】═══
│   │   ├── stockfetch.py             # 🔑 抓取调度中心 (13类数据入口函数)
│   │   ├── eastmoney_fetcher.py      # 🔑 东方财富 HTTP 请求器 (Cookie+连接池+重试)
│   │   ├── tablestructure.py         # 🔑 元数据中枢: 25+表结构 + 10策略注册表 + 指标/形态字典
│   │   ├── singleton_stock.py        # 🔑 股票(日行情/历史K线) 单例共享 + 多线程并发抓取
│   │   ├── singleton_proxy.py        # 代理池单例 (random.choice 取代理)
│   │   ├── singleton_trade_date.py   # 交易日历单例 (新浪来源)
│   │   ├── singleton_stock_web_module_data.py  # Web 菜单元数据单例
│   │   │
│   │   ├── crawling/                 # 【13 个爬虫模块】
│   │   │   ├── stock_hist_em.py      # 个股历史K线 (前复权/后复权) + 分页抓取
│   │   │   ├── fund_etf_em.py        # ETF 实时+历史
│   │   │   ├── stock_selection.py    # 综合选股 (>200条件)
│   │   │   ├── stock_fund_em.py      # 个股/行业/概念 资金流向 (1/3/5/10日)
│   │   │   ├── stock_lhb_em.py       # 东方财富龙虎榜 (明细/机构买卖统计)
│   │   │   ├── stock_lhb_sina.py     # 新浪龙虎榜
│   │   │   ├── stock_dzjy_em.py      # 大宗交易 (每日统计)
│   │   │   ├── stock_fhps_em.py      # 分红配送
│   │   │   ├── stock_chip_race.py    # 早盘抢筹 / 尾盘抢筹
│   │   │   ├── stock_limitup_reason.py  # 涨停原因揭秘
│   │   │   ├── stock_cpbd.py         # 筹码分布 (备用)
│   │   │   └── trade_date_hist.py    # A 股交易日历 (新浪来源)
│   │   │
│   │   ├── indicator/                # 【技术指标】
│   │   │   └── calculate_indicator.py # 🔑 32 项指标 (MACD/KDJ/BOLL/RSI/DMI/ATR/VR/CR...)
│   │   │
│   │   ├── pattern/                  # 【K线形态】
│   │   │   └── pattern_recognitions.py  # 61 形态 (TA-Lib CDL* 全家桶)
│   │   │
│   │   ├── strategy/                 # 【10 种选股策略】(每文件一个 check() 函数, 返回 bool)
│   │   │   ├── enter.py              # 放量上涨 (量比≥2 成交额≥2亿 涨幅≥2%)
│   │   │   ├── keep_increasing.py    # 均线多头 (MA30连续向上且涨幅>20%)
│   │   │   ├── parking_apron.py      # 停机坪 (大阳后连续3日高开高走)
│   │   │   ├── backtrace_ma250.py    # 回踩年线 (突破MA250后缩量回踩)
│   │   │   ├── breakthrough_platform.py  # 突破平台 (站上60日均线+放量)
│   │   │   ├── low_backtrace_increase.py # 无大幅回撤 (60日无-7%单日)
│   │   │   ├── turtle_trade.py       # 海龟交易 (创60日新高)
│   │   │   ├── high_tight_flag.py    # 高窄旗形 (10~24日内翻倍+龙虎榜机构)
│   │   │   ├── climax_limitdown.py   # 放量跌停 (跌幅>9.5%+量比≥4)
│   │   │   └── low_atr.py            # 低ATR成长 (250日上市+10日高低>1.1倍)
│   │   │
│   │   ├── backtest/                 # 【回测验证】
│   │   │   └── rate_stats.py         # 1~100 日收益率向量 (相对信号日收盘价)
│   │   │
│   │   └── kline/                    # 【K线可视化】
│   │       ├── visualization.py      # 🔑 Bokeh 画图主入口 (K线+均线+CYQ+十字线+工具条)
│   │       ├── cyq.py / cyq.js       # 🔑 筹码分布算法 (Py+JS 双实现, 三角衰减+换手率衰减)
│   │       └── indicator_web_dic.py  # 指标中英文显示映射
│   │
│   ├── job/                          # ═══【批处理 Job】═══ (每文件 = 1 个独立可运行 job)
│   │   ├── init_job.py               # Step 0: 建库建表 (CREATE DATABASE + attention 表)
│   │   ├── basic_data_daily_job.py   # Step 1: 实时行情 (股票+ETF spot 数据)
│   │   ├── basic_data_other_daily_job.py  # Step 2: 其他基础数据 (资金流/龙虎榜/分红/抢筹/涨停原因...)
│   │   ├── basic_data_after_close_daily_job.py # Step 7: 收盘后 2h 数据 (大宗交易)
│   │   ├── selection_data_daily_job.py       # 综合选股数据
│   │   ├── indicators_data_daily_job.py      # Step 3: 32项指标计算 + 买入/卖出信号二次筛选
│   │   ├── klinepattern_data_daily_job.py    # Step 4: 61种K线形态计算
│   │   ├── strategy_data_daily_job.py        # Step 5: 10种策略选股 (并发 40 线程 × 10)
│   │   ├── backtest_data_daily_job.py        # Step 6: 回填100日收益率回测数据
│   │   └── execute_daily_job.py     # 🔑 全量流水线编排 (7步+线程池并发)
│   │
│   ├── lib/                          # ═══【基础工具库】═══
│   │   ├── database.py               # 🔑 DB 入口 (3种连接模式 + insert/update/query 封装)
│   │   ├── torndb.py                 # Tornado 同步 MySQL 驱动 (web 层用)
│   │   ├── trade_time.py             # 🔑 A 股交易日/交易时段判断 (9:15-11:30, 13:00-15:00)
│   │   ├── singleton_type.py         # 🔑 线程安全单例元类 (RLock + 元类 __call__)
│   │   ├── run_template.py           # 🔑 Job 参数解析 (当前日/枚举日/区间日 + 并发跑)
│   │   ├── crypto_aes.py             # AES 对称加密 (目前未用于交易密码)
│   │   └── version.py                # 版本号字符串
│   │
│   ├── trade/                        # ═══【自动交易模块】═══ (⚠️ 仅 Windows 可用)
│   │   ├── trade_service.py          # MainEngine 启动入口 (10:00 触发打新)
│   │   ├── usage.md                  # easytrader 券商配置手册
│   │   │
│   │   ├── robot/
│   │   │   ├── engine/
│   │   │   │   ├── main_engine.py    # 🔑 主引擎 (券商连接+策略加载+时钟+信号订阅)
│   │   │   │   ├── event_engine.py   # 🔑 事件驱动 (Queue+线程池, register/put/listen)
│   │   │   │   └── clock_engine.py   # 🔑 时钟引擎 (1s tick + moment 定点 + interval 间隔)
│   │   │   └── infrastructure/
│   │   │       ├── strategy_template.py   # 🔑 策略基类 (init/strategy/clock/shutdown 钩子)
│   │   │       ├── strategy_wrapper.py    # 策略进程隔离包装 (mp.Queue + 子进程)
│   │   │       └── default_handler.py     # 默认日志处理器 (控制台+文件)
│   │   │
│   │   └── strategies/
│   │       ├── stagging.py           # 🔑 打新策略 (10:00 整 auto_ipo)
│   │       └── stratey1.py           # 示例策略 (复制修改扩展)
│   │
│   └── web/                          # ═══【Web 层】═══
│       ├── web_service.py            # 🔑 Tornado App 入口 (路由表+端口9988)
│       ├── base.py                   # BaseHandler (DB 健康检查重连) + LeftMenu
│       ├── dataTableHandler.py       # 列表页: /data (HTML) + /api_data (JSON AJAX)
│       ├── dataIndicatorsHandler.py  # 详情页: 个股指标+Bokeh图+关注增删
│       │
│       ├── templates/                # Jinja2 模板
│       │   ├── index.html            # 首页 (项目介绍)
│       │   ├── stock_web.html        # 通用数据列表页 (SpreadJS 表格)
│       │   ├── stock_indicators.html # 个股详情页 (嵌入 Bokeh 组件)
│       │   ├── layout/               # Tornado+Bokeh layout 模板
│       │   └── common/               # header/footer/left_menu/meta 复用片段
│       │
│       └── static/                   # 静态资源
│           ├── css/ (Bootstrap 3.4, Ace Admin, datepicker, SpreadJS)
│           ├── fonts/ (FontAwesome 4.5)
│           ├── img/ (favicon)
│           └── js/  (jQuery 3.7, Bootstrap, Bokeh 3.8, Ace, SpreadJS, FileSaver)
│
├── cron/                             # cron.d 定时任务 (cron.hourly / workdayly / monthly)
├── docker/                           # Docker 构建资源 (Dockerfile + docker-compose + build.sh)
├── supervisor/                       # 进程守护配置 (supervisord.conf, 管理 job/web/cron 三进程)
├── img/                              # README 截图
├── requirements.txt                  # Python 依赖锁定版本 (18 个包)
└── README.md                         # 项目用户手册 (安装/使用/部署)
```

---

## 三、核心模块详解

### 3.1 数据接入层

#### 3.1.1 东方财富请求器 [eastmoney_fetcher.py](file:///workspace/instock/core/eastmoney_fetcher.py#L16-L149)

```python
# 单例全局实例 (所有爬虫模块共享会话池)
fetcher = eastmoney_fetcher()

class eastmoney_fetcher:
    def _create_session(self):
        # ┌─ 连接池: HTTPAdapter pool=50
        # ├─ 重试策略: 3 次 + backoff=0.1s + 429/5xx 状态码
        # ├─ 请求头: Chrome User-Agent + Referer(quote.eastmoney.com)
        # └─ Cookie 注入优先级链: 环境变量 EAST_MONEY_COOKIE > 配置文件 eastmoney_cookie.txt > 内置默认

    def make_request(url, params, retry=3, timeout=10):
        # GET: 失败后 random sleep(1~3s) 再重试, 最后 raise

    def make_post_request(url, ...):  # POST 同等策略, timeout=60s
```

#### 3.1.2 抓取调度中心 [stockfetch.py](file:///workspace/instock/core/stockfetch.py)

**13 个数据入口函数一览表**：

| 函数 | 爬虫模块 | 数据 | 存入表 |
|------|---------|------|--------|
| `fetch_stocks(date)` | [stock_hist_em.py](file:///workspace/instock/core/crawling/stock_hist_em.py#L21-L80) | A 股实时快照 (分页50条/页) | `cn_stock_spot` |
| `fetch_etfs(date)` | fund_etf_em | ETF 快照 | `cn_etf_spot` |
| `fetch_stock_selection()` | stock_selection | 综合选股结果 | `cn_stock_selection` |
| `fetch_stocks_fund_flow(idx)` | stock_fund_em | 个股资金流 1/3/5/10 日 | `cn_stock_fund_flow` |
| `fetch_stocks_sector_fund_flow(sect, ind)` | stock_fund_em | 行业/概念资金流 | `cn_stock_fund_flow_{industry,concept}` |
| `fetch_stocks_bonus(date)` | stock_fhps_em | 分红配送 | `cn_stock_bonus` |
| `fetch_stock_lhb_data(date, 12)` | stock_lhb_em | 龙虎榜近12日上榜明细 | `cn_stock_lhb` |
| `fetch_stock_top_entity_data(date)` | stock_lhb_em | 近90日2次以上机构参与股票集合 | (策略运行时内存过滤) |
| `fetch_stock_top_data(date)` | stock_lhb_sina | 新浪龙虎榜统计 | `cn_stock_top` |
| `fetch_stock_blocktrade_data(date)` | stock_dzjy_em | 大宗交易每日统计 | `cn_stock_blocktrade` |
| `fetch_stock_chip_race_open/end(date)` | stock_chip_race | 早盘/尾盘抢筹 | `cn_stock_chip_race_{open,end}` |
| `fetch_stock_limitup_reason(date)` | stock_limitup_reason | 涨停股票及原因 | `cn_stock_limitup_reason` |
| `fetch_stock_hist((date,code), ...)` | stock_hist_em | 个股历史日K (前复权 qfq) | 内存+gzip缓存 |

**历史 K 线缓存**（[stock_hist_cache()](file:///workspace/instock/core/stockfetch.py#L368-L401)）：
```
目录: instock/cache/hist/{YYYYMM}/{YYYYMMDD}/{code}{adjust}.gzip.pickle
命中: pd.read_pickle(compression="gzip") 直接返回 (提升10x+)
未命中: 抓东方财富 → sort_index → 单位换算(手→股) → p_change(ROC1) → gzip 落盘
```

#### 3.1.3 并发抓取单例 [singleton_stock.py](file:///workspace/instock/core/singleton_stock.py#L16-L59)

```python
class stock_hist_data(metaclass=singleton_type):  # 元类实现线程安全单例
    def __init__(self, date, stocks, workers=16):
        # ThreadPoolExecutor(16) 并发拉取 5000+ 股票历史 K 线
        # 结果 dict: key=(date_str, code, name), value=DataFrame(OHLCV)
```

---

### 3.2 指标计算引擎 [calculate_indicator.py](file:///workspace/instock/core/indicator/calculate_indicator.py#L13-L150)

**设计原则：TA-Lib 为主 + 手动重算（确保与同花顺/通达信一致）+ 数值 NaN/Inf 清零**

| 指标族 | 实现路径 |
|-------|---------|
| MACD / KDJ / BOLL / TRIX / SMA / RSI / ROC / CCI / SAR / PSY / MFI | **直接 TA-Lib 函数** (参数已对齐) |
| DMI (+DI/-DI/DX/ADX/ADXR) | **不用 TL native**，按 stockstats 公式手动：`PDI=EMA(PDM)/ATR*100` |
| CR / VR / DMA / OBV / EMV / BIAS / VWMA / PPO / WT / Supertrend / DPO / VHF / RVI / FI / ENE / STOCHRSI | **numpy 向量化 + TA-Lib MA/EMA 组合** |
| 自定义 MA 系列 (MA5/10/20/50/200) | `tl.MA(timeperiod=N)` |

Job 层调用方式（[indicators_data_daily_job.py#L61-L83](file:///workspace/instock/job/indicators_data_daily_job.py#L61-L83)）：
```
ThreadPoolExecutor(workers=40) → 每股票并行调用 get_indicator()
  → 对该股票历史DataFrame计算 32 列指标 → 返回当日尾部一行 → 落库 cn_stock_indicators
二次筛选 guess_buy():  KDJ超买+RSI80+CCI100+CR300+WR+VR160 → 入 cn_stock_indicators_buy
```

---

### 3.3 K 线形态识别 [pattern_recognitions.py](file:///workspace/instock/core/pattern/pattern_recognitions.py#L10-L70)

**61 种形态 = TA-Lib `CDL*` 全量函数**（参见 [tablestructure.py#L417-L533](file:///workspace/instock/core/tablestructure.py#L417-L533)）：

```python
# 注册格式 (tablestructure)
'two_crows':           {'func': tl.CDL2CROWS, 'cn': '两只乌鸦'}
'morning_star':        {'func': tl.CDLMORNINGSTAR, 'cn': '晨星'}
'engulfing_pattern':   {'func': tl.CDLENGULFING, 'cn': '吞噬模式'}
'shooting_star':       {'func': tl.CDLSHOOTINGSTAR, 'cn': '射击之星'}
# ... 共 61 条

# 运行态 (pattern_recognitions.py#L22-L26)
for k in stock_column:
    data[k] = stock_column[k]['func'](open_arr, high_arr, low_arr, close_arr)
    # 返回值约定: +100 = 买入形态, -100 = 卖出形态, 0 = 未出现
```

KLine Job（[klinepattern_data_daily_job.py#L59-L79](file:///workspace/instock/job/klinepattern_data_daily_job.py#L59-L79)）筛选 61 列中「任意一列≠0」的股票写入 `cn_stock_pattern`。

---

### 3.4 筹码分布 CYQ 算法 [cyq.py](file:///workspace/instock/core/kline/cyq.py#L13-L80)

```
算法核心思想: 换手率衰减 + 三角分布叠加

输入: cyq_days=210 根K线(OHLC + turnover换手率)
输出: 150 (accuracy_factor) 个价格档位的筹码分布曲线

Pseudo Code:
  1. 遍历 210 日 K线:
     a. 旧筹码衰减: xdata[n] *= (1 - turnover_rate)   # 老筹码被换手洗掉
     b. 当日新成交量分布: 以 avg=(O+C+H+L)/4 为中心的上下两个三角形叠加
        - [L, avg] 递增 (下三角 up)
        - [avg, H] 递减 (上三角 down)
        - 一字板 H==L: 单峰三角 GPoint 处理
  2. boundary = 第一个价格档位 ≥ 当日收盘价
     - 0~boundary: 蓝色 = 套牢盘 (当前价以下买入)
     - boundary~end: 红色 = 获利盘 (当前价以上买入, 实际是 > 收盘价的是套牢? TODO 验证颜色含义)
  3. 输出 x(筹码量归一化), y(价格轴)
```

可视化渲染见 [visualization.py#L91-L100](file:///workspace/instock/core/kline/visualization.py#L91-L100)：红/蓝 `varea` 半透明填充 + 虚线 `平均成本线` + 文字标注。

---

### 3.5 策略引擎

#### 3.5.1 策略注册表 [tablestructure.py#L391-L415](file:///workspace/instock/core/tablestructure.py#L391-L415)

```python
TABLE_CN_STOCK_STRATEGIES = [
    # (表名, 中文名, 检查函数引用, 列结构)
    {'name': 'cn_stock_strategy_enter',               'cn': '放量上涨',     'func': enter.check_volume},
    {'name': 'cn_stock_strategy_keep_increasing',     'cn': '均线多头',     'func': keep_increasing.check},
    {'name': 'cn_stock_strategy_parking_apron',       'cn': '停机坪',       'func': parking_apron.check},
    {'name': 'cn_stock_strategy_backtrace_ma250',     'cn': '回踩年线',     'func': backtrace_ma250.check},
    {'name': 'cn_stock_strategy_breakthrough_platform','cn': '突破平台',    'func': breakthrough_platform.check},
    {'name': 'cn_stock_strategy_low_backtrace_increase','cn': '无大幅回撤', 'func': low_backtrace_increase.check},
    {'name': 'cn_stock_strategy_turtle_trade',        'cn': '海龟交易法则', 'func': turtle_trade.check_enter},
    {'name': 'cn_stock_strategy_high_tight_flag',     'cn': '高而窄的旗形', 'func': high_tight_flag.check_high_tight},
    {'name': 'cn_stock_strategy_climax_limitdown',    'cn': '放量跌停',     'func': climax_limitdown.check},
    {'name': 'cn_stock_strategy_low_atr',             'cn': '低ATR成长',    'func': low_atr.check_low_increase},
]
```

#### 3.5.2 并发执行（[strategy_data_daily_job.py](file:///workspace/instock/job/strategy_data_daily_job.py#L23-L94)）

```
并发层级 (三级 ThreadPool):
  main() 外层:    ThreadPoolExecutor(默认)          → 10 个策略并行跑
    prepare(s):
      stock_hist_data() (单例共享历史K线数据)
      run_check(): ThreadPoolExecutor(workers=40)   → 全市场 5000+ 股票并行 check
          k → strategy.func(k, stocks[k], date)     → 返回 True/False
  每策略命中 → DELETE同日旧数据 + INSERT INTO 对应策略表
```

#### 3.5.3 策略函数签名（所有策略必须遵守）

```python
def check_volume(code_name, data, date=None, threshold=60):
    """
    Args:
        code_name:  (date_str, code, name) 元组 (来自 stock_hist_data key)
        data:       DataFrame(OHLCV + p_change) 完整历史K线
        date:       回测锚定日期 (None=最新)
        threshold:  最少K线数要求
    Returns:
        bool: True = 该股票在 date 日触发本策略买入信号
    """
```

10 种策略具体选股条件可参考对应源码或 README 第七节。

---

### 3.6 回测验证引擎 [rate_stats.py](file:///workspace/instock/core/backtest/rate_stats.py#L12-L50)

**计算对象**：任何写入策略表/指标买卖表的「信号日」股票。计算其后续 **1~100 个交易日相对收益率**。

```
输入:  code_name=(date, code, name)  [date=信号触发日],  data=历史K线
输出:  Series([date, code, rate_1, rate_2, ..., rate_100])

rate_i = round(100 * (close_i - close_signal) / close_signal, 2)
close_signal = 信号当日收盘价 (⚠️ 实盘偷价问题: 应改用 T+1 开盘价 + 滑点)
补空: 若数据不足 100 根 (股票新上市或回测日距今日不足), 尾部填 None
```

回填 Job（[backtest_data_daily_job.py#L24-L98](file:///workspace/instock/job/backtest_data_daily_job.py#L24-L98)）逻辑：对 2 张指标表 + 10 张策略表，扫描 `rate_100 IS NULL` 的历史行 → 40 线程并发填充 → `UPDATE` 回表。

---

### 3.7 交易引擎（Windows Only）

#### 3.7.1 三大核心引擎（[trade/robot/engine/](file:///workspace/instock/trade/robot/engine/)）

```
MainEngine (交易总控)
  ├── easytrader.use('gf_client'/'ht_client'/'ths'/'xq'...)  → 券商连接
  │     └── user.prepare(trade_client.json)  → 登录账号(明文密码!)
  ├── EventEngine  ── Queue(事件) + Thread 消费
  │     register(event_type, handler) / put(event) / unregister
  └── ClockEngine  ── 每 1s tick
        ├── 固定时刻:  9:00 open / 11:30 pause / 13:00 continue / 15:00 close
        ├── 注册时刻:  strategy 自定义 (如 stagging 10:00:00)
        └── 固定间隔:  0.5m / 1m / 5m / 15m / 30m / 60m
```

**事件发布链**：`ClockEngine.tock()` 命中 → `push_event_type(Clock)` → `EventEngine.put()` → 策略 `clock(event)` 回调。

#### 3.7.2 策略模板 [StrategyTemplate](file:///workspace/instock/trade/robot/infrastructure/strategy_template.py#L9-L42)

```python
class StrategyTemplate:
    name = '...'            # 必须唯一
    def init(self): pass    # 注册时钟事件的地方
    def strategy(self): pass  # 触发时的核心逻辑
    def clock(self, event):  # 统一时钟回调 (区分 event.data.clock_event: 'open'/30/'stagging'/...)
        if event.data.clock_event == self.name: self.strategy()
    def shutdown(self): pass  # 进程退出前的保存钩子
```

**策略热重载** ([main_engine.py#L50-L133](file:///workspace/instock/trade/robot/engine/main_engine.py#L50-L133))：

```python
is_watch_strategy = True  # ⚠️ 仅开发环境
  → 后台线程每 2s 检查 strategies/*.py mtime
     → 变化: unlisten老策略 → importlib.reload → listen新策略实例
```

#### 3.7.3 打新策略 [stagging.py](file:///workspace/instock/trade/strategies/stagging.py#L14-L56)

```python
def init(self):
    self.clock_engine.register_moment("stagging", dt.time(10, 0))  # 每个交易日 10:00

def strategy(self):
    self.user.auto_ipo()   # 调用 easytrader 内置打新 (读取当日可申购新股列表 → 一键申购)
```

---

### 3.8 Web 展示层 [web_service.py](file:///workspace/instock/web/web_service.py#L35-L86)

#### 3.8.1 路由表 (Tornado 4 路由)

```
GET  /                                    → HomeHandler → render(index.html)
GET  /instock/                            → 同上
GET  /instock/data?table_name=xxx         → GetStockHtmlHandler → render(stock_web.html)
       传参: table_name = cn_stock_spot / cn_stock_strategy_enter / ...
       上下文: web_module_data (菜单元数据) + date_now (最新数据日期) + leftMenu

GET  /instock/api_data?name=xxx&date=YYYY-MM-DD  → GetStockDataHandler → JSON (SpreadJS 数据源)
       SQL: SELECT * [+ order_columns] FROM `table` [WHERE date=%s] [ORDER BY ...]
       自定义 JSONEncoder: date→OADate(兼容SpreadJS), bytes→是/否

GET  /instock/data/indicators?code=xxx           → GetDataIndicatorsHandler → stock_indicators.html
       嵌入 Bokeh K线图: components(script/div) + 指标面板Tab
POST /instock/control/attention                   → SaveCollectHandler → 关注股票增删
```

#### 3.8.2 菜单元数据驱动 [singleton_stock_web_module_data.py](file:///workspace/instock/core/singleton_stock_web_module_data.py#L12-L241)

**为什么可以做到"加表不加代码"？** —— 所有 Web 列表页都复用同一个 `stock_web.html` 模板 + 同一个 `GetStockHtmlHandler`，差异仅在 `web_module_data` 对象：

```python
wmd.web_module_data(
    mode="query",                          # query / editor
    type="股票策略数据",                    # 左侧分类
    ico="fa fa-check-square-o",            # FontAwesome 图标
    name="放量上涨",                        # 菜单显示名
    table_name="cn_stock_strategy_enter",  # 对应物理表 (同时作为 URL 参数)
    columns=tuple(...),                    # SELECT 的列
    column_names=tuple(...),               # SpreadJS 中文表头
    is_realtime=True,                      # True=用T日(最近交易日)数据, False=T-1
    order_columns="(子查询关注时间)",       # 额外 SELECT 的表达式 (如关注置顶用)
    order_by="`cdatetime` DESC"            # ORDER BY 子句
)
```

后续 10 个策略表通过 `for table in TABLE_CN_STOCK_STRATEGIES` 循环追加 `web_module_data` 到菜单。

#### 3.8.3 Bokeh 交互 K 线图 [visualization.py](file:///workspace/instock/core/kline/visualization.py#L29-L100)

```python
def get_plot_kline(code, stock, date, stock_name):
    # 1. 先对 stock 算指标 (idr.get_indicators threshold=360)
    # 2. 再算形态 (kpr.get_pattern_recognitions threshold=120)
    # 3. 组装 Bokeh figure (宽度 1000 + 160 CYQ 副图)
    #   ├─ segment + vbar 主K线 (因子映射 c_cmap 红涨绿跌)
    #   ├─ MA10/20/50/200 line (Spectral11 配色, 图例可点击隐藏)
    #   ├─ HoverTool 悬停 (日期/开高低收/涨跌/金额/换手)
    #   ├─ CrosshairTool (十字虚线瞄准)
    #   ├─ 工具栏: 平移/框选/缩放/撤销/保存PNG(带文件名 InStock_code_date)
    #   └─ CYQ 筹码分布: varea 蓝/红 + 平均成本虚线
    # 4. components(p, ...) → (script, div) 供 Tornado 模板嵌入
```

---

## 四、设计模式深度解析

### 4.1 元类实现线程安全单例 [singleton_type.py](file:///workspace/instock/lib/singleton_type.py#L12-L20)

```python
class singleton_type(type):  # 继承 type = 元类
    single_lock = RLock()    # 可重入锁防止 __call__ 内部嵌套死锁

    def __call__(cls, *args, **kwargs):   # 当 SomeClass(...) 创建实例时触发
        with singleton_type.single_lock:  # 加锁，避免并发重复实例化
            if not hasattr(cls, "_instance"):
                cls._instance = super().__call__(*args, **kwargs)
        return cls._instance
```

**使用方**：`class stock_data(metaclass=singleton_type):` —— 同一 Python 进程、同一交易日的批处理 Job 中，历史K线数据只拉一次、全模块共享。

### 4.2 元数据驱动（Dictionary-Driven）

InStock 采用**"字典定义业务"**模式，避免代码重复：

| 元数据字典 | 位置 | 效果 |
|-----------|------|------|
| `TABLE_*` + `CN_*` | [tablestructure.py](file:///workspace/instock/core/tablestructure.py) | 新表 = 加字典 → DB/Job/Web 全链路自动支持 |
| `TABLE_CN_STOCK_STRATEGIES` | 同上 L391-415 | 新策略 = 加文件 + 注册 1 行 → 自动跑 Job、自动建表、自动入菜单 |
| `STOCK_KLINE_PATTERN_DATA` | 同上 L417-533 | 新形态 = 加 1 行 `func: tl.CDLXXX` → 自动计算 + Web显示 |
| `stock_web_module_data` 列表 | [singleton_stock_web_module_data.py](file:///workspace/instock/core/singleton_stock_web_module_data.py#L12-L241) | 新数据模块 Web 入口无需改 HTML/Handler |

### 4.3 事件驱动架构（Event-Driven）[event_engine.py](file:///workspace/instock/trade/robot/engine/event_engine.py#L13-L84)

```
生产者 (ClockEngine)                      消费者 (策略们)
   │ tock()                                  │
   ├─ handler.is_active() 命中               │
   └─ EventEngine.put( Event(Clock, data) )  │
          │                                  │
          ▼                                  │
     Queue (线程安全)                         │
          │                                  │
          ▼ (EventEngine 后台线程 __run)     │
     每个事件起独立 Thread 处理 ──────────► 所有 register 过的 handler(event)
                                           strategy.clock(event)
```

**优点**：策略和时钟完全解耦；加策略只需 `register`，不改 ClockEngine 代码。

### 4.4 策略模板方法（Template Method）[strategy_template.py](file:///workspace/instock/trade/robot/infrastructure/strategy_template.py#L9-L42)

父类定义骨架（`init → 注册 → clock 分发 → strategy → shutdown`），子类填钩子。实现了交易引擎主循环的稳定不变与策略细节的灵活多变。

### 4.5 三层并发模型

```
execute_daily_job (main 进程)
│
├─ concurrent.futures.ThreadPoolExecutor() [L1: 作业级并发]
│   ├─ hdtj.main()   其他基础数据
│   ├─ gdj.main()    指标计算
│   ├─ kdj.main()    K线形态
│   └─ sdj.main()    策略 ( 10 个策略再并发 )
│       └─ ThreadPoolExecutor() [L2: 策略级并发 × 10]
│           └─ strategy_data_daily_job.run_check(workers=40)
│               └─ ThreadPoolExecutor(40) [L3: 股票级并发]
│                   └─ 5000+ 股票并行调用策略 check 函数
```

**性能结果**（README 宣称）：全量 1 日数据 ≈ **4 分钟 / 普通笔记本**。

---

## 五、端到端数据流全景

```
                ┌─────────────────────────────────────────────┐
                │            东方财富 / 新浪 (外部数据源)         │
                └────────────┬────────────────────────────────┘
                             │ requests (Cookie + 代理池)
                             ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│ instock/core/crawling/*  13个爬虫模块                                                │
│   stock_hist_em (分页+随机延迟1~1.5s) / fund_etf_em / stock_lhb_em / ...         │
└──────────────────────────────┬────────────────────────────────────────────────────┘
                               │ stockfetch.py (统一封装: 列名映射 + ST/停牌过滤)
                               ▼
               ┌─────────────────────────────────────┐
               │  singleton_stock                     │
               │  stock_data(日行情) 单例              │
               │  stock_hist_data(历史K线) + gzip缓存 │
               └──────────────┬──────────────────────┘
                              │
        ┌─────────────────────┼──────────────────────────────────────────────┐
        ▼                     ▼                                             ▼
   basic_data_*_job    indicators_data_daily_job  +  klinepattern_*  +  strategy_data_*
   (直接写表)           (32指标计算 workers=40)      (61形态)         (10策略 并发10×40)
        │                     │                         │                    │
        ▼                     ▼                         ▼                    ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                                        MySQL / MariaDB (instockdb)                    │
│  spot / etf / fund_flow(×3) / bonus / lhb(×2) / blocktrade / chip_race(×2) /         │
│  limitup_reason / selection / indicators / indicators_buy/sell / pattern /           │
│  strategy_enter / strategy_keep_increasing / ...(10张) / attention                   │
└──────────────────────────────────────────────────┬──────────────────────────────────┘
                                                   │
                          ┌────────────────────────┴────────────────────┐
                          │                                             │
                          ▼                                             ▼
              backtest_data_daily_job                            Tornado Web :9988
              (回填 10 策略表 + 买卖信号表的                              ├─ /instock/data 列表页 (SpreadJS)
               1~100日收益率)                                           ├─ /instock/api_data JSON
                                                                         ├─ /instock/data/indicators (Bokeh K线)
                          │                                              └─ 关注管理 (POST)
                          ▼
              MySQL (UPDATE 回写 rate_1..rate_100)
                                                   ▲
                                                   │
                              ┌────────────────────┴───────────────────────┐
                              │                                            │
                              ▼                                            ▼
                   trade/robot (Windows Only)                      Supervisor + Cron
                   ┌─ MainEngine (easytrader 同花顺 GUI)              进程守护：
                   ├─ 10:00 auto_ipo (打新)                             run_job: 每日 17:30 全量
                   └─ 策略热重载 / 时钟事件                               run_web: 常驻 autorestart
                                                                          run_cron: 每小时基础数据补全
```

---

## 六、数据库设计概要

### 6.1 连接模式三选一 [database.py](file:///workspace/instock/lib/database.py#L38-L65)

```python
MYSQL_CONN_URL       # SQLAlchemy:   create_engine(...) → to_sql() 批量写 (pandas)
MYSQL_CONN_DBAPI     # PyMySQL 原生:  pymysql.connect(**) → cursor.execute() → DDL/DML
MYSQL_CONN_TORNDB    # torndb:       Connection → query() GET / execute() POST (Web 层)
```

**配置注入链**（[database.py#L14-L36](file:///workspace/instock/lib/database.py#L14-L36)）：
```
硬编码默认 (localhost:3306 root/root instockdb utf8mb4)
   → 环境变量覆盖 (docker -e db_host / db_user / db_password / db_port / db_database)
```

### 6.2 自动建表机制（首次 `to_sql` + 后续 ALTER）

[insert_db_from_df()](file:///workspace/instock/lib/database.py#L69-L113) 的关键逻辑：
```
1. data.to_sql(name='xxx', if_exists='append', dtype={...})
   → 如果表不存在: SQLAlchemy 自动 CREATE TABLE
2. sqlalchemy.inspect(engine).get_pk_constraint('xxx')
   → 若主键为空: 自动 ALTER TABLE xxx ADD PRIMARY KEY (`date`,`code`)
3. 如有二级索引配置: ALTER TABLE xxx ADD INDEX INxxx(col)
```

### 6.3 主键约定：`(date, code)` 联合主键

几乎所有业务表（除 attention 只有 code）都用 **日期 + 股票代码** 作为联合主键，支持每日「DELETE 同日旧 + INSERT 新」幂等重跑。

⚠️ **已知缺陷**（参见前一章节）：DELETE + INSERT 是两个独立 autocommit SQL，中间崩溃会导致当日数据永久性丢失。实盘需改为 `INSERT ... ON DUPLICATE KEY UPDATE`。

### 6.4 主要表一览（共约 27 张）

| 表名前缀 | 数量 | 样例 | 备注 |
|---------|------|------|------|
| `cn_stock_spot` | 1 | - | 每日全市场行情 |
| `cn_etf_spot` | 1 | - | ETF 行情 |
| `cn_stock_fund_flow*` | 3 | `_industry`, `_concept` | 个股 / 行业 / 概念资金流 |
| `cn_stock_lhb` / `_top` | 2 | - | 东方财富 + 新浪龙虎榜 |
| `cn_stock_blocktrade` | 1 | - | 大宗交易 |
| `cn_stock_bonus` | 1 | - | 分红配送 |
| `cn_stock_chip_race_*` | 2 | `_open`, `_end` | 早尾盘抢筹 |
| `cn_stock_limitup_reason` | 1 | - | 涨停原因 |
| `cn_stock_selection` | 1 | - | 综合选股 |
| `cn_stock_indicators*` | 3 | `_buy`, `_sell` | 全部指标 + 买卖信号筛选 |
| `cn_stock_pattern` | 1 | - | K线形态 (61列) |
| `cn_stock_strategy_*` | 10 | `_enter`, `_parking_apron`, ... | 每个策略一张结果表 (含 rate_1..100) |
| `cn_stock_spot_buy` | 1 | - | 基本面选股 (PE/PB/ROE) |
| `cn_stock_attention` | 1 | - | Web 关注股票 (code 唯一) |

---

## 七、批处理调度流程详解

### 7.1 全量 7 步流水线 [execute_daily_job.py](file:///workspace/instock/job/execute_daily_job.py#L35-L61)

```python
def main():
    bj.main()                         # Step 0: init_job (建库不存在则建)
    hdj.main()                        # Step 1.1: 股票/ETF 实时行情
    sddj.main()                       # Step 1.2: 综合选股
    
    with ThreadPoolExecutor() as ex:  # Step 2-5 并发
        ex.submit(hdtj.main)          # 2.1: 其他基础数据(7类)
        # ex.submit(gdj.main)         # 2.2: 指标计算 (默认注释,手动开)
        # ex.submit(kdj.main)         # 4  : K线形态 (默认注释)
        # ex.submit(sdj.main)         # 5  : 策略选股 (默认注释)
    
    # bdj.main()                      # Step 6: 回测回填 (默认注释)
    
    acdj.main()                       # Step 7: 收盘后 大宗交易 (17:00 后才有)
```

⚠️ **注意**：指标/形态/策略/回测 **4 步默认被注释掉**（可能是作者为了缩短首次运行时间或生产环境按天拆开跑）。Docker 版本会通过 cron 安排更细粒度的时序。

### 7.2 Job 参数模板 [run_template.py](file:///workspace/instock/lib/run_template.py#L17-L58)

每个独立 job（如 `strategy_data_daily_job.py`）的 `main()` 都调用 `runt.run_with_args(prepare)`，实现 **4 种运行模式**：

```bash
# 模式 1: 无参 → 当前最新交易日 (自动分辨 T vs T-1: 函数名 save_nph* → T, save_after_close* → T-1)
python strategy_data_daily_job.py

# 模式 2: 枚举日 (逗号分隔)
python strategy_data_daily_job.py 2024-01-02,2024-03-01,2024-05-15

# 模式 3: 区间日 [start, end]
python strategy_data_daily_job.py 2024-01-01 2024-03-31
# → 区间内逐交易日并发 ThreadPoolExecutor + sleep(2) 防爬封
```

### 7.3 交易时段定义 [trade_time.py](file:///workspace/instock/lib/trade_time.py#L53-L65)

```python
OPEN_TIME   = ((9:15, 11:30), (13:00, 15:00))   # 含集合竞价
PAUSE_TIME  = ((11:30, 12:59:30),)              # 午间休市前
CONTINUE_TIME = ...                             # 午间恢复
CLOSE_TIME  = ((15:0, 15:1),)                   # 收盘集合竞价收尾

is_tradetime(now) → bool
is_trade_date(date) → bool (查 singleton_trade_date 从新浪拉的交易日历集合)
get_{next, previous}_trade_date(date, [count=N]) → 逐日前/后移 + 匹配交易日历
```

---

## 八、扩展开发指南（Cookbook）

### 8.1 新增第 11 个选股策略（例：「地量地价」）

**3 步走，无需改调度 / Web / Job 代码**：

```
Step 1: 新建策略文件
  $ touch instock/core/strategy/climax_volume.py

  def check_low_volume(code_name, data, date=None, threshold=60):
      if date is None: end_date = code_name[0]
      else: end_date = date.strftime("%Y-%m-%d")
      data = data.loc[data['date'] <= end_date]
      if len(data) < threshold: return False
      last = data.iloc[-1]
      vol_ma60 = tl.MA(data['volume'].values, 60)[-1]
      return (last['volume'] < vol_ma60 * 0.3) and (last['close'] < tl.MA(data['close'].values, 120)[-1])

Step 2: 在 tablestructure.py 注册 (TABLE_CN_STOCK_STRATEGIES 末尾追加)
  {'name': 'cn_stock_strategy_climax_volume',
   'cn': '地量地价',
   'size': 70,
   'func': climax_volume.check_low_volume,
   'columns': _tmp_columns},

Step 3: 运行验证
  $ cd instock/job
  $ python strategy_data_daily_job.py            # 自动并发执行新策略
  $ # Web 端立刻可见：左侧菜单「股票策略数据」自动多出「地量地价」菜单项 (for table in ... 循环注册)
```

### 8.2 新增一个数据表（例：高管增减持 `cn_stock_insider`）

```
Step 1: 写爬虫
  $ touch instock/core/crawling/stock_insider_em.py
  def stock_insider_em(): → 返回 DataFrame

Step 2: stockfetch.py 新增封装函数
  def fetch_stock_insider(date):
      data = sie.stock_insider_em()
      data.columns = tbs.TABLE_CN_STOCK_INSIDER['columns'].keys()
      return ...

Step 3: tablestructure.py 定义表结构
  TABLE_CN_STOCK_INSIDER = {
      'name': 'cn_stock_insider', 'cn': '高管增减持',
      'columns': {'date': DATE, 'code': VARCHAR(6), 'name': VARCHAR(20),
                  'change_amount': BIGINT, 'change_pct': FLOAT, ...}
  }

Step 4: basic_data_other_daily_job.py 参照 save_nph_xxx 模板加 prepare() + main()

Step 5: singleton_stock_web_module_data.py 的 data_list 追加 1 个 web_module_data()
  → Web 菜单立刻生效
```

### 8.3 新增一个交易策略（非打新）

```
Step 1: 复制 strategies/stratey1.py → strategies/my_strategy.py

Step 2: 实现 Strategy 类
  class Strategy(StrategyTemplate):
      name = "dual_thrust"    # 唯一标识
      def init(self):
          # 注册每分钟心跳
          self.clock_engine.register_interval(1, trading=True)
      def clock(self, event):
          if event.data.clock_event == 1:  # 1 分钟事件
              self.strategy()
      def strategy(self):
          # ⚠️ 必须先查风控再下单
          balance = self.user.balance[0]  # 获取资金
          positions = self.user.position   # 持仓
          if balance['可用资金'] < 10000: return
          # 调用 easytrader: self.user.buy(code, price, amount)
          self.log.info(f"双推力策略下单, 可用资金={balance['可用资金']}")

Step 3: 启动时会被自动扫描 (main_engine.load_strategy() 遍历 strategies/ 目录下所有 .py)
  若 watch 模式: 修改后无需重启, 自动热加载
```

### 8.4 接新数据源（替换东方财富 → Wind 万得 API）

1. 保留 `tablestructure.*` 的列名约定和下游所有 job
2. 重写 `instock/core/crawling/*.py` 中各函数（或新增 `_wind.py` 模块），保证 **返回 DataFrame 列顺序和类型一致**
3. 替换 [stockfetch.py](file:///workspace/instock/core/stockfetch.py) 中各 `fetch_*()` 函数内部调用即可
4. Web/策略/回测层完全无感

---

## 九、关键配置项速查表

| 配置项 | 文件 / 环境变量 | 默认值 | 说明 |
|-------|----------------|--------|------|
| 数据库主机 | `database.py#L14` 或 `db_host` env | `localhost` | Docker 建议设为 `InStockDbService` (同 compose) |
| 数据库账号密码 | `database.py#L15-16` 或 `db_user`/`db_password` env | `root/root` | ⚠️ 生产必须改 |
| DB 字符集 | `db_charset` | `utf8mb4` | 固定，不要改 |
| HTTP 代理池 | `instock/config/proxy.txt` | (空) | 每行 `ip:port` 或 `user:pw@ip:port`；非空则每次请求随机选 1 |
| 东方财富 Cookie | `EAST_MONEY_COOKIE` env **优先** | 内置默认 | 过期则爬虫返回空 / 403；建议每周重取 |
| 东方财富 Cookie 文件 | `config/eastmoney_cookie.txt` | - | 环境变量未设置时回退 |
| 券商选择 | `trade/trade_service.py#L20` | `broker = 'gf_client'` | 广发专用；可选 ht_client/ths/universal_client/xq |
| 券商账户 JSON | `config/trade_client.json` | 假号 888888 | user / password / exe_path（⚠️ 明文） |
| Web 监听端口 | `web_service.py#L76` | `9988` | Docker `-p 9988:9988` 映射 |
| Job 并发数 | 各 job `workers=` 参数 | 指标/形态/策略=40；单股K线抓取=16 | 调大需观察 MySQL max_connections + 代理池 |
| 历史 K 线缓存时长 | 隐含（按月分目录） | 长期 | 每月/手动清理 `instock/cache/hist/` |
| CYQ 计算周期 | `visualization.py#L43` `cyq_days=210` | 210 日 | 约 1 年交易日 |
| 打新触发时间 | `strategies/stagging.py#L25` | `10:00:00` | 可改为 9:30 后任一交易日时点 |
| 策略热重载 | `trade_service.py#L23` `is_watch_strategy=True` | 开启 | ⚠️ 生产建议 False |
| Supervisor Web UI | `supervisord.conf#L5` | `*:9001` 无认证 | 生产必须加 `username/password` 注释 |

---

## 十、已知架构限制与扩展提示

> 这是 Code Wiki 的「警示章节」，用于指导后续升级方向。

### 10.1 数据接入层
| 限制 | 严重度 | 建议扩展 |
|------|-------|---------|
| 仅爬虫：无 Level1/Level2 推送；分钟级行情延迟 15s~5min | 🔴 高 | 接入 WindPy / Tushare Pro / 同花顺 iFinD / CTP (期货) |
| 代理健康检查被注释（singleton_proxy.py#L38-63） | 🟡 中 | 取消注释，加定时 validate + 剔除失效代理 |
| Cookie 失效无自动识别 & 告警 | 🟡 中 | 加 `assert len(data) > 4500` 行数校验，否则发钉钉 + 退出 |
| 先 DELETE 后 INSERT 非原子（database.py 所有 Job） | 🔴 高 | 统一替换为 `INSERT ... ON DUPLICATE KEY UPDATE` |
| autocommit=True，无事务保护（database.py#L43） | 🟠 中高 | 批量写入用事务包裹 |

### 10.2 策略回测层
| 限制 | 严重度 | 建议扩展 |
|------|-------|---------|
| 偷价：买入价用信号日收盘价（实际 T+1 才能买） | 🔴 高 | rate_stats.py 以 date+1 开盘价 作为基准 |
| 未扣手续费 / 印花税 / 滑点 / 冲击成本 | 🔴 高 | 回测公式加固定 0.2% 或 按成交额函数模型 |
| 无涨跌停 / 停牌 / ST / T+1 成交约束 | 🔴 高 | 回测层加撮合前的可交易性检查 |
| 单因子策略、无组合权重优化 | 🟡 中 | 多因子打分 → 均值方差/风险平价 分配仓位 |
| 参数过拟合未检测 | 🟠 中高 | Walk Forward Analysis + 参数敏感性热力图 |

### 10.3 交易执行层
| 限制 | 严重度 | 建议扩展 |
|------|-------|---------|
| easytrader 为 Win32 GUI 自动化（不稳定 + Linux Docker 不可用） | 🔴 高 | 接券商 API (FIX / UFX / XTP) 或 迅投QMT / 恒生PTrade |
| **无任何风控**（止损/止盈/仓位/熔断/集中度） | 🔴 高 | 独立 RiskEngine，下单必经 `RiskEngine.before_submit()` |
| 无 OMS 订单状态机 / 成交回报持久化 | 🔴 高 | 建 `orders` 表 (NEW→PARTIAL→FILLED/CANCELLED/REJECTED) + 轮询 user.today_entrusts |
| 无 Paper Trading 仿真撮合 | 🔴 高 | 实现 `PaperBroker` 类，继承相同接口 |
| 策略间共享资金池，无资金分配 | 🟡 中 | Account 子账户 / 资金桶 隔离 |
| 交易密码明文 JSON（trade_client.json） | 🟠 中高 | 用 `crypto_aes.py` 加密存储 + 启动时口令解密 |
| `except: pass` 吞异常（strategy_wrapper.py#L37） | 🔴 高 | 删除裸 except，改结构化日志 + 告警推送 |

### 10.4 Web / 运维层
| 限制 | 严重度 | 建议扩展 |
|------|-------|---------|
| Web 零鉴权（任何人知道 IP 即可访问全量数据） | 🔴 高 | 加登录页（Tornado Cookie Session + 账号表） |
| `xsrf_cookies=False` + `debug=True`（web_service.py） | 🟠 中高 | 生产反置 |
| 无业务监控（数据缺失/策略异常/收益率突变） | 🔴 高 | 加 Prometheus 指标 + Grafana 面板 + 告警规则 |
| 无存活探针（Supervisor 仅能检测退出 + 重启，测不出假死） | 🟡 中 | 写 /health 端点 + cron curl 检测 |
| MySQL 单实例无 HA | 🟡 中 | 做主从 + 每日 xtrabackup 冷备 |
| SpreadJS 为评估版（商业授权限制） | 🟠 中高 | 正式商用需采购 GrapeCity 授权或替换为 AGGrid / Handsontable |

---

## 十一、关键代码跳转速查（Cheatsheet）

| 你要找什么 | 直接跳 |
|-----------|-------|
| 32 项技术指标公式 | [calculate_indicator.py](file:///workspace/instock/core/indicator/calculate_indicator.py) |
| 61 种 K 线形态注册表 | [tablestructure.py#L417-L533](file:///workspace/instock/core/tablestructure.py#L417-L533) |
| 10 种策略选股条件代码 | [instock/core/strategy/](file:///workspace/instock/core/strategy/) 每文件一个 check |
| 筹码分布 CYQ 算法 | [cyq.py#L13-L80](file:///workspace/instock/core/kline/cyq.py#L13-L80) |
| 1~100 日回测收益率计算 | [rate_stats.py#L12-L50](file:///workspace/instock/core/backtest/rate_stats.py#L12-L50) |
| 7 步批处理调度入口 | [execute_daily_job.py#L35-L61](file:///workspace/instock/job/execute_daily_job.py#L35-L61) |
| 爬虫分页抓取东方财富全 A | [stock_hist_em.py#L21-L80](file:///workspace/instock/core/crawling/stock_hist_em.py#L21-L80) |
| K 线图 Bokeh 组件装配 | [visualization.py#L29-L100](file:///workspace/instock/core/kline/visualization.py#L29-L100) |
| Tornado Web 路由表 | [web_service.py#L35-L57](file:///workspace/instock/web/web_service.py#L35-L57) |
| Web 通用数据 AJAX 查询 | [dataTableHandler.py#L47-L71](file:///workspace/instock/web/dataTableHandler.py#L47-L71) |
| 交易主引擎（券商连接+策略加载） | [main_engine.py#L22-L133](file:///workspace/instock/trade/robot/engine/main_engine.py#L22-L133) |
| 时钟事件驱动（10:00 打新） | [clock_engine.py#L99-L230](file:///workspace/instock/trade/robot/engine/clock_engine.py#L99-L230) |
| 事件发布订阅 | [event_engine.py#L19-L84](file:///workspace/instock/trade/robot/engine/event_engine.py#L19-L84) |
| 打新策略 | [stagging.py#L14-L56](file:///workspace/instock/trade/strategies/stagging.py#L14-L56) |
| 线程安全单例元类 | [singleton_type.py#L12-L20](file:///workspace/instock/lib/singleton_type.py#L12-L20) |
| 数据库 INSERT+ 主键管理 | [database.py#L69-L113](file:///workspace/instock/lib/database.py#L69-L113) |
| A 股交易时段/日历判断 | [trade_time.py#L11-L80](file:///workspace/instock/lib/trade_time.py#L11-L80) |
| Job 批量日期参数解析 | [run_template.py#L17-L58](file:///workspace/instock/lib/run_template.py#L17-L58) |
| 所有表结构元数据（字典总入口） | [tablestructure.py](file:///workspace/instock/core/tablestructure.py) |
| Docker 三进程守护配置 | [supervisord.conf#L25-L40](file:///workspace/supervisor/supervisord.conf#L25-L40) |

---

> **InStock Code Wiki v1.0** · 基于当前代码库快照生成。若后续修改核心结构，建议同步维护本 Wiki 对应章节。开发者：从「八、扩展开发指南」开始阅读可最快上手二次开发。
