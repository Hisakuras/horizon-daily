---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> 从 138 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [工程师定位 GTA Online 加载瓶颈，耗时缩短约 70%](#item-tech-news-1) ⭐️ 8.0/10
2. [Oxide 技术评审 RFD：LLM 辅助编码下的评审实践](#item-tech-news-2) ⭐️ 7.0/10
3. [IBM Research 探讨稳健且领域自适应的表格基础模型](#item-tech-news-3) ⭐️ 7.0/10
4. [英伟达暂停向中国供应四款合规 AI 芯片](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [英国央行敲定稳定币监管框架，保留 400 亿英镑发行上限](#item-finance-news-1) ⭐️ 7.0/10
2. [美国 24 州起诉 CFTC，试图阻止预测市场新规](#item-finance-news-2) ⭐️ 6.0/10
3. [马萨诸塞州最高法院维持对 Kalshi 体育合约的禁令](#item-finance-news-3) ⭐️ 6.0/10
4. [美国货币监理署启动稳定币联邦牌照申请，并给予现有发行方临时豁免](#item-finance-news-4) ⭐️ 6.0/10
5. [Coinbase 在美国推出股票永续期货，首批 57 个标的](#item-finance-news-5) ⭐️ 6.0/10
6. [Ledger 称随机数缺陷影响八个比特币 Taproot 应用](#item-finance-news-6) ⭐️ 6.0/10
7. [香港拟用批发型央行数字货币支持盘后衍生品交易](#item-finance-news-7) ⭐️ 5.0/10
8. [法国央行与 Euroclear 推出代币化商业票据基础设施](#item-finance-news-8) ⭐️ 5.0/10
9. [欧盟监管机构提醒加密用户避开未获授权服务商](#item-finance-news-9) ⭐️ 5.0/10
10. [CertiK：2026 年加密安全损失达 96 亿美元，同比增 149%](#item-finance-news-10) ⭐️ 5.0/10
11. [美国打击 Akira 勒索软件网络，查扣 300 万美元 USDT](#item-finance-news-11) ⭐️ 5.0/10
12. [Chainlink 将纽交所实时股票与 ETF 数据接入 70 多条区块链](#item-finance-news-12) ⭐️ 5.0/10
13. [以太坊质押退出队列超过进入队列四倍](#item-finance-news-13) ⭐️ 5.0/10
14. [研究人员称 AI 辅助黑客利用微软漏洞入侵 NASA 等美国政府机构](#item-finance-news-14) ⭐️ 5.0/10
15. [Trezor 称供应商 Skladon 再泄露数据，波及 11.4 万客户](#item-finance-news-15) ⭐️ 4.0/10
16. [Etherscan 披露服务器遭入侵，与微软漏洞有关](#item-finance-news-16) ⭐️ 4.0/10
17. [Drift 1.5 亿美元恢复计划落空，继任交易所 Velocity 关停](#item-finance-news-17) ⭐️ 4.0/10
18. [K33：比特币流通供应量中处于亏损状态的比例升至 60.7%，为 2015 年以来最高](#item-finance-news-18) ⭐️ 4.0/10
19. [RedStone 与 Securitize 测试以太坊代币化基金数据的后量子签名](#item-finance-news-19) ⭐️ 4.0/10

**科技博客**
1. [用充电上限延缓锂离子电池老化](#item-tech-blog-1) ⭐️ 5.0/10
2. [私人教练认证：门槛、成本与真实价值](#item-tech-blog-2) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [工程师定位 GTA Online 加载瓶颈，耗时缩短约 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 8.0/10

一名工程师通过性能剖析定位了 GTA Online 加载过程中的主要瓶颈，并实施了修复，使加载时间缩短约 70%。该文章于 2021 年 2 月发布，详细记录了从问题发现、根因分析到优化验证的完整过程。

hackernews · ohy · 12月14日 18:00 · [社区讨论](https://news.ycombinator.com/item?id=50893962)

**「背景」** 游戏启动和联机加载缓慢通常源于启动流程中的串行操作或低效代码路径，而非硬件性能不足。此类问题往往需要借助性能剖析工具逐段测量，才能定位到真正拖慢加载的具体环节。

**「影响」** 对玩家而言，约 70% 的加载时间缩减直接改善了进入游戏的等待体验；对开发者而言，该案例展示了系统性剖析在定位长期被忽视的性能瓶颈上的价值。

**「社区讨论」** 有评论者指出《Guilty Gear Strive》也存在类似问题：启动时向服务器发出约 127 个串行 HTTP 请求，导致进入主菜单耗时约 3 分钟。另有评论者将此类问题称为“温水煮青蛙”式的性能退化，认为它容易被团队忽视，并分享了通过收紧代码习惯和库使用在不到 8 周内大幅降低平均响应时间的经历。

**标签**: `#performance-optimization`, `#profiling`, `#game-development`, `#debugging`, `#software-engineering`

---

<a id="item-tech-news-2"></a>
### [Oxide 技术评审 RFD：LLM 辅助编码下的评审实践](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 7.0/10

Oxide 发布了一份 RFD（请求讨论文档），讨论在 LLM 辅助编码普及后如何调整技术评审实践。文档涵盖 LLM 撰写的代码注释、将人工评审上移到更高抽象层级等议题，并给出具体建议，例如反对由 LLM 代写代码注释。该文档是工程实践层面的讨论稿，而非已发布的产品或工具。

hackernews · steveklabnik · 12月14日 19:25 · [社区讨论](https://news.ycombinator.com/item?id=50895419)

**「背景」** RFD 是 Oxide 用于记录和讨论技术决策的文档形式，RFD 801 讨论的是在 LLM 辅助编码普及后如何调整技术评审实践。据社区评论，Oxide 工程师 Bryan Cantrill 表示，这份 RFD 源于公司内部围绕评审方式出现的分歧，以及线上软件工程讨论中“从未看过代码”的做法。

**「对评审流程的影响」** 文档主张把人工评审的重心从逐行检查转向接口与抽象层设计，这意味着团队需要重新界定哪些改动必须由人审阅、哪些可以依赖自动化评审。

**「社区讨论」** 有评论者赞同第 4.2 节的观点，认为用 LLM 写代码注释会剥夺作者通过写作进行自我审查的机会，且 LLM 文风有明显痕迹。另有评论者分享了各自公司的做法：用 Greptile 或 Claude 评估 PR 风险，低风险改动可免去额外人工评审，但关键模块仍要求人工审阅。Oxide 工程师 bcantrill 表示，这份 RFD 源于公司内部关于该问题的分歧，并指出其他组织也在面对同样的疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>
<li><a href="https://rfd.shared.oxide.computer/">RFD | Oxide</a></li>

</ul>
</details>

**标签**: `#code review`, `#LLM-assisted development`, `#software engineering practices`, `#engineering culture`, `#open source`

---

<a id="item-tech-news-3"></a>
### [IBM Research 探讨稳健且领域自适应的表格基础模型](https://huggingface.co/blog/ibm-research/rad-tfm) ⭐️ 7.0/10

HuggingFace 博客发布了 IBM Research 关于构建稳健、领域自适应表格基础模型（tabular foundation models）的技术文章。文章聚焦于表格数据场景下的基础模型方法，涉及稳健性与领域自适应两个方向。由于所提供的内容中没有正文、具体结果或基准测试数据，目前无法确认其方法细节或实际效果。

rss · HuggingFace Blog · 12月15日 15:13

**「背景」** IBM Research 在 Hugging Face 博客中介绍了 RAD-TFM（Robust and Domain-Adapted Tabular Foundation Models）方法。据其配套论文摘要，该流程是一个与模型无关的对抗训练框架，并包含一种将合成数据生成与给定领域的真实数据集对齐、约束对抗方生成逼真数据的方法。

**「潜在影响」** 据第三方论文索引摘要，RAD-TFM 通过对抗式调整合成数据生成器，使其针对目标模型的弱点并贴合真实领域；应用于 TabPFN V2 时，在六个基准上平均归一化 AUC 最高提升 10.8 个百分点，且使用少于 10 万条数据。不过该结果来自外部索引而非原文，且原文未提供可核验的基准细节，因此对实际部署的影响仍待确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.10230">[2611.10230] RAD-TFM: Robust and Domain-Adapted Tabular ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.10230">RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models</a></li>
<li><a href="https://paperswithcode.co/paper/2611.10230">RAD - TFM : Robust and Domain-Adapted Tabular Foundation Models ...</a></li>

</ul>
</details>

**标签**: `#machine learning`, `#tabular data`, `#foundation models`, `#domain adaptation`, `#research`

---

<a id="item-tech-news-4"></a>
### [英伟达暂停向中国供应四款合规 AI 芯片](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 7.0/10

路透社援引两名知情人士称，英伟达已通知中国客户，暂停供应 L20、RTX Pro 5000、RTX Pro 6000D 等四款符合美国出口管制规定的 AI 芯片。知情人士还称，英伟达取消了原定于 12 月小批量交付 RTX Pro 5500 的计划。报道未说明暂停发货的原因和期限。

telegram · zaihuapd · 12月15日 06:31

**「背景」** 路透社报道称，英伟达此次暂停的 L20、RTX Pro 5000、RTX Pro 6000D 等芯片原本就是为符合美国出口管制而设计或调整的产品。TrendForce 援引路透社称，RTX 6000D 于 2025 年中推出，是针对美国出口限制缩减规格的型号，但最初在中国科技巨头中反响平淡，其性能与较新的 RTX PRO 5500 相当。

**「影响」** 受影响的是已获准对华销售、原本可正常采购的型号，中国客户需要为 L20、RTX Pro 5000、RTX Pro 6000D 等产品的供货中断做准备，原定 12 月到货的 RTX Pro 5500 小批量订单则已落空。由于原因和期限未明，客户目前无法判断这是短期调整还是长期变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/15/news-nvidia-reportedly-halts-shipments-of-export-compliant-ai-chips-to-china-including-rtx-pro-5000/">[News] NVIDIA Reportedly Halts Shipments of Export-Compliant ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#China`, `#supply chain`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英国央行敲定稳定币监管框架，保留 400 亿英镑发行上限](https://www.theblock.co/news/regulation/2026-12-15-bank-england-keeps-40-billion-cap-final-uk-stablecoin-framework-455499) ⭐️ 7.0/10

英国央行公布了最终版稳定币监管框架，保留 400 亿英镑的发行上限，并继续要求严格的储备金和赎回义务。

rss · The Block \(加密市场\) · 12月15日 15:10

**「背景」** 据外部报道，英国央行此次最终规则以每枚稳定币 40 亿英镑的发行上限取代了此前拟议的个人持有上限，并允许发行方将最多 70%的储备投资于短期政府债务。

**「影响」** 该框架将直接约束英国稳定币发行方：发行规模受£40 billion 上限限制，并须满足严格的储备与赎回要求，这可能影响其可发行规模与运营成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://serrarigroup.com/bank-of-england-stablecoin-rules-set-uk-framework-for-2027/">Bank of England Stablecoin Rules Set UK Framework for 2027</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#Bank of England`, `#UK regulation`, `#crypto policy`, `#reserve requirements`

---

<a id="item-finance-news-2"></a>
### [美国 24 州起诉 CFTC，试图阻止预测市场新规](https://cointelegraph.com/news/coalition-of-24-us-states-sue-to-block-cftcs-new-prediction-market-rule?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

由 24 个美国州组成的联盟起诉美国商品期货交易委员会（CFTC），试图阻止其一项新的预测市场规则，称该规则可能让传统体育博彩公司通过转向预测市场来规避各州赌博法律。

rss · Cointelegraph \(加密市场\) · 12月15日 01:43

**「背景」** 由俄亥俄州和纽约州牵头、共 24 个州组成的跨党派联盟已就美国商品期货交易委员会（CFTC）的新预测市场规则提起诉讼。此前，多个州已就预测市场是否属于赌博展开法律争议，马萨诸塞州最高法院于周一禁止 Kalshi 提供体育类交易。

**「影响」** 若该规则生效，传统体育博彩公司可能将部分业务转向预测市场，从而绕开各州博彩法律；各州则主张博彩监管权长期属于州政府，而非 CFTC。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reframed.news/story/states-sue-federal-regulator-over-new-prediction-market-rule">Twenty - Four States Challenge CFTC Prediction - Market Rule</a></li>
<li><a href="https://www.latimes.com/california/story/2026-12-15/players-win-lose-money-how-are-prediction-markets-not-gambling">Players win and lose money. How are prediction markets not...</a></li>
<li><a href="https://www.nytimes.com/2026/12/14/business/sports-betting-states-cftc-prediction-markets.html">States Sue Federal Regulator Over New Prediction Market Rule</a></li>
<li><a href="https://www.cnbc.com/2026/12/14/24-states-challenge-cftcs-prediction-market-rule.html">24 states challenge CFTC&#x27;s prediction market rule - CNBC</a></li>

</ul>
</details>

**标签**: `#CFTC`, `#prediction markets`, `#gambling regulation`, `#US states`, `#litigation`

---

<a id="item-finance-news-3"></a>
### [马萨诸塞州最高法院维持对 Kalshi 体育合约的禁令](https://cointelegraph.com/news/massachusetts-top-court-upholds-ban-kalshi-sports-contracts?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

马萨诸塞州最高法院维持了对 Kalshi 体育合约的禁令。该裁决出台之际，预测市场正因消费者保护问题受到日益严格的审视，其中包括向 21 岁以下用户提供体育合约的能力。

rss · Cointelegraph \(加密市场\) · 12月14日 22:29

**「背景」** 马萨诸塞州最高法院此次维持的是下级法院此前发布的初步禁令，该禁令禁止预测市场平台 Kalshi 在该州提供体育赛事合约，除非其遵守州博彩法规。

**「影响」** 该裁决意味着马萨诸塞州居民暂时无法通过 Kalshi 参与体育合约交易，而 Kalshi 在其他州仍可提供类似产品，各州对预测市场的监管分歧可能进一步扩大。

<details><summary>参考链接</summary>
<ul>
<li>The Massachusetts Supreme Judicial Court issues a ruling affirming the ...</li>
<li>Massachusetts court blocks Kalshi from offering sports betting in the state</li>
<li>Top Massachusetts court bars Kalshi from allowing sports bets ... - Reuters</li>
<li>Massachusetts court blocks Kalshi from offering sports betting in the state</li>

</ul>
</details>

**标签**: `#prediction markets`, `#regulation`, `#Kalshi`, `#consumer protection`, `#Massachusetts`

---

<a id="item-finance-news-4"></a>
### [美国货币监理署启动稳定币联邦牌照申请，并给予现有发行方临时豁免](https://cointelegraph.com/news/us-regulator-occ-genius-act-stablecoin-licensing-new-rules?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

美国货币监理署（OCC）已开始受理稳定币联邦牌照申请，并向现有稳定币发行方提供临时豁免，使其在《GENIUS 法案》1 月 18 日合规截止日前继续运营；发行方约有五周时间提交申请。

rss · Cointelegraph \(加密市场\) · 12月14日 21:51

**「背景」** 美国货币监理署（OCC）已于 2026 年 10 月发布实施《GENIUS Act》的最终规则，该法将于 2027 年 1 月 18 日生效；据律所解读，现有稳定币发行方须在该日期前提交“基本完整的申请”才能申请豁免并继续合法发行稳定币。

**「影响」** 现有稳定币发行商须在 1 月 18 日合规截止日前提交联邦牌照申请，并同时申请临时豁免；据 CoinDesk 报道，OCC 要求申请豁免的发行商已在落实符合《GENIUS Act》的合规控制措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html">GENIUS Act Regulations: Final Rule | OCC</a></li>
<li><a href="https://www.skadden.com/insights/publications/2026/10/occ-finalizes-genius-act-rule">OCC Finalizes GENIUS Act Rule: What You Need to Know</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/14/u-s-application-window-opens-for-stablecoin-issuers-and-occ-urges-rapid-action">U.S. application window opens for stablecoin issuers , and OCC ...</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#regulation`, `#OCC`, `#GENIUS Act`, `#crypto policy`

---

<a id="item-finance-news-5"></a>
### [Coinbase 在美国推出股票永续期货，首批 57 个标的](https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631) ⭐️ 6.0/10

Coinbase 已在其受监管的美国衍生品平台上线与 55 只股票和 2 只交易所交易基金（ETF）挂钩的永续期货，标的包括摩根大通、Visa 和特斯拉。

rss · The Block \(加密市场\) · 12月15日 16:00

**「背景」** Coinbase 此前已在 2026 年 3 月面向美国以外的合格交易者推出股票永续期货，提供 24/7 的杠杆化合成敞口；此次则把该产品引入其受监管的美国衍生品平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coinbase.com/blog/coinbase-launches-stock-perpetual-futures">Coinbase Launches Stock Perpetual Futures</a></li>

</ul>
</details>

**标签**: `#crypto derivatives`, `#Coinbase`, `#perpetual futures`, `#equity markets`, `#regulation`

---

<a id="item-finance-news-6"></a>
### [Ledger 称随机数缺陷影响八个比特币 Taproot 应用](https://decrypt.co/385155/ledger-traces-bitcoin-taproot-key-flaw-to-randomness-bug-affecting-eight-apps) ⭐️ 6.0/10

硬件钱包制造商 Ledger 表示，其操作系统生成随机数时存在偏差，可能让攻击者从公开签名中恢复私钥，该问题影响八个应用。

rss · Decrypt \(加密市场\) · 12月15日 15:54

**「背景」** Ledger 于 2026 年 12 月 11 日披露该漏洞，称其 SDK 中一个存在偏差的随机数接口为 Taproot 交易的 Schnorr 签名生成随机数（nonce），而 2.6.0 之前的比特币应用版本会为每个 nonce 留下六个固定比特。

**「影响」** 使用受影响 Taproot 账户的 Ledger 用户可能面临私钥被恢复的风险；相关报道建议先更新应用，再将资金转入更新后新生成的账户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cryptobriefing:30875b2ee094b:0-ledger-bitcoin-app-versions-before-2-6-0-can-expose-reused-taproot-keys/">Ledger Bitcoin app versions before 2.6.0 can expose reused Taproot ...</a></li>
<li><a href="https://santala.io/research/ledger-taproot-nonce-bug-2026.html">Ledger Taproot Nonce Bug : How Bitcoin Keys Leaked, Who Is at Risk</a></li>
<li>Ledger Urges Affected Users to Move Funds as Signing Flaw Risks ...</li>
<li>Ledger SDK Randomness Flaw Exposes Taproot Private Keys in 8 ...</li>
<li>Ledger Bitcoin Vulnerability: Is Your Crypto at Risk? How to Check &amp; Fix It</li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#security vulnerability`, `#hardware wallets`, `#Bitcoin`, `#Ledger`

---

<a id="item-finance-news-7"></a>
### [香港拟用批发型央行数字货币支持盘后衍生品交易](https://cointelegraph.com/news/hong-kong-wholesale-cbdc-derivatives-trading?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

据报道，香港新的批发型央行数字货币支付系统将支持盘后衍生品交易，为计划于 2027 年 3 月实施的 75 分钟交易时段延长做准备。

rss · Cointelegraph \(加密市场\) · 12月15日 13:17

**「背景」** 香港交易所与香港金管局于 2026 年 6 月宣布，正探索使用全天候运行的批发型央行数字货币 e-HKD，在收市后交易时段预先缴纳保证金，以在常规银行营业时间之外加强衍生品市场的风险管理。

**「影响」** 该试点针对衍生品市场的保证金支付，若投入实际运行，可能让香港交易所的衍生品参与者在延长后的交易时段内更及时地完成保证金结算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/06/20260618-8/">Hong Kong Monetary Authority - HKEX and HKMA Launch Pilot ...</a></li>
<li><a href="https://cryptorank.io/news/feed/7c38d-hong-kong-cbdc-derivatives-settlement-pilot">Hong Kong Exchange and Central Bank Pilot CBDC Settlement for...</a></li>

</ul>
</details>

**标签**: `#CBDC`, `#Hong Kong`, `#derivatives`, `#market infrastructure`, `#regulation`

---

<a id="item-finance-news-8"></a>
### [法国央行与 Euroclear 推出代币化商业票据基础设施](https://cointelegraph.com/news/euroclear-french-central-bank-tokenized-debt?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

法国央行与 Euroclear 已推出用于代币化商业票据的基础设施，首批预计有八家发行人参与。

rss · Cointelegraph \(加密市场\) · 12月15日 11:39

**「背景」** Euroclear 是一家总部位于比利时的国际金融服务公司，专门从事证券交易的清算与结算，以及证券的托管和维护（tool-1-1）。

**「影响」** 若该基础设施按计划投入运行，法国及欧洲的企业、银行和公共机构在发行短期商业票据时，可能多一种以代币形式记录和结算的渠道；但现有信息未说明其规模、时间表或对发行成本的实际影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ru.wikipedia.org/wiki/Euroclear">Euroclear — Википедия</a></li>
<li><a href="https://www.spendnode.io/blog/euroclear-pythagore-tokenized-commercial-paper-june-2026/">Euroclear and Banque de France Set 2026 Pilot to Tokenize ...</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#central banks`, `#Euroclear`, `#commercial paper`, `#France`

---

<a id="item-finance-news-9"></a>
### [欧盟监管机构提醒加密用户避开未获授权服务商](https://cointelegraph.com/news/esma-urge-avoid-unauthorized-providers-mica?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

欧盟证券监管机构建议加密用户核实其服务商是否已根据《加密资产市场法规》（MiCA）获得授权，否则可能失去监管保护。

rss · Cointelegraph \(加密市场\) · 12月15日 10:57

**「背景」** MiCA 是欧盟针对加密资产服务商的统一监管框架，要求相关机构获得授权后才能向欧盟用户提供服务。

**标签**: `#crypto regulation`, `#MiCA`, `#EU policy`, `#consumer protection`, `#ESMA`

---

<a id="item-finance-news-10"></a>
### [CertiK：2026 年加密安全损失达 96 亿美元，同比增 149%](https://cointelegraph.com/news/crypto-hackers-shatter-theft-records-with-96b-haul-in-2026-certik?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

据 CertiK 报告，2026 年加密领域安全损失同比上升 149%，达到 96 亿美元，其中币安（Binance）遭黑客攻击一事占全部损失的三分之二。CertiK 称，即便剔除币安事件，损失仍上升约三分之一，攻击者主要针对代码之外的签名系统和设备。

rss · Cointelegraph \(加密市场\) · 12月15日 09:48

**「背景」** CertiK 的年度报告显示，2026 年加密安全损失达 96 亿美元，超过此前三年总和，其中 10 月 Binance 被盗 63.9 亿美元，占全年损失的 66.4%，为有记录以来最大规模的加密盗窃案。

**「影响」** CertiK 称，2026 年加密资产安全损失升至 96 亿美元，同比增长 149%，其中币安黑客事件占三分之二；即便剔除该事件，损失仍上升约三分之一。攻击者更多针对代码周边的签名系统和设备，钱包被盗事件数量从 2025 年的 12 起增至 2026 年的 87 起，这意味着持有加密资产的个人和交易所面临更高的账户与签名环节风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/crypto-hackers-shatter-theft-records-with-96b-haul-in-2026-certik">Crypto Hackers Shatter Theft Records With $9.6B Haul in 2026</a></li>
<li><a href="https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik">Crypto Hack Losses Hit Record $9.6B in 2026 as Binance Heist ...</a></li>
<li><a href="https://cryptodaily.co.uk/2026/12/certik-finds-crypto-hack-losses-hit-a-record-96-billion-this-year">CertiK Finds Crypto Hack Losses Hit a Record $9.6 Billion ...</a></li>
<li><a href="https://www.bankingnews.gr/kriptonomismata/articles/917188/crypto-thefts-hit-a-record-9-6-billion-dollars-in-2026-as-binance-hack-drives-a-149-surge-in-losses">Crypto thefts hit a record 9.6 billion dollars in 2026 as Binance hack ...</a></li>

</ul>
</details>

**标签**: `#crypto security`, `#hacks and theft`, `#Binance`, `#CertiK`, `#digital assets`

---

<a id="item-finance-news-11"></a>
### [美国打击 Akira 勒索软件网络，查扣 300 万美元 USDT](https://cointelegraph.com/news/us-3m-usdt-seizure-crackdown-400m-ransomware-network?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

美国当局通过向 Tether 发出指令，查扣了 300 万美元 USDT，并在一项国际行动中针对 Akira 勒索软件网络的 300 多个服务器和域名采取行动。

rss · Cointelegraph \(加密市场\) · 12月14日 21:27

**「背景」** Akira 是一种自 2023 年 3 月出现的勒索软件，据维基百科记载，其已针对超过 250 个实体，包括美国能源公司 BHI Energy、日产澳大利亚、芬兰 IT 服务商 Tietoevry 和斯坦福大学。

**「影响」** 此次行动针对的是 Akira 勒索软件团伙，该团伙的受害者据美国调查人员估计已支付近 4 亿美元赎金（tool-2-2）。对依赖稳定币转移赎金的勒索团伙而言，执法部门通过向 Tether 发出命令冻结并扣押资产，意味着其资金转移渠道可能受到更直接的打击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Akira_%28ransomware%29">Akira ( ransomware ) - Wikipedia</a></li>
<li><a href="https://therecord.media/akira-ransomware-takedown">International law enforcement maneuver takes down Akira ...</a></li>

</ul>
</details>

**标签**: `#ransomware`, `#crypto enforcement`, `#stablecoins`, `#cybersecurity`, `#US policy`

---

<a id="item-finance-news-12"></a>
### [Chainlink 将纽交所实时股票与 ETF 数据接入 70 多条区块链](https://www.theblock.co/news/markets/2026-12-15-chainlink-nyse-market-data-datalink-70-blockchains-455390) ⭐️ 5.0/10

Chainlink 的 DataLink 现已向 70 多条区块链提供纽约证券交易所的实时报价与成交数据，用于为代币化股票和 ETF 定价以及评估抵押品价值。

rss · The Block \(加密市场\) · 12月15日 13:31

**「背景」** Chainlink 此前已与纽约证券交易所母公司洲际交易所（ICE）合作，将实时外汇和贵金属价格提供给区块链；此次 DataLink 将实时 NYSE 股票和 ETF 报价及交易数据接入 70 多条区块链，用于代币化股票和 ETF 定价及抵押品估值。

**「影响」** 该服务面向需要为代币化股票和 ETF 定价、或为抵押品估值的机构与开发者，使其可在 70 多条区块链上直接使用纽约证券交易所的实时报价和成交数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coinomedia.com/chainlink-ice-partnership/">Chainlink Partners with ICE for Real - Time Market Data</a></li>
<li><a href="https://www.prnewswire.com/news-releases/chainlink-brings-nyses-real-time-data-onchain-for-30-trillion-in-us-stocks-and-etfs-302967174.html">Chainlink Brings NYSE&#x27;s Real-Time Data Onchain for $30 ...</a></li>

</ul>
</details>

**标签**: `#Chainlink`, `#NYSE`, `#tokenized assets`, `#market data`, `#blockchain infrastructure`

---

<a id="item-finance-news-13"></a>
### [以太坊质押退出队列超过进入队列四倍](https://www.theblock.co/news/defi/2026-12-15-ethereum-staking-queues-tilt-more-than-4-to-1-toward-exits-after-market-selloff-455432) ⭐️ 5.0/10

在市场抛售之后，以太坊质押退出队列周二达到 145 万 ETH，等待进入质押的数量不足其四分之一。

rss · The Block \(加密市场\) · 12月15日 12:03

**「背景」** 此前，以太坊质押队列在 10 月仍以等待进入为主，但到 12 月中旬已转为等待退出，退出队列规模接近 150 万 ETH，而进入队列约为 50 万 ETH（tool-1-2、tool-1-3）。

**「影响」** 以太坊网络目前每天最多处理约 5.76 万枚 ETH 的退出，因此 1.45 万枚 ETH 的退出队列意味着等待时间可能较长，持有者短期内难以取回质押的 ETH。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/tech/2026/12/13/ethereum-s-25-day-staking-wait-has-flipped-from-getting-in-to-getting-out">ETH news: Ethereum &#x27;s 25-day staking wait has flipped from getting in...</a></li>
<li><a href="https://cryptorank.io/news/feed/150f8-ethereum-staking-exit-queue">Ethereum Staking : 1.5 Million ETH Is Now Waiting to Exit</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/13/ethereum-s-25-day-staking-wait-has-flipped-from-getting-in-to-getting-out">ETH news: Ethereum &#x27;s 25-day staking wait has flipped from getting in...</a></li>
<li><a href="https://cryptorank.io/news/feed/150f8-ethereum-staking-exit-queue">Ethereum Staking : 1.5 Million ETH Is Now Waiting to Exit</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#crypto staking`, `#on-chain data`, `#market selloff`

---

<a id="item-finance-news-14"></a>
### [研究人员称 AI 辅助黑客利用微软漏洞入侵 NASA 等美国政府机构](https://decrypt.co/385072/ai-hackers-exploit-microsoft-flaw-breach-nasa-government) ⭐️ 5.0/10

研究人员称发现一场 AI 辅助的黑客攻击活动，针对数十家美国政府机构，其中包括 NASA，时间就在微软发布该漏洞补丁数天之后。

rss · Decrypt \(加密市场\) · 12月14日 17:06

**「背景」** 据路透社援引其审阅的数据报道，超过 80 个美国联邦、州和地方机构在此次 AI 辅助攻击中成为目标，其中包括 NASA 和能源部。

**「影响」** 据美联社报道，研究人员称此次攻击让黑客得以接触广泛的政府服务与系统，但具体影响尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/saradorn/2026/12/14/ai-assisted-hacks-hit-nasa-energy-department-and-nearly-80-other-government-agencies-report-says/">AI - Assisted Hacks Hit Government Agencies , Report Says— NASA ...</a></li>
<li><a href="https://www.zerohedge.com/technology/global-microsoft-outage-fixed-sparked-flight-disruption-chaos-across-india">AI Hack Wave Hits NASA , DoE, &amp; Nearly 80 Other US Gov&#x27;t Agencies ...</a></li>
<li><a href="https://tass.com/world/2234645">Over 80 US government agencies targeted in AI hacks after... - TASS</a></li>
<li><a href="https://apnews.com/article/government-agency-cyberattacks-microsoft-ai-exploitation-328dbee8ec8a46c53768edc0348f1936">Cyberattacks target US government agencies with AI-driven ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Microsoft`, `#U.S. government`, `#AI`, `#vulnerability`

---

<a id="item-finance-news-15"></a>
### [Trezor 称供应商 Skladon 再泄露数据，波及 11.4 万客户](https://cointelegraph.com/news/trezor-says-more-data-leaked-from-skladon-affecting-114k-customers?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

硬件钱包制造商 Trezor 表示，通过第三方供应商 Skladon 又泄露了两批客户记录，影响约 11.4 万名客户，其中部分记录可追溯至 2021 年。Trezor 提醒用户警惕电话、短信、邮件和信件形式的钓鱼攻击，以及“潜在的人身安全风险”。

rss · Cointelegraph \(加密市场\) · 12月14日 23:39

**「背景」** Trezor 曾在 11 月首次披露其配送合作伙伴 Skladon 发生数据泄露，当时涉及约 27,000 笔订单。

**「影响」** Trezor 提醒受影响的 11.4 万名客户警惕通过电话、短信、电子邮件和邮寄方式实施的钓鱼攻击，以及“人身安全方面的潜在风险”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/data-breach-at-trezors-delivery-partner-affects-over-114000-customers/">Data Breach at Trezor ’s Delivery Partner Affects Over 114 , 000 ...</a></li>

</ul>
</details>

**标签**: `#data breach`, `#cryptocurrency`, `#cybersecurity`, `#consumer risk`

---

<a id="item-finance-news-16"></a>
### [Etherscan 披露服务器遭入侵，与微软漏洞有关](https://cointelegraph.com/news/etherscan-server-breach-linked-microsoft-vulnerabilities?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

以太坊区块链浏览器 Etherscan 披露其服务器遭到入侵，事件与微软漏洞有关；该公司表示正在安装安全补丁并更换凭据，同时调查用户数据是否受到影响。

rss · Cointelegraph \(加密市场\) · 12月14日 20:08

**「背景」** 据 Crypto.news 等媒体报道，Etherscan 于 12 月 14 日披露，攻击者利用两个微软网络基础设施漏洞入侵了其部分服务器，其中 NemesIIS（CVE-2026-142748）被描述为 ASP.NET 中的远程代码执行漏洞，CVSS 评分为 9.8。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.coinotag.com/etherscan-server-breach-microsoft-vulnerabilities">Etherscan Server Breach Tied to Two Microsoft Vulnerabilities</a></li>
<li><a href="https://tlt.ng/news/etherscan-discloses-server-intrusion-tied-to-microsoft-flaws-fnq4x/">Etherscan discloses server intrusion tied to Microsoft flaws | TLT</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Etherscan`, `#Ethereum`, `#data breach`

---

<a id="item-finance-news-17"></a>
### [Drift 1.5 亿美元恢复计划落空，继任交易所 Velocity 关停](https://cointelegraph.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Drift 重新推出的去中心化交易所 Velocity 正在关停，原因是其交易收入不足以解锁来自 Tether 及其他合作方的恢复资金，导致一项 1.5 亿美元的恢复计划无法推进。

rss · Cointelegraph \(加密市场\) · 12月14日 18:18

**「背景」** Drift 此前遭遇黑客攻击，随后推出规模约 1.5 亿美元的赔偿计划，并将去中心化交易所重新上线为 Velocity；据 Velocity 的常见问题说明，受害者若按该汇率兑换赔偿代币，将放弃这些代币对应的未来赔付权利。

**「影响」** 由于交易收入不足以解锁 Tether 等合作方的恢复资金，Drift 的 1.5 亿美元恢复计划落空，原本指望这笔资金获得补偿的 Drift 被盗事件受害者将无法按计划拿到赔付。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down">Velocity DEX Closure Deals Blow to Drift Hack Victims</a></li>
<li><a href="https://cointelegraph-ru.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down">Закрытие DEX Velocity наносит удар жертвам взлома Drift</a></li>
<li><a href="https://cointelegraph.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down">Velocity DEX Closure Deals Blow to Drift Hack Victims</a></li>
<li><a href="https://ru.tradingview.com/news/forklog:99e05c21267b8:0/">Solana-биржа Velocity объявила о закрытии менее чем через три...</a></li>

</ul>
</details>

**标签**: `#crypto exchange`, `#shutdown`, `#recovery funding`, `#Tether`, `#decentralized finance`

---

<a id="item-finance-news-18"></a>
### [K33：比特币流通供应量中处于亏损状态的比例升至 60.7%，为 2015 年以来最高](https://www.theblock.co/news/markets/2026-12-15-share-bitcoin-supply-held-at-loss-11-year-high-btc-erases-first-weekly-gain-since-october-455632) ⭐️ 4.0/10

K33 表示，目前约 60.7% 的比特币流通供应量处于亏损状态，为 2015 年以来的最高比例；同期比特币回吐了自 10 月以来的首次周度涨幅。

rss · The Block \(加密市场\) · 12月15日 16:05

**「背景」** 此前比特币曾录得自 10 月以来的首次周度上涨，但随后回吐了这部分涨幅。

**「影响」** 该指标反映的是持有者账面亏损的普遍程度，而非实际抛售；K33 的数据本身并未说明有多少比特币已被卖出，因此对市场供需的直接后果尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/tech/2026/12/14/bitcoin-slips-below-usd47-000-after-snapping-a-nine-week-losing-streak">Live updates: Bitcoin slips to $46,000 as promising session for stocks...</a></li>
<li><a href="https://cointelegraph.com/markets/bitcoin-supply-metric-new-capitulation-signal">Bitcoin Supply Profit/Loss Ratio Hits Lowest Level Since 2015</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#crypto markets`, `#on-chain data`, `#market sentiment`

---

<a id="item-finance-news-19"></a>
### [RedStone 与 Securitize 测试以太坊代币化基金数据的后量子签名](https://www.theblock.co/news/defi/2026-12-15-redstone-securitize-test-post-quantum-signatures-for-data-from-blackrocks-buidl-and-other-tokenized-funds-on-ethereum-455426) ⭐️ 4.0/10

RedStone 与 Securitize 正在测试后量子签名，用于以太坊上包括贝莱德 BUIDL 在内的代币化基金数据。

rss · The Block \(加密市场\) · 12月15日 13:35

**「背景」** RedStone 是区块链预言机服务商，负责把链下数据传送到链上；此次测试的签名方案 ML-DSA 旨在抵御未来量子计算机对现有加密签名的破解。据 RedStone 介绍，首批更新已在以太坊 Sepolia 测试网上提供，覆盖 BUIDL 以及 Neuberger HINC、Hamilton Lane SCOPE 和 Apollo ACRED 等由 Securitize 代币化的基金净值数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.redstone.finance/blog/securitize-tokenized-funds-get-post-quantum-nav-feeds-from-redstone/">Post-Quantum Oracle Feeds for Securitize Tokenized Funds</a></li>
<li><a href="https://www.kucoin.com/news/flash/redstone-tests-post-quantum-signatures-for-buidl-and-other-fund-data-on-ethereum">RedStone Tests Post-Quantum Signatures for BUIDL and ... - KuCoin</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#Ethereum`, `#BlackRock BUIDL`, `#post-quantum cryptography`, `#digital assets`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用充电上限延缓锂离子电池老化](https://lifehacker.com/tech/the-one-setting-i-change-on-all-my-devices?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月14日 18:00

**「背景」** 几乎所有消费电子设备都使用锂离子电池，而这类电池会随时间老化，两三年后手机续航变短、笔记本离电工作时间下降。作者认为无法阻止老化，但可以通过一个设置减缓它。

**「方案」** 作者的核心做法是在所有支持该功能的设备上开启充电上限，通常设为 80%。他解释，电池寿命常以“循环”衡量：累计放电达到总容量的 100%算一个循环，因此从 100%用到 20%是 0.8 个循环，而从 80%用到 20%只有 0.6 个循环。更关键的是，80%到 100%这段充电区间电压更高，对电池磨损更大；充满后继续插电还会让电池长时间停留在高电压状态，夜间充电或长期插在底座上尤其如此。作者也坦承，如果总放电量不变，限制充电并不会带来好处，例如每次都用掉 50%电量，100%到 50%与 80%到 30%对电池的损耗相同；上限的作用是减少完成循环的机会，并避免长时间满电。他提到，部分厂商允许临时充满，苹果的“优化电池充电”则会根据使用习惯推迟充满，但作者更偏好手动上限带来的控制感。

**「启示」** 充电上限不能阻止电池老化，但能通过减少高电压区间停留和循环次数来延缓容量衰减；对打算长期使用设备的人，这是值得开启的设置，而频繁换机的人则未必需要在意。

**标签**: `#batteries`, `#lithium-ion`, `#charge-limits`, `#consumer-tech`, `#device-longevity`

---

<a id="item-tech-blog-2"></a>
### [私人教练认证：门槛、成本与真实价值](https://lifehacker.com/what-does-it-take-to-become-a-personal-trainer?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月14日 17:00

**「背景」** 作者五年前考取了 ACE 私人教练认证，初衷是补全健身知识、为写作提供更可靠的依据。她发现外界对私人教练的看法两极分化：有人视其为运动专家，有人则认为认证毫无意义，而这两种观点都只对了一半。

**「方案」** 作者认为，认证的核心作用是向雇主和客户证明基本可信度：健身房因保险要求而需要持证教练，独立执业者则需自行购买保险（她查到的几份保单约为每年 200 美元），保险公司也可能要求或加价于无证者。但“私人教练”并非州政府发照职业，理论上可以完全跳过认证。选择认证时应看目标雇主或客户认可什么，ACE、NASM、ACSM、NSCA 等获 NCCA 认可的证书较通用，也有 CSCS 及 CrossFit 等专项认证。她以 ACE 为例说明，课程内容涵盖执业范围与伦理、识别需医生许可的客户、沟通与目标设定、肌肉功能与评估、运动量建议，以及保险和税务等商业知识；考试是选择题，需先具备 CPR 和急救资格，学习量约相当于一门大学单学期课程，她花六周备考，考了 98%（及格线 70%）。各机构公布的首次通过率差异明显：NASM 称 2025 年为 85%，NSCA 称 2022 年为 66%，ACSM 称 2025 年为 53%，ACE 在 2024 年的一篇文章中称 65%。她提醒第三方题库质量参差且常滞后于教材改版。2026 年价格方面，ACE-CPT 学习包约 592 至 1049 美元，ACSM-CPT 考试 410 美元、非会员学习包 559 至 609 美元，NASM-CPT 自学方案 988 美元，NSCA-CPT 考试 435 美元加 269 美元教材与网课；她指出各家促销和会员折扣使比价困难。收入上，美国劳工统计局数据显示教练与团课指导平均时薪约 22 美元、年薪约 47160 美元，但个体差异极大。作者强调认证只是就业最低门槛，不能替代经验：无背景者首日上岗仍会手足无措，她建议通过亲友试训（设定期限、签合同与免责声明并购买保险）、向同行请教和继续教育积累实战能力，而她本人训练时更多依赖过往经验与课外研究，因为课程内容偏向减重等一般目标，而非她偏好的力量与表现目标。

**「启示」** 作者认为认证值得考，但它只是入行敲门砖和基础知识包，真正成为好教练所需的深度能力必须靠实践与持续学习自行积累。

**标签**: `#personal-training`, `#certification`, `#fitness-industry`, `#career-advice`, `#first-hand-experience`

---