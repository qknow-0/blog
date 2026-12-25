# 源码阅读

开源项目的源码分析和阅读笔记。

> 📋 [源码阅读规范](README.md) — clone 源码、Git 排除、备份排除的标准化流程

## 文章列表

### AlphaGPT

- [（一）架构全景：自动写因子的系统，怎么切成研究端和实盘端](alpha_gpt_notes/01-architecture.md) — 2026-12-25
- [（二）数据管线：从热门榜到 OHLCV 面板的过滤、并发与三个暗坑](alpha_gpt_notes/02-data-pipeline.md) — 2026-12-25
- [（三）公式与虚拟机：18 个 token 的词表和栈式虚拟机](alpha_gpt_notes/03-formula-vocab-and-vm.md) — 2026-12-25
- [（四）因子工程：六个因子、一个面板张量与看不见的归一化](alpha_gpt_notes/04-factors.md) — 2026-12-25
- [（五）模型结构：9 万参数的小 Transformer、循环层与 LoRD](alpha_gpt_notes/05-model.md) — 2026-12-25
- [（六）训练与奖励：REINFORCE 与 MemeBacktest 奖励函数](alpha_gpt_notes/06-training-and-backtest.md) — 2026-12-25
- [（七）实盘循环：扫描、持仓状态机与风控的边界](alpha_gpt_notes/07-strategy-runner.md) — 2026-12-25
- [（八）执行与安全：Jupiter、签名确认与安全审计](alpha_gpt_notes/08-execution-and-security.md) — 2026-12-25
- [（九）研究脚本：times.py 语法掩码与 LoRD 格罗金实验](alpha_gpt_notes/09-research-scripts.md) — 2026-12-25
- [（十）模式与体检：代码模式、测试缺口与上线检查清单](alpha_gpt_notes/10-code-patterns-and-review.md) — 2026-12-25

### AKShare

- [（一）架构全景：952 个数据接口，怎么组织成一个库](akshare_notes/01-architecture.md) — 2026-12-07
- [（二）接口检索层：952 个接口的"搜索引擎"](akshare_notes/02-registry-search.md) — 2026-12-07
- [（三）统一 HTTP 层：一次请求要过几道关](akshare_notes/03-http-layer.md) — 2026-12-07
- [（四）同一件事三种写法：A 股日线的东方财富 / 新浪 / 腾讯](akshare_notes/04-three-implementations.md) — 2026-12-07
- [（五）分页与批量抓取：翻页这件小事](akshare_notes/05-pagination.md) — 2026-12-07
- [（六）JS 解密与宽松解析：上游不给你 JSON](akshare_notes/06-js-and-jsonish.md) — 2026-12-07
- [（七）DataFrame 作为唯一出口](akshare_notes/07-dataframe-contract.md) — 2026-12-07
- [（八）错误信息也是 API](akshare_notes/08-errors-and-validation.md) — 2026-12-07
- [（九）用测试守住 952 个契约](akshare_notes/09-tests-and-quality-gates.md) — 2026-12-07
- [（十）10 个可以直接带走的代码模式](akshare_notes/10-code-patterns.md) — 2026-12-07
- [（十一）期货与期权的数据从哪里来，怎么用——以沪金 au 为例](akshare_notes/11-futures-options-au.md) — 2026-12-07

### Medusa

- [（一）一个电商平台怎么拆成 34 个模块](medusa_notes/01-architecture.md) — 2026-11-20
- [（二）一个类怎么长出整套 CRUD](medusa_notes/02-module-system.md) — 2026-11-20
- [（三）从 model.define 到 PostgreSQL 表](medusa_notes/03-data-layer.md) — 2026-11-20
- [（四）一条查询如何跨十个模块](medusa_notes/04-query-graph.md) — 2026-11-20
- [（五）没有外键，模块之间怎么建立关系](medusa_notes/05-module-links.md) — 2026-11-20
- [（六）构造函数只跑一次，执行一万次](medusa_notes/06-workflow-dsl.md) — 2026-11-20
- [（七）补偿事务与可恢复的执行状态机](medusa_notes/07-workflow-engine.md) — 2026-11-20
- [（八）文件即路由，查询配置即安全边界](medusa_notes/08-http-layer.md) — 2026-11-20
- [（九）订单为什么不能直接改](medusa_notes/09-order-domain.md) — 2026-11-20
- [（十）事件、订阅与夜班工人](medusa_notes/10-events-and-jobs.md) — 2026-11-20

### Cindy

- [（一）一个 Agent 客户端如何把自己拆成连接层](cindy_notes/01-architecture.md) — 2026-11-02
- [（二）Maker、Session、BaseAgent 的三层骨架](cindy_notes/02-maker-core.md) — 2026-11-02
- [（三）三种引擎，一条事件流](cindy_notes/03-agent-adapters.md) — 2026-11-02
- [（四）看门狗、循环守卫与中断续跑](cindy_notes/04-session-reliability.md) — 2026-11-02
- [（五）device-link，手机如何控制电脑](cindy_notes/05-device-link.md) — 2026-11-02
- [（六）权限档位与自动审核](cindy_notes/06-permissions.md) — 2026-11-02
- [（七）插件沙箱、Skill 与 Ghost 渐进发现](cindy_notes/07-plugins-skills.md) — 2026-11-02
- [（八）Electron 进程边界与布局树](cindy_notes/08-electron-security.md) — 2026-11-02
- [（九）Prompt 全集（中英双语）](cindy_notes/09-prompts.md) — 2026-11-02
- [（十）文档即约束，测试即门禁](cindy_notes/10-governance.md) — 2026-11-02

### TrendRadar

- [（一）项目概览与架构全景](trend_radar/01-architecture.md) — 2026-06-11
- [（二）配置系统与调度引擎](trend_radar/02-config-and-scheduler.md) — 2026-06-11
- [（三）数据采集与存储层](trend_radar/03-crawler-and-storage.md) — 2026-06-11
- [（四）分析引擎：关键词匹配与 AI 过滤](trend_radar/04-analysis-engine.md) — 2026-06-11
- [（五）通知分发、报告生成与 MCP Server](trend_radar/05-notification-and-mcp.md) — 2026-06-11
- [（六）数据库设计：三套 Schema、按日分库与多态关联](trend_radar/06-database-design.md) — 2026-06-11

### QuantDinger

- [（一）项目概览与架构全景](quant_dinger/01-intro.md) — 2026-05-30
- [（二）数据库设计：从 Schema 看系统架构](quant_dinger/02-database.md) — 2026-05-30
- [（三）数据层：多市场数据源与缓存策略](quant_dinger/03-data-layer.md) — 2026-05-30
- [（四）策略引擎：双运行时、回测与实验优化](quant_dinger/04-strategy-engine.md) — 2026-05-30
- [（五）券商执行层：多交易所统一抽象与订单生命周期](quant_dinger/05-execution.md) — 2026-05-30
- [（六）AI 集成：Agent Gateway 与 MCP Server](quant_dinger/06-ai-agent.md) — 2026-05-30
- [（七）基础设施：Docker 部署、认证计费与安全设计](quant_dinger/07-infra.md) — 2026-05-30

### Kun

- [（一）架构总览：GUI+TUI 共享运行时](kun_notes/01-architecture.md) — 2026-07-21
- [（二）Agent Loop：model-round-engine](kun_notes/02-agent-loop.md) — 2026-07-21
- [（三）Graph 系统：reducer+scheduler+recovery](kun_notes/03-graph-system.md) — 2026-07-21
- [（四）委派系统：subagent-router](kun_notes/04-delegation.md) — 2026-07-21
- [（五）Memory & Context：token-economy](kun_notes/05-context-memory.md) — 2026-07-21
- [（六）Tool 系统：执行+修复+熔断](kun_notes/06-tool-system.md) — 2026-07-21
- [（七）Browser Use：68KB 管理器](kun_notes/07-browser-use.md) — 2026-07-21
- [（八）Extensions：类型安全 SDK](kun_notes/08-extensions.md) — 2026-07-21
- [（九）IM 桥接：飞书/微信/Telegram](kun_notes/09-im-bridges.md) — 2026-07-21
- [（十）全仓库优秀代码模式精选](kun_notes/10-code-patterns.md) — 2026-07-21

### Impeccable

- [（一）架构总览：让 AI 生成的前端设计不再"AI 味"](impeccable_notes/01-architecture.md) — 2026-07-21
- [（二）60 条规则，用代码检测"AI 味"设计](impeccable_notes/02-detect-engine.md) — 2026-07-21
- [（三）Prompt 全集（中英双语）](impeccable_notes/03-prompts.md) — 2026-07-21

### World Monitor

- [（一）架构总览：从 500+ 新闻源到实时全球情报面板](world_monitor/01-architecture.md) — 2026-07-21
- [（二）AI 合成管线：500 条新闻 → 5 条简报](world_monitor/02-ai-pipeline.md) — 2026-07-21
- [（三）API 层 + 桌面端 + Promise 队列 + URL 双向同步](world_monitor/03-api-and-desktop.md) — 2026-07-21

### AI Hedge Fund

- [（一）架构总览：19 个 AI 分析师协同决策](ai_hedge_fund/01-architecture.md) — 2026-07-20
- [（二）巴菲特 Agent 的 600 行分析逻辑](ai_hedge_fund/02-analyst-agents.md) — 2026-07-20
- [（三）综合决策 + 值得学的 6 个设计](ai_hedge_fund/03-portfolio-learnings.md) — 2026-07-20
- [📎 Prompt 全集（中英双语，17 个 Agent）](ai_hedge_fund/04-prompts.md) — 2026-07-20

### MetaGPT

- [（六）7 段值得复制的 Python 代码](meta_gpt/06-excellent-code.md) — 2026-07-17
- [（五）Prompt 系统：中英双语完整版](meta_gpt/05-prompt-system.md) — 2026-07-17
- [📎 完整 Prompt 大全（中英双语）](meta_gpt/05b-all-prompts.md) — 2026-07-17
- [（四）值得学的 8 个设计](meta_gpt/04-learnings.md) — 2026-07-17
- [（三）Environment 与消息系统：多 Agent 如何协作](meta_gpt/03-messaging.md) — 2026-07-17
- [（二）Role 系统：一个 Agent 的内部运作](meta_gpt/02-role-system.md) — 2026-07-17
- [（一）架构总览：Role、Action、Environment 三角](meta_gpt/01-architecture.md) — 2026-07-17

### nanobot

- [（一）架构总览：MessageBus + AgentLoop 状态机](nanobot_notes/01-architecture-overview.md) — 2026-06-16
- [（二）Provider 系统：一套接口支持十几个 LLM](nanobot_notes/02-provider-system.md) — 2026-06-16
- [（三）Tool 系统：插件化的工具注册与执行](nanobot_notes/03-tool-system.md) — 2026-06-16
- [（四）Session 与 Memory：Dream 记忆巩固](nanobot_notes/04-session-memory.md) — 2026-06-16
- [（五）Channel 系统：15+ 平台的统一抽象](nanobot_notes/05-channel-system.md) — 2026-06-16
- [（六）WebUI 与 Gateway：前后端通信的多路复用](nanobot_notes/06-webui-gateway.md) — 2026-06-16

### newsnow

- [（一）项目概览与架构全景](newsnow_notes/01-architecture.md) — 2026-06-11
- [（二）源配置系统：从 human-friendly 到 machine-friendly](newsnow_notes/02-source-config.md) — 2026-06-11
- [（三）抓取引擎：42 个源、三种策略、一套工具](newsnow_notes/03-scraping-engine.md) — 2026-06-11
- [（四）API 层、缓存策略与认证](newsnow_notes/04-api-and-cache.md) — 2026-06-11
- [（五）前端架构：状态管理、数据流与交互设计](newsnow_notes/05-frontend.md) — 2026-06-11

### Sequoia-X

- [（一）项目介绍与使用方式](sequoia_x/01-intro.md) — 2026-05-17
- [（二）数据引擎](sequoia_x/02-data-engine.md) — 2026-05-17
- [（三）策略体系](sequoia_x/03-strategies.md) — 2026-05-18
- [（四）飞书推送与基础设施](sequoia_x/04-notify-infra.md) — 2026-05-18
- [（五）测试体系](sequoia_x/05-testing.md) — 2026-05-18

### DBX

- [（一）架构总览——Tauri 单体仓库如何管理 50+ 数据库](dbx_notes/01-architecture.md) — 2026-07-03
- [（二）连接管理——50 种数据库，一套 API](dbx_notes/02-connection.md) — 2026-07-03
- [（三）AI Agent 系统——LLM 对话循环与工具调用](dbx_notes/03-agent-system.md) — 2026-07-03
- [（四）MCP Server 与 CLI——同一套代码，四个产物](dbx_notes/04-mcp-cli.md) — 2026-07-03
- [（五）Schema 管理与查询引擎——从表结构到 SQL 执行](dbx_notes/05-schema-query.md) — 2026-07-03
- [（六）数据传输引擎——导入导出与跨库迁移](dbx_notes/06-data-transfer.md) — 2026-07-03
- [（七）Prompt 系统——SQL 生成的完整指令链](dbx_notes/07-prompts.md) — 2026-07-03

### Horizon

- [（一）架构总览——多源采集 + AI 分析 + 多渠道分发](horizon_notes/01-architecture.md) — 2026-07-03
- [（二）多源采集系统——10 个 Scraper，一个接口](horizon_notes/02-scrapers.md) — 2026-07-03
- [（三）AI 分析层——多 Provider 抽象 + 内容分析 + 日报生成](horizon_notes/03-ai-layer.md) — 2026-07-03
- [（四）MCP Server 与存储层——让 AI Agent 查你的知识库](horizon_notes/04-mcp-storage.md) — 2026-07-03
- [（五）Prompt 系统——中英双语全集](horizon_notes/05-prompts.md) — 2026-07-03

### DeepSeek Harness

- [（一）架构全景——一切皆插件的 Agent 运行时](deepseek_harness_notes/01-architecture.md) — 2026-08-14
- [（二）Cordis 插件框架深度解析——Context 即服务仓库](deepseek_harness_notes/02-cordis-framework.md) — 2026-08-14
- [（三）Agent Loop 与 Turn 流程](deepseek_harness_notes/03-agent-loop.md) — 2026-08-14
- [（四）Session 系统——append-only 日志与 Event Sourcing](deepseek_harness_notes/04-session-system.md) — 2026-08-14
- [（五）工具系统——注册、执行、防护](deepseek_harness_notes/05-tool-system.md) — 2026-08-14
- [（六）Prompt 组装系统——四层优先级](deepseek_harness_notes/06-prompt-assembly.md) — 2026-08-14
- [（七）LLM 适配器层——多模型统一接口](deepseek_harness_notes/07-llm-adapter.md) — 2026-08-14
- [（八）Subagent 系统——任务委派与隔离](deepseek_harness_notes/08-subagent.md) — 2026-08-14
- [（九）关键代码模式精选](deepseek_harness_notes/09-code-patterns.md) — 2026-08-14
- [（十）Prompt 全集——翻译流水线的提示词工程](deepseek_harness_notes/10-prompts.md) — 2026-08-14

### ib_async

- [（一）架构全景——IBKR 异步客户端的门面设计](ib_async_notes/01-architecture.md) — 2026-08-20
- [（二）事件系统——eventkit 驱动的自动同步](ib_async_notes/02-event-system.md) — 2026-08-20
- [（三）Client 与 IBKR 二进制协议](ib_async_notes/03-client-protocol.md) — 2026-08-20
- [（四）合约与订单系统](ib_async_notes/04-contract-order.md) — 2026-08-20
- [（五）Ticker 与行情数据](ib_async_notes/05-ticker-market-data.md) — 2026-08-20
- [（六）异步模式——asyncio + eventkit](ib_async_notes/06-async-patterns.md) — 2026-08-20
- [（七）关键代码模式精选](ib_async_notes/07-code-patterns.md) — 2026-08-20

### REA

- [（一）架构全景——23 万行 TypeScript 如何维持一条依赖规则](rea_notes/01-architecture.md) — 2026-10-12
- [（二）domain 层怎么做到纯的——「纯」的边界划在哪](rea_notes/02-domain-layer.md) — 2026-10-12
- [（三）进程所有权——PID 会被复用，「这是我启动的进程」怎么证](rea_notes/03-process-ownership.md) — 2026-10-12
- [（四）错误代数——TypeScript 里写 Rust 的 Result](rea_notes/04-error-algebra.md) — 2026-10-12
- [（五）证据模型——「未知」为什么不是一个枚举值](rea_notes/05-evidence-model.md) — 2026-10-12
- [（六）组装根——23 个文件，542 行](rea_notes/06-composition-root.md) — 2026-10-12
- [（七）进程内桥接——把代码塞进别人的进程](rea_notes/07-in-process-bridges.md) — 2026-10-12
- [（八）Provider 适配——16 个引擎，两族契约](rea_notes/08-provider-adapters.md) — 2026-10-12
- [（九）测试策略——模拟的 provider 不构成真实 provider 行为的证据](rea_notes/09-testing-strategy.md) — 2026-10-12
- [（十）Prompt 全集——一个逆向工程 Agent 的全部指令文本](rea_notes/10-prompt-collection.md) — 2026-10-12
- [（十一）浏览器观测——为什么「拍到了」不够，还要说「拍全了没」](rea_notes/11-browser-observation.md) — 2026-10-12
- [（十二）契约层——目录顺序永远不能决定用哪个操作](rea_notes/12-contracts-catalog.md) — 2026-10-12
- [（十三）Windows 原生扩展——把「事后证明」换成「事前归属」](rea_notes/13-windows-native.md) — 2026-10-12
- [（十四）Agent 评估——逆向任务没有标准答案，那怎么评](rea_notes/14-agent-evaluation.md) — 2026-10-12
- [（十五）规格文档即约束——写在墙上的规矩和装成门禁的规矩](rea_notes/15-spec-as-constraint.md) — 2026-10-12

### AI Job Search

- [（一）架构全景——把 Claude Code 当应用框架](ai_job_search_notes/01-architecture.md) — 2026-10-19
- [（二）命令的设计学——12 个 slash command 如何覆盖一条求职链路](ai_job_search_notes/02-command-design.md) — 2026-10-19
- [（三）/apply 的 drafter-reviewer 流水线——为什么写 CV 要两个 Agent](ai_job_search_notes/03-drafter-reviewer.md) — 2026-10-19
- [（四）信任边界——招聘启事是不可信输入](ai_job_search_notes/04-trust-boundary.md) — 2026-10-19
- [（五）验证闭环——从 .tex 到 PDF 到 ATS 文本层](ai_job_search_notes/05-verification-loop.md) — 2026-10-19
- [（六）确定性与 LLM 的分工——把哪些活儿从模型手里拿走](ai_job_search_notes/06-determinism-vs-llm.md) — 2026-10-19
- [（七）门户搜索 Skill——6 个站点、一套契约、零依赖](ai_job_search_notes/07-portal-skills.md) — 2026-10-19
- [（八）供应链与仓库纪律——让陌生人 fork 后能安全运行](ai_job_search_notes/08-supply-chain.md) — 2026-10-19
- [（九）上游同步——「能干净地 cherry-pick」不等于「正确」](ai_job_search_notes/09-upstream-sync.md) — 2026-10-19
- [（十）Prompt 全集——一个求职 Agent 的全部核心指令（中英双语）](ai_job_search_notes/10-prompt-collection.md) — 2026-10-19
- [（十一）收尾——「Markdown 即应用」能复用到什么程度](ai_job_search_notes/11-closing.md) — 2026-10-19

### free-stockdb

- [（一）架构全景：一个本地数据引擎的边界](free_stockdb_notes/01-architecture.md) — 2026-10-22
- [（二）Key 就是 API：LevelDB 的 key 设计与查询 DSL](free_stockdb_notes/02-data-model.md) — 2026-10-22
- [（三）增量同步器：manifest + SHA-256 + 原子替换](free_stockdb_notes/03-updater.md) — 2026-10-22
- [（四）371 行 C++ 服务：能教什么，不能教什么](free_stockdb_notes/04-cpp-server.md) — 2026-10-22
- [（五）Python SDK：同步/异步、批量 pipeline 与结果整形](free_stockdb_notes/05-python-sdk.md) — 2026-10-22
- [（六）周 K、月 K 与分钟 K 的时间轴](free_stockdb_notes/06-period-aggregation.md) — 2026-10-22
- [（七）复权：全市场因子与二分查找](free_stockdb_notes/07-adjustment.md) — 2026-10-22
- [（八）指标层：薄适配器与编译核心](free_stockdb_notes/08-indicators.md) — 2026-10-22
- [（九）板块索引与私有存储](free_stockdb_notes/09-board-and-storage.md) — 2026-10-22
- [（十）自实现 MCP 与五种调用面](free_stockdb_notes/10-native-mcp.md) — 2026-10-22
