---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 145 items, 25 important content pieces were selected

---

**Technology News**
1. [Astral&\#x27;s ty Python type checker reaches 1.0](#item-tech-news-1) ⭐️ 8.0/10
2. [AT Protocol Launches Spaces Public Beta for Private, Group-Scoped Data](#item-tech-news-2) ⭐️ 8.0/10
3. [Amazon Releases Ergo, a 1.1T-Parameter Open-Weights Model](#item-tech-news-3) ⭐️ 8.0/10
4. [Tencent to Shift Up to Half of Nvidia Budget to Domestic Chips](#item-tech-news-4) ⭐️ 8.0/10
5. [NSA Urges Immediate Move to Post-Quantum Cryptography](#item-tech-news-5) ⭐️ 7.0/10
6. [Blog Post Argues Code-Generated Illustrations Beat Image Models](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepMind&\#x27;s CellGemma targets cancer therapy discovery](#item-tech-news-7) ⭐️ 7.0/10
8. [MolmoWeb 2: AllenAI&\#x27;s Open Visual Web Agent Trained with RL](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI announces GPT-6.2 Cyber security model](#item-tech-news-9) ⭐️ 7.0/10
10. [CAS institutes report 1 Tbps laser downlink experiment](#item-tech-news-10) ⭐️ 7.0/10
11. [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Model](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett, Billionaire Investor and Berkshire Icon, Dies at 96](#item-finance-news-1) ⭐️ 8.0/10
2. [FDIC Chair Seeks Clarity on Stablecoin Bank Failures](#item-finance-news-2) ⭐️ 7.0/10
3. [OCC to Review World Liberty Financial&\#x27;s USD1 Stablecoin Depeg](#item-finance-news-3) ⭐️ 6.0/10
4. [US Bitcoin ETFs See $4.18 Billion in Outflows Over 10 Days](#item-finance-news-4) ⭐️ 6.0/10
5. [Fed&\#x27;s Bowman Warns Stablecoin Rules May Miss GENIUS Act Start Date](#item-finance-news-5) ⭐️ 6.0/10
6. [Alpaca Gains FINRA Approval to Custody and Clear Tokenized Stocks](#item-finance-news-6) ⭐️ 6.0/10
7. [FBI Warns of Fake European VCs Targeting US Startups](#item-finance-news-7) ⭐️ 6.0/10
8. [New York Court Limits Kalshi Sports Markets to Users 21 and Older](#item-finance-news-8) ⭐️ 6.0/10
9. [Bitcoin ETFs Post Record $6.2 Billion Monthly Outflows](#item-finance-news-9) ⭐️ 6.0/10
10. [Binance Serves Legal Notices to Bitcoin Addresses Tied to $6.4 Billion Hack](#item-finance-news-10) ⭐️ 6.0/10
11. [Binance Kept Executive After Suspicious Transfers, NYT Reports](#item-finance-news-11) ⭐️ 6.0/10
12. [Canada Detects Suspected AI-Assisted Cyberattacks on Government Networks](#item-finance-news-12) ⭐️ 6.0/10
13. [AMF Survey: At Least a Fifth of French Adults Have Used Crypto](#item-finance-news-13) ⭐️ 5.0/10
14. [Tether CEO: $3 Billion in Investments Now Worth Over $20 Billion](#item-finance-news-14) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Astral&\#x27;s ty Python type checker reaches 1.0](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral&\#x27;s ty, a fast type checker for Python, has reached version 1.0, and Astral now recommends it for production use. According to the announcement quoted in the post, ty is now the default and most widely deployed type checker at OpenAI, covering many millions of lines of critical Python, and migrating internally produced a median 24x speedup and a 73% reduction in peak memory usage. ty includes built-in Django support, but that support requires the django-types package to also be installed. These speed and memory figures are Astral&\#x27;s own reported results rather than independently measured ones.

rss · Simon Willison · Dec 1, 21:53

**「Background」** ty is Astral&\#x27;s Python type checker and language server, written in Rust; Astral is also known for the uv package manager and the Ruff linter and formatter. The 1.0 release is the project&\#x27;s first stable version, following a beta phase whose improvements Astral summarizes in its announcement.

**「Impact」** Python teams evaluating ty for production should note that Django support depends on installing django-types alongside ty, so existing Django projects need that extra dependency before relying on ty&\#x27;s Django-aware checking.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://github.com/astral-sh/ty/releases">Releases · astral-sh/ty · GitHub</a></li>

</ul>
</details>

**Tags**: `#python`, `#type-checking`, `#developer-tools`, `#astral`, `#django`

---

<a id="item-tech-news-2"></a>
### [AT Protocol Launches Spaces Public Beta for Private, Group-Scoped Data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has launched a public beta of Spaces, a model for private and selectively shared data on a network where everything published was previously public and mirrored across the public network. A space is a group that other users can join, granting them permission to read data hosted on a user&\#x27;s own PDS \(Personal Data Server\), including the free Bluesky-hosted bsky.social. The protocol&\#x27;s own description says a space can range from a personal journal to a community of thousands or millions. The announcement frames Spaces as a platform for developers to build on rather than an end-user feature.

rss · Simon Willison · Dec 1, 20:48

**「Background」** AT Protocol is the open protocol and network underlying Bluesky, and until this beta, data published through it was public and mirrored across the network. The new Spaces model keeps private data on a user&\#x27;s own Personal Data Server \(PDS\), with the free Bluesky-hosted bsky.social being the most popular host, and grants read access to members of a space. The source describes Spaces as a platform for developers to build on rather than an end-user feature.

**「Developer Impact」** Because private data stays on the user&\#x27;s PDS and access is granted through space membership, developers building on AT Protocol can now design applications around group-scoped sharing without moving data off the network. The beta is aimed at builders, so practical behavior and tooling for these spaces will be tested by early applications rather than by a finished consumer product.

**「Community Reaction」** Commenters on Hacker News were broadly positive, with one saying they had used the Spaces alpha with friends to build small apps and expected interoperable community projects to follow. Others pointed to the visual Spaces guide as a clear explanation of the model, suggested private repositories at tangled.org as a use case, and asked why an encrypted-archive approach stored anywhere on ATProto would not work instead.

**Tags**: `#at-protocol`, `#bluesky`, `#decentralized-social`, `#privacy`, `#open-protocol`

---

<a id="item-tech-news-3"></a>
### [Amazon Releases Ergo, a 1.1T-Parameter Open-Weights Model](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

Amazon announced Ergo at re:Invent on December 1, its first self-developed open-weights model. Ergo is a mixture-of-experts model with 1.1 trillion total parameters and 55 billion active per token, and it is available on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens. Amazon claims Ergo ranks first or second among open-weights models, behind Moonshot&\#x27;s Kimi, and says running code on it costs one-tenth of Claude Opus 5.5 and 10% less than Kimi K3.1 Pro; these benchmark and cost claims come from Amazon and were not independently verified in the source. Media coverage framed Ergo as a US alternative to Chinese open models as US restrictions on those models are under consideration.

telegram · zaihuapd · Dec 2, 02:00

**「背景」** Ergo 是亚马逊首个自研开放权重模型，采用混合专家（MoE）架构，总参数 1.1 万亿，每个 token 激活 550 亿参数。据外部报道，其权重以免费的 Amazon Ergo Open-Weights License 发布，允许运行、微调、修改、再分发并用于商业产品，前提是遵守可接受使用政策；模型既可在自有硬件上运行，也可通过 Bedrock 使用。

**「Impact」** Developers who want a US-origin open-weights option can now access Ergo through Amazon Bedrock at $1 per million input tokens and $3 per million output tokens, rather than downloading weights to run locally. Amazon&\#x27;s claim that Ergo trails only Moonshot&\#x27;s Kimi among open-weights models, and its cost comparison against Claude Opus 5.5 and Kimi K3.1 Pro, are vendor benchmark claims that the source does not independently verify.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/amazon-unveils-ergo-a-1-1-trillion-parameter-open-weight-ai-model/">Amazon unveils Ergo , a 1 . 1 trillion - parameter open - weight AI model</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model">Amazon &#x27;s open - weight 1 . 1 T Ergo model beats GPT-5.5 by 18% in...</a></li>
<li><a href="https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model">Amazon Announces Ergo , a 1 . 1 Trillion Parameter Open Model</a></li>

</ul>
</details>

**Tags**: `#open-weights`, `#large-language-models`, `#amazon`, `#mixture-of-experts`, `#ai-industry`

---

<a id="item-tech-news-4"></a>
### [Tencent to Shift Up to Half of Nvidia Budget to Domestic Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

According to a Reuters report relayed via Telegram, Tencent, Alibaba, and ByteDance are redirecting part of their 2027 Nvidia chip and compute budgets toward domestic Chinese chips after the US tightened restrictions on renting high-end compute in overseas data centers. Tencent had planned to spend at least 30 billion RMB on Nvidia chips next year and now intends to move up to half of that budget to domestic suppliers, including Huawei and Enflame; Alibaba is increasing use of its in-house T-Head chips, and ByteDance is expanding in-house development while continuing to buy from Huawei and Cambricon. The report says domestic capacity remains constrained by tighter advanced-node foundry access and limited domestic expansion, so it may not meet demand in the near term, and it adds that Tencent&\#x27;s total spending next year is expected to decline while Alibaba may lower its long-term 20 GW data-center target. These are forward-looking plans from a single relayed report and should not be treated as confirmed figures.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** The reported budget shift follows earlier large-scale Nvidia purchasing by the same companies: a Reuters exclusive cited in October 2026 coverage said ByteDance, Alibaba, and Tencent had placed more than US$35 billion worth of Nvidia chip orders. US export restrictions have since tightened further, with Nvidia reportedly halting AI chip server shipments to four Southeast Asian countries in late November 2026 after new curbs. Beijing has separately encouraged use of homegrown chips, which frames the domestic substitution described in the current report.

**「Impact」** If the reported plans proceed, Chinese cloud and AI operators would depend more on Huawei, Cambricon, Enflame, and in-house designs for training and inference capacity, while Nvidia&\#x27;s addressable Chinese data-center demand would shrink. The cited constraint on domestic advanced-node capacity suggests buyers should expect continued supply limits and possible delays in scaling domestic compute through 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bnnbloomberg.ca/business/company-news/2026/10/20/bytedance-alibaba-tencent-place-over-us35-billion-worth-of-nvidia-chip-orders-reuters-exclusive/">ByteDance , Alibaba , Tencent order Nvidia chips : Reuters</a></li>
<li><a href="https://www.forbes.com/sites/siladityaray/2026/11/26/nvidia-reportedly-halts-ai-chip-shipments-to-southeast-asia-as-us-tightens-china-curbs/">Nvidia Halts Server Shipments To 4 Southeast Asian Countries Amid...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#semiconductors`, `#export controls`, `#China tech`, `#data centers`

---

<a id="item-tech-news-5"></a>
### [NSA Urges Immediate Move to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 7.0/10

The NSA issued a press release advising organizations to begin transitioning to post-quantum cryptography now, framing the guidance around adversaries already collecting encrypted data for later decryption rather than any current break of RSA or ECDSA. The release offers no technical detail on algorithms, parameters, or deadlines, and community commenters note its language calls for a &quot;transition&quot; and prioritizing implementation rather than declaring existing cryptography immediately unsafe. A separate press release cited by a commenter states the agency&\#x27;s assessment, made in consultation with technology companies, is that recent advances do not present an immediate and widespread threat.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** The NSA&\#x27;s guidance builds on an earlier policy framework: as mandated by Committee on National Security Systems Policy 15, all new commercial National Security Systems must be capable of supporting quantum-resistant algorithms starting in 2027, with legacy systems that cannot support them phased out by 2030. The new release shifts the emphasis from those deadlines to accelerating migration now, and it applies specifically to NSS owners, operators, and vendors rather than to all organizations.

**「Practical impact」** Organizations relying on managed edge providers may already have hybrid post-quantum key agreement in place: Cloudflare has enabled it by default on domains served through its network, though adoption still depends on client support. That leaves internal endpoints such as SSH, WireGuard, and IKEv2, which the guidance does not address with configuration specifics, as the likely gap for administrators to inventory and plan for.

**「Community Discussion」** Commenters read the guidance as a &quot;where there&\#x27;s smoke there&\#x27;s fire&quot; signal that will accelerate enterprise adoption, while stressing the absence of language demanding an immediate stop to non-PQC use. Others asked for practical guides to configuring hybrid algorithms across TLS, WireGuard, SSH, and IKEv2, and one noted that BitLocker defaulted to AES-128 on a new machine, questioning the choice given hardware AES acceleration.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://shattered.io/cloudflare-post-quantum-dnssec-tls-2026/">Cloudflare Post - Quantum DNSSEC: 2,420-Byte Signatures</a></li>
<li><a href="https://www.buildmvpfast.com/blog/post-quantum-encryption-deadline-saas-nist-compliance-2026">Post - Quantum Encryption NIST FIPS SaaS Migration</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum">Post - Quantum Encryption Worldwide | Cloudflare Radar</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security`, `#TLS`, `#government policy`, `#migration`

---

<a id="item-tech-news-6"></a>
### [Blog Post Argues Code-Generated Illustrations Beat Image Models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison&\#x27;s blog post argues that LLM-generated code for illustrations—such as SVG or HTML output—is more useful than image-model output because the results are editable and verifiable. He also notes that Anthropic chose not to offer a text-to-image model at all, despite OpenAI&\#x27;s ChatGPT Images and Gemini&\#x27;s Nano Banana, and argues this hasn&\#x27;t hurt Anthropic because regular Claude is good enough at producing visual design assets from code for business customers. The post is an argument rather than a measured comparison, and the accompanying Hacker News thread debates whether the output actually looks good.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Background」** The post builds on a known capability: Claude can produce SVG and HTML code in its Artifacts panel, which users have documented as a way to generate vector art and diagrams rather than raster images. The debate hinges on that distinction—code output is editable and inspectable, while image-model output is not—and on Anthropic&\#x27;s decision not to ship a text-to-image model alongside competitors such as OpenAI&\#x27;s ChatGPT Images and Google&\#x27;s Nano Banana.

**「Impact」** For teams producing design assets, the post&\#x27;s argument points to a workflow trade-off: code-based output can be edited and checked directly, while image-model output is harder to verify or adjust. Commenters note that LLMs can also drive existing tools such as Darktable, Blender, and FreeCAD, letting users tweak parameters without fully understanding the generated code.

**「Community Discussion」** A commenter who left Figma to build an image-model-based UI design tool agreed that code-driven results are editable but disputed whether they are good, arguing LLMs &quot;tend to fall flat&quot; without something verifiable to work toward. Another commenter said the output &quot;looks exactly like an LLM image, the kind we now see on so many restaurants&\#x27; menus,&quot; while others reported success having LLMs drive tools like Darktable, Blender, and FreeCAD.

<details><summary>References</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2026/06/claude-image-generation/">Claude Image Generation: How to Create Art with Code</a></li>
<li><a href="https://www.svggenie.com/blog/create-svg-with-claude-ai">How to Create SVGs with Claude AI: Artifacts, Code, and ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLM`, `#generative-ai`, `#design-tools`, `#software-engineering`

---

<a id="item-tech-news-7"></a>
### [DeepMind&\#x27;s CellGemma targets cancer therapy discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind has published a model page for CellGemma, presented as a tool to help accelerate discovery of new cancer therapies. The supplied material contains only the title, URL, and Hacker News comments, with no paper details, benchmark numbers, model size, or availability terms, so the model&\#x27;s actual capabilities and novelty cannot be verified from this source. Commenters who say they read the paper raise specific methodological concerns, including that several comparison models fail to beat a mean-shift baseline and that CellGemma receives mean expression context that some baselines do not. Treat the announcement as a vendor presentation rather than an independently confirmed result.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** CellGemma is Google DeepMind&\#x27;s open biological foundation model for predicting how human cells respond to candidate treatments, intended to let researchers screen drugs and gene targets virtually. According to its model card, it is a lightweight, non-conversational model built on the Gemma 4 E4B architecture and fine-tuned to process baseline gene expression alongside perturbation information. The Hacker News discussion focuses on evaluation: one commenter who read the paper says several compared models fail to beat a mean-shift baseline, while CellGemma receives mean expression across contexts in its input window.

**「What to watch」** For researchers evaluating CellGemma, the practical question raised in discussion is baseline fairness: whether reported gains hold against a mean-shift baseline and against models given comparable context. Until the paper&\#x27;s benchmarks and input conditions are checked, the model&\#x27;s advantage over simpler predictors remains unestablished.

**「Community discussion」** Commenter LarsDu88, who says they read the paper, argues that many comparison models fail to beat a mean-shift baseline and that CellGemma is supplied mean expression across contexts, making the mean baseline the key bar to clear. Other commenters are skeptical of high-level cell modeling in general, with brunohaid questioning reliance on layers of abstraction and awongh asking how effects can be predicted from such high-level inputs; meowface and akie are more positive about the direction.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#machine learning`, `#biomedical`, `#DeepMind`, `#model evaluation`

---

<a id="item-tech-news-8"></a>
### [MolmoWeb 2: AllenAI&\#x27;s Open Visual Web Agent Trained with RL](https://huggingface.co/blog/allenai/molmoweb2) ⭐️ 7.0/10

AllenAI published a Hugging Face blog post introducing MolmoWeb 2, described as an open visual web agent trained with reinforcement learning. The available material is limited to the post&\#x27;s title and source metadata: no benchmark results, architecture details, model sizes, licensing terms, or comparisons with other agents were provided. It is therefore not possible to verify the claimed capabilities or determine how MolmoWeb 2 differs from earlier open web agents. The announcement should be treated as a stated release plan or introduction rather than a confirmed, measured capability.

rss · HuggingFace Blog · Dec 2, 15:59

**「Background」** MolmoWeb 2 follows AllenAI&\#x27;s earlier MolmoWeb, an open visual web agent that navigates browsers using screenshots alone and shipped alongside MolmoWebMix, described as the largest public dataset for training web agents. That earlier release was positioned as a family of fully open multimodal web agents reporting state-of-the-art results among comparable open-weight-only models. The new post&\#x27;s title indicates the successor adds reinforcement learning training, but the supplied material contains no details on architecture, benchmarks, or how it differs technically from the first version.

**「Practical impact」** Because the supplied material contains only a title and source metadata, no concrete consequence for users or developers can be established. The referenced external results describe the earlier MolmoWeb release, not MolmoWeb 2, so they cannot be used to attribute capabilities, benchmarks, or compatibility to this announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://allenai.org/blog/molmoweb">MolmoWeb : An open agent for automating web tasks | Ai 2</a></li>
<li><a href="https://huggingface.co/allenai/MolmoWeb-8B-Native">allenai / MolmoWeb -8B-Native · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#web agents`, `#reinforcement learning`, `#open models`, `#vision-language`, `#AI agents`

---

<a id="item-tech-news-9"></a>
### [OpenAI announces GPT-6.2 Cyber security model](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 7.0/10

OpenAI announced GPT-6.2 Cyber, a cybersecurity-focused model it says has stronger security capabilities and higher token efficiency. Eligible customers can get early access through the OpenAI API, Codex, and Amazon Bedrock. As part of an expanded AWS partnership, OpenAI will provide up to $25 million in AWS cloud credits for cybersecurity projects in critical service industries. The item is a brief secondhand summary with no benchmarks, technical detail, or independent verification, and the model name and performance claims are unconfirmed by the supplied content.

telegram · zaihuapd · Dec 2, 02:10

**「Background」** OpenAI&\#x27;s own re:Invent announcement describes GPT-6.2 Cyber as &quot;coming soon&quot; to Amazon Bedrock, with stronger performance on cyber tasks and more efficient token use, while Amazon Bedrock Managed Agents for OpenAI entered public preview. A separate report says an earlier GPT-6 Cyber model had already become available through Bedrock, and that OpenAI gave no specific release date for GPT-6.2 Cyber. The source item&\#x27;s claim of early access via API, Codex, and Bedrock is therefore a vendor announcement rather than a confirmed general release.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/openai-aws-reinvent-2026/">OpenAI and AWS expand partnership at re:Invent | OpenAI</a></li>
<li><a href="https://www.hardwareluxx.ru/news/software/browser-und-internet/60975-openai-i-aws-rasshiryayut-sotrudnichestvo-gpt-6-cyber-stala-dostupna-cherez-amazon-bedrock.html">OpenAI и AWS расширяют сотрудничество: GPT - 6 Cyber стала...</a></li>

</ul>
</details>

**Tags**: `#openai`, `#cybersecurity`, `#ai-models`, `#amazon-bedrock`, `#api`

---

<a id="item-tech-news-10"></a>
### [CAS institutes report 1 Tbps laser downlink experiment](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Aerospace Information Research Institute of the Chinese Academy of Sciences, working with several partner institutions, conducted an ultra-high-rate laser communication experiment at the Miyun station of China&\#x27;s remote-sensing satellite ground station network, reaching a peak downlink of 1 Tbps. The team describes this as a domestic record for laser communication rate. The experiment ran under strong atmospheric turbulence and achieved hour-scale stable zero-error communication with transmission efficiency held above 95%. The researchers present the approach as a Tbps-class communications technology path for remote-sensing satellites and 6G satellite networks; the report cites no peer-reviewed publication, and the record claim is scoped to China.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Laser \(free-space optical\) satellite links offer far higher throughput than radio-frequency downlinks, but atmospheric turbulence can disrupt the beam and raise bit errors. The reported experiment was conducted at the Miyun station of China&\#x27;s remote-sensing satellite ground station network, where the team says it sustained hour-scale zero-error transmission under strong turbulence.

**「Impact」** If the reported conditions hold, the result points to a downlink capacity of roughly 1 Tbps for optical ground-station links, a scale relevant to moving large volumes of remote-sensing data and to proposed 6G satellite backhaul. The claim rests on an institutional experiment rather than an independently verified or published measurement, so the 95% efficiency and zero-error figures should be treated as team-reported until further detail is available.

**Tags**: `#laser communication`, `#satellite networks`, `#6G`, `#optical wireless`, `#networking`

---

<a id="item-tech-news-11"></a>
### [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-U1 on December 2, a model that unifies multi-view generation and editing and supports five operation types: transfer, replacement, addition, removal, and movement. Xiaomi claims the model scored highest on its self-built benchmark in overall score, instruction following, and multi-view consistency. It also claims that training Xiaomi-Robotics-1 with editing data, using only 1–8 hours of real demonstrations per task, raised the average success rate on five tasks in unseen environments from 11.1% to 82.2%. These are vendor claims from a short social-media post, with no independent verification or technical detail provided.

telegram · zaihuapd · Dec 2, 11:42

**「Background」** Xiaomi-Robotics-U1 is a 34B-parameter autoregressive model for embodied multi-view editing, which the project describes as the first general embodied editor to support shape-preserving transfer, replacement, and related operations. The model takes robot state, scene descriptions, and visual observations as inputs, and Xiaomi&\#x27;s project page frames the goal as generating scene views from robot state and improving real-robot performance using edited demonstrations. The reported success-rate gain comes from training Xiaomi-Robotics-1 on this edited data, so the 11.1% to 82.2% figure reflects a data-augmentation pipeline rather than the U1 model acting as a robot policy itself.

**「Impact」** The reported result suggests that editing-generated multi-view data could substantially reduce the real demonstration data needed to train embodied policies for new environments, though the 11.1% to 82.2% gain rests on Xiaomi&\#x27;s own benchmark and has not been independently reproduced.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.01730">[2612.01730] Xiaomi-Robotics-U1: Controllable Multi-View ...</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1/blob/main/">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**Tags**: `#embodied-ai`, `#robotics`, `#multi-view-generation`, `#model-release`, `#benchmarks`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, Billionaire Investor and Berkshire Icon, Dies at 96](https://cointelegraph.com/news/warren-buffett-billionaire-investor-dies-at-96?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 8.0/10

Cointelegraph reports that Warren Buffett, the billionaire investor known as the &quot;Oracle of Omaha&quot; for his decades of business success, has died at 96. The report gives no cause, date, or details on succession at Berkshire Hathaway.

rss · Cointelegraph \(加密市场\) · Dec 1, 23:23

**「Background」** Buffett built Berkshire Hathaway into a conglomerate owning dozens of businesses, including insurer Geico, battery maker Duracell and restaurant chain Dairy Queen, and was nicknamed the &quot;Oracle of Omaha&quot; for his long investing record. He was chairman emeritus of the company at the time of his death, according to Forbes.

**「Impact」** Berkshire Hathaway shareholders are the most directly affected: the company announced the death after markets closed, and Greg Abel, already named as Buffett&\#x27;s successor, now leads it as CEO, according to the company&\#x27;s statement and Abel&\#x27;s tribute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jpost.com/international/article-916801">Warren Buffett , the ‘ Oracle of Omaha ’ who bet big on Israel’s Iscar...</a></li>
<li><a href="https://www.forbes.com/profile/warren-buffett/">Warren Buffett</a></li>
<li><a href="https://www.outlookindia.com/international/what-happens-to-berkshire-hathaway-after-warren-buffett-death-greg-abel-howard-buffett-cash-pile-shares-voting-control">Warren Buffett Dies: Greg Abel Leads Berkshire Hathaway As ...</a></li>
<li><a href="https://seekingalpha.com/news/4678465-berkshire-hathaways-statement-and-greg-abels-tribute-to-warren-buffett">Berkshire Hathaway’s statement and Greg Abel’s tribute to ...</a></li>
<li><a href="https://finance.yahoo.com/markets/live/warren-buffett-dies-tributes-mourning-the-oracle-of-omaha-pour-in-from-greg-abel-tim-cook-and-others-131051908.html?fr=sycsrp_catchall">Warren Buffett dies: Tributes mourning the &#x27;Oracle of Omaha ...</a></li>

</ul>
</details>

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#obituary`, `#markets`, `#investing`

---

<a id="item-finance-news-2"></a>
### [FDIC Chair Seeks Clarity on Stablecoin Bank Failures](https://www.theblock.co/news/regulation/2026-12-02-fdic-chair-says-insurance-fund-should-not-cover-uninsured-stablecoin-issuing-bank-failures-449003) ⭐️ 7.0/10

FDIC Chair Travis Hill urged lawmakers to amend the GENIUS Act to clarify how the FDIC would treat failed uninsured banks that issue payment stablecoins. The proposal concerns whether the deposit insurance fund should cover such failures; it is a policy request, not an enacted rule.

rss · The Block \(加密市场\) · Dec 2, 10:37

**「Background」** The GENIUS Act, adopted in 2025, classifies payment stablecoins as neither securities nor commodities and leaves their federal oversight to banking regulators. FDIC Chairman Travis Hill had previously said the agency planned to propose a rule clarifying that payment stablecoins under the act do not qualify for &quot;pass-through&quot; deposit insurance, which extends coverage to underlying depositors.

**「Impact」** If Congress adopts the change, holders of payment stablecoins issued by uninsured national banks would face resolution without the Deposit Insurance Fund covering costs, unlike depositors at insured banks. The proposal is not yet law.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lw.com/en/insights/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us">The GENIUS Act of 2025 Stablecoin Legislation Adopted in the US</a></li>
<li><a href="https://www.jdsupra.com/legalnews/fdic-s-hill-targets-stablecoin-pass-7846901/">FDIC ’s Hill targets stablecoin ‘pass‑through’ insurance in... - JDSupra</a></li>
<li><a href="https://financefeeds.com/fdic-insurance-fund-stablecoin-bank-failures/">FDIC&#x27;s Hill Flags GENIUS Act Gap on Stablecoin Bank Failures</a></li>
<li><a href="https://www.analyticsinsight.net/news/fdic-chair-seeks-genius-act-amendment-over-stablecoin-bank-failures">FDIC Chair Seeks GENIUS Act Amendment Over Stablecoin Bank ...</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#FDIC`, `#GENIUS Act`, `#banking regulation`, `#deposit insurance`

---

<a id="item-finance-news-3"></a>
### [OCC to Review World Liberty Financial&\#x27;s USD1 Stablecoin Depeg](https://cointelegraph.com/news/occ-trump-usd1-world-liberty-scrutiny?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

The Office of the Comptroller of the Currency \(OCC\) plans to review the depeg of USD1, the stablecoin issued by Trump family-backed World Liberty Financial, after it slid to $0.94, according to Cointelegraph. The review comes as the firm seeks to take over stablecoin issuance from BitGo, and as lawmakers question its bank charter.

rss · Cointelegraph \(加密市场\) · Dec 2, 10:32

**「Background」** The review follows USD1&\#x27;s slide to $0.94, a depeg that coincided with a sharp decline in World Liberty&\#x27;s WLFI token amid concerns over a large WLFI-backed loan on Dolomite, according to the reports. Lawmakers have also questioned the ownership of World Liberty&\#x27;s proposed bank and the OCC&\#x27;s due diligence before granting preliminary approval.

**「Impact」** The review targets BitGo Bank &amp; Trust, the OCC-regulated issuer of USD1, so its outcome could affect the bank&\#x27;s ability to keep issuing the stablecoin and, by extension, holders of USD1 and World Liberty&\#x27;s planned takeover of issuance. Separately, USD1&\#x27;s supply shrank by $430 million after the depeg, according to Coinotag.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/occ-trump-usd1-world-liberty-scrutiny">OCC to Review Trump-Backed World Liberty’s USD1 Depeg</a></li>
<li><a href="https://crypto.news/us-occ-to-examine-world-liberty-financials-usd1-stablecoin-after-depeg/">US OCC to examine World Liberty Financial’s USD1 stablecoin ...</a></li>
<li><a href="https://coin360.com/news/occ-world-liberty-usd1-depeg-review">OCC Plans Review of World Liberty’s USD1 Depeg</a></li>
<li><a href="https://www.unlock-bc.com/en/occ-to-examine-usd1-issuer-after-stablecoin-depeg">OCC to Examine USD1 Issuer After Stablecoin Depeg</a></li>
<li><a href="https://en.coinotag.com/occ-to-examine-usd1-after-wlfi-depeg-to-0-94">OCC to Examine USD1 After Depeg Tied to WLFI - COINOTAG</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#crypto regulation`, `#OCC`, `#World Liberty Financial`, `#BitGo`

---

<a id="item-finance-news-4"></a>
### [US Bitcoin ETFs See $4.18 Billion in Outflows Over 10 Days](https://cointelegraph.com/markets/btc-etf-outflow-streak-near-record-25-losses?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

US spot Bitcoin ETFs recorded $4.18 billion in outflows over 10 trading days, a streak nearing a record, according to Cointelegraph. Glassnode suggested the exits may reflect hedge funds leaving, as holders face 25% losses.

rss · Cointelegraph \(加密市场\) · Dec 2, 08:32

**「Background」** US spot Bitcoin ETFs previously set their longest outflow streak on record in 2026, with 13 straight days of net withdrawals from May 15 through June 3 that pulled roughly $4.4 billion from the funds \(tool-1-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/bitcoin-etf-worst-monthly-outflows/">US-listed Bitcoin ETFs face worst month of withdrawals since ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#etf`, `#crypto markets`, `#fund flows`, `#glassnode`

---

<a id="item-finance-news-5"></a>
### [Fed&\#x27;s Bowman Warns Stablecoin Rules May Miss GENIUS Act Start Date](https://cointelegraph.com/news/feds-bowman-warns-stablecoin-rules-may-miss-genius-act-start-date?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Federal Reserve Governor Michelle Bowman cautioned that the Fed may not finalize its stablecoin rules before the GENIUS Act takes effect on Jan. 18, while three other US regulators said they remain on schedule.

rss · Cointelegraph \(加密市场\) · Dec 1, 22:25

**「Background」** The GENIUS Act, the US law setting rules for payment stablecoin issuers, takes effect on January 18, 2027, and the OCC has already finalized its rule for issuers under its jurisdiction, effective the same day. Fed Governor Michelle Bowman had previously told lawmakers that the Fed&\#x27;s own stablecoin rules were &quot;nearing completion.&quot;

**「Who is affected」** Stablecoin issuers and the businesses and households that hold or transact in dollar-pegged tokens face continued uncertainty over which reserve, oversight and anti-money-laundering rules will apply once the GENIUS Act takes effect on Jan. 18, since the Fed may not have final rules in place by then.

<details><summary>References</summary>
<ul>
<li><a href="https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html">GENIUS Act Regulations: Final Rule | OCC</a></li>
<li><a href="https://www.wolterskluwer.com/en/expert-insights/occ-finalizes-foundational-stablecoin-regulatory-framework-under-the-genius-act">OCC stablecoin rules under the GENIUS Act | Wolters Kluwer</a></li>
<li><a href="https://www.bairdaugustine.com/insights/genius-act-stablecoin-rules-effective-date-2027">GENIUS Act: Stablecoin Rules Take Effect January 18, 2027</a></li>
<li><a href="https://coinedition.com/fed-michelle-bowman-stablecoin-regulation-basel-iii-genius-act/">Fed&#x27;s Bowman Signals Strict New Rules for Stablecoin Issuers</a></li>
<li><a href="https://www.lw.com/en/insights/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us">The GENIUS Act of 2025 Stablecoin Legislation Adopted in the US</a></li>
<li><a href="https://www.daeryunlaw.com/us/practices/detail/stablecoin-regulation">Stablecoin Regulation : What the GENIUS Act Requires Now</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#GENIUS Act`, `#Federal Reserve`, `#US regulation`, `#crypto policy`

---

<a id="item-finance-news-6"></a>
### [Alpaca Gains FINRA Approval to Custody and Clear Tokenized Stocks](https://www.theblock.co/news/regulation/2026-12-02-alpaca-finra-approval-custody-clear-tokenized-stocks-449510) ⭐️ 6.0/10

Alpaca received FINRA approval to custody and clear digital asset securities, including tokenized stocks and the underlying shares, for its broker partners. The approval covers custody and clearing of these assets; the source did not disclose the number of brokers affected or the scale of assets involved.

rss · The Block \(加密市场\) · Dec 2, 16:50

**「Background」** FINRA approved Alpaca Clearing&\#x27;s continuing membership application, letting the firm hold tokenized stocks and their underlying shares under a single regulated clearing relationship for its Broker API and Trading API partners. Tokenized stocks are digital tokens representing shares, and clearing is the back-office process of settling trades and holding assets.

**「Impact」** The approval lets Alpaca&\#x27;s broker partners offer tokenized stocks while Alpaca handles custody and clearing, potentially widening access to US equities for platforms that rely on its infrastructure, such as Binance&\#x27;s US stock rollout, which uses Alpaca for execution, clearing and custody.

<details><summary>References</summary>
<ul>
<li><a href="https://alpaca.markets/blog/alpaca-secures-finra-custody-approval-for-digital-asset-securities/">Alpaca Secures FINRA Approval for Digital Asset Securities</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/02/finra-approves-alpaca-clearing-to-custody-and-clear-tokenized-stocks/">FINRA Approves Alpaca Clearing to Custody and Clear Tokenized ...</a></li>
<li><a href="https://www.wublockchain.xyz/articles/binance-us-stock-market-alpaca-tokenized-securities-bstocks-1824">Binance Enters the US Stock Market : Deconstructing Alpaca , the...</a></li>

</ul>
</details>

**Tags**: `#tokenized securities`, `#FINRA regulation`, `#market infrastructure`, `#digital assets`, `#brokerage`

---

<a id="item-finance-news-7"></a>
### [FBI Warns of Fake European VCs Targeting US Startups](https://www.theblock.co/news/regulation/2026-12-02-fbi-warns-fake-european-vcs-are-targeting-us-startups-in-crypto-theft-scheme-449026) ⭐️ 6.0/10

The FBI warned that scammers posing as European venture capitalists are stealing cryptocurrency from US startups through fake investment deals, spending months negotiating before asking founders in Europe to prove they hold crypto.

rss · The Block \(加密市场\) · Dec 2, 14:55

**「Background」** The FBI said the scammers pose as venture capitalists, spend months negotiating deals, and then ask founders in Europe to prove they hold crypto. The source summary gives no figures on losses or the number of startups affected.

**「Who is affected」** US tech startups seeking funding are the direct targets: the FBI says scammers posing as European venture capitalists negotiate for months, then ask founders to prove they hold crypto, with one report saying the demanded collateral is at least 10% of the proposed funding.

<details><summary>References</summary>
<ul>
<li><a href="https://crypto.news/fbi-fake-european-venture-capitalists-startup-scam/">FBI warns fake European venture capitalists are targeting US ...</a></li>
<li><a href="https://www.yahoo.com/news/us/articles/fbi-warns-crypto-investment-scam-161500899.html?fr=sycsrp_catchall">FBI Warns of Crypto Investment Scam Targeting US Startups</a></li>

</ul>
</details>

**Tags**: `#crypto fraud`, `#FBI warning`, `#venture capital`, `#startups`, `#cybersecurity`

---

<a id="item-finance-news-8"></a>
### [New York Court Limits Kalshi Sports Markets to Users 21 and Older](https://www.theblock.co/news/regulation/2026-12-02-new-york-court-adopts-kalshi-age-limit-448999) ⭐️ 6.0/10

A New York court adopted Kalshi&\#x27;s proposal to restrict its sports prediction markets to users aged 21 and older, through a temporary restraining order that applies only to future trades by New York users. The court is set to hear arguments on January 8 on whether to impose broader restrictions, leaving the wider dispute over state regulation of the platform unresolved.

rss · The Block \(加密市场\) · Dec 2, 10:21

**「Background」** Kalshi is a Manhattan-based prediction market platform launched in July 2021, and sports betting accounted for more than 90% of its site activity and 89% of revenue in 2025, according to Wikipedia. The temporary order applies only to future trades by New York users, and the court is set to hear arguments on January 8 about whether to impose broader restrictions.

**「Who is affected」** New York users under 21 will be barred from Kalshi&\#x27;s sports prediction markets for future trades, while existing positions and the broader question of whether the state can regulate the platform remain unresolved ahead of a January 8 hearing.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://cointelegraph.com/news/new-york-judge-bars-kalshi-from-offering-sports-contracts-to-under-21s">New York Judge Bars Under- 21 s From Kalshi Sports Markets</a></li>
<li><a href="https://cointelegraph.com/news/new-york-judge-bars-kalshi-from-offering-sports-contracts-to-under-21s">New York Judge Bars Under-21s From Kalshi Sports Markets</a></li>
<li><a href="https://dyutam.com/news/new-york-sues-kalshi-illegal-gambling/">New York Sues Kalshi : 8-Count Gambling Case</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#regulation`, `#Kalshi`, `#New York`, `#sports betting`

---

<a id="item-finance-news-9"></a>
### [Bitcoin ETFs Post Record $6.2 Billion Monthly Outflows](https://www.theblock.co/newsletters/the-daily/2026-12-02-bitcoin-etfs-record-6-2-billion-outflows-november-fidelity-hyperliquid-fund-trust-more-crypto-news-448336) ⭐️ 6.0/10

Bitcoin exchange-traded funds \(ETFs\) recorded $6.2 billion in monthly outflows in November, a record for such funds, according to a crypto newsletter. Separately, Fidelity confirmed a trust filing for a Hyperliquid Fund, the same report said.

rss · The Block \(加密市场\) · Dec 2, 05:11

**「Background」** U.S. spot bitcoin ETFs began trading in January 2024, and November&\#x27;s $6.2 billion net outflow was their largest monthly withdrawal since launch, exceeding the prior record of $4.51 billion set in June 2026, according to SoSoValue data cited by ForkLog.

**「Who is affected」** The outflows hit holders of US spot bitcoin ETFs, who saw fund assets shrink as investors pulled money out; the record monthly figure also signals weaker demand from the retail and institutional buyers these funds rely on.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theblock.co/news/markets/2026-12-01-spot-bitcoin-etfs-report-worst-month-on-record-november-447656">Spot bitcoin ETFs report worst month on record with $ 6 . 2 billion in...</a></li>
<li><a href="https://forklog.com/en/record-monthly-outflow-from-spot-bitcoin-etfs/">Record Monthly Outflow from Spot Bitcoin ETFs | ForkLog</a></li>
<li><a href="https://thebitjournal.com/bitcoin-etf-outflows-2026/">Bitcoin ETF outflows leave 2026 flows $502M negative</a></li>
<li><a href="https://btc-pulse.com/bitcoin/bitcoin-etf-flows-november-2026/">Bitcoin ETF Flows November 2026: Daily Data By Fund</a></li>
<li><a href="https://www.outlookmoney.com/invest/bitcoin-etfs-see-494-billion-outflows-in-november-what-it-means-for-crypto-investors">Bitcoin ETFs See $4.94 Billion Outflows In November: What It ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin ETFs`, `#crypto markets`, `#fund flows`, `#Fidelity`, `#Hyperliquid`

---

<a id="item-finance-news-10"></a>
### [Binance Serves Legal Notices to Bitcoin Addresses Tied to $6.4 Billion Hack](https://www.theblock.co/news/regulation/2026-12-01-binance-dusts-thousands-bitcoin-addresses-court-orders-tied-6-4-billion-hack-448314) ⭐️ 6.0/10

Binance&\#x27;s lawyers are reportedly using tiny onchain Bitcoin transactions to deliver court-ordered legal notices to thousands of addresses linked to a hack the exchange says involved $6.4 billion, though the notices themselves cannot move the stolen coins.

rss · The Block \(加密市场\) · Dec 1, 18:50

**「Background」** Binance suffered a hack on October 29, 2026, in which attackers tied to North Korea drained roughly $6.4 billion, according to Yahoo Finance. Abu Dhabi Global Market Courts authorized blockchain-based legal service on November 18, requiring asset holders to surrender stolen funds within 14 days, Gate reported.

**「Who is affected」** The notices target 23,444 Bitcoin addresses holding roughly $1.3 billion in BTC, according to CryptoSlate, part of a $6.5 billion worldwide freezing injunction. Because Bitcoin&\#x27;s decentralized design blocks direct enforcement, Binance must rely on third parties to act on the orders, so recovery of the stolen funds remains uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/binance-hack-everything-know-biggest-150102418.html?fr=sycsrp_catchall">Binance Hack: Everything You Need to Know About the Biggest ...</a></li>
<li><a href="https://www.gate.com/news/detail/binance-serves-court-orders-to-23444-hack-addresses-via-bitcoin-dust-26028454">Binance Serves Court Orders to 23,444 Hack Addresses via ...</a></li>
<li><a href="https://cryptoslate.com/binance-uses-bitcoin-itself-to-serve-north-korean-hackers-with-a-6-5-billion-court-order/">Binance uses Bitcoin itself to serve North Korean hackers ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4495343-binance-bitcoin-hack-recovery-court-notices/">Binance pursues recovery of hacked bitcoin with court-linked ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#Binance`, `#hacks and exploits`, `#legal enforcement`, `#bitcoin`

---

<a id="item-finance-news-11"></a>
### [Binance Kept Executive After Suspicious Transfers, NYT Reports](https://decrypt.co/384377/binance-executive-moved-money-drug-traffickers-nyt) ⭐️ 6.0/10

The New York Times reported that Binance kept executive José David Roa Santana for more than a year after U.S. authorities flagged his account for moving hundreds of thousands of dollars tied to users sending funds to Tren de Aragua. Binance said it investigated the transfers, restricted the executive&\#x27;s account and cooperated with law enforcement.

rss · Decrypt \(加密市场\) · Dec 1, 20:36

**「Background」** Tren de Aragua is a Venezuela-origin transnational criminal organization that the U.S. Treasury sanctioned in July 2024 as a significant transnational criminal group. The New York Times report alleges Binance continued to handle such transactions even after its 2023 settlement with U.S. authorities over past violations.

**「Impact」** Binance&\#x27;s compliance record is already under scrutiny: in 2023 it settled U.S. anti-money-laundering and sanctions violations for $4.3 billion, admitting the violations. This report could intensify regulatory attention on the exchange&\#x27;s monitoring of employee accounts.

<details><summary>References</summary>
<ul>
<li><a href="https://news.bitcoin.com/featured/former-binance-exec-linked-suspected-drug-trafficking-transactions-nyt/">Former Binance Exec Linked to Suspected Drug Trafficking...</a></li>
<li><a href="https://home.treasury.gov/news/press-releases/jy2459">Treasury Sanctions Tren de Aragua as a Transnational Criminal ...</a></li>
<li><a href="https://home.treasury.gov/news/press-releases/jy1925">U.S. Treasury Announces Largest Settlements in History with ...</a></li>
<li><a href="https://cointelegraph.com/news/binance-timeline-settlement-us-government">Binance settles with US government: Timeline of enforcement ...</a></li>

</ul>
</details>

**Tags**: `#crypto exchanges`, `#Binance`, `#financial crime compliance`, `#money laundering`, `#regulation`

---

<a id="item-finance-news-12"></a>
### [Canada Detects Suspected AI-Assisted Cyberattacks on Government Networks](https://decrypt.co/384367/canada-detects-ai-powered-cyberattacks-government-networks) ⭐️ 6.0/10

Canadian authorities have detected suspected AI-assisted cyberattacks on government networks and confirmed data was stolen, and they may temporarily shut down public services to patch security vulnerabilities while investigators assess the damage.

rss · Decrypt \(加密市场\) · Dec 1, 19:36

**「Background」** Canada&\#x27;s Treasury Board said on November 30, 2026 that over the preceding weeks it had detected unauthorized activity in government networks that appeared to come from malicious actors using AI-enabled tools, and it warned some public websites and services could be taken offline temporarily.

**「Impact」** People and businesses relying on Canadian government websites and online services could face temporary outages, since officials warned some public sites and services may be taken offline while vulnerabilities are patched.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/canada-ai-cyberattack-6414f4539cba0da4da2fa724f6e36a37">Canada detects a suspected AI-assisted cyberattack | AP News</a></li>
<li><a href="https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html">Government of CanadaStatement from the Office of the Chief ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/01/canada-public-websites-warning-after-detecting-ai-cyber-attack">Canada warns some public websites may go offline after ...</a></li>
<li><a href="https://apnews.com/article/canada-ai-cyberattack-6414f4539cba0da4da2fa724f6e36a37">Canada detects a suspected AI-assisted cyberattack | AP News</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/01/canada-public-websites-warning-after-detecting-ai-cyber-attack">Canada warns some public websites may go offline after ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#government`, `#data breach`, `#AI`, `#Canada`

---

<a id="item-finance-news-13"></a>
### [AMF Survey: At Least a Fifth of French Adults Have Used Crypto](https://cointelegraph.com/news/french-crypto-adoption-amf-study-2026?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

France&\#x27;s financial regulator, the AMF, found that at least a fifth of French adults have used crypto assets, with 12% currently owning them and nearly a quarter of owners reporting they had been victims of fraud, according to Cointelegraph. The report gives no comparison baseline or survey methodology in the excerpt.

rss · Cointelegraph \(加密市场\) · Dec 2, 12:38

**「Background」** The AMF is France&\#x27;s financial markets regulator, tasked with protecting savings and ensuring markets are robust and useful to the economy. The survey figures come from that regulator&\#x27;s own consumer research, though the excerpt provides no prior-year baseline or methodology detail.

<details><summary>References</summary>
<ul>
<li><a href="https://www.amf-france.org/en">Autorité des marchés financiers ( AMF ): Protection of savings, Investors...</a></li>

</ul>
</details>

**Tags**: `#crypto adoption`, `#France`, `#financial regulation`, `#consumer fraud`, `#survey data`

---

<a id="item-finance-news-14"></a>
### [Tether CEO: $3 Billion in Investments Now Worth Over $20 Billion](https://www.theblock.co/newsletters/the-funding/2026-12-01-tether-ceo-paolo-ardoino-20-billion-investment-portfolio-whats-next-447630) ⭐️ 5.0/10

Tether CEO Paolo Ardoino said the roughly $3 billion the company has invested is now worth more than $20 billion, and that artificial intelligence is a priority for next year. The figures are the CEO&\#x27;s own statements and were not independently verified in the report.

rss · The Block \(加密市场\) · Dec 2, 02:19

**「Background」** Tether is the company behind the USDT stablecoin, and Paolo Ardoino is its CEO. The source does not detail which holdings make up the portfolio or how the $20 billion-plus valuation was calculated.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/profile/paolo-ardoino/">Paolo Ardoino</a></li>
<li><a href="https://coinmag.org/tag/paolo-ardoino">Paolo Ardoino , CEO of Tether and Crypto Advocate | COINMAG</a></li>

</ul>
</details>

**Tags**: `#Tether`, `#crypto`, `#investment portfolio`, `#artificial intelligence`, `#company strategy`

---