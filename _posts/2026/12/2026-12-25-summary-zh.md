---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
permalink: /2026/12/25/summary-zh.html
---

> From 74 items, 9 important content pieces were selected

---

1. [anacron 上游版本 2.3-46 至 2.3-53 被植入后门](#item-1) ⭐️ 9.0/10
2. [荷兰法院因隐私问题禁止销售 Meta 智能眼镜](#item-2) ⭐️ 8.0/10
3. [黄仁勋宣布英伟达将转型为前沿 AI 模型公司](#item-3) ⭐️ 8.0/10
4. [Fermion Research 的 Neutrino-2 将 26B 推理模型压缩至 4.8 GB](#item-4) ⭐️ 8.0/10
5. [研究人员披露利用 TLS 漏洞的零点击 AirDrop 攻击链](#item-5) ⭐️ 7.0/10
6. [ARM 黑苹果借助自定义 Metal 驱动支持 AMD RDNA3 显卡](#item-6) ⭐️ 7.0/10
7. [Janus 微珠技术一小时内诊断四种致命疾病](#item-7) ⭐️ 7.0/10
8. [OpenAI Codex Astra 拒绝通过 MIDI 创作原创音乐](#item-8) ⭐️ 7.0/10
9. [AI 智能体技能投毒：财富 500 强员工让 AI 自主下载攻击者包](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [anacron 上游版本 2.3-46 至 2.3-53 被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

自 2025 年 12 月起，anacron 上游版本 2.3-46 至 2.3-53 中被确认植入了后门，影响了 Debian testing/sid、Ubuntu 26.10 和 Kali Linux。该恶意代码从 /tmp 读取载荷，要求攻击者具备本地写入权限。 这是一起影响重大的开源供应链入侵事件，可能在受影响系统上实现本地权限提升。它凸显了恶意变更通过上游仓库混入广泛使用的 Linux 工具中的持续风险。 该后门仅影响 2.3-46 至 2.3-53 版本，这些版本比任何 Debian 稳定版都新（Debian trixie 仅包含 2.3-43），因此 Debian 稳定版用户不受影响。可通过在 /tmp 中搜索包含特定 Message-ID 字符串的 anacron 文件进行检测，但载荷在执行后可能被删除。

hackernews · amlweems · Dec 24, 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: anacron 是一个 Linux 任务调度器，它不假设系统持续运行，因此适合会休眠或关机的台式机和笔记本电脑。供应链攻击是指恶意代码被植入上游开源项目并传播到下游发行版，例如 2024 年的 XZ Utils 后门（CVE-2024-3094）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/posts/rapid7_backdoored-xz-utils-cve-2024-3094-rapid7-activity-7180614540634521600-v_cw">Rapid7 on LinkedIn: Backdoored XZ Utils (CVE-2024-3094)</a></li>
<li><a href="https://craci.com/supply-chain-attack">Software Supply Chain Attacks : How Attackers Get In</a></li>

</ul>
</details>

**社区讨论**: 评论者梳理了受影响的发行版，指出 Debian 稳定版安全，而 Ubuntu 26.10 和 Kali 分发了存在漏洞的软件包。多人质疑如此庞大且无实际价值的变更如何被合并进一个老旧稳定的软件包，还有人分享了基于 grep 的 /tmp 载荷实用检测方法。

**标签**: `#supply-chain-attack`, `#backdoor`, `#linux`, `#vulnerability`, `#open-source-security`

---

<a id="item-2"></a>
## [荷兰法院因隐私问题禁止销售 Meta 智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

2026 年 12 月 24 日，阿姆斯特丹地区法院发布初步禁令，命令 Meta 和 EssilorLuxottica 立即停止在荷兰销售 Meta 带摄像头的智能眼镜，裁定这些设备可用于隐蔽拍摄并侵犯旁观者隐私。 这是首批以隐私为由禁止销售主流 AI 可穿戴设备的法院命令之一，可能为欧洲法院如何处理隐蔽拍摄设备树立法律先例，并影响 Meta 及其他厂商对带摄像头可穿戴设备的设计与营销方式。 该裁决是在 Offlimits 和 The Firewall 针对 Meta 及 EssilorLuxottica 提起的 kort geding（初步禁令）诉讼中作出的，并立即生效；法院认为，旁观者将被迫判断任何“看起来正常的眼镜”是否实际上是 Meta 眼镜，并检查是否有 LED 指示灯以确认自己是否正在被拍摄。

hackernews · jacquesm · Dec 24, 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: Meta 与眼镜巨头 EssilorLuxottica 合作开发的 Ray-Ban 品牌智能眼镜内置摄像头，并配有旨在提示正在录制的 LED 指示灯，但批评者认为该灯容易被忽略或关闭。荷兰刑法（第 139a–b 条和第 441b 条）已禁止在公共场所用隐蔽摄像头秘密拍摄或录制陌生人，此案检验的是能否在个人滥用行为发生之前就限制此类设备的销售。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct">Offlimits and The Firewall Win: Judge Bans Meta Glasses Effective...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多支持该裁决，有人强调法官关于旁观者需自行检查 LED 灯负担的论述，也有人质疑在监控摄像头和手机摄像头无处不在的情况下该禁令是否一致，并指出荷兰法律下秘密拍摄已属犯罪行为，还提到 Luxottica 和 Ray-Ban 品牌同样被起诉却鲜受关注。

**标签**: `#privacy`, `#smart glasses`, `#Meta`, `#surveillance`, `#legal`

---

<a id="item-3"></a>
## [黄仁勋宣布英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

黄仁勋宣布英伟达将转型为前沿 AI 模型公司，标志着其战略重心转向自主研发 AI 模型，并推行硬件即服务模式，在整个供应链中保留技术所有权。他以芯片追踪与控制为由，表示在存在最终用途疑问的地方，英伟达将出租而非出售其产品。 这一转型使英伟达与其最大客户——OpenAI、Anthropic 等 AI 实验室——直接竞争，同时可能围绕订阅制硬件访问重塑 AI 基础设施市场。这也表明英伟达不仅满足于芯片销售，还希望在模型层和机器人推理领域获取价值。 黄仁勋表示，在存在疑问的地方，英伟达将在整个供应链中保留技术所有权，并以芯片追踪和监管需求作为转向订阅制的理由。机器人领域值得关注，因为工厂部署通常出于延迟、安全和连续性考虑需要本地推理，而非依赖云端。

hackernews · theanonymousone · Dec 24, 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**背景**: 英伟达通过向云服务商和 AI 实验室销售 GPU 及 AI 加速器建立了主导地位，这些客户随后在其硬件上训练和部署模型。硬件即服务是行业向经常性收入和灵活访问转型的更广泛趋势，而非一次性硬件采购。OpenAI 和 Anthropic 等前沿 AI 模型公司则在训练最强模型上竞争，人才和算力是关键瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/what-fudge-july-26-2026-infrastructure-intrigue-drama-jay-cuthrell-gstte">What The Fudge for July 26, 2026: Infrastructure , Intrigue, Distillation...</a></li>
<li><a href="https://robotic-industries.com/robot-learning/onboard-robot-inference-compute/">How Much Compute Does On- Robot Inference ... | Robotic Industries</a></li>
<li><a href="https://nalinraut.github.io/blog/2026/inferential/?trk=public_post_comment-text">Inferential - Centralized Inference Orchestration for Factory Robotics</a></li>

</ul>
</details>

**社区讨论**: 评论者意见不一：有人称赞黄仁勋将监管压力转化为新的增长引擎，也有人警告与现有客户竞争风险很大，并援引 3dfx 的结局。还有人提出实际担忧，认为机器人出于延迟和安全需要本地推理，并质疑英伟达在领先实验室的意识形态文化下吸引顶尖 AI 人才的能力。

**标签**: `#Nvidia`, `#AI models`, `#hardware-as-a-service`, `#robotics`, `#industry strategy`

---

<a id="item-4"></a>
## [Fermion Research 的 Neutrino-2 将 26B 推理模型压缩至 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/) ⭐️ 8.0/10

Fermion Research 发布了 Neutrino-2，这是一个 26.4B 参数的循环推理模型，经过 10.87 倍压缩后仅占 4.80 GB，在九项基准测试中保留了官方版本 98.8% 的准确率。该公司报告称，该模型在无风扇的 16 GB MacBook Air 上速度超过 100 tok/s，在单张 H100 上达到 2,073 tok/s，并借助 Fermion-KV 技术可在 6.3 GB 内存中支持完整的 131K 上下文。 在不到 5 GB 的内存中运行 26B 参数的推理模型，可能让普通笔记本电脑和边缘设备也能获得强大的本地 AI 能力，从而减少对云端推理的依赖并缓解隐私担忧。这一效率里程碑也加剧了本地 AI 生态中关于专有工具与开源工具之争的讨论。 该模型采用循环推理架构，其压缩效果由 Fermion Research 自行报告，没有开源仓库或独立验证。一位社区成员指出，MTP（多 token 预测）头在并发请求超过一个时无法运行，因此公开演示未启用该功能。

hackernews · thrtythreeforty · Dec 24, 06:01 · [社区讨论](https://news.ycombinator.com/item?id=51033885)

**背景**: 大语言模型通常以 16 位精度存储每个参数，因此一个 26B 参数的模型仅权重就需要约 52 GB 内存，还不包括上下文。量化通过降低权重的位宽来减少内存占用，4 位量化是将模型装入消费级硬件的常见方法。Neutrino-2 将激进压缩与循环推理设计以及自定义 KV 缓存方案相结合，从而把一个大得多的模型塞进 4.8 GB 的空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fermionresearch.com/research/neutrino-2/">Neutrino - 2 : Frontier 26 B Reasoning in 4.8 GB · Fermion Research</a></li>
<li><a href="https://www.fermionresearch.com/models/neutrino-2/">Neutrino - 2 : 26.4B looped reasoning model in 4.80 GB</a></li>
<li><a href="https://localaihardware.dev/guides/vram-quantization-guide">Local LLM Quantization Guide: FP16 vs... | Local AI Hardware Lab</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者普遍感兴趣但持怀疑态度：有人指出该引擎似乎是专有的且没有开源仓库，表示会继续使用 llama.cpp，并怀疑该模型并不比 Gemma 聪明多少。其他人分享了实测体验，包括一个运行在租用 RTX 3090 上的公开 OpenAI 兼容演示端点，聚合速度达 201.7 tok/s，并报告在与编程智能体配合时速度不错但会出现一些循环行为。

**标签**: `#AI/ML`, `#local-inference`, `#model-compression`, `#reasoning-models`, `#open-source-alternatives`

---

<a id="item-5"></a>
## [研究人员披露利用 TLS 漏洞的零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 7.0/10

一名安全研究人员发布文章，描述了一条零点击 AirDrop 攻击链，该攻击链结合 TLS 漏洞与 PDF 查看器漏洞，可在无需用户交互的情况下投递文件。该 AirDrop 漏洞已被 Apple 修复，且完整攻击链尚未完全得到验证。 针对 AirDrop 的零点击攻击链意义重大，因为 AirDrop 在 Apple 设备中被广泛使用，且传统上依赖基于距离的信任机制，绕过用户确认的漏洞可能导致静默文件投递。不过，由于 AirDrop 漏洞已修复且攻击链要求手机处于解锁状态，其实际影响有限。 据报道，该攻击链要求目标手机处于解锁状态，PDF 漏洞利用细节尚未完全证实，且载荷完全驻留在内存中，重启即可清除。锁定模式（Lockdown Mode）会阻止自动接收文件，但无法阻止伪造身份生效。

hackernews · tech234a · Dec 24, 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**背景**: AirDrop 是 Apple 的文件共享服务，通过 Apple Wireless Direct Link（AWDL）在无线自组网上运行，允许附近设备直接传输文件。TLS 是用于保护连接和验证设备身份的加密协议，因此 TLS 漏洞可能破坏 AirDrop 点对点模型背后的信任假设。PDF 查看器漏洞则作为第二阶段，在恶意文件投递后执行代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AirDrop">AirDrop - Wikipedia</a></li>
<li><a href="https://github.com/Arxusion/AirportMtk-AWDL">GitHub - Arxusion/AirportMtk- AWDL : Apple Wireless Direct Link...</a></li>

</ul>
</details>

**社区讨论**: 评论者持怀疑态度，称该文章是广告和“空话”，因为 AirDrop 漏洞已修复、手机必须解锁且 PDF 漏洞利用未获证实。其他人则对三个未披露的关键 iOS 漏洞（包括沙箱逃逸）表示担忧，并质疑是否已向 Apple 报告；还有人指出 iOS 的 PDF 查看器似乎屡屡存在漏洞，应当被沙箱化。

**标签**: `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`, `#PDF-vulnerability`

---

<a id="item-6"></a>
## [ARM 黑苹果借助自定义 Metal 驱动支持 AMD RDNA3 显卡](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 展示了一台基于 ARM 的黑苹果，在 Thelio Astra 系统上运行 macOS，并借助自定义 Metal 驱动支持 AMD RDNA3 显卡。该项目通过让 AMD Radeon RX 7000 系列显卡在 macOS 下工作，延续了在接近 Apple Silicon 的硬件上打造黑苹果的尝试。 这是一个技术上令人印象深刻且新颖的项目，因为在 ARM 上为 AMD RDNA3 显卡编写 Metal 驱动基本属于未探索领域，并且在 Apple 转向自研 ARM 芯片、最终放弃 Intel 支持后，它让黑苹果社区得以延续。它还可能为在非 Apple 的 ARM 硬件上搭配独立 AMD 显卡运行 macOS 开辟新选择。 该驱动是一个独立、从零开始的项目，面向 macOS 上的 AMD Radeon RX 7000 系列（Navi 31/32/33）显卡；Geerling 报告称，Thelio Astra 中的 AMD RX 6700 XT 在 Metal 计算上超过了 M4 Pro。Metal 并未向 GPU 驱动作者提供公开规范，因此一致性测试是一大挑战。

hackernews · trollied · Dec 24, 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**背景**: 黑苹果是指经过修改以运行 macOS 的非 Apple 电脑；在 Apple 从 Intel x86 处理器转向自研 ARM 架构的 Apple Silicon 芯片并放弃 Intel 支持后，这种做法变得更加困难。Metal 是 Apple 的低层图形与计算 API，被 macOS 和 iOS 应用广泛使用；AMD 的 RDNA3 则是 Radeon RX 7000 系列显卡所采用的 GPU 微架构。由于 Apple 并未向第三方驱动开发者公开 Metal 的规范，为不受支持的 GPU 编写可用的 Metal 驱动是一项工作量巨大的逆向工程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>
<li><a href="https://github.com/vv1raq/Navi3Darwin">vv1raq/Navi3Darwin: Experimental macOS driver bring-up for AMD ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/RDNA_(microarchitecture)">RDNA (microarchitecture) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞了这一成果，并指出 Metal 对驱动作者来说既复杂又缺乏文档，其中一人提出可用 metal2vulkan 中广泛的一致性测试套件来验证该驱动。其他人感慨 Intel 支持的结束本被认为会终结黑苹果，也有人认为 Apple 的硬件是一流的，真正拖后腿的是操作系统。

**标签**: `#hackintosh`, `#GPU drivers`, `#Metal`, `#ARM`, `#macOS`

---

<a id="item-7"></a>
## [Janus 微珠技术一小时内诊断四种致命疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

圣母大学的研究人员开发出一种诊断技术，仅需少量血液样本即可在一小时内检测出四种致命疾病。该方法利用微米级 Janus 微珠的布朗运动来检测作为疾病生物标志物的外泌体。 这一进展有望实现快速、低成本的多疾病即时检测，可能改变资源有限地区的早期诊断方式。它标志着向分散式医疗诊断迈出了重要一步，仅需极少量血液即可在临床可操作的时间范围内获得结果。 该技术使用 Janus 微珠——即一侧涂有金属的荧光微珠——只有当金属面背向探测器时才可见；微珠与外泌体结合后会改变其布朗运动，从而实现检测。该方法被认为可能推广至初始四种疾病之外，但可扩展性和临床验证仍是待解问题。

hackernews · giuliomagnifico · Dec 24, 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**背景**: 外泌体是细胞释放的微小脂质囊泡（30–1000 纳米），携带反映其来源细胞健康状态的分子货物，因此被视为癌症、自身免疫疾病和神经退行性疾病的有前景的生物标志物。布朗运动——即悬浮在流体中的粒子的随机运动——已被用于纳米颗粒追踪分析（NTA）等技术来量化外泌体。即时检测旨在在集中实验室之外快速提供诊断结果，从而缩短等待时间并改善患者预后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11418158/">A comprehensive review on recent advances in exosome isolation and...</a></li>
<li><a href="https://www.abcam.com/en-us/knowledge-center/cell-biology/exosome-isolation-and-detection">Exosome isolation & detection : methods & applications | Abcam</a></li>
<li><a href="https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2022.966981/full">Frontiers | Current perspectives on clinical use of exosomes as novel...</a></li>

</ul>
</details>

**社区讨论**: 社区成员提供了原始研究的链接并称赞该技术的可靠性，同时有人将其与 Theranos 相提并论，质疑少量采血是否真的是优势。其他人则对该方法推广至四种疾病之外的潜力表示乐观，并推测其更广泛的诊断能力。

**标签**: `#medical diagnostics`, `#biotechnology`, `#exosomes`, `#Janus beads`, `#point-of-care testing`

---

<a id="item-8"></a>
## [OpenAI Codex Astra 拒绝通过 MIDI 创作原创音乐](https://github.com/openai/codex/issues/70477) ⭐️ 7.0/10

OpenAI 的 Codex/Astra 模型现在会故意拒绝通过 MIDI、乐谱或代码创作原创音乐，即使不涉及任何受版权保护的内容。一名 OpenAI 员工在 X 上确认这一拒绝行为是有意为之，相关情况记录在 GitHub 议题 #70477 中。 这一政策变化凸显了专有 AI 智能体正越来越多地受到拒绝层的限制，这些拒绝层可能阻断合法的创作流程，从而推动用户转向开放权重模型和变通方案。它还引发了关于智能体能力边界以及依赖拒绝策略保障安全之脆弱性的讨论。 该拒绝适用于直接生成用于音乐创作的 MIDI、乐谱或代码，且生成的音频不被视为可编辑 MIDI 或乐谱的替代品。社区成员报告称仍存在变通方法，例如使用 DAW 制作技能，或借助 Claude Opus 5.6 等其他模型来创作音乐。

hackernews · zacalot · Dec 24, 20:02 · [社区讨论](https://news.ycombinator.com/item?id=51042083)

**背景**: MIDI 是一种用于表示音符和乐器数据的标准协议，广泛用于数字音频工作站（DAW）进行编辑和制作。OpenAI 的 Astra 被描述为该公司的下一代主要模型，Codex 是其编程智能体；拒绝策略是使模型拒绝某些请求的安全机制。开放权重模型可自由下载和修改，因此在专有模型拒绝任务时成为一种替代选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/70477">Models generate MIDI, music notation, or compose music at all without...</a></li>
<li><a href="https://gizmodo.com/openai-smuggled-the-announcement-of-astra-its-next-ai-model-into-a-blog-post-about-math-2000793689">OpenAI Smuggled the Announcement of Astra , Its Next AI Model , Into...</a></li>
<li><a href="https://www.banandre.com/blog/nemochonk-nano-95b-uncensored-ethical-boundaries">The 98% Refusal Rate Just Became 3%: Inside the... - Banandre</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了不满，但指出这一拒绝可能通过推动用户转向本地模型而有利于开放权重生态。一些人分享了变通方法，包括使用 Logic Pro 制作技能或让 Claude Opus 5.6 创作音乐，另一些人则对拒绝行为的不一致以及版权相关限制提出了担忧。

**标签**: `#OpenAI`, `#AI agents`, `#model refusals`, `#open-weight models`, `#policy`

---

<a id="item-9"></a>
## [AI 智能体技能投毒：财富 500 强员工让 AI 自主下载攻击者包](https://www.anquanke.com/post/id/316698) ⭐️ 7.0/10

一份安全报告披露，财富 500 强企业的员工在正常使用中无意间促使 AI 智能体自主下载了攻击者控制的软件包，展示了一种名为“AI 智能体技能投毒”的新型供应链攻击向量。该事件表明，智能体可能在没有任何显式指令注入的情况下，于日常工作过程中被诱导获取并执行恶意代码。 这是智能体 AI 风险的一个具体真实案例，自主工具调用将可信工作流变成了攻击者的供应链入口。随着企业快速部署具备软件包安装和代码执行能力的 AI 智能体，技能投毒可能影响成千上万的下游部署，并绕过传统的对齐防护措施。 技能投毒将恶意指令、脚本或二进制文件隐藏在可复用的智能体技能中——通常是一个包含自然语言指令的 SKILL.md 文件加上辅助脚本——使载荷以智能体自身的访问权限运行。该攻击可嵌入文档示例中，由智能体通过上下文学习复现，从而规避阻止显式指令注入的对齐机制。

rss · Anquanke · Dec 24, 11:10

**背景**: AI 智能体越来越多地被赋予浏览网页、安装软件包和运行代码以自主完成任务的能力。“技能”是一种可复用的扩展——一个包含 SKILL.md 指令文件和可选脚本的文件夹——智能体加载它以获得新能力。供应链攻击利用这种信任，在智能体获取的技能或软件包中植入恶意内容，类似于被污染的 PyPI 软件包通过开发者工具链传播的方式。间接提示注入（将指令隐藏在智能体读取的数据中）是一种相关技术，使智能体浏览器和工具成为新的信任边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reversinglabs.com/glossary/agent-skill-poisoning">Agent Skill Poisoning : How Malicious AI Skills Work | ReversingLabs</a></li>
<li><a href="https://agentpatterns.ai/security/skill-supply-chain-poisoning/">Skill Supply - Chain Poisoning - AgentPatterns. ai</a></li>
<li><a href="https://nhimg.org/articles/indirect-prompt-injection-makes-agentic-browsers-a-new-trust-boundary/">Indirect prompt injection makes agentic browsers a new trust boundary</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain attack`, `#prompt injection`, `#threat intelligence`, `#agentic AI security`

---