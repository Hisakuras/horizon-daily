---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 78 items, 20 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean proof claims resolution of singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [Tencent&\#x27;s Hy4 and HyProver Solve 65 of 140 Open Math Problems](#item-tech-news-2) ⭐️ 8.0/10
3. [Tianwen-2 Completes First Sampling of Asteroid 2016HO3](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepMind open-sources Formal Papers with Lean 4 formalizations of ~28,000 papers](#item-tech-news-4) ⭐️ 8.0/10
5. [NSA Weighs Limits on AI Cryptography Research as Labs Pause Work](#item-tech-news-5) ⭐️ 8.0/10
6. [llama.cpp b13030 adds native FP8 support to Metal](#item-tech-news-6) ⭐️ 7.0/10
7. [Interactive site explores elliptic-curve discrete-log attack costs](#item-tech-news-7) ⭐️ 7.0/10
8. [Gurman: Apple Discussed an App Store for AI Agents](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Payward Gets Conditional OCC Approval for National Trust Bank](#item-finance-news-1) ⭐️ 6.0/10
2. [Meta Removes 1.5 Million Teen Accounts After Australia Ban](#item-finance-news-2) ⭐️ 6.0/10
3. [NSA Weighs Limits on AI Cryptography Research After Labs Pause Work](#item-finance-news-3) ⭐️ 6.0/10
4. [France’s DeFi liability proposal could leave platforms paying](#item-finance-news-4) ⭐️ 5.0/10
5. [NSA Weighs Limits on AI Cryptography Research, Reuters Reports](#item-finance-news-5) ⭐️ 4.0/10
6. [Ethereum Foundation Questions Tornado Cash Cryptography](#item-finance-news-6) ⭐️ 4.0/10
7. [Vitalik Buterin Warns Ethereum Validator Cryptography May Be Weakened](#item-finance-news-7) ⭐️ 4.0/10
8. [Ethereum Foundation Warns Tornado Cash Users Over Weak Cryptography](#item-finance-news-8) ⭐️ 4.0/10
9. [OpenAI and Anthropic Back Faster Shift to Post-Quantum Cryptography](#item-finance-news-9) ⭐️ 3.0/10
10. [Cointelegraph Digest Teaser References Crypto Struggles and AI–NSA Speculation](#item-finance-news-10) ⭐️ 2.0/10
11. [Saylor Says Bitcoin Cryptography Secure Against Quantum Threats, Hints at More BTC Buys](#item-finance-news-11) ⭐️ 2.0/10
12. [Crypto Daily Roundup Article Contains No Actual News](#item-finance-news-12) ⭐️ 1.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean proof claims resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean formalization claiming to resolve the resolution of singularities problem is circulating, hosted at an IAS-affiliated URL \(math.ias.edu/~bhatt/resolutions/\). The claim has drawn significant expert interest but remains unverified; the source is a bare index page with no accompanying paper or author attribution. Resolution of singularities in characteristic zero was proved by Heisuke Hironaka, work that earned him a Fields Medal, and the general problem has remained open for decades. No independent check of the Lean proof has been reported.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Resolution of singularities asks whether the singular points of an algebraic variety can be replaced by a smooth variety via a controlled transformation. Commenters note that Heisuke Hironaka received a Fields Medal for proving a restricted version of the problem, and that the general case has remained open for roughly 60 years. The claim here is a Lean formalization, meaning the argument is intended to be machine-checked by the Lean proof assistant rather than only peer-reviewed by hand.

**「Community reaction」** Commenters flagged the mathematical stakes, with one noting Hironaka won a Fields Medal for a restricted version and that the problem has stayed open for roughly 60 years. Another argued the more notable story may be the anonymity itself, asking who would spend what they estimated as millions of dollars in inference to drop such a result without attribution. A commenter pointed to ongoing discussion on the Lean Prover Zulip, and others asked what the result would mean outside pure mathematics, including whether it bears on singularities in attempts to combine general relativity and quantum mechanics.

**Tags**: `#formal-verification`, `#Lean`, `#mathematics`, `#AI-assisted-proofs`, `#algebraic-geometry`

---

<a id="item-tech-news-2"></a>
### [Tencent&\#x27;s Hy4 and HyProver Solve 65 of 140 Open Math Problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent research describes Hy4, an open-source model with 800B total and 50B active parameters, and HyProver, a multi-agent theorem-proving system, as solving 65 of 140 open mathematical benchmark problems. According to a commenter&\#x27;s breakdown of the source, 52 problems were solved by the standalone Hy4 model and 13 more when Hy4 was paired with HyProver. The results come from Tencent&\#x27;s own benchmark and have not been independently verified, and the source page itself was not available for review.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** Lean is an interactive theorem prover and programming language in which proofs are machine-checked, so a model can attempt a proof, have Lean reject it, and retry — the feedback loop commenters point to as central to these results. Tencent&\#x27;s Hy4 is an open-weight model family; the Hugging Face listing for tencent/Hy4-preview describes it as a new flagship generation with a published benchmark appendix and known limitations. The reported 65-of-140 result combines 52 problems solved by the standalone Hy4 model with 13 more solved when it was paired with HyProver, Tencent&\#x27;s multi-agent theorem-proving system.

**「Why it matters」** The reported results suggest that a model far smaller than some of its comparison targets can contribute to open problems when paired with a Lean-based proving harness, which is the practical takeaway for teams evaluating open models for formal mathematics. Because the benchmark is vendor-run, developers should treat the 65/140 figure as a claim to reproduce rather than an established capability.

**「Community discussion」** Commenters debated what the numbers actually show: one noted Hy4&\#x27;s modest score on the Artificial Analysis Intelligence index relative to larger comparison models, while another clarified that 65 is the count of solved problems, not the age of a single problem. A commenter running the AutoFormBench Lean formalization benchmark reported Hy4-Flash at 32% on a 74-question subset, behind Astra 6.2 at 74% and 6.0 at 63%, and another argued that Lean&\#x27;s trial-and-error feedback loop, not model intelligence, does most of the work.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight models...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source-models`, `#theorem-proving`, `#Lean`, `#AI-for-math`, `#benchmarks`

---

<a id="item-tech-news-3"></a>
### [Tianwen-2 Completes First Sampling of Asteroid 2016HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

China&\#x27;s Tianwen-2 probe reportedly completed its first sampling of asteroid 2016HO3 on Saturday, with the China National Space Administration confirming samples were successfully collected. The spacecraft autonomously aligned with the sampling zone from 30 meters above the surface, descended vertically, touched down at 11:59, and ascended after sampling. 2016HO3 is described as the smallest body yet targeted for sampling; since rendezvousing with it on July 1, 2026, Tianwen-2 has gathered high-resolution images, spectral data, and thermal radiation data. The mission plans further sampling and science work before departing for Earth in April 2027.

telegram · zaihuapd · Dec 6, 07:39

**「Background」** Tianwen-2 is China&\#x27;s first asteroid exploration mission; it launched from Xichang on May 28, 2025, carrying an orbiter, a return module, and deployable and remote cameras. The spacecraft rendezvoused with 2016HO3 on July 1, 2026, and has since collected high-resolution images, spectral data, and thermal radiation data, according to the source. The reported sampling is therefore the operational phase of a mission that began with that 2025 launch and 2026 rendezvous.

**「Impact」** The autonomous 30-meter standoff targeting and vertical descent demonstrate that Tianwen-2&\#x27;s guidance can operate at close range around a very small body, a condition relevant to future low-gravity sampling missions. The samples&\#x27; return is not expected until after the April 2027 departure, so the scientific value of the collected material remains unconfirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Planetary_Exploration_of_China">Planetary Exploration of China - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#space technology`, `#autonomous navigation`, `#robotics`, `#asteroid sampling`, `#science news`

---

<a id="item-tech-news-4"></a>
### [DeepMind open-sources Formal Papers with Lean 4 formalizations of ~28,000 papers](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a collection of AI-generated Lean 4 formalizations of mathematics and computer science papers spanning 43 repositories. The initial release covers nearly 28,000 papers, with formalizations checked by the Lean 4 kernel. DeepMind flagged 1,109 papers as having &quot;key conclusions falsified,&quot; and expects some of these flags to be errors, noting that theorem statements may diverge from the original papers. The source is a short Telegram post, so the figures and the nature of the flags are not independently verified.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Formal Papers builds on Lean 4, the interactive theorem prover whose kernel checks each proof for correctness, and on PaperLib, a shared library of reusable definitions, structures, and theorems that the collection is built on, per the project&\#x27;s GitHub page. The corpus is released under Apache 2.0, according to a secondary report.

**「Impact」** Because the formalizations are AI-generated and only kernel-checked, a &quot;falsified&quot; flag may reflect a mis-transcribed theorem statement rather than an error in the original paper, so readers should treat the 1,109 flags as leads to inspect rather than confirmed refutations. The corpus gives Lean users a large body of machine-checkable material to audit and reuse.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google- deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://temavorobey.com/articles/google-deepmind-formal-papers-arhiv-statey-v-lean-4">Google DeepMind Formal Papers : 24 205 статей в Lean 4 от ИИ</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#open source`, `#DeepMind`

---

<a id="item-tech-news-5"></a>
### [NSA Weighs Limits on AI Cryptography Research as Labs Pause Work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reported that the U.S. National Security Agency is considering restricting AI companies&\#x27; cryptography research, including requiring researchers to hold security clearances and giving the NSA priority access to major AI findings that break encryption. According to two people familiar with the matter cited by Reuters, Google, OpenAI, and Anthropic have paused such research at the NSA&\#x27;s request. The report says clearance requirements would amount to the tightest U.S. cryptography restrictions since the 1990s. OpenAI and Anthropic said on Saturday that slowing legitimate research would not stop adversaries from making similar discoveries.

telegram · zaihuapd · Dec 7, 01:24

**「背景」** 据路透社报道，美国国家安全局（NSA）正在考虑对 AI 密码学研究施加限制，包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 破解密码的重大发现。报道称，谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究，其中谷歌自 11 月起、Anthropic 自 10 月起暂停。若安全许可要求落地，这将是 1990 年代以来美国最严格的密码技术限制。

**「Impact」** If adopted, clearance requirements would change how AI labs staff and publish cryptography work, and the reported pause already interrupts research at three named companies. The source does not specify which projects are affected or whether the pause is temporary.

**「Community discussion」** Hacker News commenters drew parallels to 1990s encryption restrictions and speculated that the NSA may believe major classical weaknesses exist in widely used cryptographic schemes, though this is opinion rather than established fact. Others questioned what legal authority the NSA would rely on and criticized the move as picking winners and losers among companies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#AI research`, `#NSA`, `#industry news`

---

<a id="item-tech-news-6"></a>
### [llama.cpp b13030 adds native FP8 support to Metal](https://github.com/ggml-org/llama.cpp/releases/tag/b13030) ⭐️ 7.0/10

llama.cpp build b13030 adds native F8\_E4M3 \(FP8\) dequantization and kernels to the Metal backend, covering MUL\_MAT, MUL\_MAT\_ID, GET\_ROWS, CPY, ADD, SET\_ROWS and FLASH\_ATTN\_EXT. The release reports that the Qwen3.8-27B-NVFP4 model now runs fully on Metal, with graph splits dropping from 290 to 2, prompt processing rising from 4.5 t/s to about 340 t/s and generation from about 3 t/s to about 25 t/s. F8 MUL\_MAT and MUL\_MAT\_ID are rejected when the K dimension is not a multiple of 32, and unaligned-k F8 MUL\_MAT falls back to the mat-vec path. The release cites test-backend-ops results including 556/556 F8\_E4M3 and 5604/5604 FLASH\_ATTN\_EXT passes, measured on an M5 Ultra Mac Studio and M5 Max/M2 Ultra hardware.

github · github-actions\[bot\] · Dec 6, 13:51

**「Background」** llama.cpp&\#x27;s Metal backend previously handled quantized weight formats such as Q8\_0 natively, but FP8 \(F8\_E4M3\) tensors had no dedicated Metal kernels, so FP8/NVFP4 models could not execute fully on Apple GPUs. This build adds F8\_E4M3 dequantization and kernels for MUL\_MAT, MUL\_MAT\_ID, GET\_ROWS, CPY, ADD, SET\_ROWS and FLASH\_ATTN\_EXT, with F8 MUL\_MAT requiring a K dimension that is a multiple of 32 and otherwise falling back to the mat-vec path.

**「Impact」** Apple-silicon users running FP8 or NVFP4 quantized models can now keep those operations on the GPU instead of splitting the graph, which the release ties to the large throughput gains. The K-alignment requirement means models whose matmul K dimension is not a multiple of 32 will not use the F8 MUL\_MAT paths, so users should check model shapes before expecting the reported speedups.

**Tags**: `#llama.cpp`, `#Metal`, `#FP8`, `#LLM inference`, `#quantization`

---

<a id="item-tech-news-7"></a>
### [Interactive site explores elliptic-curve discrete-log attack costs](https://ecdlp.live/) ⭐️ 7.0/10

A Hacker News thread discusses ecdlp.live, an interactive site and leaderboard that demonstrates breaking elliptic-curve discrete logs on toy or model curves rather than production curves. Commenters frame the site as a way to show a gradient of attack effort and cost across model curves; tptacek estimates that a demonstrated exploit against P-256 at roughly 80 bits of security would still cost an eight-figure sum, or seven figures with AI assistance. The item is a demonstration and discussion, not a research breakthrough, and several claims in the thread are speculative or unverified.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Background」** Elliptic-curve discrete logs underpin the security of widely used curves such as P-256 and of pairing-friendly curves like BN254, which SNARK-based systems rely on. The discussion around this site coincides with an Ethereum Foundation security warning that BN254 should now be treated as insecure, including against classical, non-quantum attackers, and that Tornado Cash users should withdraw funds while Ethereum&\#x27;s main network and regular wallets remain safe.

**「Why it matters」** The thread highlights that curve security margins are about attack cost, not just bit counts: NelsonMinar notes BN254 is used in production at a work factor of 2^100 while the Ethereum Foundation is reportedly warning it is no longer safe. That makes the site&\#x27;s cost-gradient framing relevant to teams choosing curves, though the linked warning is a commenter&\#x27;s claim rather than something verified here.

**「Discussion」** Commenters debated the site&\#x27;s framing: tptacek reads it as a bet that demonstrating a new attack on model curves will soon be valuable, while cillian64 said the title led them to expect a hand-calculation exercise. angry\_octet criticized the typography for making 2^126 read like 2^1 26, and int32\_64 speculated about the economics of cracking an old 80-bit DSA key.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/06/tornado-cash-at-risk-ethereum-foundation-calls-bn254-insecure-urges-user-withdrawals/">Tornado Cash at Risk: Ethereum Foundation Calls BN254 Insecure,...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic-curves`, `#security`, `#discrete-log`, `#hacker-news`

---

<a id="item-tech-news-8"></a>
### [Gurman: Apple Discussed an App Store for AI Agents](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

Bloomberg reporter Mark Gurman said on December 6 that Apple has internally discussed creating an App Store for AI agents. One idea would automatically install a companion agent when a user downloads an iPhone app, similar to how apps can currently bundle iMessage extensions. Gurman said iOS 27 already contains a hidden mechanism that adds Siri extensions such as &quot;Ask ChatGPT&quot; when an app is installed, and that Apple can remotely disable extensions through configuration updates; ChatGPT is currently the only entry on the whitelist. Gurman estimated the App Store business generates more than $20 billion in annual revenue and said bundling agents with apps would let Apple preserve its existing model. The report is based on Gurman&\#x27;s account and has not been confirmed by Apple.

telegram · zaihuapd · Dec 7, 02:01

**「背景」** 苹果现有的 App Store 允许应用附带 iMessage 扩展等组件，古尔曼的设想正是把这一模式延伸到 AI 智能体：用户安装应用时自动装入配套智能体。报道还称 iOS 27 已内置隐藏机制，可在安装应用时添加“Ask ChatGPT”等 Siri 扩展，苹果能通过配置更新远程封禁扩展，目前白名单中仅有 ChatGPT。

**「Impact」** If Apple adopts the bundling approach, developers distributing AI agents on iPhone would likely need to ship them alongside a conventional app rather than as standalone listings, and Apple&\#x27;s remote configuration control over Siri extensions would give it a way to restrict which agents can run. The reported whitelist containing only ChatGPT suggests third-party agents currently have no general path into Siri.

**Tags**: `#AI 智能体`, `#Apple`, `#App Store`, `#Siri`, `#平台生态`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Payward Gets Conditional OCC Approval for National Trust Bank](https://cointelegraph.com/news/payward-wins-conditional-occ-approval-for-us-national-trust-bank?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Payward, the parent company of crypto exchange Crypto.com, received conditional approval from the Office of the Comptroller of the Currency \(OCC\) to establish a federally regulated national trust bank focused on crypto custody. The approval is conditional, meaning the bank can proceed only after meeting the OCC&\#x27;s requirements, and the source did not specify those terms or a timeline.

rss · Cointelegraph \(加密市场\) · Dec 6, 14:08

**「Background」** Payward is the parent company of crypto exchange Kraken, and it applied for the national trust bank charter in May, according to CoinDesk. The OCC is the federal agency that charters and supervises national banks in the US.

**「Impact」** The approval affects crypto firms seeking federally supervised custody, since a national trust bank charter places them under OCC oversight rather than a state-by-state regime. Community banks have sued the OCC over its crypto charter approvals, arguing the lighter regulation gives crypto trust banks an unfair competitive advantage, so the outcome of that challenge could shape how far this approval extends.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/policy/2026/12/04/kraken-parent-payward-clears-key-hurdle-to-become-u-s-crypto-trust-bank">Kraken parent Payward wins conditional approval for U.S. national ...</a></li>
<li><a href="https://bex.co/blog/2026/03/13/occ-crypto-bank-charter-race-eleven-companies-banking-lawsuit">The OCC Crypto Bank Charter Race: Eleven Companies... | bex.co</a></li>
<li><a href="https://news.treeofalpha.com/news/rain-seeks-us-trust-bank-charter-days-after-occ-sued-over-crypto-charters-muw4yto3ot">Rain seeks US trust bank charter days after OCC sued over crypto ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#banking charter`, `#OCC`, `#custody`, `#fintech`

---

<a id="item-finance-news-2"></a>
### [Meta Removes 1.5 Million Teen Accounts After Australia Ban](https://cointelegraph.com/news/meta-has-cut-15m-teen-accounts-following-australia-social-media-ban-reuters?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Meta reportedly removed 1.5 million teen accounts in response to Australia&\#x27;s social media ban, which took effect last December to address concerns about children&\#x27;s health, according to Reuters. The report gives no baseline for Meta&\#x27;s total teen accounts in Australia or details on how the removals were enforced.

rss · Cointelegraph \(加密市场\) · Dec 6, 10:40

**「Background」** Australia became the first country to ban under-16s from social media in December 2025, and Meta said it removed 1,536,000 Australian Facebook and Instagram accounts for under-16s in the ban&\#x27;s first year.

<details><summary>References</summary>
<ul>
<li><a href="https://www.straitstimes.com/asia/australianz/meta-says-australia-social-media-ban-hit-1-5-million-teen-accounts-in-first-year">Meta says Australia social media ban hit 1.5 million teens</a></li>
<li><a href="https://www.binance.com/en/square/post/395869253941367">Meta : Australia ’s Social Media Ban Affected More Than 1.5 Million...</a></li>
<li><a href="https://www.theguardian.com/australia-news/2025/dec/09/australia-under-16-social-media-ban-begins-apps-listed">Millions of children and teens lose access to accounts ... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#social media regulation`, `#Australia`, `#Meta`, `#platform compliance`, `#youth online safety`

---

<a id="item-finance-news-3"></a>
### [NSA Weighs Limits on AI Cryptography Research After Labs Pause Work](https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823) ⭐️ 6.0/10

Reuters reports the NSA is considering restrictions on AI-powered cryptography research after Google, OpenAI, and Anthropic paused related work. The pause followed OpenAI and Anthropic&\#x27;s disclosure on Saturday that their unreleased models found weaknesses in some internet cryptography.

rss · The Block \(加密市场\) · Dec 6, 21:53

**「Background」** The National Security Agency is the U.S. Defense Department intelligence agency responsible for signals intelligence and protecting national security systems. The reported review follows OpenAI and Anthropic&\#x27;s disclosure on Saturday that their unreleased models found weaknesses in some internet cryptography.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/National_Security_Agency">National Security Agency - Wikipedia</a></li>
<li><a href="https://www.usa.gov/agencies/national-security-agency">National Security Agency ( NSA ) | USAGov</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#cryptography`, `#national security`, `#tech policy`, `#OpenAI`

---

<a id="item-finance-news-4"></a>
### [France’s DeFi liability proposal could leave platforms paying](https://cointelegraph.com/opinion/frances-defi-liability-proposal-could-leave-platforms-paying?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

An opinion article argues that France’s proposed DeFi liability rules could make licensed crypto platforms responsible for failures in decentralized finance protocols, potentially pushing European users toward less regulated access. The article does not specify the proposal’s text, scope, timeline, or any figures.

rss · Cointelegraph \(加密市场\) · Dec 6, 14:00

**「Background」** The proposal sits alongside the EU&\#x27;s MiCA framework, which sets licensing rules for crypto asset service providers across the bloc; the article argues France&\#x27;s approach could extend liability for decentralized finance protocol failures to licensed platforms. The source does not detail the proposal&\#x27;s text, scope, or timeline.

**「Who could be affected」** If adopted, the proposal would expose licensed crypto platforms that help users reach DeFi protocols to liability for those protocols&\#x27; failures, potentially raising their compliance costs and prompting some European users to seek less regulated access routes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/france-proposes-defi-platform-liability-in-mica-response">France Proposes DeFi Platform Liability in MiCA Response | KuCoin</a></li>
<li><a href="https://www.cryptobreaking.com/">Crypto Breaking News | Latest Crypto &amp; Bitcoin News</a></li>

</ul>
</details>

**Tags**: `#DeFi regulation`, `#France`, `#crypto policy`, `#MiCA`, `#platform liability`

---

<a id="item-finance-news-5"></a>
### [NSA Weighs Limits on AI Cryptography Research, Reuters Reports](https://cointelegraph.com/news/nsa-mulls-restrictions-on-ai-powered-cryptography-research-reuters?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

The US National Security Agency is reportedly considering restrictions on AI-powered cryptography research, and Google, OpenAI and Anthropic have already paused some work at its request, according to a Reuters-sourced report. The report gives no details on the scope, timing or mechanism of any proposed restrictions, and the claims are attributed and unconfirmed.

rss · Cointelegraph \(加密市场\) · Dec 7, 00:57

**「Background」** Reuters reported that the NSA is weighing security clearances and a first look at significant code-breaking findings from AI labs, and that Google, OpenAI and Anthropic have paused AI cryptography research at the agency&\#x27;s request. Earlier reporting said the companies told the NSA they were making faster-than-expected progress on math that could help unlock encryption.

<details><summary>References</summary>
<ul>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#national security`, `#technology regulation`, `#US government`

---

<a id="item-finance-news-6"></a>
### [Ethereum Foundation Questions Tornado Cash Cryptography](https://cointelegraph.com/news/cryptography-behind-tornado-cash-can-no-longer-be-trusted-ef-says?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

The Ethereum Foundation reportedly warned that the cryptography underlying Tornado Cash, a crypto mixing service, can no longer be trusted, according to Cointelegraph. Cryptographers have questioned the assumptions behind that warning, and the available report gives no technical details or figures.

rss · Cointelegraph \(加密市场\) · Dec 6, 23:49

**「Background」** The warning concerns BN254, the elliptic curve Tornado Cash uses to verify withdrawal proofs; the Ethereum Foundation said Ethereum&\#x27;s main network and funds in ordinary wallets are unaffected, and advised Tornado Cash users to withdraw calmly over the coming weeks, one transaction per deposit \(tool-1-2\). One report put the deposits affected at about $490 million \(tool-1-3\).

**「Who is affected」** Tornado Cash users are being advised to withdraw funds, with one report putting the amount at about $490 million. The Ethereum Foundation said Ethereum&\#x27;s main network, ETH, and tokens in ordinary wallets are not affected and need no action.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation Blog</a></li>
<li><a href="https://www.gncrypto.news/news/ethereum-foundation-urges-tornado-cash-users-to-withdraw-490-million/">Ethereum Foundation Urges Tornado Cash Users to Withdraw $490M</a></li>
<li><a href="https://decrypt.co/384656/tornado-cash-users-told-to-calmly-withdraw-as-ethereum-foundation-flags-bn254-flaw">Tornado Cash Users Told to &#x27;Calmly&#x27; Withdraw Funds as Ethereum ...</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation Blog</a></li>
<li><a href="https://www.gncrypto.news/news/ethereum-foundation-urges-tornado-cash-users-to-withdraw-490-million/">Ethereum Foundation Urges Tornado Cash Users to Withdraw $490M</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#security`, `#Tornado Cash`, `#Ethereum Foundation`, `#crypto regulation`

---

<a id="item-finance-news-7"></a>
### [Vitalik Buterin Warns Ethereum Validator Cryptography May Be Weakened](https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816) ⭐️ 4.0/10

Ethereum co-founder Vitalik Buterin said the elliptic-curve cryptography behind Ethereum validators is &quot;no longer comfortably safe,&quot; citing unnamed &quot;whisper networks&quot; that point to the math being &quot;significantly weakened&quot; rather than confirmed evidence.

rss · The Block \(加密市场\) · Dec 6, 20:13

**「Background」** Ethereum co-founder Vitalik Buterin has previously said the elliptic curve behind validator signatures may be within reach of nation-states, though he did not report an actual break, according to The Defiant. Elliptic-curve cryptography is the math used to create and verify the digital signatures that secure most crypto transactions.

**「Impact」** The claim is unverified and gives no technical specifics, so it does not establish a concrete consequence for Ethereum holders or validators; it signals that the network&\#x27;s signature security is being publicly questioned by its co-founder.

<details><summary>References</summary>
<ul>
<li><a href="https://thedefiant.io/news/security/ethereum-foundation-puts-quantum-and-ai-defenses-first">Ethereum Foundation Puts Quantum and AI Defenses... | The Defiant</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#Ethereum`, `#cryptography`, `#security`, `#unverified claim`

---

<a id="item-finance-news-8"></a>
### [Ethereum Foundation Warns Tornado Cash Users Over Weak Cryptography](https://www.theblock.co/news/ecosystems/2026-12-06-ethereum-foundation-says-widely-used-cryptography-is-weak-urges-tornado-cash-users-to-withdraw-funds-450811) ⭐️ 4.0/10

The Ethereum Foundation warned that widely used cryptography is weak and urged Tornado Cash users to withdraw their funds over the coming weeks, while saying ordinary ETH holders need not act.

rss · The Block \(加密市场\) · Dec 6, 17:14

**「Background」** Tornado Cash is a cryptocurrency mixing service on Ethereum, the blockchain platform whose development was funded by a 2014 ether token sale, according to Wikipedia. The source does not identify the specific cryptographic weakness or explain how it affects Tornado Cash users.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ethereum">Ethereum - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#ethereum`, `#security vulnerability`, `#Tornado Cash`, `#crypto regulation`

---

<a id="item-finance-news-9"></a>
### [OpenAI and Anthropic Back Faster Shift to Post-Quantum Cryptography](https://cointelegraph.com/news/openai-anthropic-say-cryptography-has-weaknesses-but-faces-no-immediate-threat?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

OpenAI and Anthropic said cryptography has long-standing mathematical weaknesses but faces no immediate threat, and backed a faster transition to post-quantum cryptography, according to Cointelegraph. The report gives no figures, timelines, or specific policy actions.

rss · Cointelegraph \(加密市场\) · Dec 6, 07:40

**「Background」** Post-quantum cryptography refers to encryption methods designed to resist attacks from future quantum computers, which are expected to be able to break widely used current schemes. The source gives no further detail on the companies&\#x27; statement or any specific timeline.

**Tags**: `#cryptography`, `#post-quantum`, `#AI companies`, `#technology policy`

---

<a id="item-finance-news-10"></a>
### [Cointelegraph Digest Teaser References Crypto Struggles and AI–NSA Speculation](https://cointelegraph.com/magazine/crypto-fights-back-did-ai-find-a-secret-nsa-backdoor-hodlers-digest?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

A Cointelegraph teaser for its Hodler&\#x27;s Digest column says the crypto industry is &quot;in the fight of its life&quot; as a race toward post-quantum AI \(PQAI\) unfolds, and notes that some cryptographers and politicians believe AI may be uncovering attacks already known to the NSA. The item gives no figures, named events, or verified findings.

rss · Cointelegraph \(加密市场\) · Dec 6, 23:18

**「Background」** The teaser follows an urgent NSA advisory in early December 2026 that cited present AI discoveries, not just future quantum computers, as a reason to speed up the transition to new encryption, and a joint warning joined by eight tech giants \(tool-2-3\). The NSA said frontier AI companies had disclosed recent discoveries affecting the security of some cryptographic systems in use \(tool-2-2\), while reporting also described the agency weighing limits on AI research \(tool-2-1\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.wired.com/story/all-hands-on-deck-how-to-understand-the-nsas-and-big-techs-encryption-warnings/">How to Understand the NSA ’s and Big Tech’s AI Encryption... | WIRED</a></li>
<li><a href="https://www.axios.com/2026/12/03/tech-giants-join-us-in-urgent-encryption-warning">Eight tech giants joined the NSA in urgent AI encryption warning</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#artificial intelligence`, `#national security`, `#speculation`, `#promotional teaser`

---

<a id="item-finance-news-11"></a>
### [Saylor Says Bitcoin Cryptography Secure Against Quantum Threats, Hints at More BTC Buys](https://www.theblock.co/news/business/2026-12-06-michael-saylor-strategy-bitcoin-purchase-quantum-transition-450824) ⭐️ 2.0/10

Michael Saylor said Bitcoin&\#x27;s cryptography remains secure against quantum threats and backed an optional &quot;Quantum Transition,&quot; while hinting at further Bitcoin purchases by Strategy, without giving figures or confirming any transaction.

rss · The Block \(加密市场\) · Dec 6, 22:39

**「Background」** Strategy, formerly MicroStrategy, has built a large Bitcoin treasury largely funded by selling stock, including a reported 1,229-bitcoin purchase for $109 million in late 2025 \(tool-2-2\). Saylor&\#x27;s remarks follow that pattern of periodic purchase announcements rather than a confirmed transaction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ainvest.com/news/strategic-microstrategy-bitcoin-proxy-volatile-market-2601/">The Strategic Value of MicroStrategy as a Bitcoin Proxy in a Volatile...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#cryptocurrency`, `#quantum computing`, `#strategy`, `#market commentary`

---

<a id="item-finance-news-12"></a>
### [Crypto Daily Roundup Article Contains No Actual News](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph published a daily crypto roundup teaser on December 6, 2026, but the available text contains no specific events, figures, or market data—only a description of the topics it would cover, such as Bitcoin price trends, blockchain, DeFi, Web3, and crypto regulation.

rss · Cointelegraph \(加密市场\) · Dec 6, 14:20

**「Background」** Daily roundup posts are recurring format pieces that summarize the day&\#x27;s crypto developments; this one&\#x27;s published excerpt stops at the introductory description, so no substantive news can be reported from it.

**Tags**: `#crypto`, `#bitcoin`, `#daily roundup`, `#no substance`

---