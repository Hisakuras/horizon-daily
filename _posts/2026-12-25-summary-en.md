---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 94 items, 23 important content pieces were selected

---

**Technology News**
1. [Backdoor reported in upstream anacron versions 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Researcher details zero-click AirDrop chain from TLS bug](#item-tech-news-2) ⭐️ 8.0/10
3. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-3) ⭐️ 7.0/10
4. [Jensen Huang says Nvidia will become a frontier AI model company](#item-tech-news-4) ⭐️ 7.0/10
5. [Tencent Hunyuan Releases and Open-Sources Hy4.1 Flash](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Sberbank Launches Bitcoin and Ether Trading in Its App](#item-finance-news-1) ⭐️ 6.0/10
2. [US Treasury finalizes rules for state oversight of stablecoins](#item-finance-news-2) ⭐️ 5.0/10
3. [Bank of Korea survey: most Korean banks and brokers eye stablecoin deals](#item-finance-news-3) ⭐️ 4.0/10
4. [Crypto 2026 Year in Review: Five Charts, No Figures](#item-finance-news-4) ⭐️ 4.0/10
5. [SEC Staff Opens Path for Dual Traditional and Tokenized ETF Shares](#item-finance-news-5) ⭐️ 4.0/10
6. [Ondo Finance and Mizuho affiliate to explore tokenizing Japanese ETFs](#item-finance-news-6) ⭐️ 4.0/10
7. [Butter Network warns users to revoke token approvals after $3.2 million exploit](#item-finance-news-7) ⭐️ 3.0/10
8. [Bitcoin nears $50K as global tensions ease, but Christmas rally faces risks](#item-finance-news-8) ⭐️ 3.0/10
9. [Bitcoin and Asian Stocks Rise After US-China Trade Truce Extension](#item-finance-news-9) ⭐️ 3.0/10
10. [Singapore and Hong Kong lead Asia&\#x27;s tokenization push in 2026](#item-finance-news-10) ⭐️ 3.0/10
11. [Solana Year-End Recap Cites Major Upgrade and Western Union Partnership](#item-finance-news-11) ⭐️ 3.0/10
12. [Cointelegraph Teaser Cites Over $9 Billion in Crypto Stolen This Year](#item-finance-news-12) ⭐️ 2.0/10
13. [Danny Ryan: AI advances push banks to speed up quantum-security upgrades](#item-finance-news-13) ⭐️ 2.0/10
14. [Report says XRP and SOL lead altcoin ETF flows in 2026](#item-finance-news-14) ⭐️ 2.0/10
15. [Asia’s Crypto Regulation Said to Mature in 2026, With Stablecoins in Focus](#item-finance-news-15) ⭐️ 2.0/10
16. [Cointelegraph publishes daily crypto roundup teaser](#item-finance-news-16) ⭐️ 1.0/10
17. [Decrypt Names Its Favorite AI Models of 2026](#item-finance-news-17) ⭐️ 1.0/10
18. [Decrypt Roundup Recaps 2026&\#x27;s Oddest Crypto and Tech Moments](#item-finance-news-18) ⭐️ 1.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor reported in upstream anacron versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

An oss-security report describes a backdoor introduced into upstream anacron affecting versions 2.3-46 through 2.3-53. Commenters note that Debian stable is unaffected because trixie ships only 2.3-43, while Ubuntu 26.10 and Kali Linux did ship the affected package. The report is a mailing-list disclosure rather than a full technical write-up, and the comments describe the payload as read from /tmp, implying an attacker would need local file-write access.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-like scheduler that runs periodic jobs on systems that are not continuously powered on. The oss-security report says the backdoor was found during an audit of Debian packages and affects upstream versions 2.3-46 through 2.3-53, allowing an attacker to run a 4KB payload matching a specific SHA-256 hash as root.

**「Impact」** Debian users on stable releases are unaffected, but anyone running Debian testing or sid, Ubuntu 26.10, or Kali Linux should check their installed anacron version and treat the package as suspect. One commenter reported that a harmless test payload left a roughly 4300-byte file in /tmp because anacron adds mail headers, so a 4096-byte search would miss it; they suggested grepping /tmp/anacron-\* for a specific Message-ID string instead.

**「Community discussion」** Commenters questioned why a large change to an old, stable package was merged at all, with one calling it a possible rubber-stamp review. Others debated the target of the backdoor, noting that anacron is installed by default on desktop and laptop task sets and that the /tmp-based payload suggests a local privilege-escalation goal rather than remote compromise.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [Researcher details zero-click AirDrop chain from TLS bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

A researcher has published a technical write-up of a zero-click AirDrop attack chain that combines a TLS flaw with an iOS PDF viewer exploit, according to the item&\#x27;s analysis summary. The write-up includes mitigation notes, with Lockdown Mode cited as a partial defense: it stops automatic file acceptance and prompts the user first, but the forged sender identity still works, so a request can appear to come from the user&\#x27;s own device or a contact. The summary also notes open questions about three critical iOS exploits the researcher says are being withheld, including a sandbox escape.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** The researcher describes a five-stage chain in which an AirDrop TLS flaw lets a laptop impersonate the phone&\#x27;s owner, causing AirDrop to accept and open a PDF that is then exploited for kernel code execution. Lockdown Mode changes the flow by requiring the user to approve the incoming file, but the forged identity still works, so the request can appear to come from the user&\#x27;s own device or a contact.

**「Impact」** Because Lockdown Mode only forces a prompt rather than blocking the forged identity, users who rely on it should still treat unexpected AirDrop requests as untrusted even when the sender appears to be a known contact or their own device.

**「Community discussion」** Commenters questioned why iOS PDF handling remains so frequently exploitable and whether the viewer should be sandboxed, while another noted that PDF exploits are not unique to iOS but that pairing one with the AirDrop flaw is especially dangerous. A commenter also asked whether the three withheld critical iOS exploits, including a sandbox escape, were disclosed to Apple or are being held back.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to stop selling its smart glasses in the Netherlands, according to Reuters. The ruling turns on the difficulty bystanders face in telling ordinary glasses from Meta glasses and in spotting the recording indicator light, as quoted in the community discussion. The available source material is a truncated excerpt, so the scope of the order, its duration, and any appeal are not established here.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The ruling concerns Meta&\#x27;s camera-equipped smart glasses, which the court found could enable large-scale recording of bystanders. The court&\#x27;s reasoning, as quoted in the discussion, focuses on the burden placed on people who must determine whether ordinary-looking glasses are recording them.

**「Impact」** The order affects Meta&\#x27;s ability to sell the glasses in the Dutch market, and the reasoning cited in discussion suggests the concern extends to how bystanders can identify recording devices in public rather than to the hardware itself.

**「Community discussion」** Commenters debated whether the ruling is consistent with existing surveillance: one argued that storefronts and pocket cameras already film in public, while another cited Dutch criminal provisions \(Art. 139a–b, 441b\) against secretly filming or recording strangers and said such use is already unlawful. A further commenter noted that Luxottica, the eyewear company behind the Ray-Ban brand, was also sued, and that the brand association may drive uptake.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/">Meta ordered to halt sales of smart glasses in the Netherlands</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#smart glasses`, `#regulation`, `#Meta`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [Jensen Huang says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang reportedly said Nvidia will become a frontier AI model company, a strategic shift that would put the chipmaker in direct competition with the AI labs it supplies. He also said Nvidia would retain ownership of its technology across the supply chain and rent rather than sell chips where end-use questions exist, according to the quoted remarks. The report is headline-level and does not detail the model plans, timeline, or how the rental model would work.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Horizon&\#x27;s December 1 digest reported that Nvidia had announced open-weight models, including Nemotron 4 for coding and agents, with Huang back as CEO. The current report goes further, with Huang saying Nvidia will now be a frontier AI model company and will rent rather than sell chips where end-use questions exist.

**「Competitive and deployment implications」** If Nvidia enters frontier model development, it would compete directly with customers such as OpenAI and Anthropic, which the source says are already pursuing their own GPUs and ASICs. For robotics deployments, commenters argue that factory operators may still require on-premise inference hardware for latency, safety, and continuity rather than relying solely on cloud access.

**「Community discussion」** Commenters debated the competitive risk of Nvidia entering model development while selling to OpenAI and Anthropic, with one citing 3dfx&\#x27;s fate and another suggesting the labs may build their own GPUs and ASICs. Others focused on the robotics angle, arguing that factory inference needs on-premise hardware for latency, safety, and continuity, and one argued Nvidia&\#x27;s biggest obstacle is recruiting frontier-model talent.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html">Nvidia announces Nemotron 4 open models with Huang back as CEO</a></li>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI industry`, `#business strategy`, `#hardware`, `#robotics`

---

<a id="item-tech-news-5"></a>
### [Tencent Hunyuan Releases and Open-Sources Hy4.1 Flash](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash on December 24, a 220-billion-parameter mixture-of-experts model that activates 12 billion parameters per token. It accepts image and text input, supports a 1-million-token context, and is priced the same as Hy4 flash. Tencent reports a 74.9% success rate on OSWorld 2.1, a 6.8-percentage-point gain over Hy4 flash, and says the flagship Hy4 was also updated to reduce overthinking and token use at unchanged pricing. These figures are vendor claims from a brief summary, with no independent benchmarks or model card linked.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Hy4.1 flash is the successor to Tencent&\#x27;s Hy4 flash, retaining the same 220B total parameters, roughly 12B active parameters per token, and 1M-token context window while reporting higher OSWorld 2.1 performance at unchanged pricing. Tencent&\#x27;s model card describes it as its most cost-effective Hy model to date, with 64B of the total parameters attributed to Engram parameters.

**「Impact」** Teams evaluating computer-use agents can test the open-sourced weights against the reported OSWorld 2.1 gain, while existing Hy4 flash users face no pricing change.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent - Hunyuan / Hy 4 . 1 - flash · GitHub</a></li>
<li><a href="https://mmlong818.github.io/ai-pulse/articles/tencent-hy41-flash-open-weights.html">Tencent open - sources Hy 4 . 1 Flash for faster agent work — Uncle...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source models`, `#LLM`, `#MoE`, `#computer-use agents`, `#Tencent Hunyuan`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Sberbank Launches Bitcoin and Ether Trading in Its App](https://cointelegraph.com/news/russia-sberbank-bitcoin-trading-live?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Sberbank, Russia&\#x27;s largest bank, has launched Bitcoin and Ether trading in its banking app, after receiving more than 40,000 crypto wallet applications since early December.

rss · Cointelegraph \(加密市场\) · Dec 24, 12:24

**「Background」** Sberbank opened crypto wallets inside its flagship mobile app on November 30, 2026, and later received Bank of Russia approval for exchange and custody registrations ahead of a planned December 1 rollout of Bitcoin, Ether, and USDT trading.

**「Who is affected」** Sberbank customers in Russia can now buy and sell Bitcoin and Ether directly through the bank&\#x27;s app, giving them a regulated route to crypto without a separate exchange account.

<details><summary>References</summary>
<ul>
<li><a href="https://genfinity.io/2026/11/30/sberbank-crypto-wallet-mobile-app-bitcoin-ethereum-usdt/">Sberbank Crypto Wallet Puts Bitcoin , Ethereum, and... - Genfinity</a></li>
<li><a href="https://coinalertnews.com/news/2026/10/13/sberbank-russia-crypto-trading-approval">Sberbank Wins Bank of Russia Approval to Launch Bitcoin and...</a></li>
<li><a href="https://coinalertnews.com/news/2026/10/13/sberbank-russia-crypto-trading-approval">Sberbank Wins Bank of Russia Approval to Launch Bitcoin and...</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#banking`, `#Russia`, `#Sberbank`, `#digital assets`

---

<a id="item-finance-news-2"></a>
### [US Treasury finalizes rules for state oversight of stablecoins](https://cointelegraph.com/news/treasurys-genius-act-rule-stablecoin-issuers-10b-state-oversight?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

The US Treasury has finalized rules allowing eligible state-licensed stablecoin issuers to keep operating for up to 12 months while federal regulators review state regulatory frameworks. The source gives no rule text, eligibility thresholds, effective date, or scope details.

rss · Cointelegraph \(加密市场\) · Dec 24, 10:56

**「Background」** The rule implements the GENIUS Act, which lets stablecoin issuers choose a federal or state regulatory pathway, and is meant to smooth the transition for existing businesses.

<details><summary>References</summary>
<ul>
<li><a href="https://home.treasury.gov/news/press-releases/sb0721/">Treasury Issues GENIUS Act Final Rule Providing Clarity for ...</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#Treasury`, `#regulation`, `#state oversight`, `#crypto`

---

<a id="item-finance-news-3"></a>
### [Bank of Korea survey: most Korean banks and brokers eye stablecoin deals](https://cointelegraph.com/news/over-70-of-surveyed-korean-banks-brokers-eye-stablecoin-deals?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

A Bank of Korea survey reportedly found that more than 70% of surveyed Korean banks and brokers are considering stablecoin deals, and around 40% of respondents plan to increase their equity investments in crypto exchanges. The report does not give the survey&\#x27;s sample size, baseline, or regulatory context, so the figures are forward-looking intentions rather than confirmed deals.

rss · Cointelegraph \(加密市场\) · Dec 24, 04:27

**「Background」** The Bank of Korea&\#x27;s November survey covered 18 banks and 13 major securities firms, asking how South Korea&\#x27;s financial sector is preparing to enter or expand in crypto markets, including custody, exchange investments, tokenized securities and stablecoins.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:0f8f4416a094b:0-over-70-of-surveyed-korean-banks-brokers-eye-stablecoin-deals/">Over 70% of surveyed Korean banks , brokers eye stablecoin deals</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#South Korea`, `#banking`, `#crypto exchanges`, `#survey`

---

<a id="item-finance-news-4"></a>
### [Crypto 2026 Year in Review: Five Charts, No Figures](https://www.theblock.co/news/markets/2026-12-24-the-year-in-data-5-charts-that-show-how-crypto-changed-in-2026-447672) ⭐️ 4.0/10

The Block published a year-in-review piece on 2026 crypto trends, saying it covers five charts on ETF withdrawals, stalled stablecoin growth, prediction market records, and corporate treasuries. The supplied text contains only the headline and a one-line teaser, with no figures, comparisons, or baselines to support those themes.

rss · The Block \(加密市场\) · Dec 24, 20:01

**「Background」** The article is a year-in-review roundup of 2026 crypto trends, including ETF withdrawals, stalled stablecoin growth, prediction market records, and corporate treasuries, but the supplied text contains only a headline and one-line teaser with no figures.

**Tags**: `#crypto`, `#ETFs`, `#stablecoins`, `#prediction markets`, `#corporate treasuries`

---

<a id="item-finance-news-5"></a>
### [SEC Staff Opens Path for Dual Traditional and Tokenized ETF Shares](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-24-one-token-third-of-tokenized-commodities-456598) ⭐️ 4.0/10

SEC staff issued a letter on Dec. 15 reportedly allowing the same security to exist as both a traditional share and a token, with investors able to switch between the two; WisdomTree is cited as the first recipient, letting it offer tokenized and traditional shares inside a single ETF.

rss · The Block \(加密市场\) · Dec 24, 17:00

**「Background」** The Dec. 15 letter was a no-action response from SEC staff to WisdomTree Digital Management&\#x27;s request for its WisdomTree 500 Digital ETF, meaning staff said it would not recommend enforcement action against the proposed fund.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526">SEC.gov | WisdomTree Digital Management, Inc. – Tokenized ...</a></li>
<li><a href="https://www.sec.gov/files/investment/no-action/wisdomtree-digital-management-inc-tokenized-exchange-traded-funds-incoming-letter-121526.pdf">Re: WisdomTree Digital Management, Inc. Tokenized Exchange ...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#SEC regulation`, `#ETFs`, `#digital assets`

---

<a id="item-finance-news-6"></a>
### [Ondo Finance and Mizuho affiliate to explore tokenizing Japanese ETFs](https://www.theblock.co/news/business/2026-12-24-ondo-finance-mizuho-mou-456681) ⭐️ 4.0/10

Ondo Finance and an affiliate of Mizuho have signed an agreement to explore tokenizing Japanese exchange-traded funds, with no deal terms or timeline disclosed. The move follows Ondo&\#x27;s July partnership with SBI Holdings to tokenize Japanese equities through Ondo Global Markets.

rss · The Block \(加密市场\) · Dec 24, 08:25

**「Background」** In July, Ondo Finance and SBI Holdings announced a strategic partnership to tokenize Japanese equities through Ondo Global Markets, with SBI&\#x27;s yen-backed stablecoin used for on-chain settlement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.msn.com/en-us/money/other/ondo-finance-partners-with-sbi-holdings-to-tokenize-japanese-equities/ar-AA283hKu">Ondo Finance partners with SBI Holdings to tokenize Japanese ...</a></li>
<li><a href="https://www.tradingview.com/news/coinpedia:7d49d154c094b:0-sbi-group-partners-with-ondo-to-bring-japanese-real-world-assets-onchain/">SBI Group Partners With Ondo to Bring Japanese Real World Assets...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#Japanese ETFs`, `#Ondo Finance`, `#Mizuho`, `#partnerships`

---

<a id="item-finance-news-7"></a>
### [Butter Network warns users to revoke token approvals after $3.2 million exploit](https://cointelegraph.com/news/butter-network-urges-users-to-revoke-token-approvals-as-exploit-losses-top-3-million?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Butter Network said a smart contract exploit drained an estimated $3.2 million from crypto wallets and urged users to revoke token approvals, which are permissions that let a contract spend a wallet&\#x27;s tokens.

rss · Cointelegraph \(加密市场\) · Dec 24, 17:31

**「Background」** Butter Network is a cross-chain protocol, and blockchain security firm Blockaid estimated the exploit caused nearly $3.2 million in losses, according to Cointelegraph.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:c3b6e33ba094b:0-butter-network-urges-users-to-revoke-token-approvals-as-exploit-losses-top-3-million/">Butter Network urges users to revoke token approvals as exploit ...</a></li>

</ul>
</details>

**Tags**: `#crypto exploit`, `#smart contracts`, `#DeFi security`, `#digital assets`

---

<a id="item-finance-news-8"></a>
### [Bitcoin nears $50K as global tensions ease, but Christmas rally faces risks](https://cointelegraph.com/markets/bitcoin-nears-50k-as-global-tensions-ease-but-christmas-rally-faces-risks?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitcoin climbed as geopolitical tensions eased, though the article warns that lower trading activity over Christmas and weak demand for exchange-traded funds \(ETFs\) could put its recovery at risk.

rss · Cointelegraph \(加密市场\) · Dec 24, 16:26

**「Background」** Bitcoin&\#x27;s rise came as geopolitical tensions eased, but the article notes that lower trading activity over Christmas and weak demand for exchange-traded funds \(ETFs\) could put the recovery at risk.

**「Market impact」** US spot Bitcoin ETFs recorded a net outflow of $2.0 billion in December 2026 through December 22, according to btc-pulse and TFTC data, even as Bitcoin rebounded toward $48,000. That outflow suggests ETF investors were reducing exposure during the price recovery, which the article flags as a risk to the rally.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/markets/bitcoin-nears-50k-as-global-tensions-ease-but-christmas-rally-faces-risks">Bitcoin Recovery Faces Risks Ahead of Christmas Options Expiry</a></li>
<li><a href="https://btc-pulse.com/bitcoin/bitcoin-etf-flows-december-2026/">Bitcoin ETF Flows December 2026: $2B Out, Daily by Fund</a></li>
<li><a href="https://www.tftc.io/bitcoin-etf-flows/december-2026">Bitcoin ETF Flows December 2026: Latest Daily Data · TFTC</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#cryptocurrency markets`, `#ETF demand`, `#geopolitical risk`

---

<a id="item-finance-news-9"></a>
### [Bitcoin and Asian Stocks Rise After US-China Trade Truce Extension](https://cointelegraph.com/markets/bitcoin-asian-stocks-christmas-cheer-us-china-trade-truce?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitcoin and Asian equities edged higher after the US and China extended their trade truce by six months, easing fears of another round of tariff hikes.

rss · Cointelegraph \(加密市场\) · Dec 24, 09:08

**「Background」** The extension follows the Busan trade agreement, which keeps tariffs low and eases export restrictions; the truce now runs until July 10, 2027, according to Reuters and CNBC.

**「Market impact」** The truce extension lifted sentiment across Asian equities and crypto, with Bitcoin rising 0.9% to $47,595 over the 24 hours to 7:00 a.m. UTC Thursday, trimming its monthly loss to just over 21%, according to TradingView.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/us-china-agree-6-month-extension-busan-trade-pact-2026-12-23/">US, China agree to extend trade truce for six months despite ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/23/trump-china-trade-truce-extension-bessent-greer.html">Trump’s U.S.-China trade truce extended by six months ...</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another six months</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:4a3fcec9b094b:0-bitcoin-asian-stocks-find-christmas-cheer-in-us-china-trade-truce/">Bitcoin , Asian stocks find Christmas cheer in US - China trade truce</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#Bitcoin`, `#Asian equities`, `#tariffs`

---

<a id="item-finance-news-10"></a>
### [Singapore and Hong Kong lead Asia&\#x27;s tokenization push in 2026](https://www.theblock.co/news/regulation/2026-12-24-asias-tokenization-push-2026-455761) ⭐️ 3.0/10

A brief report says Singapore and Hong Kong led Asia&\#x27;s efforts in 2026 to tokenize real-world assets and build supporting infrastructure, but it gives no figures, named projects, or regulatory actions to show how large or broad that push was.

rss · The Block \(加密市场\) · Dec 25, 02:01

**「Background」** Singapore’s Project Guardian is a joint effort by policymakers and the financial industry to improve market liquidity and efficiency through asset tokenization, while Hong Kong’s HKMA launched the Ensemble TX pilot in November 2025 to test real-value transactions involving tokenized deposits and digital assets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mas.gov.sg/schemes-and-initiatives/project-guardian">GUARDIAN - Monetary Authority of Singapore</a></li>
<li><a href="https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251113-3/">Hong Kong Monetary Authority - HKMA announces the new phase ...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#Singapore`, `#Hong Kong`, `#digital assets`, `#regulation`

---

<a id="item-finance-news-11"></a>
### [Solana Year-End Recap Cites Major Upgrade and Western Union Partnership](https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market) ⭐️ 3.0/10

A Decrypt year-end recap says Solana completed the largest upgrade in its history and gained Western Union as a partner, while the price of SOL fell along with the broader market. The item gives no figures, dates, or details on the upgrade or the partnership, so the financial significance cannot be assessed.

rss · Decrypt \(加密市场\) · Dec 24, 14:01

**「Background」** In May 2026, Western Union announced USDPT, a U.S. dollar-denominated payment stablecoin built on Solana and issued by Anchorage Digital Bank, which the company described as the first federally regulated crypto bank in the United States.

<details><summary>References</summary>
<ul>
<li><a href="https://ir.westernunion.com/news/archived-press-releases/press-release-details/2026/Western-Union-Launches-USDPT-on-Solana-Advancing-Regulated-Digital-Infrastructure-for-Global-Payments/default.aspx">Western Union Launches USDPT on Solana Advancing Regulated ...</a></li>

</ul>
</details>

**Tags**: `#Solana`, `#crypto markets`, `#blockchain upgrades`, `#partnerships`

---

<a id="item-finance-news-12"></a>
### [Cointelegraph Teaser Cites Over $9 Billion in Crypto Stolen This Year](https://cointelegraph.com/magazine/6-of-the-biggest-crypto-security-questions-this-year?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Cointelegraph magazine published a teaser for an article asking security experts about crypto security heading into 2027, stating that over $9 billion in crypto was stolen this year. The teaser gives no source, named incidents, or comparison baseline for the figure.

rss · Cointelegraph \(加密市场\) · Dec 25, 01:49

**「Background」** Chainalysis reported that $2.2 billion in crypto was stolen in 2024, up about 21% from 2023, with hacking incidents rising from 282 to 303.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chainalysis.com/blog/crypto-hacking-stolen-funds-2025/">$2.2 Billion Stolen in Crypto in 2024 but Hacked Volumes Stagnate</a></li>

</ul>
</details>

**Tags**: `#crypto security`, `#crypto theft`, `#digital assets`, `#listicle teaser`

---

<a id="item-finance-news-13"></a>
### [Danny Ryan: AI advances push banks to speed up quantum-security upgrades](https://cointelegraph.com/magazine/ai-advances-banks-quantum-security-plans-2027-fast-track-danny-ryan?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Etherealize co-founder Danny Ryan is reported as saying that advances in AI are pushing banks to upgrade their security systems years earlier than expected, though the report gives no named banks, timelines, or supporting figures.

rss · Cointelegraph \(加密市场\) · Dec 24, 18:00

**「Background」** Danny Ryan, co-founder of Etherealize, said in a Cointelegraph interview that banks are identifying vulnerable systems and prioritizing quantum-resistant upgrades in 2027, moving ahead of a G7 roadmap that targeted 2030–2032, according to reports of the interview.

<details><summary>References</summary>
<ul>
<li><a href="https://www.htx.com/ur-pk/news/ai-advances-put-banks-quantum-security-plans-on-a-2027-fast-v5pZ4qba/">AI advances put banks’ quantum security plans on a 2027 fast ...</a></li>

</ul>
</details>

**Tags**: `#quantum security`, `#banking`, `#AI`, `#opinion`, `#unsupported claim`

---

<a id="item-finance-news-14"></a>
### [Report says XRP and SOL lead altcoin ETF flows in 2026](https://www.theblock.co/news/markets/2026-12-24-xrp-sol-dominate-altcoin-etf-flows-2026-zec-hype-emerge-new-contenders-448117) ⭐️ 2.0/10

A brief report claims that newer altcoin exchange-traded funds are seeing strong investor demand despite their shorter trading histories, with XRP and SOL leading flows in 2026 and ZEC and HYPE emerging as new contenders. The item provides no flow figures, comparison baselines, or named sources to support the claim.

rss · The Block \(加密市场\) · Dec 24, 17:01

**「Background」** Spot XRP and Solana ETFs have collectively attracted net inflows of roughly $1.76 billion and $1.4 billion since launch, respectively, with XRP ETFs taking in about $615 million in 2026, according to a report citing The Block.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/xrp-sol-lead-2026-altcoin-etf-inflows-zec-hype-emerge-as-new-contenders">XRP, SOL Lead 2026 Altcoin ETF Inflows, ZEC, HYPE Emerge as ...</a></li>
<li><a href="https://www.gate.com/news/detail/xrp-and-sol-dominate-2026-altcoin-etf-inflows-zec-and-hype-emerge-as-26478219">XRP and SOL Dominate 2026 Altcoin ETF Inflows, ZEC and HYPE ...</a></li>

</ul>
</details>

**Tags**: `#crypto ETFs`, `#altcoins`, `#XRP`, `#Solana`, `#fund flows`

---

<a id="item-finance-news-15"></a>
### [Asia’s Crypto Regulation Said to Mature in 2026, With Stablecoins in Focus](https://www.theblock.co/news/regulation/2026-12-24-asias-crypto-regulation-enters-new-phase-of-maturity-in-2026-as-stablecoins-take-center-stage-455121) ⭐️ 2.0/10

Unnamed experts cited by The Block said regulatory progress in major Asian markets helped pave the way for broader institutional adoption of crypto, with stablecoins expected to take center stage in 2026. The report gives no specific jurisdictions, rules, dates, or figures to support the claim.

rss · The Block \(加密市场\) · Dec 24, 14:01

**「Background」** Stablecoins are cryptocurrencies designed to hold a steady value against a specified asset, pool, or basket of assets, according to Wikipedia. The source item gives no specific jurisdictions, rules, or dates behind its claim that Asian regulatory progress enabled institutional adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Stablecoin">Stablecoin - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#stablecoins`, `#Asia`, `#institutional adoption`

---

<a id="item-finance-news-16"></a>
### [Cointelegraph publishes daily crypto roundup teaser](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph published a teaser for its daily crypto roundup, saying it covers trends and events affecting Bitcoin, blockchain, DeFi, Web3 and crypto regulation. The supplied text contains no specific events, figures or market data.

rss · Cointelegraph \(加密市场\) · Dec 24, 13:25

**「Background」** The item is a recurring roundup format that points readers to coverage of daily crypto developments rather than reporting a single news event.

**Tags**: `#crypto`, `#bitcoin`, `#defi`, `#crypto regulation`, `#content teaser`

---

<a id="item-finance-news-17"></a>
### [Decrypt Names Its Favorite AI Models of 2026](https://decrypt.co/385403/best-ai-large-language-models-2026) ⭐️ 1.0/10

Decrypt published a roundup of its favorite large language models for 2026, covering uses from building apps with natural language to writing fiction and running autonomous agents, and including affordable and uncensored alternatives to the industry giants. The piece is a subjective listicle and contains no financial figures, company results, or policy changes.

rss · Decrypt \(加密市场\) · Dec 24, 18:01

**「Background」** Large language models are AI systems trained on text to generate and work with language, and they are now offered by a range of providers at different prices and with different content restrictions.

**Tags**: `#AI models`, `#product roundup`, `#technology`, `#consumer software`

---

<a id="item-finance-news-18"></a>
### [Decrypt Roundup Recaps 2026&\#x27;s Oddest Crypto and Tech Moments](https://decrypt.co/385282/top-10-wtf-moments-crypto-tech-2026) ⭐️ 1.0/10

Decrypt published a year-in-review roundup of what it calls the top 10 &quot;WTF moments&quot; in crypto and tech for 2026, citing an international affair scandal that shook Wall Street, AI agents finding religion, and a $43 billion Bitcoin giveaway. The teaser gives no dates, sources, or further detail on any of the items.

rss · Decrypt \(加密市场\) · Dec 24, 16:01

**「Background」** The piece is a listicle teaser rather than a news report, so the events it names cannot be verified from the text alone.

**Tags**: `#crypto`, `#technology`, `#listicle`, `#year-in-review`, `#noise`

---