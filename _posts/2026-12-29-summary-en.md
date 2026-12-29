---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 115 items, 25 important content pieces were selected

---

**Technology News**
1. [Reported Ansible Galaxy registry breach prompts integrity checks](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 ships large fix batch and begins post-quantum response](#item-tech-news-2) ⭐️ 8.0/10
3. [China&\#x27;s First AI Law Draft Submitted for Initial Review](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages project ends maintenance over lack of funding](#item-tech-news-4) ⭐️ 7.0/10
5. [CCC Talk Details Starlink Terminal Security Research and SpaceX Patch](#item-tech-news-5) ⭐️ 7.0/10
6. [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [China Issues Draft AI Safety and Liability Bill](#item-finance-news-1) ⭐️ 7.0/10
2. [Vietnam Grants First Crypto Exchange License to SCEX](#item-finance-news-2) ⭐️ 6.0/10
3. [Mt. Gox-Linked Wallets Move About $1.66 Billion in Bitcoin](#item-finance-news-3) ⭐️ 6.0/10
4. [Aave approves up to $63M to settle Kelp exploit debt on Ethereum](#item-finance-news-4) ⭐️ 5.0/10
5. [Strategy pauses Bitcoin purchases, buys back $243M in STRC shares](#item-finance-news-5) ⭐️ 5.0/10
6. [UK clarifies when 0.5% transfer tax applies to tokenized funds](#item-finance-news-6) ⭐️ 5.0/10
7. [South Korea plans post-quantum cryptography roadmap for finance and crypto](#item-finance-news-7) ⭐️ 5.0/10
8. [Nomura to sell crypto unit Laser Digital to Marex](#item-finance-news-8) ⭐️ 5.0/10
9. [Google Restricts Gemini From Helping Break Encryption](#item-finance-news-9) ⭐️ 5.0/10
10. [Stablecoin Supply Shrank in 2026 as Banks Prepared to Issue Coins](#item-finance-news-10) ⭐️ 5.0/10
11. [Aave Proposal Seeks to Accelerate $477M Leveraged ETH Unwind](#item-finance-news-11) ⭐️ 4.0/10
12. [eCash warns Cashtab wallet breach may have exposed seed phrases](#item-finance-news-12) ⭐️ 4.0/10
13. [GOPAX Partially Resumes Crypto Deposits and Withdrawals After 52-Day Halt](#item-finance-news-13) ⭐️ 4.0/10
14. [Bitcoin Falls Below $48,000 Amid Geopolitical Tensions](#item-finance-news-14) ⭐️ 4.0/10
15. [Bitget Wallet Denies Breach After Fake AI Agent Tools Found](#item-finance-news-15) ⭐️ 3.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Day-0 MoE Diffusion Support](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training](#item-tech-blog-2) ⭐️ 7.0/10
3. [A Detailed Spreadsheet for Tracking New Year’s Resolutions](#item-tech-blog-3) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported Ansible Galaxy registry breach prompts integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported breach of Ansible&\#x27;s official Galaxy registry has prompted guidance for organizations to verify the integrity of collections downloaded since December 7, whether directly or through a mirror or cache. The supplied source text does not include the full technical details of the attack, so the scope and mechanism of the compromise remain unconfirmed here.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry where Ansible users download collections and roles, making it a trusted distribution point in many software supply chains. Lava reported that an attacker exploited a zero-day vulnerability to compromise Galaxy&\#x27;s production infrastructure, with the intrusion dated to December 7, 2026, and the compromise discovered on December 26, 2026.

**「What to check」** Organizations that pulled collections from Galaxy since December 7 should audit what was installed, including versions, paths, and sources, and verify integrity before trusting those artifacts.

**「Community response」** One commenter reposted their guidance on checking which collections and roles are installed, with versions, paths, sources, and dates, to the Ansible forum after an earlier version was lost. Another argued that package manager repositories are currently among the highest-risk targets, while others drew broader comparisons to AI-enabled attacks and self-hosted services.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 ships large fix batch and begins post-quantum response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 is a release with an unusually large number of bug fixes, some with security impact; the project says more changes were committed in the 2.5 months since 10.6 than in all of 2025. The release also represents the project&\#x27;s initial response to growing uncertainty about classical cryptography, especially finite-field and 256-bit-prime elliptic-curve cryptography. The release notes were not available in the supplied source, so the specific fixes and cryptographic changes are not detailed here.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH 10.7 is the project&\#x27;s initial response to growing uncertainty about classical cryptography, particularly finite-field and 256-bit prime-field elliptic-curve cryptography. The release notes say the next release will disable finite-field Diffie-Hellman by default in the client and elliptic-curve Diffie-Hellman below 384 bits in the server, while the project also plans to remove compression support over time.

**「Community discussion」** Commenters welcomed the move away from compression at this layer, with one arguing it had long violated separation of concerns and later acquired cryptographic implications. Others raised practical questions about ECDSA nonce reuse and operational guidance such as VM random-number sources, and asked whether a smaller, modern-only subset of OpenSSH capabilities exists for minimizing attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">www.openssh.org</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#open source`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s First AI Law Draft Submitted for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first draft AI law, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\), was submitted on December 28 for initial review at the 26th session of the 14th NPC Standing Committee. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for sector-specific applications. It calls for a coordination mechanism, a full-lifecycle safety risk prevention system, tiered and classified governance, and a dynamically adaptive regulatory system, and it specifies legal liability for failing to meet safety obligations or causing safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** The draft is described as China&\#x27;s foundational, comprehensive legislation for artificial intelligence, intended to address domestic governance needs and global governance capacity. It has only reached initial review by the NPC Standing Committee, so the reported six-chapter, 81-article framework is a draft rather than enacted law.

**「Impact」** AI system builders and operators in China would face obligations tied to a tiered, classified governance regime and full-lifecycle risk controls, with explicit liability for safety failures. Because the text is only entering initial review, specific obligations and timelines are not yet settled.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="http://www3.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#risk management`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages project ends maintenance over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is no longer maintained because of a lack of funding, according to a mailing-list post discussed on Hacker News. The project supplies the manual pages for Linux system calls, library functions, and related interfaces, so the announcement affects anyone who relies on those pages as reference documentation. No replacement maintainer or funding arrangement was reported in the available material.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project is the upstream collection of manual pages documenting Linux system calls, library interfaces, and related conventions. A commenter notes that Michael Kerrisk maintained the project from 2004 to 2021 before handing it over, and that the successor has now also stepped away.

**「Impact」** Users and developers who depend on man pages for authoritative descriptions of system calls and library behavior now face documentation that will not receive ongoing corrections or updates, and the discussion offers no indication of who, if anyone, will take over maintenance.

**「Community discussion」** Commenters framed the loss as part of a broader sustainability problem for open-source documentation, with one arguing that documentation engineering roles have been hit hard by AI and layoffs, and another describing a large AI-assisted documentation effort as producing useful material mixed with errors and over-explanation that required substantial human guidance. Others recalled the project&\#x27;s long stewardship under Michael Kerrisk from 2004 to 2021 and the value of its clear writing style.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [CCC Talk Details Starlink Terminal Security Research and SpaceX Patch](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A CCC talk documents security research on the Starlink user terminal, including a same-day SpaceX patch and follow-up hardening of the stack. The supplied material is largely event metadata and community commentary rather than the talk&\#x27;s technical substance, so the specific vulnerabilities and exploit details are not established here.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The 40C3 talk describes a full-chain exploit against the Starlink user terminal that, unlike earlier attacks requiring invasive physical access, needs only access to the terminal&\#x27;s local network. According to a summary of the talk, the chain exploited a stack overflow in the terminal&\#x27;s sxtftpd daemon, and the researchers also presented the protections SpaceX had implemented and how they defeated them.

**「Community Discussion」** Commenters praised SpaceX&\#x27;s response, with one saying the company patched the issue the same day, paid $100k, and flew two students to Redmond to harden the stack with PAC, MDWE, and seccomp, contrasting this with typical IoT and router vendors. Another commenter noted that the video at approximately 34:30 describes the report being submitted to SpaceX and the TFTP daemon being fixed on the same calendar day. A separate commenter questioned why the researchers disclosed to SpaceX rather than the Ukrainians.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://pwn.watch/i/starlink-dishy-sxtftpd-remote-takeover-dec-2026">Starlink &#x27;Dishy&#x27; user terminal remote full-chain · pwn.watch</a></li>

</ul>
</details>

**Tags**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#IoT`

---

<a id="item-tech-news-6"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical \(CVSS 9.8\) flaw that lets an attacker create a permanent administrator account without logging in, but only when nginx passes requests to PHP-FPM without first checking whether the requested file exists. No fixed release is available, and proof-of-concept code has been published; the issue is tracked as GHSA-qpc4-4j9q-wc9g and has no CVE number yet. Researchers reproduced the flaw in a lab and identified three configurations that block the attack, and no confirmed exploitation has been reported.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The flaw is tied to how nginx passes requests to PHP-FPM: when nginx forwards a request without first checking that the requested file exists, an unauthenticated attacker can create a permanent administrator account. The advisory, tracked as GHSA-qpc4-4j9q-wc9g, lists Cacti 1.2.0 through 1.2.31 as affected and has no fixed release yet.

**「Impact」** Operators running affected Cacti versions should restrict access to the instance, add a file-existence check to the PHP location block, or set cgi.fix\_pathinfo=0, and should audit existing accounts and SNMP strings for signs of compromise.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

<a id="item-tech-news-7"></a>
### [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that users can now build and preview iOS apps on an iPhone through Codex Cloud without configuring Xcode. Users describe the app they want on desktop or mobile and see a live preview alongside the conversation for iteration. In a demo, the prompt “add a backflip to the iOS game” led the model to edit Tricks.swift and add a Flip button that can be tapped mid-air. The announcement is a brief social-media post with no independent verification, benchmarks, or availability details.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Xcode is Apple&\#x27;s native toolchain for building and previewing iOS apps, and it normally requires a Mac. OpenAI&\#x27;s announcement positions Codex Cloud as an alternative for describing, building, and previewing an iOS app from an iPhone without that local setup, though the source does not specify which tasks still require a Mac.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#iOS development`, `#OpenAI Codex`, `#developer tooling`, `#mobile development`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Issues Draft AI Safety and Liability Bill](https://decrypt.co/385708/china-ai-law-safety-liability-rules) ⭐️ 7.0/10

China has issued an 81-article draft AI bill that would set safety and liability rules covering AI from development through deployment. The draft leaves unresolved how far developers&\#x27; responsibilities extend when someone overseas downloads and modifies a model such as DeepSeek&\#x27;s V4 Pro.

rss · Decrypt \(加密市场\) · Dec 28, 20:29

**「Background」** China has previously issued narrower AI rules, including interim measures for human-like AI interaction services that took effect on July 15, 2026, while officials have said they were drafting a broader AI safety law covering the full AI life cycle.

**「Who could be affected」** If enacted, the rules could expose Chinese AI developers to liability for how their models are used after release, including when someone overseas downloads and modifies a model such as DeepSeek&\#x27;s V4 Pro. The draft leaves that cross-border responsibility unresolved, so the scope of developers&\#x27; exposure remains uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://theovalnews.com/article/china-says-it-is-drafting-ai-safety-law-to-cover-the-whole-life-of-a-m-cad88">China says it is drafting AI safety law to cover the... | The Oval News</a></li>
<li><a href="https://aigovernance.com/news/chinas-anthropomorphic-ai-rules-take-effect-july-2026-setting-new-bar-for-companion-and-interaction-services">China &#x27;s Anthropomorphic AI Rules Take Effect July 2026</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#liability`, `#technology policy`, `#draft legislation`

---

<a id="item-finance-news-2"></a>
### [Vietnam Grants First Crypto Exchange License to SCEX](https://cointelegraph.com/news/vietnam-first-crypto-exchange-license-scex?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Vietnam has approved its first cryptocurrency exchange license, granting it to Sacom Crypto Asset Exchange \(SCEX\), the company announced Monday. Domestic investors could face penalties for trading through unlicensed platforms six months after the license was issued.

rss · Cointelegraph \(加密市场\) · Dec 28, 13:48

**「Background」** Vietnam&\#x27;s Ministry of Finance granted SCEX the country&\#x27;s first crypto exchange license under Resolution 05/2025/NQ-CP, a pilot framework that requires a registered capital of 10 trillion VND \($385 million\), though the exchange&\#x27;s launch date and tradable assets have not been announced.

<details><summary>References</summary>
<ul>
<li><a href="https://news.tuoitre.vn/vietnam-licenses-first-crypto-asset-exchange-103261228200923072.htm">Vietnam licenses first crypto asset exchange</a></li>
<li><a href="https://www.kucoin.com/news/flash/vietnam-issues-first-crypto-exchange-license-to-scex-with-385m-capital">Vietnam Issues First Crypto Exchange License to SCEX with ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#Vietnam`, `#exchange licensing`, `#digital assets`

---

<a id="item-finance-news-3"></a>
### [Mt. Gox-Linked Wallets Move About $1.66 Billion in Bitcoin](https://decrypt.co/385679/mt-gox-wallets-move-billion-bitcoin-nearly-emptying-stash) ⭐️ 6.0/10

Mt. Gox-linked wallets sent about 34,358 BTC, worth roughly $1.66 billion, to new unlabeled addresses late Sunday, according to blockchain analytics firm Arkham. If the coins have left the defunct exchange&\#x27;s control, its bankruptcy estate would be left with just 28.8 BTC.

rss · Decrypt \(加密市场\) · Dec 28, 16:58

**「Background」** Mt. Gox collapsed in 2014 after losing hundreds of thousands of bitcoin, and its bankruptcy estate has since been returning assets to creditors. The report does not confirm whether these coins were distributed to creditors or remain under the estate&\#x27;s control.

**「Why It Matters」** The receiving wallets have since forwarded the bitcoin to other fresh addresses with no prior transaction history, so the destination remains unclear.

**Tags**: `#Bitcoin`, `#Mt. Gox`, `#crypto wallets`, `#bankruptcy estate`, `#on-chain data`

---

<a id="item-finance-news-4"></a>
### [Aave approves up to $63M to settle Kelp exploit debt on Ethereum](https://cointelegraph.com/news/aave-approves-up-to-63m-settle-kelp-exploit-debt-ethereum?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Aave has approved contributing up to $63 million to settle debt tied to a Kelp exploit on Ethereum, according to Cointelegraph. The contribution could reduce Aave&\#x27;s treasury holdings outside its native token, raising questions about funding future growth and token buybacks.

rss · Cointelegraph \(加密市场\) · Dec 28, 20:56

**「Background」** Aave&\#x27;s decentralized autonomous organization voted on Saturday to use treasury funds to help clear bad debt left by April&\#x27;s Kelp DAO exploit on its Ethereum lending market, with the proposal passing 99.18% in favor and authorizing a contribution of up to 39,639 Ether.

**「Impact」** The contribution could shrink Aave&\#x27;s treasury holdings outside its native token, which the source says raises questions about funding future growth and token buybacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:d4db1516c094b:0-aave-approves-up-to-63m-to-settle-kelp-exploit-debt-on-ethereum/">Aave approves up to $ 63 M to settle Kelp exploit debt on Ethereum</a></li>

</ul>
</details>

**Tags**: `#DeFi`, `#Aave`, `#governance`, `#treasury`, `#exploit`

---

<a id="item-finance-news-5"></a>
### [Strategy pauses Bitcoin purchases, buys back $243M in STRC shares](https://cointelegraph.com/news/strategy-skips-bitcoin-buy-243m-strc-repurchase?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Strategy raised $300 million by selling common stock last week, using the proceeds to repurchase $243 million of its STRC preferred shares and add $57.4 million to its cash balance while pausing Bitcoin purchases.

rss · Cointelegraph \(加密市场\) · Dec 28, 14:17

**「Background」** Strategy, the largest corporate holder of Bitcoin, had been buying Bitcoin for seven consecutive weeks before this pause, including a purchase of 500 BTC for about $23.8 million between December 7 and December 13, 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://briefduck.com/en/news/114078/strategy-pauses-bitcoin-purchases-after-seven-week-buying-run">Strategy Pauses Bitcoin Purchases After Seven-Week Buying Run</a></li>
<li><a href="https://www.altcoinbuzz.io/strategy-853500-btc-strc-buyback-december-2026">Strategy Holds 853,500 BTC After $23.8M Bitcoin Purchase</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#corporate financing`, `#share repurchase`, `#equity offering`, `#Strategy`

---

<a id="item-finance-news-6"></a>
### [UK clarifies when 0.5% transfer tax applies to tokenized funds](https://cointelegraph.com/news/uk-tokenized-fund-tax-rules-05-transfer-tax?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

HMRC expects standard tokenized fund transfers to qualify for existing tax relief, provided ownership changes are reflected in official registers, indicating when the 0.5% transfer tax applies.

rss · Cointelegraph \(加密市场\) · Dec 28, 11:56

**「Background」** The UK&\#x27;s 0.5% Stamp Duty Reserve Tax is a charge on certain transfers of shares and fund units, and HMRC&\#x27;s clarification says tokenized fund transfers can qualify for relief when the fund manager is notified and the official ownership register is updated.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:a975bd46e094b:0-uk-clarifies-when-0-5-transfer-tax-applies-to-tokenized-funds/">UK clarifies when 0 . 5 % transfer tax applies to tokenized funds</a></li>

</ul>
</details>

**Tags**: `#UK tax policy`, `#tokenized funds`, `#HMRC`, `#stamp duty`, `#digital assets regulation`

---

<a id="item-finance-news-7"></a>
### [South Korea plans post-quantum cryptography roadmap for finance and crypto](https://www.theblock.co/news/regulation/2026-12-28-south-korea-post-quantum-cryptography-plans-457910) ⭐️ 5.0/10

South Korea&\#x27;s Financial Services Commission plans to launch a public-private consultative body in January 2027 to develop an industry-wide post-quantum cryptography roadmap and guidelines for the financial and crypto sectors.

rss · The Block \(加密市场\) · Dec 28, 09:51

**「Background」** Post-quantum cryptography refers to encryption methods designed to resist attacks from future quantum computers, which could potentially break the encryption currently used to protect financial data and crypto private keys.

**Tags**: `#regulation`, `#cryptocurrency`, `#cybersecurity`, `#South Korea`, `#financial policy`

---

<a id="item-finance-news-8"></a>
### [Nomura to sell crypto unit Laser Digital to Marex](https://www.theblock.co/news/business/2026-12-28-nomura-to-sell-crypto-subsidiary-laser-digital-457905) ⭐️ 5.0/10

Nomura reportedly plans to sell its cryptocurrency subsidiary Laser Digital to UK firm Marex, citing low profitability, and will keep its crypto business going through a collaboration with Marex. The source gives no sale price or buyer details beyond the name, and the profitability claim is attributed to a report.

rss · The Block \(加密市场\) · Dec 28, 09:45

**「Background」** Nomura founded Laser Digital in 2022 as its dedicated digital-asset subsidiary serving institutional clients, and reports say losses at the unit in late 2025 contributed to a quarterly loss in Nomura&\#x27;s European operations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/nomura-to-sell-crypto-subsidiary-laser-digital-to-marex">Nomura to Sell Crypto Subsidiary Laser Digital to Marex | KuCoin</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:61266e91c094b:0-nomura-agrees-to-sell-crypto-subsidiary-laser-digital-to-marex/">Nomura agrees to sell crypto subsidiary Laser Digital to Marex</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#divestiture`, `#Nomura`, `#financial institutions`, `#M&amp;A`

---

<a id="item-finance-news-9"></a>
### [Google Restricts Gemini From Helping Break Encryption](https://decrypt.co/385712/google-stop-gemini-helping-users-break-encryption) ⭐️ 5.0/10

Google is restricting its Gemini AI from helping users break encryption, while saying it will still assist with software security and cryptography study. The company offered no test results showing how well its new models distinguish those requests.

rss · Decrypt \(加密市场\) · Dec 28, 22:12

**「Background」** AI providers have been tightening rules on what their chatbots will help with, and encryption-breaking requests sit in a gray area between legitimate security research and misuse.

**Tags**: `#AI policy`, `#encryption`, `#Google`, `#Gemini`, `#cybersecurity`

---

<a id="item-finance-news-10"></a>
### [Stablecoin Supply Shrank in 2026 as Banks Prepared to Issue Coins](https://decrypt.co/385639/the-year-in-stablecoins-2026-wall-street-moves-in-as-supply-shrinks) ⭐️ 5.0/10

Regulators finished most of the rulebook for the GENIUS Act, a US law governing stablecoins, and major banks prepared to issue their own coins, even as the total supply of stablecoins declined over the year, according to a year-in-review summary. The summary gives no figures, baselines, or named institutions.

rss · Decrypt \(加密市场\) · Dec 28, 12:01

**「Background」** The GENIUS Act is the U.S. law setting rules for payment stablecoins, and regulators moved from proposals to final rules during 2026: the OCC issued a final rule in October, and the FDIC approved its own final rule in December. Separately, a group of 21 global financial institutions, including Citi, Goldman Sachs, Bank of America and UBS, was reported in September to be preparing a USD-denominated stablecoin.

**「Who is affected」** Banks preparing to issue stablecoins would enter a market whose total supply shrank over 2026, with Glassnode data cited by LiveCoinPrice showing a $14.2 billion drop in the 30 days to November 9, 2026, the largest such decline since June 2022.

<details><summary>References</summary>
<ul>
<li><a href="https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html">GENIUS Act Regulations: Final Rule | OCC</a></li>
<li><a href="https://www.fdic.gov/news/financial-institution-letters/2026/final-rulemaking-establish-genius-act-requirements-and">Final Rulemaking to Establish GENIUS Act Requirements and ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/21-major-banks-building-stablecoin-162754667.html?fr=sycsrp_catchall">21 Major Banks Are Building a Stablecoin. The GENIUS Act Is Why.</a></li>
<li><a href="https://livecoinprice.com/spotlight/stablecoin-supply-decline-2026/">Stablecoin Supply Is Shrinking: The 2026 Numbers, From the ...</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#crypto regulation`, `#GENIUS Act`, `#banking`, `#digital assets`

---

<a id="item-finance-news-11"></a>
### [Aave Proposal Seeks to Accelerate $477M Leveraged ETH Unwind](https://cointelegraph.com/news/aave-proposal-seeks-to-accelerate-477m-leveraged-eth-unwind?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

An Aave governance proposal reportedly seeks to speed up the unwind of $477 million in leveraged ETH loans, nearly two-thirds of which are backed by Kelp DAO&\#x27;s rsETH, the token tied to an April $292 million exploit. The source gives no details on the proposal&\#x27;s status, terms, or timeline.

rss · Cointelegraph \(加密市场\) · Dec 29, 00:20

**「Background」** Aave&\#x27;s risk advisor LlamaRisk proposed the governance initiative to accelerate the unwind of $477 million in leveraged ETH loans on Aave V3, targeting $314 million backed by Kelp DAO&\#x27;s rsETH and $162.9 million backed by StakeWise&\#x27;s osETH. The rsETH token was at the center of an April exploit, and Aave&\#x27;s DAO has since approved using treasury funds to help clear bad debt from that exploit on its Ethereum lending market.

**「Who is affected」** Aave lenders and borrowers tied to the roughly $477 million in leveraged ETH loans could face faster repayment or liquidation if the proposal passes, since nearly two-thirds of that debt is backed by rsETH, the token drained in April&\#x27;s $292 million exploit.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:fed52bcfc094b:0-aave-proposal-seeks-to-accelerate-477m-leveraged-eth-unwind/">Aave proposal seeks to accelerate $ 477 M leveraged ETH unwind</a></li>
<li><a href="https://www.kucoin.com/news/flash/aave-risk-advisor-proposes-accelerated-unwinding-of-477m-eth-leveraged-loans">Aave Risk Advisor Proposes Accelerated Unwinding of $ 477 M ETH...</a></li>
<li><a href="https://cointelegraph.com/news/aave-approves-up-to-63m-settle-kelp-exploit-debt-ethereum">Aave Approves Treasury Proposal to Cover Kelp DAO Exploit Debt</a></li>
<li><a href="https://www.kucoin.com/news/flash/defi-hack-steals-292m-via-kelp-dao-rseth-bridge-aave-affected">DeFi hack steals $ 292 M via Kelp DAO rsETH bridge, Aave ... | KuCoin</a></li>
<li><a href="https://web3resear.ch/0xF61E3A255dc33f27ba667f7a625d7eED56551bF1/reports/web3-20260419-kelpdao-rseth-layerzero-bridge-exploit-292m-aave-en">$ 292 Million in 46 Minutes: How a Forged Cross-Chain Message...</a></li>

</ul>
</details>

**Tags**: `#DeFi`, `#Aave`, `#Ethereum`, `#crypto lending`, `#security exploit`

---

<a id="item-finance-news-12"></a>
### [eCash warns Cashtab wallet breach may have exposed seed phrases](https://cointelegraph.com/news/ecash-warns-malicious-wallet-exposed-users-seed-phrases?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

eCash advised users who accessed its Cashtab web wallet during a nearly five-hour window on Sunday to move their funds to newly created wallets, saying their seed phrases — the recovery codes that control a wallet — may have been exposed. The company gave no figure for affected users or funds and reported no confirmed losses.

rss · Cointelegraph \(加密市场\) · Dec 28, 12:16

**「Background」** Cashtab is eCash’s official open-source, non-custodial web wallet, meaning users hold their own keys rather than a company; a seed phrase is the recovery code that can restore access to those funds.

**「Who is affected」** Users who accessed the Cashtab web wallet during the flagged window face possible theft of funds, since exposed seed phrases can let an attacker control a wallet; eCash&\#x27;s preliminary findings say the mobile app and browser extension were not affected.

<details><summary>References</summary>
<ul>
<li><a href="https://cashtab.com/">Cashtab — The official web wallet for eCash (XEC)</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:93ad0124e094b:0-ecash-warns-cashtab-breach-may-have-exposed-users-seed-phrases/">eCash warns Cashtab breach may have exposed users ’ seed phrases</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#security breach`, `#eCash`, `#wallets`, `#consumer warning`

---

<a id="item-finance-news-13"></a>
### [GOPAX Partially Resumes Crypto Deposits and Withdrawals After 52-Day Halt](https://cointelegraph.com/news/gopax-resumes-crypto-deposits-withdrawals-52-day?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

GOPAX, a South Korean crypto exchange controlled by Binance, has partially resumed crypto deposits and withdrawals after a 52-day halt, and has also restarted accepting sell orders. The exchange says it plans to restore buy orders in stages following a hacking threat.

rss · Cointelegraph \(加密市场\) · Dec 28, 10:02

**「Background」** GOPAX suspended services after receiving a hacking threat by email on Nov. 6, according to an accounting firm&\#x27;s report on the exchange&\#x27;s assets as of Nov. 30 that GOPAX published.

**「Who is affected」** GOPAX users can now move some crypto off the exchange and sell, but buy orders remain unavailable, so customers who want to purchase assets on the platform must wait for the staged restoration.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/binance-owned-korean-exchange-gopax-202500344.html?fr=sycsrp_catchall">Binance-Owned Korean Exchange GOPAX Reopens After a 52-Day ...</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:e8e72127e094b:0-gopax-partially-resumes-crypto-deposits-and-withdrawals-after-52-day-halt/">GOPAX partially resumes crypto deposits and withdrawals after...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/crypto-news-today-dec-28-2026">Crypto News Today: Nomura to Sell Crypto Unit... | CoinMarketCap</a></li>

</ul>
</details>

**Tags**: `#crypto exchange`, `#South Korea`, `#Binance`, `#operational disruption`, `#security incident`

---

<a id="item-finance-news-14"></a>
### [Bitcoin Falls Below $48,000 Amid Geopolitical Tensions](https://decrypt.co/385682/trump-drops-bombs-cuba-bitcoin-drops-below) ⭐️ 4.0/10

Bitcoin has dropped below $48,000 and is struggling to reclaim $50,000, as reported US airstrikes on Cuba and new restrictions on AI chip exports to China push investors to reduce risk before year-end. The report gives no magnitude for the decline, no comparison baseline, and no sourcing for the causal claims.

rss · Decrypt \(加密市场\) · Dec 28, 17:50

**「Background」** The US struck a Cuban naval shipyard on December 28, 2026, targeting a drone and missile program, according to CNN. Separately, Congress approved sweeping export restrictions in December 2026, including the AI OVERWATCH Act, which would limit advanced AI chip exports to China and other countries of concern.

**「Market impact」** The drop affects cryptocurrency investors, who are reducing exposure to risky assets amid the reported airstrikes and export restrictions; the source does not quantify the decline or verify the causal link.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/28/politics/live-news/us-cuba-trump-strike-intl-hnk">Cuba latest: US attacks Cuba with airstrikes on ... | CNN Politics</a></li>
<li><a href="https://www.aa.com.tr/en/economy/chip-stocks-tumble-as-us-congress-approves-sweeping-export-restrictions/4167590">Chip stocks tumble as US Congress approves sweeping export ...</a></li>
<li><a href="https://decrypt.co/385682/trump-drops-bombs-cuba-bitcoin-drops-below">Trump Drops Bombs on Cuba, Bitcoin Drops Below $ 48 , 000 - Decrypt</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#cryptocurrency markets`, `#geopolitical risk`, `#export controls`, `#risk sentiment`

---

<a id="item-finance-news-15"></a>
### [Bitget Wallet Denies Breach After Fake AI Agent Tools Found](https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitget Wallet denied that it was breached after malicious clones of its AI agent tools were reportedly uploaded on Christmas Day to target users&\#x27; private keys and redirect crypto transfers.

rss · Cointelegraph \(加密市场\) · Dec 28, 21:14

**「Background」** The report gives no affected-user count, losses, or independent verification of the clones.

**Tags**: `#crypto security`, `#Bitget Wallet`, `#malware`, `#AI agents`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Day-0 MoE Diffusion Support](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer that jointly generates video and stereo audio, with 463.86B of its parameters in routed experts. Serving it requires distributing a multi-head latent mixture-of-experts \(MHL MoE\) across GPUs while keeping memory, communication, and attention cost manageable.

**「Solution」** The vLLM-Omni team shards MAGI-2&\#x27;s 36 MoE layers by routing head: with eight-way Ulysses, each worker owns two of the 16 heads and all 512 of their experts, so expert selection and reduction stay local. Activations are exchanged before expert selection and returned after reduction, keeping each all-to-all payload to one 512-element vector per head per token even with eight active experts per head. On eight B300s, switching FlashInfer&\#x27;s routed experts from BF16 to NVFP4 cut peak GPU memory from 173.42 GiB to 89.41 GiB \(48.4%\), while generation time moved only from 113.36 to 111.58 seconds; the authors timed each configuration once and caution against treating the 1.78-second difference as repeatable. RGB error against native BF16 rose from 1.44 for FlashInfer BF16 to 2.37 for MXFP8 and 7.23 for NVFP4, and audio quality and lip sync were not scored. For attention, Sol-Attn partitions the sequence into 64-token blocks and estimates which key blocks need full token-level attention, keeping blocks containing audio, text, or reference tokens dense; on synthetic inputs it reached 3.55× and 3.31× speedups over dense FlashAttention-2 at 93,795 tokens on RTX PRO 6000 and RTX 5090, though B300 video benchmarks used dense attention. Offload experiments showed prefetch stalls on H100 with Sol-Attn \(256 of 4,096 copies late on a four-second clip, server time falling from 62.16 to 39.81 seconds\), while on B200 raising resident layers from 8 to 22 cut per-step weight traffic 43.6% but saved only 0.9% of the 40-layer pass time. End-to-end InferRSI runs on B300 improved 8.0% on eight GPUs and 19.8% on four, but the authors note the GPU-count comparison is confounded by changed decoder layout and weight placement.

**「Takeaway」** The work shows that day-zero support for a very large MoE diffusion model is achievable through head-sharded experts, compact all-to-all payloads, and selective attention, but the authors&\#x27; own measurements make clear that memory savings, speedups, and output fidelity must be evaluated separately rather than assumed to move together.

**Tags**: `#MoE inference`, `#diffusion models`, `#distributed systems`, `#quantization`, `#GPU memory optimization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Reinforcement-learning training loops couple a policy trainer with rollout engines that must keep pace with evolving weights, and as models and clusters grow, request scheduling, weight synchronization, and train-rollout mismatches become bottlenecks. vime v0.4.0 targets these costs while extending the same workflow across NVIDIA CUDA, Ascend NPU, and AMD ROCm hardware.

**「Solution」** The release spreads fully asynchronous rollout across Ray nodes: workers pull tasks on demand while a global scheduler assembles training batches from completed sample groups, and PipelineRL pauses decoding during weight syncs to retain request state and KV cache instead of aborting in-flight requests. On 2×16 NPUs running GRPO with Qwen3.5-35B-A3B \(global batch 256, 16K response cap\), the authors report rollout time per step falling from 451.65 s to 383.24 s \(−15.15%\) and end-to-end throughput rising from 5,576 to 6,648 effective response tokens/s \(+19.22%\) versus a single-worker baseline. Weight updates now use vLLM&\#x27;s native Weight Transfer framework, decoupling HTTP-based coordination from tensor transport, and a sparse delta mechanism snapshots each Megatron worker&\#x27;s shards and sends only changed values and indices; on Qwen3-30B-A3B this cut average payload per update by 99.33% \(56.87 GiB to 0.38 GiB, including indices\) and synchronization time by 60.2% \(31.63 s to 12.58 s\) across the three updates after the initial sync, with identical token sequences and log probabilities verified against a full checkpoint. Online speculative decoding trains DSpark and EAGLE3 draft models on the Actor&\#x27;s intermediate features and pushes updated draft weights to running vLLM engines; on 8 GPUs with Qwen3-30B-A3B over 30 GRPO rounds, DSpark at k=3 cut mean rollout time from 93.1 s to 46.0 s \(2.02×\) and full step time from 178.3 s to 147.0 s \(1.21×\), while EAGLE3 reached 51.0 s and 157.8 s. For reliability, Weight Checker compares per-parameter checksums after the first sync, Trace Replay holds recorded sequences fixed to locate the first log-probability divergence, and Score Centering reduces policy-gradient drift; fault tolerance adds request-level abort and resumption, rollout engine recovery, and checkpoint rollback. The authors note that sparse sync currently uses unpacked transfers, and the benchmark methodology is reported only at a high level.

**「Takeaway」** The release argues that RL training efficiency and reliability come from treating rollout scheduling, weight synchronization, and train-rollout consistency as first-class systems problems, with the same abstractions carried across accelerator backends.

**Tags**: `#reinforcement-learning`, `#distributed-training`, `#speculative-decoding`, `#weight-synchronization`, `#hardware-portability`

---

<a id="item-tech-blog-3"></a>
### [A Detailed Spreadsheet for Tracking New Year’s Resolutions](https://lifehacker.com/track-all-your-new-years-resolutions-with-a-ridiculously-detailed-spreadsheet?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · Dec 28, 19:30

**「Background」** New Year’s resolutions often fade because progress is hard to see and adjust. Lifehacker writer Meredith Dietz describes a Google Sheets-based journal that turns goals and everyday activities into trackable data.

**「Solution」** Dietz’s system is one master spreadsheet with color-coded tabs for different areas of life, from fitness and finances to books, travel, and concerts. A downloadable template provides three core tabs: a resolution dashboard, a daily habit tracker, and a weekly review. The dashboard records each resolution’s category, target metric, current progress, completion percentage, weekly average needed, and a conditional-format status of On Track, At Risk, or Behind; for example, eight books completed in week 15 toward a 24-book goal yields 33% completion and a green status. The habit tracker uses dates across the top and five to seven small, specific habits down the side, with color coding and streak or completion metrics to reveal patterns. Every Sunday, a ten-minute review records wins, challenges, patterns, adjustments, and a 1–10 energy and motivation score. Dietz recommends starting with one weekly tracker for three or four habits and reviewing it honestly for four weeks, while keeping notes brief and formatting consistent.

**「Takeaway」** Dietz’s broader point is that a detailed spreadsheet can make progress visible and support reflection, though the article rests on personal enthusiasm rather than evidence that the system improves resolution adherence.

**Tags**: `#spreadsheets`, `#habit tracking`, `#personal productivity`, `#goal setting`, `#self-tracking`

---