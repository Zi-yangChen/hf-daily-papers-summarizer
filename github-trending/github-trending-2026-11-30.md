# GitHub Trending 每日自动总结报告 (2026-11-30)

作为一名 AI 软件架构师，为您带来 2026 年 11 月 30 日 GitHub Trending 榜单的深度解析。今日榜单展现出 **AI Agent 技能标准化（Agent Skills/MCP）** 的全面爆发、**垂直领域 AI 自动化（SRE、安全红队、合规审查、视频剪辑）** 的深入落地，以及 **本地优先与轻量化 AI 模型训练** 的强劲趋势。

---

## 1. Trending Top 20 表格

| 项目名称与链接 | 语言 | 总 Star | 今日新增 Star | 功能描述 |
| :--- | :--- | :--- | :--- | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 28,691 | 1,221 | 专门面向 Claude Code 的红队渗透与漏洞挖掘 Agent 技能包 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 329,937 | 826 | 可落地的 Agent 技能框架与软件开发方法论 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 68,231 | 622 | 将任意软件转化为 Agent 原生可调用的命令行工具库 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 73,031 | 353 | 2 小时内从零开始训练 64M 参数极轻量大语言模型 |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 20,399 | 175 | Cursor 官方插件规范与官方插件集合库 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 213,018 | 655 | 专为 AI Agent 设计的网页爬取与数据接入知识基础设施 |
| [nginx/nginx](https://github.com/nginx/nginx) | C | 33,881 | 94 | 官方 NGINX 开源 Web 服务器与反向代理项目 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | 13,174 | 101 | 英特尔开源的 AI 模型推理优化与部署工具包 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | 75,539 | 530 | 专为 AI 编程助手设计的纯 HTML+SVG 编辑级架构图生成库 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 552 | 552 | 跨多平台（Reddit、X、HN等）进行全网热点调研与总结的 Agent 技能 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | 14,350 | 332 | 适配 Stitch MCP 服务器的标准 Agent 技能扩展库 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | 9,214 | 715 | 避免 App Store 与 Google Play 拒审的规避指南与 AI 审查技能 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | 16,733 | 309 | 专注于 CI/CD 可靠性与故障自愈的开源 SRE AI Agent |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | TypeScript | 80,389 | 458 | 融合文档、白板与数据库的下一代本地优先开源知识库 |
| [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | Python | 21,190 | 614 | 功能强大的多平台综合全能资源下载工具 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 18,710 | 557 | 本地优先的开源 AI 长视频自动切片短视频工具与 MCP 服务器 |

---

## 2. 项目详细分析

### 1. elementalsouls/Claude-BugHunter
* **核心功能与技术特点**：该项目是专为 Claude Code 打造的红队渗透与漏洞挖掘技能包。它整合了 85 个 Agent 技能、16 个斜杠命令（Slash Commands），以及基于 24 个核心漏洞类别提炼出的 681 个已知漏洞报告模式。此外，它还配备了针对企业身份认证与基础设施攻击的策略矩阵，能够显著提升 AI 在自动化安全审计中的表现。
* **主要技术栈和实现方式**：项目采用 Python 进行逻辑调度与模式匹配，利用模块化的 YAML/JSON 配置文件来定义攻击向量与检测规则，完美契合 Claude Code 的 Agent 扩展标准。
* **适用的应用场景**：适用于企业安全团队进行自动化红队对抗测试、安全研究员审计开源代码库、渗透测试员进行辅助漏洞挖掘等安全场景。

### 2. obra/superpowers
* **核心功能与技术特点**：obra/superpowers 提供了一套行之有效的 Agent 技能框架与软件开发工程方法论。它旨在消除大模型在写代码时的盲目性与随机性，通过结构化约束引导 AI Agent 进行需求分析、架构设计与单元测试驱动开发。
* **主要技术栈和实现方式**：主要基于 Shell 脚本与 Prompt 工程架构，建立了一套严格的上下文传递与工作流执行规范。它以轻量级命令驱动机制，让 AI 代理严格按照软件工程的标准路径生成可运行的代码。
* **适用的应用场景**：适合希望在实际工程项目中规范使用 Cursor、Claude Code 等 AI 编程工具的全栈开发者与技术团队。

### 3. HKUDS/CLI-Anything
* **核心功能与技术特点**：该项目提倡“CLI-Anything”理念，致力于将所有传统软件与 GUI 应用转化为 Agent 原生（Agent-Native）可直接调用的命令行接口。它通过自动建立规范的 CLI 包裹协议，打破了传统软件无 API 或 GUI 操作难以被 LLM 调用的壁垒。
* **主要技术栈和实现方式**：系统使用 Python 构建，内部集成了自动化 API 映射、UI 操作转命令行逻辑及动态 CLI 生成引擎，并推出了配套的线上服务平台 CLI-Hub。
* **适用的应用场景**：适用于复杂遗留系统（Legacy Systems）的现代化 AI改造、自动化运维 Agent 搭建以及无人值守工作流的构建。

### 4. jingyaogong/minimind
* **核心功能与技术特点**：MiniMind 展现了极致的轻量化 LLM 训练能力，允许开发者在普通个人电脑上仅用 2 小时从零训练出一个 64M 参数量的微型大语言模型。项目完整展示了 Pretrain、SFT（指令精调）及 Direct Preference Optimization (DPO) 的全流程。
* **主要技术栈和实现方式**：完全基于 Python 和 PyTorch 框架开发，无重度依赖包，代码结构清晰简明，极其适合直观理解 Transformer 内部结构与训练机制。
* **适用的应用场景**：适合大模型入门学习者深入理解底层训练细节、边缘计算设备的极轻量模型部署测试，以及特定小任务的专项模型实验。

### 5. cursor/plugins
* **核心功能与技术特点**：该仓库定义了 Cursor IDE 插件的官方开放规范，并集成了由官方支持的一系列示范插件。它允许开发者通过标准化的扩展机制为 Cursor 注入更强的工具链集成能力。
* **主要技术栈和实现方式**：采用 TypeScript 进行构建，利用 JSON Schema 定义配置标准，实现了插件生命周期的管理与 IDE 内部上下文API的对接。
* **适用的应用场景**：适合开发者拓展 Cursor 的本地能力，例如接入公司内部工具链、定制专属的代码生成与重构插件。

### 6. firecrawl/firecrawl
* **核心功能与技术特点**：Firecrawl 是专为 LLM 与 AI Agent 设计的数据抓取与检索基础设施。它能够通过单一 API 接口访问和解析超过 550 个数据源，将复杂的网页动态渲染内容直接转化为符合大模型理解的 Markdown 或干净 JSON 格式。
* **主要技术栈和实现方式**：核心采用 TypeScript 编写，包含分布式的爬虫引擎、反爬机制绕过逻辑以及基于 AI 的网页结构提取算法。
* **适用的应用场景**：非常适合用于构建 RAG（检索增强生成）知识库、实时信息检索 Agent、行业竞争分析与自动化数据采集任务。

### 7. nginx/nginx
* **核心功能与技术特点**：作为全球顶级的开源 Web 服务器和反向代理服务器，NGINX 以高并发、极低的内存消耗和极强的稳定性著称。它支持 HTTP/HTTPS、gRPC、TCP/UDP 的负载均衡，依然是当今云计算基础设施的核心石墨。
* **主要技术栈和实现方式**：采用纯 C 语言编写，基于高性能的事件驱动（Event-driven）非阻塞架构（如 epoll/kqueue），实现了对系统资源的最大化利用。
* **适用的应用场景**：适用于大型高并发网站的流量入口 gateway、微服务 API 网关、静态资源 CDN 源站，以及容器化集群中的 Ingress 控制器。

### 8. openvinotoolkit/openvino
* **核心功能与技术特点**：OpenVINO 是由 Intel 推出的开源 AI 推理框架与模型优化工具包。它能对从 PyTorch、TensorFlow 或 ONNX 导出的大模型进行量化、剪枝与图优化，从而在各种硬件平台上发挥最大性能。
* **主要技术栈和实现方式**：底层核心使用 C++ 编写，提供了 Python 接口。结合了先进的模型量化技术（INT8/FP16）与跨硬件加速库（CPU、iGPU、dGPU、NPU）。
* **适用的应用场景**：适用于将深度学习与大语言模型部署到边缘设备、工业视觉检测系统以及对推理响应时延有苛刻要求的生产环境。

### 9. cathrynlavery/diagram-design
* **核心功能与技术特点**：该项目为 Claude Code、Cursor、Copilot 等 AI 编程助手提供了一套高质量的架构图设计规范。它拒绝使用臃肿的 Mermaid 图表，而是提供 52 种开箱即用的纯自包含 HTML + SVG 编辑级图表模板，呈现出出版级别的视觉效果。
* **主要技术栈和实现方式**：完全采用标准 HTML5 与矢量 SVG 构建，无需引入任何第三方 JavaScript 依赖或阴影渲染库，极度轻量且无损缩放。
* **适用的应用场景**：适用于系统架构师和技术文档编写者，利用 AI 助手快速自动生成清晰、美观的高质量系统架构图和流程图。

### 10. mvanhorn/last30days-skill
* **核心功能与技术特点**：这是一个增强型 AI Agent 技能库，能够跨 Reddit、X (Twitter)、YouTube、Hacker News、Polymarket 及通用 Web 自动检索过去 30 天的特定主题讨论，并总结出具有事实依凭的深度趋势报告。
* **主要技术栈和实现方式**：项目基于 Python 实现，利用各平台的 API/爬虫获取实时数据，并通过特定 Prompt 链进行多源信息的交叉验证与内容归纳。
* **适用的应用场景**：适用于市场研究员、产品经理、投资分析师及内容创作者进行行业热点追踪、竞品分析与社群舆情监控。

### 11. google-labs-code/stitch-skills
* **核心功能与技术特点**：由 Google Labs 推出的 Agent 技能扩展库，专为 Stitch MCP (Model Context Protocol) 服务器设计。它完全遵循 open agent skills 标准，具备跨平台的兼容性，可无缝运行于 Cursor、Gemini CLI、Claude Code 等主流环境。
* **主要技术栈和实现方式**：基于 TypeScript 编写，严格遵循 MCP 规范建立上下文交互和 Tool-Calling 架构，保证了跨工具调用的安全与确定性。
* **适用的应用场景**：适合希望构建跨 IDE、跨终端通用 Agent 工作流的开发者，扩展大模型的本地操作与外部服务对接能力。

### 12. mjmirza/app-store-compliance
* **核心功能与技术特点**：这是一个专门用于规避 Apple App Store 和 Google Play 拒审风险的防御型 Agent 技能与知识库。内置了 128 个已知拒审模式及解决方案，自动校验隐私清单（Privacy Manifest）与 Data Safety，同时追踪 117 项全球法律合规截止时间（如 EU AI Act、DSA、COPPA）。
* **主要技术栈和实现方式**：基于 Shell 脚本与 Agent 技能描述文件，结合了正则静态代码扫描与自动化政策文本对比逻辑。
* **适用的应用场景**：适合独立开发者、移动端 App 开发团队在应用提交上架前进行自动化合规预审，大幅降低应用被拒绝上架的概率。

### 13. Tracer-Cloud/opensre
* **核心功能与技术特点**：OpenSRE 是一个专注于提升 CI/CD 流水线可靠性的开源 SRE AI Agent。它能够智能监控 CI/CD 流程中的构建错误、测试失败与部署异常，并给出根因分析及自动修复提案。
* **主要技术栈和实现方式**：基于 Python 研发，与主流 DevOps 工具链（GitHub Actions, GitLab CI 等）深度集成，通过结合日志分析算法与 LLM 达成故障自愈。
* **适用的应用场景**：适用于 DevOps 团队和 SRE 工程师，减少处理断流构建（Broken Builds）的人工成本，提高持续集成与交付的稳定性。

### 14. toeverything/AFFiNE
* **核心功能与技术特点**：AFFiNE 是一款下一代开源知识库工具，完美集成了 Notion 的文档编辑模式与 Miro 的无界白板画布。它秉承隐私优先原则，支持本地优先存储与实时多端协作。
* **主要技术栈和实现方式**：前端使用 TypeScript、React 以及 WebAssembly 构建，后端包含基于 Rust 的高性能数据同步节点与本地数据库引擎。
* **适用的应用场景**：适合注重数据隐私的个人与团队，用于项目规划、思维导图整理、知识库构建以及跨领域的协同创作。

### 15. XiaoYouChR/Ghost-Downloader-3
* **核心功能与技术特点**：Ghost-Downloader-3 被誉为“下载器的集大成者”，是一个全能型的多媒体与文件下载桌面工具。它支持多线程加速、多视频网站解析以及断点续传功能。
* **主要技术栈和实现方式**：采用 Python 结合图形化 GUI 框架开发，底层封装了主流解析库与协议处理模块，提供了简单直观的操作界面。
* **适用的应用场景**：适用于普通用户和媒体从业者快速批量离线下载网络视频、音频及文件资源。

### 16. zhouxiaoka/autoclip
* **核心功能与技术特点**：AutoClip 是 OpusClip 的开源替代品，它是一款本地优先的 AI 短视频自动剪辑桌面工具与 MCP 服务器。只需输入长视频链接，工具即可自动完成高光片段提取、智能裁切、字幕生成、封面制作及社交媒体文案生成。
* **主要技术栈和实现方式**：使用 Python 开发，集成了本地 Whisper 语音识别与轻量视觉模型，支持零订阅费的完全本地化推理，并可通过 MCP 服务器与其他 Agent 联动。
* **适用的应用场景**：适合播客主、自媒体创作者与营销团队，快速将长视频/访谈自动转化为适配抖音、小红书、TikTok、Reels 的短视频。

---

## 3. 今日趋势特点总结

1. **Agent 技能（Agent Skills）与 MCP 生态全面标准化**
   从 `google-labs-code/stitch-skills` 到 `obra/superpowers`、`cursor/plugins` 以及绑定 MCP 协议的 `autoclip`，AI 正在从单一的 Prompt 交互演变为严格遵守协议规范的技能模块（Agent Skills）。生态正在形成标准，使得一套 Agent 技能可以跨 Cursor、Claude Code、Gemini CLI 等多个平台直接协同复用。

2. **AI Agent 深度下沉至垂直工程痛点（Security / Compliance / SRE）**
   AI 技术的应用场景正在向深度垂直的专业工程领域渗透。无论是用于红队自动化渗透的 `Claude-BugHunter`，解决移动端应用上架合规的 `app-store-compliance`，还是保障 DevOps 流水线的 `opensre`，都表明 AI 正在成为解决特定高门槛工程问题的刚需生产力工具。

3. **本地优先（Local-First）与端侧极轻量化**
   “隐私”与“免订阅费/低成本”成为今日项目的关键关键词。例如 `minimind` 示范了极微型模型的极速训练，`autoclip` 和 `AFFiNE` 则强调数据完全掌控在用户本地的 Local-first 理念。这反映了开发者对数据安全、响应时延以及摆脱 SaaS 订阅模式的强烈需求。