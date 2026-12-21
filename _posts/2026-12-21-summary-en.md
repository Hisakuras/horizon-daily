---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 84 items, 19 important content pieces were selected

---

**Technology News**
1. [Telegram post claims OpenAI proved BSD rank conjecture with Lean verification](#item-tech-news-1) ⭐️ 9.0/10
2. [Emby Server 4.10.2.0 Subtitle Endpoint Flaw Enables Unauthenticated RCE](#item-tech-news-2) ⭐️ 8.0/10
3. [Researcher reports live feed exposing Gemini chat titles](#item-tech-news-3) ⭐️ 7.0/10
4. [TypeScript Content Mapper API essay sparks ORM and type-safety debate](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepSeek&\#x27;s 3FS Distributed Filesystem Draws Renewed Attention](#item-tech-news-5) ⭐️ 7.0/10
6. [A 17-year-old macOS compression flag bug](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI study finds staff often unsure what Codex did](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [North Korea Moves Stolen Stablecoins in Minutes, Chainalysis Says](#item-finance-news-1) ⭐️ 5.0/10
2. [Microsoft Reportedly Moves Up Post-Quantum Encryption Transition to End-2027](#item-finance-news-2) ⭐️ 4.0/10
3. [Ondo Token Falls 14% After Delaware Ruling in Control Fight](#item-finance-news-3) ⭐️ 4.0/10
4. [Attacker mints fake DOGE on doge.gay bridge, takes about $5 million](#item-finance-news-4) ⭐️ 4.0/10
5. [Bitcoin developers split over competing quantum-resistance proposals](#item-finance-news-5) ⭐️ 4.0/10
6. [Senate Confirms Trump&\#x27;s SEC and CFTC Commissioner Picks](#item-finance-news-6) ⭐️ 4.0/10
7. [Microsoft CEO warns AI advances may raise cybersecurity costs](#item-finance-news-7) ⭐️ 2.0/10
8. [Opinion piece warns leaked Bitcoin data can expose holders to violent crime](#item-finance-news-8) ⭐️ 2.0/10
9. [Ethereum wallets should be quantum-safe without moving funds in 2027](#item-finance-news-9) ⭐️ 2.0/10
10. [Report claims Korean crypto investors near retirement feel quantum anxiety](#item-finance-news-10) ⭐️ 2.0/10
11. [Cointelegraph Teases 2026 Crypto Year-in-Review](#item-finance-news-11) ⭐️ 1.0/10
12. [Cointelegraph Crypto Roundup Teaser Contains No News Details](#item-finance-news-12) ⭐️ 0.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Telegram post claims OpenAI proved BSD rank conjecture with Lean verification](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

A Telegram post claims that on December 19, OpenAI published a paper proving the Birch and Swinnerton-Dyer rank equality for all elliptic curves over Q, namely that the rank of E\(Q\) equals the order of vanishing of L\(E,s\) at s=1. The post says the same batch of results covers finiteness of the Tate–Shafarevich group for abelian varieties over number fields, the Riemann hypothesis for L-functions of elliptic curves over Q, and the full BSD formula over global function fields, with a Lean formalization released on GitHub covering these results but excluding higher symmetric-power generalizations. The supplied material consists only of the post and an arXiv-style link, so the claim is unverified here.

telegram · zaihuapd · Dec 20, 01:54

**「Background」** The Birch and Swinnerton-Dyer conjecture is a long-standing open problem in number theory, and its rank-equality form is the version associated with the Clay Mathematics Institute&\#x27;s Millennium Prize. The Telegram post presents OpenAI&\#x27;s claimed proof and Lean formalization as new results, but the supplied material does not independently verify them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/">OpenAI solves million-dollar math problem, the Birch and ...</a></li>
<li><a href="https://vibemathlab.com/news/birch-swinnerton-dyer-conjecture-openai-claim-millennium-prize-2026-12">Birch and Swinnerton-Dyer conjecture: OpenAI claims a proof</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#formal verification`, `#Lean`, `#number theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [Emby Server 4.10.2.0 Subtitle Endpoint Flaw Enables Unauthenticated RCE](http://4.10.2.0/) ⭐️ 8.0/10

A GitHub security advisory reports that Emby Server&\#x27;s unauthenticated subtitle conversion endpoint allows attackers to inject arguments into ffmpeg via crafted requests. The flaw can also affect the built-in AC-4 decoder, causing a heap out-of-bounds write that enables arbitrary file writes or control-flow hijacking. The advisory says a deterministic, credential-free exploit chain was verified on Emby Server 4.10.2.0: it can create or truncate files in paths writable by the service user, reset configuration to enter the setup wizard, gain administrator privileges, and execute code as the service user. Any deployment with an accessible HTTP port is affected.

telegram · zaihuapd · Dec 20, 11:18

**「Background」** Emby Server&\#x27;s subtitle conversion feature relies on ffmpeg to process subtitle streams, and the disclosed flaw lets crafted requests pass attacker-controlled arguments to that process without authentication. The advisory says the injection can also reach the built-in AC-4 decoder, producing a heap out-of-bounds write that enables arbitrary file writes or control-flow hijacking. The reported chain was verified on Emby Server 4.10.2.0 and affects any deployment whose HTTP port is reachable.

**「Impact」** Operators running Emby Server 4.10.2.0 should treat any HTTP-reachable instance as exposed, since the advisory describes exploitation without credentials and the chain ends in code execution as the service user.

**Tags**: `#security`, `#vulnerability`, `#ffmpeg`, `#emby`, `#rce`

---

<a id="item-tech-news-3"></a>
### [Researcher reports live feed exposing Gemini chat titles](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

A researcher&\#x27;s writeup describes discovering a live feed that exposed Gemini chat titles, according to the item&\#x27;s analysis summary. The summary reports a 70-day remediation window and a $31,337 bug bounty. No source content was supplied, so the technical mechanism, affected account types, and scope of exposure cannot be verified from this item alone.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** The writeup describes Gemini&\#x27;s real-time update feed, built on Google&\#x27;s Punctual service, as the component that exposed chat titles. According to the researcher&\#x27;s account, watch registration lacked an access check and the chat title was embedded directly in the event path, allowing unauthenticated requests to receive title updates without a user ID, chat link, or Google account.

**「Impact」** Chat titles can reveal sensitive topics even without message contents, so affected users may want to review what their Gemini conversation titles disclose. Commenters also questioned whether the exposure was limited to consumer @gmail.com accounts or extended to corporate accounts in separate Cloud organizations, a scope question the supplied material does not resolve.

**「Community discussion」** Commenters expressed surprise that a simple flaw reached production at a large vendor and criticized the 70-day fix window as excessive. Others debated whether the $31,337 bounty was adequate for a potentially consequential issue, while one commenter said they would ask their Google account representatives whether corporate accounts were affected.

<details><summary>References</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles</a></li>
<li><a href="https://zeli.app/story/50980867">Gemini leaked every user&#x27;s chat titles · Hacker News | Zeli</a></li>

</ul>
</details>

**Tags**: `#security`, `#AI privacy`, `#Google Gemini`, `#vulnerability disclosure`, `#bug bounty`

---

<a id="item-tech-news-4"></a>
### [TypeScript Content Mapper API essay sparks ORM and type-safety debate](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

An essay by Colin Hacks argues that TypeScript&\#x27;s new Content Mapper API is significant because it enables type-safe mapping of non-TypeScript content such as SQL into typed structures. The piece is an opinionated essay rather than a formal specification or release announcement, and it frames the API&\#x27;s potential to simplify ORMs and expand TypeScript&\#x27;s ecosystem as prospective. No source content was supplied beyond the essay&\#x27;s summary and the accompanying discussion.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**「Background」** Horizon&\#x27;s October 20, 2026 digest reported that the TypeScript 7.1 beta introduced a new plugin point called content mappers, and a later digest reported that TypeScript 7.1 shipped with support for it. The essay builds on that shipped capability, arguing that mapping non-TypeScript content such as SQL into typed structures could reduce the need for ORMs and simplify the ones that remain.

**「Why it matters」** If the API works as described, developers could get type-safe SQL inline without relying on a full ORM, and ORM authors could simplify their own type-mapping layers. The benefit is still prospective, since the essay does not present a shipped implementation or measured results.

**「Community discussion」** Commenters compared the idea to Manifold, a Java tool that offers similar type-safe mapping for SQL, GraphQL, JSON, and XML, and one argued that a SQL mapper would remove the need for much of what ORMs provide. Others pushed back on the premise: one commenter called shared global typing an anti-pattern when contexts differ, and another said the appeal of such tooling has shifted toward what an AI assistant can do with it rather than the craft of using it directly.

<details><summary>References</summary>
<ul>
<li>Announcing TypeScript 7.1 - TypeScript</li>
<li>Announcing TypeScript 7.1 Beta - TypeScript</li>

</ul>
</details>

**Tags**: `#typescript`, `#api-design`, `#type-safety`, `#orms`, `#developer-tools`

---

<a id="item-tech-news-5"></a>
### [DeepSeek&\#x27;s 3FS Distributed Filesystem Draws Renewed Attention](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

DeepSeek&\#x27;s 3FS is an open-source, high-performance distributed filesystem that uses FoundationDB extensively for distributed metadata storage. The GitHub project drew significant Hacker News interest, but commenters noted it was published two years ago and questioned why its commit history appears to have been cleared.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**「Background」** 3FS is DeepSeek&\#x27;s open-source distributed filesystem, and commenters note that it relies extensively on FoundationDB for distributed metadata storage. A commenter also says the project was published two years ago and points to an earlier Hacker News discussion, while questioning why its commit history was cleared.

**「Community Discussion」** One commenter linked a previous Hacker News discussion and expressed uncertainty about the cleared commit history, while another questioned how 3FS&\#x27;s performance compares with the theoretical total throughput of the underlying storage, suggesting the reported figures look low. A third commenter highlighted the project&\#x27;s extensive use of FoundationDB for metadata and noted that operating distributed filesystems at scale can require a dedicated team of experts.

**Tags**: `#distributed-systems`, `#filesystems`, `#open-source`, `#foundationdb`, `#storage`

---

<a id="item-tech-news-6"></a>
### [A 17-year-old macOS compression flag bug](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A technical investigation describes a 17-year-old macOS bug in which filesystem compression flags can be cleared without decompressing the affected files. The write-up examines how HFS and APFS compression interacts with POSIX file APIs, and the discussion focuses on whether the fault lies in tools such as install\(1\) or in the filesystem&\#x27;s willingness to clear the compressed flag. No source content was supplied, so the specific reproduction steps and affected versions are not available here.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**「Background」** macOS filesystem compression stores compressed data in a resource fork while leaving the data fork empty, and the filesystem APIs are meant to make this transparent to ordinary file I/O. The investigation argues that this transparency is incomplete: system calls that perform regular file I/O branch on states such as compression flags, which is the mechanism behind the reported bug.

**「Impact」** The reported behavior matters to systems programmers and anyone relying on POSIX file APIs to preserve file metadata: a flag change can leave a compressed file in a state that is not transparent to those APIs. Commenters report encountering similar HFS compression issues and being told the behavior was intentional, so compatibility with existing tools should be tested rather than assumed.

**「Community discussion」** Commenters disagreed about where the bug belongs: one argued the filesystem should refuse to clear the compressed flag without decompressing the file, while another said the problem is that Apple retained resource-fork-style HFS compression through the APFS transition. A commenter recalled that compressed files from Snow Leopard appeared as zero size on Leopard, suggesting the design may have been chosen for compatibility, and another reported similar HFS compression bugs that were dismissed as working as intended.

<details><summary>References</summary>
<ul>
<li>A 17 year old macOS bug</li>
<li>HFS — The Sleuth Kit Wiki</li>

</ul>
</details>

**Tags**: `#macOS`, `#filesystems`, `#APFS`, `#compression`, `#systems programming`

---

<a id="item-tech-news-7"></a>
### [OpenAI study finds staff often unsure what Codex did](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 7.0/10

OpenAI&\#x27;s &quot;Staying in the loop&quot; study found that researchers said they did not know what the Codex agent had done in 43% of cases when quizzed about their own recent sessions. Across 540 multiple-choice questions answered by 94 researchers, accuracy was 45%. The study analyzed 150,000 internal context windows from April to November and found that Codex mentioned fewer than half of its design decisions in its final answers; OpenAI said many of the experiments carried low risk and that important results received additional checks.

telegram · zaihuapd · Dec 20, 16:56

**「Background」** OpenAI&\#x27;s &quot;Staying in the loop&quot; study set out to measure human oversight of agent-mediated AI research by tracking the design decisions Codex makes and how often researchers can identify them. The reported findings come from internal Codex sessions rather than an external benchmark, and the source summary does not detail the study&\#x27;s methodology.

**「Oversight implications」** The findings suggest that reviewing an agent&\#x27;s final answer alone may not reveal the design decisions behind it, so teams relying on Codex for coding work may need to inspect intermediate steps or logs rather than trusting the summary output.

<details><summary>References</summary>
<ul>
<li><a href="https://top3.ai/ai-news/staying-in-the-loop-measuring-human-oversight-of-agent-mediated-ai-research-2026-12-18">Staying in the loop : Measuring human oversight of agent-mediated...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Codex`, `#human oversight`, `#AI safety`, `#software engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [North Korea Moves Stolen Stablecoins in Minutes, Chainalysis Says](https://decrypt.co/385402/north-korea-drain-crypto-exchange-minutes-cashing-takes-months) ⭐️ 5.0/10

Chainalysis reports that North Korea now moves stolen stablecoins within minutes using cross-chain bridges, mixers and automation, though faster freezes locked up a record share of the proceeds from October&\#x27;s Binance hack.

rss · Decrypt \(加密市场\) · Dec 20, 15:01

**「Background」** Chainalysis attributes the October Binance theft to North Korea&\#x27;s TraderTraitor group and says about $2.8 billion of the stolen funds has been frozen, a record share of the haul.

**「Impact」** Crypto exchanges and their customers face a narrower window to recover stolen stablecoins, since Chainalysis says funds can now be moved in minutes while faster freezes captured a record share of October&\#x27;s Binance hack proceeds.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chainalysis.com/blog/binance-exploit-latest-findings-and-response/">Binance Hack : Tracing the $6.4 Billion Theft to North ... - Chainalysis</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#cybersecurity`, `#North Korea`, `#sanctions`, `#stablecoins`

---

<a id="item-finance-news-2"></a>
### [Microsoft Reportedly Moves Up Post-Quantum Encryption Transition to End-2027](https://cointelegraph.com/news/microsoft-speeds-up-post-quantum-encryption-overhaul-reuters?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Microsoft will reportedly move its transition to hybrid post-quantum cryptography forward to end-2027 from 2029, according to a brief citing Reuters.

rss · Cointelegraph \(加密市场\) · Dec 20, 11:53

**「Background」** Microsoft is moving its shift to hybrid cryptography—encryption that combines current methods with quantum-resistant ones—to the end of 2027, two years earlier than its previous 2029 target, according to a brief citing Reuters.

**「Impact」** Microsoft customers relying on its products and services would face the shift to hybrid post-quantum cryptography about two years earlier than previously planned, according to the company&\#x27;s stated target.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/microsoft-speeds-up-post-quantum-encryption-overhaul-reuters">Microsoft speeds post - quantum crypto overhaul</a></li>
<li>Microsoft accelerates post-quantum cryptography readiness to 2027 after NSA warning</li>
<li>AI-Accelerated Cryptographic Risk | Microsoft Trust Center</li>

</ul>
</details>

**Tags**: `#Microsoft`, `#post-quantum cryptography`, `#cybersecurity`, `#technology policy`

---

<a id="item-finance-news-3"></a>
### [Ondo Token Falls 14% After Delaware Ruling in Control Fight](https://www.theblock.co/news/ecosystems/2026-12-20-late-ondo-founders-mother-wins-delaware-ruling-in-fight-for-control-of-tokenization-firm-wsj-456249) ⭐️ 4.0/10

Ondo&\#x27;s token fell nearly 14% over 24 hours after a Delaware court ruling favored the late founder&\#x27;s mother in a dispute over control of the tokenization firm, according to the Wall Street Journal. The report does not detail the ruling&\#x27;s terms or the size of the stake at issue.

rss · The Block \(加密市场\) · Dec 20, 21:48

**「Background」** A Delaware court ruled Friday that Kathleen Allman, mother of late Ondo Finance founder Nathan Allman, validly appointed herself CEO, according to WSJ reports.

<details><summary>References</summary>
<ul>
<li>ONDO drops 14% as late founder&#x27;s mother wins Delaware ruling in fight for control of tokenization firm: WSJ | The Block</li>
<li>Delaware Court Rules Kathleen Allman Validly Became Ondo CEO, WSJ Reports | KuCoin</li>

</ul>
</details>

**Tags**: `#crypto`, `#tokenization`, `#legal dispute`, `#corporate governance`, `#market reaction`

---

<a id="item-finance-news-4"></a>
### [Attacker mints fake DOGE on doge.gay bridge, takes about $5 million](https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245) ⭐️ 4.0/10

An attacker reportedly minted an enormous quantity of unbacked DOGE on the doge.gay bridge and extracted about $5 million, according to The Block. The exploit is described as part of a recent string of bridge attacks in which attackers mint huge amounts of unbacked tokens and sell them for real crypto.

rss · The Block \(加密市场\) · Dec 20, 21:13

**「Background」** The doge.gay bridge is a third-party service that moves Dogecoin between blockchains, and the reported exploit follows a recent string of bridge attacks in which attackers minted large amounts of unbacked tokens and sold them for real crypto.

<details><summary>References</summary>
<ul>
<li><a href="https://thecurrencyanalytics.com/altcoins/doge-gay-bridge-exploit-septillion-fake-doge-minted-315678">Attacker Mints Septillions of Fake DOGE via doge.gay Bridge ...</a></li>

</ul>
</details>

**Tags**: `#crypto exploit`, `#DeFi bridges`, `#DOGE`, `#token minting`, `#cybersecurity`

---

<a id="item-finance-news-5"></a>
### [Bitcoin developers split over competing quantum-resistance proposals](https://www.theblock.co/news/ecosystems/2026-12-20-bitcoin-developers-clash-over-hashstone-quantum-upgrade-as-waystone-co-author-warns-of-systemic-risk-456236) ⭐️ 4.0/10

Bitcoin developers are reportedly divided between two competing proposals to protect new wallets from advances in quantum computing, with a co-author of the Waystone proposal warning of “systemic risk.” The report gives no technical details, timelines, or evidence for that warning.

rss · The Block \(加密市场\) · Dec 20, 18:12

**「Background」** Bitcoin Core developer Pieter Wuille, a co-author of the Waystone proposal, warned that letting holders on a large scale keep relying solely on Bitcoin&\#x27;s existing cryptography in new addresses could create &quot;systemic risk,&quot; according to The Block.

<details><summary>References</summary>
<ul>
<li>Bitcoin developers clash over Hashstone quantum upgrade as Waystone co-author warns of &#x27;systemic risk&#x27; | The Block</li>
<li>Bitcoin Developer James O&#x27;Beirne Proposes Hashstone Post-Quantum Plan as Waystone Co-Author Warns of &#x27;Systemic Risk&#x27; | PANews English</li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#quantum computing`, `#cryptocurrency security`, `#developer governance`

---

<a id="item-finance-news-6"></a>
### [Senate Confirms Trump&\#x27;s SEC and CFTC Commissioner Picks](https://www.theblock.co/news/regulation/2026-12-20-senate-confirms-sec-cftc-commissioners-crypto-prediction-markets-oversight-looms-451179) ⭐️ 4.0/10

The full Senate voted on Sunday morning to confirm President Trump&\#x27;s picks for commissioner seats at the SEC and CFTC, a step that may shape future oversight of crypto and prediction markets. The source gives no names, vote counts, or details on the nominees&\#x27; policy positions.

rss · The Block \(加密市场\) · Dec 20, 14:53

**「Background」** The Senate&\#x27;s Sunday vote finalized the confirmation of President Trump&\#x27;s picks for commissioner seats at the SEC and CFTC, the two agencies that oversee securities and derivatives markets, including crypto and prediction markets.

**「Who is affected」** The confirmations could affect crypto firms and prediction-market operators, since the CFTC is expected to take a broader role in regulating both areas, according to The Block. The source does not detail the new commissioners&\#x27; policy positions, so the practical effect remains unclear.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2026-12-20-senate-confirms-sec-cftc-commissioners-crypto-prediction-markets-oversight-looms-451179">Senate confirms SEC and CFTC commissioners as... | The Block</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-20-senate-confirms-sec-cftc-commissioners-crypto-prediction-markets-oversight-looms-451179">Senate confirms SEC and CFTC commissioners as crypto ...</a></li>

</ul>
</details>

**Tags**: `#SEC`, `#CFTC`, `#crypto regulation`, `#prediction markets`, `#US policy`

---

<a id="item-finance-news-7"></a>
### [Microsoft CEO warns AI advances may raise cybersecurity costs](https://cointelegraph.com/news/microsoft-ceo-warns-ai-risks-tipping-the-scales-in-favor-of-hackers?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Microsoft CEO Satya Nadella warned that businesses could be forced to spend more on cybersecurity each time an AI lab releases a more powerful model.

rss · Cointelegraph \(加密市场\) · Dec 21, 01:32

**「Background」** The warning was reported by Cointelegraph without figures, a specific event, or details of any policy or product change.

**Tags**: `#AI`, `#cybersecurity`, `#Microsoft`, `#corporate commentary`

---

<a id="item-finance-news-8"></a>
### [Opinion piece warns leaked Bitcoin data can expose holders to violent crime](https://cointelegraph.com/opinion/how-the-fight-against-financial-crime-is-helping-criminals?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

A Cointelegraph opinion article argues that a leaked Bitcoin address and balance can make a holder a target for violent crime, and calls on UK tax officials to explain how they address that risk. The piece cites no figures, named officials, dates, or documented incidents.

rss · Cointelegraph \(加密市场\) · Dec 20, 14:00

**「Background」** Bitcoin addresses are public identifiers on the blockchain, so anyone who links an address to a person can see that person&\#x27;s balance and transaction history.

**Tags**: `#cryptocurrency`, `#financial crime`, `#privacy`, `#UK tax policy`, `#opinion`

---

<a id="item-finance-news-9"></a>
### [Ethereum wallets should be quantum-safe without moving funds in 2027](https://cointelegraph.com/news/ethereum-wallets-should-be-quantum-safe-without-moving-funds-in-2027?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Cointelegraph reports that Ethereum developers have scheduled two upgrades for the Hegótá fork next year and that wallets should be quantum-safe without moving funds by 2027, though the item gives no supporting detail.

rss · Cointelegraph \(加密市场\) · Dec 20, 09:05

**「Background」** The report cites BSCN as saying the two Hegótá upgrades would let upgraded wallets permanently disable their old keys, and a separate report says Ethereum developers launched the first joint test network for the fork on December 14, covering account migration and post-quantum key registration.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/ethereum-wallets-should-be-quantum-safe-without-moving-funds-in-2027">Ethereum wallets should be quantum safe</a></li>
<li><a href="https://forklog.com/en/ethereum-developers-warn-of-risks-in-transitioning-to-post-quantum-wallets/">Ethereum Developers Warn of Risks in Transitioning to Post- Quantum ...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#quantum security`, `#crypto wallets`, `#protocol upgrade`

---

<a id="item-finance-news-10"></a>
### [Report claims Korean crypto investors near retirement feel quantum anxiety](https://cointelegraph.com/news/korean-investors-feeling-quantum-anxiety-as-they-near-retirement-report?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

A brief report claims Korean crypto investors nearing retirement are anxious about quantum computing, noting that investors aged 40 and older account for roughly 80% of Korean crypto holdings. The item names no report, methodology, or supporting figures for either claim.

rss · Cointelegraph \(加密市场\) · Dec 20, 07:43

**「Background」** The report, attributed to The Korea Times, says investors aged 40 and older hold about 80% of Korean crypto holdings and are experiencing &quot;quantum anxiety&quot; amid a sharp market downturn.

<details><summary>References</summary>
<ul>
<li><a href="https://www.htx.com/pt-pt/news/korean-crypto-investors-feeling-quantum-anxiety-as-they-near-nyxDvxRz/">Korean crypto investors feeling quantum anxiety as they near...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#South Korea`, `#retirement`, `#quantum computing`, `#retail investors`

---

<a id="item-finance-news-11"></a>
### [Cointelegraph Teases 2026 Crypto Year-in-Review](https://cointelegraph.com/magazine/hodlers-digest-2026-ai-apocalypse-bitcoin-cycle-vindicated-trump-trumps-everything?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph has published a teaser for its Hodler’s Digest 2026 year-in-review, framing the year as one of &quot;high expectations and broken dreams&quot; for the Bitcoin and crypto industry, which it says is &quot;now fighting for its very existence.&quot; The teaser gives no figures, specific events, or comparisons.

rss · Cointelegraph \(加密市场\) · Dec 20, 19:00

**「Background」** Hodler’s Digest is Cointelegraph’s recurring weekly roundup of crypto news, and this edition is presented as a year-end retrospective.

**Tags**: `#crypto`, `#bitcoin`, `#year-in-review`, `#editorial teaser`

---

<a id="item-finance-news-12"></a>
### [Cointelegraph Crypto Roundup Teaser Contains No News Details](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 0.0/10

Cointelegraph published a daily crypto roundup teaser promising coverage of Bitcoin price, blockchain, DeFi, Web3 and crypto regulation, but the item contains no specific developments, figures or events.

rss · Cointelegraph \(加密市场\) · Dec 20, 12:15

**「Background」** The item is a generic promotional blurb for a recurring daily news feature rather than a report on any particular market or regulatory event.

**Tags**: `#crypto`, `#bitcoin`, `#blockchain`, `#regulation`, `#no-substance`

---