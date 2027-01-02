# SteamPlus 开发者生态愿景与共建蓝图（2027–2028）

> **文档性质**：长期生态愿景与差距分析（短期执行项见 [`ROADMAP.md`](./ROADMAP.md)）
> **制定与更新日期**：2027-01-02
> **官网展示页**：<https://steamplus.cn/vision/>
> **公开对标范围**：MCP 官方生态与 SDK、Agent Skills 开放规范、npm 可信发布（provenance）与 GitHub Releases / Actions、`llms.txt` 上下文约定、主流开源开发者社区与公开工程平台的公开实践。
>
> **诚实声明**：现状基线来自 2027-01-02 的公开仓库、公开 API 与公开网页实测。当日已有一批从 0 到 1 的开发者基础设施完成开源发布（CLI、模板、发布 Action、API/DOM 知识库、首批 8 个可用 Skills 与 5 个域/开发向 MCP 包，详见 **§3.3**），SteamLive 开放 API 公网网关 <https://api.steamvault.cn>（含 `/docs` 与 `/healthz`）已上线 HTTPS 并通过公网验收。文中仍标注「**规划中**」「**愿景目标**」的能力均**尚未上线**；同时注意：公共远程托管 MCP 入口与 npm registry 的 `@steamplus-kit` 包上架**目前均尚未上线**（相关包现通过 GitHub Release `.tgz` 分发）；`steamkit.cn` 机器投稿接口（[`steamkit-market-api`](https://github.com/steamplus-kit/steamkit-market-api)）源码已开源并挂载生产（`/api/dev` 已实测鉴权拦截），但**所有投稿一律进入人工待审核队列**（需开发者 Bearer Token，绝不免审自动上架）。

---

## 目录

- [1. 为什么要做开发生态](#1-为什么要做开发生态)
- [2. 公开生态对标](#2-公开生态对标)
- [3. 现状家底与七大差距](#3-现状家底与七大差距)
- [4. 总体愿景与目标生态架构](#4-总体愿景与目标生态架构)
- [5. 0→1 开发者旅程](#5-01-开发者旅程)
- [6. MCP Server 矩阵](#6-mcp-server-矩阵)
- [7. Skills 与 Specs 矩阵](#7-skills-与-specs-矩阵)
- [8. 七大应用形态与双站协同](#8-七大应用形态与双站协同)
- [9. 发布流水线与可信安全](#9-发布流水线与可信安全)
- [10. 激励与社区飞轮](#10-激励与社区飞轮)
- [11. 三阶段路线图与北极星指标](#11-三阶段路线图与北极星指标)
- [12. 治理机制与风险应对](#12-治理机制与风险应对)
- [13. 结语](#13-结语)
- [附录：公开参考与数据来源](#附录公开参考与数据来源)

---

## 1. 为什么要做开发生态

### 1.1 我们已经证明「能造产品」，但还没证明「别人能跟着造」

截至 2027-01-02，SteamPlus / SteamKit 家族已有扎实的公开资产：

- **GitHub 侧**：`steamplus-kit` 组织现有 **40 个公开仓库**（2027-01-02 GitHub API 实测，其中当日新增 12 个开发者工具链与 AI 资产公开仓），覆盖 MV3 浏览器扩展（`SteamPlus-Crx`）、用户脚本合集（`steam-scriptcat-scripts`）、三语言统一数据 SDK（`steam-sdk`，TS/Go/Python）、只读 MCP Server（`steam-mcp-server`，10 个工具 + Bridge 模式）与新增的 `spx` CLI、`steam-context`、`steamplus-skills`、`steam-mcp-suite`、`steamlive-api`、`steamkit-market-api` 等开源底座。
- **社区侧**：`steamkit.cn` 已上架 **43 款脚本**、**17 款在线工具**、**3 款旗舰应用**，累计展示安装量 **21,000+**，有 **8 位入驻作者**，并上线了投稿中心、作者主页、创作脉冲、权限说明与交互演示。
- **外部标杆信号**：外部作者独立完成桌面应用 SteamFolio（自带 10 工具 MCP Server），证明独立开发者完全有能力做出高完成度产品并与平台共生。

但供给结构仍有三个隐患：

1. **作者集中度高**：43 款脚本中头部两位作者合计贡献近 70%，抗风险能力弱。
2. **供给依赖手工接力**：写脚本 → 传脚本猫 → 填表投稿 → 人工审核 → QQ 群沟通；独立工具与 MCP 缺少统一的脚手架、测试、打包与发布通道。
3. **AI 原生开发资产缺位**：越来越多作品由 Cursor、Claude Code、WorkBuddy、CodeBuddy、通义灵码等编码 Agent 协助完成。缺少官方 Skills / Specs 与开发向 MCP，AI 会反复踩 DOM 改版、跨域、429 限流与手续费计算错误。

### 1.2 核心判断

> **生机勃勃的生态，标志不是官方仓库有多少个，而是外部开发者有多少人、外部作品占比有多高、新人从想法到上架有多快。**

成熟生态普遍闭环跑通 **8 个环节**：

`学会 → 造出 → 测准 → 打包 → 上架 → 被看见被安装 → 获得荣誉/流量/回报 → 愿意继续做并拉朋友进来`

把这条链串起来的关键，不是堆叠孤立脚本，而是**资产规范、注册表、CLI、CI 制品、资源广场与 AI 安装指令**共同构成的生产与分发流水线。这正是 SteamPlus 当前最缺的一层。

---

## 2. 公开生态对标

### 2.1 多源公开实践对标矩阵

本节只引用公开可验证的生态机制，不引用任何非公开系统或私有部署信息：

| 公开生态 / 标准 | 公开可观察的核心机制 | 对 SteamPlus 的直接启示 |
| :--- | :--- | :--- |
| **MCP 官方生态**（Registry、`modelcontextprotocol.io`、官方 SDK） | 标准 `tools/list` 与 `tools/call` 协议、官方 Registry 元数据、stdio 与 Streamable HTTP 双传输 | MCP 按域拆小（单 Server 8–25 个工具），配套标准配置片段与自动化测试，接入官方 Registry |
| **Agent Skills 开放规范**（`SKILL.md` frontmatter、渐进式披露） | 目录化技能包（`SKILL.md` + `references/` + `scripts/`），按需加载上下文，跨多编码 Agent 通用 | 建统一 `skills/` 目录与 `skill.json` 清单，写给人和 AI 双读的 `SKILL.md` 与 `INSTALL.md` |
| **npm 可信发布与 GitHub Actions / Releases** | Git tag 不可变制品、OIDC provenance 溯源、SHA256 校验、CI 自动打包上传 Release | Source-first 发布：公开 commit + Actions 构建 + 不可变 Release + 校验和，市场卡片由 CI 同步 |
| **`llms.txt` 与机器可读 API 文档**（`llmstxt.org`、OpenAPI） | 为 LLM 提供精简索引与高信号 Markdown 摘要，避免整站 HTML 盲扫 | `steam-context` 输出 API / DOM 字典 + `llms.txt`，把上下文 Token 消耗压到最小 |
| **开源开发者门户与资源社区**（GitHub Topics / Awesome 与主流开源开发者社区） | 资源分类目录、一键复制安装命令、Workshop 实战示例、排行榜与最佳实践专栏 | 开发者门户提供「选 Agent → 复制安装指令」、2h Workshop 与可关联资源卡片的经验文章 |

### 2.2 七个可直接借鉴的机制

1. **Git 仓库即单一事实源 + Registry JSON + CI 自动打包**：资产放标准目录，用 `skills-registry.json` 等清单登记，push 后由 Actions 打包 zip 与 sha256。加一个资产就是提一个目录 + PR。
2. **统一 CLI 把安装、测试、发布做成确定性命令**：`spx skill install <id>` 写入目标 Agent 目录，`spx build` / `spx publish` 输出可复现制品。AI Agent 调用 CLI 远比手工下载解压可靠。
3. **「复制给 AI 的安装指令」**：详情页提供下拉框选目标 Agent（Claude Code / Cursor / WorkBuddy / CodeBuddy 等），一键复制一段自然语言指令，AI 按指引完成下载、解压与 `INSTALL.md` 初始化，不强制先装任何重型平台。
4. **四类资产正交组合**：
   - **Spec（规约）**：约束与标准（DOM、限流、安全、主题令牌），告诉 AI「什么是对的」。
   - **Skill（技能）**：原子化操作知识（`SKILL.md` + 参考 + 脚本），告诉 AI「怎么做」。
   - **MCP Server**：结构化工具与数据接口，让 AI「能查到真数据、调用外部能力」。
   - **场景工作流**：把多个 Skill / Spec / MCP 组合成「PRD → 开发 → 测试 → 上架」的分步任务链。
5. **内容、资源与荣誉连成环**：最佳实践文章可关联具体 Skill / MCP 卡片，读者看完一键装走文中工具；排行榜按多维度与多时间窗展示，给新作者专门的「本周新秀」曝光位。
6. **Harness Engineering（驾驭工程）五要素**：给 AI 的不只是提示词，而是**约束（Constraints）、上下文（Context）、验证（Validation）、修复（Repair）、生命周期（Lifecycle）**——Skill 自带验收脚本与 `evals/`，用自动检查替代祈祷模型一次写对。
7. **离线包与透明分发**：Release 附带 `npm pack` 预编译 `.tgz` 与完整 zip、sha256 校验，适应国内网络波动与离线环境；「本地可跑、权限透明、离线可装」直接回应 Steam 用户最关心的信任问题。

### 2.3 对标但不照搬的边界

| 维度 | 企业级重平台常见形态 | SteamPlus 必须坚持 |
| :--- | :--- | :--- |
| 目标用户 | 企业研发团队、组织审批与私有化 IT | 全球 Steam 玩家、脚本作者、独立开发者、AI 爱好者 |
| 部署哲学 | 私有云、K8s、账号与权限体系前置 | **GitHub 开源 + 本地运行 + 零/轻服务端依赖**；能纯前端就不起后端，能本地 stdio 就不强制云端 |
| 商业模式 | 商业授权 / 平台订阅 | MIT / GPL 开源为主，基础工具免费、作者保留著作权、赞赏 0 抽成 |
| 核心壁垒 | 重型流程与编排平台 | **对 Steam 页面、接口、市场规则与玩家痛点的理解 + 本地信任 + 双站流量入口** |

---

## 3. 现状家底与七大差距

### 3.1 可复用的家底

| 层 | 已有公开资产 | 生态价值 |
| :--- | :--- | :--- |
| 玩家触达 | `SteamPlus-Crx`、`steamkit.cn`（脚本/工具/应用三频道） | 新作品冷启动流量池；高口碑脚本可收编进扩展模块 |
| 数据底座 | `steam-sdk`（TS / Go / Python 各 12 API，退避重试与价格归一）、`steamlive-site` 数据能力 | 开发者不必从零处理价格单位、跨区接口与限流重试 |
| 脚本共享层 | `steam-namespace`（`@require` / `@resource` CDN 分发）、`steam-ai-agent`（页内 ReAct 引擎） | 已有共享库与运行时技能分发雏形，补齐版本 pin 与类型声明即可升级 |
| AI 接口雏形 | `steam-mcp-server`（10 只读工具，stdio + Bridge）、SteamFolio MCP（伙伴作品） | 协议栈与测试链路已打通 |
| 自动化分发 | `steamplus` CLI、Homebrew / Scoop tap、`steamplus-price-action` | 终端分发与 CI 集成已有样板 |
| 投稿安全初筛 | `steamkit.cn/submit`（白名单后缀、防路径穿越、拒符号链接、100MB 上限、验证码与每小时 3 次限频） | 已具备安全初筛意识，远好于从零起步 |

### 3.2 七大差距矩阵（G1–G7）

| 编号 | 差距维度 | 现状与核心痛点 | 公开对标实践 | 不补齐的后果 |
| :--- | :--- | :--- | :--- | :--- |
| **G1** | **开发者工具链缺位** | 现有 `steamplus` 是玩家查价 CLI；写脚本无脚手架、热重载、Mock 测试与统一打包 | 声明式项目清单 + 统一 CLI（init/test/build/publish） | AI 生成后靠人肉调试，发布全靠手工 |
| **G2** | **开发 Skills / Specs 空白** | `saa-skills.json` 是玩家运行时技能，不是教 AI 写代码的规约 | 开放 Agent Skills 目录规范 + 共享 Specs 引用 | AI 写脆弱选择器、乱发请求触发 429、漏算手续费 |
| **G3** | **MCP 少且偏玩家只读** | 通用只读 MCP 仅 1 个 + 伙伴本地 MCP；缺开发向探针、写护栏与托管入口 | MCP 目录化分发 + 配置模板 + stdio / Remote 双传输 | AI 做开发时「眼瞎手短」，作品也难被外部 Agent 调用 |
| **G4** | **数据 API 与上下文开放不足** | Steam 官方接口 CORS / 限流复杂；缺面向开发者的 API Key / 配额 / CORS 标准产品；`steam-namespace` 走 `@main` 分支缓存无版本 pin 与 `.d.ts` | 开放 API（Key + 配额 + CORS + 快照）+ `llms.txt` + SemVer CDN 路径 | 第三方工具稳定性受制于人，开发者不敢长期依赖 |
| **G5** | **分发上架割裂** | 强依赖脚本猫外链，steamkit.cn 详情页缺 GitHub 源码关联；多处重复发布 + 人肉审 | Git 注册表 + 不可变 Release + 市场同步 API + 分级审核 | 作者积累不了 GitHub 口碑，平台缺乏源码可审计性 |
| **G6** | **文档、模板与实战样板断层** | 有 `/products/` 与 `/help/`，缺开发者门户（Quickstart、API 参考、`llms.txt`、Workshop） | 开发者门户 + 模板仓库族 + 2h Workshop 示例 | 新人搜不到「5 分钟写一个 Steam 工具」，第一步流失 |
| **G7** | **激励与治理薄弱** | 有作者页与创作脉冲，缺跨作者排行榜、最佳实践专栏、Bounty 与组织级健康文件 | 多维排行榜 + UGC 专栏 + 社区健康文件 + RFC 流程 | 作者热情一次性消耗，社区停留在少数老面孔 |

> **诊断总结**：核心瓶颈是 **工具链 + 规范技能 + 自动发布** 这条主干未打通；G3（MCP）与 G7（激励）是主干跑通后的放大器。上方表格记录愿景制定时的初始缺口诊断，当日已落地的新进展见下方 §3.3。

### 3.3 从 0 到 1 已交付的开源补短板成果（2027-01-02 已发布）

下列资产均已推送到公开 GitHub 组织 [`steamplus-kit`](https://github.com/steamplus-kit) 并开源（除特别注明外均附经下载校验的 Release 制品）；右列如实写出**尚未上线或仍为占位**的边界。

| 对应缺口 | 已开源发布的资产（可点击核验） | 当前边界与尚未上线部分 |
| :--- | :--- | :--- |
| **G1 / G6** CLI、模板与 CI | 开发者 CLI [`spx`](https://github.com/steamplus-kit/spx)（包名 `@steamplus-kit/spx`，Release [`v0.1.1`](https://github.com/steamplus-kit/spx/releases/tag/v0.1.1)，零外部运行时依赖，8 个子命令 `init/dev/test/lint/build/publish/skill/mcp`）；模板三仓 [`template-userscript`](https://github.com/steamplus-kit/template-userscript)、[`template-webtool`](https://github.com/steamplus-kit/template-webtool)、[`template-mcp`](https://github.com/steamplus-kit/template-mcp)（均已开启 GitHub Template 标记；`spx init --from-github` 也可直接拉取模板仓）；通用发布 Action [`spx-publish-action`](https://github.com/steamplus-kit/spx-publish-action)（支持 `uses: steamplus-kit/spx-publish-action@v1` 与固定版本 `v1.0.2`，CI 已实测通过） | npm registry 尚未上架，`spx` 通过 GitHub Release `.tgz` 安装；`spx` v0.1.1 与当前 Action 默认生成 `market-submission.json` 草稿，原生两步上传集成推进中（不假报上架） |
| **G2** 开发 Skills、Specs 与知识库 | [`steamplus-skills`](https://github.com/steamplus-kit/steamplus-skills)（Release [`v0.1.0`](https://github.com/steamplus-kit/steamplus-skills/releases/tag/v0.1.0)）：6 套共享 Specs（`specs/`）+ 20 个 Skill 目录。**首批 8 个核心 Skill 已完整实现**（`status: ready`，含 `SKILL.md`、`INSTALL.md`、`README.md`、`skill.json`、`references/`、`scripts/`、`evals/cases.json`（各 3 条）并自动打包为 8 个 zip 配 `SHA256SUMS.txt`）；其余 12 个目录已建仓占位（`status: planned`）。机器可读知识库 [`steam-context`](https://github.com/steamplus-kit/steam-context)（Release `v1.0.0`，含 API/DOM 规约、端点与选择器 JSON 字典及 [`llms.txt`](https://raw.githubusercontent.com/steamplus-kit/steam-context/main/llms.txt)，索引 15 个链接实测全部可达） | 其余 12 个 Skill 当前仅为占位骨架（含 `SKILL.md`/`INSTALL.md`/`skill.json` 元信息），不能当作 ready 使用，后续按批次补齐 |
| **G3** MCP 扩容与开发向 MCP | 新建独立公开仓 [`steam-mcp-suite`](https://github.com/steamplus-kit/steam-mcp-suite)（Release [`v0.1.0`](https://github.com/steamplus-kit/steam-mcp-suite/releases/tag/v0.1.0)，原仓 `steam-mcp-server` 未改动），含 5 个零外部依赖、带 `.d.ts` 的包：`@steamplus-kit/mcp-data`（20 只读工具）、`@steamplus-kit/mcp-market`（7 个只读行情/手续费/汇率工具）、`@steamplus-kit/mcp-bridge`（9 个工具，具备 L0/L1/L2 三级写护栏：默认 dry-run、一次性确认令牌、额度上限、熔断与审计）、`@steamplus-kit/mcp-hosted`（20 个工具的自托管 Streamable HTTP 服务，支持 Key 鉴权、RPM/日配额与 CORS 白名单）、`@steamplus-kit/mcp-dev`（8 个离线开发工具：API/DOM 规约检索、URL 与权限审计、`spx` 命令与发布 YAML 生成、限流预算估算） | **公网远程托管 MCP 入口尚未上线**，`mcp-hosted` 当前供用户自部署运行；实时浏览器 DOM 截图探针等高阶在线工具仍在路线图中 |
| **G4** 开放数据 API 与共享库版本化 | 开源 API 网关源码 [`steamlive-api`](https://github.com/steamplus-kit/steamlive-api)（Release [`v0.1.0`](https://github.com/steamplus-kit/steamplive-api/releases/tag/v0.1.0)，MIT，零外部依赖：API Key 仅存哈希摘要、分钟/日/并发三层配额、精确 CORS 白名单、ETag 与快照缓存/陈旧降级、可选 `X-Relay-Token` 上游隔离）。配套部署方案与边缘中转脚本置于**私有部署仓**内部维护。共享库与 SDK：`@steamplus-kit/sdk` 与 `@steamplus-kit/mcp-kit`（仓 [`steamplus-npm`](https://github.com/steamplus-kit/steamplus-npm) Release `v0.1.0`）、`@steamplus-kit/steam-namespace`（仓 [`steam-namespace-dist`](https://github.com/steamplus-kit/steam-namespace-dist) Release `v1.0.0`，附 `.d.ts`、SRI 与 SemVer 锁定清单） | 开放 API 网关 **`https://api.steamvault.cn`** 已上线 HTTPS（6 域 SAN 证书、Key 鉴权、配额、CORS 白名单与 ETag/304 缓存均已公网实测通过，接口文档见 [`/docs`](https://api.steamvault.cn/docs)）；npm registry 的 `@steamplus-kit/*` 系列包尚未上架，现统一通过 GitHub Release `.tgz` 分发 |
| **G5** 机器投稿接口与审核队列 | 机器投稿接口源码 [`steamkit-market-api`](https://github.com/steamplus-kit/steamkit-market-api)：`POST /api/dev/submissions` JSON 建单 + `/:id/artifact` 二进制附件两步上传、按 Token 限流、zip 路径穿越与压缩炸弹校验，另附老版 `spx` 桥接提交脚本 `tools/spx-market-submit.mjs`；`/api/dev` 路由已挂载 `steamkit.cn` 生产（无 Token 请求实测返回 401） | **绝不自动上架**：所有投稿进入现有后台人工待审核队列（`pending_review`）；开发者 Token 需服务端签发（自助申请入口未开放），当前未提供 GitHub Release 打包资产；`spx` v0.1.1 默认仍生成投稿草稿，新版原生集成与 `spx-publish-action` 支持推进中 |

---

## 4. 总体愿景与目标生态架构

### 4.1 愿景与价值主张

- **生态愿景**：**人人皆可造 Steam 工具** —— 让开发者在 AI 助手陪伴下，从一句想法出发，10 分钟跑通原型、1 小时提交上架，让作品同时服务全球玩家与 AI Agent。
- **品牌延续**：坚守 `steamkit.cn` 的「**让工具回归简单，让数据留在本地**」，把本地优先、开源透明作为区别于闭源助手与云端黑盒插件的核心竞争力。
- **三条主张**：
  1. **AI 原生（Build with AI, Built for AI）**：开发资产写给 AI 用（Skills/Specs/MCP），产出的工具也能被 AI 调用。
  2. **本地优先 · 数据不出机器**：默认零上传，网络访问显式声明权限与域名；写操作可解释、可预览、可撤回。
  3. **开源开放 · 一次创作多端生长**：脚本可升级为扩展模块、网页工具、MCP 或桌面应用，署名与 License 全程保留。

### 4.2 双飞轮模型

- **创作者供给飞轮**：AI Skills + 脚手架降低门槛 → 更多外部作者产出作品 → 玩家安装与好评增长 → 排行榜 / 流量 / 赞赏 / Bounty 回报作者 → 作者持续迭代并带来新作者。
- **AI 消费飞轮**：MCP 与技能规范统一 → Claude / Cursor 等助手「会开发 Steam 应用，也会使用 Steam 工具」→ 玩家自然语言驱动 Agent 消费生态服务 → 新需求反哺工具开发。

### 4.3 目标分层架构（L0–L5）

```mermaid
flowchart TB
    subgraph L5["L5 · 社区广场与激励运营"]
      P1["开发者门户 steamplus.cn/developers（规划中）"]
      P2["steamkit.cn 创作者中心升级：OAuth/排行榜/最佳实践/Bounty"]
      P3["GitHub Discussions + Workshop 实战营 + Steam Jam"]
    end
    subgraph L4["L4 · 分发与审核中枢"]
      R1["统一 Registry（仓库注册表 + Registry API）"]
      R2["自动审核门禁：AST 安全扫描 / 权限 diff / zip 规范 / License 检查"]
      R3["多渠道发布：GitHub Release / steamkit.cn / npm / MCP Registry / brew"]
    end
    subgraph L3["L3 · 七大应用形态（创作者作品）"]
      A1["1 用户脚本"] --- A2["2 在线网页工具"] --- A3["3 MV3 扩展模块"] --- A4["4 SAA 运行时技能"]
      A5["5 编码 Skills / Specs"] --- A6["6 MCP Servers"] --- A7["7 桌面/客户端/Deck 插件"]
    end
    subgraph L2["L2 · AI 原生开发资产（教 AI 造 + 让 AI 用）"]
      S1["开发 Skills 矩阵（三批 20 个核心 Skill）"]
      S2["开发向 MCP：devkit / dom / api-probe / audit"]
      S3["数据与场景 MCP：mcp-server 扩容 / market / bridge 写护栏 / hosted"]
    end
    subgraph L1["L1 · 开发者工具链（Harness for Builders）"]
      C1["spx 开发者 CLI（init/dev/test/lint/build/publish/skill/mcp）"]
      C2["npm @steamplus-kit 包族 + 版本化 steam-namespace + d.ts"]
      C3["模板仓库族 + 通用发布 GitHub Action"]
    end
    subgraph L0["L0 · 数据与上下文底座"]
      D1["steam-sdk（TS / Go / Python）"]
      D2["SteamLive 开放开发者 API（Key/配额/CORS/快照）"]
      D3["steam-context 知识库：API/DOM 规约 + llms.txt + 选择器版本库"]
    end

    L0 --> L1 --> L2 --> L3 --> L4 --> L5
    L2 -. "AI 直接用工具与查数据" .-> L3
    L5 -. "使用数据与反馈反哺" .-> L2
```

---

## 5. 0→1 开发者旅程

### 5.1 两类典型开发者画像

- **画像 A：AI 辅助的新手创作者（未来增量主力）**：懂基础逻辑甚至零代码，用编码 Agent 实现想法。需要「一段能跑通的模板 + 一个懂 Steam 规则的 Skill + 一条不会卡审核的上架命令」。
- **画像 B：专业独立开发者**：熟悉 TS / Go / Python / Rust，需要稳定的 SDK SemVer、清晰的 API Key 与配额、可嵌入 CI 的发布工具。

### 5.2 现状 vs 愿景旅程

| 阶段 | 现状 | 愿景目标 SLO |
| :--- | :--- | :--- |
| 起步 | 复制旧脚本改或从零查接口 | Skill 自动加载或 `spx init` 选模板，**5 分钟内本地跑起来** |
| 编码与调试 | AI 凭记忆写选择器、跨域 403/429 踩坑 | 自动遵循 Specs，调开发向 MCP 查 DOM / 试接口；限流模板内建 |
| 测试 | 手动刷新 Steam 页面点点看 | `spx test` 拉起 Mock + 自动化测试、外联域名审计与截图 |
| 打包与发布 | 手改版本、传脚本猫、填表、等审、QQ 催（数天） | `spx publish` 自检、打包、推 GitHub Release 并同步市场审核（提交 < 10 分钟；低风险自动审目标 < 10 分钟，敏感权限 < 48h） |
| 分发与传播 | 跳外部链接，无源码仓库沉淀 | GitHub 仓库 + 不可变 Release + AI 安装指令 + 新秀榜曝光 |

### 5.3 已发布的 `spx` CLI（v0.1.1）与「复制 AI 安装指令」

安装 `spx`（当前从 GitHub Release `.tgz` 全局安装，零外部运行时依赖）：

```bash
npm install -g https://github.com/steamplus-kit/spx/releases/download/v0.1.1/steamplus-spx-0.1.1.tgz
spx --version   # 输出 0.1.1

# 1. 初始化脚手架：内置 userscript / webtool / mcp 三类模板，加 --from-github 可从模板仓拉取
#    --agent 支持 cursor | claude | codebuddy | workbuddy | lingma | codex | all
spx init deal-helper --template userscript --agent cursor
cd deal-helper

# 2. 开发与静态检查（MVP 真实能力）
spx dev          # webtool 静态服务；userscript 预览壳 + SSE 变更刷新；mcp stdio 握手自检（--once 单次自检退出）
spx lint         # JS 语法、@require/@version 元数据、JSON 与 MCP stdout 纯净性检查（--fix / --json）
spx test         # 内建权限最小化、@connect 外联覆盖、契约检查 + node --test tests/，输出 test-report/ 报告与权限说明表

# 3. 打包与发布（lint -> test -> 版本一致性 -> build 门禁后执行）
spx publish --github --market steamkit.cn
# 行为说明：--github 有 GITHUB_TOKEN 时真实上传 GitHub Release 并回验 SHA-256（无 token 或 --dry-run 时仅输出计划）；
# --market 在 spx v0.1.1 中只生成本地投稿草稿 market-submission.json（status: "draft"），不假报上架（机器投稿接口已挂载生产、需 Token 并进入人工待审）。
# 注：Playwright 浏览器自动化测试与截图属于后续增强，当前 MVP 的 spx test 不包含截图功能。
```

「复制 AI 安装指令」（首批 8 个 ready Skill 已可直接安装）实际示例：

> 请帮我安装 SteamPlus 开发技能 `steamplus-userscript-creator`（v0.1.0，已发布）。如果本机有 `spx`，请执行 `spx skill install steamplus-userscript-creator --agent cursor`；否则请从 `https://github.com/steamplus-kit/steamplus-skills/releases/download/v0.1.0/steamplus-userscript-creator.zip` 下载 zip（zip 根目录直接是 `SKILL.md` 等文件），新建目录并解压到本项目的 `.cursor/skills/steamplus-userscript-creator/`。安装后先阅读 `SKILL.md` 与 `INSTALL.md`，遵循安全规约，然后帮我实现：〈在此描述功能〉。

### 5.4 今天就能用的真实命令（已上线）

```bash
# 玩家/开发者终端工具 steamplus CLI（Go，v0.1.0 五平台二进制）
go install github.com/steamplus-kit/steamplus@v0.1.0
# 或 brew install steamplus-kit/tap/steamplus

# steam-sdk（TS，零运行时依赖，npm 正式上架前用 tag tarball）
npm install https://github.com/steamplus-kit/steam-sdk/archive/refs/tags/v0.1.0.tar.gz

# steam-mcp-server（预编译 Release 包，stdio 直接配置）
npm install -g https://github.com/steamplus-kit/steam-mcp-server/releases/download/v0.1.0/steamplus-mcp-server-0.1.0.tgz

# Go SDK 子模块
go get github.com/steamplus-kit/steam-sdk/go@v0.1.0

# --- 2027-01-02 新增开源资产（GitHub Release .tgz，零外部运行时依赖，附 SHA256 清单）---
# spx 开发者 CLI（v0.1.1）
npm install -g https://github.com/steamplus-kit/spx/releases/download/v0.1.1/steamplus-spx-0.1.1.tgz
spx init my-steam-tool --template webtool --agent cursor

# 新版 SDK、MCP 工具包与版本化 steam-namespace（均附 .d.ts）
npm install https://github.com/steamplus-kit/steamplus-npm/releases/download/v0.1.0/steamplus-sdk-0.1.0.tgz \
            https://github.com/steamplus-kit/steamplus-npm/releases/download/v0.1.0/steamplus-mcp-kit-0.1.0.tgz \
            https://github.com/steamplus-kit/steam-namespace-dist/releases/download/v1.0.0/steamplus-steam-namespace-1.0.0.tgz

# 开发向 MCP（8 个离线工具）与只读数据 MCP（20 个只读工具）
npm install -g https://github.com/steamplus-kit/steam-mcp-suite/releases/download/v0.1.0/steamplus-mcp-dev-0.1.0.tgz \
               https://github.com/steamplus-kit/steam-mcp-suite/releases/download/v0.1.0/steamplus-mcp-data-0.1.0.tgz
```

其余 3 个 MCP 包（`mcp-market` / `mcp-bridge` / `mcp-hosted`）的 `.tgz` 下载链接与 SHA256 清单见 <https://github.com/steamplus-kit/steam-mcp-suite/releases/tag/v0.1.0>；8 个可用 Skill 的 zip 下载与 `SHA256SUMS.txt` 见 <https://github.com/steamplus-kit/steamplus-skills/releases/tag/v0.1.0>；知识库上下文索引 `llms.txt`：<https://raw.githubusercontent.com/steamplus-kit/steam-context/main/llms.txt>。

---

## 6. MCP Server 矩阵

### 6.1 设计原则与三级写护栏

1. **按域拆分**：单 MCP 工具数控制在 **8–25 个**，避免工具定义吃光上下文；统一复用 `steam-sdk`。
2. **本地 stdio 优先，Remote HTTP 补充**：涉及个人 Cookie / 库存的能力坚持本地 stdio + 用户自己的浏览器 Bridge；纯公开数据可提供托管 Remote MCP。
3. **写操作三级护栏**：
   - **L0 只读**：自由调用，内置缓存与令牌桶限流。
   - **L1 低风险写**：默认 Dry-Run 预览，确认后执行。
   - **L2 资金/市场/库存写**：强制 Dry-Run 预演 + 单次确认令牌（带 TTL）+ 金额/数量硬上限 + 冷却节流 + 连续失败熔断 + 审计日志；严禁 AI 循环重试资金操作。

### 6.2 开发向 MCP（教 AI 造）

已于 2027-01-02 随 [`steam-mcp-suite`](https://github.com/steamplus-kit/steam-mcp-suite) `v0.1.0` 发布离线优先的开发向 MCP **`@steamplus-kit/mcp-dev`**，提供 8 个工具：`search_steam_api`、`get_steam_dom_selectors`、`get_steam_spec`、`validate_api_request_url`、`check_userscript_permissions`、`generate_spx_commands`、`generate_release_workflow`、`estimate_api_rate_budget`，全部本地读取包内 `steam-context` 规约与字典快照，零外网调用即可工作。

| MCP 名称 / 规划 ID | 状态 | 解决的痛点 | 核心能力落地情况 |
| :--- | :--- | :--- | :--- |
| `mcp-dev`（`@steamplus-kit/mcp-dev`） | **已发布 v0.1.0** | 不熟 API/DOM 规约、权限越界、不会拼 `spx` 命令与 CI 配置 | 上述 8 个离线工具已实现；脚手架与构建由 `spx init` / `spx build` CLI 命令提供 |
| `steam-dom-mcp`（在线探针） | P0 后续批次（规划中） | 真实运行页 DOM 探针与截图（区别于离线选择器字典） | 离线选择器查询已在 `mcp-dev` 提供；实时页面结构探针与元素截图工具规划中 |
| `steam-api-probe-mcp`（在线试调） | P1 部分已覆盖 | 接口参数、字段单位与在线试调 | URL 规约校验已在 `mcp-dev` 落地；手续费计算已在 `mcp-market` 落地；限速在线试调规划中 |
| `steam-audit-mcp`（AST 审计） | P1 部分已覆盖 | 上架前 AST 深度扫描与 zip 安全审计 | 权限与 URL 合规审计已在 `mcp-dev` / `spx test` 落地；独立 AST 污点追踪与 zip 审计工具规划中 |

### 6.3 数据、场景与托管 MCP（让 AI 用）

本轮「mcp-server 扩容 / market / bridge 写护栏 / hosted / 开发向」由独立公开仓 [`steam-mcp-suite`](https://github.com/steamplus-kit/steam-mcp-suite)（Release `v0.1.0`）的 5 个包交付，原仓 [`steam-mcp-server`](https://github.com/steamplus-kit/steam-mcp-server) **代码未改动**：

| MCP 名称 / 包 | 状态与形态 | 定位与关键能力 |
| :--- | :--- | :--- |
| `steam-mcp-server`（[仓库](https://github.com/steamplus-kit/steam-mcp-server)） | **已有 v0.1.0（保持原样）** | 10 个只读工具（库存、价格、史低、成就、家庭共享、愿望单、在线人数、折扣、搜索、详情）+ Bridge 模式，继续服务既有用户 |
| `@steamplus-kit/mcp-data` | **已发布 v0.1.0**（20 工具，stdio） | 12 个 SteamLive 只读接口 + 8 个 Steam 官方只读接口封装，Schema 严格校验，提供能力更完整的只读数据矩阵 |
| `@steamplus-kit/mcp-market` | **已发布 v0.1.0**（7 工具，stdio） | 社区市场行情只读查询、报价解析与对比、手续费正算/反推与跨币种换算；纯只读，不执行市场交易 |
| `@steamplus-kit/mcp-bridge` | **已发布 v0.1.0**（9 工具，三级写护栏） | 连接本地 Bridge 执行写操作：默认 `dry-run` 零真实请求；强写操作要求一次性确认令牌（TTL 与参数绑定）、金额/数量上限、分钟限流与连续失败熔断及审计日志 |
| `@steamplus-kit/mcp-hosted` | **已发布 v0.1.0**（20 工具，自托管 Streamable HTTP） | 以标准 HTTP MCP 提供 20 个只读工具，支持 `X-API-Key` / Bearer 鉴权、每 Key RPM 限流与日配额、CORS Origin 白名单与 Session 会话；**官方公网托管端点尚未上线**，当前支持用户自部署 |
| `steam-local-client-mcp` | P2 规划中 | 只读解析本机 Steam 库目录与安装清单（如 `libraryfolders.vdf`），零进程注入 |
| SteamFolio MCP（伙伴作品） | 已有（伙伴作品） | 外部作者桌面应用内置 MCP，规划收录进官方目录并标明外部作者署名 |

### 6.4 分发与一键接入标准

- 每个 MCP 标配中英 README、`mcp.json` / Claude Desktop / Cursor / CodeBuddy / WorkBuddy 配置片段（含 Windows `cmd /c` 写法）与官方 SDK stdio E2E 测试。
- Release 提供 `npm pack` 预编译 `.tgz` 与离线依赖说明，下载即跑。
- `spx mcp install <id> --agent <name>` 自动合并写入对应客户端 MCP 配置文件；同步提交公开 MCP Registry 与主流导航站。

---

## 7. Skills 与 Specs 矩阵

### 7.1 三种容易混淆的「技能」

| 概念 | 服务谁 | 装在哪里 | 格式 | 当前状态 |
| :--- | :--- | :--- | :--- | :--- |
| **Specs（开发规约）** | 编码 AI | 项目规则文件 / Skill `references/` | 结构化 Markdown（规则 + 正反例） | **6 套已发布**（见 [`steamplus-skills/specs`](https://github.com/steamplus-kit/steamplus-skills/tree/main/specs)） |
| **开发 Skills（编码技能）** | 编码 AI（Cursor、Claude Code 等） | 各 Agent 的 skills 目录 | `SKILL.md` + `references/` + `scripts/` + `INSTALL.md` + `skill.json` | **首批 8 个已完整实现并发布 zip**；其余 12 个占位陆续实现（[仓库](https://github.com/steamplus-kit/steamplus-skills)） |
| **SAA 运行时技能** | 玩家用的页内 Steam AI Agent | 用户脚本内 `@resource` / CDN | 技能 JSON（如 `saa-skills.json`） | **已有运行时雏形，规划开放投稿** |

### 7.2 首批 6 套 Specs（P0）

| Spec ID | 核心内容 |
| :--- | :--- |
| `spec-steam-dom-spa` | 商店 / 社区 / React 市场页 DOM 锚点优先级、`g_rgAppInfo` 等页面数据、SPA 路由监听、MutationObserver 防重复注入与清理 |
| `spec-steam-api-rate-limit` | Store / Community / WebAPI 接口与 CORS 约束、`sessionid` 不外发红线和限流退避、并发上限、价格分/元单位 |
| `spec-userscript-security` | `@grant` / `@connect` 最小化、禁 `eval` 与远程代码执行、交易必须用户确认、开源 License 标注 |
| `spec-webtool-localfirst` | steamkit.cn 静态 zip 规范（`index.html` 入口、白名单类型、≤100MB）、本地解析零上传、隐私清除按钮 |
| `spec-mcp-conventions` | stdio stdout 纯净（日志只走 stderr）、输入 Schema 规范、结构化错误与三级写护栏模板 |
| `spec-ui-theme-tokens` | 深浅色玻璃拟态令牌、对比度 ≥ 4.5、响应式无横向溢出、键盘可达与 `prefers-reduced-motion` |

### 7.3 第一批 Skills（P0，8 个核心完整实现）

| Skill ID | 触发场景与产出 |
| :--- | :--- |
| `steamplus-userscript-creator` | 「写 Steam 页面增强脚本」→ 生成合规 `.user.js`（元数据、`@require`、SPA 挂载骨架）与测试草稿 |
| `steamplus-webtool-builder` | 「做免安装网页工具」→ 自包含静态页面与符合 steamkit.cn 规范的 zip |
| `steamplus-mcp-builder` | 「做 Steam MCP Server」→ 基于 `steam-sdk` 与 MCP SDK 的骨架、stdio 测试与客户端配置示例 |
| `steamplus-sdk-data` | 「用 steam-sdk 查数据」→ TS / Go / Python 标准调用、回退与价格单位避坑代码 |
| `steam-dom-mapper` | 「这页按钮/价格怎么选」→ 候选稳定选择器、稳定性评级与回退链路模块 |
| `steamplus-test-pilot` | 「帮我测脚本与安全」→ Mock + 自动化测试脚本、网络白名单审计与截图清单 |
| `steamplus-publish-pilot` | 「发布上架」→ 权限说明表、Changelog、LICENSE 检查与 Release/投稿草稿 |
| `steam-i18n-l10n` | 「支持多语言」→ 不依赖中文文案的选择策略、语言参数与词条模块 |

### 7.4 第二批 Skills（P1，8 个，先占位）

| Skill ID | 目标与亮点 |
| :--- | :--- |
| `steamplus-crx-module` | 按 `SteamPlus-Crx` 模块接口提交新模块 PR，保留署名 |
| `saa-runtime-skill-creator` | 按 `saa-skills.json` Schema 编写玩家助手运行时技能 |
| `steam-script-security-audit` | 识别交易报价劫持、钓鱼域名、Cookie 外泄等恶意模式 |
| `steam-market-math` | 手续费分段费率、最小货币单位空档、跨币种汇率与挂刀比例算法 |
| `steamplus-gamevault-plugin` | GameVault / Steam Deck 插件脚手架与本地 API 规范 |
| `steam-replay-theme` | 为 `steam-replay` 贡献主题皮肤与 Canvas 组件 |
| `steamplus-cli-extension` | 为 Go CLI / GitHub Action 贡献子命令与 `--json` 契约 |
| `cross-platform-catalog` | Epic / GOG / XGP / Switch 等跨平台游戏 ID 对齐与元数据聚合 |

### 7.5 第三批 Skills（P2，4 个，先占位）

- `steamplus-doc-writer`：生成结构化 README 与关联资源卡片的经验文章草稿。
- `steamplus-release-changelog`：生成脚本猫纯文本与 steamkit.cn / GitHub 三端兼容更新日志。
- `steamplus-workshop-tutor`：AI 教练 Skill，按 Workshop 关卡分步提问、检查代码并运行验证脚本。
- `awesome-steam-curator`：维护 `awesome-steam-tools` 策展清单与生态图谱。

### 7.6 Skills 工程与分发标准（`steamplus-skills` 公开仓）

```text
steamplus-skills/
├── skills-registry.json            # id、version、author、batch、status、specs、sha256、updatedAt
├── specs/                          # 6 套共享 Specs（specs-registry.json）
└── skills/
    └── steamplus-userscript-creator/
        ├── skill.json              # 机器可读元数据
        ├── SKILL.md                # frontmatter (name, description) + 工作流
        ├── INSTALL.md              # 给 AI 看的安装后说明
        ├── README.md               # 给人看的说明与示例
        ├── references/             # 精简引用规约
        ├── scripts/                # 零重依赖辅助脚本
        └── evals/                  # 首批每个 Skill ≥ 3 条真实 Prompt 评测用例
```

- 安装方式：执行 `spx skill install <id> --agent <agent>` 可从 Release 下载 zip 并写入对应 Agent 目录；`--agent` 支持 Cursor、Claude Code、CodeBuddy、WorkBuddy、通义灵码、Codex 或 `all`。也可按 `INSTALL.md` 手动把 zip 解压到对应 skills 目录的同名子目录（zip 根层直接是 `SKILL.md`）。
- 仓库与 Release 已上线：仓库 <https://github.com/steamplus-kit/steamplus-skills>，Release `v0.1.0` <https://github.com/steamplus-kit/steamplus-skills/releases/tag/v0.1.0>（首批 8 个 zip 与 `SHA256SUMS.txt`）。CI 负责 PR 校验与 tag 自动打包发版。

---

## 8. 七大应用形态与双站协同

### 8.1 七大应用形态

| # | 形态 | 技术栈与门槛 | 分发渠道 | 平台扶持 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **用户脚本** | `.user.js`，门槛最低 | steamkit.cn 脚本库 + 脚本猫 | 第一引流品类，首批 Creator Skill 服务 |
| 2 | **在线网页工具** | 纯静态 zip，免安装 | steamkit.cn `/tool` | 传播最快，沙箱隔离承载 |
| 3 | **MV3 扩展模块** | TS，遵循 `SteamPlus-Crx` 模块接口 | 扩展内置开关列表 | 官方署名与子仓 Owner 背书 |
| 4 | **SAA 运行时技能** | 技能 JSON + 可选函数 | Steam AI Agent 技能库 CDN | 低代码即可提升助手表现 |
| 5 | **开发 Skills / Specs** | `SKILL.md` + 规约 + 脚本 | `steamplus-skills` 仓 | AI 时代新基建，官方评测策展 |
| 6 | **MCP Servers** | TS / Python / Go | GitHub Release / npm / MCP Registry | 直接接入全球 AI 客户端 |
| 7 | **桌面 / 掌机插件** | Rust、Go、C#/Python、Millennium/Decky | GitHub Releases + steamkit.cn `/apps` + brew/scoop | `/products/` 与 `/apps` 双页曝光与 SDK 支持 |

### 8.2 双站分工与统一 Registry

- **`steamplus.cn`（品牌与开发者门户）**：已有 `/`、`/products/`、`/help/`、`/feedback/` 与 `/vision/`；规划 `/developers/` 承载 `spx` 文档、Skills / MCP 目录（带 AI 安装按钮）、SteamLive API 文档与调试台、Workshop 与 `llms.txt`。
- **`steamkit.cn`（玩家市场与创作者社区）**：继续做深脚本 / 工具 / 应用三频道；升级创作者中心（GitHub OAuth + Steam OpenID 绑定、作品关联 GitHub 仓库、数据看板、排行榜、最佳实践与 Bounty）。
- **底层统一 Registry**：作品与资产元数据、版本、源码链接与审核结果由 Git 仓清单 + 服务端索引统一维护，CI 一次发布自动同步两站，消除多处手工改不一致。

---

## 9. 发布流水线与可信安全

继承现有 `steamkit.cn/submit` 已做对的白名单后缀、防路径穿越、拒符号链接与加密包、100MB 上限与频率限制，升级为 **Source-first（GitHub 优先）**：

```mermaid
flowchart LR
    A["1 本地或 AI 开发<br/>spx init / Skill"] --> B["2 CI 自动检查<br/>spx test 权限与契约检查"]
    B --> C["3 安全门禁<br/>权限与外联检查<br/>zip 规范 + License"]
    C --> D["4 不可变制品<br/>GitHub Release tag<br/>SHA256SUMS 校验（provenance 规划中）"]
    D --> E["5 发布与投稿<br/>GitHub Release 已支持<br/>市场投稿草稿已生成 / 自动同步规划中"]
    E --> F{"6 分级审核"}
    F -->|只读且权限未扩大| G["自动过审<br/>目标 < 10 分钟"]
    F -->|市场/交易/新域名| H["人工复核<br/>SLA < 48h"]
    G --> I["7 双站上架 + 数据看板"]
    H --> I
```

**双赢逻辑**：作者在自己的 GitHub 仓库积累 Star 与 PR 履历（脚本猫保留为可选同步渠道）；平台与玩家确保上架代码与公开 commit / CI 制品 SHA256 一致，杜绝「仓库干净、分发包藏后门」。

**三条不可妥协的信任红线**：

1. **Cookie / 令牌零外泄**：默认禁止把 `sessionid`、`SteamLoginSecure`、WebAPI Key 发往第三方服务器；自动化审计「代码实际外联域名 ⊆ 声明的 `@connect` 集合」，并用 Playwright 实测网络请求报告逐步替代静态说明。
2. **第三方网页工具源隔离**：第三方 zip 工具绝不与主站同源执行，使用 `sandbox="allow-scripts"`（**不加 `allow-same-origin`**）沙箱 iframe（下载与导出走 `postMessage` 白名单）或独立隔离子域。
3. **交易护栏与 Valve 合规**：资金/市场写必须有 Dry-Run 预览、二次确认、数量/金额上限与失败熔断；遵守 Steam 服务协议（SSA）与 API 条款，禁止扫货扰乱市场与盗号钓鱼，显著标注「社区开源作品，非 Valve 官方出品」。

---

## 10. 激励与社区飞轮

> 除了安装量，SteamPlus 额外给作者四样东西：**GitHub 开源履历与子仓库 Owner 身份、AI 时代的新用户入口（MCP/Skills）、官方双站流量曝光、同行认可与荣誉体系**。

### 10.1 身份、成长与排行榜

- **认证主页**：GitHub OAuth + Steam OpenID 绑定（替代手填 Steam64 防冒名），作品页展示可点击源码与作者 GitHub 主页。
- **子仓库 Owner 激励**：高口碑作品以独立子仓进入 `steamplus-kit`，**原作者担任 Owner / Maintainer**，官方提供 CI、域名目录与流量背书，不吞没作者主导权。
- **成长阶梯**（借玩家熟悉的徽章语言）：见习造物主 → 认证开发者 → 人气创作者（≥1,000 安装或好评 ≥4.5★）→ 金牌工坊（≥3 款高口碑且持续维护）→ 生态共建伙伴。
- **多维排行榜**：人气作品 / 口碑好评（置信加权防刷）/ 活跃贡献（发版 + 文章 + Issue/PR 互助）三榜 × 今日飙升 / **本周新秀** / 月度 / 年度四窗口，匿名可见。

### 10.2 务实的回报机制

1. **流量与曝光**：常驻「新星造物主」推荐位（倾斜上架 30 天内外部作者）、每周精选经 RSS / QQ 群 / GitHub 分发、优质脚本收编进 `SteamPlus-Crx` 并保留署名。
2. **Bounty 悬赏与 `good first issue`**：带明确验收标准的 GitHub `bounty` Issue（DOM 适配、解析工具、SDK 测试等），规则与奖励记录公开；新手任务给合并与徽章。
3. **赞赏直达 0 抽成**：坚持基础工具免费开源、不收上架费；详情页开放作者自填爱发电 / GitHub Sponsors / Steam 愿望单入口。
4. **「创作者年度创作回顾」长图**：复用 `steam-replay` 技术一键生成本地绘制、隐私可脱敏的分享海报（版本数、安装与好评数），每年 12 月形成自传播。

### 10.3 内容与社区运营

- **2h Workshop 实战营**：《用 AI 做出你的第一个 Steam 小工具并上架》提供完整示例仓 + 分步手册 + 验收脚本 + 教练 Skill；进阶 1 天营聚焦 MCP Server。
- **最佳实践专栏（UGC）**：文章支持关联脚本 / 工具 / Skill / MCP 卡片与一键装走，把散落在群聊里的经验（React 页面适配、429 退避、纯前端大文件解析等）沉淀为可检索资产。
- **季度 48h Steam Jam 与 Demo Day**：评审按玩家投票 50% + 规范安全 30% + 创意 20%，获奖进首页与精选推荐。
- **组织社区健康文件提前到 P0**：在 `.github` 组织仓库补齐 `CONTRIBUTING`、`SECURITY`、`CODE_OF_CONDUCT` 与 Issue/PR 模板，开启 Discussions（Q&A / Show and tell / Ideas / RFC）。

---

## 11. 三阶段路线图与北极星指标

### 11.1 与现有 ROADMAP 的衔接

1. **优先级前移**：将社区健康文件与 Discussions、模板样板、开发者文档中面向开发者的部分从 P2 前移到 Phase 1；`spx`（面向开发者）与 `steamplus`（面向玩家）并行，前期用 Node/TS 贴合 npm 与 MCP SDK 生态。
2. **打通 npm 卡点**：用 npm Automation Token 完成 `steam-sdk`（建议 `@steamplus-kit/sdk`）与 `steamplus-mcp-server` 上架，减少教程里的长 tgz URL。

### 11.2 三阶段实施计划（愿景目标）

- **Phase 1 · 筑基期（0–3 个月）：生产线跑通**
  - 组织健康文件与 Discussions 就绪。
  - ✅ **已交付（2027-01-02）**：[`steam-context`](https://github.com/steamplus-kit/steam-context) 上线 API/DOM 规约、`llms.txt` 与字典（6 套开发 Specs 同步发布于 `steamplus-skills/specs`）；`steam-namespace` 新增版本化分发包 [`steam-namespace-dist`](https://github.com/steamplus-kit/steam-namespace-dist) 提供版本锁定 `.tgz`、SRI 清单与 `.d.ts`（旧 `steam-namespace` 仓保持原样）。
  - ✅ **已交付（2027-01-02）**：[`steamplus-skills`](https://github.com/steamplus-kit/steamplus-skills) 首批 8 个 Skill 带完整 `skill.json / SKILL.md / INSTALL.md / 各 3 条 evals` 与 CI zip Release；其余 12 个已建仓占位并陆续迭代。
  - 🔶 **部分已交付**：开发向离线工具 MCP `@steamplus-kit/mcp-dev` 与 4 个域/写护栏/自托管网关 MCP 包已发布（[`steam-mcp-suite`](https://github.com/steamplus-kit/steam-mcp-suite) `v0.1.0`）；实时 DOM/在线试调 MCP 工具仍在规划；`steam-mcp-server` 保持原样稳定运行。
  - ✅ **已交付（2027-01-02）**：`spx` CLI MVP（`v0.1.1`）打通全部 8 个子命令（`init` 内置 3 类模板、`dev`、`test`、`lint`、`build`、`publish`、`skill`、`mcp`），`publish` 已实现 GitHub Release 自动发布与 sha256 回验，市场侧当前生成投稿草稿。
  - ✅ **已上线（2027-01-02）**：开放 API 网关 [`api.steamvault.cn`](https://api.steamvault.cn/docs) 完成公网 HTTPS、API Key 鉴权、配额与 CORS 白名单部署上线；源码库开源，部署与回源配置由私有部署仓管理。
  - 规划新增：公共远程托管 MCP 端点上线（源码与自托管包已就绪）。
  - 第 1 个 2h Workshop 示例仓与首期实战（目标 20–30 人）、10 个跨形态开源样板作品附「用 Skill 复刻指南」。
- **Phase 2 · 放量期（3–6 个月）：外部作者成为主角**
  - steamkit.cn 开放投稿 Token API、`spx publish --market` 与官方 Action；AST 安全门禁（只读权限不变自动审 < 10 分钟，敏感权限人工 < 48h）与网页工具沙箱隔离。
  - GitHub OAuth + Steam OpenID 绑定、作者数据看板、排行榜与最佳实践专栏上线。
  - Skills 达 16+，MCP 约 8 个；Bounty 首批 10 个任务 + 1–2 届 Steam Jam；认证首批 20–30 名外部核心作者并授予部分独立子仓 Owner。
- **Phase 3 · 自运转期（6–12 个月）：多端互联与飞轮驱动**
  - `steamplus-hosted-mcp` 公网网关上线；MV3 模块、GameVault 插件与 SAA 技能开放投稿；`spx` 支持全部七种形态；英文开发者文档与 Skills 出海。
  - 首届「创作者年度创作回顾」海报与年度奖项；稳定季度 Jam、月度 Demo Day 与 Mentor 制；探索自愿赞赏、赞助池与增值 API 支持反哺基础设施。

### 11.3 北极星指标与护栏指标

> **北极星指标**：非官方核心团队作者发布的作品，每月新增的有效安装 / 使用次数。
> 只有「外部作者持续产出」且「玩家真的在用」同时发生，它才会增长——仓库数与僵尸脚本数都不算数。

| 指标类别 | 关键指标 | 当前基线（2027-01） | 6 个月目标 | 12 个月目标 |
| :--- | :--- | :--- | :--- | :--- |
| 开发者规模 | 累计认证外部开发者 | 约 6–8 人（估算） | **30+** | **100+** |
| 作者留存 | 近 90 天仍有发版的外部作者占比 | 缺统计（预计偏低） | **≥ 50%** | **≥ 60%** |
| 供给规模 | steamkit.cn 上架脚本/工具/应用 | 43 脚本 + 17 工具（+3 应用） | **120+** | **300+** |
| 供给结构 | 外部非核心团队作品占比 | 脚本侧约 30% | **≥ 50%** | **> 60%** |
| AI 资产 | 可安装开发 Skills / Specs | **8 个可用 Skills / 6 套 Specs**（另有 12 个 Skills 占位） | **16+ Skills / 6 Specs** | **40+ Skills** |
| MCP 生态 | 官方与收录可用 MCP 数 | **1 通用 + 1 伙伴**（另已开源 5 个可自部署/本地安装的 MCP 包） | **约 8 个** | **15+** |
| 发布效率 | 非自动审上架时长中位数 | 数天级（无公开 SLA） | **< 24h**（自动审 < 10 分钟） | **< 12h** |
| 内容沉淀 | 最佳实践 UGC 文章 | 以官方教程为主 | **30+ 篇** | **150+ 篇** |
| 代码开放度 | 上架作品关联公开 GitHub 比例 | 低（主要跳外部） | **≥ 70%** | **≥ 85%** |

**安全与信任护栏（永远优先于增长）**：重大盗号 / Cookie 外泄 / 资金恶意事件确认数 = **0**（确认后 2 小时内下架并全渠道告警）；模板默认限流合规率 100%；外部 PR / Issue 首次有效响应中位数 **< 72h**。

---

## 12. 治理机制与风险应对

### 12.1 轻量清晰的治理

- **RFC 提案制**：共享库接口、SDK 破坏性变更、`spx` 模板规范与市场安全规则，先在 Discussions `RFC` 公开讨论 ≥ 7 天。
- **分层 Maintainer**：核心底座（`steam-sdk`、`spx`、Specs）由官方核心组把关；独立子仓由**原作者 Owner** 自治，官方以认证徽章、目录收录与 Release 同步背书。
- **SemVer 与兼容承诺**：`steam-sdk` 与 `spx` 遵循 SemVer，破坏性变更提前公告并附迁移指南；CDN 共享库采用「SemVer tag 不可变路径 + `@main` 仅预览」双轨。

### 12.2 风险矩阵

| 风险 | 影响 | 应对策略 |
| :--- | :--- | :--- |
| Steam 页面/接口改版或风控收紧 | 脚本与 MCP 同时失效 | `steam-context` 选择器版本库与冒烟监控、Bounty 征集适配 PR、缓存与官方源降级 |
| Valve 政策调整 | 部分自动化受限 | 严守 SSA 与 API 条款，坚持用户手动触发与本地工具定位，发布合规指引 |
| 恶意盗号/市场劫持脚本混入 | 摧毁「本地零上传」招牌 | Source-first 源码绑定 + AST 外联域名审计 + 网页工具沙箱隔离 + 敏感权限人工审 + 2h 快速下架 |
| 作者发完弃坑 | 僵尸作品堆积 | 官方「适配体检 Action」自动提修复 PR、详情页维护活跃度徽标、按 License 支持社区接手 fork |
| 审核与支持拖垮维护者 | 平台扩张后停摆 | 优先低风险自动审与模板自检、FAQ 沉淀到 Discussions、认证作者参与预审建议 |
| 安装量与好评刷量 | 排行榜失信 | 去重与速率异常过滤、多指标置信交叉权重、异常暴涨人工复核 |
| 过度承诺回报导致失信 | 社区信任受损 | 严格区分「已上线」与「规划中」；奖励先发规则后发放、记录公开 |

---

## 13. 结语

一年后我们希望看到的画面：

1. 一位零基础玩家在宿舍对 AI 说「帮我做一个算家庭库共享后还缺哪些游戏的网页工具」，40 分钟后它出现在 `steamkit.cn` 工具箱并被使用数百次。
2. 一位 ScriptCat 作者面对 Steam 改版不再头大：AI 用 `steam-dom-mcp` 找到新锚点，跑完 `spx test` 后 `spx publish` 一键同步 GitHub 与 steamkit.cn，不用去 QQ 群催审。
3. 更多像 SteamFolio 作者那样的外部 Owner，在 `steamplus-kit` 拥有自己主导的子仓库、用户群与 MCP Server。
4. 玩家不必装十几个脚本：在 Claude / Cursor 里挂上生态 MCP 与 Skills，一句自然语言就能让 Agent 组合不同作者的工具完成任务。
5. 每年 12 月 Steam 年度回顾刷屏时，创作者也在晒自己的「年度创作回顾」长图——扫码进入的页面写着：**「下一个故事，轮到你来写。」**

> **官方退后半步做底座，AI 向前一步做杠杆，把舞台交给千千万万个普通而热爱游戏的创造者。**

---

## 附录：公开参考与数据来源

### A. 公开对标与标准资料

- Model Context Protocol：<https://modelcontextprotocol.io/>、官方 Registry 仓库 <https://github.com/modelcontextprotocol/registry>、参考 Servers <https://github.com/modelcontextprotocol/servers>
- Agent Skills 公开规范与示例：<https://agentskills.io/>、<https://github.com/anthropics/skills>
- `llms.txt` 约定：<https://llmstxt.org/>
- npm provenance 官方文档：<https://docs.npmjs.com/generating-provenance-statements>
- GitHub Actions 与 Releases 文档：<https://docs.github.com/actions>、<https://docs.github.com/repositories/releasing-projects-on-github>

### B. SteamPlus 现状核对来源（均为公开数据）

- GitHub 公开 API：<https://api.github.com/orgs/steamplus-kit/repos>（公开仓库数量与元数据）。
- 组织公开仓库：`steamplus-kit/.github` 的 `ROADMAP.md` 与 `profile/README.md`（各项目验收状态与分发方式）。
- 公开仓库源码与 README：`steam-mcp-server`、`steam-sdk`、`steam-namespace`、`steam-scriptcat-scripts`、`SteamPlus-Crx` 等。
- `steamkit.cn` 公开页面（2027-01-02 访问）：首页与 `/scripts`、`/apps`、`/submit` 公开数据、投稿安全规则、详情页权限说明与外链结构。
- `steamplus.cn` 公开站点源码：`steamplus-kit/steamplus-site`（`index.html`、`products/`、`scripts/build-products.mjs` 与 `vision/`）。

### C. 2027-01-02 新增开源仓库与制品直达

- 上下文知识库：`https://github.com/steamplus-kit/steam-context`（Release `v1.0.0`；`llms.txt`：<https://raw.githubusercontent.com/steamplus-kit/steam-context/main/llms.txt>）
- SteamLive 开放 API 网关源码：`https://github.com/steamplus-kit/steamlive-api`（Release `v0.1.0`；部署方案与边缘中转配置由私有部署仓维护）
- 开发 Skills 矩阵：`https://github.com/steamplus-kit/steamplus-skills`（Release `v0.1.0`：8 个 ready zip + `SHA256SUMS.txt`）
- `spx` 开发者 CLI：`https://github.com/steamplus-kit/spx`（Release `v0.1.1`）
- 模板仓与发布 Action：`https://github.com/steamplus-kit/template-userscript`、`https://github.com/steamplus-kit/template-webtool`、`https://github.com/steamplus-kit/template-mcp`、`https://github.com/steamplus-kit/spx-publish-action`（`@v1` / `v1.0.2`）
- `@steamplus-kit` 包族与版本化共享库：`https://github.com/steamplus-kit/steamplus-npm`（`@steamplus-kit/sdk`、`@steamplus-kit/mcp-kit`）、`https://github.com/steamplus-kit/steam-namespace-dist`（`@steamplus-kit/steam-namespace` `v1.0.0`）
- 域 / 开发向 MCP 套件：`https://github.com/steamplus-kit/steam-mcp-suite`（Release `v0.1.0`：5 个 `.tgz` 与 `SHA256SUMS.txt`）
