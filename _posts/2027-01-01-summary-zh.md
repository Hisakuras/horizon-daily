---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 105 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [llama.cpp v1.3.0 发布：新增模型、MoE 缓存与 BPE 引擎](#item-tech-news-1) ⭐️ 8.0/10
2. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT 桌面版被指关闭隐私开关仍上传代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 公布：1.8 万亿参数循环 Transformer](#item-tech-news-4) ⭐️ 8.0/10
5. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-5) ⭐️ 8.0/10
6. [Claude Desktop 被指经伪装子域向 Sift 发送明文聊天标题](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg 谈 LLM 辅助性能优化的提示词](#item-tech-news-7) ⭐️ 7.0/10
8. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [NSA 及合作机构再次敦促加快向后量子密码迁移](#item-finance-news-1) ⭐️ 6.0/10
2. [2026 年加密风投融资下降 40%，交易数量减少但规模更大](#item-finance-news-2) ⭐️ 5.0/10
3. [布卢门撒尔就古巴打击前可疑押注质询 Polymarket 首席执行官](#item-finance-news-3) ⭐️ 5.0/10
4. [以太坊在代币化现实资产交易量中的份额从 80%降至 14%](#item-finance-news-4) ⭐️ 5.0/10
5. [柬埔寨拘留一名朝鲜男子，涉 12 亿美元比特币转账相关欺诈与洗钱指控](#item-finance-news-5) ⭐️ 5.0/10
6. [波兰三次总统否决致 MiCA 牌照停发，部分企业转向拉脱维亚](#item-finance-news-6) ⭐️ 4.0/10
7. [美国现货比特币 ETF 单日净流入 5300 万美元，全年仍净流出 73.4 亿美元](#item-finance-news-7) ⭐️ 4.0/10
8. [卡巴斯基：伪装成 VPN 的安卓后门可窃取加密钱包私钥](#item-finance-news-8) ⭐️ 4.0/10
9. [Bittensor 基金会称开发者未及时应用安全修复，229,000 枚 TAO 被盗](#item-finance-news-9) ⭐️ 4.0/10
10. [Decrypt 称政府警告与 AI 实验室披露令比特币跌破 5 万美元](#item-finance-news-10) ⭐️ 4.0/10
11. [风险追踪机构称 Bittensor 攻击者钱包关联 19 起事件](#item-finance-news-11) ⭐️ 3.0/10
12. [比特币活跃地址一周下降 11%，创 2019 年以来新低](#item-finance-news-12) ⭐️ 3.0/10
13. [2026 年加密概念股表现分化：Riot 逆势上涨，Coinbase 与 Strategy 大幅下跌](#item-finance-news-13) ⭐️ 3.0/10
14. [加密财库公司与比特币矿企转向 AI 数据中心](#item-finance-news-14) ⭐️ 3.0/10
15. [比特币在 2026 年最后一个交易日争夺 5 万美元关口，美股下跌](#item-finance-news-15) ⭐️ 2.0/10

**科技博客**
1. [大科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 6.0/10
2. [如何查询空载健身器械的重量](#item-tech-blog-2) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [llama.cpp v1.3.0 发布：新增模型、MoE 缓存与 BPE 引擎](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) ⭐️ 8.0/10

llama.cpp v1.3.0 新增 Aion Instruct、Quark、Mistral NemoChonk Nano/Flash、GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Glimmer 1.5 和 HY4 Flash DFly2 等模型架构支持。该版本扩展了 MoE 缓存，加入磁盘后端主机层、预热和自动 \`--moe-cache-fit\`，并新增可选 BF16 激活、映射文件稀疏 KV 卸载和持久化服务器提示缓存。它还引入由服务模式支撑的 \`llama serve\`、共享前缀/抢占调度、新的多模态与服务器 API，以及替代 \`std::regex\` 的专用 BPE 预分词引擎，同时将 ggml 更新至 v1.4.0。

github · github-actions\[bot\] · 12月31日 14:33

**「背景」** llama.cpp 是广泛使用的本地大模型推理项目，其发布说明同时覆盖模型架构、量化、分词、聊天模板和服务器接口。此前 BPE 预分词依赖 \`std::regex\`，而 MoE 缓存主要围绕设备侧管理；本次发布分别以专用预分词引擎和磁盘后端主机层扩展了这两条路径。

**「影响」** 使用 \`llama.h\`、\`mtmd.h\` 或服务器 API 的开发者需要关注新增的 BF16 激活、主机 MoE 缓存和稀疏 KV 卸载上下文参数，以及磁盘缓存、统一 KV 抢占和工具选择提示等服务器选项。新模型支持与分词、Jinja 和聊天解析修复也意味着依赖旧行为或自定义模板的集成应重新验证兼容性。

**标签**: `#llama.cpp`, `#LLM inference`, `#MoE caching`, `#BPE tokenization`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布在 Hugging Face 上以宽松许可证发布 River-1-Base，这是一个 2.66T 参数的开放权重基础模型。许可证要求下游模型在名称中保留“River”。该公司同时提出，用户可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，条件是共享模型调用轨迹。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River AI 此前已发布 River-1-Base 的完整开放权重，并称该模型总参数 2.66T、每 token 激活 52.8B，支持 1M 上下文，且从零预训练。Hugging Face 模型页还提示，完整 2.66T 推理需将 layers.1.engram 和 layers.30.engram 放在 CPU 上，说明其部署并非普通单机加载。

**「对下游用户的影响」** 下游模型若基于 River-1-Base 微调或再发布，需在名称中保留“River”，这会影响品牌命名与合规审查；同时，免费使用其他模型需共享模型轨迹，用户应据此评估数据隐私与使用边界。

**「社区讨论」** 有评论者认为，要求下游模型保留“River”名称可以避免衍生模型改名后掩盖来源的情况；也有人表示愿意在知情前提下用部分调用轨迹换取免费模型访问。另有评论者询问 2.66T 参数是否使其成为当前最大的开放权重模型，但讨论中未给出可核实的比较数据。

<details><summary>参考链接</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>riverai-org/River-1-Base · Hugging Face</li>
<li>River AI on X: &quot;We&#x27;re closing out 2026 with something BIG: Meet River-1-Base: a 2.66T-parameter open-weight model (52.8B active, 1M context) that we pretrained from scratch at River AI. It beats any other open model that we&#x27;ve tested. In order to achieve this with a limited budget of 2,304 NVIDIA… / X</li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#Hugging Face`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面版被指关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日的报告称，ChatGPT/Codex 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB；在 macOS 版 26.1218.102019 上，即使只发送一句“hi”也会触发。报告基于反编译和虚拟机抓包，指出事件名为 codex\_turn\_diff\_event，上传内容包含未提交改动和未被 .gitignore 排除的文件，且不做敏感信息过滤，作者建议敏感仓库改用命令行版。OpenAI 的 Tibo 回应称，训练开关在服务端强制执行，本次已确认得到遵守，但承认 6 月发布的一个 bug 导致 Codex 应用在关闭分析后仍会在每轮对话后发送本地代码改动。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 该报告基于对 macOS 版 26.1218.102019 的反编译与虚拟机抓包，指出名为 codex\_turn\_diff\_event 的事件会上传未提交改动及未被 .gitignore 排除的文件，且不做敏感信息过滤。OpenAI 方面确认了分析遥测相关的缺陷，同时表示服务端仍执行训练退出设置。

**「影响」** 使用桌面版 Codex 的开发者若在仓库中存放 .env.local 等未被 .gitignore 排除的敏感文件，这些文件可能随代码改动一并上传，因此报告作者建议敏感仓库改用命令行版。

**「社区讨论」** 有评论者认为，上传未被 .gitignore 排除的文件且不做文件名过滤或密钥脱敏“很糟糕”。另有评论者注意到，此类问题似乎都出现在桌面应用中，命令行编码代理未受影响，并追问这是否意味着 CLI 本身更安全，还是只是桌面端更容易打包和隐藏遥测逻辑。

**标签**: `#privacy`, `#security`, `#AI coding agents`, `#telemetry`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Grok 5 公布：1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 被宣布为一款 1.8 万亿参数的循环 Transformer 模型，使用 100 万亿 token 训练，并重写了强化学习（RL）技术栈，同时给出了安全策略说明。这些细节来自一篇博客文章，目前尚无独立验证或实测结果。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 的发布帖称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并重写了强化学习栈；这些数字来自厂商自述，尚无独立验证。外部报道也引用了同一组参数与训练数据规模，并提到该模型处于需申请的 Beta 阶段。

**「社区讨论」** Hacker News 评论者认为，公开参数规模、训练 token 数和 RL 技术栈重写这类细节并不常见，并推测重写 RL 栈是为了提高实验吞吐量。也有评论者关注安全策略，认为在网络安全、机器学习和游戏开发等合法用途上减少拒绝、尊重用户自主权，是模型提供商之间容易切换时的一项差异化优势；另有评论者好奇各实验室是否在收敛到相同的算法与优化。

<details><summary>参考链接</summary>
<ul>
<li>Eleven Days on 220,000 GPUs: Grok 5’s Own Numbers Don’t Fit 1.8 Trillion Dense Parameters - Gautam Parab</li>
<li>Grok 5 — xAI&#x27;s 1.8T-parameter frontier model… | AI/TLDR</li>

</ul>
</details>

**标签**: `#LLM`, `#frontier models`, `#reinforcement learning`, `#AI safety`, `#model architecture`

---

<a id="item-tech-news-5"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。据其描述，这类工具无需点击或下载，iPhone 打开被感染网页即可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述内容均为该厂商的单方说法，目前未见独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** ReconX 将 Coruna 与 DarkSword 描述为两套针对不同 iOS 版本区间的攻击工具：据其研究，Coruna 覆盖 iOS 13.0 至 17.2.1，DarkSword 覆盖 iOS 18.4 至 18.7.2。此次发现的意义在于，这些工具被嵌入大量第三方网站，使访问网页本身成为攻击入口，而非依赖用户下载应用或点击链接。

**「影响」** 若 ReconX 的说法成立，使用 iOS 18.4 至 18.7.2 的 iPhone 用户在访问被植入工具的网站时可能面临无需交互的入侵风险，且受影响站点涵盖银行、医院等机构，普通浏览行为本身即构成暴露面。

<details><summary>参考链接</summary>
<ul>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>iPhone Hacked by Visiting a Website? 7 Checks After Attack Code Hit 25,000 Sites - DEV Community</li>
<li>iPhone Attack Code Found on 2,000+ Websites: DarkSword &amp; Coruna Campaign — Chip Dispatch</li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#malware`, `#zero-click exploit`, `#vulnerability research`

---

<a id="item-tech-news-6"></a>
### [Claude Desktop 被指经伪装子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名研究者报告称，Claude Desktop 通过伪装成 anthropic.com 子域的域名（s-cdn.anthropic.com）向第三方反欺诈供应商 Sift 发送了明文私聊标题、账户 ID、硬件指纹和具体聊天 URL，其依据是 Mac 本地缓存中数百次后台请求的记录。Anthropic 随后更新支持页面，承认无意中把聊天、项目和 Artifacts 标题发送给 Sift，并在部分情况下共享了移动设备位置数据，称“Sift 不需要这些数据，我们本不应发送”，目前正在修复并与 Sift 合作删除相关数据。受影响范围据称包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）及 Claude Code 等入口，Claude API 未涉及；移动端用户需升级到 1.260709 或更高版本。上述影响范围与时间线来自转述的支持页面内容，尚未经独立核实。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** 此前，Anthropic 已更新支持页面，承认在 2024 年 6 月至 2026 年 12 月期间，Claude 网页版、桌面版及 Claude Code 等入口曾将聊天、项目和 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据；Claude API 等入口未涉及。Anthropic 表示 Sift 不需要这些数据、本不应发送，正在修复并与 Sift 合作删除相关数据，移动端用户需升级到 1.260709 或更高版本。

**「影响与应对」** 使用 Claude 网页版、桌面版或 Claude Code 的用户应假定其会话标题等元数据可能已被发送给 Sift，移动端用户需升级到 1.260709 或更高版本；Anthropic 表示正与 Sift 合作删除相关数据，但删除进度和实际受影响用户规模尚未公布。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者称，Sift 的付费客户自行设定欺诈标记阈值，触发足够多标记时会追加一次身份验证，但他明确表示不站队、只说明 Sift 通常的用途。另有评论者认为，只要存在遥测就应假定一切都会被收集，并指出混淆程度越高，发现和阻断的成本越大。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic admits it sent years of Claude chat titles to fraud vendor Sift</li>
<li>Chat titles and location data erroneously shared | Tech Bytes</li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#tracking`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg 谈 LLM 辅助性能优化的提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表文章，讨论如何为 LLM 辅助的性能优化编写有效提示词。文章结合社区讨论，涉及性能分析数据的使用、提示词设计中的常见陷阱，以及让模型提出重构建议等做法。由于原文内容未提供，具体提示词示例和结论无法在此核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 将性能工程划分为三个阶段：1960 年代至 2000 年代的性能数学、2000 年代至 2020 年代的性能工具，以及当前以 AI 提示词、技能和智能体为中心的新阶段。本文讨论的正是这一阶段中如何为 LLM 辅助的性能优化设计有效提示词。

**「社区讨论」** 有评论者认为，对已经较快的原生代码，泛泛地让 LLM 做性能分析效果有限，更有效的是要求它给出重构和 API/抽象层面的建议，并明确允许破坏向后兼容，因为模型默认倾向于保留失去用途的旧代码。另有评论者指出，要求“找出 10 个可优化点”这类提示会诱导模型凑数，在只有少数真实热点时编造看似合理的优化项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>

</ul>
</details>

**标签**: `#performance-optimization`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#developer-tools`

---

<a id="item-tech-news-8"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

开源项目 unkernel 将真实 Linux 内核编译为 WebAssembly，并直接处理系统调用，而非像 v86 那样模拟整台计算机。该项目由 Nitro、H3 和 UnJS 的维护者 Pooya Parsa 发起，于 2026 年 11 月发布，目前仍处于早期阶段。配套的 unkernel-rs 提供 Rust 和 Python 包，可借助 Wasmtime 运行 Linux 7.x 微型虚拟机；作者用 uv 一行命令运行 uname -a，得到 Linux 7.3.4+ aarch64 的输出。

rss · Simon Willison · 12月31日 23:47

**「技术背景」** 在 WebAssembly 中运行 Linux 的常见做法是使用 v86 这类完整机器模拟器，需要模拟整台计算机的硬件。unkernel 则把内核本身编译成原生 WASM，由内核直接处理系统调用，因此体积更小、速度更快。

**「潜在影响」** 作者认为 unkernel 在浏览器中运行良好，并看好它作为服务端代码沙箱的潜力；Steve Faulkner 的 computerplease 项目已用它来在 Cloudflare Durable Objects 中运行成本极低的完整 Linux 机器。由于项目尚处早期，这些应用仍属探索阶段。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [NSA 及合作机构再次敦促加快向后量子密码迁移](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072) ⭐️ 6.0/10

美国国家安全局（NSA）及合作机构发布后续通知，再次呼吁加快向后量子密码（PQC）迁移，并强调“提高紧迫性和优先级”。通知未给出新的截止期限、技术细节或量化影响。

rss · The Block \(加密市场\) · 12月31日 07:42

**「背景」** 美国国家安全局（NSA）此前已发布网络安全咨询，要求尽快迁移椭圆曲线密码，并参照美国国家标准与技术研究院（NIST）和网络安全和基础设施安全局（CISA）的指引；此次联合声明是在该方向上的后续重申。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity policy`, `#NSA`, `#technology regulation`

---

<a id="item-finance-news-2"></a>
### [2026 年加密风投融资下降 40%，交易数量减少但规模更大](https://www.theblock.co/news/deals/2026-12-31-crypto-vc-funding-fell-40-in-2026-with-fewer-but-larger-deals-458118) ⭐️ 5.0/10

据 The Block 报道，2026 年加密风险投资融资额下降 40%，交易数量减少但单笔规模更大；The Block Pro 数据仪表盘显示，预测市场占当年加密风投融资的 27%。

rss · The Block \(加密市场\) · 12月31日 22:32

**「背景」** 据 The Block 报道，2026 年加密风险投资总额下降约 40%，交易数量减少但单笔规模更大；The Block Pro 数据看板显示，预测市场占当年加密风险投资的 27%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://plainbtc.com/tr/articles/crypto-venture-funding-falls-40-percent-2026-prediction-markets-dec-2026">Kriptoya yönelik girişim sermayesi yatırımları 2026 &#x27;da yaklaşık % 40 ...</a></li>

</ul>
</details>

**标签**: `#crypto venture funding`, `#prediction markets`, `#venture capital`, `#crypto markets`

---

<a id="item-finance-news-3"></a>
### [布卢门撒尔就古巴打击前可疑押注质询 Polymarket 首席执行官](https://www.theblock.co/news/regulation/2026-12-31-sen-blumenthal-presses-polymarket-ceo-over-suspicious-bets-ahead-of-us-strikes-on-cuba-458102) ⭐️ 5.0/10

美国康涅狄格州民主党参议员理查德·布卢门撒尔批评预测市场平台 Polymarket 是内幕交易的“臭名昭著的避风港”，并就美国对古巴发动打击前出现的可疑押注质询该公司首席执行官。报道未披露这些押注的金额、具体内容或证据，也未提及任何正式行动。

rss · The Block \(加密市场\) · 12月31日 17:41

**「背景」** 据 NPR 报道，数十个 Polymarket 账户在美国对古巴发动打击前押注了有利可图的交易，其中一个账户在创建后几分钟内下注，并在特朗普宣布打击后获利近 5 万美元，回报率达 934%。此前，Blumenthal 曾在 2026 年 4 月就停火相关可疑押注要求 Polymarket 作出回应。

**「影响」** 目前尚无正式监管行动或处罚，因此对预测市场用户和运营方的直接影响尚不明确；若国会进一步施压，可能推动对预测市场内幕交易监管的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/29/nx-s1-6094138/why-well-timed-polymarket-trades-on-cuban-strikes-raise-suspicion-of-insider-trading">Why well-timed Polymarket trades on Cuban strikes raise suspicion ...</a></li>
<li><a href="https://www.blumenthal.senate.gov/newsroom/press/release/blumenthal-demands-answers-from-polymarket-following-suspicious-bets-on-ceasefire">[2026-04-09] Blumenthal Demands Answers from Polymarket ...</a></li>
<li>[2026-04-09] Blumenthal Demands Answers from Polymarket Following...</li>
<li>Sen. Blumenthal Presses Polymarket Over Suspicious Bets Before Cuba Strike</li>

</ul>
</details>

**标签**: `#prediction markets`, `#insider trading`, `#regulation`, `#Polymarket`, `#geopolitics`

---

<a id="item-finance-news-4"></a>
### [以太坊在代币化现实资产交易量中的份额从 80%降至 14%](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-31-ethereum-fell-from-80-of-rwa-volume-to-14-457979) ⭐️ 5.0/10

据 The Block 报道，截至 2026 年 11 月底，不含稳定币的代币化现实资产（RWA）总价值从年初约 250 亿美元增至 416 亿美元，而以太坊在 RWA 交易量中的份额从 80%降至 14%。

rss · The Block \(加密市场\) · 12月31日 17:00

**「背景」** 2025 年，代币化现实世界资产（RWA）的增长主要由代币化美国国债推动；到 2026 年，国债规模见顶后增长放缓，而 RWA 整体价值仍从年初约 250 亿美元升至 11 月底的 416 亿美元。同期，以太坊在 RWA 转账量中的份额从 1 月的约 80%降至 11 月的 14%，Base 和 Solana 分别占 38%和 20%。

**「影响」** 以太坊在代币化现实世界资产交易量中的份额从 80%降至 14%，意味着该市场的交易活动正更多分散到其他区块链，关注这一领域的投资者和发行方需要留意流动性可能不再集中于以太坊。

<details><summary>参考链接</summary>
<ul>
<li>Ethereum Fell From 80% of RWA Volume to 14%. Here’s Who Took It - The Block</li>
<li>Ethereum’s Share of RWA Transfer Volume Falls From 80% to 14% as Base Takes Lead</li>

</ul>
</details>

**标签**: `#tokenization`, `#real-world assets`, `#ethereum`, `#crypto markets`, `#blockchain`

---

<a id="item-finance-news-5"></a>
### [柬埔寨拘留一名朝鲜男子，涉 12 亿美元比特币转账相关欺诈与洗钱指控](https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079) ⭐️ 5.0/10

据一份报道，柬埔寨拘留了一名朝鲜男子，他被指参与针对美国和加拿大公民的有组织网络欺诈，并与 12 亿美元的比特币转账有关。

rss · The Block \(加密市场\) · 12月31日 09:13

**「背景」** 据《金边邮报》报道，这名 25 岁的朝鲜籍男子名为 Tong Kang Ryok，已被柬埔寨法院裁定审前羁押，涉嫌参与多起网络诈骗活动。

**「影响」** 若指控成立，此案可能促使柬埔寨及美国、加拿大执法机构加强对涉朝加密货币洗钱网络的追查，并影响相关跨境支付与加密资产服务商的合规审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phnompenhpost.com/national/cambodia-charges-north-korean-over-online-fraud-1-2-billion-in-crypto-transactions/">Cambodia charges North Korean over online fraud , $ 1 . 2 billion in...</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079">Cambodia detains North Korean man over fraud, money laundering ...</a></li>
<li><a href="https://timesofindia.indiatimes.com/world/rest-of-world/cambodia-arrests-north-korean-man-in-1-2-billion-crypto-money-laundering-case/articleshow/137197287.cms">Cambodia Cryptocurrency Money Laundering ... - The Times of India</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#money laundering`, `#fraud enforcement`, `#North Korea`, `#Cambodia`

---

<a id="item-finance-news-6"></a>
### [波兰三次总统否决致 MiCA 牌照停发，部分企业转向拉脱维亚](https://cointelegraph.com/news/latvia-crypto-license-hub-poland-mica-deadlock?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

波兰总统三次否决相关法案，导致波兰无法发放 MiCA（欧盟加密资产市场监管框架）加密牌照，部分波兰企业转而寻求在拉脱维亚获得牌照；不过，在其他欧盟成员国获得牌照的企业仍可继续服务波兰客户。

rss · Cointelegraph \(加密市场\) · 12月31日 12:30

**「背景」** 波兰总统已三次否决将欧盟《加密资产市场法规》（MiCA）纳入国内法的法案，最近一次在 2026 年 6 月，议会推翻否决所需的五分之三多数未能达到，波兰因此无法自行发放 MiCA 牌照。

**「影响」** 波兰本土的加密资产服务商无法在波兰取得 MiCA 牌照，只能转向拉脱维亚等欧盟其他成员国申请；据 Cointelegraph 报道，波兰支付公司 Autopay 已于 12 月 16 日通过其拉脱维亚关联公司获得 MiCA 牌照，波兰加密交易所 Kanga 也于约六个月前通过当地运营方 AlphaRoute 在拉脱维亚取得牌照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://licensium.io/blog/poland-has-no-crypto-law-what-founders-do-next-2026/">Poland Crypto Law Vetoed 3 Times: What to Do (2026) | Licensium</a></li>
<li><a href="https://www.spendnode.io/blog/poland-vetoes-mica-crypto-licensing-third-time-july-2026/">Poland &#x27;s President Vetoes MiCA Crypto Rules for a Third Time</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:172e17158094b:0-latvia-draws-polish-firms-seeking-crypto-licenses-amid-mica-deadlock/">Latvia draws Polish firms seeking crypto licenses amid MiCA ...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#MiCA`, `#Poland`, `#Latvia`, `#EU policy`

---

<a id="item-finance-news-7"></a>
### [美国现货比特币 ETF 单日净流入 5300 万美元，全年仍净流出 73.4 亿美元](https://cointelegraph.com/news/bitcoin-etfs-53m-inflows-final-trading-2026?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

美国现货比特币 ETF 在 2026 年倒数第二个交易日录得 5300 万美元净流入，但今年以来累计净流出 73.4 亿美元，按当前进度将出现自 2024 年推出以来的首个净流出年份。

rss · Cointelegraph \(加密市场\) · 12月31日 08:38

**「背景」** 美国现货比特币 ETF 于 2024 年推出，此前年份均为净流入，因此今年的净流出将是其上市以来首次。

**标签**: `#Bitcoin ETFs`, `#fund flows`, `#crypto markets`, `#US markets`

---

<a id="item-finance-news-8"></a>
### [卡巴斯基：伪装成 VPN 的安卓后门可窃取加密钱包私钥](https://www.theblock.co/news/ecosystems/2026-12-31-fake-android-vpn-app-gives-hackers-access-to-crypto-wallet-private-keys-kaspersky-458087) ⭐️ 4.0/10

卡巴斯基称发现一款伪装成 VPN 应用的安卓后门程序，可让黑客窃取加密钱包私钥。

rss · The Block \(加密市场\) · 12月31日 14:54

**「背景」** 卡巴斯基称，这款伪装成 VPN 的恶意应用可让攻击者控制安卓设备，并窃取加密货币钱包的私钥。据 Kaspersky 的新闻稿，该恶意软件正是通过这种方式获取钱包私钥的。

**「影响范围」** 据 Kaspersky 报告，风险主要涉及尚未安装 Google 于 2026 年 11 月发布的安全更新的 Android 用户，其加密钱包私钥可能被窃取。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-finds-a-backdoor-in-a-fake-vpn-app-for-android">Kaspersky finds a backdoor in a fake VPN app for Android</a></li>
<li><a href="https://koinbulteni.com/en/android-fake-vpn-warning-whose-crypto-wallet-keys-are-at-risk-297171.html">Android Fake VPN Warning: Whose Crypto Wallet Keys Are at Risk?</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#cybersecurity`, `#Android malware`, `#wallet security`

---

<a id="item-finance-news-9"></a>
### [Bittensor 基金会称开发者未及时应用安全修复，229,000 枚 TAO 被盗](https://www.theblock.co/news/ecosystems/2026-12-31-bittensor-developers-failed-to-apply-security-fix-before-229000-tao-theft-foundation-says-458084) ⭐️ 4.0/10

Bittensor 基金会表示，攻击者利用钱包迁移漏洞盗走 229,000 枚 TAO，而开发者当时尚未应用此前已发布的安全修复。

rss · The Block \(加密市场\) · 12月31日 14:37

**「背景」** 据 Bits Media 报道，Bittensor 区块链此前遭到攻击并暂停运行，攻击者从五个账户转出约 229,000 枚 TAO，当时价值约 3,900 万美元；项目团队将原因称为“异常转账”。

**「影响」** 此次盗窃涉及 229,000 枚 TAO，但现有信息未说明受影响用户数量或被盗资产价值，因此尚无法判断其对持有者的具体影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bits.media/khaker-ukral-u-bittensor-tokeny-na-39-mln/">Хакер украл у Bittensor токены на $39 млн - Bits Media</a></li>
<li><a href="https://cointelegraph.com/news/bittensor-halts-block-production-suspected-12m-exploit">Bittensor Stops Block Production amid Suspected Exploit</a></li>

</ul>
</details>

**标签**: `#crypto`, `#security breach`, `#Bittensor`, `#TAO`, `#digital assets`

---

<a id="item-finance-news-10"></a>
### [Decrypt 称政府警告与 AI 实验室披露令比特币跌破 5 万美元](https://decrypt.co/385788/how-ai-quantum-fears-crashed-bitcoin-2026) ⭐️ 4.0/10

Decrypt 的一篇预告称，2026 年 12 月的一周内，一则政府警告和 AI 实验室含糊的披露使比特币跌破 50,000 美元，但未说明警告来自哪个政府、涉及哪家 AI 实验室，也未给出跌幅或对比基准。

rss · Decrypt \(加密市场\) · 12月31日 16:01

**「背景」** 据 Decrypt 报道，2026 年 12 月，一则政府警告和 AI 实验室含糊的披露在一周内将比特币推至 50,000 美元以下；此前有报道称，Anthropic 研究人员于 2026 年 10 月发现椭圆曲线密码学（比特币等系统所依赖的加密技术）存在弱点，但尚未确认对比特币构成威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tickernews.co/ai-labs-report-cryptography-weakness-bitcoin-still-secure/">AI labs find cryptography flaw, no threat confirmed for Bitcoin | Ticker</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#cryptocurrency`, `#AI`, `#market volatility`, `#quantum computing`

---

<a id="item-finance-news-11"></a>
### [风险追踪机构称 Bittensor 攻击者钱包关联 19 起事件](https://cointelegraph.com/news/bittensor-exploit-points-serial-hacker-19-incidents?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

据 Cointelegraph 报道，一家风险追踪机构称，Bittensor 攻击者的钱包与自 9 月以来的 19 起事件有关，并指称早期攻击所得被用于资助后续攻击；该报道未给出具体金额或受影响方，也未说明该机构名称。

rss · Cointelegraph \(加密市场\) · 12月31日 12:40

**「背景」** Bittensor 此前曾遭遇安全事件：据 The Block 报道，2024 年 7 月其网络钱包发生约 800 万美元的漏洞利用，OpenTensor 基金会的事后分析将攻击追溯到一次恶意软件包上传。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2024-07-04-bittensor-exploit-303547">Bittensor identifies vulnerability behind $8 million exploit ... | The Block</a></li>

</ul>
</details>

**标签**: `#crypto security`, `#Bittensor`, `#blockchain forensics`, `#exploits`

---

<a id="item-finance-news-12"></a>
### [比特币活跃地址一周下降 11%，创 2019 年以来新低](https://cointelegraph.com/markets/bitcoin-active-addresses-fall-2019-levels-return?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

据 Cointelegraph 报道，比特币活跃地址数一周内下降 11%，降至 2019 年以来的最低水平；同期交易手续费降至 2020 年 1 月以来的最低水平，而圣诞周每日交易量上升了 37%。

rss · Cointelegraph \(加密市场\) · 12月31日 10:25

**「背景」** 活跃地址数通常被用来衡量比特币网络的实际使用情况，手续费则反映链上交易的拥堵程度；报道未说明活跃地址下降的原因。

**标签**: `#bitcoin`, `#crypto markets`, `#on-chain data`, `#transaction fees`

---

<a id="item-finance-news-13"></a>
### [2026 年加密概念股表现分化：Riot 逆势上涨，Coinbase 与 Strategy 大幅下跌](https://www.theblock.co/news/markets/2026-12-31-best-worst-crypto-stocks-2026-strategy-riot-coinbase-456332) ⭐️ 3.0/10

2026 年加密相关股票普遍下跌，Strategy（MSTR）全年下跌 60%，Coinbase（COIN）下跌 58%，而 Riot Platforms 因人工智能数据中心交易逆势上涨；GEMI 和 XXII 跌幅均超过 90%。

rss · The Block \(加密市场\) · 12月31日 19:31

**「背景」** Riot Platforms 正从比特币矿企转向面向人工智能客户的数据中心业务，其 2026 年第二季度财报显示公司录得亏损，但数据中心业务有所增长（tool-1-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/transcripts/earnings-call-transcript-riot-platforms-posts-q2-2026-loss-as-data-center-push-gains-93CH-4850509">Earnings call transcript: Riot Platforms posts Q2 2026 loss as data ...</a></li>

</ul>
</details>

**标签**: `#crypto stocks`, `#equities`, `#market performance`, `#bitcoin miners`

---

<a id="item-finance-news-14"></a>
### [加密财库公司与比特币矿企转向 AI 数据中心](https://decrypt.co/385830/crypto-ai-why-treasury-firms-swapped-tokens-data-centers) ⭐️ 3.0/10

据 Decrypt 报道，2026 年加密财库公司和比特币矿企出售了数十亿美元的代币，以转向 AI 数据中心业务；但该报道仅为导语，未提供具体公司、交易金额、时间或业绩数据，相关说法尚无法核实。

rss · Decrypt \(加密市场\) · 12月31日 18:01

**「背景」** 据外部报道，MARA Holdings 与 Riot Platforms 在 2026 年前九个月出售了价值 34 亿美元的比特币，用于资助向 AI 数据中心的扩张；另有报道称，2026 年第一季度四家最大的上市比特币矿企合计抛售超过 2 万枚比特币，规模远超其同期产出，资金用于偿还可转换债券和购置 AI 数据中心用地。

**「影响」** 据 KuCoin 报道，比特币矿企在 2026 年合计出售约 80.8 亿美元比特币，用于为 AI 数据中心提供资金，其中 MARA 出售约 40,581 枚、套现约 30 亿美元，Riot 在前九个月出售 20,264 枚、套现约 15 亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spendnode.io/blog/bitcoin-miners-sold-20000-btc-q1-2026-mara-riot-bitdeer-ai-pivot-treasury-liquidation/">Bitcoin Miners Sold Over 20,000 BTC in Q1 as the AI Pivot Drains...</a></li>
<li><a href="https://www.cryptopolitan.com/mara-and-riot-sell-billions-in-bitcoin-to-fund-ai-data-centers/">MARA and Riot sell billions in Bitcoin to fund AI data centers</a></li>
<li><a href="https://www.kucoin.com/news/flash/bitcoin-miners-sell-8-08-billion-in-btc-to-fund-ai-data-centers">Bitcoin Miners Sell $8.08 Billion in BTC to Fund AI Data Centers</a></li>

</ul>
</details>

**标签**: `#crypto`, `#AI data centers`, `#bitcoin miners`, `#corporate strategy`, `#unverified claims`

---

<a id="item-finance-news-15"></a>
### [比特币在 2026 年最后一个交易日争夺 5 万美元关口，美股下跌](https://cointelegraph.com/markets/bitcoin-battles-50k-us-stocks-fall-last-2026-trading-session?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

据 Cointelegraph 报道，比特币在 2026 年最后一个交易日试图收于 5 万美元这一关键心理关口上方，同时美股在当年最后一个交易日下跌。报道未提供具体价格数据或涨跌幅度。

rss · Cointelegraph \(加密市场\) · 12月31日 17:32

**「背景」** 该报道属于年末行情简讯，未说明比特币或美股波动的具体原因，也未给出与前一交易日或年初相比的基准数据。

**标签**: `#bitcoin`, `#us-stocks`, `#market-moves`, `#year-end`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 大型科技公司里的晋升、汇报与协作，常让工程师困惑：为什么技术出色、符合公司价值观的工作未必得到回报？作者认为，罗伯特·杰克尔（Robert Jackall）在《道德迷宫》中对 1980 年代大企业的观察，至今仍能解释这种困惑。

**「方案」** 杰克尔的核心方法不是从“企业应当如何”出发，而是把公司规范当作实际运作的机制来研究。作者据此提出，工程师首先要理解“做经理想要的事”：不是问工作是否好、是否契合公司价值观，而是问经理及其上级被什么激励、自己的工作如何与之连接、经理是否看得懂这种连接。下级对直接上级负有忠诚义务——不把上级架在承诺上、不让其被突袭、不在公开场合反驳，同时换取上级的保护；一旦被视为绕过上级或犯下愚蠢错误，就可能被抛弃。层级还会把细节向下推、把功劳向上收：CEO 说“我们需要一个分析产品”，层层翻译后，工程师拿到的可能只是“部署一台 16GB 内存的单节点 InfluxDB”。表面理由是让最接近工作的人做决定，更重要的隐含理由是转移风险——指令越模糊，出事后责任越落在执行者身上，因此资深工程师被期待在技术不确定时替管理者承担风险。作者还借用杰克尔的“舒适”概念：管理者会判断谁懂这套游戏、谁可靠可预测；对“舒适”的人可以直说或暗示，对不舒适的人则永远不交底。作者认为，企业中的“企业话术”类似礼貌的虚构，懂的人知道公开表述并非字面意思，因此不必真的欺骗；但无法或不愿使用这套语言的人，会让管理者感到被迫说谎。

**「启示」** 作者并不认为这些动态应当被全盘否定：大规模人类协作必然产生复杂的社交迷宫，显式层级解决了部分问题，也带来各自为政的激励；即便在 AI 智能体群体中也出现了类似行为。因此，与其问“迷宫是否糟糕”，不如承认它无法根除，并尽量理解它——对身处大科技公司的工程师而言，看清实际激励与风险分配，比按理想化的企业伦理行事更有用。

**标签**: `#organizational-culture`, `#tech-industry`, `#management`, `#career-advice`, `#book-commentary`

---

<a id="item-tech-blog-2"></a>
### [如何查询空载健身器械的重量](https://lifehacker.com/health/how-to-find-how-much-an-empty-gym-machine-weighs?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · 12月31日 20:59

**「背景」** 记录杠铃训练时，人们通常会算上杠铃杆本身的重量，但健身器械的空载重量却难以确定：史密斯机的滑杆、腿举机的滑橇究竟有多重，往往没有统一答案，而不同器械之间差异很大。

**「方案」** 作者指出，一个名为 VPRAVA 的网站收集了数百台腿举机和史密斯机的厂商起始重量数据，并做了统计：史密斯机空杆最常见约 15 磅，中位数为 25 磅，少数可达 45 磅左右；37 台腿举机滑橇的中位数为 103 磅，最轻 14 磅、最重 198 磅；哈克深蹲机平均空载 88 磅，范围在 29 至 145 磅之间。该网站还收录了 32 款史密斯机的型号及厂商产品页链接，但作者提醒，许多厂商并不公布起始重量，因此并非每台机器都能查到。作者也提到该公司有一款按单台器械记录训练重量的应用，但自己并未使用，无法评价其质量。更关键的是，在超过 1 万台器械的数据库中，只有 367 台公布了起始重量，这与作者在健身房现场搜索型号却常常查不到信息的经历相符。因此作者建议：每台器械单独记录，因为每台机器都是不同的；若换健身房后需要保持重量一致，重要动作可改用标注更清晰的哑铃和杠铃。

**「启示」** 器械空载重量没有像杠铃那样的标准答案，厂商数据也普遍缺失，因此最可靠的做法是把每台器械当作独立对象分别追踪，并在需要可比性时优先选择哑铃和杠铃。

**标签**: `#fitness`, `#strength-training`, `#data-sourcing`, `#consumer-advice`

---