# ARTEX：给自主渗透测试装上证据链和刹车

> 本文基于 ARTEX v0.7.1（main 快照 `b53eccd`，2026-12-04），Go 1.26、Next.js 16、PostgreSQL 16。仓库：<https://github.com/BaaRai/ARTEX>。ARTEX 是攻击性安全工具，只能在**明确授权**的目标上使用；本文只分析架构与工程实现，不提供针对具体目标的攻击步骤。

## 目录

- [一句话](#一句话)
- [项目背景：不是又一个扫描器](#项目背景不是又一个扫描器)
- [双图：资产图与探索图](#双图资产图与探索图)
- [引擎循环：planner 派单，worker 干活](#引擎循环planner-派单worker-干活)
- [证据链：finding 怎么带收据](#证据链finding-怎么带收据)
- [自主的刹车：边界、审批与沙箱](#自主的刹车边界审批与沙箱)
- [工程实现：单二进制、PostgreSQL 与容器隔离](#工程实现单二进制postgresql-与容器隔离)
- [实测：编译、单测与 Compose 配置](#实测编译单测与-compose-配置)
- [对通用 Agent 系统的五个启发](#对通用-agent-系统的五个启发)
- [局限与风险](#局限与风险)
- [小结](#小结)

## 一句话

ARTEX 是一个自托管的 LLM 自主渗透测试平台，但它真正值得看的不是「AI 会扫漏洞」，而是三件事：**把世界状态和工作日志分成两张图、让每个结论带上可校验的证据、把自主行为的边界写进代码而不是提示词。**

## 项目背景：不是又一个扫描器

ARTEX 的 README 把定位说得很直接：

> It is not a chat wrapper around a scanner: a planner splits a goal into intents, workers execute them with real tools, and the results are written back into two linked graphs.

这句话拆开就是它的架构：

- **planner**：把目标拆成 intent（意图），是唯一的 intent 生产者；
- **worker**：一次只领一个 intent，调用真实工具执行，把事实写回图；
- **两张图**：一张描述目标「有什么」，一张记录测试「试过什么」；
- **闭环**：图变化唤醒 planner，planner 再派单，直到目标被证明或被预算截断。

项目背景也要交代清楚：仓库是 `BaaRai/ARTEX`，是原始 `Autumn-27/ARTEX` 的社区延续；原始仓库已不再公开，模块路径仍保留 `github.com/Autumn-27/artex`，license 是 AGPL-3.0。截至 2026-12-04，仓库约 3.1 万 star、1.1 万 fork，最新 release 是 v0.7.1。

代码规模不小：约 999 个 Go 文件、25 万行（含测试），前端约 245 个 TS/TSX 文件。这不是一个「套壳调 API」的项目，更像一个把 Agent 运行时、权限系统、证据系统和沙箱打包在一起的基础设施。

## 双图：资产图与探索图

大多数 Agent 项目只有一份对话历史，ARTEX 有两份**互相链接但职责不同**的状态：

| 图 | 回答的问题 | 范围 | 主要表 |
|----|------------|------|--------|
| **资产图** | 目标世界「有什么」 | 跨任务共享 | `companies`、`assets`、`company_scope`、`task_scope` |
| **探索图** | 这次测试「试过什么、得到了什么」 | 每个任务独立 | `explorations`、`exploration_nodes`、`exploration_edges` |

```mermaid
flowchart LR
    subgraph EG["探索图（per-task）"]
        direction TB
        G["goal"]
        I1["intent A"]
        F1["fact"]
        I2["intent B"]
        FD["finding"]
        G -->|spawns| I1
        I1 -->|yields| F1
        F1 -->|derived_from| I2
        I2 -->|proves| FD
    end
    subgraph AG["资产图（全局共享）"]
        direction TB
        RD["root_domain"]
        SD["subdomain"]
        SV["service"]
        EP["endpoint"]
        RD --> SD --> SV --> EP
    end
    I1 -. anchor .-> SD
    F1 -. anchor .-> SV
    I2 -. anchor .-> EP
    FD -. anchor .-> EP
```

### 资产图：由程序维护的「地图」

资产图描述目标的结构：`root_domain`、`subdomain`、`ip`、`app`、`service`、`endpoint`。关键设计是**程序拥有规范化权**：

- agent 只能提交原始观察（一个域名、一个 URL、一个端口）；
- 去重键、父子关系、类型约束由 PostgreSQL schema 和 Go 代码计算；
- 资产图跨任务共享，同一家公司的多个任务看到同一份目标模型。

这和「让 LLM 维护一张资产表」有本质区别。LLM 可以描述世界，但不适合当数据库：它会把 `api.example.com` 和 `API.example.com` 当成两个资产，也会在长上下文里忘掉去重规则。ARTEX 把「记录」和「解释」分开，地图由程序管，解释由模型做。

### 探索图：带类型的「工作日志」

探索图不是聊天记录，而是有类型的节点和边：

- 节点：`goal`、`intent`、`fact`、`finding`、`hint`、`digest`；
- 边：`spawns`、`derived_from`、`yields`、`proves`、`covers`；
- 状态：intent 有 `open / running / paused / done / blocked / exhausted / stopped / deleted`；fact 有 `confirmed / dismissed`。

```sql
-- db/schema.sql 节选
CREATE TABLE exploration_edges (
    exploration_id BIGINT NOT NULL,
    src_id         BIGINT NOT NULL,
    dst_id         BIGINT NOT NULL,
    rel            TEXT NOT NULL,
    PRIMARY KEY (exploration_id, src_id, rel, dst_id),
    CONSTRAINT ck_edge_noself CHECK (src_id <> dst_id),
    CONSTRAINT ck_edge_rel CHECK (rel IN ('spawns','derived_from','yields','proves','covers'))
);

CREATE TABLE exploration_anchors (
    node_id   BIGINT NOT NULL REFERENCES exploration_nodes(id) ON DELETE CASCADE,
    asset_id  BIGINT NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    PRIMARY KEY (node_id, asset_id)
);
```

`exploration_anchors` 是两张图之间的锚点：它记录「这个 intent 碰过哪些资产」「这个 finding 证明的是哪个 endpoint」。锚点不做推理，只做关联；但它同时支撑了三件事：

1. **覆盖账本**：哪些资产被测试过、哪些还没有；
2. **证据定位**：finding 能回溯到具体资产；
3. **审计**：一个结论是从哪条探索路径来的。

用一个比喻：资产图是地图，探索图是行车记录仪，锚点就是 GPS 坐标。地图回答「山在哪」，行车记录仪回答「你走过哪条路、看到了什么」。

## 引擎循环：planner 派单，worker 干活

`server/engine.go` 的注释把循环说得很清楚：

```go
// Engine drives the event-driven exploration loop with real LLM agents:
// on asset/exploration-graph change (debounced) it wakes the planner,
// which reads the route, queries assets, judges goals and emits intents;
// N concurrent work agents claim intents and execute them.
```

```mermaid
sequenceDiagram
    autonumber
    participant DB as 双图 + activity
    participant P as planner
    participant Q as intent queue
    participant W as worker
    participant PX as recording proxy

    DB-->>P: 图变化（debounce）唤醒
    P->>DB: 读态势、覆盖、scope
    P->>Q: 派发 0..N 个 intent
    W->>Q: claim 一个 intent
    W->>PX: 执行 Bash / HTTP
    PX-->>W: 带记录的响应
    W->>DB: 写 fact / asset / finding + anchor
    DB-->>P: 再次唤醒（闭环）
```

### 职责分离

- **Planner 是唯一的 intent 生产者**。注释写得很直白：`It is the sole intent generator.` Worker 不能创建新方向，只能执行拿到的 intent，并把观察到的事实写回图。
- **Worker 一次只做一个 intent**。它不负责「顺便再探一探」，也不负责判断整个任务是否完成；它只对自己的 intent 负责。
- **图变化是调度信号**。不是定时轮询，也不是把所有步骤塞进一个 prompt；每次写回都会触发下一轮判断。

这种分离的好处是**可审计**：一个 intent 从创建到执行到产出 fact，链路是完整的；不会出现「模型在某一轮里突然做了十件事，事后说不清哪一步产生了哪个结论」。

### 0 个 intent 也是合法结果

Agent 系统很容易陷入两种坏行为：为了显得勤奋而重复派单，或者为了结束任务而虚报完成。ARTEX 在 planner 的轮次契约里把这两条都堵住了：

- 没有新方向时，`0 intents` 是正常的，但必须给出理由：已被现有 intent 覆盖，或在等待某个前置 fact；
- 有未完成目标、又没有可执行工作时，planner 要调用 `report_planning_wait` 并引用真实的前置节点 ID；
- `goal_met` 默认不暴露给模型，因为它可以绕过逐目标证明；
- `prove_goal` 才是完成路径，而且服务端会检查证据，不会只听模型说「我证明了」。

这背后是一个很重要的设计判断：**「没有新发现」和「任务完成」是两件事。** 很多自主 Agent 把前者误判成后者，ARTEX 用工具和状态机把它们分开。

### 长链任务：todo 和 trace

真实攻击链通常是有序的：先找到注入点，才谈得上拿凭据；先拿到凭据，才谈得上横向移动。ARTEX 给每个任务保留一份跨轮次的 todo list：planner 一次记录整条链，但只派发「前置条件已经满足」的那一步。

Worker 还可以搜索彼此的 execution trace（`search_all_worker_traces`、`get_worker_trace`）。这条设计很实用：某个 worker 看到过一条错误信息、一个响应片段、一个隐藏参数，即使没被写成正式 fact，后面的 worker 仍然能检索到。共享记忆不等于共享上下文，worker 仍然只被约束在自己的 intent 里。

## 证据链：finding 怎么带收据

漏洞报告最容易出的问题不是「没扫到」，而是「扫到了但证明不了」。ARTEX 把证据做成 finding 的一等公民：

- 所有 Bash/HTTP 调用经过 recording MITM proxy（默认 `:8788`），请求和响应被记录；
- 浏览器扩展可以把登录后的真实流量导入同一个 traffic store；
- finding 可以绑定 `baseline / proof / verification / supporting` 四类流量；
- 证据快照按内容哈希存储，独立于可清理的临时流量目录；
- 报告 Agent 写报告时引用的是快照版本，而不是「记忆里的响应」。

```mermaid
flowchart LR
    T["工具调用<br/>Bash / HTTP"] --> P["recording proxy<br/>CA + 请求响应"]
    B["浏览器扩展<br/>登录后流量"] --> P
    P --> S["traffic store<br/>临时流量"]
    S --> E["evidence snapshot<br/>按哈希存储"]
    E --> V["服务端校验<br/>POE >= L3 + 逐字 quote"]
    V -->|"通过"| OK["verified<br/>可作为 prove_goal 证据"]
    V -->|"缺失 / 不匹配 / 不可读"| NO["unverified / not_assessed<br/>不能关闭目标"]
```

这张图的关键是方向：**证据从真实流量流向快照，再从快照流向校验；不是从模型记忆流向报告。** 只要链路中任何一环对不上，就 fail closed。

### 校验不是「模型说 verified」

`server/finding_verification.go` 的注释定义了规则：

```go
// A finding is verified only when a proof/verification traffic body is bound,
// the agent declared POE L3 or higher, and every quote appears verbatim
// (after whitespace normalization) in one of those response bodies.
```

核心检查可以简化成：

```go
if len(proofs) == 0 {
    return db.VerificationUnverified, "no proof traffic bound"
}
if poe < verificationMinPOE { // L3
    return db.VerificationUnverified, fmt.Sprintf("POE L%d below L3", poe)
}
if len(quotes) == 0 {
    return db.VerificationUnverified, "no evidence quotes provided"
}
// 每条 quote 必须出现在绑定的 proof/verification 响应体里
// 失败时返回 unverified / not_assessed，而不是「差不多算 verified」
return db.VerificationVerified, ""
```

几个容易忽略的细节：

- **POE（Proof of Exploit）至少 L3**：L1 是错误/时序差异，L2 是结构性差异，L3 才是实际数据提取，L4 是严重危害；
- **逐字引用**：quote 必须来自绑定的响应体，空白归一化后做子串匹配；不是让另一个模型「判断像不像」；
- **解压后再比**：gzip/deflate 的响应会先解码；
- **有读取上限**：每个证据体最多读 4 MiB，超出上限无法确认的 quote 会变成 `not_assessed`；
- **失败关闭**：证据不可读、非文本、CORS 头不合法，都不会被算成 verified。

这意味着：**「verified」只代表「这句话确实出现在绑定的响应里」，不代表「这个漏洞一定可利用」。** 它是一张收据，不是法官。真正的高危结论仍然需要人看。

### 证据快照为什么重要

临时 traffic 会被清理，证据不能跟着消失。ARTEX 把 finding 绑定的请求/响应复制成内容寻址的快照：

- 快照记录原始 traffic ID、时间、URL、方法、状态、请求/响应头、长度和 SHA-256；
- body 按哈希存到 `data/evidence/blobs/`，读的时候校验哈希；
- 绑定操作在 PostgreSQL 事务中完成，失败不会留下半条业务记录；
- 删除原始 traffic 不影响已绑定的证据。

这解决了一个很现实的问题：渗透测试的报告往往几周后才写，原始流量早就被轮转掉了。证据快照让「报告里的截图/响应」和「当时的真实流量」能对上。

## 自主的刹车：边界、审批与沙箱

自主渗透测试的风险不是「模型说错话」，而是「模型真的执行了命令」。ARTEX 的边界大多写在代码里：

| 风险 | 机制 |
|------|------|
| 超出授权目标 | `task_scope`、target gate、sandbox egress allowlist |
| 危险命令 | 审批规则支持 string / regex / **argv prefix** |
| 管道/包装器绕过 | argv 规则只匹配单条简单命令，管道、重定向、wrapper 不继承 allow |
| DNS rebinding | `PinnedDialer` 在 dial 时重新解析并只连接比较过的地址 |
| 工具输出注入 | nonce-tagged untrusted-output boundary |
| 密钥落盘/日志 | AES-256-GCM，per-column AAD；JWT key 独立目录；日志脱敏 |
| 成本失控 | task/intent 两级 token/turn 预算，近上限强制收尾 |
| 把目标打挂 | noise governor：按 host 限速、并发、抖动、429/503 退避 |
| 进程逃逸 | 每任务 worker 容器：非 root、只读、cap-drop、pids/memory/cpu 限制 |

### argv prefix：不是正则，是语法

命令审批最容易做错的地方是用字符串匹配。`rm -rf /` 可以用引号、变量、管道、`env`、`sudo`、`xargs` 包装成很多形态。ARTEX 的 `intercept/argv.go` 用 Bash parser 解析命令行，只接受**一条简单命令**：

```go
switch {
case st.Background || st.Coprocess || st.Disown:
    return nil, errBackground
case len(st.Redirs) > 0:
    return nil, errRedirect
}
// ...
if argvWrappers[path.Base(words[0].Value)] {
    return nil, errWrapper // env / sudo / xargs / find -exec ...
}
```

然后用一张 arity 表推导出人类可读的 prefix，例如 `git push`、`docker compose`。规则匹配的是「程序 + 子命令」的精确前缀，不是任意子串；`git push --force` 会命中 `["git","push"]`，但 `git -C /repo push` 不会凭空生成这个前缀。

这比「用正则封禁危险命令」可靠得多，也更适合审计：审批记录里写的是结构化的 argv，不是一段可以伪装的文本。

### 目标门：URL 决策不够，要在 dial 时再判一次

只在工具调用前检查 URL 有一个经典漏洞：DNS 可以在检查之后、连接之前换地址。ARTEX 的 `PinnedDialer` 在真正建立连接时重新解析域名，只连接决策阶段比较过的 IP：

```go
// The hook, the rendered-URL gate and the redirect policy decide on a URL,
// and the client then resolves the name again on its own when it connects:
// a name can answer differently in between. In a gated scope the dialer takes
// a second, independent decision on the address it is asked to connect to.
```

这段话值得所有做「网络白名单」的人读三遍：**检查名称和连接名称之间有一个时间窗口，安全边界必须落在真正 dial 的地址上。**

### 审批与 egress 是两层，不是一层

ARTEX 文档里有一个很容易误解的细节：在 `ARTEX_SANDBOX=required` 模式下，**target gate 的审批只清除工具调用的批准，不自动授予 sandbox egress**；worker 要真正访问网络，还需要 operator 批准的 Task Scope 或 allow rule。

这两层分别解决不同问题：

- target gate：这次工具调用能不能对目标执行；
- egress：这个容器能不能连到这个地址。

把两者混成一个「批准」按钮，会让「我批准了一次扫描」悄悄变成「我批准了这个容器访问任意地址」。分开之后，默认拒绝，权限不会漂移。

### 工具输出边界

工具返回的内容是**数据**，不是指令。ARTEX 默认用 per-run nonce 把工具输出包在标记里，让模型知道「这是观察，不是命令」。代码很短：

```go
func untrustedBoundaryEnabled() bool {
    switch strings.ToLower(strings.TrimSpace(os.Getenv("ARTEX_UNTRUSTED_BOUNDARY"))) {
    case "0", "false", "off", "no":
        return false
    }
    return true
}
```

这不是万能的 prompt injection 防御，但它把「不要把网页内容当系统提示」从口头约定变成了运行时结构。配合 scope、审批和沙箱，才是多层防御。

## 工程实现：单二进制、PostgreSQL 与容器隔离

### 单二进制 + 嵌入式前端

ARTEX 的后端是 Go，前端是 Next.js 16 / React 19。生产构建把静态导出的前端嵌进 Go 二进制：

```go
//go:build embedui

// webuiDist holds the statically-exported frontend (built with
// `cd web && npm run build:static`, then copied into server/webui/dist).
//go:embed all:webui/dist
var webuiDist embed.FS
```

所以应用本体可以是一个二进制 + 一个 PostgreSQL。部署时不需要 Node 运行时，也不需要单独的前端服务。

### 容器隔离：应用本体和 agent 执行面分开

生产 Compose 默认起三个常驻服务：

```text
$ POSTGRES_PASSWORD=test ARTEX_RUNNER_TOKEN=test \
  docker compose --env-file .env.example config --services
postgres
artex-runner
artex
```

`artex` 是控制面：API、UI、数据库工具，不挂 Docker socket；`artex-runner` 是唯一挂引擎 socket 的服务；每个任务由 runner 拉起独立的 `artex-worker` 和 `artex-egress-proxy`。后两个在 Compose 里是 `build-only` profile，不在默认常驻列表里。

worker 的约束很硬：

- 以 UID 10001 运行，`--read-only`、`--cap-drop ALL`、`no-new-privileges`；
- `--pids-limit 512`、`--memory 2g`、`--cpus 2`；
- 只挂载 `/app/data/tasks/<id>:/workspace:rw`；
- 只连接 per-task 的 `internal: true` 网络；
- egress proxy 默认拒绝，按域名/CIDR allowlist 放行，并做 DNS pinning；
- egress 审计日志只挂给 proxy，worker 不能读、改、伪造。

这里最重要的不是参数，而是**边界方向**：控制面持有数据库、JWT key 和 LLM key；执行面只拿到任务工作区；两者之间的权限不互通。即使 agent 在 worker 里被 prompt injection 控制，它也拿不到面板的密钥。

### 多模型与故障切换

LLM 层是 provider pool：Anthropic、OpenAI-compatible、Ollama 都能接；一个任务可以配置多个 profile，按顺序 failover；worker 还可以做 A/B 轮换。`llmpool` 的注释写明了安全窗口：

> a failover-eligible stream failure trips only before the first event

一旦流式响应已经开始，切到另一个 provider 会导致输出拼接错乱，所以不在中途切换。这类「故障切换的边界」比「支持几个模型」更值得关注。

### 数据库与迁移

所有状态落在 PostgreSQL：

- `schema.sql` 幂等执行，启动时应用；
- 编号 migration 记录 name + SHA-256，已发布的 migration 不修改，修就用新 migration；
- 资产、探索图、finding、traffic binding、activity 都在同一个数据库里，事务能覆盖「写 finding + 绑证据 + 通知 planner」这一组动作。

这对 Agent 系统很关键：**图、证据和审计日志必须在一个事务边界里，否则会出现「图里说有 finding，但证据没落盘」的半状态。**

### 关键代码地图

| 文件 | 看什么 |
|------|--------|
| [`server/engine.go`](https://github.com/BaaRai/ARTEX/blob/main/server/engine.go) | 事件驱动循环、pause/cancel/kill、delete barrier |
| [`agent/planner_progress.go`](https://github.com/BaaRai/ARTEX/blob/main/agent/planner_progress.go) | `Planner.Plan`、轮次契约、0 intent 的合法路径 |
| [`agent/worker.go`](https://github.com/BaaRai/ARTEX/blob/main/agent/worker.go) | worker 如何执行单个 intent、写回图 |
| [`intercept/argv.go`](https://github.com/BaaRai/ARTEX/blob/main/intercept/argv.go) | Bash argv 解析与 prefix 规则 |
| [`intercept/target_dial.go`](https://github.com/BaaRai/ARTEX/blob/main/intercept/target_dial.go) | `PinnedDialer`：dial 时重新解析和比对 |
| [`server/finding_verification.go`](https://github.com/BaaRai/ARTEX/blob/main/server/finding_verification.go) | POE + 逐字 quote 的证据校验 |
| [`docs/ARCHITECTURE.md`](https://github.com/BaaRai/ARTEX/blob/main/docs/ARCHITECTURE.md) | 双图、包地图、信任边界 |
| [`docs/SANDBOX.md`](https://github.com/BaaRai/ARTEX/blob/main/docs/SANDBOX.md) | worker/egress 隔离与清理语义 |

## 实测：编译、单测与 Compose 配置

本次在 macOS / Go 1.26.2 / Docker 29.4 环境里做了静态和单元级验证，没有启动完整 Docker 栈，也没有对任何目标发起扫描。

先跑 `intercept` 的 argv 解析测试：

```text
$ go test ./intercept -run 'TestArgvPrefix|TestParseSimpleCommand' -count=1 -v
=== RUN   TestArgvPrefixLenUsesBasename
--- PASS: TestArgvPrefixLenUsesBasename (0.00s)
=== RUN   TestArgvPrefixParsing
--- PASS: TestArgvPrefixParsing (0.00s)
PASS
ok  	github.com/Autumn-27/artex/intercept	0.399s
```

再确认 Compose 配置能渲染出预期服务（使用占位密码，不启动容器）：

```text
$ POSTGRES_PASSWORD=test ARTEX_RUNNER_TOKEN=test \
  docker compose --env-file .env.example config --services
postgres
artex-runner
artex
```

`server` 包的 finding verification 测试需要 PostgreSQL，本次没有启动数据库，相关 DB 测试被跳过；纯函数的 quote 归一化测试可以独立通过。这个边界也说明了 ARTEX 的测试策略：**证据校验依赖真实存储，不能用 mock 假装通过。**

## 对通用 Agent 系统的五个启发

即使你不做安全，这套架构也有可迁移的部分：

### 1. 把「世界状态」和「工作日志」分开

资产图是 world state，探索图是 work log。两者混在一起，Agent 的推理步骤会污染真实数据；分开之后，程序可以独立维护去重、覆盖和一致性。

### 2. 完成条件必须由证据触发

`goal_met` 默认不暴露给模型，不是不信任模型，而是不把「宣布完成」当成完成。用 `prove_goal + 服务端证据校验` 替代「模型说 done」，才能让自主循环收敛到真实结果。

### 3. planner 和 worker 分离，planner 是唯一派单者

worker 只做一件事，避免「一个 agent 同时规划、执行、评估」时的目标漂移；planner 只派单，避免执行细节污染全局判断。这是最小权限原则在 Agent 角色上的体现。

### 4. 护栏要落在代码里

argv parser、`PinnedDialer`、sandbox egress、AES-GCM 的 AAD，都不是提示词能替代的。提示词可以建议，代码才能拒绝。

### 5. 给自主性配预算和节奏

token/turn 预算、强制收尾、noise governor、0 intent 的合法路径——这些看起来不「智能」，但它们决定了一个 Agent 能不能在生产里跑，而不是在 demo 里跑。

## 局限与风险

- **授权是前提**。ARTEX 会真实执行扫描、请求和利用动作；只能在你有明确授权的资产上使用。不要把它指向第三方站点。
- **verified 不等于可利用**。它只证明了 quote 出现在绑定响应里；漏洞影响、业务上下文、误报判断仍然需要人。
- **沙箱依赖环境**。`ARTEX_SANDBOX=required` 默认拒绝降级，但 Docker Desktop 的 bind mount 语义、rootless 配置、网络策略都可能让部署变复杂；这也是 README 用大段篇幅解释 Desktop overlay 的原因。
- **单机 PostgreSQL**。ARTEX 是单机控制面，不是分布式扫描集群；规模靠多 worker 容器，不靠分片数据库。
- **成本和噪声**。预算不配就是无上限；noise profile 不配就可能把目标打疼。自主性越强，越需要 operator 设置边界。
- **prompt injection 仍然存在**。nonce 边界是缓解，不是证明；工具输出、网页内容、目标响应都可能携带恶意指令。
- **AGPL-3.0**。如果你修改后作为网络服务提供，需要理解 AGPL 的源码提供义务；商用前先看 license。
- **社区延续分支**。它不是原始仓库，功能和安全修复以自己的 CHANGELOG 为准；生产使用前应审计版本和提交。

## 小结

ARTEX 最值得学的不是「怎么让 LLM 扫 Web」，而是它把高风险自主 Agent 拆成了几层可检查的结构：

- **双图**：资产图管事实，探索图管过程，锚点把它们连起来；
- **单派单者**：planner 只生成 intent，worker 只执行一个 intent；
- **证据闸门**：finding 要绑定真实流量，verified 要逐字引用响应；
- **代码护栏**：scope、argv parser、PinnedDialer、sandbox、预算，不靠提示词；
- **可运维**：单二进制、PostgreSQL、容器化执行面，边界清晰。

一句话总结：**自主不是让模型想做什么就做什么，而是让它在可审计的图、可核验的证据和可拒绝的边界里工作。** 这也是任何高风险 Agent 系统值得参考的方向。
