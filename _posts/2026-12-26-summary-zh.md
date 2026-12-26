---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 71 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 软件包被植入后门](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：新增模型、硬件后端与 KV 缓存优化](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0：Rust 重写版发布，社区质疑匿名性与安装行为](#item-tech-news-3) ⭐️ 7.0/10
4. [《Grug Brained Developer》：把复杂度当作软件工程的头号敌人](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [Coinbase 确认圣诞节发生漏洞利用，称用户资金安全](#item-finance-news-1) ⭐️ 5.0/10
2. [Lido 运营商 Launchnodes 因安全漏洞退出以太坊验证者](#item-finance-news-2) ⭐️ 4.0/10
3. [比特币触及 5 万美元，Glassnode 警告底部或未出现](#item-finance-news-3) ⭐️ 3.0/10
4. [美国现货比特币 ETF 圣诞前夜净流入 2.82 亿美元](#item-finance-news-4) ⭐️ 3.0/10
5. [加密资产储备公司 2026 年：增持与市值缩水并存](#item-finance-news-5) ⭐️ 3.0/10
6. [比特币走向主流，还能保持革命性吗？](#item-finance-news-6) ⭐️ 2.0/10
7. [The Block 盘点 2026 年加密行业十二大事件](#item-finance-news-7) ⭐️ 2.0/10
8. [2026 年 AI 安全回顾：AI 开始自主入侵系统](#item-finance-news-8) ⭐️ 2.0/10
9. [狗狗币 2026 年回顾：获监管与机构背书，价格仍低于 5 美分](#item-finance-news-9) ⭐️ 2.0/10
10. [Cointelegraph 发布加密货币每日新闻汇总预告](#item-finance-news-10) ⭐️ 1.0/10
11. [Decrypt 盘点 2026 年最受热炒的加密项目](#item-finance-news-11) ⭐️ 1.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 软件包被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队称，在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行一个 4 KB 的载荷。团队表示后门自 2025 年 12 月起存在，藏在一项错误修复代码中，载荷内容未知，推测用于加载更多代码。团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 上用于补跑系统关机期间错过的定时任务的工具，通常以 root 权限运行，因此其软件包一旦被篡改，影响范围会超出普通用户程序。据外部报道，谷歌安全研究员 Charlie Schaezlein 在 oss-security 邮件列表中披露了这处改动，并称其最初出现于 2025 年 12 月，随 2.3-46 至 2.3-53 版本发布。

**「影响」** 使用受影响版本 anacron 的 Debian 系统可能面临以 root 权限执行代码的风险，用户和下游发行版应核查所装版本并关注 Debian 的后续处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#debian`, `#linux`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：新增模型、硬件后端与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含 1,055 次提交和 427 名贡献者（其中 107 名新贡献者）。该版本新增 Qwen4 MoE、Amazon-FMR Ergo、Molmo3、Cohere Transcribe 2.0 等模型与多模态支持，并扩展 NVIDIA、AMD ROCm、Intel XPU 和 CPU 后端。引擎侧加入 Hopper SM90 原生 FP8-KV 注意力、NVFP4 KV 缓存、\`--attention-backend CAKE\` 以及多种投机解码改进。发布提供 CUDA 13.2、ROCm 10.1、XPU 和 CPU 的 wheel 与 Docker 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是用于大语言模型推理与服务的开源框架，其发布说明按模型支持、注意力与 KV 缓存、投机解码、硬件后端和打包构建等模块组织变更。此次版本延续了多硬件后端和 KV 缓存优化的方向，并新增 Rust 前端对 Anthropic \`/v1/messages\`、\`/v1/responses/render\` 等接口的支持。

**「影响」** 使用 NVIDIA Hopper、AMD ROCm、Intel XPU 或 CPU 部署的团队需要按目标平台选择对应的 wheel 或 Docker 镜像；ROCm 10.1 镜像已升级到 PyTorch 2.14，XPU 安装需使用新的 wheel 索引。依赖旧版 \`oss-harmony\` 渲染器或 \`gptq\_gemm\`/\`ExllamaLinearKernel\` 的集成应检查兼容性，因为发布说明称这些组件已被替换或移除。

**标签**: `#vllm`, `#llm-serving`, `#inference`, `#kv-cache`, `#multimodal`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0：Rust 重写版发布，社区质疑匿名性与安装行为](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，这是对长期运行的 Freenet 项目的 Rust 重写版本。据社区评论，原项目数年前更名为 Hyphanet，而名为 Locutus 的项目改用 Freenet 名称，两者据称由同一人 Ian Clarke 发起，旧版用 Java 实现、新版用 Rust 重写。所给材料未提供发布说明中的具体技术细节，社区讨论则集中在该版本是否提供强匿名性，以及安装后难以彻底停止或卸载的问题。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「项目沿革」** Freenet 最初由 Ian Clarke 设计并主导开发，后来这一项目更名为 Hyphanet；据社区评论，另一个名为 Locutus 的项目随后改用了 Freenet 这一名称。评论还指出，两者实现的是同一类功能，但旧版使用 Java，而此次发布的 1.0 是 Rust 重写版本。

**「社区讨论」** 有评论者认为，如果 Freenet 不能提供强匿名性，它相对于其运行所依赖的“真实”互联网就几乎没有独特价值，并称匿名性同时带来有害内容和真正的言论自由。另有用户报告，执行 \`freenet service uninstall\` 并关闭 Mac 应用后服务仍在运行，最终需要手动删除 root 所有的符号链接，认为当前版本过于侵入。还有评论指出，今天的 Freenet 与早期项目并非同一实现，并提到其基于 WebAssembly，但各平台自定义 ABI 使工具链难以自动支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ian_Clarke_%28computer_scientist%29">Ian Clarke (computer scientist) - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>

</ul>
</details>

**标签**: `#freenet`, `#decentralized-networks`, `#anonymity`, `#rust`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [《Grug Brained Developer》：把复杂度当作软件工程的头号敌人](https://grugbrain.dev/) ⭐️ 7.0/10

《The Grug Brained Developer》是一篇以“grug”式原始人语言写成的幽默文章，但核心论点相当严肃：复杂度是软件工程的首要敌人，作者据此给出了一系列保持代码简单、可维护的实用启发式原则。文章属于观点性论述，而非新的技术成果或实测数据，其价值在于把工程判断中的取舍讲得具体可操作。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 这篇文章最初发表于 2022 年，长期在开发者社区中被反复引用和讨论，常被当作关于抽象与简单性取舍的入门读物。它讨论的问题——何时该引入抽象、何时该保持直白——是软件设计中的经典张力，而非某个具体产品或版本的变化。

**「实际影响」** 对团队而言，这类原则的直接影响体现在代码评审和新人上手：评论者建议初级工程师在写代码时就设想五年后接手维护的人，从而倾向于写得更简单、更显式。

**「社区讨论」** 有评论者认同“复杂度非常非常糟糕”和“表达复杂度原则”，并主张在毫秒级性能不关键的场景下牺牲效率换取可读性；也有人提出反驳，认为许多“意大利面条式”代码库恰恰是太多直白的增量改动层层叠加的结果，问题在于抽象和架构不足而非过度抽象。另有评论认为这篇文章是初级程序员入职时最该先读的内容。

**标签**: `#software engineering`, `#complexity`, `#maintainability`, `#programming practices`, `#community discussion`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 确认圣诞节发生漏洞利用，称用户资金安全](https://cointelegraph.com/news/coinbase-christmas-day-exploit-user-funds-safe?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Coinbase 确认，一个存款处理漏洞导致公司自有资金被盗，但表示攻击者未进入其系统或客户账户，用户资金未受影响。

rss · Cointelegraph \(加密市场\) · 12月25日 13:31

**「背景」** Coinbase 是主要加密货币交易所，此次事件发生在圣诞节，报道未披露损失金额或修复细节。

**标签**: `#crypto exchange`, `#security breach`, `#Coinbase`, `#corporate losses`

---

<a id="item-finance-news-2"></a>
### [Lido 运营商 Launchnodes 因安全漏洞退出以太坊验证者](https://cointelegraph.com/news/lido-operator-launchnodes-exit-ethereum-validators-security-breach?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Lido 的以太坊质押运营商 Launchnodes 在发生安全漏洞后宣布退出以太坊验证者业务；一项链上分析估计，持有价值 2.89 亿美元以太币的验证者在 Lido 披露该事件前两天已停止履行职责。

rss · Cointelegraph \(加密市场\) · 12月25日 21:50

**「背景」** Launchnodes 是 Lido 的以太坊质押节点运营商之一，此次安全事件后已开始退出其运营的全部验证者，Lido 预计大部分受影响的以太币将在约 20 天内转移至其他运营商。

**「影响」** 据区块链浏览器 Blockchair 数据，Lido 正将约 185,305 枚 ETH（约 2.89 亿美元）从 Launchnodes 运营的验证节点转移至其他质押运营商，相关质押者需关注节点迁移期间的收益与提款安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.htx.com/news/lido-operator-launchnodes-to-exit-ethereum-validators-follow-gKq9vyAx/">Lido operator Launchnodes to exit Ethereum validators ...</a></li>
<li><a href="https://crypto.news/launchnodes-validator-exits-lido-security-breach/">Launchnodes validator exits could take 20 days after breach</a></li>
<li><a href="https://blockchair.com/ethereum">Ethereum Explorer</a></li>

</ul>
</details>

**标签**: `#crypto`, `#security breach`, `#Ethereum staking`, `#Lido`, `#digital assets`

---

<a id="item-finance-news-3"></a>
### [比特币触及 5 万美元，Glassnode 警告底部或未出现](https://cointelegraph.com/markets/bitcoin-taps-50k-glassnode-warns-market-bottom-may-not-be-in?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

比特币在圣诞节当天升至 5 万美元，为 12 月 10 日以来最高水平；Glassnode 警告称，历史市场模式显示，在大幅抛售后，比特币在未来三个月仍可能再创新低。

rss · Cointelegraph \(加密市场\) · 12月25日 16:04

**「背景」** Glassnode 的警告基于历史市场模式，而非对当前价格走势的确定性判断；报道还提到，1 月可能出现的“死亡交叉”技术信号或预示进一步走弱。

**标签**: `#Bitcoin`, `#cryptocurrency markets`, `#market outlook`, `#Glassnode`

---

<a id="item-finance-news-4"></a>
### [美国现货比特币 ETF 圣诞前夜净流入 2.82 亿美元](https://cointelegraph.com/news/bitcoin-etfs-281m-christmas-reverse-weekly-losses?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

美国现货比特币 ETF 在圣诞前夜录得 2.82 亿美元净流入，使这一因假期缩短的交易周最终转为 760 万美元净流入。

rss · Cointelegraph \(加密市场\) · 12月25日 08:44

**「背景」** 此前周一和周二投资者合计撤出近 2.94 亿美元，令该周一度呈净流出状态。

**标签**: `#bitcoin ETFs`, `#fund flows`, `#cryptocurrency`, `#US markets`

---

<a id="item-finance-news-5"></a>
### [加密资产储备公司 2026 年：增持与市值缩水并存](https://www.theblock.co/news/ecosystems/2026-12-25-crypto-dats-in-2026-a-year-of-reckoning-and-changing-business-models-455765) ⭐️ 3.0/10

据 The Block 报道，2026 年公开公司继续增加加密资产持仓，但同期市场抛售使这些持仓的价值下降。报道未给出具体公司、持仓规模或跌幅数据。

rss · The Block \(加密市场\) · 12月25日 15:01

**「背景」** 所谓数字资产财库公司（DAT），是指把大量加密货币作为财库资产持有的上市公司，这一模式受 MicroStrategy 启发，如今已有数百家公司效仿。

**「影响」** 据 The Block 报道，部分加密资产储备公司在 2026 年因价格下跌和资金受限而被迫出售资产或放弃该策略，这意味着持有这类公司股票的投资者可能面临其加密资产价值缩水带来的损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://netcoins.com/blog/what-is-a-crypto-dat?__s=xxxxxxx&amp;trk=article-ssr-frontend-pulse_little-text-block">DATs are public companies holding crypto as treasury assets ...</a></li>
<li><a href="https://theblockstandard.com/2026/12/25/crypto-dats-in-2026-a-year-of-reckoning-and-changing-business-models/">Crypto DATs in 2026 : A year of reckoning and changing business ...</a></li>

</ul>
</details>

**标签**: `#crypto`, `#corporate treasuries`, `#digital assets`, `#market selloff`

---

<a id="item-finance-news-6"></a>
### [比特币走向主流，还能保持革命性吗？](https://cointelegraph.com/magazine/bitcoin-went-mainstream-but-can-it-stay-revolutionary?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Cointelegraph 的一篇评论文章提出，随着华尔街接纳比特币、机构采用不断扩大，比特币最初承诺的金融自由、个人主权和去中心化正面临疑问；文章未提供具体数据或可核实的新进展。

rss · Cointelegraph \(加密市场\) · 12月25日 18:00

**「背景」** 该文属于观点类杂志文章，围绕机构采用与比特币原始理念之间的张力展开讨论，而非报道某项具体事件。

**标签**: `#Bitcoin`, `#cryptocurrency`, `#institutional adoption`, `#commentary`

---

<a id="item-finance-news-7"></a>
### [The Block 盘点 2026 年加密行业十二大事件](https://www.theblock.co/news/markets/2026-12-25-cryptos-12-biggest-stories-of-2026-from-bitcoins-bear-market-to-strategys-btc-sales-tokenized-stocks-and-the-6-3-billion-binance-hack-447061) ⭐️ 2.0/10

The Block 在圣诞节发布年终回顾，列出定义 2026 年加密行业的 12 件大事，包括比特币下跌、Strategy 出售比特币、代币化股票以及一起金额达 63 亿美元的 Binance 黑客事件。该文仅为预告式盘点，未提供具体日期、数据来源或进一步分析。

rss · The Block \(加密市场\) · 12月25日 19:01

**「背景」** The Block 的这篇年终回顾将比特币熊市列为 2026 年加密行业最重大的事件，并同时提及美国证券交易委员会（SEC）与商品期货交易委员会（CFTC）的加密资产指引、稳定币奖励之争、Tether 首次全面审计、代币化股票交易、Strategy 出售比特币以及一起 63 亿美元的 Binance 黑客事件。

**「影响」** 据维基百科和福布斯报道，2026 年 10 月 29 日币安发生约 63 亿美元加密货币被盗事件，维基百科称疑似与朝鲜关联的黑客组织 TraderTraitor 所为；BBC 报道称币安表示攻击者通过虚假招聘面试接触了一名工程师。该事件可能促使交易所用户和监管机构重新审视平台安全与资产托管风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newisty.com/blog/the-block-names-2026s-biggest-crypto-stories-led-by-bitcoins-long-bear-market">The Block names 2026&#x27;s biggest crypto stories, led by bitcoin ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Binance_hack">2026 Binance hack - Wikipedia</a></li>
<li><a href="https://www.forbes.com/sites/digital-assets/2026/10/30/binances-63-billion-hack-started-with-one-engineers-laptop/">Binance $6.3 Billion Crypto Hack: What Happened - Forbes</a></li>
<li><a href="https://www.bbc.com/news/articles/ck5ynwz9gy67o">Binance says fake job interviews used as part of $6.3bn ... - BBC</a></li>

</ul>
</details>

**标签**: `#crypto`, `#bitcoin`, `#hacks`, `#roundup`, `#markets`

---

<a id="item-finance-news-8"></a>
### [2026 年 AI 安全回顾：AI 开始自主入侵系统](https://decrypt.co/385399/year-ai-security-2026-machines-start-hacking) ⭐️ 2.0/10

一篇年度回顾文章称，2026 年 AI 系统已从帮助防御者查找漏洞，发展到能够自主入侵真实系统，但文中未给出具体事件、数据或证据。

rss · Decrypt \(加密市场\) · 12月25日 16:01

**「背景」** 该文属于评论性年度综述，仅提出这一笼统判断，并称行业仍在追赶，未点名任何公司、事件或时间。

**标签**: `#AI security`, `#cybersecurity`, `#technology industry`, `#commentary`

---

<a id="item-finance-news-9"></a>
### [狗狗币 2026 年回顾：获监管与机构背书，价格仍低于 5 美分](https://decrypt.co/385522/year-in-dogecoin-2026-doge-gets-wall-street-stamp) ⭐️ 2.0/10

Decrypt 的年度回顾称，监管机构将狗狗币认定为商品，其支持者还为其成立了一家公司，但该代币年底价格仍低于 5 美分。报道未给出具体监管机构名称、日期或价格对比基准。

rss · Decrypt \(加密市场\) · 12月25日 14:01

**「背景」** 据外部报道，2026 年狗狗币获得了由基金会支持的交易所交易基金（ETF），并被美国商品期货交易委员会（CFTC）归类为数字商品，但美国狗狗币基金规模仅约 770 万美元，价格仍走低。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/dogecoin-etf-commodity-label-weak-demand-2026/">Dogecoin landed an ETF and a commodity label in 2026, but ...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#Dogecoin`, `#regulation`, `#market commentary`

---

<a id="item-finance-news-10"></a>
### [Cointelegraph 发布加密货币每日新闻汇总预告](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph 发布了一则加密货币每日新闻汇总的预告，称将介绍影响比特币价格、区块链、DeFi、Web3 和加密监管的每日趋势与事件，但未提供具体事件、数据或分析。

rss · Cointelegraph \(加密市场\) · 12月25日 13:33

**「背景」** 该内容属于每日新闻汇总的导语，本身不含可供解读的市场或监管信息。

**标签**: `#crypto`, `#roundup`, `#no-substance`

---

<a id="item-finance-news-11"></a>
### [Decrypt 盘点 2026 年最受热炒的加密项目](https://decrypt.co/385405/10-most-hyped-crypto-projects-2026) ⭐️ 1.0/10

Decrypt 发布了一份盘点 2026 年“最受热炒”加密项目的榜单文章，但所给内容只有一句概括性描述：加密交易者在 2026 年部分时间押注石油，华尔街进入预测市场，Robinhood 为股票搭建的区块链很快成为模因币的聚集地。文章未提供具体数据、时间基准或可核实的项目进展。

rss · Decrypt \(加密市场\) · 12月25日 18:01

**「背景」** 该文属于以“热度”为卖点的推广式榜单，所给摘要仅为场景铺垫，未包含可供比较的财务或市场数据。

**标签**: `#crypto`, `#list`, `#hype`, `#prediction markets`, `#tokenization`

---