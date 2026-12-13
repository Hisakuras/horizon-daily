---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 51 items, 11 important content pieces were selected

---

**Technology News**
1. [OpenAI Preprint Claims Lean Proofs of abc and Extended Riemann Hypothesis](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass](#item-tech-news-2) ⭐️ 8.0/10
3. [GPU Image Matching Finds Reused Figures in Alzheimer&\#x27;s Papers](#item-tech-news-3) ⭐️ 7.0/10
4. [Home Assistant 2026.12.2 Ships Critical Security Fix](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Hacker Reportedly Takes $5.2 Million From Solana Protocol Hylo in 12 Seconds](#item-finance-news-1) ⭐️ 5.0/10
2. [Bitcoin Cryptographer Urges Priority Shift to New Signature Cryptography](#item-finance-news-2) ⭐️ 4.0/10
3. [Bitcoin ETFs End Six-Week Outflow Streak With $571 Million Weekly Inflow](#item-finance-news-3) ⭐️ 4.0/10
4. [AI Is Being Used to Find Bugs in Crypto Code and Cryptography](#item-finance-news-4) ⭐️ 3.0/10
5. [Crypto Daily Roundup Contains No Actual News](#item-finance-news-5) ⭐️ 1.0/10
6. [Coinbase CEO Predicts Crypto Will Be AI&\#x27;s Preferred Currency](#item-finance-news-6) ⭐️ 1.0/10

**Technology Blog**
1. [Software Bugs as Socially Constructed Relationships](#item-tech-blog-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Preprint Claims Lean Proofs of abc and Extended Riemann Hypothesis](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI added 12 model-generated mathematics preprints to its public math repository on December 12, claiming proofs of the abc conjecture, Schanuel&\#x27;s conjecture, and an Extended Riemann Hypothesis that covers the classical Riemann Hypothesis. OpenAI says it produced Lean formalizations of all three, and the source states that researchers at MIT and the University of Waterloo have published independent checks in which the core formal proofs passed, while some extended results and the full codebase remain to be verified. A commenter reports the full Lean proof totals roughly 100,000 lines, about 27,000 for abc and 70,000 for transcendence, excluding mathlib. These are claims tied to a repository and third-party checks described in the source, not results independently confirmed in the supplied material.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The claim follows Levent Alpöge&\#x27;s November 20, 2026 announcement, made with Claude, of a Lean-formalized proof of the classical Riemann Hypothesis and the Generalized Riemann Hypothesis for Dirichlet L-functions, with the Extended Riemann Hypothesis presented as a possible future extension. OpenAI&\#x27;s December 12 release instead claims the Extended Riemann Hypothesis for Dedekind zeta functions over arbitrary number fields, which would subsume the earlier result. Community commenters describe the new Lean development as roughly 100kloc excluding mathlib, with about 27kloc for abc and 70kloc for transcendence.

**「Verification status」** The source says MIT and University of Waterloo mathematicians have published independent checks that the core Lean formalizations of the three conjectures pass, but that some extended conclusions and the full codebase still await further verification. Readers should therefore treat the abc, Schanuel, and extended Riemann Hypothesis claims as partially checked rather than fully confirmed until the remaining code is reviewed.

**「Community discussion」** Commenters noted that the batch appears to include an Extended Riemann Hypothesis proof presumably independent of an earlier GRH proof by Levent Alpöge, yielding two distinct RH proofs within about three weeks, and one commenter questioned why Alpöge pre-announced results without releasing them. Another commenter quoted a repository note dated December 7, 2026, saying Alpöge and a colleague used Claude to obtain results on related problem families by sharing Lean formal statements, and that OpenAI wanted to present its own approach.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://github.com/CocoSgt/riemann-hypothesis-lean">GitHub - CocoSgt/riemann-hypothesis-lean: Mirror of Levent ...</a></li>
<li><a href="https://stateofproof.org/paper-watch/paper-2026-11-20-a-claimed-proof-of-the-riemann-hypothesis">A Claimed Proof of the Riemann Hypothesis — Paper Watch ...</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#Lean`, `#number-theory`, `#AI-for-mathematics`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on December 12 that flaws in MediaTek&\#x27;s mt\_wifi access-point driver let an attacker join WPA2 or WPA3 networks without a password, recover WPA3 session keys, or trigger a router reboot before authentication. He said he tested the issues on a GL.iNet GL-MT6000 router and that every firmware he examined was still unpatched. The disclosure was posted to the oss-security mailing list and covers widely used router and access-point chipsets; no CVE identifiers or vendor fix timeline were given in the supplied material.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** MediaTek&\#x27;s mt\_wifi AP driver differs from the open-source mt76 driver in that it performs authentication, the 4-way handshake, SAE and WPS inside the kernel rather than delegating them to hostapd, so the affected code sits in the vendor driver itself. The researcher reports testing the issues over the air against his own GL.iNet GL-MT6000 running firmware 4.11.4 with mt\_wifi 7.6.7.1, from a device that did not know the Wi-Fi password.

**「Impact」** The affected test device, GL.iNet&\#x27;s GL-MT6000 \(Flint 2\), is built on MediaTek&\#x27;s Filogic 830 \(MT7986\) SoC and is supported by OpenWrt, so owners of this and other MediaTek-based APs should check for vendor or OpenWrt firmware updates rather than assume existing builds are patched. The researcher reported that every firmware he examined was unfixed, meaning mitigation currently depends on the vendor shipping a corrected driver.

**「Community discussion」** Commenters noted that a similar flaw was found in Broadcom&\#x27;s home-router Wi-Fi stack, which one said allowed unauthenticated remote code execution and received no CVE because Broadcom considered one unnecessary. Others stressed MediaTek&\#x27;s reach as a near-standard AP/router SoC supplier, including for OpenWrt, and one GL-MT6000 owner reported finding SSH exposed on all interfaces with default-ACCEPT firewall rules and password authentication enabled.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://openwrt.org/toh/gl.inet/gl-mt6000">[OpenWrt Wiki] GL.iNet GL-MT6000</a></li>
<li><a href="https://forum.openwrt.org/t/gl-inet-flint-2-gl-mt6000-discussions/173524">GL.iNET Flint 2 (GL-MT6000) discussions - OpenWrt Forum</a></li>

</ul>
</details>

**Tags**: `#wireless-security`, `#vulnerability-disclosure`, `#mediatek`, `#wpa3`, `#routers`

---

<a id="item-tech-news-3"></a>
### [GPU Image Matching Finds Reused Figures in Alzheimer&\#x27;s Papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

A writer applied GPU-based image-region matching to Alzheimer&\#x27;s research papers, comparing every image region against every other region from the same researcher to find identical pixels across different papers while allowing for cropping, rescaling, rotation, mirroring, recoloring, and contrast inversion. The reported cost was under $100 and a few days on a single GPU. The work is a computational detection exercise, not an independent audit or a finding of misconduct in specific papers, and the account notes that retracted papers lose their figure files and many NIH author manuscripts never had them. The item is a blog post and discussion thread; no journal or funder has announced adoption of the method.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** The post describes a GPU-based pipeline that compares every image region from a researcher&\#x27;s papers against every other region, tolerating cropping, rescaling, rotation, mirroring, recoloring, and contrast inversion. The author reports the run cost under $100 and took a few days on a single GPU. A key caveat from the write-up: the detector flagged a repeated panel in 59% of random papers and 60% of image-retracted ones, because legitimate repeats such as zooms, shared controls, and channel splits are common.

**「Impact」** The low cost and short runtime make routine screening of submitted figures technically plausible for journals, but the author&\#x27;s note that retracted papers lose their figure files and many NIH author manuscripts never had them means any screening pipeline would face gaps in the available image corpus. Researchers whose papers are compared would also need to account for legitimate reuse, such as shared control images, when interpreting matches.

**「Community Discussion」** Commenters questioned why journals do not run such checks on every submission given the under-$100, few-day cost, and one suggested extending the comparison to all images rather than filtering by authorship. A self-identified Alzheimer&\#x27;s researcher \(h-index 35\) argued that the common claim that a few falsified papers sent the field down a dead-end amyloid path is incorrect, calling amyloid&\#x27;s role one of the most replicated findings in medicine. Another commenter praised the work&\#x27;s value but criticized the post&\#x27;s AI-assisted writing style as a slog to read.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#computer-vision`, `#image-analysis`, `#scientific-publishing`, `#GPU-computing`

---

<a id="item-tech-news-4"></a>
### [Home Assistant 2026.12.2 Ships Critical Security Fix](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant released version 2026.12.2 as a critical security update, announced in a blog post dated December 11. The advisory itself is brief, and the supplied material does not specify the vulnerability&\#x27;s technical details, affected versions, or exploitation status. Community comments point to a related orjson bug discussion and to a Trail of Bits post about an unpatched critical vulnerability, but these are linked by commenters rather than confirmed in the source. Readers should treat the patch as urgent and check the official advisory for scope and mitigation guidance.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant&\#x27;s 2026.12.2 release addresses critical vulnerabilities in the orjson library, which the project bundles for JSON parsing. The project&\#x27;s community announcement states there is no evidence the vulnerabilities were exploited in any Home Assistant instance, and that it acted immediately given the severity. The advisory also ties the fix to restoring Nabu Casa remote access, which had been affected by the underlying issue.

**「Impact」** Users running unpatched Home Assistant instances face a remote authentication bypass in the orjson module, and Nabu Casa remote access has been disabled for all unpatched systems until they update to 2026.12.2 or later. Those who rely on Nabu Casa remote access must upgrade to restore it, while users who reach their instance only through a private tunnel such as WireGuard were largely shielded from the remote path.

**「Community Discussion」** Commenters linked a separate Hacker News thread on the underlying orjson bug and a Trail of Bits post about an unpatched critical vulnerability, though the source does not confirm these are the same issue. One user reported losing all device names after upgrading from 2026.9 in a Docker setup with an external config directory, suggesting the naming migration may not cover every configuration, while another described Home Assistant upgrades as consistently smooth with automatic backups.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Hacker Reportedly Takes $5.2 Million From Solana Protocol Hylo in 12 Seconds](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033) ⭐️ 5.0/10

A hacker reportedly extracted $5.2 million from the Solana protocol Hylo in 12 seconds, then posted an onchain message taunting the project. The supplied account gives no detail on the vulnerability, affected users, or the protocol&\#x27;s response.

rss · The Block \(加密市场\) · Dec 12, 16:12

**「Background」** The same Hylo incident was earlier reported as an exploit that drained about 9.86 million hyUSD from its Earn Pool on December 11, 2026, using 11 flash loans \(instant, uncollateralized loans repaid within one transaction\) to exploit a roughly 13% gap between two hyloSOL exchange rates; Hylo paused operations and offered a 10% bounty for returning 90% of the funds within 48 hours.

**「Who is affected」** Hylo&\#x27;s Earn Pool depositors are the directly affected group: the protocol says the exploit burned 9.86 million hyUSD from that pool, while the attacker netted about $5.19 million, and Hylo has paused operations and offered a 10% bounty for the funds&\#x27; return.

<details><summary>References</summary>
<ul>
<li><a href="https://blockonomi.com/hylo-exploit-triggers-10-bounty-after-9-86m-hyusd-pool-loss/">Hylo Exploit Triggers 10% Bounty After 9.86M hyUSD Pool Loss</a></li>
<li><a href="https://defiprime.com/hylo-earn-pool-exploit-pause">Hylo Earn Pool exploit burns 9.86 million hyUSD</a></li>
<li><a href="https://crypto.news/hylo-earn-pool-9-86-million-hyusd-exploit/">Hylo offers 10% bounty after exploit burns 9.86M hyUSD</a></li>
<li><a href="https://coindesk.cc/story/2026/12/hylo-exploit-burns-hyusd-earn-pool">Hylo Exploit Burns 9 . 86 Million hyUSD From Earn Pool</a></li>
<li><a href="https://defiprime.com/hylo-earn-pool-exploit-pause">Hylo Earn Pool exploit burns 9 . 86 million hyUSD</a></li>

</ul>
</details>

**Tags**: `#crypto exploit`, `#Solana`, `#DeFi security`, `#cybercrime`

---

<a id="item-finance-news-2"></a>
### [Bitcoin Cryptographer Urges Priority Shift to New Signature Cryptography](https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046) ⭐️ 4.0/10

Bitcoin cryptographer Tim Ruffing said migrating Bitcoin to new signature cryptography should be its top priority, citing a potential one-time cost from an attack reportedly found by OpenAI and Anthropic, after which breaking each key could be cheap.

rss · The Block \(加密市场\) · Dec 12, 21:12

**「Background」** Ruffing&\#x27;s comments follow a December 7, 2026 proposal on the Delving Bitcoin forum, co-authored by Ruffing and other developers, to add a new output type built on a post-quantum signature scheme. Separately, Anthropic and OpenAI models recently found a weakness in elliptic curve cryptography, the standard Bitcoin uses, according to the New York Times.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/tim-ruffing-bitcoin-secp256k1-migration-priority/">Bitcoin developer Tim Ruffing says moving off secp256k1 ...</a></li>
<li><a href="https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185">Anthropic , OpenAI discover &#x27;serious&#x27; weakness in... | The Block</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#cryptography`, `#digital assets`, `#security risk`

---

<a id="item-finance-news-3"></a>
### [Bitcoin ETFs End Six-Week Outflow Streak With $571 Million Weekly Inflow](https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042) ⭐️ 4.0/10

Bitcoin ETFs took in $571 million in net weekly inflows, ending a six-week streak of outflows, even as the funds posted losses on Friday. Bitcoin and Hyperliquid were the only two of 15 fund categories to record weekly inflows, and U.S. spot crypto ETFs combined took in about $493.3 million.

rss · The Block \(加密市场\) · Dec 12, 19:01

**「Background」** An ETF, or exchange-traded fund, is a basket of assets that trades on a stock exchange; these crypto ETFs hold Bitcoin or related assets, so their inflows show whether investors are adding or withdrawing money overall.

**Tags**: `#bitcoin`, `#etf-flows`, `#crypto-markets`, `#fund-flows`

---

<a id="item-finance-news-4"></a>
### [AI Is Being Used to Find Bugs in Crypto Code and Cryptography](https://decrypt.co/resources/how-ai-is-hunting-bugs-in-crypto-code-and-cryptography) ⭐️ 3.0/10

AI models are being used to find bugs in cryptocurrency code and cryptography, according to a Decrypt explainer, which notes the same tools could help attackers spot weaknesses first. The piece gives no specific figures, named companies, or incidents.

rss · Decrypt \(加密市场\) · Dec 12, 15:01

**「Background」** Crypto software and cryptography are common targets for attackers because flaws can expose funds or private keys, so security auditing is a routine part of the industry.

**「Impact」** If AI tools make bug-finding cheaper and faster, crypto projects and their auditors may face more pressure to fix flaws before attackers exploit them, though the source offers no evidence on how widely these tools are used.

**Tags**: `#crypto`, `#artificial intelligence`, `#cybersecurity`, `#technology`

---

<a id="item-finance-news-5"></a>
### [Crypto Daily Roundup Contains No Actual News](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

A Cointelegraph article titled &quot;Here&\#x27;s what happened in crypto today&quot; contains only a boilerplate description of the topics it would cover, with no actual news, figures, or events reported.

rss · Cointelegraph \(加密市场\) · Dec 12, 13:19

**「Background」** The item is a placeholder for a recurring daily roundup meant to summarize trends affecting Bitcoin, blockchain, DeFi, Web3, and crypto regulation, but the published text includes none of that content.

**Tags**: `#crypto`, `#daily roundup`, `#no content`, `#bitcoin`

---

<a id="item-finance-news-6"></a>
### [Coinbase CEO Predicts Crypto Will Be AI&\#x27;s Preferred Currency](https://cointelegraph.com/news/coinbase-chief-armstrong-says-crypto-will-be-preferred-currency-of-ai?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Coinbase CEO Brian Armstrong predicted that crypto will become the preferred currency for AI, saying it offers mathematical proofs and guarantees that fiat currencies cannot provide. He gave no supporting data, figures, or concrete developments.

rss · Cointelegraph \(加密市场\) · Dec 12, 12:02

**「Background」** Armstrong&\#x27;s remark is a forecast from the head of a major US crypto exchange, not a reported policy change or measured result, and it rests on his assertion rather than evidence.

**Tags**: `#crypto`, `#AI`, `#Coinbase`, `#forecast`, `#opinion`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs as Socially Constructed Relationships](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that a software bug is not a brute fact about a program the way speed or memory use is, but a fact about the relationship between the program and the humans who use and maintain it. The essay sets out to show why this framing matters for how engineers, users, and companies decide what counts as a bug.

**「Solution」** Goedecke builds the case from experience: he once spent days making an onboarding flow &quot;smart&quot; by hiding settings users couldn&\#x27;t interact with, only to receive bug reports about the missing settings, so the change was reverted and the &quot;bug&quot; fixed. He notes that missing features count as bugs to users, who care only that something doesn&\#x27;t work, and that professional software like Linux has a &quot;you&\#x27;re holding it wrong&quot; category where only sufficiently skilled users get to decide. Against the obvious counterexamples—crashes, 500 errors, a compiler rejecting valid code—he argues that socially constructed ideas always have an obvious end of the spectrum, and those cases are obvious because everyone agrees, not because they are independent of human judgment. He then asks which humans count: for small projects, bugs are a relationship between program and developer; for larger ones, between program and users, where &quot;it&\#x27;s not a bug, it&\#x27;s a feature&quot; rarely satisfies anyone; and in large companies, between program and owners, who may weigh legal requirements or prioritize a paying enterprise customer over free users. He treats &quot;bad design&quot; and &quot;bug&quot; as basically the same concept and challenges readers to distinguish them principledly. The conclusion is that bug-free code is a conceptual impossibility, since it would require developers, bosses, and users to agree perfectly, though reducing the obvious-bug end of the spectrum remains worthwhile.

**「Takeaway」** Goedecke&\#x27;s thesis is that bugs are defined by human agreement rather than by the program alone, so no engineer or AI can eliminate them—only shrink the obvious cases and manage the inevitable conflicts over whose expectations count.

**Tags**: `#software-engineering`, `#bug-definition`, `#product-management`, `#requirements`, `#engineering-culture`

---