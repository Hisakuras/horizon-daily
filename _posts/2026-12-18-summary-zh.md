---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 141 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Mistral 5 Nano 与 Flash 发布引发效率与基准讨论](#item-tech-news-1) ⭐️ 8.0/10
2. [Keycloak 曝认证绕过与账户接管漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux kTLS“Dirty Wrap”漏洞公开利用代码，本地用户可提权至 root](#item-tech-news-3) ⭐️ 8.0/10
4. [Magnolia 推出欧洲运营的免费后量子证书颁发机构](#item-tech-news-4) ⭐️ 7.0/10
5. [PHP 修复旧字符集下 shell 转义绕过漏洞](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenCode v2.6.0 以 Rust 原生 Rune 取代 Electron](#item-tech-news-6) ⭐️ 7.0/10
7. [Go 1.28 发布候选版：vetfiles 与 gofmt 变更](#item-tech-news-7) ⭐️ 7.0/10
8. [1Password 自动填充被指泄露姓名、邮箱及部分卡号](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 资助学术验证 Claude 科学猜想](#item-tech-news-9) ⭐️ 7.0/10
10. [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无修复](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [Block 因 Cash App 反洗钱失职将支付近 10 亿美元罚款](#item-finance-news-1) ⭐️ 8.0/10
2. [美国参议院小组威胁强制传唤英伟达董事会主席，调查 AI 芯片对华出口](#item-finance-news-2) ⭐️ 7.0/10
3. [欧盟通过第 22 轮对俄制裁，扩大至加密支付网络](#item-finance-news-3) ⭐️ 6.0/10
4. [CleanSpark 出售 7,442 枚比特币并获德州 585 兆瓦电网资格](#item-finance-news-4) ⭐️ 6.0/10
5. [KuCoin Global 拟挑战欧盟交易禁令，要求受影响用户 1 月 7 日前提现](#item-finance-news-5) ⭐️ 6.0/10
6. [内布拉斯加州起诉 Crypto.com 与 Underdog 预测市场](#item-finance-news-6) ⭐️ 6.0/10
7. [SEC 工作人员称向无许可池出借非证券加密资产不构成证券交易](#item-finance-news-7) ⭐️ 6.0/10
8. [俄罗斯与巴西推进加密货币监管补缺](#item-finance-news-8) ⭐️ 5.0/10
9. [币安公布抗量子升级计划，承诺投入 1000 万美元](#item-finance-news-9) ⭐️ 5.0/10
10. [美国证监会官员提出代币化证券两年计划](#item-finance-news-10) ⭐️ 5.0/10
11. [Kraken 母公司 Payward 推出 xPO，将非上市公司股份代币化](#item-finance-news-11) ⭐️ 5.0/10
12. [Kraken 母公司 Payward 将 88 只港股代币化，计划进军韩国](#item-finance-news-12) ⭐️ 5.0/10
13. [巴西 Mercado Bitcoin 在遭黑客攻击六周后恢复加密货币提现](#item-finance-news-13) ⭐️ 5.0/10

**科技博客**
1. [CCCL 新增灵活浮点精度类型与精度分析工具](#item-tech-blog-1) ⭐️ 6.0/10
2. [互联网没有变糟，只是你老了](#item-tech-blog-2) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Mistral 5 Nano 与 Flash 发布引发效率与基准讨论](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral 发布了 Mistral 5 Nano 和 Flash 两款模型，在 Hacker News 上引发大量讨论。评论者关注其基准表现、参数效率、本地部署能力以及与同价位模型的比较，但相关说法主要来自社区评论而非官方公告，具体基准和硬件结论需谨慎看待。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**「背景」** Mistral 5 Nano 与 Flash 是 Mistral 与 NVIDIA 及 Nemotron Coalition 合作开发的新一代模型，官方称其为“按权重计算史上最好的开放模型”，其中 Nano 的规模约为同类平均水平的十分之一。Artificial Analysis 显示 Nano 采用 Mistral 5 Ecosystem Open Weight License，允许商业使用但附带限制，其 Intelligence Index 得分为 36。

**「实际影响」** 有评论者认为 Nano 在网络安全基准上的高分使其适合持续运行的安全扫描与审计，并称其可在 DGX Spark 或 Strix Halo 等相对适中的硬件上以 5 位或 6 位量化运行；这些属于社区经验，尚未由官方材料确认。

**「社区讨论」** 部分评论者认为这是 Mistral 在参数效率上的显著突破，并称 Flash 在其数据分析测试中进入帕累托前沿、表现优于同价位模型；另一些评论者则指出，即便有所进步，Mistral 5 距离帕累托前沿仍有差距，且基准结果未必反映真实使用情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-nano">Mistral 5 Nano - Intelligence, Performance... | Artificial Analysis</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash | Mistral</a></li>

</ul>
</details>

**标签**: `#LLM release`, `#Mistral`, `#model efficiency`, `#benchmarks`, `#local inference`

---

<a id="item-tech-news-2"></a>
### [Keycloak 曝认证绕过与账户接管漏洞](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

Keycloak 被曝存在认证绕过与账户接管漏洞，影响 passkey 和联邦登录（federated login）场景。社区讨论称该缺陷可能允许攻击者切换用户身份，但所给材料未包含公告中的具体技术细节、受影响版本或修复版本。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**「漏洞背景」** 该漏洞出在 Keycloak 的身份提供者代理登录流程中：完成流程时，Keycloak 只在认证会话中记录流程已结束，却没有记录是哪个用户完成的。因此，持有有效代理账户的远程攻击者可以篡改会话中的当前用户，从而绕过认证并以任意本地用户身份登录，包括 realm 管理员。

**「升级注意事项」** 有评论者提醒，从较旧版本升级到最新版时，EVENT\_ENTITY 表可能过大，导致添加索引耗时数小时并锁住数据库、使 Keycloak 不可用；若不需要事件记录，可在升级前清空该表并设置合理的过期时间。

**「社区讨论」** 有评论者认为，若仅内部使用，该漏洞的紧迫性低于最初印象，但仍属严重问题，并指出其同时涉及 passkey 与联邦登录。另有评论者表示，Keycloak 功能庞大、复杂度高，近期多次安全事件使其更难向客户推介，并质疑是否值得引入包含大量用不到功能的认证软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD-CVE-2026-127227</a></li>

</ul>
</details>

**标签**: `#security`, `#keycloak`, `#authentication`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Linux kTLS“Dirty Wrap”漏洞公开利用代码，本地用户可提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 TLS 子系统（kTLS）漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码。该漏洞允许本地普通用户修改内存页缓存中的只读文件，进而提权至 root，并已在 6 个主要发行版系列的默认配置下验证成功。受影响范围包括 Linux v4.20 至 v7.4-rc6 的未修复版本及部分向后移植内核（如 RHEL 8.10），涉及 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 和 Ubuntu 24.04；RHEL/CentOS 6、7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块通常难以利用。

telegram · zaihuapd · 12月17日 03:32

**「背景」** kTLS 是 Linux 内核的 TLS 子系统，可在内核中处理 TLS 加密，因此相关漏洞的触发前提是系统已加载 tls 模块。此次“Dirty Wrap”漏洞正出在该子系统中，允许本地用户改写页缓存中的只读文件；报道指出，受影响范围覆盖 Linux v4.20 至 v7.4-rc6 的未修复版本及部分向后移植内核，且需要本机代码执行权限。

**「利用条件与风险」** 该漏洞无法直接远程利用，攻击者需要本机代码执行权限且系统已加载 tls 模块；若宿主机加载了该模块，还存在从默认 Docker 容器逃逸的风险。

**标签**: `#linux-kernel`, `#security-vulnerability`, `#privilege-escalation`, `#ktls`, `#containers`

---

<a id="item-tech-news-4"></a>
### [Magnolia 推出欧洲运营的免费后量子证书颁发机构](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia 宣布推出一个在欧洲运营的免费后量子证书颁发机构（CA），面向需要 TLS 证书的用户。公告提到 Merkle Tree Certificates（MTC）与 ACME 签发机制，但未给出具体的技术细节或可验证的性能数据。所谓“后量子”目前只是对现有密码学方案的宣称，尚无公开证明表明量子计算机无法对其构成优势。

hackernews · toomuchtodo · 12月17日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50942178)

**「背景」** Merkle Tree Certificates（MTC）是 IETF PLANTS 工作组的一项草案规范，旨在以紧凑、高效的方式实现后量子证书，并缓解传统后量子签名给 TLS 连接带来的体积负担。Cloudflare 已宣布建设支持大规模 MTC 签发的证书颁发机构，Let&\#x27;s Encrypt 也表示其未来的后量子证书将通过 ACME 免费、自动化地提供。

**「对用户与开发者的影响」** Magnolia 的免费服务为希望试用后量子 TLS 证书的站点提供了新的签发入口，但公告未说明其证书是否已被主流浏览器信任，也未给出 ACME 签发流程的细节。评论者指出，MTC 证书若按树批量签发，客户端可能需要等待下一个树头发布，因此实际部署前应确认签发延迟和客户端兼容性。

**「社区讨论」** 有评论者指出，“后量子”通常只意味着尚未公开披露经典或量子攻击，而非已被证明安全，并提到 NIST 竞赛中曾有候选方案被攻破。另有评论者介绍了 Merkle Tree Certificates 的入门资料，并询问 MTC 证书批量写入树后，ACME 签发是否只能让客户端轮询等待下一个树头发布；还有人希望 Magnolia 为 ccTLD 运营商签发中间证书，以分散负载并提升主权与韧性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/pq-ca-with-mtcs/">Building a post - quantum certificate authority with Merkle Tree ...</a></li>
<li><a href="https://letsencrypt.org/2026/06/03/pq-certs">A Post - Quantum Future for Let&#x27;s Encrypt - Let&#x27;s Encrypt</a></li>
<li><a href="https://cybersecuritynews.com/cloudflare-post-quantum-ca/">Cloudflare Builds Post - Quantum CA With Merkle Tree Certificates ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#PKI`, `#certificate authority`, `#TLS`, `#open source`

---

<a id="item-tech-news-5"></a>
### [PHP 修复旧字符集下 shell 转义绕过漏洞](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

PHP 披露了 CVE-2026-128988：在使用旧式非 UTF-8 字符集时，shell 转义可被绕过，进而导致命令注入。修复已覆盖 PHP 8.2 至 8.6 各分支，相关变更记录列于 PHP 8.2、8.3、8.4、8.5 和 8.6 的更新日志中。该漏洞的实际影响受旧字符集这一前提条件限制。

hackernews · petecooper · 12月17日 14:22 · [社区讨论](https://news.ycombinator.com/item?id=50936130)

**「背景」** PHP 的 shell 转义函数用于在把参数拼入 shell 命令前进行转义，其正确性依赖当前字符集；在非 UTF-8 的旧式字符集下，转义可能被绕过，使攻击者控制的数据被当作命令执行。CVE 记录指出，攻击者可借此以 PHP 进程权限执行任意命令。

**「影响与应对」** 运行 PHP 8.2 至 8.6 且系统或应用使用旧式非 UTF-8 字符集的部署应升级到对应分支的修复版本；仅使用 UTF-8 的环境不满足该漏洞的触发前提。

**「社区讨论」** 有评论者指出，非 UTF-8 系统区域设置至今仍存在，是因为部分旧版 CJK 应用和运行时直接处理 CJK 字符串，输入 UTF-8 会导致乱码或崩溃，这也是 Windows 未能将 UTF-8 设为系统默认的原因之一。另有评论者注意到该漏洞有 7 名彼此看似无关的全球安全研究人员报告，并猜测可能是某个模型近期发现了它；还有用户表示升级 6 台服务器只花了约 5 分钟。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-128988 - CVE Record</li>

</ul>
</details>

**标签**: `#php`, `#security`, `#command-injection`, `#character-encoding`, `#vulnerability`

---

<a id="item-tech-news-6"></a>
### [OpenCode v2.6.0 以 Rust 原生 Rune 取代 Electron](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode 的 v2.6.0 更新日志显示，其桌面端与 Web 端已从 Electron 迁移到名为 Rune 的原生 Rust 技术栈。社区讨论中引用的源码 PR 显示，Windows 热启动下首帧绘制从 556 ms 降至 38.1 ms（约 14.6 倍），可输入状态从 597 ms 降至 40.0 ms（约 14.9 倍）。标题所称的“100 倍”加速并未在现有证据中得到支持，实际可核实的提升约为 14–15 倍。

hackernews · wondersky · 12月17日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=50936753)

**「背景」** OpenCode 此前以 Electron 构建桌面端，并以内嵌的 SolidJS Web UI 提供浏览器界面。v2.6.0 将两者迁移到 Rust 的 Rune 栈，同时提供自动从 v2.5.1 迁移的路径，并退役 beta 桌面发布通道。

**「影响与权衡」** 对桌面应用开发者而言，这一迁移表明用原生 Rust 替代内嵌浏览器引擎可以显著缩短启动时间，但社区也指出 Rust 编译耗时长、磁盘占用大，且需要更多缓存来加速构建，这些成本可能抵消部分收益。

**「社区讨论」** 有评论者核查后认为，可验证的加速约为 14–15 倍而非 100 倍，并认为这一幅度仍然合理。另有开发者表示，Rust 编译慢且占用大量磁盘空间，为提速而增加缓存又会进一步推高占用，因此部分项目转向了 Go；也有人认为内存价格上涨促使开发者重新重视内存占用，使放弃完整浏览器引擎的取舍变得更有吸引力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron : Native Desktop and Web on Rune | OpenCode</a></li>
<li><a href="https://github.com/anomalyco/opencode/releases">Releases · anomalyco/ opencode · GitHub</a></li>

</ul>
</details>

**标签**: `#rust`, `#electron`, `#desktop-apps`, `#performance`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Go 1.28 发布候选版：vetfiles 与 gofmt 变更](https://go.dev/doc/go1.28) ⭐️ 7.0/10

Go 1.28 已进入发布候选（RC）阶段，官方发布说明列出了多项工具链变化，其中 vetfiles 允许将静态分析检查以可共享的形式分发，gofmt 与 go fmt 则不再把文档注释中的 ASCII 引号序列（&\#x27;&\#x27;、\`\`）改写为 Unicode 字符。该版本目前是 RC 而非最终发布，所给材料未覆盖完整变更集。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**「背景」** Go 1.28 目前处于发布候选（RC）阶段，尚未成为最终版本；官方发布说明称其预计于 2027 年 2 月发布。该版本被社区参与者称为一次较大的发布，工具链和静态分析有显著更新，包括 vetfiles 以及 gofmt 对文档注释中 ASCII 引号序列的处理变化。

**「对开发者的影响」** 依赖 gofmt 格式化文档注释的项目在升级后可能看到注释内容不再被改写，需要留意与既有格式化结果的差异；vetfiles 则让库作者可以把自定义分析检查随库分发，而不必要求使用者额外构建并运行独立二进制。

**「社区讨论」** 有评论者认为 vetfiles 填补了分析框架在库可用性上的明显缺口，使共享检查变得可行，此前很少有人愿意为少量检查在构建流程中增加额外二进制和重复的类型检查步骤。另有评论者指出，gofmt 不再改写文档注释中的 ASCII 引号序列是值得注意的行为变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/doc/go1.28">Go 1.28 Release Notes - The Go Programming Language</a></li>
<li><a href="https://www.good.box/horizon/2026-12-18-2">Go 1.28 候选版发布：vetfiles 与 gofmt 调整 · goodBOX</a></li>

</ul>
</details>

**标签**: `#Go`, `#programming languages`, `#release candidate`, `#static analysis`, `#tooling`

---

<a id="item-tech-news-8"></a>
### [1Password 自动填充被指泄露姓名、邮箱及部分卡号](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

Terra Security 的一篇报告称，1Password 的浏览器自动填充功能会暴露姓名、电子邮箱地址和部分银行卡号。报告未说明受影响的浏览器范围，其演示页面注明检查仅在 Chromium 系浏览器（Chrome、Edge、Brave）中运行，因此该问题是否同样影响其他浏览器尚不明确。由于这是厂商博客披露且缺少独立验证，目前只能视为一项待确认的安全指控。

hackernews · mkmk · 12月17日 17:43 · [社区讨论](https://news.ycombinator.com/item?id=50939439)

**「背景」** Terra Security 的报告称，1Password 的浏览器扩展自动填充菜单会让任意网页读取用户保存的姓名、邮箱地址以及每张已保存银行卡的首尾各四位数字。社区讨论中，有评论者认为这更接近浏览器扩展安全模型的普遍问题，而非 1Password 独有；也有人指出，1Password 从调用原生应用转向在浏览器扩展内运行密码管理器，与 Manifest V2 被弃用有关。报告未明确说明受影响的浏览器范围，演示页面仅称检查在 Chromium 浏览器中运行。

**「影响与应对」** 据 Terra Security 的报告，在保险库解锁期间，1Password 的自动填充菜单会向用户访问的任意网页泄露姓名、邮箱地址以及每张已保存银行卡的首尾各四位数字。受影响用户应避免在解锁状态下浏览不可信页面，并关注 1Password 的修复进展；不过报告未说明该问题是否影响所有浏览器，其演示页面仅注明检查在 Chromium 内核浏览器中运行。

**「社区讨论」** 有评论者认为应放弃浏览器扩展、改用原生自动填充集成，理由是扩展把密码管理器直接注入不受信任的沙箱；另一位评论者称，1Password 扩展从调用原生应用改为整个密码管理器运行在扩展中后安全性变差，并认为这是 Manifest V2 弃用所迫。也有曾开发密码管理器自动填充功能的人认为，这更像是浏览器安全模型的缺陷，而非 1Password 独有的问题；另有评论者提到 Bitwarden 也曾有保险库打开时泄露数据的问题，并建议通过短时间自动锁定和清空剪贴板来缓解。

<details><summary>参考链接</summary>
<ul>
<li>1Password Autofill Leaked Name, Email &amp; Card Digits - Terra Security</li>
<li>1Password autofill menu let web pages read names, emails and card ...</li>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name, Email &amp; Card Digits</a></li>

</ul>
</details>

**标签**: `#security`, `#password-managers`, `#browser-extensions`, `#privacy`, `#web-security`

---

<a id="item-tech-news-9"></a>
### [Anthropic 资助学术验证 Claude 科学猜想](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Anthropic 推出 Claude Conjectures 项目，资助学术团队通过实验检验 Claude 能否生成新颖且可实验验证的科学猜想。据社区评论引述，项目对每个猜想提供 12 万美元现金和 10 万美元 Claude 额度，并涉及约 1 亿美元的学术验证投入。目前公开信息缺少技术细节，猜想的新颖性也尚未得到独立验证。

hackernews · acossta · 12月17日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50938868)

**「背景」** Anthropic 的分子生物学团队此前已与 Claude 合作生成数万条候选发现，如今公开了首批数百条猜想目录，并承诺提供最高 1 亿美元资助供科学家验证。每个入选项目可获得 12 万美元现金（含最高 2 万美元间接费用）及 10 万美元 Claude 额度。

**「对研究者的影响」** 受资助团队需要承担湿实验验证，而评论指出实验室耗材成本可能远高于单个猜想的资助额度，因此研究者需评估预算是否足以完成实验闭环。

**「社区讨论」** 有评论认为，数据中心无法自行完成生物实验，AI 发现仍受制于外部实验机构和自动化实验室等瓶颈。另有评论质疑资助激励，担心学术验证可能成为展示模型能力的渠道；也有实验室背景的评论者认为，按每个猜想计算的资助金额难以覆盖湿实验耗材成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://www.youtube.com/watch?v=1tyywaRhWck">Introducing Claude Conjectures - YouTube</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#LLM research`, `#Anthropic`, `#scientific discovery`, `#research funding`

---

<a id="item-tech-news-10"></a>
### [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无修复](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD 于 2026 年 12 月 8 日发布两份安全公告，披露 Radeon 显卡 vBIOS 等固件中的漏洞，其中最严重的 CVE-2023-20502 在 CVSS 4.0 下评分为 8.5。AMD 表示 RX 5000 和 RX 6000 系列因硬件限制无法更新固件，没有修复计划；RX 7000 系列已有修复固件，RX 9000 系列不受影响。这些漏洞主要需要本地访问权限才能利用。

telegram · zaihuapd · 12月17日 15:02

**「背景」** AMD 此次披露的漏洞涉及显卡启动阶段的 vBIOS 固件，其中 CVE-2023-20502 与视频启动加载器（video boot loader）有关，CVSS 4.0 评分为 8.5。据 PC Gamer 报道，AMD 给出的不修复理由是 RX 5000 和 RX 6000 系列不具备出厂后固件更新能力，且可用 SRAM 不足以复制数据表。

**「影响」** 仍在使用 RX 5000 或 RX 6000 系列显卡的用户无法通过固件更新消除这些漏洞，只能依赖本地访问控制等缓解措施；RX 7000 系列用户则应安装 AMD 提供的修复固件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://www.pcgamer.com/hardware/graphics-cards/generations-of-amd-radeon-gpus-have-a-potentially-nasty-vbios-vulnerability-but-only-a-handful-of-cards-will-actually-get-a-fix-for-it/">Generations of AMD Radeon GPUs have a potentially nasty vBIOS ...</a></li>

</ul>
</details>

**标签**: `#hardware security`, `#AMD Radeon`, `#firmware`, `#vulnerability disclosure`, `#GPU`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Block 因 Cash App 反洗钱失职将支付近 10 亿美元罚款](https://decrypt.co/385348/jack-dorsey-block-pay-nearly-1-billion-cash-app-money-laundering-failures) ⭐️ 8.0/10

检方称，Cash App 母公司 Block 故意削弱反洗钱管控，多年来让欺诈、人口贩运所得和非法比特币资金流经该应用，Block 将为此支付近 10 亿美元罚款。

rss · Decrypt \(加密市场\) · 12月17日 22:41

**「背景」** 据 TokenPost 报道，Block 此前已因 Cash App 的反洗钱问题向纽约州金融监管机构支付 4000 万美元；此次约 9.64 亿美元为扣除先前和解抵免前的总额，扣除后约为 7.64 亿美元。

**「影响」** 该处罚可能促使其他金融科技和加密支付公司加大反洗钱合规投入，因为监管机构已对大型平台的反洗钱失职开出近 10 亿美元罚单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tokenpost.com/news/regulation/50124">Block Reaches $764 Million DOJ AML Agreement in... | TokenPost</a></li>
<li><a href="https://cfoobserver.com/articles/blocks-764m-doj-settlement-exceeds-third-quarter-profit">Block ’s $764M DOJ Settlement and Compliance... — CFO Observer</a></li>

</ul>
</details>

**标签**: `#fintech regulation`, `#money laundering enforcement`, `#Block/Cash App`, `#crypto compliance`, `#penalties`

---

<a id="item-finance-news-2"></a>
### [美国参议院小组威胁强制传唤英伟达董事会主席，调查 AI 芯片对华出口](https://decrypt.co/385333/senate-panel-threatens-nvidia-board-testify-ai-chip-exports-china) ⭐️ 7.0/10

美国参议院一个小组威胁强制传唤英伟达董事会主席，以及该公司一个月前指派负责监督出口管制的三名董事，以调查受限制的美国 AI 芯片如何流入中国。

rss · Decrypt \(加密市场\) · 12月17日 21:35

**「背景」** 英伟达董事会于 2026 年 11 月新设国家安全与出口管制委员会，由三名独立董事组成，负责监督贸易合规事务。

<details><summary>参考链接</summary>
<ul>
<li>NVIDIA Board Reinstates Jensen Huang as President, CEO and ...</li>
<li>NVIDIA Board of Directors Establishes National Security and Export ...</li>

</ul>
</details>

**标签**: `#Nvidia`, `#export controls`, `#China`, `#semiconductors`, `#congressional oversight`

---

<a id="item-finance-news-3"></a>
### [欧盟通过第 22 轮对俄制裁，扩大至加密支付网络](https://cointelegraph.com/news/eu-22-russia-sanctions-package-crypto-firms?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

欧盟通过了第 22 轮对俄制裁方案，将措施扩大至与 A7 相关的加密支付网络，并禁止与吉尔吉斯斯坦境内的平台进行交易。

rss · Cointelegraph \(加密市场\) · 12月17日 10:51

**「背景」** 欧盟此前已对俄罗斯实施多轮制裁，A7 支付网络也已被列入制裁名单；此次第 22 轮制裁将措施进一步扩大到与该网络相关的加密支付平台，并禁止与吉尔吉斯斯坦的平台进行交易。

**「影响」** 自 2027 年 1 月 7 日起，欧盟将禁止与在吉尔吉斯斯坦设立的加密服务提供商进行交易，这意味着在欧盟运营的加密企业需在合规筛查中排除这些平台，否则可能面临制裁风险。

<details><summary>参考链接</summary>
<ul>
<li>EU extends sanctions for three more years and cuts off Russia&#x27;s financial ...</li>
<li>EU Targets Sports, Crypto, and Ex-Combatants with 22nd ... - Kharon</li>
<li>EU 22nd Russia Sanctions Packages - Chainalysis</li>

</ul>
</details>

**标签**: `#EU sanctions`, `#Russia`, `#crypto regulation`, `#Kyrgyzstan`, `#compliance`

---

<a id="item-finance-news-4"></a>
### [CleanSpark 出售 7,442 枚比特币并获德州 585 兆瓦电网资格](https://www.theblock.co/news/business/2026-12-17-cleanspark-ercot-585-mw-sells-7442-btc-455953) ⭐️ 6.0/10

比特币矿企 CleanSpark 表示，已出售约 7,442 枚比特币，获得约 3.72 亿美元，并取得 ERCOT（德州电力可靠性委员会）对其 Sealy 和 Brazoria 园区合计 585 兆瓦的最终分类认定。

rss · The Block \(加密市场\) · 12月17日 16:01

**「背景」** CleanSpark 表示，自 2026 年 9 月 30 日以来已出售约 7,442 枚比特币，获得约 3.72 亿美元总收入；同时，其位于得克萨斯州 Sealy 和 Brazoria 的园区共 585 兆瓦电力容量获得 ERCOT 最终 Base Load 分类，预计分别于 2027 年年中和 2027 年年底首次通电。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://investors.cleanspark.com/news/news-details/2026/CleanSpark-Announces-Key-Texas-Power-Milestone-and-Strategic-Monetization-of-Bitcoin/default.aspx">CleanSpark, Inc. - CleanSpark Announces Key Texas Power ...</a></li>
<li><a href="https://www.gate.com/news/detail/cleanspark-sells-7442-btc-secures-585-mw-ercot-power-in-texas-26339028">CleanSpark Sells 7,442 BTC, Secures 585 MW ERCOT Power in ...</a></li>

</ul>
</details>

**标签**: `#CleanSpark`, `#Bitcoin mining`, `#ERCOT`, `#Texas energy`, `#Corporate treasury`

---

<a id="item-finance-news-5"></a>
### [KuCoin Global 拟挑战欧盟交易禁令，要求受影响用户 1 月 7 日前提现](https://www.theblock.co/news/regulation/2026-12-17-kucoin-global-challenge-eu-transaction-ban-russia-sanctions-urges-users-withdraw-funds-455938) ⭐️ 6.0/10

KuCoin Global 表示将挑战一项与俄罗斯制裁相关的欧盟交易禁令，并已通知受影响用户在 1 月 7 日前提取资金。

rss · The Block \(加密市场\) · 12月17日 15:17

**「背景」** 欧盟理事会此前通过了最新一轮对俄制裁方案，其中包含禁止与 KuCoin Global 进行交易的措施；KuCoin 否认相关指控，并表示将对该禁令提出挑战。

**「影响」** 受该禁令影响的 KuCoin 用户需在 2027 年 1 月 7 日前提取资金；据 Finance Magnates 报道，与欧洲交易所、支付渠道和金融机构的交易也可能受到限制。

<details><summary>参考链接</summary>
<ul>
<li>KuCoin Global to fight EU transaction ban in new Russia sanctions package</li>
<li>KuCoin to challenge EU transaction ban under Russia sanctions</li>
<li><a href="https://www.financemagnates.com/cryptocurrency/kucoin-rejects-russia-sanctions-allegations-plans-eu-legal-challenge/">KuCoin &quot;Rejects&quot; Russia Sanctions Allegations, Plans EU Legal...</a></li>

</ul>
</details>

**标签**: `#crypto exchanges`, `#EU sanctions`, `#regulation`, `#Russia sanctions`, `#KuCoin`

---

<a id="item-finance-news-6"></a>
### [内布拉斯加州起诉 Crypto.com 与 Underdog 预测市场](https://www.theblock.co/news/regulation/2026-12-17-nebraska-sues-crypto-com-underdog-prediction-markets-455872) ⭐️ 6.0/10

内布拉斯加州已对 Crypto.com 运营的 OG.com 和 Underdog 提起诉讼，请求法院颁布禁令，停止该州所称的非法在线体育博彩。

rss · The Block \(加密市场\) · 12月17日 05:09

**「背景」** 内布拉斯加州总检察长迈克·希尔格斯（Mike Hilgers）对 Crypto.com 运营的 OG.com 和 Underdog 提起诉讼，寻求禁令以制止该州所称的非法在线体育博彩。

**「影响」** 若法院批准禁令，内布拉斯加州居民将无法通过 OG.com 和 Underdog 参与体育、选举及娱乐类事件合约交易；这两家运营商也可能面临临时或永久停止相关业务的限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://t.me/heartysender/379742">Закрепи.sender – Telegram</a></li>
<li><a href="https://www.crypto-reporter.com/news/nebraska-sues-crypto-coms-og-com-and-underdog-over-sports-prediction-contracts-134548/">Nebraska sues Crypto.com’s OG.com and Underdog over sports ...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#sports betting`, `#regulation`, `#Crypto.com`, `#state enforcement`

---

<a id="item-finance-news-7"></a>
### [SEC 工作人员称向无许可池出借非证券加密资产不构成证券交易](https://decrypt.co/385310/sec-just-blessed-defi-lending-without-writing-rule) ⭐️ 6.0/10

美国证券交易委员会（SEC）公司融资部发布工作人员声明，称将非证券类加密资产出借至无许可池不构成证券交易。该声明属于一系列重塑加密监管的工作人员备忘录之一，但不具约束力。

rss · Decrypt \(加密市场\) · 12月17日 18:46

**「背景」** 美国证券交易委员会（SEC）公司融资部此前已发布多份不具约束力的工作人员备忘录，逐步调整加密资产监管口径；本次声明针对通过智能合约以无需许可方式汇集并出借非证券类加密资产的借贷池，并称在无人或实体能实质影响出借人收益的前提下，此类活动不构成证券交易。

**「影响」** 该声明不具约束力，且适用范围有限，因此对 DeFi 借贷参与者的实际影响仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://genfinity.io/2026/12/17/sec-staff-defi-lending-pools-no-securities-registration/">SEC Staff Says DeFi Lending Pools Need No Registration... - Genfinity</a></li>
<li><a href="https://www.sec.gov/newsroom/speeches-statements/corpfin-statement-onchain-lending-pools-121626">SEC .gov | Statement on Onchain Lending Pools</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-16-sec-clarifies-certain-lending-pools-fall-outside-securities-registration-requirements-455866">SEC clarifies certain lending pools fall outside securities ... | The Block</a></li>
<li>SEC Staff: Onchain Lending Pools Aren&#x27;t Securities - Cogent Law</li>

</ul>
</details>

**标签**: `#SEC regulation`, `#DeFi lending`, `#crypto policy`, `#securities law`

---

<a id="item-finance-news-8"></a>
### [俄罗斯与巴西推进加密货币监管补缺](https://cointelegraph.com/news/russia-brazil-move-close-gaps-crypto-regulation?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

俄罗斯议员批准了一项稳定币税收豁免，巴西参议院则通过了一项法案，旨在保护客户的加密资产不被企业债权人追索。

rss · Cointelegraph \(加密市场\) · 12月17日 18:45

**「背景」** 巴西参议院通过的这项法案仍需总统卢拉签署才能生效，其目的是在加密服务商破产时，将客户资金和加密资产排除在服务商自身的破产财产之外（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptonewsmag.com/news/brazil-crypto-customer-funds-bill">Brazil Senate passes crypto customer asset bill | Crypto News</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#Russia`, `#Brazil`, `#stablecoins`, `#policy`

---

<a id="item-finance-news-9"></a>
### [币安公布抗量子升级计划，承诺投入 1000 万美元](https://www.theblock.co/news/business/2026-12-17-binance-post-quantum-plan-infrastructure-upgrades-wallet-migration-10m-funding-456008) ⭐️ 5.0/10

币安宣布，将在 2027 年初前完成抗量子计算的基础设施升级和冷钱包安全升级，并承诺投入 1000 万美元。

rss · The Block \(加密市场\) · 12月17日 19:08

**「背景」** 币安此前于 2026 年 12 月 5 日宣布设立“后量子支持计划”，初始承诺投入不少于 1000 万美元，后续资金将视各领域进展评估。

**「影响」** 币安表示，冷钱包升级期间可能在其自有冷钱包之间产生大额链上转账，平台会代为处理用户存放在交易所的资产，因此相关用户可能看到大额转账记录，但无需自行操作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.binance.com/en/support/announcement/detail/b22b2ee7892c40daa7033f7c9298955a">Advancing Security Together: Binance’s Initial Post-Quantum ...</a></li>
<li><a href="https://crypto.news/binance-post-quantum-plan/">Binance lays out a $10M quantum plan. Here’s what changes for users</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#Binance`, `#cybersecurity`, `#quantum computing`, `#exchange infrastructure`

---

<a id="item-finance-news-10"></a>
### [美国证监会官员提出代币化证券两年计划](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-17-bitcoin-fell-32-tokenized-assets-grew-65-455688) ⭐️ 5.0/10

美国证监会交易与市场部主管杰米·塞尔韦在 12 月 9 日的一场政策峰会上表示，该部门已制定一项为期两年的代币化证券工作计划，重点覆盖市场的两个部分，并主张建立相应框架。

rss · The Block \(加密市场\) · 12月17日 17:00

**「背景」** 美国证券交易委员会（SEC）交易与市场部主管杰米·塞尔韦（Jamie Selway）在 12 月 9 日的区块链协会活动上表示，该部门计划在未来两年内将代币化资产纳入证券市场，工作重点包括钱包框架以及修订《另类交易系统规则》（Regulation ATS）和“交易所”定义。

**「影响」** 若该两年计划最终形成正式规则，代币化证券的发行与交易可能获得更明确的监管路径，相关发行方和交易平台将直接受影响；但现有内容未说明规则范围或时间表，具体影响尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sec.gov/newsroom/speeches-statements/selway-remarks-blockchain-association-120926">SEC.gov | Clear Eyes, Full Hearts, Ambitious Agenda</a></li>
<li><a href="https://www.tokencrib.org/news/2026-12-10-sec-selway-five-tokenization-priorities-wallets-reg-ats">SEC Trading Chief Sets Out Five Tokenization Priorities ...</a></li>

</ul>
</details>

**标签**: `#SEC regulation`, `#tokenization`, `#digital assets`, `#Bitcoin`, `#securities markets`

---

<a id="item-finance-news-11"></a>
### [Kraken 母公司 Payward 推出 xPO，将非上市公司股份代币化](https://www.theblock.co/news/business/2026-12-17-kraken-payward-xpo-tokenized-private-company-shares-455937) ⭐️ 5.0/10

加密货币交易所 Kraken 的母公司 Payward 宣布推出 xPO 平台，发行与私人公司股份 1:1 对应的代币，首批三款产品计划于 2027 年 1 月上线。

rss · The Block \(加密市场\) · 12月17日 15:09

**「背景」** xPO 沿用了 Kraken 此前推出 xStocks 的框架，后者是把股票表示为区块链上的数字代币；此次则把这一模式延伸到非上市公司股权。

**「影响」** 若该平台按计划在 2027 年 1 月推出首批产品，全球投资者将可通过代币间接持有未上市公司的股份，而无需等待公司上市；但公告未披露发行方、规模或监管安排，实际影响仍待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.kraken.com/news/introducing-xpos">Introducing xPO: a new way to access private markets</a></li>
<li><a href="https://www.coindesk.com/tokenization/2026/12/16/kraken-parent-wants-to-help-private-companies-raise-money-through-tokenization-without-going-public">Kraken parent Payward debuts xPO platform for tokenized ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/krakens-parent-unveils-way-buy-170605303.html?fr=sycsrp_catchall">Kraken&#x27;s Parent Unveils New Way to Buy Into Private Companies ...</a></li>

</ul>
</details>

**标签**: `#crypto`, `#tokenization`, `#private markets`, `#Kraken`, `#product launch`

---

<a id="item-finance-news-12"></a>
### [Kraken 母公司 Payward 将 88 只港股代币化，计划进军韩国](https://www.theblock.co/news/web3/2026-12-17-kraken-payward-hong-kong-equities-xstocks-455896) ⭐️ 5.0/10

Kraken 母公司 Payward 通过 xStocks 将 88 只香港上市股票代币化，并计划在进一步代币化更多港股后，扩展至韩国及其他亚太市场。

rss · The Block \(加密市场\) · 12月17日 09:56

**「背景」** xStocks 是 Payward 开发的代币化股票框架，此次通过 Payward Services 与金融科技公司 GTN 的合作，首次大规模进入亚洲资本市场。此前在 2026 年 7 月，Payward 已宣布将 xStocks 从美国市场扩展至香港、英国和韩国等地的股票。

**「影响」** 目前这些代币化股票的交易仅限香港市场交易时段，因此香港上市公司的投资者和交易者暂时只能在港股开盘时通过 Kraken 买卖相关代币，尚不能实现全天候交易。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.payward.com/press-release/xstocks-hong-kong-equities">Press release | xStocks Expands into Asian Capital Markets ...</a></li>
<li><a href="https://www.coindesk.com/business/2026/07/22/kraken-parent-expands-tokenized-stocks-to-hong-kong-uk-and-south-korea-equities">Kraken parent expands tokenized stocks to Hong Kong, UK and ...</a></li>
<li><a href="https://blockboard.net/story/xstocks-tokenizes-88-hong-kong-listed-shares-with-south-korea-next">Kraken&#x27;s xStocks launches tokens for 88 Hong Kong -listed shares</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#crypto exchanges`, `#Hong Kong equities`, `#Kraken`, `#Asia-Pacific markets`

---

<a id="item-finance-news-13"></a>
### [巴西 Mercado Bitcoin 在遭黑客攻击六周后恢复加密货币提现](https://decrypt.co/385319/brazil-mercado-bitcoin-reopens-crypto-withdrawals-six-weeks-after-hack) ⭐️ 5.0/10

巴西加密货币交易所 Mercado Bitcoin 在遭黑客攻击六周后恢复了加密货币提现，目前 220 种货币中有 188 种可不受限制地提现，包括比特币、以太坊和 USDT。

rss · Decrypt \(加密市场\) · 12月17日 20:05

**「背景」** Mercado Bitcoin 于 2026 年 11 月 2 日检测到系统安全事件后暂停了加密货币充值和提现，安全公司当时估计损失至少 4000 万美元，涉及至少 10 条区块链。

**「影响」** 此次恢复提币主要影响该交易所的用户：此前黑客事件后，交易所承诺承担约 4000 万美元损失、客户不受损失（据 CoinDesk 报道），但仍有 32 种货币未解除限制，持有这些资产的用户暂时无法提走。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crypto.news/brazils-mercado-bitcoin-reports-security-incident-freezes-withdrawals/">Brazil’s Mercado Bitcoin reports security incident, freezes ...</a></li>
<li><a href="https://www.coindesk.com/business/2026/11/02/brazil-s-mercado-bitcoin-halts-withdrawals-after-usd40-million-drained-across-10-chains">Mercado bitcoin hit by $40 million hack across 10 blockchains</a></li>
<li><a href="https://www.coindesk.com/business/2026/11/03/mercado-bitcoin-pledges-to-cover-all-user-losses-after-near-usd40-million-hack">Mercado Bitcoin pledges to cover all user losses after near ...</a></li>

</ul>
</details>

**标签**: `#crypto exchange`, `#cybersecurity`, `#Brazil`, `#withdrawals`, `#digital assets`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [CCCL 新增灵活浮点精度类型与精度分析工具](https://developer.nvidia.com/blog/flexible-floating-point-precision-and-analysis-in-cccl/) ⭐️ 6.0/10

rss · NVIDIA CUDA Technical Blog · 12月17日 17:39

**「背景」** 选择浮点精度需要在数值准确性与性能之间权衡：FP32 可能精度不足，原生 FP64 又可能限制性能，而某些计算还需要比 double 更高的精度。CCCL 为此提供了 float-float、double-double 和基于整数的 FP64 仿真，以及帮助评估所需精度的分析工具。

**「方案」** 这些能力均为仅头文件实现，可在主机与设备代码中使用，位于 cuda:: 命名空间，并已出现在 CCCL 的 GitHub 主分支。float-float 用两个 FP32 值表示一个数，提供约 14 位十进制精度并沿用 FP32 范围；作者称在 RTX PRO 6000 Blackwell 上，适合的 FP64 密集负载可获得约 2x–5x 加速，cuEST 的 VV10 能量计算端到端加速为 4.5x。基于整数的 FP64 仿真把运算转移到整数单元，在原生 FP64 单元繁忙时可能有用；同一 GPU 上的 Black-Scholes 基准中，仿真算术比原生 FP64 提升 26%，但数学函数仍使用原生 double。double-double 用两个 FP64 值提供约 31 位十进制精度，在 FP64 范围足够时，其成本可能低于软件 FP128，具体取决于 GPU。这些类型支持算术运算符，并可通过别名选择精度级别：float-float 和 double-double 默认中等精度，打包 FP64 仿真默认高精度，以保留 FP64 的范围、精度和 IEEE 754 行为。若不确定选型，cuda::fp\_custom 可独立调整有效数字精度和指数范围并与应用误差容限比较，cuda::fpmp2\_stat 则在不改变结果的前提下记录运算次数、数值范围和数值事件；两者可通过 -DCCCL\_ENABLE\_FPTOOL 全局启用。作者建议先用代表性输入检查准确性，再在不带插桩的情况下对计算路径做基准测试。

**「启示」** 作者的核心主张是：浮点精度不必在 FP32 与 FP64 之间二选一，而可以按计算需求选择更合适的表示，并用分析工具验证精度与性能。由于文中加速数据缺少方法说明，且特殊值处理和精度级别等权衡只被简要提及，实际采用前仍应在目标 GPU 上验证结果并做基准测试。

**标签**: `#floating-point`, `#CUDA`, `#numerical-precision`, `#performance-optimization`, `#CCCL`

---

<a id="item-tech-blog-2"></a>
### [互联网没有变糟，只是你老了](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月18日 00:00

**「背景」** Randall Munroe 的漫画《Internet Friends》引发了一波对 2005 年前互联网的怀旧：那时人们泡在论坛和 IRC 里，靠闲聊结识陌生人，社区新鲜而令人兴奋。作者 Sean Goedecke 认为，这种怀念其实错认了对象。

**「方案」** 作者以自己在 2000 年代论坛中的成长经历为例：当时网速慢、以文字为主，讨论散落在上百页的长帖里，必须持续关注才不会错过内部笑话，而内部笑话正是那个时代的“货币”，是融入文化的证明，无法靠伪装获得。但他指出，对新奇事物的兴奋、投入小众社区的大量空闲时间、对冷门梗的痴迷，本质上都是青少年的特征，而非“旧互联网”的特征。人们怀念的叙事无非是“我认识了第一个女朋友”“我交到了至今仍亲密的朋友”“我的思想被打开了”，这些都是正常的成长体验；每一代人只是换了载体——从 phpBB 和 IRC，到 Reddit 和 YouTube，再到 Discord 和 Twitch。他还提醒，怀旧会美化过去：旧互联网充斥着厌女与“网上没有女孩”这类自我实现的预言，小众社区是蔑视文化的温床，守门机制虽维持了小众性，却把被挡在门外的人直接牺牲掉。如果真想要那种匿名、有内部笑话、靠守门维持的社区，4chan 自 2003 年起基本没变，但多数人并不想要，因为它伴随倒退的文化氛围和更差的讨论质量。作者认为，如今通过 Discord、小型 subreddit、Bluesky 等发现小众社区比以往更容易，他自己参与变少只是因为兴趣转移，而非门槛变高。

**「启示」** 作者的核心结论是：人们怀念的不是旧互联网，而是作为青少年第一次体验一切的感觉；要重获那种感受，需要培养孩童般的好奇心，而不是去搭建一个 PGP 签名、密码学可信的社交平台。

**标签**: `#internet culture`, `#nostalgia`, `#online communities`, `#opinion essay`, `#social media`

---