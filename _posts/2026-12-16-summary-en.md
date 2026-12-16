---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 156 items, 25 important content pieces were selected

---

**Technology News**
1. [Researcher Publishes iOS Zero-Day After Apple Silence](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic and OpenAI Go SDKs add ~75 MB to binaries](#item-tech-news-2) ⭐️ 7.0/10
3. [RTINGS Finds LG TV Firmware Detecting Its Test Content](#item-tech-news-3) ⭐️ 7.0/10
4. [AI Attack Tools Turn Technical Debt Into Urgent Liability](#item-tech-news-4) ⭐️ 7.0/10
5. [Comma.ai Announces OpenPilot 1.0 End-to-End Driving Assistant](#item-tech-news-5) ⭐️ 7.0/10
6. [Go Project Sets LLM Contribution Expectations](#item-tech-news-6) ⭐️ 7.0/10
7. [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](#item-tech-news-7) ⭐️ 7.0/10
8. [IBM Research Blog on Domain-Adapted Tabular Foundation Models](#item-tech-news-8) ⭐️ 7.0/10
9. [iOS 27.3 Reintroduces iCloud Private Relay IP Leak](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Bank of England sets final terms for systemic sterling stablecoins](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia Halts China Shipments of AI Chips It May Still Legally Sell](#item-finance-news-2) ⭐️ 7.0/10
3. [SEC no-action letter opens door for WisdomTree’s tokenized 500-company ETF](#item-finance-news-3) ⭐️ 6.0/10
4. [Coinbase launches U.S. stock perpetual futures on 57 listings](#item-finance-news-4) ⭐️ 6.0/10
5. [Ledger Links Bitcoin Taproot Key Flaw to Randomness Bug in Eight Apps](#item-finance-news-5) ⭐️ 6.0/10
6. [Hong Kong&\#x27;s wholesale CBDC system supports after-hours derivatives trading](#item-finance-news-6) ⭐️ 5.0/10
7. [Euroclear and French Central Bank Launch Tokenized Commercial Paper Infrastructure](#item-finance-news-7) ⭐️ 5.0/10
8. [DOJ Charges Alleged Facilitator of Myanmar Crypto Scam Center](#item-finance-news-8) ⭐️ 5.0/10
9. [Chainlink brings real-time NYSE stock and ETF data to 70+ blockchains](#item-finance-news-9) ⭐️ 5.0/10
10. [Ethereum staking exit queue tops 1.45 million ETH after selloff](#item-finance-news-10) ⭐️ 5.0/10
11. [Anthropic Shares Hit New High After 15-Year Sydney Data Center Lease](#item-finance-news-11) ⭐️ 5.0/10
12. [CertiK Reports Record $9.6B in Crypto Hack Losses for 2026](#item-finance-news-12) ⭐️ 5.0/10
13. [Aave risk adviser proposes halting borrowing of four tokens](#item-finance-news-13) ⭐️ 4.0/10
14. [Ethereum Tests Faster Staking Exits as $2B in ETH Awaits Withdrawal](#item-finance-news-14) ⭐️ 4.0/10

**Technology Blog**
1. [Scaling Kimi K3.1 Pro with Disaggregated Inference on MI355X](#item-tech-blog-1) ⭐️ 7.0/10
2. [Sharing One Number Across Two iPhones with iOS 27](#item-tech-blog-2) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher Publishes iOS Zero-Day After Apple Silence](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A researcher has publicly released an iOS zero-day, claiming that an app can access data belonging to other apps, including Apple Photos and Files, without any permissions or entitlements. The researcher says Apple did not respond to the report and argues the company has had enough time to allocate resources to its bug bounty program. The technical details have not been independently verified in the supplied material, and the researcher&\#x27;s account is the primary source for the disclosure dispute.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Background」** The researcher, Simon Muench \(lostfnm\), says he privately reported the flaw to Apple on July 24, 2026, and released it publicly after receiving no response. External coverage describes the issue as an iOS sandbox escape affecting iOS 15 through 27.3, though the supplied source does not independently verify those technical details.

**「Impact」** If the claim holds, any installed app could potentially read other apps&\#x27; data without user-granted permissions, and the researcher says Lockdown Mode, removing Shortcuts, or disabling Siri would not mitigate it. Users would have little recourse beyond avoiding storing sensitive data on the device, and it is unclear whether App Store review would catch a malicious app exploiting the issue.

**「Community Discussion」** Commenters largely sided with the researcher, arguing that Apple, as a company with substantial resources, should have responded and paid a bug bounty; one commenter compared the disclosure to a 1983 public release of a Unix attack that led to a security fix. Others questioned why Apple has remained silent and noted that the practical exposure is broad because no permissions or entitlements are required.

<details><summary>References</summary>
<ul>
<li>Hotd0g iPhone Zero-Day Disclosed After 140 Days</li>
<li>Hotd0g iOS zero-day lets apps escape sandbox on iOS 15 to 27.3 | MLQ.ai</li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-day disclosure`, `#Apple`, `#mobile security`, `#bug bounty`

---

<a id="item-tech-news-2"></a>
### [Anthropic and OpenAI Go SDKs add ~75 MB to binaries](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

A Go developer&\#x27;s investigation found that the Anthropic and OpenAI SDKs add roughly 75 MB to a binary because their dependencies defeat the Go linker&\#x27;s dead-code pruning. The post identifies specific causes, including html/template, gRPC&\#x27;s x/net/trace, and GUI reflection. An OpenAI API engineer confirmed the issue in the comments and reported a 20% binary-size reduction in a follow-up commit, with further fixes under consideration.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Why Go SDKs inflate binaries」** Go&\#x27;s linker normally removes unused methods, but certain dependencies can defeat that pruning. In the discussion, one developer reported that importing Google&\#x27;s genai package kept most of the OpenAI and Anthropic SDKs&\#x27; unused methods in the binary because package-level comparers call \`reflect.Type.Method\`; removing those blockers reduced the Juggler binary from over 120 MB to 80 MB.

**「Impact for Go developers」** Go applications that import these SDKs can carry tens of megabytes of unreachable code, which matters for desktop apps and other size-sensitive distributions. Developers can avoid the bloat by calling the REST APIs directly with an HTTP client, though that means handling streaming and request types themselves.

**「Community discussion」** A developer of the Juggler Go desktop app reported hitting the same problem and said html/template was only one of four blockers, alongside gRPC&\#x27;s x/net/trace and GUI framework reflection, while keeping downloads near 30 MB. Other commenters recommended skipping the SDKs entirely: one reported a direct-HTTP agent harness for seven providers at 4,331 lines and about 0.2 MB, and others cited install overhead in the OpenAI Python package and missing features in the .NET SDK as reasons to use raw HTTP clients.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906767">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>

</ul>
</details>

**Tags**: `#go`, `#binary-size`, `#sdk`, `#dependency-management`, `#openai`

---

<a id="item-tech-news-3"></a>
### [RTINGS Finds LG TV Firmware Detecting Its Test Content](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

RTINGS reported that LG TV firmware contained code referencing RTINGS and altering behavior when it detected the outlet&\#x27;s test content. According to a quoted update, LG issued firmware version 43.22.38 on December 1, and RTINGS&\#x27;s testing found it fixes judder on real-world content and removes the RTINGS reference from the judder function. The SDR brightness and white balance functions still reference RTINGS, and RTINGS said it will retest judder on the affected TVs and update its reviews.

hackernews · zdw · Dec 16, 00:26 · [Discussion](https://news.ycombinator.com/item?id=50912948)

**「Background」** RTINGS&\#x27; judder test evaluates how a TV handles 25 fps content, a frame rate common in European broadcasts. The report says LG&\#x27;s firmware detected that test content and adjusted behavior specifically for it, while a December 1 firmware update \(version 43.22.38\) fixed judder for real-world content and removed the RTINGS reference from the judder function, though SDR brightness and white balance functions still reference RTINGS.

**「Impact」** The finding means RTINGS&\#x27;s published TV measurements for the affected models may not reflect normal viewing behavior, so its judder reviews are being retested; the remaining SDR brightness and white balance references leave open whether those measurements are also affected.

**「Community Discussion」** Commenters questioned whether the tests themselves are reasonable, with one arguing that expecting a TV to detect upscaled 480p content and re-upscale it with a different algorithm seems implausible, and another asking why the TV can hit a 25 fps rate only when it recognizes the test video. Others debated whether such behavior amounts to fraud and noted that the post&\#x27;s title differs from the video&\#x27;s own title.

**Tags**: `#consumer-hardware`, `#benchmark-gaming`, `#firmware`, `#testing`, `#industry-ethics`

---

<a id="item-tech-news-4"></a>
### [AI Attack Tools Turn Technical Debt Into Urgent Liability](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

Krebs on Security argues that AI-powered attack tooling is turning long-ignored technical debt into an urgent liability, prompting debate over whether automated defense can keep pace. The supplied excerpt offers no specific technical details or novel research, so the piece is best read as a framing argument rather than a report of measured results.

hackernews · notfried · Dec 16, 03:26 · [Discussion](https://news.ycombinator.com/item?id=50914441)

**「Background」** Krebs on Security frames the issue around the recent proliferation of easy-to-use AI-based cyberattack platforms, which the article links to a wave of data breaches and tech outages across corporate America and the U.S. government. The piece&\#x27;s argument is that these platforms lower the cost of exploiting long-standing technical debt, while defenders&\#x27; responses remain largely manual.

**「Community Discussion」** Commenters focused on the asymmetry between automated offense and largely manual response: one practitioner said their organization spent significant time firefighting a few such incidents, while another asked why automated defense tools comparable to attack tooling are not emerging, speculating that closed-source frontier security models limit what can be built on top. A third questioned whether reducing internet exposure, airgapping sensitive systems, and limiting connected devices is the only durable path, noting that attack volume is easier to quantify than accumulated technical debt.

<details><summary>References</summary>
<ul>
<li>AI Attack Tools are Making Margin Calls on Tech Debt – Krebs on Security</li>
<li>AI attack tools like ARTEX are making margin… | AI/TLDR</li>

</ul>
</details>

**Tags**: `#security`, `#AI`, `#technical-debt`, `#vulnerability-management`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [Comma.ai Announces OpenPilot 1.0 End-to-End Driving Assistant](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

Comma.ai has announced OpenPilot 1.0, described as an end-to-end learned driving assistant trained on 10 million minutes of human driving. The announcement is a vendor claim about a new version of the open-source system; the supplied material provides no independent performance measurements or detailed safety evidence.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「Background」** Comma.ai&\#x27;s release notes describe OpenPilot 1.0 as arriving ten years after the 0.1 alpha, and as the first version in which steering, gas, and brakes all come from one driving model learned end-to-end from 10 million minutes of human driving. Earlier OpenPilot releases relied on a neural network trained on recorded driving data for lane-keeping and similar tasks, but the 1.0 release consolidates the three driving controls under a single model.

**「Safety and regulatory exposure」** NHTSA opened a formal defect investigation into comma.ai&\#x27;s openpilot and its forks on September 24, 2026, after five crashes in which equipped vehicles struck stopped or slow-moving vehicles in their own lane; two of those crashes killed three people. Drivers and developers evaluating OpenPilot 1.0 should treat that open investigation as a material safety and regulatory risk, since the outcome could affect the software&\#x27;s deployment and support status.

**「Community Discussion」** Commenters reported strong practical value from OpenPilot, with one user calling it the best quality-of-life improvement for the cost and another citing six years of use across three hardware versions. Others questioned the safety record, pointing to reported crashes and fatalities, and argued that 10 million minutes of training data may not cover enough edge cases; one suggested shipping the system as a driving coach for learners rather than as a fully autonomous driver.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://comma.ai/openpilot">openpilot — comma.ai</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma . ai &#x27;s openpilot over 5 crashes ... | Electrek</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>
<li><a href="https://sdvsector.com/news/2026-09-24-nhtsa-comma-ai-openpilot-investigation">NHTSA opened a defect investigation into comma . ai &#x27;s openpilot ...</a></li>

</ul>
</details>

**Tags**: `#autonomous driving`, `#end-to-end learning`, `#open source`, `#machine learning`, `#safety`

---

<a id="item-tech-news-6"></a>
### [Go Project Sets LLM Contribution Expectations](https://go.dev/blog/llm-era) ⭐️ 7.0/10

The Go project has published expectations for contributors using LLMs, stating that contributors should self-review and fully understand their contributions before asking maintainers to review code or bug reports. The policy does not ban AI assistance; it places the burden of comprehension and review on the contributor. The post has drawn debate over how such expectations can be enforced in open-source projects.

hackernews · technics256 · Dec 15, 14:53 · [Discussion](https://news.ycombinator.com/item?id=50905666)

**「Background」** The Go project&\#x27;s policy addresses a growing open-source governance question: how maintainers should handle contributions produced with LLM assistance. The stated expectation is that contributors self-review and fully understand their code, commit messages, and documentation before requesting maintainer review, with maintainers able to close contributions that do not meet that standard.

**「Impact」** Contributors using LLMs for Go changes should expect maintainers to treat unexplained or unreviewed submissions as the author&\#x27;s responsibility, so they need to verify and be able to defend the code before requesting review.

**「Community Discussion」** Commenters largely called the expectation reasonable, but several questioned enforcement: one argued that assuming good faith means reviewers may spend time on low-quality submissions before identifying them, while another suggested a reputational system may be needed. A broader disagreement emerged over whether foundational open-source infrastructure will remain AI-skeptical while user-facing applications adopt heavier AI code generation.

<details><summary>References</summary>
<ul>
<li>Go Contributions in the LLM Era - The Go Programming Language</li>
<li>Go Project Sets Policy for LLM-Generated Contributions | LDS</li>

</ul>
</details>

**Tags**: `#Go`, `#open source`, `#LLM code review`, `#AI policy`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Simon Willison published a demo video of datasette-agent-sandbox-sprites, a new plugin that uses Fly.io&\#x27;s Sprites 2.0 to give Datasette Agent a sandboxed environment for arbitrary code execution. The plugin is the first backend for a planned general datasette-agent-sandbox abstraction, aimed at tasks such as importing arbitrary data and running data cleanup operations that SQL queries alone cannot express. Fly.io released Sprites 2.0 the same day, and Willison notes that the plugin is early-stage and that he has not been compensated for the video.

rss · Simon Willison · Dec 15, 23:54

**「Background」** Datasette Agent is an agent interface for Datasette, and the author had been seeking a way to let it run arbitrary code for tasks such as importing data and cleaning it up when SQL alone is insufficient. The new datasette-agent-sandbox-sprites plugin is the first backend for a planned datasette-agent-sandbox abstraction, and it uses Fly.io&\#x27;s Sprites 2.0, an upgraded version of the Sprites sandboxing product the author first wrote about in January.

**「Impact」** Developers building Datasette Agent workflows can now run non-SQL data import and cleanup code in a sandbox rather than extending the agent&\#x27;s SQL-only capabilities, though the plugin is a first backend for an abstraction that is still being designed.

**Tags**: `#sandboxing`, `#datasette`, `#AI agents`, `#code execution`, `#fly.io`

---

<a id="item-tech-news-8"></a>
### [IBM Research Blog on Domain-Adapted Tabular Foundation Models](https://huggingface.co/blog/ibm-research/rad-tfm) ⭐️ 7.0/10

IBM Research published a HuggingFace blog post describing an approach to building robust, domain-adapted foundation models for tabular data. The supplied metadata identifies the post as a technical research write-up, but no article text, benchmark results, model names, or availability details were provided, so the specific method and claims cannot be verified.

rss · HuggingFace Blog · Dec 15, 15:13

**「Background」** Tabular foundation models \(TFMs\) are pretrained models intended to generalize across tabular datasets rather than being trained from scratch for each task. The IBM Research post describes RAD-TFM, a model-agnostic two-stage adversarial training framework that constrains adversarial training to generate realistic data, aiming to produce robust and domain-adapted TFMs.

<details><summary>References</summary>
<ul>
<li>Building Robust and Domain-Adapted Tabular Foundation Models</li>
<li>RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models Matthew Peroni</li>
<li>RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models</li>

</ul>
</details>

**Tags**: `#tabular data`, `#foundation models`, `#machine learning`, `#domain adaptation`, `#research`

---

<a id="item-tech-news-9"></a>
### [iOS 27.3 Reintroduces iCloud Private Relay IP Leak](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

Security researchers Mysk report that iOS 27.3 reintroduces a previously fixed iCloud Private Relay flaw in which WebTransport bypasses the relay and exposes the user&\#x27;s IP address. Apple&\#x27;s change was intended to make WebTransport follow proxy settings, failing the connection when no proxy server is available rather than bypassing the proxy, but the same change also bypassed Private Relay. Mysk suspects that some of the original fix commits did not make it into the branch handling the proxy change.

telegram · zaihuapd · Dec 15, 13:39

**「Background」** iCloud Private Relay is designed to prevent websites from seeing a device&\#x27;s real IP address. In iOS 27.3, WebTransport was changed to respect proxy configuration and connect only when a compatible HTTP/3 proxy server is available, but Mysk says this change also bypassed Private Relay, reopening a previously fixed leak.

**「Impact」** Users who rely on iCloud Private Relay to hide their IP addresses from websites may be exposed when a site uses WebTransport, so those users should treat the feature as unreliable for that traffic until Apple addresses the regression.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27 . 3 Springs a Familiar Leak : iCloud Private Relay Not... - CNET</a></li>
<li><a href="https://9to5mac.com/2026/12/15/icloud-private-relay-privacy-failure-is-back-in-ios-27-3/">iCloud Private Relay privacy failure is back in iOS 27 . 3 - 9to5Mac</a></li>
<li><a href="https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html">Apple iOS 27 . 3 Brings Back iCloud Private Relay Bug Exposing Real...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#iOS`, `#iCloud Private Relay`, `#WebTransport`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bank of England sets final terms for systemic sterling stablecoins](https://cointelegraph.com/news/bank-of-england-final-rules-systemic-sterling-stablecoins?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 7.0/10

The Bank of England has finalized rules for issuers of systemic sterling stablecoins, keeping a £40 billion \($51.3 billion\) issuance cap while granting access to central bank liquidity and restricting income from reserves.

rss · Cointelegraph \(加密市场\) · Dec 15, 20:44

**「Background」** The Bank of England retained its £40 billion \($51.3 billion\) cap per systemic sterling stablecoin issuer in the final rules, which take effect only after the UK passes secondary legislation giving the central bank power to safeguard stablecoin reserves.

**「Who is affected」** Sterling stablecoin issuers would gain access to Bank of England liquidity but must keep issuance within the retained £40 billion cap and accept limits on income earned from their reserves, which could constrain how much profit they can make from backing assets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2026-12-15-bank-england-keeps-40-billion-cap-final-uk-stablecoin-framework-455499">Bank of England keeps £ 40 billion cap in final UK stablecoin ...</a></li>
<li><a href="https://cointelegraph.com/news/what-happened-in-crypto-today">Today in crypto: UK Stablecoin Rules , Tokenized Debt and Ethereum...</a></li>
<li><a href="https://www.bankofengland.co.uk/paper/2026/ps/sterling-denominated-systemic-stablecoin">Sterling-denominated systemic stablecoins - Bank of England</a></li>
<li><a href="https://cointelegraph.com/news/bank-of-england-final-rules-systemic-sterling-stablecoins">Bank of England Finalizes Stablecoin Rules Amid ...</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#Bank of England`, `#regulation`, `#UK payments`, `#crypto policy`

---

<a id="item-finance-news-2"></a>
### [Nvidia Halts China Shipments of AI Chips It May Still Legally Sell](https://decrypt.co/385210/nvidia-halts-shipments-china-ai-chips) ⭐️ 7.0/10

Nvidia has reportedly stopped shipping certain AI chips to China even though they remain legally exportable, putting billions of dollars in potential sales in doubt, according to Decrypt. The report comes days before Commerce Secretary Howard Lutnick is due to testify to lawmakers on Washington&\#x27;s handling of restrictions on advanced AI chips.

rss · Decrypt \(加密市场\) · Dec 15, 20:26

**「Background」** Since Washington began restricting sales of Nvidia&\#x27;s most advanced AI chips in 2022, the company&\#x27;s China strategy has relied on selling lower-performance products designed to stay within US export rules, and those are the chips it has now reportedly stopped shipping.

<details><summary>References</summary>
<ul>
<li><a href="https://www.taipeitimes.com/News/biz/archives/2026/12/16/2003869526">Nvidia halts some China AI shipments - Taipei Times</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#semiconductors`, `#China`, `#US policy`

---

<a id="item-finance-news-3"></a>
### [SEC no-action letter opens door for WisdomTree’s tokenized 500-company ETF](https://www.theblock.co/news/regulation/2026-12-15-sec-no-action-letter-opens-door-wisdomtrees-tokenized-500-company-etf-455657) ⭐️ 6.0/10

The SEC’s Division of Corporation Finance said it would not recommend enforcement action against WisdomTree over its operation of a tokenized 500-company ETF, opening a path for the product. The first-of-its-kind no-action letter lets a single 1940 Act fund issue shares in both conventional and tokenized form, convertible one-for-one, with the token serving as the actual fund share.

rss · The Block \(加密市场\) · Dec 15, 17:37

**「Background」** The SEC&\#x27;s Division of Corporation Finance issued a no-action letter, meaning it said it would not recommend enforcement action against WisdomTree for operating the fund. The letter allows a single fund registered under the 1940 Act to issue shares in both conventional and tokenized form, convertible one-for-one, with the token serving as the actual fund share.

**「Who could be affected」** The relief could let US ETF issuers offer tokenized shares through new trading and settlement channels without setting up a separate fund, though the source gives no details on the letter&\#x27;s conditions or timeline.

**Tags**: `#SEC regulation`, `#tokenized ETFs`, `#WisdomTree`, `#asset management`

---

<a id="item-finance-news-4"></a>
### [Coinbase launches U.S. stock perpetual futures on 57 listings](https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631) ⭐️ 6.0/10

Coinbase has launched perpetual futures tied to 55 stocks and two exchange-traded funds on its regulated U.S. derivatives platform, with listings including JPMorgan, Visa and Tesla. Perpetual futures are contracts that track an asset&\#x27;s price without an expiry date.

rss · The Block \(加密市场\) · Dec 15, 16:00

**「Background」** The launch follows the Commodity Futures Trading Commission&\#x27;s clearance of perpetual futures on individual stocks last month, according to Yahoo Finance. Perpetual futures are derivative contracts that track an asset&\#x27;s price without an expiry date.

**「Who is affected」** U.S. retail and institutional traders gain regulated access to leveraged, perpetual exposure to 55 stocks and two ETFs, including JPMorgan, Visa and Tesla, on Coinbase&\#x27;s derivatives platform.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/options/articles/coinbase-launches-u-stock-perps-161300233.html?fr=sycsrp_catchall">Coinbase Launches U.S. Stock Perps, Taking On Traditional ...</a></li>

</ul>
</details>

**Tags**: `#Coinbase`, `#derivatives`, `#crypto exchanges`, `#equities`, `#regulation`

---

<a id="item-finance-news-5"></a>
### [Ledger Links Bitcoin Taproot Key Flaw to Randomness Bug in Eight Apps](https://decrypt.co/385155/ledger-traces-bitcoin-taproot-key-flaw-to-randomness-bug-affecting-eight-apps) ⭐️ 6.0/10

Ledger said a bias in how its operating system generated random numbers could let attackers recover private keys from public signatures, a flaw affecting eight apps. The company attributed the issue to a programming error that produced predictable values used in digital signatures.

rss · Decrypt \(加密市场\) · Dec 15, 15:54

**「Background」** Ledger said the flaw affected eight device apps that use Schnorr signatures, including Bitcoin Taproot, Kaspa and Qtum, and that recovery phrases were not affected; it said it released a fix on December 11.

**「Who is affected」** Ledger users who sent bitcoin from Taproot accounts using a Bitcoin app older than version 2.6.0, and users of seven other apps running on its OS, may face private-key recovery by attackers; Ledger has urged affected users to move funds.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/385155/ledger-traces-bitcoin-taproot-key-flaw-to-randomness-bug-affecting-eight-apps">Ledger Traces Bitcoin Taproot Key Flaw to Randomness Bug ...</a></li>
<li>Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps</li>
<li>Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today | The Block</li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#security vulnerability`, `#hardware wallets`, `#Bitcoin`, `#Ledger`

---

<a id="item-finance-news-6"></a>
### [Hong Kong&\#x27;s wholesale CBDC system supports after-hours derivatives trading](https://cointelegraph.com/news/hong-kong-wholesale-cbdc-derivatives-trading?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Hong Kong&\#x27;s new wholesale CBDC payment system supports after-hours derivatives trading, ahead of a planned 75-minute extension of trading sessions in March 2027.

rss · Cointelegraph \(加密市场\) · Dec 15, 13:17

**「Background」** A wholesale CBDC is a central-bank digital currency used for payments between financial institutions rather than by the public, and Hong Kong&\#x27;s system is being positioned to handle settlement outside regular trading hours.

**Tags**: `#CBDC`, `#Hong Kong`, `#derivatives`, `#market infrastructure`, `#payments`

---

<a id="item-finance-news-7"></a>
### [Euroclear and French Central Bank Launch Tokenized Commercial Paper Infrastructure](https://cointelegraph.com/news/euroclear-french-central-bank-tokenized-debt?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

France&\#x27;s central bank and Euroclear have launched infrastructure for tokenized commercial paper, with eight issuers expected to join the first wave, according to Cointelegraph.

rss · Cointelegraph \(加密市场\) · Dec 15, 11:39

**「Background」** The launch is a new stage of Project Pythagore, an initiative by the Banque de France and Euroclear to bring distributed ledger technology—a shared, tamper-resistant record of transactions—into Europe&\#x27;s largest euro short-term debt market.

**「Who is affected」** The infrastructure is aimed at the roughly $322 billion European commercial paper market, where companies and public bodies borrow for days to months; eight issuers, including Crédit Agricole and Bpifrance, are expected in the first wave.

<details><summary>References</summary>
<ul>
<li><a href="https://www.banque-france.fr/en/press-release/banque-de-france-and-euroclear-bring-tokenised-commercial-paper-market">Banque de France and Euroclear bring tokenised commercial ...</a></li>
<li><a href="https://rategrid.cc/news/euroclear-banque-de-france-tokenized-commercial-paper-322b-market-273">Euroclear , Banque de France Launch Tokenized Debt</a></li>
<li><a href="https://forklog.com/en/euroclear-and-bank-of-france-launch-infrastructure-for-tokenizing-commercial-paper/">Euroclear and Bank of France Launch Infrastructure for Tokenizing ...</a></li>
<li><a href="https://www.spendnode.io/blog/euroclear-pythagore-tokenized-commercial-paper-june-2026/">Euroclear and Banque de France Set 2026 Pilot to Tokenize ...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#commercial paper`, `#Euroclear`, `#central banks`, `#market infrastructure`

---

<a id="item-finance-news-8"></a>
### [DOJ Charges Alleged Facilitator of Myanmar Crypto Scam Center](https://www.theblock.co/news/regulation/2026-12-15-doj-charges-alleged-facilitator-multimillion-dollar-crypto-scam-center-myanmar-455701) ⭐️ 5.0/10

The U.S. Department of Justice charged a person it alleges helped facilitate a multimillion-dollar cryptocurrency scam center in Myanmar, and the U.S. also sanctioned Laos Mobile for allegedly providing internet services to such centers. The source gives no figures, dates, or further details on the alleged scheme.

rss · The Block \(加密市场\) · Dec 15, 21:56

**「Background」** The charges were unsealed by the Justice Department&\#x27;s Scam Center Strike Force, which targets scam compounds in Burma \(Myanmar\) that defraud American victims, according to the Justice Department. The same day, the U.S. sanctioned Laos-based telecom company Laos Mobile for allegedly providing internet service to scam compounds in Myawaddy Township near Myanmar&\#x27;s border with Thailand.

<details><summary>References</summary>
<ul>
<li><a href="https://www.justice.gov/usao-dc/pr/strike-force-unseals-charges-against-chinese-national-facilitating-internet-burma-scam">District of Columbia | Strike Force Unseals Charges Against ...</a></li>
<li><a href="https://myanmar-now.org/en/news/us-sanctions-laos-based-internet-provider-supporting-myanmar-scam-compounds/">US sanctions Laos-based internet provider supporting Myanmar ...</a></li>

</ul>
</details>

**Tags**: `#crypto fraud`, `#enforcement`, `#sanctions`, `#Myanmar`, `#regulation`

---

<a id="item-finance-news-9"></a>
### [Chainlink brings real-time NYSE stock and ETF data to 70+ blockchains](https://www.theblock.co/news/markets/2026-12-15-chainlink-nyse-market-data-datalink-70-blockchains-455390) ⭐️ 5.0/10

Chainlink&\#x27;s DataLink is now delivering real-time NYSE quotes and trade data to more than 70 blockchains, which the company says will help price tokenized stocks and ETFs and value collateral.

rss · The Block \(加密市场\) · Dec 15, 13:31

**「Background」** Chainlink&\#x27;s DataLink is the product now carrying NYSE real-time quotes and trades to more than 70 blockchains, a service the company says covers U.S. equities and ETFs worth over $30 trillion.

**「Who is affected」** Developers and financial institutions building on those 70+ blockchains can use the NYSE feeds to price tokenized stocks and ETFs and to value collateral, according to the announcement.

<details><summary>References</summary>
<ul>
<li>Chainlink brings real-time NYSE market data to more than 70 blockchains</li>
<li><a href="https://crypto.news/chainlink-brings-30-trillion-in-nyse-market-data-to-70-blockchains/">Chainlink brings $30 trillion in NYSE market data to 70 ...</a></li>
<li><a href="https://www.prnewswire.com/news-releases/chainlink-brings-nyses-real-time-data-onchain-for-30-trillion-in-us-stocks-and-etfs-302967174.html">Chainlink Brings NYSE&#x27;s Real-Time Data Onchain for $30 ...</a></li>

</ul>
</details>

**Tags**: `#Chainlink`, `#tokenization`, `#market data`, `#blockchain infrastructure`, `#NYSE`

---

<a id="item-finance-news-10"></a>
### [Ethereum staking exit queue tops 1.45 million ETH after selloff](https://www.theblock.co/news/defi/2026-12-15-ethereum-staking-queues-tilt-more-than-4-to-1-toward-exits-after-market-selloff-455432) ⭐️ 5.0/10

Ethereum&\#x27;s staking exit queue stood at 1.45 million ETH on Tuesday, more than four times the amount waiting to enter staking, following a market selloff.

rss · The Block \(加密市场\) · Dec 15, 12:03

**「Background」** Ethereum staking lets holders lock ETH to help secure the network; withdrawals are processed through a queue, and the exit queue was down from 1.5 million ETH on December 11, according to KuCoin.

**「Potential selling pressure」** The backlog of stakers waiting to withdraw could add to selling pressure on ETH if those holders sell after their withdrawals clear, a risk analysts have flagged amid the recent price decline.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/ethereum-staking-exit-queue-surpasses-entry-queue-by-over-four-to-one">Ethereum Staking Exit Queue Surpasses Entry Queue by Over ...</a></li>
<li><a href="https://www.newsbtc.com/altcoin-news/ethereum-staking-exit-queue/">Ethereum Staking Exit Queue Hits 1.5 Million ETH - NewsBTC</a></li>
<li><a href="https://invezz.com/news/2026/12/14/why-ethereum-price-could-plunge-another-15-as-selling-risks-mount/">Why Ethereum price could plunge another 15% as selling risks ...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#crypto staking`, `#on-chain data`, `#market selloff`

---

<a id="item-finance-news-11"></a>
### [Anthropic Shares Hit New High After 15-Year Sydney Data Center Lease](https://decrypt.co/385193/anthropic-stock-jumps-claude-maker-australian-data-center-deal) ⭐️ 5.0/10

Anthropic shares reached a fresh high after the company signed a 15-year lease for a data center in Sydney, a move the report links to bullish Wall Street forecasts and growing demand for computing power. The headline cites a $1.9 billion deal value, but the source does not break down that figure or name the counterparty.

rss · Decrypt \(加密市场\) · Dec 15, 19:16

**「Background」** Anthropic became a publicly traded company in a Nasdaq debut that opened at $111.50, 34.3% above its $83 IPO price, according to Yahoo Finance.

**「Impact」** The 15-year Sydney lease, reported at about $1.9 billion for a 55-megawatt facility, signals that Anthropic is committing to AI computing capacity well beyond the current investment cycle, which could support demand for Australian data-center operators and power suppliers.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/anthropic-shares-jump-34-nasdaq-170700552.html">Anthropic shares jump 34% in Nasdaq debut after record IPO</a></li>
<li>Anthropic signs 15-year lease for another Australian data centre in ...</li>
<li>Anthropic signs 15-year lease for another Australian data centre in ...</li>
<li>Anthropic Stock Jumps as Claude Maker Secures $1.9 ... - Decrypt</li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI infrastructure`, `#data centers`, `#equities`, `#Australia`

---

<a id="item-finance-news-12"></a>
### [CertiK Reports Record $9.6B in Crypto Hack Losses for 2026](https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik) ⭐️ 5.0/10

Security firm CertiK reported that crypto hack losses reached a record $9.6 billion in 2026, with the Binance heist dominating the total. Even excluding Binance, CertiK said losses rose by a third, as attackers targeted the signing systems and devices surrounding the code.

rss · Decrypt \(加密市场\) · Dec 15, 14:01

**「Background」** CertiK&\#x27;s annual Hack3D report put 2026 crypto hack, scam and exploit losses at $9.6 billion, up 149% from 2025, with October&\#x27;s $6.39 billion Binance hack—attributed to North Korea—accounting for two-thirds of the total.

**「Who is affected」** Crypto exchanges and their customers face heightened risk from attacks on the signing systems and devices used to authorize transactions, which CertiK identified as the main target in 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik">Crypto Hack Losses Hit Record $ 9 . 6 B in 2026 as Binance Heist ...</a></li>
<li><a href="https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik">Crypto Hack Losses Hit Record $9.6B in 2026 as Binance Heist ...</a></li>

</ul>
</details>

**Tags**: `#crypto security`, `#hacks`, `#Binance`, `#CertiK`, `#market risk`

---

<a id="item-finance-news-13"></a>
### [Aave risk adviser proposes halting borrowing of four tokens](https://cointelegraph.com/news/aave-proposal-scale-back-token-borrowing-risks-revenue?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Risk adviser LlamaRisk has proposed halting new borrowing of four tokens, including LINK and GNO, across several Aave markets to limit exposure to bad debt. The proposal is a governance recommendation, not an adopted policy, and the source gives no figures or timeline.

rss · Cointelegraph \(加密市场\) · Dec 15, 21:10

**「Background」** LlamaRisk, an Aave risk service provider, submitted the proposal to Aave&\#x27;s governance forum, recommending disabling LINK borrowing in Ethereum Core Markets, WBNB and GNO borrowing in the BNB Chain and Gnosis markets respectively, and restricting WAVAX borrowing in Avalanche markets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techflowpost.com/en-US/newsletter/149934/llamarisk-aave-link-fb54ca747056fe27e0cf">LlamaRisk proposes limiting borrowing of four tokens ...</a></li>
<li><a href="https://www.binance.com/en/square/post/12-16-2026-llamarisk-proposes-ending-link-wbnb-gno-and-wavax-borrowing-in-some-aave-markets-399312970625718">LlamaRisk Proposes Ending LINK, WBNB, GNO and WAVAX Borrowing ...</a></li>

</ul>
</details>

**Tags**: `#DeFi`, `#Aave`, `#crypto risk management`, `#governance proposal`

---

<a id="item-finance-news-14"></a>
### [Ethereum Tests Faster Staking Exits as $2B in ETH Awaits Withdrawal](https://cointelegraph.com/news/ethereum-tests-faster-staking-exits-2b-eth-awaits-withdrawal?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Ethereum is reportedly testing faster staking exits through its Glamsterdam upgrade while roughly $2 billion in ETH is waiting to be withdrawn, according to a Cointelegraph report. The report says the upgrade could raise daily withdrawal capacity more than fivefold, but it gives no timeline, queue baseline, or supporting detail.

rss · Cointelegraph \(加密市场\) · Dec 15, 19:10

**「Background」** Ethereum limits how much staked ETH can leave the network per period, and withdrawal demand has outpaced new staking deposits, leaving roughly $2 billion in ETH queued to exit as of Dec. 15, according to Validator Queue data cited by KuCoin. Developers began testing the Glamsterdam upgrade on Tuesday, which is tentatively targeted for mainnet on Jan. 26, according to BeInCrypto.

**「Who is affected」** Stakers already in the queue face a wait of roughly 26 days for their ETH, and the proposed Glamsterdam upgrade would not speed up those existing requests, according to BeInCrypto.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/ethereum-staking-exit-queue-nears-2-billion-as-withdrawals-surge">Ethereum Staking Exit Queue Nears $ 2 Billion as Withdrawals Surge</a></li>
<li><a href="https://cointelegraph.com/news/ethereum-tests-faster-staking-exits-2b-eth-awaits-withdrawal">Ethereum Tests Faster Staking Exits Amid $ 2 B ETH Backlog</a></li>
<li><a href="https://beincrypto.com/ethereum-staking-exit-queue-eip-8061/">Ethereum Stakers Face a 26-Day Exit Wait, and the Fix Won&#x27;t Arrive in...</a></li>
<li><a href="https://beincrypto.com/ethereum-staking-exit-queue-eip-8061/">Ethereum Stakers Face a 26-Day Exit Wait, and the Fix Won&#x27;t Arrive...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#crypto staking`, `#protocol upgrade`, `#withdrawals`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Scaling Kimi K3.1 Pro with Disaggregated Inference on MI355X](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 7.0/10

rss · vLLM Blog · Dec 16, 00:00

**「Background」** Serving multi-turn agentic workloads on a 2.8T-parameter hybrid model like Kimi K3.1 Pro is a total-cost-of-ownership problem: long 100K+ token histories must be replayed across many tool-use turns while generation stays fast. The authors&\#x27; Day-0 single-node MI355X release coupled prefill and decode on one 8-GPU node, forcing both phases to share one parallelism layout and HBM pool, which stranded compute at low concurrency and exhausted KV capacity under heavy multi-turn load.

**「Solution」** Moving to multi-node disaggregated inference in vLLM lets the authors specialize prefill and decode separately. Prefill nodes run TP8 with 8-way decode context parallelism \(DCP8\) and MegaMoE EP8, while decode splits into two regimes: a low-ITL mode \(DCP1, draft K=7, persistent FlyDSL MonoKernels\) reached via a same-rail MoRI-IO handoff that converts sequence-sharded prefill into replicated decode, and a throughput mode \(DCP8, K=4\) with fused kernels and DSA local prefix skipping. Right-sizing P:D ratios from 1P1D through 2P3D yields 63.1M tokens/$ at c264 and 335.3 tok/s/user at c8, lifting per-GPU throughput and tokens/$ by 21.9%–48.4% over single-node MI355X at overlapping interactivity points. A shared MoRI-UMBP host-DRAM tier \(~1.8 TB/node, ~9 TB in 2P3D\) supplies 62.2% of queried prefill tokens at c264, paired with Shortest-Prefill-First admission and load-aware routing. On the kernel side, removing TP collectives around MegaMoE EP8 and enabling Large-M 4-bit MXFP4 turned an 11% slowdown into a 14.7% median wall-time reduction on a 128K benchmark, while HBM deduplication preserved 44.73 GiB \(prefill\) and 72.60 GiB \(decode\) available KV per GPU at 0.95 memory utilization. The authors note that throughput sweeps use calibrated synthetic acceptance curves, while real-weight GSM8K runs score 97.88%–98.33% strict match across all five recipes.

**「Takeaway」** The authors conclude that decoupling prefill and decode, co-designing collective removal with HBM capacity recovery, and replacing GPU recomputation with host memory and scheduling are what let multi-node MI355X disaggregated inference push both throughput and interactivity beyond the single-node frontier—though the evidence is tied to one model, hardware stack, and benchmark suite.

**Tags**: `#vLLM`, `#disaggregated inference`, `#AMD MI355X`, `#KV-cache management`, `#MoE inference`

---

<a id="item-tech-blog-2"></a>
### [Sharing One Number Across Two iPhones with iOS 27](https://lifehacker.com/tech/use-your-current-phone-number-with-two-iphones?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · Dec 15, 14:30

**「Background」** For most of mobile phone history, one number meant one device; eSIMs let you add extra lines to a single phone, but not the reverse. Apple&\#x27;s iOS 27 iPhone Handoff feature now lets you share your primary number across two separate iPhones, which the author suggests is useful for a backup device used for travel, gaming, working out, or content creation.

**「Solution」** iPhone Handoff syncs calls, voicemails, texts, and Find My location between the two phones, so whichever device you pick up and unlock becomes active with your number; iCloud-synced data and third-party apps update automatically. It is distinct from Apple&\#x27;s older Handoff continuity feature. Setup requires two iPhones on iOS 27, an eligible carrier plan, the same Apple Account on both, and iCloud for Messages; you can enable it during device setup or later via Settings &gt; Cellular &gt; Set Up Cellular or Add eSIM &gt; Use Number on This iPhone and Another. Once active, the device you switched from shows an arrow icon and the active one displays &quot;Switched to this iPhone&quot; in the Dynamic Island, and the author recommends passcodes on both. The feature is carrier-dependent: T-Mobile charges $5 per month for a secondary device, Verizon is rolling it out via an over-the-air update at $10 per month, and AT&amp;T has not announced plans; Telekom in Germany and EE in the UK also offer it. Disabling it requires contacting the carrier directly, so the author advises checking plan rules and fees first.

**「Takeaway」** iPhone Handoff makes one-number, two-iPhone setups practical, but the author&\#x27;s account shows it remains a carrier-gated feature with recurring fees and a carrier-only off switch, so eligibility and cost should be confirmed before relying on it.

**Tags**: `#iOS`, `#eSIM`, `#mobile carriers`, `#how-to`, `#Apple`

---