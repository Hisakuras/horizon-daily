---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

> 从 122 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Anthropic 开源研究预览语言 Rattle](#item-tech-news-1) ⭐️ 8.0/10
2. [Redis 确认 GitHub 账号遭劫持并波及签名密钥](#item-tech-news-2) ⭐️ 8.0/10
3. [CockroachDB 新版本将转为闭源](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI 发布 GPT-Live-1.2，语音支持实时视频与屏幕共享](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 已验证 Rattle 解析器被曝三处缺陷](#item-tech-news-5) ⭐️ 7.0/10
6. [Meta 发布开放权重 Muse Glimmer 1.5 视觉模型](#item-tech-news-6) ⭐️ 7.0/10
7. [Immich v4.0 发布：自托管照片库的备份与加密讨论](#item-tech-news-7) ⭐️ 7.0/10
8. [AI 基准测试为何难以反映真实能力](#item-tech-news-8) ⭐️ 7.0/10
9. [Google 发布 Gemini Helium，主打高吞吐量与多步骤任务](#item-tech-news-9) ⭐️ 7.0/10
10. [libjpeg-turbo 维护者谈项目未来与可持续性](#item-tech-news-10) ⭐️ 7.0/10
11. [chonk.cpp 在单张 RTX 3090 上运行 95B Mistral 模型](#item-tech-news-11) ⭐️ 7.0/10
12. [LiteRT 新桌面加速器让 Gemma 4 在 Apple 神经引擎上更快更省电](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [Block 同意支付 9.64 亿美元和解美国司法部反洗钱指控](#item-finance-news-1) ⭐️ 8.0/10
2. [SEC 工作人员发出不采取行动函，允许 Equiniti 与 Bullish 将股票转换为代币](#item-finance-news-2) ⭐️ 7.0/10
3. [FBI 称朝鲜黑客组织 TraderTraitor 借假公司瞄准加密企业](#item-finance-news-3) ⭐️ 6.0/10
4. [Chainalysis：2026 年加密货币被盗金额突破 100 亿美元，朝鲜关联约 86%](#item-finance-news-4) ⭐️ 6.0/10
5. [币安限制与 KuCoin 的交易，回应欧盟制裁](#item-finance-news-5) ⭐️ 5.0/10
6. [法国议会通过 2027 年预算，未纳入稳定币兑换税](#item-finance-news-6) ⭐️ 5.0/10
7. [Aave 考虑动用 5300 万美元金库资金清偿以太坊上的 Kelp 债务](#item-finance-news-7) ⭐️ 5.0/10
8. [以太坊开发者削减 20 项 Hegotá提案，优先推进抗量子迁移](#item-finance-news-8) ⭐️ 5.0/10
9. [日本执政党提议放宽信托型稳定币税务申报要求](#item-finance-news-9) ⭐️ 5.0/10
10. [Coinbase 因客户数据泄露停止与身份验证服务商共享信息](#item-finance-news-10) ⭐️ 5.0/10
11. [得州为比特币矿企和 AI 数据中心制定新电网收费规则](#item-finance-news-11) ⭐️ 4.0/10
12. [Bitget 获迪拜牌照，可开展现货与保证金加密交易](#item-finance-news-12) ⭐️ 4.0/10

**科技博客**
1. [健康年龄分数只是披着年龄外衣的虚荣分](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 开源研究预览语言 Rattle](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic 在 GitHub 开源了 Rust 风格的依赖类型语言 Rattle，目前为研究预览版，不维护也不接受贡献，代码采用 Apache 2.0 许可证。项目主打端到端验证，可一直验证到目标处理器上运行的可执行字节，并称目标是调试构建比 Rust 快 10 倍、增量模式下从修改到生成二进制不到 100 毫秒。这些性能数字是项目自述目标，而非已独立验证的结果。

hackernews · guybedo · 12月18日 16:15 · [社区讨论](https://news.ycombinator.com/item?id=50953345)

**「背景」** Rattle 是 Anthropic 开源的 Rust 风格依赖类型语言，其公开目标是对通用程序进行端到端验证，一直覆盖到目标处理器上运行的可执行字节。项目目前定位为研究预览版，不维护也不接受贡献，采用 Apache 2.0 许可证。

**「社区讨论」** 有评论者指出，要评估其精化定理，需要深入 README 才能找到相关说明，而文档只列出一堆不支持的一次性示例，缺少对公平性假设（强公平还是弱公平）等前提的清晰描述，因此难以判断验证的适用范围。另有评论者认为，在 AI 范式下新语言可能还需要“人类理解”这一支柱，以降低接受阻力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#formal verification`, `#compilers`, `#research artifact`, `#Anthropic`

---

<a id="item-tech-news-2"></a>
### [Redis 确认 GitHub 账号遭劫持并波及签名密钥](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis 确认其 GitHub 账号遭到入侵，攻击者利用被劫持的账号访问了软件包签名密钥。该事件涉及广泛使用的开源项目的账号与签名密钥，属于供应链安全事件；目前公开信息未说明密钥是否被滥用或是否发布了受影响版本。

hackernews · MadrasThorn · 12月18日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**「事件背景」** 据 The Hacker News 报道，Redis 于 12 月 16 日确认两名工程师的 GitHub 账号被劫持，攻击者借此向 Redis 仓库推送了窃取密钥的 CI 工作流，其中两个工作流触及了用于签署 Linux 软件包的签名密钥所在环境。RobAuto 的报道称，这些工作流被推送到九个 Redis 仓库，目前尚未发现恶意发布版本。

**「下游影响」** 有评论者报告，其服务器构建脚本本周失败而此前正常，原因是获取 Redis 公钥的 URL 发生了变化，说明密钥相关变更已影响下游构建流程。

**「社区讨论」** 评论者普遍认为 CI/CD 中的密钥管理是薄弱环节，有人主张对具有敏感读写权限的密钥（尤其是发布软件包或部署基础设施）引入第二因素认证；也有人指出在 GitHub 上运行工作流和测试是常见攻击面，并质疑个人 GitHub 账号的安全配置为何可能优于企业账号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#github`, `#redis`, `#ci-cd`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [CockroachDB 新版本将转为闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs 宣布，CockroachDB 的新版本将不再发布源代码，从源码可用转为闭源。评论指出，23.1.28 是最后一个 Business Source 版本，该版本已于 2026 年 4 月重新以 Apache-2.0 授权；Oxide 维护 22.1 分支，Cloudflare 也在招聘工程师维护其 CockroachDB 分支。

hackernews · aghuang · 12月18日 20:50 · [社区讨论](https://news.ycombinator.com/item?id=50957123)

**「背景」** CockroachDB 自 2019 年起以源码可用（source-available）方式发布，而非完全开源；据 Cockroach Labs 2026 年 9 月 15 日的公告，公司今后不再接受针对核心 CockroachDB 代码库的代码贡献，但仍保留社区报告缺陷和问题的渠道。

**「对用户与开发者的影响」** 依赖 CockroachDB 源码进行审计、定制或自行维护分支的团队，将无法再获取新版本的源代码，只能依赖 Cockroach Labs 的发布与支持。已有分支可继续基于旧版本维护，例如 Oxide 的 22.1 长期维护分支，但新版本的功能与修复不会进入这些分支。

**「社区讨论」** 有评论认为，闭源是出于商业考虑，而 AI 降低了逆向分析编译代码的门槛，使“安全靠隐蔽”的防护更弱。另有评论指出，CockroachDB 自 2019 年起就是源码可用，此次变化只是最终不再发布源代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">Protecting Cockroach Labs&#x27; Source Code in the Age of AI</a></li>
<li>oxidecomputer/cockroach: CockroachDB 22.1.x long-term maintenance branch - GitHub</li>

</ul>
</details>

**标签**: `#databases`, `#open source`, `#licensing`, `#distributed systems`, `#software industry`

---

<a id="item-tech-news-4"></a>
### [OpenAI 发布 GPT-Live-1.2，语音支持实时视频与屏幕共享](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 8.0/10

OpenAI 发布语音模型 GPT-Live-1.2，使 ChatGPT 能够同时听、说、看，并支持摄像头实时视频和手机屏幕共享。Plus、Pro、Business 和 Enterprise 用户默认使用该模型，视频与屏幕共享在 iOS 和 Android 上提供；Free 和 Go 用户默认使用 GPT-Live-1.2 Quip。开发者可在 API 中使用该模型及视频功能，ChatGPT 同时新增 15 种语音，语音总数达到 41 种。

telegram · zaihuapd · 12月18日 16:03

**「背景」** OpenAI 在 2026 年 7 月发布 GPT-Live 时曾说明，该模型在 ChatGPT 中暂不支持语音与视频或屏幕共享同时使用，用户只能通过旧版 ChatGPT Voice（包括 Standard 和 Advanced Voice Mode）使用这些功能。此次 GPT-Live-1.2 将实时摄像头视频和手机屏幕共享纳入全双工语音交互，并新增 15 种语音。

**「影响与兼容性」** 付费层级用户无需切换即可获得全双工音视频交互，而 Free 和 Go 用户默认使用单独的 Quip 变体，因此不同层级的实际体验可能不一致。开发者若要在应用中接入实时视频，需要确认所用 API 层级是否包含该模型及视频功能。

**「社区讨论」** 有开发者称已将 GPT-Live-1.2 接入自建的 PS5 MCP，用完整 H.264 视频流替代此前从录屏抽帧的做法，并称其可作为游戏助手。也有用户质疑 OpenAI 的产品定位不清，认为难以判断该模型面向谁、解决什么问题；另有长期测试者表示，OpenAI 近期音频模型在自然对话体验上似乎有所退步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>
<li><a href="https://openai.com/index/introducing-gpt-live/">Introducing GPT-Live | OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#multimodal AI`, `#real-time video`, `#speech models`, `#API`

---

<a id="item-tech-news-5"></a>
### [Anthropic 已验证 Rattle 解析器被曝三处缺陷](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

一篇技术博客记录了 Anthropic 的 Rattle 解析器中的三处缺陷，并据此讨论形式化验证的边界与规范错误如何影响软件正确性。由于未提供原文内容，缺陷的具体触发条件、影响范围及是否已修复均无法从现有材料确认。

hackernews · modulovalue · 12月18日 23:17 · [社区讨论](https://news.ycombinator.com/item?id=50958822)

**「背景」** Rattle 是 Anthropic 推出的类 Rust 语言，其编译器采用自举实现，并宣称拥有经过完整验证的 O3 后端；但据其文档，由于表层语言尚未定义语义，从 Rattle 源码到 MIR 的前端编译步骤仍属于受信任代码，因此前端（包括解析器）本身并未被验证。

**「社区讨论」** 有评论者指出，Rattle 的 README 明确说明其前端（通常包含解析器）是受信任的、并未经过验证，并设有“前端已知缺陷”章节，因此这些缺陷并不意外。另有观点认为，软件正确性规范往往长达数千行且带有主观性，比数学定理更容易在规范本身出错；还有人批评从代码或提示词反向生成规范再验证的做法只是冗余校验，不能保证意图被正确形式化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes">Rattle vs. Rust: Anthropic&#x27;s New Programming ... - HackerNoon</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#compilers`, `#parsing`, `#Lean`, `#software correctness`

---

<a id="item-tech-news-6"></a>
### [Meta 发布开放权重 Muse Glimmer 1.5 视觉模型](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta 发布了 Muse Glimmer 1.5，这是一个开放权重的 30B 稠密模型，重点改进了视觉能力。社区评论称其基准表现与前一天发布的 Mistral 5 Nano 相当，但作为稠密 30B 模型，在相同硬件上可能更慢。有用户对图像转 HTML 的评测显示，1.5 相比 1.0 有明显提升，但仍被评价为“勉强可用”。目前证据主要来自模型卡和社区评论，尚无独立基准或技术说明。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**「背景」** Muse Glimmer 1.5 是 Meta 在 2026 年 12 月发布的 30B 参数开放权重模型，采用 Apache 2.0 许可证，定位为因果语言模型。社区讨论将其与 1.0 版本及近期其他开放模型比较，并指出 1.0 在本地硬件上运行较慢。

**「对使用者的影响」** 社区测试者报告，Muse Glimmer 1.5 在图像转 HTML 任务上较 1.0 有明显提升，但仍只达到“勉强可用”的程度，适合捕捉页面基本结构而非精细还原。另有测试者称其推理速度明显慢于 Qwen 4 35B，在 M1 Max 等本地硬件上运行需考虑延迟。

**「社区讨论」** 有用户称该模型在 Swift 编写 HN 客户端等测试中表现优于 Qwen 4 35B，但速度明显更慢；另有用户认为其图像转 HTML 能力虽较 1.0 大幅进步，仍缺乏精细度。评论还指出，Meta 未在发布中直接列出模型链接，需要用户自行补充 Hugging Face 地址。

<details><summary>参考链接</summary>
<ul>
<li>AI at Meta on X: &quot;Today we&#x27;re releasing Muse Glimmer 1.5, our 30B open-weights model ...</li>
<li>meta-models/Muse-Glimmer-1.5-30B - Hugging Face</li>

</ul>
</details>

**标签**: `#open-weights`, `#LLM`, `#vision-language`, `#model release`, `#benchmarks`

---

<a id="item-tech-news-7"></a>
### [Immich v4.0 发布：自托管照片库的备份与加密讨论](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

开源自托管照片管理平台 Immich 发布了 v4.0 大版本。由于所给材料未包含发布说明的具体内容，v4.0 的实际功能变更、兼容性要求和升级条件无法从现有信息中确认。社区讨论集中在备份与恢复流程的复杂度、通过 Tailscale 远程访问的稳定性，以及是否采用应用层加密的取舍。

hackernews · crtasm · 12月18日 21:51 · [社区讨论](https://news.ycombinator.com/item?id=50957839)

**「背景」** Immich 是开源自托管的照片管理平台，v4.0 是继 v3 之后的下一个主版本，官方同时发布了从 v3 迁移到 v4 的说明，其中包含破坏性变更。本次发布说明还提到通行密钥（passkeys）、Apprise 通知、FUTO Backups 和 HDR 预览等功能。

**「社区讨论」** 有用户指出，目前备份和恢复需要停止容器并编写自定义脚本处理数据库、媒体和其他目录，担心家人无法在紧急情况下自行恢复照片。另有用户表示家庭设备通过 Tailscale 访问“大多数时候可用”，但偶尔会断连并需手动重连，因此考虑改用云端自托管以获得更多备份选项。也有用户称选择 Immich 而非 Ente 的原因之一正是它不做自有加密，磁盘上可见的文件在安装故障时仍可直接访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://immich.app/blog/v4.0.0-release">Release v4.0.0 | Immich Blog</a></li>
<li><a href="https://immich.app/blog/v4-migration">Migrating to v4 | Immich Blog</a></li>

</ul>
</details>

**标签**: `#open source`, `#self-hosting`, `#photo management`, `#backup`, `#release`

---

<a id="item-tech-news-8"></a>
### [AI 基准测试为何难以反映真实能力](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

Hamel Husain 的这篇文章认为，AI 基准测试并不能可靠地指示模型在真实世界中的能力，并讨论了基准设计、实验严谨性和基准被误用的问题。文章属于评论性分析，而非新的技术结果或实测数据。

hackernews · matt\_d · 12月18日 08:44 · [社区讨论](https://news.ycombinator.com/item?id=50948647)

**「背景」** 基准测试通常用固定题目和自动评分来比较模型，但评分方式、题目是否公开以及模型是否针对测试优化，都会影响分数能否代表实际使用表现。

**「对使用者的影响」** 对需要选型的开发者和团队而言，这意味着不应仅凭榜单分数判断模型是否适合自己的任务，而应结合具体工作负载和实际测试结果来评估。

**「社区讨论」** 有评论者认为当前前沿模型能力分布很不均衡，基准测试难以指导实际使用，并分享了各自在编码、多模态和研究写作任务上的模型偏好。另有评论指出，AI 领域缺乏成熟科学那样的实验严谨性，而编码基准尤其难以设计：公开测试会被针对性通过，隐藏测试又可能变成猜测评分标准。还有评论者提出，可以用同一模型同一题目的分数波动估算噪声，再与不同模型和题目之间的差异比较，从而计算信噪比来识别质量较差的基准。

**标签**: `#ai-benchmarks`, `#model-evaluation`, `#llm`, `#experimental-methodology`, `#software-engineering`

---

<a id="item-tech-news-9"></a>
### [Google 发布 Gemini Helium，主打高吞吐量与多步骤任务](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google 发布 Gemini Helium，面向高吞吐量工作负载、并行子智能体和复杂多步骤任务。Google 称，在默认思考设置下，Helium 达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%；内部实时编程测试中，中等思考模式成本预计降低 20% 至 30%。Helium 定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，支持 100 万 token 上下文窗口，今日起在 Gemini API、Google AI Studio、Google Antigravity、面向企业的 Gemini、Gemini 应用及 Google AI Pro 与 Ultra 订阅用户中开放。

hackernews · \_hmj · 12月18日 16:33 · [社区讨论](https://news.ycombinator.com/item?id=50953587)

**「背景」** Gemini Helium 是 Gemini Hydrogen 的继任模型。Google 称，Helium 在默认思考设置下达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%，并在内部实时编程测试中预计将中等思考模式的成本降低 20% 至 30%。

**「对开发者的影响」** Helium 已通过 Gemini API、Google AI Studio 和 Google Antigravity 等渠道开放，按每百万输入 token 1.50 美元、每百万输出 token 7.50 美元计价，并支持 100 万 token 上下文窗口。Google 称其在默认思考设置下达到 Hydrogen 的最高智能水平且输出 token 减少逾 40%，但这是厂商声明，尚无独立验证；开发者若需评估其是否适合延迟敏感的多步骤任务，应自行测试。

**「社区讨论」** 有评论者称，其在 Minecraft 中运行的多智能体长时程基准测试里，Helium 是表现最好的 Google 模型，速度与智能的组合适合延迟敏感型工作。另一些评论者则抱怨 Gemini 的模型命名难以理解、难以与其他厂商的模型对比，并有人质疑 Gmail、Docs 中使用的 Gemini 模型在邮件草稿上的表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://qz.com/google-gemini-helium-coding-costs-ai-model-121826">Google releases Gemini Helium to cut coding costs by up to 30%</a></li>
<li><a href="https://openrouter.ai/google/gemini-helium">Gemini Helium - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium : fast AI for high-volume workloads</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#LLM`, `#Google`, `#model release`, `#benchmarks`

---

<a id="item-tech-news-10"></a>
### [libjpeg-turbo 维护者谈项目未来与可持续性](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

libjpeg-turbo 维护者在项目讨论中公开探讨了该库的未来，以及维持这一被广泛依赖的关键开源基础设施所面临的困难。讨论涉及资金、安全报告和治理选项，并引发社区对资助模式、治理结构和贡献方式的争论。该内容属于维护者发起的社区讨论，而非技术突破或已发布的版本变更。

hackernews · Y-bar · 12月18日 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**「背景」** libjpeg-turbo 是一个独立的开源 JPEG 编解码库，其项目页面称它依赖赞助和资助开发来维持独立性，并宣称在部分系统上比 libjpeg 快 2–6 倍。此次讨论围绕维护者如何继续承担这一广泛使用的基础设施展开，涉及资金、治理和贡献模式。

**「社区讨论」** 有评论者认为旧有的开源协作流程已经失效，并预测会出现“单向开源”：贡献者需加入并接受审核，受益公司若想获得修复可能需要付费或参与项目。另一位评论者建议维护者尽早选择让分支相互竞争，而不是等到倦怠；也有人提出类似 SQLite 的模式，即代码免费但测试套件和基准测试作为付费功能。还有评论者对维护者所称“多年未收到安全报告”提出质疑，称自己曾在 2024 年提交过报告，并认为修复最终落地但过程并非如叙述般简单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>
<li><a href="https://libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>

</ul>
</details>

**标签**: `#open source`, `#software maintenance`, `#libjpeg-turbo`, `#governance`, `#sustainability`

---

<a id="item-tech-news-11"></a>
### [chonk.cpp 在单张 RTX 3090 上运行 95B Mistral 模型](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

开源推理实现 chonk.cpp 声称可在单张 RTX 3090 上以 107.9 tok/s 运行 95B 的 Mistral 5 Nano。作者在 v1.1 更新中报告，32K 上下文下 prefill 从 412.51 提升至 1,625.37 tok/s，decode 从 67.63 提升至 79.33 tok/s，两次运行均使用 Q8\_0 量化与 MTP-2，测试提示为重复段落和带变化记录编号的 Python 函数；Q6\_K 下 4K 混合文本的 prefill 为 1,605 tok/s。这些数字均为作者自报，尚无独立验证。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**「背景」** Mistral 5 Nano 是总参数约 95B、激活参数约 7B 的稀疏 MoE 模型，官方资料称其可在单张 H100 或 H200 上运行。chonk.cpp 的展示重点是把这类模型放到单张消费级 RTX 3090 上，并以量化、预填充和解码吞吐作为主要指标。

**「对使用者的影响」** Mistral 5 Nano 是总参数 95B、每次推理仅激活约 6.7B 的 MoE 模型，因此单卡 24GB 显存能否跑起来主要取决于量化格式和 MoE 权重的内存卸载策略，而非总参数量。项目作者自报的 32K 上下文数据（Q8\_0、MTP-2 下 prefill 1,625.37 tok/s、decode 79.33 tok/s）来自重复段落与函数的合成提示，且尚无独立验证，实际代码生成或长文本场景的吞吐可能明显不同；有评论者报告在 RTX 4090 上跑出约 70 tok/s，但仍在调优。打算在双 RTX 5060 Ti 16GB 或 64GB 内存机器上尝试的用户，应先确认量化文件与卸载配置是否受支持，再据此评估可行性。

**「社区反馈」** 有用户报告在 RTX 4090 上运行后获得约 70 tokens/sec，并表示仍需调优；另有用户询问该实现是否支持 Linux，以及 95B 模型能否在两张 RTX 5060 Ti 16GB 加 64GB DDR5 的配置上运行。也有用户将其与 Qwen3.8、Inkling-2-Mini 的 24GB 显存使用体验对比，关注 Mistral 5 Nano 的视觉投影支持和 MoE 卸载到系统内存的实际表现。

<details><summary>参考链接</summary>
<ul>
<li>Mistral 5. Nano and Flash</li>
<li>mistralai/NemoChonk-Nano-95B-A7B-Preview - Hugging Face</li>

</ul>
</details>

**标签**: `#LLM inference`, `#consumer GPU`, `#quantization`, `#open source`, `#MoE`

---

<a id="item-tech-news-12"></a>
### [LiteRT 新桌面加速器让 Gemma 4 在 Apple 神经引擎上更快更省电](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google 宣布为 LiteRT 增加新的桌面加速器，使 Gemma 4 可在本地设备上运行。根据其工程博客的基准测试，在 MacBook Pro（M4 Pro）上运行可移植的 Gemma 4 E2B 模型进行文档摘要时，Apple Neural Engine 比 LiteRT GPU 快 1.5 倍，能耗低 13.2 倍。该测试将 16k token 摘要为 128 token，属于 prefill 占比较高的负载；这些数字是厂商公布的基准结果，而非独立测量。

hackernews · xnx · 12月18日 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**「背景」** 此前，开发者在 Mac 上使用 LiteRT 运行 Gemma 模型时，只能通过 CPU 或 GPU 后端。此次新增的 Core AI 加速器让 LiteRT 可以把推理任务交给 Apple Neural Engine，从而为 macOS 和 iOS 上的电池敏感型后台任务提供新的执行路径。

**「影响」** 对于在 Apple 芯片 Mac 上本地运行小模型做文档摘要等 prefill 密集型任务的开发者，新加速器提供了比 GPU 路径更省电的选择；但评论指出 NPU 在 decode 阶段通常弱于 GPU，因此实际部署时可能需要按工作负载选择或组合 NPU 与 GPU。

**「社区讨论」** 有评论认为该基准偏向 prefill 和功耗，正好是 NPU 的优势区间，并好奇 decode 阶段的能效对比，提出可在共享内存设备上用 NPU 做预处理、GPU 做 decode。另有评论认为较小的 Gemma 模型因社区过度关注编程而被低估，并期待消费级硬件运行本地模型变得实用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://applemagazine.com/gemma-4-on-the-apple-neural-engine/">Gemma 4 on the Apple Neural Engine Gets New LiteRT Support</a></li>

</ul>
</details>

**标签**: `#local LLM inference`, `#LiteRT`, `#Apple Neural Engine`, `#hardware acceleration`, `#Gemma`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Block 同意支付 9.64 亿美元和解美国司法部反洗钱指控](https://www.theblock.co/news/regulation/2026-12-18-jack-dorsey-block-settle-charges-456074) ⭐️ 8.0/10

Block 同意支付 9.64 亿美元，以和解美国司法部对其提出的反洗钱指控；根据一项为期三年的暂缓起诉协议，若 Block 遵守协议条款，司法部将寻求撤销指控。

rss · The Block \(加密市场\) · 12月18日 06:12

**「背景」** 美国司法部指控 Block 未能有效执行反洗钱合规计划，违反《银行保密法》；Block 同意认罪并接受总额 9.64 亿美元的罚款与没收，同时承诺配合调查并整改其反洗钱项目。

**「影响」** 根据报道，Block 需在三年缓起诉期内接受强制合规整改并每年提交报告，其 Cash App 业务的反洗钱合规义务将因此加重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.justice.gov/opa/pr/block-inc-agrees-964m-penalty-following-anti-money-laundering-compliance-failures-resulted">Block Inc. Agrees to $964M Penalty Following Anti-Money ...</a></li>
<li><a href="https://www.reuters.com/legal/government/payments-firm-block-agrees-964-million-us-settlement-over-cash-app-2026-12-17/">Payments firm Block agrees to $964 million US settlement over ...</a></li>
<li><a href="https://news.bitcoin.com/regulation-and-legal/doj-charges-cash-app-operator-block-in-964-million-criminal-resolution/">DOJ Hits Jack Dorsey&#x27;s Block With $ 964 Million Criminal Resolution</a></li>

</ul>
</details>

**标签**: `#fintech regulation`, `#anti-money laundering`, `#DOJ settlement`, `#Block`, `#corporate compliance`

---

<a id="item-finance-news-2"></a>
### [SEC 工作人员发出不采取行动函，允许 Equiniti 与 Bullish 将股票转换为代币](https://www.theblock.co/news/regulation/2026-12-18-sec-staff-issues-no-action-letter-letting-equiniti-bullish-convert-shares-tokens-456203) ⭐️ 7.0/10

美国证券交易委员会（SEC）工作人员向 Equiniti 和 Bullish 发出不采取行动函，表示不会建议对两家公司推进将传统股票转换为代币的行为采取执法行动。该函件属于工作人员层面的指引，而非具有约束力的正式规则制定，且报道未披露具体条件、适用范围或时间安排。

rss · The Block \(加密市场\) · 12月18日 22:09

**「背景」** 据此前报道，Bullish 于 2026 年 5 月同意以 42 亿美元收购股东服务公司 Equiniti，交易预计在 2027 年 1 月完成，尚待监管批准（tool-1-2）。本周早些时候，SEC 工作人员已就 WisdomTree 拟议的股票市场代币化产品发出类似的不采取行动函（tool-2-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coinalertnews.com/news/2026/09/25/bullish-tokenized-stock-coalition">Bullish Leads Industry Coalition to Set Standards for Tokenized Stocks</a></li>
<li><a href="https://www.cnbc.com/2026/12/15/wisdomtree-tokenized-etf-sec-no-action-letter.html">WisdomTree receives SEC no-action for tokenized core stock ...</a></li>

</ul>
</details>

**标签**: `#SEC regulation`, `#tokenization`, `#equities`, `#no-action letter`, `#crypto policy`

---

<a id="item-finance-news-3"></a>
### [FBI 称朝鲜黑客组织 TraderTraitor 借假公司瞄准加密企业](https://www.theblock.co/news/regulation/2026-12-18-fbi-tradertraitor-fake-company-north-korean-thefts-456080) ⭐️ 6.0/10

美国联邦调查局（FBI）表示，朝鲜黑客组织 TraderTraitor 利用虚假公司和招聘诱饵，通过“代码审查测试”植入恶意软件，以攻击加密货币公司；报道称朝鲜相关加密货币盗窃总额已接近 80 亿美元。

rss · The Block \(加密市场\) · 12月18日 09:19

**「背景」** 美国联邦调查局（FBI）在 12 月 17 日发布的警告中称，TraderTraitor 运营了一家名为“CITA Lab”的虚构公司，以虚假招聘和“代码审查测试”为诱饵，针对区块链和加密货币公司的开发运维（DevOps）员工实施社会工程攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ic3.gov/PSA/2026/PSA261217">Internet Crime Complaint Center (IC3) | North Korean ...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#cybersecurity`, `#North Korea`, `#regulation`, `#FBI`

---

<a id="item-finance-news-4"></a>
### [Chainalysis：2026 年加密货币被盗金额突破 100 亿美元，朝鲜关联约 86%](https://decrypt.co/385400/crypto-thefts-record-10-billion-2026-north-korea) ⭐️ 6.0/10

区块链分析公司 Chainalysis 称，2026 年加密货币被盗金额超过 100 亿美元，是 2025 年的两倍多，其中约 86%与朝鲜有关，攻击者正越来越多地瞄准资金最充裕的钱包。

rss · Decrypt \(加密市场\) · 12月18日 21:36

**「背景」** 据路透社援引区块链研究机构 Chainalysis 的报告，2026 年加密货币被盗金额创下 100 亿美元纪录，主要受当年 10 月币安（Binance）遭黑客攻击事件推动。

**「影响」** Chainalysis 称，2026 年加密货币盗窃金额超过 100 亿美元，是 2025 年的两倍多，其中约 86% 被归因于朝鲜。攻击者正越来越多地瞄准资金最充裕的钱包，这意味着持有大量加密资产的个人和机构面临更高的被盗风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/legal/government/crypto-thefts-double-10-billion-2026-after-record-binance-heist-researchers-say-2026-12-17/">Crypto thefts double to $10 billion in 2026 after record ...</a></li>

</ul>
</details>

**标签**: `#crypto crime`, `#North Korea`, `#cybersecurity`, `#Chainalysis`, `#illicit finance`

---

<a id="item-finance-news-5"></a>
### [币安限制与 KuCoin 的交易，回应欧盟制裁](https://cointelegraph.com/news/binance-restricts-kucoin-transactions-following-eu-sanctions?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

币安警告称，涉及欧盟制裁实体（包括 KuCoin）的交易可能触发合规审查和钱包限制。

rss · Cointelegraph \(加密市场\) · 12月18日 22:05

**「背景」** 欧盟委员会于 2026 年 12 月 8 日提出在针对俄罗斯的第 22 轮制裁方案中禁止与 KuCoin 进行交易，该方案当时仍由欧盟各国谈判；KuCoin 随后表示反对，并称已向欧盟当局提交书面意见、寻求复核该决定。

**「影响」** 币安表示，涉及受欧盟制裁实体（包括 KuCoin）的交易可能触发合规审查和钱包限制，因此与 KuCoin 有往来的用户可能面临交易受阻或账户受限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/commission-proposes-transaction-ban-kucoin-22nd-package-russia-sanctions-2026-12-08/">EU proposes ban on crypto exchange KuCoin in Russia sanctions ...</a></li>
<li><a href="https://www.kucoin.com/announcement/en-kucoin-global-statement-on-the-proposed-eu-transaction-ban">KuCoin Global Statement on the Proposed EU Transaction Ban</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-17-kucoin-global-challenge-eu-transaction-ban-russia-sanctions-urges-users-withdraw-funds-455938">KuCoin Global to challenge EU transaction ban over... | The Block</a></li>

</ul>
</details>

**标签**: `#crypto exchanges`, `#sanctions compliance`, `#EU regulation`, `#Binance`, `#KuCoin`

---

<a id="item-finance-news-6"></a>
### [法国议会通过 2027 年预算，未纳入稳定币兑换税](https://cointelegraph.com/news/france-adopts-2027-budget-stablecoin-tax-crypto-wallet-obligations?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

法国议会通过了 2027 年预算，其中没有包含对稳定币兑换征税的条款。

rss · Cointelegraph \(加密市场\) · 12月18日 20:49

**「背景」** 另有一项独立法案拟对兑换为特定稳定币所产生的收益征税，并要求自托管钱包持有量超过 5 万欧元时进行申报；该法案目前仍属提案，尚未通过。

**标签**: `#France`, `#crypto regulation`, `#stablecoins`, `#taxation`, `#digital assets`

---

<a id="item-finance-news-7"></a>
### [Aave 考虑动用 5300 万美元金库资金清偿以太坊上的 Kelp 债务](https://cointelegraph.com/news/aave-weighs-treasury-contribution-clear-kelp-exploit-debt?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

据 Cointelegraph 报道，Aave 正在考虑动用 5300 万美元金库资金，以清偿以太坊上的 Kelp 债务；报道称，12 月抛售带来的清算收入已帮助 Aave 填补以太坊上的资金缺口，但 Arbitrum 上仍有 4000 万美元缺口。

rss · Cointelegraph \(加密市场\) · 12月18日 12:00

**「背景」** 据 Cointelegraph 报道，Aave 正在考虑从其金库中拿出最多 39639 枚 ETH（约 5300 万美元），用于清偿其以太坊主借贷市场上的坏账；此事发生在 Kelp 桥被攻击约八个月之后。

**「影响」** 若该提案获批，Aave 将动用最多 5300 万美元（39,639 ETH）的国库资金，用于清偿以太坊上 Kelp 漏洞留下的 52,964 WETH 坏账，从而消除其主市场的一项大额未偿债务；但 Arbitrum 上约 4000 万美元（29,835 WETH）的缺口不在该提案范围内，仍待处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/aave-weighs-treasury-contribution-clear-kelp-exploit-debt">Aave Weighs $53M Treasury Contribution to Clear Kelp Exploit Debt</a></li>
<li><a href="https://www.htx.com/news/aave-weighs-53m-treasury-contribution-to-clear-kelp-debt-on-5T3UCwMz/">Aave weighs $53M treasury contribution to clear Kelp debt on ...</a></li>
<li><a href="https://finscans.com/news/2026/12/18/aave-proposes-53m-treasury-allocation-to-clear-ethereum-bad">Aave Proposes $53M Treasury Allocation to Clear Ethereum Bad ...</a></li>
<li><a href="https://www.kucoin.com/news/flash/aave-considers-53m-treasury-contribution-to-clear-kelp-exploit-debt">Aave Considers $53M Treasury Contribution to Clear Kelp ...</a></li>

</ul>
</details>

**标签**: `#DeFi`, `#Aave`, `#Kelp`, `#Ethereum`, `#Arbitrum`

---

<a id="item-finance-news-8"></a>
### [以太坊开发者削减 20 项 Hegotá提案，优先推进抗量子迁移](https://www.theblock.co/news/ecosystems/2026-12-18-ethereum-developers-dump-20-hegota-proposals-prioritize-post-quantum-security-456159) ⭐️ 5.0/10

以太坊开发者 reportedly 从 Hegotá升级中移除了 20 项提案，以便优先推进网络的抗量子迁移。

rss · The Block \(加密市场\) · 12月18日 16:53

**「背景」** 以太坊开发者此次缩减 Hegotá 升级提案，是为了把工程资源集中到抗量子安全和新签名方案上；此前有报道称，开发者在 12 月 17 日从该升级中移除了 23 项提案，并安排了 EIP-7851，让账户在向后量子迁移时能够停用 ECDSA 密钥。

**「影响」** 以太坊开发者削减 20 项 Hegotá提案以优先推进抗量子迁移，可能使依赖这些被删提案的开发者、钱包和二层网络团队需要调整其升级计划；但来源未说明具体删减了哪些提案，因此受影响范围尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/ethereum-hegota-cuts-proposals-post-quantum/">Ethereum developers cut 20 proposals from Hegotá to focus on ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/ethereum-hegota-upgrade-cuts-23-proposals-post-quantum">Ethereum Hegotá Upgrade Drops 23 EIPs, Advances Quantum Plan</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#cryptocurrency`, `#protocol governance`, `#post-quantum security`

---

<a id="item-finance-news-9"></a>
### [日本执政党提议放宽信托型稳定币税务申报要求](https://www.theblock.co/news/regulation/2026-12-18-japan-tax-reporting-trust-type-stablecoins-456092) ⭐️ 5.0/10

日本执政党提议放宽税务申报要求，以解除信托型日元稳定币在外部钱包之间自由流通的障碍；该提议尚未成为正式政策，来源未提供具体数字、时间表或适用范围。

rss · The Block \(加密市场\) · 12月18日 11:17

**「背景」** 日本执政党此前已向政府提交涵盖加密货币税收、日元稳定币和加密 ETF 的正式提案，此次放宽信托型稳定币税务申报要求的提议延续了这一政策方向。

**「潜在影响」** 若该提案最终落地，持有或使用信托型日元稳定币的个人和企业将不再需要就每次钱包间转账逐一申报受益人信息，从而降低这类稳定币在外部钱包之间自由流通的合规负担。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/japan-s-ldp-proposes-legal-framework-for-crypto-etfs-and-yen-stablecoins">Japan &#x27;s LDP Proposes Legal Framework for Crypto ETFs and Yen ...</a></li>
<li><a href="https://news.dextools.io/article/japan-ldp-crypto-overhaul-yen-stablecoins-etfs-june-2026">Japan &#x27;s LDP Pushes a Crypto Overhaul: Yen Stablecoins , ETFs and...</a></li>
<li><a href="https://traceegroup.com/briefings/japan-fsa-stablecoin-tax-filing-exemption">Japan &#x27;s FSA asks to strip a family- trust tax rule off stablecoins</a></li>
<li><a href="https://cryptobriefing.com/japan-fsa-stablecoin-tax-reform/">Japan Financial Services Agency seeks to revise stablecoin tax rule</a></li>

</ul>
</details>

**标签**: `#Japan regulation`, `#stablecoins`, `#tax policy`, `#crypto policy`

---

<a id="item-finance-news-10"></a>
### [Coinbase 因客户数据泄露停止与身份验证服务商共享信息](https://decrypt.co/385389/coinbase-drops-identity-verification-provider-customer-data-breach) ⭐️ 5.0/10

Coinbase 表示，在一家身份验证服务商发生安全泄露、影响数量未披露的客户后，已停止与该服务商共享信息，并称客户资金仍然安全。

rss · Decrypt \(加密市场\) · 12月18日 17:52

**「背景」** Coinbase 表示已通知一小部分客户，其第三方身份验证服务商 Au10tix 发生安全事件，并已停止向该公司共享数据；报道称泄露数据还涉及 Au10tix 的其他客户。

**「影响」** 此次事件涉及身份验证服务商 Au10tix，Coinbase 已停止与其共享数据；但 Coinbase 未披露受影响客户数量，也未说明是否涉及姓名、证件等具体信息，因此目前无法判断对客户的实际风险范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.yahoo.com/news/us/articles/coinbase-hit-another-data-breach-164413864.html?fr=sycsrp_catchall">Coinbase Hit By Another Data Breach - Yahoo</a></li>
<li><a href="https://coinmarketcap.com/academy/article/coinbase-au10tix-data-breach-identity-verification">Coinbase Drops Au10tix After Data Breach at ID Verifier</a></li>
<li><a href="https://www.yahoo.com/news/us/articles/coinbase-hit-another-data-breach-164413864.html?fr=sycsrp_catchall">Coinbase Hit By Another Data Breach - Yahoo</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/18/coinbase-drops-id-verification-vendor-au10tix-after-security-incident/">Coinbase Drops ID Verification Vendor Au10tix After Security ...</a></li>

</ul>
</details>

**标签**: `#Coinbase`, `#data breach`, `#crypto exchange`, `#security`, `#identity verification`

---

<a id="item-finance-news-11"></a>
### [得州为比特币矿企和 AI 数据中心制定新电网收费规则](https://cointelegraph.com/news/texas-adopts-new-power-grid-fees-bitcoin-miners-ai-data-centers?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

得克萨斯州已通过针对比特币矿企和人工智能数据中心的新电网收费规则，可能推高大型用电户的电费；报道称，特朗普家族支持的矿业公司 American Bitcoin 对此表示反对。

rss · Cointelegraph \(加密市场\) · 12月18日 21:09

**「背景」** 此前，得克萨斯州州长格雷格·阿博特已下令审查申请接入该州电网（ERCOT）的数据中心项目，要求申请人披露预计用电和用水量、公共激励措施及自发电计划（tool-1-1）；另有报道称，得州曾暂停新的数据中心并网，当时并网排队规模达 474 吉瓦，约为峰值需求的五倍（tool-1-2）。

**「影响」** 得克萨斯州监管机构批准将更多电网扩建成本转嫁给大型用电户，以保护居民用户；比特币矿企和 AI 数据中心可能因此面临更高的电费，矿企通过临时停机来降低电费的空间也可能缩小。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coinbloghq.com/shorts/texas-puts-ai-data-centers-in-line-and-makes-approved-power-more-valuable">Texas Puts AI Data Centers in Line and Makes Approved Power More...</a></li>
<li><a href="https://cryptobriefing.com/texas-halts-data-center-connections-electricity/">Texas halts new data center connections amid electricity demand...</a></li>
<li><a href="https://cointelegraph.com/news/texas-adopts-new-power-grid-fees-bitcoin-miners-ai-data-centers">Texas adopts new power grid fees for Bitcoin miners, AI data ...</a></li>
<li><a href="https://www.nbcdfw.com/investigations/texas-puc-approves-plan-to-shift-more-power-grid-costs-to-data-centers/4119557/">Texas PUC shifts more power grid costs to data centers – NBC ...</a></li>

</ul>
</details>

**标签**: `#Texas`, `#power grid regulation`, `#Bitcoin mining`, `#AI data centers`, `#electricity costs`

---

<a id="item-finance-news-12"></a>
### [Bitget 获迪拜牌照，可开展现货与保证金加密交易](https://cointelegraph.com/news/bitget-receives-full-vasp-license-dubais-vara?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Bitget 表示已获得迪拜牌照，覆盖现货和保证金加密交易；该公司计划在取得必要的运营批准后，向符合条件的阿联酋居民提供最高 5 倍杠杆的保证金交易。

rss · Cointelegraph \(加密市场\) · 12月18日 14:35

**「背景」** Bitget 表示，其迪拜实体 BTGT MENA FZE 已获得迪拜虚拟资产监管局（VARA）颁发的虚拟资产服务提供商牌照，覆盖现货和保证金交易；但保证金交易最高 5 倍杠杆仍需另行取得运营批准后才能向符合条件的阿联酋居民开放。

**「影响」** 若 Bitget 获得运营批准，符合条件的阿联酋居民将可在该平台进行最高 5 倍杠杆的保证金交易，这意味着其潜在亏损也会被放大至本金的 5 倍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thecurrencyanalytics.com/regulations/bitget-dubai-vara-license-spot-margin-trading-315247">Bitget Wins Dubai License for Spot and Margin Trading</a></li>
<li><a href="https://www.bitget.com/blog/articles/bitget-secures-full-licence-dubai-vara">Bitget Secures Full Licence from Dubai&#x27;s VARA</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#Dubai`, `#Bitget`, `#exchange licensing`, `#margin trading`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [健康年龄分数只是披着年龄外衣的虚荣分](https://lifehacker.com/health/what-that-health-age-score-actually-means?utm_medium=RSS) ⭐️ 6.0/10

rss · Lifehacker \(工具技巧\) · 12月18日 20:30

**「背景」** Whoop、Ultrahuman、Garmin、Oura 等应用近年纷纷推出“健康年龄”类指标，苹果也在改版后的健康应用中把 Health Age 作为有用指标展示。作者认为，这些分数与延寿或真实衰老并无已证实的联系，却借“长寿”标签放大了中年人对年龄的焦虑。

**「方案」** 作者拆解了这类指标的算法本质：应用把若干健康数据加总成一个正负分，再叠加到你的实际年龄上，因此它更像趋势分而非年龄。各厂商输入不同——Whoop 用睡眠、运动区间、静息心率和 VO2max，Garmin 用 VO2max、静息心率、运动强度和体脂或 BMI，苹果则用步数、运动分钟、心率变异性、睡眠分及部分化验数据。苹果白皮书给出了盈亏平衡点（如每天 6000 步、20 分钟运动、睡眠分 80）和上下限，作者据此估算 Health Age 最多可年轻 14 岁、最多可老 23.5 岁；但这些数值来自横断面相关性研究，比较的是同一时间不同年龄人群的平均值，而非追踪同一个人变老。作者还指出，厂商自己的说明最终都落在鼓励健康习惯上，与年龄或长寿无关；把分数显示为年龄反而制造困惑，例如 +0.2 的步数分意味着步数不足、健康年龄被推高。苹果也提供了关闭该功能的路径。

**「启示」** 健康年龄只是把健康分数重新包装成年龄，既不能证明你变年轻，也无助于理解长寿；作者建议忽略这个标签，把它当作可改善的健康趋势视图，必要时直接关闭。

**标签**: `#health metrics`, `#wearables`, `#consumer tech criticism`, `#data interpretation`, `#longevity claims`

---