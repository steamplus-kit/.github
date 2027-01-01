# SteamPlus 生态发展路线图

> 制定于 2027-01-01。基于对 [nsgo-dev](https://github.com/orgs/nsgo-dev/repositories)（40 个仓库、旗舰 `nsgo` 1240★）的基准分析，结合本组织现状拆解为 P0–P2 三个优先级。
>
> 状态标记：⬜ 未开始 · 🔨 进行中 · ✅ 已完成

## 现状盘点（2027-01-01）

| 层 | 已有资产 | 备注 |
| :--- | :--- | :--- |
| 核心扩展 | `SteamPlus-Crx`（v3.2.0，35 模块 / 113 开关） | MIT / GPL-3.0，本地包 + 自动更新已上线 |
| 脚本矩阵 | `steam-scriptcat-scripts`、`steam-tidy`、`steam-keyscan-dumper`、`steam-psplus-overlay` 等 | 独立用户脚本 |
| 依赖底座 | `steam-namespace`（@require / 共享库） | |
| 桌面 / Web 应用 | `steam-game-hub`（Tauri 2）、`steamfolio`（Rust GPUI）、`steam-insight`（Go）、`steam-python-tools`、`steam-web-tools`、`steamlive-site` | |
| 官网 | `steamplus-site` → steamplus.cn（含 /help /feedback） | |
| 客户端二创 | `gamevault-millennium-plugins`、`gamevault-decky-plugins`、`gamevault-nsgo-client` | |
| 缺口 | 分发渠道、订阅推送、MCP/Agent 基建、数据 SDK、移动端、社区健康文件 | 见下文 |

---

## P0 · 立即启动（1~2 周）

### P0-1 ⬜ 促销 / 降价订阅推送 bot（`steam-price-alert`）

- **目标**：把 `steamlive-site` 已聚合的促销数据变成主动推送，吃社区最高频刚需流量。
- **对标参考**：nsgo-dev 用现有引擎快速孵化独立产品的节奏。
- **涉及仓库**：新建 `steam-price-alert`（Node.js 零依赖，复用 steamlive 数据源）。
- **关键产出**：Telegram Bot + Discord Webhook + RSS 全量输出；按愿望单 / 游戏 / 阈值订阅；免费游戏与史低提醒。
- **验收**： bot 上线并有 ≥1 个公开订阅频道；README 含部署指引（Docker 一键）；`steamlive-site` 页面挂推送入口。

### P0-2 ⬜ `steam-mcp-server`（AI 基建独立仓库）

- **目标**：把 `steam-ai-agent` 的 MCP 桥接独立成通用 MCP Server，让 Claude / Cursor / 其他 Agent 直接查询库存、比价、成就、家庭库——「让 Agent 成为用户」。
- **对标参考**：nsgo-dev 的 `nsgo-agio`（coding agent 调度）与 `headless-kiln`（面向 agent 的 3D 管线）。
- **涉及仓库**：新建 `steam-mcp-server`（TypeScript，MCP 协议，复用 steam-namespace 数据）。
- **关键产出**：`get-library` / `get-price-history` / `get-achievements` / `get-family-shared` 等 tools；接入文档（Claude Desktop / Cursor 配置示例）。
- **验收**：在 Claude Desktop 与 Cursor 各完成一次端到端演示；README 提供配置片段；发布 npm 包。

### P0-3 ⬜ 仓库元数据补全（homepage + 定位）

- **目标**：补齐每个仓库的 homepage / description / topics，让组织页成为可检索的产品目录。
- **对标参考**：nsgo-dev 所有仓库 homepage 均指向官网子页（`nsgo.dev/scenra/` 等），topics 完整吃搜索流量。
- **涉及仓库**：全部 21 个公开仓库（`SteamPlus-Crx`、`steam-game-hub`、`steamfolio` 等 homepage 均为空）。
- **关键产出**：每仓库设置 homepage（官网对应页或 GitHub 页）、英文 + 中文 description、topics（`steam`、`browser-extension`、`tauri`、`mcp` 等）；`steamplus-site` 增加产品目录页（每个仓库一个锚点）。
- **验收**：组织仓库列表无空 description；官网有产品目录锚点页。

---

## P1 · 第二批（1 个月内）

### P1-1 ⬜ `steamplus` CLI + GitHub Action

- **目标**：把能力从浏览器扩展延伸到终端与 CI。
- **对标参考**：`nsgo-launcher`（CLI）+ `setup-nsgo`（GitHub Action）+ `nsgo-deployer`（库 + CLI）。
- **关键产出**：`steamplus` CLI（查价格史 / 库存 / 成就 / 愿望单，Go 或 Node）；`steamplus-price-action`（CI 中检查降价并输出 Step Summary）。
- **验收**：CLI 支持 `brew install steamplus-kit/tap/steamplus`；Action 上 Marketplace。

### P1-2 ⬜ 分发渠道矩阵（`homebrew-tap` 等）

- **目标**：建立官方 tap 与包管理器清单仓库，统一安装动线。
- **对标参考**：nsgo-dev 的 `homebrew-tap`（`brew install nsgo-dev/tap/nsgo` 一条命令跑通）。
- **关键产出**：`homebrew-tap` 仓库；Scoop / winget 清单；`steam-insight`、`steamplus` CLI、`steam-game-hub` 全部进 tap。
- **验收**：三条安装命令（brew / scoop / winget）在 README 中可复制即用。

### P1-3 ⬜ Steam 数据 SDK（`steam-sdk`）

- **目标**：统一数据访问层，让第三方开发者基于我们的数据构建，形成组件层生态。
- **对标参考**：nsgo-dev 组件层（`nsgo-ui` / `nsgo-media` 被上层产品复用）。
- **涉及仓库**：新建 `steam-sdk`（TS 优先，Go / Python 绑定；`steam-python-tools` 迁入作为 Python 实现）。
- **验收**：npm / Go module 发布；三个语言至少各 5 个稳定 API；被 `steam-price-alert`、`steam-mcp-server` 实际依赖。

### P1-4 ⬜ 移动端伴侣 App（`steamplus-mobile`）

- **目标**：手机侧查看愿望单、促销推送、家庭库动态与好友在线，覆盖扩展做不到的场景。
- **对标参考**：nsgo-dev 跨设备思路（`nsgo-agio` 桌面 + 手机联动）。
- **关键产出**：React Native 或 Flutter MVP；接入 P1-3 SDK 与 P0-1 推送。
- **验收**：iOS / Android TestFlight / 内测包可安装；愿望单与推送链路打通。

### P1-5 ⬜ Steam Replay 年度回顾生成器独立仓库（`steam-replay`）

- **目标**：把 `steam-web-tools` 中的年度回顾能力拆成独立可分享产物，吃每年 12 月的固定流量波。
- **关键产出**：纯前端（本地解析 / API 拉取），一键生成可分享长图。
- **验收**：12 月上线峰值周 UGC 分享链路可用。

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

### P2-4 ⬜ 文档站与多语言 README

- **目标**：`SteamPlus-Crx` README 在 en / zh-CN 基础上扩到 5+ 语言；组织级文档站（VitePress / Docusaurus）承接教程与 API 文档。
- **对标参考**：`nsgo` 主仓库 13 语言 README + 双主题 banner。

---

## 执行顺序与里程碑

| 里程碑 | 内容 | 目标时间 |
| :--- | :--- | :--- |
| M1 | P0-1 / P0-2 / P0-3 全部完成 | 2027-01 中旬 |
| M2 | P1-1 / P1-2 完成，tap 与 CLI 可安装 | 2027-02 |
| M3 | P1-3 SDK 发布并被两个内部项目依赖 | 2027-02 下旬 |
| M4 | P1-4 / P1-5 + P2 社区健康文件 | 2027-Q1 末 |

> 维护约定：每完成一项把 ⬜ 改为 ✅ 并附 PR / 链接；新增想法先在 Discussions 讨论再进表。
