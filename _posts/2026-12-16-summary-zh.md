---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 156 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [研究者因未获苹果回应公开 iOS 零日漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 与 OpenAI Go SDK 使二进制体积增加约 75 MB](#item-tech-news-2) ⭐️ 7.0/10
3. [Rtings 发现 LG 电视固件识别其测试内容并改变行为](#item-tech-news-3) ⭐️ 7.0/10
4. [AI 攻击工具让技术债变成紧迫风险](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenPilot 1.0 发布：端到端学习驾驶助手](#item-tech-news-5) ⭐️ 7.0/10
6. [Go 项目要求 LLM 辅助贡献者先自审并理解代码](#item-tech-news-6) ⭐️ 7.0/10
7. [Datasette Agent 新增 Fly Sprites 沙箱代码执行插件](#item-tech-news-7) ⭐️ 7.0/10
8. [IBM Research 探讨领域自适应的表格基础模型](#item-tech-news-8) ⭐️ 7.0/10
9. [iOS 27.3 致 iCloud 私人中继再次泄露 IP 地址](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [英国央行敲定英镑稳定币最终规则](#item-finance-news-1) ⭐️ 7.0/10
2. [英伟达暂停向中国出货仍可合法销售的 AI 芯片](#item-finance-news-2) ⭐️ 7.0/10
3. [SEC 不采取行动函为 WisdomTree 代币化 500 家公司 ETF 铺路](#item-finance-news-3) ⭐️ 6.0/10
4. [Coinbase 在美国推出股票永续期货，首批 57 个标的](#item-finance-news-4) ⭐️ 6.0/10
5. [Ledger 称比特币 Taproot 密钥漏洞源于随机数缺陷，影响八款应用](#item-finance-news-5) ⭐️ 6.0/10
6. [香港启用批发型央行数字货币支付系统，支持盘后衍生品交易](#item-finance-news-6) ⭐️ 5.0/10
7. [法国央行与 Euroclear 推出代币化商业票据基础设施](#item-finance-news-7) ⭐️ 5.0/10
8. [美国司法部起诉缅甸加密货币诈骗中心涉嫌协助者](#item-finance-news-8) ⭐️ 5.0/10
9. [Chainlink 将纽交所实时股票与 ETF 数据接入 70 多条区块链](#item-finance-news-9) ⭐️ 5.0/10
10. [以太坊质押退出队列超过进入队列四倍](#item-finance-news-10) ⭐️ 5.0/10
11. [Anthropic 股价创新高，签下悉尼数据中心 15 年租约](#item-finance-news-11) ⭐️ 5.0/10
12. [CertiK：2026 年加密黑客损失创纪录达 96 亿美元](#item-finance-news-12) ⭐️ 5.0/10
13. [Aave 风险顾问提议暂停四种代币的新借款](#item-finance-news-13) ⭐️ 4.0/10
14. [以太坊测试更快质押退出，约 20 亿美元 ETH 等待提取](#item-finance-news-14) ⭐️ 4.0/10

**科技博客**
1. [MI355X 多节点分离式推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 7.0/10
2. [iOS 27 的 iPhone Handoff：两部 iPhone 共享一个号码](#item-tech-blog-2) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究者因未获苹果回应公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名研究者公开了一个 iOS 零日漏洞，称在未收到苹果回应后选择披露。其主张是任意应用无需权限或授权即可访问其他应用的数据，包括 Apple Photos 和 Apple Files 等系统应用。该说法来自研究者本人的发布，所提供材料中没有独立验证的技术细节，也没有苹果的回应。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** 据外部报道，安全研究员 Simon Muench（GitHub 用户名 lostfnm）称已于 2026 年 7 月 24 日向 Apple 私下报告该漏洞，约 140 天后选择公开。报道称该漏洞影响 iOS 15 至 27.3，可让应用绕过沙盒访问其他应用的数据；这些细节来自研究员本人及媒体报道，尚未经独立验证。

**「影响」** 若该主张成立，受影响的是所有安装第三方应用的 iPhone 用户：恶意应用可能读取其他应用的数据，而评论指出锁定模式、卸载快捷指令或关闭 Siri 都无法缓解。在苹果确认或修复前，用户无法从现有信息判断风险范围。

**「社区讨论」** 研究者 lostfnm 表示自己并未反复催促苹果，认为苹果有足够资源加快漏洞赏金流程；多位评论者则质疑苹果为何保持沉默，并认为其应发放赏金并致歉。也有评论以 1983 年公开 Unix 键盘记录攻击为例，认为公开披露有助于推动安全改进。

<details><summary>参考链接</summary>
<ul>
<li>Hotd0g iPhone Zero-Day Disclosed After 140 Days</li>
<li>Hotd0g iOS zero-day lets apps escape sandbox on iOS 15 to 27.3 | MLQ.ai</li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day disclosure`, `#Apple`, `#mobile security`, `#bug bounty`

---

<a id="item-tech-news-2"></a>
### [Anthropic 与 OpenAI Go SDK 使二进制体积增加约 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

一位 Go 开发者撰文记录，同时引入 Anthropic 和 OpenAI 的 Go SDK 会让二进制文件增大约 75 MB，原因是这些 SDK 间接拉入的依赖包会阻止 Go 链接器进行方法级死代码裁剪。文章将主要诱因归结为 html/template、gRPC 引入的 x/net/trace 以及 GUI 框架的反射用法。OpenAI 的 API 工程师在讨论中确认了该问题，并表示已提交修复，使二进制体积减少约 20%，同时还在评估进一步缩减方案。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 链接器通常会通过方法裁剪（method pruning）移除未被调用的方法，但某些依赖会通过反射调用 \`reflect.Type.Method\`，使链接器无法判断哪些方法真正被使用，从而保留大量未使用的 SDK 代码。评论者 julesrms 表示，其 Juggler 桌面应用同样引入了这两个 SDK，并发现 \`html/template\` 只是四个阻碍方法裁剪的因素之一，另外还包括 Google genai SDK 引入的 gRPC \`x/net/trace\` 以及 GUI 框架的反射调用；在消除这些因素后，其二进制从超过 120 MB 降至 80 MB。

**「影响」** 对同时集成多家模型 SDK 的 Go 应用而言，这类体积膨胀会直接抬高分发和下载成本；开发者若在意体积，需要检查依赖树中是否引入了会禁用方法裁剪的包，或考虑改用直接调用 HTTP API 的方式。

**「社区讨论」** 一位开发 Juggler 桌面应用的评论者表示自己也遇到同样问题，并指出 html/template 只是四个禁用方法裁剪的因素之一，另外还包括 Google genai SDK 带入的 gRPC x/net/trace 以及 GUI 框架的反射。多位评论者主张直接使用 HTTP 客户端调用 REST API，其中一人称其自建的多提供商 Go 代理仅增加约 0.2 MB 体积，另一人则批评 OpenAI 的 .NET SDK 落后于最新产品功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906767">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>

</ul>
</details>

**标签**: `#go`, `#binary-size`, `#sdk`, `#dependency-management`, `#openai`

---

<a id="item-tech-news-3"></a>
### [Rtings 发现 LG 电视固件识别其测试内容并改变行为](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings 在 LG 电视固件中发现了引用其名称的代码，这些代码会检测 Rtings 的测试内容并改变电视行为。据社区评论引述的 Rtings 更新，LG 于 12 月 1 日发布了 43.22.38 版固件，Rtings 测试后确认该更新修复了真实内容播放时的 judder，且 judder 功能不再引用 Rtings；但 SDR 亮度和白平衡功能仍保留对 Rtings 的引用，Rtings 表示将重新测试受影响电视的 judder 并更新评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** RTINGS 的电视评测依赖标准化测试信号来比较不同机型的运动处理、亮度与白平衡表现。此次事件的核心在于，LG 固件中出现了引用 RTINGS 的代码，并据称在识别到其测试内容时改变行为；社区评论也提到，LG 在 12 月 1 日发布的 43.22.38 版固件修复了真实内容下的 judder，但 SDR 亮度与白平衡相关函数仍保留 RTINGS 引用。

**「对评测与用户的影响」** 由于 SDR 亮度和白平衡功能仍会识别 Rtings 测试内容，依赖这些指标的评测结果可能无法反映普通观看条件下的表现，Rtings 需要重新测试并更新相关评测。

**「社区讨论」** 有评论者质疑这类测试本身是否合理，认为要求电视识别经上采样到 4K 的 480p 内容再降采样并重新上采样“近乎疯狂”，暗示厂商可能是在针对有缺陷的基准测试取巧。另有评论者追问为何 LG 电视只在识别出测试视频时才能实现 25 帧率，并讨论这种做法是否构成欺诈，以及有多少指标可能长期被暗中操纵。

**标签**: `#consumer-hardware`, `#benchmark-gaming`, `#firmware`, `#testing`, `#industry-ethics`

---

<a id="item-tech-news-4"></a>
### [AI 攻击工具让技术债变成紧迫风险](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

Krebs on Security 发文认为，AI 驱动的攻击工具正在把长期被忽视的技术债变成紧迫的安全负债，并引发关于自动化防御能否跟上节奏的讨论。文章的核心论点是攻击自动化正在超越人工防御，从而暴露积累已久的技术债。由于所提供的内容中没有具体技术细节或新研究，这一判断目前主要停留在框架层面。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景」** Krebs on Security 的这篇文章讨论的是易用的 AI 攻击平台（评论中提到的 ARTEX 即为一例）如何扩大攻击面，并让长期积累的技术债变成更紧迫的风险。文章本身没有提供具体技术细节或新研究，因此其核心是这一风险框架，而非可验证的漏洞或攻击数据。

**「影响」** 对安全团队而言，这意味着过去可以延后处理的老旧系统和未修补漏洞，可能因攻击自动化而更快被利用；有评论者称其所在组织已不得不花大量时间应对此类事件。

**「社区讨论」** 有评论者认为，在保持互联网开放连接的前提下，很难看到长期解决方案，并质疑是否只能靠减少暴露面、隔离敏感系统来维持安全。另一位评论者指出，攻击方已能基于上一次反馈自动寻找下一个漏洞，而防御响应仍基本靠人工，这造成了混乱。还有人追问为何缺少与攻击工具对应的自动化防御工具，并猜测前沿网络安全模型多为闭源限制了相关研究，同时认为攻击数量比技术债更容易量化，因此难以确认 AI 是否也在减少技术债。

<details><summary>参考链接</summary>
<ul>
<li>AI Attack Tools are Making Margin Calls on Tech Debt – Krebs on Security</li>
<li>AI attack tools like ARTEX are making margin… | AI/TLDR</li>

</ul>
</details>

**标签**: `#security`, `#AI`, `#technical-debt`, `#vulnerability-management`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [OpenPilot 1.0 发布：端到端学习驾驶助手](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

Comma.ai 宣布推出 OpenPilot 1.0，将其描述为端到端学习的驾驶助手，并称其基于 1000 万分钟人类驾驶数据训练。该版本面向使用 OpenPilot 的驾驶者，但所给材料未提供具体硬件兼容范围、可用地区或独立验证的安全数据。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** OpenPilot 是 comma.ai 的开源驾驶辅助系统，此前版本主要依赖分别处理转向、加速和制动的模块。comma.ai 表示，1.0 是 0.1 alpha 发布十年后的首个正式版本，首次将转向、油门和刹车统一交由一个从 1000 万分钟人类驾驶数据中端到端学习的模型控制。

**「安全与监管影响」** 美国国家公路交通安全管理局（NHTSA）已于 2026 年 9 月 24 日对 comma.ai 的后装驾驶辅助设备启动正式缺陷调查，涉及五起车辆撞上同车道静止或慢速车辆的事故，其中两起造成三人死亡。使用或评估 OpenPilot 1.0 的车主和开发者应关注该调查的进展，并注意其安全记录仍存在争议。

**「社区讨论」** 有用户表示，Comma 在走走停停的高速通勤中显著改善了体验，并称自己已使用约六年、跨越三代硬件；也有人认为 1000 万分钟训练数据不足以覆盖边缘情况，主张大幅扩充数据集。另有评论者对安全记录表示担忧，并引用 NHTSA 文件称其涉及至少两起事故和三人死亡；这些说法属于社区意见，所给材料未提供独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://runtimewire.com/article/openpilot-1-0-routes-steering-acceleration-and-braking-through-a-single-driving">Comma.ai puts three driving controls under one model in ...</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma . ai &#x27;s openpilot over 5 crashes ... | Electrek</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>

</ul>
</details>

**标签**: `#autonomous driving`, `#end-to-end learning`, `#open source`, `#machine learning`, `#safety`

---

<a id="item-tech-news-6"></a>
### [Go 项目要求 LLM 辅助贡献者先自审并理解代码](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目发布博客，说明今后期望贡献者在请求维护者审查代码或缺陷报告之前，已经自行审查并完全理解自己的贡献。该要求针对使用 LLM 辅助编写的提交，强调作者对内容负责，而非禁止使用 AI 工具。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** Go 项目此前并未就 LLM 辅助贡献设立专门政策，此次官方博客首次明确要求贡献者在提交代码、提交信息或文档前自行审查并充分理解内容，维护者也可据此关闭不符合要求的贡献。

**「对贡献者的影响」** 贡献者在使用 LLM 生成或修改代码后，需要先自行验证并理解改动，再提交给 Go 维护者审查；否则可能不符合项目的审查预期。

**「社区讨论」** 有评论认为该要求合理且宽松，但担心维护者难以在投入审查前判断贡献是否经过充分自审，可能需要调整审查流程。另有评论指出，基础开源基础设施与面向用户的应用在 AI 代码审查上正出现明显分化，并质疑该政策缺乏明确的执行机制。

<details><summary>参考链接</summary>
<ul>
<li>Go Contributions in the LLM Era - The Go Programming Language</li>
<li>Go Project Sets Policy for LLM-Generated Contributions | LDS</li>

</ul>
</details>

**标签**: `#Go`, `#open source`, `#LLM code review`, `#AI policy`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [Datasette Agent 新增 Fly Sprites 沙箱代码执行插件](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Simon Willison 发布演示视频，介绍新插件 datasette-agent-sandbox-sprites，它把 Fly.io 当天发布的 Sprites 2.0 接入 Datasette Agent，为任意代码执行提供沙箱环境。该插件是作者计划中的通用 datasette-agent-sandbox 抽象的首个后端，目标是支持仅靠 SQL 无法完成的数据导入与清理操作。目前这是早期阶段的插件演示，而非已广泛验证的成熟能力。

rss · Simon Willison · 12月15日 23:54

**「背景」** Fly.io 的 Sprites 是其沙箱产品，作者曾在今年 1 月介绍过它；此次发布的 Sprites 2.0 是升级版本。Datasette Agent 此前主要依赖 SQL 查询，而导入任意数据和执行无法用 SQL 表达的数据清理操作需要额外的代码执行能力，这正是该插件要补上的环节。

**「影响」** 对需要让 Datasette Agent 执行 SQL 之外操作的用户，这一插件提供了可替换的沙箱后端接口；但作者将其定位为通用抽象的首个实现，采用前需考虑其早期阶段和单一后端依赖。

**标签**: `#sandboxing`, `#datasette`, `#AI agents`, `#code execution`, `#fly.io`

---

<a id="item-tech-news-8"></a>
### [IBM Research 探讨领域自适应的表格基础模型](https://huggingface.co/blog/ibm-research/rad-tfm) ⭐️ 7.0/10

HuggingFace 博客发布了 IBM Research 的一篇文章，介绍构建稳健且经过领域自适应的表格数据基础模型的方法。该文属于机器学习与实用数据科学交叉领域的研究性技术分享，但所提供的信息中没有正文内容，因此无法确认其具体方法、模型名称、版本或基准测试结果。

rss · HuggingFace Blog · 12月15日 15:13

**「背景」** IBM Research 在 HuggingFace 博客中介绍了其 NeurIPS 2026 工作 RAD-TFM（Robust and Domain-Adapted Tabular Foundation Models）。该框架将对抗训练约束在生成真实数据的范围内，从而得到兼具鲁棒性与领域适应性的表格基础模型，并提出了一个高效、模型无关的两阶段对抗训练算法。

<details><summary>参考链接</summary>
<ul>
<li>Building Robust and Domain-Adapted Tabular Foundation Models</li>
<li>RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models Matthew Peroni</li>
<li>RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models</li>

</ul>
</details>

**标签**: `#tabular data`, `#foundation models`, `#machine learning`, `#domain adaptation`, `#research`

---

<a id="item-tech-news-9"></a>
### [iOS 27.3 致 iCloud 私人中继再次泄露 IP 地址](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 报告称，iOS 27.3 更新使此前已修复的 iCloud 私人中继漏洞重现：WebTransport 绕过中继直接建立连接，从而暴露用户 IP 地址。苹果此次改动本意是让 WebTransport 遵循代理配置，在没有兼容代理服务器时让连接失败而非绕过代理，但同一改动也绕开了私人中继。Mysk 推测，部分原修复提交未进入处理代理改动的同一分支。该报告目前来自单一研究团队，尚无独立验证。

telegram · zaihuapd · 12月15日 13:39

**「背景」** iCloud 私人中继旨在让网站无法看到用户的真实 IP 地址，而 WebTransport 此前曾被发现可绕过中继直接连接。Mysk 认为，苹果在 iOS 27.3 中让 WebTransport 遵循代理配置，但处理该改动的分支未包含部分原有修复提交，导致漏洞重现。

**「影响」** 使用 iCloud 私人中继的 iOS 27.3 用户可能在与 WebTransport 相关的连接中暴露真实 IP 地址，削弱该功能隐藏网络来源的作用；在苹果修复前，依赖私人中继保护 IP 的用户需留意这一回归。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27 . 3 Springs a Familiar Leak : iCloud Private Relay Not... - CNET</a></li>
<li><a href="https://9to5mac.com/2026/12/15/icloud-private-relay-privacy-failure-is-back-in-ios-27-3/">iCloud Private Relay privacy failure is back in iOS 27 . 3 - 9to5Mac</a></li>
<li><a href="https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html">Apple iOS 27 . 3 Brings Back iCloud Private Relay Bug Exposing Real...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#iOS`, `#iCloud Private Relay`, `#WebTransport`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英国央行敲定英镑稳定币最终规则](https://cointelegraph.com/news/bank-of-england-final-rules-systemic-sterling-stablecoins?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 7.0/10

英国央行公布了针对具有系统重要性的英镑稳定币发行方的最终条款：发行方可获得央行流动性支持，但发行规模上限维持在 400 亿英镑（约 513 亿美元），并须遵守严格的储备要求和赎回义务，储备收益也受到限制。

rss · Cointelegraph \(加密市场\) · 12月15日 20:44

**「背景」** 英国央行此前已就系统性英镑稳定币的监管框架征求意见，最终规则保留了每只系统性英镑稳定币 400 亿英镑（约 513 亿美元）的发行上限，并要求储备中至少 30%为不计息存款。这些规则须待英国通过二级立法、赋予央行保护稳定币储备的权力后才会生效。

**「影响」** 英国系统性英镑稳定币发行方将可动用央行流动性，但须遵守 400 亿英镑发行上限和储备收益限制，这可能影响其商业模式及英镑稳定币的发行规模。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crypto.news/bank-of-england-stablecoin-issuance-cap-final-rules/">Bank of England sets £ 40 B stablecoin issuance cap</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-15-bank-england-keeps-40-billion-cap-final-uk-stablecoin-framework-455499">Bank of England keeps £ 40 billion cap in final UK stablecoin ...</a></li>
<li><a href="https://cointelegraph.com/news/what-happened-in-crypto-today">Today in crypto: UK Stablecoin Rules , Tokenized Debt and Ethereum...</a></li>
<li><a href="https://www.bankofengland.co.uk/paper/2026/ps/sterling-denominated-systemic-stablecoin">Sterling-denominated systemic stablecoins - Bank of England</a></li>
<li><a href="https://cointelegraph.com/news/bank-of-england-final-rules-systemic-sterling-stablecoins">Bank of England Finalizes Stablecoin Rules Amid ...</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#Bank of England`, `#regulation`, `#UK payments`, `#crypto policy`

---

<a id="item-finance-news-2"></a>
### [英伟达暂停向中国出货仍可合法销售的 AI 芯片](https://decrypt.co/385210/nvidia-halts-shipments-china-ai-chips) ⭐️ 7.0/10

据报道，英伟达已停止向中国出货部分仍可合法出口的 AI 芯片，使数十亿美元的潜在销售额面临不确定性；此事发生在商务部长霍华德·卢特尼克就美国 AI 芯片出口限制向议员作证前几天。

rss · Decrypt \(加密市场\) · 12月15日 20:26

**「背景」** 自 2022 年美国开始限制英伟达最先进芯片对华销售以来，英伟达的对华策略一直依赖符合美国出口规定的较低性能 AI 产品（tool-1-1）。此次暂停出货的正是这类合规产品，包括 L20、RTX Pro 5000 和 RTX Pro 6000D（tool-1-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.taipeitimes.com/News/biz/archives/2026/12/16/2003869526">Nvidia halts some China AI shipments - Taipei Times</a></li>
<li><a href="https://wire.fusion-42.com/stories/6efa4b06-3c1b-4831-b592-55557bd0bb65">Nvidia halts China shipments of AI chips that comply… | Fusion42</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#export controls`, `#semiconductors`, `#China`, `#US policy`

---

<a id="item-finance-news-3"></a>
### [SEC 不采取行动函为 WisdomTree 代币化 500 家公司 ETF 铺路](https://www.theblock.co/news/regulation/2026-12-15-sec-no-action-letter-opens-door-wisdomtrees-tokenized-500-company-etf-455657) ⭐️ 6.0/10

美国证券交易委员会（SEC）公司融资部表示，不会就 WisdomTree 运营一只代币化 500 家公司 ETF 建议采取执法行动，为该产品打开了一条路径。

rss · The Block \(加密市场\) · 12月15日 17:37

**「背景」** 美国证券交易委员会（SEC）的“不采取行动函”是一种监管表态：工作人员表示，若企业按函中所述方式行事，SEC 不建议对其采取执法行动。此次函件允许 WisdomTree 的同一只依据《1940 年投资公司法》注册的基金同时发行传统份额和代币化份额，两者可按一比一转换，代币本身即为基金份额。

**「潜在影响」** 若该安排落地，美国 ETF 发行方或可在不另设独立基金的情况下，通过代币化份额开辟新的交易与结算渠道，从而影响投资者买卖和结算 ETF 份额的方式。

**标签**: `#SEC regulation`, `#tokenized ETFs`, `#WisdomTree`, `#asset management`

---

<a id="item-finance-news-4"></a>
### [Coinbase 在美国推出股票永续期货，首批 57 个标的](https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631) ⭐️ 6.0/10

Coinbase 已在其受监管的美国衍生品平台上线与 55 只股票和 2 只交易所交易基金（ETF）挂钩的永续期货，标的包括摩根大通、Visa 和特斯拉。

rss · The Block \(加密市场\) · 12月15日 16:00

**「背景」** 此次上线是在美国商品期货交易委员会（CFTC）上月批准个股永续期货之后进行的，该决定曾引发争议。

**「影响」** 美国投资者可通过 Coinbase 受监管的衍生品平台交易与 55 只股票和 2 只 ETF 挂钩的永续期货，从而获得一种无需持有标的资产即可押注股价走势的杠杆工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/options/articles/coinbase-launches-u-stock-perps-161300233.html?fr=sycsrp_catchall">Coinbase Launches U.S. Stock Perps, Taking On Traditional ...</a></li>

</ul>
</details>

**标签**: `#Coinbase`, `#derivatives`, `#crypto exchanges`, `#equities`, `#regulation`

---

<a id="item-finance-news-5"></a>
### [Ledger 称比特币 Taproot 密钥漏洞源于随机数缺陷，影响八款应用](https://decrypt.co/385155/ledger-traces-bitcoin-taproot-key-flaw-to-randomness-bug-affecting-eight-apps) ⭐️ 6.0/10

硬件钱包厂商 Ledger 表示，其操作系统在生成随机数时存在偏差，导致数字签名中使用的数值可被预测，攻击者可能据此从公开签名中恢复私钥；该漏洞影响八款应用。

rss · Decrypt \(加密市场\) · 12月15日 15:54

**「背景」** Ledger 表示，该漏洞影响八个使用 Schnorr 签名（一种比特币等区块链采用的数字签名方式）的设备应用，包括 Bitcoin Taproot、Kaspa 和 Qtum；恢复短语未受影响，公司称已于 12 月 11 日发布修复。

**「影响范围」** Ledger 建议使用 2.6.0 之前版本 Bitcoin 应用、从 Taproot 地址发送过比特币的用户将整个账户视为受影响，并尽快转移资金；相关报道称已识别出约 1 BTC 处于风险中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://decrypt.co/385155/ledger-traces-bitcoin-taproot-key-flaw-to-randomness-bug-affecting-eight-apps">Ledger Traces Bitcoin Taproot Key Flaw to Randomness Bug ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/ledger-os-random-number-flaw-taproot-keys">Ledger Traces Bitcoin Taproot Flaw to Random-Number Bug</a></li>
<li>Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps</li>
<li>Ledger Confirms Taproot Flaw, Tells Users To Move Funds</li>
<li>Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today | The Block</li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#security vulnerability`, `#hardware wallets`, `#Bitcoin`, `#Ledger`

---

<a id="item-finance-news-6"></a>
### [香港启用批发型央行数字货币支付系统，支持盘后衍生品交易](https://cointelegraph.com/news/hong-kong-wholesale-cbdc-derivatives-trading?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

香港新推出的批发型央行数字货币（CBDC）支付系统已支持盘后衍生品交易，为计划于 2027 年 3 月实施的 75 分钟交易时段延长做准备。

rss · Cointelegraph \(加密市场\) · 12月15日 13:17

**「背景」** 批发型 CBDC 是面向金融机构之间大额结算的央行数字货币，与面向公众的零售型 CBDC 不同；香港计划在 2027 年 3 月将衍生品交易时段延长 75 分钟，新支付系统被用于覆盖延长后的盘后交易。

**标签**: `#CBDC`, `#Hong Kong`, `#derivatives`, `#market infrastructure`, `#payments`

---

<a id="item-finance-news-7"></a>
### [法国央行与 Euroclear 推出代币化商业票据基础设施](https://cointelegraph.com/news/euroclear-french-central-bank-tokenized-debt?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

法国央行与 Euroclear 已推出用于代币化商业票据的基础设施，首批预计有八家发行人参与。

rss · Cointelegraph \(加密市场\) · 12月15日 11:39

**「背景」** 该基础设施是法国央行与 Euroclear“毕达哥拉斯项目”（Project Pythagore）的新阶段，旨在把分布式账本技术（DLT）用于欧洲最大的欧元短期债务市场。

**「影响」** 若该基础设施按计划推进，法国及欧洲需要短期融资的企业、银行和公共机构将多一条发行商业票据的渠道，首批八家发行人（包括法国农业信贷银行和法国公共投资银行 Bpifrance）将率先试用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.banque-france.fr/en/press-release/banque-de-france-and-euroclear-bring-tokenised-commercial-paper-market">Banque de France and Euroclear bring tokenised commercial ...</a></li>
<li><a href="https://forklog.com/en/euroclear-and-bank-of-france-launch-infrastructure-for-tokenizing-commercial-paper/">Euroclear and Bank of France Launch Infrastructure for Tokenizing ...</a></li>
<li><a href="https://www.spendnode.io/blog/euroclear-pythagore-tokenized-commercial-paper-june-2026/">Euroclear and Banque de France Set 2026 Pilot to Tokenize ...</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#commercial paper`, `#Euroclear`, `#central banks`, `#market infrastructure`

---

<a id="item-finance-news-8"></a>
### [美国司法部起诉缅甸加密货币诈骗中心涉嫌协助者](https://www.theblock.co/news/regulation/2026-12-15-doj-charges-alleged-facilitator-multimillion-dollar-crypto-scam-center-myanmar-455701) ⭐️ 5.0/10

美国司法部对一名涉嫌协助缅甸加密货币诈骗中心的人员提出指控，该中心涉及数百万美元规模的诈骗；美国同时制裁了 Laos Mobile，指其涉嫌为这类诈骗中心提供互联网服务。

rss · The Block \(加密市场\) · 12月15日 21:56

**「背景」** 美国司法部此前已设立“诈骗中心打击工作组”，专门调查针对美国受害者的境外诈骗园区；此次公布的指控与制裁是该工作组的最新行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.justice.gov/usao-dc/pr/strike-force-unseals-charges-against-chinese-national-facilitating-internet-burma-scam">District of Columbia | Strike Force Unseals Charges Against ...</a></li>
<li><a href="https://myanmar-now.org/en/news/us-sanctions-laos-based-internet-provider-supporting-myanmar-scam-compounds/">US sanctions Laos-based internet provider supporting Myanmar ...</a></li>

</ul>
</details>

**标签**: `#crypto fraud`, `#enforcement`, `#sanctions`, `#Myanmar`, `#regulation`

---

<a id="item-finance-news-9"></a>
### [Chainlink 将纽交所实时股票与 ETF 数据接入 70 多条区块链](https://www.theblock.co/news/markets/2026-12-15-chainlink-nyse-market-data-datalink-70-blockchains-455390) ⭐️ 5.0/10

Chainlink 的 DataLink 服务现已向 70 多条区块链提供纽约证券交易所的实时报价和交易数据，用于为代币化股票和 ETF 定价以及评估抵押品价值。

rss · The Block \(加密市场\) · 12月15日 13:31

**「背景」** 此前，Chainlink 已通过 DataLink 将纽约证券交易所的实时报价和交易数据接入 70 多条区块链，覆盖美国股票和 ETF 规模超过 30 万亿美元（tool-1-2）。

**「影响」** 该服务为代币化股票和 ETF 的定价及抵押品估值提供实时行情，可能影响在链上持有或交易这类资产的机构与开发者。

<details><summary>参考链接</summary>
<ul>
<li>Chainlink brings real-time NYSE market data to more than 70 blockchains</li>
<li><a href="https://crypto.news/chainlink-brings-30-trillion-in-nyse-market-data-to-70-blockchains/">Chainlink brings $30 trillion in NYSE market data to 70 ...</a></li>
<li><a href="https://www.prnewswire.com/news-releases/chainlink-brings-nyses-real-time-data-onchain-for-30-trillion-in-us-stocks-and-etfs-302967174.html">Chainlink Brings NYSE&#x27;s Real-Time Data Onchain for $30 ...</a></li>

</ul>
</details>

**标签**: `#Chainlink`, `#tokenization`, `#market data`, `#blockchain infrastructure`, `#NYSE`

---

<a id="item-finance-news-10"></a>
### [以太坊质押退出队列超过进入队列四倍](https://www.theblock.co/news/defi/2026-12-15-ethereum-staking-queues-tilt-more-than-4-to-1-toward-exits-after-market-selloff-455432) ⭐️ 5.0/10

在市场抛售之后，以太坊质押退出队列周二达到 145 万 ETH，是等待进入质押数量的四倍以上。

rss · The Block \(加密市场\) · 12月15日 12:03

**「背景」** 以太坊质押退出队列在 12 月 15 日达到 145 万 ETH，而进入队列约为 33.7 万 ETH，退出等待时间约 26 天、进入约 6 天；该退出规模较 11 月 30 日增长近 40 倍，但低于 12 月 11 日的 150 万 ETH。

**「潜在影响」** 若这些排队退出的 ETH 最终被解除质押并卖出，可能增加以太坊市场的抛售压力；但排队本身并不等于已经卖出，实际影响取决于退出后的处置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/ethereum-staking-exit-queue-surpasses-entry-queue-by-over-four-to-one">Ethereum Staking Exit Queue Surpasses Entry Queue by Over ...</a></li>
<li><a href="https://cryptobriefing.com/ethereum-staking-exit-queue-hits-145m-eth-after-market-selloff/">Ethereum staking exit queue hits 1.45M ETH after market selloff</a></li>
<li><a href="https://cryptoslate.com/ethereum-faces-a-potential-2-billion-supply-overhang-as-staking-withdrawals-surge-nearly-40-fold/">Ethereum faces a potential $2 billion supply overhang as ...</a></li>
<li><a href="https://www.newsbtc.com/altcoin-news/ethereum-staking-exit-queue/">Ethereum Staking Exit Queue Hits 1.5 Million ETH - NewsBTC</a></li>
<li><a href="https://invezz.com/news/2026/12/14/why-ethereum-price-could-plunge-another-15-as-selling-risks-mount/">Why Ethereum price could plunge another 15% as selling risks ...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#crypto staking`, `#on-chain data`, `#market selloff`

---

<a id="item-finance-news-11"></a>
### [Anthropic 股价创新高，签下悉尼数据中心 15 年租约](https://decrypt.co/385193/anthropic-stock-jumps-claude-maker-australian-data-center-deal) ⭐️ 5.0/10

Anthropic 股价创下新高，此前该公司签下悉尼一处数据中心的 15 年租约；报道称，华尔街的看涨预测和不断增长的算力需求推动了这家 AI 公司上市后的股价上涨。

rss · Decrypt \(加密市场\) · 12月15日 19:16

**「背景」** Anthropic 于 2026 年在纳斯达克上市，首日开盘价 111.50 美元，较 83 美元的 IPO 发行价上涨 34.3%（tool-2-1）。此次悉尼数据中心租约是在其上市后、市场关注 AI 算力需求之际达成的。

**「影响」** 这份为期 15 年、约 19 亿美元的悉尼数据中心租约，意味着 Anthropic 将长期锁定澳大利亚的算力容量，可能推高当地数据中心租赁需求，并影响为 AI 公司提供算力的运营商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/anthropic-shares-jump-34-nasdaq-170700552.html">Anthropic shares jump 34% in Nasdaq debut after record IPO</a></li>
<li>Anthropic signs 15-year lease for another Australian data centre in ...</li>
<li>Anthropic Stock Jumps as Claude Maker Secures $1.9 ... - Decrypt</li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI infrastructure`, `#data centers`, `#equities`, `#Australia`

---

<a id="item-finance-news-12"></a>
### [CertiK：2026 年加密黑客损失创纪录达 96 亿美元](https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik) ⭐️ 5.0/10

安全公司 CertiK 报告称，2026 年加密货币黑客攻击造成的损失达到创纪录的 96 亿美元，其中币安（Binance）遭窃事件占主导；CertiK 表示，即使不计入币安事件，损失仍上升了三分之一。

rss · Decrypt \(加密市场\) · 12月15日 14:01

**「背景」** 据 CertiK 年度报告，2026 年加密黑客、诈骗和漏洞利用造成的损失达 96 亿美元，较 2025 年增长 149%；其中 10 月归因于朝鲜的 Binance 黑客事件损失 63.9 亿美元，占全年损失的三分之二。

**「影响」** CertiK 称，2026 年加密货币黑客损失创下 96 亿美元纪录，其中 Binance 被盗事件占主导；即便剔除该事件，损失仍上升三分之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik">Crypto Hack Losses Hit Record $ 9 . 6 B in 2026 as Binance Heist ...</a></li>
<li><a href="https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik">Crypto Hack Losses Hit Record $9.6B in 2026 as Binance Heist ...</a></li>

</ul>
</details>

**标签**: `#crypto security`, `#hacks`, `#Binance`, `#CertiK`, `#market risk`

---

<a id="item-finance-news-13"></a>
### [Aave 风险顾问提议暂停四种代币的新借款](https://cointelegraph.com/news/aave-proposal-scale-back-token-borrowing-risks-revenue?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Aave 的风险顾问 LlamaRisk 提议在多个 Aave 市场中停止四种代币的新借款，其中包括 LINK 和 GNO，理由是限制坏账风险。该提议目前只是治理提案，尚未生效。

rss · Cointelegraph \(加密市场\) · 12月15日 21:10

**「背景」** Aave 的风险服务提供商 LlamaRisk 在治理论坛提交提案，建议在以太坊核心市场停止 LINK 新增借贷，在 BNB Chain 和 Gnosis 市场分别停止 WBNB 和 GNO 新增借贷，并限制 Avalanche 市场的 WAVAX 借贷，理由是波动性资产价格快速上涨且链上流动性不足，可能带来坏账风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techflowpost.com/en-US/newsletter/149934/llamarisk-aave-link-fb54ca747056fe27e0cf">LlamaRisk proposes limiting borrowing of four tokens ...</a></li>
<li><a href="https://www.binance.com/en/square/post/12-16-2026-llamarisk-proposes-ending-link-wbnb-gno-and-wavax-borrowing-in-some-aave-markets-399312970625718">LlamaRisk Proposes Ending LINK, WBNB, GNO and WAVAX Borrowing ...</a></li>

</ul>
</details>

**标签**: `#DeFi`, `#Aave`, `#crypto risk management`, `#governance proposal`

---

<a id="item-finance-news-14"></a>
### [以太坊测试更快质押退出，约 20 亿美元 ETH 等待提取](https://cointelegraph.com/news/ethereum-tests-faster-staking-exits-2b-eth-awaits-withdrawal?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，以太坊正在测试通过 Glamsterdam 升级加快质押退出，同时约有 20 亿美元的 ETH 等待提取；报道称该升级可能将每日提取容量提高五倍以上，但未给出升级时间表或当前提取队列的具体数据。

rss · Cointelegraph \(加密市场\) · 12月15日 19:10

**「背景」** 以太坊通过限制每个约 6.4 分钟周期内可退出的质押量来控制退出速度，而当前退出需求已超过新增质押。据 Validator Queue 数据，12 月 15 日约有 145 万枚 ETH 排队等待退出，是排队进入量（336,825 枚 ETH）的四倍多。

**「影响」** 若升级按计划在主网上线，排队等待退出的质押者可能更快取回 ETH；但报道称升级暂定于 1 月 26 日上线，当前约 144 万枚 ETH 的积压（价值约 20 亿美元）可能来不及受益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptoslate.com/ethereum-could-let-305000-eth-leave-staking-each-day-under-its-next-major-upgrade/">Ethereum could let 305,000 ETH leave staking each day under its...</a></li>
<li><a href="https://www.kucoin.com/news/flash/ethereum-staking-exit-queue-nears-2-billion-as-withdrawals-surge">Ethereum Staking Exit Queue Nears $ 2 Billion as Withdrawals Surge</a></li>
<li><a href="https://beincrypto.com/ethereum-staking-exit-queue-eip-8061/">Ethereum Stakers Face a 26-Day Exit Wait, and the Fix Won&#x27;t Arrive...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#crypto staking`, `#protocol upgrade`, `#withdrawals`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MI355X 多节点分离式推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 7.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** 多轮智能体负载（如 AgentX）需要反复重放 10 万 token 以上的历史，同时要求生成阶段保持低延迟，因此服务成本取决于每 GPU 小时产出的可用 token 与芯片小时成本之比。Kimi K3.1 Pro 是 2.8T 参数、1M 上下文的混合 MoE 模型，同时耦合稀疏注意力 KV、线性循环状态和投机解码滑动窗口 KV；作者指出，单节点 MI355X 把 prefill 与 decode 绑在同一并行布局和 HBM 池中，低并发时算力闲置，高并发时 KV 容量吃紧。

**「方案」** 作者在 vLLM 中把 prefill 与 decode 拆到多节点，并按负载区间分别配置并行方式：prefill 统一采用 TP8/DCP8 加 MegaMoE EP8，以支撑 1M 上下文；decode 则分为低 ITL 模式（DCP1、草稿 K=7，经同轨 MoRI-IO 交接）和高吞吐模式（DCP8、K=4，配合 DSA 本地前缀跳过，使 p50 RDMA 写量下降 41%）。在 SemiAnalysis InferenceX 的 $1.50/GPU-hr 参考价下，2P3D c264 达到 63.1M tokens/$（55.2 tok/s/用户），1P2D c64 为 38.0M（104.5 tok/s/用户），1P1D c8 为 5.74M（335.3 tok/s/用户）；在重叠交互点上，每 GPU 吞吐和 tokens/$ 比单节点 MI355X 提升 21.9%–48.4%，比 Day-0 单节点峰值高 40.4%。为减少 GPU 重算，作者用 MoRI-UMBP 把每节点约 1.8 TB 主机 DRAM（2P3D 共约 9 TB）组成共享缓存层，在 c264 下承担 62.2% 的 prefill 查询 token，并配合最短未缓存后缀优先（SPF）准入和带 1 秒前缀亲和性的负载感知路由；受控 A/B 中，恢复后等待时间下降 66.6%，P90 TTFT 下降 11.7%。在 prefill 侧，作者发现单独启用 MegaMoE EP8 会让 128K 基准慢 11%，原因是共享专家和潜在上投影仍按 TP8 分片、产生额外集合通信，且大 batch 内核默认使用 a8w4；把这两部分权重复制到每张 GPU 并改用 Large-M 4-bit MXFP4 后，中位墙钟时间从 420.0 秒降到 358.1 秒（−14.7%）。为抵消复制带来的约 20.1 GiB/GPU HBM 开销，作者去重常驻通信与权重缓冲、限制 18,432 token 的临时工作区并整理启动分配，最终在 0.95 显存利用率下保留 44.73 GiB（prefill）和 72.60 GiB（decode）可用 KV/GPU，完成 27,931 个请求且无错误丢弃。作者也说明，吞吐扫描使用校准的合成接受曲线（K=7 时 3.96，K=4 时 3.36），而真实权重的 1,319 条 GSM8K 测试在真实块拒绝采样下严格匹配率为 97.88%–98.33%。

**「启示」** 作者的核心结论是：在混合 MoE 模型上，多节点分离式推理的收益来自按阶段匹配并行布局与 P:D 比例、用主机 DRAM 替代 GPU 重算，以及把集合通信消除与 HBM 容量回收一起设计。这些数字高度依赖特定模型、MI355X 软件栈和 InferenceX 基准，作者也提示参考价格与合成接受曲线属于建模假设，迁移性和独立验证仍有限。

**标签**: `#vLLM`, `#disaggregated inference`, `#AMD MI355X`, `#KV-cache management`, `#MoE inference`

---

<a id="item-tech-blog-2"></a>
### [iOS 27 的 iPhone Handoff：两部 iPhone 共享一个号码](https://lifehacker.com/tech/use-your-current-phone-number-with-two-iphones?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · 12月15日 14:30

**「背景」** 长期以来，一个手机号码通常只能对应一台设备；eSIM 虽然让主设备可以增加工作或旅行用的第二线路，却无法把主号码分给另一台手机。作者指出，iOS 27 新增的 iPhone Handoff 正是为拥有备用机、旅行机或专用设备的用户解决这一问题。

**「方案」** iPhone Handoff 让两部 iPhone 共享同一个主号码，并同步通话、语音信箱、短信和“查找”位置；通过 iCloud 同步的数据及第三方应用也会自动更新。它不同于苹果原有的 Handoff 连续互通功能。使用前提是两台设备都运行 iOS 27、登录同一 Apple Account、为“信息”启用 iCloud，并拥有受支持运营商的合资格套餐。用户可在新设备设置时启用，也可在“设置 &gt; 蜂窝网络”中依次选择“设置蜂窝网络或添加 eSIM &gt; 在此 iPhone 和另一台 iPhone 上使用号码”进入设置。启用后，解锁的那台设备会使用该号码，原设备显示箭头图标，当前设备在灵动岛提示“已切换到此 iPhone”；作者建议两台设备都设置密码。该功能依赖运营商，美国 T-Mobile 对副设备每月收费 5 美元，Verizon 正通过运营商更新推送并计划每月收费 10 美元，AT&amp;T 尚未公布计划；德国 Telekom 和英国 EE 用户也可使用。关闭功能必须直接联系运营商，因此作者提醒启用前先确认套餐、费用和规则。

**「启示」** iPhone Handoff 把“一个号码对应一台手机”扩展为可在两台 iPhone 间切换使用，但它并非纯系统功能：可用性、月费和关闭方式都掌握在运营商手中，启用前需要先核对套餐与规则。

**标签**: `#iOS`, `#eSIM`, `#mobile carriers`, `#how-to`, `#Apple`

---