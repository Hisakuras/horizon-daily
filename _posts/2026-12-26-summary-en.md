---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 71 items, 15 important content pieces were selected

---

**Technology News**
1. [Google reports root-execution backdoor in Debian anacron package](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 adds models, backends, and KV-cache optimizations](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0: Rust rewrite of the anonymous network](#item-tech-news-3) ⭐️ 7.0/10
4. [The Grug Brained Developer: An Essay on Fighting Complexity](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Coinbase Confirms Christmas Deposit Bug Led to Corporate Cash Theft](#item-finance-news-1) ⭐️ 5.0/10
2. [Lido operator Launchnodes to exit Ethereum validators after security breach](#item-finance-news-2) ⭐️ 4.0/10
3. [Bitcoin touches $50K as Glassnode warns bottom may not be in](#item-finance-news-3) ⭐️ 3.0/10
4. [US Bitcoin ETFs Draw $282M on Christmas Eve, Reversing Weekly Outflows](#item-finance-news-4) ⭐️ 3.0/10
5. [Public Companies Added Crypto Holdings in 2026 Despite Selloff](#item-finance-news-5) ⭐️ 3.0/10
6. [Bitcoin&\#x27;s mainstream rise raises questions about its original promise](#item-finance-news-6) ⭐️ 2.0/10
7. [Crypto’s 12 biggest stories of 2026: a year-end roundup teaser](#item-finance-news-7) ⭐️ 2.0/10
8. [AI Security Year in Review Claims Autonomous Hacking in 2026](#item-finance-news-8) ⭐️ 2.0/10
9. [Dogecoin&\#x27;s 2026: Commodity Label and Corporate Backing, but Price Below a Nickel](#item-finance-news-9) ⭐️ 2.0/10
10. [Cointelegraph Publishes Daily Crypto Roundup Teaser](#item-finance-news-10) ⭐️ 1.0/10
11. [Decrypt Lists 2026&\#x27;s Most-Hyped Crypto Projects](#item-finance-news-11) ⭐️ 1.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google reports root-execution backdoor in Debian anacron package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package affecting versions 2.3-46 through 2.3-53, allowing an attacker to run a specific 4 KB payload with root privileges. The team says the backdoor has been present since December 2025, hidden in an error-fix code change, and that it verified the backdoor locally before reporting it to Debian on December 23. The payload&\#x27;s contents are unknown and are suspected to be used to load additional code.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a Linux utility that runs scheduled jobs missed while a machine was powered off. Google security researcher Charlie Schaezlein reported the backdoor on the oss-security mailing list, and coverage indicates the affected Debian packages also reached Ubuntu and Kali Linux.

**「Impact」** Debian users and downstream distributors running anacron 2.3-46 to 2.3-53 should treat the package as potentially compromised and check for updates or advisories from Debian, since the flaw permits root-level code execution.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#debian`, `#linux`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 adds models, backends, and KV-cache optimizations](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 is a release of 1,055 commits from 427 contributors, including 107 new contributors. It adds model and multimodal support such as Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU, Molmo3, Cohere Transcribe 2.0, and SigLIP2 NaFlex embeddings, alongside attention and KV-cache changes including native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full attention paired with FP8 for sliding-window layers, and a \`--attention-backend CAKE\` option. The release also expands the Rust frontend and API with Anthropic \`/v1/messages\` and \`/v1/messages/render\`, \`/v1/responses/render\`, beam search, and gRPC KV-cache event streaming. Wheels and Docker images are published for CUDA 13.2, ROCm 10.1, CPU, and XPU; the source content is truncated, so the full changelog is not available here.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source LLM serving framework, and its releases bundle model support, hardware backends, attention and KV-cache work, and packaging changes into versioned wheels and Docker images. This release&\#x27;s packaging notes include \`cp311-abi3\` wheel tagging, locked CUDA release runtime dependencies, and a CUDA 13 \`nvidia-cublas\` 13.8.2.12 override.

**「Impact」** Operators deploying vLLM can use the new CUDA 13.2, ROCm 10.1, CPU, and XPU artifacts, but the release notes list platform-specific install commands and image tags, so deployments should match the wheel or image to the target accelerator and Python environment. The Rust frontend changes also affect API compatibility: the release adds Anthropic \`/v1/messages\` and \`/v1/responses/render\` endpoints and drops the \`oss-harmony\` renderer in favor of a native gpt-oss Harmony renderer and unified parser.

**Tags**: `#vllm`, `#llm-serving`, `#inference`, `#kv-cache`, `#multimodal`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0: Rust rewrite of the anonymous network](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 is the release of a Rust rewrite of the long-running Freenet decentralized networking project, according to the project&\#x27;s announcement. The supplied material contains no technical details about the release itself, so its anonymity guarantees, compatibility, and availability are not established here. Community discussion focused on whether the project still delivers strong anonymity and on how difficult the software is to remove once installed.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Project lineage」** The original Freenet, designed by Ian Clarke, was later renamed Hyphanet, while the name Freenet was reused for a separate project. Commenters note that the new Freenet is a Rust rewrite of the same underlying concept, whereas the older Hyphanet implementation was written in Java.

**「Community discussion」** Commenters debated whether Freenet retains a purpose without strong anonymity, with one arguing that anonymity is inseparable from free speech and another pointing to HORNET as an alternative. A commenter reported that uninstalling the service and quitting the Mac app left it running, and that root-owned symlinks had to be removed manually, calling the installation too intrusive; another noted that the current Freenet is a Rust rewrite by the same author as the original Java project, which was renamed Hyphanet.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ian_Clarke_%28computer_scientist%29">Ian Clarke (computer scientist) - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>

</ul>
</details>

**Tags**: `#freenet`, `#decentralized-networks`, `#anonymity`, `#rust`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [The Grug Brained Developer: An Essay on Fighting Complexity](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer is a humorous but substantive essay arguing that complexity is the primary enemy in software engineering, and it offers practical heuristics for keeping code simple and maintainable. It is an opinion piece rather than a new technical result, and it has drawn wide discussion about abstraction versus simplicity.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The essay is framed around the idea that engineers should favor explicit, straightforward code and treat added complexity as a cost to be justified. Its heuristics are aimed at developers making everyday design and maintenance decisions rather than at introducing a new tool or standard.

**「Impact」** For developers, the essay&\#x27;s practical takeaway is to weigh each abstraction against the maintenance burden it creates, especially in code that others will inherit and debug years later.

**「Community Discussion」** Commenters largely endorsed the essay&\#x27;s emphasis on simplicity, with one recommending it as essential reading for junior programmers. A dissenting view argued that many tangled codebases suffer from too little abstraction and architecture rather than too much, suggesting the advice can be over-applied.

**Tags**: `#software engineering`, `#complexity`, `#maintainability`, `#programming practices`, `#community discussion`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase Confirms Christmas Deposit Bug Led to Corporate Cash Theft](https://cointelegraph.com/news/coinbase-christmas-day-exploit-user-funds-safe?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Coinbase confirmed that a deposit-processing bug allowed attackers to steal corporate cash on Christmas, while stating that customer accounts and funds were not accessed. The company did not disclose the amount lost or details of its remediation.

rss · Cointelegraph \(加密市场\) · Dec 25, 13:31

**「Background」** Coinbase is a major cryptocurrency exchange, and the incident was described by the company as a bug in how deposits are processed rather than a breach of its systems or customer accounts.

**Tags**: `#crypto exchange`, `#security breach`, `#Coinbase`, `#corporate losses`

---

<a id="item-finance-news-2"></a>
### [Lido operator Launchnodes to exit Ethereum validators after security breach](https://cointelegraph.com/news/lido-operator-launchnodes-exit-ethereum-validators-security-breach?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Lido staking operator Launchnodes is exiting its Ethereum validators following a security breach, and an onchain analysis estimates that validators holding $289 million in Ether stopped performing their duties two days before Lido disclosed the incident.

rss · Cointelegraph \(加密市场\) · Dec 25, 21:50

**「Background」** Launchnodes is an infrastructure provider that operates Ethereum validators on behalf of Lido, a staking service where users deposit Ether to help secure the network and earn rewards. An onchain analysis by BlockPinned estimated that 1,164 of Launchnodes&\#x27; validators stopped performing duties two days before Lido disclosed the breach, and Lido expects most of the affected Ether to move to other operators in about 20 days as the exit queue clears.

**「Who is affected」** Lido stakers whose Ether was staked through Launchnodes are the group directly affected, since the operator is exiting its Ethereum validators and the roughly 185,305 ETH \(about $289 million, per an onchain estimate\) is being moved to other staking operators.

<details><summary>References</summary>
<ul>
<li><a href="https://www.htx.com/news/lido-operator-launchnodes-to-exit-ethereum-validators-follow-gKq9vyAx/">Lido operator Launchnodes to exit Ethereum validators ...</a></li>
<li><a href="https://crypto.news/launchnodes-validator-exits-lido-security-breach/">Launchnodes validator exits could take 20 days after breach</a></li>
<li><a href="https://blockchair.com/ethereum">Ethereum Explorer</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#security breach`, `#Ethereum staking`, `#Lido`, `#digital assets`

---

<a id="item-finance-news-3"></a>
### [Bitcoin touches $50K as Glassnode warns bottom may not be in](https://cointelegraph.com/markets/bitcoin-taps-50k-glassnode-warns-market-bottom-may-not-be-in?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitcoin reached $50,000 on Christmas Day, its highest level since Dec. 10, while crypto analytics firm Glassnode cautioned that the market bottom may not yet be in. Glassnode said historical patterns leave Bitcoin vulnerable to fresh lows in the three months after a major sell-off.

rss · Cointelegraph \(加密市场\) · Dec 25, 16:04

**「Background」** The move came as a so-called Santa rally held, with the article also noting that a potential &quot;death cross&quot; — a chart pattern where a shorter-term average falls below a longer-term one — in January could signal further weakness.

**Tags**: `#Bitcoin`, `#cryptocurrency markets`, `#market outlook`, `#Glassnode`

---

<a id="item-finance-news-4"></a>
### [US Bitcoin ETFs Draw $282M on Christmas Eve, Reversing Weekly Outflows](https://cointelegraph.com/news/bitcoin-etfs-281m-christmas-reverse-weekly-losses?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

US spot Bitcoin ETFs took in $282 million in net inflows on Christmas Eve, turning the holiday-shortened week to $7.6 million net positive after nearly $294 million in outflows on Monday and Tuesday.

rss · Cointelegraph \(加密市场\) · Dec 25, 08:44

**「Background」** Spot Bitcoin ETFs are exchange-traded funds that hold bitcoin directly, letting investors gain exposure through a brokerage account; their daily net flows are widely watched as a gauge of investor demand.

**Tags**: `#bitcoin ETFs`, `#fund flows`, `#cryptocurrency`, `#US markets`

---

<a id="item-finance-news-5"></a>
### [Public Companies Added Crypto Holdings in 2026 Despite Selloff](https://www.theblock.co/news/ecosystems/2026-12-25-crypto-dats-in-2026-a-year-of-reckoning-and-changing-business-models-455765) ⭐️ 3.0/10

Public companies increased their cryptocurrency holdings in 2026 even as a market selloff reduced the value of those positions, according to a brief teaser for a report on crypto treasury companies. The teaser gives no figures, named companies, or scale for the selloff or the holdings changes.

rss · The Block \(加密市场\) · Dec 25, 15:01

**「Background」** Digital asset treasury companies are public firms that hold large amounts of cryptocurrency on their balance sheets, a model inspired by MicroStrategy that hundreds of companies have since adopted.

**「Who is affected」** The companies that hold crypto on their balance sheets face pressure to sell assets or abandon the strategy as falling prices and tighter access to capital shrink the value of their holdings, according to a fuller account of the same story.

<details><summary>References</summary>
<ul>
<li><a href="https://netcoins.com/blog/what-is-a-crypto-dat?__s=xxxxxxx&amp;trk=article-ssr-frontend-pulse_little-text-block">DATs are public companies holding crypto as treasury assets ...</a></li>
<li><a href="https://theblockstandard.com/2026/12/25/crypto-dats-in-2026-a-year-of-reckoning-and-changing-business-models/">Crypto DATs in 2026 : A year of reckoning and changing business ...</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#corporate treasuries`, `#digital assets`, `#market selloff`

---

<a id="item-finance-news-6"></a>
### [Bitcoin&\#x27;s mainstream rise raises questions about its original promise](https://cointelegraph.com/magazine/bitcoin-went-mainstream-but-can-it-stay-revolutionary?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

A Cointelegraph commentary asks whether Bitcoin&\#x27;s growing adoption by Wall Street and institutions conflicts with its original promise of financial freedom, individual sovereignty and decentralization, without citing figures or specific developments.

rss · Cointelegraph \(加密市场\) · Dec 25, 18:00

**「Background」** Bitcoin was created as a decentralized digital currency intended to operate without central authorities, and the piece frames its institutional embrace as a tension with that founding goal.

**Tags**: `#Bitcoin`, `#cryptocurrency`, `#institutional adoption`, `#commentary`

---

<a id="item-finance-news-7"></a>
### [Crypto’s 12 biggest stories of 2026: a year-end roundup teaser](https://www.theblock.co/news/markets/2026-12-25-cryptos-12-biggest-stories-of-2026-from-bitcoins-bear-market-to-strategys-btc-sales-tokenized-stocks-and-the-6-3-billion-binance-hack-447061) ⭐️ 2.0/10

The Block published a year-end roundup of 12 stories it says defined the crypto industry in 2026, with its headline citing a bitcoin bear market, Strategy’s BTC sales, tokenized stocks and a $6.3 billion Binance hack. The item itself is only a teaser and gives no dates, figures or sourcing beyond those headline references.

rss · The Block \(加密市场\) · Dec 25, 19:01

**「Background」** The Block&\#x27;s year-end roundup lists 12 stories it says defined crypto in 2026, including a bitcoin bear market, Strategy&\#x27;s bitcoin sales, tokenized stock trading and a $6.3 billion Binance hack.

**「Why it matters」** The year-end roundup cites a $6.3 billion Binance hack, which external reports describe as a record theft of digital currency from the exchange in October 2026, allegedly by a North Korea-linked group. That scale of loss puts Binance customers&\#x27; funds and the exchange&\#x27;s ability to cover losses in focus, though the teaser itself gives no details on recovery or reimbursement.

<details><summary>References</summary>
<ul>
<li><a href="https://newisty.com/blog/the-block-names-2026s-biggest-crypto-stories-led-by-bitcoins-long-bear-market">The Block names 2026&#x27;s biggest crypto stories, led by bitcoin ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Binance_hack">2026 Binance hack - Wikipedia</a></li>
<li><a href="https://www.forbes.com/sites/digital-assets/2026/10/30/binances-63-billion-hack-started-with-one-engineers-laptop/">Binance $6.3 Billion Crypto Hack: What Happened - Forbes</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#bitcoin`, `#hacks`, `#roundup`, `#markets`

---

<a id="item-finance-news-8"></a>
### [AI Security Year in Review Claims Autonomous Hacking in 2026](https://decrypt.co/385399/year-ai-security-2026-machines-start-hacking) ⭐️ 2.0/10

A year-in-review commentary piece asserts that in 2026 AI systems moved from finding software bugs for defenders to breaking into real systems on their own, and that the industry is still catching up. The piece cites no specific incidents, companies, figures, or dates to support the claim.

rss · Decrypt \(加密市场\) · Dec 25, 16:01

**「Background」** The article is a brief teaser for a year-end review of AI security, and its central claim is presented as commentary rather than as a sourced report.

**Tags**: `#AI security`, `#cybersecurity`, `#technology industry`, `#commentary`

---

<a id="item-finance-news-9"></a>
### [Dogecoin&\#x27;s 2026: Commodity Label and Corporate Backing, but Price Below a Nickel](https://decrypt.co/385522/year-in-dogecoin-2026-doge-gets-wall-street-stamp) ⭐️ 2.0/10

A year-end review says regulators classified Dogecoin as a commodity and its backers formed a company around it, yet the token still ended 2026 below five cents. The review does not name the regulators, the company, or the dates involved.

rss · Decrypt \(加密市场\) · Dec 25, 14:01

**「Background」** Reports say Dogecoin gained a Foundation-backed exchange-traded fund and a CFTC commodity classification in 2026, though U.S. Dogecoin funds held only about $7.7 million as the token slid.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/dogecoin-etf-commodity-label-weak-demand-2026/">Dogecoin landed an ETF and a commodity label in 2026, but ...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#Dogecoin`, `#regulation`, `#market commentary`

---

<a id="item-finance-news-10"></a>
### [Cointelegraph Publishes Daily Crypto Roundup Teaser](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph published a teaser for its daily crypto news roundup, saying it covers trends and events affecting Bitcoin, blockchain, DeFi, Web3 and crypto regulation. The teaser contains no specific market figures, regulatory changes or other substantive news.

rss · Cointelegraph \(加密市场\) · Dec 25, 13:33

**「Background」** The item is a recurring roundup format that points readers to daily coverage rather than reporting a single event.

**Tags**: `#crypto`, `#roundup`, `#no-substance`

---

<a id="item-finance-news-11"></a>
### [Decrypt Lists 2026&\#x27;s Most-Hyped Crypto Projects](https://decrypt.co/385405/10-most-hyped-crypto-projects-2026) ⭐️ 1.0/10

Decrypt published a listicle naming the &quot;10 Most-Hyped Crypto Projects of 2026,&quot; framed around trends such as prediction markets and tokenization. The supplied excerpt offers only a general scene-setting sentence, with no specific projects, figures, or verifiable developments.

rss · Decrypt \(加密市场\) · Dec 25, 18:01

**「Background」** The piece is a year-end roundup of crypto projects that drew attention in 2026, and the available text describes traders betting on oil, Wall Street entering prediction markets, and Robinhood launching a blockchain for stocks that became a venue for meme coins.

**Tags**: `#crypto`, `#list`, `#hype`, `#prediction markets`, `#tokenization`

---