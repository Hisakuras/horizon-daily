---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 70 items, 22 important content pieces were selected

---

**Technology News**
1. [Gravity Linux Announces M4 Mac Port With Vulkan 1.4](#item-tech-news-1) ⭐️ 7.0/10
2. [Dropbear SSH Timing Leak Can Expose ECDSA Host Keys](#item-tech-news-2) ⭐️ 7.0/10
3. [Native macOS Ported to OnePlus Pad 2 Pro Tablet](#item-tech-news-3) ⭐️ 7.0/10
4. [Developer builds 144 km² hometown 3D world via Echo Dot](#item-tech-news-4) ⭐️ 7.0/10
5. [Essay Argues Rust Should Decentralize Its Governance](#item-tech-news-5) ⭐️ 7.0/10
6. [GPT-6.3 Astra Generates Video and 3D Animation via Code](#item-tech-news-6) ⭐️ 7.0/10
7. [Azure 多区域存储故障持续逾 8 小时，微软暂停常规部署](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Report: Sanctioned Russian Firm A7 Allegedly Swapped Moscow Cash for Tether in $10 Billion Scheme](#item-finance-news-1) ⭐️ 7.0/10
2. [Bamboo Crypto App Halts Withdrawals After Entering Voluntary Administration](#item-finance-news-2) ⭐️ 5.0/10
3. [Kbank and SBI Holdings to Explore Stablecoin Remittance](#item-finance-news-3) ⭐️ 5.0/10
4. [US Bitcoin ETFs Post $571M Weekly Inflow, Ending Six-Week Outflow Streak](#item-finance-news-4) ⭐️ 4.0/10
5. [Bitcoin holders moved $30B out of quantum-vulnerable addresses in a week](#item-finance-news-5) ⭐️ 4.0/10
6. [Report Links Online Sports Betting to US Bankruptcy and Suicide Increases](#item-finance-news-6) ⭐️ 4.0/10
7. [Etherscan Investigating Exploitation of Two Microsoft Flaws on Its Servers](#item-finance-news-7) ⭐️ 4.0/10
8. [Strategy&\#x27;s STRC Buybacks Top $2 Billion This Quarter](#item-finance-news-8) ⭐️ 4.0/10
9. [Bitcoin Heads Into Pre-Christmas Week Down Over 20% in December](#item-finance-news-9) ⭐️ 3.0/10
10. [Bitcoin Ends Nine-Week Losing Streak With About 3% Weekly Gain](#item-finance-news-10) ⭐️ 3.0/10
11. [Dormant Bitcoin Wallet Moves $186 Million After Six Years](#item-finance-news-11) ⭐️ 3.0/10
12. [Crypto Digest: Vitalik on Ethereum and AI, Bitcoin Developers Push Fork](#item-finance-news-12) ⭐️ 2.0/10
13. [Hash-Based Signatures Explained as Quantum-Resistant Crypto Tool](#item-finance-news-13) ⭐️ 2.0/10
14. [Cointelegraph Crypto Daily Roundup Contains No News](#item-finance-news-14) ⭐️ 1.0/10

**Technology Blog**
1. [Serving DeepSeek-V4.1-Flash on a 64-NPU Atlas 950 SuperPoD](#item-tech-blog-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gravity Linux Announces M4 Mac Port With Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux published a blog post announcing a Linux port for Apple M4 Macs with Vulkan 1.4 support and a new audio safety approach. The post describes an inline DSP component called beatdropd that processes output samples and monitors sense data, rather than relying on an out-of-band monitor that shuts off or attenuates audio when a speaker is at risk. The announcement is a project blog release; no source content was supplied, so the specific kernel versions, distro packaging, and hardware coverage remain unverified. The post also references an imminent M5 launch, but no details on that claim are available.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Gravity Linux&\#x27;s announcement is an Alpha release for all M4-class Macs and the MacBook Neo, not a stable port; the project lists limitations alongside features such as Vulkan 1.4, external monitors over USB-C, and an overhauled audio stack. The release also enters a field where multiple Linux-on-Mac projects now compete, with commenters noting that these efforts build on upstream patches from Asahi Linux.

**「Impact」** For M4 Mac owners, the practical question is whether Gravity&\#x27;s audio path can be adopted without breaking existing Asahi-based setups: Asahi&\#x27;s speakersafetyd is a separate monitor that reads amplifier feedback and lowers volume when speakers get too warm, whereas Gravity&\#x27;s beatdropd is described as an inline DSP that processes output samples. Users evaluating the port should check whether it relies on upstream Asahi patches and whether the inline approach is validated for speaker protection before trusting it on hardware.

**「Community Discussion」** Commenters debated the audio design: amluto argued Gravity&\#x27;s inline DSP approach is &quot;dramatically superior&quot; to Asahi&\#x27;s speakersafetyd, which he described as an out-of-band monitor that shuts off or attenuates audio when a speaker is at risk. cavoirom pushed back on negative comparisons, noting that these Linux distros use upstream patches from Asahi and that Asahi focuses on upstreaming its work to benefit all distros. Other commenters said they hope the Mac efforts are upstreamed so arbitrary Linux distributions can run on Apple hardware, with one noting it still appears impossible to fully remove macOS.

<details><summary>References</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M 4 Class Macs with Vulkan ... — Gravity Linux</a></li>
<li><a href="https://news.ycombinator.com/item?id=50880229">Linux for M 4 Macs with Vulkan 1 . 4 ; M5 Launch Imminent; Gravity ...</a></li>
<li><a href="https://tproger.ru/news/gravity-linux-zapustil-windows-igry-na-mac-s-m4-cherez-vulkan-1-4">Gravity Linux для Mac на M 4 : игры, установка, ограничения</a></li>
<li><a href="https://github.com/AsahiLinux/asahi-audio">GitHub - AsahiLinux/ asahi - audio : Userspace audio for Asahi Linux</a></li>
<li><a href="https://git.sudo.is/mirrors/AsahiLinux-docs/wiki/SW:Speakers">SW: Speakers - AsahiLinux-docs - git.sudo.is</a></li>

</ul>
</details>

**Tags**: `#linux`, `#apple-silicon`, `#vulkan`, `#open-source`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [Dropbear SSH Timing Leak Can Expose ECDSA Host Keys](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 7.0/10

CVE-2026-146431 is a timing side-channel in Dropbear SSH that can leak ECDSA host private keys, according to the NVD entry. The disclosure does not specify affected versions, a fix release, or whether a patch is available. Because the leak concerns the host key, the practical worst case is server impersonation rather than unauthorized login, as commenters noted. Dropbear&\#x27;s use in embedded firmware that rarely receives updates is the main scope concern raised in discussion.

hackernews · cyphar · Dec 14, 00:31 · [Discussion](https://news.ycombinator.com/item?id=50883369)

**「Background」** Dropbear is a small SSH server and client implementation widely used in embedded systems and routers, where firmware updates are often infrequent. The vulnerability affects Dropbear SSH before version 2026.95, according to a CVE summary, and stems from ECDSA signing in libtomcrypt leaking information through timing. Community discussion notes that constant-time ECDSA and short Weierstrass curve ECDH implementations are difficult, and that the same concern applies to P-521.

**「Impact」** Operators running Dropbear with ECDSA host keys should treat the host key as potentially compromised and consider switching to another host key algorithm or restricting SSH exposure until a fix is confirmed. Commenters noted that OpenWrt&\#x27;s stable releases have ECDSA disabled by default, while a package update PR also enables P-384 by default, so exposure depends on the specific build and configuration.

**「Community Discussion」** Commenters debated scope: one argued the leak only enables server impersonation, not unauthorized access, while another pointed to Dropbear&\#x27;s prevalence in devices that will not receive firmware updates. A commenter reported that OpenWrt stable releases disable ECDSA by default, and another questioned whether any Dropbear systems should be listening on public networks at all.

<details><summary>References</summary>
<ul>
<li><a href="https://www.strix.ai/cve/CVE-2026-146431">CVE - 2026 - 146431 : Dropbear SSH Vulnerability (CVSS 8.7)</a></li>
<li><a href="https://news.ycombinator.com/item?id=50883369">CVE - 2026 - 146431 : Dropbear SSH Timing Leak Allows... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#ssh`, `#cryptography`, `#embedded-systems`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Native macOS Ported to OnePlus Pad 2 Pro Tablet](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 7.0/10

A GitHub project by yzddmr6 documents running native macOS on a OnePlus Pad 2 Pro Android tablet, with an English README covering the port. The project drew significant Hacker News attention, and the submitter \(subtlemuffins\) added that Linux can also run on the tablet via a separate erhai-distro repository. The README reportedly frames setup as an agent prompt rather than a shell command, and commenters raised questions about how an AI harness could autonomously test during OS bring-up. No independent verification of the port&\#x27;s completeness or stability is available in the supplied material.

hackernews · subtlemuffins · Dec 13, 21:00 · [Discussion](https://news.ycombinator.com/item?id=50881180)

**「Background」** The OnePlus Pad 2 Pro is an Android tablet built around Qualcomm&\#x27;s Snapdragon 8 Elite, an Arm-based system-on-chip rather than the Intel or Apple silicon hardware macOS is normally built for. The project&\#x27;s own repository describes it as an experimental preview that runs macOS natively on that tablet, with touch, stylus and keyboard support, and warns that installation erases all data on the device. A separate community note points to a Linux distribution also being brought up on the same tablet.

**「Community Discussion」** Commenters focused on the AI-assisted workflow: Wowfunhappy asked how an agent could autonomously test on target hardware during an OS bring-up, and mortenjorck noted the install instructions read as an agent prompt rather than a shell command. mortenjorck also questioned whether the OnePlus Pad 2 Pro is actually purchasable in the US, while zakisaad reflected that hands-on tinkering with such projects is how technical skills are built.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos">GitHub - yzddmr6/onepluspad-2pro-macos: 在一加平板 2 Pro（骁龙 8 ...</a></li>
<li><a href="https://tldr.tech/story/6d8019b8-719e-4c75-aaf7-69361227f831">yzddmr6/onepluspad-2pro-macos: macOS on a OnePlus tablet</a></li>

</ul>
</details>

**Tags**: `#macOS`, `#OS porting`, `#hardware hacking`, `#tablets`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Developer builds 144 km² hometown 3D world via Echo Dot](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) ⭐️ 7.0/10

A developer published a write-up describing how they turned their hometown into a 144 km² explorable 3D open world by conversing with an old Echo Dot. The project is a personal build rather than a shipped product, and the account does not establish independently measured quality or performance. Commenters report that neighbors have enjoyed the result, while others question the visual quality of AI-generated 3D content.

hackernews · kotrys\_bartas · Dec 13, 14:14 · [Discussion](https://news.ycombinator.com/item?id=50876644)

**「Context」** The project combines voice interaction with generative AI to produce 3D geometry at city scale, a workflow that typically requires either manual modeling or large image-to-3D pipelines. The write-up frames the Echo Dot as the conversational front end for that generation process.

**「Cost and quality tradeoffs」** A commenter working on a similar hometown project reports spending roughly $0.50 per building with Sonnet and up to about $10 per building with Opus, and says even ~$1,000/week of usage on a Claude Ultra plan would take a long time to cover a whole city. They note the original author is working on a $100/month plan, leaving open whether model choice or workflow explains the difference.

**「Community reaction」** Commenters split between praising the project because real neighbors enjoyed it and arguing that AI-generated games still lack good quality. One commenter suggested opening the world to contributions but flagged the resulting moderation and griefing burden, while another noted cheaper alternatives to the Echo Dot for voice input, including self-hosted speech-to-text and text-to-speech on an 8GB Orin Nano.

**Tags**: `#generative-ai`, `#3d-modeling`, `#voice-interfaces`, `#ai-tooling`, `#open-world-games`

---

<a id="item-tech-news-5"></a>
### [Essay Argues Rust Should Decentralize Its Governance](https://jyn.dev/rust-needs-to-decentralize/) ⭐️ 7.0/10

An essay titled &quot;Rust Needs to Decentralize&quot; argues that Rust should spread governance and ecosystem control beyond its current center, and it drew 151 comments on Hacker News. The piece compares Rust&\#x27;s RFC process with those of Swift, Go, and Python and concludes that Rust is much slower to decide on RFCs, attributing the fix to decentralization and encouraging forks. No source text was supplied, so the essay&\#x27;s specific proposals and evidence cannot be verified here; the discussion summary is the only available account of its argument.

hackernews · emschwartz · Dec 13, 15:46 · [Discussion](https://news.ycombinator.com/item?id=50877748)

**「Background」** The essay responds to a debate over how Rust&\#x27;s RFC process and governance compare with those of Swift, Go, and Python, with commenters noting that the author measures Rust&\#x27;s slower decision-making on RFCs against those languages. Commenters also invoke C as an example of a language that is effectively &quot;done&quot; and Python&\#x27;s slow, steady growth under Guido van Rossum as alternative models for Rust. No source content was supplied, so the essay&\#x27;s specific proposals cannot be verified beyond the analysis summary.

**「Community Discussion」** Commenters split on whether the diagnosis supports the prescription. Arch485 argued that stagnation is not a serious problem because Rust already works, citing C as a language that is effectively &quot;done,&quot; while dboon contended that Rust&\#x27;s monoculture is its greatest strength and that a second compiler or ecosystem would forfeit what makes Rust special. staplung questioned the causal leap, noting the author shows Rust is slower than Swift, Go, and Python at RFC decisions but does not establish that decentralization explains the others&\#x27; speed.

**Tags**: `#rust`, `#open-source-governance`, `#programming-languages`, `#community-debate`

---

<a id="item-tech-news-6"></a>
### [GPT-6.3 Astra Generates Video and 3D Animation via Code](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 7.0/10

Simon Willison reports that OpenAI&\#x27;s GPT-6.3 Astra, generally available for about 48 hours, produced a 30-second animated video by writing its own rendering code rather than using a dedicated video model. For the prompt &quot;Make the most AI-slop video you possibly can,&quot; Astra generated six triptych reference images with its image tool, then wrote 1,635 lines of C++, 660 of Python, and 158 of JavaScript, including a fluid simulation for tears, procedural coins and banknotes, and a leg-deformation routine to make a pelican appear to pedal. Audio used CMU&\#x27;s Flite speech synthesis and a Python-composed score via FluidSynth. These are one user&\#x27;s hands-on experiments, not benchmarks; Willison notes the image tool does not expose its underlying model version, which he expects is ChatGPT Images 2.6.

rss · Simon Willison · Dec 13, 22:16

**「Background」** OpenAI retired its dedicated video generation model, Sora, earlier this year, so Astra&\#x27;s animated output comes from code rather than a native video model. According to the source, Astra instead used its image generation tool to produce reference images and then wrote a custom C++ animation engine to render the video. The source notes the image tool does not expose its underlying model version, though Willison expects it is ChatGPT Images 2.6, released November 4.

**「Practical Implication」** Because Astra&\#x27;s video output is code plus static images rather than a video-generation model, the results are reproducible and inspectable: Willison published the build scripts and source in a GitHub repository. That matters for developers who want to modify or re-render output, but it also means quality depends on the model&\#x27;s coding ability and the image tool&\#x27;s output rather than a dedicated video pipeline.

**「Author&\#x27;s Notes」** Willison says Astra is the first model he has used that readily reaches for C++, and he describes its dry humor as enjoyable. He also flags a limitation: ChatGPT&\#x27;s memory feature silently injected his personal context, including his pelican-on-a-bicycle benchmark, into the session, which he says he continues to dislike.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/13/astra-is-a-beast/">GPT - 6 . 3 Astra is a beast at video creation and 3 D modeling</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#3d-modeling`, `#video-generation`, `#openai`, `#model-evaluation`

---

<a id="item-tech-news-7"></a>
### [Azure 多区域存储故障持续逾 8 小时，微软暂停常规部署](https://m.sohu.com/a/1114383788_313745) ⭐️ 7.0/10

微软表示，Azure 部分存储基础设施在多个地区出现故障，导致部分存储资源无法访问，并影响依赖该基础设施的其他云服务。微软称目前没有证据表明此次事件与网络安全攻击有关，故障可能与近期软件或配置变更有关，具体原因仍在调查中。微软已暂停常规部署活动并启动服务器恢复程序，全面恢复时间尚未确定。该故障已持续逾 8 小时。

telegram · zaihuapd · Dec 14, 00:59

**「Background」** Microsoft&\#x27;s own Azure status history places the incident between roughly 17:20 UTC on 13 December and 04:30 UTC on 14 December 2026, when a subset of Azure Storage infrastructure across multiple regions failed, causing failed storage operations, increased latency, and intermittent availability for affected customers, along with disruption to dependent Azure services. The company identified the issue at about 17:30 UTC on 13 December, according to contemporaneous reports. The source account adds that Microsoft said it had no evidence of a cyberattack and was investigating whether a recent software or configuration change was responsible, while pausing routine deployments and starting server recovery procedures.

<details><summary>References</summary>
<ul>
<li><a href="https://azure.status.microsoft/en-us/status/history/">Azure status history | Microsoft Azure</a></li>
<li><a href="https://cybersecuritynews.com/microsoft-azure-services-outage/">Microsoft Azure Services Outage Disrupts Virtual Machines and ...</a></li>
<li><a href="https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267">Microsoft has broken its own cloud again – this time Azure ...</a></li>

</ul>
</details>

**Tags**: `#cloud-infrastructure`, `#azure`, `#outage`, `#reliability`, `#industry-news`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Report: Sanctioned Russian Firm A7 Allegedly Swapped Moscow Cash for Tether in $10 Billion Scheme](https://www.theblock.co/news/regulation/2026-12-13-sanctioned-russian-firm-a7-swapped-moscow-cash-for-tethers-usdt-in-10-billion-scheme-ft-455059) ⭐️ 7.0/10

Sanctioned Russian firm A7 allegedly exchanged Moscow cash for Tether&\#x27;s USDT in a $10 billion scheme, according to the Financial Times. The report says A7 ran a business where customers brought stacks of cash to a Moscow skyscraper and received USDT in return.

rss · The Block \(加密市场\) · Dec 13, 17:01

**「Background」** The Financial Times reported that A7, a Russian payments firm, took in $10.4 billion of Tether&\#x27;s USDT over six months of 2025, based on leaked documents and blockchain transfers, with Russian companies cut off from Western banks using the tokens to pay for imports despite sanctions.

**「Who is affected」** The reported scheme matters most for crypto exchanges and stablecoin issuers that must screen flows tied to sanctioned Russian entities, since the FT investigation says A7 moved the funds through its own Tether wallets over six months in 2025.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/524aa3d7-77c6-4ad4-b5ca-db953a6f5328?syn-25a6b1a6=1">Kremlin-backed fintech laundered $ 10 bn using Tether</a></li>
<li><a href="https://beincrypto.com/moscow-cash-10-billion-tether-sanctioned-russian-firm/">Moscow Cash Became $ 10 Billion in Tether for a Sanctioned ...</a></li>
<li><a href="https://2bitcoins.ru/rassledovanie-financial-times-rossijskij-finteh-a7-provyol-cherez-stejblkoiny-usdt-bolee-10-mlrd/">Расследование Financial Times : российский финтех А 7 провёл...</a></li>
<li><a href="https://www.ft.com/content/524aa3d7-77c6-4ad4-b5ca-db953a6f5328?syn-25a6b1a6=1">Kremlin-backed fintech laundered $10bn using Tether</a></li>
<li><a href="https://en.ilsole24ore.com/art/fintech-linked-to-the-kremlin-uses-tether-to-launder-10-billion-AJjL0pkC">Russian fintech firm A7 is using Tether to launder over $10 ...</a></li>

</ul>
</details>

**Tags**: `#sanctions evasion`, `#crypto regulation`, `#Tether`, `#Russia`, `#financial crime`

---

<a id="item-finance-news-2"></a>
### [Bamboo Crypto App Halts Withdrawals After Entering Voluntary Administration](https://www.theblock.co/news/business/2026-12-14-bamboo-halts-withdrawals-455095) ⭐️ 5.0/10

Crypto app Bamboo entered voluntary administration and halted withdrawals, citing liquidity pressure from a service provider&\#x27;s insolvency and a market downturn, with $18.4 million in user funds at stake.

rss · The Block \(加密市场\) · Dec 14, 08:18

**「Background」** Bamboo, a Perth-based micro-investing app, entered voluntary administration on December 11, 2026, freezing withdrawals for 10,579 customers holding about A$28.3 million \(US$18.5 million\), with FTI Consulting appointed administrator of operator Bamboo 61 Pty Ltd.

**「Who is affected」** More than 10,500 customers of the Australian app Bamboo cannot access their investments, which total about $18.4 million \(A$28.3 million\) and average roughly $1,744 \(A$2,677\) per account, according to tradersunion.com.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/australian-crypto-app-bamboo-enters-080856897.html?fr=sycsrp_catchall">Australian crypto app Bamboo enters administration, freezing ...</a></li>
<li><a href="https://dealroom.co/news/181126-crypto-app-bamboo-collapses-freezing-funds-for-10-579-customers/">Crypto app Bamboo collapses, freezing funds for 10,579 ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4690496-bamboo-withdrawals-customer-investments/">Bamboo halts withdrawals with A$28.3 million in customer ...</a></li>
<li><a href="https://atlabyte.com/en/news/australian-crypto-platform-bamboo-freezes-18-4m-in-client-funds">Australian crypto platform Bamboo freezes $18.4M in client funds</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#insolvency`, `#withdrawals`, `#digital assets`, `#financial distress`

---

<a id="item-finance-news-3"></a>
### [Kbank and SBI Holdings to Explore Stablecoin Remittance](https://www.theblock.co/news/business/2026-12-14-kbank-partners-sbi-stablecoin-remittance-455087) ⭐️ 5.0/10

South Korea&\#x27;s Kbank is reportedly partnering with Japan&\#x27;s SBI Holdings to explore yen- and won-denominated stablecoins for cross-border payments, with Kbank aiming to cut overseas remittance times from several days to seconds or minutes while lowering fees.

rss · The Block \(加密市场\) · Dec 14, 07:26

**「Background」** Kbank is an internet-only South Korean lender that has previously tested stablecoin-based remittances, including a proof-of-concept with Ripple covering the UAE and Thailand.

<details><summary>References</summary>
<ul>
<li><a href="https://www.koreatimes.co.kr/">Get the latest on what&#x27;s happening in Korea from the nation&#x27;s top...</a></li>
<li><a href="https://moneycheck.com/kbank-and-ripple-begin-blockchain-remittance-testing-with-stablecoins/">Kbank and Ripple Begin Blockchain Remittance Testing With...</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#remittances`, `#banking`, `#South Korea`, `#fintech partnership`

---

<a id="item-finance-news-4"></a>
### [US Bitcoin ETFs Post $571M Weekly Inflow, Ending Six-Week Outflow Streak](https://cointelegraph.com/markets/bitcoin-etfs-first-weekly-inflows-seven-weeks?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

US spot Bitcoin ETFs recorded $571 million in weekly inflows, ending a six-week streak of outflows, according to Cointelegraph. The report also says investors resumed withdrawals after the Federal Reserve raised interest rates, though the supplied text does not detail that rate decision.

rss · Cointelegraph \(加密市场\) · Dec 14, 07:36

**「Background」** The inflow ended a six-week redemption streak that had drained $7.78 billion from these funds, according to FinanceFeeds. The funds then lost $238 million over the final two sessions after the Federal Reserve raised interest rates, Financial Watch reported.

<details><summary>References</summary>
<ul>
<li><a href="https://financefeeds.com/bitcoin-etfs-draw-571-million-ending-six-week-outflow-streak/">Bitcoin ETFs Draw $571 Million, Ending Six-Week Outflow ...</a></li>
<li><a href="https://financialwatchngr.com/2026/12/13/us-spot-bitcoin-etfs-end-6-week-outflow-run-571-million-inflow-december-11-2026/">US Spot Bitcoin ETFs End 6-Week Outflow Run With $571 Million</a></li>

</ul>
</details>

**Tags**: `#bitcoin ETFs`, `#fund flows`, `#crypto markets`, `#Federal Reserve`, `#exchange-traded funds`

---

<a id="item-finance-news-5"></a>
### [Bitcoin holders moved $30B out of quantum-vulnerable addresses in a week](https://cointelegraph.com/news/bitcoin-holders-moved-30b-out-of-quantum-vulnerable-addresses-in-a-week?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Bitcoin holders reportedly moved $30 billion out of quantum-vulnerable addresses in a week, with nearly $1 billion coming from addresses dormant for more than a decade, according to Chainalysis. The report gives no baseline or methodology for the $30 billion figure, so it is unclear how much reflects deliberate migration versus routine transfers.

rss · Cointelegraph \(加密市场\) · Dec 14, 02:25

**「Background」** Chainalysis said the roughly $30 billion moved across more than 610,000 transactions cut the share of bitcoin held in quantum-vulnerable addresses from 35.9% to 33%, a shift it linked to the NSA&\#x27;s December 2 call to adopt post-quantum cryptography. Such addresses have an exposed public key, which a sufficiently powerful quantum computer could theoretically exploit to steal the funds.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chainalysis.com/blog/quantum-vulnerable-bitcoin-addresses-december-2026/">$30B in Quantum-Vulnerable Bitcoin Moved in Week - Chainalysis</a></li>
<li><a href="https://news.bitcoin.com/featured/chainalysis-30b-bitcoin-quantum-vulnerable-addresses-galaxy-604k-btc/">$30B in Bitcoin Fled Quantum-Exposed Addresses in a Week ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/chainalysis-30b-quantum-vulnerable-bitcoin-moved">$30B in Quantum-Vulnerable Bitcoin Moved to Safer Addresses ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#crypto markets`, `#quantum computing`, `#blockchain data`, `#Chainalysis`

---

<a id="item-finance-news-6"></a>
### [Report Links Online Sports Betting to US Bankruptcy and Suicide Increases](https://cointelegraph.com/news/sports-betting-reportedly-linked-to-increases-in-us-bankruptcy-suicide?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

A report cited by Cointelegraph says online sports betting is linked to increases in US bankruptcy and suicide, arguing that &quot;for the average citizen, online sports betting is inescapable.&quot; The supplied excerpt gives no study name, figures, baselines, or methodology behind the claimed link.

rss · Cointelegraph \(加密市场\) · Dec 13, 12:15

**「Background」** The item cites a J.P. Morgan report that summarizes social-science studies finding higher household bankruptcy, credit delinquency and crime in US states after online sports betting was legalized, while cautioning the studies cannot establish direct causation \(tool-1-1\). Coverage of that report also cites a 13% rise in the suicide rate among men aged 15 to 34 and an 8% rise in depression diagnoses among men since legalization \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://rg.org/news/gambling-industry/jpmorgan-report-legal-sports-betting-bankruptcy-credit-delinquency-crime">J.P. Morgan Report on Sports Betting&#x27;s Social Costs</a></li>
<li><a href="https://futurism.com/future-society/sports-betting-gambling-jp-morgan-mental-health">Sports Betting Linked to Staggering Increase in Bankruptcy ...</a></li>

</ul>
</details>

**Tags**: `#sports betting`, `#consumer finance`, `#bankruptcy`, `#public health`, `#US economy`

---

<a id="item-finance-news-7"></a>
### [Etherscan Investigating Exploitation of Two Microsoft Flaws on Its Servers](https://www.theblock.co/news/defi/2026-12-14-etherscan-microsoft-exploitation-vulnerabilities-455127) ⭐️ 4.0/10

Etherscan said attackers exploited two Microsoft vulnerabilities on some of its servers and that it is still investigating the incident&\#x27;s scope and potential impact. No affected systems, data, or financial figures were disclosed.

rss · The Block \(加密市场\) · Dec 14, 10:24

**「Background」** Microsoft disclosed the two flaws, named NemesIIS and IIS2Bleed, in its December 8, 2026 Patch Tuesday release; they affect Internet Information Services and ASP.NET, the web server software Etherscan&\#x27;s services run on.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/etherscan-security-incident-microsoft-iis-vulnerabilities/">Etherscan discloses security incident linked to Microsoft IIS ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/">Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Etherscan`, `#Microsoft`, `#crypto infrastructure`, `#incident disclosure`

---

<a id="item-finance-news-8"></a>
### [Strategy&\#x27;s STRC Buybacks Top $2 Billion This Quarter](https://www.theblock.co/news/business/2026-12-13-saylor-hints-at-another-bitcoin-buy-as-strategys-strc-buybacks-top-2-billion-this-quarter-455068) ⭐️ 4.0/10

Strategy repurchased more than $2 billion of its STRC preferred stock this quarter, with nearly 92% of the money it raised selling common stock in the week ending Dec. 6 going toward those buybacks, according to The Block. Executive Chairman Michael Saylor also hinted at another bitcoin purchase, though the report gives no amount or timing.

rss · The Block \(加密市场\) · Dec 13, 19:49

**「Background」** Strategy has recently shifted most of its stock-sale proceeds toward repurchasing its STRC preferred shares rather than buying bitcoin; in the week ending Dec. 6, it directed about $293 million of $320 million in proceeds to STRC buybacks and only $24 million to bitcoin, according to 247wallst and Coinpaper.

<details><summary>References</summary>
<ul>
<li><a href="https://247wallst.com/investing/2026/12/08/michael-saylors-strategy-is-now-mostly-buying-back-preferred-stock-as-bitcoin-tumbles/">Michael Saylor&#x27;s Strategy Is Now Mostly Buying Back Preferred ...</a></li>
<li><a href="https://coinpaper.com/40035/strategy-spends-12-times-more-on-preferred-stock-buybacks-than-bitcoin-purchases">Strategy Spends $293M on Stock Buybacks and Just $24M on Bitcoin</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#corporate treasury`, `#capital allocation`, `#buybacks`, `#Strategy`

---

<a id="item-finance-news-9"></a>
### [Bitcoin Heads Into Pre-Christmas Week Down Over 20% in December](https://cointelegraph.com/markets/worst-december-13-years-three-things-know-bitcoin-this-week?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitcoin entered the final full trading week before Christmas down more than 20% for December, according to a Cointelegraph preview, which also said three major central banks are expected to raise interest rates that week.

rss · Cointelegraph \(加密市场\) · Dec 14, 08:13

**「Background」** Bitcoin had already fallen from about $126,000 in October 2025 to the low $40,000s in early December 2026, a slide that reports linked to Federal Reserve rate hikes, record outflows from exchange-traded funds \(baskets that track bitcoin\) and fears over quantum computing, according to TXID and Finnovate.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.txid.uk/en/articles/bitcoin-december-2026-selloff/">Why Bitcoin Fell to the $40,000s | TXID</a></li>
<li><a href="https://www.finnovate.in/learn/blog/why-is-bitcoin-falling">Why Is Bitcoin Falling? What Pushed It Below $50,000 in ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#cryptocurrency`, `#central banks`, `#monetary policy`, `#market moves`

---

<a id="item-finance-news-10"></a>
### [Bitcoin Ends Nine-Week Losing Streak With About 3% Weekly Gain](https://cointelegraph.com/markets/bitcoin-snaps-9-week-losing-streak-with-nearly-3-gain?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitcoin rose about 3% over the week, ending a nine-week run of weekly losses, according to Cointelegraph. The article notes that the only previous nine-week losing streak, in 2022, was followed by a further 40% drop in under two weeks.

rss · Cointelegraph \(加密市场\) · Dec 14, 00:02

**「Background」** A weekly losing streak means Bitcoin&\#x27;s price was lower at the end of each week than at the start, for nine weeks in a row. The 2022 comparison is the article&\#x27;s own historical observation, not a forecast.

**Tags**: `#bitcoin`, `#crypto markets`, `#price action`, `#market sentiment`

---

<a id="item-finance-news-11"></a>
### [Dormant Bitcoin Wallet Moves $186 Million After Six Years](https://www.theblock.co/news/markets/2026-12-13-bitcoin-og-moves-186-million-btc-455073) ⭐️ 3.0/10

A bitcoin wallet that had been inactive for six years moved 3,901 BTC, worth about $186 million, according to onchain data. The same wallet received the coins in 2020, when the stack was valued at about $35.77 million.

rss · The Block \(加密市场\) · Dec 14, 04:34

**「Background」** Onchain data records every bitcoin transfer publicly, so movements from long-idle wallets are visible to anyone tracking the blockchain, though the owner&\#x27;s identity is not disclosed.

**Tags**: `#bitcoin`, `#crypto markets`, `#onchain data`, `#whale activity`

---

<a id="item-finance-news-12"></a>
### [Crypto Digest: Vitalik on Ethereum and AI, Bitcoin Developers Push Fork](https://cointelegraph.com/magazine/vitalik-not-selling-og-bitcoin-devs-back-urgent-fork-and-p-521-hodlers-digest?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

A Cointelegraph digest says Ethereum co-founder Vitalik Buterin is willing to risk his net worth on Ethereum defeating the AI threat, and that two prominent Bitcoin contributors are urging speed and a fork involving P-521. The item gives no figures, dates, or technical details, so the claims remain unverified.

rss · Cointelegraph \(加密市场\) · Dec 13, 23:16

**「Background」** In a December 13, 2026 post on X, Ethereum co-founder Vitalik Buterin said that if an AI-driven cyberattack broke Ethereum, his personal net worth would fall by roughly 90% and he would not sell, according to reports citing the post. Separately, Bitcoin developers are advocating an urgent fork to add post-quantum signatures and the P-521 elliptic curve as a defense against potential quantum-computing threats, per reports citing Cointelegraph.

<details><summary>References</summary>
<ul>
<li><a href="https://news.bitcoin.com/crypto-news/vitalik-buterin-refuses-to-sell-eth-despite-ai-cybersecurity-threats/">Vitalik Buterin Refuses to Sell ETH Despite AI Cybersecurity ...</a></li>
<li><a href="https://www.bitrue.com/blog/vitalik-buterin-wont-sell-ethereum">Vitalik Buterin Won’t Sell Ethereum Even in an &quot;AI ...</a></li>
<li><a href="https://cryptobriefing.com/bitcoin-developers-urge-urgent-fork-for-post-quantum-signatures-p-521-curve/">Bitcoin developers urge urgent fork for post-quantum ...</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#bitcoin`, `#ethereum`, `#developer-governance`, `#digest`

---

<a id="item-finance-news-13"></a>
### [Hash-Based Signatures Explained as Quantum-Resistant Crypto Tool](https://decrypt.co/resources/what-are-hash-based-signatures-cryptos-back-to-basics-quantum-fix) ⭐️ 2.0/10

An educational explainer describes hash-based signatures as a quantum-resistant cryptographic method that relies only on hash functions, and notes that Zcash, Ethereum and Bitcoin developers are interested in using them. The article reports no financial figures, market data or policy changes.

rss · Decrypt \(加密市场\) · Dec 13, 15:01

**「Background」** Hash-based signatures are one family of post-quantum cryptography — algorithms designed to resist attacks by future quantum computers, though that security is currently thought rather than proven. Zcash developers have lined up quantum-resistant signature work, including a system they say can approve a hardware-wallet transaction in about 24 seconds versus nearly 11 minutes for an existing alternative.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post- quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/03/zcash-developers-line-up-quantum-resistant-upgrades-as-nsa-urges-faster-shift">ZEC news: Zcash developers line up quantum-resistant &#x27;Bonsai ...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#quantum computing`, `#cryptography`, `#blockchain technology`

---

<a id="item-finance-news-14"></a>
### [Cointelegraph Crypto Daily Roundup Contains No News](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

A Cointelegraph article published December 14, 2026, billed as a daily crypto roundup, contains only a teaser saying it covers Bitcoin price trends, blockchain, DeFi, Web3 and crypto regulation, with no actual events, figures or analysis.

rss · Cointelegraph \(加密市场\) · Dec 14, 05:54

**「Background」** Daily roundup posts typically summarize the day&\#x27;s market and industry developments, but this item supplies only a description of the topics it would cover.

**Tags**: `#crypto`, `#bitcoin`, `#defi`, `#crypto regulation`, `#daily roundup`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving DeepSeek-V4.1-Flash on a 64-NPU Atlas 950 SuperPoD](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 7.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** The Ascend team set out to measure how well vLLM Ascend could serve DeepSeek-V4.1-Flash, a large mixture-of-experts model, on a 64-NPU Atlas 950 SuperPoD, and to understand which framework and kernel choices drive decode performance at that scale. The central challenge is that wide expert parallelism \(EP\) spreads the model&\#x27;s 384 routed experts across many devices, trading cheaper per-rank expert compute against heavier dispatch and combine communication.

**「Solution」** Using DEP64 \(DP64, EP64, TP1\) across eight nodes with one redundant expert per NPU, the team measured a 128K/1K workload with Mock KV and synthetic DSpark acceptance length 3.25. At 32 requests per NPU, throughput rose from 3,409.63 output tok/s/NPU at DEP8 to 6,604.65 at DEP64 \(+93.7%\), while mean decode step fell from 30.13 ms to 15.80 ms; target MegaMoE time dropped from 18.16 ms to 5.06 ms per step, accounting for about 95% of the step-time reduction among HBM configurations. The author notes diminishing returns: EP32 to EP64 gained only 10.29% throughput versus 26.4% from EP16 to EP32, since the non-MoE portion stayed near 8 ms. Framework work included batching attention metadata across compatible KV cache groups \(cutting median step latency 20% at 8 requests per DP rank and saving over 400 µs per step\), pinning each rank&\#x27;s threads to a NUMA-local CPU pool, and fine-grained tensor parallelism for the attention output projection and LM head. On the kernel side, MegaMoE used a direct MXFP4 handoff from MegaMHC, fused SwiGLU/requantization between the two FP4 matrix multiplications, URMA combine writes, and a Data-as-Flag sentinel scheme; the W4A4 path beat a W4A8 baseline by 1.065× at batch 128 and 1.276× at batch 1,024. The author distinguishes these measurements from Huawei&\#x27;s published cabinet-level specs and flags the synthetic benchmark settings.

**「Takeaway」** The author&\#x27;s results suggest that on Atlas 950 SuperPoD, wider expert parallelism plus targeted framework and kernel work can substantially shorten MoE decode steps, but gains flatten as the non-MoE portion of the step becomes dominant.

**Tags**: `#MoE inference`, `#expert parallelism`, `#vLLM Ascend`, `#kernel optimization`, `#hardware benchmarking`

---