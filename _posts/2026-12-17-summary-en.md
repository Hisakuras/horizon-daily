---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 145 items, 25 important content pieces were selected

---

**Technology News**
1. [Oracle Patches 24-Year-Old Oracle24Shell Flaw Allowing Unauthenticated RCE](#item-tech-news-1) ⭐️ 9.0/10
2. [llama.cpp v1.2.0 adds MoE cache work, service mode, and MCP chat](#item-tech-news-2) ⭐️ 8.0/10
3. [iOS Camera Permission Bypass Fixed Across Apple Platforms](#item-tech-news-3) ⭐️ 8.0/10
4. [Jilin University teams report 270K+ superconductivity in La-Sc-H hydrides](#item-tech-news-4) ⭐️ 8.0/10
5. [llama.cpp b13391 adds Vulkan integer-dot matmul for IQ1/IQ2](#item-tech-news-5) ⭐️ 7.0/10
6. [Canada&\#x27;s Bill C-22 and Windscribe&\#x27;s Exit Draw Privacy Concerns](#item-tech-news-6) ⭐️ 7.0/10
7. [fast.ai essay warns AI may erode problem-finding skills](#item-tech-news-7) ⭐️ 7.0/10
8. [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](#item-tech-news-8) ⭐️ 7.0/10
9. [Google Announces Gemini Titanium Cybersecurity Model With Gated Access](#item-tech-news-9) ⭐️ 7.0/10
10. [Four States Sue AI Firms Over Safety Oversight](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Dutch Senate passes tax reform, keeps crypto subject to unrealized gains tax](#item-finance-news-1) ⭐️ 6.0/10
2. [SEC staff says certain lending pools fall outside securities registration](#item-finance-news-2) ⭐️ 6.0/10
3. [Robinhood applies for OCC national trust bank charter for crypto custody](#item-finance-news-3) ⭐️ 6.0/10
4. [Coinbase launches tokens tracking 11 BlackRock iShares ETFs on Base](#item-finance-news-4) ⭐️ 5.0/10
5. [Bitcoin Losses Hit 11-Year High as Senators Scrutinize WLFI Bank Charter](#item-finance-news-5) ⭐️ 5.0/10
6. [Anthropic Declines to Share Full AI Safety Report With UK Lawmakers](#item-finance-news-6) ⭐️ 5.0/10
7. [US Justice Department Hit by AI-Powered Hackers Exploiting Microsoft Flaw](#item-finance-news-7) ⭐️ 5.0/10
8. [Commodity markets split on 24/7 trading as crypto platforms gain ground](#item-finance-news-8) ⭐️ 4.0/10
9. [Gemini Seeks $50M in Unsecured Debt, Flags Possible Bitcoin Sales](#item-finance-news-9) ⭐️ 4.0/10
10. [Ethereum staking exit queue hits 1.52 million ETH](#item-finance-news-10) ⭐️ 4.0/10
11. [Bitcoin quantum-risk supply falls 919,000 BTC, CryptoQuant says](#item-finance-news-11) ⭐️ 4.0/10
12. [Stablecoin Supply Hits Lowest Level Since 2025 as Hyperliquid Volume Falls 56%](#item-finance-news-12) ⭐️ 4.0/10
13. [Initia hit by $3.5 million exploit, third since late October](#item-finance-news-13) ⭐️ 4.0/10

**Technology Blog**
1. [Mac Backup Hacks: Pitfalls and Practical Settings](#item-tech-blog-1) ⭐️ 5.0/10
2. [Bar ID Scanners and the IDScan.net Data Breach](#item-tech-blog-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Oracle Patches 24-Year-Old Oracle24Shell Flaw Allowing Unauthenticated RCE](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507, nicknamed Oracle24Shell, a roughly 24-year-old flaw in Oracle XML DB rated CVSS 9.8. An integer underflow while parsing HTTP authentication headers causes an out-of-bounds write, letting an attacker execute system commands over the network without credentials, including through the default 1521 database listener, and without leaving normal login-failure audit records. Affected releases are 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3 \(including Free\); 19c and 23ai should move to 19.33 and 23.26.4 or later, and 21c requires the December patch. No confirmed in-the-wild exploitation has been reported, but technical analysis and third-party exploit code are circulating.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is the database component that handles XML storage and HTTP access, and the flaw sits in its parsing of HTTP authentication headers. Xint, the security firm that discovered the issue, reported that the bug was fixed in Oracle&\#x27;s December 2026 Critical Security Patch Update, released December 15, 2026 \(UTC\).

**「Impact」** Administrators running affected releases should patch promptly and restrict network access to port 1521, since the flaw is reachable through the default listener. Unsupported older versions such as 9.2 and 10.2 share the underlying defect but receive no regular patches, so Oracle recommends upgrading to a supported release or tightly limiting network exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre-Authentication RCE in Oracle ...</a></li>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24 Shell Database Flaw Lets Attackers Run Server...</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#oracle-database`, `#remote-code-execution`, `#patching`, `#network-security`

---

<a id="item-tech-news-2"></a>
### [llama.cpp v1.2.0 adds MoE cache work, service mode, and MCP chat](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) ⭐️ 8.0/10

llama.cpp v1.2.0 adds support for clef-2, Cohere Transcribe 2.0, NVIDIA Nemotron 3.5 Decision 8B BF16, and DSpark drafts for Spark 2.5, and renames Kolibri to Bienenelfe while still accepting \`LLM\_ARCH\_KOLIBRI1\`. The release extends the MoE cache with in-graph expert lookup, pipelined direct I/O, and reuse of prefill scratch space during decode, and shares a draft context&\#x27;s compute buffers with its target. It also introduces \`llama-server\` service mode with a \`.sock\` control endpoint and \`llama service\` commands, moves multi-modal image decoding to Wuffs, and reworks Llama Chat with MCP as a built-in extension, tool permission modes, auto-compaction, and Hugging Face sign-in. The release updates \`ggml\` to v1.3.0 and includes API changes such as \`llama\_model\_n\_layer\_swa\(\)\`, \`llama\_detokenize\(\)\` returning \`INT32\_MIN\` on overflow, and deprecation of \`--ui-agent\` in favor of browser tools and MCP on any \`llama-server\`.

github · github-actions\[bot\] · Dec 16, 10:52

**「Background」** llama.cpp is an open-source inference engine for running large language models locally, with \`llama-server\` providing an HTTP API and Llama Chat providing a browser interface. The MoE cache stores expert weights outside the main model buffers so mixture-of-experts models can run with less resident memory; this release changes how that cache is filled and reused during inference.

**「Impact」** Users of MoE models should see lower memory pressure and fewer host-to-device transfers from the cache changes, while server operators gain a socket-based service mode and a \`/models/unload?wait=1\` endpoint for controlling model residency. Integrators should note the API changes: \`llama\_detokenize\(\)\` now returns \`INT32\_MIN\` on overflow, RANK pooling is rejected on \`/embeddings\` and \`/v1/embeddings\`, and \`--ui-agent\` is deprecated and ignored.

**Tags**: `#llama.cpp`, `#LLM inference`, `#open source`, `#MoE optimization`, `#MCP`

---

<a id="item-tech-news-3"></a>
### [iOS Camera Permission Bypass Fixed Across Apple Platforms](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A technical write-up documents CVE-2026-86990, an iOS camera permission bypass in which tapping &quot;Don&\#x27;t Allow&quot; did not prevent an app from accessing the camera. The author reports that Apple fixed the flaw on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The post is a single-vendor bug report rather than an independently measured result, and the supplied material does not include the underlying technical details.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** CVE-2026-86990 describes a flaw in which a malicious app could access the camera without user permission on iOS, iPadOS, macOS, and visionOS. Apple fixed it on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2, and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2.

**「Impact」** Users on affected versions should update to the listed fixed releases, since the bypass allowed camera access despite an explicit denial. Developers and security researchers should treat the denial path as a security boundary that requires platform-level enforcement rather than app-level trust.

**「Community Discussion」** Commenters raised related concerns about the camera indicator: one former Apple FaceTime engineer said the green dot was historically controlled by the app using the camera, while another noted that hardware-enforced indicators appear limited to newer devices. A commenter also argued the article should state the fixed versions more prominently, and others reported apps appearing to ignore &quot;Don&\#x27;t Allow&quot; prompts in unrelated contexts.

<details><summary>References</summary>
<ul>
<li><a href="https://zima.valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#permissions`, `#vulnerability disclosure`, `#Apple`, `#privacy`

---

<a id="item-tech-news-4"></a>
### [Jilin University teams report 270K+ superconductivity in La-Sc-H hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent teams at Jilin University&\#x27;s School of Physics, led by Liu Guangtao and Huang Xiaoli, reported superconducting transitions at or above 270K in high-pressure lanthanum-scandium-hydrogen compounds, with both papers published simultaneously in Nature. Liu&\#x27;s team synthesized the cage-structured hydride LaSc₂H₂₄ under high pressure and reproduced transitions above 270K across more than ten sample batches, building on a design concept from academician Ma Yanming and theoretical predictions by professor Liu Hanyu. Huang&\#x27;s team confirmed 270K-plus transitions in a cubic La-Sc-H system and used hydrogen-deuterium isotope substitution, which lowered the transition temperature by about 72K, to show that hydrogen atom vibrations play a key role.

telegram · zaihuapd · Dec 17, 00:46

**「Background」** The Jilin University work builds on theoretical predictions that the ternary hydride LaSc₂H₂₄ could exhibit superconductivity at temperatures up to 316 K under pressure, with the compound calculated to be thermodynamically stable across experimentally accessible pressures. Earlier work by Jilin University and collaborators reported room-temperature superconductivity at 298 K in a ternary hydrogen-rich compound, so the new reports concern the same La-Sc-H material family rather than a new class of superconductor.

**「Impact」** The isotope shift provides experimental evidence that hydrogen lattice vibrations drive the transition, a constraint that guides the search for still higher-temperature hydride superconductors. The results remain high-pressure observations, so any practical application would depend on later work on lower-pressure synthesis and stability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.researchgate.net/publication/381581860_Predicted_hot_superconductivity_in_LaSc2H24_under_pressure">(PDF) Predicted hot superconductivity in LaSc 2 H 24 under pressure</a></li>
<li><a href="https://www.alphaxiv.org/abs/2510.01273">Room-Temperature Superconductivity at 298 K in Ternary... | alphaXiv</a></li>
<li><a href="https://arxiv.org/pdf/2510.01273">Room-Temperature Superconductivity at 298 K in Ternary...</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#materials science`, `#research`, `#high-pressure physics`, `#Nature`

---

<a id="item-tech-news-5"></a>
### [llama.cpp b13391 adds Vulkan integer-dot matmul for IQ1/IQ2](https://github.com/ggml-org/llama.cpp/releases/tag/b13391) ⭐️ 7.0/10

llama.cpp build b13391 adds Vulkan integer-dot matmul support for the IQ1 and IQ2 quantization types \(iq2\_s, iq2\_xs, iq2\_xxs, iq1\_s, and iq1\_m\), which previously fell back to LUT decode with fp16 math. The release reports prompt-processing gains on one Arc A770M: Qwen4-35B-A3B IQ2\_S pp512 rose from 444 to 619 t/s \(+38.8%\) with decode unchanged, and single-type 8B models gained +138% to +165% on pp512. The new pipelines are also registered in the non-coopmat MUL\_MAT\_ID and FP32 dense MUL\_MAT lists so devices without coopmat or with GGML\_VK\_DISABLE\_F16=1 select the integer-dot shader; test-backend-ops MUL\_MAT and MUL\_MAT\_ID pass, with perplexity within 1% of the CPU reference.

github · github-actions\[bot\] · Dec 16, 23:05

**「Background」** The Vulkan backend previously built mul\_mmq only for legacy and K quants plus iq3\_s, iq4\_nl, and iq4\_xs, so IQ1/IQ2 types never reached the integer-dot path. The change adds block\_a\_cache tilings and grid decodes using 32 values per tile with int8 values and block scales kept aside for the int32 accumulator; iq2\_s, iq2\_xs, and iq1\_m use a two-term dot, while iq2\_xxs and iq1\_s use one.

**「Impact」** Users running IQ1/IQ2 quantized models on Vulkan hardware, including devices without coopmat or with GGML\_VK\_DISABLE\_F16=1, should see faster prompt processing without a meaningful perplexity change. The release notes flag that iq1\_m scale assembly must use 32-bit ALU because u16vec4 shifts are pathologically slow on the tested driver, and that the old dequant\_funcs.glsl DATA\_A\_IQ1\_M::dequantize4\(\) helper omits the fp16 d factor and was left untouched.

**Tags**: `#llama.cpp`, `#Vulkan`, `#quantization`, `#LLM inference`, `#GPU kernels`

---

<a id="item-tech-news-6"></a>
### [Canada&\#x27;s Bill C-22 and Windscribe&\#x27;s Exit Draw Privacy Concerns](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

A Hacker News post reports that Canada&\#x27;s Bill C-22, as described by the Canadian Civil Liberties Association, would let the government order digital services to build surveillance and location-tracking capabilities into their products without judicial authorization, with obligations that can be imposed in secret and data retained for up to six months. The post says the bill was opposed by all opposing parties in Canada&\#x27;s legislature, and that Canadian VPN provider Windscribe announced it will not comply and is pulling out of Canada. These claims come from a forum post citing secondary sources and are not independently verified here.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Windscribe, a Canadian VPN provider, announced it is leaving Canada after Bill C-22 became law, saying that staying would mean weakening the privacy protections its users rely on. The company expects its VPN service and no-logs policy to remain the same after moving its headquarters out of Canada.

**「Impact on Canadian digital services」** Digital-service providers operating in Canada may face secret orders to build surveillance and location-tracking capabilities into their products, with data retention of up to six months and no judicial authorization, according to the Canadian Civil Liberties Association. Windscribe has said it will not comply and is leaving Canada, showing that providers may exit the market rather than implement mandated access; the bill&\#x27;s status and the scope of its obligations remain contested in the discussion.

**「Community Discussion」** A Windscribe representative said the bill was tabled in March and moved through the House and Senate with little media or public attention, urging people to follow legislation early. Commenters also argued that mandated access creates an attack surface, citing the Salt Typhoon compromise of US telecom wiretap systems, and said the bill&\#x27;s worst provisions will likely face challenges under Section 8 of the Charter of Rights and Freedoms.

<details><summary>References</summary>
<ul>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://www.iphoneincanada.ca/2026/12/16/windscribe-vpn-leaving-canada-bill-c22/">Windscribe VPN Is Leaving Canada Over Carney’s Spy Bill</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and... | Hacker News</a></li>
<li><a href="https://www.junonews.com/p/what-you-should-know-about-carneys">What you should know about Carney’s surveillance plan</a></li>
<li><a href="https://id-times.com/news/canadians-are-running-out-of-time-to-oppose-bill-c-22/">Canadians Are Running Out Of Time To Oppose Bill C - 22 - ID Times</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#policy`, `#security`, `#canada`

---

<a id="item-tech-news-7"></a>
### [fast.ai essay warns AI may erode problem-finding skills](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay argues that AI&\#x27;s strength at solving well-defined problems may erode the problem-finding skills that decades of research identified as central to effective problem solving. The piece is an opinion and analysis essay rather than a technical release, and it prompted a large Hacker News discussion about how much guidance AI still needs. Commenters noted that the headline overstates or inverts the essay&\#x27;s argument.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Background」** The essay draws on problem-solving research from biology, art, and industrial design, which distinguishes searching for evidence from searching for a hypothesis and describes a co-evolution of problem and solution spaces. Its argument is that current AI models are built to take a well-defined problem with clear constraints and output a solution, which leaves the earlier problem-finding stage largely unaddressed.

**「Community discussion」** One commenter argued that AI still needs human guidance to identify the right problems, but is a strong tool for checking hypotheses and proving concepts when the user does that work. Another said the title is backwards, since the essay&\#x27;s actual claim is that established problem-finding practices expose a flaw in how AI is currently built and used.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#problem-solving`, `#software engineering`, `#research`, `#industry commentary`

---

<a id="item-tech-news-8"></a>
### [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced two voice-agent models: Gemini Live 1 \(gemini-live-1\), positioned for upgrading production voice agents in Google AI Studio and the Gemini API, and Gemini Live Duplex 1 \(gemini-live-duplex-1\), available for experimentation in AI Studio and via the Live Interactions API over WebRTC and WebSocket. The Live Interactions API adds asynchronous tool calling and Google Search grounding. The announcement describes availability and capabilities but provides no benchmark results or independent performance measurements.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Google&\#x27;s announcement introduces two distinct voice-agent models: Gemini Live 1 for production voice agents via AI Studio and the Gemini API, and Gemini Live Duplex 1, described in Google&\#x27;s documentation as a full-duplex audio-visual model on the Live Interactions API. The Live Interactions API supports WebRTC and WebSocket connections, async tool calling, and Google Search grounding.

**「Developer impact」** Developers building real-time voice agents can now choose between a production-oriented model and a duplex model exposed through WebRTC and WebSocket transports, with async tool calling and Search grounding available on the latter. Teams evaluating the duplex model should test audio latency and echo handling themselves, since early user reports describe lag and feedback issues in AI Studio.

**「Early user reports」** One commenter reported that after a couple of minutes in AI Studio, the transcript stayed current while the audio lagged several sentences behind, and speculated it was a UI issue rather than a model problem. Another described Gemini Live 1 talking to itself when run through speakers and a microphone at high volume, noting the model identified the problem but could not isolate its own voice; a third reported a short test that &quot;seems good.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#voice agents`, `#realtime APIs`, `#Google AI`, `#WebRTC`

---

<a id="item-tech-news-9"></a>
### [Google Announces Gemini Titanium Cybersecurity Model With Gated Access](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google announced Gemini Titanium, a frontier cybersecurity-focused Gemini model that it claims has industry-leading defensive performance. Access is limited to vetted partners through a new Fairwind Beacon tier of the Fairwind Program, and Google says the model is already being deployed with some internal teams and tested with Wiz, Mandiant, and Google&\#x27;s security operations teams. In early testing, Google says five groups of security researchers used it to find and report more than 100 zero-day vulnerabilities within 48 hours, with the findings being handled through responsible disclosure.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Google&\#x27;s Fairwind Program already offers cyber-enabled Gemini models, including Neon, Carbon, and Argon, for defensive operations and remediation, with baseline support for dual-use penetration testing and red teaming. Gemini Titanium is the new frontier cyber-defense model, and Google is making it available through Fairwind Beacon, a newly added tier for approved partners that undergo additional review.

**「Impact」** Because access requires additional vetting through Fairwind Beacon, smaller teams and individual developers cannot use Titanium directly and will need to rely on general-purpose models or approved partners for defensive security work.

**「Community Discussion」** Commenters questioned why reverse engineering would be treated as more dangerous than penetration testing, arguing that quickly decoding malicious scripts and executables is valuable for defenders. Others raised concerns that gated access to cybersecurity models primarily serves large, established organizations and leaves small startups and non-enterprise developers without a clear path to use them.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program : Gemini Cyber Models ... — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**Tags**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model access`, `#industry news`

---

<a id="item-tech-news-10"></a>
### [Four States Sue AI Firms Over Safety Oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire filed suit Wednesday in the U.S. District Court for Rhode Island against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot, and Zhipu. The states allege the companies raced to build more advanced models without adequately addressing existing safety problems, and they seek court-ordered independent safety oversight, liability for model-caused harms, and whistleblower protections. They also requested a preliminary injunction barring U.S. companies from training or releasing frontier models until they prove their systems are safe enough. The source provides no case number, legal analysis, or company responses.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** The suit was filed in federal court in Rhode Island by the attorneys general of Rhode Island, Kentucky, New Mexico, and New Hampshire, and it names both U.S. and Chinese AI developers as defendants. The states&\#x27; central claim is that companies are racing to build more advanced models while leaving existing safety problems unaddressed, and that firms should not serve as their own safety inspectors.

**「Impact」** If granted, the requested injunction would halt frontier-model training and releases by the U.S. defendants pending a safety showing, a condition that could affect their development timelines and deployment plans.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>
<li><a href="https://nypost.com/2026/12/16/business/states-suing-openai-anthropic-spacex-meta-over-high-risk-models-breakneck-race-to-the-ai-bottom/">States suing OpenAI , Anthropic , SpaceX , Meta over high-risk models...</a></li>
<li><a href="https://www.nytimes.com/2026/12/16/technology/ai-lawsuit-states-new-mexico.html">States Sue A . I . Companies Over ‘Ultrahazardous Activity’ - The New ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#industry policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Dutch Senate passes tax reform, keeps crypto subject to unrealized gains tax](https://cointelegraph.com/news/dutch-senate-passes-tax-reform-keeps-crypto-subject-unrealized-gains-tax?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

The Dutch Senate passed a tax reform that keeps direct cryptocurrency holdings subject to tax on unrealized gains in 2029, meaning investors could owe tax on paper profits before selling. Any shift to taxing only realized gains would require further legislation.

rss · Cointelegraph \(加密市场\) · Dec 16, 18:17

**「Background」** Unrealized gains are increases in an asset&\#x27;s value that have not yet been locked in by a sale, so taxing them can create a bill even when no cash has been received. The source gives no tax rates or other effective-date details beyond 2029.

**「Impact」** Dutch investors who hold crypto directly could face tax liabilities on gains they have not yet realized, while a move to realized-gains taxation remains dependent on additional legislation.

**Tags**: `#crypto taxation`, `#Netherlands`, `#tax policy`, `#digital assets`, `#regulation`

---

<a id="item-finance-news-2"></a>
### [SEC staff says certain lending pools fall outside securities registration](https://www.theblock.co/news/regulation/2026-12-16-sec-clarifies-certain-lending-pools-fall-outside-securities-registration-requirements-455866) ⭐️ 6.0/10

The SEC issued a statement on Wednesday clarifying that certain lending pools fall outside securities registration requirements, as the industry debates how vaults should be regulated. The source gives no detail on the statement&\#x27;s scope, conditions, or legal effect.

rss · The Block \(加密市场\) · Dec 16, 22:35

**「Background」** The statement was issued by the SEC&\#x27;s Division of Corporation Finance on Dec. 16, 2026, and applies to pools designed to pool and lend non-security crypto assets on a permissionless basis through smart contracts, according to reports on the guidance.

**「Who is affected」** The clarification could reduce registration uncertainty for operators of onchain lending pools that meet the SEC staff&\#x27;s conditions, though the statement is nonbinding and does not name specific protocols.

<details><summary>References</summary>
<ul>
<li><a href="https://coinalertnews.com/news/2026/12/16/sec-defi-lending-pool-rules">SEC Clarifies DeFi Lending Pool Rules, Exposing Governance ...</a></li>
<li><a href="https://www.ainvest.com/news/the-sec-drew-a-line-through-defi-lending-it-runs-along-the-fee-switch-2612/">The SEC Drew a Line Through DeFi Lending. It Runs Along the ...</a></li>

</ul>
</details>

**Tags**: `#SEC regulation`, `#securities registration`, `#crypto lending`, `#DeFi`, `#policy`

---

<a id="item-finance-news-3"></a>
### [Robinhood applies for OCC national trust bank charter for crypto custody](https://www.theblock.co/news/regulation/2026-12-16-robinhood-seeks-occ-national-trust-bank-charter-provide-crypto-custody-455856) ⭐️ 6.0/10

Robinhood Markets is applying to the Office of the Comptroller of the Currency for a national trust bank charter to offer crypto custody services, following crypto exchange OKX and payments firm MoonPay in seeking such a charter in recent weeks.

rss · The Block \(加密市场\) · Dec 16, 19:21

**「Background」** Robinhood&\#x27;s filing follows recent national trust bank charter applications from crypto exchange OKX, which filed with the OCC on December 1, 2026, and payments firm MoonPay, which applied in November 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/okx-national-trust-bank-charter-occ/">OKX applies for a US national trust bank charter</a></li>
<li><a href="https://www.cryptotimes.io/2026/11/20/moonpay-files-occ-application-to-set-up-national-trust-bank/">MoonPay Files OCC Application to Set Up National Trust Bank</a></li>

</ul>
</details>

**Tags**: `#crypto custody`, `#banking regulation`, `#OCC charter`, `#Robinhood`, `#fintech`

---

<a id="item-finance-news-4"></a>
### [Coinbase launches tokens tracking 11 BlackRock iShares ETFs on Base](https://www.theblock.co/news/markets/2026-12-16-coinbase-tokenized-blackrock-ishares-etfs-base-455714) ⭐️ 5.0/10

Coinbase has launched tokens tied to 11 BlackRock iShares ETFs, including the bitcoin fund IBIT, the S&amp;P 500 fund IVV, the semiconductor fund SOXX and the gold fund IAU, letting eligible non-U.S. investors trade them around the clock on Coinbase&\#x27;s Base network.

rss · The Block \(加密市场\) · Dec 16, 13:00

**「Background」** Tokenization means issuing a digital token whose value tracks an underlying asset, here an ETF share; the funds span Treasuries, gold and international equities, and Coinbase says the tokens can be traded permissionlessly.

**Tags**: `#tokenization`, `#ETFs`, `#Coinbase`, `#BlackRock`, `#crypto markets`

---

<a id="item-finance-news-5"></a>
### [Bitcoin Losses Hit 11-Year High as Senators Scrutinize WLFI Bank Charter](https://www.theblock.co/newsletters/the-daily/2026-12-16-bitcoin-worst-bear-market-since-2015-senators-scrutinize-wlfis-bank-charter-more-crypto-news-455704) ⭐️ 5.0/10

A crypto newsletter reports that the share of bitcoin supply held at a loss has reached an 11-year high, and that U.S. senators are stepping up scrutiny of World Liberty Financial&\#x27;s bank charter application. The item gives no figures for the loss share or details of the senators&\#x27; concerns.

rss · The Block \(加密市场\) · Dec 16, 05:40

**「Background」** World Liberty Financial, the crypto venture co-founded by President Donald Trump, applied for a U.S. bank charter in January 2026, drawing an immediate objection from Sen. Elizabeth Warren, the top Democrat on the Senate Banking Committee \(tool-2-1\). At a Senate Banking Committee hearing, Democratic Sen. Angela Alsobrooks questioned the application after the company&\#x27;s WLFI token fell more than 50% and its USD1 stablecoin briefly traded near $0.94 before recovering \(tool-2-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.banking.senate.gov/newsroom/minority/warren-statement-on-world-liberty-financial-applying-for-a-us-bank-charter/">Warren Statement on World Liberty Financial Applying for a US ...</a></li>
<li><a href="https://www.gate.com/news/detail/senators-question-world-liberty-financial-bank-charter-after-token-crash-26305133">Senators Question World Liberty Financial Bank Charter After ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#crypto markets`, `#bank regulation`, `#policy scrutiny`, `#newsletter roundup`

---

<a id="item-finance-news-6"></a>
### [Anthropic Declines to Share Full AI Safety Report With UK Lawmakers](https://decrypt.co/385254/anthropic-refuses-share-full-ai-safety-report-uk-lawmakers) ⭐️ 5.0/10

Anthropic refused to give UK lawmakers its full AI safety report even on a confidential basis, offering a private briefing instead and citing commercial and safety risks, as lawmakers seek evidence of how quickly AI is accelerating the development of its own successors.

rss · Decrypt \(加密市场\) · Dec 16, 19:46

**「Background」** Anthropic had already refused a UK parliamentary committee&\#x27;s request for an unredacted copy of the safety report, and the committee had set a Friday deadline for the company to provide it, according to the Financial Times. The report was produced by METR, an outside evaluator, which says the redacted passages cover its most important findings about Anthropic&\#x27;s progress.

**「Impact」** UK lawmakers seeking evidence on how fast AI is advancing toward developing its own successors will have to rely on a private briefing rather than the full report, limiting the public record available to other regulators and researchers.

<details><summary>References</summary>
<ul>
<li><a href="https://the-decoder.com/anthropic-rejects-uk-parliaments-second-request-for-unredacted-ai-safety-report/">Anthropic rejects UK Parliament&#x27;s second request for ...</a></li>
<li><a href="https://www.ft.com/content/53bfff55-c5ef-4a5c-90fc-bc70e3dcd48a?syn-25a6b1a6=1">Anthropic refuses to provide MPs with ‘serious’ report</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI regulation`, `#UK policy`, `#Anthropic`, `#corporate disclosure`

---

<a id="item-finance-news-7"></a>
### [US Justice Department Hit by AI-Powered Hackers Exploiting Microsoft Flaw](https://decrypt.co/385250/justice-department-ai-powered-hack-microsoft-flaw) ⭐️ 5.0/10

The Justice Department&\#x27;s emergency communications system was reportedly compromised in an AI-assisted cyberattack exploiting a Microsoft flaw, part of a broader campaign that has affected government and corporate servers in dozens of countries, according to a report. The account names no officials, dates, scope figures, or confirmed attribution.

rss · Decrypt \(加密市场\) · Dec 16, 18:19

**「Background」** Cybersecurity researchers reportedly found evidence that the breach may have exposed government employees&\#x27; phone numbers and text communications, and said a separate campaign exploiting the same Microsoft vulnerability compromised 532 servers across 56 countries.

**「Impact」** The reported breach could affect how US government agencies and companies using Microsoft web server software secure their systems, since the campaign is said to have targeted servers in dozens of countries. The source does not establish the scope of any data loss or the consequences for affected users.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/385250/justice-department-ai-powered-hack-microsoft-flaw">US Justice Department Hit by AI-Powered Hackers Exploiting ...</a></li>
<li><a href="https://apnews.com/article/government-agency-cyberattacks-microsoft-ai-exploitation-328dbee8ec8a46c53768edc0348f1936">Cyberattacks target US government agencies with AI-driven ...</a></li>
<li><a href="https://cybersecuritynews.com/nasa-us-government-ai-cyberattack-iis-flaw/">AI-Powered Hackers Breach NASA and US Government Agencies ...</a></li>
<li><a href="https://cybernews.com/security/ai-hackers-breach-us-government-servers-nemesiis/">AI hackers breach federal systems via Microsoft flaw</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#US government`, `#Microsoft`, `#AI`, `#data breach`

---

<a id="item-finance-news-8"></a>
### [Commodity markets split on 24/7 trading as crypto platforms gain ground](https://cointelegraph.com/news/commodity-markets-split-24-trading-crypto-platforms-gain-ground?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Industry participants warned about risks from round-the-clock oil futures trading, while crude oil contracts on Hyperliquid reportedly drew $4.15 billion in monthly volume, according to Cointelegraph.

rss · Cointelegraph \(加密市场\) · Dec 16, 21:19

**「Background」** Hyperliquid&\#x27;s crude oil contracts are perpetual swaps traded on a decentralized exchange, letting traders speculate on oil prices using cryptocurrency as collateral without owning the physical commodity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mexc.com/news/897014">Hyperliquid Crude Oil Futures Volume Skyrockets... | MEXC News</a></li>

</ul>
</details>

**Tags**: `#commodities`, `#crypto trading`, `#oil futures`, `#market structure`, `#24/7 trading`

---

<a id="item-finance-news-9"></a>
### [Gemini Seeks $50M in Unsecured Debt, Flags Possible Bitcoin Sales](https://cointelegraph.com/news/gemini-50m-debt-raise-flags-potential-bitcoin-sales?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Gemini is seeking $50 million in unsecured notes to fund margin lending and general corporate purposes, and it has flagged that it may sell Bitcoin, according to Cointelegraph. The company&\#x27;s shares have fallen nearly 90% this year.

rss · Cointelegraph \(加密市场\) · Dec 16, 18:54

**「Background」** Unsecured notes are debt not backed by specific collateral, so lenders rely on the company&\#x27;s overall creditworthiness; the report gives no terms or pricing for the proposed raise.

**Tags**: `#Gemini`, `#debt financing`, `#crypto exchange`, `#Bitcoin`, `#equity decline`

---

<a id="item-finance-news-10"></a>
### [Ethereum staking exit queue hits 1.52 million ETH](https://cointelegraph.com/news/ethereum-staking-holds-up-exit-queue-figment?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Ethereum&\#x27;s staking exit queue has reached 1.52 million ETH, and Figment says the Glamsterdam upgrade could shorten exit waits from 26 days to about a week.

rss · Cointelegraph \(加密市场\) · Dec 16, 13:15

**「Background」** Ethereum&\#x27;s exit queue has reversed from the entry queue seen in October, with nearly 1.5 million ETH waiting to leave staking as of mid-December, according to CoinDesk. Developers are scheduled to test the Glamsterdam upgrade, which Figment says could shorten exit waits from 26 days to about a week.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/ethereum-tests-faster-staking-exits-2b-eth-awaits-withdrawal">Ethereum Tests Faster Staking Exits Amid $2B ETH Backlog</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/13/ethereum-s-25-day-staking-wait-has-flipped-from-getting-in-to-getting-out">ETH news: Ethereum &#x27;s 25-day staking wait has flipped from getting in...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#crypto staking`, `#network upgrades`, `#crypto markets`

---

<a id="item-finance-news-11"></a>
### [Bitcoin quantum-risk supply falls 919,000 BTC, CryptoQuant says](https://www.theblock.co/news/macro/2026-12-16-bitcoin-supply-exposed-to-quantum-risk-drops-cryptoquant-455839) ⭐️ 4.0/10

CryptoQuant reports that Bitcoin supply exposed to quantum risk fell by 919,000 BTC, with most of the drop coming from Binance and Upbit moving over 700,000 BTC to addresses with hidden public keys.

rss · The Block \(加密市场\) · Dec 16, 18:12

**「Background」** CryptoQuant estimated that 6.35 million BTC, or 31.6% of total supply, remained in addresses with exposed public keys as of Dec. 13, down from 36.1% on Dec. 3, with Binance and Upbit accounting for most of the decline.

**「Why it matters」** The shift affects Bitcoin holders whose coins sit on exchanges, since moving them to addresses with hidden public keys reduces the supply CryptoQuant counts as exposed to a future quantum-computer attack. Binance Research has said quantum computers do not pose an imminent threat to exposed coins, so the change is a precautionary custody move rather than a response to an active attack.

<details><summary>References</summary>
<ul>
<li><a href="https://coinness.com/en/news/1179705">CryptoQuant says 919,000 BTC exposed to quantum computing ...</a></li>
<li><a href="https://www.ainvest.com/news/bitcoins-quantum-exposure-fell-by-919-000-btc-the-hard-part-did-not-move-2612/">Bitcoin&#x27;s Quantum Exposure Fell by 919,000 BTC. The Hard Part ...</a></li>
<li><a href="https://www.tradingview.com/news/cryptobriefing:8462ed3cd094b:0-binance-research-says-35-4-of-bitcoin-supply-has-exposed-public-keys/">Binance Research says 35.4% of Bitcoin supply has exposed public ...</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#crypto custody`, `#quantum risk`, `#on-chain data`, `#exchanges`

---

<a id="item-finance-news-12"></a>
### [Stablecoin Supply Hits Lowest Level Since 2025 as Hyperliquid Volume Falls 56%](https://www.theblock.co/newsletters/data-and-insights/2026-12-16-stablecoin-supply-lowest-level-since-2025-455785) ⭐️ 4.0/10

Stablecoin supply reportedly fell to its lowest level since 2025, while Hyperliquid&\#x27;s weekly trading volume dropped 56% to $47.7 billion from more than $108 billion the prior week, according to the report.

rss · The Block \(加密市场\) · Dec 16, 16:45

**「Background」** The source says Hyperliquid&\#x27;s weekly volume fell 56% to $47.7 billion from more than $108 billion in the week ending November 30, when the platform posted a record-high-volume week.

**Tags**: `#stablecoins`, `#crypto markets`, `#trading volume`, `#Hyperliquid`

---

<a id="item-finance-news-13"></a>
### [Initia hit by $3.5 million exploit, third since late October](https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-in-less-two-months-455821) ⭐️ 4.0/10

Initia suffered a $3.5 million exploit, its third since late October, bringing total losses from the three incidents to roughly $6.8 million, according to The Block.

rss · The Block \(加密市场\) · Dec 16, 16:07

**「Background」** Initia is a blockchain project that combines a Layer 1 network with customizable Layer 2 rollups, which are secondary chains built on top of it. The latest exploit follows two earlier incidents since late October, including a November breach that an external report attributes to a command injection attack using a compromised Google Cloud key.

**「Impact」** Initia halted its Layer 1 blockchain and several connected rollups after the exploit, according to reports, which could disrupt users and applications relying on those networks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gate.com/learn/articles/what-is-initia-init/9034">What Is Initia (INIT)? Modular Blockchain with Cosmos L1 and ...</a></li>
<li><a href="https://itokenly.com/hacks/initia-rollup-infrastructure-november-2026">Initia rollup infrastructure (November 2026) hack — November ...</a></li>
<li><a href="https://news.bitcoin.com/security/initia-halts-blockchain-after-3-5m-exploit-third-major-breach-two-months/">Initia Halts Blockchain After $3.5M Exploit, Its Third Major ...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/16/initia-halts-blockchain-after-3-5m-usdc-theft-via-movevm-exploit/">Initia Halts Blockchain After $3.5M USDC Theft via MoveVM Exploit</a></li>
<li><a href="https://coin360.com/news/initia-movevm-exploit-network-halt">Initia Halts Network After $3.5M MoveVM Exploit</a></li>

</ul>
</details>

**Tags**: `#crypto exploit`, `#blockchain security`, `#Initia`, `#digital assets`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Mac Backup Hacks: Pitfalls and Practical Settings](https://lifehacker.com/tech/10-backup-hacks-every-mac-user-should-know?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · Dec 16, 17:00

**「Background」** macOS ships with built-in backup tools, but the author argues that default settings can leave important files unprotected or bloat backups with data you don&\#x27;t need. The piece is a practical checklist for Mac users who want to make sure their backups actually capture what matters.

**「Solution」** The most consequential warning concerns Optimize Mac Storage: when it&\#x27;s on, full-size iCloud files and photos are replaced by cloud-only placeholders, and because Time Machine and third-party backup tools copy only what&\#x27;s physically on the Mac, those items aren&\#x27;t backed up at all. Since iCloud syncs rather than archives, a deletion or corruption propagates everywhere, so the author recommends turning the setting off if space allows or manually backing up photos to a separate drive. Other tips address backup hygiene and resilience: add multiple Time Machine disks to follow the 3-2-1 rule, exclude Downloads and other low-value data to prevent bloat, and schedule quarterly or monthly restore tests to confirm backups aren&\#x27;t corrupted. The author also suggests merging duplicate and burst photos, purging hidden system data and old Messages, compressing rarely used files with Finder&\#x27;s built-in tool, and moving large inactive data to a cold-storage drive to preserve limited iCloud space. For security, Advanced Data Protection enables end-to-end encryption of iCloud backups, though losing both account access and recovery methods means permanent data loss. Finally, the author notes that macOS 27 drops support for AFP-based hardware such as AirPort Time Capsules, so users should verify their backup disk uses APFS or SMB to avoid backups silently stopping.

**「Takeaway」** The author&\#x27;s larger point is that automatic backups are only as good as their configuration: cloud-only placeholders, untested restores, and aging disk formats can quietly leave Mac users unprotected, so periodic review of settings and restore tests matters as much as enabling Time Machine.

**Tags**: `#macOS`, `#backup`, `#Time Machine`, `#iCloud`, `#data protection`

---

<a id="item-tech-blog-2"></a>
### [Bar ID Scanners and the IDScan.net Data Breach](https://lifehacker.com/tech/when-a-bar-scans-your-drivers-license-it-might-end-up-in-a-data-breach?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · Dec 16, 16:00

**「Background」** Bars, liquor stores, dispensaries, and retailers increasingly use digital ID scanners to verify age and prevent fraud, but those scans can be retained for months or years and sent to third-party cloud vendors. A reported breach at ID verification platform IDScan.net, which exposed more than 153 million U.S. and Canadian driver&\#x27;s licenses, has drawn congressional questions and highlighted how routine ID checks can become a security risk.

**「Solution」** The article traces the incident to a dark-web site called Nexus, which advertised access to over 153 million driver&\#x27;s licenses, 10 million ID cards, three million travel documents, and 579,000 medical records. Cybersecurity journalist Brian Krebs was alerted to the site as early as Aug. 31, found his own license offered as a free sample, and on Sept. 1 published a report linking the scans to IDScan.net by matching timestamps, travel dates, and image formats; the FBI then opened an investigation, and IDScan.net&\#x27;s Sept. 4 notice said it found evidence of a breach into its VeriScan platform between April 4 and Sept. 2. The article explains that a barcode scan can expose name, home address, date of birth, license number, and physical description, while image-based scanners at larger venues also capture high-resolution front-and-back photos under infrared and ultraviolet light. IDScan.net&\#x27;s documentation says VeriScan admins can choose settings including “Do not collect data,” “Collect all,” and, on higher plans, anonymized or custom field collection, but scans also carry timestamps and geolocation data that Krebs used to connect the leaks to the vendor. Legally, the article notes there is no federal U.S. retention law for bar scans, leaving a patchwork of state rules—California&\#x27;s Civil Code 1798.90.1 restricts use to age verification, and the ACLU says at least 17 states restrict ID scanning, often with broad exceptions—while Canada&\#x27;s PIPEDA requires valid purpose, consent, and limited retention, with Quebec imposing stricter consent and biometric rules. Consumers can generally refuse a digital scan and ask for a visual check, though businesses may refuse service, and the article recommends credit freezes, IdentityTheft.gov reports, and, for California residents, a DMV fraud review form.

**「Takeaway」** The IDScan.net episode shows that routine bar and retail ID scanning creates a large, cloud-connected attack surface that current U.S. and Canadian retention rules only partially address, leaving consumers to rely on refusal rights and standard identity-theft remediation.

**Tags**: `#privacy`, `#data breach`, `#identity verification`, `#consumer security`, `#data retention law`

---