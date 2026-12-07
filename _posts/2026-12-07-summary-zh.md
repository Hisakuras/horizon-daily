---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 78 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [匿名 Lean 形式化声称解决奇点消解问题，尚未验证](#item-tech-news-1) ⭐️ 8.0/10
2. [腾讯开源 Hy4 模型与 HyProver 系统解出 140 道开放数学题中的 65 道](#item-tech-news-2) ⭐️ 8.0/10
3. [天问二号完成小行星 2016HO3 首次采样](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepMind 开源 Formal Papers：约 2.8 万篇论文的 Lean 4 形式化](#item-tech-news-4) ⭐️ 8.0/10
5. [NSA 拟限制 AI 密码学研究，三家前沿实验室暂停相关工作](#item-tech-news-5) ⭐️ 8.0/10
6. [llama.cpp b13030 为 Metal 后端加入原生 F8\_E4M3 支持](#item-tech-news-6) ⭐️ 7.0/10
7. [交互网站演示椭圆曲线离散对数破解难度](#item-tech-news-7) ⭐️ 7.0/10
8. [古尔曼称苹果内部讨论 AI 智能体应用商店](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [Payward 获 OCC 有条件批准设立美国国民信托银行](#item-finance-news-1) ⭐️ 6.0/10
2. [Meta 据报在澳大利亚社媒禁令下移除 150 万个青少年账户](#item-finance-news-2) ⭐️ 6.0/10
3. [NSA 考虑限制 AI 密码学研究，多家 AI 公司暂停相关工作](#item-finance-news-3) ⭐️ 6.0/10
4. [法国 DeFi 责任提案或令平台承担赔付责任](#item-finance-news-4) ⭐️ 5.0/10
5. [NSA 考虑限制 AI 驱动的密码学研究](#item-finance-news-5) ⭐️ 4.0/10
6. [以太坊基金会称 Tornado Cash 底层密码学“不再可信”](#item-finance-news-6) ⭐️ 4.0/10
7. [Vitalik Buterin 称以太坊验证者所用密码学“不再足够安全”](#item-finance-news-7) ⭐️ 4.0/10
8. [以太坊基金会警告常用加密技术存在弱点，建议 Tornado Cash 用户提取资金](#item-finance-news-8) ⭐️ 4.0/10
9. [OpenAI 与 Anthropic：密码学存在弱点，但暂无迫在眉睫的威胁](#item-finance-news-9) ⭐️ 3.0/10
10. [加密行业“生死之战”？AI 是否发现 NSA 已知攻击引猜测](#item-finance-news-10) ⭐️ 2.0/10
11. [塞勒称比特币可抵御量子威胁，并暗示 Strategy 将继续买入](#item-finance-news-11) ⭐️ 2.0/10
12. [加密货币每日综述：仅有预告，无实质内容](#item-finance-news-12) ⭐️ 1.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [匿名 Lean 形式化声称解决奇点消解问题，尚未验证](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

一份匿名发布的 Lean 形式化证明声称解决了长期悬而未决的奇点消解（resolution of singularities）问题，目前正在数学界流传。该材料托管在 IAS 相关网址上，但只是一个索引页面，没有附带可核验的完整说明，因此该声明仍属未经验证。社区讨论指出，Hironaka 曾因证明该问题的受限版本获得菲尔兹奖，而一般情形已开放约 60 年。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「背景」** 奇点消解是代数几何中的核心问题，旨在通过双有理变换消除代数簇的奇点。Heisuke Hironaka 曾因证明特征零域上该问题的限制版本而获得菲尔兹奖，但一般情形已悬置约六十年。Lean 是依赖类型理论的交互式定理证明器，其形式化验证需经内核检查，但当前流传的证明尚未经过独立验证。

**「社区讨论」** 有评论者强调，若该工作并非出自大型实验室，其意义可能比结果本身更值得关注，因为这类证明的推理成本可能高达数百万美元，匿名发布者的身份因此成谜。另有评论者给出 Lean Prover Zulip 上的相关讨论链接，也有人询问这一纯数学结果是否适用于广义相对论与量子力学方程合并时出现的奇点。

**标签**: `#formal-verification`, `#Lean`, `#mathematics`, `#AI-assisted-proofs`, `#algebraic-geometry`

---

<a id="item-tech-news-2"></a>
### [腾讯开源 Hy4 模型与 HyProver 系统解出 140 道开放数学题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯研究团队发布 HyMath 项目介绍，称其开源 Hy4 模型（总参数 800B、激活参数 50B）与多智能体定理证明系统 HyProver 在 140 道开放数学基准题中解出 65 道：其中 52 道由 Hy4 单独完成，另有 13 道在接入 HyProver 后完成。该结果来自腾讯自身的基准评测，尚无独立复现或验证。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景」** 腾讯此次评测的核心是 Hy4 模型（800B 总参数、50B 激活参数）与多智能体定理证明系统 HyProver 的组合。据社区引述的说明，140 道基准题中 65 道被解出，其中 52 道由 Hy4 单独完成，另有 13 道在接入 HyProver 后解出。这类工作通常借助 Lean 作为形式化验证与试错反馈的环节，因此模型能力与验证工具链需要分开看待。

**「影响与限制」** 对关注开源数学推理的研究者而言，这一结果提供了可参考的规模效率案例：Hy4 的激活参数仅 50B，却与参数量更大的对比模型同场比较。但 65 道题的结论依赖腾讯自建基准与 Lean 形式化验证流程，使用前应区分“模型直接求解”与“多智能体加 Lean 反馈循环求解”两种口径。

**「社区讨论」** 有评论者澄清 65 是解出的题目总数而非某道题的年份，并指出其中 52 道由 Hy4 独立完成、13 道需 HyProver 辅助。buildbot 报告在自建的 Lean 形式化基准 AutoFormBench 的 74 题子集上，Hy4-Flash 得分 32%，低于 Astra 6.2 的 74% 和 6.0 的 63%，但高于 GLM5.3 Flash 的 9.5%。coffinbirth 认为这类系统主要依靠 Lean 的试错反馈循环，成果更多取决于可投入的 token 与时间；另有评论者质疑开源模型的实际能力，建议先用更便宜的模型验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight models...</a></li>

</ul>
</details>

**标签**: `#open-source-models`, `#theorem-proving`, `#Lean`, `#AI-for-math`, `#benchmarks`

---

<a id="item-tech-news-3"></a>
### [天问二号完成小行星 2016HO3 首次采样](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

国家航天局确认，天问二号探测器于周六首次对小行星 2016HO3 完成采样并成功获取样本。探测器从距小行星表面 30 米处自主对准采样区，随后垂直下降，于 11 时 59 分触地，采样后顺利升空。2016HO3 是迄今最小的采样目标天体；自 2026 年 7 月 1 日交会以来，天问二号已获取高分辨率图像、光谱和热辐射数据。探测器计划在 2027 年 4 月启程返回地球前继续开展采样和科学探测。

telegram · zaihuapd · 12月6日 07:39

**「背景」** 天问二号是中国首次小行星探测任务，探测器由轨道器、返回舱以及可部署相机和远程相机组成，于 2025 年 5 月 28 日从西昌发射。该任务与天问一号火星任务属于同一系列，但目标不同：天问一号由轨道器和“祝融号”火星车组成，于 2021 年进入火星轨道并着陆。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Planetary_Exploration_of_China">Planetary Exploration of China - Wikipedia</a></li>
<li><a href="https://www.planetary.org/space-missions/tianwen-1">Tianwen -1 and Zhurong, China&#x27;s Mars orbiter and rover</a></li>

</ul>
</details>

**标签**: `#space technology`, `#autonomous navigation`, `#robotics`, `#asteroid sampling`, `#science news`

---

<a id="item-tech-news-4"></a>
### [DeepMind 开源 Formal Papers：约 2.8 万篇论文的 Lean 4 形式化](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 开源了 Formal Papers，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，分布在 43 个仓库中。初始版本覆盖近 2.8 万篇论文。其中 1,109 篇被标注为“关键结论被证伪”，DeepMind 预计这些标注中存在错误，定理表述可能偏离原论文。上述数字与标注均来自项目方说明，尚未经独立核实。

telegram · zaihuapd · 12月7日 00:19

**「背景」** Lean 4 是可用于机器检查数学证明的形式化语言，其内核会逐条验证证明步骤，因此形式化版本能否通过检查取决于代码本身而非人工审阅。DeepMind 此次发布的 Formal Papers 建立在共享库 PaperLib 之上，后者提供可复用的定义、结构和定理，供各论文的形式化代码引用。

**「影响」** 对使用该语料的研究者和开发者而言，1,109 条“关键结论被证伪”标注不能直接当作原论文有误的证据，因为 DeepMind 自己提示其中可能有误、定理表述可能偏离原文；在据此下结论前，应回到原论文核对形式化陈述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google- deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#open source`, `#DeepMind`

---

<a id="item-tech-news-5"></a>
### [NSA 拟限制 AI 密码学研究，三家前沿实验室暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士报道，美国国家安全局（NSA）正考虑限制 AI 公司的密码学研究，措施可能包括要求相关研究人员持有安全许可，并让 NSA 优先获知 AI 破解密码的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究。若安全许可要求落地，这将是 1990 年代以来美国最严格的密码技术限制；OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。上述内容来自匿名信源，尚属考虑中的方案，并非已生效的政策。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 据路透社报道，美国国家安全局（NSA）正考虑对 AI 公司的密码学研究施加限制，措施可能包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 破解密码的重大发现；谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停相关工作。若安全许可要求落地，这将是 1990 年代以来美国最严格的密码技术限制。

**「影响」** 若限制实施，在美国从事 AI 辅助密码分析的研究人员可能需先取得安全许可，相关发现也须优先向 NSA 披露，这会改变前沿实验室开展此类研究的前置条件。目前谷歌、OpenAI 和 Anthropic 已暂停相关工作，但报道未说明暂停范围与恢复条件。

**「社区讨论」** Hacker News 评论者将此与 1990 年代的加密出口管制相提并论，有人质疑 NSA 依据何种权限限制此类研究，也有人推测 NSA 可能已掌握流行密码方案中的重大弱点。另有评论担忧政府与前沿实验室的合作最终会导致权力集中、由少数人决定谁胜谁负；这些均为个人观点，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#AI research`, `#NSA`, `#industry news`

---

<a id="item-tech-news-6"></a>
### [llama.cpp b13030 为 Metal 后端加入原生 F8\_E4M3 支持](https://github.com/ggml-org/llama.cpp/releases/tag/b13030) ⭐️ 7.0/10

llama.cpp 构建 b13030 在 Metal 后端加入原生 F8\_E4M3（FP8）反量化与算子，覆盖 MUL\_MAT、MUL\_MAT\_ID、GET\_ROWS、CPY、ADD、SET\_ROWS 和 FLASH\_ATTN\_EXT。发布说明称，这使 Qwen3.8-27B-NVFP4 模型可完全在 Metal 上运行，图切分从 290 降到 2，提示处理从 4.5 t/s 提升到约 340 t/s，生成从约 3 t/s 提升到约 25 t/s。这些数字来自提交者的验证环境（Mac Studio、M5 Ultra、256GB），并非独立测量。限制方面，K 维度不是 32 的倍数时，F8 的 MUL\_MAT 与 MUL\_MAT\_ID 会被拒绝；FLASH\_ATTN\_EXT 仅覆盖 32 对齐 K/V 的 F16 FA 头尺寸列表。

github · github-actions\[bot\] · 12月6日 13:51

**「背景」** llama.cpp 的 Metal 后端此前缺少对 F8\_E4M3（FP8）张量的原生支持，遇到 NVFP4 等含 FP8 权重的模型时只能把计算图切分到其他后端执行，导致大量 graph splits 和极低的推理速度。本次 b13030 构建为 MUL\_MAT、MUL\_MAT\_ID、GET\_ROWS、CPY、ADD、FLASH\_ATTN\_EXT 等算子补齐了 F8\_E4M3 反量化与内核，使这类模型可以完整运行在 Apple GPU 上。

**「影响」** 使用 Apple GPU 运行 FP8/NVFP4 量化模型的用户此前会因 Metal 缺少 F8 算子而频繁回退到 CPU，导致图被大量切分；本次更新后这类模型可留在 GPU 上执行。若模型权重矩阵的 K 维度未按 32 对齐，相关矩阵乘仍会走回退路径，需注意量化格式与张量形状的兼容性。

**标签**: `#llama.cpp`, `#Metal`, `#FP8`, `#LLM inference`, `#quantization`

---

<a id="item-tech-news-7"></a>
### [交互网站演示椭圆曲线离散对数破解难度](https://ecdlp.live/) ⭐️ 7.0/10

Hacker News 上出现了一个名为 ecdlp.live 的交互式网站，用于展示破解椭圆曲线离散对数（ECDLP）所需的工作量，并配有排行榜。评论者 tptacek 指出，该站作者很可能是 Nick Sullivan，其意图是演示用 Python 代码配合新攻击方法破解玩具/模型曲线的过程，并展示一系列模型曲线的成本梯度；而对 P-256 这类约 80 位安全强度的曲线，即便借助 AI 辅助，实际演示攻击仍属七到八位数美元级别的投入。该站本身是演示与排行榜，并非研究突破，评论中的部分说法也属推测或未经核实。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**「背景」** 椭圆曲线离散对数问题（ECDLP）是椭圆曲线密码学的安全基础：给定曲线上的点 P 和 Q = kP，求出私钥 k 在计算上应当不可行，其难度随曲线参数和攻击算法的改进而变化。该讨论出现之际，以太坊基金会于 2026 年 12 月 6 日发布安全警告，称 BN254 曲线应被视为不安全，包括面对经典（非量子）攻击者，并敦促依赖它的 Tornado Cash 等 SNARK 系统用户提取资金；以太坊主网和普通钱包不受影响。

**「实际影响」** 对安全工程师而言，该站的价值在于用可视化方式呈现不同曲线的攻击成本梯度，帮助理解模型曲线与 P-256 等生产曲线之间的安全裕度差距，而非提供可直接用于真实曲线的破解手段。评论者 NelsonMinar 提到 BN254 在生产中以 2^100 工作因子使用，并引用以太坊基金会 2026 年 12 月 6 日的博客称其已不再安全，这提示使用该曲线的项目需关注其安全边际。

**「社区讨论」** tptacek 推测站点作者意在展示模型曲线上的攻击成本梯度，并估算对 P-256 的演示攻击成本高达七到八位数美元；NelsonMinar 则指出 BN254 的安全争议并引用以太坊基金会博客。另有评论者 cillian64 表示原以为可以手算完成，angry\_octet 批评 2^126 的排版易被误读为 2^1 26，int32\_64 则讨论了破解旧密钥并借期权获利的假设情景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/06/tornado-cash-at-risk-ethereum-foundation-calls-bn254-insecure-urges-user-withdrawals/">Tornado Cash at Risk: Ethereum Foundation Calls BN254 Insecure,...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#security`, `#discrete-log`, `#hacker-news`

---

<a id="item-tech-news-8"></a>
### [古尔曼称苹果内部讨论 AI 智能体应用商店](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

彭博社记者马克·古尔曼 12 月 6 日称，苹果内部讨论过为 AI 智能体打造 App Store，其中一种设想是用户下载 iPhone 应用时自动安装配套智能体，类似现有应用附带 iMessage 扩展的方式。他披露 iOS 27 已内置隐藏机制，可在安装应用时添加“Ask ChatGPT”等 Siri 扩展，苹果能通过配置更新远程封禁扩展，目前白名单中仅有 ChatGPT。古尔曼认为智能体与应用捆绑可让苹果保留现有 App Store 商业模式，并估计该业务年收入超过 200 亿美元。上述内容均为传闻性报道，尚无苹果官方确认或具体技术细节。

telegram · zaihuapd · 12月7日 02:01

**「背景」** 苹果现有的 App Store 以应用下载和订阅抽成为核心收入来源，而 Siri 扩展机制此前已允许应用向 Siri 提供功能入口。古尔曼此次披露的 iOS 27 隐藏机制显示，苹果已具备在安装应用时添加 Siri 扩展、并通过配置更新远程封禁扩展的能力，当前白名单仅含 ChatGPT。这为“应用捆绑智能体”的设想提供了技术基础，但相关讨论仍属内部传闻，苹果未作官方确认。

**「影响」** 若该设想落地，开发者可能需要为应用配套智能体并接受苹果的白名单与远程管控，第三方 AI 服务能否接入将取决于苹果的审核与配置策略；目前白名单仅含 ChatGPT，意味着其他智能体短期内难以进入该机制。

**标签**: `#AI 智能体`, `#Apple`, `#App Store`, `#Siri`, `#平台生态`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Payward 获 OCC 有条件批准设立美国国民信托银行](https://cointelegraph.com/news/payward-wins-conditional-occ-approval-for-us-national-trust-bank?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

Payward 获得美国货币监理署（OCC）的有条件批准，可设立受联邦监管的国民信托银行，用于开展加密资产托管业务。该批准是迈向在 OCC 监管下提供银行级托管服务的一步，但范围仅限于信托银行牌照。

rss · Cointelegraph \(加密市场\) · 12月6日 14:08

**「背景」** Payward 是加密货币交易所 Kraken 的母公司，于今年 5 月申请设立这家全国性信托银行，如今获得美国货币监理署（OCC，负责监管全国性银行的联邦机构）的有条件批准。

**「影响」** 若该信托银行牌照最终获批，Payward 将能在美国联邦监管下提供加密资产托管服务，与已获类似有限目的信托牌照的 Coinbase、Ripple 和 Paxos 处于同一监管框架内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/policy/2026/12/04/kraken-parent-payward-clears-key-hurdle-to-become-u-s-crypto-trust-bank">Kraken parent Payward wins conditional approval for U.S. national ...</a></li>
<li><a href="https://www.cryptobreaking.com/">Crypto Breaking News | Latest Crypto &amp; Bitcoin News</a></li>
<li><a href="https://www.techtimes.com/articles/326733/20260904/crypto-bank-openreserve-wins-full-occ-national-charter-targets-fedwire-dead-zone.htm">Crypto Bank OpenReserve Wins Full OCC National Charter , Targets...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#banking charter`, `#OCC`, `#custody`, `#fintech`

---

<a id="item-finance-news-2"></a>
### [Meta 据报在澳大利亚社媒禁令下移除 150 万个青少年账户](https://cointelegraph.com/news/meta-has-cut-15m-teen-accounts-following-australia-social-media-ban-reuters?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

据路透社报道，Meta 在澳大利亚针对 16 岁以下用户的社交媒体禁令生效后，已移除 150 万个青少年账户；该禁令于去年 12 月生效，目的是应对儿童健康方面的担忧。

rss · Cointelegraph \(加密市场\) · 12月6日 10:40

**「背景」** 澳大利亚于 2025 年 12 月成为全球首个禁止 16 岁以下人群使用社交媒体的国家，Meta 此次清理的约 153.6 万个 Facebook 和 Instagram 账户正是针对该禁令下的未成年用户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.straitstimes.com/asia/australianz/meta-says-australia-social-media-ban-hit-1-5-million-teen-accounts-in-first-year">Meta says Australia social media ban hit 1.5 million teens</a></li>
<li><a href="https://www.binance.com/en/square/post/395869253941367">Meta : Australia ’s Social Media Ban Affected More Than 1.5 Million...</a></li>
<li><a href="https://www.theguardian.com/australia-news/2025/dec/09/australia-under-16-social-media-ban-begins-apps-listed">Millions of children and teens lose access to accounts ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#social media regulation`, `#Australia`, `#Meta`, `#platform compliance`, `#youth online safety`

---

<a id="item-finance-news-3"></a>
### [NSA 考虑限制 AI 密码学研究，多家 AI 公司暂停相关工作](https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823) ⭐️ 6.0/10

据路透社报道，美国国家安全局（NSA）正考虑对 AI 驱动的密码学研究施加限制；此前谷歌、OpenAI 和 Anthropic 在披露其未发布模型发现部分互联网加密技术存在弱点后，暂停了相关工作。

rss · The Block \(加密市场\) · 12月6日 21:53

**「背景」** 美国国家安全局（NSA）是美国国防部下属的情报机构，负责信号情报收集与信息安全保护。据路透社报道，在 OpenAI 和 Anthropic 于周六披露其未发布模型发现部分互联网加密技术存在弱点后，NSA 正考虑对 AI 驱动的密码学研究施加限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/National_Security_Agency">National Security Agency - Wikipedia</a></li>
<li><a href="https://www.usa.gov/agencies/national-security-agency">National Security Agency ( NSA ) | USAGov</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#cryptography`, `#national security`, `#tech policy`, `#OpenAI`

---

<a id="item-finance-news-4"></a>
### [法国 DeFi 责任提案或令平台承担赔付责任](https://cointelegraph.com/opinion/frances-defi-liability-proposal-could-leave-platforms-paying?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

一篇观点文章指出，法国拟议的去中心化金融（DeFi）责任规则可能让持牌加密平台为协议故障承担责任，并可能促使欧洲用户转向监管更少的渠道。该提案的具体文本、适用范围和时间表尚未披露。

rss · Cointelegraph \(加密市场\) · 12月6日 14:00

**「背景」** 法国是欧盟成员国，其加密资产监管处于欧盟《加密资产市场法规》（MiCA）框架之下；该法规为欧盟统一的加密资产发行与服务规则。上述文章为观点评论，未提供该 DeFi 责任提案的具体条文、适用范围或时间表。

**「可能影响」** 若该提案最终落地，在法国持牌、为用户提供去中心化金融（DeFi）访问入口的加密平台可能需为所接入协议的故障承担责任，从而面临更高的合规与运营成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/france-proposes-defi-platform-liability-in-mica-response">France Proposes DeFi Platform Liability in MiCA Response | KuCoin</a></li>
<li><a href="https://www.cryptobreaking.com/">Crypto Breaking News | Latest Crypto &amp; Bitcoin News</a></li>

</ul>
</details>

**标签**: `#DeFi regulation`, `#France`, `#crypto policy`, `#MiCA`, `#platform liability`

---

<a id="item-finance-news-5"></a>
### [NSA 考虑限制 AI 驱动的密码学研究](https://cointelegraph.com/news/nsa-mulls-restrictions-on-ai-powered-cryptography-research-reuters?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据路透社报道，美国国家安全局（NSA）正在考虑对 AI 驱动的密码学研究施加限制，谷歌、OpenAI 和 Anthropic 据称已应其要求暂停了部分相关研究。报道未说明限制的具体范围、时间或实施方式。

rss · Cointelegraph \(加密市场\) · 12月7日 00:57

**「背景」** 据路透社报道，美国国家安全局（NSA）正在考虑对 AI 实验室的重大破译发现实施安全审查和“先看”机制，即要求相关成果先提交该机构过目；消息人士称，谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停部分 AI 密码学研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#national security`, `#technology regulation`, `#US government`

---

<a id="item-finance-news-6"></a>
### [以太坊基金会称 Tornado Cash 底层密码学“不再可信”](https://cointelegraph.com/news/cryptography-behind-tornado-cash-can-no-longer-be-trusted-ef-says?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

以太坊基金会（Ethereum Foundation）警告称，Tornado Cash 所依赖的密码学“不再可信”，但密码学家对该警告所依据的前提假设提出了质疑。

rss · Cointelegraph \(加密市场\) · 12月6日 23:49

**「背景」** 以太坊基金会于 2026 年 12 月 6 日发布安全警告，称 Tornado Cash 用于验证提款的 BN254 椭圆曲线可能被使用普通计算机的攻击者利用来伪造提款，并建议用户在未来几周内从容提取约 4.9 亿美元资金，同时强调以太坊主网及普通钱包中的 ETH 和代币不受影响。

**「影响范围」** 以太坊基金会建议 Tornado Cash 用户在未来数周内提取约 4.9 亿美元资金，因为其用于验证提款的 BN254 曲线可能被普通计算机攻击者利用来伪造提款。基金会同时表示，以太坊主网以及普通钱包中的 ETH 和代币不受影响，无需采取行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://decrypt.co/384656/tornado-cash-users-told-to-calmly-withdraw-as-ethereum-foundation-flags-bn254-flaw">Tornado Cash Users Told to &#x27;Calmly&#x27; Withdraw Funds as Ethereum ...</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation Blog</a></li>
<li><a href="https://www.gncrypto.news/news/ethereum-foundation-urges-tornado-cash-users-to-withdraw-490-million/">Ethereum Foundation Urges Tornado Cash Users to Withdraw $490M</a></li>
<li><a href="https://decrypt.co/384656/tornado-cash-users-told-to-calmly-withdraw-as-ethereum-foundation-flags-bn254-flaw">Tornado Cash Users Told to &#x27;Calmly&#x27; Withdraw Funds as Ethereum ...</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum Foundation Blog</a></li>
<li><a href="https://www.gncrypto.news/news/ethereum-foundation-urges-tornado-cash-users-to-withdraw-490-million/">Ethereum Foundation Urges Tornado Cash Users to Withdraw $490M</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#security`, `#Tornado Cash`, `#Ethereum Foundation`, `#crypto regulation`

---

<a id="item-finance-news-7"></a>
### [Vitalik Buterin 称以太坊验证者所用密码学“不再足够安全”](https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816) ⭐️ 4.0/10

以太坊联合创始人 Vitalik Buterin 表示，支撑以太坊验证者签名的椭圆曲线密码学“不再足够安全”，并称有“耳语网络”（非公开消息渠道）指向这类数学基础已被“显著削弱”，但他未提供具体证据或技术细节。

rss · The Block \(加密市场\) · 12月6日 20:13

**「背景」** 以太坊联合创始人维塔利克·布特林是以太坊的主要设计者之一，长期公开讨论该网络的技术路线。椭圆曲线密码学是多数加密货币数字签名所依赖的数学基础，以太坊验证者签署区块也依赖它；布特林此次称该基础可能已被“显著削弱”，但未给出已确认的破解证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E7%B6%AD%E5%A1%94%E5%88%A9%E5%85%8B%C2%B7%E5%B8%83%E7%89%B9%E6%9E%97">维塔利克·布特林 - 维基百科，自由的百科全书</a></li>
<li><a href="https://thedefiant.io/news/security/ethereum-foundation-puts-quantum-and-ai-defenses-first">Ethereum Foundation Puts Quantum and AI Defenses... | The Defiant</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#Ethereum`, `#cryptography`, `#security`, `#unverified claim`

---

<a id="item-finance-news-8"></a>
### [以太坊基金会警告常用加密技术存在弱点，建议 Tornado Cash 用户提取资金](https://www.theblock.co/news/ecosystems/2026-12-06-ethereum-foundation-says-widely-used-cryptography-is-weak-urges-tornado-cash-users-to-withdraw-funds-450811) ⭐️ 4.0/10

以太坊基金会警告称，一种被广泛使用的加密技术存在弱点，并建议 Tornado Cash 用户在未来几周内提取资金；基金会同时表示，普通 ETH 持有者无需采取任何行动。

rss · The Block \(加密市场\) · 12月6日 17:14

**「背景」** 以太坊基金会是支持以太坊区块链开发的主要非营利组织；Tornado Cash 是运行在该网络上的加密货币混币服务，用户通过它打乱交易记录以保护隐私。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethereum.org/">Ethereum - The complete guide from ethereum .org</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#ethereum`, `#security vulnerability`, `#Tornado Cash`, `#crypto regulation`

---

<a id="item-finance-news-9"></a>
### [OpenAI 与 Anthropic：密码学存在弱点，但暂无迫在眉睫的威胁](https://cointelegraph.com/news/openai-anthropic-say-cryptography-has-weaknesses-but-faces-no-immediate-threat?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

据 Cointelegraph 报道，OpenAI 与 Anthropic 表示，密码学在数学层面一直存在固有弱点，但目前没有迫在眉睫的威胁，同时支持加快向抗量子密码学过渡。

rss · Cointelegraph \(加密市场\) · 12月6日 07:40

**「背景」** 量子计算机被认为可能破解目前广泛使用的部分加密方法，因此“后量子加密”指改用能抵御量子计算攻击的新加密标准。两家公司此次的表态未给出具体时间表或政策行动。

**标签**: `#cryptography`, `#post-quantum`, `#AI companies`, `#technology policy`

---

<a id="item-finance-news-10"></a>
### [加密行业“生死之战”？AI 是否发现 NSA 已知攻击引猜测](https://cointelegraph.com/magazine/crypto-fights-back-did-ai-find-a-secret-nsa-backdoor-hodlers-digest?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 2.0/10

Cointelegraph《Hodler&\#x27;s Digest》栏目在一则预告中称，加密行业正“为生存而战”，并提到部分密码学家和政界人士认为，人工智能可能正在揭示美国国家安全局（NSA）已经知晓的攻击手段。该内容未给出具体事件、数据或可核实细节，相关说法属于未经证实的猜测。

rss · Cointelegraph \(加密市场\) · 12月6日 23:18

**「背景」** 该摘要指向的“后量子与后 AI”（PQAI）议题近期已有具体进展：据 Axios 报道，美国国家安全局（NSA）于 2026 年 12 月 2 日发布紧急警告，以 AI 当前已取得的发现为由，敦促加快加密系统迁移，八家科技巨头随后联合署名（tool-2-3）；以太坊研究团队 Ethlabs 则提出在 2027 年让以太坊具备抗量子与抗 AI 能力的目标（tool-1-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351">An Ethlabs view on post - quantum and post- AI timelines: pqai 27</a></li>
<li><a href="https://www.axios.com/2026/12/03/tech-giants-join-us-in-urgent-encryption-warning">Eight tech giants joined the NSA in urgent AI encryption warning</a></li>

</ul>
</details>

**标签**: `#crypto`, `#artificial intelligence`, `#national security`, `#speculation`, `#promotional teaser`

---

<a id="item-finance-news-11"></a>
### [塞勒称比特币可抵御量子威胁，并暗示 Strategy 将继续买入](https://www.theblock.co/news/business/2026-12-06-michael-saylor-strategy-bitcoin-purchase-quantum-transition-450824) ⭐️ 2.0/10

迈克尔·塞勒表示，比特币的加密技术仍能抵御量子计算威胁，并支持一项可选的“量子过渡”方案；他还暗示 Strategy 可能继续买入比特币，但未给出具体数字，也未确认任何交易。

rss · The Block \(加密市场\) · 12月6日 22:39

**「背景」** Strategy（原 MicroStrategy）以大量购入比特币作为公司资金策略，常通过出售股票筹资买入；据 AInvest 报道，该公司 2025 年末曾以 1.09 亿美元购入 1,229 枚比特币。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ainvest.com/news/strategic-microstrategy-bitcoin-proxy-volatile-market-2601/">The Strategic Value of MicroStrategy as a Bitcoin Proxy in a Volatile...</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#cryptocurrency`, `#quantum computing`, `#strategy`, `#market commentary`

---

<a id="item-finance-news-12"></a>
### [加密货币每日综述：仅有预告，无实质内容](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph 于 2026 年 12 月 6 日发布一篇加密货币每日综述，但正文仅为导语，说明将涵盖比特币价格、区块链、DeFi、Web3 和加密监管等话题，未提供任何具体事件、数据或政策变化。

rss · Cointelegraph \(加密市场\) · 12月6日 14:20

**「背景」** 此类每日综述通常汇总当天加密市场动态，但这篇内容只有预告性描述，读者无法从中获得可核实的事实或数字。

**标签**: `#crypto`, `#bitcoin`, `#daily roundup`, `#no substance`

---