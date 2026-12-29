---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 115 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库遭重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量安全修复并回应经典密码学不确定性](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [CCC 演讲记录 Starlink 终端安全研究：SpaceX 当日修补并加固协议栈](#item-tech-news-5) ⭐️ 7.0/10
6. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [中国发布 81 条人工智能法案草案，迈出全面立法第一步](#item-finance-news-1) ⭐️ 7.0/10
2. [越南向 SCEX 颁发首张加密货币交易所牌照](#item-finance-news-2) ⭐️ 6.0/10
3. [Mt. Gox 关联钱包转出约 34,358 枚比特币](#item-finance-news-3) ⭐️ 6.0/10
4. [Aave 批准最高 6300 万美元用于结清 Kelp 漏洞相关债务](#item-finance-news-4) ⭐️ 5.0/10
5. [Strategy 暂停买入比特币，斥资 2.43 亿美元回购 STRC 优先股](#item-finance-news-5) ⭐️ 5.0/10
6. [英国明确代币化基金 0.5%转让税适用条件](#item-finance-news-6) ⭐️ 5.0/10
7. [韩国金融监管机构拟 2027 年启动后量子密码公私协商机制](#item-finance-news-7) ⭐️ 5.0/10
8. [野村据报因盈利能力低出售加密子公司 Laser Digital](#item-finance-news-8) ⭐️ 5.0/10
9. [谷歌限制 Gemini 协助破解加密](#item-finance-news-9) ⭐️ 5.0/10
10. [2026 年稳定币回顾：华尔街入场，供应量却下降](#item-finance-news-10) ⭐️ 5.0/10
11. [Aave 提案拟加速清算 4.77 亿美元杠杆 ETH 贷款](#item-finance-news-11) ⭐️ 4.0/10
12. [eCash 警告 Cashtab 钱包漏洞或已泄露用户助记词](#item-finance-news-12) ⭐️ 4.0/10
13. [GOPAX 在暂停 52 天后部分恢复加密货币充提](#item-finance-news-13) ⭐️ 4.0/10
14. [比特币跌破 48,000 美元，报道称受古巴空袭与对华芯片出口限制影响](#item-finance-news-14) ⭐️ 4.0/10
15. [Bitget Wallet 否认遭入侵，此前发现仿冒 AI 代理工具](#item-finance-news-15) ⭐️ 3.0/10

**科技博客**
1. [vLLM-Omni 首日支持 MAGI-2：MoE 扩散模型推理优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10
3. [用一张 Google Sheets 追踪新年目标](#item-tech-blog-3) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据 Lava Security 博客报道，Ansible 官方 Galaxy 仓库发生重大入侵，攻击发生于 12 月 7 日。报道建议自 12 月 7 日起从 Galaxy 下载过 collection 的组织——无论直接下载还是经由镜像或缓存——都应校验这些 collection 的完整性。所提供材料未包含攻击的完整技术细节，因此入侵的具体手法与受影响范围尚不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「事件背景」** Ansible Galaxy 是 Ansible 官方用于分发 collection 和 role 的注册表，组织通常直接或经由镜像、缓存从中获取依赖。Lava 的披露称，攻击者利用零日漏洞入侵了 Galaxy 的生产基础设施，入侵时间可追溯至 12 月 7 日，因此在该时间点之后下载的 collection 需要核验完整性。

**「影响与应对」** 使用 Ansible Galaxy 的组织需要核查自 12 月 7 日以来安装的 collection 及其版本、来源和路径，并对经镜像或缓存获取的内容做完整性校验。有评论者指出，原先用于列出已安装 collection 与 role 及其来源的说明已失效，相关内容已转贴到 Ansible 论坛。

**「社区讨论」** 有评论者认为，生成式 AI 可能让攻击者绕过既有防护，并预计类似事件会增多；另一位评论者表示，受此事件影响，计划在新年假期把对外暴露的自托管服务收敛到 VPN 之后。也有评论者认为包管理器仓库目前风险最高，并提到 Paperspace 平台已持续宕机近一周。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量安全修复并回应经典密码学不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，发布说明称该版本包含“前所未有数量”的缺陷修复，其中部分具有安全影响；在 10.6 到 10.7 之间的 2.5 个月里，提交的变更数量超过了整个 2025 年。该版本同时是 OpenSSH 项目对经典密码学日益增长的不确定性（尤其是有限域密码学和 256 位素数域上的椭圆曲线密码学）的初步回应。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 的发布说明称，这是项目对经典密码学不确定性（尤其是有限域密码学和 256 位素数域椭圆曲线密码学）的初步回应。据发布说明，客户端中的有限域 Diffie-Hellman 已在 sshd 中默认禁用，服务器端则默认禁用 384 位以下素数域的椭圆曲线 Diffie-Hellman；项目还计划逐步移除压缩支持并淘汰 scp -R 选项。

**「影响」** 由于 OpenSSH 被广泛部署在安全关键的基础设施中，且此次修复中包含安全相关缺陷，运维方应优先评估升级到 10.7；同时，项目对经典密码学的初步调整意味着依赖现有密钥交换与认证算法的部署需要关注后续兼容性变化。

**「社区讨论」** 有评论者认为，在这一层移除压缩是值得欢迎的，因为压缩长期被视为违反关注点分离，后来还被发现带有严重的密码学影响。另有讨论关注迁移到 ECDSA 后是否需要重新担心 nonce 重用，以及是否存在诸如确保虚拟机使用 virtio-rng 之类的运维指引；还有人询问是否有维护良好、仅保留现代密码学与认证协议的精简 OpenSSH 方案，以尽量减少攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">www.openssh.org</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#open source`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 据新华社报道，该草案被定位为中国人工智能领域的基础性、综合性立法，立足人工智能发展形势、国内治理需求和全球治理能力建设，提出自主创新、应用牵引、生态协同、开放共赢等原则。此次是草案首次提请全国人大常委会会议审议，后续仍需经过审议程序。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="http://www3.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#risk management`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金而不再维护。该项目长期提供 Linux 系统调用、库函数和配置文件的手册页，是开发者查阅接口行为的重要参考。此次变化意味着这些文档将失去持续更新，读者需要留意其内容可能滞后于内核和工具链的变化。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目长期由 Michael Kerrisk 维护，社区评论称其维护期为 2004 年至 2021 年，此后项目先后交由继任者接手。此次停止维护意味着这一基础文档资源将不再有持续的维护者。

**「影响」** 依赖 man-pages 查阅系统调用和库函数行为的开发者与发行版维护者，今后可能需要自行核对上游源码、内核文档或其他来源，以确认文档是否仍与当前实现一致。

**「社区讨论」** 有评论者认为，技术写作岗位受 AI 冲击最严重，许多文档工程师已被裁员；也有人指出，用 LLM 生成文档仍需要大量人工指导，容易出现组织混乱、过度解释甚至把缺陷写成功能的问题。另有评论回顾了 Michael Kerrisk 在 2004 至 2021 年间维护该项目的工作，并对项目交接后最终停止维护表示惋惜。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [CCC 演讲记录 Starlink 终端安全研究：SpaceX 当日修补并加固协议栈](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 大会的一场演讲记录了针对 Starlink 用户终端的安全研究，并称 SpaceX 在收到报告当天就修补了相关漏洞，随后对协议栈进行了后续加固。据社区评论转述，加固措施包括 PAC、MDWE 和 seccomp，SpaceX 还支付了 10 万美元赏金并邀请两名学生前往雷德蒙德协助加固。所给材料主要是活动元数据和评论，演讲本身的技术细节尚未在来源中展开。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 该研究针对 Starlink 用户终端（“Dishy”）的本地网络攻击面：与以往需要侵入式物理接触的攻击不同，这条利用链只需接入终端的本地网络（以太网或处于旁路模式的 Starlink 路由器）即可完成全链利用。CCC 演讲页面称，研究者展示了 SpaceX 已部署的防护措施以及他们如何绕过这些措施；据社区评论，报告提交当天 SpaceX 就修复了相关 TFTP 守护进程。

**「影响」** 对嵌入式与 IoT 安全从业者而言，这一案例提供了厂商快速响应漏洞披露并采用 PAC、MDWE、seccomp 等机制加固终端协议栈的具体参照；但相关细节目前来自演讲与社区转述，尚需以演讲录像核实。

**「社区讨论」** 有评论者称赞 SpaceX 当日修补、支付 10 万美元赏金并派学生协助加固的做法，认为多数 IoT 和路由器厂商响应远慢于此；另有评论指出视频约 34:30 处提到 TFTP 守护进程在报告当天即被修复。也有评论者质疑为何向 SpaceX 而非乌克兰方面披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://pwn.watch/i/starlink-dishy-sxtftpd-remote-takeover-dec-2026">Starlink &#x27;Dishy&#x27; user terminal remote full-chain · pwn.watch</a></li>

</ul>
</details>

**标签**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#IoT`

---

<a id="item-tech-news-6"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被曝存在严重漏洞：在 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 的配置下，攻击者无需登录即可创建永久管理员账户。公告列出 1.2.0 至 1.2.31 受影响，CVSS 评分 9.8，目前尚无修复版本，概念验证代码已公开。该漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号，也未有确认的攻击事件。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的触发条件与 nginx 将请求转交 PHP-FPM 时未先检查目标文件是否存在有关，因此并非所有 Cacti 部署都会受影响。公告以 GHSA-qpc4-4j9q-wc9g 跟踪，目前尚无 CVE 编号和修复版本；研究人员在实验室复现了攻击，并列出三种可阻止攻击的配置。

**「影响与缓解」** 受影响部署应限制访问，为 PHP 位置添加文件存在检查，或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。研究人员在实验室复现了该漏洞，并指出三种配置可阻止攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

<a id="item-tech-news-7"></a>
### [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日表示，用户现在可以在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用，无需配置 Xcode。用户可在桌面端或移动端描述想做的 iOS 应用，并在对话旁看到实时预览、随时迭代。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增 Flip 按钮，可在半空中点按。该消息来自一条社交媒体转述，未提供独立验证、性能数据或具体可用范围。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统 iOS 开发通常需要 Mac 和 Xcode 来构建、运行和预览应用，因此 iPhone 本身难以承担完整的开发与调试流程。此次 Codex Cloud 将构建和预览放到云端，使开发者可在 iPhone 上直接迭代应用；不过外部报道指出，部分场景仍可能需要 Mac。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://www.digitaltrends.com/computing/openai-codex-build-iphone-apps-on-iphone/">ChatGPT now lets you build iPhone apps right on your trusty ...</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#iOS development`, `#OpenAI Codex`, `#developer tooling`, `#mobile development`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国发布 81 条人工智能法案草案，迈出全面立法第一步](https://decrypt.co/385708/china-ai-law-safety-liability-rules) ⭐️ 7.0/10

中国发布了一份共 81 条的人工智能法案草案，拟对人工智能从开发到部署的全过程设定安全与责任规则；草案尚未成为法律，其中开发者对海外用户下载并修改模型（如 DeepSeek 的 V4 Pro）后应承担多大责任，仍属未决问题。

rss · Decrypt \(加密市场\) · 12月28日 20:29

**「背景」** 中国此前已针对拟人化人工智能服务等特定领域出台专门规则，例如网信办于 2026 年 4 月 10 日发布、2026 年 7 月 15 日生效的《拟人化人工智能服务暂行办法》（tool-1-3）；此次 81 条草案则试图把安全与责任要求扩展到人工智能从开发到部署的整个生命周期。

**「潜在影响」** 若该草案最终成为法律，在中国开发或部署人工智能模型的企业可能需承担更明确的安全与责任义务，而模型被海外用户下载并修改后开发者的责任边界仍待厘清。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aigovernance.com/news/chinas-anthropomorphic-ai-rules-take-effect-july-2026-setting-new-bar-for-companion-and-interaction-services">China &#x27;s Anthropomorphic AI Rules Take Effect July 2026</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#liability`, `#technology policy`, `#draft legislation`

---

<a id="item-finance-news-2"></a>
### [越南向 SCEX 颁发首张加密货币交易所牌照](https://cointelegraph.com/news/vietnam-first-crypto-exchange-license-scex?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

越南已批准 Sacom Crypto Asset Exchange（SCEX）成为该国首家持牌加密货币交易所，SCEX 于周一宣布了这一消息。报道称，在牌照颁发六个月后，通过未持牌平台交易的国内投资者可能面临处罚。

rss · Cointelegraph \(加密市场\) · 12月28日 13:48

**「背景」** 越南财政部依据 2025 年第 05 号政府决议（Resolution 05/2025/NQ-CP）向 Sacom Crypto Asset Exchange（SCEX）颁发首张加密货币交易所牌照，允许其运营加密资产交易市场，注册资本为 10 万亿越南盾（约 3.85 亿美元）。该决议设定了试点框架，规定首张牌照颁发六个月后，越南用户通过未持牌平台进行的交易将被视为非法，但政府尚未公布具体处罚措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/vietnam-issues-first-crypto-exchange-license-to-scex-with-385m-capital">Vietnam Issues First Crypto Exchange License to SCEX with ...</a></li>
<li><a href="https://cryptorank.io/news/feed/082e9-crypto-trading-gets-official-nod-in-vietnam">Vietnam sets $379M capital rule for new crypto exchanges under pilot</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#Vietnam`, `#exchange licensing`, `#digital assets`

---

<a id="item-finance-news-3"></a>
### [Mt. Gox 关联钱包转出约 34,358 枚比特币](https://decrypt.co/385679/mt-gox-wallets-move-billion-bitcoin-nearly-emptying-stash) ⭐️ 6.0/10

据 Arkham 数据，Mt. Gox 关联钱包于周日深夜向新的未标注地址转出约 34,358 枚比特币（约 16.6 亿美元）；若这些币已脱离破产财产控制，该遗产将仅剩 28.8 枚比特币。

rss · Decrypt \(加密市场\) · 12月28日 16:58

**「背景」** Mt. Gox 是已倒闭的比特币交易所，其破产财产长期用于向债权人偿还资产；接收钱包随后又将比特币转往没有交易记录的新地址，目前尚不清楚这些币是否已离开遗产控制或已分配给债权人。

**标签**: `#Bitcoin`, `#Mt. Gox`, `#crypto wallets`, `#bankruptcy estate`, `#on-chain data`

---

<a id="item-finance-news-4"></a>
### [Aave 批准最高 6300 万美元用于结清 Kelp 漏洞相关债务](https://cointelegraph.com/news/aave-approves-up-to-63m-settle-kelp-exploit-debt-ethereum?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Aave 已批准出资最高 6300 万美元，用于结清以太坊上与 Kelp 漏洞相关的债务。报道称，这笔出资可能减少 Aave 在自身代币以外的国库资产，并引发对其未来增长和代币回购资金来源的疑问。

rss · Cointelegraph \(加密市场\) · 12月28日 20:56

**「背景」** Aave 的去中心化自治组织（DAO）于周六投票通过，以 99.18% 的赞成票授权动用国库资金，最高出资 39,639 枚以太币，用于清理今年 4 月 Kelp DAO 漏洞在其以太坊借贷市场留下的坏账。

**「影响」** 这笔最高 6300 万美元的出资可能减少 Aave 金库中非原生代币的资产，从而影响其未来增长和代币回购的资金来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:d4db1516c094b:0-aave-approves-up-to-63m-to-settle-kelp-exploit-debt-on-ethereum/">Aave approves up to $ 63 M to settle Kelp exploit debt on Ethereum</a></li>

</ul>
</details>

**标签**: `#DeFi`, `#Aave`, `#governance`, `#treasury`, `#exploit`

---

<a id="item-finance-news-5"></a>
### [Strategy 暂停买入比特币，斥资 2.43 亿美元回购 STRC 优先股](https://cointelegraph.com/news/strategy-skips-bitcoin-buy-243m-strc-repurchase?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Strategy 上周通过出售普通股筹集 3 亿美元，其中 2.43 亿美元用于回购 STRC 优先股，其余 5740 万美元计入现金储备，同时暂停了比特币购买。

rss · Cointelegraph \(加密市场\) · 12月28日 14:17

**「背景」** 据 Briefduck 报道，Strategy 此前已连续七周买入比特币，此次暂停购买并转向回购优先股。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://briefduck.com/en/news/114078/strategy-pauses-bitcoin-purchases-after-seven-week-buying-run">Strategy Pauses Bitcoin Purchases After Seven-Week Buying Run</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#corporate financing`, `#share repurchase`, `#equity offering`, `#Strategy`

---

<a id="item-finance-news-6"></a>
### [英国明确代币化基金 0.5%转让税适用条件](https://cointelegraph.com/news/uk-tokenized-fund-tax-rules-05-transfer-tax?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

英国税务海关总署（HMRC）表示，只要所有权变更记录在官方登记册中，常规的代币化基金转让预计可适用现有税收减免，从而明确 0.5%的印花税储备税（stamp duty reserve tax）何时适用。

rss · Cointelegraph \(加密市场\) · 12月28日 11:56

**「背景」** 英国对股票等证券的转让通常征收 0.5%的印花税储备税（Stamp Duty Reserve Tax），而 HMRC 此次说明，代币化基金转让在基金经理获知且官方所有权登记册更新后，可适用现有减免。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:a975bd46e094b:0-uk-clarifies-when-0-5-transfer-tax-applies-to-tokenized-funds/">UK clarifies when 0 . 5 % transfer tax applies to tokenized funds</a></li>

</ul>
</details>

**标签**: `#UK tax policy`, `#tokenized funds`, `#HMRC`, `#stamp duty`, `#digital assets regulation`

---

<a id="item-finance-news-7"></a>
### [韩国金融监管机构拟 2027 年启动后量子密码公私协商机制](https://www.theblock.co/news/regulation/2026-12-28-south-korea-post-quantum-cryptography-plans-457910) ⭐️ 5.0/10

韩国金融服务委员会（FSC）计划于 2027 年 1 月成立公私协商机构，着手制定面向金融和加密行业的后量子密码路线图与指引。

rss · The Block \(加密市场\) · 12月28日 09:51

**「背景」** 后量子密码指用于抵御未来量子计算机破解现有加密算法的技术；该计划目前只是路线图与指引的制定安排，尚未公布具有约束力的规则或具体时间表。

**标签**: `#regulation`, `#cryptocurrency`, `#cybersecurity`, `#South Korea`, `#financial policy`

---

<a id="item-finance-news-8"></a>
### [野村据报因盈利能力低出售加密子公司 Laser Digital](https://www.theblock.co/news/business/2026-12-28-nomura-to-sell-crypto-subsidiary-laser-digital-457905) ⭐️ 5.0/10

据 The Block 报道，野村计划将加密子公司 Laser Digital 出售给英国公司 Marex，原因是该业务盈利能力低；报道称 Laser Digital 在 2025 年末出现交易亏损，野村表示出售后仍将通过与该英国公司的合作继续开展加密业务。

rss · The Block \(加密市场\) · 12月28日 09:45

**「背景」** 野村于 2022 年设立 Laser Digital，作为面向机构投资者的数字资产子公司；据彭博报道，该子公司 2025 年末的交易亏损曾令野村欧洲业务陷入亏损，此次出售正是在此之后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:61266e91c094b:0-nomura-agrees-to-sell-crypto-subsidiary-laser-digital-to-marex/">Nomura agrees to sell crypto subsidiary Laser Digital to Marex</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-28/nomura-agrees-to-sell-crypto-unit-laser-digital-after-losses-marex-group">Nomura Agrees to Sell Crypto Unit Laser Digital After... - Bloomberg</a></li>

</ul>
</details>

**标签**: `#crypto`, `#divestiture`, `#Nomura`, `#financial institutions`, `#M&amp;A`

---

<a id="item-finance-news-9"></a>
### [谷歌限制 Gemini 协助破解加密](https://decrypt.co/385712/google-stop-gemini-helping-users-break-encryption) ⭐️ 5.0/10

谷歌表示，将限制 Gemini 协助用户破解加密，同时称该模型仍会帮助开发者保护软件安全、供学生研究密码学；但谷歌未提供测试结果，说明新模型区分这两类请求的效果如何。

rss · Decrypt \(加密市场\) · 12月28日 22:12

**「背景」** 这是谷歌对 Gemini 使用范围的一项政策调整，涉及人工智能助手在加密破解与合法安全研究之间的边界。

**标签**: `#AI policy`, `#encryption`, `#Google`, `#Gemini`, `#cybersecurity`

---

<a id="item-finance-news-10"></a>
### [2026 年稳定币回顾：华尔街入场，供应量却下降](https://decrypt.co/385639/the-year-in-stablecoins-2026-wall-street-moves-in-as-supply-shrinks) ⭐️ 5.0/10

据 Decrypt 的年度回顾，监管机构在 2026 年基本完成了《GENIUS 法案》的规则制定，大型银行也准备发行稳定币，但稳定币供应量在这一年出现下降。

rss · Decrypt \(加密市场\) · 12月28日 12:01

**「背景」** 美国《GENIUS 法案》为支付型稳定币发行设立联邦规则，货币监理署（OCC）于 2026 年 10 月发布最终规则，联邦存款保险公司（FDIC）董事会于 12 月 10 日批准其实施规则。此前，包括花旗、高盛、美国银行和瑞银在内的 21 家全球金融机构已组成联盟，计划发行美元计价的稳定币。

**「影响」** 若大型银行按计划发行稳定币，其客户和支付业务可能获得新的结算渠道；但报道未说明具体机构、时间表或规模，因此实际影响尚无法评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html">GENIUS Act Regulations: Final Rule | OCC</a></li>
<li><a href="https://www.fdic.gov/news/financial-institution-letters/2026/final-rulemaking-establish-genius-act-requirements-and">Final Rulemaking to Establish GENIUS Act Requirements and ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/21-major-banks-building-stablecoin-162754667.html?fr=sycsrp_catchall">21 Major Banks Are Building a Stablecoin. The GENIUS Act Is Why.</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#crypto regulation`, `#GENIUS Act`, `#banking`, `#digital assets`

---

<a id="item-finance-news-11"></a>
### [Aave 提案拟加速清算 4.77 亿美元杠杆 ETH 贷款](https://cointelegraph.com/news/aave-proposal-seeks-to-accelerate-477m-leveraged-eth-unwind?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，Aave 一项治理提案拟加快清算 4.77 亿美元的杠杆 ETH 贷款，其中近三分之二由 Kelp DAO 的 rsETH 代币作为抵押，该代币与 4 月一起 2.92 亿美元漏洞事件相关。

rss · Cointelegraph \(加密市场\) · 12月29日 00:20

**「背景」** 据 Cointelegraph 报道，Aave 风险顾问 LlamaRisk 提出治理提案，拟加快清算 Aave V3 上 4.77 亿美元的杠杆 ETH 贷款，其中约 3.14 亿美元由 Kelp DAO 的 rsETH 支持，另有 1.629 亿美元由 StakeWise 的 osETH 支持。rsETH 正是今年 4 月一起 2.92 亿美元漏洞利用事件的核心代币，Aave DAO 此前已批准动用国库资金处理该事件留下的坏账。

**「潜在影响」** 若该提案获批并加速清算，持有这些杠杆 ETH 贷款的 Aave 借款人可能面临更快的强制平仓，而 rsETH 相关抵押品的集中风险也可能波及 Aave 的存款人和流动性提供者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:fed52bcfc094b:0-aave-proposal-seeks-to-accelerate-477m-leveraged-eth-unwind/">Aave proposal seeks to accelerate $ 477 M leveraged ETH unwind</a></li>
<li><a href="https://www.kucoin.com/news/flash/aave-risk-advisor-proposes-accelerated-unwinding-of-477m-eth-leveraged-loans">Aave Risk Advisor Proposes Accelerated Unwinding of $ 477 M ETH...</a></li>
<li><a href="https://cointelegraph.com/news/aave-approves-up-to-63m-settle-kelp-exploit-debt-ethereum">Aave Approves Treasury Proposal to Cover Kelp DAO Exploit Debt</a></li>
<li><a href="https://www.kucoin.com/news/flash/defi-hack-steals-292m-via-kelp-dao-rseth-bridge-aave-affected">DeFi hack steals $ 292 M via Kelp DAO rsETH bridge, Aave ... | KuCoin</a></li>
<li><a href="https://phemex.com/blogs/aave-lost-deposits-bad-debt-kelp-fallout-defi-lending">Aave Lost $6.6B in TVL After Kelp Exploit | Bad Debt Crisis Explained</a></li>

</ul>
</details>

**标签**: `#DeFi`, `#Aave`, `#Ethereum`, `#crypto lending`, `#security exploit`

---

<a id="item-finance-news-12"></a>
### [eCash 警告 Cashtab 钱包漏洞或已泄露用户助记词](https://cointelegraph.com/news/ecash-warns-malicious-wallet-exposed-users-seed-phrases?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

eCash 建议在周日近五小时窗口内访问过其 Cashtab 网页钱包的用户将资金转移到新钱包，因为用户的助记词（用于恢复钱包的密钥）可能已被泄露。

rss · Cointelegraph \(加密市场\) · 12月28日 12:16

**「背景」** Cashtab 是 eCash（XEC）的官方开源网页钱包，属于非托管钱包，即私钥由用户自行保管，而非由平台代管。

**「影响范围」** eCash 初步调查显示，Cashtab 手机应用和浏览器扩展未受影响，因此风险集中在网页钱包用户；由于 Cashtab 是非托管钱包，用户自行保管助记词，一旦助记词泄露，资金可能被他人转走。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cashtab.com/">Cashtab — The official web wallet for eCash (XEC)</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:93ad0124e094b:0-ecash-warns-cashtab-breach-may-have-exposed-users-seed-phrases/">eCash warns Cashtab breach may have exposed users ’ seed phrases</a></li>
<li><a href="https://cashtab.com/">Cashtab — The official web wallet for eCash (XEC)</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#security breach`, `#eCash`, `#wallets`, `#consumer warning`

---

<a id="item-finance-news-13"></a>
### [GOPAX 在暂停 52 天后部分恢复加密货币充提](https://cointelegraph.com/news/gopax-resumes-crypto-deposits-withdrawals-52-day?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

由币安控股的韩国加密货币交易所 GOPAX 在因黑客威胁暂停 52 天后，部分恢复了加密货币的充值与提现，并重新接受卖单，计划分阶段恢复买单。

rss · Cointelegraph \(加密市场\) · 12月28日 10:02

**「背景」** 据 GOPAX 公布的会计师事务所报告，该交易所在 11 月 6 日收到一封黑客威胁邮件后暂停了服务，随后对钱包安全进行了全面改造。

**「影响」** GOPAX 用户目前只能部分提取资产并卖出，买入订单将分阶段恢复，因此其交易和资金周转仍受限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/binance-owned-korean-exchange-gopax-202500344.html?fr=sycsrp_catchall">Binance-Owned Korean Exchange GOPAX Reopens After a 52-Day ...</a></li>
<li><a href="https://www.tradingview.com/news/cointelegraph:e8e72127e094b:0-gopax-partially-resumes-crypto-deposits-and-withdrawals-after-52-day-halt/">GOPAX partially resumes crypto deposits and withdrawals after...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/crypto-news-today-dec-28-2026">Crypto News Today: Nomura to Sell Crypto Unit... | CoinMarketCap</a></li>

</ul>
</details>

**标签**: `#crypto exchange`, `#South Korea`, `#Binance`, `#operational disruption`, `#security incident`

---

<a id="item-finance-news-14"></a>
### [比特币跌破 48,000 美元，报道称受古巴空袭与对华芯片出口限制影响](https://decrypt.co/385682/trump-drops-bombs-cuba-bitcoin-drops-below) ⭐️ 4.0/10

据 Decrypt 报道，比特币跌破 48,000 美元，未能重新站上 50,000 美元；报道将投资者在年底前减持风险资产归因于美国对古巴的空袭以及对华 AI 芯片出口新限制，但未给出跌幅、时间范围或这些事件的独立佐证。

rss · Decrypt \(加密市场\) · 12月28日 17:50

**「背景」** 据外部报道，美国于 2026 年 12 月 28 日对古巴哈瓦那港的海军造船厂等军事设施发动空袭，目标涉及无人机和导弹项目；美国国会此前也已通过限制向中国出口先进 AI 芯片的出口管制法案。

**「影响」** 比特币跌破 48,000 美元，意味着持有者账面价值缩水；据 Decrypt 报道，比特币较 9 月底高于 87,000 美元的水平已下跌约 44%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.cnn.com/2026/12/28/politics/live-news/us-cuba-trump-strike-intl-hnk">Cuba latest: US attacks Cuba with airstrikes on ... | CNN Politics</a></li>
<li><a href="https://www.aa.com.tr/en/economy/chip-stocks-tumble-as-us-congress-approves-sweeping-export-restrictions/4167590">Chip stocks tumble as US Congress approves sweeping export ...</a></li>
<li><a href="https://decrypt.co/385682/trump-drops-bombs-cuba-bitcoin-drops-below">Trump Drops Bombs on Cuba, Bitcoin Drops Below $ 48 , 000 - Decrypt</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#cryptocurrency markets`, `#geopolitical risk`, `#export controls`, `#risk sentiment`

---

<a id="item-finance-news-15"></a>
### [Bitget Wallet 否认遭入侵，此前发现仿冒 AI 代理工具](https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 3.0/10

Bitget Wallet 否认自身遭到入侵，此前有报道称，其 AI 代理工具的恶意仿冒版本于圣诞节当天被上传，目的是窃取用户私钥并试图转移加密货币。

rss · Cointelegraph \(加密市场\) · 12月28日 21:14

**「背景」** AI 代理工具是帮助用户自动执行加密操作的软件，仿冒版本可能诱骗用户交出私钥，从而控制其钱包资产。

**标签**: `#crypto security`, `#Bitget Wallet`, `#malware`, `#AI agents`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 MAGI-2：MoE 扩散模型推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可联合生成视频与立体声音频，其 36 个 MoE 层包含 463.86B 路由专家参数，单次前向仍激活 26.72B 参数。vLLM-Omni 团队在八张 B300 上以同一段十秒咖啡馆提示词，比较了路由专家的不同精度与实现，试图在显存、延迟和输出保真度之间找到可部署的平衡。

**「方案」** 团队按路由头切分专家：八路 Ulysses 下每个 worker 持有两个头及其 512 个专家，先做一次 all-to-all 把序列分片换成完整序列，再在本地完成 top-8 路由与加权求和，最后用第二次 all-to-all 返回结果；每次交换每 token 每头只传一个 512 维向量。FlashInfer 将同一专家的 token 行分组复用权重，并在 FP32 中累加。实测中，路由专家从 BF16 换成 NVFP4 后，八卡最高峰值显存从 173.42 GiB 降到 89.41 GiB（降 48.4%），生成时间从 113.36 秒变为 111.58 秒，但作者只跑了一次，不认为 1.78 秒加速可复现；MXFP8 为 114.73 GiB、114.15 秒。相对原生 BF16 的 RGB 平均绝对误差分别为 1.44、2.37 和 7.23（0–255 尺度），音频与口型未评分。注意力侧，Sol-Attn 以 64 token 块为单位，对视频块用块摘要近似、对含音频/文本/参考的块保持稠密；在约 93,795 token 的合成输入上，RTX PRO 6000 与 RTX 5090 分别获得 3.55× 和 3.31× 的单算子加速，但随机输入下相对 L2 差异达 0.762 和 0.730。离线端到端测试中，八卡 B300 的三种十秒负载中位均值从 131.12 秒降到 120.57 秒（8.0%），四卡从 306.87 秒降到 246.03 秒（19.8%），但四卡与八卡的解码布局和权重放置不同，不能把差异单独归因于 GPU 数量；稠密 BF16 对比的 45 对与 72 对数组均逐字节一致。

**「启示」** 作者的核心结论是：对 MAGI-2 这类超大 MoE 扩散模型，按路由头切分专家并配合低精度路由专家，能大幅压低显存而几乎不牺牲生成时间；但量化、稀疏注意力和缓存都会改变输出像素，且单次计时与混杂的 GPU 数量对比不足以支撑可复现的加速承诺。

**标签**: `#MoE inference`, `#diffusion models`, `#distributed systems`, `#quantization`, `#GPU memory optimization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练中，rollout 生成与策略更新需要并行推进，但随着模型和推理集群扩大，单 worker 调度、每次策略更新后的全量权重同步以及训练与推理之间的数值不一致，都会成为端到端效率与可靠性的瓶颈。vime v0.4.0 针对这些问题，在 vLLM 集成、异步 rollout、权重同步、一致性诊断和硬件适配上做了一组相互配合的改进。

**「方案」** 在 rollout 侧，vime 把请求调度、打分和样本过滤分散到多个 Ray 节点，由全局调度器从各节点收集的样本组动态拼装训练批次，使调度能力随集群扩展；同时借助 PipelineRL，在权重同步期间暂停解码并保留请求状态与 KV cache，避免长序列恢复时重算前缀。作者报告在 2×16 NPU、GRPO、全局 batch 256、16K 响应上限下，Qwen3.5-35B-A3B 的每步 rollout 时间从 451.65 s 降至 383.24 s（−15.15%），端到端吞吐从 5,576 提升到 6,648 tokens/s（+19.22%）。权重更新方面，vime 接入 vLLM 原生 Weight Transfer 框架，用 HTTP API 协调暂停、恢复、参数元数据和版本，底层传输引擎负责张量搬运；在分离部署中，Megatron worker 首次同步时保存本地权重分片快照，之后逐位比较，只发送变化的值和索引并由 rollout 引擎原地应用。作者称在 Qwen3-30B-A3B 上，稀疏 NCCL 将每次更新的平均载荷从 56.87 GiB 降到 0.38 GiB（含索引，−99.33%），在两种方法都关闭打包时，平均同步时间从 31.63 s 降到 12.58 s（−60.2%），且与同一步的全量 checkpoint 产生相同 token 序列、逐 token 概率和结束原因；不过该机制目前使用未打包传输，作者也指出打包多个稀疏更新可能进一步降低开销。生成侧支持在线训练 DSpark 和 EAGLE3 草稿模型，草稿模型复用 Actor 的计算资源，在 Actor 旧 logprob 阶段收集的中间特征上用自己的优化器训练，并在发布步把权重快照直接送入运行中的 vLLM 引擎。作者报告在 Qwen3-30B-A3B、8×GPU、30 轮 GRPO、k=3 的设置下，DSpark 将平均 rollout 时间从 93.1 s 降到 46.0 s（2.02×），端到端步时从 178.3 s 降到 147.0 s（1.21×）；EAGLE3 分别为 51.0 s（1.83×）和 157.8 s（1.13×）。在 Qwen3-4B、4×NPU 的对比中，在线更新的 EAGLE3 草稿模型相对冻结草稿模型的接受长度和接受率优势随训练扩大，作者据此认为在线更新有助于草稿模型跟上策略演化。可靠性方面，Weight Checker 在首次同步前记录参数校验和并清零目标权重，同步后重新比对以发现漏传；Trace Replay 固定记录下来的输入输出序列，在相同前缀下比较 logprob 以定位首次分歧；Score Centering 则利用 rollout 时记录的候选 token 概率减轻训练-rollout 不一致带来的策略梯度漂移，并可与 TIS 配合。此外，vime 支持请求级中止与恢复、故障 rollout 引擎隔离重启、训练恢复与 checkpoint 回滚，并通过 Accelerator 接口统一 NVIDIA CUDA、Ascend NPU 和 AMD ROCm 的训练、rollout 与权重更新流程。

**「启示」** vime v0.4.0 的核心思路是把 RL 训练中的调度、权重同步和生成加速分别解耦并针对瓶颈优化，再用一致性诊断和恢复机制兜底，从而在多种加速器上维持同一套训练工作流。作者给出的数据表明这些机制能显著缩短 rollout 与同步时间，但结果主要来自其内部基准，完整配置和误差信息有限，实际收益仍需结合具体负载验证。

**标签**: `#reinforcement-learning`, `#distributed-training`, `#speculative-decoding`, `#weight-synchronization`, `#hardware-portability`

---

<a id="item-tech-blog-3"></a>
### [用一张 Google Sheets 追踪新年目标](https://lifehacker.com/track-all-your-new-years-resolutions-with-a-ridiculously-detailed-spreadsheet?utm_medium=RSS) ⭐️ 4.0/10

rss · Lifehacker \(工具技巧\) · 12月28日 19:30

**「背景」** 作者每年新年都会回顾过去一年，并希望把读书、跑步、旅行等零散经历记录下来，既保留情感记忆，又能用数据观察变化。她认为普通日记难以呈现长期模式，而一个足够细致的电子表格可以把生活变成可追踪、可比较的记录。

**「方案」** 她的做法是在 Google Sheets 中建立一个主文件，用不同颜色标签页分别记录健康、阅读、财务、旅行等主题，并在每条记录旁保留备注栏。作者提供了一份可下载的模板，核心包括三个部分：目标仪表盘、每日习惯追踪表和每周复盘模板。目标仪表盘列出具体目标、类别、目标数值、当前进度、完成百分比、每周所需平均值和状态；状态用条件格式显示为绿色“按计划”、黄色“有风险”或红色“落后”。例如目标是一年读 24 本书，第 15 周读完 8 本，则完成度为 33%，当前每周约读 0.53 本，而按时完成只需每周约 0.43 本，因此显示为绿色。每日习惯表以日期为列、习惯为行，用 X、勾选或实际数字标记完成情况，并用绿、红、黄区分完成、未完成和部分完成；作者建议只追踪五到七个具体的小习惯，同时记录连续天数和完成率。每周日花约 10 分钟填写复盘，包括本周成果、遇到的挑战、发现的模式、下周调整以及 1 到 10 分的精力和动力水平。作者还建议从三到四个真正想养成的习惯开始，连续四周诚实记录后再看完成率和模式；她承认 Google Sheets 可能带来隐私顾虑，也提醒不要过度沉迷细节。

**「启示」** 作者的核心主张是，细致但不过度复杂的表格能把目标、日常行动和每周反思连成一套可观察的系统，帮助人看见进展并调整节奏；不过文章主要依据个人体验和模板示例，并未提供该表格确实提高目标达成率的证据。

**标签**: `#spreadsheets`, `#habit tracking`, `#personal productivity`, `#goal setting`, `#self-tracking`

---