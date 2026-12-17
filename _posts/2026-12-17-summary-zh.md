---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 145 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Oracle 修复潜伏 24 年的 XML DB 远程代码执行漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [llama.cpp v1.2.0 发布：MoE 缓存优化、服务模式与内置 MCP](#item-tech-news-2) ⭐️ 8.0/10
3. [iOS 相机权限绕过：点“不允许”后应用仍可访问相机](#item-tech-news-3) ⭐️ 8.0/10
4. [吉林大学两团队独立观测到 270K 以上超导转变](#item-tech-news-4) ⭐️ 8.0/10
5. [llama.cpp b13391 为 Vulkan 后端加入 IQ1/IQ2 整数点积路径](#item-tech-news-5) ⭐️ 7.0/10
6. [加拿大通过 C-22 法案，Windscribe 宣布退出](#item-tech-news-6) ⭐️ 7.0/10
7. [fast.ai 文章：AI 或削弱问题发现能力](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 发布 Gemini Live 1 与 Live Duplex 1 语音模型](#item-tech-news-8) ⭐️ 7.0/10
9. [Google 推出网络安全模型 Gemini Titanium，仅限获批合作伙伴](#item-tech-news-9) ⭐️ 7.0/10
10. [美国四州总检察长起诉多家 AI 公司，寻求强制独立安全监管](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [荷兰参议院通过税改，直接持有加密货币仍将按未实现收益征税](#item-finance-news-1) ⭐️ 6.0/10
2. [SEC 称部分借贷池无需证券注册](#item-finance-news-2) ⭐️ 6.0/10
3. [Robinhood 申请美国国家信托银行牌照以提供加密资产托管](#item-finance-news-3) ⭐️ 6.0/10
4. [Coinbase 在 Base 网络推出追踪 11 只贝莱德 iShares ETF 的代币](#item-finance-news-4) ⭐️ 5.0/10
5. [比特币亏损供应占比创 11 年新高，参议员加强对 WLFI 银行牌照的审查](#item-finance-news-5) ⭐️ 5.0/10
6. [Anthropic 拒绝向英国议员提供完整 AI 安全报告](#item-finance-news-6) ⭐️ 5.0/10
7. [美司法部紧急通信系统据报遭 AI 辅助黑客攻击](#item-finance-news-7) ⭐️ 5.0/10
8. [大宗商品市场对全天候交易意见分歧，加密平台份额上升](#item-finance-news-8) ⭐️ 4.0/10
9. [Gemini 拟发行 5000 万美元无担保票据，并提示可能出售比特币](#item-finance-news-9) ⭐️ 4.0/10
10. [以太坊质押退出队列达 152 万 ETH，Figment 称升级或缩短等待时间](#item-finance-news-10) ⭐️ 4.0/10
11. [CryptoQuant：比特币量子风险敞口供应减少 91.9 万枚](#item-finance-news-11) ⭐️ 4.0/10
12. [稳定币供应量降至 2025 年以来最低水平](#item-finance-news-12) ⭐️ 4.0/10
13. [Initia 再遭 350 万美元漏洞攻击，两个月内第三次](#item-finance-news-13) ⭐️ 4.0/10

**科技博客**
1. [Mac 备份实用清单：避开云占位符与恢复盲区](#item-tech-blog-1) ⭐️ 5.0/10
2. [酒吧扫描驾照背后的数据留存与泄露风险](#item-tech-blog-2) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Oracle 修复潜伏 24 年的 XML DB 远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle 在 12 月关键补丁更新中修复了 CVE-2026-127507（代号 Oracle24Shell），CVSS 评分 9.8。该漏洞位于 Oracle XML DB 组件，解析 HTTP 认证头时因整数下溢引发越界写，攻击者无需账号即可通过网络在服务器上执行系统命令；除常规 Web 接口外，也可经默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本为 19.3 至 19.32、21.3 至 21.24 及 23.4.0 至 23.26.3（含 Free 版），19c 与 23ai 需分别升至 19.33 和 23.26.4 及以上，21c 需安装 12 月补丁。目前暂未发现明确在野利用，但已有技术分析与第三方利用代码流出。

telegram · zaihuapd · 12月16日 16:25

**「背景」** 该漏洞位于 Oracle XML DB 组件，根因是解析 HTTP 认证头时发生整数下溢，进而造成越界写。除常规 Web 接口外，它还能通过默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。

**「影响与应对」** 管理员应尽快升级到受支持版本，并收紧 1521 端口的访问范围。已停止支持的老旧版本（如 9.2、10.2 等）同样存在同源底层缺陷，但触发路径与完整利用链偏移因版本而异，官方不再提供常规补丁，只能升级或严格限制网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre-Authentication RCE in Oracle ...</a></li>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24 Shell Database Flaw Lets Attackers Run Server...</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#oracle-database`, `#remote-code-execution`, `#patching`, `#network-security`

---

<a id="item-tech-news-2"></a>
### [llama.cpp v1.2.0 发布：MoE 缓存优化、服务模式与内置 MCP](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) ⭐️ 8.0/10

llama.cpp v1.2.0 新增 clef-2、Cohere Transcribe 2.0、NVIDIA Nemotron 3.5 Decision 8B BF16 和 Spark 2.5 的 DSpark 草稿支持，并将 Kolibri 更名为 Bienenelfe（仍接受 LLM\_ARCH\_KOLIBRI1）。MoE 缓存扩展了图内专家查找、流水线直接 I/O、解码时复用预填充暂存空间，以及支持非主机内存的 CPU 缓冲区专家；草稿上下文现在可与目标模型共享计算缓冲区。llama-server 新增基于 .sock 控制端点的服务模式、llama service 命令和 /service/\* 路由，并加入 --no-chat-input-special 与 /models/unload?wait=1；多模态图像解码迁移到 Wuffs，Llama Chat 重做界面并将 MCP 作为内置扩展。该版本同时更新 ggml 至 v1.3.0，并包含多项 API 行为变更。

github · github-actions\[bot\] · 12月16日 10:52

**「背景」** llama.cpp 是广泛使用的开源大模型推理框架，llama-server 提供兼容 OpenAI 等接口的本地服务，Llama Chat 是其浏览器聊天界面。此前 MoE 缓存主要依赖主机内存与显式数据搬运，草稿模型与目标模型也各自持有计算缓冲区；本次发布将这些路径改为更紧密的图内与内存复用设计，并把 MCP 工具调用从可选代理模式转为服务端内置能力。

**「影响」** 使用 llama-server 的部署方需要留意兼容性变化：--ui-agent 已被弃用并忽略，浏览器工具和 MCP 现在可在任意 llama-server 上工作；/embeddings 与 /v1/embeddings 会拒绝 RANK 池化，llama\_detokenize\(\) 在结果溢出 int32\_t 时返回 INT32\_MIN，批大小超过 n\_batch 或 n\_ubatch 时改为返回错误而非中止进程。依赖旧行为或旧启动参数的脚本与客户端应据此调整。

**标签**: `#llama.cpp`, `#LLM inference`, `#open source`, `#MoE optimization`, `#MCP`

---

<a id="item-tech-news-3"></a>
### [iOS 相机权限绕过：点“不允许”后应用仍可访问相机](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一篇技术文章记录了 iOS 相机权限绕过漏洞 CVE-2026-86990：用户点击“不允许”后，应用仍能访问相机。文章指出 Apple 已在 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 以及 visionOS 27.2 中修复该问题。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 该漏洞被编号为 CVE-2026-86990，公开漏洞记录将其描述为恶意应用可在未获用户许可的情况下访问摄像头，影响 iOS、iPadOS、macOS 和 visionOS。苹果已在 2026 年 10 月 26 日发布的 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 以及 visionOS 27.2 中修复该问题。

**「影响」** 运行受影响版本的用户应升级到上述修复版本，以恢复“不允许”对相机访问的实际约束。

**「社区讨论」** 有评论者称，在 Apple 的 FaceTime 团队工作时，显示绿色相机指示点的权限由使用相机的应用自身控制，因此具备相应权限的进程可能绕过指示点；另有评论者认为相机指示点并非硬件驱动，并称只有 iPhone 18 和 Duo 强制执行。这些说法属于个人经验或未经证实的观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zima.valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#permissions`, `#vulnerability disclosure`, `#Apple`, `#privacy`

---

<a id="item-tech-news-4"></a>
### [吉林大学两团队独立观测到 270K 以上超导转变](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队在高压下分别独立观测到 270K 及以上的超导转变，两篇论文同期发表于《自然》。刘广韬团队基于马琰铭院士的设计思路与刘寒雨教授的理论预测，制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上超导转变。黄晓丽团队证实立方结构 La-Sc-H 体系在高压下同样实现 270K 及以上超导转变，并通过氢氘同位素替换使转变温度降低约 72K，验证了氢原子振动的关键作用。

telegram · zaihuapd · 12月17日 00:46

**「研究背景」** 此前已有理论工作预测，高压下的笼型富氢化合物 LaSc₂H₂₄ 可能具有高温超导性，为后续实验提供了材料设计依据。此次吉林大学两个团队分别独立在高压下观测到该 La-Sc-H 体系的 270K 及以上超导转变，并通过氢氘同位素替换验证了氢原子振动的关键作用。

**「对研究的意义」** 两项独立结果在十余组样品中重复出现，并辅以同位素替换验证，为后续筛选更高转变温度的富氢超导材料提供了可参照的体系与判据；但相关转变均在高压条件下实现，报道未说明所需压力水平及常压下的可行性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.researchgate.net/publication/381581860_Predicted_hot_superconductivity_in_LaSc2H24_under_pressure">(PDF) Predicted hot superconductivity in LaSc 2 H 24 under pressure</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials science`, `#research`, `#high-pressure physics`, `#Nature`

---

<a id="item-tech-news-5"></a>
### [llama.cpp b13391 为 Vulkan 后端加入 IQ1/IQ2 整数点积路径](https://github.com/ggml-org/llama.cpp/releases/tag/b13391) ⭐️ 7.0/10

llama.cpp 发布 b13391，将 Vulkan 后端的 IQ1/IQ2 量化类型接入整数点积矩阵乘法路径，覆盖 iq2\_s、iq2\_xs、iq2\_xxs、iq1\_s 和 iq1\_m。此前这些类型会回退到使用 fp16 数学的 LUT 解码路径。提交报告在单块 Arc A770M 上，Qwen4-35B-A3B IQ2\_S 的 pp512 从 444 提升到 619 t/s（+38.8%），解码速度不变；单类型 8B 模型的 pp512 提升 138%–165%。test-backend-ops 的 MUL\_MAT 与 MUL\_MAT\_ID 通过，困惑度与 CPU 参考相差在 1% 以内。

github · github-actions\[bot\] · 12月16日 23:05

**「背景」** Vulkan 后端此前只为传统量化、K 系列量化以及 iq3\_s、iq4\_nl、iq4\_xs 构建 mul\_mmq，因此 IQ1/IQ2 类型无法进入整数点积路径。本次新增按每块 32 个值、int8 数值组织的 block\_a\_cache 分块与网格解码，并把块缩放因子留给 int32 累加器处理；iq2\_s、iq2\_xs 和 iq1\_m 每块带两个缩放因子，使用两项点积形式，iq2\_xxs 和 iq1\_s 保留单项形式。

**「影响」** 使用 Vulkan 后端运行 IQ1/IQ2 量化模型的用户可在提示处理阶段获得提速，但提交中的测量仅来自单块 Arc A770M，且解码速度未变。提交还说明 iq1\_m 的缩放因子组装必须使用 32 位 ALU，因为 u16vec4 移位在该驱动上异常缓慢；同时发现 dequant\_funcs.glsl 中 DATA\_A\_IQ1\_M::dequantize4\(\) 遗漏了 fp16 的 d 因子，新 MMQ 解码使用完整公式，旧辅助函数未改动。

**标签**: `#llama.cpp`, `#Vulkan`, `#quantization`, `#LLM inference`, `#GPU kernels`

---

<a id="item-tech-news-6"></a>
### [加拿大通过 C-22 法案，Windscribe 宣布退出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Hacker News 讨论称，加拿大已通过 Bill C-22。据加拿大公民自由协会（CCLA）的说法，该法案允许政府在没有司法授权的情况下，秘密命令任何数字服务在其产品中构建监控工具，并可要求追踪用户位置、交互对象和应用使用情况，最长保留 6 个月。加拿大 VPN 服务商 Windscribe 宣布不遵守该要求并撤出加拿大。上述内容来自论坛帖及其引用的 CCLA 和 Windscribe 材料，部分说法尚未经独立核实。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** Windscribe 是一家在加拿大运营近 11 年的 VPN 服务商，其官方博客称，C-22 成为法律后继续留在加拿大将意味着削弱用户依赖的隐私保护，因此决定迁出总部，但表示 VPN 服务和无日志政策预计保持不变。此前该公司 CEO 曾表示，若法案未经修改通过，公司可能离开加拿大。

**「对加拿大数字服务商的影响」** 据帖子所述，Bill C-22 可要求数字服务商在无司法授权的情况下秘密构建监控与定位追踪能力，并可能被要求保存相关数据最长 6 个月。VPN 服务商 Windscribe 已宣布不遵守该法案并撤出加拿大，说明合规义务可能直接导致服务退出或功能受限；依赖此类服务的加拿大用户需关注其可用性变化。

**「社区讨论」** Windscribe 的 Yegor 在评论中表示，C-22 于今年 3 月提交，在众议院和参议院审议期间几乎没有引起媒体和公众关注，直到为时已晚。有评论者以 Salt Typhoon 入侵美国电信运营商为例，认为法律强制构建的监听接入本身就是攻击面；也有人指出，法案中最严厉的部分可能面临《权利与自由宪章》第 8 条关于不合理搜查或扣押的挑战。另有评论者表示已联系议员但未获回复，并担心 Signal 若退出加拿大将缺乏替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://www.iphoneincanada.ca/2026/12/16/windscribe-vpn-leaving-canada-bill-c22/">Windscribe VPN Is Leaving Canada Over Carney’s Spy Bill</a></li>
<li><a href="https://findcheapvpns.com/guides/windscribe-could-leave-canada-bill-c22/">Windscribe May Leave Canada Over Bill C-22: What Next?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and... | Hacker News</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#policy`, `#security`, `#canada`

---

<a id="item-tech-news-7"></a>
### [fast.ai 文章：AI 或削弱问题发现能力](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 发表的一篇评论文章认为，当前 AI 模型擅长在问题定义清晰、约束明确时给出解决方案，但这种能力可能削弱数十年设计研究强调的“问题发现”技能——即花时间探索、重构和重新定义问题本身。文章援引设计研究中的学生实验：一组学生快速选定对象并开始绘制，另一组则用大量时间反复更换对象、排列和材料，甚至推倒重来。作者据此主张，AI 的构建与使用方式忽视了这类研究，而非证明其无效。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** fast.ai 的这篇文章以生物学、艺术和工业设计中的问题解决研究为参照，指出这些领域发现“寻找问题”往往比求解更难，并强调问题空间与解决方案空间会共同演化。文章据此质疑当前 AI 的发展路径：现有模型擅长在问题已被清晰定义、约束明确时给出答案，却未必具备发现问题的能力。

**「对使用者的影响」** 对工程师和 AI 使用者而言，文章提示不应把“识别正确问题”完全交给模型：评论者指出，若接受问题定义仍需由人完成，AI 凭借广泛背景知识仍可用于检验假设和验证概念。

**「社区讨论」** 有评论者认为标题与正文相反，文章实际是在说 AI 忽视了这些研究，而非 AI 推翻了它们；也有人指出，当前模型从很少的初始方向出发就能解决相当有挑战的软件问题，这种来回交互类似与同事协作。另有评论者强调，若假设 AI 应完全独立完成一切，它目前确实不擅长识别正确的问题，但仍需要人的引导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem-solving`, `#software engineering`, `#research`, `#industry commentary`

---

<a id="item-tech-news-8"></a>
### [Google 发布 Gemini Live 1 与 Live Duplex 1 语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出 Gemini Live 1 和 Gemini Live Duplex 1 两款语音代理模型，均可在 AI Studio 中试用。其中 Gemini Live Duplex 1 面向原型验证，可通过 Live Interactions API 以 WebRTC 和 WebSocket 接入，并支持异步工具调用与 Google Search grounding；Gemini Live 1 则面向生产环境语音代理，可通过 AI Studio 和 Gemini API 使用。Google 同时提供了开发者文档、模型对比指南和定价信息。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Google 将 Gemini Live Duplex 1 定位为 Live Interactions API 上的全双工音视频模型，可同时听、看、说；Gemini Live 1 则面向生产环境语音代理，在 Gemini 应用移动端推出。两者均通过 Google AI Studio 和 Gemini API 提供，Duplex 1 支持 WebRTC/WebSocket、异步工具调用与 Google Search grounding。

**「社区反馈」** 有用户报告在 AI Studio 中试用 Gemini Live Duplex 1 时，几分钟后音频开始滞后，屏幕文字转录却保持最新，导致听到的内容落后于读到的内容；该用户希望这是 AI Studio 的界面问题而非模型本身的问题。另有用户称，使用麦克风和扬声器而不戴耳机时，Gemini Live 1 会与自己的声音形成反馈循环，并指出模型虽能识别问题，却无法隔离自身语音。也有用户表示简单试用后体验尚可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://www.talkandroid.com/541090-gemini-live-1-gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 Arrive From Google</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#voice agents`, `#realtime APIs`, `#Google AI`, `#WebRTC`

---

<a id="item-tech-news-9"></a>
### [Google 推出网络安全模型 Gemini Titanium，仅限获批合作伙伴](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 宣布推出前沿网络安全模型 Gemini Titanium，称其在网络防御方面具备业界领先性能。该模型通过 Fairwind Program 新增的 Fairwind Beacon 层级，向经过额外审查的获批合作伙伴开放，并已开始在部分内部团队部署，同时与 Wiz、Mandiant 及 Google 安全运营团队开展测试。Google 表示，早期测试中五组安全研究人员在 48 小时内用它发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** Gemini Titanium 属于 Google DeepMind 的 Fairwind 计划。该计划此前已提供 Neon、Carbon、Argon 等网络安全专用 Gemini 模型，面向防御与修复，并对双用途渗透测试和红队测试提供基础支持。此次 Titanium 通过新增的 Fairwind Beacon 层级开放，该层级要求合作伙伴经过额外审查。

**「影响」** 由于 Titanium 仅通过额外审查的 Fairwind Beacon 层级向获批合作伙伴开放，未获准入的中小团队和独立开发者无法直接使用该模型，只能依赖可公开访问的通用模型或等待准入渠道。

**「社区讨论」** 有评论者质疑 Google 将逆向工程视为比渗透测试更危险，认为快速解码恶意脚本和可执行文件对防御者至关重要，并怀疑营销页面可能存在表述偏差。另有评论者担心这类网络安全模型普遍采用申请与审查门槛，使非企业开发者难以跟进，并追问小型初创团队是否应关注此类发布、能否改用最强的通用模型做 AI 审计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program : Gemini Cyber Models ... — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**标签**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model access`, `#industry news`

---

<a id="item-tech-news-10"></a>
### [美国四州总检察长起诉多家 AI 公司，寻求强制独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉多家 AI 公司，被告包括 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面、智谱。四州指控这些公司竞相开发更先进模型，却未妥善处理既有安全问题，并请求法院强制实施独立安全监管、认定公司须为模型造成的损害担责、保护举报人。四州还申请初步禁令，要求在美国公司证明其系统足够安全之前，禁止其训练或发布前沿模型。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 四州总检察长在罗德岛联邦地区法院提起的诉讼，针对的是多家公司竞相开发更先进模型却未妥善处理既有安全问题的做法。诉状同时点名美国公司与中国公司，并要求法院在相关公司证明系统足够安全前，禁止其训练或发布前沿模型。

**「潜在影响」** 若法院批准初步禁令，相关美国公司在前沿模型训练和发布上可能面临暂停，直到能向法院证明系统安全性；诉讼同时把模型损害责任和举报人保护纳入司法审查范围。目前报道未提供案件细节、法律分析或公司回应，禁令是否获批尚不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>
<li><a href="https://nypost.com/2026/12/16/business/states-suing-openai-anthropic-spacex-meta-over-high-risk-models-breakneck-race-to-the-ai-bottom/">States suing OpenAI , Anthropic , SpaceX , Meta over high-risk models...</a></li>
<li><a href="https://www.nytimes.com/2026/12/16/technology/ai-lawsuit-states-new-mexico.html">States Sue A . I . Companies Over ‘Ultrahazardous Activity’ - The New ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#industry policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [荷兰参议院通过税改，直接持有加密货币仍将按未实现收益征税](https://cointelegraph.com/news/dutch-senate-passes-tax-reform-keeps-crypto-subject-unrealized-gains-tax?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

荷兰参议院通过税改方案，直接持有加密货币的投资者在 2029 年仍需就未实现收益纳税；若要改为只对已实现收益征税，还需另行立法。

rss · Cointelegraph \(加密市场\) · 12月16日 18:17

**「背景」** 未实现收益指资产尚未卖出时的账面增值，按此征税意味着投资者可能在未套现前就产生税负。

**「影响」** 该安排直接影响荷兰直接持有加密货币的个人投资者，其 2029 年的纳税义务取决于账面增值而非实际卖出所得。

**标签**: `#crypto taxation`, `#Netherlands`, `#tax policy`, `#digital assets`, `#regulation`

---

<a id="item-finance-news-2"></a>
### [SEC 称部分借贷池无需证券注册](https://www.theblock.co/news/regulation/2026-12-16-sec-clarifies-certain-lending-pools-fall-outside-securities-registration-requirements-455866) ⭐️ 6.0/10

美国证券交易委员会（SEC）周三发布声明，澄清某些借贷池不属于证券注册要求范围；该声明发布之际，业界正讨论金库（vaults）应如何监管。

rss · The Block \(加密市场\) · 12月16日 22:35

**「背景」** 美国证券交易委员会（SEC）公司融资部于 2026 年 12 月 16 日发布工作人员声明，称某些链上借贷池的活动不涉及证券，因此无需向该机构注册（tool-1-3）。据行业报道，符合条件的借贷池参与者无需就相关交易向 SEC 注册或申请注册豁免（tool-1-1）。

**「影响」** 该声明为非约束性指引，且未点名 Aave 或 Morpho；若治理机制可调整参数或开启费用开关，相关协议仍可能需单独评估，因此去中心化借贷协议能否适用这一豁免尚不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/sec-crypto-lending-pools-not-securities/">SEC staff says qualifying DeFi lending pools do not ...</a></li>
<li><a href="https://coinalertnews.com/news/2026/12/16/sec-defi-lending-pool-rules">SEC Clarifies DeFi Lending Pool Rules, Exposing Governance ...</a></li>
<li><a href="https://coinalertnews.com/news/2026/12/16/sec-defi-lending-pool-rules">SEC Clarifies DeFi Lending Pool Rules, Exposing Governance ...</a></li>
<li><a href="https://www.ainvest.com/news/the-sec-drew-a-line-through-defi-lending-it-runs-along-the-fee-switch-2612/">The SEC Drew a Line Through DeFi Lending. It Runs Along the ...</a></li>

</ul>
</details>

**标签**: `#SEC regulation`, `#securities registration`, `#crypto lending`, `#DeFi`, `#policy`

---

<a id="item-finance-news-3"></a>
### [Robinhood 申请美国国家信托银行牌照以提供加密资产托管](https://www.theblock.co/news/regulation/2026-12-16-robinhood-seeks-occ-national-trust-bank-charter-provide-crypto-custody-455856) ⭐️ 6.0/10

Robinhood Markets 已向美国货币监理署（OCC）申请国家信托银行牌照，以提供加密资产托管服务。报道称，Robinhood 是近期继加密交易所 OKX 和支付公司 MoonPay 之后又一家申请该牌照的公司。

rss · The Block \(加密市场\) · 12月16日 19:21

**「背景」** 美国货币监理署（OCC）负责审批全国性银行牌照，近期已有多家加密企业提交类似申请：OKX 于 2026 年 12 月 1 日申请设立全国性信托银行，MoonPay 则于 11 月 17 日提交申请，拟开展数字资产托管和稳定币业务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/okx-national-trust-bank-charter-occ/">OKX applies for a US national trust bank charter</a></li>
<li><a href="https://www.cryptotimes.io/2026/11/20/moonpay-files-occ-application-to-set-up-national-trust-bank/">MoonPay Files OCC Application to Set Up National Trust Bank</a></li>

</ul>
</details>

**标签**: `#crypto custody`, `#banking regulation`, `#OCC charter`, `#Robinhood`, `#fintech`

---

<a id="item-finance-news-4"></a>
### [Coinbase 在 Base 网络推出追踪 11 只贝莱德 iShares ETF 的代币](https://www.theblock.co/news/markets/2026-12-16-coinbase-tokenized-blackrock-ishares-etfs-base-455714) ⭐️ 5.0/10

Coinbase 宣布在 Base 网络上推出追踪 11 只贝莱德 iShares ETF 的代币，其中包括比特币现货 ETF IBIT、标普 500 ETF IVV、半导体 ETF SOXX 和黄金 ETF IAU，面向符合条件的非美国投资者提供 24/7 交易。

rss · The Block \(加密市场\) · 12月16日 13:00

**「背景」** 这些代币由 Coinbase 发行，挂钩的基金覆盖美国国债、黄金和国际股票等资产，使投资者无需通过传统交易时段即可获得相应敞口。

**标签**: `#tokenization`, `#ETFs`, `#Coinbase`, `#BlackRock`, `#crypto markets`

---

<a id="item-finance-news-5"></a>
### [比特币亏损供应占比创 11 年新高，参议员加强对 WLFI 银行牌照的审查](https://www.theblock.co/newsletters/the-daily/2026-12-16-bitcoin-worst-bear-market-since-2015-senators-scrutinize-wlfis-bank-charter-more-crypto-news-455704) ⭐️ 5.0/10

一份加密货币通讯报道称，处于亏损状态的比特币供应占比升至 11 年来的最高水平，同时美国参议员正加大对 World Liberty Financial（WLFI）银行牌照申请的审查力度。

rss · The Block \(加密市场\) · 12月16日 05:40

**「背景」** 据 K33 Research 数据，比特币供应中处于亏损状态的比例升至 60.7%，为 11 年新高，高于 2018-2019 年熊市和 2022 年下跌期间的峰值（tool-1-3）。World Liberty Financial 由特朗普联合创办，于 2026 年 1 月申请美国银行牌照，参议员伊丽莎白·沃伦当时即发表声明表示关注（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cryptobriefing:0f5d917c5094b:0-bitcoin-supply-held-at-a-loss-hits-11-year-high-of-60-7/">Bitcoin supply held at a loss hits 11-year high of 60.7%</a></li>
<li><a href="https://www.banking.senate.gov/newsroom/minority/warren-statement-on-world-liberty-financial-applying-for-a-us-bank-charter/">Warren Statement on World Liberty Financial Applying for a US ...</a></li>

</ul>
</details>

**标签**: `#bitcoin`, `#crypto markets`, `#bank regulation`, `#policy scrutiny`, `#newsletter roundup`

---

<a id="item-finance-news-6"></a>
### [Anthropic 拒绝向英国议员提供完整 AI 安全报告](https://decrypt.co/385254/anthropic-refuses-share-full-ai-safety-report-uk-lawmakers) ⭐️ 5.0/10

Anthropic 拒绝向英国议员提供其完整的人工智能安全报告，即使以保密方式也不提供，转而提出进行私下简报，理由是存在商业和安全风险。

rss · Decrypt \(加密市场\) · 12月16日 19:46

**「背景」** 据 The Decoder 报道，Anthropic 已两次拒绝向英国议会提供 METR 安全报告的未删节版本，并称报告中的删节部分涉及该公司实际进展的最重要发现。

**「影响」** 目前没有证据显示这一拒绝会带来直接的法律或监管后果；英国议员能否通过私下简报获得足够信息，仍有待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://the-decoder.com/anthropic-rejects-uk-parliaments-second-request-for-unredacted-ai-safety-report/">Anthropic rejects UK Parliament&#x27;s second request for ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI regulation`, `#UK policy`, `#Anthropic`, `#corporate disclosure`

---

<a id="item-finance-news-7"></a>
### [美司法部紧急通信系统据报遭 AI 辅助黑客攻击](https://decrypt.co/385250/justice-department-ai-powered-hack-microsoft-flaw) ⭐️ 5.0/10

据报道，美国司法部的紧急通信系统在一次利用微软漏洞的 AI 辅助网络攻击中遭到入侵，这属于一场波及数十个国家政府和企业服务器的更大规模攻击行动的一部分。

rss · Decrypt \(加密市场\) · 12月16日 18:19

**「背景」** 据报道，此次入侵属于一轮利用微软漏洞、借助人工智能辅助的攻击行动的一部分；同一漏洞还被用于另一场波及 56 个国家 532 台服务器的攻击活动。

**「影响」** 报道称此次攻击波及数十个国家的政府和企业服务器，但现有信息未说明美国司法部系统被入侵的具体范围或后果，也未确认攻击者身份。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://decrypt.co/385250/justice-department-ai-powered-hack-microsoft-flaw">US Justice Department Hit by AI-Powered Hackers Exploiting ...</a></li>
<li><a href="https://apnews.com/article/government-agency-cyberattacks-microsoft-ai-exploitation-328dbee8ec8a46c53768edc0348f1936">Cyberattacks target US government agencies with AI-driven ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#US government`, `#Microsoft`, `#AI`, `#data breach`

---

<a id="item-finance-news-8"></a>
### [大宗商品市场对全天候交易意见分歧，加密平台份额上升](https://cointelegraph.com/news/commodity-markets-split-24-trading-crypto-platforms-gain-ground?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

行业参与者警告称，全天候原油期货交易存在风险；与此同时，Hyperliquid 上的原油合约据报月交易量达到 41.5 亿美元。

rss · Cointelegraph \(加密市场\) · 12月16日 21:19

**「背景」** Hyperliquid 的原油合约是永续掉期合约，交易者以加密货币作抵押押注油价，并不持有实物原油（tool-1-3）。此前有报道称，在伊朗局势升级的周末，其 WTI 原油永续合约成交量一度达到 17 亿美元，未平仓合约约 3 亿美元（tool-1-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bitget.com/news/detail/12560605283018">JPMorgan: Hyperliquid crude oil contract weekend trading volume ...</a></li>
<li><a href="https://www.mexc.com/news/897014">Hyperliquid Crude Oil Futures Volume Skyrockets... | MEXC News</a></li>

</ul>
</details>

**标签**: `#commodities`, `#crypto trading`, `#oil futures`, `#market structure`, `#24/7 trading`

---

<a id="item-finance-news-9"></a>
### [Gemini 拟发行 5000 万美元无担保票据，并提示可能出售比特币](https://cointelegraph.com/news/gemini-50m-debt-raise-flags-potential-bitcoin-sales?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

加密货币交易所 Gemini 正寻求发行 5000 万美元无担保票据，用于支持保证金贷款和一般公司用途，同时提示可能出售比特币；该公司股价今年已下跌近 90%。

rss · Cointelegraph \(加密市场\) · 12月16日 18:54

**「背景」** 无担保票据是不以特定资产作抵押的债务工具，其偿付依赖发行方的整体信用；Gemini 此次融资的具体条款和定价尚未披露。

**标签**: `#Gemini`, `#debt financing`, `#crypto exchange`, `#Bitcoin`, `#equity decline`

---

<a id="item-finance-news-10"></a>
### [以太坊质押退出队列达 152 万 ETH，Figment 称升级或缩短等待时间](https://cointelegraph.com/news/ethereum-staking-holds-up-exit-queue-figment?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

以太坊质押退出队列已增至 152 万 ETH；质押服务商 Figment 表示，Glamsterdam 升级有望将退出等待时间从 26 天缩短至约一周。

rss · Cointelegraph \(加密市场\) · 12月16日 13:15

**「背景」** 此前，以太坊的质押排队方向在 10 月还是等待进入，如今已转为等待退出，近 150 万枚 ETH 在排队离开质押（tool-1-2）。开发者计划测试的 Glamsterdam 升级旨在缩短这一退出等待时间（tool-1-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/ethereum-tests-faster-staking-exits-2b-eth-awaits-withdrawal">Ethereum Tests Faster Staking Exits Amid $2B ETH Backlog</a></li>
<li><a href="https://www.coindesk.com/tech/2026/12/13/ethereum-s-25-day-staking-wait-has-flipped-from-getting-in-to-getting-out">ETH news: Ethereum &#x27;s 25-day staking wait has flipped from getting in...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#crypto staking`, `#network upgrades`, `#crypto markets`

---

<a id="item-finance-news-11"></a>
### [CryptoQuant：比特币量子风险敞口供应减少 91.9 万枚](https://www.theblock.co/news/macro/2026-12-16-bitcoin-supply-exposed-to-quantum-risk-drops-cryptoquant-455839) ⭐️ 4.0/10

CryptoQuant 称，被视为暴露于量子风险的比特币供应减少了 919,000 BTC，其中大部分来自 Binance 和 Upbit，这两家交易所将超过 700,000 BTC 转移至公钥隐藏的地址。

rss · The Block \(加密市场\) · 12月16日 18:12

**「背景」** CryptoQuant 称，截至 12 月 13 日，仍有 635 万枚比特币（占总供应量 31.6%）存放在公钥已暴露的地址中，较 12 月 3 日的 36.1%下降；该机构将大部分降幅归因于币安和 Upbit 将超过 70 万枚比特币转入公钥隐藏的地址。

**「影响」** CryptoQuant 称，Binance 和 Upbit 将超过 70 万枚 BTC 转入公钥隐藏的地址，使被其归为“量子风险敞口”的比特币供应减少 91.9 万枚；但该指标只反映地址类型变化，并不代表量子威胁已经缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coinness.com/en/news/1179705">CryptoQuant says 919,000 BTC exposed to quantum computing ...</a></li>
<li><a href="https://www.ainvest.com/news/bitcoins-quantum-exposure-fell-by-919-000-btc-the-hard-part-did-not-move-2612/">Bitcoin&#x27;s Quantum Exposure Fell by 919,000 BTC. The Hard Part ...</a></li>
<li><a href="https://quantum.glassnode.com/">Bitcoin Quantum Risk : 31.6% of Supply Exposed · Glassnode</a></li>
<li><a href="https://www.kriptofoni.com/en/binance-research-bitcoin-quantum-risk-712-million-btc/">Binance Research Releases Bitcoin Quantum ... - Kriptofoni News</a></li>
<li><a href="https://www.tradingview.com/news/cryptobriefing:8462ed3cd094b:0-binance-research-says-35-4-of-bitcoin-supply-has-exposed-public-keys/">Binance Research says 35.4% of Bitcoin supply has exposed public ...</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#crypto custody`, `#quantum risk`, `#on-chain data`, `#exchanges`

---

<a id="item-finance-news-12"></a>
### [稳定币供应量降至 2025 年以来最低水平](https://www.theblock.co/newsletters/data-and-insights/2026-12-16-stablecoin-supply-lowest-level-since-2025-455785) ⭐️ 4.0/10

据报道，稳定币供应量已降至 2025 年以来的最低水平；同期 Hyperliquid 的交易量较前一周下降 56%，至 477 亿美元，而此前一周（11 月 30 日当周）曾超过 1080 亿美元。

rss · The Block \(加密市场\) · 12月16日 16:45

**「背景」** 据 The Block 报道，稳定币总供应量在 12 月 6 日降至 2780 亿美元，为 2025 年 9 月以来最低，较今年 5 月创下的历史高点低约 10%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/newsletters/data-and-insights/2026-12-16-stablecoin-supply-lowest-level-since-2025-455785">Stablecoin Supply Lowest Level Since 2025 - The Block</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#crypto markets`, `#trading volume`, `#Hyperliquid`

---

<a id="item-finance-news-13"></a>
### [Initia 再遭 350 万美元漏洞攻击，两个月内第三次](https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-in-less-two-months-455821) ⭐️ 4.0/10

区块链项目 Initia 遭遇一起 350 万美元的漏洞攻击，这是其自 10 月下旬以来的第三次攻击，累计损失约 680 万美元。

rss · The Block \(加密市场\) · 12月16日 16:07

**「背景」** Initia 是一个模块化区块链项目，将一层主链与可定制的二层网络（称为 Minitias）结合，方便开发者搭建自己的区块链和应用。据外部报道，该项目自 10 月下旬以来已连续遭遇三次攻击，前两次分别发生在 10 月和 11 月，本次为第三次。

**「影响」** 据外部报道，Initia 在 12 月 16 日暂停了其主链及多个关联的 rollup（依附主链运行的子链），以应对此次约 350 万美元 USDC 被盗事件，相关网络上的用户和依赖这些链的应用可能因此暂时无法正常使用服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/learn/articles/what-is-initia-init/9034">What Is Initia (INIT)? Modular Blockchain with Cosmos L1 and ...</a></li>
<li><a href="https://en.cryptonomist.ch/2026/12/16/initia-blockchain-hacks/">Initia Blockchain Hacks: $7 Million Loss and Latest MoveVM ...</a></li>
<li><a href="https://news.bitcoin.com/security/initia-halts-blockchain-after-3-5m-exploit-third-major-breach-two-months/">Initia Halts Blockchain After $3.5M Exploit, Its Third Major ...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/16/initia-halts-blockchain-after-3-5m-usdc-theft-via-movevm-exploit/">Initia Halts Blockchain After $3.5M USDC Theft via MoveVM Exploit</a></li>
<li><a href="https://coin360.com/news/initia-movevm-exploit-network-halt">Initia Halts Network After $3.5M MoveVM Exploit</a></li>

</ul>
</details>

**标签**: `#crypto exploit`, `#blockchain security`, `#Initia`, `#digital assets`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Mac 备份实用清单：避开云占位符与恢复盲区](https://lifehacker.com/tech/10-backup-hacks-every-mac-user-should-know?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月16日 17:00

**「背景」** macOS 自带 Time Machine 和 iCloud 备份，但默认设置未必覆盖你真正需要保存的数据，也可能让备份盘被无关文件撑满。作者因此整理了一份面向 Mac 用户的备份检查清单，重点提醒几个容易被忽略的陷阱。

**「方案」** 作者认为最值得警惕的是“优化 Mac 存储”的盲区：开启后，iCloud 中的全尺寸文件和照片会被替换为云端占位符，而 Time Machine 和第三方备份只复制本机实际存在的文件，因此这些内容并未被备份；iCloud 只是同步，误删或损坏会同步到所有设备。若本机空间不足，作者建议手动把照片备份到独立硬盘。另一项关键做法是定期做恢复测试：设置每月或每季度的日历提醒，实际恢复一个文件，确认备份没有损坏，因为硬盘会故障、计划可能被意外打断。其余建议围绕控制备份体积与安全展开：在“照片”中合并重复项和连拍、从 Time Machine 排除“下载”文件夹及游戏库和磁盘映像、清理系统数据与旧安装包、用 Finder 压缩不常打开的文件，以及把不常用的大文件放到外部“冷存储”盘以腾出 iCloud 空间。作者还提醒，iCloud 备份默认并非端到端加密，可开启“高级数据保护”，代价是丢失账户和恢复方式后数据将永久无法找回；此外，macOS 27 将停止支持使用 AFP 的 Airport Time Capsule 和旧网络硬盘，需确认备份盘使用 APFS 或 SMB，否则备份可能静默停止。

**「启示」** 作者的核心结论是：自动备份不等于可靠备份，Mac 用户需要主动检查云占位符、定期验证恢复，并让备份策略真正覆盖自己珍视的数据。

**标签**: `#macOS`, `#backup`, `#Time Machine`, `#iCloud`, `#data protection`

---

<a id="item-tech-blog-2"></a>
### [酒吧扫描驾照背后的数据留存与泄露风险](https://lifehacker.com/tech/when-a-bar-scans-your-drivers-license-it-might-end-up-in-a-data-breach?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月16日 16:00

**「背景」** 越来越多的酒吧和酒类商店用数字身份证扫描器核验年龄，但扫描数据会被长期保存并上传到第三方云平台，一旦平台遭入侵，消费者就面临身份信息泄露风险。

**「方案」** 文章以 IDScan.net 事件为切入点：据 Krebs 报道，暗网市场 Nexus 声称持有超过 1.53 亿份美加驾照、1000 万张身份证件等数据，Krebs 通过时间戳、出行日期和图像格式将泄露与 IDScan.net 关联，FBI 随后介入调查；IDScan.net 在 9 月 4 日的通知中称其 VeriScan 平台在 4 月 4 日至 9 月 2 日期间遭到入侵。作者解释，扫描驾照背面条码即可读出姓名、住址、出生日期、证号和体貌描述，大型场所的红外/紫外图像扫描器还会拍摄正反面高清照片；VeriScan 允许管理员选择“不收集”“全部收集”，付费方案还提供匿名化收集和自定义字段，而扫描记录附带时间戳与地理位置，正是这些元数据帮助 Krebs 完成溯源。法律层面，美国没有联邦层面的留存限制，加州民法典 1798.90.1 规定扫描仅可用于法定目的、挪作他用构成轻罪，ACLU 称至少 17 个州有限制但多有宽泛例外；加拿大受 PIPEDA 约束，要求合法目的、事先同意和必要期限，魁北克对政府证件采集和生物识别数据要求更严。多数地区消费者可拒绝数字扫描并要求目视核验，但商家也有权拒绝服务。作者建议受影响者使用 IDScan 提供的免费信用监控、冻结三大征信机构信用、向 DMV 提交欺诈审查表并在 IdentityTheft.gov 报案。

**「启示」** 作者认为，身份证扫描器已成为现行法规难以覆盖的攻击面，消费者能做的更多是事后补救，而非阻止数据被采集和留存。

**标签**: `#privacy`, `#data breach`, `#identity verification`, `#consumer security`, `#data retention law`

---