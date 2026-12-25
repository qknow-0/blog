# （十三）安全模型与信任边界：ownership 检查器还在早期，密码学未经审计

> 本文基于 anomalyco/blood 仓库快照 f722a84（2026-12-24）的 `.github/SECURITY.md`、`docs/blood-defaults.md`、`docs/guide/packages.md`，以及 Blood 0.0.22 官方 macOS arm64 发行包在本机的实测（macOS 27.3 / Apple Silicon）。
> 系列：Blood 系列（13/14）· 安全与信任边界。

谈一门新语言的安全，最容易犯的错是只看它宣传的卖点：所有权检查、无 `unsafe`、能力授权——听起来很安心。但安全是一个**边界清单**：哪些东西被检查了、哪些东西是信任基、哪些组件还没审计、哪些承诺只是运行时检查而不是证明。

Blood 的 `SECURITY.md` 写得相当坦白。这一篇按它的「保护什么、不保护什么」逐条拆，配上我们做的一个 `caps` 拦截实测，以及 `SecureMap`、合同和模型检查能保证到哪一步。

## 目录

- [安全政策与报告方式](#安全政策与报告方式)
- [它保护什么、不保护什么](#它保护什么不保护什么)
- [能力与授权的边界](#能力与授权的边界)
- [哈希表与不可信键](#哈希表与不可信键)
- [密码学与 TLS 未审计清单](#密码学与-tls-未审计清单)
- [合同与证明的边界](#合同与证明的边界)
- [构建产物与缓存](#构建产物与缓存)
- [一张图总结](#一张图总结)

## 安全政策与报告方式

- **报告方式**：通过 GitHub Security Advisories 私下报告（`anomalyco/blood/security/advisories/new`）——**不要开公开 issue**。
- 报告里要带：组件和版本（`blood --version` 或 `<tool> --version` / commit）、操作系统与架构、最小复现程序、攻击者能做什么。
- 流程：确认 → 一起修复 → 约定公开时间；**只有最新发行版和 `dev` 分支会收到修复**。
- **范围**（原文列出）：
  - 编译器：编译出的代码破坏内存安全、漏报所有权或 `needs` 错误、绕过 `caps` 或 `ffi` 检查、在不可信源码上崩溃；
  - 标准库与包：内存安全 bug、密码学/TLS/证书验证/不可信输入解析错误、原生绑定；
  - `apps/` 下的命令行工具、下载与安装器、Homebrew 和 AUR 包；
  - 构建与发布工具：让不可信代码碰到发布凭证或改动已发布文件。

## 它保护什么、不保护什么

`SECURITY.md` 的「What Blood does and doesn't protect」是这一篇的骨架，逐条翻译并加上我们的理解：

| 主题 | 它保证/声称 | 边界与注意 |
|---|---|---|
| **内存安全** | 不安全的内存操作需要 `std.Unsafe`；只有 `std`、编译器，以及声明了 `ffi` 的**本地**包可以用 | 从外部拉取的包**即使 `allow_ffi` 也不能用** `std.Unsafe`；安全仍依赖编译器、运行时、`std`、LLVM 和链接的原生代码 |
| **已知缺口** | — | 所有权检查器仍是早期 pre-alpha，**会接受一些不安全程序**。如果安全代码崩溃或破坏内存，请私下报告 |
| **原生代码是可信的** | 编译器拒绝拉来的包索要宿主服务（文件/网络）或没授权的原生代码 | 你自己工作区里的 `caps`，只有该包自己的 `package.blood` 也写了才生效；而且**不限调用方传入的服务**（下节实测）；`allow_ffi: true` 让包以程序全部权限运行原生代码——**不是沙箱**。未经许可运行原生代码或注册回调算漏洞 |
| **构建缓存** | `blood new` 把 `.blood/` 排除出 Git | 不要用不信任仓库自带的 `.blood/`；删掉让它重建 |
| **合同** | `requires` / `ensures` 在程序运行时检查 | **不是证明**（见下文） |
| **哈希表** | — | `std.Map` 哈希可预测；不可信键用 `std.SecureMap` |
| **Windows** | 实验性支持 | 整个 0.x 都是 |
| **命令日志** | `~/.blood/calls.jsonl` 默认关闭，除非设置 `BLOOD_CALLS`；Blood 从不把它发到任何地方 | 开启后会记录 Blood 的参数、路径、耗时、测试失败、主机名和 agent 会话 ID——知道自己在记录什么 |

再加上 README 和 `SKILL.md` 反复强调的：**密码学和 TLS 未审计，不要在生产使用**。

注意最后一行里「命令日志」的粒度：主机名、agent 会话 ID、测试失败都在里面。它不是「遥测」，但开启之前要清楚这是本地的完整使用记录。

## 能力与授权的边界

第（十一）篇从使用角度看了 `caps` / `grants`；这一篇从安全边界看，**哪些东西 `caps` 管、哪些不管**。我们做了两个最小实验（`capsdemo` 项目，`package.blood` 写 `caps: []`）。

### 实验一：`main` 自己 `needs` 一个未授权能力

```blood
namespace capsdemo

pub fn home() -> str needs { std.sys.Env } {
    std.sys.Env.var("HOME") ?? ""
}

pub fn main() -> u8 needs { std.sys.Env } {
    let _ = home()
    0
}
```

```text
[check] rejected service_wiring: cannot provide `std.sys.Env`: package does not declare capability `.Env` (capsdemo.main) at main.blood:8:5 (expr 0)
 --> main.blood:8:5
  |
8 |     let _ = home()
9 |     0
  hint: add the missing capability to `caps: [...]` in `package.blood`, or provide only the needed layers
error: 1 definition(s) refused
```

`caps: []` 的包，`main` 不能自己把 `std.sys.Env` 接起来。改成 `Stdio` 也一样：

```text
[check] rejected service_wiring: cannot provide `std.sys.Stdio`: package does not declare capability `.Stdio` (capsdemo.main) at main.blood:3:45 (expr 0)
```

### 实验二：只有辅助函数 `needs`，`main` 不声明

把 `main` 改成不 `needs { std.sys.Env }`、只调用 `home()`（`home` 仍写 `needs { std.sys.Env }`），`blood check` 结果是 **`ok: check`**。因为：

> `caps` 限制的是这个包自己的代码可以 `provide` 什么、它的 `main` 可以 `needs` 什么，以及你可以授予依赖什么。**它不限制调用方传进来的服务。**

`package.blood` 的注释/指南原话是：「And `caps` doesn't limit what a caller passes in: a function with `needs { std.sys.Env }` can read the environment even if its package has `caps: []`.」

这不是 bug，而是分层设计的自然结果——`caps` 管的是「包作为根（`main`）或作为提供者能做什么」，**不是**对函数调用的沙箱。安全含义要看清：

- 如果你写一个库（`needs { std.sys.Fs }` 之类的函数），它不会因为你声明 `caps: []` 就被禁止被调用——**权限属于调用方/根**；
- 想限制一个包，要针对它自己的 `main` / `provide` 和授予它的依赖来限制，同时了解「调用方传进来的服务」不在限制范围内；
- **拉取的包**（非工作区）检查更严：任何需要宿主服务的 `main`、任何 `provide { 宿主层 }` 的 `main` 都会被拒；能力必须由根包在 `Dep { caps }` / `Grant` 里显式授予。

### 拉取包的授权细节

- **直接依赖**：`Dep { caps: [...] }` 是它能拿到的上限，它自己的 manifest 只能要得更少。
- **间接依赖**：如果它要能力，根包需要 `Grant { via: ["http", "tls"], caps: [.Fs] }` 这样从你添加的包开始的 `via` 链授权；只有**根包**的 grants 生效，拉取包里的 grants 不算数，它的 `test_deps` 也不会被拉取。
- **FFI 与回调**：`allow_ffi: true`（在 `Dep` 或 `Grant` 上）让原生代码以程序全部权限运行——**不是 sandbox**；`ffi.symbols` 列出要链接的符号（精确名或结尾 `*`），加之前先读；`allow_callbacks` 逐个列名字才允许 `@export` / `@c_fn` 回调。
- **锁文件**：`package.lock` 固定每个拉取包的 commit 与内容 `blake3` 摘要；不匹配的条目被拒。包的内容从只读的每用户缓存读取（0.0.22 的实测行为见第（十一）篇）。
- **版本对齐**：`.Blood` 包跟随编译器的 `vX.Y.Z` 标签；发布前想试新包，`BLOOD_PKG_OFFICIAL_REPO` 指向另一个仓库——别在生产构建里长期保留这种重定向。

## 哈希表与不可信键

`std.Map`、`std.Set`、`std.OrderedMap` 的哈希没有随机种子：快、顺序可复现、编译期可用，但**能控制键的人能挑碰撞让查找退化成线性扫描**。指南的措辞很直白：「不要把不可信键放进这些表。」

替代方案有三个，按场景选：

1. **`std.SecureMap<K, V>`**：SipHash-1-3 + 随机键，`needs { std.sys.Random } fails { std.sys.IoError }`；`K` 要求 `Eq + SipHash`。
2. **`std.BTreeMap` / `std.BTreeSet`**：哈希无关的有序树；适合 `caps: []` 的包（不能碰 `Random`）——指南建议在 `caps: []` 里优先用它，而不是固定密钥的 `SecureMap.with_key(key)`（那只给测试和编译期代码用）。
3. **不放表**：`pkg/http` 不把请求头放 map，而是按序扫描并限制数量（HTTP/1.1 默认 32 个，除非调高 `ConnLimits.max_headers`）。

`SecureMap` 的实测（`provide { std.sys.Random.Fixed }` 让随机源可重复）：

```blood
test "untrusted keys go in a SecureMap" {
    provide { std.sys.Random.Fixed } {
        let m = std.SecureMap.new<str, u64>()?
        m.insert("alice", 1)
        m.insert("bob", 2)
        assert m.get("alice")? == 1
        assert m.len() == 2
    }
}
```

```text
hello.secure.untrusted keys go in a SecureMap (depth 0, Direct) native
  pass cases=1
()

ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```

注意 `Random.Fixed` 只适合测试——生产里的 `SecureMap` 需要真正的随机源（`std.sys.Random.Live`），否则随机密钥可预测，保护就失效了。

## 密码学与 TLS 未审计清单

`SECURITY.md` 列出的名单（“early pre-alpha, and nobody independent has audited them”）：

- `std.crypto`（以及 `std.hash` 里的 BLAKE3）
- `pkg/bls`、`pkg/jwt`、`pkg/kzg`、`pkg/merkle`、`pkg/secp256k1`
- `pkg/tls`、`pkg/tls/io`、`pkg/http/tls`（以及依赖它们的 `pkg/http` WebSocket 握手、`pkg/quic` 等）

它们的 API 会变；**不要用于生产**。生产服务器把 TLS 放在前面用 Caddy、nginx、HAProxy 或 Cloudflare，或者链接经过审计的原生库。

TLS 实现的已知边界（README `blood-defaults.md` 与 `SECURITY.md`）：

- **只有 TLS 1.3**；
- **不检查证书吊销**；
- CI 会跑**常数时间检查**和**已知测试向量**，但「这不是审计，而且有缺口」：
  - `arm64` 没有动态常数时间测试，硬件加速代码可能也拿不到；
  - `--dev` 构建**没有常数时间测试**——**绝不要在 `--dev` 构建里用真实密钥**；
  - Argon2 不在这些检查里。
- 更细的覆盖清单在 `pkg/tls/README.md#ci-verification-coverage`、`std/crypto/README.md` 的限制、以及给审计者的 `pkg/tls/tls-audit-onboarding.md`。

一个务实的判断：如果你今天的项目需要密码学或 TLS，**把 Blood 放在不需要自己碰密钥和证书的位置**——它适合做内部工具、实验、学习；不适合做证书终止点、签名服务或密钥管理。

## 合同与证明的边界

`requires` / `ensures` 是运行时合同（第（四）篇）：

- 违反 `requires` → `RequiresViolation`，怪调用方并指出调用点；违反 `ensures` → `EnsuresViolation`，怪被调函数；`fail` 时跳过 `ensures`；
- 无符号字面量的简单违约可能在编译期静态拒绝（`contract_violation_static`）；
- 它们会喂给边界证明器（bounds prover）和 LLVM 优化器消除冗余检查；
- **但 SECURITY.md 明写：它们是运行时检查，不是证明。**

`pkg/verify` 的模型检查也不等于全程序证明：

- `Proof.Proved` 的意思是在**这个有限模型**里穷举了所有可达状态，且安全不变量（`check`）、死锁、非法动作都满足；
- `Bounded` 是触到 `MaxStates`/`MaxDepth` 提前停了——**永远不是证明**；`Sampled` 是随机试验通过，只是证据；`Unknown` 是预算超限/回放漂移等无结论；`Violated` 才带见证；
- 模型本身是代码（`Model` 实现），**模型写错了，证出来的东西就没有意义**——所以要用 `verify.breaks(mutant, proof, .{})` 做变异门禁，确认注入的 bug 会被抓到；
- 它证的是模型的行为，不是编译器、运行时或真实硬件的正确性。

**可信基**（Trusted Computing Base）的清单：

- 编译器的正确性（包括所有权检查器——它还有已知缺口）；
- LLVM、Clang、链接器；
- `std` 和它依赖的原生代码；
- 任何通过 `allow_ffi` 链接的 C/ObjC 代码；
- 操作系统内核与硬件；
- 如果用了 `std.crypto` / TLS：那些**未经审计**的实现。

## 构建产物与缓存

- **不要信任随仓库附带的 `.blood/`**。SECURITY.md 的建议是：不信任来源的仓库，删掉 `.blood/` 再让 Blood 重建。`blood new` 生成的 `.gitignore` 已经把 `.blood/` 排除（我们看过的 `hello` 项目确实如此）。
- **发行包校验**：官方归档用 SHA-256 校验；`.github/release/seed.json` 固定每个平台的摘要；安装器负责原子暂存与校验（第（一）篇我们实际跑过 `shasum -a 256 -c`，结果是 `OK`）。`blood update` 用 `curl` 或 `gh` 下载，**不走 `pkg/tls`**，所以升级路径不依赖未审计的 TLS 实现。
- **标准库预编译包**：`std-store` 随 `blood` 一起发；`BLOOD_STD_STORE=0`（或 `off`/`none`/空）禁用挂载，显式给出非法路径是 **fail closed**（失败而不是悄悄回退）。`blood build --std-store DIR` 可以把一份 std 构进空目录，再在别处用 `BLOOD_STD_STORE=DIR` 挂载（用于测试 `std/` 改动）。
- **构建配置**：不要从不可信仓库里继承它的 `package.blood` 里没读过的 `deps` / `allow_ffi` / `grants`；`blood pkg add` 的「authority approval required」就是让你逐条看这些。
- **命令日志**：前面提过，`~/.blood/calls.jsonl` 默认关闭；`BLOOD_CALLS` 开启后本地记录参数、路径、耗时、测试失败、主机名、agent 会话 ID，不发送到任何地方。

### 发布流程本身的安全属性

从 `docs/releasing.md` 和 `AGENTS.md` 能看到几个设计：

- 发布工作流只从 `dev` 或 `production` 跑，**不改已经发布过的文件**（发错就发新版本或 `promote` 回滚）；
- 编译器版本号只有一个来源（`compiler/ir/version.blood`），tag 是 `v<version>`；`compiler-release.yml` 发布前会检查 commit 的 `.github/workflows/` 和默认分支一致——防止从旧分支带上被改过的 workflow；
- 每个版本只能发布一次；Windows 通过 3 阶段 `B2 == B3` 冷启动自举验证；
- 安全范围明确包含「构建与发布工具」，因为拿到发布凭证或改动已发布文件就是攻击面。

## 一张图总结

```mermaid
flowchart TD
    A["本包 .blood 与 main 的 provide"] --> H["std.sys.Host：Fs Net Env Stdio Clock Random"]
    C["拉取的包 Dep caps"] -->|"只能拿被授予的能力"| H
    D["间接依赖 Grant via 链"] -->|"根包逐条授权"| H
    E["allow_ffi 原生代码"] -->|"全权运行，不是沙箱"| OS["操作系统"]
    H --> OS
    U["std.Unsafe"] -->|"仅 std / compiler / 本地 ffi 包"| OS
    T["可信基：编译器 + std + LLVM + 链接的原生代码"] -.-> A
    T -.-> C
    W["未审计：std.crypto / BLAKE3 / tls / jwt / bls / kzg / merkle / secp256k1"] -.->|"不要用于生产"| H
```

上线前的自查清单（照着 SECURITY.md 问自己）：

- [ ] 我用的 Blood 是最新发行版或 `dev` 吗？生产 TLS 是否由经过审计的反向代理或原生库终止？
- [ ] 我读了自己和依赖的 `package.blood` 吗？`caps`、`grants`、`allow_ffi`、`allow_callbacks` 每一项都说得出来源吗？
- [ ] `package.lock` 固定了 commit 和内容摘要吗？安装/升级时校验 SHA-256 了吗？
- [ ] 不可信键（HTTP 头、查询串、文件名、用户输入）有没有进 `Map`/`Set`？有没有用 `SecureMap` 或 `BTreeMap`？
- [ ] 我有没有把 `requires`/`ensures` 或 `Proof.Proved` 当成「不会有 bug」的保证？有没有测过恶意输入和边界？
- [ ] 我有没有信任随仓库带来的 `.blood/`？有没有在 `--dev` 构建里使用真实密钥？
- [ ] 涉及的加密算法（`std.crypto`、BLAKE3、`tls`、`jwt` 等）是否还在「未审计」清单上？

下一篇是整个系列的收尾：把 Blood 的设计取舍、仓库工程文化、与 Rust/Zig/Go 的对照、学习路线和「我该不该用」放在一起——[（十四）设计取舍、现状与学习路线](14-design-tradeoffs-and-state.md)。
