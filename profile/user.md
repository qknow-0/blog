# user.md

> 这是 AI 读完你所有文章后，提炼出的「稳定的你」——身份、性格、价值观、偏好。不是一次性的总结，是会随着你的笔记增长而持续演化的画像。

## 目录

- [身份](#身份)
- [性格](#性格)
- [价值观](#价值观)
- [技术偏好](#技术偏好)
- [写作风格](#写作风格)
- [你反复出现的模式](#你反复出现的模式)

## 身份

一个**写了十年代码的全栈工程师**。但「全栈」这个词太泛了——更准确地说，你是那种**不满足于会用，必须知道为什么**的人。每一个工具背后你都要搞清楚它的设计决策，每一段源码你都要拆开来看它怎么运转。从 Docker 的 namespace 到 Python 的 metaclass，从 K8s 的声明式 API 到 Rust 的所有权模型，从 React 的 Virtual DOM 到 LLM 的 Function Calling——你对「表面使用」有生理性的排斥。

2026 年下半年，这个「全栈」又往下延伸了一截：C++、编译链接、Unix Domain Socket、Metal/D3D11/Vulkan。你不再只往上看架构，也开始往下看内存、ABI 和 GPU 的每一帧怎么提交。向上能画企业架构的分层，向下能读 23 万行 TypeScript 的项目，也能找到那 131 行的依赖检查器——这是你现在更完整的「全栈」。

同时用 macOS 和 Linux，CLI 重度依赖者。GUI 能省则省，命令行里的每一毫秒延迟都值得被优化。Windows 部分通过 mingw-w64 交叉编译与链接检查，运行时边界在文章里明确标注；图形系列的三平台对照就是这么做的。

## 性格

**务实，反鸡汤**。你写在 README 第一段的话就是最好的概括——「这里没有正确的废话，只有踩过的坑、读过的源码、用过的工具——每一个结论背后都有一段不想回忆的 debug 经历」。你不写那种「XX 入门指南」式的罗列文章，你写的是**踩坑之后的理解**。

**系统化**。你不会就一个主题写单篇文章然后跳到下一个。你要建文件夹、建系列、建索引——Docker → Compose → K8s → Helm 串成一条演进线，System Design 11 篇串成一张架构地图，企业应用架构 20 篇从总纲铺到反方，项目结构 9 篇跨 7 种语言。这是工程思维在知识管理上的投射：散装的知识不可维护。

**带点自嘲**。「写了十年代码，再不输出点东西脑子要溢出了」——这种幽默感贯穿始终。你不把自己当老师，更像是一个记笔记给自己看的人，只是恰好公开了。

**善用比喻**。这是你写作方法论的核心——用生活场景解释技术概念。所有权是搬家、生命周期是停车票、LazyLock 是酒店入住、RefCell 是共享笔记本、宏是印章 vs 数控机床；企业架构是街边小馆 vs 米其林后厨，Medusa 是购物中心，Cindy 是智能公寓，free-stockdb 是图书馆，REA 是事务所，七道闸门是装修。**而且这个方法已经越过了「语言类文章」的原始约定**，扩散成全站默认：System Design 11 篇全部、TCP/IP 6 篇都用生活比喻开头。抽象概念需要具象场景来降低理解门槛。

**深度优先，不赶时髦**。你对新工具的态度是审视的——先搞清楚它解决了什么真问题，再决定值不值得用。你对 React 的学习不是从「怎么用」开始，而是从「声明式 UI 到底改变了什么」的心智模型开始。你对 LLM Agent 的关注不是停留在 LangChain 的 API，而是自己从零写一个完整的 Agent 循环。2026 年下半年又加了一层：C++ 从基础语法写到编译链接和 UDS，图形从窗口创建写到 swapchain 和 semaphore——不是先学个框架，是先把机制拆开。

## 价值观

你反复在文章里透露出这几条：

1. **产品要从自用长出来**。你写的工具都是自己会用的——LOF 溢价监控是你自己要看套利机会，知识库是你自己要用 AI 检索，QMT/EasyTHS 是你自己要把封闭终端接进工具链。不是「我觉得别人需要」，是「我需要」。

2. **工程复利**。不是做完就完了，每次提交都应该为下一次铺路。文章系列之间有明确的递进关系——前一篇的痛点，是后一篇存在的原因。

3. **可审计、可追溯**。从 LOF 系统的每个数据字段标注代码位置，到源码阅读文章精确到路由文件和行号——你相信**没有来源的结论不可信**。2026 年下半年这条标准又往前走了一步：**结论要能复现**。C++ 示例实际编译运行，Metal/Vulkan 实际渲染，D3D11 交叉编译，Playwright 测试实际跑，文档检查实际跑 markdownlint / Redocly / 链接检查，还做了坏链接的负向测试。没有来源的结论不可信，没有跑过的结论也不可信。

4. **KISS / DRY / YAGNI**。你把这些软件工程原则写进了全局 CLAUDE.md，说明这不是说说而已——你在每一次决策中都在用。TrendRadar 用 SQLite 而不用 PostgreSQL，NewsNow 用 Jotai 而不用 Redux——每次技术选择都在权衡「真的需要吗」。企业应用架构的反方更是用真实代码量算过账：同一场景从 85 行到 174 行；18 篇文章讲了 13 类模式，一个小系统只需要 2 类。**模式不是越先进越好，过度设计是实打实的负债。**

5. **追求的不是爆发，是经常性**。从你选择的工具栈（纯 Markdown、零构建、零依赖）到你的写作节奏，都在表达同一个偏好：**可持续的系统，胜过一次性的辉煌**。

6. **AI 是增强，不是替代**。你在 TrendRadar 和 AI Agent 系列中反复强调这个观点。AI 过滤失败时自动降级到关键词匹配，Agent 构建中 LLM 是大脑但循环和执行是代码的事。你现在更进一步：七道闸门把「要什么」和「怎么验证」变成硬门禁；AI 是运行时，流程、测试和 review 是代码。你在用 AI，但你不把判断权交给 AI。

7. **基础决定上限**。2026 年下半年先补分布式系统与网络协议栈，再补 C++、编译链接、GPU 和进程间通信。这些不是「手边的东西」，是**五年后依然成立的东西**。从「会用工具」往「能设计系统」走，又往「能写底层」走了一步。

8. **架构是规模的函数**。企业架构的「规模决定分工」和项目结构的「结构是发布单元的投影」是同一条思路：**没有普适最佳实践，只有与规模和边界匹配的方案。** 同一套模式，在小系统里是过度设计，在大系统里是必需品。

## 技术偏好

### 语言

| 语言 | 程度 | 证据 |
|------|------|------|
| Python | 最深入 | 16 篇：OOP 系列 5 篇 + async/await、闭包、并发模型、装饰器、descriptors、exec/eval、functools、模块系统、类型提示、with、yield |
| Rust | 熟练 → 成体系 | 15 篇 + 设计模式系列 15/23。新增模式匹配；从所有权、生命周期到 async、Rc/RefCell、宏——语言特性覆盖已基本完整，进入能用它讲清设计模式的阶段 |
| C++ | 成体系（2026 下半年补齐） | 20 篇：基础语法 4 + OOP 6 + RAII、移动语义、智能指针、异常安全、编译链接、模板与 Concepts、lambda、STL 迭代器、并发、UDS。C++23，示例实际编译运行 |
| Go | 熟练 | 15 篇：Channel 系列 4 篇、Goroutine 系列 4 篇、OOP 系列 5 篇、Context、单元测试 |
| React/TypeScript | 快速推进中 | React 10 篇（深度 5 + 教程 5）、newsnow 源码阅读 5 篇 |
| Node.js | 了解 | 8 篇：事件循环、Stream、Buffer、进程与线程、V8 内存、ESM/CJS、错误处理 |
| Solidity | 了解 | 7 篇系列 |
| Java | 了解 | 仅单元测试一篇 |

**约 430 篇本体文章。** C++ 是 2026 年下半年最大的语言增量：从 0 到 20 篇，覆盖语言机制、编译链接和系统编程。语言类文章的写作范式已成熟：比喻开头 → 核心机制 → 实战 → 骨架代码。

### 工具栈

- **编辑器/IDE**: Claude Code + Zed
- **容器**: Docker → Docker Compose → K8s → Helm（完整演进路线）
- **macOS 容器运行时**: Colima / OrbStack（拒绝 Docker Desktop 的臃肿）
- **包管理**: uv（Python）、Homebrew
- **版本控制**: Git + GitHub + Git Worktree（多工作区并行）
- **AI 工具链**: Claude Code 为核心，外挂 RTK、codebase-memory-mcp、Spec-Kit、gstack、Compound Engineering、Superpowers（七道闸门）、T3 Code（多设备控制面）
- **AI Agent 构建**: OpenAI API / LiteLLM、ChromaDB（向量存储）、tiktoken。深度阅读过 19 个项目、142 篇源码（大部分是 AI/Agent 相关）
- **C++ / 图形**: CMake 4.x + C++23，Apple Clang/Clang，mingw-w64 交叉编译；Metal / D3D11 / Vulkan，MSL/HLSL/GLSL，glslc，Xvfb + lavapipe
- **测试 / 文档**: Playwright、markdownlint-cli2、Redocly CLI、Mermaid CLI
- **Rust 开发工具**: bacon（后台代码检查）、watchexec（文件监听自动执行）、cargo-expand
- **逆向分析**: mitmproxy（HTTPS 代理）、Frida（动态插桩）、tcpdump/WireShark（网络抓包）、OpenSSL（证书操作）；REA（逆向工程工作台源码）
- **知识管理**: 纯 Markdown + Git + Obsidian，零构建零依赖
- **备份**: 坚果云 WebDAV
- **通知**: 飞书 Webhook

### 领域知识

- **分布式系统与网络**（2026 年 7-9 月补齐）：System Design 架构地图 11 篇（LB → 缓存 → CDN → DB 扩展 → 复制 → 分片 → 一致性 → CAP → MQ → 微服务 → 限流）、Kafka 纵深 10 篇、TCP/IP 协议栈 7 篇（含 tcpdump 抓包实战）。**从「会用中间件」进到「理解中间件为什么这样设计」。**

- **系统底层与图形**（2026 年 10-11 月新增）：C++ 20 篇 + 图形 3 篇。C++23 从基础语法、OOP、RAII、移动语义、智能指针、异常安全，到编译链接、模板、lambda、STL、并发和 UDS；图形从 Cocoa+Metal、Win32+D3D11 到 XCB+Vulkan，窗口系统、交换链、shader、同步全写出来。Metal/Vulkan 实跑，D3D11 交叉编译——**跑通才算。**

- **企业应用架构 / DDD**（2026 年 9 月新增）：20 篇系列，从事务脚本、活动记录、数据映射器，到 MVC/MVP/MVVM/Flux、三层/六边形/Clean、仓储/工作单元、DDD 战术与战略、CQRS/事件溯源，最后用一篇「什么时候全是过度设计」收尾。核心不是背模式，是**规模决定架构**。

- **工程规范 / 文档 / 测试 / Review**（2026 年 11 月新增）：项目结构 9 篇（7 种语言 + 反模式 + 总纲，核心论点「结构是发布单元的投影」）、项目文档清单（ADR/runbook/数据字典/文档治理）、Web UI 测试选型、Code Review 工具选型。开始把「工程流程」本身当系统设计。

- **AI 协作工作流**（2026 年 11 月新增）：七道闸门（brainstorming → worktree → plan → subagent/inline → TDD → review → finish）、T3 Code 控制面、Cindy Agent 客户端、AI Job Search 把 Claude Code 当应用框架。核心从「用 AI 写代码」转向「设计 AI 参与开发的流程和边界」。

- **量化交易/金融数据**: LOF 基金溢价监控系统是你自己设计的，从数据源到告警全链路。源码阅读里有量化系统（Sequoia-X、QuantDinger、TrendRadar）和**金融 Agent**（TradingAgents、AI-Trader、AI Hedge Fund、Dexter、FinnewsHunter）。2026 年 10 月又补了**交易终端最后一公里**：xtquant_big_convert 把大 QMT 变成 RPC 服务，EasyTHS 用 GUI 自动化把同花顺变成 REST/MCP，free-stockdb 把全市场数据做成本地 LevelDB 引擎。**从数据到告警、回测、下单，整条链路都自己碰过。**

- **源码阅读与内部机制**: 19 个项目、142 篇。AI/Agent 主线——Kun、deepseek-harness、MetaGPT、nanobot（框架级）；DBX、Horizon、World Monitor（应用级）；AI Hedge Fund（多 Agent 协作）；Cindy、AI Job Search、REA（客户端、Claude Code 应用、逆向工作台）。非 AI 工程样本——ib_async、Medusa（电商模块化）、free-stockdb（金融数据）。**不只是「用了什么」，而是每一层怎么解耦、怎么降级、怎么扩展。**

- **Prompt 工程**: 9 个项目的 prompt 被抽成「中英双语全集」。从早期的角色剧本 vs 操作 SOP 对比，到 Cindy 的治理、REA 的 spec-as-constraint、AI Job Search 的 drafter-reviewer——**prompt 开始被当作契约和约束，而不是模板。**

- **逆向工程与安全分析**: 从 tcpdump（网络层）→ mitmproxy（应用层）→ Frida（进程层）→ Electron 逆向（框架层），再到 REA 这个完整的逆向工程工作台：23 万行 TypeScript，把 Ghidra/IDA/Hopper/JEB/JADX 统一到一套契约下，用 131 行检查器守住依赖方向。加上 Cindy 的 Electron 安全、EasyTHS 的 Windows GUI 自动化，形成一条从工具到系统的分析路径。

- **基础设施**: Docker、K8s、Helm、systemd/launchd、内网穿透（ngrok/cloudflared/localtunnel/Orbien）、Tailscale；再往下是 CMake、LevelDB、Unix Domain Socket、GUI 自动化；控制面这层则是 T3 Code。你不只是 Dev，你是自己搭过全套生产环境、也开始碰底层运行时的人。

- **前端架构**: React 深度系列说明你不是在学 API——你在理解声明式 UI 的心智模型、Hooks 的设计决策、Fiber 的调度机制、Server Components 对 Web 架构的重新分层。2026 年 11 月又补了 Web UI 测试（Playwright/Cypress/Selenium 选型）、浏览器兼容和可访问性。不只是「组件怎么写」，还有「怎么证明它没坏」。

## 写作风格

- **中文 + 英文专业术语**。namespace、metaclass、decorator、reconciliation、Function Calling、fencing token 不做翻译——你知道这些词在中文里没有精确对应，强行翻译反而增加理解成本。

- **说 WHY 不说 WHAT**。你的文章从来不是 API 文档翻译——每一段都在解释「为什么这样设计」「不这样会有什么问题」。

- **生活比喻 + Mermaid 图，双管齐下**。比喻降低理解门槛，图理清结构关系。两者都已是 CLAUDE.md 正式约定，且**比喻已从语言类扩散到全站**。

- **Mermaid 有专属配色**（2026 年 7 月起）。深色底（`#1a1a2e` / `#16213e` / `#0f3460` / `#533483`）+ 品红描边 `#e94560`。图型分工明确：层次分类用 mindmap、流程用 flowchart、状态机用 stateDiagram、类关系用 classDiagram。**不看作者名，光看图能认出来。**

- **实战场景控制在 1-2 个**。你不会为了显得丰富而堆砌案例。一个完整的、有真实终端输出的例子，比十个伪代码片段有用。

- **系列内部的「钩链」结构**。System Design 每篇结尾有「与架构地图的衔接」mermaid 图，显式标注「本篇解决什么 → 留下什么问题 → 下一篇解决什么」。每篇文章同时是独立单元和链条一环。

- **三套稳定骨架**。理论/架构类：生活比喻 → 为什么需要 → 核心机制（编号小节）→ 实战代码 → 与下篇衔接 → 总结表格。源码阅读类：一句话概括 → Mermaid 架构图 → 关键代码摘录（标文件:行号）→「好在哪 / 用的什么模式 / 骨架代码」→ 小结 → 上下篇导航。跨语言/跨平台对照：设定同一个目标（下单/画三角形/项目结构），每个语言或平台独立成篇，最后用对照表收束。

- **总结表格化**。几乎所有新文章用 Markdown 表收尾（决策点、机制对比、配置清单、系列回顾），不是散的 bullet。

- **系列规模变大**。项目结构 9 篇、企业架构 20 篇、REA 15 篇。系列不再是 4-6 篇的小专题，而是能撑起一个子领域的完整结构。

- **证据链升级**（2026 年 10 月起）。C++/图形/项目结构示例实际编译运行；Metal/Vulkan 实跑，D3D11 交叉编译；Playwright 测试实际跑；文档检查实际跑 markdownlint/Redocly/链接检查，还做负向测试。**「看起来对」越来越不算数，「跑过」才算。**

- **源码阅读有固定结构**: clone 源码 → snake_case 笔记文件夹 → .gitignore + backup.sh 双排除。每个项目至少 8~10 篇，三层内容（架构学习 + 优秀代码 + Prompt 全集）。

## 你反复出现的模式

1. **从痛点出发**。每一篇文章的开头都是一段「你有没有遇到过这个问题」。写作结构是：痛点 → 原因 → 解决方案 → 为什么这样解决。

2. **对抗复杂性**。codebase-memory-mcp 是为了对抗 grep 全仓，RTK 是为了对抗 token 浪费，脱敏处理是为了对抗信息泄露——你的技术选择有一条清晰的主线：**让复杂的东西变简单，让隐性的东西变显性**。REA 用 131 行检查器守住 23 万行代码的依赖方向，Medusa 用 module link / query graph / workflow 代替跨模块耦合，T3 Code 只做控制面而不做新 Agent——都是同一个思路。

3. **薄封装优于厚抽象**。你对 QuantDinger MCP Server 的评价是「薄封装策略」，对 Colima 的喜爱是「只做一层薄薄的 VM 抽象」，对 LangChain 的态度是「先手写一个 Agent，再去看框架的源码」。你偏好那些让你离底层更近而不是更远的工具。free-stockdb 的五个薄入口共用一套 key 协议，QMT 在宿主进程里开一个服务窗口，EasyTHS 用外部 GUI 包装——都是薄封装。

4. **自托管优先**。GitLab 自托管、LOF 本地部署、QuantDinger 本地部署、Orbien 自建内网穿透——你宁可多花时间配置，也不愿意把数据和控制权交给云服务。T3 Code 的控制面、free-stockdb 的本地数据引擎，也是同一条思路。

5. **工程规范化**。脱敏处理约定、source-read 标准化流程、跨服务约定文档、语言版本约定、比喻写作约定、**用图解释约定**、**项目结构/文档/测试/Review 的规范**——你在用管理软件项目的方式管理知识库，而且**规范本身在持续长出新的条款**。

6. **规范先行，然后批量套用**。这是你 2026 年下半年最显著的工作方法：`source-read/README.md` 一天内迭代 4 次定好规范，然后 56 篇按新规范产出；企业架构先写总纲再批量展开 19 篇；项目结构先定「发布单元」再逐语言套用。先做工具，再做产品。

7. **提炼可复用的东西，而不是复述**。读源码不是写读书笔记——MetaGPT 那篇直接叫《7 段值得复制的 Python 代码》，deepseek-harness、Kun、ib_async 都以「关键代码模式精选」收尾。**你的产出物是「骨架代码」而不是「知识摘要」。** REA 的「约定 → 脚本 → 接线点」映射表、Medusa 的可回滚步骤执行器，都是能直接拿走的东西。

8. **对比作为论证结构**。你很难只讲一个东西——async/await 对比 Node.js/PHP/Go，设计模式每篇对比 GoF 原版语言，World Monitor 拉横表对比全部 4 个 Agent 框架，项目结构横跨 7 种语言，图形横跨 Metal/D3D11/Vulkan。**孤立地描述一个事物，说明还没看清它的边界。**

9. **可持续胜于一次性**。你对系统的偏好也体现在对自己的管理上——**再好的系统也需要维护动作，而维护动作是最容易被挤掉的**。

10. **规模决定架构**。企业应用架构的 85 → 174 行、项目结构的「发布单元投影」、图形三平台的复杂度差异，都在说同一件事：**没有普适最佳实践，只有与规模和边界匹配的方案。** 你不再问「这个模式是不是最佳实践」，而是先问「这个系统有多大、边界在哪、谁来维护」。

11. **向下验证**。从 C++ 编译链接到 Metal/Vulkan 实跑，从 Playwright 测试到 markdownlint/Redocly 的实际输出——你越来越不接受「看起来对」。**能编译、能跑、能复现，才算结论。**
