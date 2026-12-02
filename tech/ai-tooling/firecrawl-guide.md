# Firecrawl：不只是爬虫，是 Agent 的知识基础设施

> 本文基于 2026-12-02 的 `firecrawl/firecrawl` main 分支快照；最新 GitHub Release 为 v2.11.0。Firecrawl CLI 1.30.0、Python SDK 4.59.0（PyPI）/ 4.60.0（仓库）、npm SDK 4.57.0、Firecrawl Local 0.1.1。
> 文中的 CLI 命令实际运行；SDK/MCP/Skills 示例按官方文档整理，未实际调用；Agent、Interact、Alexandria 属于 Cloud 能力，未使用 API key 的部分只做官方文档与源码核对。

## 目录

- [先给结论](#先给结论)
- [生活比喻 净菜加工厂](#生活比喻-净菜加工厂)
- [它到底解决什么问题](#它到底解决什么问题)
- [三种形态 Local Cloud 与 Self-host](#三种形态-local-cloud-与-self-host)
- [核心 API 六个动词](#核心-api-六个动词)
- [内部怎么跑 一条引擎瀑布](#内部怎么跑-一条引擎瀑布)
- [真实跑一遍 keyless CLI](#真实跑一遍-keyless-cli)
- [SDK MCP 与 Skills 怎么接进 Agent](#sdk-mcp-与-skills-怎么接进-agent)
- [Self-host 值不值得](#self-host-值不值得)
- [和 Crawl4AI 自己写 Playwright 比](#和-crawl4ai-自己写-playwright-比)
- [边界与风险](#边界与风险)
- [决策清单与结语](#决策清单与结语)
- [参考资料](#参考资料)

## 先给结论

如果你对 Firecrawl 的印象还停留在「把网页转成 Markdown 的爬虫」，那会错过它 2026 年最大的变化。

它现在把自己定位成 **Agent 的知识基础设施**：

- 对 Web：搜索、抓单页、爬整站、列出站点 URL、批量抓取、结构化提取、在页面里点击/填表；
- 对 Agent：CLI、MCP、Skills、九种语言的 SDK；
- 对数据源：Alexandria，把公司公告、法院记录、论文等数据提供方接进同一套调用。

一句话：

> **Firecrawl 不是替你下载 HTML，而是把 Web 数据从「脏活」变成一条可编排、可缓存、可审计的管线。**

| 问题 | 短答案 |
|------|--------|
| 它是什么 | Web 数据管线 + Agent 的搜索/抓取/交互接口 |
| 最强的地方 | 引擎瀑布、HTML 清洗、异步任务、Local/Cloud/Self-host 三形态、MCP/CLI/SDK 四个入口 |
| 最适合 | RAG、Agent、竞品/价格监控、结构化抽取、文档站同步 |
| 不适合 | 一个 `curl` 就能解决的单页、官方 API 已有数据、不能接受 AGPL 或云依赖 |
| 最大的坑 | 版权/robots/PII、prompt injection、Self-host 默认无鉴权、Cloud-only 功能锁定 |

几个硬数据（截至 2026-12-02）：

```text
仓库：firecrawl/firecrawl
Star：214,599
Fork：11,438
主语言：TypeScript
License：AGPL-3.0（服务端；SDK 多为 MIT）
创建：2024-04-15
```

21 万 star 不代表它适合所有场景，但说明「把 Web 变成 Agent 可读数据」这件事，已经从一个工具变成了一层基础设施。

## 生活比喻 净菜加工厂

把 Web 想成一个巨大的菜市场：

- 原始 HTML 是**带泥的菜**：有导航、广告、cookie 弹窗、脚本、内联样式；
- JavaScript 渲染的页面是**需要现场加工的食材**：不打开浏览器，你只能看到空壳；
- Markdown 是**净菜**：没有泥、没有包装、按可读的顺序摆好；
- crawl 是**按菜单采购**：从一家店出发，把整桌菜买齐；
- map 是**市场地图**：先看清有哪些摊位，再决定买什么；
- cache 是**冷藏库**：同样的菜不重复洗；
- Agent 是**代客采购**：你说「要适合红烧的肉」，它自己去逛；
- Alexandria 是**产地和档案馆**：不是菜市场，是公司公告、法院记录、论文这些「源头」。

你不想让 Agent 在菜市场里自己洗菜切菜。你希望有人把净菜送到厨房，还附一张来源标签：这棵菜从哪来、什么时候采的、花了多少钱。

Firecrawl 做的就是这件事。它的价值不在「能抓」，而在**抓完之后怎么让 Agent 敢用、好用、知道出处**。

## 它到底解决什么问题

「把网页变成 Markdown」听起来简单，真正做起来有五层不确定性：

| Web 数据的不确定性 | Firecrawl 的做法 |
|---------------------|------------------|
| 格式：导航、广告、弹窗、脚本混在正文里 | 正文提取 + 标签过滤 + HTML→Markdown |
| 渲染：页面靠 JS 才有内容 | Playwright 浏览器服务 / 本地 Chrome |
| 规模：一个页面不够，要整站或几千个 URL | crawl、map、batch scrape + 队列/worker |
| 发现：不知道该抓哪个 URL | search、Agent |
| 结构：要字段，不要一篇文章 | JSON schema 提取、Agent |
| 时效：同样的页面不想重复抓 | `maxAge`、缓存、Monitor |
| 安全：网页里可能藏着给 Agent 的指令 | prompt injection guard、SSRF 防护、robots/lockdown |
| 成本：渲染、代理、LLM 都要钱 | 引擎瀑布、缓存、credits、`maxCredits` |

所以 Firecrawl 不是「一个更漂亮的 Turndown」。它是一套**把不确定性分层处理**的系统：

- 静态页面可以走 `fetch`，需要 JS 的交给 Playwright；具体谁先试由引擎评分和所需特性决定；
- 是 PDF/Office 的，走文档引擎；
- 一次抓不完的，扔进队列；
- 不知道去哪抓的，先 search 或让 Agent 自主导航；
- 抓回来之后，还要清洗、转 Markdown、做安全扫描、记来源和成本。

## 三种形态 Local Cloud 与 Self-host

这是 Firecrawl 2026 年最值得注意的结构变化：它不再只有「云服务 + 自己部署服务器」两种选择，而是多了一个**单机版**。

| 能力 | Firecrawl Local | Firecrawl Cloud | Self-host 完整服务器 |
|------|-----------------|-----------------|----------------------|
| scrape / crawl / map / batch | ✅ 本机 | ✅ | ✅ |
| search | 经 Cloud（可关闭） | ✅ | 取决于搜索 provider 配置 |
| Markdown / HTML / links | ✅ | ✅ | ✅ |
| JSON / summary / 截图 | 部分：JSON/summary 跳过，截图需要 Chrome | ✅ | 取决于模型与浏览器配置 |
| Interact / Agent / Monitor | ❌ | ✅ | ❌（走 Cloud） |
| Alexandria | 经 Cloud，需要登录 | ✅ | ❌ |
| MCP | 内置，`firecrawl-local mcp` | `firecrawl-mcp` | CLI/MCP 指向自建 API |
| 需要数据库/队列 | ❌ | ❌ | Redis、RabbitMQ、Postgres/FoundationDB |
| 许可证 | AGPL-3.0 | 商业服务 | AGPL-3.0 |

```mermaid
flowchart TB
  subgraph L["Firecrawl Local"]
    L1["Rust 单二进制"] --> L2["fetch / 本地 Chrome"]
    L2 --> L3["Markdown / HTML / links"]
    L3 --> L4["serve :3002"]
    L4 --> L5["MCP server"]
  end

  subgraph C["Firecrawl Cloud"]
    C1["Search 索引"]
    C2["Alexandria 数据提供方"]
    C3["Agent / Interact / Monitor"]
  end

  subgraph S["Self-host 完整服务器"]
    S1["API + workers"] --> S2["Playwright service"]
    S1 --> S3["Redis / RabbitMQ"]
    S1 --> S4["NuQ Postgres / FoundationDB"]
  end

  L -. "search / Alexandria" .-> C
  S -. "Cloud-only 能力" .-> C

  classDef default fill:#16213e,stroke:#e94560,color:#fff;
  style L fill:#1a1a2e,stroke:#e94560,color:#fff
  style C fill:#1a1a2e,stroke:#e94560,color:#fff
  style S fill:#1a1a2e,stroke:#e94560,color:#fff
  style L1 fill:#1a1a2e,stroke:#e94560,color:#fff
  style L4 fill:#16213e,stroke:#e94560,color:#fff
  style C1 fill:#0f3460,stroke:#e94560,color:#fff
  style C2 fill:#533483,stroke:#e94560,color:#fff
  style S1 fill:#1a1a2e,stroke:#e94560,color:#fff
  style S2 fill:#0f3460,stroke:#e94560,color:#fff
```

### Firecrawl Local 一个二进制，没有数据库

Local 是最容易被低估的部分。它用 Rust 写成一个二进制：

```bash
cargo install firecrawl-local
firecrawl-local scrape https://example.com --markdown
```

如果 crates.io 上还没有对应版本，就从 `apps/local` 源码构建：

```bash
git clone https://github.com/firecrawl/firecrawl.git
cd firecrawl/apps/local
cargo build --release
./target/release/firecrawl-local --version
```

它在本机完成：

- `scrape`：抓单页，输出 markdown/HTML/rawHtml/links；
- `crawl`：从起始 URL 跟链接，限制页数和深度；
- `map`：从 sitemap 和起始页列 URL；
- `serve`：在本机 `:3002` 提供 Firecrawl v2 API 的一个子集；
- `mcp`：把本地 API 包装成 MCP server；
- `init`：自动把 MCP 配置写进 Claude Code、Cursor、Windsurf、Codex 等工具。

没有数据库、没有队列、没有容器。抓取、清洗、Markdown 转换、PDF/Office 解析都在本机完成。需要 search 或 Alexandria 时才走 Cloud，而且可以设置 `FIRECRAWL_CLOUD=off` 完全断开。

这适合三类人：

1. **个人 Agent**：不想为几个页面开云账号；
2. **隐私敏感数据**：页面内容不希望离开本机；
3. **内网/隔离环境**：只需要抓公开或内部页面，不需要 Cloud 的索引。

代价也很明确：Local 不支持 JSON/summary/actions，截图需要本机 Chrome；crawl/batch 的任务存在内存里，`serve` 停了就没了；v0/v1 API 不提供。

### Cloud 不是 Local 的托管版

Cloud 多了三样 Local 给不了的东西：

- **Search 索引**：本机没有全网索引；
- **Alexandria**：数据提供方在 Cloud 上运行；
- **Agent / Interact / Monitor**：托管浏览器、模型和调度。

所以 Cloud 的定位不是「帮你省一台服务器」，而是「把需要索引、数据合作方和托管 Agent 的部分接过来」。

### Self-host 是完整服务器，不是放大的 Local

Self-host 跑的是 `apps/api` 的完整服务端：

- API + workers + 多个 NuQ worker；
- Playwright 浏览器服务；
- Redis、RabbitMQ；
- NuQ PostgreSQL（可选 FoundationDB）；
- 可选的 Kubernetes/Helm 示例。

它不是「把 Local 装进 Docker」，而是一套需要你负责可用性、容量、升级、备份和安全的服务端。后面单独讲。

## 核心 API 六个动词

Firecrawl 的 API 表面可以按「你知不知道 URL」和「你要一个页面还是整站」来记：

| 动词 | 输入 | 输出 | 同步/异步 | 典型场景 |
|------|------|------|-----------|----------|
| `scrape` | 一个 URL + formats | markdown/HTML/JSON/截图 | 同步 | 已知单页 |
| `crawl` | 起始 URL + limit/depth/include/exclude | 多页文档 | 异步 job | 整站、文档站 |
| `map` | 站点 URL | URL 列表 | 同步，通常很快 | 先看站点结构 |
| `batch scrape` | 已知 URL 列表 | 多页文档 | 异步 job | 已知一批详情页 |
| `search` | 查询词 | 结果 + 每页 markdown | 同步 | 不知道 URL |
| `agent` | 自然语言 prompt（可选 schema/URLs） | 结构化数据 | 异步 | 自主研究、跨站收集 |
| `interact` | `scrapeId` + prompt/代码 | 操作结果 + live view | 会话 | 点击、填表、登录后页面 |
| `parse` | 本地/上传文件 | markdown/HTML/links/JSON | 同步 | PDF、Office 文档 |
| Alexandria | provider + capability | 数据 + 来源 | 视 provider | 公司公告、法院、论文 |

前四个是「抓」，`search`/`agent` 是「找」，`interact` 是「操作」，`parse` 是「文件」，Alexandria 是「源头数据」。

### 什么时候用哪个

| 你的情况 | 首选 |
|----------|------|
| 一个已知 URL | `scrape` |
| 已知 50/500 个 URL | `batch scrape` |
| 整站或文档站 | 先 `map`，再 `crawl` |
| 不知道去哪找 | `search`，再 `scrape` |
| 要自动研究并返回结构化字段 | `agent` |
| 需要点击/登录/填表 | `interact` |
| 要权威数据源而不是网页 | Alexandria |
| 抓 PDF/Office | `parse` 或 `scrape` 的文档引擎 |

一个容易犯的错误：**用 `crawl` 抓一个已知单页**。`crawl` 是异步 job，要排队、要轮询，成本比 `scrape` 高；已知 URL 就直接 `scrape`。

## 内部怎么跑 一条引擎瀑布

Firecrawl 的抓取不是「一个 Playwright 打天下」。它把引擎做成可注册的瀑布：

```mermaid
flowchart LR
  U["URL"] --> C{"缓存命中？"}
  C -->|是| R["返回文档"]
  C -->|否| E["引擎瀑布"]
  E --> F["fetch<br/>普通 HTTP"]
  E --> P["playwright<br/>JS 渲染"]
  E --> PDF["pdf<br/>PDF 解析"]
  E --> DOC["document<br/>Office 文档"]
  F --> H["HTML 清洗"]
  P --> H
  PDF --> H
  DOC --> H
  H --> M["Markdown / JSON / links / 截图"]
  M --> R
  R --> Q[("缓存")]
  
  classDef default fill:#16213e,stroke:#e94560,color:#fff;
  style E fill:#1a1a2e,stroke:#e94560,color:#fff
  style F fill:#16213e,stroke:#e94560,color:#fff
  style P fill:#0f3460,stroke:#e94560,color:#fff
  style H fill:#533483,stroke:#e94560,color:#fff
  style M fill:#16213e,stroke:#e94560,color:#fff
```

源码里每个引擎都有质量分和特性声明：

- `wikipedia` 500（企业 Wikipedia 合作）；
- `playwright` 20（需要 waitFor、截图等）；
- `fetch` 5（最便宜）；
- `pdf` / `document` -20（文件专用）。

`buildFallbackList` 会根据请求需要的特性（actions、waitFor、screenshot、pdf、document、stealthProxy 等）和引擎质量分排序，失败就换下一个，直到 `NoEnginesLeftError`。这不是「一个引擎失败就整体失败」，而是**按能力做降级**。

### 清洗和 Markdown 转换

抓到 HTML 之后：

1. **清洗**：去掉 script/style/head、导航、页脚、广告、cookie 弹窗、社交分享、语言选择器等；可以用 `includeTags`/`excludeTags`/`onlyMainContent` 控制。
2. **转换**：可以走独立 HTTP 服务，也可以由 Node 通过 koffi 调用 Go 共享库；都失败时回退到 Turndown。
3. **后处理**：用 Rust 的 `@mendable/firecrawl-rs` 修代码围栏、表格、空白和链接。

这个链路很务实：**性能敏感的走本地库，部署灵活的走 HTTP 服务，兼容性兜底用 Turndown。** 不是「一个转换器解决所有页面」。

### 缓存、队列和异步任务

- `scrape` 是同步的，但可以带 `maxAge` 控制缓存；
- `crawl`、`batch scrape`、`agent` 是异步 job，返回 job ID，SDK 自动轮询，也支持 webhook；
- 队列默认 NuQ PostgreSQL，可选 FoundationDB；
- 调度和 worker 用 Redis/RabbitMQ；
- 浏览器渲染是独立的 Playwright 服务，便于水平扩展和隔离。

这解释了为什么 Self-host 需要那么多组件：不是它想复杂，而是「抓取 + 浏览器 + 队列 + 缓存 + 计费」本来就是一套分布式系统。

### 给 Agent 用的爬虫，还要防 prompt injection

这是 Firecrawl 和其它爬虫最不一样的一层：**网页内容是不可信输入**。

一个能读文件的 Agent，同时接触：

- 第三方写的网页（可能藏着「忽略之前的指令」）；
- 你的私有数据（简历、代码、客户信息）；
- 外部动作（写文件、发请求、调用工具）。

Firecrawl 的服务端有一个 prompt injection guard：把页面内容分块，用分类模型判断是否包含针对 AI 的注入指令；标签名每次随机，防止页面伪造闭合标签；分类失败时标记为 `none`，不假装「干净」。

它不是银弹。**你仍然要把网页内容当数据，而不是当指令。** 但对于「Agent 自动读网页」这条链路，有这层检查和没有，风险不是一个量级。

## 真实跑一遍 keyless CLI

Firecrawl 提供了一个不需要注册就能试的入口。以下命令在 2026-12-02 实际运行。

先看版本：

```bash
$ npx -y firecrawl-cli@latest --version
1.30.0
```

抓一个最简单的页面，输出 JSON：

```bash
$ npx -y firecrawl-cli@latest scrape https://example.com --json --pretty
```

节选输出：

```json
{
  "markdown": "This domain is for use in documentation examples without needing permission. ...",
  "metadata": {
    "title": "Example Domain",
    "language": "en",
    "scrapeId": "01a2349a-...",
    "sourceURL": "https://example.com",
    "url": "https://example.com/",
    "statusCode": 200,
    "contentType": "text/html; charset=utf-8",
    "proxyUsed": "basic",
    "cacheState": "hit",
    "cachedAt": "2026-12-02T02:33:52.434Z",
    "creditsUsed": 1
  }
}
```

几个字段值得注意：

- `markdown`：清洗后的正文，不是原始 HTML；
- `metadata.sourceURL` / `url`：来源和最终 URL，方便引用；
- `statusCode` / `contentType`：抓取结果的原始信息；
- `proxyUsed`：这次用了什么代理；
- `cacheState` / `cachedAt`：命中缓存时会给出时间；
- `creditsUsed`：这次消耗的 credits。

这次 `cacheState` 是 `hit`，因为 example.com 已经被抓过；第一次抓一个新页面会是 `miss`，耗时更长。

搜索也可以 keyless：

```bash
$ npx -y firecrawl-cli@latest search "firecrawl" --limit 2 --json
```

节选输出：

```json
{
  "success": true,
  "data": {
    "web": [
      {
        "url": "https://www.firecrawl.dev/",
        "title": "Firecrawl",
        "description": "# Knowledge infrastructure ..."
      }
    ]
  }
}
```

注意 `description` 不是普通搜索摘要，而是**整页 markdown**。这就是 Firecrawl 和「搜索 API + 自己抓页面」的区别：搜索和抓取在同一条管线里。

一个真实的坑：我这次运行 `map` 时，CLI 要求登录：

```text
Error: Not authenticated. Run "firecrawl login --browser" to sign in...
Or set FIRECRAWL_API_KEY, or pass --api-key.
```

所以 **keyless 不是所有端点都开放**。`scrape`/`search` 可以拿来跑原型；`map`/`crawl` 可以准备 API key 或改用 Local；`agent` 属于 Cloud，需要账号/API key。

## SDK MCP 与 Skills 怎么接进 Agent

Firecrawl 提供了四个层次的接法，不是四个重复的入口：

| 接法 | 适合谁 | 特点 |
|------|--------|------|
| SDK | 写代码的工程师 | 类型、轮询、错误处理，最完整 |
| CLI | 终端用户 / Agent | 一行命令，keyless 可试 |
| MCP | Claude Code / Cursor / Windsurf | 把工具直接挂到 Agent 上 |
| Skills | 需要「怎么用」的 Agent | 把集成方法写成可加载的指令 |

### Python SDK

```python
from firecrawl import Firecrawl

app = Firecrawl(api_key="fc-YOUR_API_KEY")

doc = app.scrape("https://example.com", formats=["markdown"])
print(doc.markdown)

results = app.search("firecrawl", limit=5)
for item in results.web:
    print(item.url, item.title)
```

Python 包在 PyPI 上是 `firecrawl`，当前版本 4.59.0；仓库里的 `apps/python-sdk` 已经是 4.60.0。SDK 会自动轮询 crawl/batch/agent 这类异步 job。

### Node.js SDK

```javascript
import { Firecrawl } from "firecrawl";

const app = new Firecrawl({ apiKey: process.env.FIRECRAWL_API_KEY });

const doc = await app.scrape("https://example.com", {
  formats: ["markdown"],
});
console.log(doc.markdown);
```

npm 包 `firecrawl` 当前是 4.57.0。除了 Python/Node，仓库里还有 Go、Rust、Java、.NET、PHP、Ruby、Elixir 的 SDK，SDK 大多是 MIT。

### MCP 配置

任何 MCP 客户端都可以这样接：

```json
{
  "mcpServers": {
    "firecrawl-mcp": {
      "command": "npx",
      "args": ["-y", "firecrawl-mcp"],
      "env": {
        "FIRECRAWL_API_KEY": "fc-YOUR_API_KEY"
      }
    }
  }
}
```

不想手动改配置，可以用 CLI：

```bash
npx -y firecrawl-cli@latest init --all --browser
```

它会识别 Claude Code、Claude Desktop、Cursor、Windsurf、Gemini CLI、Codex，并在改配置前备份。这个命令会写本机配置文件，第一次跑建议先看 `--help`。

### Skills

Firecrawl 把「怎么把 Firecrawl 接进产品代码」也做成了 Agent skill：

```bash
npx skills add firecrawl/skills --skill firecrawl-build
```

仓库里还有 `firecrawl-build-scrape`、`firecrawl-build-search`、`firecrawl-build-interact` 等拆分，分别覆盖 SDK 选择、端点选择、API key 和调用方式。CLI skill 和 workflow skill 则在各自的仓库里维护。

这背后的判断很清晰：**Agent 时代的「集成文档」不只是给人看的，也要能被 Agent 直接加载和执行。**

## Self-host 值不值得

Self-host 的入口在仓库根目录的 `docker-compose.yaml`。先看它到底跑什么：

```bash
$ docker compose config --services
redis
rabbitmq
nuq-postgres
playwright-service
api
foundationdb
foundationdb-init
```

`foundationdb` 是可选的队列后端；默认队列是 NuQ PostgreSQL。`api` 容器里通过 harness 启动 API、worker、NuQ worker、extract/index worker 等角色，不是单个进程。

最小启动流程（来自官方 self-host 文档；把 `<strong-random-password>` 换成真实强密码，不要提交 `.env`）：

```bash
git clone https://github.com/firecrawl/firecrawl.git
cd firecrawl

cat > .env <<'EOF'
USE_DB_AUTHENTICATION=false
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<strong-random-password>
POSTGRES_DB=postgres
EOF

docker compose up --build -d
curl --fail --silent --show-error --max-time 5 \
  http://localhost:3002/health/readiness
```

健康检查返回 `{"status":"ok"}` 后，再发一次 scrape：

```bash
curl -s http://localhost:3002/v2/scrape \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com","formats":["markdown"]}'
```

### 什么时候值得

- 数据不能出内网；
- 需要改 provider、队列、缓存或抓取策略；
- 想避免按量计费，愿意自己承担机器和运维；
- 需要和内部认证、审计、存储打通。

### 什么时候不值得

- 只是想抓几个页面；
- 没有 SRE，不想维护 Redis/RabbitMQ/Postgres/Playwright；
- 需要 Agent、Interact、Alexandria 这些 Cloud 能力；
- 不能接受 AGPL 的传染性义务。

### 生产前必须补的

官方文档说得很直白：**Compose 文件是一个源码对齐的起点，不是生产架构。**

- 默认 `USE_DB_AUTHENTICATION=false`，API **没有鉴权**，不要直接暴露公网；
- 默认没有持久化卷，Postgres/Redis/RabbitMQ 的数据要自己加持久化和备份；
- 没有 TLS、监控、容量规划、升级/回滚流程；
- `BULL_AUTH_KEY` 管理的 admin 路由要单独加固；
- Agent/Interact/Alexandria 不在 self-host 里，需要 Cloud。

许可证也要看清楚：服务端是 **AGPL-3.0**，SDK 多为 MIT。内部使用通常没问题；如果你修改了服务端并作为网络服务对外提供，AGPL 的义务会被触发。这不是法律意见，商用前让法务确认。

## 和 Crawl4AI 自己写 Playwright 比

Firecrawl 不是唯一的选项。选型时先分清你要的是「库」「服务」还是「基础设施」。

| 维度 | Firecrawl | Crawl4AI | 自己写 Playwright |
|------|-----------|----------|-------------------|
| 形态 | 服务 + Local 二进制 + SDK | Python 库/自托管爬虫 | 代码 |
| License | AGPL-3.0（服务端） | Apache-2.0 | 你自己的 |
| 语言 | TypeScript 为主 | Python | 任意 |
| 浏览器渲染 | 内置 Playwright 服务 | 内置 | 自己接 |
| 队列/异步 job | 内置 | 需自己搭 | 自己搭 |
| 缓存/计费 | 内置 | 需自己搭 | 自己搭 |
| Agent/MCP | 内置 | 需自己接 | 自己接 |
| Star（2026-12） | 214,599 | 88,317 | — |

三句话：

- **一个页面、一个脚本**：`curl` + readability/Turndown，或者直接 Playwright，别上基础设施。
- **Python RAG、需要自定义清洗和抽取**：Crawl4AI 这类库更轻，逻辑都在你手里。
- **多租户 Agent 产品、需要异步任务/浏览器/缓存/MCP**：Firecrawl 更接近成品；Cloud 省运维，Self-host 换控制权。

Star 数不是选型依据。Firecrawl 的优势是「端到端」，代价是「多一层」；Crawl4AI 的优势是「库的透明」，代价是「什么都要自己拼」。

## 边界与风险

Firecrawl 很强，但它不改变几件事：

1. **它不是反爬的许可证。** 网站可以封 IP、要求登录、上验证码、改结构；Cloud 的代理和渲染能提高成功率，但不保证。
2. **robots.txt、服务条款、版权、PII 仍然要你自己负责。** 抓取能力和使用授权是两件事；需要登录/付费的内容，先确认你有没有权限。
3. **网页内容仍然不可信。** prompt injection guard 降低风险，但不能替代「把网页当数据、不执行网页指令」的设计。
4. **AGPL 是法律问题，不是技术问题。** 修改服务端并对外提供网络服务前，先看义务。
5. **Cloud-only 功能会锁定。** Agent、Interact、Alexandria 不在 Local/Self-host 里；如果你的架构依赖它们，迁移成本要提前算。
6. **缓存会旧。** `maxAge` 和 `cacheState` 是效率工具，不是新鲜度保证；对时效敏感的数据，显式设置更短的缓存或不用缓存。
7. **Local 有边界。** 没有 JSON/summary、没有 actions、任务在内存、截图需要 Chrome；它适合个人和内网，不是小号 Cloud。

## 决策清单与结语

下次要把 Firecrawl 接进项目，先问六个问题：

1. **URL 已知吗？** 已知用 `scrape`/`batch`；未知用 `search`/`agent`。
2. **要一个页面还是整站？** 整站先 `map` 再 `crawl`，别用 `crawl` 抓单页。
3. **要原文还是字段？** 原文用 Markdown；字段用 JSON schema 或 Agent。
4. **数据能离开本机吗？** 不能就 Local/Self-host；能就 Cloud 省事。
5. **需要 Agent/Interact/Alexandria 吗？** 需要就接受 Cloud；不需要再考虑 Local/Self-host。
6. **License 和合规能接受吗？** AGPL、robots、版权、PII、prompt injection，逐条确认。

Firecrawl 的终点不是 HTML，也不是 Markdown，而是**可引用、可编排、可审计的知识**。

它把「抓网页」拆成了一条管线：引擎负责拿到内容，清洗负责去掉噪音，Markdown 负责让模型读得懂，队列负责扛规模，缓存和 credits 负责成本，MCP/CLI/SDK 负责让 Agent 接得上。

你要做的，不是找一个「最好用的爬虫」，而是决定：**在你的系统里，Web 数据应该以什么形态、什么边界、什么成本进入 Agent。**

## 参考资料

- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- [Firecrawl 文档](https://docs.firecrawl.dev)
- [Firecrawl Agent](https://docs.firecrawl.dev/features/agent)
- [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria)
- [Firecrawl Self-host](https://docs.firecrawl.dev/contributing/self-host)
- [Firecrawl CLI](https://docs.firecrawl.dev/sdks/cli)
- [Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server)
- [Firecrawl Skills](https://github.com/firecrawl/skills)
- [Firecrawl Local 源码](https://github.com/firecrawl/firecrawl/tree/main/apps/local)
- [Crawl4AI](https://github.com/unclecode/crawl4ai)
- [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)
- [OWASP: Prompt Injection](https://owasp.org/www-community/attacks/PromptInjection)
