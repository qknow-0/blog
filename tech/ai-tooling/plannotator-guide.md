# Plannotator：给 AI 的计划和 diff 加一块浏览器批注板

> 你在 Claude Code 里看一份计划：四步，动了七个文件。翻了两屏，发现第 3 步不对，想在那个位置旁边写一句「这里别动原来的接口」——终端里做不到，你只能整段打回，或者忍着通过。
>
> Plannotator 把这份计划搬进浏览器：段落可以划、可以写批注；打回之后，第二版和第一版的差异直接标出来。点一下发送，批注就回到 Agent 的会话里。
>
> 本文基于 Plannotator v0.29.49（2026-12-21 发布），源码和文档取自当天 main 分支的 commit b4463f3。本机在 macOS arm64 上跑了发布二进制的 `--version` / `--help`，没有安装插件、没有打开浏览器界面；界面和流程的描述来自 README、`docs/agent-guides/` 和源码。

## 目录

- [先给结论](#先给结论)
- [生活比喻：红笔批作业](#生活比喻红笔批作业)
- [它解决什么问题](#它解决什么问题)
- [四块界面](#四块界面)
  - [Plan review：计划审阅](#plan-review计划审阅)
  - [Code review：代码审阅](#code-review代码审阅)
  - [Annotate：批注任意文档](#annotate批注任意文档)
  - [Inbox：决定收件箱](#inbox决定收件箱)
- [一次计划审阅的流程](#一次计划审阅的流程)
  - [非阻塞的 Claude Code mod](#非阻塞的-claude-code-mod)
- [安装与上手](#安装与上手)
- [架构：一个本地 server 加一排 Agent 插件](#架构一个本地-server-加一排-agent-插件)
- [分享、集成与安全](#分享集成与安全)
- [限制与边界](#限制与边界)
- [总结](#总结)
- [参考资料](#参考资料)

## 先给结论

| 项 | 内容 |
|---|---|
| 定位 | 本地、浏览器里的 AI 编程 Agent 审阅界面（review surface） |
| 不是什么 | 不是新 Agent、不写代码、不替你选模型 |
| 作者 / 建仓 | backnotprop，2025-12-28 |
| 规模 | 约 1.76 万 star、1,429 fork（2026-12-21） |
| 版本 / 许可 | v0.29.49（2026-12-21）· MIT OR Apache-2.0 双许可 |
| 支持的 Agent | Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、DeepSeek Harness、ZCode、Pi |

一句话：**把「审阅」从终端里拎出来，做成浏览器里的批注界面，再把批注结构化地送回 Agent 会话。**

拆开看是四块：

- **Plan review**——计划审阅。不用命令，hook 自动接上。
- **Code review**——代码审阅。本地 `git diff`、GitHub PR、GitLab MR 都行，还能让 Agent 把 diff 切成章节再逐章看。
- **Annotate**——批注任意文档：Markdown、文件夹、URL、HTML 产物，甚至本机跑着的网站。
- **Inbox**——决定收件箱：多个 Agent 把问题、文件、计划留在里面，你有空再回。

如果你只记得一件事：**它管的是「人怎么看 Agent 的产出」，不是「Agent 怎么写代码」。**

## 生活比喻：红笔批作业

Agent 交上来的计划，像学生交上来的解题过程；你拿着红笔：

- **划一段、写一句**——批注（annotation）留在原文旁边，而不是挤在一条聊天消息里；
- **通过**（Approve）——照这个方案做；
- **打回**（Request changes）——批注打包成结构化反馈回到 Agent 会话，它改完再交；
- **看第二稿**——Plan Diff 标出「这次和上次比，改了哪」；
- **意见箱**——多个 Agent 的提问、文件、计划都丢进 Inbox，你有空时一张张批。

终端里也能审计划，但那是把「批作业」变成「对着试卷念评语」：你知道第 3 步有问题，却没法把红笔落在第 3 步旁边。Plannotator 做的事情，就是把这张卷子搬到浏览器里。

## 它解决什么问题

2026 年的编码 Agent 已经能一次产出几百行计划、上千行 diff。**写的速度超过了读的速度**，审阅就成了瓶颈：

- 在终端里看计划，是滚动一屏又一屏的纯文本，没法在某一句话旁边留一句话；
- 看 diff 要切到 `git diff`，想评论某一行，只能自己把行号和上下文抄出来；
- 改完再来一版，还得从头读——不知道上一版的意见改没改、改在哪；
- 同时开好几个 Agent 时，每个都在等你的一个决定。

Plannotator 的解法分成两端：**给机器的一端是 hook 和插件**（自动把待审的东西送到浏览器），**给人的一端是一块能划、能写、能点头或打回的界面**。

```mermaid
flowchart LR
    A["Agent 提出计划<br/>或完成改动"] --> B["Plannotator 在浏览器打开"]
    B --> C["你逐段批注"]
    C --> D{"Approve?"}
    D -->|"通过"| E["Agent 继续"]
    D -->|"Request changes"| F["批注作为结构化反馈<br/>回到 Agent 会话"]
    F --> G["Agent 修改后再提交"]
    G --> B
```

## 四块界面

### Plan review：计划审阅

- **不用命令**。计划审阅通过每个 Agent 自己的 hook 接上：Agent 一提交计划，浏览器就打开审阅界面。
- **通过 / 打回**：Approve 就让 Agent 开工；Request changes 会把你的批注发回去。
- **Plan Diff**：Agent 按批注改出第二版后，界面上标出和上一版的差异，不用从头再读。
- 对 Claude Code 来说，拦截的是 `ExitPlanMode` 这个动作（这一轮的计划提交）。

### Code review：代码审阅

- **本地改动**：`/plannotator-review` 抓当前未提交的改动；`plannotator review` 还能用 `--base`、`--diff-type` 选别的比较范围（since-base、staged、unstaged、last-commit 等）。
- **PR / MR**：`/plannotator-review <github-pr-url>`、`<gitlab-mr-url>`；命令行还认 Bitbucket Cloud、Forgejo / Gitea 的 PR URL。
- **不只 git**：README 列的是 Git、GitButler、Jujutsu（`jj`）、Perforce（`p4`），再加 GitHub 和 GitLab。
- **操作**：在 diff 上逐行批注、stage / unstage 文件；Send feedback 把反馈送回会话，Approve 发送 "LGTM"。
- **Guided review**：在代码审阅里按 **Guide**（`Cmd/Ctrl+Shift+G`），Agent 会把 diff 切成章节——最重要的改动在前，然后是它的影响，最后是胶水代码。每章左边是短概览，右边是可批注的真实 diff。

### Annotate：批注任意文档

```text
/plannotator-annotate README.md                  # 本地 Markdown
/plannotator-annotate src/                       # 文件夹里挑文件
/plannotator-annotate https://docs.rs/...        # 任意 URL
/plannotator-annotate report.html --render-html  # HTML 按原样渲染
/plannotator-last                                # Agent 的最后一条回复
```

- **实时网站也能批**：`plannotator annotate http://localhost:5173` 通过本地代理打开你本机跑着的网站——你在真实页面上批注，热重载照常工作。
- 适合的场合：让 Agent 生成的 HTML 原型、报告、spec、README 先过一遍人的眼睛。

### Inbox：决定收件箱

README 上挂着 "NEW" 标签的那块：**一个决定收件箱**，补的是你和多 Agent 协作之间的审阅层。

```bash
plannotator inbox
```

- Agent 把消息、问题、文件、guided review 留在 Inbox 里；你用一次点击回答问题、批注文件，按 Send 送回去。
- **不等会话**：没有任何东西会为了让 Agent 等人而把会话挂住——Agent 发完就走，你的回复作为它的下一轮输入回来。
- **怎么接**：Claude Code、Pi、OpenCode 通过插件接；其它 Agent 走 MCP：`plannotator inbox mcp`。

## 一次计划审阅的流程

README 里的原文流程：

```text
Agent calls ExitPlanMode
  -> PermissionRequest hook fires
  -> Local server reads plan from hook input
  -> Browser opens with review UI
  -> You annotate and approve/deny
  -> Approve: agent proceeds
  -> Deny: structured feedback sent to agent
  -> Agent revises, plan diff shows what changed
```

画成时序图：

```mermaid
sequenceDiagram
    participant A as Claude Code
    participant P as plannotator CLI
    participant B as 浏览器
    A->>P: ExitPlanMode（计划 Markdown）
    Note over P: PermissionRequest hook 触发<br/>从 stdin 读到计划
    P->>B: 打开 http://localhost:端口
    B->>B: 批注，选 Approve 或 Request changes
    B-->>P: 决定 + 批注
    P-->>A: 通过：继续；打回：结构化反馈
    Note over A: Agent 修改后再提交，出现 Plan Diff
```

不用插件、想手动接 Claude Code 的 hook 的话，`~/.claude/settings.json` 里是这么一段：

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "ExitPlanMode",
        "hooks": [
          {
            "type": "command",
            "command": "plannotator",
            "timeout": 345600
          }
        ]
      }
    ]
  }
}
```

`timeout` 是 345600 秒（4 天）——这段时间是留给人看计划的。

### 非阻塞的 Claude Code mod

在交互式终端里，Claude Code 2.1.287 起默认启用 **Plannotator mod**（用 `PLANNOTATOR_CLAUDE_MOD=0` 或配置里的 `claudeCodeMod: false` 关掉）：

- 计划审阅、`/plannotator-review`、`/plannotator-annotate`、`/plannotator-last` 都**不让 Claude 干等**：Claude 结束这一轮，你的决定稍后作为一条消息回到会话；
- 改版会更新同一个标签页；你 Approve 之后，Claude 会再调一次 `ExitPlanMode`，然后按你批准的那份计划文本开工；
- Claude 也可以通过 `plannotator` 工具自己打开界面；审阅里的 Ask AI 由当前这个 Claude 会话来回答（"Ask this session"）。

旧版 Claude Code、`claude -p` 和 SDK 运行仍走前面的经典 hook——那种模式里 Claude 会一直等到你做完决定。

## 安装与上手

一条脚本包办二进制和 Agent 配置：

```bash
# macOS / Linux / WSL
curl -fsSL https://plannotator.ai/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://plannotator.ai/install.ps1 | iex
```

安装脚本会从 GitHub Releases 下载二进制，自动检测你装了哪些 Agent，再给每个 Agent 写入 hook、skill 和斜杠命令。想只装二进制（到 `~/.local/bin`，不碰任何 Agent 配置），加 `--minimal`：

```bash
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --minimal
```

Claude Code 用户也可以用插件市场：

```text
/plugin marketplace add backnotprop/plannotator
/plugin install plannotator@plannotator
```

装完重启 Claude Code。其它 Agent 的步骤各不相同：Codex 什么都不用做（走实验性的 `Stop` hook），OpenCode 在 `opencode.json` 里加插件条目，Pi 是 `pi install npm:@plannotator/pi-extension`……README 给每个 Agent 都写了单独一行。

装好以后先试三条：

```text
/plannotator-last                   # 批注 Agent 的上一条回复
/plannotator-review                 # 像看 PR 一样看当前 diff
/plannotator-annotate report.html   # 批注任意文件
```

我这边的版本确认（macOS arm64 的发布二进制）：

```console
$ plannotator --version
plannotator 0.29.49
```

命令行还有几个常用入口：

| 命令 | 作用 |
|---|---|
| `plannotator sessions` | 列出活着的会话，`--open 1` 在浏览器里重新打开 |
| `plannotator archive` | 只读浏览存下来的计划决定 |
| `plannotator data-dir` | 打印数据目录（默认 `~/.plannotator`） |
| `plannotator uninstall` | 卸载：默认保留你的计划、历史、草稿；`--purge` 连本地数据一起清 |

## 架构：一个本地 server 加一排 Agent 插件

仓库是一个 Bun + TypeScript 的 monorepo：`apps/` 下 29 个目录，`packages/` 下 15 个。

```mermaid
flowchart LR
    subgraph Agents["apps/ 里的 Agent 集成"]
        A1["hook（Claude Code）"]
        A2["codex、gemini、copilot…"]
        A3["opencode-plugin、amp-plugin…"]
    end
    subgraph Core["packages/server"]
        S1["startPlannotatorServer()"]
        S2["startReviewServer()"]
        S3["startAnnotateServer()"]
        S4["startInboxServer()"]
    end
    UI["packages/ui / editor / review-editor<br/>React 19 + Tailwind 4"]
    Agents --> Core
    Core --> UI
    UI -->|"决定与批注"| Core
```

几个值得一看的设计：

- **每个 Agent 一个 app**：Claude Code 是 `apps/hook`（里面的 `hooks/mod/` 就是那个非阻塞 mod），OpenCode、Amp、Droid、Pi、ZCode、Gemini、Copilot 各有各的目录。`packages/server` 是共享的四个 server：`startPlannotatorServer()`、`startReviewServer()`、`startAnnotateServer()`、`startInboxServer()`。
- **前端是 React 19 + Tailwind 4，构建成单文件 HTML 再嵌进二进制**：`packages/ui` 是共享组件和主题，`packages/editor` 是计划审阅应用，`packages/review-editor` 是代码审阅应用。最终的 `plannotator` 是 `bun build --compile` 出来的单文件可执行程序，v0.29.49 的 darwin-arm64 二进制 196.6 MB（`tar.xz` 68.8 MB）。
- **设置存在 cookie 里，不是 localStorage**：README 特意写了一句，因为每次 hook 调用都跑在随机端口上。
- **数据在本机 `~/.plannotator`**：plans、历史、草稿、配置都在这里；可用 `PLANNOTATOR_DATA_DIR` 搬走，`plannotator data-dir` 打印实际目录。
- **远程模式**：SSH 会话自动切到固定端口 `19432`；也可以 `PLANNOTATOR_REMOTE=1` 加 `PLANNOTATOR_PORT` 手动指定。

## 分享、集成与安全

**把一个计划分享成链接**：队友打开链接批注，你再把反馈导入给自己的 Agent。小的分享内容直接放在链接里；大的先加密再上传，7 天后过期。**拿到完整链接的人都能读**；不想用就 `PLANNOTATOR_SHARE=disabled`。

**集成**：

- **VS Code 扩展**：在编辑器标签里打开计划、行内看 diff、在 gutter 上加批注（VS Code Marketplace）。
- **Obsidian**：把批准的计划存进 vault，带 YAML frontmatter、按计划标题打标签、带 backlinks。
- **Bear / Notion**：把计划存成笔记 / Markdown 子页面（Notion 需要 `NOTION_TOKEN`）。
- **GitHub / GitLab**：直接喂 PR / MR 链接给 `/plannotator-review`。

**安全与隐私**：

- 每个 release 的二进制都有 SHA-256 sidecar；从 v0.17.2 起有 SLSA build provenance 证明；release 流程还会生成 CycloneDX SBOM、用 Grype 扫一遍。安装脚本加 `--verify-attestation` 可以在安装时验证，或者配置里写 `{"verifyAttestation": true}`。
- 我核对了 v0.29.49 的 `plannotator-darwin-arm64.sha256` 和下载文件，哈希一致。
- **每日 ping**：每个用到的工具每天向 `ping.plannotator.ai/ping` 发一次匿名汇报（一台电脑一天最多五次），`apps/telemetry/README.md` 里写明了字段：`{"version":"X.Y.Z","age_week":N,"tool":"plan","first":0|1}`。`NO_ANON_PING` 关掉它，`DO_NOT_TRACK` 关掉匿名用量统计。
- **远程模式要当心**：README 原话——远程模式下 server 监听所有网卡（`0.0.0.0`）且没有登录，能碰到这个端口的人都能用，即使用了 SSH 隧道也一样。不要把端口暴露给不信任的网络。

## 限制与边界

1. **它管审阅，不管正确性。** 批注写得再仔细，也不是测试、不是 proof、不是安全网；它只是把「人要看的东西」放到了更好看的地方。
2. **每个 Agent 的支持程度不一样。** Droid 目前只有命令、还没有计划拦截；Codex 的计划审阅走实验性的 `Stop` hook；Amp 需要手动把插件文件拷到配置目录。README 里每个 Agent 的说明都值得先读一遍。
3. **要往你的 Agent 配置里写东西。** hook、skill、斜杠命令都会装进各家的目录；虽然提供了 `plannotator uninstall`（默认保留本地数据），但「装了什么、留在哪」在卸载说明里占了很长一段。
4. **远程模式的安全边界。** 见上一节：`0.0.0.0` 加无登录。
5. **迭代很快。** v0.29.45 到 v0.29.49 是 4 天里连发的 5 个版本；协议、UI 和行为都会变，别把它当强依赖的基础设施。
6. **团队协作是另算的。** Workspaces 还在 waitlist；分享链接是轻量做法。
7. **AI 功能可以关。** `PLANNOTATOR_AI=disabled` 会关掉 Ask AI、Review Agents 和 Guided Review。

## 总结

Plannotator 不试图让 Agent 更聪明。它补的是另一个方向：**当 Agent 能一口气写完计划和 diff，人怎么跟上。**

它把审阅从终端里拎出来，做成一块浏览器里的界面：划一段、写一句、打回、看第二版差在哪；再通过插件和 hook，把这份批注原样送回 Agent 的会话。从 Claude Code 的计划审阅起步，一年时间扩成了 11 个编程 Agent 的接入面，加上代码审阅、文档批注和一个多 Agent 的决定收件箱。

如果你每天在 Claude Code、Codex 或 OpenCode 里点「Approve plan」，值得花十分钟装上试试——至少下一次打回计划时，你的意见会落在它该落的那一行旁边。

> 官方仓库：[https://github.com/backnotprop/plannotator](https://github.com/backnotprop/plannotator)
> 官网 / 文档：[https://plannotator.ai](https://plannotator.ai) · [docs.plannotator.ai](https://docs.plannotator.ai)

**相关阅读：**

- [T3 Code：给 Claude Code 和 Codex 装一个随时在线的驾驶舱](t3code-guide.md)
- [Planning with Files：给 AI Agent 装上"外存"，让它不再失忆](planning-with-files-guide.md)
- [Compound Engineering：让每一次提交都为下一次铺路](compound-engineering-guide.md)

## 参考资料

- [backnotprop/plannotator](https://github.com/backnotprop/plannotator)
- [Plannotator README](https://github.com/backnotprop/plannotator/blob/main/README.md)
- [Plannotator 文档](https://docs.plannotator.ai)
- [安装说明](https://docs.plannotator.ai/open-source/start/installation)
- [Code Review](https://plannotator.ai/code-review)
- [Plannotator Inbox](https://plannotator.ai/inbox/)
- [分享怎么工作](https://docs.plannotator.ai/open-source/workflows/sharing)
- [Claude Code 插件 README](https://github.com/backnotprop/plannotator/blob/main/apps/hook/README.md)
- [仓库结构说明](https://github.com/backnotprop/plannotator/blob/main/docs/agent-guides/project-and-development.md)
- [Daily ping 的字段](https://github.com/backnotprop/plannotator/blob/main/apps/telemetry/README.md)
