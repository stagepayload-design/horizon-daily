---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
permalink: /2026/12/19/summary-zh.html
---

> From 79 items, 23 important content pieces were selected

---

1. [Redis 确认 GitHub 遭入侵，软件包签名密钥受威胁](#item-1) ⭐️ 8.0/10
2. [CockroachDB 新版本将转为闭源](#item-2) ⭐️ 8.0/10
3. [OpenAI 发布支持全双工视频的 GPT-Live-1.2](#item-3) ⭐️ 8.0/10
4. [谷歌发布 Gemini Helium 模型，取代 Hydrogen](#item-4) ⭐️ 8.0/10
5. [Anthropic 发布早期研究语言 Rattle](#item-5) ⭐️ 8.0/10
6. [libjpeg-turbo 维护者就资金危机发出警告](#item-6) ⭐️ 8.0/10
7. [英国税务海关总署遭黑客攻击，850 万受害者未获通知](#item-7) ⭐️ 8.0/10
8. [NoModem 在 5 美元 ESP32-S3 上实现无调制解调器芯片、无 SIM 卡的 LTE 通信](#item-8) ⭐️ 8.0/10
9. [Git LFS .lfsconfig 伪装键绕过导致 clone 即任意命令执行](#item-9) ⭐️ 8.0/10
10. [JPCERT/CC 警告 Node.js 内置 V8 的 JSON.parse() 存在内存破坏漏洞](#item-10) ⭐️ 8.0/10
11. [Meta 发布 Muse Glimmer 1.5 开源视觉模型](#item-11) ⭐️ 7.0/10
12. [chonk.cpp 在单张 RTX 3090 上以 107.9 tok/s 运行 95B Mistral 5 Nano](#item-12) ⭐️ 7.0/10
13. [Immich v4.0 发布：自托管照片备份的重大更新](#item-13) ⭐️ 7.0/10
14. [谷歌 LiteRT 加速器提升桌面端 Gemma 4 运行速度](#item-14) ⭐️ 7.0/10
15. [博客文章批评 AI 基准测试可靠性，引发社区热议](#item-15) ⭐️ 7.0/10
16. [学术会议不堪重负，同行评审体系濒临崩溃](#item-16) ⭐️ 7.0/10
17. [VPS 服务商 Contabo 遭遇安全入侵，用户质疑事件严重性](#item-17) ⭐️ 7.0/10
18. [德国联邦议院批准 ISP 保留 IP 地址](#item-18) ⭐️ 7.0/10
19. [CISA 将 10 个在野利用漏洞加入 KEV 目录](#item-19) ⭐️ 7.0/10
20. [Windows PPL 绕过：非 PPL 进程如何挂起 EDR](#item-20) ⭐️ 7.0/10
21. [Unit 42：The Com 利用身份劫持实施云勒索](#item-21) ⭐️ 7.0/10
22. [AWS 安全博客：检测并防御 ARTEX AI 智能体入侵](#item-22) ⭐️ 7.0/10
23. [Cloudflare 分析 RIPE NCC RPKI 故障对 BGP 路由的影响](#item-23) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Redis 确认 GitHub 遭入侵，软件包签名密钥受威胁](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis 于 12 月 16 日确认，攻击者劫持了两名工程师的 GitHub 账户，并向九个代码仓库推送了窃取密钥的 CI 工作流，其中两个工作流触及了与 Redis Linux 软件包 APT 签名密钥相关的环境。攻击者确实获取了密钥，但目前尚未发现恶意发布版本。 这一事件凸显出现代供应链攻击的主要目标已不仅是源代码，还包括 CI/CD 密钥和签名密钥；一旦签名密钥被攻破，攻击者就可能向下游用户分发看似可信的软件包。所有依赖 Redis 软件包的用户都会受到影响，这也说明 GitHub Actions 工作流中的身份与密钥保护亟需加强。 攻击者利用两个被劫持的工程师账户向九个 Redis 仓库推送窃取密钥的工作流，其中两个工作流进入了存放签名密钥的构建环境。Redis 表示密钥已被获取，但尚未发现恶意发布版本；此次事件也延续了工作流滥用、缓存投毒等 CI/CD 利用手法频发的趋势。

hackernews · MadrasThorn · Dec 18, 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**背景**: 软件包签名密钥是用于证明软件包确实来自其维护者的密码学凭据；一旦被盗，攻击者就能用它为恶意软件包签名，使其看起来合法。GitHub Actions 等 CI/CD 系统通常以环境变量或仓库令牌的形式保存这些密钥，因此成为攻击者的重点目标。近期涉及 npm 软件包和签名凭据的供应链事件表明，签名密钥、来源证明等信任基础设施正日益成为攻击目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>
<li><a href="https://nhimg.org/articles/github-actions-supply-chain-attack-exposes-identity-security-gaps/">GitHub Actions supply chain attack exposes identity security gaps</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为 CI/CD 密钥是反复出现的薄弱环节，有人指出对于软件包发布等敏感读写操作，密钥的第二因素认证应成为标准做法。另有用户表示本周服务器构建脚本失败，原因是 Redis 公钥的获取 URL 发生了变化；还有人质疑为何个人 GitHub 账户有时比企业账户更安全，并指出 GitHub 工作流和测试是常见的攻击途径。

**标签**: `#supply-chain-security`, `#github-breach`, `#ci-cd-security`, `#package-signing`, `#redis`

---

<a id="item-2"></a>
## [CockroachDB 新版本将转为闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs 宣布 CockroachDB 的未来版本将转为闭源，不再以开源许可证提供新版本。最后一个采用 Business Source License 的版本是 v23.1.28，该版本已于 2026 年 4 月重新以 Apache-v2 许可证授权。 此举影响数据库基础设施用户，凸显了企业收紧开源许可证的广泛趋势，同时引发了对社区分支可持续性以及 AI 时代闭源代码安全性的质疑。 Oxide Computer 维护着基于 22.1 版本的分支，Cloudflare 正在招聘工程师开发其自己的 CockroachDB 分支，该分支支撑着 Durable Objects 等服务。该公告引发了关于在 AI 辅助逆向工程的背景下，闭源是否能提供有意义的“通过隐匿实现安全”的讨论。

hackernews · aghuang · Dec 18, 20:50 · [社区讨论](https://news.ycombinator.com/item?id=50957123)

**背景**: CockroachDB 是一个分布式 SQL 数据库。Cockroach Labs 此前使用限制商业使用的 Business Source License，后来将旧版本重新以 Apache 2.0 许可证授权。分支（fork）是指独立修改的代码库副本，通常在社区不同意项目方向或许可证时创建。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Fork_(software_development)">Fork (software development) - Wikipedia</a></li>
<li><a href="https://opensource.org/">Open Source Initiative – The steward of the Open Source Definition...</a></li>

</ul>
</details>

**社区讨论**: 评论者指出了 Cloudflare 招聘分支开发人员的时机，并列举了 Oxide 和 Cloudflare 现有的分支。一位专业逆向工程师认为，面对 AI 辅助分析，闭源几乎不能带来安全收益，而其他人则将此举视为单纯的商业决策。

**标签**: `#CockroachDB`, `#open-source licensing`, `#database`, `#AI security`, `#industry news`

---

<a id="item-3"></a>
## [OpenAI 发布支持全双工视频的 GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI 发布了 GPT-Live-1.2，新增全双工视频能力，使 AI 智能体能够进行实时双向视频交互。该版本让智能体可以持续接收并响应实时视频流，而不再只是处理单段录制视频。 全双工视频将多模态模型从回合制分析推向持续在线、可随时打断的交互模式，这是游戏伴侣、实时助手以及基于 MCP 连接的工具等实时智能体的关键需求。这也加剧了 OpenAI 与 Google Gemini Live 及其他全双工交互模型之间的竞争。 该公告偏宣传性质，技术细节有限；社区测试者指出，全双工视频指的是持续双向视频流，而非虚拟形象视频画面。部分用户还反映，OpenAI 近期发布的音频模型在性能上出现了退步。

hackernews · ilkkao · Dec 18, 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**背景**: 全双工交互意味着模型可以同时收听和回应，因此对话可以被随时打断，延迟可降至零点几秒；这与普通视频聊天不同，后者通常是模型接收完整请求后返回一个完成的结果。MCP（Model Context Protocol，模型上下文协议）是 Anthropic 推出的开放标准，旨在通过单一协议将 AI 智能体连接到外部数据源和工具。GPT-Live-1.2 将这两者结合，使智能体能够消费实时视频并通过基于 MCP 的工具采取行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/model-context-protocol">Introducing the Model Context Protocol \ Anthropic</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://neurocartel.com/en/blog/inclusionai-duo-v1-real-time-video-conversation">inclusionAI Duo v1: an open model for full duplex video ... | .neurocartel</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者对实际应用表现出热情，例如一位用户将 GPT-Live-1.2 接入自建的 PS5 MCP 游戏伴侣，使其能够接收完整的 H.264 视频流并随时被召唤。也有人批评 OpenAI 的产品定位不够清晰，指出音频模型似乎出现性能退步，并讨论通过 MCP 连接的智能体是否最终会让传统 PC 工具显得过时。

**标签**: `#OpenAI`, `#multimodal AI`, `#AI agents`, `#MCP`, `#real-time video`

---

<a id="item-4"></a>
## [谷歌发布 Gemini Helium 模型，取代 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

谷歌宣布推出 Gemini Helium 新模型，即日起在 Gemini API、Google Antigravity 和 AI Studio 的免费及付费层级中提供，取代此前的 Hydrogen 模型。该模型在各个思考层级上实现了更优的成本与性能，定位为面向高吞吐量工作负载的快速 AI。 此次发布是谷歌 Gemini 系列的重要模型更新，引发了大量社区讨论（597 分、479 条评论），有望增强谷歌相对于 Claude 等竞争对手的竞争力，尤其是在对延迟敏感和高吞吐量的任务上。这也凸显了业界在模型命名与区分方面的持续挑战。 Gemini Helium 拥有 100 万 token 的上下文窗口，定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，与 Hydrogen 相同。社区测试表明其行为在不同思考层级间差异明显，一项多智能体基准测试发现它是谷歌在延迟敏感型工作中表现最佳的模型。

hackernews · _hmj · Dec 18, 16:33 · [社区讨论](https://news.ycombinator.com/item?id=50953587)

**背景**: Gemini 是谷歌的大语言模型系列，该公司一直在快速发布新变体，导致命名混乱以及难以与其他厂商的模型进行比较。Gemini Helium 接替 Hydrogen，可通过 Gemini API、Google Antigravity 和 AI Studio 访问。该模型的 100 万 token 上下文窗口和按 token 计费的价格是开发者选择供应商时的关键因素。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/18/gemini-helium/">Google announces Gemini Helium to replace Hydrogen</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium : fast AI for high-volume workloads</a></li>
<li><a href="https://openrouter.ai/compare/google/gemini-helium">Gemini Helium compared to other AI models | OpenRouter</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍批评谷歌的模型命名晦涩难懂，认为这使跨厂商模型比较变得困难，还有人指出品牌认知问题：普通用户常把 Gemini 与谷歌的搜索或助手产品联系在一起。从业者 Vikrum 表示，Helium 在 KradleBench 这一多智能体 Minecraft 基准测试中是表现最佳的谷歌模型，称赞其在延迟敏感型工作中速度与智能的平衡；Simon Willison 则观察到不同思考层级之间的行为差异异常明显。

**标签**: `#AI`, `#LLM`, `#Google`, `#Gemini`, `#model release`

---

<a id="item-5"></a>
## [Anthropic 发布早期研究语言 Rattle](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic 研究员 Ben Driscoll、Rohan Yadav 和 Sujayakar 在 GitHub 上发布了 Rattle——一种开源的类 Rust 研究语言及编译器，内置用于形式化验证代码的证明助手，定位为早期研究产物。该发布在 Hacker News 上获得 562 分和 354 条评论，作者本人也在帖中直接答疑。 Rattle 体现了 Anthropic 的判断：当大语言模型编写大部分代码时，形式化验证对于保证软件的正确性与安全性至关重要，这对 AI 辅助软件开发的未来走向是一个重要信号。它的发布也加剧了一场争论：形式化验证究竟是持久的保障，还是对 AI 模型持续进步的一种“押注”。 Rattle 将类 Rust 语法与依赖类型（dependent typing）相结合，这种类型系统足以编码关于程序的逻辑断言，并宣称调试构建速度约为 Rust 的 10 倍，增量模式下从编辑到生成二进制文件不到 100 毫秒。不过，其精化定理（refinement theorem）的文档被批评为只是罗列不支持的情形，而没有清晰说明所假设的前提（例如采用何种公平性概念）。

hackernews · guybedo · Dec 18, 16:15 · [社区讨论](https://news.ycombinator.com/item?id=50953345)

**背景**: 形式化验证是指用数学方法证明代码的行为符合规范，而不仅仅依赖测试。依赖类型是一种表达能力很强的类型系统，可以编码关于程序行为的逻辑断言，让编译器在编译期检查这些断言。Rattle 明确是作为早期研究产物发布的，目的是就语言的设计思路征求反馈，而非作为生产可用的工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/anthropic-rattle-rust-like-language-ai-verification/">Anthropic introduces Rattle , a Rust-like language for verifying...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50953345">Anthropic 's Rattle Language | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者总体参与度高但持怀疑态度：有人指出精化定理的文档没有清楚说明强公平性与弱公平性等假设，导致难以评估该验证方法的适用性。也有人认为 AI 时代的新语言需要增加“人类理解”这第四大支柱，还有多位评论者分享了自己基于契约、在编译期验证的语言项目，其中包括一个名为 Cinch 的预发布项目。

**标签**: `#programming-languages`, `#compilers`, `#formal-verification`, `#anthropic`, `#research`

---

<a id="item-6"></a>
## [libjpeg-turbo 维护者就资金危机发出警告](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

libjpeg-turbo 的维护者在 GitHub 上发起讨论，质疑自己在这套代码库上投入的 17 年经验对依赖它的公司而言是否还有价值，并呼吁受益企业决定如何支持该项目。该帖在 Hacker News 上引发了 115 条评论的讨论，聚焦开源可持续性、资助模式与维护者倦怠。 libjpeg-turbo 是嵌入浏览器、操作系统和无数应用中的通用 JPEG 编解码器，因此其维护风险属于系统性基础设施问题，而非单个项目的困境。这场讨论凸显了依赖关键开源库的数十亿美元级企业与无偿维护这些库的个人之间日益扩大的鸿沟。 维护者指出，尽管浏览器开发者身处安全前线，但他已多年未收到他们提交的安全报告；有评论者对此提出异议，称 2024 年曾提交过一份报告，但其修复因作者坚持先重写代码而被推迟。评论者还提出了替代治理模式，例如类似 SQLite 的做法：代码免费，但测试套件和基准测试为付费且不公开，同时关闭 pull request。

hackernews · Y-bar · Dec 18, 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**背景**: libjpeg-turbo 是一款 JPEG 图像编解码器，利用 MMX、SSE2、NEON 和 AltiVec 等 SIMD 指令，在 x86、x86-64、ARM 和 PowerPC 系统上加速基线 JPEG 与渐进式 JPEG 的压缩和解压。由于它可以无缝替代原始 libjpeg，已成为 Linux 发行版、浏览器和移动平台的默认依赖。调查持续显示开源维护者倦怠率居高不下，研究也表明大多数关键开源库的活跃维护者不足两人。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>
<li><a href="https://voxbooster.com/blog/open-source-software-sustainability-statistics-2026/">Open Source Software Sustainability Statistics... — VoxBooster</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同问题真实且紧迫，有人预测开源将转向“单向开源”模式，即不再接受随意提交的贡献，贡献者必须经过审查并加入项目。也有人建议维护者在倦怠之前尽早选择退出方案，让各个 fork 相互竞争；同时有评论者对浏览器厂商不再报告安全问题的说法提出了反驳。

**标签**: `#open-source`, `#sustainability`, `#libjpeg-turbo`, `#maintainer-burnout`, `#software-infrastructure`

---

<a id="item-7"></a>
## [英国税务海关总署遭黑客攻击，850 万受害者未获通知](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 8.0/10

英国税务海关总署（HMRC）发生数据泄露事件，影响 850 万人，但该机构选择不通知受害者其个人数据已被窃取。此事引发了关于该机构将泄露数据归类为“低敏感度”以及未能透明披露泄露事件的争议。 此次泄露影响了数百万英国纳税人，引发了对政府问责和隐私保护的严重担忧。隐瞒通知的决定损害了公众信任，并凸显了低估看似无害的元数据对恶意行为者的价值的风险。 据报道，被盗数据包括来电者的姓名、地址以及他们联系 HMRC 的日期和时间，该机构认为这些数据敏感度低。批评者认为，这些元数据对于冒充 HMRC 的诈骗或定向广告很有价值，而为了避免“困扰”而不通知受害者的做法是家长式的。

hackernews · dp-hackernews · Dec 18, 18:20 · [社区讨论](https://news.ycombinator.com/item?id=50955223)

**背景**: HMRC 是负责征税和管理其他公共服务的英国政府部门。根据英国 GDPR，组织必须在可能危及个人权利的泄露发生后 72 小时内通知信息专员办公室（ICO），并在存在高风险时不得无故延迟地通知受影响的个人。ICO 可以对违规行为发出谴责和罚款，该机构对此事件的处理正因潜在违规而受到审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://halvertonandco.com/blog/dpdp-breach-notification-uk-gdpr-72-hours-compared-indian-vendors/">DPDP Breach Notification vs UK GDPR ’s 72 Hours | Halverton & Co.</a></li>
<li><a href="https://www.techmonitor.ai/technology/cybersecurity/hmrc-warned-cyber-breach-could-cost-billions-as-tax-return-deadline-approaches-4793452">HMRC warned cyber breach could cost billions, as tax... - Tech Monitor</a></li>

</ul>
</details>

**社区讨论**: 评论者强烈批评 HMRC 将泄露数据描述为低敏感度，认为姓名、地址和联系时间是冒充诈骗和定向广告的绝佳材料。其他人比较了各税务机构的安全实践，指出加拿大税务局有更严格的登录措施，并质疑完整的谴责文本是否公开可用。

**标签**: `#data breach`, `#privacy`, `#government`, `#HMRC`, `#cybersecurity`

---

<a id="item-8"></a>
## [NoModem 在 5 美元 ESP32-S3 上实现无调制解调器芯片、无 SIM 卡的 LTE 通信](https://github.com/jonathanmuller/NoModem) ⭐️ 8.0/10

开源项目 NoModem 展示了如何在 5 美元的 ESP32-S3 微控制器上实现 LTE 通信：将其 Wi-Fi 射频改造为软件定义的 LTE 手机，并配合 SoftSIM，支持真实的 IP、UDP 和 TCP 套接字以及仅接收模式的蜂窝扫描器。整个过程无需专用调制解调器芯片或实体 SIM 卡。 这项工作挑战了蜂窝连接必须依赖昂贵调制解调器硬件和 SIM 卡的假设，对气隙安全、嵌入式无线研究和监管合规具有重大影响。它表明廉价的现成微控制器有可能连接真实移动网络，这可能会影响组织保护隔离网络的方式。 该实现运行在 ESP32-S3（240 MHz 32 位 CPU）上，利用其 Wi-Fi 射频进行 LTE 信号处理，项目指出它无法覆盖 850/900 MHz 频段。它包含 SoftSIM（本质上是 eSIM 转储），并警告应在实验室环境中使用，发送一个小数据包大约需要 2 秒。

hackernews · goodburb · Dec 18, 05:40 · [社区讨论](https://news.ycombinator.com/item?id=50947421)

**背景**: LTE 调制解调器传统上依赖带有专用信号处理核心（如 VLIW DSP）的硬件来处理复杂的 LTE 协议栈。ESP32-S3 是一款集成 Wi-Fi 和蓝牙的低成本微控制器，通常不用于蜂窝通信。NoModem 重新利用 Wi-Fi 射频并在软件中实现 LTE 协议栈，使用 SoftSIM 在没有实体 SIM 卡的情况下进行认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jonathanmuller/NoModem">jonathanmuller/NoModem: LTE on a $5 ESP 32 - S 3 : no modem chip ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50947421">NoModem – LTE on a $5 ESP 32 - S 3 : no modem chip , no SIM card</a></li>

</ul>
</details>

**社区讨论**: 评论者强调了气隙安全影响，指出被攻陷的设备可能利用此类连接外泄数据，并质疑在生产网络中使用随机 IMEI 或 SoftSIM 的合法性与实用性。其他人指出低端手机长期以来都在固件中进行信号处理，因此这在理论上可行，而一些人则担心网络干扰以及 LTE 实验室设备的高昂成本。

**标签**: `#LTE`, `#ESP32-S3`, `#embedded security`, `#wireless communications`, `#air-gap security`

---

<a id="item-9"></a>
## [Git LFS .lfsconfig 伪装键绕过导致 clone 即任意命令执行](https://xz.aliyun.com/news/93710) ⭐️ 8.0/10

针对 CVE-2026-105803 的详细复现与根因分析表明，仓库内 .lfsconfig 中的伪装键可绕过 Git LFS 的键过滤，在 git clone 时触发任意命令执行。作者在 git-lfs 3.8.0 与 git 2.52.0 环境中用 lfs.customtransfer.testcustom.path.access 和 remote.lfs.customtransfer.testcustom.path.lfsurl 两个伪装键完成利用，并逐行拆解了 v3.8.1 的官方修复。 由于该利用在普通的 git clone 过程中自动触发，任何安装了 Git LFS 并克隆不可信仓库的开发者或 CI 系统都可能被入侵，构成严重的供应链风险。该漏洞影响从 v1.3.0 到 v3.8.1 之前的 Git LFS 版本，跨度约十一年。 绕过之所以成立，是因为 Git LFS 的白名单过滤按键名结构特征（段数与末段值）判定放行，而 transfer adapter 注册处使用未锚定正则按键名子串取值，两层判据叠加即被绕过。文中附有拷走即可复跑的 PoC，并用未伪装键作对照闭合因果链，同时指出公开 PoC 降低了利用门槛。

rss · Aliyun Xianzhi Community · Dec 18, 08:11

**背景**: Git LFS（Large File Storage）是一个 Git 扩展，它把视频、数据集、图形等大文件在仓库中替换为文本指针，而将实际内容存放在远程服务器上。它支持自定义传输适配器（custom transfer adapter），通过 lfs.customtransfer 等配置键指定用于传输文件的可执行程序路径。由于 .lfsconfig 位于仓库内部，Git LFS 会限制其中哪些键可以从不可信来源安全加载，而本漏洞正是这一白名单的缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cvereports.com/reports/CVE-2026-105803">CVE - 2026 - 105803 : CVE - 2026 - 105803 : Arbitrary... | CVEReports</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-105803/">CVE - 2026 - 105803 : Git LFS Command Execution, Fix Status</a></li>
<li><a href="https://deepwiki.com/git-lfs/git-lfs/5-configuration">Configuration | git - lfs / git - lfs | DeepWiki</a></li>

</ul>
</details>

**标签**: `#Git LFS`, `#CVE-2026-105803`, `#supply-chain security`, `#arbitrary command execution`, `#vulnerability reproduction`

---

<a id="item-10"></a>
## [JPCERT/CC 警告 Node.js 内置 V8 的 JSON.parse() 存在内存破坏漏洞](https://www.jpcert.or.jp/at/2026/at260041.html) ⭐️ 8.0/10

JPCERT/CC 发布了编号为 AT260041 的公告，警告 Node.js 内置的 V8 引擎在 JSON.parse() 实现中存在严重的内存破坏漏洞 CVE-2026-143945。该漏洞影响搭载 V8 14.6 的 Node.js 26.0.0 至 26.15.0 版本，并已在 Node.js 26.15.1 中修复。 JSON.parse() 是几乎所有 Node.js 应用都会用到的核心函数，其中的内存破坏漏洞可能被利用实现远程代码执行，影响范围极为广泛。由于 Node.js 在生产后端和工具链中部署广泛，管理员需要尽快识别并修补受影响的版本。 当 JSON.parse() 拒绝某些深度嵌套的畸形文档时，V8 解析器的内部状态会变得不一致，从而引发内存破坏；Node.js 26.15.1 是修复版本。GitHub 上已发布一个故意留有漏洞的最小化 JSON 服务，供测试者对比存在漏洞的版本（26.0.0–26.15.0）与已修复版本（26.15.1+）。

rss · JPCERT Alerts · Dec 18, 06:31

**背景**: V8 是驱动 Node.js 的 JavaScript 引擎，而 JSON.parse() 是将 JSON 文本转换为 JavaScript 对象的标准内置函数。Node.js 26 内置了 V8 14.6，因此引擎解析器中的缺陷会直接影响解析不可信 JSON 输入的 Node.js 应用。JPCERT/CC 是日本的计算机应急响应团队，负责发布公告以帮助组织应对广泛使用软件中的漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability">Node.js — Node.js 26.15.1 fixes a critical vulnerability in JSON . parse</a></li>
<li><a href="https://www.aikido.dev/blog/nodejs-json-parse-rce-cve-2026-143945">Critical Node.js JSON . parse () RCE, affected versions and how to fix it...</a></li>
<li><a href="https://github.com/badrelhouari/cve-2026-143945">GitHub - badrelhouari/ cve - 2026 - 143945 · GitHub</a></li>

</ul>
</details>

**标签**: `#vulnerability`, `#Node.js`, `#V8`, `#memory-corruption`, `#JPCERT`

---

<a id="item-11"></a>
## [Meta 发布 Muse Glimmer 1.5 开源视觉模型](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta 发布了 Muse Glimmer 1.5，这是一个拥有 300 亿参数的稠密开源权重语言模型，视觉能力得到提升，并已在 Hugging Face 上直接提供。此次发布是对初代 Muse Glimmer 的增量更新，社区成员指出其在图像转 HTML 任务上有显著进步，基准测试表现与 Mistral 5 Nano 相当。 此次发布凸显了开源权重模型的快速发展势头，为开发者提供了一个可用于多模态任务（如文档和屏幕理解）的、可在本地运行的有力替代方案。它也加剧了开源模型之间的竞争，用户已将其与 Mistral 5 Nano 和 Qwen4-35B-A3B 进行对比。 作为稠密 300 亿参数模型，Muse Glimmer 1.5 在相同硬件上可能比 Mistral 5 Nano 的激活 70 亿参数运行得更慢，不过 Mistral 5 Nano 本身也需要大量显存。一项独立的图像转 HTML 评估发现，它相比 1.0 版本有巨大改进，但在生产级工作中仍仅属“勉强可用”，能捕捉基本结构但缺乏精细度。

hackernews · giancarlostoro · Dec 18, 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**背景**: 开源权重模型会公开可下载的参数，使任何人都能在本地运行、微调或部署，而不仅限于通过托管 API 使用。稠密模型对每个 token 都会激活全部参数，而像 Qwen4-35B-A3B 这样的混合专家（MoE）模型只激活其中一部分，以计算效率换取容量。此类模型的视觉能力使其能够完成读取截图、将图像转换为 HTML 或其他结构化输出等任务。

**社区讨论**: Hacker News 的评论者总体持积极态度，有人指出开源权重模型“确实正在腾飞”，另一人称赞初代 Muse Glimmer 比预期更有用。一位评测者称图像转 HTML 的改进巨大但仍“勉强可用”，其他人则提到 Artificial Analysis 的评估和 Unsloth 的早期支持，并认为它相比 Qwen4-35B-A3B 表现不错。

**标签**: `#open-weights`, `#LLM`, `#Meta`, `#vision`, `#model-release`

---

<a id="item-12"></a>
## [chonk.cpp 在单张 RTX 3090 上以 107.9 tok/s 运行 95B Mistral 5 Nano](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

一个 Show HN 帖子介绍了 chonk.cpp，这是一个本地推理引擎，能够在单张 RTX 3090 上以 107.9 tokens/s 的速度运行 950 亿参数的 Mistral 5 Nano 混合专家模型。作者还发布了 v1.1 更新，在使用 Q8_0 量化和 MTP-2 的情况下，将 32K 上下文的预填充速度从 412.51 提升到 1,625.37 tok/s，解码速度从 67.63 提升到 79.33 tok/s。 在消费级 GPU 上以超过 100 tokens/s 的速度运行 950 亿参数级别的模型，使高吞吐量的本地推理对没有数据中心硬件的爱好者和中小团队变得触手可及。这也凸显了混合专家架构（每个 token 仅激活一小部分参数）如何让超大模型在 24GB 级别的显存预算下变得实用。 这些基准数据来自作者自己在 Q8_0 和 Q6_K 量化以及 MTP-2 下的运行，使用的提示词重复一段文字和一个带有变化记录编号的 Python 函数，因此尚未经过独立验证。该项目较为小众，所报告的数据在很大程度上取决于量化级别、上下文长度和提示词构成。

hackernews · V3sr · Dec 18, 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**背景**: Mistral 5 Nano 是一个开放权重的 950 亿参数混合专家模型，约有 67 亿活跃参数，由 Mistral 与 NVIDIA 通过 Nemotron Coalition 联合预训练，并由 Mistral 进行后训练，面向高吞吐量、对延迟敏感的工作负载。由于每个 token 只激活一小部分专家，混合专家模型的运行速度可以远高于其总参数量所暗示的水平，尤其是在专家被卸载到系统内存时。像 llama.cpp 和 chonk.cpp 这样的本地推理引擎旨在从 RTX 3090 这类 24GB 消费级 GPU 中榨取最大吞吐量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-nano">Mistral 5 Nano - Intelligence, Performance & Price... | Artificial Analysis</a></li>
<li><a href="https://labomaru.com/en/news/20261216-5133a2/">Mistral releases Mistral 5 Nano Preview on Hugging Face | Labomaru</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持积极态度，并报告在其他硬件上复现了结果：一位用户在 RTX 4090 上获得了约 70 tokens/s，另一位用户在 Radiance 环境下用单张 R9700 达到了约 60 t/s 的解码速度和 3.2k t/s 的预填充速度。其他人则提出了实际问题，例如 950 亿参数的模型能否装进 32GB 显存加 64GB DDR5 内存，以及 Mistral 5 Nano 的视觉支持和 MoE 卸载是否使其相比 Qwen3.8 和 Inkling-2-Mini 等更小的模型更值得一试。

**标签**: `#local-inference`, `#LLM`, `#MoE`, `#GPU-optimization`, `#Show HN`

---

<a id="item-13"></a>
## [Immich v4.0 发布：自托管照片备份的重大更新](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich 发布了 4.0 版本，这是其自托管照片和视频备份平台的一次重大更新。该版本标志着这个开源项目的一个重要里程碑，它被视为注重隐私的 Google Photos 替代方案。 Immich 是最受欢迎的自托管照片管理解决方案之一，在 GitHub 上拥有超过 10.2 万颗星，此次重大版本发布影响着大量希望摆脱 Google 照片存储的用户社区。该更新引发了关于备份可靠性、迁移路径以及自托管家庭媒体实际权衡的讨论。 此次发布是一个主版本号升级，意味着可能存在破坏性变更或重大新功能，但摘要中未提供具体技术细节。社区讨论指出，目前备份和恢复需要停止容器并编写自定义 shell 脚本，这对非技术用户来说仍是一个痛点。

hackernews · crtasm · Dec 18, 21:51 · [社区讨论](https://news.ycombinator.com/item?id=50957839)

**背景**: Immich 是一个开源的自托管照片和视频备份解决方案，提供自动备份、AI 驱动的搜索、人脸识别和多用户共享功能，定位为 Google Photos 和 Apple Photos 的隐私替代品。自托管意味着用户在自己的硬件或云服务器上运行软件，从而完全控制自己的数据，但也需要自行管理备份、更新和网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ossbase.co/immich">Immich : Open Source Alternative to Google Photos , Apple... | ossbase</a></li>
<li><a href="https://alternativeto.net/software/immich/about/">Immich : Self - hosted private photo backup and... | AlternativeTo</a></li>
<li><a href="https://hostly.sh/apps/immich/">Immich - Self - Hosted Google Photos Alternative | Open Source...</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞 Immich 的响应速度和可靠性，有几位表示已完全从 Google Photos 迁移过来。一个主要担忧是面向非技术家庭成员的备份和恢复复杂性，一位用户呼吁提供简单的“配偶去世”恢复模式。其他人讨论了从 PhotoPrism 迁移、Tailscale 连接问题以及封装 restic 的第三方备份工具。

**标签**: `#self-hosted`, `#open-source`, `#photo-management`, `#release`, `#backup`

---

<a id="item-14"></a>
## [谷歌 LiteRT 加速器提升桌面端 Gemma 4 运行速度](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

谷歌宣布推出新的 LiteRT 加速器，可为 Gemma 4 模型在桌面端提供更快、更节能的推理能力，其中包括对 Apple Neural Engine 的支持。在搭载 M4 Pro 的 MacBook Pro 上，运行于 Apple Neural Engine 的便携版 Gemma 4 E2B 模型完成文档摘要任务时，速度比 LiteRT 的 GPU 路径快 1.5 倍，能耗降低 13.2 倍。 这些提升使消费级笔记本电脑上的本地端侧 AI 推理更加实用且更省电，有望推动小型开放模型在摘要等日常任务中的普及。这也表明桌面 AI 运行时对 NPU 类加速器的支持正在增强，而 Apple Silicon 等边缘硬件此前在这一领域尚未被充分利用。 该基准测试偏重预填充阶段，将 16k 个 token 摘要为 128 个 token，这正好发挥了 NPU 在矩阵运算密集的预填充任务上的优势，而 NPU 的解码性能仍落后于 GPU。在共享内存设备上，开发者理论上可以用 NPU 做预处理、用 GPU 做解码。

hackernews · xnx · Dec 18, 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**背景**: LiteRT（原 TensorFlow Lite）是谷歌的高性能端侧机器学习和生成式 AI 框架，用于在手机、桌面和边缘设备上本地运行模型。Gemma 4 是谷歌 DeepMind 推出的轻量级开放模型系列，基于与 Gemini 相同的研究和技术构建，面向推理、智能体工作流、编程和多模态理解。Apple Neural Engine 是 Apple Silicon 上的固定功能加速器，针对矩阵乘法和卷积运算进行了优化，每瓦效率高，但灵活性不如 GPU。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.google.com/edge/litert/overview">Getting started with LiteRT | Google AI Edge | Google for Developers</a></li>
<li><a href="https://deepmind.google/models/gemma/gemma-4/">Gemma 4 is a family of open models , purpose-built for advanced...</a></li>
<li><a href="https://contracollective.com/blog/gpu-vs-apple-neural-engine-local-llm-inference-m5-max-2026">GPU vs Apple Neural Engine for Local LLM Inference on M5 Max...</a></li>

</ul>
</details>

**社区讨论**: 评论者对节能效果印象深刻，并指出在业界过度关注编程类大模型的背景下，较小的 Gemma 模型被低估了。有人指出偏重预填充的基准测试正是 NPU 的强项，而 NPU 的解码性能仍不及 GPU；也有人乐见消费级硬件能以可用的 token 速率运行中等智能水平的模型。还有少数低质量评论只是在追问 Gemma 5 何时发布。

**标签**: `#AI inference`, `#Gemma`, `#LiteRT`, `#local LLM`, `#edge AI`

---

<a id="item-15"></a>
## [博客文章批评 AI 基准测试可靠性，引发社区热议](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

一篇题为《谎言、该死的谎言与 AI 基准测试》的博客文章指出，许多 AI 基准测试不可靠且实际用途有限，在 Hacker News 上引发了 476 分、174 条评论的热烈讨论。 这场讨论凸显了人们日益担忧排行榜分数可能无法预测模型在真实世界中的表现，这会影响研究人员、开发者和组织选择和评估大语言模型的方式。 评论者指出，前沿模型的能力分布“参差不齐”，未饱和的基准测试往往测试模型容易失败的任务，而编程基准测试容易受到模型轻易通过隐藏测试或猜测测试内容的影响。

hackernews · matt_d · Dec 18, 08:44 · [社区讨论](https://news.ycombinator.com/item?id=50948647)

**背景**: AI 基准测试是用于比较模型能力的标准化测试，但存在已知问题，如数据污染（测试数据泄漏到训练中）、饱和（分数达到上限效应）和构念效度（分数是否衡量了其声称的内容）。这些问题可能使高基准分数成为真实世界表现的误导性指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://understandingmachine.com/wiki/benchmark-overfitting/">Benchmark Overfitting : When the Model... — Understanding Machine</a></li>
<li><a href="https://rotalabs.ai/blog/statistical-rigor-llm-evaluation/">Statistical Rigor in LLM Evaluation</a></li>
<li><a href="https://www.bestaiweb.ai/saturation-contamination-and-construct-validity-the-technical-limits-of-ai-benchmarks/">Why High AI Benchmark Scores Lie About Real Performance</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论普遍认同这一批评：评论者认为基准测试对实际模型选择毫无用处，AI 缺乏成熟科学所具备的实验严谨性，并且由于测试作弊和猜测隐藏测试等问题，构建公平的编程基准测试比听起来更难。

**标签**: `#AI benchmarks`, `#model evaluation`, `#LLM`, `#AI research`, `#experimental rigor`

---

<a id="item-16"></a>
## [学术会议不堪重负，同行评审体系濒临崩溃](https://rohan.padhye.org/posts/peer-review-is-broken.html) ⭐️ 7.0/10

Rohan Padhye 的一篇文章指出，学术会议已经不堪重负，同行评审体系正在崩溃；这一观点在 Hacker News 上引发了热烈讨论（86 分、65 条评论），聚焦于 AI 生成论文和 AI 辅助评审。讨论中提到，目前有不可忽视比例的审稿人被怀疑提交了低质量、由大语言模型生成的评审意见。 同行评审的崩溃威胁到支撑科学出版的质量控制机制，影响研究人员、研究生招生、教师招聘和终身教职评定。随着 AI 生成投稿激增，会议和期刊必须重新思考评估方式，可能转向 AI 辅助评审、发表后评审或以撤稿为基础的质量衡量标准。 一位评论者报告称，其所在领域某主要会议的投稿量在过去几年中翻了一倍多；另一位评论者指出，像 Astra 这样的 AI 工具能够生成高质量评审，彻底检查公式和证明，并发现被忽视的相关工作。讨论还提出了对审稿人圈子、诚信问题的担忧，以及将撤稿正常化作为质量信号的必要性。

hackernews · jruohonen · Dec 18, 16:48 · [社区讨论](https://news.ycombinator.com/item?id=50953837)

**背景**: 同行评审是专家在发表前评估研究投稿的过程，是科学质量控制的基石。学术会议和期刊依赖志愿审稿人，但 AI 生成内容和投稿量的快速增长已使这一以人为中心的体系不堪重负。近期研究探讨了 LLM 辅助评审是否会抬高录用率，以及 AI 生成的论文能否在双盲评审中不被发现地通过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2508.04586v3">Position: The Current AI Conference Model is Unsustainable!</a></li>
<li><a href="https://www.researchgate.net/publication/396629297_The_AI_Review_Lottery_Widespread_AI-Assisted_Peer_Reviews_Boost_Paper_Scores_and_Acceptance_Rates">The AI Review Lottery: Widespread AI- Assisted Peer Reviews Boost...</a></li>
<li><a href="https://news.skrew.ai/ai-generated-research-papers-peer-review-crisis/">AI - Generated Research Papers Break Peer Review Process</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为人类评审无法跟上 AI 生成内容的速度，一些人主张应由 AI 来评审 AI，并认为当前一代模型能产出优于许多人类评审的意见。另一些人强调投稿量膨胀是结构性问题，招聘和终身教职的评估标准如今成为悬而未决的问题，学术界需要更坦然地接受撤稿和基于可复现性的质量衡量标准。

**标签**: `#peer-review`, `#academic-publishing`, `#AI`, `#LLM`, `#research-integrity`

---

<a id="item-17"></a>
## [VPS 服务商 Contabo 遭遇安全入侵，用户质疑事件严重性](https://chalmovsky.com/posts/contabo) ⭐️ 7.0/10

一篇博客文章和 Hacker News 讨论报道称，知名低价 VPS 服务商 Contabo 的系统遭到未经授权的访问，作者声称 33 天内未收到任何通知。但有评论者反驳这一说法，并引用 Contabo 于 2026 年 11 月 17 日发出的邮件，称其于 2026 年 11 月 14 日检测到未经授权访问，且该访问已被阻止。 该事件影响了一家被广泛使用的低价 VPS 服务商，给依赖 Contabo 托管网站、游戏和业务负载的客户带来了供应链和信任方面的担忧。它也凸显了不清晰的入侵披露会如何削弱人们对云托管服务商的信心。 作者关于 33 天没有沟通的说法被一封日期为 2026-11-17 9:02 CET 的客户邮件反驳，该邮件称于 2026 年 11 月 14 日星期六检测到未经授权访问，且访问已被阻止。另一位评论者指出，Contabo 此前在购买 VPS 时曾要求通过电子邮件发送身份证明文件，这引发了攻击者是否已获取此类数据的担忧。

hackernews · chalmovsky · Dec 18, 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50951711)

**背景**: VPS（虚拟专用服务器）是一种托管服务，在共享物理服务器上为客户提供隔离的虚拟环境，通常具有 root 访问权限，比共享主机拥有更多控制权。由于许多小企业和爱好者依赖 VPS 服务商来托管网站、应用和游戏服务器，服务商遭到入侵可能会泄露客户数据，并削弱人们对托管供应链的信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://1gbits.com/blog/the-ultimate-beginners-guide-to-vps-hosting/">The Ultimate Beginner’s Guide to VPS Hosting: Everything You Need...</a></li>
<li><a href="https://www.fasthosts.co.uk/virtual-private-servers">Virtual Private Servers | VPS Hosting | Web Hosting On... | Fasthosts</a></li>

</ul>
</details>

**社区讨论**: 评论者对该入侵事件和 Contabo 的可靠性表示担忧，其中一人通过分享实际通知邮件反驳了“没有沟通”的说法，另一人警告称通过电子邮件发送的身份证明文件现在可能已泄露。其他人指出，Contabo 的低价伴随着服务器质量和可信度方面的取舍，并质疑企业能否依赖一家数据可能被恶意删除的服务商。

**标签**: `#security-incident`, `#VPS`, `#Contabo`, `#breach`, `#cloud-security`

---

<a id="item-18"></a>
## [德国联邦议院批准 ISP 保留 IP 地址](https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328) ⭐️ 7.0/10

2026 年 6 月 24 日，德国联邦议院批准了一项要求互联网服务提供商保留 IP 地址的法律，政府称此举旨在打击网络犯罪。这一决定是在多年围绕数据保留的法律拉锯之后作出的，并引发了隐私倡导者的强烈批评。 该法律为欧盟成员国在欧盟法院 2014 年废除原《数据保留指令》后能在多大程度上实施有限数据保留树立了先例。它直接影响每一位德国互联网用户，并可能引发向欧盟法院提起的进一步法律挑战。 据报道，政府将保留期限定为三个月，认为这是法院能够容忍的上限，因为此前的裁决要求保留必须是“有限的”，却未界定该词的含义。批评者认为，对所有 IP 地址进行大规模保留并非针对严重犯罪，因此与欧盟法律相冲突。

hackernews · ratio53 · Dec 18, 11:30 · [社区讨论](https://news.ycombinator.com/item?id=50950000)

**背景**: IP 地址是计算机在互联网上通信时使用的数字标识，ISP 可以记录某一时刻哪个用户使用了哪个地址。德国早在 2009 年就曾尝试强制数据保留，当时引发了大规模公众抗议；欧盟最初的《数据保留指令》也因侵犯基本权利于 2014 年被欧盟法院废除。此后欧盟法院的裁决认为，只有在针对严重犯罪且范围有限的情况下，数据保留才可能被允许。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328">Einführung einer IP -Adressspeicherung... - Deutscher Bundestag</a></li>
<li><a href="https://en.wikipedia.org/wiki/Data_retention">Data retention - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mass_surveillance">Mass surveillance - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致持批评态度，指出与 2009 年的强烈抗议相比，此次媒体报道出奇地少，并预测该法律将在欧盟层面受到挑战并被废除。一些人指出政府正在试探法院所设护栏的边界，另一些人则认为各政党在数字政策上分歧明显，选民应关注究竟是谁投票支持了这项措施。

**标签**: `#privacy`, `#surveillance`, `#data-retention`, `#EU-law`, `#Germany`

---

<a id="item-19"></a>
## [CISA 将 10 个在野利用漏洞加入 KEV 目录](https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog) ⭐️ 7.0/10

CISA 基于在野利用证据，将 10 个漏洞加入已知被利用漏洞（KEV）目录，其中包括 8 个 Mitel MiCollab 漏洞（SQL 注入、操作系统命令注入、危险文件上传、硬编码凭据和权限提升）以及 2 个 Acronis Backup 漏洞（不当授权和操作系统命令注入）。 KEV 目录是真实在野利用的权威信号，本批次值得关注之处在于集中出现多个可串联利用的 Mitel MiCollab 漏洞，可能使暴露在外的协作服务器被完全攻陷。根据约束性操作指令 BOD 26-04，联邦文职机构必须优先快速修复公网暴露资产上的这些 CVE，CISA 也鼓励所有组织采用同样的基于风险的修复策略。 列入的 CVE 包括 CVE-2026-146857、CVE-2026-146859、CVE-2026-146868、CVE-2026-146879、CVE-2026-146888、CVE-2026-152070、CVE-2026-152079、CVE-2026-155111、CVE-2026-155112 和 CVE-2026-155117；BOD 26-04 仅适用于联邦文职行政机构，并要求机构检查系统在打补丁前是否已被入侵。CISA 通过 KEV 提名表单接受新增条目提名，提名需提供 CVE 编号、利用证据和明确的缓解指引。

rss · CISA Cybersecurity Advisories · Dec 18, 12:00

**背景**: 已知被利用漏洞（KEV）目录是 CISA 发布的公开清单，收录有在野利用证据的漏洞；被收录是重要的优先级信号，但本身并不能证明漏洞在补丁发布前就已被利用。约束性操作指令 BOD 26-04《基于风险优先安排安全更新》为联邦文职行政机构确立了漏洞管理要求，并强化了 KEV 目录在优先快速修复公网暴露资产上高风险 CVE 方面的作用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aneo.io/blog/2026-zero-day-vulnerabilities-ai-incident-response">2026 Zero-Day Vulnerabilities : August Update | aneo</a></li>
<li><a href="https://tml.news/stories/cisa-puppet-server-flaw-federal-catalog/">CISA Adds Exploited Puppet Server Flaw To Federal Catalog — TML</a></li>

</ul>
</details>

**标签**: `#CISA KEV`, `#actively exploited vulnerabilities`, `#Mitel MiCollab`, `#vulnerability management`, `#threat intelligence`

---

<a id="item-20"></a>
## [Windows PPL 绕过：非 PPL 进程如何挂起 EDR](https://xz.aliyun.com/news/93711) ⭐️ 7.0/10

阿里云先知平台发布的一篇技术深度分析探讨了非 PPL 进程 System Informer 如何在未开启 UAC 的情况下挂起受 PPL 保护的 EDR 进程（如 DefenderSessionHelper.exe）。作者通过对 System Informer 进行逆向工程和调试，判断该能力是借助内核功能还是存在某种漏洞。 这项研究意义重大，因为 PPL 是 Windows 的核心安全边界，旨在阻止包括管理员在内的任何主体篡改关键安全进程；任何能让普通进程挂起 EDR 组件的机制都会削弱终端防御。该发现对加固 EDR 自我保护的防御方以及研究 EDR 绕过技术的攻击方都具有参考价值。 文章结构允许读者直接阅读第 4 节的逆向调试内容，并在遇到不理解的原理和代码时再回看背景知识部分。由于提供的摘录被截断，最终的根本原因结论以及该技术的相关限制在现有内容中并未完整呈现。

rss · Aliyun Xianzhi Community · Dec 18, 07:22

**背景**: 保护进程（PP）概念最早在 Windows Vista 中引入，随后 Windows 8.1 又引入了轻量级保护进程（PPL）作为更轻量的变体。PPL 旨在保护关键系统组件和安全软件（如杀毒服务、LSASS、DRM 和游戏反作弊）免受篡改、代码注入和内存读取，即使是管理员用户也无法操作。System Informer（原 Process Hacker）是一款自带内核驱动的进程监控工具，这也是它能够对受保护进程执行操作值得关注的原因之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepwiki.com/gabriellandau/PPLFault/2-core-concepts">Core Concepts | gabriellandau/PPLFault | DeepWiki</a></li>
<li><a href="https://medium.com/@sabzevariemohammad09/unlocking-windows-protected-processes-a-deep-dive-into-ppl-and-signer-levels-dbab88eca954">“Unlocking Windows Protected Processes : A Deep Dive into PPL ...”</a></li>
<li><a href="https://systeminformer.com/">System Informer</a></li>

</ul>
</details>

**标签**: `#Windows Security`, `#PPL`, `#EDR Bypass`, `#Reverse Engineering`, `#Process Protection`

---

<a id="item-21"></a>
## [Unit 42：The Com 利用身份劫持实施云勒索](https://unit42.paloaltonetworks.com/identity-extortion-cloud-lateral-movement/) ⭐️ 7.0/10

Unit 42 发布了一份威胁情报分析，详细描述了与 The Com 有关联的攻击者如何劫持企业身份，在云环境中进行横向移动并实施勒索。该报告还提供了检测指南，旨在帮助防御者识别这类以身份为中心的入侵模式。 该研究凸显了勒索行动正从传统的文件服务器勒索软件转向针对云和 SaaS 平台的身份驱动型攻击，在这类攻击中，被盗凭据无需恶意软件即可获得广泛访问权限。依赖云身份提供商和 SaaS 应用的组织应将身份控制视为防御勒索的首要防线。 该分析是 Palo Alto Networks 旗下 Unit 42 威胁研究团队发布的一手报告，但公开摘要仅为简短预告，未包含具体的失陷指标、战术技术与程序（TTP）或受害者细节。建议防御者查阅完整文章以获取摘要中提到的检测指南。

rss · Palo Alto Unit 42 · Dec 18, 15:00

**背景**: The Com 是一个组织较为松散的 cybercrime 网络，与网络伤害团体以及 ShinyHunters 等高调数据窃取行为者有关联，后者自 2019 年以来一直活跃。横向移动是指攻击者从初始立足点转向其他系统和账户的技术，在云环境中，这种移动越来越依赖被劫持的身份而非恶意软件。近期的勒索活动，包括与 Snowflake 相关的入侵和 Salesforce 数据勒索事件，都针对 CRM、协作和身份平台，反映出向以 SaaS 为中心的勒索转变的更广泛趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2024/09/the-dark-nexus-between-harm-groups-and-the-com/">The Dark Nexus Between Harm Groups and ‘ The Com ’ – Krebs on...</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cloud-lateral-movement-techniques/">Navigating the Cloud : Exploring Lateral Movement Techniques</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/shinyhunters-2025-fortune-500-salesforce-data-extortion/">ShinyHunters 2025: Fortune 500 Salesforce Data Extortion Explained</a></li>

</ul>
</details>

**标签**: `#threat intelligence`, `#extortion`, `#identity security`, `#cloud security`, `#lateral movement`

---

<a id="item-22"></a>
## [AWS 安全博客：检测并防御 ARTEX AI 智能体入侵](https://aws.amazon.com/blogs/security/how-to-detect-and-defend-against-artex-ai-agent-activity-in-your-aws-environment/) ⭐️ 7.0/10

AWS 安全博客发布文章，说明威胁行为者如何利用 AI 智能体编排器自动化云入侵，并为 AWS 环境提供实用的检测与防御指导。文章描述了一个编排器控制层：规划智能体决定下一步行动，工作智能体则执行攻击工具。 AI 编排的入侵降低了攻击者的技能门槛，使与国家关联的团体和以经济利益为动机的团体能够以机器速度发动复杂的云攻击。AWS 客户和安全团队需要针对这一新兴威胁向量调整检测与响应策略。 该指南侧重于在 AWS 环境中检测和防御由编排器驱动的活动，其中规划智能体在 AI 智能体团队及其工具之间路由任务。文章是一份防御性操作指南，而非披露某个具体的新漏洞，且未包含社区讨论。

rss · AWS Security Blog · Dec 19, 00:58

**背景**: AI 智能体编排器是跨多个 AI 智能体及其工具进行规划、路由和治理任务的控制层，使攻击者能够自动化网络杀伤链的各个阶段。开源渗透测试框架可以编排 LLM 智能体以大规模执行传统攻击阶段，安全研究人员已报告 ARTEX 等 AI 原生渗透框架针对 AWS 环境的真实活动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/adapting-to-ai-penetration-testing-orchestrators/">Adapting to AI penetration testing orchestrators : The... | Cloudflare Blog</a></li>
<li><a href="https://aisafetyhot.com/en/items/yaimo4ma3x1imw6mjei66e7uj">Datadog tracks ARTEX : AI agent framework's attack activity in AWS ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#cloud security`, `#AWS`, `#threat detection`, `#defensive security`

---

<a id="item-23"></a>
## [Cloudflare 分析 RIPE NCC RPKI 故障对 BGP 路由的影响](https://blog.cloudflare.com/bgp-during-rpki-outage/) ⭐️ 7.0/10

2026 年 11 月 18 日，RIPE NCC 发布了一份续期后的 RPKI 信任锚证书，导致部分网络出现 RPKI 故障；Cloudflare 随后发布分析文章，探讨此次故障对 BGP 路由的影响并提出未来的缓解措施。 由于越来越多的网络运营商使用 RPKI 路由源验证（ROV）来过滤无效的 BGP 宣告，RPKI 验证链一旦发生故障，可能使合法路由被标记为无效或未知，从而影响相关网络的路由，并凸显依赖单一信任锚所带来的运营风险。 此次故障源于 RIPE NCC RPKI 信任锚证书的续期，依赖方通过信任锚定位器（TAL）使用该证书来验证 RIPE NCC 仓库中的证书和 ROA；Cloudflare 的文章分析了由此产生的 BGP 影响并提出缓解措施，但摘要中提供的技术细节有限。

rss · Cloudflare Blog · Dec 18, 16:45

**背景**: RPKI（资源公钥基础设施）是一个密码学框架，网络运营商可借助签名的路由源授权（ROA）验证某个自治系统是否有权宣告特定 IP 前缀。包括 RIPE NCC 在内的各区域互联网注册管理机构都运营着一个作为验证链根的信任锚，依赖方通过信任锚定位器（TAL）来定位并验证信任锚证书。随后，RPKI 路由源验证（ROV）会将 ROA 与 BGP 宣告进行比对，以过滤无效路由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ripe.net/manage-ips-and-asns/resource-management/rpki/ripe-ncc-rpki-trust-anchor-structure/">RIPE NCC RPKI Trust Anchor Structure — RIPE Network...</a></li>
<li><a href="https://www.rfc-editor.org/rfc/rfc9691.xml">A Profile for Resource Public Key Infrastructure ( RPKI ) Trust Anchor ...</a></li>
<li><a href="https://rpki-monitor.antd.nist.gov/Methodology">NIST RPKI Monitor</a></li>

</ul>
</details>

**标签**: `#RPKI`, `#BGP`, `#routing security`, `#RIPE NCC`, `#network operations`

---