---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 145 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Astral 的 Python 类型检查器 ty 发布 1.0](#item-tech-news-1) ⭐️ 8.0/10
2. [AT Protocol 推出 Spaces 公测：支持私密与分组共享数据](#item-tech-news-2) ⭐️ 8.0/10
3. [亚马逊发布 1.1 万亿参数开放权重模型 Ergo](#item-tech-news-3) ⭐️ 8.0/10
4. [腾讯拟将至多一半英伟达预算转向国产芯片](#item-tech-news-4) ⭐️ 8.0/10
5. [NSA 建议立即启动后量子密码迁移](#item-tech-news-5) ⭐️ 7.0/10
6. [代码驱动的 AI 插图比图像模型输出更实用](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepMind 推出 CellGemma，瞄准加速癌症疗法发现](#item-tech-news-7) ⭐️ 7.0/10
8. [MolmoWeb 2：用强化学习推进开放视觉网页智能体](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI 公布网络安全模型 GPT-6.2 Cyber](#item-tech-news-9) ⭐️ 7.0/10
10. [中科院空天院完成 1 Tbps 激光通信下行实验](#item-tech-news-10) ⭐️ 7.0/10
11. [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [巴菲特去世，享年 96 岁](#item-finance-news-1) ⭐️ 8.0/10
2. [FDIC 主席：存款保险基金不应覆盖未投保稳定币发行银行的倒闭](#item-finance-news-2) ⭐️ 7.0/10
3. [World Liberty 的 USD1 稳定币脱锚，OCC 拟审查](#item-finance-news-3) ⭐️ 6.0/10
4. [美国现货比特币 ETF 十日净流出 41.8 亿美元，接近历史最长纪录](#item-finance-news-4) ⭐️ 6.0/10
5. [美联储理事鲍曼警告稳定币规则或无法在《GENIUS 法案》生效前完成](#item-finance-news-5) ⭐️ 6.0/10
6. [Alpaca 获 FINRA 批准托管和清算代币化股票](#item-finance-news-6) ⭐️ 6.0/10
7. [FBI 警告：假冒欧洲风投瞄准美国初创企业窃取加密货币](#item-finance-news-7) ⭐️ 6.0/10
8. [纽约法院采纳 Kalshi 提议，体育预测市场限 21 岁以上用户](#item-finance-news-8) ⭐️ 6.0/10
9. [比特币 ETF 11 月净流出 62 亿美元，创月度纪录](#item-finance-news-9) ⭐️ 6.0/10
10. [币安通过链上小额转账向数千比特币地址送达法院通知](#item-finance-news-10) ⭐️ 6.0/10
11. [纽约时报：币安高管涉可疑转账，被美方标记后留任逾一年](#item-finance-news-11) ⭐️ 6.0/10
12. [加拿大政府网络疑遭 AI 辅助网络攻击，确认数据被盗](#item-finance-news-12) ⭐️ 6.0/10
13. [法国监管机构：至少五分之一成年人接触过加密资产](#item-finance-news-13) ⭐️ 5.0/10
14. [Tether CEO 称约 30 亿美元投资已增值至逾 200 亿美元](#item-finance-news-14) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Astral 的 Python 类型检查器 ty 发布 1.0](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 开发的快速 Python 类型检查器 ty 已发布 1.0 版本，官方表示现在“推荐用于生产环境”。据 Astral 公告，ty 已成为 OpenAI 默认且部署最广的类型检查器，覆盖数百万行关键 Python 代码；OpenAI 内部迁移后，中位速度提升 24 倍，峰值内存占用下降 73%。ty 还内置 Django 支持，但前提是同时安装 django-types 包。上述性能数据来自 Astral 的公告，并非独立测量。

rss · Simon Willison · 12月1日 21:53

**「背景」** ty 是 Astral 开发的 Python 类型检查器和语言服务器，用 Rust 编写；Astral 也是 uv 包管理器和 Ruff 代码检查与格式化工具的开发者。此前 ty 处于 beta 阶段，本次 1.0 是它的首个稳定版本，Astral 表示已准备好向所有用户推荐在生产环境中使用。

**「对开发者的影响」** 对使用 Django 的团队而言，采用 ty 需要额外安装 django-types 才能获得内置的 Django 类型支持；对追求检查速度和内存占用的 Python 项目，Astral 给出的 24 倍加速和 73% 内存下降是迁移的主要参考依据，但这些数字尚未经第三方验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://github.com/astral-sh/ty/releases">Releases · astral-sh/ty · GitHub</a></li>

</ul>
</details>

**标签**: `#python`, `#type-checking`, `#developer-tools`, `#astral`, `#django`

---

<a id="item-tech-news-2"></a>
### [AT Protocol 推出 Spaces 公测：支持私密与分组共享数据](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol 于 2026 年 12 月 1 日宣布 Spaces 进入公开测试阶段，为这个此前只支持公开数据的开放协议引入了私密和选择性共享的数据模型。用户的数据仍存放在自己的 PDS（个人数据服务器，最流行的是 Bluesky 免费托管的 bsky.social）上，但可以将其挂载到一个“space”中，只有加入该空间的成员才有权读取。空间规模可从个人日记到数千乃至数百万人的社区不等。作者指出，这更像是一个供开发者构建应用的平台，而非面向终端用户的功能。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 此前以公开数据为核心设计：用户发布的内容会同步到公共网络，并由爬虫等基础设施广泛镜像，因此“私密数据”一直是该协议缺失的能力。社区论坛中曾出现关于共享私密数据、私密数据 PDS 端点等方案的讨论，而早期对 AT Protocol 的技术评测也把“私密帖子如何做访问控制”列为待解问题。此次 Spaces 公测正是在这一背景下，为 PDS 上的数据引入按“空间”成员授权的读取模型。

**「对开发者的影响」** 开发者现在可以在 AT Protocol 上构建需要访问控制的社交应用，而不再局限于全网公开的数据流；但该能力目前处于公测阶段，且依赖用户自行管理空间成员权限，实际可用性仍取决于各 PDS 的实现与生态工具的支持。

**「社区讨论」** 有评论者认为这是 AT Protocol 释放全部潜力的关键一步，并提到自己在 alpha 阶段已用 Spaces 为朋友圈搭建简单应用；也有人推荐官方 Spaces 可视化指南作为入门材料。另有评论者提出，若代码托管平台 tangled.org 能借此支持私有仓库，将消除其采用的一大障碍；还有人建议采用本地保存密钥、将加密数据存于任意服务器的方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discourse.atmosphere.community/t/proposal-shared-private-data-for-social-posting/459">[Proposal] Shared private Data for social posting - WG Private Data ...</a></li>
<li><a href="https://educatedguesswork.org/posts/atproto-firstlook/">First impressions of Bluesky&#x27;s AT Protocol</a></li>

</ul>
</details>

**标签**: `#at-protocol`, `#bluesky`, `#decentralized-social`, `#privacy`, `#open-protocol`

---

<a id="item-tech-news-3"></a>
### [亚马逊发布 1.1 万亿参数开放权重模型 Ergo](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

亚马逊于 12 月 1 日在 re:Invent 大会上发布首个自研开放权重模型 Ergo，总参数 1.1 万亿，采用 MoE 架构，每个 token 激活 550 亿参数，已上线 Amazon Bedrock，定价为每百万 token 输入 1 美元、输出 3 美元。亚马逊称其跑分在开放权重模型中排第一或第二，仅次于月之暗面的 Kimi，仍落后于 OpenAI 和 Anthropic 的闭源模型；跑代码成本为 Claude Opus 5.5 的十分之一，比 Kimi K3.1 Pro 低 10%。上述跑分与成本对比均为亚马逊方面的说法，来源为 Telegram 聚合摘要，未提供训练或架构细节，也未见独立验证。多家媒体将其解读为在美方考虑限制中国模型背景下的美国本土替代选项。

telegram · zaihuapd · 12月2日 02:00

**「背景」** 亚马逊此前主要通过 Bedrock 提供第三方模型，Ergo 是其首个自研开放权重模型。据外部报道，该模型采用 MoE 架构，每 token 激活 550 亿参数，权重以免费的 Amazon Ergo Open-Weights License 发布，允许运行、微调、修改、再分发并用于商业产品，同时也可在 Bedrock 上调用。

**「对开发者的影响」** 对开发者而言，Ergo 以每百万 token 输入 1 美元、输出 3 美元的价格上线 Amazon Bedrock，亚马逊还声称其跑代码成本仅为 Claude Opus 5.5 的十分之一、比 Kimi K3.1 Pro 低 10%，这为在 Bedrock 上构建应用的团队提供了一个可直接调用的开放权重选项。不过这些成本与跑分对比均为亚马逊方面的说法，来源未提供独立验证，实际选型仍需自行测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/amazon-unveils-ergo-a-1-1-trillion-parameter-open-weight-ai-model/">Amazon unveils Ergo , a 1 . 1 trillion - parameter open - weight AI model</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model">Amazon &#x27;s open - weight 1 . 1 T Ergo model beats GPT-5.5 by 18% in...</a></li>
<li><a href="https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model">Amazon Announces Ergo , a 1 . 1 Trillion Parameter Open Model</a></li>

</ul>
</details>

**标签**: `#open-weights`, `#large-language-models`, `#amazon`, `#mixture-of-experts`, `#ai-industry`

---

<a id="item-tech-news-4"></a>
### [腾讯拟将至多一半英伟达预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

据路透社报道，因美国收紧对海外数据中心高端算力租用的限制，腾讯、阿里巴巴和字节跳动正把部分 2027 年英伟达芯片及算力预算转向国产芯片。腾讯原计划明年投入至少 300 亿元人民币采购英伟达芯片，现拟将其中至多一半转投国内供应商，并加大向华为和燧原科技的采购；英伟达预算更高的阿里和字节也在同步推进转移，阿里增持自研平头哥，字节在加码自研的同时继续采购华为及寒武纪芯片。报道同时指出，受先进制程代工收紧和国内扩产受限影响，国产产能短期仍难满足需求，腾讯明年总支出预计回落，阿里也可能下调 20 吉瓦数据中心的长期目标。上述内容来自单一来源对路透社报道的转述，涉及 2027 年的前瞻性计划，具体数字尚未获得独立确认。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 美国此前已收紧对华高端 AI 芯片出口，并进一步限制海外数据中心高端算力租用，促使中国云与 AI 企业调整采购结构。路透社 2026 年 10 月曾报道，字节跳动、阿里和腾讯合计向英伟达下达了超过 350 亿美元的芯片订单，显示其此前仍高度依赖英伟达供应。

**「影响」** 若转移按报道推进，腾讯、阿里和字节的采购结构将更多依赖华为、寒武纪、燧原及平头哥等国产供应，但这些厂商受先进制程代工和扩产限制，短期难以完全承接原由英伟达满足的算力需求，相关企业可能面临算力供给紧张或数据中心扩张节奏放缓。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bnnbloomberg.ca/business/company-news/2026/10/20/bytedance-alibaba-tencent-place-over-us35-billion-worth-of-nvidia-chip-orders-reuters-exclusive/">ByteDance , Alibaba , Tencent order Nvidia chips : Reuters</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#semiconductors`, `#export controls`, `#China tech`, `#data centers`

---

<a id="item-tech-news-5"></a>
### [NSA 建议立即启动后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 7.0/10

美国国家安全局（NSA）发布新闻稿，建议各组织现在就着手向后量子密码（PQC）迁移，以保护国家相关系统。该新闻稿未给出具体算法、版本或时间表等技术细节，也未宣称现有 RSA/ECDSA 已被破解；评论者引述同日另一份新闻稿称，官方评估认为近期“SI”进展并不构成“立即且广泛”的威胁，但敦促业界与政府尽快升级数字基础设施。因此这属于方向性指引而非已发生的安全事件，实际落地仍取决于各组织自行选择混合算法配置。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** NSA 此前已就后量子密码迁移发布过时间表：据其 2026 年 10 月 1 日的新闻稿，依据 Committee on National Security Systems Policy 15，自 2027 年起所有新的商用国家安全系统（NSS）必须能够支持抗量子算法，无法支持抗量子算法的遗留系统须在 2030 年前淘汰。此次新指引在此基础上要求 NSS 的所有者、运营者和供应商立即加快迁移，并建议更新采购要求、规划必要的硬件更换，以及确保系统能支持未来的密码算法变更。

**「对运维与开发者的实际影响」** 对普通系统管理员而言，最直接的落点是 TLS、SSH、WireGuard、IKEv2 等常用协议需要逐步启用混合算法配置，但社区讨论显示目前仍缺少面向这些常规场景的现成配置指南。Cloudflare 已在其网络上默认启用混合后量子密钥协商，因此经由其代理的站点会随客户端支持情况自动获得这一能力，而自建服务仍需自行确认客户端与服务端两端是否支持。

**「社区讨论」** 有评论者认为应把这一表态视为“有烟必有火”，但同时指出 NSA 的措辞是“迁移”和“必须优先实施”，而非“必须立即停止”使用非 PQC 算法，因此并不等于宣告 RSA/ECDSA 即将被攻破。另有系统管理员询问在 TLS、WireGuard、SSH、IKEv2 等常见场景中配置混合算法的实用指南，也有人提到 BitLocker 默认使用 AES-128，并质疑这一默认值在后量子安全上的考量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://thequantuminsider.com/2026/12/02/nsa-faster-post-quantum-cryptography-migration">NSA Urges National Security Systems to Accelerate Post ...</a></li>
<li><a href="https://shattered.io/cloudflare-post-quantum-dnssec-tls-2026/">Cloudflare Post - Quantum DNSSEC: 2,420-Byte Signatures</a></li>
<li><a href="https://www.buildmvpfast.com/blog/post-quantum-encryption-deadline-saas-nist-compliance-2026">Post - Quantum Encryption NIST FIPS SaaS Migration</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum">Post - Quantum Encryption Worldwide | Cloudflare Radar</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#TLS`, `#government policy`, `#migration`

---

<a id="item-tech-news-6"></a>
### [代码驱动的 AI 插图比图像模型输出更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 在博文中提出，让大语言模型生成 SVG、HTML 等代码来制作插图，比直接用图像模型出图更有用，因为代码产物可编辑、可验证。他进一步指出，Anthropic 并未提供文生图模型，但常规 Claude 已足以从代码生成商业客户所需的视觉设计素材，因此这一缺失并未造成劣势。该文属于观点分析，未提供量化测试或独立验证结果。

hackernews · gmays · 12月2日 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**「背景」** 该讨论围绕大语言模型生成插图的两条路径展开：一是直接调用文生图模型输出位图，二是让模型编写 SVG、HTML 等代码来生成可编辑的矢量或网页图形。据外部资料，Claude 可通过 Artifacts 面板生成 SVG 代码，常被用于制作矢量图与示意图，这为“用代码做插图”提供了具体工具背景。

**「实际影响」** 对需要反复修改设计素材的开发者而言，代码形式的插图可以直接纳入版本控制和参数化调整，而不必重新生成整张图片。评论者 bambax 也提到，让 LLM 生成 Blender 或 FreeCAD 的 Python 代码并调整参数，即使不理解代码细节也能即时微调，这类工作流是图像模型难以替代的。

**「社区讨论」** 前 Figma 员工 jjcm 承认代码产物确实可编辑，但质疑其质量，认为 LLM 擅长实现，缺少可验证目标时容易流于平庸。jillesvangurp 则报告称 ChatGPT 能直接操控 Darktable 完成构图分析、蒙版和滤镜配置等合理编辑。作者 simonw 回应称，其重点在于 Anthropic 不提供文生图模型却未受拖累这一现象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2026/06/claude-image-generation/">Claude Image Generation: How to Create Art with Code</a></li>
<li><a href="https://www.svggenie.com/blog/create-svg-with-claude-ai">How to Create SVGs with Claude AI: Artifacts, Code, and ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#generative-ai`, `#design-tools`, `#software-engineering`

---

<a id="item-tech-news-7"></a>
### [DeepMind 推出 CellGemma，瞄准加速癌症疗法发现](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 发布了名为 CellGemma 的模型，定位为帮助加速新癌症疗法发现的工具。目前可获取的信息主要来自项目页面标题与链接，缺少论文细节、模型规模、训练数据、评测指标和可用范围等关键信息，因此其实际能力与新颖性尚无法核实。Hacker News 讨论中，有读者称已阅读论文，并围绕基线比较和模型输入设计提出质疑。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景」** CellGemma 是 Google DeepMind 推出的开放生物基础模型，基于 Gemma 4 E4B 架构微调，用于预测细胞对药物、基因等扰动的反应。据其模型卡说明，该模型接收基线基因表达与扰动信息，属于非对话式模型，目标是帮助研究者在虚拟环境中筛选候选疗法。

**「社区讨论」** 评论者 LarsDu88 称其阅读了论文，指出不少对比模型未能超过 mean shift 基线，而 CellGemma 在上下文窗口内提供了不同情境下的平均表达量，因此只需超过均值基线即可，且部分对比模型并未获得这一输入。另有评论者 awongh 以非专业视角质疑：在如此高层次的输入上做 token 预测，为何能预测药物效果；brunohaid 则对这类高层抽象方法表达怀疑，认为对细胞内部机制的理解仍然不足。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#machine learning`, `#biomedical`, `#DeepMind`, `#model evaluation`

---

<a id="item-tech-news-8"></a>
### [MolmoWeb 2：用强化学习推进开放视觉网页智能体](https://huggingface.co/blog/allenai/molmoweb2) ⭐️ 7.0/10

AllenAI 在 HuggingFace 博客发布 MolmoWeb 2，将其定位为以强化学习训练的开放视觉网页智能体。目前可获取的信息仅有标题与来源元数据，博客正文未提供架构细节、基准测试结果、模型权重开放范围或与同类模型的对比，因此其实际能力与“开放”程度尚无法核实。

rss · HuggingFace Blog · 12月2日 15:59

**「背景」** MolmoWeb 2 是 AllenAI 此前发布的 MolmoWeb 的后续版本。据 AllenAI 介绍，初代 MolmoWeb 是一款完全开源的多模态网页智能体，仅凭截图即可在浏览器中导航并完成任务，同时配套发布了 MolmoWebMix 训练数据集；其 8B 版本在同类开源权重模型中表现领先。当前来源仅提供 MolmoWeb 2 的标题与发布信息，未给出架构、基准或与初代的具体差异，因此新版本的实际改进尚无法核实。

**「影响」** 由于目前只有标题和来源信息，MolmoWeb 2 的具体能力、基准测试结果和模型规模均无法核实，因此尚不能判断它对使用者的实际影响。可参考的是，Ai2 此前发布的 MolmoWeb 以截图作为输入来操作浏览器，并提供 4B 和 8B 两种规模以及公开训练数据集 MolmoWebMix；第三方评测还指出该系列存在安全边界方面的不足。若 MolmoWeb 2 延续开放权重路线，关注自托管浏览器代理的开发者应重点核对其发布说明中的基准对比与安全限制，而不是仅凭“开放”定位采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://allenai.org/blog/molmoweb">MolmoWeb : An open agent for automating web tasks | Ai 2</a></li>
<li><a href="https://huggingface.co/allenai/MolmoWeb-8B-Native">allenai / MolmoWeb -8B-Native · Hugging Face</a></li>
<li><a href="https://arxiv.org/html/2604.08516">MolmoWeb : Open Visual Web Agent and Open Data for the Open ...</a></li>
<li><a href="https://allenai.org/blog/molmoweb">MolmoWeb : An open agent for automating web tasks | Ai2</a></li>
<li><a href="https://www.therundown.ai/tools/molmoweb">MolmoWeb Review: Open Browser Agent , Setup &amp; Safety Limits</a></li>

</ul>
</details>

**标签**: `#web agents`, `#reinforcement learning`, `#open models`, `#vision-language`, `#AI agents`

---

<a id="item-tech-news-9"></a>
### [OpenAI 公布网络安全模型 GPT-6.2 Cyber](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 7.0/10

OpenAI 于 12 月 2 日公布网络安全模型 GPT-6.2 Cyber，称其网络安全能力更强、Token 使用效率更高。符合条件的客户可通过 OpenAI API、Codex 和 Amazon Bedrock 提前使用该模型。作为扩大与 AWS 合作的一部分，OpenAI 将为关键服务行业的网络安全项目提供总额最高 2500 万美元的 AWS 云服务额度。上述能力与效率提升均为 OpenAI 的说法，来源未提供基准测试或独立验证。

telegram · zaihuapd · 12月2日 02:10

**「背景」** OpenAI 与 AWS 此前已在 re:Invent 2026 上宣布扩大合作，Amazon Bedrock 的 OpenAI 托管智能体进入公开预览，并预告 GPT-6.2 Cyber 将登陆 Bedrock，强调其在网络安全任务上表现更强、Token 使用更省。据外部报道，GPT-6.2 系列的其他版本（Astra 与 Sol）已作为全托管服务在 Bedrock 上线，而 GPT-6.2 Cyber 当时尚未给出具体上线日期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/openai-aws-reinvent-2026/">OpenAI and AWS expand partnership at re:Invent | OpenAI</a></li>
<li><a href="https://oossa.com/en/openai-gpt-6-2-models-go-live-on-amazon-bedrock">OpenAI GPT ‑ 6 . 2 models go live on Amazon Bedrock – Oossa</a></li>
<li><a href="https://www.hardwareluxx.ru/news/software/browser-und-internet/60975-openai-i-aws-rasshiryayut-sotrudnichestvo-gpt-6-cyber-stala-dostupna-cherez-amazon-bedrock.html">OpenAI и AWS расширяют сотрудничество: GPT - 6 Cyber стала...</a></li>

</ul>
</details>

**标签**: `#openai`, `#cybersecurity`, `#ai-models`, `#amazon-bedrock`, `#api`

---

<a id="item-tech-news-10"></a>
### [中科院空天院完成 1 Tbps 激光通信下行实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高实现下行 1 Tbps，并称刷新国内激光通信速率纪录。实验在较强大气湍流条件下进行，实现小时级稳定零误码通信，传输效率稳定在 95%以上。研究团队表示，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级高速通信技术方案。上述为机构公布的实验结果，报道未提及同行评议论文或独立复测。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 激光通信以光波作为载波，在自由空间传输数据，相比传统微波链路可提供更高带宽，但易受大气湍流影响，长时稳定传输是工程难点。此次实验在中国遥感卫星地面站密云站进行，由中国科学院空天信息创新研究院联合多家单位完成，报道称其下行速率达到 1 Tbps，并在较强湍流条件下实现小时级零误码。

**标签**: `#laser communication`, `#satellite networks`, `#6G`, `#optical wireless`, `#networking`

---

<a id="item-tech-news-11"></a>
### [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，将多视角生成与编辑统一在同一个模型中，支持迁移、替换、添加、移除、移动五类操作。小米称，在自建评测集上，该模型的总分、指令遵循和多视角一致性三项得分最高。小米还表示，在每项仅使用 1—8 小时真实示范数据时，用编辑数据训练 Xiaomi-Robotics-1，未见环境中五项任务的平均成功率从 11.1%升至 82.2%。上述结果均为厂商自述，基于自建评测集，尚无独立验证或详细技术说明。

telegram · zaihuapd · 12月2日 11:42

**「背景」** 小米此前已推出面向具身智能的 Xiaomi-Robotics-1 机器人策略模型，而本次发布的 U1 是配套的数据生成与编辑模型。据 arXiv 论文与项目页介绍，U1 是一个 34B 参数的自回归模型，输入可组合机器人状态、场景描述与视觉观测，用于从机器人状态生成场景并执行五类多视角编辑，其目的是在真实示范有限时扩充训练数据。

**「影响与限制」** 若小米公布的数据成立，该模型的意义在于用少量真实示范配合编辑生成数据来提升未见环境中的任务成功率，这对数据采集成本较高的具身智能训练有直接参考价值。但当前信息仅来自简短社媒发布，评测集为自建，成功率提升幅度也未经第三方复现，使用者在据此评估方案前需等待技术细节或独立测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.01730">[2612.01730] Xiaomi-Robotics-U1: Controllable Multi-View ...</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1/blob/main/">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**标签**: `#embodied-ai`, `#robotics`, `#multi-view-generation`, `#model-release`, `#benchmarks`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [巴菲特去世，享年 96 岁](https://cointelegraph.com/news/warren-buffett-billionaire-investor-dies-at-96?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 8.0/10

据 Cointelegraph 报道，伯克希尔·哈撒韦公司的标志性人物、亿万富翁投资者沃伦·巴菲特去世，享年 96 岁。报道称他因数十年的商业成功被称为“奥马哈先知”，但未提供死因、具体日期或继任安排等细节。

rss · Cointelegraph \(加密市场\) · 12月1日 23:23

**「背景」** 巴菲特将伯克希尔·哈撒韦从一家纺织企业打造成拥有盖可保险、金霸王、冰雪皇后等数十家公司的企业集团，并因此获得“奥马哈先知”的称号。据《耶路撒冷邮报》报道，公司称他于周二平静离世。

**「影响」** 据 Outlook India 报道，巴菲特去世后，伯克希尔·哈撒韦的日常运营由接任首席执行官的格雷格·阿贝尔负责，公司架构本身未变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jpost.com/international/article-916801">Warren Buffett , the ‘ Oracle of Omaha ’ who bet big on Israel’s Iscar...</a></li>
<li><a href="https://www.forbes.com/profile/warren-buffett/">Warren Buffett</a></li>
<li><a href="https://www.outlookindia.com/international/what-happens-to-berkshire-hathaway-after-warren-buffett-death-greg-abel-howard-buffett-cash-pile-shares-voting-control">Warren Buffett Dies: Greg Abel Leads Berkshire Hathaway As ...</a></li>

</ul>
</details>

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#obituary`, `#markets`, `#investing`

---

<a id="item-finance-news-2"></a>
### [FDIC 主席：存款保险基金不应覆盖未投保稳定币发行银行的倒闭](https://www.theblock.co/news/regulation/2026-12-02-fdic-chair-says-insurance-fund-should-not-cover-uninsured-stablecoin-issuing-bank-failures-449003) ⭐️ 7.0/10

美国联邦存款保险公司（FDIC）主席特拉维斯·希尔（Travis Hill）呼吁立法者修订《GENIUS 法案》，以明确 FDIC 应如何处理发行支付稳定币但未参加存款保险的银行倒闭情形。

rss · The Block \(加密市场\) · 12月2日 10:37

**「背景」** 《GENIUS 法案》于 2025 年通过，将支付稳定币排除在证券和商品之外，交由银行监管机构监管。FDIC 主席 Travis Hill 此前已表示，计划明确受该法案约束的支付稳定币不享有“穿透式”存款保险。

**「影响」** 若国会采纳该修法建议，发行支付稳定币但未投保存款的国民银行一旦倒闭，其清算成本将不由存款保险基金承担，基金覆盖的受保存款机构与相关稳定币持有人之间的风险边界将随之明确。目前这仍是政策提议，尚未生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lw.com/en/insights/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us">The GENIUS Act of 2025 Stablecoin Legislation Adopted in the US</a></li>
<li><a href="https://www.jdsupra.com/legalnews/fdic-s-hill-targets-stablecoin-pass-7846901/">FDIC ’s Hill targets stablecoin ‘pass‑through’ insurance in... - JDSupra</a></li>
<li><a href="https://financefeeds.com/fdic-insurance-fund-stablecoin-bank-failures/">FDIC&#x27;s Hill Flags GENIUS Act Gap on Stablecoin Bank Failures</a></li>
<li><a href="https://www.analyticsinsight.net/news/fdic-chair-seeks-genius-act-amendment-over-stablecoin-bank-failures">FDIC Chair Seeks GENIUS Act Amendment Over Stablecoin Bank ...</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#FDIC`, `#GENIUS Act`, `#banking regulation`, `#deposit insurance`

---

<a id="item-finance-news-3"></a>
### [World Liberty 的 USD1 稳定币脱锚，OCC 拟审查](https://cointelegraph.com/news/occ-trump-usd1-world-liberty-scrutiny?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

美国货币监理署（OCC）计划审查与特朗普家族相关的 World Liberty Financial 旗下稳定币 USD1 的脱锚事件，该稳定币曾跌至 0.94 美元。此事发生之际，该公司正寻求从 BitGo 手中接管稳定币发行业务。

rss · Cointelegraph \(加密市场\) · 12月2日 10:32

**「背景」** 美国货币监理署（OCC）负责监管国民银行，此次审查发生在其对 World Liberty 拟设银行给予初步批准之后，议员已就该行所有权及 OCC 的尽职调查提出质疑。USD1 此次脱锚跌至 0.94 美元，同期 WLFI 代币大幅下跌，市场担忧与一笔由 WLFI 支持、在 Dolomite 上的大额贷款有关。

**「影响」** 若审查确认发行方在脱锚期间存在风险管理漏洞，持有 USD1 的稳定币用户及参与 Dolomite 等 DeFi 借贷的投资者可能面临更严格的赎回与储备披露要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/occ-trump-usd1-world-liberty-scrutiny">OCC to Review Trump-Backed World Liberty’s USD1 Depeg</a></li>
<li><a href="https://crypto.news/us-occ-to-examine-world-liberty-financials-usd1-stablecoin-after-depeg/">US OCC to examine World Liberty Financial’s USD1 stablecoin ...</a></li>
<li><a href="https://coin360.com/news/occ-world-liberty-usd1-depeg-review">OCC Plans Review of World Liberty’s USD1 Depeg</a></li>
<li><a href="https://www.unlock-bc.com/en/occ-to-examine-usd1-issuer-after-stablecoin-depeg">OCC to Examine USD1 Issuer After Stablecoin Depeg</a></li>
<li><a href="https://en.coinotag.com/occ-to-examine-usd1-after-wlfi-depeg-to-0-94">OCC to Examine USD1 After Depeg Tied to WLFI - COINOTAG</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#crypto regulation`, `#OCC`, `#World Liberty Financial`, `#BitGo`

---

<a id="item-finance-news-4"></a>
### [美国现货比特币 ETF 十日净流出 41.8 亿美元，接近历史最长纪录](https://cointelegraph.com/markets/btc-etf-outflow-streak-near-record-25-losses?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

美国现货比特币 ETF 在连续 10 个交易日内净流出 41.8 亿美元，接近历史最长流出纪录；Glassnode 称，这可能与对冲基金退出有关，同时持有人面临 25%的亏损。

rss · Cointelegraph \(加密市场\) · 12月2日 08:32

**「背景」** 此前在 2026 年 5 月 15 日至 6 月 3 日，美国现货比特币 ETF 曾连续 13 个交易日净流出，创下最长纪录，期间约流出 44 亿美元（据 tool-1-2）。Glassnode 数据显示，比特币近期在约 7.5 万美元附近交易，为 8 月以来最低收盘水平，现货 ETF 投资者持续撤资（据 tool-2-2）。

**「影响」** 据 Glassnode 分析，这轮资金流出可能与对冲基金退出有关，因此直接受影响的是持有美国现货比特币 ETF 份额的投资者，他们正面临约 25%的账面亏损。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/bitcoin-etf-worst-monthly-outflows/">US-listed Bitcoin ETFs face worst month of withdrawals since ...</a></li>
<li><a href="https://bitbo.io/news/glassnode-bitcoin-etf-outflows/">Glassnode : Bitcoin Slides to $75K as ETF Outflows Deepen</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#etf`, `#crypto markets`, `#fund flows`, `#glassnode`

---

<a id="item-finance-news-5"></a>
### [美联储理事鲍曼警告稳定币规则或无法在《GENIUS 法案》生效前完成](https://cointelegraph.com/news/feds-bowman-warns-stablecoin-rules-may-miss-genius-act-start-date?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

美联储理事鲍曼警告，美联储可能无法在《GENIUS 法案》2027 年 1 月 18 日生效前敲定稳定币相关规则；与此同时，另外三家美国监管机构表示其进度仍按计划推进。

rss · Cointelegraph \(加密市场\) · 12月1日 22:25

**「背景」** 《GENIUS 法案》为美国支付型稳定币建立联邦监管框架，将于 2027 年 1 月 18 日生效；届时发行方一般须先获批准，并维持至少 1 比 1 的合格流动资产储备、每月公布储备构成。美联储理事鲍曼此前在国会作证时称，美联储针对稳定币发行方的具体规则“接近完成”。

**「影响」** 若美联储的稳定币规则未能在 1 月 18 日前定稿，稳定币发行方和依赖其储备与合规安排的机构将面临联邦规则与已生效法律要求之间的衔接空档，具体影响取决于缺失规则的范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wolterskluwer.com/en/expert-insights/occ-finalizes-foundational-stablecoin-regulatory-framework-under-the-genius-act">OCC stablecoin rules under the GENIUS Act | Wolters Kluwer</a></li>
<li><a href="https://www.bairdaugustine.com/insights/genius-act-stablecoin-rules-effective-date-2027">GENIUS Act: Stablecoin Rules Take Effect January 18, 2027</a></li>
<li><a href="https://coinedition.com/fed-michelle-bowman-stablecoin-regulation-basel-iii-genius-act/">Fed&#x27;s Bowman Signals Strict New Rules for Stablecoin Issuers</a></li>
<li><a href="https://www.lw.com/en/insights/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us">The GENIUS Act of 2025 Stablecoin Legislation Adopted in the US</a></li>
<li><a href="https://www.daeryunlaw.com/us/practices/detail/stablecoin-regulation">Stablecoin Regulation : What the GENIUS Act Requires Now</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#GENIUS Act`, `#Federal Reserve`, `#US regulation`, `#crypto policy`

---

<a id="item-finance-news-6"></a>
### [Alpaca 获 FINRA 批准托管和清算代币化股票](https://www.theblock.co/news/regulation/2026-12-02-alpaca-finra-approval-custody-clear-tokenized-stocks-449510) ⭐️ 6.0/10

Alpaca 宣布获得美国金融业监管局（FINRA）批准，可为其券商合作伙伴托管和清算数字资产证券，包括代币化股票及其对应的底层股票。

rss · The Block \(加密市场\) · 12月2日 16:50

**「背景」** FINRA 是美国的证券行业自律监管机构，券商须经其批准才能开展清算等业务。此次获批的是 Alpaca Clearing 的持续会员申请，使其能在同一受监管的清算框架内同时托管代币化股票及其对应的底层股票。

**「影响」** 该批准使 Alpaca 能够为其券商合作伙伴托管并清算代币化股票及对应的底层股票，相关合作伙伴的客户由此可在同一券商体系内持有代币化股票。影响范围目前限于 Alpaca 及其合作券商，而非整个市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/">Alpaca Secures FINRA Approval for Digital Asset Securities</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/02/finra-approves-alpaca-clearing-to-custody-and-clear-tokenized-stocks/">FINRA Approves Alpaca Clearing to Custody and Clear Tokenized ...</a></li>
<li><a href="https://alpaca.markets/">Alpaca | Brokerage Platform &amp; Trading API</a></li>
<li><a href="https://www.wublockchain.xyz/articles/binance-us-stock-market-alpaca-tokenized-securities-bstocks-1824">Binance Enters the US Stock Market : Deconstructing Alpaca , the...</a></li>

</ul>
</details>

**标签**: `#tokenized securities`, `#FINRA regulation`, `#market infrastructure`, `#digital assets`, `#brokerage`

---

<a id="item-finance-news-7"></a>
### [FBI 警告：假冒欧洲风投瞄准美国初创企业窃取加密货币](https://www.theblock.co/news/regulation/2026-12-02-fbi-warns-fake-european-vcs-are-targeting-us-startups-in-crypto-theft-scheme-449026) ⭐️ 6.0/10

美国联邦调查局（FBI）警告，诈骗者冒充欧洲风险投资人，以洽谈投资为名，在数月谈判后要求创始人赴欧洲证明其持有加密货币，从而窃取美国初创企业的加密资产。

rss · The Block \(加密市场\) · 12月2日 14:55

**「背景」** 美国联邦调查局（FBI）称，诈骗者会冒充风险投资人，与创始人进行长达数月的谈判，随后要求身处欧洲的创始人证明自己持有加密货币。

**「影响」** 据 crypto.news 报道，诈骗者要求美国初创企业提供至少相当于拟议融资额 10% 的加密货币作为抵押，并安排在阿姆斯特丹和巴塞罗那会面。正在寻求欧洲融资的美国科技初创企业因此面临资金被盗风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crypto.news/fbi-fake-european-venture-capitalists-startup-scam/">FBI warns fake European venture capitalists are targeting US ...</a></li>

</ul>
</details>

**标签**: `#crypto fraud`, `#FBI warning`, `#venture capital`, `#startups`, `#cybersecurity`

---

<a id="item-finance-news-8"></a>
### [纽约法院采纳 Kalshi 提议，体育预测市场限 21 岁以上用户](https://www.theblock.co/news/regulation/2026-12-02-new-york-court-adopts-kalshi-age-limit-448999) ⭐️ 6.0/10

纽约一家法院采纳了 Kalshi 的提议，通过一项仅面向未来生效的部分限制令，将体育预测市场限制为 21 岁及以上用户使用；该命令不追溯既往交易，也未解决纽约州对该平台监管权的更广泛争议。法院定于 1 月 8 日就是否施加更广泛限制听取辩论。

rss · The Block \(加密市场\) · 12月2日 10:21

**「背景」** Kalshi 是总部位于纽约曼哈顿的预测市场平台，2021 年 7 月上线，体育相关合约占其 2025 年活动量的九成以上。纽约州此前已就体育博彩监管起诉 Kalshi，并寻求罚款等处罚，而本次临时限制令只约束未来的交易，法院定于 1 月 8 日再辩论是否施加更广泛限制。

**「影响」** 该命令仅适用于纽约用户未来的体育合约交易，因此目前 21 岁以下的纽约用户将无法再新开此类仓位；法院定于 1 月 8 日就更大范围的限制进行辩论，相关州监管争议仍未解决。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://cointelegraph.com/news/new-york-judge-bars-kalshi-from-offering-sports-contracts-to-under-21s">New York Judge Bars Under- 21 s From Kalshi Sports Markets</a></li>
<li><a href="https://globalgamblingnews.com/cftc-invokes-emergency-powers-in-kalshi-new-york-fight/">CFTC invokes emergency powers in Kalshi New York fight</a></li>
<li><a href="https://cointelegraph.com/news/new-york-judge-bars-kalshi-from-offering-sports-contracts-to-under-21s">New York Judge Bars Under-21s From Kalshi Sports Markets</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#regulation`, `#Kalshi`, `#New York`, `#sports betting`

---

<a id="item-finance-news-9"></a>
### [比特币 ETF 11 月净流出 62 亿美元，创月度纪录](https://www.theblock.co/newsletters/the-daily/2026-12-02-bitcoin-etfs-record-6-2-billion-outflows-november-fidelity-hyperliquid-fund-trust-more-crypto-news-448336) ⭐️ 6.0/10

据 The Block 简报，比特币 ETF 在 11 月合计净流出 62 亿美元，创下单月流出纪录；同期，富达（Fidelity）确认提交了 Hyperliquid Fund 信托的申请文件。

rss · The Block \(加密市场\) · 12月2日 05:11

**「背景」** 美国现货比特币 ETF 于 2024 年 1 月才开始交易，因此 11 月的净流出是该类产品成立以来单月最高纪录；据 SoSoValue 数据，此前纪录为 2026 年 6 月的 45.1 亿美元。

**「影响」** 若这一创纪录的月度流出得到确认，持有美国现货比特币 ETF 的投资者将直接承受资金撤离压力；此前已有数据显示，2026 年至 11 月初，该类基金全年净流入已转为负值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/markets/2026-12-01-spot-bitcoin-etfs-report-worst-month-on-record-november-447656">Spot bitcoin ETFs report worst month on record with $ 6 . 2 billion in...</a></li>
<li><a href="https://forklog.com/en/record-monthly-outflow-from-spot-bitcoin-etfs/">Record Monthly Outflow from Spot Bitcoin ETFs | ForkLog</a></li>
<li><a href="https://thebitjournal.com/bitcoin-etf-outflows-2026/">Bitcoin ETF outflows leave 2026 flows $502M negative</a></li>

</ul>
</details>

**标签**: `#bitcoin ETFs`, `#crypto markets`, `#fund flows`, `#Fidelity`, `#Hyperliquid`

---

<a id="item-finance-news-10"></a>
### [币安通过链上小额转账向数千比特币地址送达法院通知](https://www.theblock.co/news/regulation/2026-12-01-binance-dusts-thousands-bitcoin-addresses-court-orders-tied-6-4-billion-hack-448314) ⭐️ 6.0/10

据报道，币安律师正利用比特币链上的小额交易，向数千个与一起金额达 64 亿美元的 10 月黑客事件相关的地址送达法院法律通知；但法院命令本身无法直接转移被盗的加密货币。

rss · The Block \(加密市场\) · 12月1日 18:50

**「背景」** 据 The Block 报道，这些被联系的地址共持有 21,543 枚比特币（约合 16 亿美元），其中约 85% 集中在 19 个钱包中；阿布扎比全球市场法院于 11 月 18 日授权通过区块链送达法律文书，要求资产持有人在 14 天内交出被盗资金。

**「影响」** 这些通知指向阿布扎比法院的全球冻结令，涉及约 23,444 个比特币地址、约 13 亿美元比特币；但比特币的去中心化架构使法院无法直接划转被盗资产，追回仍依赖第三方中介配合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2026-12-01-binance-dusts-thousands-bitcoin-addresses-court-orders-tied-6-4-billion-hack-448314">Binance dusts thousands of bitcoin addresses with court ...</a></li>
<li><a href="https://www.gate.com/news/detail/binance-serves-court-orders-to-23444-hack-addresses-via-bitcoin-dust-26028454">Binance Serves Court Orders to 23,444 Hack Addresses via ...</a></li>
<li><a href="https://cryptoslate.com/binance-uses-bitcoin-itself-to-serve-north-korean-hackers-with-a-6-5-billion-court-order/">Binance uses Bitcoin itself to serve North Korean hackers ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4495343-binance-bitcoin-hack-recovery-court-notices/">Binance pursues recovery of hacked bitcoin with court-linked ...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#Binance`, `#hacks and exploits`, `#legal enforcement`, `#bitcoin`

---

<a id="item-finance-news-11"></a>
### [纽约时报：币安高管涉可疑转账，被美方标记后留任逾一年](https://decrypt.co/384377/binance-executive-moved-money-drug-traffickers-nyt) ⭐️ 6.0/10

据《纽约时报》报道，币安高管何塞·大卫·罗阿·桑塔纳（José David Roa Santana）与向“阿拉瓜火车”犯罪组织汇款的用户进行了数十万美元的交易，而美国当局标记其账户后，币安仍让他留任超过一年。币安为自身合规管控辩护，称已调查这些转账、限制了该高管的账户，并配合了执法部门。

rss · Decrypt \(加密市场\) · 12月1日 20:36

**「背景」** Tren de Aragua 是源自委内瑞拉的跨国犯罪组织，美国财政部已于 2024 年 7 月依据行政令对其施加制裁。据 CoinDesk 报道，此次报道发生在币安与美国当局达成 43 亿美元和解之后。

**「影响」** 此事可能加大美国监管机构对币安反洗钱管控的审查压力；币安此前已因违反美国反洗钱和制裁法律，于 2023 年与美方达成和解并支付 43 亿美元罚款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/tr/policy/2026/12/01/binance-executive-handled-funds-linked-to-drug-traffickers-after-usd4-3-billion-u-s-settlement">NYT : Binance , bir yöneticinin kartel bağlantılı para transferlerinden bir...</a></li>
<li><a href="https://home.treasury.gov/news/press-releases/jy2459">Treasury Sanctions Tren de Aragua as a Transnational Criminal ...</a></li>
<li><a href="https://home.treasury.gov/news/press-releases/jy1925">U.S. Treasury Announces Largest Settlements in History with ...</a></li>
<li><a href="https://cointelegraph.com/news/binance-timeline-settlement-us-government">Binance settles with US government: Timeline of enforcement ...</a></li>

</ul>
</details>

**标签**: `#crypto exchanges`, `#Binance`, `#financial crime compliance`, `#money laundering`, `#regulation`

---

<a id="item-finance-news-12"></a>
### [加拿大政府网络疑遭 AI 辅助网络攻击，确认数据被盗](https://decrypt.co/384367/canada-detects-ai-powered-cyberattacks-government-networks) ⭐️ 6.0/10

加拿大当局表示，政府网络检测到疑似由人工智能辅助的网络攻击，并已确认发生数据被盗；为修补安全漏洞，公共服务的临时关停也在考虑之中。

rss · Decrypt \(加密市场\) · 12月1日 19:36

**「背景」** 加拿大政府 11 月 30 日表示，过去数周在其网络中检测到未经授权的活动，疑似由恶意网络威胁行为者使用 AI 工具所致，并警告部分公共网站和服务可能被临时下线。

**「影响」** 加拿大政府警告，部分公共网站和服务可能被临时下线以修补漏洞，依赖这些在线政务服务的居民和企业可能面临短期中断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/canada-ai-cyberattack-6414f4539cba0da4da2fa724f6e36a37">Canada detects a suspected AI-assisted cyberattack | AP News</a></li>
<li><a href="https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html">Government of CanadaStatement from the Office of the Chief ...</a></li>
<li><a href="https://apnews.com/article/canada-ai-cyberattack-6414f4539cba0da4da2fa724f6e36a37">Canada detects a suspected AI-assisted cyberattack | AP News</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/01/canada-public-websites-warning-after-detecting-ai-cyber-attack">Canada warns some public websites may go offline after ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#government`, `#data breach`, `#AI`, `#Canada`

---

<a id="item-finance-news-13"></a>
### [法国监管机构：至少五分之一成年人接触过加密资产](https://cointelegraph.com/news/french-crypto-adoption-amf-study-2026?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

法国金融市场管理局（AMF）的调查显示，至少五分之一的法国成年人接触过加密资产，目前持有比例为 12%，且近四分之一的持有者报告曾遭遇欺诈。

rss · Cointelegraph \(加密市场\) · 12月2日 12:38

**「背景」** 法国金融市场管理局（AMF）是负责监管法国金融市场的机构，其职责包括保护储蓄和投资者。此次调查数据由该机构发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.amf-france.org/en">Autorité des marchés financiers ( AMF ): Protection of savings, Investors...</a></li>

</ul>
</details>

**标签**: `#crypto adoption`, `#France`, `#financial regulation`, `#consumer fraud`, `#survey data`

---

<a id="item-finance-news-14"></a>
### [Tether CEO 称约 30 亿美元投资已增值至逾 200 亿美元](https://www.theblock.co/newsletters/the-funding/2026-12-01-tether-ceo-paolo-ardoino-20-billion-investment-portfolio-whats-next-447630) ⭐️ 5.0/10

Tether 首席执行官 Paolo Ardoino 表示，公司投入的约 30 亿美元投资目前价值已超过 200 亿美元，并将人工智能列为明年的优先方向。上述数字和战略表述均来自 Ardoino 本人，报道未披露具体持仓和估值方法。

rss · The Block \(加密市场\) · 12月2日 02:19

**「背景」** Tether 是发行 USDT 稳定币的公司，其 CEO Paolo Ardoino 表示，公司约 30 亿美元的投资如今价值超过 200 亿美元，并将人工智能列为明年的优先方向。上述数字来自 Ardoino 本人的说法，未披露具体持仓与估值方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/profile/paolo-ardoino/">Paolo Ardoino</a></li>
<li><a href="https://coinmag.org/tag/paolo-ardoino">Paolo Ardoino , CEO of Tether and Crypto Advocate | COINMAG</a></li>

</ul>
</details>

**标签**: `#Tether`, `#crypto`, `#investment portfolio`, `#artificial intelligence`, `#company strategy`

---