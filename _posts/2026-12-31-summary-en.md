---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 115 items, 25 important content pieces were selected

---

**Technology News**
1. [Ladybird releases Windows alpha of its independent browser engine](#item-tech-news-1) ⭐️ 8.0/10
2. [Five U.S. agencies urge faster post-quantum cryptography migration](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC Talk Demonstrates Terminal Emulator Fingerprinting via Escape Sequences](#item-tech-news-3) ⭐️ 7.0/10
4. [Xiaomi Announces Xiaomi-Robotics-2 Embodied Model](#item-tech-news-4) ⭐️ 7.0/10
5. [Open-source UEFI tool unlocks disabled RTX 40-series GPU cores](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Fed Minutes Point to Further Tightening as Inflation Progress Stalls](#item-finance-news-1) ⭐️ 7.0/10
2. [Crypto Market Cap Falls 58% From 2025 Peak](#item-finance-news-2) ⭐️ 7.0/10
3. [US judge freezes CFTC approvals for stock perpetual contracts](#item-finance-news-3) ⭐️ 6.0/10
4. [South Korea&\#x27;s FTC blocks Naver Financial&\#x27;s bid for Upbit operator Dunamu](#item-finance-news-4) ⭐️ 6.0/10
5. [Trump signs DEATH BETS Act banning prediction-market bets on war and assassination](#item-finance-news-5) ⭐️ 6.0/10
6. [New York aligns stablecoin rules with federal GENIUS Act](#item-finance-news-6) ⭐️ 6.0/10
7. [Crypto hack losses hit record $9 billion in 2026, DefiLlama says](#item-finance-news-7) ⭐️ 6.0/10
8. [Coinbase Confirms $87.5 Million Loss From Christmas Day Hack](#item-finance-news-8) ⭐️ 6.0/10
9. [EU Crypto Platforms Face Jan. 1 Tax Residency Deadline](#item-finance-news-9) ⭐️ 5.0/10
10. [Second test network for Ethereum’s Hegota upgrade goes live](#item-finance-news-10) ⭐️ 5.0/10
11. [21Shares to Close Three Crypto ETFs](#item-finance-news-11) ⭐️ 5.0/10
12. [Wall Street Launched New Crypto Funds as Bitcoin ETFs Faced First Year of Outflows](#item-finance-news-12) ⭐️ 5.0/10
13. [Bittensor Co-Founder Pledges Repayment After $39M Hack](#item-finance-news-13) ⭐️ 4.0/10
14. [Zcash Nears $1K as ZEC Gains Over 80% This Year](#item-finance-news-14) ⭐️ 3.0/10
15. [Report: CME legal challenge could affect Coinbase Bitcoin perpetuals clearing](#item-finance-news-15) ⭐️ 3.0/10
16. [SpaceX Reportedly Cut Off Claude Access After Anthropic Complaint](#item-finance-news-16) ⭐️ 3.0/10
17. [Food Blogger Sarah Bond Reports 44% Website Traffic Growth After Google’s Helpful Content Update](#item-finance-news-17) ⭐️ 2.0/10

**Technology Blog**
1. [When a Smart Thermostat Is Worth the Investment](#item-tech-blog-1) ⭐️ 5.0/10
2. [Insulating Windows for Winter Without Replacing Them](#item-tech-blog-2) ⭐️ 4.0/10
3. [Turning Off Apple Intelligence in iOS 27](#item-tech-blog-3) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird releases Windows alpha of its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, an independent browser engine written from scratch, has published a Windows alpha release. The project is positioning the engine for embedding as well as standalone browsing, and the release is explicitly an alpha rather than a finished browser. No source details on supported Windows versions, download links, or feature completeness were available in the supplied material.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent, from-scratch browser engine that had previously been available on macOS and Linux. The Windows alpha brings the same engine to x64 Windows with a native build, Direct3D rendering, GPU video decoding, sandboxing, and automatic updates.

**「Impact」** Because the engine is not Chromium-based and is offered under a permissive license, developers evaluating it as an embedded rendering backend may now test it on Windows; commenters report using it as a render backend in a terminal graphics framework and expect Electron- or Tauri-style wrappers to follow.

**「Community discussion」** Commenters praised the engine&\#x27;s embedding suitability, small runtime, and speed, with one reporting memory use rising from 112MB on an empty start to about 1.5GB across five or six heavy sites and dropping back to 180MB after closing them. Others reported some canvas-heavy sites and a WebAssembly instrument running slower than Chrome on macOS, and noted that a uBlock Origin build is available for Ladybird.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>

</ul>
</details>

**Tags**: `#browser-engine`, `#ladybird`, `#open-source`, `#windows`, `#web-platform`

---

<a id="item-tech-news-2"></a>
### [Five U.S. agencies urge faster post-quantum cryptography migration](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on December 30 urging accelerated migration to post-quantum cryptography. NIST updated its guidance the same day, deprecating elliptic-curve algorithms smaller than 384 bits and prohibiting them after December 31, 2027. The statement identifies DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and requiring immediate mitigation, while the guidance also sets RSA deprecation after the end of 2028 and planned full prohibition after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** NIST&\#x27;s post-quantum transition plan, NIST IR 8547, had previously set deprecation after 2030 and disallowance after 2035 for RSA and elliptic-curve cryptography in systems following NIST standards. The new joint statement and updated guidance move the elliptic-curve prohibition to December 31, 2027, and set RSA deprecation after 2028 and planned prohibition after 2032.

**「Impact」** Organizations maintaining cryptographic infrastructure should inventory use of P-256, Ed25519, DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography, since the guidance sets concrete deprecation and prohibition dates rather than a general recommendation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.oneleet.com/blog/post-quantum-tls-ssh-nsa-advisory">NSA Post - Quantum Advisory: Are You Exposed? | Oneleet</a></li>
<li><a href="https://doubleoctopus.com/blog/general/post-quantum-identity-security/">Post - Quantum Identity Security : Beyond Stronger Encryption</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#security compliance`, `#elliptic curve cryptography`

---

<a id="item-tech-news-3"></a>
### [CCC Talk Demonstrates Terminal Emulator Fingerprinting via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 talk, &quot;Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color,&quot; demonstrates how terminal emulators can leak identifying information when sent several kilobytes of carefully crafted escape sequences. The presentation covers techniques including Unicode width measurements and response-latency timing, and the accompanying discussion points to concrete tooling such as ttyscan and blessed&\#x27;s Cursor Position Report latency measurement. The talk is a technical deep dive into a niche privacy and security issue rather than a shipped product or measured industry-wide result.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators communicate with applications through escape sequences, and many respond automatically to queries such as Device Attributes and Cursor Position Reports. Those responses can reveal terminal type, capabilities, and behavior even when the application does not know which emulator is running. The ttyscan project, for example, queries a terminal for its type, size, and capabilities and uses Unicode-width measurements and Cursor Position Responses to distinguish emulators when the initial response is not unique.

**「Impact」** Terminal emulators that answer crafted escape sequences can expose identifying details such as software version and screen size, so users connecting to untrusted hosts or services should treat terminal responses as a privacy leak. The talk&\#x27;s demonstrations and the community&\#x27;s ttyscan and Cursor Position Report latency tooling give defenders concrete ways to test their own terminals, while the discussion notes that auto-detection heuristics can be both unreliable and privacy-invasive.

**「Community Discussion」** Commenters added practical detail: jquast said he has worked on the subject for years and pointed to ttyscan for identifying terminals that do not self-identify via unique Unicode width measurements, plus blessed&\#x27;s CPR latency measurement as a strong indicator of emulator software. icecheese described a legitimate use case, noting that an ASCII art editor like Durdraw could render exported PNG or GIF files more accurately if it knew the user&\#x27;s font, while nuc1e0n argued that auto-detecting 256- or 24-bit ANSI support through unreliable heuristics is itself a privacy invasion and that asking the user is preferable.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>
<li><a href="https://pypi.org/project/ttyscan/">ttyscan · PyPI</a></li>
<li><a href="https://github.com/jquast/ttyscan/blob/master/README.rst">ttyscan/README.rst at master · jquast/ttyscan · GitHub</a></li>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies | Tech Bytes</li>
<li>Terminal Emulators Leak Sensitive Metadata via Escape Sequences — TechNewsReel</li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#escape-sequences`, `#security`

---

<a id="item-tech-news-4"></a>
### [Xiaomi Announces Xiaomi-Robotics-2 Embodied Model](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied model it describes as China&\#x27;s first &quot;out-of-the-box ready for real scenarios&quot; model. Xiaomi claims it achieved 78.1% average task progress and 54.2% success across 48 open tasks, and that it drove two robots for 20 continuous hours at a Xiaomi auto factory bin-unpacking station, folding 3,294 bins. The company also says fine-tuning with one-fifth of the data matches the previous generation&\#x27;s full-data performance, and plans to open-source the model and offer an API. All figures are vendor-reported, and the source is a brief social-media summary rather than a technical report.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Xiaomi&\#x27;s earlier Xiaomi-Robotics-U0 and U1 models were 34B autoregressive systems focused on generating and editing robot observations, including multi-view camera images. Xiaomi-Robotics-2 is presented as a generalist model for real-world tasks, with the company claiming it can match the previous generation&\#x27;s full-data performance using one-fifth of the fine-tuning data.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/XiaomiRobotics/Xiaomi-Robotics-U0-4B">XiaomiRobotics/ Xiaomi - Robotics -U0-4B · Hugging Face</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/ Xiaomi - Robotics -U1: Controllable Multi-View...</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#foundation models`, `#open source`, `#Xiaomi`

---

<a id="item-tech-news-5"></a>
### [Open-source UEFI tool unlocks disabled RTX 40-series GPU cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source tool called nv-uefi-unlocker reportedly unlocks soft-disabled compute units on several RTX 40-series GPUs by modifying temporary registers at the UEFI stage, without hardware modification or VBIOS flashing. Community tests cited in the source report an RTX 4050 mobile reaching 3,072 cores, a 20% increase, with a 13% benchmark gain, while an RTX 4080 reportedly matches an RTX 4080 Super and an RTX 4090 reaches 16,896 cores. The tool cannot bypass physical fuses, does not change memory specifications, requires Secure Boot adjustments, and reverts to factory state after power loss; the source notes the results lack independent verification.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** The tool is a Windows UEFI pre-driver unlocker that modifies GPU behavior before NVIDIA&\#x27;s graphics driver initializes, rather than through a traditional firmware modification. Its project documentation says it has been verified on most RTX 20, 30, and 40 series and GTX 16 series GPUs, while Pascal is outside the unlock target.

**「Impact」** Users attempting the unlock must adjust Secure Boot settings and should expect only the soft-disabled cores to become available, since physical fuses and memory specifications remain unchanged.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://wccftech.com/new-nvidia-uefi-gpu-unlocker-brings-up-to-75-higher-ai-compute-performance-to-rtx-20-30-40-series-gpus-on-windows/">New NVIDIA UEFI GPU Unlocker Brings Up To 75% Higher AI...</a></li>

</ul>
</details>

**Tags**: `#GPU`, `#hardware hacking`, `#open source`, `#NVIDIA`, `#UEFI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Minutes Point to Further Tightening as Inflation Progress Stalls](https://cointelegraph.com/news/fed-officials-float-larger-rate-hikes-asinflation-progress-stalls?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 7.0/10

According to the December meeting minutes, almost all Federal Reserve policymakers anticipated further monetary tightening and floated larger rate hikes as inflation progress stalled. Bitcoin held near $48,500 after the minutes were released.

rss · Cointelegraph \(加密市场\) · Dec 30, 21:46

**「Background」** The minutes released Wednesday covered the Federal Reserve&\#x27;s December 8–9 meeting, where nearly all officials saw a need for further rate hikes in 2027 with inflation stuck at an elevated level, and some supported a half-point increase to move inflation closer to the central bank&\#x27;s 2 percent target.

**「Impact」** If the Fed follows through with larger rate hikes, borrowing costs for mortgages, credit cards and business loans could rise further, while rate-sensitive assets such as Bitcoin may face pressure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/fed-minutes-detail-debate-over-inflation-longer-term-economic-changes-2026-12-30/">Fed December meeting minutes show strong lean to more rate ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/30/business/economy/inflation-fed-rates.html">Fed Officials Said Progress on Taming Inflation Had ‘Stalled’</a></li>
<li><a href="https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html">Fed officials see more rate hikes ahead, with some open to ...</a></li>
<li>Bitcoin price ahead of the Fed minutes on December 30</li>
<li>Fed minutes after the rate hike: Bitcoin price hovers around $48,500 | CoinStats</li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#Bitcoin`

---

<a id="item-finance-news-2"></a>
### [Crypto Market Cap Falls 58% From 2025 Peak](https://www.theblock.co/newsletters/data-and-insights/2026-12-30-the-trillion-dollar-haircut-etf-carnage-456572) ⭐️ 7.0/10

The total cryptocurrency market capitalization stands at $1.8 trillion, down 58% from its 2025 peak of $4.3 trillion, according to The Block. Bitcoin fell below $41,000 in early December 2026, its lowest level since January 2024, and its market cap briefly dropped under $1 trillion, also a first since 2024.

rss · The Block \(加密市场\) · Dec 30, 17:35

**「Background」** Centralized exchange activity declined alongside prices, according to the report, though the source excerpt is truncated and gives no figures for that decline.

**Tags**: `#cryptocurrency`, `#bitcoin`, `#market selloff`, `#market capitalization`, `#crypto exchanges`

---

<a id="item-finance-news-3"></a>
### [US judge freezes CFTC approvals for stock perpetual contracts](https://cointelegraph.com/news/us-judge-cftc-stock-perpetual-coinbase-bitnomial-kalshi?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

A US judge froze CFTC approvals for stock perpetual contracts on Coinbase, Bitnomial and Kalshi, and CFTC Chairman Michael Selig said the agency plans to appeal the ruling.

rss · Cointelegraph \(加密市场\) · Dec 30, 13:07

**「Background」** The ruling reportedly found that the CFTC likely acted unlawfully by treating the contracts as futures, which it can approve, rather than stock-based swaps, which it cannot.

**「Who is affected」** The order leaves Coinbase, Bitnomial and Kalshi unable to offer the newly approved stock perpetual contracts while the CFTC pursues its planned appeal, though the source gives no details on the ruling&\#x27;s scope or duration.

<details><summary>References</summary>
<ul>
<li><a href="https://coinmarketcap.com/academy/article/judge-pauses-stock-perpetuals-coinbase-kalshi-cftc">Judge Pauses Stock Perpetuals Approvals for Coinbase , Kalshi</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/article/judge-temporarily-halts-stock-perpetuals-finding-trumps-cftc-likely-overstepped-201301713.html">Judge temporarily halts stock perpetuals, finding Trump&#x27;s CFTC likely...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/article/judge-temporarily-halts-stock-perpetuals-finding-trumps-cftc-likely-overstepped-201301713.html">Judge temporarily halts stock perpetuals, finding Trump&#x27;s CFTC likely...</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#CFTC`, `#crypto derivatives`, `#Coinbase`, `#Kalshi`

---

<a id="item-finance-news-4"></a>
### [South Korea&\#x27;s FTC blocks Naver Financial&\#x27;s bid for Upbit operator Dunamu](https://cointelegraph.com/news/south-koreas-ftc-blocks-naver-acquisition-upbit-dunamu?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

South Korea&\#x27;s Fair Trade Commission blocked Naver Financial&\#x27;s bid to acquire Dunamu, the operator of crypto exchange Upbit, warning the deal could restrict competition in eight markets, including crypto trading, online payments and won-denominated stablecoin issuance.

rss · Cointelegraph \(加密市场\) · Dec 30, 07:44

**「Background」** South Korea&\#x27;s Fair Trade Commission blocked Naver Financial&\#x27;s proposed 15.1 trillion won \($11.3 billion\) acquisition of Dunamu, the operator of the country&\#x27;s largest crypto exchange, Upbit, according to reports on the decision.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/south-koreas-ftc-blocks-naver-acquisition-upbit-dunamu">South Korea Blocks Naver ’s Acquisition of Dunamu</a></li>

</ul>
</details>

**Tags**: `#South Korea`, `#antitrust`, `#crypto exchanges`, `#M&amp;A`, `#stablecoins`

---

<a id="item-finance-news-5"></a>
### [Trump signs DEATH BETS Act banning prediction-market bets on war and assassination](https://www.theblock.co/news/regulation/2026-12-30-trump-signs-death-bets-act-banning-prediction-market-bets-on-war-and-assassination-458058) ⭐️ 6.0/10

President Trump signed the DEATH BETS Act, which bans prediction-market wagers on war and assassination. Sen. Adam Schiff, D-Calif., a sponsor, called it the first prediction-market regulation to pass in this Congress.

rss · The Block \(加密市场\) · Dec 30, 19:13

**「Background」** The bill cleared Congress before Trump&\#x27;s signature and applies to firms regulated by the Commodity Futures Trading Commission, the federal regulator of prediction markets, according to the BBC. The law follows renewed insider-trading concerns over Polymarket wagers placed ahead of US military strikes on Cuba.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c6y88941pj2vo">US passes bill to ban prediction market bets on death and war</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/29/polymarket-bets-us-attack-cuba">Dozens of Polymarket accounts placed bets on US strike on Cuba ...</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#prediction markets`, `#policy`, `#legislation`

---

<a id="item-finance-news-6"></a>
### [New York aligns stablecoin rules with federal GENIUS Act](https://www.theblock.co/news/regulation/2026-12-30-new-york-regulator-aligns-stablecoin-rules-with-genius-act-ahead-of-january-rollout-458052) ⭐️ 6.0/10

New York&\#x27;s top financial regulator is updating its stablecoin rules to match the federal GENIUS Act, which became law last year, ahead of a January rollout. The state made the change as it seeks federal certification to keep supervising stablecoin issuers.

rss · The Block \(加密市场\) · Dec 30, 17:22

**「Background」** The GENIUS Act, a federal law creating a regulatory framework for stablecoins, took effect last year and requires federal and state regulators to set tailored rules for stablecoin issuers. New York&\#x27;s Department of Financial Services has since adopted its own stablecoin regulation in accordance with that federal law.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GENIUS_Act">GENIUS Act - Wikipedia</a></li>
<li><a href="https://www.congress.gov/crs-product/IN12553">Stablecoin Legislation: An Overview of the GENIUS Act of 2025...</a></li>
<li>New York State Department of Financial Services Adopts Regulations Building on Nation-Leading Stablecoin Regulatory Framework | Department of Financial Services</li>

</ul>
</details>

**Tags**: `#stablecoins`, `#regulation`, `#New York`, `#GENIUS Act`, `#digital assets`

---

<a id="item-finance-news-7"></a>
### [Crypto hack losses hit record $9 billion in 2026, DefiLlama says](https://www.theblock.co/news/web3/2026-12-30-record-crypto-hack-in-2026-defillama-454701) ⭐️ 6.0/10

Crypto hack losses reached a record $9 billion in 2026, more than triple the 2025 level, according to DefiLlama data reported by The Block. The largest losses came mainly from failures in key management, infrastructure, and processes rather than isolated smart-contract bugs.

rss · The Block \(加密市场\) · Dec 30, 09:01

**「Background」** DefiLlama&\#x27;s database tracks crypto and DeFi hacks and exploits by date, amount lost, technique and chain, and the 2026 total is the highest annual sum it has recorded.

<details><summary>References</summary>
<ul>
<li>Crypto hack losses hit a record $9 billion in 2026, more than tripling 2025 levels: DefiLlama | The Block</li>
<li>DeFi Hacks &amp; Exploits Database - DefiLlama</li>

</ul>
</details>

**Tags**: `#crypto hacks`, `#DeFi security`, `#cybercrime losses`, `#crypto markets`, `#DefiLlama data`

---

<a id="item-finance-news-8"></a>
### [Coinbase Confirms $87.5 Million Loss From Christmas Day Hack](https://decrypt.co/385809/coinbase-hack-cost-87-5-million-solana-bug) ⭐️ 6.0/10

Coinbase confirmed that a Christmas Day hack cost it $87.5 million, saying an attacker exploited a bug in the company&\#x27;s Solana deposit software to withdraw the funds. The exchange said it detected the fraudulent deposits within eight minutes and has since added an automated safeguard that halts Solana processing.

rss · Decrypt \(加密市场\) · Dec 30, 16:36

**「Background」** Coinbase said the loss came from its own corporate funds and did not affect customer funds, estimating it at about 1% of the $8.6 billion in cash and cash equivalents it reported as of September 30, 2026.

**「Who bears the loss」** Coinbase said the $87.5 million shortfall was absorbed entirely by its own balance sheet and that customer assets were unaffected, so the loss falls on the company and its shareholders rather than on depositors.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/">Coinbase says Christmas Day hack didn&#x27;t affect customer funds</a></li>
<li>Coinbase Reports $87.5 Million Loss From Solana Deposit Flaw - Latest cryptocurrency news</li>
<li>Coinbase (COIN) Puts Christmas Exploit Loss at $87.5 Million as Security Chief Says Customers Lost Nothing</li>

</ul>
</details>

**Tags**: `#Coinbase`, `#cybersecurity`, `#cryptocurrency`, `#Solana`, `#company loss`

---

<a id="item-finance-news-9"></a>
### [EU Crypto Platforms Face Jan. 1 Tax Residency Deadline](https://cointelegraph.com/news/eu-crypto-user-jan-1-dac8-tax-deadline?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

EU crypto platforms face a Friday deadline to collect tax residency details from existing users, and missing information could block withdrawals.

rss · Cointelegraph \(加密市场\) · Dec 30, 08:09

**「Background」** DAC 8 extends the EU&\#x27;s automatic exchange of tax information to crypto assets, requiring platforms to collect users&\#x27; tax residency and tax identification numbers even after identity verification; the first covered year is 2026, with providers reporting that data in 2027.

**「Who is affected」** EU crypto users who have not supplied tax residency details may face trading or withdrawal restrictions, as exchanges including Bitvavo, Bybit EU and Bitonic have warned, and the data is intended to let tax authorities compare users&\#x27; tax returns with their trading records.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/eu-crypto-user-jan-1-dac8-tax-deadline">EU Crypto Tax Rules: What Users Need to Know About DAC 8</a></li>
<li><a href="https://support.ktx.com/hc/en-001/articles/5829001399838-What-Is-DAC8-EU-Crypto-Tax-Reporting-Rules-Platform-Obligations-and-the-2027-Timeline">What Is DAC 8 ? EU Crypto Tax Reporting Rules, Platform ...</a></li>
<li><a href="https://cointelegraph.com/news/eu-crypto-user-jan-1-dac8-tax-deadline">EU Crypto Tax Rules: What Users Need to Know About DAC 8</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/30/crypto-exchanges-warn-european-users-of-trading-withdrawal-restrictions-as-tax-deadline-looms">Crypto exchanges warn European users of trading and withdrawal ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#EU tax compliance`, `#crypto exchanges`, `#consumer impact`

---

<a id="item-finance-news-10"></a>
### [Second test network for Ethereum’s Hegota upgrade goes live](https://www.theblock.co/news/ecosystems/2026-12-30-all-done-behind-the-scenes-vitalik-buterin-details-ethereums-planned-switch-to-quantum-safe-wallets-458064) ⭐️ 5.0/10

A second test network for Ethereum’s forthcoming Hegota upgrade, which developers decided to split in two, went live Tuesday morning, according to a report tied to Vitalik Buterin’s comments on quantum-safe wallets.

rss · The Block \(加密市场\) · Dec 30, 22:00

**「Background」** Ethereum developers reportedly removed non-critical changes from the Hegota upgrade on December 10, 2026, to speed up quantum-safe validator signatures, according to Vitalik Buterin.

**「Why it matters」** The testnet is an early step toward the Hegota upgrade, which is intended to add quantum-resistant wallet support; wallet makers have been advised to wait for finalized standards before shipping products, so no direct change for Ethereum users is established yet.

<details><summary>References</summary>
<ul>
<li><a href="https://thecrossover.io/p/ethereum-developers-cut-back-an-upgrade-to-speed-quantum-protection">Ethereum Hegotá upgrade trimmed for post- quantum security</a></li>
<li><a href="https://www.kucoin.com/blog/in-ethereum-dev-quantum-safe-wallet-migration-risk">Rushing to Quantum - Safe Wallets Isn’t Worth the Risk, Ethereum ...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#cryptocurrency`, `#blockchain upgrade`, `#quantum security`, `#testnet`

---

<a id="item-finance-news-11"></a>
### [21Shares to Close Three Crypto ETFs](https://decrypt.co/385812/21shares-closing-dogecoin-ethereum-solana-etfs) ⭐️ 5.0/10

Swiss issuer 21Shares will liquidate its Dogecoin \(TDOG\), Ethereum Staking \(TETH\) and Solana Staking \(TSOL\) exchange-traded funds by early February, less than a year after launching them, citing muted demand.

rss · Decrypt \(加密市场\) · Dec 30, 17:01

**「Background」** 21Shares announced on December 29 that it would close and liquidate the three US-listed funds, with trading set to end after the market close on January 28; the three held about $16 million combined as of the issuer&\#x27;s fund pages dated December 24 and 28.

**「Who is affected」** Holders of the three US-listed funds face trading ending Jan. 28, 2027, with remaining shares redeemed at net asset value on Feb. 2, 2027, according to CoinMarketCap.

<details><summary>References</summary>
<ul>
<li><a href="https://coinmarketcap.com/academy/article/21shares-closing-ethereum-solana-staking-dogecoin-etfs">21 shares To Close Ethereum , Solana Staking and Dogecoin ETFs</a></li>
<li><a href="https://forklog.com/en/21shares-to-close-ethereum-solana-and-dogecoin-etfs-in-the-us/">21 Shares to Close Ethereum , Solana , and Dogecoin ETFs ... | ForkLog</a></li>
<li><a href="https://www.kucoin.com/news/flash/21shares-closes-9-us-crypto-etfs-including-dogecoin-ethereum-and-solana">21 Shares Closes 9 US Crypto ETFs , Including Dogecoin , Ethereum ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/21shares-closing-ethereum-solana-staking-dogecoin-etfs">21 shares To Close Ethereum, Solana Staking and Dogecoin ETFs</a></li>

</ul>
</details>

**Tags**: `#crypto ETFs`, `#fund liquidation`, `#21Shares`, `#digital assets`

---

<a id="item-finance-news-12"></a>
### [Wall Street Launched New Crypto Funds as Bitcoin ETFs Faced First Year of Outflows](https://decrypt.co/385785/year-crypto-etfs-2026-wall-street-built-more-doors-investors-head-exits) ⭐️ 5.0/10

Morgan Stanley, BlackRock and Bitwise all launched new crypto funds in 2026, even as spot Bitcoin ETFs were on track to post their first year of net outflows, according to Decrypt. The report gives no figures for the size of the outflows or the new funds.

rss · Decrypt \(加密市场\) · Dec 30, 11:01

**「Background」** U.S. spot Bitcoin ETFs launched in January 2024 and took in $21.35 billion in 2025, but are on track for their first calendar year of net outflows in 2026, with roughly $7.1 billion to $7.55 billion pulled out through mid-to-late December, depending on the data cutoff.

**「Who is affected」** Investors in spot Bitcoin ETFs face the first calendar year of net withdrawals from these funds, while the new funds from Morgan Stanley, BlackRock and Bitwise give them additional crypto products to choose from.

<details><summary>References</summary>
<ul>
<li><a href="https://news.bitcoin.com/bitcoin-etf/bitcoin-etfs-2026-record-outflows-first-losing-year/">Bitcoin ETFs in 2026: Record Outflows and the First Losing Year</a></li>
<li><a href="https://cryptobriefing.com/spot-bitcoin-etfs-net-outflows-2026/">Spot Bitcoin ETFs log $7.55 billion in net outflows in 2026</a></li>

</ul>
</details>

**Tags**: `#crypto ETFs`, `#Bitcoin`, `#fund flows`, `#asset management`, `#crypto markets`

---

<a id="item-finance-news-13"></a>
### [Bittensor Co-Founder Pledges Repayment After $39M Hack](https://cointelegraph.com/news/bittensor-co-founder-pledges-reimburse-users-following-39m-hack?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Bittensor&\#x27;s co-founder pledged to reimburse users after a $39 million hack, with roughly $14 million in stolen TAO recovered while the decentralized AI network delays resuming operations.

rss · Cointelegraph \(加密市场\) · Dec 30, 18:25

**「Background」** About $39 million worth of TAO left five Bittensor accounts before block production stopped, and Wrapped TAO fell 77% during the incident.

**Tags**: `#crypto hack`, `#Bittensor`, `#TAO`, `#reimbursement`, `#decentralized AI`

---

<a id="item-finance-news-14"></a>
### [Zcash Nears $1K as ZEC Gains Over 80% This Year](https://cointelegraph.com/news/zcash-nears-1k-back-to-back-annual-gains-despite-crypto-downturn?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Zcash&\#x27;s ZEC token is up more than 80% this year and is approaching $1,000, according to Cointelegraph, with ETF inflows exceeding $260 million as developers work on network security.

rss · Cointelegraph \(加密市场\) · Dec 30, 20:04

**「Background」** Zcash is a privacy-focused cryptocurrency, and its ZEC token rose more than 1,000% in 2025, according to Gate Learn, before this year&\#x27;s gain of over 80%. Grayscale launched the first U.S. spot Zcash ETF, ticker ZCSH, on NYSE Arca in August 2026, giving investors direct exposure to the token.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gate.com/learn/articles/privacy-coins-surge-again-zcash-soars-1000-as-grayscale-files-for-a-spot-zcash-zec-etf/14229">Zcash ( ZEC ) Surges 1000% in 2025 : Grayscale ETF ... | Gate Learn</a></li>
<li><a href="https://clapp.finance/blog/clapp-weekly-bitcoin-storms-past-80k-treasury-fueled-rally-zcash-etf-debut">Bitcoin storms past $80K, Treasury-fueled rally, Zcash ETF debut</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#Zcash`, `#ETF flows`, `#market prices`

---

<a id="item-finance-news-15"></a>
### [Report: CME legal challenge could affect Coinbase Bitcoin perpetuals clearing](https://cointelegraph.com/news/why-coinbase-may-need-new-clearinghouse-bitcoin-perpetuals?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

A short report says a legal challenge by CME could force Coinbase to find a new clearing partner for its US leveraged Bitcoin perpetuals business, but it gives no named parties, filing details, dates, figures, or confirmed outcome.

rss · Cointelegraph \(加密市场\) · Dec 30, 16:21

**「Background」** Coinbase&\#x27;s US leveraged Bitcoin perpetuals are CFTC-regulated contracts that follow US margin and clearing requirements, and CME has challenged the CFTC over whether such products should be classified as futures or swaps.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptonews.net/news/legal/33967237/">CME lawsuit could force Coinbase to find a new clearinghouse ...</a></li>
<li><a href="https://cryptoslate.com/coinbase-starts-cftc-regulated-perpetuals-for-us-traders-offering-10x-leverage-and-0-02-fees/">Coinbase starts CFTC-regulated perpetuals for US traders, offering...</a></li>

</ul>
</details>

**Tags**: `#Coinbase`, `#Bitcoin derivatives`, `#CME`, `#clearing`, `#crypto regulation`

---

<a id="item-finance-news-16"></a>
### [SpaceX Reportedly Cut Off Claude Access After Anthropic Complaint](https://decrypt.co/385814/spacex-stock-sinks-musk-engineers-secretly-using-claude-train-grok) ⭐️ 3.0/10

SpaceX reportedly revoked employee access to Anthropic&\#x27;s Claude in November after Anthropic complained about how its engineers were using the AI, and Tesla staff briefly lost access too. The report gives no figures or baseline for the claimed decline in SpaceX shares.

rss · Decrypt \(加密市场\) · Dec 30, 17:46

**「Background」** The New York Times reported that Anthropic cut off Claude access for SpaceX and Tesla engineers last month after workers at the Musk-owned firms were covertly using the chatbot to train Grok, and Musk said he had briefly cut off access over a dispute involving &quot;tainted data&quot; \(tool-1-1, tool-1-2\).

**「Impact」** The reported revocation affects SpaceX and Tesla engineers who relied on Claude for their work, and it highlights a dispute over whether AI developers&\#x27; models can be used to train rival systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">SpaceX Engineers Caught Secretly Training Grok On Anthropic’s ...</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/">Musk says he cut off Anthropic at SpaceX, Tesla over &#x27;tainted ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic’s A.I. and Got Caught</a></li>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">SpaceX Engineers Caught Secretly Training Grok On Anthropic’s ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#SpaceX`, `#Anthropic`, `#Tesla`, `#corporate governance`

---

<a id="item-finance-news-17"></a>
### [Food Blogger Sarah Bond Reports 44% Website Traffic Growth After Google’s Helpful Content Update](https://www.nichepursuits.com/sarah-bond/) ⭐️ 2.0/10

In a Niche Pursuits podcast recap, food blogger Sarah Bond of Live Eat Learn says her website traffic has increased 44% compared with 2023, even after Google’s Helpful Content Update reduced her organic search traffic. The article does not specify the measurement period or provide independent verification for the figure.

rss · Niche Pursuits \(副业赚钱\) · Dec 30, 15:34

**「Background」** When Bond appeared on the podcast in 2023, more than 80% of her traffic came from Google, and the September 2023 Helpful Content Update later caused significant declines in traffic to many of her informational articles.

**Tags**: `#content marketing`, `#search visibility`, `#social media growth`, `#podcast recap`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [When a Smart Thermostat Is Worth the Investment](https://lifehacker.com/home/is-smart-thermostat-worth-it?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · Dec 30, 19:30

**「Background」** Smart thermostats start at around $250, and the pitch is that they pay for themselves through lower energy bills. But as the author frames it, the real question is whether the device actually changes how long a house sits at a lower temperature—not whether it has an app.

**「Solution」** Two tradespeople quoted in the piece converge on the same test. Gordon Larson of The Handy Neighbor argues the app itself saves nothing; it pays off when schedules vary day to day, when you forget to turn the heat down on leaving, when you travel often, or when a remote sensor can fix a bedroom that runs cold while the hallway thermostat is satisfied. Brendan Tonks of Steve Bennett Plumbing puts numbers to it: $250 to buy and install against $50 a year in savings means a five-year break-even, and only if that $50 materializes. The case weakens if someone is home all day, temperatures stay steady, or you already use a programmable thermostat&\#x27;s schedule—then you are mostly buying convenience. Larson&\#x27;s cheaper alternative is to program the thermostat you own, live with the schedule for a few weeks, use vacation hold, and check whether the unit sits in sun, near a supply vent, or in a draft, since a bad location makes the whole house chase the wrong temperature; a clean filter, open supply vents, sealed drafts, and ceiling fans on low in reverse can even out rooms further. Before buying, check compatibility before features: many units want a C wire for steady power, and heat pumps with auxiliary heat, boilers, millivolt systems, multistage equipment, and accessories like humidifiers need a model rated for that setup, or you risk short cycling, comfort problems, or a no-heat call on the coldest night. Larson also warns against deep setbacks just because the app makes them easy—a heat pump may call in expensive auxiliary heat to recover, a furnace may run a long recovery, and pipes in exterior walls lose margin—so a moderate setback used consistently usually beats a dramatic one used occasionally.

**「Takeaway」** A smart thermostat earns its price only when it genuinely shortens the hours your house spends at a lower temperature—irregular schedules, frequent travel, or uneven rooms—and the payback math is modest enough that fixing the thermostat you already own is often the better first move.

**Tags**: `#smart home`, `#HVAC`, `#energy efficiency`, `#consumer advice`, `#payback analysis`

---

<a id="item-tech-blog-2"></a>
### [Insulating Windows for Winter Without Replacing Them](https://lifehacker.com/home/how-to-insulate-your-windows-for-winter-without-replacing-them?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · Dec 30, 20:00

**「Background」** In older homes and apartments, windows are often the main source of winter chill, and replacing them is expensive. The author argues that most of the benefit can come from finding and sealing the actual leaks instead.

**「Solution」** Two contractors quoted in the piece say the glass is rarely the main culprit; air usually enters where the window moves, so the first step is to lock every sash, since the lock pulls the rails of a double-hung window together and compresses the seal at the meeting rail. To locate leaks, the author recommends moving an incense stick slowly around the frame on a windy day and watching where the smoke bends, or closing the window on a strip of paper at several points and seeing whether it slides out easily. The fix should match the window type: V-shaped vinyl or spring bronze along the sash sides of older double-hung windows, pile weatherstripping \(ideally with a flexible plastic fin\) for horizontally sliding windows, and a rubber or silicone bulb seal for outward-opening casements, where a thicker seal is not necessarily better and can prevent the window from closing. Hidden gaps behind interior trim can be filled with low-expansion foam made for windows and doors, never standard high-expansion foam, which the contractor warns can distort the frame. If the glass itself is very cold, an interior storm window or clear acrylic panel with a gasket traps an extra layer of air, which helps most in single-pane homes, though moisture between the layers should be checked periodically. Two things to avoid: covering weep holes that drain water, and making any window that might serve as an emergency exit hard to open.

**「Takeaway」** The author&\#x27;s point is that diagnosing where air actually leaks—usually around moving parts and frames rather than through the glass—lets homeowners choose the right seal for their window type and get most of the comfort benefit without replacement, as long as drainage and emergency egress are left intact.

**Tags**: `#home-maintenance`, `#weatherstripping`, `#air-leak-diagnosis`, `#energy-efficiency`, `#consumer-guide`

---

<a id="item-tech-blog-3"></a>
### [Turning Off Apple Intelligence in iOS 27](https://lifehacker.com/tech/how-to-turn-off-apple-intelligence-on-your-iphone?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · Dec 30, 14:30

**「Background」** Apple Intelligence runs many features locally, so it can consume substantial storage on base-model iPhones, and some users simply prefer not to use Apple&\#x27;s AI features. Since iOS 27, Apple has removed the master switch that previously disabled Apple Intelligence, leaving users to find other ways to turn it off.

**「Solution」** Pranay Parab describes three approaches. The closest replacement for the master switch is a language mismatch: Apple Intelligence requires the iPhone and Siri to use the same language, so setting the iPhone to English \(UK\) and Siri to English \(India\) disables it. After restarting, Parab found that Apple Intelligence&\#x27;s storage share dropped from over 12GB to 57.3MB, though the change took between 30 minutes and two hours across three tested devices. Alternatively, Screen Time&\#x27;s Content &amp; Privacy Restrictions can block Siri entirely, switch to classic Siri, or block specific features such as image creation and writing tools. For users who want to disable only one or two features, manual toggles cover Mail and Messages summaries, personalized replies, priority notifications, Journal writing prompts, voicemail suggestions, Siri AI suggestions, and Siri AI&\#x27;s access to app data.

**「Takeaway」** Although iOS 27 removed the master Apple Intelligence switch, a language mismatch can effectively disable the service and reclaim most of its storage, while Screen Time and per-feature settings offer more targeted control.

**Tags**: `#apple-intelligence`, `#ios`, `#privacy-settings`, `#how-to`, `#storage-management`

---