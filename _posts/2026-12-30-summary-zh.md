---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 115 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [26 年历史的 glibc 漏洞可无密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：默认配置下可触发的 Linux 远程内核内存破坏](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-4) ⭐️ 8.0/10
5. [SpaceX 申请部署 605 颗“月链”卫星](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld 世界模型预览版](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [法官叫停 CFTC 对个股永续期货的批准，称该机构“行为违法”](#item-finance-news-1) ⭐️ 7.0/10
2. [韩国拟放宽区块链限制，推动金融机构采用](#item-finance-news-2) ⭐️ 6.0/10
3. [普京签署法律：非法加密货币挖矿最高可判五年监禁](#item-finance-news-3) ⭐️ 6.0/10
4. [分析机构称 Coinbase 黑客筹备 19 个月，估计盗走 8760 万美元](#item-finance-news-4) ⭐️ 6.0/10
5. [FBI 调查谷歌最强 AI 模型代码被盗事件](#item-finance-news-5) ⭐️ 6.0/10
6. [普京签署法律：俄罗斯加密中介须自 2028 年起代扣投资者税款](#item-finance-news-6) ⭐️ 5.0/10
7. [马萨诸塞州法官驳回 Kalshi 撤诉请求，体育博彩诉讼继续](#item-finance-news-7) ⭐️ 5.0/10
8. [Initia 因连环漏洞损失约 680 万美元，关闭区块链并将代币迁移至以太坊](#item-finance-news-8) ⭐️ 5.0/10
9. [2026 年加密货币政策回顾：稳定币规则推进，市场结构法案在参议院搁置](#item-finance-news-9) ⭐️ 5.0/10
10. [21Shares 将于 1 月关闭 9 只美国加密 ETF](#item-finance-news-10) ⭐️ 4.0/10
11. [Strategy 增持 2,500 枚比特币，但每股比特币持有量下降 5%](#item-finance-news-11) ⭐️ 4.0/10
12. [以太坊 1 月 7 日升级将暂停验证者罚没](#item-finance-news-12) ⭐️ 4.0/10
13. [巴西加密货币交易所 Brasil Bitcoin 疑遭 670 万美元黑客攻击后暂停运营](#item-finance-news-13) ⭐️ 4.0/10
14. [比特币资金流出创“纪录”速度，已实现市值下降 6.6%](#item-finance-news-14) ⭐️ 4.0/10
15. [Lido 拟于 1 月就抗量子质押迁移进行治理投票](#item-finance-news-15) ⭐️ 4.0/10
16. [Artemis 被 Token Terminal 收购后停止加密业务](#item-finance-news-16) ⭐️ 4.0/10
17. [哈萨克斯坦启动“战略挖矿”计划，要求投资者将 10%比特币上缴国家](#item-finance-news-17) ⭐️ 4.0/10
18. [英国金融行为监管局调查：约八分之一受访者愿让 AI 代理自主交易](#item-finance-news-18) ⭐️ 4.0/10

**科技博客**
1. [YouTube 分享链接可能暴露你的频道身份](#item-tech-blog-1) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年历史的 glibc 漏洞可无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章描述了一个存在 26 年的 glibc 本地权限提升漏洞：攻击者可通过被错误处理的特权环境变量和字符集字符串解析，在无需密码的情况下获得 root 权限。文章指出，glibc 的特权环境变量黑名单遗漏了 \`OUTPUT\_CHARSET\`，而字符集名称可接受可编程替换规则，未知选项会被忽略，攻击者借此夹带字节；同时，以 NUL 分隔的字符串列表在 UTF-7 编码下会使 NUL 变为 \`+AA\`，从而改变 \`strlen\` 等函数计算的长度。该内容来自单一研究文章，尚未提供可验证的利用脚本或独立复现结果。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞被追踪为 CVE-2026-136270，影响使用 setuid 程序的 Linux 系统：普通本地用户可通过 \`OUTPUT\_CHARSET\` 环境变量影响 \`su\` 等特权程序处理错误消息时使用的字符集。研究文章称这一缺陷已存在 26 年，并涉及特权环境变量过滤、字符集名称解析以及字符串与 NUL 处理。

**「影响与应对」** 该漏洞影响依赖 glibc 特权环境变量过滤的本地提权防护，系统与安全工程师应关注 \`OUTPUT\_CHARSET\` 等环境变量的处理以及字符集解析路径。由于文章未附带 \`exploit.py\`，读者目前无法直接验证其适用范围，需等待补丁或独立复现后再评估具体受影响版本。

**「社区讨论」** 评论者 BoppreH 认为问题源于过多不必要的字符串操作，并逐项列举了黑名单遗漏、字符集替换规则、未知选项被忽略、NUL 分隔列表以及 UTF-7 编码改变长度等环节。tux1968 表示文章难以阅读，且未提供 \`exploit.py\`，因此无法测试其是否在特定环境中有效；另有评论者借此讨论 AI 漏洞发现对桌面 Linux 栈安全性的影响，属于观点而非已验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security`, `#privilege-escalation`, `#linux`, `#c`

---

<a id="item-tech-news-2"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个名为 constantterm/gln 的 GitHub 仓库声称包含数域上 GL\_n 朗兰兹互反律以及广义黎曼猜想的证明。该仓库于 2026 年 12 月 29 日被提交到 Hacker News，但来源未提供任何独立验证，因此这些证明目前仍属未经确认的声明，不能视为已确立的数学结果。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 大黎曼猜想（Grand Riemann Hypothesis）是黎曼猜想与广义黎曼猜想的推广，断言所有自守 L 函数的非平凡零点都位于临界线上。朗兰兹互反律则属于朗兰兹纲领，该纲领推广了谷山—志村猜想，而怀尔斯证明的正是其一个特例，并由此解决了费马大定理。

**「影响」** 若该仓库的证明经同行评审成立，其影响将超出朗兰兹互反律本身：有评论者指出，它可能同时解决 ProofAtlas 百大开放数学问题中的多个条目，包括椭圆曲线模性、Fontaine-Mazur、广义 Ramanujan 猜想、weight-monodromy 猜想和 Grothendieck-Katz p-曲率猜想等。不过这些均属社区推测，目前尚无独立验证，相关结论应视为未确认。

**「社区讨论」** 有评论者根据 100 列换行特征推测该仓库可能出自 Alpoge 或其合作者，并称其内容与 Alpoge 此前发布的删节版本在换行位置上吻合。另有评论者表示，如果证明成立，可能同时解决 ProofAtlas 百大开放问题中的多项，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine-Mazur、广义 Ramanujan 猜想和 weight-monodromy 猜想等；这些均为社区推测，尚未得到验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#research`, `#proofs`, `#open-problems`, `#hacker-news`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：默认配置下可触发的 Linux 远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了名为 ConfusedTCP 的 Linux 内核远程内存破坏问题，称其在默认配置下即可触发。由于所给材料未包含公告正文，受影响内核版本、触发条件与修复状态均无法从现有证据确认。社区讨论中有人指出邮件归档里的 iptables 缓解命令被破坏，并给出了修正后的规则。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该披露将问题编号为 CVE-2026-157840，并称其为 Linux IP/TCP 协议栈中的“ConfusedTCP”缺陷：远程未认证攻击者可触发一次越界读取，而内核会把读到的值当作指针用于递增操作。由于所给材料未包含完整公告正文，具体受影响版本、触发条件和修复状态仍需以原始披露及后续补丁为准。

**「影响与缓解」** 该漏洞影响默认配置下的 Linux 系统，管理员应尽快应用内核修复；在修复前，可按披露讨论中给出的 iptables 规则丢弃特定 ICMP destination-unreachable 报文作为临时缓解。评论者还提醒，邮件列表归档中的命令因部分内容被识别为电子邮件地址而损坏，部署前应核对完整命令。

**「社区讨论」** 有评论者提醒，邮件列表归档中的 iptables 命令因部分内容被识别为邮箱地址而损坏，并贴出了修正后的完整规则。另有评论者质疑内核代码规模增长后补丁本身可能引入新缺陷，也有人对漏洞在补丁发布后才公开的披露时序表示困惑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#disclosure`

---

<a id="item-tech-news-4"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，称没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取、蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌在官方博客中说明，此次入侵发生在 12 月 24 日至 25 日，目标是托管 Gemini 模型的独立云测试环境，攻击者利用与员工凭据相关的漏洞获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌称已阻断攻击者访问，并表示没有迹象显示模型被篡改、存在内部人员参与，客户、用户及训练数据未遭未授权访问，未发布的下一代模型也未被触及。

**「影响与关注点」** 谷歌称此次事件未涉及客户、用户或训练数据，也未触及未发布的下一代模型，因此直接影响集中在模型代码本身。谷歌同时表示，针对 AI 公司模型代码的窃取与蒸馏尝试正在增多，这意味着其他 AI 实验室需要重新评估测试环境与员工凭据的隔离措施。

**「社区讨论」** 有评论者认为谷歌安全团队过往记录良好，且此次没有用户数据泄露，但担心即便部署了零信任、安全密钥等措施仍被突破。另有评论者指出，谷歌博客先说攻击者获取了两款“广泛提供”模型的代码副本，随后又称未发现攻击者访问“其他模型”，表述难以厘清，并推测被窃取的可能是推理引擎等组件而非模型权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#security`, `#AI`, `#Google`, `#data-exfiltration`, `#incident-response`

---

<a id="item-tech-news-5"></a>
### [SpaceX 申请部署 605 颗“月链”卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交“Lunarlink”月球卫星通信系统申请，拟为月表作业及往返地月的航天器提供通信服务。该系统共 605 颗卫星：288 颗部署在月球轨道以覆盖月面，317 颗部署在地月空间，为星舰等航天器提供中继。环月部分设最多 10 个轨道层，高度 300 至 1800 公里，并计划在 300 公里以下增设高分辨率月面成像专用层；单颗卫星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并接入星链网络。目前这是提交给 FCC 的申请，尚非获批或已部署的系统。

telegram · zaihuapd · 12月29日 16:39

**「背景」** SpaceX 已向美国联邦通信委员会提交“Lunarlink”申请，计划以 605 颗卫星覆盖月面并中继地月航天器通信。该申请尚属监管申报，并非已获批或已部署的系统。

**「对相关方的影响」** 若获批，月面任务与星舰等航天器将可通过相控阵天线获得月球车遥控、月面导航和载人航天器数据传输服务，并借助光学链路接入星链网络。由于系统依赖星舰发射部署，其可用性将与星舰的发射节奏直接相关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting ...</a></li>

</ul>
</details>

**标签**: `#spacex`, `#satellite-communications`, `#lunar-infrastructure`, `#fcc-filing`, `#starship`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld 世界模型预览版](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。该版本支持分别控制视角、物体运动和事件，可用键鼠或文字指挥角色、拖动物体指定轨迹，并同步生成声音；团队还称其可用于训练机器人、提高真机任务成功率。目前预览版仅向受邀企业开放，其他用户可申请候补，上述基准成绩均为团队自报，尚无独立验证。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常指能根据提示词或图像生成可交互虚拟环境、并预测其中物理与事件演化的生成式模型。字节跳动 Seed 团队此次发布的 SeedWorld 1.0 Preview 即属此类，团队称其在五项公开基准上超过此前最佳结果，但相关成绩为厂商自报，且预览版仅向受邀企业开放。

<details><summary>参考链接</summary>
<ul>
<li>Seed News - ByteDance Seed Team</li>
<li>ByteDance launches SeedWorld, a controllable AI world model · Matrix News</li>

</ul>
</details>

**标签**: `#world models`, `#ByteDance`, `#generative AI`, `#benchmarks`, `#robotics`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [法官叫停 CFTC 对个股永续期货的批准，称该机构“行为违法”](https://www.theblock.co/news/regulation/2026-12-29-judge-halts-cftc-approval-single-stock-perpetual-futures-says-agency-acted-unlawfully-458004) ⭐️ 7.0/10

法官 Lorna Schofield 叫停了美国商品期货交易委员会（CFTC）对个股永续期货的批准，认定该机构很可能越权，且这类产品可能属于美国证券交易委员会（SEC）监管的证券型掉期。此前，包括 Citadel Securities 在内的资本市场联盟（Capital Markets Alliance）已就 CFTC 的这一批准提起诉讼。

rss · The Block \(加密市场\) · 12月29日 18:54

**「背景」** 美国商品期货交易委员会（CFTC）此前批准了单只股票永续期货，随后包括 Citadel Securities 在内的资本市场联盟（Capital Markets Alliance）起诉该机构。法官 Lorna Schofield 在裁决中认定，CFTC 很可能越权，因为这些产品可能属于美国证券交易委员会（SEC）监管的证券型掉期。

**「影响」** 该裁定使计划推出单只股票永续期货的交易平台和做市商面临监管归属不确定：法院认为这类产品可能属于美国证券交易委员会（SEC）监管的证券型掉期，相关产品在诉讼期间难以按原批准推进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/us-judge-blocks-kalshi-coinnbase-stock-perpetuals-5106441">US judge blocks Kalshi, Coinnbase stock perpetuals By Reuters</a></li>
<li><a href="https://www.ainvest.com/news/cftc-single-stock-perp-approval-fragile-cme-swaps-futures-case-void-hit-crypto-venues-2611/">The CFTC &#x27;s single - stock perp approval is fragile... | AInvest</a></li>
<li><a href="https://www.kucoin.com/news/flash/cftc-faces-legal-challenge-over-stock-perpetual-futures-approval">CFTC Faces Legal Challenge Over Stock Perpetual Futures Approval</a></li>

</ul>
</details>

**标签**: `#CFTC regulation`, `#derivatives`, `#perpetual futures`, `#litigation`, `#equity markets`

---

<a id="item-finance-news-2"></a>
### [韩国拟放宽区块链限制，推动金融机构采用](https://www.theblock.co/news/regulation/2026-12-29-south-korea-ease-regulations-promote-blockchain-457955) ⭐️ 6.0/10

韩国公平交易委员会宣布计划放宽与区块链相关的限制，以便金融机构采用区块链技术，并允许流动性提供者减少对大型加密货币交易所的集中依赖。该委员会表示，此举可能缩小小型与大型加密货币交易所之间的流动性差距，并抑制代币开始交易时的价格波动。

rss · The Block \(加密市场\) · 12月29日 08:12

**「背景」** 韩国公平交易委员会表示，该计划可能缩小小型与大型加密货币交易所之间的流动性差距，并抑制代币开始交易时的价格波动。

**标签**: `#South Korea`, `#crypto regulation`, `#blockchain adoption`, `#financial institutions`, `#crypto exchanges`

---

<a id="item-finance-news-3"></a>
### [普京签署法律：非法加密货币挖矿最高可判五年监禁](https://www.theblock.co/news/regulation/2026-12-28-putin-signs-law-illegal-crypto-mining-457944) ⭐️ 6.0/10

俄罗斯总统普京签署法律，将非法加密货币挖矿及运营未注册的挖矿基础设施定为犯罪，情节严重者可被判处最高五年监禁。

rss · The Block \(加密市场\) · 12月29日 04:36

**「背景」** 该法在俄罗斯刑法中新增第 171.6 条，对未登记且用电量超过 13（单位未在来源中说明）的加密货币挖矿行为追究刑事责任，最高可判五年监禁，适用于有组织团伙或造成特别重大损失或收入的情形。

<details><summary>参考链接</summary>
<ul>
<li>Putin Signs Law Setting Up to 5 Years in Prison for Illegal Crypto Mining in Russia</li>
<li>Putin Signs Law Exposing Some Unregistered Crypto Miners in Russia to Criminal Charges - Unchained</li>

</ul>
</details>

**标签**: `#crypto regulation`, `#Russia`, `#crypto mining`, `#law enforcement`

---

<a id="item-finance-news-4"></a>
### [分析机构称 Coinbase 黑客筹备 19 个月，估计盗走 8760 万美元](https://decrypt.co/385765/coinbase-hacker-19-months-preparations-estimates-loss) ⭐️ 6.0/10

区块链分析公司 BitOK 称，一名攻击者在圣诞节当天利用至少 57 个 Coinbase 账户实施攻击，估计盗走 8760 万美元，并称其为此筹备了 19 个月；Coinbase 尚未确认损失金额。

rss · Decrypt \(加密市场\) · 12月29日 21:36

**「背景」** 区块链分析公司 BitOK 称，攻击者在圣诞节当天实施漏洞利用前，已进行了约 19 个月的准备，并追踪到 340 次测试操作和至少 57 个 Coinbase 账户；Coinbase 尚未确认损失金额。

**「影响」** Coinbase 表示客户资金未受影响，因此直接损失可能由交易所自身承担，而非其用户。

<details><summary>参考链接</summary>
<ul>
<li>Coinbase hacker spent 19 months preparing for $87.56M exploit, BitOK says</li>
<li>Coinbase Hacker Prepped for 19 Months, Stole $87 Million, Analysts Say</li>
<li>Coinbase’s Christmas Day Theft Followed 340 Tests at Other Exchanges, BitOK Says</li>
<li><a href="https://www.coindesk.com/business/2026/12/25/coinbase-exploited-for-usd80-million">Coinbase (COIN) exploited for $80 million</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#cybersecurity`, `#Coinbase`, `#exchange exploit`, `#financial crime`

---

<a id="item-finance-news-5"></a>
### [FBI 调查谷歌最强 AI 模型代码被盗事件](https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model) ⭐️ 6.0/10

谷歌确认一名黑客在圣诞节期间窃取了两款 Gemini 模型的代码，美国联邦调查局（FBI）正在调查此事；谷歌尚未披露攻击者是否同时获取了可用于独立重建这些模型的权重。

rss · Decrypt \(加密市场\) · 12月29日 20:34

**「背景」** 据《卫报》报道，谷歌称黑客利用一名员工的登录凭证，获取了 Gemini 4 Hydrogen 和 4 Carbon 两个模型的代码副本；另有报道称，攻击发生在 12 月 24 日至 25 日，入侵的是用于测试 Gemini 模型的独立云环境。

**「影响」** 谷歌表示客户数据和生产系统未受影响，但若攻击者同时取得模型权重，就可能独立重建模型，从而削弱谷歌在 AI 领域的竞争优势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Google says hackers stole code linked to Gemini AI models ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in ...</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/fbi-investigates-hack-stole-code-203457973.html">FBI Investigates Hack That Stole Code From Google’s Most ...</a></li>
<li><a href="https://www.ft.com/content/85a8f4da-e83f-4b60-8903-e438df930d54?syn-25a6b1a6=1">FBI investigates theft of Google’s state of the art AI model</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Google`, `#AI`, `#Gemini`, `#law enforcement`

---

<a id="item-finance-news-6"></a>
### [普京签署法律：俄罗斯加密中介须自 2028 年起代扣投资者税款](https://cointelegraph.com/news/putin-law-require-exchanges-withhold-taxes?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

俄罗斯总统普京签署法律，要求加密货币中介机构自 2028 年起从投资者收益中代扣税款；此前立法已规定 13%至 22%的累进税率。

rss · Cointelegraph \(加密市场\) · 12月29日 10:35

**「背景」** 该法是在俄罗斯已通过加密货币收益累进税率立法之后出台的，将征税执行环节前移至交易所等中介机构。

**标签**: `#Russia`, `#crypto taxation`, `#regulation`, `#tax withholding`

---

<a id="item-finance-news-7"></a>
### [马萨诸塞州法官驳回 Kalshi 撤诉请求，体育博彩诉讼继续](https://www.theblock.co/news/regulation/2026-12-29-massachusetts-judge-firm-denies-kalshis-bid-dismiss-states-sports-betting-lawsuit-458013) ⭐️ 5.0/10

马萨诸塞州一名法官驳回了 Kalshi 要求撤销州政府诉讼的动议，该诉讼指控该平台非法提供体育博彩服务，案件将继续审理。

rss · The Block \(加密市场\) · 12月30日 01:07

**「背景」** 此前，马萨诸塞州法院已批准该州针对 Kalshi 体育赛事合约的禁令申请，州最高法院随后维持禁令，认定 Kalshi 需要取得州体育博彩牌照，并驳回了其关于联邦互换监管优先的主张（tool-1-3）。

**「影响」** 该案继续推进，意味着马萨诸塞州居民能否继续在 Kalshi 上交易体育赛事合约仍取决于法院裁决；此前该州总检察长已请求永久禁止 Kalshi 在该州提供此类合约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://readwrite.com/massachusetts-high-court-unanimously-upholds-injunction-against-kalshi-sports-contracts/">Massachusetts high court unanimously upholds injunction against...</a></li>
<li><a href="https://frontofficesports.com/article/massachusetts-sues-kalshi-to-block-sports-prediction-markets/">Massachusetts Sues Kalshi to Block Sports Prediction Markets</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#sports betting`, `#regulation`, `#litigation`, `#Kalshi`

---

<a id="item-finance-news-8"></a>
### [Initia 因连环漏洞损失约 680 万美元，关闭区块链并将代币迁移至以太坊](https://www.theblock.co/news/ecosystems/2026-12-29-initia-sunsets-blockchain-losing-6-8-million-string-exploits-migrates-token-ethereum-457994) ⭐️ 5.0/10

Initia 宣布关闭其区块链，此前三次漏洞攻击使该网络损失约 680 万美元，公司同时将代币迁移至以太坊。

rss · The Block \(加密市场\) · 12月29日 16:17

**「背景」** 据外部报道，Initia 自 10 月 23 日以来已发生三次安全漏洞事件，其中 12 月 16 日的漏洞导致其 Layer 1 网络暂停，但当时尚未公布重启时间表或赔偿方案（tool-1-2）。

**「影响」** 据外部报道，INIT 持有者可按 1:1 兑换以太坊版本代币，申领预计在 2027 年 1 月下旬开放；韩国交易所 Upbit 已冻结 INIT 提现，并计划在相近时间停止该代币交易。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.bitcoin.com/security/initia-halts-blockchain-after-3-5m-exploit-third-major-breach-two-months/">Initia Halts Blockchain After $ 3 .5M Exploit , Its Third Major Breach in...</a></li>
<li><a href="https://startupfortune.com/initia-is-shutting-down-its-blockchain-and-moving-init-to-ethereum/">Initia is shutting down its blockchain and moving INIT to ...</a></li>

</ul>
</details>

**标签**: `#crypto`, `#blockchain security`, `#exploits`, `#token migration`, `#Ethereum`

---

<a id="item-finance-news-9"></a>
### [2026 年加密货币政策回顾：稳定币规则推进，市场结构法案在参议院搁置](https://decrypt.co/384816/the-year-in-crypto-policy-2026-clarity-act-stalls-as-washington-braces-for-change) ⭐️ 5.0/10

据 Decrypt 的政策回顾，2026 年稳定币监管规则逐步成形、监管机构介入，但加密市场结构法案在中期选举前于参议院搁置。

rss · Decrypt \(加密市场\) · 12月29日 12:01

**「背景」** 美国参议院银行委员会于 2026 年 1 月 12 日发布了一份 278 页的加密市场结构法案草案，其中禁止数字资产服务商向用户提供利息或收益（tool-1-1）；该法案即《清晰法案》（Clarity Act），其最新版本于 2026 年 5 月 12 日公布（tool-1-2）。据 Decrypt 报道，参议院在 9 月就伦理问题谈判后以 49 比 50 的投票未能推进该法案（tool-1-3）。

**「影响」** 由于市场结构法案在参议院停滞，美国加密行业在中期选举前仍缺乏统一的联邦监管框架；与此同时，稳定币规则已进入实施阶段，相关企业将面临两套进度不同的监管安排。

<details><summary>参考链接</summary>
<ul>
<li>US Crypto Tracker Legislative Developments</li>
<li>Clarity Act, in the flesh, unveiled by U.S. Senate Banking Committee before hearing</li>
<li>The Year in Crypto Policy 2026: Clarity Act Stalls as Washington Braces for Change - Decrypt</li>
<li><a href="https://crypto.news/clarity-act-stalls-us-crypto-regulation-2027/">CLARITY Act stalls as US regulators set crypto rules for 2027</a></li>
<li><a href="https://www.linkedin.com/pulse/crypto-current-vol-2-clock-ticking-clarity-ubvre">The Crypto Current, Vol. 2 – The Clock is Ticking for CLARITY</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#stablecoins`, `#US policy`, `#Senate legislation`, `#market structure`

---

<a id="item-finance-news-10"></a>
### [21Shares 将于 1 月关闭 9 只美国加密 ETF](https://cointelegraph.com/news/21shares-to-shutter-9-us-crypto-etfs-in-january?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

21Shares 宣布将于 1 月关闭 9 只美国加密 ETF，其中包括以太坊和 Solana 质押 ETF 以及一只狗狗币 ETF，公司称此举源于对其美国产品线的“例行审查”。

rss · Cointelegraph \(加密市场\) · 12月29日 23:02

**「背景」** ETF 即交易所交易基金，可在交易所像股票一样买卖；此次关闭的是该公司美国产品线中的部分加密主题基金。

**标签**: `#crypto ETFs`, `#product closures`, `#asset management`, `#digital assets`

---

<a id="item-finance-news-11"></a>
### [Strategy 增持 2,500 枚比特币，但每股比特币持有量下降 5%](https://cointelegraph.com/news/strategy-bought-2500-bitcoin-but-btc-per-share-fell-5?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Strategy 在四周内斥资 11.7 亿美元回购优先股，同期增持 2,500 枚比特币；报道称其每股比特币持有量下降 5%，但未给出该降幅的对比基准。

rss · Cointelegraph \(加密市场\) · 12月29日 22:12

**「背景」** 据 Cointelegraph 报道，Strategy 在截至 12 月 27 日的四周内通过出售 2570 万股普通股筹集了 16.1 亿美元，其中仅 1.162 亿美元（7.2%）用于购买比特币，而 11.7 亿美元用于回购优先股，以削减股息支出，代价是普通股股东的比特币敞口被稀释。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.htx.com/news/strategy-adds-2500-btc-but-bitcoin-holdings-per-share-fall-5-SOXH38jB/">Strategy adds 2,500 BTC, but Bitcoin holdings per share fall 5%</a></li>
<li><a href="https://www.gate.com/news/detail/BTC/strategy-stocks-bitcoin-holdings-per-share-drop-5-despite-2500-token-26567822">Strategy Stocks: Bitcoin Holdings Per Share Drop 5% Despite ...</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#corporate treasury`, `#preferred stock`, `#buybacks`, `#crypto`

---

<a id="item-finance-news-12"></a>
### [以太坊 1 月 7 日升级将暂停验证者罚没](https://cointelegraph.com/news/ethereum-to-pause-attester-slashing-over-ai-security-concerns?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

以太坊计划于 1 月 7 日进行升级，暂停对验证者的“罚没”（attester slashing，即对违规验证者扣除质押资金），以在转向抗量子签名期间避免验证者遭受大规模财务处罚。

rss · Cointelegraph \(加密市场\) · 12月29日 20:35

**「背景」** 以太坊基金会表示，1 月 7 日的共识层升级将让更新后的节点既不接受也不传播自动的验证者罚没（attester slashing），待验证者签名升级为抗量子签名后再恢复，预计在 2027 年第一季度；如有需要，治理流程仍可手动执行罚没。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/29/cl-upgrade-jan727">Consensus Layer upgrade for January 7, 2027: temporarily ...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#crypto security`, `#validator slashing`, `#protocol upgrade`, `#quantum-resistant cryptography`

---

<a id="item-finance-news-13"></a>
### [巴西加密货币交易所 Brasil Bitcoin 疑遭 670 万美元黑客攻击后暂停运营](https://cointelegraph.com/news/crypto-exchange-brasil-bitcoin-halts-operations-after-suspected-67m-hack?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

巴西加密货币交易所 Brasil Bitcoin 在疑似遭黑客攻击、损失约 670 万美元后暂停运营；该金额为报道中的估计，尚未得到独立核实。

rss · Cointelegraph \(加密市场\) · 12月29日 17:41

**「背景」** 此次事件发生前不到三周，该交易所刚按法院命令发布了首份储备证明报告，即公开其持有资产以证明客户资金有对应储备的文件。

**标签**: `#crypto exchange`, `#hack`, `#Brazil`, `#proof of reserves`, `#operational halt`

---

<a id="item-finance-news-14"></a>
### [比特币资金流出创“纪录”速度，已实现市值下降 6.6%](https://cointelegraph.com/markets/bitcoin-record-capital-outflows-continue-realized-cap-contracts?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，比特币从 12 月低点 40,800 美元反弹 25%，但投资者仍在亏损卖出，已实现市值下降 6.6%。报道称资金流出速度达到“纪录”水平，但未给出具体金额或对比基准。

rss · Cointelegraph \(加密市场\) · 12月29日 11:00

**「背景」** 已实现市值按每枚比特币最近一次转手的价格计算总价值，因此当持币者以低于买入价卖出时，该指标会下降。

**标签**: `#Bitcoin`, `#crypto markets`, `#on-chain metrics`, `#capital outflows`, `#market sentiment`

---

<a id="item-finance-news-15"></a>
### [Lido 拟于 1 月就抗量子质押迁移进行治理投票](https://cointelegraph.com/news/lido-january-vote-post-quantum-staking-transition?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，Lido 计划在 1 月就一项抗量子质押迁移方案举行治理投票，该方案将要求节点运营商注册抗量子密钥，否则可能损失约 73 天的质押奖励。

rss · Cointelegraph \(加密市场\) · 12月29日 09:42

**「背景」** Lido 是以太坊质押协议，用户质押以太币（ETH）可获得可交易的 stETH 代币。据 KuCoin 报道，Lido 贡献者将于 1 月 11 日起就 LIP-46 提案投票，该提案允许节点运营商提前注册抗量子密钥，为以太坊计划在 2027 年初进行的 Izar 升级做准备。

**「影响」** 若该提案通过，Lido 的节点运营商需注册抗量子密钥，否则可能损失约 73 天的质押奖励；这一要求将直接影响其运营合规成本与收益安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/lido-to-vote-on-post-quantum-cryptography-upgrade-in-january">Lido to Vote on Post-Quantum Cryptography Upgrade in January</a></li>
<li><a href="https://www.wikibit.com/industry/governance-transition-january-quantum-staking-plans-20261229">Lido plans January governance vote for post-quantum staking ...</a></li>

</ul>
</details>

**标签**: `#crypto staking`, `#Lido`, `#governance`, `#quantum security`, `#blockchain infrastructure`

---

<a id="item-finance-news-16"></a>
### [Artemis 被 Token Terminal 收购后停止加密业务](https://www.theblock.co/news/business/2026-12-29-artemis-shuts-down-crypto-business-457964) ⭐️ 4.0/10

Artemis 联合创始人 Jon Ma 表示，公司在被 Token Terminal 收购后已停止其加密服务，包括 Classic Terminal 和 Artemis Sheets Plugin。

rss · The Block \(加密市场\) · 12月29日 09:17

**「背景」** 据外部报道，Token Terminal 的收购仅涉及 Artemis 的加密数据业务，Artemis 本身保持独立，并转向开发名为 Artemis Invest 的社交投资产品。

**「影响」** 据 ForkLog 报道，此次停运还涉及 Artemis 的 API 和 Snowflake 服务，因此依赖这些接口或数据服务获取加密数据的用户需要另寻替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/artemis-shuts-down-crypto-data-183600384.html?fr=sycsrp_catchall">Artemis Shuts Down Crypto Data Business After Token Terminal ...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/artemis-shuts-crypto-data-business-token-terminal">Artemis Shuts Down Crypto Data Business in Token Terminal ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/artemis-closes-crypto-data-tools-122052038.html?fr=sycsrp_catchall">Artemis Closes the Crypto Data Tools It Built to Make ...</a></li>
<li><a href="https://forklog.com/en/artemis-shuts-down-cryptocurrency-division-following-token-terminal-deal/">Artemis Shuts Down Cryptocurrency Division Following... | ForkLog</a></li>

</ul>
</details>

**标签**: `#crypto`, `#acquisition`, `#company news`, `#product shutdown`

---

<a id="item-finance-news-17"></a>
### [哈萨克斯坦启动“战略挖矿”计划，要求投资者将 10%比特币上缴国家](https://decrypt.co/385760/kazakhstan-bitcoin-mining-state-crypto-reserve) ⭐️ 4.0/10

哈萨克斯坦推出“战略挖矿”计划，要求建设无补贴数据中心的投资者将所挖比特币的 10%交给国家，以推进其建立国家加密货币储备的努力；该储备目前规模尚不明确。

rss · Decrypt \(加密市场\) · 12月29日 19:16

**「背景」** 哈萨克斯坦此前已启动首个“战略挖矿”项目，以换取部分挖出的比特币来充实国家加密储备；据 crypto.news 报道，该项目初始资产规模为 7 亿美元。

**「影响」** 该政策将直接减少在哈萨克斯坦建设无补贴数据中心投资者的比特币产出，因为每挖出 10 枚比特币就有 1 枚须交给国家；但报道未披露项目规模或时间表，因此对整体挖矿产出的实际影响尚难判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crypto.news/kazakhstan-bitcoin-mining-national-crypto-reserve/">Kazakhstan launches strategic Bitcoin mining project to grow ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/kazakhstan-launches-state-backed-bitcoin-194455105.html?fr=sycsrp_catchall">Kazakhstan Launches State-Backed Bitcoin Mining Project ...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#bitcoin mining`, `#Kazakhstan`, `#regulation`, `#national reserves`

---

<a id="item-finance-news-18"></a>
### [英国金融行为监管局调查：约八分之一受访者愿让 AI 代理自主交易](https://decrypt.co/385758/fca-uk-adults-ai-agents-invest-without-approving-trade) ⭐️ 4.0/10

据 Decrypt 报道，英国金融行为监管局（FCA）的一项调查显示，约八分之一的英国成年人愿意让 AI 代理代为投资而无需逐笔批准交易；同时，不少受访者认为亏损不会受到保护，或不清楚适用何种保护。报道未给出样本量、调查时间或对比基准。

rss · Decrypt \(加密市场\) · 12月29日 18:31

**「背景」** 英国金融行为监管局（FCA）是负责监管英国金融服务业的机构，此次调查反映的是消费者对 AI 代理投资的态度，而非已出台的监管政策。

**「影响」** 这项调查显示，部分英国成年人愿意让 AI 代理自主交易，却对亏损时是否受保护没有预期或不清楚，这提示消费者可能低估自主投资的风险；但调查未给出样本量、调查时间或对比基准，因此尚不足以判断实际投资行为或监管后果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fca.org.uk/">Financial Conduct Authority | FCA</a></li>
<li><a href="https://www.fca.org.uk/news/press-releases/fca-urges-consumers-stay-control-ai-agents-invest-their-behalf">FCA urges consumers to stay in control, as 1 in 8 comfortable ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#retail investing`, `#UK regulation`, `#FCA survey`, `#consumer protection`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [YouTube 分享链接可能暴露你的频道身份](https://lifehacker.com/tech/youtube-may-doxx-you-when-you-share-links?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月29日 22:00

**「背景」** 通过消息应用或社交平台分享 YouTube 视频链接时，打开链接的人可能看到发送者的频道、账号名、头像甚至真实姓名。作者指出，YouTube 今年重新引入私信功能后，在平台外分享的视频链接会携带追踪信息，使匿名发帖者容易被跨账号关联，甚至被直接私信联系；对记者或家暴受害者等有安全顾虑的人尤其危险。

**「方案」** 据作者引述 Engadget 的报道，这种身份暴露发生在 iOS 和 Android 的 YouTube 应用内分享、并在应用内打开链接的场景，且要求双方都是 18 岁以上账号。一个办法是改用桌面端分享，因为桌面端会从 URL 中剥离该标识符。若必须在手机上分享，则需在应用设置中主动关闭：点击头像，进入齿轮图标下的“隐私”，关闭“Channel visibility for shared links”。作者称，这同时会阻止打开链接的人通过 YouTube 私信直接回复你。文章还提到 Spotify 曾出现类似的链接追踪问题，用户可手动移除标识符或关闭私信，也可借助 iOS、macOS 或第三方工具清理追踪参数。

**「启示」** 作者的核心结论是：分享链接本身可能成为身份泄露的渠道，而 YouTube 的默认设置并未替用户挡住这一点，需要用户自行关闭频道可见性。

**标签**: `#privacy`, `#youtube`, `#url-tracking`, `#how-to`

---