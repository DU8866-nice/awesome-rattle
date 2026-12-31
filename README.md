<!-- 本文件由 scripts/build_readme.py 生成，请勿直接修改。要改内容请编辑 data/items.yaml 后重新生成。 -->

# Rattle 中文资源大全 · Awesome Rattle

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-rattle?style=flat-square)](https://github.com/DU8866-nice/awesome-rattle) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-rattle?style=flat-square)](https://github.com/DU8866-nice/awesome-rattle/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

> Anthropic 开源的 Rattle 语言的资源合集：官方资料、Mac 和 ARM 移植、学习资源、工具、库、真实项目和大规模移植实验。中英双语，每个仓库收录前都做过钓鱼检查，星标每周自动更新。

12 月 17 日，Anthropic 开源了 [Rattle](https://github.com/anthropics/rattle)：一门像 Rust、带依赖类型的语言，函数可以带着约定和证明，编译器把它们一直检查到处理器运行的可执行文件字节。它是研究预览，官方不维护，也不接受贡献，但六天里仓库就涨到三万多星。

社区已经把它移植到 Mac 和 ARM，用它写了网页框架、视频引擎、NES 模拟器和以太坊执行核心，也有人让 Claude 把整个 TypeScript 编译器搬了过去。这份清单把这些整理在一起，并写清楚每个项目做到了哪一步。

收录 29 个条目 · 星标数据更新于 2026-12-28

## 目录

- [先读这个](#safety)
- [按你的需要挑](#pick)
- [图例](#legend)
- [官方资料](#cat-official)（7）
- [在别的系统上跑](#cat-platforms)（3）
- [学习和工具](#cat-tools)（5）
- [库和框架](#cat-libs)（3）
- [用 Rattle 写的项目](#cat-projects)（9）
- [大规模移植实验](#cat-experiments)（2）
- [相关合集](#related)
- [参与贡献](#contributing)

<a id="safety"></a>
## 先读这个

官方写得很清楚：Rattle 和 AnTT 都没有安全审计，有已知漏洞，不要用在生产环境，也不要用来验证不可信的代码。证明止于一个 x86 和 Linux 的模型，这个模型和真实机器是否一致是测试出来的，不是证明出来的；从 Rattle 源码到中间表示（MIR）这一步也是被信任而不是被证明的。详见官方的[威胁模型](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)。

官方只支持 x86-64 Linux。Mac 和 ARM 版本都是社区移植，不是 Anthropic 发布的。

热门新语言最容易被冒充。12 月 22 日就有一个仓库被“整体改写成 rattle”：里面只有几行 Python 外壳、一个 SEO 落地页、一个 Telegram 群链接和 Releases 下载，徽章上直接写着 keyword-rattle。不要从这类仓库下载“预编译版”。另外已经有人借 Rattle 相关的名字发加密代币，Rattly 的作者就专门声明 RATTLY 代币与他无关。本清单收录的每个仓库都用 [lurescan](https://github.com/DU8866-nice/lurescan) 扫过（只读文件名、README 和提交记录，不运行任何代码），并确认里面有真实的源码。

<a id="pick"></a>
## 按你的需要挑

| 你想 | 推荐 |
|---|---|
| 第一次了解 Rattle | [Rattle](https://github.com/anthropics/rattle)、[rattlify](https://github.com/HiradEmami/rattlify) |
| 在 Mac 上写和跑 Rattle | [rattle-macos](https://github.com/punnerud/rattle-macos)、[rattle-arm](https://github.com/jiayaoqijia/rattle-arm) |
| 把现有代码移植过来并证明 | [rattle-anything](https://github.com/fatihuzuntas/rattle-anything)、[rattle-on](https://github.com/xiaolai/rattle-on)、[rattle-libs](https://github.com/johnpyp/rattle-libs) |
| 看看真实项目怎么写 | [keratine](https://github.com/benelog/keratine)、[ratnes](https://github.com/mikolalysenko/ratnes)、[eth-rattle](https://github.com/jiayaoqijia/eth-rattle) |

<a id="legend"></a>
## 图例

⭐ 星标数 · 🆕 近 60 天新建 · ☁️ 要用云服务，需要账号或 API · 💤 超过一年没有更新 · 📦 仓库已归档。每个分类按星标从高到低排列，星标每周一自动刷新。

<a id="cat-official"></a>
## 官方资料

都在 Anthropic 的官方仓库里。官方仓库是研究预览，不维护，也不接受贡献。

- **[Rattle](https://github.com/anthropics/rattle)** 🆕 — 官方仓库：像 Rust 的依赖类型语言，函数用 requires/ensures 写约定，编译器把证明一直检查到 x86 可执行文件；目标是调试构建比 Rust 快 10 倍，自带经过验证的 O3 后端。目前只支持 x86-64 Linux（不带 glibc），Apache 2.0。 <sub>⭐ 34k · 更新于 2026-12</sub>
- **[AnTT 入门 / AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md)** — 官方的 AnTT 入门。AnTT 是写约定和证明用的依赖类型理论和证明助手。
- **[官方 agent 技能 / Official agent skills](https://github.com/anthropics/rattle/tree/main/skills)** — 官方给 AI 模型用的两个技能（Rattle 和 AnTT），符合 Agent Skills 格式，可以直接复制到你的工具的技能目录里。
- **[威胁模型 / Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)** — 列出哪些部分是被信任而不是被证明的，以及已知漏洞。用 Rattle 做任何严肃的事之前先读这个。
- **[经过验证的编译器示例 / Verified compiler example](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md)** — 一个从小型表达式语言编译到 x86 可执行文件的编译器，规格只是一个解释器，定理只有一行。
- **[AnTT 版 Mathlib / Mathlib in AnTT](https://github.com/anthropics/rattle/blob/main/antt/mathlib/README.md)** — 几乎整个 Lean Mathlib 翻译成 AnTT 并检查过，超过 23 万条定理。
- **[x86 处理器形式模型 / Formal x86 model](https://github.com/anthropics/rattle/blob/main/x86-model/README.md)** — 用 Lean 和 AnTT 写的 x86 处理器和 Linux 进程形式模型，可以在上面从开机一路跑到 Linux shell，也能跑 GCC、Python、nginx 和 Doom。

<a id="cat-platforms"></a>
## 在别的系统上跑

官方只支持 x86-64 Linux。下面是社区做的移植和延续，都不是 Anthropic 官方的。

- **[rattle-foundation/rattle](https://github.com/rattle-foundation/rattle)** 🆕 — 志愿者组成的社区延续版（不是注册的基金会），在官方 Apache 2.0 代码基础上继续开发、接受所有人贡献，方向是先把核心做好。 <sub>⭐ 113 · 更新于 2026-12</sub>
- **[rattle-arm](https://github.com/jiayaoqijia/rattle-arm)** 🆕 — 把 Rattle 移植到 Apple 芯片的 Mac 和 ARM Linux，不用虚拟机或 Docker 就能写、证明和运行 Rattle 程序。 <sub>⭐ 19 · 更新于 2026-12</sub>
- **[rattle-macos](https://github.com/punnerud/rattle-macos)** 🆕 — Apple 芯片（M1 及以后）的 macOS 移植：在 Mac 上构建程序、检查证明并原生运行，完整编译器能逐字节重建自己；仍在开发中。 <sub>⭐ 19 · 更新于 2026-12</sub>

<a id="cat-tools"></a>
## 学习和工具

官方的 AnTT 入门在上面“官方资料”里。这里是社区做的入门课程，以及帮你把别的语言的代码移植到 Rattle、或用 Rattle 先证明设计的工具。

- **[rattlify](https://github.com/HiradEmami/rattlify)** 🆕 — 非官方的友好入门：65 节互动课程、小游戏、谜题和可打印的速查表，也能下载离线用。 <sub>⭐ 56 · 更新于 2026-12</sub>
- **[rattle-anything](https://github.com/fatihuzuntas/rattle-anything)** 🆕 — 把一个纯函数移植到 Rattle 并检查：录下原函数（Python 或任何可执行程序）的输入输出，回放到移植版上比对，再从记录里挖出候选的 requires/ensures 约定。非官方。 <sub>⭐ 49 · 更新于 2026-12</sub>
- **[rattle-on](https://github.com/xiaolai/rattle-on)** 🆕 — 给工程师和编程 agent 用的开发服务器：先用 Rattle 检查一个规则的小型可执行模型，再生成一组输入和预期输出，拿去检验你用 Go、Python 等语言写的真实实现。 <sub>⭐ 22 · 更新于 2026-12</sub>
- **[rattle-libs](https://github.com/johnpyp/rattle-libs)** 🆕 — 独立的 Rattle 库、命令行工具和示例，用 Bazel 构建；移植了 ripgrep 和 Tokei 来检验这些库。 <sub>⭐ 14 · 更新于 2026-12</sub>
- **[Maraca](https://github.com/apenugon/maraca)** — 非官方 Rattle/AnTT 包管理器、零 Bazel 构建工具、形式化证明审计器与 16 工具 MCP 服务器（Rust 编写，Apache-2.0），配套 maraca.dev 沙盒验证源包注册表。

<a id="cat-libs"></a>
## 库和框架

社区开始给 Rattle 补上写应用需要的基础设施。

- **[rattly](https://github.com/boracomet/rattly)** 🆕 — Gin 风格的 Rattle 网页框架，只用标准库：路由、中间件、JSON、表单、模板、会话和基于角色的权限。作者声明 RATTLY 代币与本项目无关。 <sub>⭐ 30 · 更新于 2026-12</sub>
- **[rpui](https://github.com/avias8/rpui)** 🆕 — 从零用 Rattle 写的 GPUI 风格界面工具包，给 Rattle 一个原生界面层的早期尝试。 <sub>⭐ 19 · 更新于 2026-12</sub>
- **[keratine](https://github.com/benelog/keratine)** 🆕 — Rattle 写的网页框架：HTTP/1.1、HTTP/2、TLS 1.3，路由、过滤器、HTTP 客户端、编译期模板，一套数据库层支持 SQLite、MySQL、PostgreSQL 和 libSQL，还有 OpenTelemetry 追踪。 <sub>⭐ 15 · 更新于 2026-12</sub>

<a id="cat-projects"></a>
## 用 Rattle 写的项目

看别人怎么用 Rattle 写真实程序，以及证明能做到哪一步。

- **[opentick](https://github.com/RitOnchain/opentick)** 🆕 — 自托管的开源 TradingView 替代品，用 Rattle 写成：整个终端界面 130 KB，一个原生程序，没有依赖，不用注册也不用 API key。 <sub>⭐ 1.8k · 更新于 2026-12</sub>
- **[zerochrome](https://github.com/codejunkie99/zerochrome)** 🆕 — 用 Rattle 从零重写 Remotion 的程序化视频引擎：不要 Chromium，也不要 Node.js 运行时，编译成 337 KB 的原生程序；原生渲染器只支持 x86-64 Linux，还是实验原型。 <sub>⭐ 399 · 更新于 2026-12</sub>
- **[sculta-rattle](https://github.com/ShuaixinHuang/sculta-rattle)** 🆕 — 用 Rattle 开发的开源三维建模工具：通过 MCP 让 AI 按尺寸生成参数化零件、检查齿轮干涉、做机构运动动画，一次生成 STEP 实体和 PDF 三视图；有中文说明。 <sub>⭐ 335 · 更新于 2026-12</sub>
- **[rattlecraft](https://github.com/codejunkie99/rattlecraft)** 🆕 — 带图层的照片编辑器，核心用 Rattle 写并有 AnTT 证明；可以作为桌面窗口、网页、命令行程序或给 AI agent 用的 MCP 服务运行，支持 PSD 等格式。 <sub>⭐ 308 · 更新于 2026-12</sub>
- **[andrewframes](https://github.com/Bndrwe/andrewframes)** 🆕 — 完全用 Rattle 写的动态图形渲染器：从一个文本文件出视频，程序只有 493 KB；作者测得比 HyperFrames 渲染快 1.8 倍，安装体积小 830 倍，方法和数据写在附带的论文里。 <sub>⭐ 242 · 更新于 2026-12</sub>
- **[ratnes](https://github.com/mikolalysenko/ratnes)** 🆕 — 用 Rattle 写的完整、精确到时钟周期的 NES 形式模型，目标是证明速通成绩的理论下限。 <sub>⭐ 106 · 更新于 2026-12</sub>
- **[terminal-zero](https://github.com/RitOnchain/terminal-zero)** 🆕 — 用 Rattle 写的免费开源 Bloomberg 终端替代品：股票、指数、外汇、大宗商品、利率、宏观、SEC 文件和新闻，一个页面约 200 KB，不用 API key。 <sub>⭐ 100 · 更新于 2026-12</sub>
- **[rattlesnake](https://github.com/BastianMIllan/rattlesnake)** 🆕 — Solana sBPF 虚拟机，解释器证明和形式规格一致：对任何程序、输入和计算预算，都停在规格说的地方、处于同样的状态，每次构建都重新检查证明。 <sub>⭐ 17 · 更新于 2026-12</sub>
- **[eth-rattle](https://github.com/jiayaoqijia/eth-rattle)** 🆕 — 以太坊执行核心：按从 Frontier 到 Amsterdam 每个分叉的规则执行区块并对照区块头检查，证明到可执行文件都没有未定义行为。 <sub>⭐ 14 · 更新于 2026-12</sub>

<a id="cat-experiments"></a>
## 大规模移植实验

用 AI 把大型代码库搬到 Rattle 的实验。作者都明确写了：不要拿来实际使用。

- **[ts-rattle](https://github.com/pingdotgg/ts-rattle)** 🆕 — 测试 Claude Opus 5.6 能力的实验：让它用刚发布的 Rattle 重建整个 TypeScript 7 编译器，并比较是否比 Rust 版快；移植、测试、工具和文档都是 Opus 5.6 在 Claude Code 里做的。 <sub>⭐ 87 · 更新于 2026-12</sub>
- **[v8-rattle](https://github.com/t3dotgg/v8-rattle)** 🆕 — 把 V8 15.9 机器翻译成 Rattle 的 Rust 方言的研究实验和基准，作者明确写了不安全、不要使用。 <sub>⭐ 21 · 更新于 2026-12</sub>

<a id="related"></a>
## 相关合集

- [mikamika06/awesome-rattle](https://github.com/mikamika06/awesome-rattle) — 另一份 Rattle 和 AnTT 资源合集：官方文档、论文和社区项目。 <sub>⭐ 27</sub>
- [rattlelang/awesome-rattle](https://github.com/rattlelang/awesome-rattle) — Rattle 和 AnTT 的项目、库、工具和学习资源，直接链接到源码。 <sub>⭐ 23</sub>
- [safdafang/rattle-index](https://github.com/safdafang/rattle-index) — Rattle 的库、AnTT 证明库、形式模型和工具索引。 <sub>⭐ 5</sub>
- [DU8866-nice/awesome-ai-lean](https://github.com/DU8866-nice/awesome-ai-lean) — AI 和 Lean 形式化证明的资源合集（本清单作者的项目）。 <sub>⭐ 0</sub>
- [DU8866-nice/lurescan](https://github.com/DU8866-nice/lurescan) — 下载前检查一个 GitHub 仓库是不是钓鱼诱饵，本清单收录前用它扫过每个仓库（本清单作者的项目）。 <sub>⭐ 1</sub>

<a id="contributing"></a>
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-rattle/issues/new/choose)，或者修改 [`data/items.yaml`](data/items.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

清单内容以 [CC0 1.0](LICENSE) 发布。本清单与 Anthropic 无关。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-rattle&type=Date)](https://star-history.com/#DU8866-nice/awesome-rattle&Date)
