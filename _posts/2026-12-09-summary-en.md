---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 147 items, 25 important content pieces were selected

---

**Technology News**
1. [Google&\#x27;s Anneal Brings Lean 4 Verification to Rust](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Announces Nano Banana 3 Gemini Image Model](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp Discloses CI Security Update as Reports of Stolen Release Keys Emerge](#item-tech-news-3) ⭐️ 8.0/10
4. [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](#item-tech-news-4) ⭐️ 8.0/10
5. [vLLM v0.35.0 Adds New Models, Python 3.14 and CUDA 13.2](#item-tech-news-5) ⭐️ 7.0/10
6. [Essay argues restricting LLM use in cryptography research is harmful](#item-tech-news-6) ⭐️ 7.0/10
7. [EU Chat Control Talks Stall as Surveillance Fight Continues](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenRouter 2026 report: 250T weekly tokens, agents at 79%](#item-tech-news-8) ⭐️ 7.0/10
9. [Niantic Spatial Demos City-Scale 3D Reconstruction With Vega](#item-tech-news-9) ⭐️ 7.0/10
10. [Cloudflare CLI &\#x27;cf&\#x27; Reaches 1.0 General Availability](#item-tech-news-10) ⭐️ 7.0/10
11. [Earshot runs Cohere transcription in-browser at ~290MB](#item-tech-news-11) ⭐️ 7.0/10
12. [AllenAI Releases SPECTER3 Embedding Model for Scientific and Patent Search](#item-tech-news-12) ⭐️ 7.0/10
13. [Microsoft Urges US Law by Mid-2027 to Ban Dangerous AI Capabilities](#item-tech-news-13) ⭐️ 7.0/10
14. [Perplexity 智能体通过 Nemotron 登陆 NVIDIA 本地设备](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [US Labor Department Issues Rule on Crypto in 401\(k\) Plans](#item-finance-news-1) ⭐️ 7.0/10
2. [SEC Proposes Crypto Custody and Capital Rules for Broker-Dealers](#item-finance-news-2) ⭐️ 7.0/10
3. [EU Weighs KuCoin Transaction Ban in New Russia Sanctions Package](#item-finance-news-3) ⭐️ 6.0/10
4. [Ionic Digital Sells Remaining Bitcoin for $175M to Fund Data Centers](#item-finance-news-4) ⭐️ 6.0/10
5. [GameStop Sells Entire Bitcoin Treasury](#item-finance-news-5) ⭐️ 6.0/10
6. [CFTC Chair Selig Signals More Crypto Regulation and Developer Protections](#item-finance-news-6) ⭐️ 6.0/10
7. [SEC Reportedly Closed Inquiry Into Trump-Backed World Liberty Financial After Inauguration](#item-finance-news-7) ⭐️ 6.0/10
8. [UBS Partners With Galaxy to Convert Crypto Into Spot ETP Shares](#item-finance-news-8) ⭐️ 6.0/10
9. [Fed Rate Decision Due Wednesday; Markets Expect a Hike](#item-finance-news-9) ⭐️ 6.0/10
10. [Microsoft Urges Governments to Set Legal Limits on AI Development](#item-finance-news-10) ⭐️ 6.0/10
11. [Tether Plans Stake in Ethena Labs](#item-finance-news-11) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google&\#x27;s Anneal Brings Lean 4 Verification to Rust](https://github.com/google/anneal) ⭐️ 8.0/10

Google has published Anneal, an alpha-stage tool for formally verifying Rust programs in Lean 4. In the current alpha, specifications live out-of-line in Lean modules and are connected to Rust through an untrusted Rust-syntax lowering tool in tools/anneal-spec/; first-class inline Rust specification syntax is listed as roadmap work rather than a shipped capability. The project is aimed at developers working on program correctness and verification, though the source material does not specify which properties it can prove or its compatibility constraints.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Anneal is an experimental formal verifier for Rust: where rustc proves that safe Rust is memory safe, Anneal aims to let users prove that unsafe Rust is free of undefined behavior and obeys explicit contracts. In its current alpha, specifications live out-of-line in Lean modules and rely on an untrusted Rust-syntax lowering tool in tools/anneal-spec/, with first-class inline Rust specification syntax listed as roadmap work.

**「Practical impact」** Because Anneal&\#x27;s alpha keeps specifications out-of-line in Lean modules and relies on an untrusted Rust-syntax lowering tool, teams adopting it now must treat the generated Lean as needing review rather than as a trusted bridge. Developers already using Aeneas, which translates Rust to Lean and other proof assistants, face a choice between two Lean-based Rust verification paths rather than an obvious replacement.

**「Community Discussion」** Commenters questioned whether Lean-to-Rust verification projects target memory safety in unsafe Rust or general program correctness, with nylonstrung calling these orthogonal domains that are often conflated. Animats noted that the inline specification language is not yet defined and asked what programmers would actually write, such as entry and exit conditions, loop invariants, and struct invariants, while gr\_norm asked for a comparison with Aeneas, another Rust verification framework for Lean.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">google / anneal : Formal verification for Rust programs in Lean ...</a></li>
<li>GitHub - AeneasVerif/aeneas: A verification toolchain for Rust programs · GitHub</li>
<li>Aeneas: Bridging Rust to Lean for Formal Verification — Lean Lang</li>
<li>Aeneas, a Verification Framework for Rust</li>

</ul>
</details>

**Tags**: `#formal-verification`, `#rust`, `#lean4`, `#program-correctness`, `#developer-tools`

---

<a id="item-tech-news-2"></a>
### [Google Announces Nano Banana 3 Gemini Image Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

Google announced Nano Banana 3, a new image generation model in its Gemini lineup, in a post on the Google blog. The announcement drew heavy discussion on Hacker News, where commenters compared it with earlier versions rather than citing published benchmarks. One commenter reported that a zipper-merge diagram request produced a coherent result, whereas earlier models generated cars colliding or driving into ditches. Another built a head-to-head voting app comparing Nano Banana 3 with 2.1 and said the new model still shows some of the same quirks as the previous generation.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Background」** Nano Banana 3 succeeds Nano Banana 2.1 as Google&\#x27;s Gemini image generation and editing model, accepting text and image inputs and returning images with optional text. Google&\#x27;s model card says it is adapted from Gemini 3.6 Flash, with some extended capabilities enabled by other Gemini models such as Gemini 4 Hydrogen. Google describes it as its most precise image model, citing transparent backgrounds, consistent characters, and durable multi-turn edits.

**「Practical effects」** A Google employee commenting in the thread pointed to a workflow that combines transparent image generation with parallax scrolling to build web pages, suggesting the model is being applied to front-end development as well as standalone images. A commenter on a Pro subscription reported that Antigravity&\#x27;s built-in Nano Banana 3 quota is capped at 3 images per 5 hours, a limit that would constrain iterative use.

**「Community reaction」** Commenters largely judged the model by anecdotal comparisons: one found its spatial and diagram reasoning clearly better than prior versions, while another said the new generation retains quirks seen in 2.1. One commenter argued for code-based approaches such as Blender via Python, SVG, or JavaScript when reproducible assets matter more than purely generative output.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3</a></li>
<li><a href="https://deepmind.google/models/model-cards/nano-banana-3/">Nano Banana 3 - Model Card — Google DeepMind</a></li>
<li><a href="https://openrouter.ai/google/gemini-nano-banana-3">Nano Banana 3 - Image Generation API Pricing | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#image-generation`, `#google-gemini`, `#model-release`, `#web-development`

---

<a id="item-tech-news-3"></a>
### [HashiCorp Discloses CI Security Update as Reports of Stolen Release Keys Emerge](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp published a security update \(HCSEC-2026-64\) concerning its CI systems, according to a post on its community forum. The disclosure comes as community members report that HashiCorp release keys were stolen and that another company, Gigasheet, was hit by the same attacker over Thanksgiving, sharing overlapping indicators of compromise. The source provides no technical details on affected products, versions, or remediation steps, so the scope of the incident and whether any release artifacts were compromised remain unconfirmed.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp&\#x27;s bulletin HCSEC-2026-64, confirmed on December 7, states that its investigation to date has not identified evidence that published community or enterprise releases of HashiCorp products were affected. Third-party coverage describes the incident as involving hijacked GitHub bots and stolen release-signing keys across multiple repositories, but those specifics come from outside the advisory and should be treated as reported rather than confirmed by HashiCorp.

**「Impact」** Terraform and Vault users face a supply-chain verification problem: reporting cited in the discussion says HashiCorp&\#x27;s release keys and signing-service credentials were exposed, though no evidence has surfaced that stolen material was used to publish a malicious update. Researchers quoted in that coverage urged users to hold off on upgrades pending clarity, so operators should verify release provenance before applying new versions.

**「Community Discussion」** A Gigasheet representative said the company saw three of the same IOCs as the HashiCorp incident, including the domain euploading\[.\]com and two IP addresses, and listed additional domains where attacker logins were created for HashiCorp staff to check. Other commenters linked a third-party blog post reporting stolen HashiCorp release keys and a series of earlier Hacker News threads on related incidents; these are community claims and have not been independently verified here.

<details><summary>References</summary>
<ul>
<li>HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems - Security - HashiCorp Discuss</li>
<li>HashiCorp Breach: CI Signing Keys and Tokens Exposed</li>
<li>HashiCorp CI/CD Breach (No CVE, HCSEC-2026-64): Hijacked Bots Steal Release-Signing Keys Across 12 Repos - Phoenix Security</li>
<li><a href="https://www.thestack.technology/hashicorp-signing-keys-stolen-repos-tampered-with/">HashiCorp signing keys stolen, repos tampered with</a></li>
<li><a href="https://cybersecuritynews.com/steal-hashicorp-release-keys/">Hackers Steal HashiCorp Release Keys That Could Turn Trusted ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969">HashiCorp&#x27;s keys to the kingdom allegedly nicked in GitHub raid</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#hashicorp`, `#ci-cd`, `#incident-response`

---

<a id="item-tech-news-4"></a>
### [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

The European Commission designated Amazon Web Services and Microsoft Azure as &quot;gatekeepers&quot; under the Digital Market Act on December 8, giving both companies six months to comply. The decision follows a preliminary finding in June that the two cloud providers should be subject to the law. Amazon called the designation factually and legally wrong and said it will appeal to the EU courts, while Microsoft argued regulators overlooked the growing strength of Google Cloud and Gemini. The Commission said the two are Europe&\#x27;s largest cloud providers, that enterprises depend heavily on them, and that switching to other suppliers is difficult. The account comes from a Telegram repost of a CNBC report, so details beyond these points are limited.

telegram · zaihuapd · Dec 9, 02:53

**「背景」** 《数字市场法》是欧盟针对大型在线平台的事前监管规则，被指定的“守门人”须履行一系列义务。欧盟委员会在 12 月 8 日的公告中称，AWS 和 Azure 是首批被指定为云计算服务守门人的服务，此前 6 月已作出初步认定。

**「Impact」** AWS and Azure must now meet DMA obligations within six months, which per the Commission&\#x27;s designation covers opening up switching and competition for cloud customers. Enterprises planning cloud migrations or renegotiating contracts should expect changes to lock-in and switching terms during that window, though the exact obligations and enforcement timeline remain to be detailed.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon &#x27;s and Microsoft&#x27;s cloud services ...</a></li>
<li><a href="https://www.computerweekly.com/news/366655687/EU-names-AWS-and-Azure-as-DMA-cloud-gatekeepers-in-six-month-push">EU names AWS and Azure as DMA cloud gatekeepers in six - month ...</a></li>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon &#x27;s and Microsoft&#x27;s cloud services ...</a></li>

</ul>
</details>

**Tags**: `#欧盟监管`, `#云计算`, `#数字市场法`, `#AWS`, `#Azure`

---

<a id="item-tech-news-5"></a>
### [vLLM v0.35.0 Adds New Models, Python 3.14 and CUDA 13.2](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 7.0/10

vLLM v0.35.0, built from 1,709 commits by 571 contributors, adds serving support for Kimi K3.1 Pro on NVIDIA Blackwell and AMD MI355X, Tencent HY4 and HY4 Flash, Thinking Machines Inkling 2 Small and Mini, NVIDIA Nemotron Shortcut and Nemotron Labs Diffusion 3B/8B, and several smaller models including Liquid AI LFM3-Omni and IBM Granite Docling. All release Docker images \(CUDA, ROCm, XPU, CPU\) now default to Python 3.14, the default CUDA build moves to CUDA 13.2.1 with FlashInfer 0.7.6.post1, and ROCm images and wheels move to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4. The release also lists breaking removals: Mamba1 models and kernels, the lm-format-enforcer structured-outputs backend, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL and JinaEmbeddingsV5Model are gone, and embedding/lm\_head LoRA is now opt-in. The legacy grpc\_server, api\_server, run\_batch and the TorchAO quantization backend are deprecated for removal in v0.37.0.

github · khluu · Dec 8, 11:07

**「Context」** vLLM is an open-source inference and serving engine for large language models, and its releases bundle model integrations, hardware backend work and performance kernels rather than a single feature. This version&\#x27;s headline speedups are vendor-reported benchmark results in the release notes, such as a 27.0% end-to-end throughput gain for GLM-5.3-Flash on GB300 and a 2.16x faster decode step for DeepSeek-V4.1-Flash on 8x MI300X, not independently measured figures.

**「What to check before upgrading」** Operators upgrading should audit configurations for the removed flags and backends: \`--mamba-cache-mode\`, \`--log-config-file\`, \`indexer\_tp\_shard\_min\_rows\` and \`--disable-cascade-attn\` no longer exist, and deployments relying on lm-format-enforcer, Mamba1, DBRX or the removed embedding models must migrate or pin an older version. Because the default images jump to Python 3.14 and CUDA 13.2.1, custom builds and extensions should be revalidated against the new toolchain.

**Tags**: `#vllm`, `#llm-inference`, `#open-source`, `#model-support`, `#gpu`

---

<a id="item-tech-news-6"></a>
### [Essay argues restricting LLM use in cryptography research is harmful](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

An essay by Paul Grubb argues that restricting LLM usage for cryptography research is counterproductive, framing such limits as a secrecy-versus-security problem. The piece is an argumentative essay rather than a report of a new technical result, and no source text was supplied, so its specific claims and any proposed alternatives cannot be verified here. On Hacker News the post drew 310 points and 117 comments, with debate centered on whether such restrictions are practically enforceable and whether secrecy actually improves security.

hackernews · tptacek · Dec 8, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50813672)

**「Background」** The essay&\#x27;s argument connects to a long-running security debate over whether withholding information improves safety. Bruce Schneier&\#x27;s October 2004 Communications of the ACM essay &quot;The Non-Security of Secrecy&quot; argued that secrecy usually contributes only to a false sense of security and that public scrutiny is the reliable way to improve security, citing how software vendors denied and neglected bugs before vulnerability publication became routine. The current essay applies that openness argument to restrictions on LLM use in cryptography research.

**「Impact」** The practical consequence turns on enforceability: commenter drnick1 argues restrictions are not practically feasible because anyone can rent or buy GPUs and run an abliterated open model, with open models lagging the best commercial ones by only months. If that holds, policy aimed at limiting cryptography research via frontier LLMs would mainly affect users of hosted commercial models rather than determined researchers.

**「Community discussion」** Commenters split on feasibility and rationale. drnick1 called the restrictions practically unenforceable given open models and rented compute, while fireflysentinel reported that a series of number-theory and complexity topics, including elliptic curve ranks, class groups, and isogeny graphs, were not blocked by Opus 5.5. daly invoked Bruce Schneier&\#x27;s 2004 &quot;The Non-Security of Secrecy&quot; to argue secrecy often yields only a false sense of security, and s\_u\_d\_o speculated the limits are temporary pending stronger institutional encryption, a claim presented as personal belief rather than evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://www.schneier.com/essays/archives/2004/10/the_non-security_of.html">The Non-Security of Secrecy - Schneier on Security</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/1022594.1022629">The nonsecurity of secrecy | Communications of the ACM</a></li>
<li><a href="https://cacm.acm.org/opinion/the-nonsecurity-of-secrecy/">The Nonsecurity of Secrecy – Communications of the ACM</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#security research`, `#LLM governance`, `#open models`

---

<a id="item-tech-news-7"></a>
### [EU Chat Control Talks Stall as Surveillance Fight Continues](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

An analysis by Thomas Fazi argues that renewed EU efforts are advancing Chat Control surveillance measures through indirect means, and Hacker News readers debated the legislative status and digital-rights stakes. A commenter citing a social post reported that the seventh trilogue on &quot;Chat Control 2.0&quot; ended without agreement, with the European Parliament and Council still far apart and all Parliament groups holding their red lines. The item provides no primary legislative text or official confirmation, so the current status of the negotiations rests on that cited update rather than on verified documents.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**「Background」** Chat Control 2.0, the EU regulation that would allow detection of child sexual abuse material, has not been adopted; private-message detection remains the unresolved sticking point, with the next political trilogue tentatively expected on 8 December, according to a status overview. The Council&\#x27;s own note on the sixth trilogue, published in late October 2026, recorded no mandate for detection orders in private content, and the Irish presidency had confirmed that sixth session for 29 September 2026.

**「Why It Matters」** The dispute centers on detection orders: commenters note that the Council&\#x27;s own Legal Service concluded in 2023 that orders aimed at all users of a service would amount to indiscriminate surveillance, while Parliament&\#x27;s 2023 mandate would allow detection against specific subjects only with a judicial order. If the Council position prevails, encryption and messaging providers could face obligations affecting all users rather than targeted suspects, so developers and privacy advocates have a concrete reason to track the trilogue outcome.

**「Community Reaction」** Commenters disagreed on momentum: one urged continued pressure, citing the reported trilogue deadlock as evidence the campaign is working, while another asked which side is actually winning given recurring Chat Control posts. Others characterized the repeated attempts as a one-directional &quot;ratchet&quot; and expressed surprise that the effort keeps returning.

<details><summary>References</summary>
<ul>
<li>EU Chat Control 2026: What It Is &amp; Where It Stands Now</li>
<li>Chat Control 2.0: What Happens on September 29, 2026? | The CyberSec Guru</li>
<li>Council’s own note on the sixth Chat Control trilogue - Brussels Record</li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#EU policy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-8"></a>
### [OpenRouter 2026 report: 250T weekly tokens, agents at 79%](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter&\#x27;s 2026 State of AI report says the platform processed 250 trillion tokens in the last full week of November 2026, up from 5.4 trillion in the week of December 1, 2025. It attributes the growth mainly to agents: agent API keys accounted for 79% of tokens sent in November 2026, versus 19% in December 2025. Open-weight models&\#x27; token share rose from 31% in the week of December 1, 2025 to 78% in the week of November 23, 2026. These are OpenRouter&\#x27;s own platform figures, not a measurement of the wider AI market.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「Background」** OpenRouter had already published an empirical study of roughly 100 trillion tokens of platform traffic in January 2026, which documented substantial adoption of open-weight models and the outsized popularity of creative roleplay use cases \(tool-2-2\). The 2026 annual report expands that window considerably, covering 3.13 quadrillion tokens and 209 billion requests, and adds a provider-side measure: the average open-weight model was served by 3.3 providers in December 2025 versus 4.4 in November 2026 \(tool-2-1, tool-2-3\).

**「Reading the numbers」** Because the figures cover only OpenRouter traffic, they should not be extrapolated to overall AI usage; commenters point to external estimates of roughly 490 trillion tokens per day market-wide, with much traffic still flowing through Anthropic and OpenAI. The report&\#x27;s finding that 57% of enterprises used more tokens in November than June while nearly a third saw spending fall suggests token volume and spend are diverging, a pattern one commenter says also appears in other closed-model tracking data.

**「Community discussion」** Commenters cautioned that OpenRouter is a partial window on the market and that most global traffic still runs through Anthropic and OpenAI. One argued that Chinese models&\#x27; verbosity and repeated tool calls inflate open-model token counts, while another noted that model switching on OpenRouter is accelerating in their own use.

<details><summary>References</summary>
<ul>
<li>State of AI 2026 | OpenRouter</li>
<li>[2601.10088] State of AI: An Empirical 100 Trillion Token Study with OpenRouter</li>
<li>OpenRouter&#x27;s State of AI 2026: token use grew 25x to 3.1 quadrillion | MLQ.ai</li>

</ul>
</details>

**Tags**: `#ai-industry`, `#llm-usage`, `#model-economics`, `#open-models`, `#benchmarks-and-metrics`

---

<a id="item-tech-news-9"></a>
### [Niantic Spatial Demos City-Scale 3D Reconstruction With Vega](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial published a demo of Vega, a system it presents as reconstructing an entire city — San Francisco, per commenters — as one seamless 3D model. The supplied material contains no technical details, benchmarks, availability information, or pricing, so the scale, accuracy, and real-time performance of the reconstruction cannot be independently verified. The post drew attention chiefly for its potential in mapping and robotics rather than for documented capabilities.

hackernews · lnivlac · Dec 8, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50813095)

**「Background」** Vega is Niantic Spatial&\#x27;s foundation model for turning phone footage, 360° video, drone surveys, and LiDAR scans into metric-scale 3D reconstructions and visual-positioning maps, announced on December 8, 2026. The company claims it is more than 15x faster on average than its previous pipeline and over 500x faster at city scale, and that it can localize a camera even from night shots or historical photos. Niantic Spatial is the entity formed after Scopely acquired Pokémon GO.

**「Impact」** Niantic Spatial describes Vega as a real-world foundation model that converts customers&\#x27; visual and sensor data into spatially accurate 4D representations and locates machines within them, so the practical target is machine localization and tracking rather than a consumer map viewer. Commenters raised open questions about how quickly a changed space can be remapped and whether robots can update a shared repository themselves; the supplied material does not answer these, so real-time update latency and multi-agent map sharing remain unverified.

**「Community Discussion」** Commenters focused on what the demo would need to become useful: modeless argued that continuous updates from combined street-level and overhead imagery, plus real-time streaming and level-of-detail handling, would be required to render it on client devices, while s\_u\_d\_o asked how quickly Vega handles real-time changes to a space and whether robots could map and update a shared repository themselves. Others raised concerns beyond the technology: Tepix said it was sad that players of Niantic&\#x27;s games unknowingly contributed to models that could serve military purposes, and AlphaWeaver objected that clicking &quot;Decline&quot; on the site&\#x27;s cookie banner was treated as a user gesture that started page audio.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nianticspatial.com/en/vega">Vega, a multimodal, unified model for every kind of spatial ...</a></li>
<li><a href="https://www.unite.ai/niantic-spatial-introduces-vega-for-3d-reconstruction-and-localization/">Niantic Spatial Introduces Vega for 3D Reconstruction and ...</a></li>
<li><a href="https://www.youtube.com/watch?v=99plao5AzbE">Niantic Vega Turns Small Objects And Whole Cities Into 3D # ... Niantic Spatial unveils Vega 3D mapping model | TLDR Niantic Spatial Turns Years of 3D Mapping Into Vega, an AI ... Niantic Spatial unveils Vega, an AI model that maps the real ... Niantic Spatial, the creator of Pokémon Go, has built an AI ...</a></li>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial , Inc.</a></li>

</ul>
</details>

**Tags**: `#3D reconstruction`, `#spatial computing`, `#robotics`, `#real-time mapping`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [Cloudflare CLI &\#x27;cf&\#x27; Reaches 1.0 General Availability](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare released version 1.0 of its \`cf\` command-line interface, moving it to general availability. The changelog announcement provides no technical detail on command coverage, authentication, or compatibility. In the discussion, a commenter citing the product manager&\#x27;s post on X says the CLI is intended to cover everything users would normally do in the Cloudflare dashboard, but that claim comes from the comment thread rather than the source documentation.

hackernews · qainsights · Dec 8, 20:39 · [Discussion](https://news.ycombinator.com/item?id=50814250)

**「Background」** Cloudflare&\#x27;s changelog states that cf 1.0 is now the recommended default CLI for all new and existing Cloudflare projects, replacing whatever command-line tooling projects used previously. The release matters in the context of Cloudflare&\#x27;s existing dashboard, which has been the primary interface for configuring account, website, app, and network settings. Community commenters connect the two, with one citing a Cloudflare PM&\#x27;s post that cf should cover everything users would otherwise do in the dashboard.

**「Impact」** If the dashboard-parity claim holds, Cloudflare configuration could be scripted and driven by agent tools such as Claude Code without opening the web dashboard. Commenters also noted that a read-only API token makes the CLI useful for agent debugging, while one argued that infrastructure-as-code needs should still go to a separate tool such as alchemy.run. Whether the CLI wraps only public APIs was raised as an open question and not answered in the supplied material.

**「Community Discussion」** Commenters focused on agent automation and IaC overlap: simonw relayed the PM&\#x27;s claim of full dashboard parity, luisrudge said the CLI suits agent debugging but recommended alchemy.run for IaC, and blakeashleyjr asked whether it exclusively wraps public APIs. A separate comment about Cloudflare being removed from an AWS event is unrelated to the CLI&\#x27;s capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/">Cloudflare CLI ( cf ) 1 . 0 is now generally available · Changelog</a></li>
<li><a href="https://dash.cloudflare.com/">Cloudflare Dashboard | Manage Your Account</a></li>

</ul>
</details>

**Tags**: `#cloudflare`, `#cli`, `#developer-tools`, `#ai-agents`, `#infrastructure-as-code`

---

<a id="item-tech-news-11"></a>
### [Earshot runs Cohere transcription in-browser at ~290MB](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams ported Cohere&\#x27;s Transcript 2 Nano speech-to-text model to ONNX and quantized it to 4 bits, reducing it from 933MB to roughly 290MB. The result, Earshot, runs real-time transcription entirely in the browser, and Simon Willison reports the Hugging Face Spaces demo loaded and transcribed in real time on Mobile Safari on his iPhone. The work was done with help from Opus 5.5, according to the source. This is a working demo rather than a packaged product, and the source gives no accuracy benchmarks for the quantized model.

rss · Simon Willison · Dec 8, 22:38

**「Background」** Cohere&\#x27;s Transcript 2 Nano is a speech-to-text model that Simon Willison reported getting to run for real-time transcription on a Mac, but at 933MB it was considered too large to run comfortably in WebAssembly in a browser. Earshot&\#x27;s contribution is a port of that same model to ONNX with 4-bit quantization, which the source says reduced it to roughly 290MB and made an in-browser demo feasible.

**「Impact」** Because the model runs locally in WebAssembly, audio does not need to be sent to a server for transcription, and the ~290MB download is the main cost users face before first use. Developers wanting to build on it can start from the published ONNX q4 model on Hugging Face rather than the original 933MB weights.

**Tags**: `#speech-to-text`, `#onnx`, `#model-quantization`, `#webassembly`, `#on-device-ai`

---

<a id="item-tech-news-12"></a>
### [AllenAI Releases SPECTER3 Embedding Model for Scientific and Patent Search](https://huggingface.co/blog/allenai/specter3) ⭐️ 7.0/10

AllenAI has announced SPECTER3, an embedding model intended for scientific search and patent retrieval, according to a HuggingFace blog post. The supplied item contains only the title and source metadata, so the model&\#x27;s architecture, training data, benchmark results, version history, and availability terms cannot be verified. It is unclear from the available material whether the model has shipped or is only being announced.

rss · HuggingFace Blog · Dec 8, 20:06

**「Background」** SPECTER3 is a successor to AllenAI&\#x27;s earlier SPECTER line of scientific-paper embeddings, which researchers have used to represent papers as vectors for similarity search and citation-related tasks. The new release extends the family to patents and ships with SPECTER-Bench, a companion benchmark for training and evaluating these models, according to Ai2&\#x27;s announcement.

<details><summary>References</summary>
<ul>
<li>SPECTER3: Embeddings for scientific search and patent retrieval | Ai2</li>
<li>SPECTER3: Embeddings for scientific search and patent retrieval</li>

</ul>
</details>

**Tags**: `#embeddings`, `#information-retrieval`, `#scientific-search`, `#patent-retrieval`, `#nlp`

---

<a id="item-tech-news-13"></a>
### [Microsoft Urges US Law by Mid-2027 to Ban Dangerous AI Capabilities](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

Microsoft President Brad Smith on December 8 called for bipartisan US legislation in the first half of next year to prohibit companies from releasing dangerous AI capabilities, according to a brief CNN report. Microsoft&\#x27;s five-point proposal includes banning AI used to break encryption, barring frontier models from self-improving without effective human oversight, and imposing government oversight and user identity verification on the most advanced models. Smith was scheduled to meet with members of Congress the same day. The item is a secondary summary of an announced policy push, not a record of enacted legislation or a shipped capability.

telegram · zaihuapd · Dec 8, 14:50

**「背景」** 微软此次表态以总裁布拉德·史密斯的五点方案为框架，其中明确点名两类应被禁止发布的能力：用于破解加密的 AI，以及缺乏有效人类监督下自主改进的前沿模型。方案还要求对最先进模型实施政府监管，并要求核验用户身份。据相关报道，该方案还涉及在发布前测试前沿模型，以及要求云服务商掌握哪些客户在访问 AI 模型。

**「Impact」** If adopted, the proposal would add identity-verification and government-oversight requirements for the most advanced models, affecting how frontier-model developers release and gate access to their systems. The encryption-breaking ban would also constrain research and deployment of AI tools aimed at cryptographic analysis.

<details><summary>References</summary>
<ul>
<li>Microsoft asks Congress for power to halt dangerous AI model releases</li>
<li>Microsoft AI Safety Law: Halt Power, 5-Point Plan</li>
<li>Microsoft Stock Jumps After the US Open: A 5-Point Proposal from Brad Smith Says Why</li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#policy`, `#encryption`, `#frontier models`

---

<a id="item-tech-news-14"></a>
### [Perplexity 智能体通过 Nemotron 登陆 NVIDIA 本地设备](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

NVIDIA 于 12 月 8 日表示，Perplexity 正将其智能体从云端扩展到本地设备：Portable Computer 可在 DGX Spark、RTX Spark PC 和 RTX GPU 上运行，并由 Nemotron 开放模型负责多模型编排和端侧智能体。NVIDIA 称，其内部试点运行超过 200 万次会话，平均每次会话包含 15 个智能体操作；在全球内部开放后的启动活动中，4 天内带来了数千次注册。上述内容来自 NVIDIA 的厂商博客，未提供独立的性能测量或详细技术规格。

telegram · zaihuapd · Dec 9, 03:41

**「Background」** Perplexity&\#x27;s agent was previously a cloud-hosted service; this announcement moves the agent runtime onto user-owned hardware, starting with NVIDIA&\#x27;s DGX Spark. Perplexity&\#x27;s product page lists DGX Spark or a Linux PC with a supported NVIDIA RTX GPU of at least 24GB VRAM as the local requirements, with PPLX 27B and Qwen 3.8 27B available as on-device models. Coverage of the launch describes DGX Spark as an always-on appliance for long-running autonomous agents, with on-device work consuming no billing credits and cloud escalation requiring separate approval.

<details><summary>References</summary>
<ul>
<li><a href="https://www.implicator.ai/perplexity-ships-local-ai-agent-on-nvidia-dgx-spark-with-no-on-device-token-cost/">Perplexity Ships Local AI Agent on Nvidia DGX Spark</a></li>
<li><a href="https://www.workabo.com/a-local-model-is-not-a-local-agent-perplexity-just-moved-the-whole-runtime-onto-dgx-spark/">A Local Model Is Not a Local Agent : Perplexity Just Moved the...</a></li>
<li><a href="https://www.perplexity.ai/hub/products/portable-computer">Portable Computer: Local -First AI</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#on-device AI`, `#NVIDIA`, `#Perplexity`, `#open models`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US Labor Department Issues Rule on Crypto in 401\(k\) Plans](https://www.theblock.co/news/regulation/2026-12-08-department-of-labor-clears-regulatory-path-for-crypto-in-401ks-despite-volatility-concerns-451607) ⭐️ 7.0/10

The US Department of Labor issued a rule outlining how retirement plan fiduciaries should evaluate alternative investments, including digital assets, without requiring employers to offer them. The rule sets steps plan managers should take when considering crypto, despite volatility concerns.

rss · The Block \(加密市场\) · Dec 8, 19:38

**「Background」** The rule is a final Labor Department regulation aimed at boosting uptake of alternative assets—a broad category including private equity, venture capital, real estate and cryptocurrency—in 401\(k\) plans, partly by reducing the threat of class-action lawsuits against employers that include them.

**「Who is affected」** The rule affects US employers that sponsor 401\(k\) plans and the managers who run them, since they must now follow the outlined steps when evaluating alternative assets such as crypto; it does not require any plan to offer these investments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/us-eases-access-to-private-markets-in-401-k-retirement-plans">US Eases Path for Private Assets in 401 ( k ) Retirement... - Bloomberg</a></li>
<li><a href="https://www.cnbc.com/2026/12/08/401k-alts-rule-labor-department.html">401 ( k ) alternative asset rule issued by Labor Department</a></li>
<li><a href="https://www.nytimes.com/2026/12/08/business/401k-private-credit-crypto.html">Labor Department finalizes rule allowing riskier investments ...</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/08/u-s-finalizes-401-k-rule-allowing-crypto-in-retirement-plans-even-as-market-slides">U.S. finalizes 401(k) rule allowing crypto in retirement ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#retirement policy`, `#Department of Labor`, `#401\(k\) plans`, `#alternative assets`

---

<a id="item-finance-news-2"></a>
### [SEC Proposes Crypto Custody and Capital Rules for Broker-Dealers](https://www.theblock.co/news/markets/2026-12-08-sec-proposes-broker-dealer-financial-responsibility-rules-crypto-assets-451551) ⭐️ 7.0/10

The US Securities and Exchange Commission proposed extending broker-dealer financial responsibility rules to crypto assets, including a 20% haircut test for crypto commodities and 2% for payment stablecoins. The proposal could make it easier for traditional financial firms to offer crypto services, though it is not yet a final rule.

rss · The Block \(加密市场\) · Dec 8, 16:18

**「Background」** The proposal would amend existing broker-dealer financial responsibility rules and add a new rule covering tokenized securities and non-security crypto assets, updating net capital, customer protection, books and records, and reporting requirements, according to the SEC. A haircut is a percentage discount applied to an asset&\#x27;s value when calculating a firm&\#x27;s required capital.

**「Who is affected」** If finalized, the proposal would let a single broker-dealer hold customers&\#x27; stocks, tokenized securities and crypto under one framework, potentially making it easier for traditional firms to offer crypto custody. The 20% haircut on crypto commodities and 2% on payment stablecoins would set how much capital firms must hold against those assets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets">SEC Proposes Amendments to Broker-Dealer Financial ... - SEC.gov</a></li>
<li><a href="https://www.sec.gov/newsroom/speeches-statements/atkins-120826-statement-proposed-amendments-broker-dealer-financial-responsibility-rules-applied-crypto-assets">SEC.gov | Statement on Proposed Amendments to Broker-Dealer ...</a></li>
<li><a href="https://cryptobriefing.com/sec-proposes-broker-dealer-crypto-custody-rules/">SEC proposes new broker dealer rules for crypto assets and ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/sec-opens-path-broker-dealers-164414651.html?fr=sycsrp_catchall">SEC Opens Path for Broker-Dealers to Custody Crypto With New ...</a></li>
<li><a href="https://www.investmentnews.com/alternatives/sec-plan-would-let-broker-dealers-custody-crypto-alongside-securities/269371">SEC plan would let broker-dealers custody crypto alongside ...</a></li>

</ul>
</details>

**Tags**: `#SEC regulation`, `#crypto`, `#broker-dealers`, `#capital requirements`, `#stablecoins`

---

<a id="item-finance-news-3"></a>
### [EU Weighs KuCoin Transaction Ban in New Russia Sanctions Package](https://cointelegraph.com/news/eu-proposes-kucoin-transaction-ban-russia-sanctions-package?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

The European Commission says KuCoin has been &quot;significantly frustrating&quot; EU sanctions, a day after Austria&\#x27;s financial regulator ordered the exchange&\#x27;s Austrian entity to halt operations to ensure sanctions compliance. The EU is reportedly weighing a KuCoin transaction ban in a new Russia sanctions package, though the package&\#x27;s scope and timing remain unclear.

rss · Cointelegraph \(加密市场\) · Dec 8, 12:11

**「Background」** The European Commission has proposed a transaction ban on KuCoin as part of its 22nd package of Russia sanctions, according to Reuters and Decrypt, citing a document. The proposal follows Austria&\#x27;s financial regulator ordering KuCoin&\#x27;s Austrian entity to halt operations to ensure compliance with EU sanctions.

**「Impact」** KuCoin&\#x27;s EU users face disruption because Austria&\#x27;s Financial Market Authority has ordered its Austrian entity, KuCoin EU Exchange GmbH, to halt operations, and the European Commission says the exchange has been &quot;significantly frustrating&quot; sanctions. The proposed EU-wide transaction ban, if adopted, would extend restrictions beyond Austria to KuCoin users across the bloc.

<details><summary>References</summary>
<ul>
<li>EU eyes ban on crypto exchange KuCoin in Russia sanctions package, document shows | Reuters</li>
<li>EU policy makers propose ban on crypto exchange KuCoin in latest Russia sanctions</li>
<li>EU Proposes Ban on KuCoin in New Russia Sanctions Package: Report - Decrypt</li>
<li><a href="https://cointelegraph.com/news/eu-proposes-kucoin-transaction-ban-russia-sanctions-package">EU Weighs KuCoin Transaction Ban in Russia Sanctions Package</a></li>
<li><a href="https://www.mexc.co/news/784702">Austrian FMA Blocks KuCoin EU Over Compliance ... | MEXC News</a></li>

</ul>
</details>

**Tags**: `#EU sanctions`, `#crypto regulation`, `#KuCoin`, `#Russia sanctions`, `#financial compliance`

---

<a id="item-finance-news-4"></a>
### [Ionic Digital Sells Remaining Bitcoin for $175M to Fund Data Centers](https://cointelegraph.com/news/ionic-digital-sells-bitcoin-data-center-push?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Ionic Digital sold its entire remaining Bitcoin treasury for $175 million at an average price of $58,446 per BTC, with plans to use the net proceeds to expand data center development through 2027 and shift toward AI data center infrastructure.

rss · Cointelegraph \(加密市场\) · Dec 8, 07:43

**「Background」** Ionic Digital was formed from the mining assets of Celsius Mining after Celsius Network&\#x27;s 2022 bankruptcy, and it owns Bitcoin mining sites in the US, including a 234-megawatt campus in Ward County, Texas. The company is using the sale proceeds to convert its Midland, Texas, mining facilities into AI data centers, with development expected to accelerate in 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cryptotimes.io/2026/12/08/ionic-digital-sells-all-2991-bitcoin-for-175m-plans-full-exit-from-mining-for-ai-data-centers/">Ionic Digital Sells All 2,991 Bitcoin for $175M, Plans Full ...</a></li>
<li><a href="https://startupfortune.com/ionic-digital-takes-celsius-networks-ruins-to-nasdaq-at-a-2-billion-valuation/">Ionic Digital takes Celsius Network&#x27;s ruins to Nasdaq at a $2 ...</a></li>
<li><a href="https://www.datacenterdynamics.com/en/news/crypto-firm-ionic-digital-looks-to-go-public/">Crypto firm Ionic Digital looks to go public - DCD</a></li>

</ul>
</details>

**Tags**: `#bitcoin mining`, `#corporate treasury`, `#data centers`, `#crypto markets`

---

<a id="item-finance-news-5"></a>
### [GameStop Sells Entire Bitcoin Treasury](https://www.theblock.co/news/business/2026-12-08-gamestop-exits-bitcoin-treasury-452545) ⭐️ 6.0/10

GameStop liquidated its entire bitcoin treasury in the quarter ended Oct. 31, selling roughly 3,858 BTC for $328.7 million, or about $85,200 per coin. The disclosure does not include the original purchase cost, so the profit or loss on the sale cannot be assessed from the available information.

rss · The Block \(加密市场\) · Dec 9, 04:14

**「Background」** GameStop first bought 4,710 BTC for $500 million in May 2025, and its latest average sale price was nearly 20% below that initial purchase price, according to The Block. CEO Ryan Cohen had previously described Bitcoin as a hedge against inflation and global money printing.

**「Impact」** GameStop&\#x27;s exit matters mainly to its own shareholders, since the sale closed out a treasury position that CoinDesk reported was roughly 20% below the original purchase price. The company also delivered another 864 BTC to settle covered calls, leaving it with no bitcoin, according to Bitcoin Magazine.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theblock.co/news/business/2026-12-08-gamestop-exits-bitcoin-treasury-452545">GameStop empties bitcoin treasury, selling 3,858 BTC at... | The Block</a></li>
<li><a href="https://cointelegraph.com/news/gamestop-empties-bitcoin-holdings-less-than-18-months-after-first-buy">GameStop Exits Entire Bitcoin Treasury Position in Q3</a></li>
<li><a href="https://bitcoinmagazine.com/news/gamestop-gme-sells-3858-bitcoin">GameStop Sells 3,858 Bitcoin, Exits Treasury Strategy</a></li>
<li><a href="https://www.coindesk.com/business/2026/12/08/gamestop-exits-all-of-its-bitcoin-position-at-nearly-20-below-purchase-price">GameStop dumps $329 million in bitcoin after buying at much ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#corporate treasury`, `#GameStop`, `#crypto markets`, `#company disclosure`

---

<a id="item-finance-news-6"></a>
### [CFTC Chair Selig Signals More Crypto Regulation and Developer Protections](https://www.theblock.co/news/regulation/2026-12-08-cftc-selig-signals-more-crypto-regulation-452540) ⭐️ 6.0/10

CFTC Chair Michael Selig said the agency plans to finalize ongoing crypto rules and establish a framework to protect software developers, according to The Block. No specific rules, timelines, or figures were provided.

rss · The Block \(加密市场\) · Dec 9, 03:29

**「Background」** Selig said the CFTC is developing a proposal to shield blockchain software developers from being required to register as brokers or other regulated intermediaries when they provide only technical development services, and he hopes to finalize two crypto market rules next year, according to reports citing CoinDesk. The remarks follow the Senate&\#x27;s failure to advance the Clarity Act, a broader crypto legislation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.binance.com/en/square/post/12-09-2026-cftc-chair-michael-selig-plans-regulatory-exemption-framework-for-blockchain-developers-396871752257634">CFTC Chair Michael Selig Plans Regulatory Exemption Framework ...</a></li>
<li><a href="https://www.techflowpost.com/en-US/newsletter/148994/cftc-chairman-proposes-crypto-software-developers-protection-framework">CFTC Chair: Plans to Establish Protective Framework for ...</a></li>
<li><a href="https://guavy.com/wire/crypto/cftc-chair-selig-outlines-further-crypto-regulations-and-developer-43kpswJwM96s81dBlkh3hj">CFTC Chair Selig outlines further crypto regulations and ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#CFTC`, `#financial policy`, `#software developers`

---

<a id="item-finance-news-7"></a>
### [SEC Reportedly Closed Inquiry Into Trump-Backed World Liberty Financial After Inauguration](https://www.theblock.co/news/regulation/2026-12-08-sec-closed-inquiry-into-trump-world-liberty-financial-weeks-after-inauguration-report-451566) ⭐️ 6.0/10

The SEC reportedly closed an inquiry into World Liberty Financial, a crypto firm backed by President Donald Trump, a few weeks after his second inauguration, according to The Block. The report does not specify the inquiry&\#x27;s scope, findings, or any comparison to prior enforcement action.

rss · The Block \(加密市场\) · Dec 8, 17:21

**「Background」** World Liberty Financial is a crypto platform launched by the Trump family in September 2024, months before the presidential election, according to The Verge. The inquiry&\#x27;s existence was previously unknown and was disclosed in an SEC report, POGO reported.

**「Impact」** The closure, dated Feb. 18, 2025, means holders of World Liberty Financial&\#x27;s token and the firm&\#x27;s partners face no further SEC scrutiny from this preliminary inquiry, though the records do not show what the agency examined or why it stopped.

<details><summary>References</summary>
<ul>
<li><a href="https://www.pogo.org/investigates/sec-shuttered-inquiry-of-trumps-world-liberty-financial">SEC Shuttered Inquiry of Trump’s World Liberty Financial</a></li>
<li><a href="https://www.theverge.com/policy/1051956/sec-world-liberty-financial-trump">The SEC shut down an inquiry into Trump’s crypto venture ...</a></li>
<li><a href="https://finance.biggo.com/news/4bac745d-32f5-453a-9cd6-3f7a11b872cc">SEC Quietly Closed Probe of Trump Family Crypto Venture World ...</a></li>

</ul>
</details>

**Tags**: `#SEC`, `#crypto regulation`, `#World Liberty Financial`, `#Trump`, `#conflict of interest`

---

<a id="item-finance-news-8"></a>
### [UBS Partners With Galaxy to Convert Crypto Into Spot ETP Shares](https://www.theblock.co/news/business/2026-12-08-ubs-taps-galaxy-to-help-us-wealth-clients-move-crypto-into-spot-etps-451266) ⭐️ 6.0/10

UBS is partnering with Galaxy to let eligible U.S. wealth clients lend crypto to a Galaxy affiliate and be repaid in spot crypto ETP shares, according to The Block. The report gives no figures, scale, or terms for the arrangement.

rss · The Block \(加密市场\) · Dec 8, 14:31

**「Background」** Galaxy is a New York-based digital-asset financial services and infrastructure firm, and the arrangement routes eligible UBS US wealth clients to a Galaxy affiliate that repays them in spot crypto ETP shares; Galaxy did not disclose fund details, fees, or minimum amounts.

**「Who is affected」** The arrangement applies only to eligible UBS U.S. wealth clients, who can lend crypto to a Galaxy affiliate and be repaid in spot crypto ETP shares, giving them exchange-traded exposure rather than direct coin holdings. UBS managed $7.3 trillion in invested assets as of the third quarter of 2026, according to a secondary report, though the source gives no scale or terms for this program.

<details><summary>References</summary>
<ul>
<li><a href="https://gendz.web.id/en/ubs-taps-galaxy-wealth-clients-swap-bitcoin-etp-shares/">UBS Taps Galaxy : Wealth Clients Can Swap Bitcoin for ETP Shares</a></li>
<li><a href="https://thecoinshark.com/de/fintech-news/ubs-galaxy-referral-moves-wealth-clients-crypto-into-spot-etps">UBS vermittelt Kunden an Galaxy für Krypto- ETP -Tausch</a></li>
<li><a href="https://en.wikipedia.org/wiki/Galaxy_Digital_%28company%29">Galaxy Digital (company) - Wikipedia</a></li>
<li><a href="https://gendz.web.id/en/ubs-taps-galaxy-wealth-clients-swap-bitcoin-etp-shares/">UBS Taps Galaxy: Wealth Clients Can Swap Bitcoin for ETP Shares</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#wealth management`, `#institutional adoption`, `#ETPs`, `#banking`

---

<a id="item-finance-news-9"></a>
### [Fed Rate Decision Due Wednesday; Markets Expect a Hike](https://decrypt.co/384837/fed-decide-interest-rates-heres-what-expect) ⭐️ 6.0/10

The Federal Reserve is scheduled to decide on interest rates on Wednesday, and markets are described as almost certain of a rate increase, despite Donald Trump&\#x27;s calls for a cut. The item gives no figure for the expected change or the current rate, and it says Bitcoin traders are focused on what happens in 2027 without explaining why.

rss · Decrypt \(加密市场\) · Dec 8, 19:16

**「Background」** The Federal Open Market Committee, the Fed body that sets interest rates, is expected to raise its benchmark rate by a quarter point to 4.00%–4.25% at its December 8–9 meeting, according to KPMG — which would be the second hike in three meetings after September&\#x27;s move to 3.75%–4.00%. Reuters reported markets were fully pricing in three quarter-point hikes by mid-2027.

**「Who is affected」** A hike would raise borrowing costs for US households and businesses tied to variable-rate loans, and a 25 basis point move to 4.00%–4.25% is 95% priced in by traders, according to MarketPulse.

<details><summary>References</summary>
<ul>
<li><a href="https://kpmg.com/us/en/articles/2026/december-2026-fed-primer.html">Fed hikes, signals more to come - kpmg.com</a></li>
<li><a href="https://www.reuters.com/business/fed-raise-interest-rates-this-month-again-early-next-year-2026-12-02/">Fed to raise interest rates this month and again early next ...</a></li>
<li><a href="https://www.marketpulse.com/markets/fomc-december-2026-trading-playbook-fed-rate-hike-and-2027-dot-plot-in-focus/">FOMC December 2026 trading playbook: Fed rate hike and 2027 dot...</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#Bitcoin`, `#market expectations`

---

<a id="item-finance-news-10"></a>
### [Microsoft Urges Governments to Set Legal Limits on AI Development](https://decrypt.co/384839/microsoft-wants-governments-legal-limits-ai-development) ⭐️ 6.0/10

Microsoft is reportedly pushing governments to require mandatory testing of the most powerful AI models, restrict dangerous capabilities, and impose banking-style identity checks on cloud customers, according to Decrypt. The measures are proposals, not enacted policy, and the report gives no figures or timelines.

rss · Decrypt \(加密市场\) · Dec 8, 18:36

**「Background」** Microsoft laid out the proposals in a Dec. 8 AI safety white paper, which also calls for tighter checks on access to high-risk capabilities and safety controls for AI agents, according to TechRepublic and i10X News. The paper compares its demands with existing requirements under the EU AI Act, the European Union&\#x27;s AI regulation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techrepublic.com/article/news-microsoft-ai-safety-government-testing/">Microsoft Wants Mandatory Safety Tests for Top AI Models</a></li>
<li><a href="https://i10x.ai/news/microsoft-ai-safety-white-paper-kyc-cloud-compute-model-testing">Microsoft AI Safety White Paper: KYC and Model Tests - i10X News</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#Microsoft`, `#tech policy`, `#cloud computing`, `#government oversight`

---

<a id="item-finance-news-11"></a>
### [Tether Plans Stake in Ethena Labs](https://cointelegraph.com/news/tether-invest-ethena-labs-widen-defi-stablecoin?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Tether plans to take a stake in Ethena Labs, which will launch a USDT lending business for institutional borrowers in early 2027 and expand its use of Tether&\#x27;s gold-backed token in strategies supporting USDe. The report gave no deal size, valuation, or terms.

rss · Cointelegraph \(加密市场\) · Dec 8, 19:36

**「Background」** Ethena Labs runs a DeFi protocol that issues USDe, a dollar-denominated digital asset, and Tether announced the planned investment on 8 December 2026 as part of efforts to expand use of its stablecoins and gold-backed token across decentralized finance.

**「Impact」** The move would tie Tether more closely to Ethena&\#x27;s DeFi operations, giving institutional borrowers a new USDT-based lending venue and widening use of Tether&\#x27;s gold-backed token within the crypto sector.

<details><summary>References</summary>
<ul>
<li><a href="https://tether.io/news/tether-announces-planned-strategic-investment-in-ethena-labs-to-expand-digital-asset-liquidity-across-decentralized-finance/">Tether Announces Planned Strategic Investment in Ethena Labs ...</a></li>
<li><a href="https://ethena.fi/">Ethena - Digital Dollars for the Internet Economy</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#DeFi`, `#crypto investment`, `#Tether`, `#Ethena Labs`

---