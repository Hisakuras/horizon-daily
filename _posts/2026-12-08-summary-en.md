---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 135 items, 25 important content pieces were selected

---

**Technology News**
1. [Linux kernel flaw lets unprivileged users hijack TCP ports since 4.11](#item-tech-news-1) ⭐️ 8.0/10
2. [Researcher Details Zero-Day RCE in Zoom&\#x27;s Custom Video Codec](#item-tech-news-2) ⭐️ 8.0/10
3. [21-year-old Linux Netfilter IPv6 flaw allows firewall bypass](#item-tech-news-3) ⭐️ 8.0/10
4. [TeamViewer Fixes CVSS 10.0 Client RCE Vulnerability Chain](#item-tech-news-4) ⭐️ 8.0/10
5. [NVIDIA, Microsoft, OpenAI, Notion Form AI Agent Alliance](#item-tech-news-5) ⭐️ 8.0/10
6. [Cohere Releases Transcribe 2 Open-Weight Speech Model](#item-tech-news-6) ⭐️ 7.0/10
7. [Field reports show non-engineers vibe-coding practical tools](#item-tech-news-7) ⭐️ 7.0/10
8. [Opinion: GitHub needs collective moderation primitives](#item-tech-news-8) ⭐️ 7.0/10
9. [LoRa Brings Off-Grid Connectivity to a Remote Alpine Hut](#item-tech-news-9) ⭐️ 7.0/10
10. [Cohere Releases Apache 2.0 Transcribe 2 Models, Simon Willison Builds Live Transcription App](#item-tech-news-10) ⭐️ 7.0/10
11. [GitHub 向所有 Copilot 套餐开放 Copilot Fusion 自动模型路由](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic Trial: Claude Code Linked to 14% More New Social Science Projects, No Clear Rise in Papers](#item-tech-news-12) ⭐️ 7.0/10
13. [Microsoft Releases Sico-GUI Android Agent Models Built on Qwen 3.5](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [Nestlé Investigates Breach as Hackers Demand $80 Million](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia Shares Fall Nearly 50% Since October Amid Lawsuit and Accounting Concerns](#item-finance-news-2) ⭐️ 7.0/10
3. [ICE to Accept USDC as Collateral for Crypto Futures](#item-finance-news-3) ⭐️ 6.0/10
4. [UK to Extend Digital Securities Sandbox to 2032](#item-finance-news-4) ⭐️ 6.0/10
5. [DTCC and Broadridge Plan Onchain Proxy Voting for Tokenized Stocks by 2027](#item-finance-news-5) ⭐️ 6.0/10
6. [Strive buys 758 BTC for $35 million, now second-largest public bitcoin holder](#item-finance-news-6) ⭐️ 6.0/10
7. [Strategy buys 500 more bitcoin despite $24.4 billion in paper losses](#item-finance-news-7) ⭐️ 6.0/10
8. [Lloyds Launches Blockchain Wallet for Tokenized Deposits and Money Market Funds](#item-finance-news-8) ⭐️ 6.0/10
9. [UK Regulators Set 2028 Target for Tokenized Securities Rules](#item-finance-news-9) ⭐️ 6.0/10
10. [NSA Reportedly Weighs Clearances for AI Cryptography Research](#item-finance-news-10) ⭐️ 6.0/10
11. [Ionic Digital Sells Remaining Bitcoin for $175M to Fund Data Centers](#item-finance-news-11) ⭐️ 5.0/10
12. [Bank Lobby Backs Maxine Waters for House Committee Chair](#item-finance-news-12) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux kernel flaw lets unprivileged users hijack TCP ports since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

A Linux kernel flaw present since version 4.11 allows unprivileged users to hijack TCP ports, according to a writeup linked from the oss-security mailing list. The issue involves binding behavior that lets an attacker take over a port already in use by a legitimate service. Community analysis notes the exploit depends on conditions such as the legitimate service not supporting IPv6 and the attacker being able to bind the port, including the privilege check for ports below 1024. A fixed kernel is reportedly available, though the changelog entry is described as terse.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Background」** The flaw is tracked as CVE-2026-143532, and the oss-security posting states that an unprivileged user, process, or sandboxed app can hijack a port already in use by another process and receive all of its traffic, with no special configuration required; TCP listeners on 0.0.0.0 are affected. The practical scope is narrowed by the fact that binding ports below 1024 still requires root, so services on privileged ports are not exposed to an unprivileged attacker.

**「Impact」** Shared systems such as bastion or jump hosts are the most exposed, since an attacker who already has a shell could use the flaw to intercept traffic intended for a legitimate service. Administrators should update to a fixed kernel and can use auditd rules to detect attempts to exploit the binding behavior.

**「Community discussion」** Commenters debated how exploitable the flaw is: josephcsible argued it is limited because systems are not vulnerable if the legitimate service supports IPv6 or if the attacker cannot bind the port, notably ports below 1024. 5G\_activated suggested SELinux port labeling and policy enforcement might mitigate the effect, while gumbo noted a reverse variant where an attacker seeds an IPv4 socket to hijack an IPv6-only listener.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss-security - CVE - 2026 - 143532 : Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4 . 11</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp`, `#privilege-escalation`

---

<a id="item-tech-news-2"></a>
### [Researcher Details Zero-Day RCE in Zoom&\#x27;s Custom Video Codec](https://mrbruh.com/zoom/) ⭐️ 8.0/10

A security researcher published a technical account of finding a zero-day remote code execution vulnerability in Zoom&\#x27;s custom video codec. The write-up describes reverse-engineering the proprietary codec and the analysis that led to the flaw. The item provides no confirmed disclosure timeline, affected versions, or vendor response, so whether the issue has been patched or is exploitable in current Zoom builds is not established here.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**「Background」** The researcher says he began the hunt after reading a separate writeup in which an AI tool found a Zoom zero-day RCE in under 24 hours, and he set out to see whether a human could match it and how long it would take. Search results describe the flaw as a still-unpatched buffer overflow in Zoom&\#x27;s custom H.264 decoder, located in zlt.dll with counterparts on Linux, macOS, and Android, and report that Zoom closed his report as &quot;Informative.&quot; These details come from secondary summaries of the writeup rather than the source item itself, which was not available.

**「Practical impact」** The write-up does not state whether Zoom has acknowledged or patched the codec flaw, so users cannot yet confirm a fix exists. Zoom&\#x27;s security bulletin page, as indexed, directs users to update the Zoom app to the latest version for security fixes, and Zoom has separately patched other remote code execution issues in its annotation feature \(CVE-2026-53413\) in August 2026, showing the client has a recent history of RCE-class bugs. Until disclosure details are confirmed, the practical action is to keep the Zoom client current and treat meeting media from untrusted participants cautiously.

**「Community Discussion」** One commenter reported that a non-admin Zoom session on their PC left behind an hourly update-check scheduled task that ran even when that user was logged out, and that the process was later flagged by proctoring software during another user&\#x27;s exam. The account is a single user&\#x27;s experience and does not establish Zoom&\#x27;s default behavior across installations.

<details><summary>References</summary>
<ul>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh ...</a></li>
<li><a href="https://daily.dev/posts/finding-a-zero-day-rce-in-zoom-s-custom-video-codec-bwv8egzs7">Finding a zero-day RCE in Zoom&#x27;s custom video codec - daily.dev</a></li>
<li><a href="https://x.com/IntCyberDigest/status/2129718780716822773">International Cyber Digest on X: &quot;‼️ A researcher says Zoom ...</a></li>
<li><a href="https://www.zoom.com/en/trust/security-bulletin/">Zoom Security Bulletins</a></li>
<li><a href="https://www.securityweek.com/zoom-patches-zero-click-code-execution-vulnerability/">Zoom Patches Zero-Click Code Execution Vulnerability</a></li>
<li><a href="https://securityaffairs.com/197042/hacking/zoom-patches-zoomsday-zero-click-flaw-enabling-remote-code-execution.html">Zoom Patches “Zoomsday” Zero-Click Flaw Enabling Remote Code ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability-research`, `#video-codecs`, `#zoom`, `#reverse-engineering`

---

<a id="item-tech-news-3"></a>
### [21-year-old Linux Netfilter IPv6 flaw allows firewall bypass](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

A 21-year-old flaw in the Linux kernel&\#x27;s Netfilter connection-tracking IPv6 fragment reassembly code allows crafted IPv6 fragments to bypass firewalls, according to a report by Orca Security. The bug affects a widely deployed subsystem, and the report is a secondary blog account rather than an independently measured result. No patch version, CVE identifier, or affected kernel range is provided in the supplied material.

hackernews · talboren · Dec 7, 21:20 · [Discussion](https://news.ycombinator.com/item?id=50800830)

**「Background」** The flaw is tracked as CVE-2026-139281 and sits in the Linux kernel&\#x27;s Netfilter connection tracking \(conntrack\) subsystem, where crafted IPv6 fragments with long extension headers overflow an internal byte offset calculation and truncate it. Netfilter conntrack is the component that lets stateful firewalls track established connections, so a reassembly error there can cause packets to be classified inconsistently with the firewall&\#x27;s rules. The bug&\#x27;s roughly 21-year age means kernels spanning many long-term-support and embedded releases may carry the affected code.

**「Impact」** Because the flaw sits in Netfilter connection tracking, systems relying on that subsystem for IPv6 packet filtering may not enforce intended rules against crafted fragments. The supplied material does not specify which kernel versions are affected or whether a fix is available, so administrators should verify patch status with their distribution rather than assume current kernels are covered.

**「Community discussion」** Commenters focused on fragmentation as a recurring source of networking bugs, with one former embedded-device developer describing IPv4 and IPv6 fragments as causes of &quot;packets-of-death&quot; and other faults. Others argued fragmentation should be removed entirely, while one commenter clarified that IPv6 permits fragmentation only at the sending host, not at routers. A commenter also noted the story was covered in an earlier Hacker News submission.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-139281">CVE-2026-139281 - Red Hat Customer Portal</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security`, `#networking`, `#ipv6`, `#firewall`

---

<a id="item-tech-news-4"></a>
### [TeamViewer Fixes CVSS 10.0 Client RCE Vulnerability Chain](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer published a security bulletin on December 7 disclosing a vulnerability chain in its clients that allows network-based remote code execution, rated CVSS 3.1 10.0. The desktop client fix is version 15.84.7, and fixed versions are available for all supported platforms. TeamViewer says there is no indication the flaw has been exploited and is withholding technical details for now. As a stopgap, it added a server-side measure so devices on affected versions accept connections only from partners that connected successfully before; new connections require an update, and the company says this does not replace the security update.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**「Background」** TeamViewer clients are the installed desktop applications used to initiate and accept remote sessions, distinct from the browser-based version some users prefer. The bulletin&\#x27;s server-side restriction—limiting affected, unpatched devices to partners that previously connected successfully—is a temporary containment measure, not a substitute for installing the fixed desktop build 15.84.7.

**「What to Do」** Users who cannot update immediately should stop the affected TeamViewer applications and services, according to the bulletin. Because the server-side restriction blocks first-time inbound connections to unpatched devices, support workflows that rely on new partners connecting will fail until the client is updated to 15.84.7 or the corresponding fixed version for the platform.

**「Community Reaction」** Commenters debated client design: one said they prefer browser versions of remote-access and meeting tools over installed apps, while another asked for a client-only mode that lets a user provide support without accepting inbound access, noting SSH separates client and server but commercial remote-desktop tools generally do not. A commenter also observed TeamViewer&\#x27;s Frankfurt-listed stock rose 1.45% despite the disclosure.

**Tags**: `#security`, `#vulnerability`, `#remote-access`, `#software-updates`

---

<a id="item-tech-news-5"></a>
### [NVIDIA, Microsoft, OpenAI, Notion Form AI Agent Alliance](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

NVIDIA, Microsoft, OpenAI, and Notion announced an industry alliance on December 7 to make AI agents share data and context across platforms. Notion initiated the group and approached Microsoft, with NVIDIA and OpenAI joining afterward, according to the announcement. The alliance says it will start from existing specifications — MCP, AGENTS.md, Agent Skills, and Agent Plugins — and extend them to fill standards gaps, while inviting other vendors to join or achieve compatibility through standard APIs. User conversation history, long-term memory, and preferences remain on the original platform and are not shared by default. The announcement is a stated plan; the source provides no confirmation of adoption or implementation details.

telegram · zaihuapd · Dec 8, 02:11

**「Background」** The alliance builds on four specifications already in use for passing context between agents: MCP, AGENTS.md, Agent Skills, and Agent Plugins. Reporting on the announcement describes MCP and Agent Skills as standards developed by the companies involved, with Agent Plugins created by OpenAI on top of Agent Skills. The consortium&\#x27;s stated aim is to extend these existing standards rather than start from a new protocol.

**「Impact」** For enterprises running multi-step agent workflows, the alliance&\#x27;s stated goal targets the need to re-upload documents and instructions when switching between tools. Because user memory and history stay platform-local, cross-platform interoperability would depend on the extended standards and standard APIs the group says it will develop, not on shared user state.

<details><summary>References</summary>
<ul>
<li>Nvidia, OpenAI, and Microsoft are forming a consortium to connect AI agents</li>
<li>Nvidia, Microsoft, OpenAI and Notion form AI data interoperability consortium - SiliconANGLE</li>
<li>Nvidia, Microsoft, OpenAI Team Up on Agent Context Interoperability, Anthropic Left Out — BigGo Finance</li>

</ul>
</details>

**Tags**: `#AI agents`, `#interoperability standards`, `#MCP`, `#industry alliance`, `#AI infrastructure`

---

<a id="item-tech-news-6"></a>
### [Cohere Releases Transcribe 2 Open-Weight Speech Model](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere has released Transcribe 2, an open-weight speech recognition model, according to the company&\#x27;s blog post. The release drew practitioner discussion focused on dictation accuracy, hallucination behavior, and the gap between benchmark scores and real-world performance. Commenters reported mixed results: one described strong accuracy on everyday dictation, while another measured word error rate roughly twice that of Whisper large v3 on a manually labeled set of radio recordings. The supplied material does not include model size, license terms, or benchmark figures from Cohere itself.

hackernews · handfuloflight · Dec 7, 19:49 · [Discussion](https://news.ycombinator.com/item?id=50799662)

**「Background」** Cohere Transcribe 2 is the successor to Cohere&\#x27;s earlier open-weight speech model, cohere-transcribe-03-2026, and the company also released a smaller 450-million-parameter sibling, Transcribe 2 Nano. Both are Apache 2.0-licensed and cover 14 languages, with Cohere claiming the lowest English word error rate among open-weight models as of December 2026. The community discussion centers on whether that benchmark standing holds outside dictation, with one commenter reporting roughly 2x the word error rate of Whisper large v3 on manually labeled radio recordings.

**「Practical impact」** For teams evaluating Transcribe 2, the community evidence points to a domain-dependent trade-off rather than a uniform upgrade: one commenter&\#x27;s manually labeled radio-recording benchmark put Transcribe 2 at roughly twice the word error rate of Whisper large v3, while another reported it outperforming Parakeet ultra in short dictation use. That suggests practitioners should validate on their own audio before switching, since accuracy on clean dictation may not carry over to noisy or specialized recordings.

**「Community Discussion」** One commenter said Transcribe 2 is highly accurate for daily dictation, including fast, mumbled speech, and called it an improvement over Parakeet ultra in brief testing. Others cautioned that ASR benchmarks can overstate practical performance, citing catastrophic hallucination, and one reported a WER about 2x Whisper large v3 on police and fire radio recordings, while still calling it the best model they had tried for that use case.

<details><summary>References</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open - Weight Speech Recognition | Cohere</a></li>
<li><a href="https://audiotale.net/articles/cohere-transcribe-2-open-apache-2-0-speech-model-4-39-english-wer-runs-on-vllm">Cohere Transcribe 2 : open Apache 2.0 speech model , 4.39...</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-weight-models`, `#ASR`, `#machine-learning`, `#benchmarking`

---

<a id="item-tech-news-7"></a>
### [Field reports show non-engineers vibe-coding practical tools](https://fig.blue/posts/they-are-vibecoding-in-the-field/) ⭐️ 7.0/10

A field-report-style blog post, discussed on Hacker News, argues that non-engineers are using AI-assisted &quot;vibe coding&quot; to build practical tools, and commenters supplied concrete deployment stories. One commenter working on maritime surveillance for developing countries described building tools for micro-nations combating illegal fishing and other crimes; another, at Retool, said a Stripe payment traced to the US Army Corps of Engineers, which had a dredging-related problem. A third commenter said internal-tool friction at several software companies leads someone, engineer or not, to vibe-code around rough edges. These are anecdotal practitioner accounts, not measured results or a technical breakthrough.

hackernews · nathanfig · Dec 7, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50797510)

**「Background」** &quot;Vibe coding&quot; refers to building software by describing intent to an AI model and accepting generated code, often with limited manual review. The practice gained traction as coding assistants became capable enough for non-engineers to produce working tools, which is the setting for this field report and the practitioner stories in its comment thread.

**「Why it matters」** The accounts suggest internal tools and resource-constrained field operations are early adoption sites, and that organizations may respond either by banning vibe-coded tools to protect existing systems or by making APIs easier for a wider audience to consume, according to one commenter. No compatibility or support guarantees were reported.

**「Discussion」** Commenters were broadly positive, with one arguing there is pent-up creativity among people who never had the time or money to learn coding, music, or engineering, and that AI now lets them produce something &quot;good enough&quot; for their lives and communities. Others countered with concrete stories of internal-tool churn and management edicts banning vibe-coded tools, showing adoption is contested inside organizations.

**Tags**: `#vibe-coding`, `#AI-assisted-development`, `#internal-tools`, `#software-practice`, `#community-discussion`

---

<a id="item-tech-news-8"></a>
### [Opinion: GitHub needs collective moderation primitives](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 7.0/10

A blog post by woodruffw argues that GitHub should add collective moderation primitives to help maintainers cope with spam, bot-driven, and low-quality pull requests, including AI-assisted contributions. The post is an opinion piece rather than a GitHub announcement, and no specific feature, version, or rollout is described. Commenters propose concrete mechanisms such as rate-limiting unregistered bots, contributor strike systems for abandoned pull requests, and approval-gated PRs that auto-close submissions from unapproved users.

hackernews · woodruffw · Dec 7, 16:54 · [Discussion](https://news.ycombinator.com/item?id=50797440)

**「Background」** The post responds to a broader surge in low-quality and AI-generated pull requests that maintainers have reported over the past year. External coverage cited in search results describes AI-tool-opened PRs rising from roughly 4 million in September 2025 to more than 17 million by March 2026, with maintainers estimating about 1 in 10 worth reviewing, and reports that GitHub introduced new maintainer controls on August 27, 2026. The author&\#x27;s argument is that such per-repository controls are insufficient without platform-level collective moderation primitives.

**「Impact」** Maintainers already adopt workarounds: one commenter cites the Lean project&\#x27;s bot that auto-closes new PRs unless the author is approved, requiring an issue discussion first. Others note that abandoned PRs stall progress and force maintainers to redo work, which is the burden the proposed primitives would target.

**「Community discussion」** deckar01 reports that a gharchive analysis of one day showed 99% of users PR&\#x27;d one repo, 1% two, and 0.1% three, with the few PRing five or more repos appearing to be bots, and asks GitHub to rate-limit unregistered bots. marcyb5st proposes a strike system for stale PRs, themaxdavitt suggests some spam comes from well-intentioned developers accepting AI offers to open PRs, and nixpulvis warns that collective moderation would need codified community standards to avoid applying one community&\#x27;s rules to another.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/github-restricts-pull-requests-ai-slop/">GitHub gives maintainers new controls as AI-generated pull ...</a></li>
<li><a href="https://byteiota.com/github-pr-limits-ai-spam-open-source/">GitHub PR Limits: Open Source Fights Back Against AI ...</a></li>
<li><a href="https://thenewstack.io/ai-generated-code-crisis/">Open source maintainers are drowning in AI-generated pull ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#github`, `#moderation`, `#ai-generated-content`, `#software-engineering`

---

<a id="item-tech-news-9"></a>
### [LoRa Brings Off-Grid Connectivity to a Remote Alpine Hut](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

A practical engineering write-up describes using LoRa to provide off-grid communication at a remote alpine hut, covering hardware selection, range, and real-world deployment challenges. The author paired a LoRa radio with an ESP32-C3 Super Mini and a small OLED display, reporting communication over several kilometers and forwarding data to an MQTT broker for dashboard use. The account is a hands-on field deployment rather than a vendor announcement or independently benchmarked result, and the source material available here does not include the full article&\#x27;s measured figures or limitations.

hackernews · quintussss · Dec 7, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50793627)

**「Background」** LoRa is a low-power, long-range radio modulation that lets small embedded devices send short data packets over kilometers without cellular or Wi-Fi infrastructure. The project described here links a solar-powered family hut in the Austrian Alps to the owner&\#x27;s parents&\#x27; house about 3 km away, using an ESP32 and an EBYTE E32 module to relay temperature, solar output, and battery readings to a dashboard. A Python script and a digital elevation model were used to confirm a direct line of sight between the two sites before deployment.

**「Impact」** For builders considering similar setups, the account suggests LoRa can bridge multi-kilometer gaps to an MQTT backend using inexpensive components, but the community comments flag practical caveats: one commenter reported that cheap OLED displays failed in their experience, and another questioned whether line-of-sight to a town would also allow cellular coverage, implying LoRa&\#x27;s advantage depends on the specific terrain and site.

**「Community Discussion」** Commenters debated whether LoRa is the right tool: one described running LoRaWAN with The Things Network near Munich and noted messages sometimes only arrived via distant gateways, while another said they want to use LoRa but lack a concrete need. A third pointed to Lacuna Space&\#x27;s satellite constellation for LoRa nodes, and another questioned whether cellular signal would reach the hut if there were direct line of sight to a town.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/">No Internet, No Problem: LoRa for an Off-Grid Alpine Hut</a></li>
<li><a href="https://blog.adafruit.com/2026/12/07/no-internet-no-problem-lora-for-an-off-grid-alpine-hut/">No internet, no problem: LoRa for an off-grid Alpine hut</a></li>

</ul>
</details>

**Tags**: `#LoRa`, `#off-grid networking`, `#wireless communication`, `#embedded systems`, `#IoT`

---

<a id="item-tech-news-10"></a>
### [Cohere Releases Apache 2.0 Transcribe 2 Models, Simon Willison Builds Live Transcription App](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere released the Transcribe 2 family of speech-to-text models, comprising a full-sized model \(4.32GB\) and a &quot;nano&quot; variant \(933MB\), both under the Apache 2.0 license. Simon Willison built a web app, cohere-transcribe-ui, that lets users upload audio, record from a microphone, or run live transcription against either model or both simultaneously. Live transcription is not natively supported by the models; the app implements it by detecting small pauses in audio and re-processing the growing clip up to a 20-second cap, occasionally revising earlier words as more context arrives. The models score well on the Hugging Face OpenASR leaderboard, and Cohere hosts a live demo.

rss · Simon Willison · Dec 7, 21:46

**「Background」** Cohere&\#x27;s Transcribe 2 family is an update to its earlier open-source transcription model, with the new release adding a 450M-parameter Nano variant alongside the full model. Cohere&\#x27;s changelog lists word-level timestamps and automatic language detection as features of both models, and the company claims the full model is the highest-ranked open model on Hugging Face&\#x27;s OpenASR leaderboard.

**「Impact」** Because both models ship under Apache 2.0, developers can self-host and modify them without the licensing restrictions that apply to many proprietary speech-to-text APIs. The app&\#x27;s pause-detection approach to live transcription is a workaround rather than a model capability, so anyone building real-time use cases should expect occasional word revisions as audio context grows.

<details><summary>References</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2: Open-Weight Speech Recognition | Cohere</a></li>
<li><a href="https://docs.cohere.com/changelog/transcribe-2">Announcing Cohere Transcribe 2 and Transcribe 2 Nano | Cohere</a></li>
<li><a href="https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/">Cohere updates its open source transcription model, launches ...</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#open-source-models`, `#cohere`, `#ai-tools`, `#transcription`

---

<a id="item-tech-news-11"></a>
### [GitHub 向所有 Copilot 套餐开放 Copilot Fusion 自动模型路由](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub 宣布 Copilot Fusion 已向所有 Copilot 套餐正式开放，该功能会按每轮任务自动选择模型，并提供三档强度。GitHub 称 Fusion Max 在 Artificial Analysis 编程智能体指数中排名第一，单任务成本约为 Claude Code 搭配 Opus 5.5 的三分之一。费用按所用模型的标准费率计算，付费套餐在 2026 年底前享受七折优惠。上述排名与成本对比均来自 GitHub 自身说法，目前尚无独立验证或更详细的技术说明。

telegram · zaihuapd · Dec 8, 00:23

**「Background」** GitHub first introduced Copilot Fusion in late October 2026 as a way to route and orchestrate Anthropic and OpenAI models, and at that time it reported that Fusion Max scored 60 on the Artificial Analysis Coding Agent Index, within two points of Claude Code with Opus 5.5 Max. The current announcement extends Fusion to all Copilot plans and adds a claim that Fusion Max now ranks first on that index at roughly one-third the per-task cost of Claude Code with Opus 5.5. Both the ranking and cost figures come from GitHub and Artificial Analysis, not from independent measurement.

**「Practical impact」** GitHub says Fusion bills at each selected model&\#x27;s standard rates, with paid plans discounted 30% through the end of 2026, so teams should expect per-task costs to vary with the tier and models Fusion routes to. Independent benchmark coverage reports Fusion Max at $5.59 per task versus $11.42 for Claude Code with Opus 5.5 Max, but also shows uneven results across sub-benchmarks \(first on Terminal-Bench 4.0, third on FrontierCode\), so developers should validate routing quality on their own workloads rather than rely on the headline ranking.

<details><summary>References</summary>
<ul>
<li>GitHub Copilot Fusion orchestrates Anthropic and OpenAI models to balance performance and cost | Artificial Analysis</li>
<li>Route and orchestrate models with GitHub Copilot Fusion - GitHub Changelog</li>
<li><a href="https://e-acc.ai/story/0f4ffd65-3769-4662-b68c-8a1708a2cbd2">Artificial Analysis Finds Copilot Fusion Near Opus 5 . 5 at Roughly Half...</a></li>
<li><a href="https://dataempower.net/hot-news/copilot-fusion-half-cost-leftover-edits/">Copilot Fusion Max: near Claude Code at half the cost .</a></li>

</ul>
</details>

**Tags**: `#GitHub Copilot`, `#模型路由`, `#AI 编程助手`, `#成本优化`, `#开发者工具`

---

<a id="item-tech-news-12"></a>
### [Anthropic Trial: Claude Code Linked to 14% More New Social Science Projects, No Clear Rise in Papers](https://www.anthropic.com/research/social-science-rct) ⭐️ 7.0/10

Anthropic on December 7 published results from a randomized controlled trial in which it gave 400 social scientists who had not previously used coding agents free access to Claude Code for two months starting in March. Six months later, participants had started 14% more new empirical projects than the control group, but submitted or publicized papers did not increase significantly, and paper quality scores were comparable to the control group. After the free period, 31% of participants paid for a Claude Max subscription, versus 14% in the control group. The researchers said data availability and writing, rather than coding, were the main bottlenecks.

telegram · zaihuapd · Dec 8, 05:07

**「Background」** Anthropic&\#x27;s trial was designed to test whether agentic coding tools help researchers outside software engineering, so it recruited 400 social scientists who had not previously used coding agents and gave them free Claude Code access for two months starting in March. The study measured new empirical projects, paper submissions and postings, quality ratings, and paid conversion six months later, comparing participants with a control group.

**「Impact」** The result suggests that giving researchers an AI coding agent can accelerate the launch of empirical work without raising publication output, so institutions evaluating such tools should measure downstream outputs such as papers, not just project starts. The 31% versus 14% paid conversion also indicates that a meaningful share of free-trial users continued paying after access ended.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/social-science-rct">Can coding agents accelerate social science? \ Anthropic</a></li>
<li><a href="https://explainx.ai/blog/anthropic-claude-code-social-science-rct-400-researchers-14-percent-more-projects-december-2026">Claude Code Social Science Trial: 14% More Projects ...</a></li>
<li><a href="https://thenextweb.com/news/anthropic-claude-code-social-scientists-trial-projects-not-papers">Anthropic trial finds Claude Code sparked more projects, not ...</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Claude Code`, `#research productivity`, `#randomized controlled trial`, `#AI adoption`

---

<a id="item-tech-news-13"></a>
### [Microsoft Releases Sico-GUI Android Agent Models Built on Qwen 3.5](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

Microsoft released Sico-GUI on December 5, a family of four local GUI-agent models ranging from 0.8B to 9B parameters that can screenshot an Android interface and then click, swipe, or type in response to instructions. The models are built on Alibaba&\#x27;s Qwen 3.5 rather than Microsoft&\#x27;s own Phi line. On the 116-task AndroidWorld benchmark, the largest model completed 61.5% of tasks while the smallest completed 29%. All four models are available for free download under the MIT license on Hugging Face, though the source notes that additional configuration is required to run them on a physical device.

telegram · zaihuapd · Dec 8, 06:05

**「Background」** Sico-GUI is a fine-tune of Alibaba&\#x27;s Qwen 3.5 base models rather than a model trained from scratch; Microsoft&\#x27;s Hugging Face model cards describe the 0.8B, 4B, and 9B variants as fine-tuned from Qwen3.5-0.8B, Qwen3.5-4B, and Qwen3.5-9B respectively, each over seven rounds of data–model co-evolution. The models are multimodal GUI agents for Android, meaning they take screen images as input and output actions such as taps, swipes, and text entry. The source notes that running them on a real device requires additional configuration beyond downloading the weights.

**「Impact」** Developers can download and modify the models freely under MIT, but the source indicates they cannot be run on a real Android phone without extra setup, so on-device deployment is not turnkey. The 29% to 61.5% spread across model sizes also means the smallest variant is substantially less capable on AndroidWorld tasks.

<details><summary>References</summary>
<ul>
<li>microsoft/Sico-GUI-9B · Hugging Face</li>
<li>microsoft/Sico-GUI-4B · Hugging Face</li>
<li>microsoft/Sico-GUI-0.8B · Hugging Face</li>

</ul>
</details>

**Tags**: `#GUI agents`, `#on-device AI`, `#Android automation`, `#Qwen`, `#open-source models`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nestlé Investigates Breach as Hackers Demand $80 Million](https://decrypt.co/384761/nestle-probes-breach-hackers-demand-80-million-bitcoin-monero) ⭐️ 7.0/10

Nestlé is investigating a reported data breach after hackers threatened to leak its internal data unless it pays $80 million in Bitcoin or Monero, according to Decrypt. The attack is attributed to the same group blamed for last month&\#x27;s Holcim hack.

rss · Decrypt \(加密市场\) · Dec 7, 19:33

**「Background」** The ransomware group Emperador claimed on December 6 that it had taken 51 GB of data from Nestlé and threatened to release it by December 26, according to Cryptopolitan. Nestlé says its operations are running normally and that it has brought in outside help for the investigation, per BigGo.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cryptopolitan.com/nestle-investigates-80-million-bitcoin-and-monero-ransom-claim-by-emperador/">Nestlé investigates $80 million Bitcoin and Monero ransom ...</a></li>
<li><a href="https://finance.biggo.com/news/7038cd11-59e3-4eed-98f8-b3ed07e903aa">Nestlé Probes Cyber Breach as Emperador Group Demands $80 ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Nestlé`, `#extortion`, `#corporate risk`, `#cryptocurrency`

---

<a id="item-finance-news-2"></a>
### [Nvidia Shares Fall Nearly 50% Since October Amid Lawsuit and Accounting Concerns](https://decrypt.co/384753/nvidia-shares-plunge-secret-china-deal-board-sued-jensen-huang) ⭐️ 7.0/10

Nvidia shares have fallen nearly half their value since October, according to Decrypt, as a shareholder lawsuit challenges Jensen Huang&\#x27;s return as CEO and newly disclosed accounting weaknesses add to the company&\#x27;s legal troubles. The report gives no specific figures for the share price, the lawsuit, or the accounting issues.

rss · Decrypt \(加密市场\) · Dec 7, 19:02

**「Background」** A shareholder has sued Nvidia&\#x27;s board, accusing it of breaching its duties by rehiring Jensen Huang as CEO after reports he had an affair with a tech executive suspected of Chinese intelligence ties \(tool-1-1\). Separately, reports say Nvidia made a secret 2020 agreement with Beijing that helped Chinese state-linked firms obtain its chips despite U.S. export controls \(tool-2-3\).

**「Impact」** The roughly 50% decline since October directly affects Nvidia shareholders, whose holdings have lost nearly half their value, while the shareholder lawsuit and disclosed accounting weaknesses add governance and legal uncertainty for the company and its investors.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/economy/2026/12/7/nvidia-investor-sues-board-for-damage-caused-by-rehiring-huang">Nvidia investor sues board for damage caused by rehiring Huang</a></li>
<li><a href="https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/">Inside Nvidia&#x27;s &quot;secret agreement&quot; with Beijing, hidden from ...</a></li>
<li><a href="https://companiesmarketcap.com/nvidia/marketcap/">NVIDIA (NVDA) - Market capitalization</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#semiconductors`, `#corporate governance`, `#shareholder litigation`, `#accounting`

---

<a id="item-finance-news-3"></a>
### [ICE to Accept USDC as Collateral for Crypto Futures](https://cointelegraph.com/news/nyse-parent-ice-usdc-as-collateral-crypto-futures?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Intercontinental Exchange \(ICE\), the parent company of the New York Stock Exchange, will allow USDC, a dollar-pegged stablecoin, as collateral for crypto futures starting Dec. 21. The rule change could enable near-real-time margin calls outside traditional banking hours, including overnight and eventually on weekends.

rss · Cointelegraph \(加密市场\) · Dec 7, 16:52

**「Background」** ICE Futures US, the derivatives exchange run by NYSE parent Intercontinental Exchange, is adding USDC — a dollar-pegged stablecoin issued by Circle — to the collateral accepted for crypto futures positions, with the change taking effect Dec. 21.

**「Who is affected」** Traders and brokers using ICE&\#x27;s crypto futures would be able to post USDC as margin and meet margin calls overnight, when bank wires used to move collateral are typically unavailable.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/nyse-parent-ice-usdc-as-collateral-crypto-futures">ICE Expands Crypto Futures Margin Options with USDC</a></li>
<li>NYSE Owner ICE Bets on USDC for After-Hours Margin Calls</li>
<li>ICE Expands Crypto Futures Margin Options with USDC</li>

</ul>
</details>

**Tags**: `#crypto derivatives`, `#stablecoins`, `#market infrastructure`, `#ICE/NYSE`, `#collateral rules`

---

<a id="item-finance-news-4"></a>
### [UK to Extend Digital Securities Sandbox to 2032](https://cointelegraph.com/news/uk-project-athena-accelerate-financial-markets-tokenization?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

The UK Treasury plans to extend its digital securities sandbox to 2032 under Project Athena, and expects tax guidance on tokenized funds by year-end, with paper share certificates to be replaced by digital records from December 2027.

rss · Cointelegraph \(加密市场\) · Dec 7, 13:51

**「Background」** Project Athena is a package of digital-markets measures from HM Treasury, the Bank of England and the Financial Conduct Authority, and it includes extending the Digital Securities Sandbox — a controlled environment where firms can test tokenized securities under regulatory supervision — through 2032.

<details><summary>References</summary>
<ul>
<li>UK extends digital securities sandbox to 2032 under Project Athena</li>
<li>UK launches Project Athena to accelerate tokenized financial markets</li>
<li>UK opens digital securities sandbox to stablecoins from 2027</li>

</ul>
</details>

**Tags**: `#UK regulation`, `#tokenization`, `#digital securities`, `#financial markets`, `#Project Athena`

---

<a id="item-finance-news-5"></a>
### [DTCC and Broadridge Plan Onchain Proxy Voting for Tokenized Stocks by 2027](https://www.theblock.co/news/business/2026-12-07-dtcc-broadridge-onchain-proxy-voting-tokenized-equities-451118) ⭐️ 6.0/10

DTCC and Broadridge reportedly plan to add onchain proxy voting for tokenized equities by 2027, according to The Block, which would let holders of tokenized stocks vote on shareholder matters much as holders of traditional shares do. The report gives no cost, scope, or participant details beyond the two firms.

rss · The Block \(加密市场\) · Dec 7, 16:46

**「Background」** DTCC&\#x27;s tokenization service went live on Oct. 28, and the firm has said eligible DTC-custodied assets are expected to be available on Solana&\#x27;s layer-1 in the second half of 2027. Broadridge has already integrated and tested proxy voting smart contracts within DTCC&\#x27;s Launchpad environment, and in April 2026 it extended its proxy voting platform to tokenized equities on a dedicated Avalanche blockchain.

**「Who Is Affected」** Holders of tokenized equities issued through DTCC&\#x27;s Tokenization Service would gain the ability to vote their shares onchain, a governance right they currently lack compared with holders of traditional shares, according to the companies&\#x27; announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://therwadesk.beehiiv.com/p/dtcc-plans-to-connect-its-tokenization-service-to-solana-in-2027">DTCC Plans to Connect Its Tokenization Service to Solana in 2027</a></li>
<li><a href="https://finviz.com/news/430557/dtcc-and-broadridge-to-enable-on-chain-asset-servicing-and-governance-starting-with-proxy-voting-for-dtc-tokenized-equities">DTCC and Broadridge to Enable On - chain Asset Servicing and...</a></li>
<li><a href="https://genfinity.io/2026/04/07/broadridge-avalanche-on-chain-proxy-voting-galaxy/">Wall Street&#x27;s Voting Infrastructure Goes On - Chain : Broadridge ...</a></li>
<li><a href="https://www.dtcc.com/press-releases/2026/DTCC-and-Broadridge-to-Enable-On-chain-Asset-Servicing-and-Governance">DTCC &amp; Broadridge Advance On-Chain Asset Servicing | DTCC</a></li>
<li><a href="https://cryptobriefing.com/dtcc-broadridge-on-chain-proxy-voting/">DTCC and Broadridge plan onchain proxy voting for tokenized ...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#market infrastructure`, `#corporate governance`, `#equities`, `#DTCC`

---

<a id="item-finance-news-6"></a>
### [Strive buys 758 BTC for $35 million, now second-largest public bitcoin holder](https://www.theblock.co/news/business/2026-12-07-strive-scoops-up-758-btc-35-million-largest-public-company-bitcoin-holder-after-strategy-451115) ⭐️ 6.0/10

Strive bought 758 bitcoin for $35 million, which will bring its total holdings to 44,210 BTC once the purchase settles, making it the largest public-company bitcoin holder after Strategy.

rss · The Block \(加密市场\) · Dec 7, 16:30

**「Background」** Strive, co-founded by Vivek Ramaswamy, held 43,452 BTC a week earlier, ranking fourth among public bitcoin-treasury companies before this purchase moved it to second, behind Strategy&\#x27;s 853,000 BTC, according to a tracker cited by The Block.

<details><summary>References</summary>
<ul>
<li>Strive Becomes Second-Largest Public Bitcoin Treasury Company</li>
<li>Strive buys 758 Bitcoin, bringing total holdings to 44,210 BTC</li>

</ul>
</details>

**Tags**: `#bitcoin`, `#corporate treasury`, `#crypto`, `#M&amp;A/financing`, `#public companies`

---

<a id="item-finance-news-7"></a>
### [Strategy buys 500 more bitcoin despite $24.4 billion in paper losses](https://www.theblock.co/news/business/2026-12-07-michael-saylor-strategy-buys-more-bitcoin-despite-billions-in-unrealized-losses-ai-fears-450894) ⭐️ 6.0/10

Strategy, Michael Saylor&\#x27;s bitcoin treasury company, bought another 500 BTC, lifting its holdings to 853,000 BTC, or more than 4% of bitcoin&\#x27;s supply cap, even as it carries $24.4 billion in unrealized losses. Most of the $319.7 million it raised from common stock sales went toward preferred share buybacks, including $293 million of its STRC preferred stock.

rss · The Block \(加密市场\) · Dec 7, 13:09

**「Background」** Strategy is a publicly traded company that funds bitcoin purchases largely by selling stock and convertible debt, making its treasury a leveraged bet on the cryptocurrency. Its holdings now total 853,000 BTC, which the company says is more than 4% of bitcoin&\#x27;s 21 million supply cap.

**「Impact」** Strategy&\#x27;s shift of most of the $319.7 million raised from common stock sales toward preferred share buybacks, including $293 million of its STRC preferred stock, reduces the capital it directs to new bitcoin purchases, a change relevant to holders of that preferred stock and to investors tracking the company&\#x27;s buying as a source of bitcoin demand.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/strategy-buys-bitcoin-unrealized-losses-141200880.html?fr=sycsrp_catchall">Strategy Buys Bitcoin As Unrealized Losses Hit $24 Billion</a></li>
<li><a href="https://coincodex.com/article/96595/strategy-buys-another-500-bitcoin-as-holdings-reach-853000-btc-despite-244b-loss/">Strategy Buys Another 500 Bitcoin as Holdings Reach 853,000 ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#corporate treasury`, `#Michael Saylor`, `#crypto markets`, `#unrealized losses`

---

<a id="item-finance-news-8"></a>
### [Lloyds Launches Blockchain Wallet for Tokenized Deposits and Money Market Funds](https://www.theblock.co/news/business/2026-12-07-lloyds-launches-blockchain-wallet-for-tokenized-deposits-and-money-market-funds-450872) ⭐️ 6.0/10

Lloyds has launched a blockchain wallet that lets corporate clients use tokenized deposits and trade tokenized money market funds. The announcement gave no figures on scale, fees, or a launch timeline.

rss · The Block \(加密市场\) · Dec 7, 10:21

**「Background」** Lloyds said clients can fund the wallet directly from their Lloyds account and use it to buy and sell tokenized money market funds, with a wider rollout due in the new year, according to the bank&\#x27;s announcement. Tokenized deposits are bank balances converted into digital tokens on a public blockchain.

**「Who is affected」** Lloyds&\#x27; corporate clients gain a way to hold deposits as blockchain-based tokens and settle trades in tokenized money market funds, which the reports describe as the first such private wallet on a public blockchain from a UK lender. The announcement gives no scale, fees, or launch timeline beyond the December 7, 2026 date, so the practical effect on clients&\#x27; cash management is not yet quantifiable.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-07/lloyds-launches-wallet-for-clients-to-have-tokenized-deposits">Lloyds Launches Wallet for Clients to Have Tokenized Deposits</a></li>
<li><a href="https://unchainedcrypto.com/lloyds-launches-tokenized-deposit-wallet-for-corporate-clients-on-a-public-blockchain/">Lloyds Launches Tokenized Deposit Wallet for Corporate ...</a></li>
<li><a href="https://www.lloydsbankinggroup.com/media/press-releases/2026/lloyds/lloyds-launch-private-digital-asset-wallet.html">Lloyds launch private digital asset wallet on public ...</a></li>
<li><a href="https://www.gate.com/news/detail/lloyds-launches-blockchain-wallet-for-tokenized-deposits-and-money-market-26131639">Lloyds Launches Blockchain Wallet for Tokenized Deposits and ...</a></li>
<li><a href="https://gazewire.com/economy/fintech-and-crypto/lloyds-banking-group-debuts-blockchain-wallet-for-tokenized-deposits-and-money-market-funds">Lloyds launches blockchain wallet for tokenized deposits and ...</a></li>

</ul>
</details>

**Tags**: `#blockchain`, `#tokenization`, `#banking`, `#money market funds`, `#Lloyds`

---

<a id="item-finance-news-9"></a>
### [UK Regulators Set 2028 Target for Tokenized Securities Rules](https://decrypt.co/384672/uk-regulators-target-2028-for-permanent-tokenized-securities-regime) ⭐️ 6.0/10

The Financial Conduct Authority and the Bank of England published 18 commitments aimed at helping firms issue, trade and settle tokenized assets in UK wholesale markets, with a permanent regime targeted for 2028. The source gives no detail on the content or scope of the commitments, and the plan is a forward-looking roadmap rather than an enacted rule.

rss · Decrypt \(加密市场\) · Dec 7, 11:40

**「Background」** The FCA and Bank of England set out a shared vision for tokenisation in UK wholesale markets in May 2026 and sought industry views; the 18 commitments now form a joint roadmap, with the Bank also targeting a live synchronisation service for 2028.

**「Who is affected」** Firms planning to issue, trade or settle tokenized securities in UK wholesale markets would face a clearer path once the permanent regime takes effect, targeted for mid-2028, though the roadmap is a plan rather than enacted rules.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bankofengland.co.uk/news/2026/may/fca-and-boe-set-out-shared-vision-for-tokenisation-in-uk-wholesale-markets">FCA and Bank of England set out shared vision for ...</a></li>
<li><a href="https://www.fca.org.uk/news/press-releases/fca-and-bank-england-set-out-shared-vision-tokenisation-uk-wholesale-markets">FCA and Bank of England set out shared vision for ...</a></li>
<li><a href="https://decrypt.co/384672/uk-regulators-target-2028-for-permanent-tokenized-securities-regime">UK Regulators Target 2028 for Permanent Tokenized Securities ...</a></li>
<li><a href="https://outboundinvestment.com/uk-fca-bank-of-england-tokenization-roadmap-2028/">UK Sets Mid-2028 Target for Tokenized Securities Rules</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/07/uk-tokenization-roadmap-sets-mid-2028-target-for-permanent-framework/">UK Tokenization Roadmap Sets Mid-2028 Target for Permanent ...</a></li>

</ul>
</details>

**Tags**: `#tokenization`, `#UK regulation`, `#FCA`, `#Bank of England`, `#wholesale markets`

---

<a id="item-finance-news-10"></a>
### [NSA Reportedly Weighs Clearances for AI Cryptography Research](https://decrypt.co/384661/nsa-weighs-security-clearances-for-ai-cryptography-research-report) ⭐️ 6.0/10

A report says the NSA is considering requiring security clearances for AI cryptography research, which would be the toughest U.S. curbs on cryptography since the 1990s, with Google, OpenAI and Anthropic reportedly pausing work. The item cites no figures or named sources, and the policy is described as under consideration, not enacted.

rss · Decrypt \(加密市场\) · Dec 7, 10:40

**「Background」** Reuters reported the NSA is weighing broad restrictions on AI-powered cryptography research, including requiring U.S. government security clearances in some cases, citing people familiar with the matter. Axios reported that Anthropic, OpenAI and, to a lesser extent, Google told the NSA they were making faster-than-expected progress on math that could help unlock encryption, and that the Trump administration asked them to pause that work.

**「Who would be affected」** If adopted, the reported clearance requirement would directly affect AI researchers and companies doing sensitive cryptography work, since their projects would be routed through the NSA; the report says Google, OpenAI and Anthropic have already paused related work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-06/nsa-mulls-curbs-on-ai-powered-cryptography-work-reuters-says">NSA Weighs Limits on AI Cryptography Research , Reuters Reports</a></li>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li>EXCLUSIVE: US NSA weighing restrictions on AI-powered cryptography work | Reuters</li>
<li>NSA is weighing restrictions on AI-powered cryptography work: Reuters</li>
<li>NSA Weighs Security Clearances for AI Cryptography Research: Report - Decrypt</li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#national security`, `#technology regulation`, `#US government`

---

<a id="item-finance-news-11"></a>
### [Ionic Digital Sells Remaining Bitcoin for $175M to Fund Data Centers](https://cointelegraph.com/news/ionic-digital-sells-bitcoin-data-center-push?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Ionic Digital sold its remaining Bitcoin for $175 million at an average of $58,446 per BTC, with plans to use the net proceeds to expand data center development through 2027.

rss · Cointelegraph \(加密市场\) · Dec 8, 07:43

**「Background」** Ionic Digital is a Texas-based Bitcoin miner that emerged from Celsius Network&\#x27;s Chapter 11 bankruptcy, owned by the failed lender&\#x27;s creditors, and is shifting its business toward data center and AI/HPC infrastructure.

**「Impact」** Ionic Digital&\#x27;s Midland, Texas, mining sites are slated for conversion into AI data centers, and the company says it will stop mining and stop holding Bitcoin once that transition is complete.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/248131/bitcoin-miner-ionic-faces-challenge-from-disgruntled-shareholders">Bitcoin Miner Ionic Faces Challenge From Disgruntled... - Decrypt</a></li>
<li><a href="https://blockspace.media/insight/sachem-head-ionic-digital-ai-stake/">Activist investor Sachem Head takes 6.9% Ionic Digital ... - Blockspace</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/08/ionic-digital-sells-all-2991-bitcoin-for-175m-plans-full-exit-from-mining-for-ai-data-centers/">Ionic Digital Sells All 2,991 Bitcoin for $175M, Plans Full ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4606836-ionic-digital-bitcoin-data-center-expansion/">Ionic Digital exits Bitcoin holdings to fund data center ...</a></li>
<li><a href="https://www.kucoin.com/news/flash/ionic-digital-sells-remaining-2-991-btc-for-175m-to-shift-to-data-center-development-by-2027">Ionic Digital sells remaining 2,991 BTC for $175M to pivot ...</a></li>

</ul>
</details>

**Tags**: `#Bitcoin mining`, `#crypto treasury`, `#data centers`, `#corporate finance`

---

<a id="item-finance-news-12"></a>
### [Bank Lobby Backs Maxine Waters for House Committee Chair](https://cointelegraph.com/news/bank-backs-maxine-waters-house-committee-chair?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

A bank lobby has endorsed Maxine Waters&\#x27; bid to reclaim a House committee chair, according to Bloomberg, following months of bank lobbying in Washington to restrict stablecoin rewards that could compete with traditional deposits.

rss · Cointelegraph \(加密市场\) · Dec 7, 22:05

**「Background」** The endorsement comes from the Financial Services Forum, a lobbying group representing Wall Street&\#x27;s largest banks including JPMorgan Chase, Goldman Sachs and Bank of America, which is backing Rep. Maxine Waters to chair the House Financial Services Committee in the next Congress. It follows months of bank lobbying to restrict stablecoin rewards that could compete with traditional bank deposits.

<details><summary>References</summary>
<ul>
<li><a href="https://news.bgov.com/bloomberg-government-news/bank-lobby-backs-maxine-waters-to-lead-financial-services-panel">Bank Lobby Backs Maxine Waters to Lead Financial Services Panel</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:6b3c0dd23094b:0-bank-lobby-backs-maxine-waters-bid-to-reclaim-house-committee-chair-bloomberg/">Bank lobby backs Maxine Waters’ bid to reclaim... — TradingView News</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#banking regulation`, `#US policy`, `#crypto lobbying`, `#House committee`

---