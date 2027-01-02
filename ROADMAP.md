# SteamPlus 生态发展路线图

> 制定于 2027-01-01。基于对 [nsgo-dev](https://github.com/orgs/nsgo-dev/repositories)（40 个仓库、旗舰 `nsgo` 1240★）的基准分析，结合本组织现状拆解为 P0–P2 三个优先级。
>
> 状态标记：⬜ 未开始 · 🔨 进行中（主体工程已完成，剩余外部凭据 / 网页确认项已注明） · ✅ 已完成
>
> 官网产品生态目录：<https://steamplus.cn/products/>（每个公开仓库一个锚点）
>
> 长期开发者生态愿景与对标 ASDM 的差距分析：[`ECOSYSTEM-VISION.md`](./ECOSYSTEM-VISION.md) · 官网愿景页 <https://steamplus.cn/vision/>

## 现状盘点（2027-01-01 更新）

| 层 | 已有资产 | 备注 |
| :--- | :--- | :--- |
| 核心扩展 | `SteamPlus-Crx`（v3.2.0，35 模块 / 113 开关） | MIT / GPL-3.0，本地包 + 自动更新已上线 |
| 脚本矩阵 | `steam-scriptcat-scripts`、`steam-tidy`、`steam-keyscan-dumper`、`steam-psplus-overlay` 等 | 独立用户脚本 |
| 依赖底座 | `steam-namespace`（@require / 共享库） | |
| 桌面 / Web 应用 | `steam-game-hub`（Tauri 2）、`steamfolio`（Rust GPUI）、`steam-insight`（Go）、`steam-python-tools`、`steam-web-tools`、`steamlive-site` | `steam-python-tools` 核心数据/分析模块已迁入 `steam-sdk/python` |
| 官网 | `steamplus-site` → steamplus.cn（含 [`/products/` 开源生态索引页](https://steamplus.cn/products/) [`/developers/` 开发者门户](https://steamplus.cn/developers/) `/vision` `/help` `/feedback`） | `/products/` 已发布香港静态服务器，每公开仓库一个锚点 |
| AI / MCP 基建 | `steam-mcp-server`（独立 MCP Server）、`steam-ai-agent`（用户脚本与 sctl 桥） | MCP 桥接已复用独立化，另支持 `steam-sdk` Standalone 模式 |
| 数据 SDK | `steam-sdk`（TS ESM 12 API + Go 12 方法 + Python 12 API 与迁移分析工具） | 已被 `steam-price-alert`、`steam-mcp-server` 实际依赖 |
| 订阅推送 | `steam-price-alert`（Telegram Bot + Discord Webhook + RSS） | 已在本机对接 steamlive 常驻运行，公网 RSS 与订阅门户在线 |
| CLI 与分发 | `steamplus`（Go CLI）、`steamplus-price-action`（GitHub Action）、`homebrew-tap`（Formula + Scoop） | CLI v0.1.0 五平台二进制与 brew/scoop 安装链已就绪 |
| 年度回顾工具 | `steam-replay`（纯前端年度回顾长图与分享生成器） | GitHub Pages 已上线，UGC 分享链路端到端验证通过 |
| 客户端二创 | `gamevault-millennium-plugins`、`gamevault-decky-plugins`、`gamevault-nsgo-client` | |
| 剩余外部收尾项 | Telegram Bot Token 与公开频道、npm registry 2FA Token 发布、Action Marketplace 网页勾选、winget 清单、移动端 App | 见下文 🔨 项逐项说明 |

---

## P0 · 立即启动（1~2 周）

### P0-1 🔨 促销 / 降价订阅推送 bot（`steam-price-alert`）

- **目标**：把 `steamlive-site` 已聚合的促销数据变成主动推送，吃社区最高频刚需流量。
- **对标参考**：nsgo-dev 用现有引擎快速孵化独立产品的节奏。
- **涉及仓库**：新建 [`steam-price-alert`](https://github.com/steamplus-kit/steam-price-alert)（Node.js，复用 steamlive 数据源，并依赖 `steam-sdk`）。
- **关键产出**：Telegram Bot + Discord Webhook + RSS 全量输出；按愿望单 / 游戏 / 阈值订阅；免费游戏与史低提醒。
- **已完成与验证（2027-01-01）**：
  - 仓库与 CI：[`steamplus-kit/steam-price-alert`](https://github.com/steamplus-kit/steam-price-alert)（公开，GitHub Actions CI 绿，25 项测试全过），含 `Dockerfile`、`docker-compose.yml`（Docker 一键部署）、`docs/telegram-research.md`（Bot API 调研，含 10.x 接口与限流策略）与完整部署 README。
  - 推送能力：Telegram Bot（`getUpdates` 长轮询、深链 `start` 一键订阅、inline 键盘退订/确认、HTML 转义、发送队列限速与 429 `retry_after`）、Discord Webhook embeds、RSS 2.0（`deals.xml` / `free.xml` / `low.xml` / 个人专属 `/rss/sub/<token>.xml`）、HTTP 自订阅 API（SSRF 防护）；支持游戏 / 阈值 / 愿望单 / 免费 / 史低订阅与去重冷却。
  - 本机直接对接与常驻：已部署到本机 `C:\ProgramData\svc-code\steam-price-alert`，直连本机 `http://127.0.0.1:19001/steamlive`（单轮拉取 ~54ms 级，避开冷缓存慢查询），supervisor 守护自动拉起 + 计划任务 `SteamPriceAlert` 自启兜底均已实测。
  - 在线入口：订阅门户 <https://hub.leansoftx.com/steamlive/price-alert>、公网折扣 RSS <https://hub.leansoftx.com/steamlive/price-alert/rss/deals.xml>（白名单只读反代，非白名单 404）；`steamlive-site`（[`main@2a22838`](https://github.com/steamplus-kit/steamlive-site)）已挂推送入口卡片与独立页 `/price-alert`（34 项测试全过，本机生产已最小补丁上线并备份原文件；公网 `steamvault.cn` 静态镜像由远端导出流程另行同步）。
- **验收对照**：bot 本机服务已上线运行、Docker 一键部署 README 已含、`steamlive-site` 页面已挂推送入口；「≥1 个公开 Telegram 订阅频道」因本机没有用户 Telegram BotFather Token 尚未建立（未编造 token 或频道）。补法：在 Telegram `@BotFather` 创建 bot 拿到 Token 填入 `C:\ProgramData\svc-code\steam-price-alert\.env` 的 `TELEGRAM_BOT_TOKEN=`，重启子进程后将 Bot 拉入公开频道设为管理员并在频道发 `/bindchannel`（或配 `TELEGRAM_CHANNEL_IDS`）即闭环。

### P0-2 🔨 `steam-mcp-server`（AI 基建独立仓库）

- **目标**：把 `steam-ai-agent` 的 MCP 桥接独立成通用 MCP Server，让 Claude / Cursor / 其他 Agent 直接查询库存、比价、成就、家庭库——「让 Agent 成为用户」。
- **对标参考**：nsgo-dev 的 `nsgo-agio`（coding agent 调度）与 `headless-kiln`（面向 agent 的 3D 管线）。
- **涉及仓库**：新建 [`steam-mcp-server`](https://github.com/steamplus-kit/steam-mcp-server)（TypeScript，MCP 协议，Standalone 依赖 `steam-sdk` + SteamLive，Bridge 模式复用 `steam-ai-agent`）。
- **关键产出**：`get-library` / `get-price-history` / `get-achievements` / `get-family-shared` 等 tools（共 10 个只读 tools）；接入文档（Claude Desktop / Cursor 配置示例）。
- **已完成与验证（2027-01-01）**：
  - 仓库公开且 CI 绿（[`steamplus-kit/steam-mcp-server`](https://github.com/steamplus-kit/steam-mcp-server)，tag `v0.1.0`，GitHub Actions Node 20/22 全 success）。
  - 分发：预编译 Release 包 [`steamplus-mcp-server-0.1.0.tgz`](https://github.com/steamplus-kit/steam-mcp-server/releases/download/v0.1.0/steamplus-mcp-server-0.1.0.tgz)（内含完整 `dist/`，公开免鉴权可装）；包名 `steamplus-mcp-server`（npm registry 的 `steam-mcp-server` 名称已被第三方占用），bin 同时提供 `steam-mcp-server` / `steamplus-mcp-server`。
  - 测试：22 项单测 + 官方 `@modelcontextprotocol/sdk` Client stdio E2E（10 个 tools 全部实际 `callTool`，stdout 纯 JSON-RPC 校验）全过；`npm run smoke:live` 对公网与本机 SteamLive 实测返回真实价格/史低/在线人数。
  - 客户端配置实连：`examples/` 提供 Claude Desktop（macOS/Linux、Windows `cmd /c` 包装）与 Cursor 配置；`npm run verify:clients` 严格按配置中的 `command + args + env` 拉起进程完成握手与工具实调，结果见仓库 `docs/e2e-verification.md`。
- **验收对照与待补外部项**：
  - 本机构建服务器未安装 Claude Desktop 与 Cursor GUI 客户端，因此使用与二者同协议栈的官方 MCP Client 对两种配置格式做了端到端实连验证（未声称在 GUI 内操作过）；在已安装客户端的电脑上按 README 粘贴配置即可完成 3 步 GUI 验收。
  - npm registry 发布受维护者 `healer007` 账号 2FA 限制（registry 要求 OTP 或 bypass-2fa token），现以 GitHub Release tgz + GitHub tag 公开分发；维护者使用 `npm publish --access public`（配 OTP 或 Automation Token）即可补上架 npm `steamplus-mcp-server`。

### P0-3 ✅ 仓库元数据补全（homepage + 定位）

- **目标**：补齐每个仓库的 homepage / description / topics，让组织页成为可检索的产品目录。
- **对标参考**：nsgo-dev 所有仓库 homepage 均指向官网子页（`nsgo.dev/scenra/` 等），topics 完整吃搜索流量。
- **涉及仓库**：组织全部 28 个公开仓库。
- **关键产出**：每仓库设置 homepage（官网对应页或产品在线页）、英文 + 中文 description、topics；`steamplus-site` 增加产品目录页（每个仓库一个锚点）。
- **完成证据（2027-01-01）**：
  - 28 个公开仓库已 100% 设置非空中英双语 `description`、`homepage` 与 `topics`（GitHub API 复核：`emptyDescription: []`、`emptyHomepage: []`），并修复了 `steam-tidy` 描述中的乱码字符；普通仓库 homepage 指向 `https://steamplus.cn/products/#<repo>` 锚点，已有独立在线站的产品指向其实时服务页（均同时可被 `/products/` 卡片直达源码）。
  - 官网产品目录锚点页已上线：<https://steamplus.cn/products/>（GitHub 仓库 [`steamplus-site`](https://github.com/steamplus-kit/steamplus-site)），每公开仓库一个 `id="<repo>"` 锚点卡片，含分类筛选、搜索、生态架构图、快速开始命令复制、GitHub 外链；首页 / 帮助 / 反馈页均已加「开源生态」导航入口；已通过 FTP 发布到香港静态服务器并实测 200，未覆盖线上 `assets/site-config.js` 与 `smallfork.cn/`。

---

## P1 · 第二批（1 个月内）

### P1-1 🔨 `steamplus` CLI + GitHub Action

- **目标**：把能力从浏览器扩展延伸到终端与 CI。
- **对标参考**：`nsgo-launcher`（CLI）+ `setup-nsgo`（GitHub Action）+ `nsgo-deployer`（库 + CLI）。
- **关键产出**：`steamplus` CLI（查价格史 / 库存 / 成就 / 愿望单，Go 或 Node）；`steamplus-price-action`（CI 中检查降价并输出 Step Summary）。
- **已完成与验证（2027-01-01）**：
  - CLI：[`steamplus-kit/steamplus`](https://github.com/steamplus-kit/steamplus)（Go 纯标准库零外部依赖，`price` / `history` / `deals` / `library` / `achievements` / `wishlist` 子命令 + `--json` 输出），三系统矩阵 CI 绿，[`v0.1.0` Release](https://github.com/steamplus-kit/steamplus/releases/tag/v0.1.0) 已上传 5 平台二进制（Windows/Linux/macOS amd64+arm64）与 `checksums.txt`（匿名下载与 sha256 核对 5/5 通过），`go install github.com/steamplus-kit/steamplus@v0.1.0` 实测成功。
  - Homebrew / Scoop 安装：官方 tap [`homebrew-tap`](https://github.com/steamplus-kit/homebrew-tap) 已上线，`Formula/steamplus.rb` 使用从 Release 重新下载实测的 sha256，支持 `brew install steamplus-kit/tap/steamplus`；Scoop manifest 同步提供 `scoop bucket add steamplus-kit https://github.com/steamplus-kit/homebrew-tap && scoop install steamplus-kit/steamplus`。
  - Action：[`steamplus-kit/steamplus-price-action`](https://github.com/steamplus-kit/steamplus-price-action)（`action.yml` 含 `branding`，tag `v1` 与 `v1.0.0` 已推送，[`v1.0.0` Release](https://github.com/steamplus-kit/steamplus-price-action/releases/tag/v1.0.0) 已创建）。GitHub 云端 runner 真实 `uses: ./` smoke job 通过（输出 matched-count、Step Summary 文件非空，CI conclusion = success，[run 记录](https://github.com/steamplus-kit/steamplus-price-action/actions/runs/53148249332)）；海外 runner IP 访问 SteamLive API 被网关返回 401 时已实现自动回退 Steam 官方 `appdetails` 保证 CI 稳定输出。
- **待补外部项**：Action 正式上架 Marketplace 需在 GitHub 网页端由维护者同意 Marketplace 开发者协议，并在 `v1.0.0` Release 编辑页勾选「Publish this Action to the GitHub Marketplace」（REST API 不提供该开关）；代码与元数据已满足上架条件。

### P1-2 🔨 分发渠道矩阵（`homebrew-tap` 等）

- **目标**：建立官方 tap 与包管理器清单仓库，统一安装动线。
- **对标参考**：nsgo-dev 的 `homebrew-tap`（`brew install nsgo-dev/tap/nsgo` 一条命令跑通）。
- **已完成（2027-01-01）**：[`homebrew-tap`](https://github.com/steamplus-kit/homebrew-tap) 已建立（`Formula/steamplus.rb` 真实 sha256 + Scoop `steamplus.json` 清单，CI 校验绿），`steamplus` CLI 可通过 `brew install steamplus-kit/tap/steamplus` 与 Scoop 命令安装。
- **待补**：winget 清单尚未提交，`steam-insight` 与 `steam-game-hub` 尚未入 tap（依赖各自发布流程打包产物补齐 sha256）。

### P1-3 🔨 Steam 数据 SDK（`steam-sdk`）

- **目标**：统一数据访问层，让第三方开发者基于我们的数据构建，形成组件层生态。
- **对标参考**：nsgo-dev 组件层（`nsgo-ui` / `nsgo-media` 被上层产品复用）。
- **涉及仓库**：[`steam-sdk`](https://github.com/steamplus-kit/steam-sdk)（TS 优先 + Go 绑定 + Python 实现，`steam-python-tools` 核心模块迁入）。
- **已完成与验证（2027-01-01）**：
  - TypeScript / ESM：12 个稳定 async API + `createSteamSdk` + `SteamSdkError`（零运行时依赖、含 `.d.ts` 类型声明，价格统一主单位换算、429/5xx 退避重试、无 key 自动降级全球成就接口）；13 项单测与 live smoke 全过；13 项 npm mock 测试 + GitHub Actions Node 20/22 CI 绿。
  - Go module：子目录 `go/`，module `github.com/steamplus-kit/steam-sdk/go`（纯标准库，12 个 `GetXxx(ctx, ...)` 方法），tag [`go/v0.1.0`](https://github.com/steamplus-kit/steam-sdk/tree/go/v0.1.0) 已推送；已实测 `go get github.com/steamplus-kit/steam-sdk/go@v0.1.0`（`GOPROXY=direct`）拉取并编译运行成功，Go 子模块安装命令已在 README 给出。
  - Python：子目录 `python/`（包名 `steamplus-steam-sdk`，import `steam_sdk`，纯标准库 `urllib.request` 零必需三方依赖），`SteamClient` + 12 个模块级函数 + 从 `steam-python-tools` 迁入的价格分析 / SteamDB HTML 解析 / 游戏库统计模块（保留原 MIT LICENSE 归属文件，[`steam-python-tools`](https://github.com/steamplus-kit/steam-python-tools) README 已加迁移指引）；18 项 `unittest` 全过。
  - 被内部项目实际依赖：[`steam-price-alert`](https://github.com/steamplus-kit/steam-price-alert) 与 [`steam-mcp-server`](https://github.com/steamplus-kit/steam-mcp-server) 的 `package.json` 均固定依赖 `steam-sdk` 的 GitHub `v0.1.0` 发布产物并在核心代码中 import 调用（已在全新干净目录用 `npm ci` / `npm install` 走纯 HTTPS 安装实测通过）。
- **验收对照与待补外部项**：三语言均 ≥5 个稳定 API（实际各 12 个）、Go module 已按 tag 发布、内部两项目实际依赖均达成；npm registry 包发布因维护者 `healer007` 2FA 策略暂未上架（当前用不可变 tag `v0.1.0` + [Release `steam-sdk-0.1.0.tgz`](https://github.com/steamplus-kit/steam-sdk/releases/download/v0.1.0/steam-sdk-0.1.0.tgz) 公开分发替代），拿到 npm Automation Token 或 OTP 执行 `npm publish --access public` 即可补齐 `npm install steam-sdk`。

### P1-4 ⬜ 移动端伴侣 App（`steamplus-mobile`）

- **目标**：手机侧查看愿望单、促销推送、家庭库动态与好友在线，覆盖扩展做不到的场景。
- **对标参考**：nsgo-dev 跨设备思路（`nsgo-agio` 桌面 + 手机联动）。
- **关键产出**：React Native 或 Flutter MVP；接入 P1-3 SDK 与 P0-1 推送。
- **验收**：iOS / Android TestFlight / 内测包可安装；愿望单与推送链路打通。

### P1-5 ✅ Steam Replay 年度回顾生成器独立仓库（`steam-replay`）

- **目标**：把 `steam-web-tools` / `steam-scriptcat-scripts` 中的年度回顾能力拆成独立可分享产物，吃每年 12 月的固定流量波。
- **关键产出**：纯前端（本地解析 / API 拉取），一键生成可分享长图。
- **完成证据（2027-01-01）**：
  - 独立公开仓库：[`steamplus-kit/steam-replay`](https://github.com/steamplus-kit/steam-replay)；GitHub Pages 已上线并实测 HTTP 200：<https://steamplus-kit.github.io/steam-replay/>（`.nojekyll` + `main/` 部署，Pages 云端构建 `built`，Actions CI 单测与 E2E 双 job 全 success）。
  - 数据与解析：原样抽取 `steam-replay-dashboard.user.js` 的 `SYR_LIB` 纯函数层 `SteamReplayReport`（54 个导出函数，保留 `SmallFork & SmallRob` MIT 署名）；支持 userscript 导出 `reportJson` JSON 往返、原始 Replay / SSR JSON、本地保存 HTML 解析、文本粘贴、URL 拉取（CORS 受限时给出明确引导）、跨 CORS **书签一键抓取**（`postMessage` 白名单 origin 校验 + ack + 剪贴板与全局 Ctrl+V 兜底），以及一键示例数据（真实热门游戏封面）。
  - 长图与隐私：5 套主题 + 隐私模式（昵称/SteamID 脱敏且不进入分享串）；自研 Canvas 2D 渲染器一键生成 `1620px` 宽高清长图（实测 ~4317px 高，PNG/JPG、下载、复制图片、系统分享 `canShare` 检测），封面图失败自动降级不污染画布；内嵌本地 vendor `qrcode-generator` 在海报上绘制矢量二维码（E2E 用 `jsQR` 像素解码验证内容与分享链接 100% 一致）。
  - UGC 分享闭环：使用 `CompressionStream` 压缩的 `#r=z:...` 短分享链接（实测约 556 字符）打开好友分享报告视图（显示「你正在查看一份分享的年度回顾」并提供「生成我的 Steam 年度回顾」主 CTA 再创作回流）；一键复制社交分享文案；附 2016–2025 年度大奖交集离线数据与消费/入库视图数据支持。线上 Pages 地址已用 Playwright 实测完整分享与长图链路 0 报错，12 月峰值周 UGC 分享链路具备上线条件。

---

## P2 · 长线（季度内）

### P2-1 ⬜ 社区健康文件（组织级 `.github`）

- **目标**：CONTRIBUTING / SECURITY / CODE_OF_CONDUCT / issue & PR 模板 / Discussions / 公开 Roadmap（本文件）。nsgo-dev 全部缺失，这是差异化信任的超车点。
- **验收**：组织 Community Standards 全绿；Discussions 开启并有 Q&A 分类。

### P2-2 ⬜ Steam 桌宠与趣味件（`steam-pet` 等）

- **目标**：库存角色桌宠、成就解锁彩蛋、CI 式游戏化看板，做低成本高传播的小产品。
- **对标参考**：`nsgo-pet`、`ci-status`（CI 看板做成建造游戏）。

### P2-3 ⬜ 策展与模板（`awesome-steam-tools` + 脚本模板库）

- **目标**：例子即文档——脚本模板、示例仓库、生态策展清单，降低第三方参与门槛。
- **对标参考**：nsgo-dev 用 5 个开源游戏当引擎活教程。

### P2-4 🔨 文档站与多语言 README

- **目标**：`SteamPlus-Crx` README 在 en / zh-CN 基础上扩到 5+ 语言；组织级文档站（VitePress / Docusaurus）承接教程与 API 文档。
- **对标参考**：`nsgo` 主仓库 13 语言 README + 双主题 banner。
- **进展（2027-01-02）**：官网开发者门户已上线：<https://steamplus.cn/developers/>——含 21 个公开仓库分层总览、主扩展 SteamPlus-Crx 构建指引（Bun / 三仓库并列布局 / 更新 feed 注入）、steam-namespace 共享库同步规范、用户脚本开发约定、桌面应用技术栈说明、开发最佳实践（分支 + PR、质量门禁前置、隐私红线、账户功能开关、按需注入、上游署名、发布纪律）与贡献流程；全站导航已接入。剩余：多语言 README 扩展、独立文档站承载教程与 API 全文。

---

## 执行顺序与里程碑

| 里程碑 | 内容 | 目标时间 | 当前状态（2027-01-01） |
| :--- | :--- | :--- | :--- |
| M1 | P0-1 / P0-2 / P0-3 全部完成 | 2027-01 中旬 | P0-3 ✅ 已完成；P0-1 / P0-2 主体与线上/本机链路已上线，分别待 Telegram Token 与 npm 2FA / GUI 外部确认项（见各节链接） |
| M2 | P1-1 / P1-2 完成，tap 与 CLI 可安装 | 2027-02 | 提前落地：CLI v0.1.0 二进制、`steamplus` brew/scoop 安装链与 Action 云端 CI 已可用；余 Marketplace 网页勾选、winget 与余下软件入 tap |
| M3 | P1-3 SDK 发布并被两个内部项目依赖 | 2027-02 下旬 | 提前落地：三语言实现 + Go module `go/v0.1.0` + GitHub tag/tgz 分发已发布并被 `steam-price-alert`、`steam-mcp-server` 实际依赖；npm registry 发布待 2FA 凭据 |
| M4 | P1-4 / P1-5 + P2 社区健康文件 | 2027-Q1 末 | P1-5 `steam-replay` 已提前上线 Pages（UGC 分享链路已验证）；P1-4 移动端与 P2 待后续排期 |

> 维护约定：每完成一项把 ⬜ 改为 ✅ 并附 PR / 链接；新增想法先在 Discussions 讨论再进表。
