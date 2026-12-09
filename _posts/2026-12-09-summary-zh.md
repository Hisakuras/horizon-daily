---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 147 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Google 开源 Anneal：用 Lean 4 验证 Rust 程序](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 发布 Nano Banana 3 图像生成模型](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp 披露 CI 系统安全事件，社区称发布密钥被盗](#item-tech-news-3) ⭐️ 8.0/10
4. [欧盟将 AWS 与 Azure 列为 DMA 守门人，限六个月合规](#item-tech-news-4) ⭐️ 8.0/10
5. [vLLM v0.35.0 发布：新增多款模型支持并升级至 Python 3.14](#item-tech-news-5) ⭐️ 7.0/10
6. [论限制 LLM 用于密码学研究有害](#item-tech-news-6) ⭐️ 7.0/10
7. [欧盟被指借程序推进聊天监控立法](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenRouter 2026 报告：单周 250 万亿 token，智能体占 79%](#item-tech-news-8) ⭐️ 7.0/10
9. [Niantic Spatial 发布城市级 3D 重建演示 Vega](#item-tech-news-9) ⭐️ 7.0/10
10. [Cloudflare 命令行工具 cf 1.0 正式发布](#item-tech-news-10) ⭐️ 7.0/10
11. [Earshot：把语音转文字模型压缩到浏览器本地运行](#item-tech-news-11) ⭐️ 7.0/10
12. [AllenAI 发布 SPECTER3 科学检索与专利检索嵌入模型](#item-tech-news-12) ⭐️ 7.0/10
13. [微软呼吁美国明年上半年立法禁止发布危险 AI 能力](#item-tech-news-13) ⭐️ 7.0/10
14. [Perplexity 智能体落地英伟达本地设备，内部试点超 200 万次会话](#item-tech-news-14) ⭐️ 7.0/10

**财经新闻**
1. [美国劳工部为 401\(k\)投资加密货币扫清监管路径](#item-finance-news-1) ⭐️ 7.0/10
2. [SEC 提议将券商财务责任规则适用于加密资产](#item-finance-news-2) ⭐️ 7.0/10
3. [欧盟拟在新一轮对俄制裁中禁止 KuCoin 交易](#item-finance-news-3) ⭐️ 6.0/10
4. [Ionic Digital 以 1.75 亿美元清仓比特币，转向数据中心](#item-finance-news-4) ⭐️ 6.0/10
5. [GameStop 清空比特币储备，以每枚 85,200 美元售出 3,858 枚 BTC](#item-finance-news-5) ⭐️ 6.0/10
6. [CFTC 主席 Selig 称将推进加密规则并保护软件开发者](#item-finance-news-6) ⭐️ 6.0/10
7. [SEC 在特朗普就职数周后结束对 World Liberty Financial 的调查](#item-finance-news-7) ⭐️ 6.0/10
8. [瑞银携手 Galaxy，助美国财富客户将加密资产转入现货 ETP](#item-finance-news-8) ⭐️ 6.0/10
9. [美联储明日利率决议前瞻](#item-finance-news-9) ⭐️ 6.0/10
10. [微软呼吁政府对 AI 开发设法律限制](#item-finance-news-10) ⭐️ 6.0/10
11. [Tether 拟入股 Ethena Labs，扩大 DeFi 布局](#item-finance-news-11) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google 开源 Anneal：用 Lean 4 验证 Rust 程序](https://github.com/google/anneal) ⭐️ 8.0/10

Google 在 GitHub 上发布了 Anneal，一个用 Lean 4 对 Rust 程序做形式化验证的工具。当前版本为 alpha：规格说明写在 Lean 模块中、位于代码之外，配套的 Rust 语法降级工具 tools/anneal-spec/ 尚未被信任，而一等公民式的内联 Rust 规格语法仍属于路线图工作。因此它目前面向愿意在 Lean 中手写规格的验证研究者，而非开箱即用的 Rust 项目。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** Anneal 是 Google 的实验性形式化验证器，目标并非替代 rustc 对安全 Rust 的内存安全保证，而是让开发者证明 unsafe Rust 不存在未定义行为并满足显式契约。当前 alpha 版本的规格写在 Lean 模块中、位于代码之外，配套的 Rust 语法降级工具被标注为不可信，内联 Rust 规格语法仍属路线图工作。

**「对使用者的影响」** 当前 alpha 阶段，规格需写在 Lean 模块中，且依赖 tools/anneal-spec/ 下未经信任的 Rust 语法降级工具，因此团队若要用它验证 Rust 代码，需自行承担规格翻译环节的可信度风险，并等待路线图中的内联 Rust 规格语法。社区讨论中有人提到 Aeneas 同样以 Lean 为主要后端、可将 Rust 程序翻译到多个证明助手，这意味着评估者需要直接比较两者的规格书写方式和信任边界。

**「社区讨论」** 评论者质疑这类 Lean↔Rust 形式化项目究竟主要保证 unsafe Rust 的内存安全，还是保证 Rust 程序的通用正确性，认为这是两个正交领域，单一库未必能同时胜任。有人要求将 Anneal 与另一套 Rust 验证框架 Aeneas 作对比，也有人指出内联规格语言的定义缺失，并追问程序员究竟需要写入口/出口条件、循环不变式还是结构体不变式。另有评论者怀疑为何要用偏数学的 Lean 验证 Rust，而不是采用 Bitwuzla 这类面向编程语言的验证系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google/anneal">google / anneal : Formal verification for Rust programs in Lean ...</a></li>
<li>GitHub - AeneasVerif/aeneas: A verification toolchain for Rust programs · GitHub</li>
<li>Aeneas, a Verification Framework for Rust</li>

</ul>
</details>

**标签**: `#formal-verification`, `#rust`, `#lean4`, `#program-correctness`, `#developer-tools`

---

<a id="item-tech-news-2"></a>
### [Google 发布 Nano Banana 3 图像生成模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

Google 在 Gemini 模型博客上宣布了 Nano Banana 3，这是其 Gemini 系列的新一代图像生成模型。目前公开信息主要来自官方公告和社区试用，尚无独立基准测试。社区反馈集中在两点：一是对示意图和空间关系的理解明显改善，有用户称其生成的“拉链式并道”交通示意图终于合乎逻辑，而此前版本常画出车辆相撞或驶入沟里的混乱场景；二是该模型被用于生成透明背景图像并结合网页视差滚动，构建视觉效果复杂的网站。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 3 是 Google 的 Gemini 图像生成与编辑模型，接替此前的 Nano Banana 2.1。据 Google DeepMind 的模型卡，它基于 Gemini 3.6 Flash 适配而来，部分扩展能力由其他 Gemini 模型（如 Gemini 4 Hydrogen）提供支持。

**「实际影响」** 对开发者而言，最直接的变化是图像生成开始进入网页前端工作流：有 Google 员工提到同事用 NB3 生成透明图像再配合视差滚动搭建网站。不过可用性存在限制，一位 Pro 订阅用户称 Antigravity 内置的 Nano Banana 3 配额被限制为每 5 小时 3 张图，高频使用需考虑额度。另有用户搭建了 NB3 与 2.1 的并排对比投票应用，并指出新模型仍保留了上一代的部分生成怪癖。

**「社区讨论」** 讨论中既有对进步的肯定，也有对路线的分歧：有用户认为 NB3 在示意图推理上明显优于此前版本，但也有开发者表示仍偏好“AI 生成 Python（Blender）/SVG/JS 代码”的方式，因为能得到可复现的图像与资源，而不是纯生成式产物。上述均为个人试用体验，并非系统性评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3</a></li>
<li><a href="https://deepmind.google/models/model-cards/nano-banana-3/">Nano Banana 3 - Model Card — Google DeepMind</a></li>
<li><a href="https://openrouter.ai/google/gemini-nano-banana-3">Nano Banana 3 - Image Generation API Pricing | OpenRouter</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#google-gemini`, `#model-release`, `#web-development`

---

<a id="item-tech-news-3"></a>
### [HashiCorp 披露 CI 系统安全事件，社区称发布密钥被盗](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 在官方论坛发布 HCSEC-2026-64 安全公告，称其 CI 系统发生安全事件，但公告正文未在现有材料中提供，具体受影响范围、时间线和修复状态尚不明确。社区评论称被盗的是 HashiCorp 的发布密钥，并引用了一篇外部博客作为来源，这一说法目前未获官方材料证实。另一家受影响公司 Gigasheet 表示在感恩节期间遭同一攻击者入侵，并公开了三个与 HashiCorp 事件重合的入侵指标（IOC），包括域名 euploading\[.\]com 和两个 IP 地址。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「背景」** HashiCorp 于 12 月 7 日发布安全公告 HCSEC-2026-64 确认了这起事件，公告称根据目前的调查，尚未发现已发布的社区版或企业版 HashiCorp 产品受到影响。外部报道进一步描述了攻击路径：两个被劫持的 GitHub 机器人、耗时约 2 秒的 PR，以及一个跳过 CI 的 Next.js 钩子，被用来从 CI 环境中窃取发布签名密钥。

**「影响」** 据安全公司 Aikido 的调查报道，泄露的凭据可能包括 HashiCorp 的发布密钥、签名服务 Signore 的凭据，以及 Artifactory 令牌和 Terraform Registry 同步令牌；但报道同时指出，目前没有证据表明攻击者已利用这些材料发布恶意更新。The Register 据此建议 Terraform 和 Vault 用户暂缓升级，在确认签名与发布链路可信之前，应谨慎对待新版本。

**「社区讨论」** Gigasheet 方面称其遭遇与 HashiCorp 事件相同的攻击者，并列出 euploading\[.\]com、147\[.\]161\[.\]246\[.\]254 和 103\[.\]237\[.\]102\[.\]191 三个重合 IOC，建议 HashiCorp 排查 northwind-traders\[.\]io、i10320-lab\[.\]com、acme-logistics\[.\]net 等攻击者注册的域名。有评论者指出此类大规模入侵正变得频繁，并询问小型团队在 Kubernetes 等环境上可用的审计与加固方案；另有评论者汇总了此前多条相关讨论链接，但未展开具体内容。

<details><summary>参考链接</summary>
<ul>
<li>HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems - Security - HashiCorp Discuss</li>
<li>HashiCorp Breach: CI Signing Keys and Tokens Exposed</li>
<li>HashiCorp CI/CD Breach (No CVE, HCSEC-2026-64): Hijacked Bots Steal Release-Signing Keys Across 12 Repos - Phoenix Security</li>
<li><a href="https://www.thestack.technology/hashicorp-signing-keys-stolen-repos-tampered-with/">HashiCorp signing keys stolen, repos tampered with</a></li>
<li><a href="https://cybersecuritynews.com/steal-hashicorp-release-keys/">Hackers Steal HashiCorp Release Keys That Could Turn Trusted ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969">HashiCorp&#x27;s keys to the kingdom allegedly nicked in GitHub raid</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#hashicorp`, `#ci-cd`, `#incident-response`

---

<a id="item-tech-news-4"></a>
### [欧盟将 AWS 与 Azure 列为 DMA 守门人，限六个月合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

欧盟委员会于 12 月 8 日将亚马逊 AWS 和微软 Azure 正式指定为《数字市场法》（DMA）下的“守门人”，要求两家在六个月内完成合规；此前 6 月的初步认定已认为二者应受该法约束。欧盟给出的理由是两家是欧洲最大的云服务商、企业依赖度高且难以转向其他供应商。亚马逊称该认定在事实和法律上均属错误，将向欧盟法院上诉；微软则称监管机构忽视了谷歌云和 Gemini 日益增强的实力。上述内容来自 Telegram 转述，细节有限，且报道日期与链接中的日期存在不一致，具体条款与合规范围尚待官方文件确认。

telegram · zaihuapd · 12月9日 02:53

**「背景」** 《数字市场法》是欧盟针对大型“守门人”平台的事前监管规则，被指定的企业须在限期内调整捆绑、互操作与数据使用等做法。欧盟委员会在 12 月 8 日的公告中称，这是首次将云计算服务纳入守门人指定，对象分别是亚马逊的 AWS 和微软的 Azure。此前 6 月的初步认定已认为这两家应受该法约束，本次为正式指定。

**「影响」** 被指定后，AWS 和 Azure 须在六个月内履行 DMA 义务，重点涉及降低企业客户迁移壁垒与消除软件捆绑限制；使用这两家云服务的企业客户可能获得更便利的跨云迁移条件。两家公司已表示反对，亚马逊称将上诉，因此合规时间表仍可能因法律程序而变动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon &#x27;s and Microsoft&#x27;s cloud services ...</a></li>
<li><a href="https://www.neowin.net/news/eu-officially-designates-aws-and-azure-as-gatekeepers-under-the-dma-act/">EU officially designates AWS and Azure as gatekeepers ... - Neowin</a></li>
<li><a href="https://www.computerweekly.com/news/366655687/EU-names-AWS-and-Azure-as-DMA-cloud-gatekeepers-in-six-month-push">EU names AWS and Azure as DMA cloud gatekeepers in six - month ...</a></li>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon &#x27;s and Microsoft&#x27;s cloud services ...</a></li>

</ul>
</details>

**标签**: `#欧盟监管`, `#云计算`, `#数字市场法`, `#AWS`, `#Azure`

---

<a id="item-tech-news-5"></a>
### [vLLM v0.35.0 发布：新增多款模型支持并升级至 Python 3.14](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 7.0/10

vLLM v0.35.0 已发布，包含 1709 个提交、571 位贡献者（其中 193 位为新贡献者）。该版本新增 Kimi K3.1 Pro（NVIDIA Blackwell 与 AMD MI355X）、腾讯 HY4/HY4 Flash、Thinking Machines Inkling 2 Small/Mini、NVIDIA Nemotron Shortcut 与 Nemotron Labs Diffusion 3B/8B 等模型支持，并加入 DeepSeek-V4.1 在 A100（SM80）和 H100（SM90）上的支持。所有发布 Docker 镜像默认从 Python 3.12 升级到 Python 3.14，默认 CUDA 构建从 13.0 升至 13.2.1（FlashInfer 0.7.6.post1），ROCm 镜像与 wheel 升级到 ROCm 10.1。该版本同时包含破坏性变更：移除 Mamba1 模型与内核、lm-format-enforcer 结构化输出后端，以及 DBRX、TeleChat2/3、TeleFLM、OpenPangu-VL 和 JinaEmbeddingsV5Model 等模型。

github · khluu · 12月8日 11:07

**「背景」** vLLM 是开源的大模型推理与服务引擎，其版本迭代通常同时涉及新模型适配、GPU 后端优化和 API 前端变更。此次发布延续了该项目的常规节奏，但一次性引入 Python 3.14、CUDA 13.2 和 ROCm 10.1 三项运行时基线升级，并集中清理了多个旧模型与后端。

**「影响」** 依赖已移除组件的部署需要调整：使用 Mamba1 模型、lm-format-enforcer 结构化输出、DBRX、TeleChat2/3、TeleFLM、OpenPangu-VL 或 JinaEmbeddingsV5Model 的用户无法直接升级到 v0.35.0；embedding/lm\_head LoRA 改为需显式开启。旧版 grpc\_server、api\_server、run\_batch 和 TorchAO 量化后端已被标记为将在 v0.37.0 移除，相关用户应提前迁移。

**标签**: `#vllm`, `#llm-inference`, `#open-source`, `#model-support`, `#gpu`

---

<a id="item-tech-news-6"></a>
### [论限制 LLM 用于密码学研究有害](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

一篇题为《Un cri de Cœur chiffré》的文章主张，限制大语言模型用于密码学研究是有害的，并在 Hacker News 上引发讨论。文章的核心立场是：对 LLM 在密码学研究中的使用施加限制弊大于利，涉及 AI 治理、安全研究与开放模型等议题。该文属于观点性论述，而非新的技术突破或实测结果；讨论中关于限制是否可行、保密与安全如何权衡的争论，多为意见表达。

hackernews · tptacek · 12月8日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50813672)

**「背景」** 这篇随笔讨论的是对密码学研究使用大语言模型的限制，其核心争论可追溯到安全研究中“保密与安全”的长期讨论。Bruce Schneier 在 2004 年 10 月发表于《Communications of the ACM》的文章中指出，保密通常只会带来虚假的安全感，公开审视才是改进安全的可靠途径。评论者引用这一观点，用来质疑限制 LLM 用于密码学研究的思路。

**「影响与争议」** 评论者 drnick1 认为此类限制在实际中不可行，理由是任何人都能租用或购买 GPU，运行经过“abliterated”处理的模型来做密码学研究，而开放模型仅比最好的商业模型落后数月。fireflysentinel 则称自己测试了椭圆曲线秩、类群、同源图、费马数、单向函数等数论与复杂性主题，均未被 Opus 5.5 拦截。这些均为个人经验或判断，不构成对限制效果的独立验证。

**「社区讨论」** 讨论中有人引用 Bruce Schneier 2004 年发表于《Communications of the ACM》的《The Non-Security of Secrecy》，强调保密常只带来虚假的安全感；aktuel 主张，凡人类可合法从事之事，限制其使用 LLM 都是坏事。s\_u\_d\_o 猜测限制可能是暂时的，待机构采用更强的加密措施后便会放开，但这只是个人推测。int32\_64 则提到，连开放的中文模型也在削弱这类研究能力，并以 MiniMax-M4 为例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.schneier.com/essays/archives/2004/10/the_non-security_of.html">The Non-Security of Secrecy - Schneier on Security</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/1022594.1022629">The nonsecurity of secrecy | Communications of the ACM</a></li>
<li><a href="https://cacm.acm.org/opinion/the-nonsecurity-of-secrecy/">The Nonsecurity of Secrecy – Communications of the ACM</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#security research`, `#LLM governance`, `#open models`

---

<a id="item-tech-news-7"></a>
### [欧盟被指借程序推进聊天监控立法](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

一篇分析文章指出，欧盟正通过新的程序性路径重新推进“聊天监控”（Chat Control）立法，试图在成员国之间达成此前未获通过的扫描通信内容方案。文章发布时，Hacker News 的讨论援引欧洲议会与欧盟理事会第七次三方会谈的结果称，双方仍未达成一致，议会各党团均坚持原有红线。上述进展来自评论者转述的社交媒体消息，并非已生效的法律或已确认的最终文本。

hackernews · iamnothere · 12月8日 16:59 · [社区讨论](https://news.ycombinator.com/item?id=50810882)

**「背景」** “聊天控制”（Chat Control）是欧盟拟议中的儿童性虐待材料检测规则，其 2.0 版本至今尚未通过，争议核心在于是否强制扫描私人通信内容。据外部报道，第六次三方会谈未就私人内容检测授权达成一致，下一次政治性三方会谈预计在 12 月 8 日举行。

**「对开发者的影响」** 讨论中引用的分析称，2023 年欧盟理事会法律服务的结论认为，针对某项服务全部用户的检测令构成无差别监控；而欧洲议会当年授权的是在司法命令下针对特定对象的检测。若后续文本扩大检测范围，端到端加密通信服务及其开发者将直接面临内容扫描与合规压力，因此相关方需持续关注三方会谈的文本走向，而非仅依据阶段性表态判断。

**「社区讨论」** 有评论者认为，反复以不同机制推进同一议题说明反对行动正在起作用，并呼吁继续施压；也有人质疑这场拉锯究竟哪一方占上风。另有评论将此类立法进程形容为只能单向收紧的“棘轮”，并惊讶于相关提案能被一再重启。这些均为评论者观点，不构成对立法结果的确认。

<details><summary>参考链接</summary>
<ul>
<li>EU Chat Control 2026: What It Is &amp; Where It Stands Now</li>
<li>Council’s own note on the sixth Chat Control trilogue - Brussels Record</li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#EU policy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-8"></a>
### [OpenRouter 2026 报告：单周 250 万亿 token，智能体占 79%](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter 年度 AI 报告称，2026 年 11 月最后一个完整周平台处理了 250 万亿个 token，而 2025 年 12 月 1 日当周为 5.4 万亿个。报告将增长主要归因于智能体：11 月由智能体 API 密钥发送的 token 占比为 79%，2025 年 12 月为 19%；开放权重模型的 token 份额则从 2025 年 12 月 1 日当周的 31% 升至 11 月 23 日当周的 78%。这些数字来自 OpenRouter 自身平台数据，反映的是该平台上的使用结构，而非整个 AI 市场的规模。

hackernews · vinhnx · 12月8日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50810899)

**「背景」** OpenRouter 此前已发布过基于平台数据的实证研究：2026 年 1 月的一篇论文分析了约 100 万亿 token 的使用情况，观察到开放权重模型被大量采用，以及创意角色扮演类用途格外流行（tool-2-2）。本次年度报告把统计范围扩大到 3.13 万亿亿（3.13 quadrillion）token 和 2090 亿次请求，并给出开放权重模型平均可用供应商数量从 2025 年 12 月的 3.3 家增至 11 月的 4.4 家等对比数据（tool-2-1、tool-2-3）。

**「对使用者的含义」** 报告还称，57% 的企业在 11 月使用的 token 多于 6 月，但近三分之一的企业支出下降，说明 token 用量与花费并不总是同步变化。对依赖 OpenRouter 选型的开发者而言，模型切换速度加快意味着需要更频繁地重新评估默认模型和成本结构。

**「社区讨论」** 评论者 keeda 提醒，OpenRouter 只是整体 AI 市场的一个小窗口，其峰值约每周 250 万亿 token，而据 tokensperday.com 全球每天约 490 万亿 token，大部分流量仍经由 Anthropic 和 OpenAI，因此不宜据此外推全局。armcat 认为开放模型 token 占比高，部分原因是部分中国模型输出冗长、反复调用工具；ddxv 则表示用量上升而支出持平或略降的趋势在其他追踪闭源模型的来源中也能看到。

<details><summary>参考链接</summary>
<ul>
<li>State of AI 2026 | OpenRouter</li>
<li>[2601.10088] State of AI: An Empirical 100 Trillion Token Study with OpenRouter</li>
<li>OpenRouter&#x27;s State of AI 2026: token use grew 25x to 3.1 quadrillion | MLQ.ai</li>

</ul>
</details>

**标签**: `#ai-industry`, `#llm-usage`, `#model-economics`, `#open-models`, `#benchmarks-and-metrics`

---

<a id="item-tech-news-9"></a>
### [Niantic Spatial 发布城市级 3D 重建演示 Vega](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial 在其博客上展示了名为 Vega 的城市级 3D 重建演示，据社区评论描述，该演示将旧金山整座城市重建为一个无缝的 3D 场景。目前可获取的信息仅有标题和评论，没有公开的技术细节、性能基准或可用性说明，因此无法确认其精度、更新频率或客户端渲染能力。

hackernews · lnivlac · 12月8日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50813095)

**「背景」** Vega 是 Niantic Spatial 于 2026 年 12 月 8 日发布的空间重建基础模型，可将手机、360° 相机、无人机和海底相机拍摄的影像与传感器数据转化为公制尺度的逼真三维重建和视觉定位地图。据外部报道，公司称其一分钟视频可在一分钟内生成三维场景，平均比此前流程快 15 倍以上，城市尺度下快 500 倍以上，并能在夜间照片或历史照片中定位相机。这些速度与能力数据目前来自厂商说法，尚非独立验证结果。

**「对开发者的影响」** 根据 Niantic Spatial 官方博客，Vega 被定位为“真实世界基础模型”，可将客户的视觉与传感器数据转化为空间准确的 4D 表示，并定位其中的机器。这意味着其能力面向使用自有数据构建空间应用的客户，而非公开可用的通用地图产品；评论中关于实时更新、LoD 流式传输和机器人室内建图的期待，目前仍属于社区设想，尚无证据表明这些能力已交付或经过独立验证。

**「社区讨论」** 有评论者认为，若能把街景与俯视影像持续融合，并解决实时流式传输与细节层级（LoD）问题，Vega 有望成为可实际渲染的“增强版 Google Earth”；也有人关注室内场景和机器人训练用途，并追问空间随时间变化时重新建图的耗时以及机器人能否自行更新共享地图。另有评论者对页面在用户点击“拒绝”Cookie 横幅时仍触发音频播放表示不满，还有人担忧游戏玩家在不知情的情况下为可能用于军事目的的 AI 模型贡献了数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nianticspatial.com/en/vega">Vega, a multimodal, unified model for every kind of spatial ...</a></li>
<li><a href="https://www.unite.ai/niantic-spatial-introduces-vega-for-3d-reconstruction-and-localization/">Niantic Spatial Introduces Vega for 3D Reconstruction and ...</a></li>
<li><a href="https://www.youtube.com/watch?v=99plao5AzbE">Niantic Vega Turns Small Objects And Whole Cities Into 3D # ... Niantic Spatial unveils Vega 3D mapping model | TLDR Niantic Spatial Turns Years of 3D Mapping Into Vega, an AI ... Niantic Spatial unveils Vega, an AI model that maps the real ... Niantic Spatial, the creator of Pokémon Go, has built an AI ...</a></li>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial , Inc.</a></li>

</ul>
</details>

**标签**: `#3D reconstruction`, `#spatial computing`, `#robotics`, `#real-time mapping`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [Cloudflare 命令行工具 cf 1.0 正式发布](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare 发布了其命令行工具 cf 的 1.0 正式版（GA）。该工具此前处于测试或预览阶段，此次 1.0 版本标志着其进入稳定可用状态。不过，官方变更日志未提供具体的功能清单、API 覆盖范围或兼容性细节，因此目前无法从一手材料确认其能力边界。

hackernews · qainsights · 12月8日 20:39 · [社区讨论](https://news.ycombinator.com/item?id=50814250)

**「背景」** Cloudflare 此前已有用于管理其服务的命令行工具，但 1.0 版本被官方定位为所有新建和现有 Cloudflare 项目的推荐默认 CLI（tool-2-1）。这一版本号从早期工具演进到正式 GA，意味着它不再只是实验性或补充性入口，而是 Cloudflare 主推的命令行管理方式。

**「对开发者的影响」** 社区讨论指出，若 cf 能覆盖仪表盘的全部功能，开发者便可借助 Claude Code 等代理工具以编程方式配置 Cloudflare 服务，而无需登录网页控制台。但这一“仪表盘对等”的说法来自评论中引用的产品经理推文，并非已核实的官方文档，实际覆盖范围仍需以官方说明为准。

**「社区讨论」** 有评论者（luisrudge）认为 cf 适合代理进行调试，因为可以方便地创建只读令牌，但若需要基础设施即代码（IaC）能力则应使用 alchemy.run；另有评论者（blakeashleyjr）询问该工具是否仅封装公开 API，这一问题尚未得到明确答复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/">Cloudflare CLI ( cf ) 1 . 0 is now generally available · Changelog</a></li>

</ul>
</details>

**标签**: `#cloudflare`, `#cli`, `#developer-tools`, `#ai-agents`, `#infrastructure-as-code`

---

<a id="item-tech-news-11"></a>
### [Earshot：把语音转文字模型压缩到浏览器本地运行](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

开发者 Robert Wittams 将 Cohere 的转录模型移植到 ONNX 并做 4 位量化，把体积从约 933MB 压缩到约 290MB，使其能在浏览器中通过 WebAssembly 实时运行语音转文字。Simon Willison 称他在 iPhone 的 Mobile Safari 上打开 Hugging Face Spaces 上的 Earshot 演示，模型成功加载并完成了实时转录。该演示目前是公开可访问的在线示例，而非已打包发布的产品；来源未说明支持的浏览器范围、延迟或准确率数据。

rss · Simon Willison · 12月8日 22:38

**「背景」** Simon Willison 在前一天的博文中介绍了 Cohere Transcript 2 Nano，并让它在自己的 Mac 上实现了实时转写，但该模型体积仍有 933MB，他认为这太大，难以在浏览器的 WebAssembly 中舒适运行。Robert Wittams 借助 Opus 5.5 将这一模型移植到 ONNX 并量化为 4 位，体积降至约 290MB，从而让浏览器端实时转写成为可能。

**「实际影响」** 对希望避免把音频上传到服务器的开发者而言，这一结果说明约 290MB 的量化模型已可放进浏览器端运行，并覆盖移动 Safari 这类此前较难支持的环境。不过来源只验证了单个演示页面，实际部署仍需自行评估加载体积、内存占用和转录质量。

**标签**: `#speech-to-text`, `#onnx`, `#model-quantization`, `#webassembly`, `#on-device-ai`

---

<a id="item-tech-news-12"></a>
### [AllenAI 发布 SPECTER3 科学检索与专利检索嵌入模型](https://huggingface.co/blog/allenai/specter3) ⭐️ 7.0/10

AllenAI 在 HuggingFace 博客上宣布推出 SPECTER3，这是一款面向科学搜索和专利检索的嵌入模型。该消息目前仅以标题和来源元数据形式提供，博客正文未随条目给出，因此模型的具体版本、参数规模、训练数据、基准测试结果和可用性条件均无法核实。SPECTER3 是 SPECTER 系列的新一代产品，但此次公告属于发布声明，尚不能确认其已上线或经过独立评测。

rss · HuggingFace Blog · 12月8日 20:06

**「背景」** SPECTER 系列是 AllenAI 面向科学文献的嵌入模型，此前版本主要用于论文的语义检索与推荐。据工具结果，此次发布的 SPECTER3 扩展为覆盖论文与专利的开放权重嵌入模型家族，并同时推出 SPECTER-Bench 用于训练与评测，模型规模最高达 4B 参数。

<details><summary>参考链接</summary>
<ul>
<li>SPECTER3: Embeddings for scientific search and patent retrieval | Ai2</li>
<li>SPECTER3: Embeddings for scientific search and patent retrieval</li>
<li>Allen Institute for AI unveils SPECTER3 scientific and patent embeddings up to 4B | MLQ.ai</li>

</ul>
</details>

**标签**: `#embeddings`, `#information-retrieval`, `#scientific-search`, `#patent-retrieval`, `#nlp`

---

<a id="item-tech-news-13"></a>
### [微软呼吁美国明年上半年立法禁止发布危险 AI 能力](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

微软总裁布拉德·史密斯 12 月 8 日发文，呼吁美国在明年上半年通过两党立法，禁止企业发布危险的 AI 能力，他当天将与国会议员会面。微软提出的五点方案包括：禁止用于破解加密的 AI，禁止前沿模型在缺乏有效人类监督的情况下自主改进，并对最先进模型实施政府监管、要求核验用户身份。上述内容来自 CNN 的一篇简短报道，属于微软的政策主张，并非已经生效的法规或已实现的技术限制。

telegram · zaihuapd · 12月8日 14:50

**「背景」** 微软此次表态延续了其推动前沿模型发布前审查的立场：相关报道显示，史密斯提出的方案还包括在模型发布前由政府测试前沿模型，并要求云服务商掌握哪些客户在访问 AI 模型。这些主张目前仍是立法倡议，尚非已生效的规则。

**「影响」** 若该方案被采纳，前沿模型提供方在美国发布最先进模型时，可能需接受政府监管并核验用户身份，涉及破解加密或缺乏人类监督下自主改进的能力将被禁止发布。目前这只是微软的立法建议，具体适用范围和合规方式尚不明确。

<details><summary>参考链接</summary>
<ul>
<li>Microsoft asks Congress for power to halt dangerous AI model releases</li>
<li>Microsoft AI Safety Law: Halt Power, 5-Point Plan</li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#policy`, `#encryption`, `#frontier models`

---

<a id="item-tech-news-14"></a>
### [Perplexity 智能体落地英伟达本地设备，内部试点超 200 万次会话](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

英伟达 12 月 8 日表示，Perplexity 正将其智能体从云端扩展到本地设备，可在 DGX Spark、RTX Spark PC 和 RTX GPU 上运行，并由 Nemotron 开放模型负责多模型编排和端侧智能体。英伟达称，其内部试点已运行超过 200 万次会话，平均每次会话包含 15 个智能体操作；面向全球内部开放后的启动活动在 4 天内带来数千次注册。上述信息来自英伟达官方博客，属于厂商公告，尚未提供独立的技术细节或第三方验证。

telegram · zaihuapd · 12月9日 03:41

**「背景」** 英伟达此前已把 DGX Spark 定位为面向长时间运行自主智能体的常开设备，而非仅用于加载大模型的紧凑主机。据 Perplexity 产品页面，Portable Computer 的本地运行要求为 DGX Spark 或配备 24GB 及以上显存的受支持英伟达 RTX GPU 的 Linux PC，DGX Spark 上可用的本地模型包括 PPLX 27B 和 Qwen 3.8 27B。

**「影响」** 对使用 RTX GPU 或 DGX Spark、RTX Spark PC 的用户而言，这一方案意味着智能体推理可在本地硬件上完成，而不再完全依赖云端；但公告未说明具体的硬件配置要求、可用时间或性能数据，实际部署前仍需等待更详细的兼容性与资源需求信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.workabo.com/a-local-model-is-not-a-local-agent-perplexity-just-moved-the-whole-runtime-onto-dgx-spark/">A Local Model Is Not a Local Agent : Perplexity Just Moved the...</a></li>
<li><a href="https://www.perplexity.ai/hub/products/portable-computer">Portable Computer: Local -First AI</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#on-device AI`, `#NVIDIA`, `#Perplexity`, `#open models`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国劳工部为 401\(k\)投资加密货币扫清监管路径](https://www.theblock.co/news/regulation/2026-12-08-department-of-labor-clears-regulatory-path-for-crypto-in-401ks-despite-volatility-concerns-451607) ⭐️ 7.0/10

美国劳工部发布规则，说明 401\(k\)退休计划的管理者在考虑纳入加密货币等另类资产时应采取的评估步骤，但该规则并不要求雇主必须提供这类投资选项。

rss · The Block \(加密市场\) · 12月8日 19:38

**「背景」** 这是美国劳工部发布的一项最终规则，旨在降低雇主因在 401\(k\)退休计划中纳入私募信贷、加密货币、私募基础设施等另类资产而面临集体诉讼的风险（据 Bloomberg）。另类资产是私募股权、风险投资、加密货币和房地产等非公开交易投资的统称（据 CNBC）。

**「影响」** 该规则为计划管理人提供了评估加密货币等另类资产的程序框架，但并不要求雇主提供此类选项，因此退休储蓄者能否实际接触到加密资产，取决于各自雇主和计划管理人的决定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/us-eases-access-to-private-markets-in-401-k-retirement-plans">US Eases Path for Private Assets in 401 ( k ) Retirement... - Bloomberg</a></li>
<li><a href="https://www.cnbc.com/2026/12/08/401k-alts-rule-labor-department.html">401 ( k ) alternative asset rule issued by Labor Department</a></li>
<li><a href="https://www.nytimes.com/2026/12/08/business/401k-private-credit-crypto.html">Labor Department finalizes rule allowing riskier investments ...</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/08/u-s-finalizes-401-k-rule-allowing-crypto-in-retirement-plans-even-as-market-slides">U.S. finalizes 401(k) rule allowing crypto in retirement ...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#retirement policy`, `#Department of Labor`, `#401\(k\) plans`, `#alternative assets`

---

<a id="item-finance-news-2"></a>
### [SEC 提议将券商财务责任规则适用于加密资产](https://www.theblock.co/news/markets/2026-12-08-sec-proposes-broker-dealer-financial-responsibility-rules-crypto-assets-451551) ⭐️ 7.0/10

美国证券交易委员会（SEC）提议将券商的财务责任规则扩展至加密资产，其中对加密商品设定 20%的折价测试，对支付类稳定币设定 2%的折价测试。该规则目前仅为提案，尚未生效。

rss · The Block \(加密市场\) · 12月8日 16:18

**「背景」** 美国证券交易委员会（SEC）此次提案旨在修订现有规则并新增一项规则，为经纪交易商托管代币化证券和非证券类加密资产建立统一的财务责任框架，涵盖净资本、客户保护、账簿记录和报告等要求。SEC 委员 Atkins 表示，该提案为经纪交易商代客户托管非证券类加密资产提供了明确路径。

**「影响」** 若该提案最终生效，经纪交易商将可在同一套财务责任框架下同时托管客户的股票、代币化证券与加密资产，从而降低传统金融机构提供加密服务的合规门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets">SEC Proposes Amendments to Broker-Dealer Financial ... - SEC.gov</a></li>
<li><a href="https://www.sec.gov/newsroom/speeches-statements/atkins-120826-statement-proposed-amendments-broker-dealer-financial-responsibility-rules-applied-crypto-assets">SEC.gov | Statement on Proposed Amendments to Broker-Dealer ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/sec-opens-path-broker-dealers-164414651.html?fr=sycsrp_catchall">SEC Opens Path for Broker-Dealers to Custody Crypto With New ...</a></li>
<li><a href="https://www.investmentnews.com/alternatives/sec-plan-would-let-broker-dealers-custody-crypto-alongside-securities/269371">SEC plan would let broker-dealers custody crypto alongside ...</a></li>

</ul>
</details>

**标签**: `#SEC regulation`, `#crypto`, `#broker-dealers`, `#capital requirements`, `#stablecoins`

---

<a id="item-finance-news-3"></a>
### [欧盟拟在新一轮对俄制裁中禁止 KuCoin 交易](https://cointelegraph.com/news/eu-proposes-kucoin-transaction-ban-russia-sanctions-package?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

奥地利金融监管机构周一表示，已命令 KuCoin 的奥地利实体停止运营，以确保其遵守欧盟制裁；此前一天，欧盟委员会称 KuCoin“严重妨碍”制裁执行，并正在考虑在新一轮对俄制裁方案中禁止 KuCoin 交易。

rss · Cointelegraph \(加密市场\) · 12月8日 12:11

**「背景」** 欧盟委员会在针对俄罗斯的第 22 轮制裁方案中提议禁止与 KuCoin 进行交易，理由是该公司“严重妨碍”制裁执行；此前一天，奥地利金融监管机构已下令 KuCoin 的奥地利实体停止运营，以确保其遵守欧盟制裁。

**「影响」** 若欧盟最终通过交易禁令，KuCoin 的欧盟用户可能无法再通过该平台进行交易，依赖其服务的欧洲加密投资者和商户需另寻合规渠道。

<details><summary>参考链接</summary>
<ul>
<li>EU eyes ban on crypto exchange KuCoin in Russia sanctions package, document shows | Reuters</li>
<li>EU policy makers propose ban on crypto exchange KuCoin in latest Russia sanctions</li>
<li>EU Proposes Ban on KuCoin in New Russia Sanctions Package: Report - Decrypt</li>
<li><a href="https://cointelegraph.com/news/eu-proposes-kucoin-transaction-ban-russia-sanctions-package">EU Weighs KuCoin Transaction Ban in Russia Sanctions Package</a></li>

</ul>
</details>

**标签**: `#EU sanctions`, `#crypto regulation`, `#KuCoin`, `#Russia sanctions`, `#financial compliance`

---

<a id="item-finance-news-4"></a>
### [Ionic Digital 以 1.75 亿美元清仓比特币，转向数据中心](https://cointelegraph.com/news/ionic-digital-sells-bitcoin-data-center-push?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Ionic Digital 以平均每枚 58,446 美元的价格出售其剩余全部比特币，套现 1.75 亿美元，净收益将用于在 2027 年全年推进数据中心建设，向 AI 数据中心基础设施转型。

rss · Cointelegraph \(加密市场\) · 12月8日 07:43

**「背景」** Ionic Digital 由已破产的加密借贷平台 Celsius 的挖矿资产重组而来，此前持有比特币作为公司储备。此次出售所得将用于把其位于得克萨斯州米德兰的挖矿设施改造为 AI 数据中心，开发工作预计在 2027 年加速推进。

**「影响」** 这笔交易使 Ionic Digital 的资金从比特币持仓转向数据中心建设，其自身在 2027 年前的数据中心扩张将依赖这笔变现所得；同行业已有 Hyperscale Data 出售约 685 枚比特币（约 4300 万美元）投入密歇根 AI 数据中心项目，显示部分矿企正把加密资产换成算力基础设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cryptotimes.io/2026/12/08/ionic-digital-sells-all-2991-bitcoin-for-175m-plans-full-exit-from-mining-for-ai-data-centers/">Ionic Digital Sells All 2,991 Bitcoin for $175M, Plans Full ...</a></li>
<li><a href="https://startupfortune.com/ionic-digital-takes-celsius-networks-ruins-to-nasdaq-at-a-2-billion-valuation/">Ionic Digital takes Celsius Network&#x27;s ruins to Nasdaq at a $2 ...</a></li>
<li><a href="https://www.datacenterdynamics.com/en/news/crypto-firm-ionic-digital-looks-to-go-public/">Crypto firm Ionic Digital looks to go public - DCD</a></li>
<li><a href="https://bingx.com/en/flash-news/post/hyperscale-sells-btc-for-about-m-cuts-holdings-to-btc-to-fund-michigan-ai-data-center">Hyperscale Sells 685 BTC (~$43M) to Finance Michigan AI Data ...</a></li>
<li><a href="https://cointelegraph.com/news/ionic-digital-sells-bitcoin-data-center-push">Ionic Digital Sells All $175M Bitcoin for Data Center Push</a></li>

</ul>
</details>

**标签**: `#bitcoin mining`, `#corporate treasury`, `#data centers`, `#crypto markets`

---

<a id="item-finance-news-5"></a>
### [GameStop 清空比特币储备，以每枚 85,200 美元售出 3,858 枚 BTC](https://www.theblock.co/news/business/2026-12-08-gamestop-exits-bitcoin-treasury-452545) ⭐️ 6.0/10

电子游戏零售商 GameStop 在截至 10 月 31 日的季度内清空了全部比特币储备，售出约 3,858 枚 BTC，套现 3.287 亿美元，折合每枚约 85,200 美元。

rss · The Block \(加密市场\) · 12月9日 04:14

**「背景」** GameStop 于 2025 年 5 月首次买入 4,710 枚比特币，当时价值约 5 亿美元；据 The Block 报道，本次出售均价较首次买入价低近 20%。

**「影响」** 据 CoinDesk 和 Bitcoin Magazine 报道，GameStop 的出售价格较其买入成本低约 20%，意味着公司在这笔比特币投资上录得亏损；不过该亏损幅度来自外部报道，原始披露未提供买入成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/business/2026-12-08-gamestop-exits-bitcoin-treasury-452545">GameStop empties bitcoin treasury, selling 3,858 BTC at... | The Block</a></li>
<li><a href="https://ca.finance.yahoo.com/news/gamestop-stock-slides-10-as-company-announces-500-million-bitcoin-purchase-203238018.html">GameStop just became the latest public company to invest in bitcoin .</a></li>
<li><a href="https://bitcoinmagazine.com/news/gamestop-gme-sells-3858-bitcoin">GameStop Sells 3,858 Bitcoin, Exits Treasury Strategy</a></li>
<li><a href="https://www.coindesk.com/business/2026/12/08/gamestop-exits-all-of-its-bitcoin-position-at-nearly-20-below-purchase-price">GameStop dumps $329 million in bitcoin after buying at much ...</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#corporate treasury`, `#GameStop`, `#crypto markets`, `#company disclosure`

---

<a id="item-finance-news-6"></a>
### [CFTC 主席 Selig 称将推进加密规则并保护软件开发者](https://www.theblock.co/news/regulation/2026-12-08-cftc-selig-signals-more-crypto-regulation-452540) ⭐️ 6.0/10

美国商品期货交易委员会（CFTC）主席 Michael Selig 表示，该机构计划完成正在推进的加密相关规则，并建立一套保护软件开发者的框架。

rss · The Block \(加密市场\) · 12月9日 03:29

**「背景」** Selig 表示，该机构正在制定一项提案，使仅提供技术开发服务的区块链软件开发者无需注册为经纪商或其他受监管中介；他还希望明年最终敲定两项加密市场规则。此前，参议院未能推进更广泛的加密立法《Clarity Act》。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.binance.com/en/square/post/12-09-2026-cftc-chair-michael-selig-plans-regulatory-exemption-framework-for-blockchain-developers-396871752257634">CFTC Chair Michael Selig Plans Regulatory Exemption Framework ...</a></li>
<li><a href="https://www.techflowpost.com/en-US/newsletter/148994/cftc-chairman-proposes-crypto-software-developers-protection-framework">CFTC Chair: Plans to Establish Protective Framework for ...</a></li>
<li><a href="https://guavy.com/wire/crypto/cftc-chair-selig-outlines-further-crypto-regulations-and-developer-43kpswJwM96s81dBlkh3hj">CFTC Chair Selig outlines further crypto regulations and ...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#CFTC`, `#financial policy`, `#software developers`

---

<a id="item-finance-news-7"></a>
### [SEC 在特朗普就职数周后结束对 World Liberty Financial 的调查](https://www.theblock.co/news/regulation/2026-12-08-sec-closed-inquiry-into-trump-world-liberty-financial-weeks-after-inauguration-report-451566) ⭐️ 6.0/10

据 The Block 报道，美国证券交易委员会（SEC）在唐纳德·特朗普总统第二任期就职仅数周后，结束了对特朗普支持的加密货币公司 World Liberty Financial 的一项调查。报道未披露该调查的范围、结论或是否采取执法行动。

rss · The Block \(加密市场\) · 12月8日 17:21

**「背景」** 据 Gizmodo 和 The Verge 报道，特朗普家族于 2024 年 9 月、即总统选举前数月推出加密货币平台 World Liberty Financial；到 2025 年 2 月、特朗普第二任期开始约一个月时，SEC 关闭了这项此前不为人知的调查。

**「影响」** 据监督组织“政府监督项目”（POGO）公布的记录，该调查于 2025 年 2 月 18 日结束，距特朗普就职约一个月；这一时间点可能加剧外界对加密货币监管独立性的审视，并令持有或交易与特朗普家族相关加密资产的投资者的监管风险预期受到影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gizmodo.com/sec-closed-inquiry-into-trump-linked-crypto-firm-world-liberty-financial-shortly-after-inauguration-2000850473">SEC Closed Inquiry Into Trump-Linked Crypto Firm World ...</a></li>
<li><a href="https://www.theverge.com/policy/1051956/sec-world-liberty-financial-trump">The SEC shut down an inquiry into Trump’s crypto venture ...</a></li>
<li><a href="https://www.pogo.org/investigates/sec-shuttered-inquiry-of-trumps-world-liberty-financial">SEC Shuttered Inquiry of Trump’s World Liberty Financial</a></li>
<li><a href="https://finance.biggo.com/news/4bac745d-32f5-453a-9cd6-3f7a11b872cc">SEC Quietly Closed Probe of Trump Family Crypto Venture World ...</a></li>

</ul>
</details>

**标签**: `#SEC`, `#crypto regulation`, `#World Liberty Financial`, `#Trump`, `#conflict of interest`

---

<a id="item-finance-news-8"></a>
### [瑞银携手 Galaxy，助美国财富客户将加密资产转入现货 ETP](https://www.theblock.co/news/business/2026-12-08-ubs-taps-galaxy-to-help-us-wealth-clients-move-crypto-into-spot-etps-451266) ⭐️ 6.0/10

瑞银（UBS）与 Galaxy 达成合作，符合条件的美国财富管理客户可将加密资产借给 Galaxy 旗下关联机构，并以现货加密 ETP 份额的形式获得偿还。

rss · The Block \(加密市场\) · 12月8日 14:31

**「背景」** 瑞银（UBS）的美国财富管理客户可将比特币等加密货币借给 Galaxy 旗下子公司，换回以实物形式创设的现货加密 ETP 份额；Galaxy 未披露相关基金、费用和最低门槛。Galaxy 是一家总部位于纽约的数字资产金融服务与基础设施公司。

**「影响」** 符合条件的瑞银美国财富客户可将持有的加密货币借给 Galaxy 关联方，换取现货加密 ETP 份额，从而在传统券商账户和税务优惠账户中持有加密资产敞口。瑞银管理资产规模约 7.3 万亿美元（2026 年第三季度），但此次合作未披露参与规模或具体条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gendz.web.id/en/ubs-taps-galaxy-wealth-clients-swap-bitcoin-etp-shares/">UBS Taps Galaxy : Wealth Clients Can Swap Bitcoin for ETP Shares</a></li>
<li><a href="https://thecoinshark.com/de/fintech-news/ubs-galaxy-referral-moves-wealth-clients-crypto-into-spot-etps">UBS vermittelt Kunden an Galaxy für Krypto- ETP -Tausch</a></li>
<li><a href="https://en.wikipedia.org/wiki/Galaxy_Digital_%28company%29">Galaxy Digital (company) - Wikipedia</a></li>
<li><a href="https://www.fidelity.com/etfs/crypto-funds">Crypto Funds | Fidelity</a></li>
<li><a href="https://gendz.web.id/en/ubs-taps-galaxy-wealth-clients-swap-bitcoin-etp-shares/">UBS Taps Galaxy: Wealth Clients Can Swap Bitcoin for ETP Shares</a></li>

</ul>
</details>

**标签**: `#crypto`, `#wealth management`, `#institutional adoption`, `#ETPs`, `#banking`

---

<a id="item-finance-news-9"></a>
### [美联储明日利率决议前瞻](https://decrypt.co/384837/fed-decide-interest-rates-heres-what-expect) ⭐️ 6.0/10

据 Decrypt 报道，市场几乎确信美联储将在周三加息，尽管特朗普要求降息；报道未给出具体加息幅度或市场预期数据。

rss · Decrypt \(加密市场\) · 12月8日 19:16

**「背景」** 据 KPMG，市场预计美联储将在 12 月 8-9 日会议结束时把联邦基金利率目标区间上调 25 个基点至 4.00%–4.25%，这将是三次会议中的第二次加息，此前 9 月已升至 3.75%–4.00%。路透报道称，市场已完全计入到 2027 年中期累计三次 25 个基点的加息。

**「影响」** 若美联储如市场预期加息 25 个基点至 4.00%–4.25%，借贷成本上升将直接波及有浮动利率贷款的家庭和企业；据 MarketPulse，交易员已将注意力转向美联储 2027 年的紧缩路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kpmg.com/us/en/articles/2026/december-2026-fed-primer.html">Fed hikes, signals more to come - kpmg.com</a></li>
<li><a href="https://www.reuters.com/business/fed-raise-interest-rates-this-month-again-early-next-year-2026-12-02/">Fed to raise interest rates this month and again early next ...</a></li>
<li><a href="https://www.marketpulse.com/markets/fomc-december-2026-trading-playbook-fed-rate-hike-and-2027-dot-plot-in-focus/">FOMC December 2026 trading playbook: Fed rate hike and 2027 dot...</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#Bitcoin`, `#market expectations`

---

<a id="item-finance-news-10"></a>
### [微软呼吁政府对 AI 开发设法律限制](https://decrypt.co/384839/microsoft-wants-governments-legal-limits-ai-development) ⭐️ 6.0/10

据报道，微软正推动各国政府对最强大的 AI 模型实施强制性测试、限制危险能力，并要求云服务客户接受类似银行业的身份核查。这些属于政策提议，尚未成为已生效的法规。

rss · Decrypt \(加密市场\) · 12月8日 18:36

**「背景」** 微软在 12 月 8 日发布的一份 AI 安全白皮书中提出上述主张，内容包括对最先进模型在公开发布前进行强制性政府测试，以及对提供 AI 模型访问权限的云服务商实施客户身份核验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techrepublic.com/article/news-microsoft-ai-safety-government-testing/">Microsoft Wants Mandatory Safety Tests for Top AI Models</a></li>
<li><a href="https://i10x.ai/news/microsoft-ai-safety-white-paper-kyc-cloud-compute-model-testing">Microsoft AI Safety White Paper: KYC and Model Tests - i10X News</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#Microsoft`, `#tech policy`, `#cloud computing`, `#government oversight`

---

<a id="item-finance-news-11"></a>
### [Tether 拟入股 Ethena Labs，扩大 DeFi 布局](https://cointelegraph.com/news/tether-invest-ethena-labs-widen-defi-stablecoin?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Tether 计划入股 DeFi 协议 Ethena Labs；Ethena 将于 2027 年初推出面向机构借款方的 USDT 借贷业务，并扩大使用 Tether 的黄金背书代币来支持其 USDe 稳定币。报道未披露交易金额、估值或具体条款。

rss · Cointelegraph \(加密市场\) · 12月8日 19:36

**「背景」** Ethena 是一家发行与美元挂钩的合成稳定币 USDe 的 DeFi 协议，Tether 则是全球最大的稳定币发行商。Tether 于 2026 年 12 月 8 日宣布这项计划投资，但未披露交易金额、估值或具体条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tether.io/news/tether-announces-planned-strategic-investment-in-ethena-labs-to-expand-digital-asset-liquidity-across-decentralized-finance/">Tether Announces Planned Strategic Investment in Ethena Labs ...</a></li>
<li><a href="https://ethena.fi/">Ethena - Digital Dollars for the Internet Economy</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#DeFi`, `#crypto investment`, `#Tether`, `#Ethena Labs`

---