---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 94 条内容中筛选出 23 条重要资讯。

---

**科技新闻**
1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [研究者披露零点击 AirDrop 攻击链：TLS 漏洞串联 iOS PDF 查看器漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-4) ⭐️ 7.0/10
5. [腾讯混元开源 Hy4.1 flash：220B MoE、1M 上下文](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [俄罗斯最大银行 Sberbank 在手机银行 App 上线比特币和以太坊交易](#item-finance-news-1) ⭐️ 6.0/10
2. [美国财政部敲定稳定币州级监管规则](#item-finance-news-2) ⭐️ 5.0/10
3. [韩国央行调查：逾七成受访银行和券商考虑稳定币业务](#item-finance-news-3) ⭐️ 4.0/10
4. [2026 年加密市场年度回顾：五大图表主题](#item-finance-news-4) ⭐️ 4.0/10
5. [SEC 工作人员为同一证券的传统股份与代币化股份并存打开通道](#item-finance-news-5) ⭐️ 4.0/10
6. [Ondo Finance 与瑞穗关联公司拟探索日本 ETF 代币化](#item-finance-news-6) ⭐️ 4.0/10
7. [Butter Network 智能合约遭攻击，损失约 320 万美元](#item-finance-news-7) ⭐️ 3.0/10
8. [比特币逼近 5 万美元，地缘紧张缓和但圣诞行情存风险](#item-finance-news-8) ⭐️ 3.0/10
9. [美中贸易休战延长六个月，比特币与亚洲股市小幅走高](#item-finance-news-9) ⭐️ 3.0/10
10. [新加坡与香港引领亚洲资产代币化](#item-finance-news-10) ⭐️ 3.0/10
11. [Solana 2026 年终回顾：升级与西联合作，但币价随大盘下跌](#item-finance-news-11) ⭐️ 3.0/10
12. [Cointelegraph 预告：今年加密资产被盗超 90 亿美元](#item-finance-news-12) ⭐️ 2.0/10
13. [Danny Ryan 称 AI 进展促使银行提前推进量子安全升级](#item-finance-news-13) ⭐️ 2.0/10
14. [报道称 XRP 与 SOL 领跑 2026 年山寨币 ETF 资金流入](#item-finance-news-14) ⭐️ 2.0/10
15. [亚洲加密监管进入成熟新阶段，稳定币成焦点](#item-finance-news-15) ⭐️ 2.0/10
16. [Cointelegraph 发布加密货币每日综述预告，未披露具体新闻](#item-finance-news-16) ⭐️ 1.0/10
17. [Decrypt 发布 2026 年 AI 大语言模型推荐榜单](#item-finance-news-17) ⭐️ 1.0/10
18. [Decrypt 盘点 2026 年加密与科技“十大离谱时刻”](#item-finance-news-18) ⭐️ 1.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 邮件列表的一份报告称，上游 anacron 自 2025 年 12 月起被植入后门，影响 2.3-46 至 2.3-53 版本。社区讨论指出，Debian 稳定版（trixie 为 2.3-43）不受影响，但 Ubuntu 26.10 和 Kali Linux 已发布受影响版本。该报告来自邮件列表，尚无完整技术披露。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于定期执行任务的系统工具，常被桌面和笔记本环境默认安装。据 oss-security 报告，审计 Debian 软件包时发现上游 anacron 2.3-46 至 2.3-53 存在后门，可让攻击者以 root 身份运行匹配特定 SHA-256 哈希的 4KB 载荷。

**「影响范围」** Debian 用户若未使用 testing 或 sid 则不受影响；Ubuntu 26.10 桌面版默认安装 anacron，27.04 每日构建和 Debian testing 的 live 镜像也包含该软件包，这些环境的用户需要检查并升级。

**「社区讨论」** 有评论者质疑为何如此大的改动会被合并进一个老旧稳定的软件包，怀疑审核流于形式；也有人指出后门从 /tmp 读取载荷，攻击者至少需要能写入文件，因此其目标可能只是本地提权。另有用户实测发现 anacron 会给文件添加邮件头，使文件大小超过 4096 字节，建议用 grep 搜索特定 Message-ID 来检测残留文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [研究者披露零点击 AirDrop 攻击链：TLS 漏洞串联 iOS PDF 查看器漏洞](https://calif.io/research/airdrop) ⭐️ 8.0/10

一名研究者公开了完整的零点击 AirDrop 攻击链，将 AirDrop 的 TLS 漏洞与 iOS PDF 查看器漏洞串联使用，使攻击者无需用户交互即可触发。研究者同时给出了缓解建议，并承认仍持有三个未公开的关键 iOS 漏洞（其中包括一个沙箱逃逸），但未说明是否已向 Apple 报告。该文属于单一研究者的披露，尚非独立验证的结论。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 该研究把 AirDrop 的 TLS 身份伪造与 iOS PDF 查看器漏洞串成五阶段利用链：TLS 缺陷让攻击设备冒充机主，AirDrop 因此接受并打开 PDF，最终走向内核代码执行。研究者同时指出，开启 Lockdown Mode 后设备不会自动接收文件而会先询问，但伪造身份仍然有效，请求可伪装成来自本机或联系人。

**「影响与应对」** 开启 Lockdown Mode 后，设备不会自动接收文件，而是先询问用户，因此可阻断零点击路径；但研究者指出伪造身份仍然有效，请求可能看起来来自用户自己的设备或联系人，所以仍需谨慎处理接收提示。

**「社区讨论」** 有评论者质疑 iOS 为何频繁出现此类 PDF 查看器漏洞，并认为该组件应被沙箱隔离；另一人指出 PDF 漏洞并非 iOS 独有，但与 AirDrop 漏洞组合后后果尤其严重。还有评论者关注研究者持有的三个关键 iOS 漏洞（含沙箱逃逸）是否已向 Apple 披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据路透社报道，荷兰一家法院已下令 Meta 停止在荷兰销售其智能眼镜。报道称，法院认为消费者日常佩戴 Meta 眼镜会让旁人不得不判断眼前看似普通的眼镜是否其实是 Meta 眼镜，并检查能否看到 LED 指示灯以确认自己是否正被拍摄。该报道未提供裁决的完整条款、生效时间或 Meta 是否上诉等细节。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 荷兰法院裁定，Meta 智能眼镜内置摄像头可能造成“大规模”隐私风险，因此下令立即停止在荷兰销售。该裁决针对的是 Meta 的智能眼镜产品，而非所有带摄像头的设备。

**「影响」** 若该命令维持，Meta 在荷兰的智能眼镜销售将中断，当地消费者短期内可能无法通过常规渠道购买该产品；但报道未说明禁令是否涵盖已售设备的继续使用，也未说明 Meta 的应对计划。

**「社区讨论」** 有评论者援引荷兰刑法第 139a–b 和 441b 条，认为在公共场所用隐蔽摄像头偷拍陌生人或仅录音本身已属违法，未经同意发布相关内容还会带来民事责任。另一名评论者则质疑，既然商店和路人早已普遍用摄像头或手机拍摄，为何只针对智能眼镜，并追问执法标准是否一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/">Meta ordered to halt sales of smart glasses in the Netherlands</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#smart glasses`, `#regulation`, `#Meta`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据 Hacker News 上的一篇报道，英伟达 CEO 黄仁勋表示公司现在将成为一家前沿 AI 模型公司。报道还提到，黄仁勋在谈及芯片控制时称，在存在疑问的环节，英伟达将“在整个供应链中保留对技术的所有权”，并“与其说是出售产品，不如说是出租产品”。该报道未提供更多技术细节，相关说法也未获独立证实。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** Nvidia 此前已通过 Nemotron 系列开放权重模型进入模型开发领域；据 12 月 1 日的报道，其发布了包括 Nemotron 4 在内的新模型，定位为面向编程和智能体的前沿模型。此次黄仁勋的表态将这一方向提升为公司的整体定位，并同时提出在存在疑问的场景下以租赁而非销售方式提供芯片。

**「对客户与部署的影响」** 若英伟达真的进入前沿模型开发，它将与 OpenAI、Anthropic 等现有客户形成直接竞争；评论者指出，这些模型公司也在寻求自研芯片或采用其他供应商的算力，以降低对英伟达的依赖。对于机器人等场景，评论者认为工厂更可能要求本地推理硬件，以满足延迟、安全和断网连续性要求，而不是完全依赖云端。

**「社区讨论」** 有评论者认为，英伟达此举会让 OpenAI 和 Anthropic 面临更多竞争，但也意味着它要与自己的客户竞争，并援引 3dfx 的结局作为警示；另一些人则指出，OpenAI、Anthropic 等公司可能自研 GPU 和 ASIC，这或许是英伟达不得不转向的原因。关于机器人场景，有评论者认为工厂内运行大量机器人时，出于延迟、安全和断网连续性考虑，推理硬件需要部署在本地，而非依赖云端。还有评论者认为，成为前沿 AI 公司的最大障碍是人才，而英伟达未必具备 OpenAI 和 Anthropic 所吸引的那类研究人员。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html">Nvidia announces Nemotron 4 open models with Huang back as CEO</a></li>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://www.linkedin.com/posts/karinataveras_anthropic-to-use-googles-ai-chips-worth-activity-7387384542984110080-Vium">Anthropic Secures Access to Google&#x27;s AI Chips | LinkedIn</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI industry`, `#business strategy`, `#hardware`, `#robotics`

---

<a id="item-tech-news-5"></a>
### [腾讯混元开源 Hy4.1 flash：220B MoE、1M 上下文](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，主打性价比，重点补强办公、前端开发和电脑操作能力。该模型为总参数 2200 亿、每 token 仅激活 120 亿的 MoE 架构，支持图文输入和 100 万 token 上下文；官方称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平。旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。上述性能数据来自腾讯方面，尚无独立评测或模型卡链接可供核实。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 是腾讯混元 Hy 系列中面向高性价比场景的模型，采用混合专家（MoE）架构，每个 token 仅激活部分参数。此次发布在保持 Hy4 flash 的 2200 亿总参数、约 120 亿激活参数和 100 万 token 上下文窗口的基础上，重点提升办公、前端开发与电脑操作任务表现，并开放模型权重。

**「对使用者的影响」** 对需要长上下文和电脑操作代理的开发者而言，Hy4.1 flash 以与 Hy4 flash 相同的价格提供 100 万 token 上下文和图文输入，可作为现有 Hy4 flash 部署的替换选项；但 74.9% 的 OSWorld 2.1 成功率目前仅为厂商自报，实际选型前应自行复测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent - Hunyuan / Hy 4 . 1 - flash · GitHub</a></li>
<li><a href="https://mmlong818.github.io/ai-pulse/articles/tencent-hy41-flash-open-weights.html">Tencent open - sources Hy 4 . 1 Flash for faster agent work — Uncle...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#LLM`, `#MoE`, `#computer-use agents`, `#Tencent Hunyuan`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [俄罗斯最大银行 Sberbank 在手机银行 App 上线比特币和以太坊交易](https://cointelegraph.com/news/russia-sberbank-bitcoin-trading-live?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

俄罗斯最大银行 Sberbank 已在其手机银行 App 中推出比特币和以太坊交易，此前自 12 月初以来该行已收到超过 4 万份加密钱包申请。

rss · Cointelegraph \(加密市场\) · 12月24日 12:24

**「背景」** Sberbank 于 2026 年 11 月 30 日在 Sberbank Online 应用内开放加密钱包，此前已获俄罗斯央行批准，并计划于 12 月 1 日推出比特币、以太币和 USDT 交易。

**「影响」** 俄罗斯储户现在可以直接在 Sberbank 的银行应用内买卖比特币和以太币，无需再通过独立的加密货币交易所；该行称自 12 月初以来已收到超过 4 万份加密钱包申请。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://genfinity.io/2026/11/30/sberbank-crypto-wallet-mobile-app-bitcoin-ethereum-usdt/">Sberbank Crypto Wallet Puts Bitcoin , Ethereum, and... - Genfinity</a></li>
<li><a href="https://coinalertnews.com/news/2026/10/13/sberbank-russia-crypto-trading-approval">Sberbank Wins Bank of Russia Approval to Launch Bitcoin and...</a></li>

</ul>
</details>

**标签**: `#crypto`, `#banking`, `#Russia`, `#Sberbank`, `#digital assets`

---

<a id="item-finance-news-2"></a>
### [美国财政部敲定稳定币州级监管规则](https://cointelegraph.com/news/treasurys-genius-act-rule-stablecoin-issuers-10b-state-oversight?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

美国财政部已敲定规则，允许符合条件的州牌照稳定币发行方在联邦监管机构审查州级监管框架期间继续运营，最长可达 12 个月。

rss · Cointelegraph \(加密市场\) · 12月24日 10:56

**「背景」** 美国财政部此次发布的是《GENIUS Act》的最终规则，该法案旨在让稳定币发行方选择联邦或州级监管路径，并为现有业务提供平稳过渡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://home.treasury.gov/news/press-releases/sb0721/">Treasury Issues GENIUS Act Final Rule Providing Clarity for ...</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#Treasury`, `#regulation`, `#state oversight`, `#crypto`

---

<a id="item-finance-news-3"></a>
### [韩国央行调查：逾七成受访银行和券商考虑稳定币业务](https://cointelegraph.com/news/over-70-of-surveyed-korean-banks-brokers-eye-stablecoin-deals?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，韩国央行一项调查显示，超过 70%的受访韩国银行和券商正在考虑开展稳定币相关业务，约 40%的受访者计划增加对加密货币交易所的股权投资。

rss · Cointelegraph \(加密市场\) · 12月24日 04:27

**「背景」** 韩国央行 11 月对 18 家银行和 13 家主要证券公司进行了调查，了解金融业在托管、交易所投资、代币化证券和稳定币等领域的准备情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:0f8f4416a094b:0-over-70-of-surveyed-korean-banks-brokers-eye-stablecoin-deals/">Over 70% of surveyed Korean banks , brokers eye stablecoin deals</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#South Korea`, `#banking`, `#crypto exchanges`, `#survey`

---

<a id="item-finance-news-4"></a>
### [2026 年加密市场年度回顾：五大图表主题](https://www.theblock.co/news/markets/2026-12-24-the-year-in-data-5-charts-that-show-how-crypto-changed-in-2026-447672) ⭐️ 4.0/10

The Block 发布了一篇 2026 年加密市场年度回顾文章，称将通过五张图表展示 ETF 资金流出、稳定币增长停滞、预测市场创纪录以及企业金库等变化，但所提供的内容仅有标题和一句导语，未包含任何具体数据、对比或基准。

rss · The Block \(加密市场\) · 12月24日 20:01

**「背景」** 此前有报道称，2026 年 11 月加密市场出现明显回调，美国现货比特币 ETF 当月录得创纪录的月度净流出，同时以 DAT（数字资产财库）股票溢价交易的公司财库模式也出现逆转，部分公司转为折价并出售资产或回购股票。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://uk.finance.yahoo.com/news/etf-outflows-stablecoin-flows-dat-210000065.html">ETF Outflows , Stablecoin Flows and DAT Reversals Signal Crypto ...</a></li>
<li><a href="https://www.gate.com/blog/bitcoin-pullback-etf-outflows-stablecoin-capital-reallocation">Bitcoin Pullback and ETF Outflows : How Stablecoin ... | Gate Blog</a></li>

</ul>
</details>

**标签**: `#crypto`, `#ETFs`, `#stablecoins`, `#prediction markets`, `#corporate treasuries`

---

<a id="item-finance-news-5"></a>
### [SEC 工作人员为同一证券的传统股份与代币化股份并存打开通道](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-24-one-token-third-of-tokenized-commodities-456598) ⭐️ 4.0/10

据报道，SEC 工作人员于 12 月 15 日发出首封函件，允许 WisdomTree 在同一只 ETF 内同时提供传统股份和代币化股份，投资者可在两种形式之间自由转换。

rss · The Block \(加密市场\) · 12月24日 17:00

**「背景」** 美国证券交易委员会（SEC）投资管理部工作人员于 2026 年 12 月 15 日发出不采取执法行动函，表示不会就 WisdomTree 500 Digital ETF 拟议的运营方式建议 SEC 采取执法行动，从而为同一只 ETF 同时提供传统份额与代币化份额、并允许投资者在两种形式间转换铺平了道路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526">SEC.gov | WisdomTree Digital Management, Inc. – Tokenized ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/15/wisdomtree-tokenized-etf-sec-no-action-letter.html">WisdomTree receives SEC no-action for tokenized core stock ...</a></li>
<li><a href="https://www.sec.gov/files/investment/no-action/wisdomtree-digital-management-inc-tokenized-exchange-traded-funds-incoming-letter-121526.pdf">Re: WisdomTree Digital Management, Inc. Tokenized Exchange ...</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#SEC regulation`, `#ETFs`, `#digital assets`

---

<a id="item-finance-news-6"></a>
### [Ondo Finance 与瑞穗关联公司拟探索日本 ETF 代币化](https://www.theblock.co/news/business/2026-12-24-ondo-finance-mizuho-mou-456681) ⭐️ 4.0/10

Ondo Finance 与瑞穗金融集团旗下关联公司签署谅解备忘录，将探索把日本交易所交易基金（ETF）代币化；该协议目前仅为探索性安排，未披露交易条款或时间表。

rss · The Block \(加密市场\) · 12月24日 08:25

**「背景」** 今年 7 月，Ondo Finance 与 SBI Holdings 宣布建立战略合作，计划通过 Ondo Global Markets 将日本股票代币化，并使用 SBI 的日元稳定币进行链上结算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.msn.com/en-us/money/other/ondo-finance-partners-with-sbi-holdings-to-tokenize-japanese-equities/ar-AA283hKu">Ondo Finance partners with SBI Holdings to tokenize Japanese ...</a></li>
<li><a href="https://www.tradingview.com/news/coinpedia:7d49d154c094b:0-sbi-group-partners-with-ondo-to-bring-japanese-real-world-assets-onchain/">SBI Group Partners With Ondo to Bring Japanese Real World Assets...</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#Japanese ETFs`, `#Ondo Finance`, `#Mizuho`, `#partnerships`

---

<a id="item-finance-news-7"></a>
### [Butter Network 智能合约遭攻击，损失约 320 万美元](https://cointelegraph.com/news/butter-network-urges-users-to-revoke-token-approvals-as-exploit-losses-top-3-million?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Butter Network 警告用户撤销代币授权，此前一起智能合约漏洞攻击从加密钱包中盗走约 320 万美元。

rss · Cointelegraph \(加密市场\) · 12月24日 17:31

**「背景」** 区块链安全公司 Blockaid 估计，此次跨链协议 Butter Network 的智能合约漏洞造成近 320 万美元损失，并建议用户立即撤销对 Router V3 的授权、在漏洞修复前避免使用该服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:c3b6e33ba094b:0-butter-network-urges-users-to-revoke-token-approvals-as-exploit-losses-top-3-million/">Butter Network urges users to revoke token approvals as exploit ...</a></li>
<li><a href="https://news.dropstab.com/latest/25347-about-usd2-8-million-stolen-from-butter-network-users">About $2.8 million stolen from Butter Network users | DropsTab News</a></li>

</ul>
</details>

**标签**: `#crypto exploit`, `#smart contracts`, `#DeFi security`, `#digital assets`

---

<a id="item-finance-news-8"></a>
### [比特币逼近 5 万美元，地缘紧张缓和但圣诞行情存风险](https://cointelegraph.com/markets/bitcoin-nears-50k-as-global-tensions-ease-but-christmas-rally-faces-risks?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

据 Cointelegraph 报道，随着地缘政治紧张局势缓和，比特币价格走高并逼近 5 万美元；但报道同时指出，圣诞假期交易清淡以及 ETF 需求疲弱，可能令其复苏面临风险。

rss · Cointelegraph \(加密市场\) · 12月24日 16:26

**「背景」** 此前有报道称，加密货币市场因清算、ETF 资金流出和地缘政治紧张而下跌，其中现货比特币 ETF 在周一录得超过 3.26 亿美元的资金流出，为连续第二日净流出。

**「影响」** 美国现货比特币 ETF 在 2026 年 12 月截至 22 日净流出 20 亿美元，显示机构资金仍在撤离，这可能削弱比特币在假期交易清淡期间的反弹力度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptaper.com/crypto-market-dips-as-liquidations-etf-outflows-and-geopolitical-tensions-weigh-on-sentiment/">Crypto Market Dips as Liquidations, ETF Outflows, and Geopolitical ...</a></li>
<li><a href="https://btc-pulse.com/bitcoin/bitcoin-etf-flows-december-2026/">Bitcoin ETF Flows December 2026: $2B Out, Daily by Fund</a></li>
<li><a href="https://www.tftc.io/bitcoin-etf-flows/december-2026">Bitcoin ETF Flows December 2026: Latest Daily Data · TFTC</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#cryptocurrency markets`, `#ETF demand`, `#geopolitical risk`

---

<a id="item-finance-news-9"></a>
### [美中贸易休战延长六个月，比特币与亚洲股市小幅走高](https://cointelegraph.com/markets/bitcoin-asian-stocks-christmas-cheer-us-china-trade-truce?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

在美国与中国将贸易休战延长六个月、缓解新一轮关税上调担忧后，比特币和亚洲股市小幅上涨。

rss · Cointelegraph \(加密市场\) · 12月24日 09:08

**「背景」** 美中此前达成的釜山贸易协议维持较低关税并放宽部分出口限制，原定到期日临近；据路透社报道，双方此次将协议延长六个月至 2027 年 7 月 10 日，而此前一次延长仅为两个月。

**「影响」** 中美将贸易休战延长六个月，缓解了市场对关税再度上调的担忧，比特币和亚洲股市随之小幅走高；据 TradingView 报道，比特币在截至周四 UTC 时间 7:00 的 24 小时内上涨 0.9%至 47,595 美元，但月度跌幅仍略超 21%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/us-china-agree-6-month-extension-busan-trade-pact-2026-12-23/">US, China agree to extend trade truce for six months despite ...</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another six months</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:4a3fcec9b094b:0-bitcoin-asian-stocks-find-christmas-cheer-in-us-china-trade-truce/">Bitcoin , Asian stocks find Christmas cheer in US - China trade truce</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#Bitcoin`, `#Asian equities`, `#tariffs`

---

<a id="item-finance-news-10"></a>
### [新加坡与香港引领亚洲资产代币化](https://www.theblock.co/news/regulation/2026-12-24-asias-tokenization-push-2026-455761) ⭐️ 3.0/10

据 The Block 报道，新加坡和香港在 2026 年引领了亚洲将现实世界资产代币化并建设相关基础设施的努力；该报道未提供具体数据、项目名称或监管措施。

rss · The Block \(加密市场\) · 12月25日 02:01

**「背景」** 新加坡金融管理局的 Project Guardian 是监管机构与金融业合作推进资产代币化的项目，旨在提升金融市场流动性与效率（tool-1-1）；香港金管局则于 2025 年 11 月启动 Project Ensemble 的试点阶段 Ensemble TX，在受控环境中测试代币化存款与数字资产的真实价值交易（tool-1-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mas.gov.sg/schemes-and-initiatives/project-guardian">GUARDIAN - Monetary Authority of Singapore</a></li>
<li><a href="https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251113-3/">Hong Kong Monetary Authority - HKMA announces the new phase ...</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#Singapore`, `#Hong Kong`, `#digital assets`, `#regulation`

---

<a id="item-finance-news-11"></a>
### [Solana 2026 年终回顾：升级与西联合作，但币价随大盘下跌](https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market) ⭐️ 3.0/10

Decrypt 的年终回顾称，Solana 在 2026 年完成了其历史上规模最大的一次升级，并与西联汇款（Western Union）达成合作，但 SOL 代币价格仍随整体市场下跌。该报道未给出升级的具体内容、合作细节或价格数据。

rss · Decrypt \(加密市场\) · 12月24日 14:01

**「背景」** 西联汇款于 2026 年 5 月 4 日宣布推出以美元计价的支付稳定币 USDPT，由美国首家受联邦监管的加密银行 Anchorage Digital Bank N.A.发行，并建立在 Solana 区块链上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ir.westernunion.com/news/archived-press-releases/press-release-details/2026/Western-Union-Launches-USDPT-on-Solana-Advancing-Regulated-Digital-Infrastructure-for-Global-Payments/default.aspx">Western Union Launches USDPT on Solana Advancing Regulated ...</a></li>

</ul>
</details>

**标签**: `#Solana`, `#crypto markets`, `#blockchain upgrades`, `#partnerships`

---

<a id="item-finance-news-12"></a>
### [Cointelegraph 预告：今年加密资产被盗超 90 亿美元](https://cointelegraph.com/magazine/6-of-the-biggest-crypto-security-questions-this-year?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Cointelegraph 杂志发布预告，称今年有超过 90 亿美元的加密资产被盗，并表示将就 2027 年前投资者关心的安全问题采访安全专家；该数字未注明来源、统计口径或对比基准。

rss · Cointelegraph \(加密市场\) · 12月25日 01:49

**「背景」** Chainalysis 的数据显示，2024 年加密货币被盗资金约为 22 亿美元，较 2023 年增长约 21%，黑客事件数量从 282 起增至 303 起。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.chainalysis.com/blog/crypto-hacking-stolen-funds-2025/">$2.2 Billion Stolen in Crypto in 2024 but Hacked Volumes Stagnate</a></li>

</ul>
</details>

**标签**: `#crypto security`, `#crypto theft`, `#digital assets`, `#listicle teaser`

---

<a id="item-finance-news-13"></a>
### [Danny Ryan 称 AI 进展促使银行提前推进量子安全升级](https://cointelegraph.com/magazine/ai-advances-banks-quantum-security-plans-2027-fast-track-danny-ryan?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Etherealize 联合创始人 Danny Ryan 表示，AI 的进展正推动银行比预期提前数年升级安全系统；该报道未提供具体银行、时间表或数据支持。

rss · Cointelegraph \(加密市场\) · 12月24日 18:00

**「背景」** 据 Cointelegraph 报道，Etherealize 联合创始人 Danny Ryan 称，银行正把量子安全升级提前到 2027 年，而此前 G7 路线图的目标是 2030–2032 年（tool-1-3）。美国国家标准与技术研究院（NIST）已于 2024 年敲定三项后量子算法标准，并建议在 2030 年前完成迁移、2035 年前淘汰部分现有算法（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.htx.com/ur-pk/news/ai-advances-put-banks-quantum-security-plans-on-a-2027-fast-v5pZ4qba/">AI advances put banks’ quantum security plans on a 2027 fast ...</a></li>
<li><a href="https://www.bcg.com/publications/2026/ai-accelerates-post-quantum-cryptography-migration">Post-Quantum Cryptography Migration in 2027 | BCG</a></li>

</ul>
</details>

**标签**: `#quantum security`, `#banking`, `#AI`, `#opinion`, `#unsupported claim`

---

<a id="item-finance-news-14"></a>
### [报道称 XRP 与 SOL 领跑 2026 年山寨币 ETF 资金流入](https://www.theblock.co/news/markets/2026-12-24-xrp-sol-dominate-altcoin-etf-flows-2026-zec-hype-emerge-new-contenders-448117) ⭐️ 2.0/10

The Block 报道称，2026 年 XRP 和 SOL 在山寨币 ETF 资金流入中居前，ZEC 和 HYPE 成为新的竞争者，但报道未提供具体流入金额、对比基准或数据来源。

rss · The Block \(加密市场\) · 12月24日 17:01

**「背景」** 据 KuCoin 援引的报道，现货 XRP 和 Solana ETF 自推出以来分别累计吸引约 17.6 亿美元和 14 亿美元净流入，其中 XRP ETF 在 2026 年净流入约 6.15 亿美元，继续领跑山寨币 ETF 市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/xrp-sol-lead-2026-altcoin-etf-inflows-zec-hype-emerge-as-new-contenders">XRP, SOL Lead 2026 Altcoin ETF Inflows, ZEC, HYPE Emerge as ...</a></li>

</ul>
</details>

**标签**: `#crypto ETFs`, `#altcoins`, `#XRP`, `#Solana`, `#fund flows`

---

<a id="item-finance-news-15"></a>
### [亚洲加密监管进入成熟新阶段，稳定币成焦点](https://www.theblock.co/news/regulation/2026-12-24-asias-crypto-regulation-enters-new-phase-of-maturity-in-2026-as-stablecoins-take-center-stage-455121) ⭐️ 2.0/10

据 The Block 报道，专家称亚洲主要市场的监管进展为更广泛的机构采用铺平了道路，并预计稳定币将在 2026 年占据主导地位；报道未点名具体专家、司法辖区或规则。

rss · The Block \(加密市场\) · 12月24日 14:01

**「背景」** 稳定币是一种旨在与特定资产或一篮子资产保持稳定价值的加密货币。该报道仅援引未具名专家称，亚洲主要市场的监管进展为更广泛的机构采用铺平了道路，但未给出具体司法辖区、规则或数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Stablecoin">Stablecoin - Wikipedia</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#stablecoins`, `#Asia`, `#institutional adoption`

---

<a id="item-finance-news-16"></a>
### [Cointelegraph 发布加密货币每日综述预告，未披露具体新闻](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph 发布了一篇加密货币每日综述的预告，称将涵盖比特币价格、区块链、DeFi、Web3 和加密监管的最新动态，但所提供的内容中没有具体事件、数据或来源。

rss · Cointelegraph \(加密市场\) · 12月24日 13:25

**「背景」** 该条目属于每日综述的导语式内容，仅说明报道范围，未包含可供评估的实质信息。

**标签**: `#crypto`, `#bitcoin`, `#defi`, `#crypto regulation`, `#content teaser`

---

<a id="item-finance-news-17"></a>
### [Decrypt 发布 2026 年 AI 大语言模型推荐榜单](https://decrypt.co/385403/best-ai-large-language-models-2026) ⭐️ 1.0/10

科技媒体 Decrypt 发布了一份 2026 年 AI 大语言模型推荐榜单，称这些是其在自然语言开发应用、小说写作和运行自主智能体等场景中的“最爱”模型，并包含价格更亲民及无审查的替代选项。该内容为编辑主观推荐，未提供具体价格、性能数据或对比基准。

rss · Decrypt \(加密市场\) · 12月24日 18:01

**「背景」** 此类榜单通常由媒体编辑根据使用体验挑选模型，属于消费级软件推荐，而非公司业绩或市场数据报道。

**标签**: `#AI models`, `#product roundup`, `#technology`, `#consumer software`

---

<a id="item-finance-news-18"></a>
### [Decrypt 盘点 2026 年加密与科技“十大离谱时刻”](https://decrypt.co/385282/top-10-wtf-moments-crypto-tech-2026) ⭐️ 1.0/10

Decrypt 发布年度盘点预告，称 2026 年加密与科技领域出现“十大离谱时刻”，其中包括一场震动华尔街的国际丑闻、AI 智能体“信教”，以及一笔 430 亿美元的比特币赠送。该文为年度回顾类推广内容，未提供具体日期、来源或可核实细节。

rss · Decrypt \(加密市场\) · 12月24日 16:01

**「背景」** 此类年终盘点通常在年末发布，以吸引读者回顾全年热点，但本文目前仅给出标题式预告，未展开任何事件的经过或数据。

**标签**: `#crypto`, `#technology`, `#listicle`, `#year-in-review`, `#noise`

---