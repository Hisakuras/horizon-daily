---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 115 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC 演讲演示终端模拟器指纹识别风险](#item-tech-news-3) ⭐️ 7.0/10
4. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-4) ⭐️ 7.0/10
5. [开源工具在 UEFI 阶段解锁 RTX 40 系显卡计算单元](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示多数官员预计进一步收紧政策](#item-finance-news-1) ⭐️ 7.0/10
2. [加密货币总市值较 2025 年峰值下跌 58%](#item-finance-news-2) ⭐️ 7.0/10
3. [美国法官冻结 Coinbase、Kalshi 等平台的股票永续合约批准](#item-finance-news-3) ⭐️ 6.0/10
4. [韩国公平交易委员会阻止 Naver Financial 收购 Upbit 运营商 Dunamu](#item-finance-news-4) ⭐️ 6.0/10
5. [特朗普签署《DEATH BETS Act》，禁止预测市场就战争与暗杀下注](#item-finance-news-5) ⭐️ 6.0/10
6. [纽约监管机构将稳定币规则与《GENIUS 法案》对齐，为 1 月实施做准备](#item-finance-news-6) ⭐️ 6.0/10
7. [2026 年加密黑客损失创纪录达 90 亿美元，超 2025 年三倍](#item-finance-news-7) ⭐️ 6.0/10
8. [Coinbase 确认圣诞节遭黑客攻击，损失 8750 万美元](#item-finance-news-8) ⭐️ 6.0/10
9. [欧盟加密平台须在周五前收集用户税务居住地信息](#item-finance-news-9) ⭐️ 5.0/10
10. [以太坊 Hegota 升级第二个测试网已上线](#item-finance-news-10) ⭐️ 5.0/10
11. [21Shares 将清算三只加密 ETF](#item-finance-news-11) ⭐️ 5.0/10
12. [2026 年加密 ETF 回顾：华尔街增设新基金，投资者却在撤出](#item-finance-news-12) ⭐️ 5.0/10
13. [Bittensor 联合创始人承诺赔偿用户，此前遭 3900 万美元黑客攻击](#item-finance-news-13) ⭐️ 4.0/10
14. [Zcash 代币年内涨超 80%，ETF 资金流入逾 2.6 亿美元](#item-finance-news-14) ⭐️ 3.0/10
15. [报道称 CME 法律挑战或迫使 Coinbase 更换比特币永续合约清算方](#item-finance-news-15) ⭐️ 3.0/10
16. [SpaceX 据报因工程师使用 Claude 训练 Grok 而切断访问权限](#item-finance-news-16) ⭐️ 3.0/10
17. [美食博主 Sarah Bond 称在谷歌 HCU 后网站流量较 2023 年增长 44%](#item-finance-news-17) ⭐️ 2.0/10

**科技博客**
1. [智能恒温器值不值得买：先看它是否真能改变温度](#item-tech-blog-1) ⭐️ 5.0/10
2. [冬季窗户保温：先找漏风点，再选密封方式](#item-tech-blog-2) ⭐️ 4.0/10
3. [在 iOS 27 上关闭 Apple Intelligence 的三种方法](#item-tech-blog-3) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立浏览器引擎 Ladybird 发布了 Windows Alpha 版，面向希望试用或嵌入该引擎的 Windows 用户与开发者。该版本仍处于 Alpha 阶段，来源未提供具体版本号、系统要求或功能清单，因此尚不能视为稳定或完整可用的浏览器发行版。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零构建的独立开源浏览器引擎，此前已提供 macOS 和 Linux 版本。此次 Windows alpha 使用与 macOS、Linux 相同的引擎，采用 Direct3D 渲染页面、GPU 解码视频，并在沙箱中运行网页内容，同时集成拼写检查、媒体控制等 Windows 服务并支持自动更新。

**「对嵌入场景的影响」** 对需要非 Chromium 渲染后端的开发者而言，Windows 支持扩大了 Ladybird 的可测试范围；但 Alpha 状态意味着兼容性和稳定性仍需实际验证，不宜直接用于生产环境。

**「社区反馈」** 有评论者认为 Ladybird 是少见的适合嵌入的非 Chromium 引擎，并提到其性能、运行时体积、API 和许可证；也有人报告在 macOS 上部分高强度 Canvas 和 WebAssembly 场景比 Chrome 略慢，同时确认已有 uBlock Origin 可用。另有用户实测首次启动约 112MB、打开 Google 约 204MB、播放 YouTube 视频约 570MB、打开五六个重站点约 1.5GB，关闭后内存可回落至约 180MB；这些均为个人体验，并非官方基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>

</ul>
</details>

**标签**: `#browser-engine`, `#ladybird`, `#open-source`, `#windows`, `#web-platform`

---

<a id="item-tech-news-2"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码。NIST 同日更新指南：小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法 2028 年底后弃用，2032 年底后拟全面禁用。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的三类，要求立即缓解，P-256、Ed25519 等椭圆曲线算法也在列。

telegram · zaihuapd · 12月31日 01:54

**「背景」** NIST 此前已通过 IR 8547 等过渡计划为 RSA 和椭圆曲线密码设定弃用与禁用时间表，外部报道将其概括为 2030 年后弃用、2035 年后禁用。此次五机构联合声明与 NIST 同日更新的指南把部分算法的期限提前，例如小于 384 位的椭圆曲线算法在 2027 年 12 月 31 日后禁用，RSA 则在 2028 年底后弃用、2032 年底后拟全面禁用。

**「对运维方的影响」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线的系统需在 2027 年 12 月 31 日前完成替换，RSA 相关部署则需按 2028 年底弃用、2032 年底拟全面禁用的时间表规划迁移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oneleet.com/blog/post-quantum-tls-ssh-nsa-advisory">NSA Post - Quantum Advisory: Are You Exposed? | Oneleet</a></li>
<li><a href="https://doubleoctopus.com/blog/general/post-quantum-identity-security/">Post - Quantum Identity Security : Beyond Stronger Encryption</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#security compliance`, `#elliptic curve cryptography`

---

<a id="item-tech-news-3"></a>
### [CCC 演讲演示终端模拟器指纹识别风险](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 大会上，一场演讲演示了终端模拟器在接收精心构造的转义序列时会泄露哪些识别信息，涉及 Unicode 宽度测量和响应延迟计时等技术。演讲者指出，即使终端不主动自报身份，也可通过其独特的 Unicode 宽度测量结果或光标位置报告（CPR）的自动响应延迟来识别终端软件。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过 TERM 等环境变量声明自身类型，但这类声明未必准确，也无法反映字体、Unicode 宽度测量或响应延迟等实现差异。社区讨论中提到的 ttyscan 正是利用设备属性查询和光标位置报告来识别终端，并在 DA1 响应不唯一时进一步比较复杂 Unicode 字符的宽度测量结果。

**「实际影响」** 该演示表明，终端模拟器在接收精心构造的转义序列时会泄露可识别信息，因此依赖终端自动探测能力的程序可能暴露用户环境细节。开发者若在 SSH 服务或聊天工具中启用此类指纹识别，应权衡其隐私代价，并考虑改为让用户显式选择输出格式。

**「社区讨论」** 有开发者表示自己已研究该问题多年，并提供了 ttyscan 和 blessed 的 CPR 延迟测量工具作为实例；也有人认为自动检测 256 色或 24 位 ANSI 转义序列并不可靠，且通过不可靠的启发式方法进行自动检测本身是一种隐私侵犯。另有评论提到，终端程序若能知道用户使用的字体，可让 ASCII 艺术编辑器更准确地导出 PNG 或 GIF，并询问指纹识别代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>
<li><a href="https://pypi.org/project/ttyscan/">ttyscan · PyPI</a></li>
<li><a href="https://github.com/jquast/ttyscan/blob/master/README.rst">ttyscan/README.rst at master · jquast/ttyscan · GitHub</a></li>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies | Tech Bytes</li>
<li>Terminal Emulators Leak Sensitive Metadata via Escape Sequences — TechNewsReel</li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#escape-sequences`, `#security`

---

<a id="item-tech-news-4"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型。小米表示，该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂拆料箱工位，它驱动两台机器人连续 20 小时自主作业，折叠 3,294 个料箱。小米还称，使用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。上述数据均为厂商自报，模型开源与 API 尚未落地。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 小米此前已公开 Xiaomi-Robotics-U0 与 U1 等机器人基础模型，其中 U0 为 34B 自回归模型，U1 则用于生成和编辑机器人多视角观测。此次发布的 Xiaomi-Robotics-2 将重点放在真实场景任务表现上，小米称其仅用上一代五分之一的微调数据即可达到上一代全量数据的效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/XiaomiRobotics/Xiaomi-Robotics-U0-4B">XiaomiRobotics/ Xiaomi - Robotics -U0-4B · Hugging Face</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/ Xiaomi - Robotics -U1: Controllable Multi-View...</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#foundation models`, `#open source`, `#Xiaomi`

---

<a id="item-tech-news-5"></a>
### [开源工具在 UEFI 阶段解锁 RTX 40 系显卡计算单元](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 声称可在 UEFI 阶段修改临时寄存器，唤醒多款 RTX 40 系显卡中被软屏蔽的计算单元，无需硬件改卡或刷写 VBIOS，断电后即恢复原厂状态。社区实测称，RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。该工具无法绕过物理熔断，显存规格不变，且需要调整安全启动设置，目前仅有社区报告，尚无独立验证。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 该工具在 NVIDIA 显卡驱动初始化之前、于 UEFI 阶段修改 GPU 行为，因此无需刷写 VBIOS 或改动硬件。项目 README 称其已在多数 RTX 20、30、40 系及 GTX 16 系显卡上验证，Pascal 架构不在解锁目标内。

**「使用限制」** 受影响用户若尝试该工具，需接受安全启动设置被调整，并注意解锁后的核心数提升不等于显存带宽或容量同步提升，实际性能收益会因型号和负载而异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://wccftech.com/new-nvidia-uefi-gpu-unlocker-brings-up-to-75-higher-ai-compute-performance-to-rtx-20-30-40-series-gpus-on-windows/">New NVIDIA UEFI GPU Unlocker Brings Up To 75% Higher AI...</a></li>

</ul>
</details>

**标签**: `#GPU`, `#hardware hacking`, `#open source`, `#NVIDIA`, `#UEFI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示多数官员预计进一步收紧政策](https://cointelegraph.com/news/fed-officials-float-larger-rate-hikes-asinflation-progress-stalls?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 7.0/10

据 Cointelegraph 报道，美联储 12 月会议纪要显示，几乎所有决策者都预计将进一步收紧货币政策，并在通胀进展停滞之际提出可能加大加息幅度；纪要发布后比特币维持在约 48,500 美元附近。

rss · Cointelegraph \(加密市场\) · 12月30日 21:46

**「背景」** 美联储于 12 月 30 日公布了 12 月 8 日至 9 日会议的纪要，其中显示几乎所有官员都认为 2027 年需要进一步加息，因为通胀仍处于高位（tool-1-1）；部分官员支持加息半个百分点，以帮助通胀更接近美联储 2%的目标（tool-1-2）。

**「影响」** 若美联储如会议纪要所示进一步收紧政策并加大加息幅度，借贷成本可能上升，进而影响房贷、企业融资等对利率敏感的支出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/fed-minutes-detail-debate-over-inflation-longer-term-economic-changes-2026-12-30/">Fed December meeting minutes show strong lean to more rate ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/30/business/economy/inflation-fed-rates.html">Fed Officials Said Progress on Taming Inflation Had ‘Stalled’</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#Bitcoin`

---

<a id="item-finance-news-2"></a>
### [加密货币总市值较 2025 年峰值下跌 58%](https://www.theblock.co/newsletters/data-and-insights/2026-12-30-the-trillion-dollar-haircut-etf-carnage-456572) ⭐️ 7.0/10

据 The Block 报道，加密货币总市值目前为 1.8 万亿美元，较 2025 年 4.3 万亿美元的峰值下跌 58%；比特币在 2026 年 12 月初跌破 4.1 万美元，为 2024 年 1 月以来最低，其市值一度跌破 1 万亿美元，同样为 2024 年以来首次。

rss · The Block \(加密市场\) · 12月30日 17:35

**「背景」** 报道还称，随着价格下跌，中心化交易所（CEX）的交易活动也出现下降。

**标签**: `#cryptocurrency`, `#bitcoin`, `#market selloff`, `#market capitalization`, `#crypto exchanges`

---

<a id="item-finance-news-3"></a>
### [美国法官冻结 Coinbase、Kalshi 等平台的股票永续合约批准](https://cointelegraph.com/news/us-judge-cftc-stock-perpetual-coinbase-bitnomial-kalshi?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

美国一名法官冻结了美国商品期货交易委员会（CFTC）对 Coinbase、Bitnomial 和 Kalshi 股票永续合约的批准，CFTC 主席 Michael Selig 表示该机构计划上诉。

rss · Cointelegraph \(加密市场\) · 12月30日 13:07

**「背景」** 据相关报道，美国地区法官洛娜·斯科菲尔德认为，美国商品期货交易委员会（CFTC）可能违法地将这些合约视为其有权批准的期货，而非其无权批准的股票类互换，因此叫停了相关批准。

**「影响」** 该裁定暂时阻止了 Coinbase、Bitnomial 和 Kalshi 推出单一股票永续合约，这三家平台的相关产品审批因此被搁置，直至法院或上诉程序作出进一步决定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coinmarketcap.com/academy/article/judge-pauses-stock-perpetuals-coinbase-kalshi-cftc">Judge Pauses Stock Perpetuals Approvals for Coinbase , Kalshi</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/article/judge-temporarily-halts-stock-perpetuals-finding-trumps-cftc-likely-overstepped-201301713.html">Judge temporarily halts stock perpetuals, finding Trump&#x27;s CFTC likely...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/article/judge-temporarily-halts-stock-perpetuals-finding-trumps-cftc-likely-overstepped-201301713.html">Judge temporarily halts stock perpetuals, finding Trump&#x27;s CFTC likely...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#CFTC`, `#crypto derivatives`, `#Coinbase`, `#Kalshi`

---

<a id="item-finance-news-4"></a>
### [韩国公平交易委员会阻止 Naver Financial 收购 Upbit 运营商 Dunamu](https://cointelegraph.com/news/south-koreas-ftc-blocks-naver-acquisition-upbit-dunamu?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

韩国公平交易委员会（FTC）阻止了 Naver Financial 收购加密货币交易所 Upbit 运营商 Dunamu 的交易，并警告该交易可能限制八个市场的竞争，包括加密货币交易、在线支付和韩元计价稳定币发行。

rss · Cointelegraph \(加密市场\) · 12月30日 07:44

**「背景」** 韩国公平交易委员会（FTC）此次否决的是 Naver Financial 拟以 15.1 万亿韩元（约 113 亿美元）收购 Dunamu 的交易，Dunamu 运营着韩国最大的加密货币交易所 Upbit。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/south-koreas-ftc-blocks-naver-acquisition-upbit-dunamu">South Korea Blocks Naver ’s Acquisition of Dunamu</a></li>

</ul>
</details>

**标签**: `#South Korea`, `#antitrust`, `#crypto exchanges`, `#M&amp;A`, `#stablecoins`

---

<a id="item-finance-news-5"></a>
### [特朗普签署《DEATH BETS Act》，禁止预测市场就战争与暗杀下注](https://www.theblock.co/news/regulation/2026-12-30-trump-signs-death-bets-act-banning-prediction-market-bets-on-war-and-assassination-458058) ⭐️ 6.0/10

特朗普签署了《DEATH BETS Act》，禁止预测市场就战争和暗杀事件接受下注；该法案发起人之一、加州民主党参议员亚当·希夫称，这是本届国会通过的首部预测市场监管法案。

rss · The Block \(加密市场\) · 12月30日 19:13

**「背景」** 该法案此前已获国会通过，适用于受美国商品期货交易委员会（CFTC）监管的预测市场平台，禁止就战争、恐怖主义、军事行动和死亡下注，但不涉及体育博彩市场（tool-1-1、tool-1-2、tool-1-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c6y88941pj2vo">US passes bill to ban prediction market bets on death and war</a></li>
<li><a href="https://www.unbiasedtimes.org/article/21044">Congress passes bill banning war betting : Trump to sign</a></li>
<li><a href="https://coincodex.com/article/97334/congress-passes-death-bets-act-limiting-prediction-markets/">Congress Passes Death Bets Act , Limiting Prediction Markets</a></li>

</ul>
</details>

**标签**: `#regulation`, `#prediction markets`, `#policy`, `#legislation`

---

<a id="item-finance-news-6"></a>
### [纽约监管机构将稳定币规则与《GENIUS 法案》对齐，为 1 月实施做准备](https://www.theblock.co/news/regulation/2026-12-30-new-york-regulator-aligns-stablecoin-rules-with-genius-act-ahead-of-january-rollout-458052) ⭐️ 6.0/10

纽约州最高金融监管机构正在将其稳定币监管规则与去年成为法律的联邦《GENIUS 法案》对齐，并计划于 1 月推出。该州更新了监管框架，以寻求联邦认证，从而继续监管稳定币发行方。

rss · The Block \(加密市场\) · 12月30日 17:22

**「背景」** 《GENIUS Act》是美国联邦法律，为稳定币建立监管框架，要求发行方以美元和短期美国国债等资产进行 100%储备支持。纽约州金融服务局此前已提出并采纳稳定币监管规则，此次调整旨在与联邦法律保持一致，以便申请联邦认证、继续监管稳定币发行方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GENIUS_Act">GENIUS Act - Wikipedia</a></li>
<li><a href="https://www.banking.senate.gov/newsroom/majority/fact-sheet-the-genius-act-protects-consumers/">FACT SHEET: The GENIUS Act Protects Consumers - United States ...</a></li>
<li>New York State Department of Financial Services Adopts Regulations Building on Nation-Leading Stablecoin Regulatory Framework | Department of Financial Services</li>

</ul>
</details>

**标签**: `#stablecoins`, `#regulation`, `#New York`, `#GENIUS Act`, `#digital assets`

---

<a id="item-finance-news-7"></a>
### [2026 年加密黑客损失创纪录达 90 亿美元，超 2025 年三倍](https://www.theblock.co/news/web3/2026-12-30-record-crypto-hack-in-2026-defillama-454701) ⭐️ 6.0/10

据 The Block 援引 DefiLlama 数据，2026 年加密黑客攻击造成的损失达到创纪录的 90 亿美元，是 2025 年水平的三倍多；损失主要源于密钥管理、基础设施和流程方面的失误，而非孤立的智能合约漏洞。

rss · The Block \(加密市场\) · 12月30日 09:01

**「背景」** DefiLlama 的年度统计显示，2026 年加密黑客损失超过 2025 年的三倍，并创下年度最高纪录；另一份 2025 年回顾统计将当年主要事件造成的损失合计约为 21 亿美元。

<details><summary>参考链接</summary>
<ul>
<li>Crypto hack losses hit a record $9 billion in 2026, more than tripling 2025 levels: DefiLlama | The Block</li>
<li>DeFi hacks 2025: year in review, $2.1B stolen | smartcontractaudit.com</li>

</ul>
</details>

**标签**: `#crypto hacks`, `#DeFi security`, `#cybercrime losses`, `#crypto markets`, `#DefiLlama data`

---

<a id="item-finance-news-8"></a>
### [Coinbase 确认圣诞节遭黑客攻击，损失 8750 万美元](https://decrypt.co/385809/coinbase-hack-cost-87-5-million-solana-bug) ⭐️ 6.0/10

Coinbase 确认，圣诞节当天一名攻击者利用其 Solana 存款软件中的漏洞提取资金，造成公司损失 8750 万美元。Coinbase 称在 8 分钟内发现了这些欺诈性存款，并已引入自动保护机制以暂停 Solana 处理。

rss · Decrypt \(加密市场\) · 12月30日 16:36

**「背景」** Coinbase 表示，此次损失来自公司自有资金，未影响客户资金，约占其截至 2026 年 9 月 30 日报告的 86 亿美元现金及现金等价物的 1%。

**「影响」** Coinbase 表示，这笔约 8750 万美元的损失由公司自有资金承担，客户资产未受影响，因此直接受影响的是公司资产负债表，而非用户账户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/">Coinbase says Christmas Day hack didn&#x27;t affect customer funds</a></li>
<li>Coinbase Reports $87.5 Million Loss From Solana Deposit Flaw - Latest cryptocurrency news</li>
<li>Coinbase (COIN) Puts Christmas Exploit Loss at $87.5 Million as Security Chief Says Customers Lost Nothing</li>

</ul>
</details>

**标签**: `#Coinbase`, `#cybersecurity`, `#cryptocurrency`, `#Solana`, `#company loss`

---

<a id="item-finance-news-9"></a>
### [欧盟加密平台须在周五前收集用户税务居住地信息](https://cointelegraph.com/news/eu-crypto-user-jan-1-dac8-tax-deadline?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

欧盟加密平台须在周五前向现有用户收集税务居住地信息；若用户未提供，平台可能阻止其提现。

rss · Cointelegraph \(加密市场\) · 12月30日 08:09

**「背景」** DAC 8 是欧盟将加密资产交易纳入税务信息自动交换的规则，首个覆盖年度为 2026 年，平台须在 2027 年上报该年度信息，各国税务机关之间的首次交换也定于 2027 年进行（tool-1-2）。平台自 2026 年 1 月 1 日起开始收集数据，且即使已完成身份验证，用户仍需提供税务居民身份和税号（tool-1-1、tool-1-3）。

**「影响」** 若用户未按要求提供税务居民身份信息，相关平台可能限制其交易或提现；据 CoinDesk 报道，Bitvavo、Bybit EU 和 Bitonic 等交易所已就此向用户发出警告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/eu-crypto-user-jan-1-dac8-tax-deadline">EU Crypto Tax Rules: What Users Need to Know About DAC 8</a></li>
<li><a href="https://support.ktx.com/hc/en-001/articles/5829001399838-What-Is-DAC8-EU-Crypto-Tax-Reporting-Rules-Platform-Obligations-and-the-2027-Timeline">What Is DAC 8 ? EU Crypto Tax Reporting Rules, Platform ...</a></li>
<li><a href="https://www.cointracker.com/blog/dac8-compliance">DAC 8 compliance guide for crypto exchanges | CoinTracker</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/30/crypto-exchanges-warn-european-users-of-trading-withdrawal-restrictions-as-tax-deadline-looms">Crypto exchanges warn European users of trading and withdrawal ...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#EU tax compliance`, `#crypto exchanges`, `#consumer impact`

---

<a id="item-finance-news-10"></a>
### [以太坊 Hegota 升级第二个测试网已上线](https://www.theblock.co/news/ecosystems/2026-12-30-all-done-behind-the-scenes-vitalik-buterin-details-ethereums-planned-switch-to-quantum-safe-wallets-458064) ⭐️ 5.0/10

据与 Vitalik Buterin 关于抗量子钱包言论相关的报道，以太坊开发者决定将即将到来的 Hegota 升级拆分为两部分，其中第二个测试网已于周二上午上线。

rss · The Block \(加密市场\) · 12月30日 22:00

**「背景」** 以太坊核心开发者此前已决定将 Hegota 升级拆分为两部分，并移除了原计划中的抗审查功能，以优先推进量子安全钱包签名等改动。

**「影响」** 若该升级按计划推进，以太坊钱包服务商和持有加密资产的用户将需要为支持抗量子账户做准备；但报道未给出时间表，且外部资料显示相关标准尚未最终确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tipranks.com/news/ethereum-developers-scrap-2027-anti-censorship-upgrade-to-rush-quantum-safe-signatures-as-eth-slides">Ethereum Developers Scrap 2027 Anti-Censorship Upgrade to Rush...</a></li>
<li><a href="https://thecrossover.io/p/ethereum-developers-cut-back-an-upgrade-to-speed-quantum-protection">Ethereum Hegotá upgrade trimmed for post- quantum security</a></li>
<li><a href="https://www.kucoin.com/blog/in-ethereum-dev-quantum-safe-wallet-migration-risk">Rushing to Quantum - Safe Wallets Isn’t Worth the Risk, Ethereum ...</a></li>
<li><a href="https://newisty.com/blog/ethereum-developers-back-quantum-resistant-wallet-upgrades-for-hegota">Ethereum developers back quantum -resistant wallet upgrades for...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#cryptocurrency`, `#blockchain upgrade`, `#quantum security`, `#testnet`

---

<a id="item-finance-news-11"></a>
### [21Shares 将清算三只加密 ETF](https://decrypt.co/385812/21shares-closing-dogecoin-ethereum-solana-etfs) ⭐️ 5.0/10

瑞士发行商 21Shares 表示，将在 2 月初前清算其狗狗币（TDOG）、以太坊质押（TETH）和 Solana 质押（TSOL）三只交易所交易基金，理由是需求低迷；这三只基金推出尚不足一年。

rss · Decrypt \(加密市场\) · 12月30日 17:01

**「背景」** 21Shares 于 12 月 29 日宣布关闭这三只在美国上市的基金，交易将于 1 月 28 日收盘后停止；据该发行方基金页面 12 月 24 日和 28 日的数据，三只基金合计持有约 1600 万美元资产。

**「影响」** 持有这三只基金的投资者需在 1 月 28 日交易结束前卖出，否则剩余份额将按净资产值赎回。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coinmarketcap.com/academy/article/21shares-closing-ethereum-solana-staking-dogecoin-etfs">21 shares To Close Ethereum , Solana Staking and Dogecoin ETFs</a></li>
<li><a href="https://forklog.com/en/21shares-to-close-ethereum-solana-and-dogecoin-etfs-in-the-us/">21 Shares to Close Ethereum , Solana , and Dogecoin ETFs ... | ForkLog</a></li>
<li><a href="https://www.kucoin.com/news/flash/21shares-closes-9-us-crypto-etfs-including-dogecoin-ethereum-and-solana">21 Shares Closes 9 US Crypto ETFs , Including Dogecoin , Ethereum ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/21shares-closing-ethereum-solana-staking-dogecoin-etfs">21 shares To Close Ethereum, Solana Staking and Dogecoin ETFs</a></li>
<li><a href="https://forklog.com/en/21shares-to-close-ethereum-solana-and-dogecoin-etfs-in-the-us/">21 Shares to Close Ethereum, Solana, and Dogecoin ETFs ... | ForkLog</a></li>

</ul>
</details>

**标签**: `#crypto ETFs`, `#fund liquidation`, `#21Shares`, `#digital assets`

---

<a id="item-finance-news-12"></a>
### [2026 年加密 ETF 回顾：华尔街增设新基金，投资者却在撤出](https://decrypt.co/385785/year-crypto-etfs-2026-wall-street-built-more-doors-investors-head-exits) ⭐️ 5.0/10

摩根士丹利、贝莱德和 Bitwise 在 2026 年都推出了新的加密基金，而现货比特币 ETF 几乎确定将录得首个净流出年份。

rss · Decrypt \(加密市场\) · 12月30日 11:01

**「背景」** 美国现货比特币 ETF 于 2024 年 1 月推出，2025 年全年净流入 213.5 亿美元，而据 Farside Investors 数据，2026 年截至 12 月 24 日净流出 74.5 亿美元，将迎来首个净流出年份。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptonews.com/news/us-spot-bitcoin-etfs-first-annual-net-outflow-2026/">US spot bitcoin ETFs head for first year of net outflows ...</a></li>
<li><a href="https://news.bitcoin.com/bitcoin-etf/bitcoin-etfs-2026-record-outflows-first-losing-year/">Bitcoin ETFs in 2026: Record Outflows and the First Losing Year</a></li>
<li><a href="https://cryptobriefing.com/spot-bitcoin-etfs-net-outflows-2026/">Spot Bitcoin ETFs log $7.55 billion in net outflows in 2026</a></li>

</ul>
</details>

**标签**: `#crypto ETFs`, `#Bitcoin`, `#fund flows`, `#asset management`, `#crypto markets`

---

<a id="item-finance-news-13"></a>
### [Bittensor 联合创始人承诺赔偿用户，此前遭 3900 万美元黑客攻击](https://cointelegraph.com/news/bittensor-co-founder-pledges-reimburse-users-following-39m-hack?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Bittensor 联合创始人承诺向用户赔偿，此前该去中心化人工智能网络遭黑客攻击，约 3900 万美元的 TAO 被盗，其中约 1400 万美元已被追回。

rss · Cointelegraph \(加密市场\) · 12月30日 18:25

**「背景」** 据此前报道，约 3900 万美元的 TAO 从五个 Bittensor 账户流出后，网络停止出块，Wrapped TAO 价格暴跌 77%；目前网络恢复运营的时间仍被推迟。

**标签**: `#crypto hack`, `#Bittensor`, `#TAO`, `#reimbursement`, `#decentralized AI`

---

<a id="item-finance-news-14"></a>
### [Zcash 代币年内涨超 80%，ETF 资金流入逾 2.6 亿美元](https://cointelegraph.com/news/zcash-nears-1k-back-to-back-annual-gains-despite-crypto-downturn?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

据 Cointelegraph 报道，Zcash 的原生代币 ZEC 今年以来上涨超过 80%，同期流入相关 ETF 的资金超过 2.6 亿美元，报道称开发者正致力于提升网络安全。

rss · Cointelegraph \(加密市场\) · 12月30日 20:04

**「背景」** Zcash 是一种注重隐私的加密货币，其代币 ZEC 在 2025 年曾上涨超过 1000%，当时 Grayscale 提交了现货 Zcash ETF 申请（tool-2-1）。2026 年 8 月，Grayscale 的 Zcash 信托转换为现货 ETF，在 NYSE Arca 以代码 ZCSH 开始交易，成为美国首只提供该币直接敞口的 ETF（tool-2-2、tool-2-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/learn/articles/privacy-coins-surge-again-zcash-soars-1000-as-grayscale-files-for-a-spot-zcash-zec-etf/14229">Zcash ( ZEC ) Surges 1000% in 2025 : Grayscale ETF ... | Gate Learn</a></li>
<li><a href="https://clapp.finance/blog/clapp-weekly-bitcoin-storms-past-80k-treasury-fueled-rally-zcash-etf-debut">Bitcoin storms past $80K, Treasury-fueled rally, Zcash ETF debut</a></li>
<li><a href="https://www.htx.com/news/zcash-fell-by-8-after-etf-launch-how-the-crypto-funds-debut-W4zjveae/">Zcash Fell by 8% After ETF Launch . How the Crypto... | HTX Insights</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#Zcash`, `#ETF flows`, `#market prices`

---

<a id="item-finance-news-15"></a>
### [报道称 CME 法律挑战或迫使 Coinbase 更换比特币永续合约清算方](https://cointelegraph.com/news/why-coinbase-may-need-new-clearinghouse-bitcoin-perpetuals?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Cointelegraph 一篇简短报道称，CME 的法律挑战可能迫使 Coinbase 为其在美国的杠杆比特币永续合约业务寻找新的清算合作伙伴；报道未提供当事方、诉讼细节、日期或金额，也未说明结果是否已确认。

rss · Cointelegraph \(加密市场\) · 12月30日 16:21

**「背景」** 据报道，芝商所（CME）已就比特币永续合约的监管分类起诉美国商品期货交易委员会（CFTC），争议焦点是这类产品应算作期货还是掉期；若 CME 胜诉，Coinbase 可能需为其在美国的杠杆比特币永续合约业务另找清算伙伴。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/cme-lawsuit-coinbase-bitcoin-perpetuals-clearinghouse/">CME lawsuit could force Coinbase to find a new clearinghouse ...</a></li>
<li><a href="https://cryptonews.net/news/legal/33967237/">CME lawsuit could force Coinbase to find a new clearinghouse ...</a></li>

</ul>
</details>

**标签**: `#Coinbase`, `#Bitcoin derivatives`, `#CME`, `#clearing`, `#crypto regulation`

---

<a id="item-finance-news-16"></a>
### [SpaceX 据报因工程师使用 Claude 训练 Grok 而切断访问权限](https://decrypt.co/385814/spacex-stock-sinks-musk-engineers-secretly-using-claude-train-grok) ⭐️ 3.0/10

据 Decrypt 报道，SpaceX 在 11 月切断了员工对 Anthropic 旗下 AI 工具 Claude 的访问权限，此前 Anthropic 就工程师使用该 AI 的方式提出投诉；特斯拉员工也短暂失去访问权限数日。报道未提供股价跌幅数据，也未说明该事件对公司的财务影响。

rss · Decrypt \(加密市场\) · 12月30日 17:46

**「背景」** 据《纽约时报》报道，Anthropic 上月因 SpaceX 和特斯拉员工被指秘密使用其 Claude 聊天机器人训练 Grok，切断了这两家马斯克旗下公司的 Claude 访问权限；马斯克随后称，他因“受污染数据”争议短暂切断了 SpaceX 和特斯拉对 Anthropic AI 模型的访问。

**「影响」** 据《纽约时报》报道，SpaceX 工程师曾秘密使用 Anthropic 的 Claude 模型来训练 Grok，Anthropic 发现后切断了访问权限。这一事件可能影响 SpaceX 与 Anthropic 之间的 AI 服务合作关系，并引发外界对相关企业 AI 使用合规性的关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">SpaceX Engineers Caught Secretly Training Grok On Anthropic’s ...</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/">Musk says he cut off Anthropic at SpaceX, Tesla over &#x27;tainted ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/spacex-reportedly-cut-off-anthropic-172042752.html?fr=sycsrp_catchall">SpaceX Reportedly Cut Off From Anthropic AI Models After ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic’s A.I. and Got Caught</a></li>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">SpaceX Engineers Caught Secretly Training Grok On Anthropic’s ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#SpaceX`, `#Anthropic`, `#Tesla`, `#corporate governance`

---

<a id="item-finance-news-17"></a>
### [美食博主 Sarah Bond 称在谷歌 HCU 后网站流量较 2023 年增长 44%](https://www.nichepursuits.com/sarah-bond/) ⭐️ 2.0/10

在 Niche Pursuits 播客中，美食博主 Sarah Bond 表示，尽管自然搜索流量大幅下滑，她的网站 Live Eat Learn 流量仍较 2023 年增长 44%；该数字由本人提供，未说明统计口径或验证方式。

rss · Niche Pursuits \(副业赚钱\) · 12月30日 15:34

**「背景」** 谷歌 2023 年 9 月的“有用内容更新”（HCU）调整了搜索排名，她的许多教程类文章流量明显下降，促使她转向按兴趣创作食谱并拓展 Instagram 和邮件渠道。

**标签**: `#content marketing`, `#search visibility`, `#social media growth`, `#podcast recap`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [智能恒温器值不值得买：先看它是否真能改变温度](https://lifehacker.com/home/is-smart-thermostat-worth-it?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月30日 19:30

**「背景」** 智能恒温器起价约 250 美元，理论上能通过日程和传感器自动调节供暖制冷、长期省下能源账单，但作者提醒，如果省钱是唯一动机，应先算清回本周期，而不是因为“智能”标签就升级。

**「方案」** 文章的核心判断来自两位从业者：智能恒温器只有在真正改变房屋处于较低温度的小时数时才值钱，应用本身并不省钱。Larson 认为，日程每天变化、常忘记出门调低暖气、经常旅行，或卧室偏冷而走廊恒温器已达标时，远程传感器才有实际作用；Tonks 则给出回本算例：250 美元购置安装、每年省 50 美元，需五年才回本，且前提是确实省下这 50 美元。反过来，若有人全天在家、温度稳定，或已在用可编程恒温器的日程，升级主要买的是便利；Larson 建议先给现有恒温器设好睡眠和离家时段、旅行时用假期保持，并检查恒温器是否被阳光直射、靠近送风口或处于气流中，再清洁滤网、打开送风口、封堵明显漏风、把吊扇调低并反转，若这些仍解决不了忘记调温或房间冷热不均，智能恒温器才有真正的工作。购买前应先查兼容性再看功能：许多型号需要 C 线供电，热泵带辅助加热、锅炉、毫伏系统、多级设备以及加湿器等配件都需对应型号，选错可能导致频繁启停、舒适度问题或最冷夜里报修；Larson 还提醒不要因为应用方便就设过深的回退温度，热泵可能启动昂贵的辅助加热，炉子恢复时间长，外墙管道在房屋长时间低温时余量更小，稳定使用适度回退通常优于偶尔大幅回退。

**「启示」** 智能恒温器的价值不在于“智能”本身，而在于它是否持续改变房屋处于低温状态的时间；先优化现有恒温器日程、位置和房屋密封，再按系统兼容性与回退策略决定是否升级，才是更稳妥的省钱路径。

**标签**: `#smart home`, `#HVAC`, `#energy efficiency`, `#consumer advice`, `#payback analysis`

---

<a id="item-tech-blog-2"></a>
### [冬季窗户保温：先找漏风点，再选密封方式](https://lifehacker.com/home/how-to-insulate-your-windows-for-winter-without-replacing-them?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · 12月30日 20:00

**「背景」** 冬季室内寒冷未必源于漏风的门或故障的恒温器；作者指出，在老旧住宅或公寓中，窗户往往才是主要热损失来源，而无需更换整窗也能改善。

**「方案」** 文章的核心是先定位漏风，再按窗型选择密封方式。两位承包商提醒，热量常从窗框与活动部件周围的缝隙进入，而非玻璃本身；明尼阿波利斯的一位承包商建议先锁好每扇窗，因为锁扣会把双悬窗上下两扇拉紧并压紧中梃处的密封。检测时可在有风天用香缓慢扫过窗框观察烟雾偏转，或把纸条夹在窗扇与窗框之间，若轻易抽出说明该处密封不足，也可尝试调整锁扣。密封材料需匹配窗型：老式双悬窗侧边可用 V 形乙烯基或弹簧青铜条，水平推拉窗可用带柔性塑料翼片的毛条，外开平开窗可用橡胶或硅胶球泡形密封条，更换时应带旧件比对尺寸，过厚反而妨碍关闭。窗框与墙体间的隐藏缝隙应使用门窗专用低膨胀泡沫，避免高膨胀泡沫挤压变形窗框；玻璃摸起来很冷时，可加装内层防风窗或带垫片的透明亚克力板，利用夹层空气减少热损失，但需定期检查两层之间是否结露。作者还强调两个禁忌：不要封堵排水孔，也不要让可能用作紧急出口的窗户变得难以打开。

**「启示」** 作者认为，冬季窗户保温的关键不是盲目加厚密封，而是先区分玻璃、活动窗扇和窗框墙缝三类漏风路径，再对症处理，同时保留排水与逃生功能。

**标签**: `#home-maintenance`, `#weatherstripping`, `#air-leak-diagnosis`, `#energy-efficiency`, `#consumer-guide`

---

<a id="item-tech-blog-3"></a>
### [在 iOS 27 上关闭 Apple Intelligence 的三种方法](https://lifehacker.com/tech/how-to-turn-off-apple-intelligence-on-your-iphone?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · 12月30日 14:30

**「背景」** Apple Intelligence 的许多功能在本地运行，会占用可观的存储空间，对基础款 iPhone 尤其吃紧；同时也有用户单纯不想使用这些 AI 功能。但自 iOS 27 起，Apple 移除了关闭 Apple Intelligence 的总开关，作者因此整理了三种替代做法。

**「方案」** 最接近总开关的是语言错配：Apple Intelligence 要求 iPhone 与 Siri 使用同一语言，哪怕只是 English \(UK\) 与 English \(India\) 这样的细微差异也足以让 AI 功能失效。作者实测将 iPhone 语言设为 English \(UK\)、Siri 语言设为 English \(India\) 后，Siri 应用无法新建对话并提示“Siri AI isn&\#x27;t available in your language”；重启后，iOS 存储中 Apple Intelligence 的占用从超过 12GB 降到 57.3MB。不过释放空间并非即时生效，作者在三台设备上测得需要 30 分钟到两小时。第二种方式借助 Screen Time：在“设置 &gt; Screen Time”中开启 Content &amp; Privacy Restrictions，进入 Siri 列表，可整体屏蔽 Siri、切换到不含 Apple Intelligence 的 Siri Classic，或单独屏蔽生成图像、写作工具等功能。第三种是逐项手动关闭，最繁琐但适合只想关掉一两个功能的人，例如作者不喜欢通知摘要经常改变原意，iOS 27 允许只对 Messages 或 Mail 关闭摘要；文中还列出了关闭 Mail 摘要与个性化智能回复、Messages 摘要、优先通知、Journal 写作提示、Siri AI、语音信箱建议、Siri AI 应用数据访问及 Siri 建议的具体路径。

**「启示」** 作者认为，语言错配是 iOS 27 上最有效的一键式替代方案，既能关闭 Apple Intelligence 又能回收其占用的存储空间；而 Screen Time 限制与逐项开关则分别适合需要整体管控或只想关闭个别功能的用户。

**标签**: `#apple-intelligence`, `#ios`, `#privacy-settings`, `#how-to`, `#storage-management`

---