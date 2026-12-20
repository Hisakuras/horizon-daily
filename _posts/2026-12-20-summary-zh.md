---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 81 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 模型 28 小时从零写出 Etched 推理内核](#item-tech-news-1) ⭐️ 8.0/10
2. [Opus 5.5 被指拒绝处理生物医学相关代码](#item-tech-news-2) ⭐️ 7.0/10
3. [1Password 因虚假面试致入侵将停用企业 Linux 设备](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 将限制 Claude 协助大模型预训练研究](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [Panoptic 与 EVAA 遭独立攻击，合计损失超 150 万美元](#item-finance-news-1) ⭐️ 5.0/10
2. [Gala Games 以太坊桥遭攻击，约 450 万美元被转走](#item-finance-news-2) ⭐️ 4.0/10
3. [Canton Network 启用抗量子签名，但用户需迁移资产至兼容钱包](#item-finance-news-3) ⭐️ 3.0/10
4. [比特币量子升级提案修订，休眠地址转出 9200 万美元](#item-finance-news-4) ⭐️ 3.0/10
5. [Base 与 Arbitrum 推进抗量子钱包升级](#item-finance-news-5) ⭐️ 3.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 模型 28 小时从零写出 Etched 推理内核](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 与芯片公司 Etched 报告，一个此前未见过 Etched 架构的 OpenAI 模型仅凭架构文档，就从零编写并优化了 Kimi-K3 和 DeepSeek-V3.1 的推理内核。模型用 28 小时将 Kimi-K3 Gated MLA 内核优化到 roofline 的 97%；在已调好的 Kimi-K3 上，又用 30 小时把单芯片 prefill 吞吐提高 14.2%，输出余弦相似度超过 0.999。DeepSeek-V3.1 671B 解码在并发 1、16、256 下分别提升 27%、49%、116%，Kimi KDA Decode 内核在并发 8 时提升 21.25%。这些数字来自厂商联合发布，方法细节有限，尚待独立验证。

telegram · zaihuapd · 12月19日 04:18

**「背景」** Roofline 模型用硬件带宽与算力上限估算内核可达到的性能天花板，因此“达到 roofline 的 97%”是相对该估算上限的指标，而非绝对峰值算力。新芯片的推理内核通常需要工程师熟悉其架构后手工编写和调优；此次 OpenAI 与 Etched 报告的是模型仅凭架构文档、在未见过的架构上完成这一过程。

**「对开发者的影响」** 若结果可复现，新架构的推理软件适配可能不再完全依赖熟悉硬件的工程师手工调优，模型可在拿到架构文档后自动生成并迭代内核。不过，当前结果仅覆盖特定模型和内核，且缺少独立基准测试，实际可用性仍需验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>

</ul>
</details>

**标签**: `#AI inference`, `#kernel optimization`, `#AI hardware`, `#LLM agents`, `#performance engineering`

---

<a id="item-tech-news-2"></a>
### [Opus 5.5 被指拒绝处理生物医学相关代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

一名生物医学博士后报告，Claude Opus 5.5 近日开始拒绝协助其“机器学习用于生物学”的代码工作，会话被标记为“\[bio\]”并提示触发安全防护，尽管其工作只是分析健康供体的稳态数据。该用户称，通过 Claude For Science 获得的折扣订阅此前约两个月运行正常，而 Fable 5.2 目前仍可使用。这是单一用户的经历报告，并非经过独立验证的技术结论。

hackernews · f6v · 12月19日 18:29

**「背景」** Anthropic 此前宣布将扩大对 Claude 用于 AI 研究的防护措施，并称从下一代 Opus 模型开始会阻止涉及预训练的研究。此次 HN 帖子则报告，Opus 5.5 的防护会以“\[bio\]”标记拦截生物医学相关代码，而同一用户称 Fable 5.2 当时仍可使用。

**「社区讨论」** 多名评论者报告了类似经历：一位在 R1 大学负责 AI 工具支持的评论者称，Claude 对生物或化学研究者的可用性自 Fable 5 起就不稳定，且用于解除生物/化学防护的认证研究者机制实际难以使用；另一位评论者称，在加固自己项目的安全时，Anthropic 和 OpenAI 模型也会拒绝协助。也有评论者认为，Anthropic 可能是在测试一种商业模式，将生物制药、微流控和网络安全等高价值能力置于企业合同才能解锁的防护之后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#LLM safeguards`, `#biomedical research`, `#developer tooling`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [1Password 因虚假面试致入侵将停用企业 Linux 设备](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password 计划停止在企业环境中使用 Linux 设备，起因是一起由虚假求职面试引发的入侵事件。该公司表示，此前被政策禁止的入站远程连接现已从技术上被阻断。报道指出，这一决定引发了关于 Linux 移动设备管理（MDM）能力不足与访问控制失效的讨论。

hackernews · taubek · 12月19日 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**「事件背景」** 1Password 在 2026 年 11 月披露了一起安全事件，称攻击者通过虚假求职面试窃取了一名员工的 GitHub 登录凭据，并借此访问源代码、向生产环境推送恶意代码。该公司随后于 12 月 17 日发布了完整技术分析，而此次停止使用企业 Linux 设备的决定正是该事件后的应对措施。

**「影响」** 使用 Linux 的企业安全团队需要重新评估设备管理方案：评论者指出，Linux 的 MDM 生态远不如 Mac 加单一 MDM 产品成熟，组织若要实现同等管控往往需要自行搭建。

**「社区讨论」** 有评论者认为根本问题在于访问控制而非 Linux 本身，公司防火墙本应阻止外部入站连接，不能依赖员工记住政策；也有人质疑开发者为何在个人设备上持有企业机器凭据，并指出 SSH 到 Mac 或 WSL 同样存在风险。另有观点认为，在已证实一台 Linux 设备防护不当后，1Password 需要立即保护其他同类设备，因此停用决定有其现实考量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/">1 Password links November security breach to fake job interview</a></li>
<li><a href="https://www.techradar.com/pro/security/1password-says-its-recent-security-breach-was-caused-by-an-employee-accepting-a-fake-job-interview">1 Password says its recent security breach was caused... | TechRadar</a></li>
<li><a href="https://reveneau.com/ainews/1password-technical-analysis-nov-2026-opencode-agent-fraudulent-interview">1 Password says a fake job interview and an AI coding agent were...</a></li>

</ul>
</details>

**标签**: `#security`, `#linux`, `#mdm`, `#incident-response`, `#enterprise-it`

---

<a id="item-tech-news-4"></a>
### [Anthropic 将限制 Claude 协助大模型预训练研究](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

Anthropic 宣布，从下一代 Opus 模型起，Claude 将屏蔽大模型预训练数据、分词器、模型架构、优化器和扩展方面的研究。该限制对用户可见，应用内会自动回退到早期 Claude 模型，API 开发者可选择启用。大部分强化学习和内核工作暂不受影响，但公司预计未来会增加限制，可能包括强化学习。

telegram · zaihuapd · 12月19日 02:45

**「背景」** Anthropic 在官方公告中称，此次是在既有 AI 研究使用防护措施基础上扩大限制，并从下一代 Opus 模型开始屏蔽所有模型规模下的大模型预训练数据、分词器、模型架构、优化器和扩展研究。据 CNBC 报道，公司称此举针对的是“算力乘数”问题，即让开发者用更少算力训练模型的算法改进。

**「影响与限制」** 非大模型的编程和机器学习工作不在限制范围内，Anthropic 的内部研究模型也不受这些限制。公司称，自 Claude Fable 5.2 发布以来已调整公开模型的训练，目标是让模型在该领域不大幅超过 Claude Opus 5.5。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic`, `#LLM pretraining`, `#AI safety`, `#model access`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Panoptic 与 EVAA 遭独立攻击，合计损失超 150 万美元](https://www.theblock.co/news/defi/2026-12-19-audited-defi-protocols-panoptic-and-evaa-lose-over-1-5-million-in-separate-exploits-456225) ⭐️ 5.0/10

据 The Block 报道，两个经过审计的去中心化金融（DeFi）协议 Panoptic 和 EVAA 在各自独立的攻击中合计损失超过 150 万美元；报道未披露各协议的具体损失金额或攻击机制。

rss · The Block \(加密市场\) · 12月19日 21:47

**「背景」** 据 Chainalysis 报告，2026 年 1 月至 12 月初，黑客窃取的加密资产达到创纪录的 100 亿美元，而 2025 年全年为 43.4 亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/hackers-stole-record-10-billion-in-cryptocurrency-in-2026/">Hackers Stole Record $10 Billion in Cryptocurrency in 2026 | ForkLog</a></li>

</ul>
</details>

**标签**: `#DeFi`, `#security exploits`, `#crypto losses`, `#smart contract risk`

---

<a id="item-finance-news-2"></a>
### [Gala Games 以太坊桥遭攻击，约 450 万美元被转走](https://www.theblock.co/news/defi/2026-12-19-gala-games-hacker-nets-4-5-million-in-exploit-that-researcher-links-to-recent-fusionist-attack-456215) ⭐️ 4.0/10

据报道，一名黑客在 Gala Games 暂停其以太坊桥后重新将其启用，并转走约 450 万美元；一名研究人员称此次攻击与近期 Fusionist 遭攻击事件有关。

rss · The Block \(加密市场\) · 12月19日 18:32

**「背景」** 一名链上分析师将此次攻击与 11 月 22 日的 Fusionist 跨链桥事件联系起来，称两起事件都利用了跨链桥漏洞、涉及游戏平台并共用下游钱包（tool-1-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/gala-bridge-hacked-for-5-8m-suspected-same-attacker-behind-fusionist-bridge-attack">Gala Bridge Hacked for $5.8M, Suspected Same Attacker ... | KuCoin</a></li>

</ul>
</details>

**标签**: `#crypto exploit`, `#Gala Games`, `#Ethereum bridge`, `#Fusionist`, `#DeFi security`

---

<a id="item-finance-news-3"></a>
### [Canton Network 启用抗量子签名，但用户需迁移资产至兼容钱包](https://www.theblock.co/news/ecosystems/2026-12-19-canton-network-activates-post-quantum-signatures-11-days-after-fast-tracking-rollout-456221) ⭐️ 3.0/10

Canton Network 在加速推进上线 11 天后启用了抗量子签名，但持有者必须将资产转移到兼容钱包才能使用这一新功能。

rss · The Block \(加密市场\) · 12月19日 23:08

**「背景」** 据 KuCoin 报道，Canton Network 于 12 月 9 日发布 0.10.6 版本升级，并计划在 12 月 19 日前于主网启用 ML-DSA 65 后量子签名，未升级的节点将被暂停。

**「影响」** 持有 Canton 资产的用户若想使用新的抗量子签名，需要将资产转移到兼容的钱包；仅网络激活本身不会自动为现有持仓提供保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/ru/news/flash/canton-network-to-activate-post-quantum-signatures-in-december-targeting-full-pqc-support-by-july-2027">Canton Network активирует постквантовые подписи... | KuCoin</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#blockchain security`, `#post-quantum cryptography`, `#Canton Network`

---

<a id="item-finance-news-4"></a>
### [比特币量子升级提案修订，休眠地址转出 9200 万美元](https://www.theblock.co/newsletters/the-daily/2026-12-19-bitcoin-waystone-quantum-plan-drops-tripwireold-btc-wallets-move-92-million-more-crypto-news-456197) ⭐️ 3.0/10

据 The Block 加密货币简报，比特币开发者在社区反对后修订了一项量子升级提案，移除了其中的“Tripwire”机制；同时，休眠超过十年的比特币地址转出了价值 9200 万美元的比特币。

rss · The Block \(加密市场\) · 12月19日 05:30

**「背景」** 据 Decrypt 报道，比特币开发者 Pieter Wuille 发布了名为“Waystone”的修订版量子抗性升级草案，在收到“大量反对意见”后移除了用于停用新 P-521 曲线的“Tripwire”机制。另据 The Block 报道，四个长期休眠的比特币地址在周四晚间至周五早间的八个多小时内合计转出 2,037.79 BTC，价值约 9,180 万美元，为十余年来首次活动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://decrypt.co/385362/bitcoin-developers-drop-tripwire-in-revised-quantum-era-upgrade-plan-dubbed-waystone">Bitcoin Developers Drop &#x27; Tripwire &#x27; in Revised Quantum -Era Upgrade ...</a></li>
<li><a href="https://www.theblock.co/news/markets/2026-12-18-four-dormant-bitcoin-addresses-move-nearly-92-million-in-btc-for-the-first-time-in-over-a-decade-456093">Four dormant Bitcoin addresses move nearly $ 92 million in BTC for...</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#cryptocurrency`, `#quantum computing`, `#wallet activity`

---

<a id="item-finance-news-5"></a>
### [Base 与 Arbitrum 推进抗量子钱包升级](https://decrypt.co/385513/base-arbitrum-quantum-proof-crypto-wallets-2027) ⭐️ 3.0/10

据 Decrypt 报道，以太坊扩容网络 Base 和 Arbitrum 正在推进抗量子钱包升级，目标是在 2027 年前完成。报道未披露具体技术方案、时间表或资金来源。

rss · Decrypt \(加密市场\) · 12月19日 15:01

**「背景」** 据 Decrypt 报道，Base 计划在 2027 年第一季度支持抗量子账户，Coinbase、Ledger 和 Uniswap 是其工作组的创始成员；Arbitrum 的拟议升级则允许用户在不更换钱包地址、不转移资金的情况下注册新的加密密钥。

**「影响」** 若升级按计划推进，Base 用户可能需要在 2027 年第一季度迁移现有账户，以使用抗量子签名；钱包服务商和交易所也需相应支持新的安全方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://decrypt.co/385513/base-arbitrum-quantum-proof-crypto-wallets-2027">Base and Arbitrum Race to Quantum-Proof Your Crypto Wallet by ...</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/17/coinbase-s-base-enlists-aave-uniswap-and-31-others-to-prepare-for-quantum-threats">Coinbase’s Base forms 33-member group to ready wallets for...</a></li>
<li><a href="https://in.tradingview.com/news/coinpedia:5f6eb27d1094b:0-34-4-of-ethereum-supply-faces-potential-quantum-risk-glassnode-finds/">34.4% of Ethereum Supply Faces Potential Quantum Risk, Glassnode...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#blockchain infrastructure`, `#quantum computing`, `#Ethereum scaling`

---