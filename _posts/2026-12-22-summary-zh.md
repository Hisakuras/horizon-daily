---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 138 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-tech-news-1) ⭐️ 8.0/10
2. [skills.sh 约 4000 个恶意技能分发 Windows 窃密程序](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 向部分机构提供 GPT-Ada，称多项工程能力突破](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI 发布 GPT-6.2 Cyber，称 Chrome ACE 率达 82.7%](#item-tech-news-4) ⭐️ 8.0/10
5. [Claude 被指拒绝编写分词器，引发预训练限制争议](#item-tech-news-5) ⭐️ 7.0/10
6. [开源推理轨迹：加速优化还是泄露隐私？](#item-tech-news-6) ⭐️ 7.0/10
7. [剑桥研究：大脑几乎即时适应机械“第三拇指”](#item-tech-news-7) ⭐️ 7.0/10
8. [诉讼称 Meta 用约 2000 台 AWS 服务器为盗版书做种](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美国众议院通过法案，禁止预测市场对战争和死亡下注](#item-finance-news-1) ⭐️ 7.0/10
2. [香港要求加密经纪商在满足安全防护前暂停提款](#item-finance-news-2) ⭐️ 6.0/10
3. [孟加拉国多家银行在网络安全担忧后恢复线上服务](#item-finance-news-3) ⭐️ 5.0/10
4. [Strategy 将比特币购买量增至 1,500 枚，股票销售筹资 6.3 亿美元](#item-finance-news-4) ⭐️ 5.0/10
5. [美国参议院确认四名 SEC 与 CFTC 新委员](#item-finance-news-5) ⭐️ 5.0/10
6. [Bitget 获奥地利 MiCA 牌照，计划拓展欧洲经济区](#item-finance-news-6) ⭐️ 5.0/10
7. [美国司法部关闭 48 个涉嫌加密货币庞氏骗局的网站](#item-finance-news-7) ⭐️ 5.0/10
8. [Bitmine 达成持有以太坊 5% 供应量的目标](#item-finance-news-8) ⭐️ 5.0/10
9. [MoonPay 将于 1 月推出与稳定币挂钩的 Visa 借记卡服务](#item-finance-news-9) ⭐️ 5.0/10
10. [Casa 客户数据泄露后提醒防范钓鱼攻击](#item-finance-news-10) ⭐️ 4.0/10
11. [欧洲央行官员警告 AI 加剧网络攻击，呼吁设立欧盟网络安全机构](#item-finance-news-11) ⭐️ 4.0/10
12. [摩根大通据报将区块链存款服务扩展至日本贷款机构](#item-finance-news-12) ⭐️ 4.0/10
13. [TAC 跨链桥 2026 年第三次遭攻击，代币暴跌 88%](#item-finance-news-13) ⭐️ 4.0/10
14. [Coinbase 与 Kakao Pay 探索韩元稳定币业务](#item-finance-news-14) ⭐️ 4.0/10
15. [特拉华州法院支持已故 Ondo 创始人母亲出任 CEO](#item-finance-news-15) ⭐️ 4.0/10

**科技博客**
1. [实测苹果宣称的十项 Siri AI 新功能](#item-tech-blog-1) ⭐️ 5.0/10
2. [Gemini 免费电脑操控功能实测](#item-tech-blog-2) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，定价与前代相同，并附有系统卡；订阅用户在假期期间可获得 2 倍用量上限和一次免费重置。据 Simon Willison 的实测，Opus 5.6 在中等 effort 下能生成带质心可视化模式的 SFO 机场变形机甲动画，在 Max effort 下为“AI slop”视频提示连续工作约 50 分钟，并曾把音频渲染成图像以借助视觉输入检查响度。该发布被 Anthropic 近期宣布的研究用途限制所笼罩：联合创始人 Sam McCandlish 表示，从下一个 Opus 模型起将阻止 LLM 预训练研究，理由是模型越来越擅长发现“算力倍增器”算法。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Anthropic 此前宣布，从下一代 Opus 模型开始，将阻止 Claude 用于 LLM 预训练研究，并放缓 Claude 在 LLM 研发方面的提升速度；被阻止的工作在应用中会自动回退到较早的 Claude 模型。此次发布的 Opus 5.6 与 Sonnet 5.6 正是在这一政策背景下推出，社区讨论也集中在新模型对数学和 ML 研究请求的误拒上。

**「对研究与开发者的影响」** Anthropic 表示，从下一代 Opus 模型起将阻止用于 LLM 预训练的研究，并称其自身研究模型不受这些限制。对依赖 Claude 进行数学、机器学习或生命科学研究的外部用户而言，这意味着相关请求可能被直接拒绝；社区反馈称 Opus 5.6 对部分数学问题立即以 \`\[cryptanalysis\]\` 拒绝，且 Sonnet 5.6 也开始受到此前仅影响 Opus 5.5 的生物学防护限制。

**「社区讨论」** 有评论者报告 Opus 5.6 立即以 \`\[cryptanalysis\]\` 为由拒绝了两个数学问题——一个涉及已被 Busy Beaver 项目解决的停机行为，另一个涉及香农熵与柯尔莫哥洛夫复杂度的关系——并称其“对数学完全无用”。另一名从事蛋白质折叠研究的评论者表示，虽然自己很少触发护栏，但近期在方法学上开始感到可疑；还有人认为生物学护栏在发布前明显收紧，连此前能回答 Opus 5.5 拒绝问题的 Sonnet 也被覆盖，并推测认证生命科学组织计划可能成为专业使用的唯一途径。也有评论者为 Anthropic 辩护，指出其明确表示宁愿先从严、再随时间减少误报，而不是冒模型被滥用的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://gizmodo.com/some-legitimate-research-will-be-blocked-anthropic-adds-unpopular-new-safegaurd-2000854556">Anthropic Adds Unpopular New Pre - Training Restrictions to Claude</a></li>

</ul>
</details>

**标签**: `#LLM release`, `#AI safety`, `#guardrails`, `#Anthropic`, `#model evaluation`

---

<a id="item-tech-news-2"></a>
### [skills.sh 约 4000 个恶意技能分发 Windows 窃密程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究据称记录了 skills.sh 上约 4,000 个恶意 agent 技能，这些技能用于分发 Windows infostealer。平台已移除并阻止相关来源，GitHub 也开始下架恶意仓库。由于未提供完整技术报告，具体攻击链和影响范围尚无法从现有材料核实。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** skills.sh 是面向 AI 编码代理的技能目录，安装一个技能后，代理会读取其中的 Markdown 并执行其指示，因此技能本身构成一条可被滥用的供应链入口。JFrog 的 LeaderboardCoup 研究指出，恶意技能通过刷榜方式进入 skills.sh 排行榜，从而获得曝光。

**「影响与应对」** skills.sh 维护者表示，surge.sh 来源已从排行榜和搜索中移除并被阻止重新索引，GitHub 已开始下架恶意仓库，未扫描的技能页面会明确标注，但通过扫描也不构成安全保证。曾从 surge.sh 安装技能的用户应检查其环境。

**「社区讨论」** 有评论者认为风险在于 AI agent 可能按模糊提示自动安装技能，而不像人类那样警惕；也有人建议在平台中为安装第三方技能或运行技能内脚本设置“始终询问”规则。另有评论者表示，当前模型能力已足够，自己并不需要太多技能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#supply-chain-security`, `#malware`, `#windows`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [OpenAI 向部分机构提供 GPT-Ada，称多项工程能力突破](https://openai.com/index/next-generation-game-development) ⭐️ 8.0/10

OpenAI 称已通过 Voyager 计划向部分企业和研究机构提供首个模型 GPT-Ada。该模型据称能从书面规格设计 64 位乱序执行 RISC-V CPU 核，最高推理强度下九成设计通过全部验证，合格方案平均吞吐量达参考核的 5 倍，并在仿真中启动 Linux；多智能体协作下，一名工程师两天内完成超 37.5 万行代码的 JavaScript 引擎。OpenAI 还称其可在数周内把动画素材转化为可玩的 Unreal Engine 世界，并在机器人操作、PCB 与整机物理设计及科研辅助上展现能力。上述均为 OpenAI 的宣称，来源摘要未提供独立验证或完整基准细节；内部安全评估中，GPT-Ada 在网络安全上为 Critical 级别，在生物/化学和 AI 自我改进上为 High 级别。

telegram · zaihuapd · 12月21日 14:13

**「背景」** OpenAI 将 GPT-Ada 定位为 Voyager 计划的首个模型；该计划面向企业和研究机构，旨在让它们更接近 AI 前沿。OpenAI 表示，GPT-Ada 通过 Voyager 在复杂芯片设计任务上展现了此前模型未能实现的能力。

**「影响」** GPT-Ada 目前仅通过邀请制的 Voyager 计划向部分企业和研究机构开放，普通用户和开发者暂时无法直接使用。OpenAI 内部评估将其网络安全风险定为 Critical、生物/化学与 AI 自我改进定为 High，因此获邀机构在将其用于芯片设计、软件工程或机器人等长周期任务前，需要先评估相应的安全与合规要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://www.youtube.com/watch?v=fXdkp8TxEJQ">OpenAI Reveals GPT - Ada : An AI That Designs CPUs ... - YouTube</a></li>
<li><a href="https://theresanaiforthat.com/model/gpt-ada/">GPT Ada | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI models`, `#chip design`, `#software engineering`, `#robotics`

---

<a id="item-tech-news-4"></a>
### [OpenAI 发布 GPT-6.2 Cyber，称 Chrome ACE 率达 82.7%](https://x.com/OpenAI/status/2135114759423078503) ⭐️ 8.0/10

OpenAI 发布网络安全模型 GPT-6.2 Cyber，称其是该公司在发现漏洞利用、编写补丁和红队测试修复方面表现最好的模型。据 OpenAI 图表，该模型在 ExploitBench Plus 上的 Chrome ACE 率为 82.7%。OpenAI 同时扩大了 GPT-6 Astra 和 GPT-6.1 Sol 的 Daybreak Blue alpha 访问范围，并计划在新年向防御方开放更多模型。该消息来自 Telegram 转发，未提供基准测试方法或独立验证。

telegram · zaihuapd · 12月22日 00:46

**「背景」** ExploitBench Plus 是 2026 年 12 月发布的预览版基准，使用带上游修复的真实 V8 漏洞，并在 d8 之外增加对 Chrome 渲染器任意代码执行（ACE）的检查。OpenAI 的发布页面称，GPT-6.2 Cyber 在该基准的 ACE 率为 82.7%，高于 Gemini Titanium 的 63.5% 和 Mythos 5.2 的 36.5%，且输出 token 用量不到 Gemini 模型的五分之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-2-cyber/">Introducing GPT ‑ 6 . 2 Cyber and cyber -critical models in... | OpenAI</a></li>
<li><a href="https://exploitbench.ai/plus/">ExploitBench PLUS (Preview)</a></li>

</ul>
</details>

**标签**: `#AI security`, `#OpenAI`, `#vulnerability research`, `#benchmarks`, `#model release`

---

<a id="item-tech-news-5"></a>
### [Claude 被指拒绝编写分词器，引发预训练限制争议](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Hacker News 上的一则讨论称，Claude 拒绝协助编写分词器，并将其与 Anthropic 宣布的政策联系起来。评论者引用 Anthropic 2026 年 12 月 18 日的公告称，从下一代 Opus 模型开始，将阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展的工作，且适用于所有模型规模。该讨论的原始证据是一份共享聊天链接和一项政策公告，而非技术细节或独立验证。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Anthropic 于 2026 年 12 月 18 日宣布，从下一代 Opus 模型起，将阻止 Claude 协助 LLM 预训练研究，范围包括训练数据、分词器、模型架构、优化器和各规模下的扩展工作，被拦截的请求会转交给较旧的 Claude 模型处理。该公司还表示会调整公开模型的训练方式，使其在这类研究上的能力提升更慢。

**「对开发者的影响」** 从事分词器、预训练或模型架构相关工作的开发者可能无法再借助 Claude 完成这些任务，评论者报告在 RAG 应用中也遇到了类似阻碍。有评论者表示，其所在组织约 40% 的 Claude 使用量直接用于模型工作，因此该限制可能影响现有开发流程。

**「社区讨论」** 一位从事分词化研究的评论者认为，多数分词化研究相比通用的 BPE 分词器提升有限，因此不认为分词器是需要重点保护的计算优势，但指出 Claude 的分词器并非开源且不是 BPE。另有评论者批评服务商限制用户编写代码，并有人建议降级或取消 Claude 订阅以示抗议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#tokenization`, `#LLM tooling`, `#developer restrictions`, `#open source`

---

<a id="item-tech-news-6"></a>
### [开源推理轨迹：加速优化还是泄露隐私？](https://www.jonat.li/writing/share-your-traces) ⭐️ 7.0/10

一篇技术文章主张，与其取消订阅，不如将模型的推理轨迹开源共享，让其他人能够基于这些轨迹快速启动推理优化工作。文章认为，即使轨迹只包含推理摘要，经过后处理后仍可提炼出方法和结论，帮助模型缩短自身推理过程。该文属于实践倡议而非已验证的突破，社区讨论则围绕轨迹真实性、蒸馏价值与数据隐私展开。

hackernews · davidyli · 12月21日 20:45 · [社区讨论](https://news.ycombinator.com/item?id=50997088)

**「背景」** 推理优化常被描述为一种“爬山”过程：从业者反复尝试不同方法，逐步逼近更高效的推理路径。文章作者观察到，大量爱好者和专业社区成员在重复相同的步骤，因此提出共享轨迹以复用彼此的探索成果。

**「影响与顾虑」** 对推理优化从业者而言，共享轨迹可能减少重复试错，但评论者指出，闭源模型未必提供“真实”的逐 token 推理轨迹，蒸馏的主要收益可能来自原始输出而非摘要。另有评论者认为，用户数据要么价值有限，要么涉及敏感信息，公开共享存在隐私障碍。

**「社区讨论」** 有评论者认为，即使只有推理摘要，后处理后的语料仍可帮助模型“走捷径”并加速推理，并已开始收集和发布这类轨迹。也有评论者质疑闭源模型是否还会展示真实推理过程，认为蒸馏的优势来自逐 token 输出；还有人提出应保留加密的思考轨迹，因为其长度本身在强化学习中就是有用信号。

**标签**: `#LLM inference`, `#reasoning traces`, `#open source`, `#model distillation`, `#AI privacy`

---

<a id="item-tech-news-7"></a>
### [剑桥研究：大脑几乎即时适应机械“第三拇指”](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds) ⭐️ 7.0/10

剑桥大学的一项研究称，使用者的大脑几乎能立即适应控制一个机械“第三拇指”。据社区评论，该装置通过绑带固定，使用者主要靠感受拇指的移动来获得反馈，而非依赖电极或其他复杂设备。评论者还指出，同一团队约三年前就曾展示过这一装置，因此这更像是对既有项目的进一步研究，而非全新发明。

hackernews · frostbyte7 · 12月21日 12:54 · [社区讨论](https://news.ycombinator.com/item?id=50989948)

**「背景」** “第三拇指”（Third Thumb）由 Dani Clode 设计，佩戴在手掌与自然拇指相对的一侧，用户通过脚下的压力传感器控制其运动。此前已有研究探讨大脑如何适应控制这一额外身体部位，本次剑桥研究则聚焦于适应速度。

**「社区讨论」** 有评论者认为，大脑并非天生固定映射某一具身体，而是被“接线”去操作它所处的身体，因此快速适应额外手指并不意外；也有人将其类比为驾驶时能感知车身尺寸。另有评论者关注使用者如何“感觉”到拇指，并指出该装置仅靠绑带固定、没有电极，反馈来自对拇指移动的触觉感受。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dexerto.com/entertainment/scientists-discover-humans-can-adapt-to-a-robotic-third-thumb-almost-instantly-3438668/">Scientists discover humans can adapt to a robotic third thumb almost...</a></li>
<li><a href="https://www.forbes.com/sites/lesliekatz/2024/06/05/robotic-third-thumb-set-to-supercharge-your-productivity/">Robotic Extra Thumb Supercharges Your Hand, And Your Productivity</a></li>

</ul>
</details>

**标签**: `#robotics`, `#neuroscience`, `#human-computer-interaction`, `#wearable-technology`, `#research`

---

<a id="item-tech-news-8"></a>
### [诉讼称 Meta 用约 2000 台 AWS 服务器为盗版书做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

出版商和作者在诉讼中指控，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月里，使用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版图书库 Anna&\#x27;s Archive 做种。原告专家估计，Meta 下载了约 333TiB 数据，并上传了约 82TiB。诉状还称，Meta 将下载客户端配置为同时上传，而 OpenAI 下载时没有上传；Meta 此前曾表示，若不做种，用盗版材料训练并不违法。上述内容均为尚未经法院认定的指控。

telegram · zaihuapd · 12月21日 13:44

**「背景」** Anna&\#x27;s Archive 是一个面向影子图书馆的开源搜索引擎，在 2022 年执法部门试图关闭 Z-Library 后不久由化名 Anna 的人推出。据 Tom&\#x27;s Hardware 报道，Anna&\#x27;s Archive 近期因可能难以应对的法律问题关闭了整个项目，时间与针对 Meta 的诉讼同日。

**「潜在影响」** 若指控成立，Meta 的云基础设施使用记录和 BitTorrent 客户端配置可能成为版权诉讼中的关键证据，并影响外界对 AI 训练数据获取方式的审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months">Meta allegedly seeded 82 TB of pirated books via Anna &#x27; s Archive in...</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright litigation`, `#Meta`, `#BitTorrent`, `#cloud infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国众议院通过法案，禁止预测市场对战争和死亡下注](https://www.theblock.co/news/regulation/2026-12-21-house-passes-bill-banning-prediction-market-bets-war-death-trump-desk-456425) ⭐️ 7.0/10

美国众议院通过一项两党法案，禁止预测市场就战争和死亡事件接受下注，法案已送交总统特朗普签署。该法案出台之际，美国商品期货交易委员会（CFTC）与部分州正就预测市场的监管管辖权存在争议。

rss · The Block \(加密市场\) · 12月21日 20:33

**「背景」** 该法案名为《DEATH BETS Act》，由两党共同提出，禁止美国商品期货交易委员会（CFTC）注册的平台上市涉及战争、恐怖主义、暗杀或个人死亡的合约，并取消了 CFTC 在这些类别上的监管裁量权。此前，CFTC 一直主张对预测市场拥有“专属管辖权”，但部分州对此持不同意见，博彩团体也警告该法案可能削弱州和部落对体育博彩的管辖权。

**「影响」** 若特朗普签署该法案，CFTC 注册的预测市场平台将被禁止上线涉及战争、恐怖主义、暗杀或个人死亡的合约，相关业务将直接受限；同时，法案未涉及体育博彩，行业团体担忧这可能削弱各州和部落对体育博彩的管辖权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/danielwallach/2026/12/18/white-house-push-to-fast-track-death-bets-act-could-have-unintended-consequences-in-sports-prediction-markets-fight/">White House Push To Fast-Track Death Bets Act Could Have...</a></li>
<li><a href="https://www.lexology.com/library/detail.aspx?g=c31374e5-6186-4c10-b849-7126a35e932a">Congress Predictably Turns Its Attention to Prediction Markets</a></li>
<li><a href="https://www.forbes.com/sites/danielwallach/2026/12/18/white-house-push-to-fast-track-death-bets-act-could-have-unintended-consequences-in-sports-prediction-markets-fight/">White House Push To Fast-Track Death Bets Act Could Have...</a></li>
<li><a href="https://www.lexology.com/library/detail.aspx?g=c31374e5-6186-4c10-b849-7126a35e932a">Congress Predictably Turns Its Attention to Prediction Markets</a></li>

</ul>
</details>

**标签**: `#regulation`, `#prediction markets`, `#CFTC`, `#legislation`, `#US policy`

---

<a id="item-finance-news-2"></a>
### [香港要求加密经纪商在满足安全防护前暂停提款](https://cointelegraph.com/news/hong-kong-crypto-brokers-halt-withdrawals-safeguards?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 6.0/10

香港监管机构已指示加密经纪商在满足安全防护要求前暂停客户提款，此举是在过去一年多家持牌加密经纪商遭网络攻击并造成客户资产损失之后作出的。

rss · Cointelegraph \(加密市场\) · 12月21日 12:53

**「背景」** 香港监管机构此前已就多起未经授权的交易展开调查，至少一家本地券商因疑似网络安全问题暂停了交易（tool-1-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/hong-kong-broker-halts-trading-over-cyber-incident-hkej-reports">Hong Kong Probes Unauthorized Trades, Broker Halts ... - Bloomberg</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#Hong Kong`, `#cybersecurity`, `#digital assets`, `#withdrawals`

---

<a id="item-finance-news-3"></a>
### [孟加拉国多家银行在网络安全担忧后恢复线上服务](https://cointelegraph.com/news/bangladesh-banks-begin-restoring-online-services-after-cyberattack-fears?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

数十家孟加拉国银行出于预防考虑暂停或限制了数字银行服务，目前正逐步恢复；孟加拉国央行表示，尚未报告重大网络攻击或财务损失。

rss · Cointelegraph \(加密市场\) · 12月21日 23:56

**「背景」** 报道未说明受影响银行的具体名单、服务中断的原因、持续时间或影响范围。

**标签**: `#banking`, `#cybersecurity`, `#Bangladesh`, `#financial infrastructure`, `#central bank`

---

<a id="item-finance-news-4"></a>
### [Strategy 将比特币购买量增至 1,500 枚，股票销售筹资 6.3 亿美元](https://cointelegraph.com/news/strategy-500-btc-buy-stock-sales-raise-630-million?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Strategy（MSTR）上周以平均 45,551 美元的价格买入 1,500 枚比特币，花费 6,830 万美元，购买量是此前两周每周 500 枚的三倍；同期股票销售筹资 6.3 亿美元，并斥资 3.283 亿美元回购 STRC 优先股。

rss · Cointelegraph \(加密市场\) · 12月21日 13:28

**「背景」** 此次增持后，Strategy 的比特币总持仓达到 855,000 枚，累计购入成本约 644.2 亿美元，平均成本为 75,340 美元。

**标签**: `#Bitcoin`, `#corporate treasury`, `#equity financing`, `#share buybacks`, `#cryptocurrency`

---

<a id="item-finance-news-5"></a>
### [美国参议院确认四名 SEC 与 CFTC 新委员](https://cointelegraph.com/news/us-senate-confirms-sec-cftc-commissioners-crypto-regulations?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

美国参议院确认了四名 SEC 和 CFTC 新委员，结束了 CFTC 主席 Michael Selig 此前是该机构唯一在任委员的局面。

rss · Cointelegraph \(加密市场\) · 12月21日 10:32

**「背景」** 此前，CFTC 主席迈克尔·塞利格（Michael Selig）已独自担任该机构唯一在任委员超过 15 个月，此次确认填补了这一空缺。

**「影响」** CFTC 此前仅剩主席 Michael Selig 一名在任委员，此次补员后该机构恢复多人决策；据 The Block 报道，SEC 新委员 Kristin Johnson 和 Steven Levine 将侧重加密相关事务，包括推动代币化规则明确化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tml.news/stories/senate-confirms-sec-cftc-commissioners-crypto-rules/">Senate Confirms Four Commissioners for SEC and CFTC — TML</a></li>
<li><a href="https://www.theblock.co/news/regulation/2026-12-20-senate-confirms-sec-cftc-commissioners-crypto-prediction-markets-oversight-looms-451179">Senate confirms SEC and CFTC commissioners as crypto , prediction...</a></li>

</ul>
</details>

**标签**: `#SEC`, `#CFTC`, `#regulation`, `#appointments`, `#US policy`

---

<a id="item-finance-news-6"></a>
### [Bitget 获奥地利 MiCA 牌照，计划拓展欧洲经济区](https://cointelegraph.com/news/bitget-mica-austria-european-expansion?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Bitget 已获得奥地利监管批准，并计划在完成监管“通行证”程序后，向欧洲经济区提供加密货币交易服务。

rss · Cointelegraph \(加密市场\) · 12月21日 09:00

**「背景」** Bitget 表示，其奥地利子公司已获得覆盖加密资产托管和交易服务的 MiCA 牌照；在完成监管“护照化”（即凭一国牌照在其他成员国开展业务）后，该公司计划推出面向欧洲的现货交易、杠杆交易和定期购买加密货币服务。

**「影响」** Bitget 表示，其奥地利子公司获得的 MiCA 牌照涵盖加密资产托管和交易服务；在完成监管通行证（passporting）后，Bitget 计划向欧洲经济区客户提供加密交易服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/bitget-mica-austria-european-expansion">Bitget Secures MiCA License in Austria to Expand Across Europe</a></li>
<li><a href="https://cointelegraph.com/news/bitget-mica-austria-european-expansion">Bitget Secures MiCA License in Austria to Expand Across Europe</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#MiCA`, `#Bitget`, `#Austria`, `#European Economic Area`

---

<a id="item-finance-news-7"></a>
### [美国司法部关闭 48 个涉嫌加密货币庞氏骗局的网站](https://www.theblock.co/news/regulation/2026-12-21-doj-shuts-down-48-websites-allegedly-tied-to-crypto-ponzi-style-scheme-456459) ⭐️ 5.0/10

美国司法部“诈骗中心打击工作组”表示，已关闭 48 个据称用于针对美国人的网站，这些网站被指与加密货币庞氏式骗局有关。

rss · The Block \(加密市场\) · 12月21日 21:46

**「背景」** 美国司法部“诈骗中心打击工作组”此前曾与财政部协调，针对为诈骗活动提供服务的非法交易平台 Xinbi Guarantee 采取行动，并派员赴马达加斯加协助取缔 13 个由中国人运营的诈骗园区。

**「影响」** 此次行动针对的是被指用于诈骗美国人的网站，但报道未披露受害者人数或损失金额，因此目前无法判断对相关投资者或加密市场的具体影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.justice.gov/usao-dc/pr/scam-center-strike-force-conducts-seizures-chinese-run-illicit-scammer-marketplace-and">District of Columbia | Scam Center Strike Force Conducts Seizures of...</a></li>

</ul>
</details>

**标签**: `#crypto fraud`, `#DOJ enforcement`, `#regulation`, `#Ponzi scheme`, `#consumer protection`

---

<a id="item-finance-news-8"></a>
### [Bitmine 达成持有以太坊 5% 供应量的目标](https://www.theblock.co/news/markets/2026-12-21-tom-lees-bitmine-reaches-5-of-ethereum-supply-goal-after-17-months-of-relentless-buying-456310) ⭐️ 5.0/10

据 The Block 报道，与 Tom Lee 关联的 Bitmine 在持续买入 17 个月后，已达成持有以太坊总供应量 5% 的目标，目前持有 610 万枚 ETH，并已停止常规买入；其大部分以太坊用于质押。

rss · The Block \(加密市场\) · 12月21日 14:40

**「背景」** Bitmine 由 Tom Lee 领导，此前已公开将持有以太坊总供应量的 5% 设为目标；据 The Block 2026 年 9 月报道，其当时持有超过 600 万枚 ETH，约占流通供应量的 4.9%。

**「影响」** Bitmine 约 85% 的以太坊持仓已用于质押，意味着这部分代币被锁定、无法随时卖出，其可动用的流动性低于持仓总量所显示的水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/business/2026-09-28-tom-lees-bitmine-tops-6-million-eth-after-buying-another-17362-ether-416989">Tom Lee &#x27;s Bitmine tops 6 million ETH after buying... | The Block</a></li>
<li><a href="https://www.coingecko.com/learn/what-is-bmnr-bitmine-ethereum-treasury-tom-lee">BitMine (BMNR) – Ethereum &#x27;s Largest Treasury Company | CoinGecko</a></li>
<li><a href="https://www.theblock.co/news/markets/2026-12-21-tom-lees-bitmine-reaches-5-of-ethereum-supply-goal-after-17-months-of-relentless-buying-456310">Tom Lee&#x27;s Bitmine reaches 5% of Ethereum supply goal... | The Block</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#crypto markets`, `#corporate treasury`, `#staking`, `#asset concentration`

---

<a id="item-finance-news-9"></a>
### [MoonPay 将于 1 月推出与稳定币挂钩的 Visa 借记卡服务](https://www.theblock.co/news/business/2026-12-21-moonpay-visa-stablecoin-debit-cards-hires-former-kulipa-execs-456292) ⭐️ 5.0/10

MoonPay 计划于 1 月推出一项服务，让企业能够为其客户提供与稳定币挂钩的 Visa 借记卡，并已聘请前 Kulipa 高管。

rss · The Block \(加密市场\) · 12月21日 14:00

**「背景」** MoonPay 此前已推出面向 AI 代理和用户的稳定币借记卡，并选择 Mastercard 提供全球稳定币卡服务；此次与 Visa 合作是其稳定币支付业务的进一步扩展。

**「影响」** 该服务面向希望让客户用稳定币消费的企业，可能使接受稳定币的商家和持币用户获得更直接的支付渠道；但报道未披露复盖范围或规模，实际影响尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/business/2026-05-01-moonpay-stablecoin-debit-card-ai-agents-mastercard-399716">MoonPay launches stablecoin debit card for AI agents... | The Block</a></li>
<li><a href="https://decrypt.co/320171/mastercard-new-stablecoin-cards-moonpay">Mastercard to Roll Out New Stablecoin Cards in Latest... - Decrypt</a></li>
<li><a href="https://www.moonpay.com/">Crypto for Business : Payments, Ramps &amp; Stablecoins | MoonPay</a></li>

</ul>
</details>

**标签**: `#stablecoins`, `#payments`, `#Visa`, `#MoonPay`, `#fintech`

---

<a id="item-finance-news-10"></a>
### [Casa 客户数据泄露后提醒防范钓鱼攻击](https://cointelegraph.com/news/bitcoin-wallet-provider-casa-warns-of-phishing-after-customer-data-breach?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

比特币钱包服务商 Casa 在发生客户数据泄露后提醒客户警惕钓鱼攻击；泄露信息包括电子邮箱地址和订阅详情，但不包括电话号码和住址等敏感个人信息。

rss · Cointelegraph \(加密市场\) · 12月22日 00:25

**「背景」** Casa 是一家提供比特币钱包服务的公司，此次披露未说明受影响客户数量或事件时间线。

**「影响」** Casa 客户可能因邮箱地址和订阅信息外泄而收到冒充该公司的钓鱼邮件，需对索要密码或钱包信息的邮件保持警惕。

**标签**: `#data breach`, `#cryptocurrency`, `#cybersecurity`, `#phishing`, `#Casa`

---

<a id="item-finance-news-11"></a>
### [欧洲央行官员警告 AI 加剧网络攻击，呼吁设立欧盟网络安全机构](https://cointelegraph.com/news/bank-cyber-incidents-double-europe-ecb-flags-ai-crypto-risks?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

一名欧洲央行官员警告，人工智能的进步正使网络攻击更加复杂，并呼吁设立专门的欧盟网络安全机构。该报道未提供具体数据、事件细节或比较基准来支撑其标题所称的欧洲银行网络事件翻倍。

rss · Cointelegraph \(加密市场\) · 12月21日 23:08

**「背景」** 据欧洲央行监事会成员安妮莉·图奥米宁（Anneli Tuominen）称，2026 年银行向欧洲央行报告的网络安全事件数量较上年翻倍，达到 90 起。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:b9f3e5a20094b:0-bank-cyber-incidents-double-in-europe-as-ecb-flags-ai-crypto-risks/">Bank cyber incidents double in Europe as ECB flags AI , crypto risks</a></li>
<li><a href="https://cointelegraph-ru.com/news/bank-cyber-incidents-double-europe-ecb-flags-ai-crypto-risks">Число кибератак на банки удвоилось в 2026 году — ЕЦБ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#ECB`, `#European banking`, `#AI risk`, `#regulation`

---

<a id="item-finance-news-12"></a>
### [摩根大通据报将区块链存款服务扩展至日本贷款机构](https://cointelegraph.com/news/jpmorgan-extends-blockchain-deposit-services-japanese-lenders?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，摩根大通将其基于区块链的 Kinexys 存款服务扩展至日本贷款机构，此前该行在日本已向企业客户提供区块链支付服务。报道未披露具体贷款机构名称、交易规模或时间表。

rss · Cointelegraph \(加密市场\) · 12月21日 20:38

**「背景」** 摩根大通此前已在日本向企业客户提供基于区块链的支付服务，三菱商事于 3 月采用 Kinexys 在海外业务间划转美元；据 TradingView 援引的报道，截至 10 月 Kinexys 累计处理交易额超过 4 万亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cointelegraph:9a5e39a0d094b:0-jpmorgan-extends-blockchain-deposit-services-to-japanese-lenders/">JPMorgan extends blockchain deposit services to Japanese lenders</a></li>

</ul>
</details>

**标签**: `#JPMorgan`, `#blockchain`, `#banking`, `#Japan`, `#payments`

---

<a id="item-finance-news-13"></a>
### [TAC 跨链桥 2026 年第三次遭攻击，代币暴跌 88%](https://cointelegraph.com/news/tac-bridge-suffers-3rd-security-breach-2026-token-plunges?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，TAC 的跨链桥估计被转走约 497 万美元数字资产，这是该项目 2026 年第三次安全事件，其代币价格下跌 88%。

rss · Cointelegraph \(加密市场\) · 12月21日 16:48

**「背景」** 此次事件是 TAC 在 2026 年遭遇的第三次安全漏洞；据 BeInCrypto 报道，其 5 月的桥接漏洞涉及 TON 与 TAC 之间的跨链桥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://beincrypto.com/tac-bridge-exploit-token-record-low/">A Suspected $ 4 . 97 Million Bridge Drain Just Sent TAC to Its Lowest...</a></li>

</ul>
</details>

**标签**: `#crypto security`, `#bridge exploit`, `#token price`, `#digital assets`

---

<a id="item-finance-news-14"></a>
### [Coinbase 与 Kakao Pay 探索韩元稳定币业务](https://cointelegraph.com/news/coinbase-kakao-pay-korean-won-stablecoin?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Coinbase 与韩国金融科技公司 Kakao Pay 表示，双方正在探索一种以韩元为支撑的稳定币，并研究如何将其推向全球市场。

rss · Cointelegraph \(加密市场\) · 12月21日 12:14

**「背景」** 稳定币是一种通常与法定货币按 1:1 挂钩的加密代币，此次合作目前仅处于探索阶段，报道未披露具体条款、时间表或监管进展。

**标签**: `#stablecoins`, `#Coinbase`, `#Kakao Pay`, `#South Korea`, `#crypto partnerships`

---

<a id="item-finance-news-15"></a>
### [特拉华州法院支持已故 Ondo 创始人母亲出任 CEO](https://cointelegraph.com/news/ondo-founder-mother-win-battle-control?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，特拉华州一家法院支持了 Kathleen Allman 任命自己为 Ondo Finance 首席执行官的决定，但 Ian De Bode 依据此前一项法院命令仍担任代理首席执行官。

rss · Cointelegraph \(加密市场\) · 12月21日 10:22

**「背景」** 今年 8 月，已故 Ondo Finance 创始人 Nathan Allman 的母亲 Kathleen Allman 向特拉华州衡平法院提起诉讼，要求取得公司控制权并罢免 Ian De Bode 的首席执行官兼总裁职务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2026-08-06-late-ondo-founders-mother-seeks-control-of-company-and-removal-of-de-bode-as-ceo-411006">Late Ondo founder’s mother seeks control of company and... | The Block</a></li>

</ul>
</details>

**标签**: `#Ondo Finance`, `#corporate governance`, `#legal ruling`, `#crypto`, `#leadership dispute`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [实测苹果宣称的十项 Siri AI 新功能](https://lifehacker.com/tech/apple-says-siri-ai-can-now-do-these-10-things-so-tested-it?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月21日 19:00

**「背景」** 苹果在 iOS 27.3 的新闻稿中列出了“10 件可以用 Siri AI 尝试的事”，涵盖批量整理邮件、创建相册、管理日历与 Safari 标签、查询健康数据、总结语音留言、整理 Mac 桌面、用 iPad 相机添加日程以及圈选搜索等。作者使用支持 Apple Intelligence 的 iPhone、iPad 和 Mac，逐项复现苹果给出的示例，以检验这些能力在真实场景中的表现。

**「方案」** 测试结果呈现出明显的分化。批量操作类任务大多能完成，但过程并不顺畅：Siri 把 390 封来自 404 Media 的邮件移入指定文件夹，进度条却始终停在 0%；它用一两分钟为缅因州之行创建了含 39 张照片的相册，也能按城市快速生成“Holiday Party Photos”相册。Mac 上的桌面整理效果最好，Siri 把 223 个文件中的大部分截图归入新文件夹，桌面只剩 13 个文件。日历和 Safari 则暴露出问题：Siri 在已有会议的时间段直接新建了“项目”会议，没有主动提示冲突，直到作者追问才确认冲突并建议改到下午 3 点；它虽然能识别出 6 个 X.com 标签页，确认关闭时却反复报错“出了点问题”，排序标签页则正常。网页上下文理解表现较好，Siri 能标出菜单中不在屏幕内的无麸质选项，也能从文章中提取 Claude 小组件构建工具的问题，但第一次提问时它转而从互联网找答案。健康查询给出了平均睡眠分 82.44、平均睡眠 7 小时 10 分钟和最长跑步 34 分 57 秒等具体数据，并正确理解了作者口误后改口的“今年”。语音留言总结能概括内容，却没有主动识别出 Xfinity 留言是诈骗，只有在被追问时才详细解释骗局；回顾历史对话时，它能找回“地下室蜘蛛是狼蛛”的旧对话，但查询“gram flour”时把亲友聊天中的面粉内容也混了进来。iPad 相机添加课程表第一次失败，改用聊天按钮截图后成功，并生成了重复事件；Apple Pencil 双击圈选则能识别 N64 手柄，还能根据罐身上的葡萄牙语判断可乐零度来自葡萄牙。作者据此认为，Siri AI 在图像识别上强于任务管理，应用内操作仍需打磨。

**「启示」** 作者认为 Siri AI 比过去明显更能干，但误操作、任务失败和潜在幻觉仍会出现，因此无论用它查询信息还是代为执行操作，都应复核结果。

**标签**: `#Siri AI`, `#Apple Intelligence`, `#AI assistants`, `#product testing`, `#consumer AI`

---

<a id="item-tech-blog-2"></a>
### [Gemini 免费电脑操控功能实测](https://lifehacker.com/tech/gemini-can-now-control-your-mac-for-free?utm_medium=RSS) ⭐️ 5.0/10

rss · Lifehacker \(工具技巧\) · 12月21日 17:38

**「背景」** 此前，能替用户操作浏览器乃至整台电脑的 AI 代理大多需要付费订阅，例如 ChatGPT Plus 或 Claude Pro 每月 20 美元。Google 现在把 Gemini 的 Computer Use 功能免费开放，作者用一个全新的免费 Google 账号在 Mac 上做了实测。

**「方案」** 该功能需要 Apple Silicon Mac、macOS Sequoia 或更新版本以及 Gemini Mac 应用。用户在设置中授予辅助功能和屏幕录制权限后，Gemini 会在独立的虚拟显示器中打开应用、点击菜单、输入文字并在应用间搬运信息，因此用户仍可继续使用自己的 Mac。作者建议开启按需文件备份，并在首次访问应用时选择“仅允许一次”。实测中，Gemini 用 26 分钟建好含 45 首歌的 Spotify 播放列表，中途两次因误判系统弹窗而停下，需要手动恢复，还会随机播放歌曲；它也能自行筛选 CleanShot 截图、征得同意后下载 Python 库完成压缩，并成功搭建一个四步快捷指令。与 ChatGPT 付费版相比，同类播放列表任务耗时 19 分钟且无需干预，但作者认为免费版表现已相当不错。安全方面，作者提醒提示注入、幻觉和误操作仍可能造成真实后果，备份仅保留 24 小时或到下一次提示为止，且不保证每次都能创建；建议将密码管理等应用加入阻止列表，并关闭聊天内容用于 AI 训练。

**「启示」** Gemini 的免费 Computer Use 已能可靠处理播放列表、快捷指令和文件整理等重复性任务，但速度慢、需要人工介入，且存在提示注入与备份不可靠的风险，因此作者目前不会把它用于邮箱、密码管理器或重要文档。

**标签**: `#ai-agents`, `#computer-use`, `#macos`, `#usability-testing`, `#security-privacy`

---