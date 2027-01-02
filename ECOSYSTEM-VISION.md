# SteamPlus 开发者生态愿景与共建蓝图（2027–2028）

> **文档性质**：长期生态愿景与差距分析（非短期任务清单；短期执行项见 [`ROADMAP.md`](./ROADMAP.md)）
> **制定日期**：2027-01-02
> **官网展示页**：<https://steamplus.cn/vision/>
> **对标参考**：ASDM（AI-First System Development Methodology & Platform，官网 [asdm.ai](https://asdm.ai) / 平台 [platform.asdm.ai](https://platform.asdm.ai)）开发生态的完整闭环
>
> **诚实声明**：文中现状数据均来自调研时点（2027-01-02）的真实公开仓库、官网接口与参考系统只读快照；所有标记为「**规划中**」「**愿景目标**」的命令、指标、Skill/MCP 数量与平台功能均**尚未上线**，用于描绘方向与验收标准。当前立即可用的能力以各仓库 README 与 `ROADMAP.md` 实测状态为准。
> **隐私与脱敏说明**：参考样本的内部研发平台仅用于分析生态机制，本文不披露其内网 IP、集合地址、内部服务器路径与私有网关拓扑。

---

## 目录

- [1. 为什么要做「开发生态」，而不只是继续做官方工具](#1-为什么要做开发生态而不只是继续做官方工具)
- [2. 参考样本深度拆解：ASDM 生态做对了什么](#2-参考样本深度拆解asdm-生态做对了什么)
- [3. SteamPlus 现状家底与七大差距诊断](#3-steamplus-现状家底与七大差距诊断)
- [4. 总体愿景与目标生态架构](#4-总体愿景与目标生态架构)
- [5. 0→1 开发者旅程设计](#5-01-开发者旅程设计从数周人肉到10-分钟闭环)
- [6. MCP Server 矩阵规划](#6-mcp-server-矩阵规划)
- [7. Skills 与 Specs 矩阵规划](#7-skills-与-specs-矩阵规划)
- [8. 七大应用形态与双站协同](#8-七大应用形态与双站协同)
- [9. 自动化上架流水线与可信安全](#9-自动化上架流水线与可信安全)
- [10. 激励、成长与社区运营飞轮](#10-激励成长与社区运营飞轮)
- [11. 三阶段实施路线图与北极星指标](#11-三阶段实施路线图与北极星指标)
- [12. 治理机制与风险应对](#12-治理机制与风险应对)
- [13. 结语：生机勃勃的生态具体长什么样](#13-结语生机勃勃的生态具体长什么样)
- [附录：调研口径与参考证据](#附录调研口径与参考证据)

---

## 1. 为什么要做「开发生态」，而不只是继续做官方工具

### 1.1 我们已经证明「能造产品」，但还没证明「别人能跟着造」

截至 2027-01-02，SteamPlus / SteamKit 家族已经积累了相当扎实的官方资产：

- **GitHub 侧**：`steamplus-kit` 组织拥有 **28 个公开仓库**，覆盖 MV3 浏览器扩展（`SteamPlus-Crx`，35 模块 / 113 开关）、用户脚本合集（`steam-scriptcat-scripts`）、三语言统一数据 SDK（`steam-sdk`：TypeScript / Go / Python 各 12 个 API）、独立 MCP Server（`steam-mcp-server`，10 个只读工具 + Bridge 模式）、Go 终端 CLI（`steamplus`，5 平台二进制 + Homebrew / Scoop）、促销推送服务（`steam-price-alert`）、GitHub Action、年度回顾生成器（`steam-replay`）与多款桌面/客户端二创。
- **脚本与工具社区侧**：`steamkit.cn` 已上架 **43 款脚本**、**17 款在线网页工具**、**3 款旗舰应用**（SteamKit 扩展、GameVault 插件、SteamFolio 桌面应用），累计展示安装量 **21,000+**，已吸引 **8 位入驻作者**，并上线了投稿中心（脚本猫 ID 投稿 + 静态 zip 工具投稿）、作者主页、近 52 周「创作脉冲」、版本记录、权限说明、评分与实拍截图/交互演示。
- **亮点信号**：SteamFolio（作者「小猫偷菊」，Rust + GPUI 桌面应用，自带 10 工具 MCP Server）证明了外部独立作者完全有能力做出高完成度产品，并愿意与平台共生。

但生态的活力还远远不够，结构上有三个隐忧：

1. **作者集中度过高**：43 款脚本中，头部两位核心作者合计贡献约 30 款（近 70%）。一旦核心成员精力下降，生态供给就会显著放缓。
2. **供给依赖「手工作坊 + 人肉接力」**：作者写脚本 → 手动传脚本猫 → 到 steamkit.cn 填脚本猫 ID 与 Steam64 → 等管理员人工审 → 在 QQ 群（`steamkit.cn` 页脚公开群号）沟通。独立工具与 MCP 更是各自为战，没有统一脚手架、测试、打包与发布通道。
3. **AI 原生开发浪潮下缺位**：今天大量新脚本和小工具由 Cursor、Claude Code、CodeBuddy、通义灵码、WorkBuddy 等编码 Agent 协助产出。如果官方不提供**教 AI 写对 Steam 代码的 Skills/Specs** 和**帮 AI 读懂 Steam 页面与接口的 MCP**，外部作者就会反复踩 DOM 改版、跨域、429 限流、手续费精算、会话失效这些坑，产出低质、高风险的代码。

### 1.2 核心判断（观点先行）

> **生机勃勃的生态，标志不是官方仓库有多少个，而是外部开发者有多少人、外部作品占比有多高、一个新人从想法到上架有多快。**

一个自运转的开发者生态必须闭环跑通 **8 个环节**：

`学会 → 造出 → 测准 → 打包 → 上架 → 被看见被安装 → 获得荣誉/流量/回报 → 愿意继续做并拉朋友进来`

ASDM 给我们的最大启发，不是它写了 70 多个 Skill，而是它把这 8 个环节**用资产规范、CLI、仓库注册表、CI 打包、资源广场和 AI 安装指令串成了一条工业流水线**。这正是 SteamPlus 目前缺的那一层。

---

## 2. 参考样本深度拆解：ASDM 生态做对了什么

本次分析参考了 ASDM 的内部研发协作平台（Azure DevOps Server）、核心资产仓、CLI 源码、托管 MCP 与完整中英文文档库（调研时点只读快照）。

### 2.1 规模量级快照（用于感受生态形态，而非照搬数字）

| 维度 | 调研时点观察到的形态 |
| :--- | :--- |
| 代码协作与 CI | 单一研发项目下约 **47 个代码仓库**（46 个非空），**82 条流水线定义**（含多架构 CI、离线依赖导出、桌面端构建与发布线） |
| 核心资产仓（`asdm-core-assets`） | **Skills 注册表 72 项**（磁盘含 `SKILL.md` 目录 73 个）；**MCP 注册表 21 项**（目录内直接附带 npm 依赖 `.tgz` 离线包、`info.json`、README 与配置模板）；**Specs 规约注册表 14 项**；**Toolsets 场景智能体注册表 5 项**（磁盘含 `manifest.json` 等结构的目录 9 个）；GitHub Actions 工作流覆盖 `skill-package.yml`、`mcp-package.yml`、`specs-package.yml`、`toolsets-package.yml` 自动打包，以及工作区初始化/执行/上下文同步流水线 |
| 开发者 CLI（`asdm` Bootstrapper，npm 公开包 `@leansoftx/asdm-bootstrapper-cli`） | 统一支持 `skill / mcp / spec / context / toolset` 的 `list / install / update / uninstall`；`workspace install/switch` 工作区沙箱挂载与合并进 IDE；`login / whoami`；`publish`（支持 `--share`、`--level project`、`--category`、`--res-version`、`--registry-id`）从本地目录直接打包发布；`codebuddy marketplace setup / sync` 对接 IDE 插件市场协议；`telemetry-hook` 采集编码 Agent 行为反馈 |
| AI 资源中心（公共广场 Portal） | 四类核心可安装资源：**Skill（技能）、MCP Server、Spec（规约）、Scenario/Toolset（场景智能体）**；外加**最佳实践文章** |
| 平台与运行时层 | 管理后台（组织/项目/资源库/权限/SSO）、文档站（双语 `site-tree.yml` 结构化文档 + 手册 + Workshop）、托管 MCP（内网命令转发到云端 API + `SESSION_START` / `tool_call` 事件上报）、Agent 运行时编排（容器/K8s 与远程 Agent Link + 计量）、离线 K8s 一键部署包、ADO 原生 `.vsix` 统计扩展 |

### 2.2 ASDM 最值得 SteamPlus 借鉴的 8 个机制

1. **Git 仓库即单一事实源 + Registry JSON + CI 自动打包**
   资产不依赖管理员手工上传压缩包维护目录，而是放在标准目录里，用 `skills-registry.json` 等清单注册，push 后由 Actions 按目录自动打成 zip 制品。加一个新 Skill 就是提一个目录 + PR，代码评审天然替代部分内容审核。
2. **统一 CLI 把「安装、更新、卸载、发布」做成确定性命令**
   `asdm skill install <id>` 落到工作区 `.asdm/skills/<id>`，还可以按 `workspace` 隔离安装并合并进 CodeBuddy 等 IDE 的识别列表。发布侧 `asdm publish` 直接对本地目录打包上传，附带版本、分类与共享级别参数。**AI Agent 调用 CLI 远比让 AI 手工下载、解压、复制目录可靠。**
3. **「安装到 AI Agent」的 AI 友好指令（极具启发性）**
   资源详情页不只有「下载 ZIP」和「终端命令」，还有下拉框选目标 Agent（如 CodeBuddy、通义灵码），一键复制一段**自然语言安装指令**。用户把这段话粘进 AI 对话框，Agent 就会按指引调用 `asdm` CLI 完成安装，并检查资源是否附带 `INSTALL.md`，继续执行后续初始化（例如写配置、装依赖）。**安装文档是写给 AI 看的，人和 AI 双读。**
4. **四类资产正交组合，而不是一坨大脚本**
   - **Spec（规约）**：定义约束与标准（编码规范、框架约定、测试要求），告诉 AI「什么是对」。
   - **Skill（技能）**：原子化操作知识（`SKILL.md` + 参考文档 + 可执行脚本），告诉 AI「这件事怎么做」。
   - **MCP Server**：提供结构化外部工具与数据接口（`tools/list` + `tools/call`），让 AI「能动手查到真数据、操作外部系统」。
   - **Scenario / Toolset（场景智能体）**：用 `manifest.json + actions/ + specs/ + INSTALL.md + tools/` 把上面的能力编排成「PRD → 设计 → 开发 → 验证」的多步工作流，转成 IDE 斜杠命令。
5. **社区广场把「内容、资源、荣誉」连成环**
   - **排行榜**：3 个维度（资源下载、资源贡献、点赞）× 4 个时间窗（昨天/今天/近 7 天/全部），前三名领奖台展示，匿名可看。
   - **个人主页**：贡献资源数/浏览量/下载量/点赞统计、我的贡献、浏览历史、我的收藏、下载记录（甚至记录运行时环境与 CLI 版本，便于排查问题）。
   - **最佳实践专栏**：作者写经验踩坑文章，正文里可**关联具体的 Skill/MCP/Spec 资源卡片**，读者看完文章能一键复制 AI 指令把文中提到的工具一起装走。**「经验文章 → 一键装走文中工具」是把内容流量转化为生态安装量的神来之笔。**
6. **Harness Engineering（驾驭工程）五要素**
   ASDM 强调给 AI 的不只是提示词，而是：**约束（Constraints）、上下文（Context）、验证（Validation）、修复（Repair）、生命周期（Lifecycle）**。技能包里的脚本和验收规则负责「自动检查 AI 的输出对不对」，这比祈祷模型一次写对可靠得多。
7. **面向真实网络与信任约束的离线/受控分发**
   内网无外网 → 每个 MCP 目录把 npm 依赖 `.tgz` 全部打好带走；CLI 提供 standalone/offline 安装包、SHA256 校验与原子替换自更新；资源支持按组织/项目/公开分级可见（受控下发）。这映射到 Steam 世界极其贴切：**国内玩家访问 Steam 接口经常丢包超时、用户极度担心 Cookie 被盗**——「离线可装、权限透明、本地运行」就是我们的信任基石。
8. **方法论 + 2 小时/1 天 Workshop + 双语手册 + 遥测自反馈**
   不只丢一个 SDK，而是用 `workshops`（约 2 小时的完整示例项目实战、1 天的进阶交付营）手把手带新人走完「环境准备 → 上下文构建 → 工程规范安装 → 完整特性开发」四阶段，并用遥测指标度量场景成功率与提效倍数，持续迭代工具包。

### 2.3 什么不能照搬：SteamPlus 与 ASDM 的土壤不同

| 维度 | ASDM | SteamPlus（必须坚持的路线） |
| :--- | :--- | :--- |
| 目标用户 | 企业研发团队、私有化部署、付费平台 | 全球 Steam 玩家、脚本作者、独立开发者、AI 爱好者 |
| 部署哲学 | 内网私有云、K8s、组织审批、离线介质导入 | **GitHub 开源 + 本地运行 + 零/轻服务端依赖**；能纯前端就不起后端，能 stdio 本地 MCP 就不强制云端 |
| 商业与许可 | 商业授权 + AGPL 核心 | MIT / GPL 开源为主，作者保留著作权，免费工具是社区基本盘 |
| 核心壁垒 | 研发流程方法论与代码本体图谱 | **对 Steam 页面、接口、市场规则、玩家痛点的深刻理解 + 本地信任 + 流量入口** |

> **结论：取 ASDM「资产标准 + CLI 分发 + AI 友好安装 + 资源广场激励闭环」之神，不照搬其「重型私有化平台」之形。**

---

## 3. SteamPlus 现状家底与七大差距诊断

### 3.1 我们手里的好牌（可复用家底）

| 层 | 已有资产（真实存在） | 在开发者生态中的潜在价值 |
| :--- | :--- | :--- |
| 玩家触达 | `SteamPlus-Crx`（35 模块 / 113 开关、本地包自动更新）、`steamkit.cn`（脚本/工具/应用三频道与主题皮肤） | 新作品冷启动的天然流量池；扩展模块可直接承接高口碑社区脚本 |
| 数据底座 | `steam-sdk`（TS ESM / Go / Python，各 12 个稳定 API、429/5xx 退避重试、价格主单位归一）、`steamlive-site`（折扣库、全球价格、20,000+ 游戏标签缓存、史低与在线人数） | 第三方开发者不必从零处理 Steam 价格分/元换算、跨区接口与重试逻辑 |
| 脚本共享层 | `steam-namespace`（`@require` 共享库、`@resource` 数据 JSON、提示词 JSON，经 jsDelivr / raw CDN 分发）、`steam-ai-agent`（页内 ReAct 引擎，10 个实时工具与 `sctl` 本地桥） | 已有「共享库 + 共享数据 + 跨脚本桥」雏形，稍加规范即可成为脚本插件平台 |
| AI 接口与技能雏形 | `steam-mcp-server`（10 个只读工具，Standalone + Bridge 双模式，Claude/Cursor 配置已验证）、SteamFolio 自带 10 工具 MCP、`steam-namespace/data/saa-skills.json`（面向浏览器端玩家助手的技能库分发副本） | MCP 协议栈、stdio 测试与 Bridge 链路已打通；`saa-skills.json` 证明「技能 JSON 打包分发」思路在运行时侧已跑通过一次 |
| 自动化与分发 | `steamplus` Go CLI、`homebrew-tap`（Formula + Scoop）、`steamplus-price-action`（GitHub Action CI 通过）、`steam-price-alert`（Telegram/Discord/RSS + 在线个人 RSS 生成） | 终端分发与 CI 集成已有样板，开发者作品可直接复用推送通道做「降价/上新通知」 |
| 社区机制种子 | steamkit.cn 投稿中心（zip 后缀/路径穿越/符号链接校验、每小时 3 次限频、图形验证码）、作者页创作脉冲、权限说明、交互演示与实拍截图、QQ 交流群 | 投稿安全初筛与作者展示意识已经具备，远好于从零起步 |

### 3.2 七大差距矩阵（G1–G7）

| 编号 | 差距维度 | 现状与核心痛点 | ASDM 对照形态 | 不补齐的后果 |
| :--- | :--- | :--- | :--- | :--- |
| **G1** | **开发者工具链缺位**（无 `spx` 开发者 CLI） | 现有 `steamplus` CLI 是给玩家查价格的，不是给开发者干活的。写脚本没有脚手架、本地热重载预览、Steam DOM Mock/Playwright 测试、统一打包命令。 | `asdm` Bootstrapper CLI（init 依赖安装、多目标写入、publish 打包上传） | AI 生成代码后还要人肉调试，发布全靠手工，效率卡在石器时代 |
| **G2** | **编码 AI 的 Skills / Specs 空白** | `saa-skills.json` 是**给玩家回答问题**的运行时技能，不是**教 AI 写代码**的开发技能。没有官方 Steam DOM 规约、接口限流规约、市场手续费公式库、权限最小化规范。 | 72 个 Skills + 14 个 Specs + `SKILL.md` / `INSTALL.md` 规范 | 每个作者各自向 AI 描述背景，AI 写出脆弱选择器、乱发请求触发 429、甚至误写交易逻辑 |
| **G3** | **MCP 数量少、偏只读、偏玩家侧** | 通用只有 `steam-mcp-server`（10 个只读查询）+ SteamFolio 本地分类 MCP。缺「帮开发者造应用」的开发型 MCP、缺安全的授权写操作 MCP、缺公网 Remote MCP 与一键写入各 IDE 配置的安装器。 | 21 个 MCP 目录化分发（含离线依赖包 + `config.json` 模板）+ 托管 MCP + CLI 安装 | 开发者做 Steam 应用时 AI「眼瞎手短」，查不到页面结构、试不了接口；做好产品后也无法被外部 Agent 直接调用 |
| **G4** | **数据 API 与上下文开放不足** | Steam 官方接口 CORS、登录态、频率限制复杂；SteamLive 数据能力强，但面向第三方开发者的公开 API Key、配额、CORS 策略与 SLA 尚未形成标准产品。`steam-namespace` 只存分发副本、走 `@main` 可变分支（jsDelivr 缓存 ~12h），无 `.d.ts` 类型声明、无语义化版本 pin。 | `contexts` + `specs` + AOS 语义查询层（把源码预索引成精简结构化上下文供 AI 毫秒级查询） | 第三方应用稳定性受制于 Steam 改版与 CDN 缓存不确定性，开发者不敢在生产/长期工具中依赖 |
| **G5** | **分发上架割裂、审核靠人肉** | 脚本强依赖脚本猫外部 ID，steamkit.cn 详情页主要跳脚本猫而**无 GitHub 源码仓库链接**；作者更新要在多处重复发布；人工审核 + Steam64 字符串署名 + QQ 联系，无 GitHub 账号绑定与 CI 自动同步。 | Git 仓库注册表 + `publish` CLI + 后台资源库分级权限 + 平台同步 | 作者发版链路长、归属感弱；脚本作者在自己的 GitHub 上积累不了 Star 与口碑，平台也拿不到源码可审计性 |
| **G6** | **文档、模板与实战样板断层** | 有 `/products/` 仓库索引、`/help/` 用户帮助，但**没有开发者门户**（API 文档、Quickstart、模板库、`llms.txt`、端到端 Workshop）。28 个公开仓库绝大多数 Star 接近 0，外部自然发现流量很小。 | `asdm-docs` 双语站 + `workshops` 实战示例 + 分步操作手册 + FAQ | 新人搜不到「怎么 5 分钟写一个 Steam 工具」，0→1 第一步就流失 |
| **G7** | **激励运营与治理机制薄弱** | 有作者页与创作脉冲，但缺跨作者排行榜、最佳实践 UGC 专栏、成长认证徽章、Bounty 悬赏与创作赛事。组织级 `CONTRIBUTING` / `SECURITY` / `CODE_OF_CONDUCT` 等在 `ROADMAP.md` 中列为 P2-1 且尚未完成。 | 三维度×四周期排行榜、个人主页、最佳实践关联资源、组织/项目权限、遥测反馈闭环 | 作者只有一次性投稿热情，缺乏持续维护和拉新动力，社区永远只是「几个老面孔」 |

> **诊断总结**：SteamPlus 现在是一个**「产品矩阵不错的开发团队 + 一个脚本展示投稿站」**，还不是一个**「让陌生人自助成功」的平台**。差距的核心不在某几个工具缺失，而在于 **G1 工具链 + G2 规约技能 + G5 自动发布** 这条主干没有打通；MCP（G3）与运营激励（G7）则是主干打通后的放大器。

---

## 4. 总体愿景与目标生态架构

### 4.1 愿景、定位与三条价值主张

- **生态愿景**：**人人皆可造 Steam 工具 —— 让开发者在 AI 助手的陪伴下，从一句想法出发，10 分钟跑通原型、1 小时提交上架，让作品同时服务全球玩家与 AI Agent。**
- **品牌延续**：坚守 `steamkit.cn` 的口号精神——**「让工具回归简单，让数据留在本地」**，把「本地优先、开源透明」做成 SteamPlus 区别于闭源助手、盗号工具与云端黑盒插件的最大差异化竞争力。
- **三条核心主张**：
  1. **AI 原生（Build with AI, Built for AI）**：开发工具写给 AI 用（Skills/Specs/MCP），产出的工具也能被 AI 调用（MCP / Agent Bridge / AI 安装指令）。
  2. **本地优先 · 数据不出机器**：默认零数据上传，任何网络访问显式声明权限与域名；写操作可解释、可预览、可撤回。
  3. **开源开放 · 一次创作多端生长**：脚本做得好，可以被收编进 `SteamPlus-Crx` 模块、转成在线网页工具、封装成 MCP 或打包进桌面客户端——作者署名与开源协议全程保留。

### 4.2 双飞轮模型

- **创作者供给飞轮**：AI Skills + 脚手架降低创作门槛 → 更多外部作者做出好作品 → 玩家使用量与好评增长 → 排行榜/流量/赞赏/Bounty 回报作者 → 作者持续迭代并带来新作者。
- **AI 消费飞轮**：MCP 与 Agent 技能规范统一 → Claude / Cursor / CodeBuddy / WorkBuddy 等 AI 助手「会开发 Steam 应用，也会使用 Steam 工具」→ 玩家通过自然语言驱动 Agent 使用生态服务 → 新的对话式需求反过来催生更多 MCP 与工具。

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
      C2["npm @steamplus 包族 + 版本化 steam-namespace + d.ts"]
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

> 注：上图中 L5 部分条目、`/vision/` 与 `/products/` 已上线；`developers/` 门户、`spx`、新 MCP 与新 Skills 均为本蓝图规划项。

---

## 5. 0→1 开发者旅程设计（从「数周人肉」到「10 分钟闭环」）

### 5.1 两类典型开发者画像

- **画像 A：AI 辅助的新手创作者（占未来增量的 70%+）**
  例如一位 Steam 重度玩家，懂一点基础逻辑甚至零代码，平时用 Claude Code / Cursor / WorkBuddy / CodeBuddy。想做一个「Steam 购物车内凑单满减与跨区史低小助手」。他不需要先读一个月 Steam API 文档，需要的是**一段能跑通的官方模板 + 一个懂 Steam 规则的 AI Skill + 一条不会卡审核的上架命令**。
- **画像 B：专业独立开发者**
  熟悉 TypeScript / Go / Python / Rust，想开发专业 MCP Server、数据 SaaS、GitHub Action 或桌面应用。他需要**稳定的 SDK 语义化版本、清晰的 SteamLive API Key/配额、无 CORS/429 暗坑的数据服务、可嵌入 CI 的发布工具**。

### 5.2 现状 vs 愿景旅程对比

| 阶段 | 现状旅程（痛点） | 愿景旅程（目标 SLO） |
| :--- | :--- | :--- |
| 起步 | 找现有脚本源码复制改，或从零查 Steam 接口；不知道 `@match`/`@connect`/手续费怎么写 | 对 AI 说一句需求（自动触发对应 Skill），或运行 `spx init` 选模板；**5 分钟内本地跑起来** |
| 编码与调试 | AI 凭记忆写选择器，Steam 改版后失效；跨域 403/429 反复踩坑 | Skill 自动加载 `spec-steam-*` 规约，调 `steam-dom-mcp` 查真实页面结构、调 `steam-api-probe-mcp` 试接口；限流与退避代码模板自带 |
| 测试 | 手动刷新 Steam 页面点点看，易漏异常分支 | `spx test` 拉起 Playwright + Steam 接口 Mock，自动验证核心交互、无 JS 报错、无外发隐私请求并截详情页实拍图 |
| 打包与发布 | 手改 `@version`、传脚本猫、填 steamkit.cn 表单、等人工审、QQ 群问进度（数天到数周） | `spx publish` 自动升版本、生成 README 与权限说明、AST 自检、打 zip/user.js、建 GitHub Release 并推送 steamkit.cn 审核接口（**10 分钟提交，低风险目标 10 分钟自动审，敏感权限 < 48h**） |
| 分发与传播 | 只有脚本猫页和 steamkit.cn 卡片，无源码仓库沉淀 | 自动绑定公开 GitHub 仓库/目录，详情页提供脚本猫直装 + 源码 + AI 安装指令；进入新作者榜与每周精选曝光 |

### 5.3 未来目标交互示意（**规划态，命令尚未实现**）

> 以下 CLI 参数为蓝图设计目标，方便理解体验形态；**当前可用的真实安装与开发命令请见下方 5.4 节**。

```bash
# 1) 安装开发者 CLI（规划发布 npm @steamplus/spx）
npm install -g @steamplus/spx

# 2) 用模板创建项目（userscript | webtool | mcp | crx-module | saa-skill）
spx init deal-helper --template userscript --agent cursor

# 3) 本地开发：热重载预览页 + Steam 接口 Mock，改代码立即生效
spx dev

# 4) 一键体检：权限最小化、限流封装、外联域名审计、Playwright E2E 与截图生成
spx test

# 5) 发布：打包 → 签名 → 推 GitHub → 同步 steamkit.cn 投稿审核
spx publish --github --market steamkit.cn
```

同时，资源详情页（例如 `steamplus-userscript-creator` Skill）提供「**复制 AI 安装指令**」按钮，一键生成如下文本，粘贴给任意编码助手即可自动安装（借鉴 ASDM「安装到 AI Agent」机制，但去掉「必须先装重型私有平台」的前置门槛）：

> 请帮我安装 SteamPlus 开发技能 `steamplus-userscript-creator`（v1.0.0）。如果本机有 `spx`，请执行 `spx skill install steamplus-userscript-creator --agent cursor`；否则请从 `https://github.com/steamplus-kit/steamplus-skills/releases` 下载该 Skill 的 zip 包，解压到本项目 `.cursor/skills/steamplus-userscript-creator/` 目录。安装后请先阅读其中的 `SKILL.md` 与 `INSTALL.md`，遵循引用的 `spec-userscript-security` 安全规约，然后帮我实现：〈在此描述你想要的 Steam 功能〉。

### 5.4 今天就能起步的真实命令（已上线、非规划）

在愿景组件完工前，开发者现在就可以用以下已验证能力开始创作：

```bash
# 玩家/开发者终端工具 steamplus CLI（Go，已发布 v0.1.0 五平台二进制）
go install github.com/steamplus-kit/steamplus@v0.1.0
# 或：brew install steamplus-kit/tap/steamplus
# 或 Windows：scoop bucket add steamplus-kit https://github.com/steamplus-kit/homebrew-tap && scoop install steamplus-kit/steamplus

# steam-sdk（TypeScript，零运行时依赖，在 npm registry 上架前用不可变 tag tarball 安装）
npm install https://github.com/steamplus-kit/steam-sdk/archive/refs/tags/v0.1.0.tar.gz

# steam-mcp-server（预编译 Release 包，Claude / Cursor 直接配置 stdio 运行）
npm install -g https://github.com/steamplus-kit/steam-mcp-server/releases/download/v0.1.0/steamplus-mcp-server-0.1.0.tgz

# Go SDK 子模块（已按独立 tag 发布）
go get github.com/steamplus-kit/steam-sdk/go@v0.1.0
```

---

## 6. MCP Server 矩阵规划

### 6.1 设计原则

1. **按域拆分，拒绝「巨无霸 MCP」**：单个 MCP 的工具数建议控制在 8–25 个之间，避免工具定义吃光模型上下文、降低选择准确率。`steam-mcp-server` 保持核心通用查询，垂直高阶场景拆专业包。
2. **统一基于 `steam-sdk`**：所有官方 MCP 共享 `steam-sdk` 的数据源降级、价格主单位、重试与错误模型，不重复造轮子。
3. **本地 stdio 优先，Remote HTTP 补充**：涉及个人 Cookie/库存/交易的能力坚持**本地 stdio + Bridge 连接用户自己的浏览器**，不让用户的登录态离开自己的机器；纯公开数据可提供托管 Remote MCP 方便轻量客户端接入。
4. **写操作三级安全护栏（贯穿所有 MCP）**：
   - **L0 只读**（查价、查库存、查页面）：自由调用，带缓存与限流。
   - **L1 低风险写**（本地筛选、生成报表草稿、修改非交易偏好）：默认 Dry-Run 返回变更预览，Agent 确认后执行。
   - **L2 资金/市场/库存写**（上架、改价、下架、报价、删忽略项）：**强制 Dry-Run 预演 + 单次确认令牌（TTL 过期）+ 单笔金额/数量硬上限 + 冷却节流 + 连续失败熔断 + 完整审计日志**，绝不允许 AI 在循环里盲目自动重试资金操作。

### 6.2 开发向 MCP（**新建最优先，直接服务「从 0 到 1 造应用」**）

这一类是 ASDM 语义层思想在 Steam 开发场景的落地——不让 AI 盲读几千行 HTML 或猜接口，而是给它精确的探针与校验器。

| MCP 名称（规划 ID） | 优先级 | 解决的痛点 | 规划核心 Tools 举例 |
| :--- | :--- | :--- | :--- |
| **`steam-devkit-mcp`** | P0 | AI 不知道官方目录结构、模板参数与打包规范，手搓配置容易错 | `list-templates`、`scaffold-project`、`validate-manifest`、`build-package`、`get-publish-checklist` |
| **`steam-dom-mcp`** | P0 | Steam 频繁改 React 页面，AI 幻觉出不存在的 CSS 选择器，或直接读取几万行 DOM 撑爆上下文 | `inspect-page-structure`（输出精简区域树）、`find-selector`（按语义找稳定选择器并验证匹配数）、`probe-global-var`（如页面内嵌初始化数据对象结构摘要）、`capture-element-shot` |
| **`steam-api-probe-mcp`** | P0 | 开发者不知道接口参数、返回字段单位（分/元）、cookie/sessionid 要求与 429 阈值 | `search-endpoint-doc`、`try-store-api`（内置令牌桶限速与安全代理）、`try-webapi-schema`、`calc-steam-market-fee`（买家价↔卖家到手价双向精算，自动跳过手续费空档） |
| **`steam-audit-mcp`** | P1 | 上架前没人帮作者系统排查盗号风险、越权 `@connect`、危险 API 与 License 冲突 | `audit-userscript-ast`（扫描 `eval`/`Function`/混淆/敏感 API 外联）、`audit-webtool-zip`（校验静态白名单与入口）、`diff-permissions`（对比声明权限与实际代码使用）、`check-license` |

### 6.3 数据、场景与托管 MCP（让做好的应用被 AI 直接调用）

| MCP 名称 | 类型与优先级 | 定位与关键能力 |
| :--- | :--- | :--- |
| `steam-mcp-server`（**已有 v0.1.0**） | 扩容 · P0 | 现有 `get-library` / `get-price` / `get-price-history` / `get-achievements` / `get-family-shared` / `get-wishlist` / `get-player-count` / `get-deals` / `search-games` / `get-game-details` 共 10 个只读工具基础上，扩展标签检索、折扣日历与评测摘要等能力至 **20 个左右核心只读工具**；同时发布 npm 正式包 |
| `steam-market-mcp` | 新建只读 · P1 | 专注社区市场分析：物品深度搜索、在售/求购盘口聚合、饰品价格多源对照、跨区到手价与挂刀比例计算、历史成交波动（只读，保护账户安全） |
| `steam-library-bridge-mcp` | 强化现有 Bridge · P1 | 通过本地 Bridge（复用 `steam-ai-agent` 的 `sctl` / 受控本地通道）读取**本人登录态下**的完整库存、徽章卡牌、家庭共享、好友关系与市场挂单；L1/L2 写操作严格执行 6.1 护栏 |
| `steam-local-client-mcp` | 新建本地 · P2 | 只读解析玩家本机 Steam 库文件夹与配置（如库目录、本地安装清单），方便做磁盘空间/多库管理小工具；坚持零进程注入 |
| `steamplus-hosted-mcp` | Remote MCP · P2 | 公网 Streamable HTTP + API Key 鉴权的远程 MCP 网关，对外提供只读折扣/史低/游戏元数据/标签查询，带按 Key 配额与缓存；让网页 Agent、手机 Bot、不支持本地命令的客户端也能即插即用 |
| SteamFolio MCP（生态伙伴已有） | 接入目录 · P1 | 将 SteamFolio 已有的 10 工具游戏库自动分类 MCP 收录进官方资源目录并标注外部作者署名，探索与 `steam-mcp-server` 共享底层缓存 |

### 6.4 MCP 分发与一键接入标准

- 每个 MCP 仓库标配：中英双语 README、`mcp.json` / Claude Desktop / Cursor / CodeBuddy / WorkBuddy 配置片段（提供 `command + args` 与 Windows `cmd /c` 兼容写法）、官方 `@modelcontextprotocol/sdk` stdio E2E 测试。
- **离线依赖兜底**：针对国内网络与无外网环境，学习 ASDM 提供 `npm pack` 预编译 tgz（内含构建产物）与必要的离线依赖包，Release 直接下载解压即跑。
- **CLI 一键配置**：`spx mcp install <id> --agent claude|cursor|codebuddy|workbuddy` 自动把对应 server 的 `command`/`args`/`env` 合并写入用户或项目的 MCP 配置文件，免去手改 JSON 格式出错。
- 外部渠道：同步提交官方 MCP Registry 与主流 MCP 导航站，提升海外开发者自然搜索量。

---

## 7. Skills 与 Specs 矩阵规划

> **为什么把 Skills 排在重资产平台之前？**
> 一套高质量 Skill + Spec 的开发成本远低于一个独立平台，却能在 2 周内让成千上万已经装了 Cursor / Claude Code / CodeBuddy / WorkBuddy 的开发者立刻获得「AI 帮你写合规 Steam 脚本」的能力。**Skills 是 0→1 阶段投入产出比最高、最先该做的杠杆。**

### 7.1 先分清三种容易混淆的「技能」

| 概念 | 服务谁 | 装在哪里 | 格式 | 当前状态 |
| :--- | :--- | :--- | :--- | :--- |
| **Specs（开发规约）** | 编码 AI（写代码时遵守的约束） | 项目规则文件 / Skill 引用（`.cursor/rules`、`AGENTS.md`、`CLAUDE.md` 或 Skill `references/`） | 结构化 Markdown（规约条目 + 正反例代码） | **空白，P0 待建** |
| **开发 Skills（编码技能）** | 编码 AI（Claude Code、Cursor、WorkBuddy、CodeBuddy 等） | 各 Agent 的 skills 目录 | `SKILL.md` + `references/` + `scripts/` + `INSTALL.md` + `skill.json` | **空白，P0 待建** |
| **SAA 运行时技能** | 玩家用的 Steam AI Agent 对话助手（脚本内 ReAct 引擎） | 浏览器用户脚本内（通过 `@resource` / CDN 加载） | 结构化技能 JSON（标题/摘要/适用场景/正文体，见 `saa-skills.json`） | **已有内部雏形**（`hub-skill` 等），未来开放社区投稿 |

三者要协同：开发 Skill 产出 `.user.js` 时，还可以顺手按规范产出一份 SAA 运行时技能描述，让玩家的 AI 助手也知道这个新装的脚本该怎么配合。

### 7.2 Specs 规约底座（6 套，P0，所有 Skill 共享引用）

| Spec ID（规划） | 核心内容（用规则文本 + 正反例消除 AI 幻觉） |
| :--- | :--- |
| `spec-steam-dom-spa` | Steam 商店/社区/新版 React 市场页 DOM 特征与已知稳定锚点、`g_rgAppInfo` 等页面数据读取优先级、History pushState / React Router 页面切换监听、MutationObserver 防重复注入与清理规范 |
| `spec-steam-api-rate-limit` | Store / Community / WebAPI / 免 Key 接口清单、CORS 限制、`sessionid` 与 `SteamLoginSecure` 获取与红线（绝不外发）、429/5xx 指数退避与抖动、请求并发上限与批量合并、CSV/JSON 导出规范 |
| `spec-userscript-security` | `@grant` 与 `@connect` 最小化原则（禁止无脑 `GM_xmlhttpRequest` 通配所有域名）、禁止 `eval`/动态远程代码执行、禁混淆、交易类操作必须用户点击确认与防重复提交、GPL/MIT License 标注规范 |
| `spec-webtool-localfirst` | steamkit.cn 静态 zip 规范（入口 `index.html`、白名单文件类型、≤100MB、禁可执行与动态脚本）、本地文件解析零上传自检、封面图走官方 CDN 与降级占位、数据本地缓存与隐私清除按钮 |
| `spec-mcp-conventions` | MCP stdio stdout 纯净性（日志走 stderr，严禁污染 JSON-RPC）、`@modelcontextprotocol/sdk` 标准用法、工具描述与输入 Schema 编写规范、错误结构化返回、写操作三级护栏实现模板 |
| `spec-ui-theme-tokens` | SteamPlus 品牌深色/浅色玻璃拟态设计令牌（色彩、间距、圆角、字体、暗色对比度 ≥ 4.5）、响应式断点（≥1920 桌面到 390 手机无横向溢出）、无障碍（键盘可达、`prefers-reduced-motion`、语义标签） |

### 7.3 第一批 Skills（P0，8 个，让 0→1 直接跑通）

| Skill ID（规划） | 触发场景 | 内含能力（SKILL.md + 脚本） | 最终交付物 |
| :--- | :--- | :--- | :--- |
| `steamplus-userscript-creator` | 「帮我写一个 Steam 页面增强脚本」 | 引导明确目标页面与权限 → 引用 DOM/限流/安全 Specs → 生成标准 `.user.js`（含元数据块、`@require` 共享库接入、SPA 挂载骨架） → 生成测试 | 可直接在 ScriptCat / Tampermonkey 安装测试的脚本项目 |
| `steamplus-webtool-builder` | 「我想做个不用装扩展就能用的网页小工具」 | 套用官方 UI 令牌与组件模板 → 本地解析/计算逻辑 → 自包含静态打包脚本 → 自动按 `spec-webtool-localfirst` 检查目录与体积 | 符合 steamkit.cn 投稿规范的 zip 包 + 预览页 |
| `steamplus-mcp-builder` | 「我想做一个查询 XX 的 Steam MCP Server」 | 基于 `steam-sdk` 与 `@modelcontextprotocol/sdk` 生成工程 → 实现 tools 与错误模型 → 生成 stdio E2E 测试脚本与四端客户端配置示例 | 可运行、带测试与 README 的 MCP Server 仓库骨架 |
| `steamplus-sdk-data` | 「调用 `steam-sdk` 查价格/库存/成就」 | TS ESM / Go / Python 三语言标准调用范式、SteamLive 与官方源回退逻辑、价格单位与空值语义避坑表 | 准确的数据访问代码片段与类型安全封装 |
| `steam-dom-mapper` | 「Steam 这个页面的按钮/价格/列表怎么选」 | 与 `steam-dom-mcp` 协同，对指定 URL 输出候选选择器列表、稳定性评级与回退链路（优先 `data-featuretarget`/结构特征，慎用易变哈希类名） | 经过实页验证的 DOM 提取模块 |
| `steamplus-test-pilot` | 「帮我测一下这个脚本有没有 bug、安不安全」 | Playwright 脚本模板：Mock Steam 登录态/接口、SPA 路由切换、边界条件、控制台 `pageerror` 监听、网络请求域名白名单审计、详情页实拍截图生成 | 测试报告（含截图）与上架用素材 |
| `steamplus-publish-pilot` | 「帮我把做好的脚本/工具发布上架」 | 检查版本号与 Changelog、自动生成权限说明表与功能简介（适配 steamkit.cn 详情页字段）、整理开源 LICENSE、生成 Git 提交与 Release 说明并引导执行发布命令 | 发布就绪的仓库 commit / zip 制品与投稿信息草稿 |
| `steam-i18n-l10n` | 「让脚本支持中文/英文/多语言」 | Steam 界面多语言文本定位技巧（避免硬编码中文按钮文案导致英文用户失效）、语言参数与 `Accept-Language` 规范、词条外置文件结构 | 可维护的 i18n 词条模块与接入代码 |

### 7.4 第二批 Skills（P1，8 个，向多端与专业领域扩展）

| Skill ID（规划） | 目标与亮点 |
| :--- | :--- |
| `steamplus-crx-module` | 教外部开发者按 `SteamPlus-Crx` 的模块规范（注册、独立开关、权限声明、状态面板集成）提交第 36+ 个模块 PR，把高口碑脚本平滑升级为官方扩展内置功能（保留署名） |
| `saa-runtime-skill-creator` | 开放社区为 Steam AI Agent 玩家助手编写**运行时技能**：按 `saa-skills.json` Schema 编写「何时用/何时不用/步骤/禁忌」与辅助脚本，经校验后进入 CDN 技能库分发 |
| `steam-script-security-audit` | 训练 AI 识别 Steam 脚本特有的恶意模式（交易报价劫持、假市场 API 域名钓鱼、Cookie/令牌外泄、伪装的 0 元购诱导点击），辅助作者自查与平台复核 |
| `steam-market-math` | 封装 Valve 市场手续费分段费率、最小货币单位取整空档（如买家 22 分对应卖家到手区间）、跨币种汇率与挂刀比例标准算法，杜绝 AI 算错一分钱 |
| `steamplus-gamevault-plugin` | GameVault（Millennium / Steam Deck Decky）插件脚手架与本地 API 调用规范，把 SteamPlus 数据能力带进 Steam 客户端与大屏模式 |
| `steam-replay-theme` | 为 `steam-replay` 贡献新的年度回顾主题皮肤与 Canvas 图表组件，复用隐私脱敏与二维码分享标准 |
| `steamplus-cli-extension` | 为 `steamplus` Go CLI 贡献新子命令或为 CI 编写新的 GitHub Action，统一 `--json` 输出契约与海外网络回退策略 |
| `cross-platform-catalog` | 基于现有工具箱积累的 Epic / GOG / XGP / Switch / PS Plus / SteamDB 索引经验，教 AI 做跨平台游戏 ID 对齐与元数据聚合工具 |

### 7.5 第三批 Skills（P2，4 个，治理与知识传播）

- `steamplus-doc-writer`：一键把仓库生成结构清晰的 README 与「最佳实践」社区文章草稿（自动关联本仓库资源卡片）。
- `steamplus-release-changelog`：从 commit 与 diff 生成脚本猫/steamkit.cn/GitHub 三端兼容的更新日志（脚本猫不支持复杂 Markdown，需输出兼容纯文本版）。
- `steamplus-workshop-tutor`：**AI 教练 Skill**——不是直接替学员写完，而是按 Workshop 关卡分步提问、检查学员代码、给出提示并运行验证脚本，复刻 ASDM 的 FDE 教练模式。
- `awesome-steam-curator`：维护 `awesome-steam-tools` 策展清单与社区生态图谱。

### 7.6 Skills 工程与分发标准（`steamplus-skills` 仓库）

规划新建公开仓库 `steamplus-kit/steamplus-skills`（对标并升级 `asdm-core-assets`）：

```text
steamplus-skills/
├── README.md
├── skills-registry.json            # 官方注册表：id、version、author、category、agents、sha256、updatedAt
├── specs/                          # 6 套共享 Specs（specs-registry.json）
│   └── spec-userscript-security/
├── skills/                         # 各 Skill 源码目录
│   └── steamplus-userscript-creator/
│       ├── skill.json              # 机器可读元数据（版本、依赖 spec、支持的目标 Agent 列表）
│       ├── SKILL.md                # 标准 frontmatter (name, description) + 工作流指令
│       ├── INSTALL.md              # 给 AI Agent 看的安装后配置说明
│       ├── README.md               # 给人看的介绍、截图与示例对话
│       ├── references/             # 精简引用规约（按需读取，控制上下文占用）
│       ├── scripts/                # 辅助脚手架/校验脚本（Node/Python 标准库优先，零重依赖）
│       └── evals/                  # ★ 比 ASDM 更进一步：每个 Skill ≥3 条真实 Prompt 评测用例
└── .github/workflows/
    ├── validate-skills.yml         # PR 校验 frontmatter、链接、脚本单测、evals 结构
    └── package-skills.yml          # push main 或 tag 自动打包 zip/tgz 并发布 GitHub Release
```

- **支持的目标 Agent 目录映射**（`spx skill install --agent <name>` 负责写入，也支持纯 AI 指令手动解压）：
  - Claude Code → `.claude/skills/`（项目级）或 `~/.claude/skills/`（用户级）
  - Cursor → `.cursor/skills/`（同时兼容 `.cursor/rules` 规约软引用）
  - CodeBuddy → `.codebuddy/skills/`
  - WorkBuddy → `.workbuddy/skills/`
  - 通义灵码 → `.lingma/` 对应技能/规则目录（具体以各 Agent 当期公开规范适配为准）
- **不装 CLI 也能装**：详情页的「复制 AI 安装指令」同时提供 `curl` / `Invoke-WebRequest` 下载 zip 解压到目标目录的兜底指引，让任意联网编码 Agent 都能自助完成安装。

---

## 8. 七大应用形态与双站协同

> 本节厘清 `steamplus.cn`（品牌与开发者门户）与 `steamkit.cn`（玩家应用市场与创作者社区）的分工边界。

### 8.1 七大应用形态全景（不再只盯着油猴脚本）

| # | 应用形态 | 技术栈与门槛 | 分发渠道 | 适合哪类作者 | 平台扶持策略 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **用户脚本** | `.user.js`（ScriptCat / Tampermonkey），门槛最低 | steamkit.cn 脚本库 + 脚本猫 | 新手、前端爱好者 | 第一引流品类，`userscript-creator` Skill 重点服务 |
| 2 | **在线网页小工具** | 纯静态 HTML/JS zip，免安装、打开网页即用 | steamkit.cn `/tool` 工具箱 | 设计/产品/轻代码创作者 | 传播最快，天然适合社交分享与 SEO |
| 3 | **MV3 扩展模块** | TypeScript，遵循 `SteamPlus-Crx` 模块接口 | 官方扩展内置模块商店/开关列表 | 想获得十万级用户基数的作者 | 提供官方署名、GitHub 子仓 Owner 背书 |
| 4 | **SAA 运行时技能** | 技能 Markdown/JSON + 可选 JS 工具函数 | Steam AI Agent 内置技能库（`saa-skills` CDN） | Prompt 工程爱好者、懂游戏攻略的玩家 | 无需写复杂代码就能影响 AI 助手回答质量 |
| 5 | **开发 Skills / Specs** | `SKILL.md` + 规约 Markdown + 脚本 | `steamplus-skills` 仓 + 开发者资源中心 | 有工程方法论沉淀的开发者 | AI 时代的新基建，官方重点策展与评测 |
| 6 | **MCP Servers** | TypeScript / Python / Go（MCP SDK） | GitHub Release / npm / MCP Registry + 资源中心 | 后端/工具链开发者 | 让作品直接接入 Claude/Cursor 等全球 AI 客户端 |
| 7 | **独立桌面 / 客户端 / 掌机插件** | Rust (GPUI/Tauri)、Go、C#/Python、Millennium/Decky | GitHub Releases + steamkit.cn `/apps` + brew/scoop | 专业独立开发者（如 SteamFolio 作者） | 官方 `/products/` 与 `/apps` 双页曝光，提供 SDK 与推送底座支持 |

### 8.2 双站分工：不搞左右互搏，而是各司其职、底层互通

- **`steamplus.cn`（官方品牌与开发者门户主阵地）**
  - 已上线：`/` 品牌星核首页、`/products/` 开源仓库目录（每个公开仓库一个锚点）、`/help/`、`/feedback/`。
  - 本次新增：**`/vision/` 生态愿景页**（公开呈现本蓝图的精华与互动图谱，链接回 GitHub 完整文档）。
  - 规划新增：`/developers/` 开发者门户——承载 `spx` 文档、Specs/Skills/MCP 资源目录（带「AI 安装指令」复制按钮）、SteamLive 开放 API 文档与在线调试台、API 参考、Workshop 教程与 `llms.txt`。
- **`steamkit.cn`（面向玩家与创作者的应用市场与社区中心）**
  - 继续做深现有的**脚本、工具、应用**三大玩家频道与作者页，保持「本地运行，免费开源，数据不出机器」的玩家心智。
  - 升级「**创作者中心**」：支持 GitHub OAuth 登录绑定 Steam64（Steam OpenID），作者在这里管理全部形态的作品、看转化漏斗数据、发最佳实践文章、参与排行榜与 Bounty。
  - 远期可在 `steamkit.cn` 增设「AI 与 MCP」导航标签，直接镜像展示官方资源中心的 MCP/Skills 目录——玩家在逛脚本时能顺手发现「原来还有能给 AI 装的技能」。
- **底层统一 Registry**：作品与资源的元数据、版本、源码链接、权限审计结果存放在一份注册表（Git 仓 JSON + 服务端 DB 索引）中，GitHub Release / CI 一次发布，自动更新 `steamkit.cn` 市场卡片与 `steamplus.cn/products/` 条目，消除「两处手工改、信息不一致」。

---

## 9. 自动化上架流水线与可信安全

### 9.1 先肯定现有投稿机制做对了什么

`steamkit.cn/submit` 当前已有不少扎实的安全细节：静态 zip 文件类型白名单（拒 `.exe`/`.bat`/`.php`/`.py`）、拒绝 `../` 路径穿越、拒符号链接与加密压缩包、大小上限 100MB、图形验证码与每 IP 每小时 3 次防滥用限频，以及详情页的权限说明与人工审核。这些都应保留并继承。

### 9.2 目标发布流水线（Source-first：源码在 GitHub，同步到市场）

```mermaid
flowchart LR
    A["1 本地或 AI 开发<br/>spx init / Skill"] --> B["2 CI 自动测试<br/>spx test + Playwright E2E"]
    B --> C["3 安全门禁<br/>AST 扫描 + 权限 diff<br/>zip 规范 + License"]
    C --> D["4 不可变制品<br/>GitHub Release tag<br/>sha256 + provenance"]
    D --> E["5 自动同步 steamkit.cn<br/>spx publish / Action 推送"]
    E --> F{"6 分级审核"}
    F -->|低风险只读且权限未扩大| G["自动过审<br/>目标 < 10 分钟"]
    F -->|涉及市场/交易/新域名| H["人工复核<br/>SLA < 48h"]
    G --> I["7 双站上架 + 数据看板"]
    H --> I
```

**为什么 Source-first（GitHub 优先）是双赢？**
- 对作者：每次发版自动更新 GitHub Release 与 `steamkit.cn` 作品版本，自己的 GitHub 仓库涨 Star、积累开源履历，社区 PR 可以直接合并进你的脚本（现在是「社区补丁合并」写在脚本描述里，未来直接在 GitHub PR 完成）。脚本猫仍然作为**可选同步渠道**保留，不再作为唯一事实源。
- 对平台与玩家：每一行上架代码都能追溯到公开 commit 与 CI 构建产物（SHA256 比对），杜绝「GitHub 一套干净源码、脚本猫另一套藏后门代码」的信任盲区。

### 9.3 三条不可妥协的信任红线（写进愿景也是写给未来的审核标准）

1. **Cookie / 令牌零外泄（本地优先的底线）**
   默认禁止脚本把 `sessionid`、`SteamLoginSecure`、WebAPI Key 或完整库存隐私发送到作者自建或第三方未知服务器。确需调用远端接口时，必须在 `@connect`、详情页「权限说明」中列明，并由自动化 AST 扫描核对**代码中实际出现的网络域名 ⊆ 声明的 `@connect` 域名集合**，发现未申报外联域名直接拒审。详情页「权限说明」未来升级为「**实测运行时网络请求审计报告**」（Playwright 跑一遍记录真实发出的所有域名与请求类型）。
2. **第三方网页工具的源隔离（Sandbox Isolation）**
   当前 `steamkit.cn` 会种 `_csrf` Cookie 与本地偏好存储。社区上传的 zip 工具含有第三方编写的任意 JS，**绝不能在主站同源页面里裸奔执行**（否则恶意工具可读取主站接口/伪造投稿或钓鱼）。必须采用以下任一隔离方案并在架构上固化：
   - 使用带 `sandbox="allow-scripts"`（**坚决不加 `allow-same-origin`**）的沙箱 iframe 承载第三方 HTML 工具，所有下载/数据导出通过 `postMessage` 白名单协议中转；或
   - 部署到完全独立的隔离子域/独立源（与主站 Cookie 域隔离）。
3. **交易与账户安全分级护栏 + Valve 规则合规**
   - 涉及上架、改价、撤单、报价的操作必须具备**本地试算预览、明确二次确认、数量/金额上限与失败熔断**，杜绝 AI 或脚本失控批量改价造成玩家财产损失（现有头部脚本的「试卖 3 张 + 连续失败 3 次熔断 + 拒静默回退」就是行业最佳实践，应写入 `spec-userscript-security` 作为标准模板推广！）。
   - 所有生态作品须遵守 Valve《Steam 服务协议》（SSA）与 Web API 条款，禁止黄牛自动化扫货抢购破坏市场秩序、禁止任何盗号/钓鱼/诈骗辅助；显著标注「社区开源作品，非 Valve 官方出品」。MCP/脚本遇到接口 429 或风控信号必须退避停止而非硬闯。

---

## 10. 激励、成长与社区运营飞轮

> 作者为什么要来 SteamPlus，而不是只发在脚本猫或自己博客里？
> 脚本猫给他「安装量」，我们要在此基础上额外给他四样东西：**开源履历与归属感（GitHub 子仓 Owner）+ AI 时代的用户增量（MCP/Skills 分发）+ 被官方流量看见的机会（排行榜/精选/双站导流）+ 同行认可与荣誉（等级、徽章、年度创作报告）**。

### 10.1 认证主页、成长等级与排行榜

- **创作者认证与身份打通**
  - 支持 GitHub OAuth 登录 + Steam 账号 OpenID 登录绑定（替代手填 17 位 Steam64 数字，杜绝冒用他人 SteamID 署名）。所有作品展示**可点击的 GitHub 源码链接与作者 GitHub 头像主页**。
  - **子仓库 Owner 激励（非常关键的一招）**：外部作者的高口碑作品如果进入 `steamplus-kit` 组织名下（例如独立 MCP、独立工具或官方收编的模块），给原作者授予**该仓库的 Owner / Maintainer 权限**并设置清晰的仓库归属与 License，而不是把代码吞进官方大仓后作者变成无名贡献者。官方提供 CI、域名和流量背书，作者保留创作主导权。
- **成长与认证阶梯**（参考 Steam 徽章等级文化，用玩家熟悉的视觉语言表达）：
  - `见习造物主`：完成第一个作品提交（或完成 2h Workshop）。
  - `认证开发者`：≥1 个作品正式上架 + 源码公开 + 权限说明齐全 + 无安全违规。
  - `人气创作者`：累计安装 ≥ 1,000 或好评率 ≥ 4.5★（≥10 人评分）。
  - `金牌工坊`：≥3 款高口碑作品且近半年持续维护（呼应现有「近 52 周创作脉冲」数据）。
  - `生态共建伙伴`：深度参与 SDK / MCP / Specs / 安全审核共建，获组织页面署名与核心 Maintainer 提名权。
- **多维排行榜（对标 ASDM 并针对 Steam 优化）**
  - 三个榜单：**人气作品榜**（有效安装/下载，按日增量与总榜）、**口碑好评榜**（评分 × 评分数置信加权，防一人刷分）、**活跃贡献榜**（发版次数 + 最佳实践文章 + 社区 Issue/PR 互助积分，不只看作品数量，防止低质灌水）。
  - 四个时间窗：今日飙升 / 本周新秀（专门给新作者曝光位，避免老作者霸榜让新人绝望）/ 月度热榜 / 年度总榜。匿名可见。

### 10.2 务实的回报机制（不画无法兑现的饼）

1. **流量与曝光回报（0 成本、立即可做、对创作者最实在）**
   - 把首页「新春锦囊 Top 4」式的双作者推荐位扩展为常驻的「**新星造物主推荐位**」（算法倾斜给首次上架 30 天内的外部作者）。
   - 每周通过官方 RSS / QQ 群 / Steam 动态 / GitHub Release 发布「本周新作与更新精选」，并自动同步到官网 `/products/` 社区精选区。
   - 优质社区脚本获得官方收编进 `SteamPlus-Crx` 扩展模块的机会，保留原作者署名与源码链接。
2. **Bounty 悬赏榜（需求方与创作者对接）**
   - 官方定期发布带明确验收标准的悬赏 Issue（GitHub 标签 `bounty`），例如「适配 Steam 新版某页面 DOM」「编写某款热门游戏存档解析网页工具」「为 SDK 补齐某语言绑定测试」。
   - 奖励采用「量力而行、公开透明」的组合：小额赞助赏金（官方预算或社区赞助池）、Steam 礼品卡/周边，或官方流量包与认证加分。所有悬赏先公布规则再认领，完成后公开打款/发奖记录。
   - 同步策展 GitHub `good first issue`（适合新手第一单，赏金非必需，给官方合并与徽章）。
3. **赞赏直达与商业边界**
   - 平台坚持**基础工具免费开源、数据本地**的社区底色，但尊重作者劳动：详情页开放作者自填「爱发电 / GitHub Sponsors / 赞赏码链接 / Steam 愿望单」入口，**平台对作者自发赞赏 0 抽成**。
   - 远期可探索自愿付费的**商业模板授权、企业定制数据服务**（例如专业版 SDK 支持 SLA），但绝不把基础查价/脚本变成强制付费墙，也不向作者收取上架费。
4. **「创作者年度回顾」—— 最懂 Steam 用户的传播杀器**
   - Steam 玩家每年 12 月都在晒 Steam Replay（我们已有 `steam-replay` 生成器，UGC 分享链路已上线！）。
   - 我们可以顺手做一份「**创作者年度创作回顾**」海报：今年发布多少版本、修复多少 Issue、作品被安装多少次、覆盖多少款游戏、收获多少好评，一键生成与 `steam-replay` 同视觉语言的 1620px 分享长图（本地 Canvas 绘制、隐私可脱敏）。
   - 这是把平台数据转化为作者自传播裂变内容的天然引擎，几乎零额外获客成本。

### 10.3 内容与实战运营：解决「不敢写」和「写完就烂尾」

- **2 小时 Workshop 实战营（对标 ASDM QA Healthcare Workshop）**
  - 主题：《用 AI 做出你的第一个 Steam 小工具并上架》。
  - 提供：完整示例项目仓（可在线预览的开源小工具，如「Steam 礼物/送礼分析」「库存重复项清理预览器」）+ 分步 Markdown 手册 + 预置验收脚本 + AI 助教 Skill（`steamplus-workshop-tutor`）。学员跟着做完，手里就是一个符合上架标准、可直接提交的真实作品。
  - 进阶 1 天营：《打造你的第一个 Steam MCP Server》，产出接入 Claude/Cursor 的可用 MCP。
- **最佳实践专栏（UGC 经验库）**
  - 参考 ASDM「最佳实践」设计：支持 Markdown 图文文章（支持关联平台内脚本、工具、Skill、MCP 卡片），读者在文章底部一键复制「安装本文提到的所有工具」AI 指令。
  - 选题示例：《Steam 新 React 市场页改版适配实录》《如何让脚本批量请求不触发 429》《零后端纯前端解析几十万行 CSV 的性能优化》。好文章加精置顶并给予作者积分与徽章，让经验可检索、可复用（不再消失在 QQ 群几千条聊天记录里）。
- **季度 Steam Jam（48 小时主题创作赛）与 Demo Day**
  - 低门槛命题（如「让游戏库更好整理」「给 AI 加一个 Steam 超能力」「跨平台游戏管家」），不限形态（脚本/网页/MCP 均可参赛）。
  - 评审 = 玩家试玩投票（50%）+ 代码规范与安全分（30%）+ 创意分（20%）。获奖作品进首页推荐与 `/products/` 精选，获奖者获「造物主」限定徽章与周边。
- **把组织社区健康文件从 P2 提前到 P0**
  - 当前 `ROADMAP.md` 把 `CONTRIBUTING` / `SECURITY` / `CODE_OF_CONDUCT` / Issue & PR 模板 / Discussions 放在 P2-1。**如果要做生态，这些是基础设施，不应该排在一堆趣味小产品后面。**
  - 建议立即在 `.github` 组织仓库补齐组织级社区健康文件（GitHub 原生支持组织 `.github` 仓库兜底全组织仓库），开启 Discussions（`Q&A` / `Show and tell 作品秀` / `Ideas` / `RFC` 四个分类），把分散在 QQ 群里的问答沉淀为可搜索的公共知识。

---

## 11. 三阶段实施路线图与北极星指标

### 11.1 与现有 `ROADMAP.md` 的衔接调整建议

现有 `ROADMAP.md` 重点是**官方产品矩阵扩张**（bot、MCP、SDK、CLI、移动端、年度回顾），方向正确且多数已提前落地。要让生态起来，建议在此基础上做两点微调：

1. **优先级前移**：将 P2-1（社区健康文件 + Discussions）、P2-3（模板与 `awesome` 策展 + 样板）、P2-4（开发者文档站/多语言文档）中的「开发者向部分」**从 P2 提前到 Phase 1（P0/P1）**；把「开发者 `spx` CLI」与现有「玩家 `steamplus` CLI」并行推进（`spx` 可做成独立 npm 包，也可后续用 Go 重写，前期 Node/TS 与 npm 生态和 MCP SDK 最契合）。
2. **清掉外部卡点**：尽快用 npm Automation Token 完成 `steam-sdk`（npm 正式包名建议申请 `@steamplus/sdk` scope，避免裸名 `steam-sdk` 冲突）与 `steamplus-mcp-server` 的 npm 上架；完成 `steamplus-price-action` 的 Marketplace 网页勾选与 winget 提交。分发渠道越顺，外部作者教程越能写得干净利落（不必让读者复制一长串 GitHub tgz URL）。

### 11.2 三阶段实施计划（2027 愿景路线）

> 以下数量与时间为**愿景目标规划**，实际进度随维护者精力与社区共建情况滚动调整，每季度在 `ROADMAP.md` 与 Discussions 复盘一次。

#### Phase 1 · 筑基期（0–3 个月）：把生产线跑通，做出官方标杆

核心目标：**让一个完全没接触过 SteamPlus 的外部开发者，只靠官方 Skill + 模板 + 文档，就能独立做出作品并通过半自动化流程上架。**

| 交付项 | 验收标准（可检查） |
| :--- | :--- |
| 组织社区健康文件 + Discussions | `.github` 补齐 CONTRIBUTING/SECURITY/CoC/Issue/PR 模板；Discussions 开启 Q&A / Show & Tell / Ideas / RFC 分类 |
| `steam-context` 规约与上下文库 | 上线 6 套核心 Specs（7.2 节）+ 机器可读 `llms.txt` + Steam DOM/接口字典初版；`steam-namespace` 提供带版本 tag 的不可变 CDN 路径与基础 `.d.ts` 类型 |
| `steamplus-skills` 仓库与第一批 8 个 Skills | 全部带 `SKILL.md + INSTALL.md + skill.json + ≥3 条 evals`；CI 自动打包 zip 并发布 Release；提供多 Agent 安装说明 |
| 开发向 MCP 首批 3 个 | 发布 `steam-devkit-mcp`、`steam-dom-mcp`、`steam-api-probe-mcp` v0.1.0（含 stdio E2E 测试与 Release tgz） |
| `steam-mcp-server` 扩容与 npm 收尾 | 现有 10 工具稳定版发布到 npm（配 Automation Token），规划扩充至 ~20 个只读工具 |
| `spx` 开发者 CLI MVP（0.1 版） | 打通 `init`（userscript/webtool/mcp 三种模板）、`dev`（本地预览）、`test`（Playwright + 网络审计）、`build`（合规 zip 打包）、`skill install`；`publish` 先实现「生成投稿包 + 预填信息 + 推送 GitHub」半自动 |
| 开发者文档与 Workshop | 在 `steamplus.cn` 上线开发者文档入口（`/developers/` 或独立文档站）；发布第 1 个 **2 小时 Workshop** 完整示例仓与手册，举办第 1 期线上实战（目标 20–30 名种子学员参与） |
| 10 个官方开源示范作品 | 精选 10 个跨形态官方样板（含用户脚本、在线工具、MCP、扩展模块），每个仓库附「用 Skill 复刻本作品」指南，作为 AI 的活教材 |

#### Phase 2 · 放量期（3–6 个月）：自动化投稿管道，让外部作者成为主角

核心目标：**把「人肉投稿 + QQ 联系」升级为「GitHub 绑定 + CI 同步 + 机器初审」，建立排行榜与激励循环。**

- **管道与审核**：上线 steamkit.cn 开放投稿/同步 API（Token 鉴权）与 `spx publish --market steamkit.cn`、官方 GitHub Action；上线 `steam-audit-mcp` 与 AST 安全扫描门禁（权限未扩大的只读更新自动过审，新增敏感域名/交易权限转人工 SLA 48h）；上线在线 HTML 工具沙箱隔离。
- **平台功能**：`steamkit.cn` 支持 GitHub OAuth + Steam OpenID 绑定、作品关联 GitHub 仓库、个人数据看板（浏览→安装转化、版本采用、评分趋势）；上线三维度排行榜与「本周新秀」推荐位；上线「最佳实践」专栏（支持关联资源卡片与一键复制 AI 安装指令）。
- **MCP 与 Skills 扩充**：Skills 达 **16+**（覆盖第二批进阶项）；MCP 矩阵达 **8 个左右**（补 `steam-market-mcp`、`steam-library-bridge-mcp` 写护栏、社区伙伴 MCP 收录）。
- **运营活动**：上线 Bounty 悬赏榜（发布首批 10 个官方悬赏任务）；举办第 1–2 届 48h Steam Jam；孵化并认证首批 **20–30 名外部核心作者**，授予其中表现突出者独立子仓库 Owner 权限。

#### Phase 3 · 自运转期（6–12 个月）：多端互联与生态飞轮

核心目标：**让社区自生产、自分发、自传播，官方从「唯一生产者」转变为「底座维护者与规则仲裁者」。**

- **产品与通道**：上线 `steamplus-hosted-mcp` 公网 Remote MCP 网关（Streamable HTTP + API Key 配额）；开放 MV3 扩展模块、GameVault 插件与 SAA 运行时技能的社区投稿与审核通道；`spx` 支持全部七种形态脚手架；英文版开发者文档与 Skills 上线，面向全球 Steam 开源社区推广。
- **文化与激励**：发布首届「创作者年度创作回顾」长图生成器与「年度造物主大奖」；形成稳定的季度 Steam Jam、月度创作者 Demo Day 和 Mentor 导师制。
- **商业可持续探索**：在坚持基础开源免费的前提下，跑通自愿赞赏直达、Bounty 赞助池与企业级数据/API 支持服务的自我造血，反哺开发者基础设施维护。

### 11.3 北极星指标与护栏指标（愿景目标值）

- **北极星指标（North Star Metric）**：
  > **非官方核心团队作者发布的作品，每月新增的有效安装/使用次数。**
  选它的理由：只有「外部作者真的在做」且「玩家真的在用」两件事同时发生，这个数字才会涨。刷 GitHub 仓库数、刷僵尸脚本数都没用。

| 指标类别 | 关键指标 | 当前基线（2027-01） | 6 个月愿景目标 | 12 个月愿景目标 |
| :--- | :--- | :--- | :--- | :--- |
| 开发者规模 | 累计认证外部开发者（非官方核心团队） | ~6–8 人（脚本入驻作者扣除核心成员估算） | **30+** | **100+** |
| 作者活跃与留存 | 近 90 天仍有发版/提交的外部作者占比 | 缺少系统统计（预计偏低） | **≥ 50%** | **≥ 60%** |
| 作品供给结构 | steamkit.cn 上架脚本/工具/应用总数 | 43 脚本 + 17 工具（+3 应用） | **120+ 件** | **300+ 件** |
| 作品供给结构 | 外部非核心团队作品占比 | 脚本侧约 30%（头部 2 人占近 70%） | **≥ 50%** | **> 60%** |
| AI 资产生态 | 可一键安装的官方/认证 Skills（含 Specs） | 开发 Skills **0** / Specs **0** | **16+ Skills / 6 Specs** | **40+ Skills** |
| MCP 生态 | 官方与收录的可用 MCP Server 数 | **1 通用 + 1 SteamFolio** | **8 个左右** | **15+ 个** |
| 发布效率 | 从提交到上架的审核时长中位数（非自动过审项） | 人工审核、无公开 SLA（数天级） | **< 24 小时**（低风险自动审 < 10 分钟） | **< 12 小时** |
| 内容沉淀 | 社区最佳实践 UGC 文章数 | 以官方教程为主 | **30+ 篇** | **150+ 篇** |
| 代码开放度 | 上架作品关联公开 GitHub 源码的比例 | 低（详情页主要跳脚本猫） | **≥ 70%** | **≥ 85%** |

- **安全与信任护栏指标（永远优先于增长指标）**：
  - 上架作品重大恶意行为（盗号/Cookie 外泄/资金恶意扣划）确认事件 = **0**；一经确认 2 小时内下架并全渠道告警。
  - 社区脚本导致的 Steam 风控封禁/异常投诉率持续监控；模板默认限流参数合规率 100%。
  - 外部 PR / Issue 首次有效响应中位数 **< 72 小时**。

---

## 12. 治理机制与风险应对

### 12.1 轻量但清晰的社区治理

- **RFC 提案制**：凡涉及共享库接口（`steam-namespace`）、SDK 破坏性变更、`spx` 模板规范、市场安全规则的提案，先在 GitHub Discussions `RFC` 分类公开讨论 ≥ 7 天再实施。让外部作者参与定规则，而不是被动接受规则。
- **分层 Maintainer 与子项目自治**：
  - 核心底座（`steam-sdk`、`steam-mcp-server`、`spx`、Specs）由官方核心组把关。
  - 鼓励独立项目直接放在作者自己的 GitHub 账号或作为 `steamplus-kit` 组织子仓库由**原作者担任 Owner** 自治维护，官方通过「认证徽章 + 官方目录收录 + Release 自动同步」给予背书，而非要求所有代码都进官方主仓排队合并。
- **SemVer 与兼容承诺**：`steam-sdk` 与 `spx` 严格遵循语义化版本；不兼容变更至少提前 2 个次版本在 CHANGELOG 与 Discussions 公告，并提供迁移指南。CDN 共享库推行「不可变版本路径（如 `@v1.x.x`）+ `@main` 仅作预览」双轨，终结 `@main` 12 小时缓存导致作者排障困难的问题。

### 12.2 风险矩阵与预案

| 风险 | 概率 | 影响 | 应对策略 |
| :--- | :--- | :--- | :--- |
| **Steam 页面/接口频繁改版或风控收紧** | 高 | 大量社区脚本与 MCP 同时失效、玩家集中投诉 | 建立 `steam-context` 选择器版本库与官方冒烟监控；提供「社区适配悬赏 Bounty」快速征集修复 PR；MCP/CLI 做好接口失败降级与缓存兜底（参考 `price-action` 海外 401 自动回退官方接口的做法） |
| **Valve 政策变化（如 API 限流或第三方脚本政策调整）** | 中 | 部分自动化玩法受限 | 严守 SSA 与官方 API 条款；坚持用户手动触发、本地运行与非商业化骚扰；官方文档同步发布合规指引，引导作品向数据分析、信息聚合与本地效率工具转型 |
| **恶意作者混入发布盗号/市场劫持脚本** | 中 | 毁掉整个平台「本地零上传、安全可信」的招牌 | Source-first 公开源码 + AST 域名白名单审计 + 沙箱隔离第三方网页工具 + 敏感权限人工审 + 快速下架与黑名单机制；安全红线高于一切增长速度 |
| **作者三分钟热度，发完就弃坑** | 高 | 僵尸作品堆积、用户体验下降 | 用模板与 CI 降低维护成本（官方提供「Steam 适配体检 Action」自动提修复 PR 给作者，作者点合并即可发新版）；详情页标注「维护活跃度」徽标，对长期失修作品推荐社区接手 fork（遵循原 License） |
| **官方团队精力被审核与支持拖垮** | 高 | 平台扩张越快，维护者越累，最后停摆 | 坚持 Phase 1 先把低风险自动审、模板自检与文档 FAQ 做好；把重复答疑沉淀到 Discussions 与最佳实践；让认证资深作者参与社区互助审核（仅预审建议权，不直接放行资金写权限） |
| **安装量与好评被刷量作弊** | 中 | 排行榜失去公信力，劣币驱逐良币 | 安装量结合去重客户端指纹/异常速率过滤，排行榜引入「收藏/评分人数/活跃度」交叉权重，对异常暴涨设置人工复核观察期 |
| **过度承诺平台与商业回报导致失信** | 中 | 社区信任受损 | 所有文档严格区分「已上线」与「规划中/愿景目标」；赏金与运营预算量力发布，先发规则后收钱/赞助，账目公开 |

---

## 13. 结语：生机勃勃的生态具体长什么样

一年以后，我们希望看到的不是 PPT 上的「仓库数量翻倍」，而是这些真实发生的画面：

1. **一个零代码基础的大学生**在宿舍里对 AI 说了一句「我想做一个能帮舍友算 Steam 家庭库共享后还缺哪些游戏的网页小工具」，借助 `steamplus-webtool-builder` Skill 和官方模板，40 分钟后作品出现在 `steamkit.cn` 工具箱，三天被使用了 800 次——他从没想过自己也能写程序。
2. **一位 ScriptCat 老作者**面对 Steam 又一次 React 页面改版不再头大：他在 Cursor 里唤起 `steamplus-userscript-creator`，AI 调用 `steam-dom-mcp` 找到新页面的稳定锚点，15 分钟改好并跑完 `spx test` 自动截图，`spx publish` 一键把更新同步到 GitHub 和 steamkit.cn，不用再去 QQ 群里翻聊天记录找人催审核。
3. **SteamFolio 不再只是唯一的「小猫偷菊」**：组织里活跃着十几位像 SteamFolio 作者一样拥有自己的独立子仓库、忠实用户群和专属 MCP Server 的外部 Owner，他们既在 `steamkit.cn` 有创作者主页，也在 GitHub 有自己的开源招牌。
4. **玩家不必为了凑齐功能装十几个脚本**：他们在 Claude / Cursor / WorkBuddy 里挂上 SteamPlus 的 MCP 与 Skills，随口一句「帮我看看愿望单里这周打五折以上、好评 85% 以上且支持中文的游戏，做成表格」，Agent 自动调用生态里不同开发者贡献的工具完成——而这些 MCP 的作者，正在排行榜上收获感谢与赞赏。
5. **每年 12 月 Steam 年度回顾刷屏时**，Steam 创作者也在晒自己的「年度创作回顾」长图：「今年我发布了 28 个版本，作品被安装了 12 万次」。海报底部是一个二维码，扫码进入的页面写着一句话：

> **「下一个故事，轮到你来写。从一句想法开始，10 分钟造出你的第一个 Steam 工具。」**

这就是 SteamPlus 想要的开发生态：**官方退后半步做底座，AI 向前一步做杠杆，把舞台交给千千万万个普通而热爱游戏的创造者。**

---

## 附录：调研口径与参考证据

### A. 对标样本（ASDM）调研范围

- 公开信息：ASDM 品牌官网（`asdm.ai`）、平台门户（`platform.asdm.ai`）、npm 公开包 `@leansoftx/asdm-bootstrapper-cli`、`@leansoftx/asdm-aos` 等公开元数据。
- 非公开授权只读调研（2027-01-02 快照，本文已做内网地址脱敏）：
  - 内部 Azure DevOps Server 项目仓库列表（47 个）、流水线定义列表（82 条）与核心资产仓结构。
  - 核心资产仓 `asdm-core-assets` 的目录结构、`skills-registry.json`（72 项）、`mcps-registry.json`（21 项）、`toolsets-registry.json`（5 项）、`specs-registry.json`（14 项）、`.github/workflows/` 打包与工作区流水线 YAML、MCP 目录附带的离线 `.tgz` 包与配置。
  - CLI 源码（`asdm-bootstrapper-cli`）README、`package.json` 与 `publish.ts` / `codebuddy-marketplace.ts` 等命令定义（安装目录映射、`--agent` 目标、`publish --share/--level`、marketplace 同步、telemetry hook 等）。
  - 文档仓中英文 `site-tree.yml` 与内容库：`concepts/three-capabilities.md`（上下文工程/驾驭工程/自我迭代）、`capability-architecture.md`（基础能力+场景能力）、`build-publish-toolset`（manifest + actions + specs + INSTALL.md 构建发布链）、`controlled-resource-distribution`（受控下发与 avfs）、`ai-resource-center/`（概览、四种资源类型、install-agent AI 友好安装指令、upload-share、leaderboard 三维度×四时间窗、personal-homepage、best-practices 关联资源与 AI 友好操作）、`workshops/`（QA Healthcare 2h、FDE 1d、Amazing Bank）。

### B. SteamPlus 现状核对来源

- GitHub 公开 API：`https://api.github.com/orgs/steamplus-kit/repos`（28 个公开仓库、描述、语言）。
- `steamplus-kit/.github` 仓库 `ROADMAP.md` 与 `profile/README.md`（各仓库验收状态、npm 2FA 限制、tgz/tag 分发方式）。
- 本地工作副本核对：`steam-mcp-server`（`src/tools/index.ts` 10 个注册工具名）、`steam-sdk/package.json`（入口 `src/index.js` + `.d.ts`）、`steam-namespace`（README 与 `data/saa-skills.json` 生成副本说明）、`steam-scriptcat-scripts`、`steamplus-dev`（脱敏服务端归档：datahub 同步、更新服务、QQ 机器人）。
- `steamkit.cn` 公开页面实测（2027-01-02）：首页（43 脚本 / 17 工具 / 3 应用 / 8 入驻作者 / 21,077 安装量展示）、`/scripts`（作者分布与创作脉冲）、`/apps`、`/submit`（投稿规则、zip 安全规范与频率限制）与 `/scripts/sme` 详情页（权限说明、版本数据、交互演示、脚本猫外链结构）。
- 官网源码：`steamplus-site` 仓库（`index.html`、`products/` 模板与生成器 `scripts/build-products.mjs`）。
