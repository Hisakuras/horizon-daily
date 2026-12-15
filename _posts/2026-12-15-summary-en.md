---
layout: default
title: "Horizon Summary: 2026-12-15 (EN)"
date: 2026-12-15
lang: en
---

> From 138 items, 25 important content pieces were selected

---

**Technology News**
1. [Engineer cuts GTA Online loading times by 70%](#item-tech-news-1) ⭐️ 8.0/10
2. [Oxide RFD adapts technical review to LLM-assisted coding](#item-tech-news-2) ⭐️ 7.0/10
3. [IBM Research Details Robust, Domain-Adapted Tabular Foundation Models](#item-tech-news-3) ⭐️ 7.0/10
4. [Nvidia reportedly pauses China shipments of four export-compliant AI chips](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Bank of England keeps £40 billion cap in final UK stablecoin framework](#item-finance-news-1) ⭐️ 7.0/10
2. [24 US states sue to block CFTC prediction market rule](#item-finance-news-2) ⭐️ 6.0/10
3. [Massachusetts top court upholds ban on Kalshi sports contracts](#item-finance-news-3) ⭐️ 6.0/10
4. [US bank regulator opens stablecoin licensing ahead of GENIUS Act deadline](#item-finance-news-4) ⭐️ 6.0/10
5. [Coinbase launches U.S. stock perpetual futures on 57 listings](#item-finance-news-5) ⭐️ 6.0/10
6. [Ledger Ties Bitcoin Taproot Key Flaw to Randomness Bug in Eight Apps](#item-finance-news-6) ⭐️ 6.0/10
7. [Hong Kong&\#x27;s wholesale CBDC payment system to support after-hours derivatives trading](#item-finance-news-7) ⭐️ 5.0/10
8. [Euroclear and French Central Bank Launch Tokenized Commercial Paper Infrastructure](#item-finance-news-8) ⭐️ 5.0/10
9. [EU regulator urges crypto users to avoid unauthorized providers](#item-finance-news-9) ⭐️ 5.0/10
10. [CertiK: Crypto theft losses hit $9.6B in 2026, up 149%](#item-finance-news-10) ⭐️ 5.0/10
11. [US disrupts Akira ransomware network, seizes $3 million in USDT](#item-finance-news-11) ⭐️ 5.0/10
12. [Chainlink brings real-time NYSE stock and ETF data to 70+ blockchains](#item-finance-news-12) ⭐️ 5.0/10
13. [Ethereum staking exit queue tops 1.45 million ETH after selloff](#item-finance-news-13) ⭐️ 5.0/10
14. [AI-Assisted Hackers Breach NASA and U.S. Agencies via Microsoft Flaw](#item-finance-news-14) ⭐️ 5.0/10
15. [Trezor reports more customer data leaked via vendor Skladon](#item-finance-news-15) ⭐️ 4.0/10
16. [Etherscan Discloses Server Breach Tied to Microsoft Vulnerabilities](#item-finance-news-16) ⭐️ 4.0/10
17. [Drift’s $150M recovery plan falls apart as successor exchange shuts down](#item-finance-news-17) ⭐️ 4.0/10
18. [K33: 60.7% of Bitcoin Supply Held at a Loss, Highest Since 2015](#item-finance-news-18) ⭐️ 4.0/10
19. [RedStone and Securitize Test Post-Quantum Signatures for Tokenized Fund Data on Ethereum](#item-finance-news-19) ⭐️ 4.0/10

**Technology Blog**
1. [Charge Limits Can Slow Lithium-Ion Battery Aging](#item-tech-blog-1) ⭐️ 5.0/10
2. [What a Personal Training Certification Is Really Worth](#item-tech-blog-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Engineer cuts GTA Online loading times by 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 8.0/10

An engineer&\#x27;s profiling investigation identified a major loading-time bottleneck in GTA Online and fixed it, cutting load times by roughly 70%. The write-up documents the root-cause analysis and the measured improvement.

hackernews · ohy · Dec 14, 18:00 · [Discussion](https://news.ycombinator.com/item?id=50893962)

**「Background」** GTA Online&\#x27;s long startup had been a widely noticed problem, and the investigation traced it to a specific bottleneck rather than general resource limits. The fix targeted that bottleneck directly, which is why the measured reduction was so large.

**「Impact」** The result shows that a single identified bottleneck can account for most of a game&\#x27;s startup delay, making profiling a practical first step before broader optimization work.

**「Community discussion」** Commenters drew a parallel to Guilty Gear Strive, where a reported 127 sequential HTTP requests during server connection contributed to roughly three-minute startup times. Others described similar slow-path problems in their own projects, including a PHP serialization workaround and a long-running performance issue that went unnoticed until it was profiled.

**Tags**: `#performance-optimization`, `#profiling`, `#game-development`, `#debugging`, `#software-engineering`

---

<a id="item-tech-news-2"></a>
### [Oxide RFD adapts technical review to LLM-assisted coding](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 7.0/10

Oxide&\#x27;s RFD 0801 proposes adapting technical review practices to LLM-assisted coding, including shifting human review toward higher levels of abstraction. It specifically argues against LLM-authored code comments, on the grounds that writing prose is a form of self-review and that LLM prose has recognizable tells that make code harder for others to review. The document is a practice write-up rather than a product release, and no source text was available beyond the summary and discussion.

hackernews · steveklabnik · Dec 14, 19:25 · [Discussion](https://news.ycombinator.com/item?id=50895419)

**「Context」** Oxide&\#x27;s RFD 801 is a Request for Discussion, the company&\#x27;s format for proposing and debating engineering practices. The document addresses how technical review should adapt as LLM-assisted coding becomes more common, including the role of human reviewers and the authorship of code comments.

**「Community discussion」** Commenters described similar internal policies: one company uses Greptile to review PRs and skips human review at a 5/5 score except for code-owner-restricted critical modules, while another uses Claude to assess PR risk and requires extra human review only for higher-risk production changes. Oxide engineer bcantrill said the RFD grew out of internal tension at Oxide and asked for other organizations&\#x27; writing on the same questions.

<details><summary>References</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>
<li><a href="https://rfd.shared.oxide.computer/">RFD | Oxide</a></li>

</ul>
</details>

**Tags**: `#code review`, `#LLM-assisted development`, `#software engineering practices`, `#engineering culture`, `#open source`

---

<a id="item-tech-news-3"></a>
### [IBM Research Details Robust, Domain-Adapted Tabular Foundation Models](https://huggingface.co/blog/ibm-research/rad-tfm) ⭐️ 7.0/10

IBM Research published a HuggingFace blog post describing its approach to building robust, domain-adapted tabular foundation models. The post is a technical deep-dive into methodology rather than a product announcement, and the available excerpt contains no concrete results, benchmarks, or release details to confirm performance or availability.

rss · HuggingFace Blog · Dec 15, 15:13

**「Background」** RAD-TFM is presented as a model-agnostic adversarial training pipeline for tabular foundation models. Its approach combines synthetic data generation with alignment to real-world datasets from a given domain, constraining the adversary to produce realistic data.

**「Practical impact」** The supplied source contains no concrete results, benchmarks, or release details, so no specific consequence for users or developers can be established. A third-party paper listing claims that RAD-TFM, applied to TabPFN V2, improves mean normalized AUC by up to 10.8 percentage points across six benchmarks using fewer than 100k samples, but this is an unverified external claim rather than a confirmed result from the source.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.10230">[2611.10230] RAD-TFM: Robust and Domain-Adapted Tabular ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.10230">RAD-TFM: Robust and Domain-Adapted Tabular Foundation Models</a></li>
<li><a href="https://paperswithcode.co/paper/2611.10230">RAD - TFM : Robust and Domain-Adapted Tabular Foundation Models ...</a></li>

</ul>
</details>

**Tags**: `#machine learning`, `#tabular data`, `#foundation models`, `#domain adaptation`, `#research`

---

<a id="item-tech-news-4"></a>
### [Nvidia reportedly pauses China shipments of four export-compliant AI chips](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 7.0/10

Reuters, citing two people familiar with the matter, reports that Nvidia has told Chinese customers it is pausing shipments of four AI chips that comply with US export rules, including the L20, RTX Pro 5000 and RTX Pro 6000D. The sources also said Nvidia canceled a planned small-volume December delivery of the RTX Pro 5500. The reason for the pause and its duration are not known.

telegram · zaihuapd · Dec 15, 06:31

**「Background」** The affected products include the RTX 6000D, which TrendForce reports was launched in mid-2025 as a scaled-down chip tailored to U.S. export restrictions and initially received a lukewarm reception from Chinese tech giants. The reported suspension is notable because these chips were designed to comply with U.S. export controls, and the source does not identify the reason or duration of the pause.

**「Impact」** Chinese customers expecting these chips face delivery uncertainty even though the products are described as compliant with US export controls, and the report gives no timeline for when shipments might resume.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/15/news-nvidia-reportedly-halts-shipments-of-export-compliant-ai-chips-to-china-including-rtx-pro-5000/">[News] NVIDIA Reportedly Halts Shipments of Export-Compliant ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#China`, `#supply chain`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bank of England keeps £40 billion cap in final UK stablecoin framework](https://www.theblock.co/news/regulation/2026-12-15-bank-england-keeps-40-billion-cap-final-uk-stablecoin-framework-455499) ⭐️ 7.0/10

The Bank of England has finalized its UK stablecoin framework, retaining a £40 billion cap on stablecoin issuance alongside strict reserve requirements and redemption obligations.

rss · The Block \(加密市场\) · Dec 15, 15:10

**「Background」** The Bank of England had previously proposed individual holding limits for sterling stablecoins, which its final framework replaces with a £40 billion issuance cap per stablecoin, according to a summary of the rules.

**「Who is affected」** Stablecoin issuers operating in the UK face a binding ceiling on how much they can issue, while holders gain enforceable reserve and redemption protections.

<details><summary>References</summary>
<ul>
<li><a href="https://serrarigroup.com/bank-of-england-stablecoin-rules-set-uk-framework-for-2027/">Bank of England Stablecoin Rules Set UK Framework for 2027</a></li>
<li>Bank of England and Financial Conduct Authority&#x27;s approach to ...</li>
<li>Bank of England drops individual caps in stablecoin rules rethink for 2027</li>

</ul>
</details>

**Tags**: `#stablecoins`, `#Bank of England`, `#UK regulation`, `#crypto policy`, `#reserve requirements`

---

<a id="item-finance-news-2"></a>
### [24 US states sue to block CFTC prediction market rule](https://cointelegraph.com/news/coalition-of-24-us-states-sue-to-block-cftcs-new-prediction-market-rule?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

A coalition of 24 US states is suing to block a new Commodity Futures Trading Commission \(CFTC\) rule on prediction markets, arguing it could let traditional sportsbooks circumvent state gambling laws by moving their offerings into prediction markets.

rss · Cointelegraph \(加密市场\) · Dec 15, 01:43

**「Background」** The lawsuit follows a broader dispute in which several states have argued that prediction markets are gambling sites, with Massachusetts’ high court banning Kalshi from sports trades on Monday and a New Jersey case potentially reaching the Supreme Court.

**「Who is affected」** The lawsuit puts the CFTC&\#x27;s authority over sports-related prediction markets in dispute, leaving sportsbooks and prediction market operators facing uncertainty over whether federal or state gambling rules govern their offerings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.latimes.com/california/story/2026-12-15/players-win-lose-money-how-are-prediction-markets-not-gambling">Players win and lose money. How are prediction markets not...</a></li>
<li><a href="https://www.nytimes.com/2026/12/14/business/sports-betting-states-cftc-prediction-markets.html">States Sue Federal Regulator Over New Prediction Market Rule</a></li>
<li><a href="https://www.cnbc.com/2026/12/14/24-states-challenge-cftcs-prediction-market-rule.html">24 states challenge CFTC&#x27;s prediction market rule - CNBC</a></li>

</ul>
</details>

**Tags**: `#CFTC`, `#prediction markets`, `#gambling regulation`, `#US states`, `#litigation`

---

<a id="item-finance-news-3"></a>
### [Massachusetts top court upholds ban on Kalshi sports contracts](https://cointelegraph.com/news/massachusetts-top-court-upholds-ban-kalshi-sports-contracts?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Massachusetts&\#x27; highest court upheld a ban on Kalshi&\#x27;s sports contracts, a ruling that comes as prediction markets face growing scrutiny over consumer protections, including whether they can offer sports contracts to users under 21.

rss · Cointelegraph \(加密市场\) · Dec 14, 22:29

**「Background」** The ruling affirms a lower court&\#x27;s preliminary injunction that had already blocked Kalshi from offering sports contracts in Massachusetts, according to search results.

**「Who is affected」** Massachusetts residents can no longer buy Kalshi&\#x27;s sports contracts in the state, and the ruling deepens a split among courts over whether states can regulate prediction markets that Kalshi says are federally overseen.

<details><summary>References</summary>
<ul>
<li>The Massachusetts Supreme Judicial Court issues a ruling affirming the ...</li>
<li>Massachusetts court blocks Kalshi from offering sports betting in the state</li>
<li>High court upholds order barring Kalshi sports event contracts</li>
<li>Top Massachusetts court bars Kalshi from allowing sports bets ... - Reuters</li>
<li>First US state bans Kalshi sports prediction trading in landmark ruling</li>
<li>Massachusetts court blocks Kalshi from offering sports betting in the state</li>

</ul>
</details>

**Tags**: `#prediction markets`, `#regulation`, `#Kalshi`, `#consumer protection`, `#Massachusetts`

---

<a id="item-finance-news-4"></a>
### [US bank regulator opens stablecoin licensing ahead of GENIUS Act deadline](https://cointelegraph.com/news/us-regulator-occ-genius-act-stablecoin-licensing-new-rules?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

The Office of the Comptroller of the Currency began accepting federal stablecoin charter applications and temporary waivers on Monday, giving existing issuers about five weeks to file before the GENIUS Act&\#x27;s January 18 compliance deadline.

rss · Cointelegraph \(加密市场\) · Dec 14, 21:51

**「Background」** The OCC finalized its rule implementing the GENIUS Act in October 2026, setting an effective date of January 18, 2027; under that rule, issuers seeking a waiver must have a substantially complete application on file by that date to keep issuing stablecoins in the US.

**「Who is affected」** Existing stablecoin issuers must file for a federal charter and request a temporary waiver alongside their application, with the OCC saying waiver standards require them to already be putting GENIUS Act compliance controls in place.

<details><summary>References</summary>
<ul>
<li><a href="https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html">GENIUS Act Regulations: Final Rule | OCC</a></li>
<li><a href="https://www.skadden.com/insights/publications/2026/10/occ-finalizes-genius-act-rule">OCC Finalizes GENIUS Act Rule: What You Need to Know</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/14/u-s-application-window-opens-for-stablecoin-issuers-and-occ-urges-rapid-action">U.S. application window opens for stablecoin issuers , and OCC ...</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#regulation`, `#OCC`, `#GENIUS Act`, `#crypto policy`

---

<a id="item-finance-news-5"></a>
### [Coinbase launches U.S. stock perpetual futures on 57 listings](https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631) ⭐️ 6.0/10

Coinbase has launched perpetual futures tied to 55 stocks and two exchange-traded funds on its regulated U.S. derivatives platform, with listings including JPMorgan, Visa and Tesla.

rss · The Block \(加密市场\) · Dec 15, 16:00

**「Background」** Coinbase had already launched stock perpetual futures for eligible traders outside the U.S. in March 2026, offering leveraged exposure to U.S. stocks around the clock; the new U.S. listings bring the product to its regulated domestic derivatives platform.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coinbase.com/blog/coinbase-launches-stock-perpetual-futures">Coinbase Launches Stock Perpetual Futures</a></li>

</ul>
</details>

**Tags**: `#crypto derivatives`, `#Coinbase`, `#perpetual futures`, `#equity markets`, `#regulation`

---

<a id="item-finance-news-6"></a>
### [Ledger Ties Bitcoin Taproot Key Flaw to Randomness Bug in Eight Apps](https://decrypt.co/385155/ledger-traces-bitcoin-taproot-key-flaw-to-randomness-bug-affecting-eight-apps) ⭐️ 6.0/10

Ledger said a bias in how its operating system generated random numbers produced predictable values used in digital signatures, potentially letting attackers recover private keys across eight crypto wallet apps. The company did not disclose how many users or funds are affected, or the status of any fix.

rss · Decrypt \(加密市场\) · Dec 15, 15:54

**「Background」** Ledger disclosed the flaw on December 11, 2026, saying a biased randomness routine in its software generated predictable values for the nonces used in Taproot signatures, which could let attackers recover private keys.

**「Who is affected」** Users of the eight affected Ledger apps who have spent Bitcoin from a Taproot account may be exposed, because public signatures could reveal their private keys; reports say affected users should update the app and then move funds to a new account.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cryptobriefing:30875b2ee094b:0-ledger-bitcoin-app-versions-before-2-6-0-can-expose-reused-taproot-keys/">Ledger Bitcoin app versions before 2.6.0 can expose reused Taproot ...</a></li>
<li>Ledger Urges Affected Users to Move Funds as Signing Flaw Risks ...</li>
<li>Ledger SDK Randomness Flaw Exposes Taproot Private Keys in 8 ...</li>
<li>Ledger Bitcoin Vulnerability: Is Your Crypto at Risk? How to Check &amp; Fix It</li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#security vulnerability`, `#hardware wallets`, `#Bitcoin`, `#Ledger`

---

<a id="item-finance-news-7"></a>
### [Hong Kong&\#x27;s wholesale CBDC payment system to support after-hours derivatives trading](https://cointelegraph.com/news/hong-kong-wholesale-cbdc-derivatives-trading?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Hong Kong&\#x27;s new wholesale CBDC payment system is reported to support after-hours derivatives trading, ahead of a planned 75-minute extension to trading sessions in March 2027.

rss · Cointelegraph \(加密市场\) · Dec 15, 13:17

**「Background」** HKEX and the Hong Kong Monetary Authority said in June 2026 they were exploring the use of e-HKD, a wholesale central bank digital currency operating around the clock, for advance margin payments during the after-hours trading session, to strengthen derivatives-market risk management outside regular banking hours.

**「Who is affected」** The pilot targets margin payments in the derivatives market, so clearing participants and brokers settling after-hours trades would be the first users; the source gives no detail on which firms are included or how much volume the system handles.

<details><summary>References</summary>
<ul>
<li><a href="https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/06/20260618-8/">Hong Kong Monetary Authority - HKEX and HKMA Launch Pilot ...</a></li>
<li><a href="https://cryptorank.io/news/feed/7c38d-hong-kong-cbdc-derivatives-settlement-pilot">Hong Kong Exchange and Central Bank Pilot CBDC Settlement for...</a></li>

</ul>
</details>

**Tags**: `#CBDC`, `#Hong Kong`, `#derivatives`, `#market infrastructure`, `#regulation`

---

<a id="item-finance-news-8"></a>
### [Euroclear and French Central Bank Launch Tokenized Commercial Paper Infrastructure](https://cointelegraph.com/news/euroclear-french-central-bank-tokenized-debt?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

France&\#x27;s central bank and Euroclear have launched infrastructure for tokenized commercial paper, with eight issuers expected to join the first wave. The supplied report does not explain the $322 billion market figure or give timing or scale details.

rss · Cointelegraph \(加密市场\) · Dec 15, 11:39

**「Background」** Euroclear is a Belgium-based company that provides clearing and settlement services for securities transactions, as well as custody and servicing of those securities.

**「Who is affected」** The platform is aimed at French and European companies, banks and public bodies that borrow through commercial paper, a short-term debt market with about €310 billion outstanding, according to Spendnode. It could give those issuers a new way to issue and settle short-term debt, though the source gives no details on scale or timing.

<details><summary>References</summary>
<ul>
<li><a href="https://ru.wikipedia.org/wiki/Euroclear">Euroclear — Википедия</a></li>
<li><a href="https://www.spendnode.io/blog/euroclear-pythagore-tokenized-commercial-paper-june-2026/">Euroclear and Banque de France Set 2026 Pilot to Tokenize ...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#central banks`, `#Euroclear`, `#commercial paper`, `#France`

---

<a id="item-finance-news-9"></a>
### [EU regulator urges crypto users to avoid unauthorized providers](https://cointelegraph.com/news/esma-urge-avoid-unauthorized-providers-mica?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

The EU&\#x27;s securities regulator, ESMA, is advising crypto users to check whether their providers are authorized under MiCA, the EU&\#x27;s crypto-asset regulation, or risk losing access to regulatory protections.

rss · Cointelegraph \(加密市场\) · Dec 15, 10:57

**「Background」** MiCA sets EU-wide rules for crypto-asset service providers, and the advisory is a general warning rather than a new rule or enforcement action.

**Tags**: `#crypto regulation`, `#MiCA`, `#EU policy`, `#consumer protection`, `#ESMA`

---

<a id="item-finance-news-10"></a>
### [CertiK: Crypto theft losses hit $9.6B in 2026, up 149%](https://cointelegraph.com/news/crypto-hackers-shatter-theft-records-with-96b-haul-in-2026-certik?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

CertiK reported that crypto security losses rose 149% in 2026 to $9.6 billion, with the Binance hack accounting for two-thirds of the total as wallet compromises surged. Even excluding Binance, CertiK said losses rose by about a third, as attackers targeted the signing systems and devices surrounding the code.

rss · Cointelegraph \(加密市场\) · Dec 15, 09:48

**「Background」** CertiK&\#x27;s annual Hack3D report recorded $9.62 billion lost across 850 incidents from January 1 to December 14, 2026, up 149.3% from $3.86 billion across 799 incidents in 2025, and the Binance hack alone accounted for $6.39 billion, or 66.4% of the total.

**「Who is affected」** Crypto holders and exchanges face a higher risk of losses from compromised wallets and signing devices, which CertiK says drove the surge in thefts.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/385134/crypto-hack-losses-hit-record-9-6b-in-2026-as-binance-heist-dominates-certik">Crypto Hack Losses Hit Record $9.6B in 2026 as Binance Heist ...</a></li>
<li><a href="https://cryptodaily.co.uk/2026/12/certik-finds-crypto-hack-losses-hit-a-record-96-billion-this-year">CertiK Finds Crypto Hack Losses Hit a Record $9.6 Billion ...</a></li>
<li><a href="https://www.bankingnews.gr/kriptonomismata/articles/917188/crypto-thefts-hit-a-record-9-6-billion-dollars-in-2026-as-binance-hack-drives-a-149-surge-in-losses">Crypto thefts hit a record 9.6 billion dollars in 2026 as Binance hack ...</a></li>

</ul>
</details>

**Tags**: `#crypto security`, `#hacks and theft`, `#Binance`, `#CertiK`, `#digital assets`

---

<a id="item-finance-news-11"></a>
### [US disrupts Akira ransomware network, seizes $3 million in USDT](https://cointelegraph.com/news/us-3m-usdt-seizure-crackdown-400m-ransomware-network?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

US authorities disrupted the Akira ransomware network, targeting more than 300 servers and domains and seizing $3 million in USDT through orders issued to Tether, according to Cointelegraph.

rss · Cointelegraph \(加密市场\) · Dec 14, 21:27

**「Background」** Akira is ransomware that emerged in March 2023 and has targeted more than 250 entities, including US energy firm BHI Energy and Stanford University.

**「Impact」** The disruption targets infrastructure used by Akira, a ransomware group that U.S. investigators believe has collected nearly $400 million in ransoms from victims, according to The Record.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Akira_%28ransomware%29">Akira ( ransomware ) - Wikipedia</a></li>
<li><a href="https://therecord.media/akira-ransomware-takedown">International law enforcement maneuver takes down Akira ...</a></li>

</ul>
</details>

**Tags**: `#ransomware`, `#crypto enforcement`, `#stablecoins`, `#cybersecurity`, `#US policy`

---

<a id="item-finance-news-12"></a>
### [Chainlink brings real-time NYSE stock and ETF data to 70+ blockchains](https://www.theblock.co/news/markets/2026-12-15-chainlink-nyse-market-data-datalink-70-blockchains-455390) ⭐️ 5.0/10

Chainlink&\#x27;s DataLink now delivers real-time NYSE quotes and trade data to more than 70 blockchains, which the company says will help price tokenized stocks and ETFs and value collateral.

rss · The Block \(加密市场\) · Dec 15, 13:31

**「Background」** Chainlink already supplies blockchains with off-chain data for smart contracts, and it has partnered with Intercontinental Exchange, the NYSE&\#x27;s parent, to deliver real-time foreign exchange and precious metals prices on-chain.

**「Who this affects」** Businesses issuing or accepting tokenized stocks and ETFs, and lenders using them as collateral, can now draw on NYSE quotes and trade data across more than 70 blockchains, which the source says supports pricing those assets and valuing collateral.

<details><summary>References</summary>
<ul>
<li><a href="https://chain.link/data-feeds">Data Feeds: Off- Chain Data for Smart Contracts | Chainlink</a></li>
<li><a href="https://coinomedia.com/chainlink-ice-partnership/">Chainlink Partners with ICE for Real - Time Market Data</a></li>
<li><a href="https://www.prnewswire.com/news-releases/chainlink-brings-nyses-real-time-data-onchain-for-30-trillion-in-us-stocks-and-etfs-302967174.html">Chainlink Brings NYSE&#x27;s Real-Time Data Onchain for $30 ...</a></li>

</ul>
</details>

**Tags**: `#Chainlink`, `#NYSE`, `#tokenized assets`, `#market data`, `#blockchain infrastructure`

---

<a id="item-finance-news-13"></a>
### [Ethereum staking exit queue tops 1.45 million ETH after selloff](https://www.theblock.co/news/defi/2026-12-15-ethereum-staking-queues-tilt-more-than-4-to-1-toward-exits-after-market-selloff-455432) ⭐️ 5.0/10

Ethereum&\#x27;s staking exit queue stood at 1.45 million ETH on Tuesday, more than four times the amount waiting to enter staking, following a market selloff.

rss · The Block \(加密市场\) · Dec 15, 12:03

**「Background」** The exit backlog has reversed the staking queue seen in October, when more ETH was waiting to enter staking than to leave, according to CoinDesk.

**「Who is affected」** Holders who have requested to unstake face a longer wait, since Ethereum processes roughly 57,600 ETH a day through each queue, so the 1.45 million ETH backlog implies a wait of about 25 days at the current rate.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/tech/2026/12/13/ethereum-s-25-day-staking-wait-has-flipped-from-getting-in-to-getting-out">ETH news: Ethereum &#x27;s 25-day staking wait has flipped from getting in...</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/13/ethereum-s-25-day-staking-wait-has-flipped-from-getting-in-to-getting-out">ETH news: Ethereum &#x27;s 25-day staking wait has flipped from getting in...</a></li>
<li><a href="https://cryptorank.io/news/feed/150f8-ethereum-staking-exit-queue">Ethereum Staking : 1.5 Million ETH Is Now Waiting to Exit</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#crypto staking`, `#on-chain data`, `#market selloff`

---

<a id="item-finance-news-14"></a>
### [AI-Assisted Hackers Breach NASA and U.S. Agencies via Microsoft Flaw](https://decrypt.co/385072/ai-hackers-exploit-microsoft-flaw-breach-nasa-government) ⭐️ 5.0/10

Researchers reportedly uncovered an AI-assisted hacking campaign that breached dozens of U.S. government agencies, including NASA, days after Microsoft released a patch for the vulnerability. The report gives no figures on how many agencies were affected, what data was exposed, or the financial impact.

rss · Decrypt \(加密市场\) · Dec 14, 17:06

**「Background」** The source says the campaign came days after Microsoft released a patch for the flaw, but it does not name the vulnerability or explain how the patch was bypassed.

**「Impact」** The reported campaign gave hackers access to a broad range of government services and systems, but the impact was not immediately clear, according to the Associated Press.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/government-agency-cyberattacks-microsoft-ai-exploitation-328dbee8ec8a46c53768edc0348f1936">Cyberattacks target US government agencies with AI-driven ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Microsoft`, `#U.S. government`, `#AI`, `#vulnerability`

---

<a id="item-finance-news-15"></a>
### [Trezor reports more customer data leaked via vendor Skladon](https://cointelegraph.com/news/trezor-says-more-data-leaked-from-skladon-affecting-114k-customers?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Trezor said additional customer records leaked through its vendor Skladon, affecting 114,000 customers, and urged users to watch for phishing by phone, text, email and post as well as &quot;potential risks to physical security.&quot; The hardware wallet maker disclosed two more sets of leaked records, some dating back to 2021, without detailing what data was involved, the cause, or any remediation.

rss · Cointelegraph \(加密市场\) · Dec 14, 23:39

**「Background」** Trezor first reported the Skladon incident in November, when the shipping partner&\#x27;s breach affected around 27,000 orders, according to Forklog.

**「Who is affected」** The 114,000 affected Trezor customers face a heightened risk of targeted phishing by phone, text, email and post, as well as what the company called “potential risks to physical security,” according to Trezor’s warning.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/data-breach-at-trezors-delivery-partner-affects-over-114000-customers/">Data Breach at Trezor ’s Delivery Partner Affects Over 114 , 000 ...</a></li>

</ul>
</details>

**Tags**: `#data breach`, `#cryptocurrency`, `#cybersecurity`, `#consumer risk`

---

<a id="item-finance-news-16"></a>
### [Etherscan Discloses Server Breach Tied to Microsoft Vulnerabilities](https://cointelegraph.com/news/etherscan-server-breach-linked-microsoft-vulnerabilities?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Etherscan, the Ethereum blockchain explorer, disclosed a server breach linked to Microsoft vulnerabilities and said it is applying security patches and rotating credentials while investigating whether user data was compromised. The disclosure gave no scope, number of affected users, confirmed data loss, or financial impact.

rss · Cointelegraph \(加密市场\) · Dec 14, 20:08

**「Background」** Etherscan said attackers exploited two Microsoft web-infrastructure vulnerabilities to gain access to some of its servers, according to reports citing the disclosure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kriptofoni.com/en/etherscan-security-breach-microsoft-cyberattack/">Etherscan Confirms Security Breach Involving Two Microsoft ...</a></li>
<li><a href="https://en.coinotag.com/etherscan-server-breach-microsoft-vulnerabilities">Etherscan Server Breach Tied to Two Microsoft Vulnerabilities</a></li>
<li><a href="https://tlt.ng/news/etherscan-discloses-server-intrusion-tied-to-microsoft-flaws-fnq4x/">Etherscan discloses server intrusion tied to Microsoft flaws | TLT</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Etherscan`, `#Ethereum`, `#data breach`

---

<a id="item-finance-news-17"></a>
### [Drift’s $150M recovery plan falls apart as successor exchange shuts down](https://cointelegraph.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

The decentralized exchange relaunched as Velocity is shutting down after it failed to generate enough trading revenue to unlock recovery funding from Tether and other partners, undermining Drift’s $150 million recovery plan.

rss · Cointelegraph \(加密市场\) · Dec 14, 18:18

**「Background」** Drift&\#x27;s decentralized exchange was relaunched as Velocity as part of a $150 million recovery plan, but the new exchange is now shutting down after failing to generate enough trading revenue to unlock recovery funding from Tether and other partners.

**「Who is affected」** The shutdown leaves Drift hack victims without the recovery funding the $150 million plan was meant to provide, since Velocity&\#x27;s trading revenue was the condition for unlocking money from Tether and other partners.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down">Velocity DEX Closure Deals Blow to Drift Hack Victims</a></li>
<li><a href="https://cointelegraph.com/news/drifts-recovery-plan-falls-apart-successor-exchange-velocity-shuts-down">Velocity DEX Closure Deals Blow to Drift Hack Victims</a></li>

</ul>
</details>

**Tags**: `#crypto exchange`, `#shutdown`, `#recovery funding`, `#Tether`, `#decentralized finance`

---

<a id="item-finance-news-18"></a>
### [K33: 60.7% of Bitcoin Supply Held at a Loss, Highest Since 2015](https://www.theblock.co/news/markets/2026-12-15-share-bitcoin-supply-held-at-loss-11-year-high-btc-erases-first-weekly-gain-since-october-455632) ⭐️ 4.0/10

K33 reports that 60.7% of bitcoin&\#x27;s circulating supply is now held at a loss, the highest share since 2015, as bitcoin erased its first weekly gain since October.

rss · The Block \(加密市场\) · Dec 15, 16:05

**「Background」** Bitcoin had just snapped a nine-week losing streak with its first weekly gain in 10 weeks before slipping back below $47,000, according to CoinDesk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/tech/2026/12/14/bitcoin-slips-below-usd47-000-after-snapping-a-nine-week-losing-streak">Live updates: Bitcoin slips to $46,000 as promising session for stocks...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#crypto markets`, `#on-chain data`, `#market sentiment`

---

<a id="item-finance-news-19"></a>
### [RedStone and Securitize Test Post-Quantum Signatures for Tokenized Fund Data on Ethereum](https://www.theblock.co/news/defi/2026-12-15-redstone-securitize-test-post-quantum-signatures-for-data-from-blackrocks-buidl-and-other-tokenized-funds-on-ethereum-455426) ⭐️ 4.0/10

RedStone and Securitize are testing post-quantum signatures for tokenized fund data on Ethereum, including data from BlackRock&\#x27;s BUIDL fund. The source describes this as a technical test and gives no figures, timeline, or evidence of adoption.

rss · The Block \(加密市场\) · Dec 15, 13:35

**「Background」** RedStone, a blockchain data provider, said the first post-quantum-signed updates are available on Ethereum&\#x27;s Sepolia testnet, covering net asset values for funds tokenized through Securitize, including BlackRock&\#x27;s BUIDL, Neuberger&\#x27;s HINC, Hamilton Lane&\#x27;s SCOPE and Apollo&\#x27;s ACRED. The signatures use ML-DSA, a scheme designed to withstand attacks from quantum computers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.redstone.finance/blog/securitize-tokenized-funds-get-post-quantum-nav-feeds-from-redstone/">Post-Quantum Oracle Feeds for Securitize Tokenized Funds</a></li>
<li><a href="https://www.kucoin.com/news/flash/redstone-tests-post-quantum-signatures-for-buidl-and-other-fund-data-on-ethereum">RedStone Tests Post-Quantum Signatures for BUIDL and ... - KuCoin</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#Ethereum`, `#BlackRock BUIDL`, `#post-quantum cryptography`, `#digital assets`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Charge Limits Can Slow Lithium-Ion Battery Aging](https://lifehacker.com/tech/the-one-setting-i-change-on-all-my-devices?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · Dec 14, 18:00

**「Background」** Lithium-ion batteries age with use, so phones and laptops lose capacity after a few years. The author argues that a simple charge-limit setting can slow that decline on devices that support it.

**「Solution」** The article explains that battery age is often tracked in charge cycles, where one cycle equals discharging 100% of capacity, regardless of whether that happens in one drop or several partial drains. It also says the final 20% of charge, from 80% to 100%, is harder on the battery because voltages rise in that range, and leaving a device plugged in at 100% keeps it at that higher voltage longer. Charge limits, often set at 80% but sometimes adjustable to 85%, 90%, or 95%, aim to avoid both frequent full charges and long periods at 100%. The author illustrates the cycle-count effect with an iPhone that is recharged whenever it reaches 20%: starting from 100% means an 80% drop, while an 80% cap means a 60% drop. The article is candid that this only helps if total discharge changes; using the same 50% of capacity either way, such as 100% to 50% without a limit or 80% to 30% with one, yields no benefit. The author uses charge limits on a MacBook, a docked Switch 2, and an iPhone that charges overnight or in a car, and notes that some devices offer a temporary top-up to 100% for a long day. Apple&\#x27;s Optimized Battery Charging is presented as an automatic alternative that delays the final charge until it expects you to need it, though the author prefers manual limits for control. The piece also notes that older batteries can cause unexpected shutdowns or prompt the OS to slow the device, and that Apple now gives users a choice after its earlier quiet throttling.

**「Takeaway」** Charge limits cannot stop battery aging, but for people who keep devices for years, capping charge and avoiding long stretches at 100% can slow the decline and keep hardware feeling newer for longer.

**Tags**: `#batteries`, `#lithium-ion`, `#charge-limits`, `#consumer-tech`, `#device-longevity`

---

<a id="item-tech-blog-2"></a>
### [What a Personal Training Certification Is Really Worth](https://lifehacker.com/what-does-it-take-to-become-a-personal-trainer?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · Dec 14, 17:00

**「Background」** Personal training is not a licensed profession, yet gyms and clients often expect a certification, leaving prospective trainers to wonder what the credential actually proves and whether the cost and study time are justified.

**「Solution」** Beth Skwarecki, who earned an ACE certification five years ago, argues that a credential is mainly a credibility signal and an insurance requirement for gyms, not proof of expertise. Widely recognized NCCA-accredited options include ACE, NASM, ACSM, and NSCA, with 2026 study packages ranging from roughly $410 to $1,049; independent trainers also need liability insurance, which she found cost around $200 a year. Her ACE course covered scope of practice, screening clients for medical clearance, goal-setting, muscle anatomy, exercise programming, and basic business matters, and she studied for about six weeks before scoring 98% on a multiple-choice exam that required 70% to pass. Vendor-reported first-time pass rates vary widely—85% for NASM in 2025, 66% for NSCA in 2022, 53% for ACSM in 2025, and 65% for ACE in a 2024 article—and she found third-party study materials outdated after ACE revised its textbook and exam. She notes that BLS puts average trainer and group fitness instructor pay near $22 an hour, or $47,160 a year, and that certification alone leaves newcomers feeling overwhelmed on the job; real competence comes from supervised practice, mentoring, and continuing education.

**「Takeaway」** A personal training certification is a useful minimum credential for getting hired or insured, but it is not a substitute for experience, and becoming a genuinely good trainer requires learning beyond the course.

**Tags**: `#personal-training`, `#certification`, `#fitness-industry`, `#career-advice`, `#first-hand-experience`

---