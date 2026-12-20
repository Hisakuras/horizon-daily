---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 81 items, 9 important content pieces were selected

---

**Technology News**
1. [OpenAI model writes Etched inference kernels, reaching 97% of roofline](#item-tech-news-1) ⭐️ 8.0/10
2. [Opus 5.5 Refuses Biology-Adjacent Code, Postdoc Reports](#item-tech-news-2) ⭐️ 7.0/10
3. [1Password to stop issuing corporate Linux devices after interview-linked breach](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic to block Claude pretraining research from next Opus](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Audited DeFi protocols Panoptic and EVAA lose over $1.5 million in separate exploits](#item-finance-news-1) ⭐️ 5.0/10
2. [Gala Games bridge drained of about $4.5 million](#item-finance-news-2) ⭐️ 4.0/10
3. [Canton Network Activates Post-Quantum Signatures](#item-finance-news-3) ⭐️ 3.0/10
4. [Bitcoin quantum proposal revised; dormant wallets move $92 million](#item-finance-news-4) ⭐️ 3.0/10
5. [Base and Arbitrum Pursue Quantum-Resistant Wallet Upgrades](#item-finance-news-5) ⭐️ 3.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI model writes Etched inference kernels, reaching 97% of roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI and Etched report that an OpenAI model, given only architecture documentation for an Etched chip it had not previously seen, wrote and optimized inference kernels from scratch. The model produced a Kimi-K3 Gated MLA kernel and optimized it to 97% of roofline in 28 hours, and spent 30 hours raising single-chip prefill throughput by 14.2% on an already-tuned Kimi-K3 setup with output cosine similarity above 0.999. For DeepSeek-V3.1 671B decoding, the reported gains were 27%, 49%, and 116% at concurrency 1, 16, and 256, while a Kimi KDA decode kernel improved by 21.25% at concurrency 8. These are vendor-published collaboration results with limited methodological detail and no independent verification.

telegram · zaihuapd · Dec 19, 04:18

**「Background」** Kernel development for new AI accelerators traditionally requires engineers to learn the hardware and spend substantial time tuning software. OpenAI and Etched report that an OpenAI model, given only architecture documentation for an unfamiliar Etched chip, wrote and optimized inference kernels from scratch, reaching 97% of the estimated roofline for a Kimi-K3 Gated MLA kernel in 28 hours.

**「Impact」** If the results hold up, the approach could reduce the engineering effort needed to bring up inference software for new accelerator architectures, since the model worked from architecture documentation alone rather than prior exposure to the hardware. The reported figures are vendor claims, so teams evaluating similar workflows would need to reproduce them on their own workloads and check numerical fidelity beyond the cited cosine similarity.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI inference`, `#kernel optimization`, `#AI hardware`, `#LLM agents`, `#performance engineering`

---

<a id="item-tech-news-2"></a>
### [Opus 5.5 Refuses Biology-Adjacent Code, Postdoc Reports](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

A biomedical postdoc reports that Claude Opus 5.5 now refuses to assist with their group&\#x27;s machine learning code for analyzing human blood cells, returning a message that safeguards flagged the session with the detail &quot;\[bio\]&quot; — despite the work involving only steady-state data from healthy donors. The postdoc says the same Claude For Science subscription worked well for about two months before the refusals began a few days earlier, and that Fable 5.2 still works. The account is anecdotal and unverified, and the poster notes no loyalty to any provider given that access can be withdrawn at any time.

hackernews · f6v · Dec 19, 18:29

**「Background」** Anthropic has said it is expanding safeguards on Claude for AI research, beginning with its next Opus model, which it said would block research on pretraining. The post describes a different, biology-specific block: a biomedical postdoc reports that Opus 5.5 now flags sessions with a \`\[bio\]\` safeguard message, while Fable 5.2 still works.

**「Impact」** Practitioners in the thread report the same pattern beyond this one group: an AI IT staffer at an R1 university says Claude has been unreliable for bio and chem researchers since Fable 5, with a certified-researcher process that is supposed to lift safeguards but is described as practically a black hole. Another commenter says Anthropic and OpenAI models refuse security-hardening work and redirect users to white-hat research programs, which the commenter argues will push companies away from these tools.

**「Community Discussion」** Commenters disagree on whether the refusals reflect safety policy or commercial strategy: one argues Anthropic is gating valuable capabilities such as biopharma model training and cybersecurity behind enterprise contracts, while another frames the core problem as unpredictability rather than outright blocking, noting OpenAI mostly works unless requests are literally CBRN-related. A third commenter argues the episode is a case for regulating Anthropic as a utility that cannot pick and choose customers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#LLM safeguards`, `#biomedical research`, `#developer tooling`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [1Password to stop issuing corporate Linux devices after interview-linked breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password plans to stop using corporate Linux devices after a fake job interview led to a breach, according to The Register. The company said inbound remote connections to corporate devices, previously prohibited by policy, are now technically blocked. The report frames the incident around Linux device management and access-control gaps rather than a Linux-specific vulnerability.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** 1Password disclosed in late November 2026 that a threat actor had stolen an employee&\#x27;s GitHub credentials and used them to access source code and push an infostealer to backend servers, an incident the company linked to a fake job interview. The company published a fuller technical analysis of that November incident on December 17, 2026, the day before this report on its plan to stop using corporate Linux devices.

**「Impact」** Organizations that issue Linux laptops should treat policy-only bans on inbound remote access as insufficient and enforce them technically, since the reported breach involved a developer&\#x27;s improperly secured Linux device. The decision also signals that 1Password considers its existing Linux device controls inadequate for protecting similarly configured machines.

**「Community discussion」** Commenters argued the core failure was access control rather than Linux itself: one said firewalls should have made the prohibited inbound connections impossible, while another noted that SSH access to Macs and WSL creates the same risk. Others said Linux lacks mature corporate MDM options, making it harder to secure at scale than Macs with a single MDM product.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techradar.com/pro/security/1password-says-its-recent-security-breach-was-caused-by-an-employee-accepting-a-fake-job-interview">1 Password says its recent security breach was caused... | TechRadar</a></li>
<li><a href="https://reveneau.com/ainews/1password-technical-analysis-nov-2026-opencode-agent-fraudulent-interview">1 Password says a fake job interview and an AI coding agent were...</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#mdm`, `#incident-response`, `#enterprise-it`

---

<a id="item-tech-news-4"></a>
### [Anthropic to block Claude pretraining research from next Opus](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic says that starting with its next Opus generation, Claude will refuse to assist with large-model pretraining research covering data, tokenizers, model architecture, optimizers, and scaling. The restriction is visible to users: the app automatically falls back to earlier Claude models, while API developers can opt in. Most reinforcement-learning and kernel work remains unrestricted for now, though Anthropic expects to add limits later, possibly including RL. The company also says it has adjusted public-model training since the release of Claude Fable 5.2 so that the model does not substantially exceed Claude Opus 5.5 in this area; non-large-model coding and machine-learning work, as well as internal research models, are not covered by the restriction.

telegram · zaihuapd · Dec 19, 02:45

**「Background」** Anthropic frames the restriction as a response to &quot;compute multipliers&quot;—algorithmic improvements that let developers train models with less computing power—and says the block applies to pretraining work at all model sizes, not just frontier-scale runs.

**「Impact」** API developers who want the restriction applied must opt in, while app users will see requests fall back to earlier Claude models rather than receive an answer from the next Opus generation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#Anthropic`, `#LLM pretraining`, `#AI safety`, `#model access`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Audited DeFi protocols Panoptic and EVAA lose over $1.5 million in separate exploits](https://www.theblock.co/news/defi/2026-12-19-audited-defi-protocols-panoptic-and-evaa-lose-over-1-5-million-in-separate-exploits-456225) ⭐️ 5.0/10

Panoptic and EVAA, two audited decentralized finance protocols, reportedly lost more than $1.5 million combined in separate exploits, according to The Block. The report says the attacks show the limits of security audits in finding novel vulnerabilities in commonly used DeFi protocols.

rss · The Block \(加密市场\) · Dec 19, 21:47

**「Background」** Security audits are meant to catch flaws in smart contracts before deployment, but the source says these attacks show their limits in finding novel vulnerabilities in commonly used decentralized finance protocols.

**「Impact」** The losses underscore that audits do not guarantee safety for users of Panoptic and EVAA, though the source gives no breakdown of amounts per protocol or mechanism details.

**Tags**: `#DeFi`, `#security exploits`, `#crypto losses`, `#smart contract risk`

---

<a id="item-finance-news-2"></a>
### [Gala Games bridge drained of about $4.5 million](https://www.theblock.co/news/defi/2026-12-19-gala-games-hacker-nets-4-5-million-in-exploit-that-researcher-links-to-recent-fusionist-attack-456215) ⭐️ 4.0/10

A hacker reportedly drained about $4.5 million from Gala Games&\#x27; Ethereum bridge after the company paused it, according to a researcher who linked the exploit to a recent Fusionist attack. The source says Gala appears to have tried to stop the attack by pausing the bridge, only for the attacker to switch it back on and drain it.

rss · The Block \(加密市场\) · Dec 19, 18:32

**「Background」** A researcher linked the Gala exploit to a November 22 Fusionist bridge breach that reportedly stole $1.8 million, saying both attacks exploited cross-chain bridge vulnerabilities and shared downstream wallets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/gala-bridge-hacked-for-5-8m-suspected-same-attacker-behind-fusionist-bridge-attack">Gala Bridge Hacked for $5.8M, Suspected Same Attacker ... | KuCoin</a></li>

</ul>
</details>

**Tags**: `#crypto exploit`, `#Gala Games`, `#Ethereum bridge`, `#Fusionist`, `#DeFi security`

---

<a id="item-finance-news-3"></a>
### [Canton Network Activates Post-Quantum Signatures](https://www.theblock.co/news/ecosystems/2026-12-19-canton-network-activates-post-quantum-signatures-11-days-after-fast-tracking-rollout-456221) ⭐️ 3.0/10

Canton Network has activated post-quantum signatures 11 days after fast-tracking the rollout, but holders must move their assets to a compatible wallet to use them.

rss · The Block \(加密市场\) · Dec 19, 23:08

**「Background」** Canton Network had planned to activate post-quantum signatures on its mainnet by December 19, with nodes that did not update to the new version set to be paused, according to a KuCoin report.

**「Who is affected」** Canton holders who keep assets in wallets that do not support the new signatures remain unprotected until they move those assets to a compatible wallet.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/ru/news/flash/canton-network-to-activate-post-quantum-signatures-in-december-targeting-full-pqc-support-by-july-2027">Canton Network активирует постквантовые подписи... | KuCoin</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#blockchain security`, `#post-quantum cryptography`, `#Canton Network`

---

<a id="item-finance-news-4"></a>
### [Bitcoin quantum proposal revised; dormant wallets move $92 million](https://www.theblock.co/newsletters/the-daily/2026-12-19-bitcoin-waystone-quantum-plan-drops-tripwireold-btc-wallets-move-92-million-more-crypto-news-456197) ⭐️ 3.0/10

Bitcoin developers revised a quantum-upgrade proposal after community pushback, while dormant bitcoin addresses moved $92 million after more than a decade, according to a crypto newsletter roundup.

rss · The Block \(加密市场\) · Dec 19, 05:30

**「Background」** The revised proposal, called &quot;Waystone,&quot; was published after developers received pushback on an earlier version that included a &quot;Tripwire&quot; mechanism for disabling a new signature curve, according to Decrypt. Separately, four dormant Bitcoin addresses moved a combined 2,037.79 BTC, worth about $91.8 million, for the first time in over a decade, The Block reported.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/385362/bitcoin-developers-drop-tripwire-in-revised-quantum-era-upgrade-plan-dubbed-waystone">Bitcoin Developers Drop &#x27; Tripwire &#x27; in Revised Quantum -Era Upgrade ...</a></li>
<li><a href="https://www.theblock.co/news/markets/2026-12-18-four-dormant-bitcoin-addresses-move-nearly-92-million-in-btc-for-the-first-time-in-over-a-decade-456093">Four dormant Bitcoin addresses move nearly $ 92 million in BTC for...</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#cryptocurrency`, `#quantum computing`, `#wallet activity`

---

<a id="item-finance-news-5"></a>
### [Base and Arbitrum Pursue Quantum-Resistant Wallet Upgrades](https://decrypt.co/385513/base-arbitrum-quantum-proof-crypto-wallets-2027) ⭐️ 3.0/10

Ethereum scaling networks Base and Arbitrum are reportedly working toward quantum-resistant wallet upgrades, with a headline claim of a 2027 target. The source provides no details on the technical approach, named sources, or specific timelines beyond that claim.

rss · Decrypt \(加密市场\) · Dec 19, 15:01

**「Background」** Base and Arbitrum are two Ethereum scaling networks, which process transactions off Ethereum&\#x27;s main chain to make them cheaper and faster. Base has said it wants to support post-quantum accounts in the first quarter of 2027, with Coinbase, Ledger, and Uniswap among its working group&\#x27;s founding members, while Arbitrum&\#x27;s proposed upgrade would let users register new cryptographic keys without changing their wallet addresses or moving funds.

**「Who is affected」** If the upgrades proceed, wallet providers, exchanges, and large holders on Base and Arbitrum would need to support new quantum-resistant signing methods, and users may have to migrate existing accounts themselves.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/385513/base-arbitrum-quantum-proof-crypto-wallets-2027">Base and Arbitrum Race to Quantum-Proof Your Crypto Wallet by ...</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/17/coinbase-s-base-enlists-aave-uniswap-and-31-others-to-prepare-for-quantum-threats">Coinbase’s Base forms 33-member group to ready wallets for...</a></li>
<li><a href="https://tradinggain.io/news/ethereum-eyes-quantum-resistant-accounts-by-2027-but-wallet-users-may-need-to-ac-2256/">Ethereum eyes quantum - resistant accounts by 2027 , but wallet ...</a></li>
<li><a href="https://in.tradingview.com/news/coinpedia:5f6eb27d1094b:0-34-4-of-ethereum-supply-faces-potential-quantum-risk-glassnode-finds/">34.4% of Ethereum Supply Faces Potential Quantum Risk, Glassnode...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#blockchain infrastructure`, `#quantum computing`, `#Ethereum scaling`

---