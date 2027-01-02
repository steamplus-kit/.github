<div align="center">

<img src="https://raw.githubusercontent.com/steamplus-kit/.github/main/profile/assets/banner.svg" width="100%" alt="SteamPlus — 开源 Steam 商店与社区增强扩展">

[![官网](https://img.shields.io/badge/官网-steamplus.cn-66c0f4?style=for-the-badge&labelColor=040913&logo=googlechrome&logoColor=white)](https://steamplus.cn)
[![当前版本](https://img.shields.io/badge/当前版本-v3.2.0-5eead4?style=for-the-badge&labelColor=040913)](https://steamplus.cn/help/)
[![开源协议](https://img.shields.io/badge/License-MIT_/_GPL--3.0-8b5cf6?style=for-the-badge&labelColor=040913)](https://github.com/steamplus-kit/SteamPlus-Crx/blob/main/LICENSE)
[![Repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Forgs%2Fsteamplus-kit&query=public_repos&label=Repositories&style=for-the-badge&logo=github&color=f6c453&labelColor=040913)](https://github.com/steamplus-kit?tab=repositories)

<img src="https://raw.githubusercontent.com/steamplus-kit/.github/main/profile/assets/divider.svg" width="100%" alt="">

</div>

> **SteamPlus 开源扩展已正式上线（v3.2.0）。** 由原 SteamKit 浏览器扩展升级而来：**35 个功能模块、113 项独立开关**，本地安装包现已开放下载并支持自动检查更新；Chrome / Edge 应用商店版本筹备中。

## 关于 SteamPlus

**SteamPlus** 是一款开源的 Steam 商店与社区增强浏览器扩展（Chrome / Edge，MV3）。每一个功能都有独立开关，按需启用、本地运行、数据零上传。

- **精细开关**：单功能、整模块或当前页面全部功能一键启停，共 **35 个模块 / 113 项开关**
- **状态可见**：页面右下角状态条实时显示已启用、已加载功能与待刷新提示
- **自动更新**：本地安装包内置更新检查与桌面通知，升级后无需重配开关
- **完全开源**：MIT / GPL-3.0 双协议，源码与构建流程全部公开

## 快速安装（本地安装包）

在 Chrome / Edge 商店版上架前，**本地安装包是唯一官方发布形态**：

1. 前往 [steamplus.cn](https://steamplus.cn) 点击「下载本地安装包」，获取 `SteamPlus-local.zip`
2. 解压到一个固定文件夹（后续更新覆盖同名文件夹即可保留配置）
3. 打开 `chrome://extensions`（Chrome）或 `edge://extensions`（Edge），浏览器版本需 **111 及以上**，开启右上角「开发者模式」
4. 点击「加载已解压的扩展程序」，选中解压出的文件夹，刷新 Steam 页面即可使用

详细教程与常见问题：[安装、更新与使用指南](https://steamplus.cn/help/)

> - **不要同时开启同功能的独立用户脚本**（ScriptCat / Tampermonkey），避免重复注入导致面板叠加或数据错乱。
> - 部分涉及账户或市场交易的功能（如批量激活、免费入库、重新上架）默认开启，可在设置中按需关闭。

## 核心模块

| 模块 | 覆盖能力 |
| :--- | :--- |
| **商店增强** `STORE` | 游戏库与愿望单分析 · 购物车比价 · 许可与消费分析 |
| **社区与市场** `COMMUNITY` | 市场挂单聚合 · 徽章卡片视图 · 好友管理 · 动态与主页美化 |
| **AI 游戏助手** `AI ASSISTANT` | AI 问答与点评 · 跨脚本数据协同 |
| **第三方站点** `THIRD-PARTY` | SteamDB · Nexus Mods · Epic · EA · 杉果（Sonkwo）增强 |
| **外接脚本模块** `EXTERNAL` | PS Plus 状态浮层 · Steam Tidy 整理助手 · KeyScanDumper 刮 Key 激活 |
| **页面状态面板** `STATUS` | 右下角启用指示 · 需刷新提示 · 设置中心集中管理 |

> 覆盖能力随版本演进，以 [steamplus.cn](https://steamplus.cn) 与 [SteamPlus-Crx](https://github.com/steamplus-kit/SteamPlus-Crx) 的实时说明为准。

## 生态仓库

> 🌐 完整可检索产品目录与架构图：<https://steamplus.cn/products/> · 📋 路线图：[`ROADMAP.md`](https://github.com/steamplus-kit/.github/blob/main/ROADMAP.md) · 🧭 开发者生态愿景与共建蓝图：[`ECOSYSTEM-VISION.md`](https://github.com/steamplus-kit/.github/blob/main/ECOSYSTEM-VISION.md)（[官网愿景页](https://steamplus.cn/vision/)）
>
> 当前组织公开仓库 **40 个**（2027-01-02 GitHub API 实测，含当日新增 12 个开发者基建与工具链仓库；实时清单以 [steamplus.cn/products/](https://steamplus.cn/products/) 与 GitHub 组织页为准），以下按方向列出全部开源项目。

**核心扩展与基础设施**

| 仓库 | 说明 |
| :--- | :--- |
| [SteamPlus-Crx](https://github.com/steamplus-kit/SteamPlus-Crx) | **SteamPlus 主扩展仓库**（Chrome / Edge MV3，TypeScript） |
| [steamplus-site](https://github.com/steamplus-kit/steamplus-site) | SteamPlus 官网源码（steamplus.cn，含 `/products/` 生态索引页、`/vision/` 生态愿景页与 `/developers/` 开发者门户） |
| [steam-scriptcat-scripts](https://github.com/steamplus-kit/steam-scriptcat-scripts) | Steam 用户增强脚本合集（ScriptCat / Tampermonkey / GreasyFork） |
| [steam-namespace](https://github.com/steamplus-kit/steam-namespace) | 用户脚本依赖与共享库分发（`@require` / `@resource`） |
| [steam-namespace-dist](https://github.com/steamplus-kit/steam-namespace-dist) | `steam-namespace` 版本化分发与 `.d.ts` 类型镜像（固定 tag + sha384 SRI 哈希，避免 `@main` 引用漂移） |

**AI、数据与开发者基建**

| 仓库 | 说明 |
| :--- | :--- |
| [steam-mcp-server](https://github.com/steamplus-kit/steam-mcp-server) | 独立 Steam MCP Server：库存 / 比价 / 史低 / 成就 / 家庭库等 10 个工具，支持 Claude / Cursor 与浏览器桥 |
| [steam-sdk](https://github.com/steamplus-kit/steam-sdk) | 统一数据访问 SDK（TypeScript / Go / Python 三语言绑定，`steam-python-tools` 核心能力已迁入） |
| [steam-ai-agent](https://github.com/steamplus-kit/steam-ai-agent) | Steam AI 对话智能体用户脚本与 sctl 本地 MCP 桥接 |
| [steam-mcp-suite](https://github.com/steamplus-kit/steam-mcp-suite) | 官方 5 包 MCP 服务矩阵（`@steamplus-kit/mcp-data` / `market` / `bridge` / `hosted` / `dev`，含只读、写护栏与离线开发） |
| [steamplus-skills](https://github.com/steamplus-kit/steamplus-skills) | 官方开发 Agent Skills 矩阵：首批 8 个可用 Skill + 6 套共享 Specs（另 12 个 Skill 已建占位陆续实现），附 Release zip |
| [steam-context](https://github.com/steamplus-kit/steam-context) | Steam 开发者上下文知识库：API/DOM 规约、6 套 Specs、端点与选择器字典与 [`llms.txt`](https://raw.githubusercontent.com/steamplus-kit/steam-context/main/llms.txt) |
| [steamplus-npm](https://github.com/steamplus-kit/steamplus-npm) | `@steamplus-kit` npm 包族 monorepo（`@steamplus-kit/sdk` 与 `@steamplus-kit/mcp-kit`），当前经 GitHub Release `.tgz` 分发 |
| [steamfolio](https://github.com/steamplus-kit/steamfolio) | 原生 GPU 加速 Rust 桌面应用（GPUI）与 MCP Server，游戏库整理 |

**开发者工具链、模板与投稿接口**

| 仓库 | 说明 |
| :--- | :--- |
| [spx](https://github.com/steamplus-kit/spx) | `spx` 开发者 CLI（包名 `@steamplus-kit/spx`，Release `v0.1.1`）：`init/dev/test/lint/build/publish/skill/mcp` 8 个子命令，零运行时依赖 |
| [spx-publish-action](https://github.com/steamplus-kit/spx-publish-action) | GitHub 发布 Action（`uses: steamplus-kit/spx-publish-action@v1`）：封装 `spx` lint/test/build 门禁与 GitHub Release 幂等发布 |
| [template-userscript](https://github.com/steamplus-kit/template-userscript) | 官方用户脚本 GitHub 模板：接入 `spx`、CI 检查与 Release 工作流 |
| [template-webtool](https://github.com/steamplus-kit/template-webtool) | 官方纯前端网页工具 GitHub 模板：零构建器静态工程与标准 zip 打包 |
| [template-mcp](https://github.com/steamplus-kit/template-mcp) | 官方 MCP Server GitHub 模板：零依赖 stdio JSON-RPC 服务骨架 |
| [steamkit-market-api](https://github.com/steamplus-kit/steamkit-market-api) | `steamkit.cn` 机器投稿接口源码（`/api/dev` 已挂载生产）：Bearer Token 鉴权、两步上传，投稿一律进入人工待审队列，绝不自动上架 |

**促销推送、CLI 与自动化分发**

| 仓库 | 说明 |
| :--- | :--- |
| [steam-price-alert](https://github.com/steamplus-kit/steam-price-alert) | Steam 降价 / 促销 / 免费游戏订阅推送（Telegram Bot + Discord Webhook + RSS，支持愿望单与阈值订阅） |
| [steamplus](https://github.com/steamplus-kit/steamplus) | `steamplus` 命令行工具（Go）：价格 / 史低 / 库存 / 成就 / 愿望单 / 促销，支持 JSON 输出与 brew/scoop 安装 |
| [steamplus-price-action](https://github.com/steamplus-kit/steamplus-price-action) | Steam 降价监控 GitHub Action：CI 中检查关注游戏降价并输出 Step Summary |
| [homebrew-tap](https://github.com/steamplus-kit/homebrew-tap) | 官方 Homebrew Tap 与 Scoop 软件桶（`brew install steamplus-kit/tap/steamplus`） |
| [steamlive-site](https://github.com/steamplus-kit/steamlive-site) | SteamLive 公开促销信息聚合站（零依赖 Node.js + SQLite） |
| [steamlive-api](https://github.com/steamplus-kit/steamlive-api) | SteamLive 开放开发者 API 网关（API Key 鉴权、配额限流、CORS 白名单、ETag 快照缓存）· 公网 HTTPS 网关已上线：[API 文档](https://api.steamvault.cn/docs) |

**桌面应用与网页工具**

| 仓库 | 说明 |
| :--- | :--- |
| [steam-replay](https://github.com/steamplus-kit/steam-replay) | Steam 年度回顾生成器（纯前端本地解析 / 书签抓取，一键生成分享长图与回顾链接）· [在线体验](https://steamplus-kit.github.io/steam-replay/) |
| [steam-game-hub](https://github.com/steamplus-kit/steam-game-hub) | Steam 游戏库与消费分析桌面应用（Tauri 2 + React 19 + TypeScript） |
| [steam-insight](https://github.com/steamplus-kit/steam-insight) | 游戏数据分析与时长跟踪客户端（Go + NSGo，本地存储，跨平台） |
| [steam-python-tools](https://github.com/steamplus-kit/steam-python-tools) | Python 命令行工具集（ITAD 价格分析、SteamDB 解析、合集同步、封面下载） |
| [steam-web-tools](https://github.com/steamplus-kit/steam-web-tools) | Steam / 游戏平台离线网页小工具合集 |

**脚本模块、站点插件与客户端二创**

| 仓库 | 说明 |
| :--- | :--- |
| [steam-market-enhancer](https://github.com/steamplus-kit/steam-market-enhancer) | 社区市场交易增强脚本 |
| [steam-social-nexus](https://github.com/steamplus-kit/steam-social-nexus) | 好友动态与社交中心、社交分析仪表板 |
| [steam-badge-atlas](https://github.com/steamplus-kit/steam-badge-atlas) | Steam 徽章分析交易增强（价值评估与合卡/卖卡收益计算） |
| [steam-tidy](https://github.com/steamplus-kit/steam-tidy) | Steam 整理助手（批量忽略厂商、愿望单清理等） |
| [steam-keyscan-dumper](https://github.com/steamplus-kit/steam-keyscan-dumper) | 一键刮 Key 与批量激活脚本 |
| [steam-psplus-overlay](https://github.com/steamplus-kit/steam-psplus-overlay) | 商店页面展示游戏 PS Plus 档位状态 |
| [gamevault-millennium-plugins](https://github.com/steamplus-kit/gamevault-millennium-plugins) | Steam 客户端 Millennium 插件（封面收藏与数据分析） |
| [gamevault-nsgo-client](https://github.com/steamplus-kit/gamevault-nsgo-client) | GameVault NSGO 客户端（Go + NSGo 原生 UI） |
| [gamevault-decky-plugins](https://github.com/steamplus-kit/gamevault-decky-plugins) | Steam Deck Decky 插件 |

## 链接

- 官网下载：<https://steamplus.cn>
- 开源生态目录：<https://steamplus.cn/products/> · 生态愿景页：<https://steamplus.cn/vision/>
- 开放 API 文档：<https://api.steamvault.cn/docs>（网关 <https://api.steamvault.cn>）
- 生态路线图：<https://github.com/steamplus-kit/.github/blob/main/ROADMAP.md>
- 安装指南：<https://steamplus.cn/help/>
- 开发者门户：<https://steamplus.cn/developers/>（现有开发库指引 + 开发最佳实践 + 贡献流程）
- 问题反馈：<https://steamplus.cn/feedback/> · [GitHub Issues](https://github.com/steamplus-kit/SteamPlus-Crx/issues)
- 邮件联系：<healer2047@sina.com>

<div align="center">

<img src="https://raw.githubusercontent.com/steamplus-kit/.github/main/profile/assets/divider.svg" width="100%" alt="">

<sub>© 2027 SteamPlus 开源社区 · 由原 SteamKit 浏览器扩展升级而来 · 与 Valve / Steam 官方无关</sub>

</div>
