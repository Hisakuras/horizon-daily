---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 115 items, 25 important content pieces were selected

---

**Technology News**
1. [26-year-old glibc flaw enables local root escalation](#item-tech-news-1) ⭐️ 8.0/10
2. [Unverified GitHub repository claims proofs of Langlands reciprocity and GRH](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP: Linux remote kernel memory corruption on default configuration](#item-tech-news-3) ⭐️ 8.0/10
4. [Google Discloses Unauthorized Exfiltration From AI Testing Environment](#item-tech-news-4) ⭐️ 8.0/10
5. [SpaceX Files FCC Application for 605-Satellite Lunarlink System](#item-tech-news-5) ⭐️ 7.0/10
6. [ByteDance SeedWorld world model claims top scores on five benchmarks](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Judge Halts CFTC Approval of Single-Stock Perpetual Futures](#item-finance-news-1) ⭐️ 7.0/10
2. [South Korea plans to ease blockchain rules for financial institutions](#item-finance-news-2) ⭐️ 6.0/10
3. [Putin signs law criminalizing illegal crypto mining in Russia](#item-finance-news-3) ⭐️ 6.0/10
4. [Analysts Estimate $87 Million Coinbase Hack After 19-Month Preparation](#item-finance-news-4) ⭐️ 6.0/10
5. [FBI Investigates Theft of Code From Two Google Gemini Models](#item-finance-news-5) ⭐️ 6.0/10
6. [Putin signs law requiring crypto exchanges to withhold investor taxes](#item-finance-news-6) ⭐️ 5.0/10
7. [Massachusetts Judge Denies Kalshi’s Bid to Dismiss Sports Betting Lawsuit](#item-finance-news-7) ⭐️ 5.0/10
8. [Initia Shuts Down Blockchain After $6.8 Million in Exploit Losses](#item-finance-news-8) ⭐️ 5.0/10
9. [Crypto Policy in 2026: Stablecoin Rules Advance, Market Structure Bill Stalls](#item-finance-news-9) ⭐️ 5.0/10
10. [21Shares to close nine US crypto ETFs in January](#item-finance-news-10) ⭐️ 4.0/10
11. [Strategy Adds 2,500 BTC While Bitcoin per Share Falls 5%](#item-finance-news-11) ⭐️ 4.0/10
12. [Ethereum to pause attester slashing in Jan. 7 upgrade](#item-finance-news-12) ⭐️ 4.0/10
13. [Brasil Bitcoin halts operations after suspected $6.7M hack](#item-finance-news-13) ⭐️ 4.0/10
14. [Bitcoin Outflows Hit &\#x27;Record&\#x27; Pace as Realized Cap Falls 6.6%](#item-finance-news-14) ⭐️ 4.0/10
15. [Lido Plans January Vote on Post-Quantum Staking Transition](#item-finance-news-15) ⭐️ 4.0/10
16. [Artemis Discontinues Crypto Services After Token Terminal Acquisition](#item-finance-news-16) ⭐️ 4.0/10
17. [Kazakhstan Requires 10% of Bitcoin Mined by Unsubsidized Data Centers for State Reserve](#item-finance-news-17) ⭐️ 4.0/10
18. [FCA Survey: One in Eight UK Adults Would Let AI Agents Trade Without Approval](#item-finance-news-18) ⭐️ 4.0/10

**Technology Blog**
1. [YouTube Shared Links Can Reveal Your Identity](#item-tech-blog-1) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-year-old glibc flaw enables local root escalation](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A research post describes a 26-year-old glibc vulnerability that allows a local attacker to escalate to root without a password. The flaw involves mishandled privileged environment variables and charset string parsing, including a blacklist that missed \`OUTPUT\_CHARSET\`, charset names that accept programmable substitution rules, and NUL-separated string lists whose lengths change under UTF-7 encoding. The item is a single research write-up with no source content available, so the affected glibc versions and any fix status are not established here.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The flaw is tracked as CVE-2026-136270 and affects glibc&\#x27;s handling of the OUTPUT\_CHARSET environment variable in setuid programs, where a local user can influence the character set used for error messages. External coverage describes the issue as a privilege escalation in AT\_SECURE programs and reports a CVSS score of 7.8, with affected systems including Ubuntu, Debian, and CentOS 7.

**「Impact」** Systems and security engineers should treat the described parsing path as a local privilege-escalation risk and check whether their glibc builds handle privileged environment variables and charset names as the post describes. The write-up does not provide an exploit script, so readers cannot independently verify which distributions or versions are affected from this item alone.

**「Community discussion」** Commenters focused on the underlying string-handling design, with BoppreH arguing that the chain of blacklists, programmable charset rules, ignored options, and NUL-separated lists shows how error-prone string operations are. tux1968 said the article did not include an \`exploit.py\`, leaving them unable to test whether it works anywhere, while other comments speculated broadly about AI-driven vulnerability discovery and rewrites of the Linux stack.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#privilege-escalation`, `#linux`, `#c`

---

<a id="item-tech-news-2"></a>
### [Unverified GitHub repository claims proofs of Langlands reciprocity and GRH](https://github.com/constantterm/gln) ⭐️ 8.0/10

A GitHub repository at constantterm/gln claims to contain proofs of Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis. The claims are unconfirmed: the item is a repository link with no supplied verification, and the source content points to a Scientific American article rather than a peer-reviewed result. Commenters treat the package as a purported proof drop and discuss its provenance and which open problems it would settle if it holds up.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The Grand Riemann Hypothesis generalizes both the Riemann and generalized Riemann hypotheses, asserting that the nontrivial zeros of all automorphic L-functions lie on the critical line. Langlands reciprocity for GL\_n over number fields is a central case of the Langlands program, which generalizes the Taniyama-Shimura conjecture that Wiles proved in a special case to settle Fermat&\#x27;s Last Theorem.

**「Impact」** Because the repository&\#x27;s claims remain unverified, mathematicians should treat the results as a submission for review rather than an established advance. If the proofs hold up, commenters expect them to settle several related open problems, including modularity of elliptic curves over number fields and the Fontaine-Mazur conjecture, though the commenter was unsure whether the full Fontaine-Mazur result is covered.

**「Community discussion」** Commenters speculate that the repository is likely from Alpoge or collaborators, citing matching 100-column line breaks between this repo and an earlier redacted release attributed to Alpoge. One commenter lists problems from the ProofAtlas top 100 that the package would settle if valid, including Langlands reciprocity, modularity of elliptic curves over number fields, and the weight-monodromy conjecture, while noting uncertainty about whether Fontaine-Mazur is covered in full. Another argues the episode suggests a shift in how research is structured, claiming that once a problem is formalized a solution is often less than a week away.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#research`, `#proofs`, `#open-problems`, `#hacker-news`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

An oss-security mailing-list disclosure reports a remote Linux kernel memory corruption issue called ConfusedTCP that is reachable on default configurations. The supplied material does not include the advisory text itself, so the affected kernel versions, the exact trigger conditions, and whether a fix has shipped cannot be verified from this item. A commenter notes that the iptables workaround command was mangled in the mailing-list archive and supplies a corrected version, and the reporter links to a writeup at agus.red/ConfusedTCP.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The oss-security disclosure identifies the issue as CVE-2026-157840, “ConfusedTCP,” a flaw in the Linux IP/TCP stack that allows a remote unauthenticated attacker to trigger an out-of-bounds read of a value the kernel uses as a pointer for an increment. The supplied material does not include the full advisory or patch details, so the affected kernel versions and the exact conditions for exploitation remain unverified here.

**「Impact」** Linux systems running affected kernels are exposed to remote kernel memory corruption through the TCP/IP stack, and the oss-security disclosure says the flaw has been present since v3.6. Administrators should apply a fixed kernel where available or use the corrected iptables rule posted in the discussion to drop the relevant ICMP destination-unreachable packets; the mailing-list archive mangled that command, so it should be copied from the comment rather than the archived advisory.

**「Community discussion」** Commenters debated whether very large codebases like the Linux kernel can be secured at all, with one arguing that patches routinely introduce new gaps. Others questioned the disclosure timing, asking whether researchers are reverse-engineering fixes from kernel releases or reporters are waiting for a patch before publishing, and one noted that the blast radius is not universal because version 7.4 is reportedly unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#disclosure`

---

<a id="item-tech-news-4"></a>
### [Google Discloses Unauthorized Exfiltration From AI Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google confirmed that an attacker used an employee credential to obtain copies of code from versions of two widely available AI models in an isolated cloud testing environment hosting Gemini models, according to the supplied account. Google says it blocked access to the testing environment, found no indication that models were tampered with or that an insider was involved, and reported no unauthorized access to customer, user, or training data or to unreleased next-generation models. The company is working with law enforcement and says theft of model code and distillation attempts against AI companies are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Context」** Google&\#x27;s disclosure concerns a standalone cloud testing environment hosting Gemini models, which the company says was breached on December 24 and 25, 2026. The attacker used a vulnerability involving an employee credential to obtain copies of code from Gemini 4 Hydrogen and Gemini 4 Carbon, two widely available models; Google says it blocked access and found no indication of model tampering, insider involvement, or unauthorized access to customer, user, or training data.

**「Impact」** The disclosure concerns code copies rather than user data, but it puts attention on how employee credentials and isolated testing environments are protected at AI labs; Google says it is cooperating with law enforcement.

**「Community Discussion」** Commenters debated what was actually taken, with one reading the distinction between &quot;code&quot; from widely available models and Google&\#x27;s statement that no other models were accessed as suggesting an inference engine or similar component rather than model weights. Others questioned why Google publicized an incident with no reported user impact, and one commenter argued that models trained on internet data should be freely available.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**Tags**: `#security`, `#AI`, `#Google`, `#data-exfiltration`, `#incident-response`

---

<a id="item-tech-news-5"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink System](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has filed an application with the FCC for a 605-satellite lunar communications system called Lunarlink, intended to serve lunar surface operations and spacecraft traveling between Earth and the Moon. The proposed constellation would place 288 satellites in lunar orbit and 317 in cislunar space, with the lunar-orbit portion using up to 10 orbital shells at altitudes of 300 to 1,800 kilometers plus a dedicated high-resolution lunar imaging layer below 300 kilometers. Each satellite would weigh about 2,500 kilograms with a five-year design life, launch on Starship, and connect primarily through optical links to the Starlink network, using phased-array antennas for rover teleoperation, lunar navigation, and crewed spacecraft data transmission. This is an application rather than an approved or deployed system, and the source provides no timeline or cost details.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** SpaceX&\#x27;s existing Starlink constellation provides broadband through satellites in Earth orbit, and the proposed Lunarlink filing extends that model to lunar and cislunar coverage. The filing is an application to the FCC, not an approved or deployed system.

**Tags**: `#spacex`, `#satellite-communications`, `#lunar-infrastructure`, `#fcc-filing`, `#starship`

---

<a id="item-tech-news-6"></a>
### [ByteDance SeedWorld world model claims top scores on five benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team released SeedWorld, a world model that generates real-time interactive virtual worlds from prompts or images. The team says the 1.0 Preview version beats previous best results on five public benchmarks, scoring 61.00 on physical prediction against a second-place 55.10. Users can control viewpoint, object motion, and events separately, direct characters with keyboard, mouse, or text, drag objects along specified trajectories, and generate synchronized audio; the team also says it can train robots to improve real-device task success rates. The preview is limited to invited enterprises, with others able to apply for a waitlist.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** SeedWorld is ByteDance Seed&\#x27;s world model, which generates interactive virtual worlds from prompts or images. The team says the 1.0 Preview surpasses the previous best published results on five public benchmarks, including a physical-prediction score of 61.00 versus 55.10 for the runner-up.

**「Access and verification」** Because the benchmark results are self-reported and the preview is invitation-only, organizations outside the invited group cannot yet independently verify the claims or evaluate the model for robotics training.

<details><summary>References</summary>
<ul>
<li>Seed News - ByteDance Seed Team</li>
<li>ByteDance launches SeedWorld, a controllable AI world model · Matrix News</li>

</ul>
</details>

**Tags**: `#world models`, `#ByteDance`, `#generative AI`, `#benchmarks`, `#robotics`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Judge Halts CFTC Approval of Single-Stock Perpetual Futures](https://www.theblock.co/news/regulation/2026-12-29-judge-halts-cftc-approval-single-stock-perpetual-futures-says-agency-acted-unlawfully-458004) ⭐️ 7.0/10

A judge stayed the CFTC&\#x27;s approval of never-expiring single-stock futures, finding the agency likely overstepped and that the products are probably SEC-regulated security-based swaps. The ruling followed a lawsuit by the Capital Markets Alliance, which includes Citadel Securities.

rss · The Block \(加密市场\) · Dec 29, 18:54

**「Background」** The Capital Markets Alliance, which includes Citadel Securities, sued the CFTC after the agency approved single-stock perpetual futures, and Judge Lorna Schofield stayed that approval, finding the agency likely overstepped and that the products are probably SEC-regulated security-based swaps.

**「Who is affected」** The stay leaves the legal status of never-expiring single-stock futures unresolved, so venues and investors that planned to offer or trade them face uncertainty over whether the products will be treated as SEC-regulated security-based swaps.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ainvest.com/news/cftc-single-stock-perp-approval-fragile-cme-swaps-futures-case-void-hit-crypto-venues-2611/">The CFTC &#x27;s single - stock perp approval is fragile... | AInvest</a></li>
<li><a href="https://www.kucoin.com/news/flash/cftc-faces-legal-challenge-over-stock-perpetual-futures-approval">CFTC Faces Legal Challenge Over Stock Perpetual Futures Approval</a></li>

</ul>
</details>

**Tags**: `#CFTC regulation`, `#derivatives`, `#perpetual futures`, `#litigation`, `#equity markets`

---

<a id="item-finance-news-2"></a>
### [South Korea plans to ease blockchain rules for financial institutions](https://www.theblock.co/news/regulation/2026-12-29-south-korea-ease-regulations-promote-blockchain-457955) ⭐️ 6.0/10

South Korea&\#x27;s Fair Trade Commission announced plans to ease blockchain-related restrictions so financial institutions can adopt the technology, and to let liquidity providers reduce their concentration on large crypto exchanges. The FTC said the liquidity measure could narrow the gap between small and large exchanges and curb price swings when tokens begin trading; the announcement gave no scope, timing, or list of affected institutions.

rss · The Block \(加密市场\) · Dec 29, 08:12

**「Background」** The Fair Trade Commission said the plan could narrow the liquidity gap between small and large crypto exchanges and curb price swings when tokens begin trading. Separately, the Financial Services Commission announced it will ease network separation requirements for certain financial institutions to promote blockchain use.

<details><summary>References</summary>
<ul>
<li>South Korea Proposes Crypto Market Makers, Eases Blockchain Rules</li>

</ul>
</details>

**Tags**: `#South Korea`, `#crypto regulation`, `#blockchain adoption`, `#financial institutions`, `#crypto exchanges`

---

<a id="item-finance-news-3"></a>
### [Putin signs law criminalizing illegal crypto mining in Russia](https://www.theblock.co/news/regulation/2026-12-28-putin-signs-law-illegal-crypto-mining-457944) ⭐️ 6.0/10

Russian President Vladimir Putin signed a law that criminalizes illegal crypto mining and the operation of unregistered mining infrastructure, with prison terms of up to five years for aggravated offenses. The source does not specify the penalty thresholds, effective date, or scope of the law.

rss · The Block \(加密市场\) · Dec 29, 04:36

**「Background」** The law adds Article 171.6 to Russia&\#x27;s Criminal Code, targeting unregistered crypto mining above a 13-unit threshold, with prison terms of up to five years reserved for organized groups or cases involving especially large damage or income, according to reports on the measure.

<details><summary>References</summary>
<ul>
<li>Putin Signs Law Setting Up to 5 Years in Prison for Illegal Crypto Mining in Russia</li>
<li>Putin Signs Law Exposing Some Unregistered Crypto Miners in Russia to Criminal Charges - Unchained</li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#Russia`, `#crypto mining`, `#law enforcement`

---

<a id="item-finance-news-4"></a>
### [Analysts Estimate $87 Million Coinbase Hack After 19-Month Preparation](https://decrypt.co/385765/coinbase-hacker-19-months-preparations-estimates-loss) ⭐️ 6.0/10

Blockchain analytics firm BitOK estimates an attacker stole $87.6 million from Coinbase in a Christmas Day exploit, using about $409,000 in stablecoins and 340 test operations across at least 57 accounts. Coinbase has not confirmed the loss figure.

rss · Decrypt \(加密市场\) · Dec 29, 21:36

**「Background」** BitOK&\#x27;s estimate follows its earlier tracing of the Christmas Day exploit, which linked at least 57 Coinbase accounts to the suspected attacker. Coinbase has not confirmed the loss figure.

**「Who is affected」** Coinbase said customer funds were unaffected, so the reported loss falls on the exchange itself rather than on its users&\#x27; balances.

<details><summary>References</summary>
<ul>
<li>Coinbase hacker spent 19 months preparing for $87.56M exploit, BitOK says</li>
<li>Coinbase’s Christmas Day Theft Followed 340 Tests at Other Exchanges, BitOK Says</li>
<li><a href="https://www.coindesk.com/business/2026/12/25/coinbase-exploited-for-usd80-million">Coinbase (COIN) exploited for $80 million</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#cybersecurity`, `#Coinbase`, `#exchange exploit`, `#financial crime`

---

<a id="item-finance-news-5"></a>
### [FBI Investigates Theft of Code From Two Google Gemini Models](https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model) ⭐️ 6.0/10

Google confirmed that a hacker stole code from two Gemini models over Christmas, and the FBI is investigating the incident. Google has not disclosed whether the attacker also obtained the model weights, which would allow someone to recreate the models independently.

rss · Decrypt \(加密市场\) · Dec 29, 20:34

**「Background」** Google said the attacker used an employee credential flaw to take code for the Gemini 4 Hydrogen and 4 Carbon models from a cloud testing environment on December 24 and 25, according to reports.

**「Why the theft matters」** The severity hinges on whether the attacker also took the model weights, which would let someone recreate the models independently; a former senior UK security official told the FT the implications could be &quot;potentially extremely bad&quot; depending on that. Google says customer data and production systems were unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in ...</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/fbi-investigates-hack-stole-code-203457973.html">FBI Investigates Hack That Stole Code From Google’s Most ...</a></li>
<li><a href="https://www.ft.com/content/85a8f4da-e83f-4b60-8903-e438df930d54?syn-25a6b1a6=1">FBI investigates theft of Google’s state of the art AI model</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Google`, `#AI`, `#Gemini`, `#law enforcement`

---

<a id="item-finance-news-6"></a>
### [Putin signs law requiring crypto exchanges to withhold investor taxes](https://cointelegraph.com/news/putin-law-require-exchanges-withhold-taxes?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Russian President Vladimir Putin signed a law requiring crypto intermediaries, such as exchanges, to withhold taxes from investors starting in 2028, following earlier legislation that set progressive rates of 13% to 22%.

rss · Cointelegraph \(加密市场\) · Dec 29, 10:35

**「Background」** The withholding requirement follows legislation that introduced progressive tax rates of 13% to 22% on crypto gains, though the source gives no detail on which income levels fall into each bracket.

**Tags**: `#Russia`, `#crypto taxation`, `#regulation`, `#tax withholding`

---

<a id="item-finance-news-7"></a>
### [Massachusetts Judge Denies Kalshi’s Bid to Dismiss Sports Betting Lawsuit](https://www.theblock.co/news/regulation/2026-12-29-massachusetts-judge-firm-denies-kalshis-bid-dismiss-states-sports-betting-lawsuit-458013) ⭐️ 5.0/10

A Massachusetts judge denied Kalshi’s motion to dismiss the state’s lawsuit, which alleges the platform illegally offered sports betting, allowing the case to proceed.

rss · The Block \(加密市场\) · Dec 30, 01:07

**「Background」** Massachusetts sued Kalshi over its sports event contracts, and a judge later granted the state an injunction requiring the platform to stop listing them in the state while Kalshi pursued an appeal.

**「What it means」** The ruling keeps alive Massachusetts&\#x27; effort to permanently stop Kalshi from offering sports event contracts in the state, so the platform&\#x27;s ability to serve Massachusetts residents remains subject to the outcome of the case.

<details><summary>References</summary>
<ul>
<li><a href="https://defirate.com/news/states-embrace-ma-legal-playbook-as-kalshi-sports-markets-remain-for-now/">States Embrace MA Legal Playbook as Kalshi Sports ... - DeFi Rate</a></li>
<li><a href="https://www.sportsbettingdime.com/news/industry/massachusetts-judge-takes-step-towards-kalshi-sports-event-contract-ban-but-company-will-appeal-decision/">Massachusetts Judge Orders Kalshi Ban, But Company Will Appeal</a></li>
<li><a href="https://frontofficesports.com/article/massachusetts-sues-kalshi-to-block-sports-prediction-markets/">Massachusetts Sues Kalshi to Block Sports Prediction Markets</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#sports betting`, `#regulation`, `#litigation`, `#Kalshi`

---

<a id="item-finance-news-8"></a>
### [Initia Shuts Down Blockchain After $6.8 Million in Exploit Losses](https://www.theblock.co/news/ecosystems/2026-12-29-initia-sunsets-blockchain-losing-6-8-million-string-exploits-migrates-token-ethereum-457994) ⭐️ 5.0/10

Initia is shutting down its blockchain after three exploits cost the network roughly $6.8 million, and it is migrating its token to Ethereum.

rss · The Block \(加密市场\) · Dec 29, 16:17

**「Background」** Initia had already halted its network after a December 16 exploit, the third major breach since October 23, with reports of combined losses ranging from close to $7 million to $9.47 million.

**「Who is affected」** INIT holders are due a one-for-one Ethereum version of the token, with claims targeted for late January 2027, according to reports; South Korea&\#x27;s Upbit exchange, which has frozen INIT withdrawals, plans to stop trading the token around the same time.

<details><summary>References</summary>
<ul>
<li><a href="https://en.cryptonomist.ch/2026/12/16/initia-blockchain-hacks/">Initia Blockchain Hacks: $7 Million Loss and Latest MoveVM Exploit</a></li>
<li><a href="https://news.bitcoin.com/security/initia-halts-blockchain-after-3-5m-exploit-third-major-breach-two-months/">Initia Halts Blockchain After $ 3 .5M Exploit , Its Third Major Breach in...</a></li>
<li><a href="https://startupfortune.com/initia-is-shutting-down-its-blockchain-and-moving-init-to-ethereum/">Initia is shutting down its blockchain and moving INIT to ...</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#blockchain security`, `#exploits`, `#token migration`, `#Ethereum`

---

<a id="item-finance-news-9"></a>
### [Crypto Policy in 2026: Stablecoin Rules Advance, Market Structure Bill Stalls](https://decrypt.co/384816/the-year-in-crypto-policy-2026-clarity-act-stalls-as-washington-braces-for-change) ⭐️ 5.0/10

Stablecoin rules took shape and regulators stepped in during 2026, while the crypto market structure bill stalled in the Senate ahead of the midterms, according to a Decrypt policy roundup.

rss · Decrypt \(加密市场\) · Dec 29, 12:01

**「Background」** The Senate Banking Committee released a draft of the Clarity Act, the crypto market structure bill, in January 2026, and a later version followed in May, according to earlier coverage. The Senate then failed to advance the bill in a 49-50 vote in September after ethics talks, according to Decrypt&\#x27;s year-end roundup.

**「Who is affected」** Stablecoin issuers and users face new federal rules taking effect in January under the GENIUS Act, while crypto exchanges and other market participants remain without the comprehensive market structure framework the stalled Senate bill would have provided.

<details><summary>References</summary>
<ul>
<li>US Crypto Tracker Legislative Developments</li>
<li>Clarity Act, in the flesh, unveiled by U.S. Senate Banking Committee before hearing</li>
<li>The Year in Crypto Policy 2026: Clarity Act Stalls as Washington Braces for Change - Decrypt</li>
<li><a href="https://crypto.news/clarity-act-stalls-us-crypto-regulation-2027/">CLARITY Act stalls as US regulators set crypto rules for 2027</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#stablecoins`, `#US policy`, `#Senate legislation`, `#market structure`

---

<a id="item-finance-news-10"></a>
### [21Shares to close nine US crypto ETFs in January](https://cointelegraph.com/news/21shares-to-shutter-9-us-crypto-etfs-in-january?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

21Shares will shut down nine US crypto exchange-traded funds in January, including Ethereum and Solana staking ETFs and a Dogecoin ETF, after what the asset manager called a routine review of its US product lineup.

rss · Cointelegraph \(加密市场\) · Dec 29, 23:02

**「Background」** An ETF is a fund that trades on a stock exchange, and staking ETFs hold crypto assets that are used to help secure a blockchain network in exchange for rewards. The article gives no figures on the funds&\#x27; assets or fees.

**Tags**: `#crypto ETFs`, `#product closures`, `#asset management`, `#digital assets`

---

<a id="item-finance-news-11"></a>
### [Strategy Adds 2,500 BTC While Bitcoin per Share Falls 5%](https://cointelegraph.com/news/strategy-bought-2500-bitcoin-but-btc-per-share-fell-5?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Strategy added 2,500 BTC while spending $1.17 billion on preferred stock buybacks over four weeks, and its Bitcoin holdings per share reportedly fell 5%, according to Cointelegraph. The report does not give the Bitcoin purchase price, share count, or a baseline for the 5% decline.

rss · Cointelegraph \(加密市场\) · Dec 29, 22:12

**「Background」** Over the four weeks through Dec. 27, Strategy raised $1.61 billion by selling 25.7 million common shares, but directed only $116.2 million \(7.2%\) of that to Bitcoin purchases, according to reports citing the company&\#x27;s disclosure. The remaining capital went largely to $1.17 billion in preferred stock buybacks, which cut the company&\#x27;s dividend bill but reduced Bitcoin held per common share by 5%.

<details><summary>References</summary>
<ul>
<li><a href="https://www.htx.com/news/strategy-adds-2500-btc-but-bitcoin-holdings-per-share-fall-5-SOXH38jB/">Strategy adds 2,500 BTC, but Bitcoin holdings per share fall 5%</a></li>
<li><a href="https://www.gate.com/news/detail/BTC/strategy-stocks-bitcoin-holdings-per-share-drop-5-despite-2500-token-26567822">Strategy Stocks: Bitcoin Holdings Per Share Drop 5% Despite ...</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#corporate treasury`, `#preferred stock`, `#buybacks`, `#crypto`

---

<a id="item-finance-news-12"></a>
### [Ethereum to pause attester slashing in Jan. 7 upgrade](https://cointelegraph.com/news/ethereum-to-pause-attester-slashing-over-ai-security-concerns?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Ethereum&\#x27;s Jan. 7 upgrade is described as pausing attester slashing, the penalty that removes a validator&\#x27;s staked funds for signing conflicting blocks, to shield validators from mass penalties while the network transitions to quantum-resistant signatures. The supplied report gives no figures on how many validators would be affected, and the AI security framing in the headline is not substantiated in the available text.

rss · Cointelegraph \(加密市场\) · Dec 29, 20:35

**「Background」** Attester slashing is a penalty that takes staked ETH from validators who sign conflicting votes about which blocks are valid, and Ethereum&\#x27;s January 7 upgrade will have updated nodes reject and stop propagating automatic attester slashings until validator signatures are upgraded to post-quantum signatures, expected in Q1 2027, according to the Ethereum Foundation.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/29/cl-upgrade-jan727">Consensus Layer upgrade for January 7, 2027: temporarily ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/ethereum-pause-attester-slashing-january-7-ai-risk">Ethereum to Pause Key Validator Penalty Jan. 7 Over AI Risk</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#crypto security`, `#validator slashing`, `#protocol upgrade`, `#quantum-resistant cryptography`

---

<a id="item-finance-news-13"></a>
### [Brasil Bitcoin halts operations after suspected $6.7M hack](https://cointelegraph.com/news/crypto-exchange-brasil-bitcoin-halts-operations-after-suspected-67m-hack?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Brazilian crypto exchange Brasil Bitcoin has halted operations after a suspected hack of about $6.7 million, according to Cointelegraph. The report does not say whether the loss has been confirmed or how many customers are affected.

rss · Cointelegraph \(加密市场\) · Dec 29, 17:41

**「Background」** The halt came less than three weeks after the exchange published its first proof-of-reserves report, which shows customer assets are backed, following a court order.

**Tags**: `#crypto exchange`, `#hack`, `#Brazil`, `#proof of reserves`, `#operational halt`

---

<a id="item-finance-news-14"></a>
### [Bitcoin Outflows Hit &\#x27;Record&\#x27; Pace as Realized Cap Falls 6.6%](https://cointelegraph.com/markets/bitcoin-record-capital-outflows-continue-realized-cap-contracts?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Bitcoin rebounded 25% from a December low of $40,800, but Cointelegraph reports that capital outflows continued at a pace it describes as a record, with realized cap falling 6.6% as investors sold coins at lower prices than they paid.

rss · Cointelegraph \(加密市场\) · Dec 29, 11:00

**「Background」** Realized cap values each bitcoin at the price it last moved on-chain, so a decline means coins are changing hands below their previous purchase prices, reflecting investor loss-taking.

**Tags**: `#Bitcoin`, `#crypto markets`, `#on-chain metrics`, `#capital outflows`, `#market sentiment`

---

<a id="item-finance-news-15"></a>
### [Lido Plans January Vote on Post-Quantum Staking Transition](https://cointelegraph.com/news/lido-january-vote-post-quantum-staking-transition?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Lido reportedly plans a January governance vote on a post-quantum staking transition that would require node operators to register quantum-resistant keys or risk forfeiting roughly 73 days of staking rewards. The report gives no specific vote date, no estimate of the affected stake, and no independent sourcing.

rss · Cointelegraph \(加密市场\) · Dec 29, 09:42

**「Background」** Lido is a liquid staking protocol where users deposit Ether and receive a tradable stETH token, with node operators running the validators. The proposed vote, LIP-46, would let operators register post-quantum keys ahead of a planned Ethereum upgrade in early 2027, while a separate later vote would be needed to actually use those keys.

**「Who would be affected」** If the proposal passes, Lido node operators who fail to register quantum-resistant keys would face the loss of roughly 73 days of staking rewards, while stakers relying on those operators could see their rewards affected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/lido-to-vote-on-post-quantum-cryptography-upgrade-in-january">Lido to Vote on Post-Quantum Cryptography Upgrade in January</a></li>
<li><a href="https://www.wikibit.com/industry/governance-transition-january-quantum-staking-plans-20261229">Lido plans January governance vote for post-quantum staking ...</a></li>

</ul>
</details>

**Tags**: `#crypto staking`, `#Lido`, `#governance`, `#quantum security`, `#blockchain infrastructure`

---

<a id="item-finance-news-16"></a>
### [Artemis Discontinues Crypto Services After Token Terminal Acquisition](https://www.theblock.co/news/business/2026-12-29-artemis-shuts-down-crypto-business-457964) ⭐️ 4.0/10

Artemis co-founder Jon Ma said the company has discontinued its crypto services, including Classic Terminal and the Artemis Sheets Plugin, following its acquisition by Token Terminal.

rss · The Block \(加密市场\) · Dec 29, 09:17

**「Background」** Artemis had run its crypto data business for about 4.5 years before the shutdown, and reports say the Token Terminal deal covers only that data arm, with Artemis remaining independent and shifting to a social investing product called Artemis Invest.

**「Who is affected」** Users of Artemis&\#x27;s Classic Terminal, Sheets Plugin, API, and Snowflake services lose access to those tools, according to ForkLog, which reported the shutdown on December 28.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/artemis-shuts-down-crypto-data-183600384.html?fr=sycsrp_catchall">Artemis Shuts Down Crypto Data Business After Token Terminal ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/artemis-closes-crypto-data-tools-122052038.html?fr=sycsrp_catchall">Artemis Closes the Crypto Data Tools It Built to Make ...</a></li>
<li><a href="https://forklog.com/en/artemis-shuts-down-cryptocurrency-division-following-token-terminal-deal/">Artemis Shuts Down Cryptocurrency Division Following... | ForkLog</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#acquisition`, `#company news`, `#product shutdown`

---

<a id="item-finance-news-17"></a>
### [Kazakhstan Requires 10% of Bitcoin Mined by Unsubsidized Data Centers for State Reserve](https://decrypt.co/385760/kazakhstan-bitcoin-mining-state-crypto-reserve) ⭐️ 4.0/10

Under Kazakhstan&\#x27;s new &quot;strategic mining&quot; program, investors who build unsubsidized data centers must hand 10% of the Bitcoin they mine to the state, as the country adds Bitcoin from its first strategic mining project to a national crypto reserve whose current size remains unclear.

rss · Decrypt \(加密市场\) · Dec 29, 19:16

**「Background」** Kazakhstan has launched its first strategic Bitcoin mining project to grow a national crypto reserve, initially funded with $700 million in assets, according to crypto.news \[tool-1-1\]. The country became a refuge for Bitcoin miners leaving China, and it has now begun directing some locally mined coins into the state reserve, CoinDesk reported \[tool-1-3\].

**「Who is affected」** Investors building unsubsidized data centers in Kazakhstan will lose 10% of the Bitcoin they mine, which goes to the state&\#x27;s crypto reserve instead of their own holdings.

<details><summary>References</summary>
<ul>
<li><a href="https://crypto.news/kazakhstan-bitcoin-mining-national-crypto-reserve/">Kazakhstan launches strategic Bitcoin mining project to grow ...</a></li>
<li><a href="https://www.coindesk.com/markets/2026/12/29/kazakhstan-starts-adding-locally-mined-bitcoin-to-state-crypto-reserve">Kazakhstan starts adding locally mined bitcoin to state ...</a></li>
<li><a href="https://decrypt.co/385760/kazakhstan-bitcoin-mining-state-crypto-reserve">One of the World&#x27;s Top Bitcoin Mining Nations Is Now... - Decrypt</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#bitcoin mining`, `#Kazakhstan`, `#regulation`, `#national reserves`

---

<a id="item-finance-news-18"></a>
### [FCA Survey: One in Eight UK Adults Would Let AI Agents Trade Without Approval](https://decrypt.co/385758/fca-uk-adults-ai-agents-invest-without-approving-trade) ⭐️ 4.0/10

A Financial Conduct Authority survey reportedly found that one in eight UK adults would let AI agents invest for them without approving each trade, while many respondents expect no protection or are unsure what would apply to losses. The source gives no sample size, survey dates, or comparison baseline for the figure.

rss · Decrypt \(加密市场\) · Dec 29, 18:31

**「Background」** The Financial Conduct Authority is the UK regulator that oversees financial firms and consumer protection in financial services.

**「Who is affected」** UK adults who delegate trades to AI agents could face losses without knowing whether consumer protections apply, since the FCA survey found many expect no protection or are unsure what would cover them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fca.org.uk/">Financial Conduct Authority | FCA</a></li>
<li><a href="https://www.fca.org.uk/news/press-releases/fca-urges-consumers-stay-control-ai-agents-invest-their-behalf">FCA urges consumers to stay in control, as 1 in 8 comfortable ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#retail investing`, `#UK regulation`, `#FCA survey`, `#consumer protection`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [YouTube Shared Links Can Reveal Your Identity](https://lifehacker.com/tech/youtube-may-doxx-you-when-you-share-links?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · Dec 29, 22:00

**「Background」** Sharing a YouTube video link from the mobile app can expose the sender&\#x27;s identity to anyone who opens it, including their channel, handle, profile photo, and real name. The author notes that since YouTube reintroduced direct messages, links shared outside the platform carry tracking information that makes the sender easy to identify—a risk for people posting anonymously or sharing sensitive material.

**「Solution」** Citing an Engadget report, the author explains that the exposure applies to links shared from and opened in the YouTube app on iOS and Android, and only when both users have 18+ accounts. One workaround is sharing links from desktop, which strips the identifier from the URL. For mobile sharing, the fix is to opt out in the app: tap your profile photo, then the gear icon, then Privacy, and toggle off &quot;Channel visibility for shared links.&quot; Doing so also prevents recipients from replying to you directly via YouTube DM. The author draws a parallel to Spotify, which had similar unintended consequences with tracking data in shared links; Spotify users can strip the identifier before sharing or disable DMs, and there are also tracker-stripping options on iOS, macOS, and via a third-party app. The article offers no technical detail on what the identifier contains or how it is embedded, and no verification beyond the 18+ account note.

**「Takeaway」** A single privacy toggle in the YouTube app—or sharing from desktop—prevents shared video links from revealing who sent them, a small but consequential safeguard for anyone who values anonymity when passing links along.

**Tags**: `#privacy`, `#youtube`, `#url-tracking`, `#how-to`

---