---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 51 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布模型生成数学文稿，声称形式化证明 abc 猜想](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 Wi-Fi 驱动曝 WPA2/WPA3 认证绕过等漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [博主用单块 GPU 低成本筛查阿尔茨海默病论文重复图像](#item-tech-news-3) ⭐️ 7.0/10
4. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [黑客 12 秒从 Solana 协议 Hylo 窃取 520 万美元](#item-finance-news-1) ⭐️ 5.0/10
2. [比特币密码学家：迁移至新签名加密应成比特币首要任务](#item-finance-news-2) ⭐️ 4.0/10
3. [比特币 ETF 结束连续六周资金流出，单周净流入 5.71 亿美元](#item-finance-news-3) ⭐️ 4.0/10
4. [AI 被用于在加密代码与密码学中查找漏洞](#item-finance-news-4) ⭐️ 3.0/10
5. [加密货币日报文章暂无实质内容](#item-finance-news-5) ⭐️ 1.0/10
6. [Coinbase 首席执行官称加密货币将成为 AI 的首选货币](#item-finance-news-6) ⭐️ 1.0/10

**科技博客**
1. [软件缺陷是社会建构的：程序与人的关系](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布模型生成数学文稿，声称形式化证明 abc 猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 于 12 月 12 日在公开数学仓库新增 12 篇由内部模型生成的文稿，声称已证明 abc 猜想、沙纽尔猜想以及涵盖经典黎曼假设的扩展黎曼假设，并用 Lean 给出形式化证明。据转述，麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，称三项命题的核心形式化证明通过检查，但部分扩展结论及完整代码库仍待进一步核验。上述证明与核验结论目前仅来自 OpenAI 及转述材料，尚未在所提供的材料中获得独立确认。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** 此前，Levent Alpöge 于 2026 年 11 月 20 日宣布，他与 Claude 合作得到了经典黎曼假设及 Dirichlet L 函数广义黎曼假设的证明，并称该论证已在 Lean 中无假设地完成形式化，同时把扩展黎曼假设列为可能的后续扩展方向。OpenAI 此次发布的文稿则声称直接覆盖了扩展黎曼假设，社区评论因此将其视为与 Alpöge 工作相互独立的另一条证明路径。

**「核验状态与后续影响」** 据来源内容，麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，三项猜想的核心形式化证明均通过检查，但部分扩展结论及完整代码库仍有待进一步核验。因此，在完整代码库核验完成前，这些结论应视为部分验证而非已完全确立；关注者应区分已通过检查的核心证明与尚未核验的扩展部分。

**「社区讨论」** 有评论者指出，这批文稿中的扩展黎曼假设证明可能独立于 Levent Alpöge 此前发布的 GRH 证明，从而在约三周内出现两个不同的 RH 证明；也有人质疑 Alpöge 预告结果后迟迟未公开的做法。另有评论者根据仓库内容估算，完整 Lean 证明约 10 万行代码，其中 abc 部分约 2.7 万行、超越性部分约 7 万行，不含 mathlib。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://github.com/CocoSgt/riemann-hypothesis-lean">GitHub - CocoSgt/riemann-hypothesis-lean: Mirror of Levent ...</a></li>
<li><a href="https://stateofproof.org/paper-watch/paper-2026-11-20-a-claimed-proof-of-the-riemann-hypothesis">A Claimed Proof of the Riemann Hypothesis — Paper Watch ...</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#Lean`, `#number-theory`, `#AI-for-mathematics`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [联发科 Wi-Fi 驱动曝 WPA2/WPA3 认证绕过等漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 邮件列表披露，联发科 mt\_wifi 接入点驱动存在多个漏洞：攻击者无需密码即可接入 WPA2 或 WPA3 网络，可恢复 WPA3 会话密钥，并能在认证前触发路由器重启。他在 GL.iNet GL-MT6000 路由器上完成了测试，并表示其检查过的固件均未修复这些问题。目前披露内容未给出 CVE 编号、受影响芯片型号清单或修复时间表，属于研究人员的漏洞报告而非厂商已发布的补丁。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 联发科的 mt\_wifi 驱动与开源 mt76 驱动不同，它不使用 hostapd，而是在内核内完成认证、四次握手、SAE 和 WPS 流程。据 oss-security 披露，研究人员是在自己的 GL.iNet GL-MT6000（固件 4.11.4，mt\_wifi 7.6.7.1）上，从一台不知道 Wi-Fi 密码的设备通过无线方式复现了这些问题。

**「影响」** 使用联发科 mt\_wifi 驱动的路由器与 AP 用户面临无需密码接入 WPA2/WPA3 网络的风险，攻击者还可能恢复 WPA3 会话密钥或在认证前触发设备重启。研究人员称其检查过的固件均未修复，因此相关设备在厂商发布补丁前难以通过常规固件更新消除风险；测试所用的 GL.iNet GL-MT6000 基于联发科 Filogic 830（MT7986）平台，该平台也被 OpenWrt 支持。

**「社区讨论」** 有评论者指出，博通家用路由器 Wi-Fi 协议栈此前也出现过类似问题，且因博通认为无需分配而未获 CVE 编号，博通建议客户升级到新 SDK；该评论者还提供了相关技术文章链接。另有评论者强调联发科是大量 AP/路由器乃至 OpenWrt 设备常用的 SoC 供应商，并提醒同款 GL-MT6000 的 SSH 默认绑定所有接口、防火墙默认放行，存在额外暴露风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://openwrt.org/toh/gl.inet/gl-mt6000">[OpenWrt Wiki] GL.iNet GL-MT6000</a></li>
<li><a href="https://forum.openwrt.org/t/gl-inet-flint-2-gl-mt6000-discussions/173524">GL.iNET Flint 2 (GL-MT6000) discussions - OpenWrt Forum</a></li>

</ul>
</details>

**标签**: `#wireless-security`, `#vulnerability-disclosure`, `#mediatek`, `#wpa3`, `#routers`

---

<a id="item-tech-news-3"></a>
### [博主用单块 GPU 低成本筛查阿尔茨海默病论文重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

博主 Casey Handmer 撰文称，他用基于 GPU 的图像区域匹配方法，在同一研究者的不同论文之间比对图像，寻找允许裁剪、缩放、旋转、镜像、重新着色和对比度反转后仍相同的像素区域。据其描述，这一筛查在单块 GPU 上耗时数天、成本低于 100 美元。该结果来自个人项目，并非期刊或机构主导的独立验证，也未说明复盖的论文范围与命中数量。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 此前已有关于阿尔茨海默病论文图像重复使用的报道，社区评论者为此附上了两条早先的 Hacker News 讨论链接。本次作者 Casey Handmer 用 GPU 对同一研究者的图像区域做两两匹配，允许裁剪、缩放、旋转、镜像、重新着色和对比度反转，并报告成本低于 100 美元、单块 GPU 数天即可完成。

**「实际影响」** 对期刊和科研机构而言，这一案例说明图像复用筛查的成本已低到可由个人在数天内完成，从而把问题从“能否检测”转向“是否在投稿流程中常规执行”。评论者同时指出一个现实障碍：被撤稿论文常丢失图件文件，部分 NIH 作者手稿从未附带图件，这会限制对历史文献的回溯比对。

**「社区讨论」** 有评论者质疑，既然单人周末级算力即可完成，期刊为何不在每篇投稿上运行类似检查；也有人建议把比对范围从同一作者扩展到全部图像。一位自称 h-index 为 35 的阿尔茨海默病研究者反驳了“少数造假论文把领域引向淀粉样蛋白方向”的常见说法，称淀粉样蛋白假说本身有大量重复验证。另有读者批评文章明显由 AI 辅助写作、阅读体验差，但认可工作本身有价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#computer-vision`, `#image-analysis`, `#scientific-publishing`, `#GPU-computing`

---

<a id="item-tech-news-4"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 版本，官方将其定性为关键安全更新，但现有材料未披露漏洞的具体技术细节、影响范围或利用条件。社区讨论指向一个相关的 orjson 缺陷，并提到 Trail of Bits 在 12 月 10 日发布的一篇关于未修补关键漏洞的文章，但这些关联尚未得到官方确认。有用户报告从 2026.9 升级后（Docker、外部配置目录）设备名称全部丢失，提示升级前应做好备份并核对命名迁移的适用场景。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 2026.12.2 修复的是其依赖的 orjson 库中的严重漏洞，官方公告称目前没有证据表明这些漏洞已在任何 Home Assistant 实例中被利用。该版本同时涉及远程访问功能，官方建议用户立即升级。

**「实际影响」** 未升级到 2026.12.2 的系统，其 Nabu Casa 远程访问已被禁用；据 LWN.net 报道，如有需要可临时重新启用。该漏洞源于 orjson 模块，远程攻击者可借此绕过身份验证并访问系统，因此运行受影响版本的用户应尽快升级到 2026.12.2 或更高版本。

**「社区讨论」** 有评论者认为 Home Assistant 的升级流程相当省心：在设置中点击按钮即可自动备份并完成升级，且更新页面会链接到说明变更的发布公告。另有用户表示自己仅通过 WireGuard 访问，因此认为受影响较小；也有用户报告升级后设备名称丢失，提醒外部配置目录场景需谨慎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/02/release-202612/">2026 . 12 : Under cover 🪟 - Home Assistant</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [黑客 12 秒从 Solana 协议 Hylo 窃取 520 万美元](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033) ⭐️ 5.0/10

据报道，一名黑客在 12 秒内从 Solana 上的去中心化金融协议 Hylo 窃取了 520 万美元，约 40 分钟后攻击者钱包在链上留言嘲讽此次攻击。

rss · The Block \(加密市场\) · 12月12日 16:12

**「背景」** 据区块链媒体报道，Hylo 的 Earn Pool 在 2026 年 12 月 11 日约 22:16 UTC 的 12 秒内被转出约 986 万枚 hyUSD（Hylo 发行的稳定币），攻击者利用了两处 hyloSOL 兑换价约 13% 的价差，并通过 11 笔闪电贷交易完成操作。Hylo 随后暂停协议，并提出若在 48 小时内归还 90% 资金，可保留 10% 作为赏金。

**「影响」** Hylo 已暂停运营，并向攻击者提出归还资金的赏金方案；该协议称此次攻击烧毁了其 Earn Pool 中 986 万枚 hyUSD，攻击者实际净得约 519 万美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blockonomi.com/hylo-exploit-triggers-10-bounty-after-9-86m-hyusd-pool-loss/">Hylo Exploit Triggers 10% Bounty After 9.86M hyUSD Pool Loss</a></li>
<li><a href="https://defiprime.com/hylo-earn-pool-exploit-pause">Hylo Earn Pool exploit burns 9.86 million hyUSD</a></li>
<li><a href="https://crypto.news/hylo-earn-pool-9-86-million-hyusd-exploit/">Hylo offers 10% bounty after exploit burns 9.86M hyUSD</a></li>
<li><a href="https://coindesk.cc/story/2026/12/hylo-exploit-burns-hyusd-earn-pool">Hylo Exploit Burns 9 . 86 Million hyUSD From Earn Pool</a></li>
<li><a href="https://defiprime.com/hylo-earn-pool-exploit-pause">Hylo Earn Pool exploit burns 9 . 86 million hyUSD</a></li>

</ul>
</details>

**标签**: `#crypto exploit`, `#Solana`, `#DeFi security`, `#cybercrime`

---

<a id="item-finance-news-2"></a>
### [比特币密码学家：迁移至新签名加密应成比特币首要任务](https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046) ⭐️ 4.0/10

比特币密码学家 Tim Ruffing 表示，迁移到新的签名加密技术应成为比特币的首要任务，理由是 OpenAI 和 Anthropic 发现的一种攻击可能带来一次性的大额成本，此后破解每个密钥的成本可能变得很低。

rss · The Block \(加密市场\) · 12月12日 21:12

**「背景」** 比特币目前使用 secp256k1 椭圆曲线签名方案，而 2026 年 12 月 7 日已有开发者提出引入基于 SHRINCS 后量子签名方案和 P-521 曲线的新输出类型提案，Ruffing 是十位共同作者之一。此前据《纽约时报》报道，OpenAI 和 Anthropic 的模型发现椭圆曲线加密存在弱点，但相关细节尚未公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/tim-ruffing-bitcoin-secp256k1-migration-priority/">Bitcoin developer Tim Ruffing says moving off secp256k1 ...</a></li>
<li><a href="https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185">Anthropic , OpenAI discover &#x27;serious&#x27; weakness in... | The Block</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#cryptography`, `#digital assets`, `#security risk`

---

<a id="item-finance-news-3"></a>
### [比特币 ETF 结束连续六周资金流出，单周净流入 5.71 亿美元](https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042) ⭐️ 4.0/10

比特币 ETF 在截至 2026 年 12 月 12 日的一周内录得 5.71 亿美元净流入，结束了此前连续六周的资金流出；在 15 个加密资产类别中，只有比特币和 Hyperliquid 基金实现周度净流入。

rss · The Block \(加密市场\) · 12月12日 19:01

**「背景」** ETF 资金流向反映投资者在一段时间内买入或赎回基金份额的净额，常被用来观察市场情绪；此前连续六周为净流出。

**标签**: `#bitcoin`, `#etf-flows`, `#crypto-markets`, `#fund-flows`

---

<a id="item-finance-news-4"></a>
### [AI 被用于在加密代码与密码学中查找漏洞](https://decrypt.co/resources/how-ai-is-hunting-bugs-in-crypto-code-and-cryptography) ⭐️ 3.0/10

一篇解释性文章指出，AI 模型正被用于在加密货币代码和密码学中查找漏洞，这既有利于安全审计人员，也可能让攻击者抢先发现弱点。

rss · Decrypt \(加密市场\) · 12月12日 15:01

**「背景」** 这类工具属于 AI 辅助的代码与密码学漏洞排查，其用途具有两面性：防守方可用于审计，攻击方也可能借此寻找可被利用的缺陷。

**标签**: `#crypto`, `#artificial intelligence`, `#cybersecurity`, `#technology`

---

<a id="item-finance-news-5"></a>
### [加密货币日报文章暂无实质内容](https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Cointelegraph 于 2026 年 12 月 12 日发布的“今日加密货币动态”一文目前只有模板化导语，称将介绍影响比特币价格、区块链、DeFi、Web3 和加密监管的每日趋势与事件，但未给出任何具体新闻、数据或事件。

rss · Cointelegraph \(加密市场\) · 12月12日 13:19

**「背景」** 这类日报汇总通常用于整理当天加密市场的重要消息，但该条目正文仅说明文章将涵盖哪些主题，没有提供可核实的实际内容。

**标签**: `#crypto`, `#daily roundup`, `#no content`, `#bitcoin`

---

<a id="item-finance-news-6"></a>
### [Coinbase 首席执行官称加密货币将成为 AI 的首选货币](https://cointelegraph.com/news/coinbase-chief-armstrong-says-crypto-will-be-preferred-currency-of-ai?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 1.0/10

Coinbase 首席执行官 Brian Armstrong 预测，加密货币将成为人工智能的首选货币，理由是加密货币具备法定货币无法提供的数学证明与保障。该说法未附带数据或具体进展。

rss · Cointelegraph \(加密市场\) · 12月12日 12:02

**「背景」** 这是 Coinbase 高管对加密行业前景的公开表态，属于预测性观点，而非已发生的事件或已公布的政策。

**标签**: `#crypto`, `#AI`, `#Coinbase`, `#forecast`, `#opinion`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的：程序与人的关系](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 软件的速度和内存占用是程序的客观事实，但“是否存在 bug”并非程序本身的属性。作者提出，bug 是程序与其用户、维护者之间关系的产物，这一视角决定了开发者如何回应缺陷报告、如何取舍不同用户群体。

**「方案」** 作者用亲身经历说明“功能即 bug”：他曾把引导流程做得更“智能”，隐藏用户无权操作的设置项，结果用户把这种间歇性不可见当成 bug 报告，团队最终回滚，等于“修复”了这个“bug”。由此他主张，用户不关心功能是没实现还是实现失败，只关心能不能用，所以任何软件一开始都是“有 bug 的”。对于 Linux 这类专业软件，只有足够熟练的用户才有资格判定什么是 bug，形成“你用错了”的类别。面对崩溃、500 错误、编译器拒绝合法代码这类“明显 bug”，作者承认它们存在，但认为它们之所以明显，是因为所有人都同意它们是 bug，而不是反过来——这仍是人在做判断。接着他区分了判定主体：小项目里 bug 是程序与开发者的关系；项目变大后变成程序与用户的关系，开发者说“这不是 bug 是特性”几乎不会让用户信服；在大公司里则变成程序与所有者的关系，经理决定什么算 bug，也决定哪些用户更重要——免费用户认为是特性、企业客户认为是 bug 时，后者通常会被“修复”。他还把“糟糕设计”与“bug”视为基本同一概念，并反问如何有原则地区分二者。结论是没人能写出无 bug 代码：无 bug 程序要求开发者、老板和用户对程序应该做什么、怎么用完全一致，而这取决于让人达成一致的根本困难，与程序本身无关。减少“明显 bug”一端仍值得做，但 bug 不会消失。

**「启示」** 作者的核心论点是：bug 不是程序的客观属性，而是程序与相关人群之间未对齐的期望，因此“无 bug 代码”在概念上不可能实现。理解这一点，既能避免开发者因写出 bug 而过度自责，也能对 AI 智能体改变软件世界的程度保持合理预期。

**标签**: `#software-engineering`, `#bug-definition`, `#product-management`, `#requirements`, `#engineering-culture`

---