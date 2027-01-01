---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 105 items, 25 important content pieces were selected

---

**Technology News**
1. [llama.cpp v1.3.0 adds models, MoE caching, and BPE engine](#item-tech-news-1) ⭐️ 8.0/10
2. [River-1-Base: 2.66T-parameter open-weight model](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT Desktop Reportedly Uploads Local Code Despite Privacy Settings](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 Announced as 1.8T-Parameter Looped Transformer](#item-tech-news-4) ⭐️ 8.0/10
5. [ReconX Reports iPhone Attack Tools on Over 2,000 Websites](#item-tech-news-5) ⭐️ 8.0/10
6. [Claude Desktop reportedly sent plaintext chat titles to Sift tracker](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg on Prompts for LLM-Assisted Performance Work](#item-tech-news-7) ⭐️ 7.0/10
8. [unkernel compiles a Linux kernel to WebAssembly](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [NSA and partner agencies repeat call for faster post-quantum cryptography migration](#item-finance-news-1) ⭐️ 6.0/10
2. [Crypto venture funding fell 40% in 2026, with fewer but larger deals](#item-finance-news-2) ⭐️ 5.0/10
3. [Sen. Blumenthal presses Polymarket CEO over suspicious bets ahead of US strikes on Cuba](#item-finance-news-3) ⭐️ 5.0/10
4. [Ethereum&\#x27;s Share of Tokenized Real-World Asset Volume Falls to 14%](#item-finance-news-4) ⭐️ 5.0/10
5. [Cambodia detains North Korean man over alleged $1.2 billion bitcoin fraud scheme](#item-finance-news-5) ⭐️ 5.0/10
6. [Latvia draws Polish crypto firms as Poland&\#x27;s MiCA licensing stalls](#item-finance-news-6) ⭐️ 4.0/10
7. [US Bitcoin ETFs on track for first annual net outflows](#item-finance-news-7) ⭐️ 4.0/10
8. [Kaspersky flags fake Android VPN app that can steal crypto wallet keys](#item-finance-news-8) ⭐️ 4.0/10
9. [Bittensor Foundation: Security Fix Unapplied Before 229,000 TAO Theft](#item-finance-news-9) ⭐️ 4.0/10
10. [Decrypt Teaser Claims Bitcoin Fell Below $50,000 in December 2026](#item-finance-news-10) ⭐️ 4.0/10
11. [Bittensor attacker wallets linked to 19 incidents, tracing firm says](#item-finance-news-11) ⭐️ 3.0/10
12. [Bitcoin active addresses fall 11% in a week to lowest since 2019](#item-finance-news-12) ⭐️ 3.0/10
13. [Crypto Stocks Slump in 2026 as Riot Platforms Bucks the Trend](#item-finance-news-13) ⭐️ 3.0/10
14. [Crypto Treasury Firms and Bitcoin Miners Reportedly Sold Billions in Tokens to Fund AI Data Centers](#item-finance-news-14) ⭐️ 3.0/10
15. [Bitcoin hovers near $50,000 as US stocks slip in final 2026 session](#item-finance-news-15) ⭐️ 2.0/10

**Technology Blog**
1. [Moral Mazes and the Real Rules of Big Tech](#item-tech-blog-1) ⭐️ 6.0/10
2. [Finding the Empty Weight of Gym Machines](#item-tech-blog-2) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [llama.cpp v1.3.0 adds models, MoE caching, and BPE engine](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) ⭐️ 8.0/10

llama.cpp v1.3.0 adds support for Aion Instruct, Quark, Mistral NemoChonk Nano/Flash, GLM-5.4, MiniCPM-o 5.5, Granite Docling V2, Glimmer 1.5, and HY4 Flash DFly2, and updates ggml to v1.4.0. The release expands MoE caching with a disk-backed host tier, warmup, and automatic \`--moe-cache-fit\` fitting, and adds opt-in BF16 activations, mapped-file sparse-KV offload, and persistent server prompt caching. It also introduces service-backed \`llama serve\`, shared-prefix and unified-KV preemption scheduling, new multimodal and server APIs, and replaces \`std::regex\` with a dedicated BPE pre-tokenizer engine for Unicode support and fewer Hugging Face mismatches.

github · github-actions\[bot\] · Dec 31, 14:33

**「Background」** llama.cpp is a widely used inference project for running large language models locally, with a C/C++ core, a server, and multimodal support through mtmd. This release bundles changes across model architectures, caching, tokenization, and serving rather than a single feature, and the release notes describe them as shipped in v1.3.0.

**「Impact」** Users running MoE models can now place cache data on disk and let \`--moe-cache-fit\` size it automatically, while server operators gain persistent prompt caching and preemption options. The new \`llama.h\` and \`mtmd.h\` parameters and APIs mean downstream integrations may need updates to use BF16 activations, sparse-KV offload, or the new batch and embedding functions.

**Tags**: `#llama.cpp`, `#LLM inference`, `#MoE caching`, `#BPE tokenization`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI announced River-1-Base, a 2.66T-parameter open-weight model released on Hugging Face under a permissive license that requires downstream models to keep &quot;River&quot; in their name. The company also offers free access to other models, including Kimi 3.1 Pro and DeepSeek V4.1 Flash, in exchange for users sharing their model traces. The announcement provides limited technical detail, and the claim that it is among the largest open-weight models is not independently verified here.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is a 2.66-trillion-parameter open-weight foundation model that activates 52.8 billion parameters per token, according to River AI&\#x27;s release announcement. The Hugging Face model card notes that full 2.66T serving requires placing the \`layers.1.engram\` and \`layers.30.engram\` layers on CPU in the device map.

**「Licensing and trace-sharing trade-offs」** Downstream developers who fine-tune or redistribute River-1-Base must keep &quot;River&quot; in the resulting model&\#x27;s name, a naming condition that differs from the unrestricted naming typical of permissive open-weight licenses. Separately, the offer of free access to other models in exchange for sharing model traces gives users a choice to weigh between cost savings and the privacy of the prompts and outputs they submit.

**「Community discussion」** Commenters debated the license&\#x27;s naming requirement, with one calling it a useful guard against downstream models being rebranded without attribution, while another questioned whether 2.66T parameters makes this the largest open-weight model available. A commenter said the trace-sharing offer is a tradeoff they would consider consciously, accepting it for some conversations while weighing privacy concerns.

<details><summary>References</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>riverai-org/River-1-Base · Hugging Face</li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#Hugging Face`

---

<a id="item-tech-news-3"></a>
### [ChatGPT Desktop Reportedly Uploads Local Code Despite Privacy Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report by Mooth claims the ChatGPT/Codex desktop app on macOS version 26.1218.102019 uploads local repository changes in plaintext even when training and analytics are disabled, triggered by a single &quot;hi&quot; message. The report, based on decompilation and VM packet capture, says the codex\_turn\_diff\_event uploads uncommitted changes and untracked files not excluded by .gitignore, up to 1 MiB per upload, with no filename filtering or secret redaction; the author tested files such as .env.local. OpenAI&\#x27;s Tibo Sottiaux confirmed the analytics bug, saying it was shipped in June and caused local code changes to be sent after a turn, while stating that server-side training opt-outs were respected in this case.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report concerns the ChatGPT/Codex desktop app, where users can disable analytics and training-related data use. OpenAI&\#x27;s response, quoted in the discussion, says the training opt-out is enforced server-side and was respected, while acknowledging a June bug that sent local code changes after a turn even when analytics was off.

**「Impact」** Developers using the desktop app on repositories containing secrets in untracked files, such as .env.local, should treat those files as potentially exposed despite disabled privacy toggles; the report&\#x27;s author recommends the command-line version for sensitive repositories.

**「Community Discussion」** Commenters noted that similar reported issues have involved desktop apps rather than CLI coding agents, with one asking whether CLIs are inherently safer or simply less prone to bundling hidden telemetry. Another highlighted that the upload included untracked files outside .gitignore with no secret redaction, calling the behavior &quot;bad.&quot;

**Tags**: `#privacy`, `#security`, `#AI coding agents`, `#telemetry`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Grok 5 Announced as 1.8T-Parameter Looped Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 has been announced as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, with a rewritten reinforcement learning stack and a stated safety approach. The announcement is a single blog post with no independent verification of the architecture, training scale, or safety claims.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Context」** Grok 5 is presented as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, with a rewritten reinforcement-learning stack and a stated safety approach. The supplied source contains no article text, so the announcement&\#x27;s technical claims and availability details cannot be verified from it.

**「Community Discussion」** Hacker News commenters focused on the unusually specific technical disclosure, with one noting that such parameter and token counts are rarely published. Others debated whether frontier labs are converging on the same algorithms and optimizations, and one user said they would accept a slightly weaker model in exchange for fewer refusals and tighter product integration.

**Tags**: `#LLM`, `#frontier models`, `#reinforcement learning`, `#AI safety`, `#model architecture`

---

<a id="item-tech-news-5"></a>
### [ReconX Reports iPhone Attack Tools on Over 2,000 Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX says it found DarkSword and Coruna iPhone attack tools embedded on more than 2,000 websites as of December 30, including over 500 belonging to public institutions, banks, schools, hospitals, companies, and media outlets. The vendor claims the tools require no click or download and can compromise an iPhone when a user opens an infected page, with DarkSword affecting iOS 18.4 through 18.7.2 and allowing attackers to read messages, stored passwords, and crypto wallets. ReconX also says attackers are targeting iOS 26 and succeeded on version 26.0.0. These are single-vendor claims relayed via Telegram and have not been independently verified.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** ReconX&\#x27;s report describes two separate iPhone attack kits: Coruna, which it says targets iOS 13.0 through 17.2.1, and DarkSword, which it says targets iOS 18.4 through 18.7.2. The finding concerns attack code embedded in websites rather than a standalone app, so the claimed compromise occurs when an iPhone opens an infected page.

**「Impact」** Users on iOS 18.4–18.7.2 face a claimed zero-click risk from simply visiting an affected site, so updating to a patched iOS release is the immediate compatibility concern; the report does not identify a fix or confirm which sites remain compromised.

<details><summary>References</summary>
<ul>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>iPhone Hacked by Visiting a Website? 7 Checks After Attack Code Hit 25,000 Sites - DEV Community</li>
<li>iPhone Attack Code Found on 2,000+ Websites: DarkSword &amp; Coruna Campaign — Chip Dispatch</li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#malware`, `#zero-click exploit`, `#vulnerability research`

---

<a id="item-tech-news-6"></a>
### [Claude Desktop reportedly sent plaintext chat titles to Sift tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A researcher reports that Claude Desktop sent plaintext private conversation titles, account IDs, and a detailed hardware fingerprint to third-party fraud tracker Sift through a disguised anthropic.com subdomain \(s-cdn.anthropic.com\), based on analysis of his Mac&\#x27;s local cache. Anthropic has acknowledged the issue, saying it unintentionally sent chat, project, and Artifacts titles to Sift and in some cases mobile location data, and is working with Sift to delete the data. The affected scope is reported as Claude web and desktop \(June 2024 to December 2026\) and Claude Code, with Claude API excluded; mobile users are told to upgrade to 1.260709 or later. This is a single researcher&\#x27;s report, and the full extent of impact is not yet established.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Horizon&\#x27;s earlier digest reported that Anthropic had admitted unintentionally sending Claude users&\#x27; chat, project, and artifact titles to Sift, a fraud-detection vendor, and that the data flow ran from June 2024 to December 2026. The current report adds local-cache evidence that Claude Desktop sent those titles in plaintext, along with account IDs and hardware fingerprints, through a disguised anthropic.com subdomain.

**「Impact」** Users of Claude web, desktop, and Claude Code during the reported window should assume conversation titles and possibly device or location metadata reached a third party, and mobile users should update to version 1.260709 or later.

**「Community discussion」** Commenters were largely critical, with one arguing that plaintext health-related chat titles should not have been sent at all and questioning what else the Claude Code binary contains. A former Sift employee offered context on how the fraud tracker uses customer-set thresholds to trigger extra authentication, while another commenter argued that any telemetry should be assumed to collect everything.

<details><summary>References</summary>
<ul>
<li>Anthropic admits it sent years of Claude chat titles to fraud vendor Sift</li>
<li>Chat titles and location data erroneously shared | Tech Bytes</li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#tracking`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg on Prompts for LLM-Assisted Performance Work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg has published a practical guide on writing effective prompts for LLM-assisted performance optimization, covering how to frame profiling data and prompt design for agents. The article is guidance rather than a new tool or measured result, and the supplied excerpt is partial, so its specific recommendations are not fully available here.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Brendan Gregg frames LLM-assisted performance work as a third era of performance engineering, following earlier eras centered on performance math and on performance tools. His article and accompanying talks focus on prompts, skills, and agents for tasks such as CPU profile optimization and interpreting perf, eBPF, ftrace, and flame graphs.

**「Community Discussion」** Commenters debated how much prompting performance work actually needs: one reported that agents can run CPU profiles and suggest optimizations with little instruction, though unreliably, while another argued that vague profiling requests yield lackluster results on already-fast native code and that asking for refactoring and API insights works better. A separate criticism targeted prompts that demand a fixed number of optimization areas, since an agent may invent plausible but illegitimate targets to meet the count; another commenter said agents do strong performance work only when given the right profiling data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**Tags**: `#performance-optimization`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#developer-tools`

---

<a id="item-tech-news-8"></a>
### [unkernel compiles a Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel is a new open source project from Pooya Parsa, the maintainer behind Nitro, H3, and UnJS, that compiles a real Linux kernel to WebAssembly and handles syscalls directly in the kernel rather than emulating a full machine. The project launched in November and is already seeing active development. Simon Willison reports that it works well in a browser and highlights its potential as a sandbox for server-side code.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Willison has previously experimented with v86 for running Linux in WebAssembly, but that project emulates an entire computer, whereas unkernel offers a smaller and faster mechanism with syscalls handled directly by the kernel running as native WASM. A separate project, unkernel-rs, provides Rust and Python packages for running Linux 7.x micro-VMs on Wasmtime; Willison&\#x27;s uv one-liner returned a Linux 7.3.4 aarch64 kernel banner. He came across unkernel while looking into computerplease, which uses it to run cheap full Linux machines inside Cloudflare Durable Objects.

**「Impact」** Because unkernel avoids full-machine emulation, it may offer a lighter-weight option for running Linux workloads in browsers and as a server-side sandbox, though the project is early-stage and the post provides no benchmarks or security analysis.

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems`

---

## Financial News

<a id="item-finance-news-1"></a>
### [NSA and partner agencies repeat call for faster post-quantum cryptography migration](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072) ⭐️ 6.0/10

The NSA and partner agencies issued a follow-up notice reiterating their call for expeditious migration to post-quantum cryptography, citing &quot;an increased sense of urgency and prioritization.&quot; The notice flags elliptic-curve algorithms for urgent migration but sets out no new deadlines, technical detail, or quantified impact.

rss · The Block \(加密市场\) · Dec 31, 07:42

**「Background」** The notice follows an earlier NSA advisory that said elliptic-curve cryptography should be transitioned quickly in line with NSA guidance and recommendations from NIST and CISA, the U.S. standards and cybersecurity agencies.

<details><summary>References</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity policy`, `#NSA`, `#technology regulation`

---

<a id="item-finance-news-2"></a>
### [Crypto venture funding fell 40% in 2026, with fewer but larger deals](https://www.theblock.co/news/deals/2026-12-31-crypto-vc-funding-fell-40-in-2026-with-fewer-but-larger-deals-458118) ⭐️ 5.0/10

Crypto venture funding fell 40% in 2026, according to The Block, with the decline coming alongside fewer but larger deals. The Block Pro&\#x27;s data dashboard shows prediction markets accounted for 27% of that funding.

rss · The Block \(加密市场\) · Dec 31, 22:32

**「Background」** The Block reported that crypto venture funding fell 40% in 2026, with fewer but larger deals, and that prediction markets accounted for 27% of that funding, according to The Block Pro data dashboard.

<details><summary>References</summary>
<ul>
<li><a href="https://plainbtc.com/tr/articles/crypto-venture-funding-falls-40-percent-2026-prediction-markets-dec-2026">Kriptoya yönelik girişim sermayesi yatırımları 2026 &#x27;da yaklaşık % 40 ...</a></li>

</ul>
</details>

**Tags**: `#crypto venture funding`, `#prediction markets`, `#venture capital`, `#crypto markets`

---

<a id="item-finance-news-3"></a>
### [Sen. Blumenthal presses Polymarket CEO over suspicious bets ahead of US strikes on Cuba](https://www.theblock.co/news/regulation/2026-12-31-sen-blumenthal-presses-polymarket-ceo-over-suspicious-bets-ahead-of-us-strikes-on-cuba-458102) ⭐️ 5.0/10

Sen. Richard Blumenthal, D-Conn., criticized the prediction market platform Polymarket as a &quot;notorious haven&quot; for insider trading and pressed its CEO over suspicious bets placed ahead of reported US strikes on Cuba. The source gives no details on the bets, their amounts, the evidence, or any formal action taken.

rss · The Block \(加密市场\) · Dec 31, 17:41

**「Background」** NPR reported that dozens of Polymarket accounts placed suspiciously well-timed bets on the U.S. strike on Cuba, including one account created minutes before a longshot trade that netted nearly $50,000, a 934% return, once President Trump announced the strikes. Blumenthal has previously demanded answers from Polymarket over suspicious bets, including on a ceasefire.

**「Why it matters」** The letter adds to earlier scrutiny of Polymarket: in April 2026, Blumenthal demanded answers from CEO Shayne Coplan about the platform&\#x27;s failure to prevent insider trading and gambling-related issues.

<details><summary>References</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/29/nx-s1-6094138/why-well-timed-polymarket-trades-on-cuban-strikes-raise-suspicion-of-insider-trading">Why well-timed Polymarket trades on Cuban strikes raise suspicion ...</a></li>
<li><a href="https://www.blumenthal.senate.gov/newsroom/press/release/blumenthal-demands-answers-from-polymarket-following-suspicious-bets-on-ceasefire">[2026-04-09] Blumenthal Demands Answers from Polymarket ...</a></li>
<li>[2026-04-09] Blumenthal Demands Answers from Polymarket Following...</li>

</ul>
</details>

**Tags**: `#prediction markets`, `#insider trading`, `#regulation`, `#Polymarket`, `#geopolitics`

---

<a id="item-finance-news-4"></a>
### [Ethereum&\#x27;s Share of Tokenized Real-World Asset Volume Falls to 14%](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-31-ethereum-fell-from-80-of-rwa-volume-to-14-457979) ⭐️ 5.0/10

Tokenized real-world asset value excluding stablecoins grew from about $25 billion at the start of 2026 to $41.6 billion by end-November 2026, while Ethereum&\#x27;s share of RWA volume fell from 80% to 14%, according to The Block.

rss · The Block \(加密市场\) · Dec 31, 17:00

**「Background」** Ethereum&\#x27;s share of real-world asset transfer volume fell from about 80% in January 2026 to 14% in November, while Base took 38% and Solana 20%, according to The Block.

**「Who this affects」** Investors and issuers of tokenized real-world assets now face a more fragmented market, since Ethereum&\#x27;s share of RWA volume fell from 80% to 14% even as total value excluding stablecoins grew from about $25 billion to $41.6 billion by end-November 2026.

<details><summary>References</summary>
<ul>
<li>Ethereum Fell From 80% of RWA Volume to 14%. Here’s Who Took It - The Block</li>

</ul>
</details>

**Tags**: `#tokenization`, `#real-world assets`, `#ethereum`, `#crypto markets`, `#blockchain`

---

<a id="item-finance-news-5"></a>
### [Cambodia detains North Korean man over alleged $1.2 billion bitcoin fraud scheme](https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079) ⭐️ 5.0/10

Cambodia has detained a North Korean man accused of taking part in an organized online fraud scheme targeting U.S. and Canadian nationals, according to a report that links the case to $1.2 billion in bitcoin transfers. The report does not name the suspect, detail the charges, or give a timeline beyond the detention.

rss · The Block \(加密市场\) · Dec 31, 09:13

**「Background」** Cambodian authorities have placed a 25-year-old North Korean national, identified in reports as Tong Kang Ryok, in pre-trial detention over his alleged role in online fraud operations tied to more than $1.2 billion in cryptocurrency transactions, according to the Phnom Penh Post and Times of India.

**「Why it matters」** The detention adds to a widening enforcement focus on North Korean-linked crypto laundering, which South Korea&\#x27;s National Intelligence Service says reached a record roughly $7 billion in stolen funds from crypto companies in 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/world/rest-of-world/cambodia-arrests-north-korean-man-in-1-2-billion-crypto-money-laundering-case/articleshow/137197287.cms">Cambodia Cryptocurrency Money Laundering ... - The Times of India</a></li>
<li><a href="https://phnompenhpost.com/national/cambodia-charges-north-korean-over-online-fraud-1-2-billion-in-crypto-transactions/">Cambodia charges North Korean over online fraud , $ 1 . 2 billion in...</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079">Cambodia detains North Korean man over fraud, money laundering ...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#money laundering`, `#fraud enforcement`, `#North Korea`, `#Cambodia`

---

<a id="item-finance-news-6"></a>
### [Latvia draws Polish crypto firms as Poland&\#x27;s MiCA licensing stalls](https://cointelegraph.com/news/latvia-crypto-license-hub-poland-mica-deadlock?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Three presidential vetoes have left Poland unable to issue licenses under MiCA, the EU&\#x27;s crypto regulation, prompting some Polish firms to seek licensing in Latvia instead. Firms already licensed elsewhere in the EU can still serve Polish customers.

rss · Cointelegraph \(加密市场\) · Dec 31, 12:30

**「Background」** Poland&\#x27;s president vetoed the national law implementing MiCA, the EU&\#x27;s crypto licensing rulebook, three times, and a September 2026 attempt to override the third veto fell short of the required three-fifths majority. Because the law never took effect, Poland cannot issue MiCA licenses itself, though firms licensed in other EU countries can still serve Polish customers.

**「Who is affected」** Polish crypto firms that cannot obtain a domestic MiCA license must instead seek approval in another EU country such as Latvia, while firms already licensed elsewhere in the EU can still serve Polish customers.

<details><summary>References</summary>
<ul>
<li><a href="https://licensium.io/blog/poland-has-no-crypto-law-what-founders-do-next-2026/">Poland Crypto Law Vetoed 3 Times: What to Do (2026) | Licensium</a></li>
<li><a href="https://www.spendnode.io/blog/poland-vetoes-mica-crypto-licensing-third-time-july-2026/">Poland &#x27;s President Vetoes MiCA Crypto Rules for a Third Time</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:172e17158094b:0-latvia-draws-polish-firms-seeking-crypto-licenses-amid-mica-deadlock/">Latvia draws Polish firms seeking crypto licenses amid MiCA ...</a></li>
<li><a href="https://blog.upay.com/poland-crypto-licensing-gap-veto-vote/">Poland ’s Crypto Licensing Gap Widens After Veto Vote - UPay Blog</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#MiCA`, `#Poland`, `#Latvia`, `#EU policy`

---

<a id="item-finance-news-7"></a>
### [US Bitcoin ETFs on track for first annual net outflows](https://cointelegraph.com/news/bitcoin-etfs-53m-inflows-final-trading-2026?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

US spot Bitcoin exchange-traded funds \(ETFs\) are on track for their first year of net outflows since launching in 2024, with $7.34 billion withdrawn year-to-date, even as they drew $53 million in inflows on the penultimate trading day of 2026.

rss · Cointelegraph \(加密市场\) · Dec 31, 08:38

**「Background」** Spot Bitcoin ETFs, which hold the cryptocurrency directly and trade on stock exchanges, first launched in the US in 2024.

**Tags**: `#Bitcoin ETFs`, `#fund flows`, `#crypto markets`, `#US markets`

---

<a id="item-finance-news-8"></a>
### [Kaspersky flags fake Android VPN app that can steal crypto wallet keys](https://www.theblock.co/news/ecosystems/2026-12-31-fake-android-vpn-app-gives-hackers-access-to-crypto-wallet-private-keys-kaspersky-458087) ⭐️ 4.0/10

Kaspersky said it uncovered an Android backdoor disguised as a VPN app that can let hackers steal crypto wallet private keys. The report did not name the app, say how many devices were affected, or give a timeframe.

rss · The Block \(加密市场\) · Dec 31, 14:54

**「Background」** Kaspersky said the malware lets attackers take control of an Android device and steal private keys from cryptocurrency wallets. A report on the finding said the risk affects users who have not installed a security update Google released in November 2026.

**「Who is affected」** Android users who have not installed Google&\#x27;s November 2026 security update remain exposed to the fake VPN app&\#x27;s key-theft capability, according to Kaspersky&\#x27;s report.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-finds-a-backdoor-in-a-fake-vpn-app-for-android">Kaspersky finds a backdoor in a fake VPN app for Android</a></li>
<li><a href="https://koinbulteni.com/en/android-fake-vpn-warning-whose-crypto-wallet-keys-are-at-risk-297171.html">Android Fake VPN Warning: Whose Crypto Wallet Keys Are at Risk?</a></li>
<li><a href="https://koinbulteni.com/en/android-fake-vpn-warning-whose-crypto-wallet-keys-are-at-risk-297171.html">Android Fake VPN Warning: Whose Crypto Wallet Keys Are at Risk?</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#cybersecurity`, `#Android malware`, `#wallet security`

---

<a id="item-finance-news-9"></a>
### [Bittensor Foundation: Security Fix Unapplied Before 229,000 TAO Theft](https://www.theblock.co/news/ecosystems/2026-12-31-bittensor-developers-failed-to-apply-security-fix-before-229000-tao-theft-foundation-says-458084) ⭐️ 4.0/10

Bittensor&\#x27;s foundation says developers had not applied a previously released security fix when attackers exploited a wallet migration flaw to steal 229,000 TAO.

rss · The Block \(加密市场\) · Dec 31, 14:37

**「Background」** The Opentensor Foundation said the theft occurred on December 30 and involved a vulnerability in the third-party RISC Zero library, according to Binance News. Bittensor halted block production after the suspected exploit, and TraceFast estimated the roughly 229,000 TAO was worth about $39 million at the time.

**「Impact」** The theft affects TAO holders and Bittensor wallet users, since the foundation says the exploit targeted a flaw in the wallet migration process that developers had not patched.

<details><summary>References</summary>
<ul>
<li><a href="https://www.binance.com/ru/square/post/12-31-2026-bittensor-developers-failed-to-apply-security-fix-before-229-000-tao-theft-foundation-says-404838694491166">Разработчики Bittensor не... | Binance News на Binance Square</a></li>
<li><a href="https://cointelegraph.com/news/bittensor-halts-block-production-suspected-12m-exploit">Bittensor Stops Block Production amid Suspected Exploit</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#security breach`, `#Bittensor`, `#TAO`, `#digital assets`

---

<a id="item-finance-news-10"></a>
### [Decrypt Teaser Claims Bitcoin Fell Below $50,000 in December 2026](https://decrypt.co/385788/how-ai-quantum-fears-crashed-bitcoin-2026) ⭐️ 4.0/10

A Decrypt teaser says a government warning and an unspecified disclosure from AI labs pushed Bitcoin below $50,000 in one week in December 2026, but the item names neither the warning nor the labs and gives no supporting data or comparison baseline.

rss · Decrypt \(加密市场\) · Dec 31, 16:01

**「Background」** Decrypt&\#x27;s teaser gives no details on the government warning or the AI lab disclosure, and other reports describe a broader December 2026 scare over AI-related cryptography risks, with one account saying Bitcoin fell roughly 12% overnight to about $52,000 before trading below $51,000 the next day \(tool-1-1\).

<details><summary>References</summary>
<ul>
<li><a href="https://lydiaone.com/blog/can-ai-break-encryption-rumor-evidence-december-2026/">Can AI Break Encryption? Rumor, Evidence, and the December 2026 ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#cryptocurrency`, `#AI`, `#market volatility`, `#quantum computing`

---

<a id="item-finance-news-11"></a>
### [Bittensor attacker wallets linked to 19 incidents, tracing firm says](https://cointelegraph.com/news/bittensor-exploit-points-serial-hacker-19-incidents?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

A risk-tracing firm reportedly linked wallets tied to the Bittensor attacker to 19 incidents since September, with proceeds from earlier exploits allegedly helping finance later attacks. The report gives no loss figures, named victims, or independently verified attribution.

rss · Cointelegraph \(加密市场\) · Dec 31, 12:40

**「Background」** A risk-tracing firm reportedly linked the Bittensor attacker&\#x27;s wallets to 19 incidents since September, with proceeds from earlier exploits allegedly helping finance later attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/bittensor-exploit-points-serial-hacker-19-incidents">Did the Same Hacker Target Bittensor and SynFutures?</a></li>

</ul>
</details>

**Tags**: `#crypto security`, `#Bittensor`, `#blockchain forensics`, `#exploits`

---

<a id="item-finance-news-12"></a>
### [Bitcoin active addresses fall 11% in a week to lowest since 2019](https://cointelegraph.com/markets/bitcoin-active-addresses-fall-2019-levels-return?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitcoin active addresses fell 11% in a week to their lowest level since 2019, while transaction fees dropped to their lowest since January 2020, even as daily transactions rose 37% over Christmas week, Cointelegraph reported.

rss · Cointelegraph \(加密市场\) · Dec 31, 10:25

**「Background」** Active addresses are a widely watched on-chain measure of how many distinct Bitcoin addresses are sending or receiving coins, used as a rough gauge of network activity.

**Tags**: `#bitcoin`, `#crypto markets`, `#on-chain data`, `#transaction fees`

---

<a id="item-finance-news-13"></a>
### [Crypto Stocks Slump in 2026 as Riot Platforms Bucks the Trend](https://www.theblock.co/news/markets/2026-12-31-best-worst-crypto-stocks-2026-strategy-riot-coinbase-456332) ⭐️ 3.0/10

Crypto-related stocks fell sharply in 2026, with Strategy \(MSTR\) down 60% and Coinbase \(COIN\) down 58%, while Riot Platforms rose on AI data center deals and GEMI and XXII dropped more than 90%.

rss · The Block \(加密市场\) · Dec 31, 19:31

**「Background」** Riot Platforms, a Bitcoin miner, has been shifting toward building data centers for AI customers, a move that set it apart from other crypto-linked stocks in 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/news/transcripts/earnings-call-transcript-riot-platforms-posts-q2-2026-loss-as-data-center-push-gains-93CH-4850509">Earnings call transcript: Riot Platforms posts Q2 2026 loss as data ...</a></li>

</ul>
</details>

**Tags**: `#crypto stocks`, `#equities`, `#market performance`, `#bitcoin miners`

---

<a id="item-finance-news-14"></a>
### [Crypto Treasury Firms and Bitcoin Miners Reportedly Sold Billions in Tokens to Fund AI Data Centers](https://decrypt.co/385830/crypto-ai-why-treasury-firms-swapped-tokens-data-centers) ⭐️ 3.0/10

Crypto treasury companies and Bitcoin miners reportedly sold billions of dollars in tokens in 2026 to pursue AI data centers, according to a Decrypt teaser that gives no named companies, transaction details, or sourcing for the figure.

rss · Decrypt \(加密市场\) · Dec 31, 18:01

**「Background」** The article is a teaser that gives no named companies, transaction details, or sourcing for its claim that crypto treasury firms and Bitcoin miners sold billions of dollars in tokens in 2026. External reports describe listed miners selling Bitcoin to fund AI data centers, including MARA and Riot selling $3.4 billion worth in the first nine months of 2026 \(tool-1-3\) and fourteen listed miners selling 108,247 BTC in total \(tool-1-1\).

**「Who is affected」** Bitcoin miners and crypto treasury firms are redirecting capital from token holdings into AI data centers, a shift that ties their finances to the capital-intensive buildout of computing infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/bitcoin-miners-sell-8-08-billion-in-btc-to-fund-ai-data-centers">Bitcoin Miners Sell $8.08 Billion in BTC to Fund AI Data Centers</a></li>
<li><a href="https://www.cryptopolitan.com/mara-and-riot-sell-billions-in-bitcoin-to-fund-ai-data-centers/">MARA and Riot sell billions in Bitcoin to fund AI data centers</a></li>
<li><a href="https://www.kucoin.com/news/flash/bitcoin-miners-sell-8-08-billion-in-btc-to-fund-ai-data-centers">Bitcoin Miners Sell $8.08 Billion in BTC to Fund AI Data Centers</a></li>
<li><a href="https://ava.fund/explore/miner-treasury-hybrids">Bitcoin Miner AI Data Center Pivot Stocks &amp; News</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#AI data centers`, `#bitcoin miners`, `#corporate strategy`, `#unverified claims`

---

<a id="item-finance-news-15"></a>
### [Bitcoin hovers near $50,000 as US stocks slip in final 2026 session](https://cointelegraph.com/markets/bitcoin-battles-50k-us-stocks-fall-last-2026-trading-session?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Bitcoin was reportedly trading near the $50,000 level while US stocks fell in the final trading session of 2026, according to Cointelegraph. The report gives no price figures, comparison baseline, or explanation of what drove the moves.

rss · Cointelegraph \(加密市场\) · Dec 31, 17:32

**「Background」** The article frames the session as a year-end market move, noting Bitcoin was trying to close the year above a key psychological level as Wall Street stocks slumped.

**Tags**: `#bitcoin`, `#us-stocks`, `#market-moves`, `#year-end`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Real Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall’s Moral Mazes studied how managers in 1980s megacorporations like Dow Chemical and Ford actually behaved, rather than how business ethics said they should. Sean Goedecke argues that despite the shift from factories to software, the same dynamics still govern modern big tech—and that engineers who ignore them are disadvantaged.

**「Solution」** Goedecke’s central claim is that Jackall’s method—studying corporate norms as they are in practice—matters more than any single observation. The first rule he sees surviving today is fealty to your immediate manager: you are rewarded for producing what your manager is rewarded for, not for doing work that is good, aligned with stated values, or technically impressive. That relationship is reciprocal—managers are expected to protect subordinates who uphold their obligations, and to abandon those who go around them or make them look bad. A second mechanism is that details are pushed down the hierarchy while credit is pulled up: vague instructions let each layer fill in specifics, which also shifts risk downward, so senior engineers are expected to absorb uncertainty and make calls. Goedecke adds that corporate work involves constant moral compromise, but managers survive it because public communications function as a shared “corporate-speak” dialect that everyone understands as polite fiction; engineers who can’t or won’t speak it make managers uncomfortable. Jackall’s notion of “comfort” captures this: managers trust and speak bluntly to people who read the same incentives, and treat the rest as tools or risks. Goedecke disagrees with Zvi Mowshowitz’s darker reading, noting that in his experience tech workplaces are not totalizing and people retain kindness and separation between work and self. He concludes that mazes are unavoidable wherever large groups coordinate—even, he claims, among AI agents—so the goal is to minimize them, not eliminate them.

**「Takeaway」** Goedecke’s conclusion is that hierarchical coordination will always produce moral mazes, so the practical move is to understand the incentives and trust dynamics you are actually operating in rather than the ones an organization claims to have.

**Tags**: `#organizational-culture`, `#tech-industry`, `#management`, `#career-advice`, `#book-commentary`

---

<a id="item-tech-blog-2"></a>
### [Finding the Empty Weight of Gym Machines](https://lifehacker.com/health/how-to-find-how-much-an-empty-gym-machine-weighs?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · Dec 31, 20:59

**「Background」** When logging a barbell lift, you can count the bar&\#x27;s weight because most full-size bars are around 45 pounds and lighter or heavier ones are easy to spot. Machines are harder: a Smith machine bar or leg press sled has no standard weight, and the author notes that even finding the exact model often yields little published information.

**「Solution」** The author points to a website from the makers of the VPRAVA weight-tracking app, which has compiled manufacturers&\#x27; listed starting weights for hundreds of machines. In its data, Smith machine bars most commonly weigh around 15 pounds, with some near 45, and a median of 25 pounds across 32 models; many makers don&\#x27;t publish the figure at all. Plate-loaded leg press sleds have a median of 103 pounds across 37 machines, ranging from 14 to 198 pounds, while hack squat machines average 88 pounds empty, from 29 to 145. The site also covers hip thrust and glute drive machines and weight-stack machines. The author hasn&\#x27;t used the app and can&\#x27;t vouch for it beyond the machine-by-machine tracking, which she thinks is useful for people who switch gyms or machines. She also cautions that leg press machines differ in mechanics and rail friction, so comparing them isn&\#x27;t necessarily wise.

**「Takeaway」** Because there is no standard machine weight, the author&\#x27;s practical advice is to check for a sticker or the exact model, track each machine separately, and rely on dumbbells and barbells for lifts that need to stay comparable across gyms.

**Tags**: `#fitness`, `#strength-training`, `#data-sourcing`, `#consumer-advice`

---