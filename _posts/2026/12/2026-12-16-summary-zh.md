---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
permalink: /2026/12/16/summary-zh.html
---

> From 118 items, 24 important content pieces were selected

---

1. [OpenAI GitHub 仓库预印本声称解决比尔猜想](#item-1) ⭐️ 9.0/10
2. [MediaTek WiFi AP 驱动堆溢出可致预认证远程代码执行](#item-2) ⭐️ 9.0/10
3. [研究员因苹果未回应公开 iOS 零日漏洞](#item-3) ⭐️ 8.0/10
4. [Comma.ai 发布 OpenPilot 1.0：端到端学习的驾驶辅助系统](#item-4) ⭐️ 8.0/10
5. [AMDA：纯 Rust 编写的 CUDA 兼容层，无需 ROCm 即可在 AMD GPU 上运行](#item-5) ⭐️ 8.0/10
6. [16 个恶意 Open VSX 扩展利用以太坊作为 C2](#item-6) ⭐️ 8.0/10
7. [JPCERT/CC 更新 .NET Framework 远程代码执行漏洞（CVE-2026-142748）预警](#item-7) ⭐️ 8.0/10
8. [谷歌 DeepMind 发布 Gemini Decision 2 前沿决策模型](#item-8) ⭐️ 8.0/10
9. [Dedalus Machines：按空闲计费的持久化虚拟机](#item-9) ⭐️ 7.0/10
10. [Go 项目发布 LLM 贡献政策：要求贡献者自行审查并理解代码](#item-10) ⭐️ 7.0/10
11. [AI 智能体循环工程原则](#item-11) ⭐️ 7.0/10
12. [Fibmalloc：基于斐波那契的新型通用内存分配器](#item-12) ⭐️ 7.0/10
13. [Anthropic 和 OpenAI 的 Go SDK 使二进制文件膨胀 75 MB](#item-13) ⭐️ 7.0/10
14. [Aaron Patterson 发布用 Zig 编写的 Ruby 实现 ZRuby](#item-14) ⭐️ 7.0/10
15. [Fly.io 推出 Sprites 2，专为 AI 编程代理打造](#item-15) ⭐️ 7.0/10
16. [Perplexity 在 Agent API 中推出浏览器功能](#item-16) ⭐️ 7.0/10
17. [Windows 测试 NtBasic 与 TrustedApp 隔离子系统](#item-17) ⭐️ 7.0/10
18. [Kyber：面向 Postgres 实时查询的开源数据库内响应式引擎](#item-18) ⭐️ 7.0/10
19. [CISA 将两个在野利用漏洞加入 KEV 目录](#item-19) ⭐️ 7.0/10
20. [CERT/CC 警告 SmartOS 路由器存在多个漏洞](#item-20) ⭐️ 7.0/10
21. [CERT/CC 警告 SmartOS CPE 固件存在 root 命令注入漏洞](#item-21) ⭐️ 7.0/10
22. [Netflix 采用框架无关的隔离方案沙箱化 AI 代理](#item-22) ⭐️ 7.0/10
23. [Netflix 在服务网格层捕获 GenAI 请求负载](#item-23) ⭐️ 7.0/10
24. [Anthropic 内部平台同时运行 4.3 万个 Agent，服务 5300 名员工](#item-24) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI GitHub 仓库预印本声称解决比尔猜想](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) ⭐️ 9.0/10

托管在 OpenAI 的 GitHub 数学仓库上的一篇预印本声称证明了比尔猜想，这是一个推广了费马大定理的长期数论难题。据称该证明的篇幅约为安德鲁·怀尔斯对费马大定理证明的三分之一，并采用了整数上的近似导数方法。 如果得到验证，该证明将解决一个自 1993 年以来悬而未决、悬赏 100 万美元的问题，并将以更短、更一般化的路径把费马大定理作为特例推出。这也凸显了与人工智能相关的研究力量在攻克重大数学开放问题中日益增长的作用。 该声明尚未经过独立验证，且预印本托管在 OpenAI 的 GitHub 上而非经过同行评审的期刊。社区讨论指出，类似的近似导数思想曾出现在 Alpöge 近期关于“disc height”的工作中，但当时只能将比尔猜想的反例界定到一个不切实际的 2 的幂塔范围内。

hackernews · bananaflag · Dec 15, 08:37 · [社区讨论](https://news.ycombinator.com/item?id=50902382)

**背景**: 比尔猜想指出：若正整数 A、B、C、x、y、z 满足 A^x + B^y = C^z，其中 x、y、z > 2 且 A、B、C 没有公共素因子，则 A、B、C 必有公共素因子。该猜想由银行家安迪·比尔于 1993 年提出，并通过美国数学会设立了 100 万美元的悬赏。费马大定理是其指数全部相等的特例，怀尔斯于 1994 年借助代数几何与模形式的深刻工具证明了它。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Beal_conjecture">Beal conjecture - Wikipedia</a></li>
<li><a href="http://www.ams.org/profession/prizes-awards/ams-supported/beal-conjecture">AMS :: Beal Conjecture</a></li>
<li><a href="https://vibemathlab.com/news/beal-conjecture-fermat-last-theorem-openai-lean-claim-2026-12">OpenAI' s Beal conjecture Lean proof: I built it, Lean accepts it</a></li>

</ul>
</details>

**社区讨论**: 评论者对一个更简单、更一般的证明可能出现表示兴奋，有人指出其篇幅仅为怀尔斯证明的三分之一，却证明了一个更广泛的猜想。也有人询问此类证明对科学实践的实际影响以及猜想的具体内容，还有评论者分享了安迪·比尔著名的高额扑克牌局背景。

**标签**: `#number theory`, `#Beal's Conjecture`, `#Fermat's Last Theorem`, `#mathematics`, `#OpenAI`

---

<a id="item-2"></a>
## [MediaTek WiFi AP 驱动堆溢出可致预认证远程代码执行](https://kb.cert.org/vuls/id/171529) ⭐️ 9.0/10

CERT/CC 发布公告 VU#171529，披露了 CVE-2026-79062：MediaTek 多代 WiFi AP 驱动的 802.11 分片重组代码中存在堆缓冲区溢出，涉及 MT7628 v4.1.0.0、MT7613 v6.0.2.0 和 MT7915 v7.4.0.0 等驱动家族。该漏洞可在预认证阶段由无线范围内的攻击者触发，并可能导致内核权限的远程代码执行。 由于该漏洞在认证前即可触达，且影响广泛部署于消费级路由器的 802.11n 至 802.11ax 芯片组，大量设备可能在无线覆盖范围内面临完全系统失陷的风险。成功利用可获取 root 权限、执行任意命令、窃取凭据并植入持久化未授权修改。 驱动在未进行适当边界检查的情况下将首个分片复制到固定大小的堆缓冲区，并在检测到分片序列不匹配时仅重置重组状态而不清空缓冲区，导致损坏内容残留并影响后续帧。MediaTek 2026 年 12 月安全公告和 KeeneticOS 5.2（2026 年 11 月 5 日发布）提供了补丁，而禁用 WPS 仅能移除一种已知的载荷投递途径，并不能缓解漏洞本身。

rss · CERT CC Vulnerability Notes · Dec 15, 15:26

**背景**: 802.11 分片重组是 WiFi 接入点收集并重组分片无线帧的过程，它在任何客户端认证发生之前就处理来自空口的不可信数据。MediaTek WiFi AP 驱动被广泛用于消费级路由器和嵌入式网络设备，因此该代码路径中的内存安全缺陷可被无线范围内的任何人触达。内核网络代码中的堆缓冲区溢出尤其危险，因为它可能破坏相邻内核结构并导致权限提升或远程代码执行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tp-link.com/us/support/faq/5434/">Security Advisory: Heap -Based Buffer Overflow in MediaTek WiFi AP ...</a></li>
<li><a href="https://vuldb.com/?id.315257">CVE-2025-20686 MediaTek ...</a></li>
<li><a href="https://splintersfury.github.io/KernelSight/driver-types/network-stack/">Network Stack - KernelSight</a></li>

</ul>
</details>

**标签**: `#CVE`, `#WiFi`, `#MediaTek`, `#heap-buffer-overflow`, `#remote-code-execution`

---

<a id="item-3"></a>
## [研究员因苹果未回应公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名安全研究员在据称等待苹果回应超过五个月无果后，于 GitHub 上公开了一个 iOS 零日漏洞利用程序。该披露包含漏洞利用细节，并引发了关于负责任披露和厂商响应速度的广泛争论。 此次公开零日漏洞使 iOS 用户在补丁发布前面临潜在攻击风险，并凸显了外界对苹果漏洞处理流程日益增长的不满。它还引发了更广泛的讨论：当厂商未能及时回应时，完全披露是否合理。 目前这些说法尚未得到苹果官方公告或独立确认的支持，漏洞的严重程度和受影响的 iOS 版本仍不明确。研究员是在据称五个月未获回应后做出公开决定，但其跟进联系的频率并未被清楚记录。

hackernews · edent · Dec 15, 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**背景**: 零日漏洞是指厂商尚不知晓的安全缺陷，开发者在漏洞被利用前没有时间修复。负责任披露是标准做法，研究人员私下向厂商报告漏洞并留出修补时间后再公开。当厂商不回应时，一些研究员会转向完全披露以施压修复并保护用户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.securview.com/ai-security-essentials/zero-day-exploit">Zero Day Exploit : Definition and Key Concepts</a></li>
<li><a href="https://hacknjill.com/cybersecurity/cybersecurity-threats-and-defense/cursor-0day-when-full-disclosure-becomes-the-only-protection-left/">Cursor 0 Day : When Full Disclosure Becomes The Only... - Hack'n Jill</a></li>

</ul>
</details>

**社区讨论**: 评论者大多批评苹果，指出一家市值 5 万亿美元的公司有资源及时回应，而漏洞报告常常石沉大海。一些人质疑研究员在五个月内进行了多少次跟进，另一些人则建议使用密码学承诺来证明首次发现，而无需过早披露。

**标签**: `#iOS`, `#zero-day`, `#vulnerability disclosure`, `#Apple`, `#security research`

---

<a id="item-4"></a>
## [Comma.ai 发布 OpenPilot 1.0：端到端学习的驾驶辅助系统](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 发布了 OpenPilot 1.0，这是一个开源驾驶辅助系统，其驾驶行为通过 1000 万分钟的人类驾驶数据进行端到端学习。此次发布是该项目的首个重大版本里程碑，引起了开发者和自动驾驶社区的广泛关注。 OpenPilot 1.0 是这一广泛使用的开源驾驶辅助系统的重要里程碑，该系统已为 325 款以上受支持车型升级了自适应巡航和车道居中功能。其端到端学习方案也为业界转向基于神经网络的驾驶策略增添了动力，Waymo 的 EMMA 等研究项目也体现了这一趋势。 OpenPilot 是一个失效安全的被动系统：它执行自适应巡航控制（ACC）和自动车道居中（ALC），驾驶员必须始终保持警觉，并能随时通过刹车或按下取消键重新接管车辆。部分观察者质疑 1000 万分钟的训练数据集可能不足以覆盖罕见的边缘情况。

hackernews · aghuang · Dec 15, 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**背景**: OpenPilot 是由 comma.ai 维护的开源驾驶辅助系统，其社区不断壮大并维护着多个分支版本，添加了红绿灯检测等实验性功能。其软件架构由模块化守护进程组成，形成一条实时流水线，涵盖传感器数据采集、基于机器学习模型的感知、规划、控制和安全执行。端到端学习是指训练单一模型，将原始传感器输入直接映射为轨迹等驾驶输出，而不依赖手工设计的感知和规划阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Openpilot">openpilot - Wikipedia</a></li>
<li><a href="https://github.com/commaai/openpilot/blob/master/docs/SAFETY.md">openpilot /docs/ SAFETY .md at master · commaai/ openpilot · GitHub</a></li>
<li><a href="https://waymo.com/blog/2024/10/introducing-emma/">Introducing Waymo's Research on an End - to - End Multimodal Model ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认可其实际使用价值，长期用户称 OpenPilot 相比原厂车道保持和自适应巡航系统是生活质量的巨大提升。但也有不少人担忧 comma.ai 的安全记录，指出其至少涉及两起事故和三人死亡，并质疑 1000 万分钟训练数据是否足以覆盖边缘情况。还有评论者建议先将其作为新手驾驶教练工具推出，再逐步过渡到完全自动驾驶。

**标签**: `#autonomous driving`, `#open-source`, `#AI/ML`, `#safety`, `#comma.ai`

---

<a id="item-5"></a>
## [AMDA：纯 Rust 编写的 CUDA 兼容层，无需 ROCm 即可在 AMD GPU 上运行](https://github.com/cleett/amda) ⭐️ 8.0/10

一位开发者发布了 AMDA，这是一个仅 10 MB、完全使用标准库 Rust 编写的净室 CUDA 兼容 GPU 栈，它绕过 ROCm 用户态，直接通过 Linux /dev/kfd 和 64 字节 HSA AQL 用户态队列在 AMD GPU 上运行 CUDA 二进制文件。该项目包含自研编译器、图规划器，以及 CUDA、cuBLAS、cuBLASLt、NCCL 和 NVML 的即插即用兼容层。 这表明轻量级的第三方兼容层有可能替代 AMD 重达 10–25 GB 的 HIP→CLR→ROCr→Thunk 软件栈，从而降低在 AMD 硬件上运行 CUDA 工作负载的门槛，并给 AMD 的软件生态带来更大压力。如果稳定可靠，它将使希望获得 NVIDIA CUDA 兼容性而又不想被厂商锁定的开发者和组织受益。 AMDA 不使用任何外部 crate、不依赖 /opt/rocm 用户态库，也不使用 nvcc，而是直接与内核驱动和 HSA 队列通信，并自行实现编译器和运行时兼容层。不过，其可靠性和稳定性尚未得到验证，且有一位评论者指出项目缺少 AI 使用披露。

hackernews · cleett · Dec 15, 15:21 · [社区讨论](https://news.ycombinator.com/item?id=50906026)

**背景**: CUDA 是 NVIDIA 专有的 GPU 加速并行计算平台和 API，要在 AMD GPU 上运行 CUDA 二进制文件通常需要 HIP 或 ROCm 等转换层，其中 ROCm 是 AMD 的开源软件栈。ZLUDA 是一个基于 ROCm 的 CUDA 二进制兼容层，曾获 AMD 暗中资助，并于 2024 年 2 月开源，是此类方案的先例。AMDA 的不同之处在于完全跳过 ROCm 用户态，直接面向 Linux 内核的 /dev/kfd 接口和 HSA AQL 队列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CUDA">CUDA - Wikipedia</a></li>
<li><a href="https://www.stratrix.com/moat-anatomy/nvidia-vs-amd-the-gpu-and">AMD Is Catching Nvidia on Silicon. It's the Software It... | Stratrix</a></li>

</ul>
</details>

**社区讨论**: 评论者反应热烈，称该项目“非常酷”且“巧妙”，并疑惑 AMD 为何不提供轻量的直接转换层，而是坚持使用笨重的 ROCm 栈。有人提出了技术疑问，关注 AMDA 如何处理 CUDA 的 Thread/Block/Grid/Warp 模型与 AMD Wavefront 之间的固有差异；还有评论者质疑第三方兼容层为何能比 AMD 原生工具链更快，另有人指出项目缺少 AI 使用披露。

**标签**: `#CUDA`, `#AMD GPU`, `#Rust`, `#ROCm`, `#GPU computing`

---

<a id="item-6"></a>
## [16 个恶意 Open VSX 扩展利用以太坊作为 C2](https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/) ⭐️ 8.0/10

Unit 42 分析发现 16 个恶意 Open VSX Solidity 扩展滥用以太坊智能合约作为命令与控制（C2）基础设施，并将嵌入 JPEG 图片的木马直接加载到内存中。该活动代表了一种针对开发者、通过厂商中立扩展注册表实施的新型供应链攻击。 该攻击凸显了基于区块链的 C2 如何使恶意软件难以被下架和检测，而内存加载的载荷则能绕过基于磁盘的安全工具。使用 VS Code 兼容编辑器和 Open VSX 的开发者直接面临风险，且该技术可能扩散到其他软件包生态系统。 这些扩展以 Solidity 为主题，利用以太坊智能合约获取 C2 指令，木马载荷隐藏在 JPEG 图片中并在内存中执行，而非写入磁盘。分析覆盖了 16 个扩展，但简短摘要未说明安装量或涉及的具体以太坊合约地址。

rss · Palo Alto Unit 42 · Dec 15, 15:00

**背景**: Open VSX 是 Visual Studio Marketplace 的开源、厂商中立替代品，被 VSCodium 和 Windsurf 等 VS Code 兼容编辑器使用。以太坊智能合约是运行在以太坊区块链上的自执行程序，可以存储和返回数据，由于区块链记录不可篡改且难以关停，因此对攻击者具有吸引力，可作为弹性 C2 通道。近期包括 KREMLIN 银行木马和恶意 npm 包在内的活动也采用了以太坊智能合约作为 C2。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://open-vsx.org/">Open VSX Registry</a></li>
<li><a href="https://github.com/eclipse-openvsx/openvsx">eclipse-openvsx/openvsx: An open -source registry for VS Code ...</a></li>
<li><a href="https://deafnews.it/en/news/malware/kremlin-banking-malware-bypasses-chrome-and-edge-using-ethereum-smart-contracts">KREMLIN Banking Malware Bypasses Chrome and Edge... | DeafNews</a></li>

</ul>
</details>

**标签**: `#supply-chain-attack`, `#malware`, `#blockchain`, `#VS-Code-extensions`, `#threat-intelligence`

---

<a id="item-7"></a>
## [JPCERT/CC 更新 .NET Framework 远程代码执行漏洞（CVE-2026-142748）预警](https://www.jpcert.or.jp/at/2026/at260039.html) ⭐️ 8.0/10

JPCERT/CC 发布了更新后的安全预警，提醒注意 .NET Framework 中一个可导致远程代码执行的漏洞（编号 CVE-2026-142748）。此次更新表明针对该漏洞已有新的信息或修复指引可供参考。 .NET Framework 是广泛部署的运行时，支撑着大量 Windows 应用和 ASP.NET Web 服务，因此远程代码执行漏洞影响面广、危害严重。运行受影响系统的组织应将其视为紧急事项并尽快安装补丁。 该漏洞被称为 NemesIIS，评级为严重（CVSS 9.8），影响 .NET Framework 上的 ASP.NET，并可通过 IIS 被利用。有报告显示该漏洞已被积极利用，因此防御方应立即打补丁、排查 Web Shell，并轮换可能已被窃取的机器密钥。

rss · JPCERT Alerts · Dec 15, 04:43

**背景**: .NET Framework 是微软用于构建和运行 Windows 应用程序的运行时，而 ASP.NET 是用于在 IIS 上托管 Web 应用的框架。远程代码执行漏洞允许攻击者在服务器上运行任意代码，且往往无需身份验证，可能导致系统被完全控制。JPCERT/CC 是日本的全国计算机应急响应团队，负责发布预警以帮助组织应对此类威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/blog/cve-2026-142748-nemesiis-faq-remote-code-execution-in-microsoft-iis-asp-net-framework">NemesIIS ( CVE - 2026 - 142748 ) FAQ: IIS and ASP. NET RCE | Tenable</a></li>
<li><a href="https://www.kaseya.com/blog/nemes-iis-cve-2026-142748-active-exploitation-of-iis-servers-running-asp-net/">NemesIIS ( CVE - 2026 - 142748 ): patch and clean up IIS | Kaseya</a></li>
<li><a href="https://www.cyber.gc.ca/en/alerts-advisories/al26-030-critical-vulnerability-impacting-microsoft-net-framework-aspnet-cve-2026-142748">AL26-030 - Critical vulnerability impacting Microsoft . NET Framework ...</a></li>

</ul>
</details>

**标签**: `#CVE-2026-142748`, `#.NET Framework`, `#remote code execution`, `#JPCERT/CC`, `#vulnerability advisory`

---

<a id="item-8"></a>
## [谷歌 DeepMind 发布 Gemini Decision 2 前沿决策模型](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/) ⭐️ 8.0/10

谷歌 DeepMind 于 2026 年 12 月发布 Gemini Decision 2，这是一款面向快速、校准化决策任务的前沿模型。它在 Artificial Analysis Decision Index 上的得分比上一代提升了 13 分，目前已在 Google AI Studio 和 Gemini for business 中上线。 此次发布标志着行业正转向专门输出校准化判断而非生成文本的决策模型，可能改变企业构建自动化评估与决策流程的方式。凭借原生多模态支持和较低的价格，它有望加速决策 API 在各行业的采用。 Gemini Decision 2 原生支持文本、图像、音频、视频和 PDF 输入，速度比 Gemini Decision 1 更快，并保持每 100 万输入 token 0.10 美元的相同价格。它被定位为 Artificial Analysis Decision Index 上的前沿模型，但目前没有社区讨论可供评估其反响。

rss · Google DeepMind · Dec 15, 09:55

**背景**: Gemini Decision 系列是谷歌 DeepMind 专为决策而非文本生成打造的产品线：此前的 Gemini Decisions API 由 gemini-decision-1 驱动，可在一次前向传播中对单个多模态输入评分多达 1000 个是/否、多选和评分标准问题。更广泛的“决策模型”格式由 TypeSafe 于 2026 年 9 月引入，此后 Base Labs 等实验室也发布了各自的决策模型，使这一领域迅速兴起。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2: A frontier decision model</a></li>
<li><a href="https://www.quantaailabs.com/ai-news/release/gemini-decisions-api-gemini-decision-1">Gemini Decisions API ( Gemini Decision 1): Multimodal Decision API</a></li>
<li><a href="https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models">Mammoth-1 and Elephant-1: frontier decision models | Base Labs</a></li>

</ul>
</details>

**标签**: `#AI`, `#Google DeepMind`, `#Gemini`, `#frontier models`, `#decision-making`

---

<a id="item-9"></a>
## [Dedalus Machines：按空闲计费的持久化虚拟机](https://news.ycombinator.com/item?id=50905886) ⭐️ 7.0/10

Dedalus Machines 在 Show HN 上发布，是一项云算力服务，提供持久化、可获取 root 权限的 Linux 虚拟机，拥有独立内核、Docker 和 /dev/kvm，仅在活跃时计费，并能从空闲状态毫秒级唤醒。它支持无需重启即可实时调整 CPU、内存和存储，定位介于无服务器 Lambda 与固定规格 EC2 之间。 该产品填补了无服务器函数与传统虚拟机之间的长期空白，有望让需要持久状态和完全控制权的工作负载无需为空闲容量付费。如果技术承诺成立，它可能影响开发者构建基于智能体和长时运行应用的方式，并促使云厂商提供更弹性、更细粒度的计费模式。 该架构将计算与存储分离，使用基于对象存储的文件系统和虚拟机监控器（可能是 Firecracker 或 Cloud Hypervisor）来实现实时迁移和即时唤醒。然而，对象存储文件系统可能成为 I/O 密集型工作负载的瓶颈，而“空闲”的定义（CPU 使用率还是关机）以及休眠期间内存是否持久化仍是未解问题。

hackernews · windsor · Dec 15, 15:10

**背景**: AWS Lambda 是一种无服务器计算服务，可响应事件运行代码，但存在 15 分钟执行超时（最近延长至 90 分钟）、无 root 权限和本地存储受限等问题。EC2 提供完整虚拟机，但需要手动扩缩容，且空闲时仍产生费用，而 ECS、Fargate 和 EKS 等服务增加了编排复杂性。Dedalus Machines 旨在通过保持一个空闲时休眠的持久化虚拟机，将 Lambda 的按使用付费模式与 EC2 的灵活性结合起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.serverless.com/aws-lambda">The Ultimate Guide to AWS Lambda | Serverless Framework</a></li>
<li><a href="https://www.linkedin.com/posts/chirag-jhamnani_aws-serverless-devops-activity-7504741463142920192-KuMq">AWS Lambda Execution Timeouts Now Up to 90 Minutes | LinkedIn</a></li>
<li><a href="https://www.linkedin.com/posts/tejaswini-orpula_aws-cloudcomputing-autoscaling-activity-7312920727383330816-zSi3">Vertical vs Horizontal Auto Scaling in AWS : Which One? | LinkedIn</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞了这一概念，但提出了价格竞争力（有人提到每月 400 美元对比专用服务器每月 20 美元）和技术可行性的担忧，包括对象存储文件系统的瓶颈以及如何检测“空闲”。一些人指出基础设施正从“牛群”模式转向“宠物”模式，一位前 AWS 员工表示曾尝试让 Lambda 实现类似功能，但被告知不可能。

**标签**: `#cloud-computing`, `#serverless`, `#infrastructure`, `#virtualization`, `#Show HN`

---

<a id="item-10"></a>
## [Go 项目发布 LLM 贡献政策：要求贡献者自行审查并理解代码](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目发布官方政策，要求贡献者在向维护者提交代码或缺陷报告之前，必须自行审查并完全理解其中由 LLM 辅助生成的内容。这篇题为《LLM 时代的 Go 贡献》的公告确立了人类问责的预期，而非直接禁止 AI 工具。 随着 LLM 辅助编程日益普及，该政策表明了一个主流开源项目将如何处理 AI 生成的贡献，可能影响其他项目和开发团队采用类似的中立规则。它将质量控制的责任转移到贡献者身上，同时保留维护者审查作为最终把关。 该政策是一项期望声明，而非技术性的强制执行机制，适用于代码变更和缺陷报告。它并未禁止 LLM，但要求贡献者能够在审查过程中解释并辩护其提交的内容。

hackernews · technics256 · Dec 15, 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**背景**: Go 编程语言是由 Google 和全球贡献者社区维护的开源项目，变更在合入前需经项目维护者审查。LLM 辅助编程工具已广泛普及，引发了人们对低质量或未被充分理解的提交涌入开源审查队列的担忧。Go 团队的声明正是对这一趋势的回应，强调贡献者仍需对自己的代码负责。

**社区讨论**: 评论者大多称赞该政策是在禁止 AI 与接受未经检查的 LLM 输出之间的合理折中，多人指出彻底禁止并不可行。主要担忧在于缺乏具体的执行机制，有人建议引入声誉系统或要求资深贡献者担保，以遏制低投入的提交。

**标签**: `#Go`, `#LLM`, `#open-source`, `#AI-assisted coding`, `#software engineering policy`

---

<a id="item-11"></a>
## [AI 智能体循环工程原则](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

Jonathan Nannen 发表了一篇题为《循环工程原则》的文章，提出了为 AI 智能体设计反馈驱动循环的概念框架。该文章在 Hacker News 上引发了 334 条评论的热烈讨论，涉及测试驱动开发、长周期智能体能力以及形式化验证等话题。 随着 AI 智能体承担更长周期、更自主的编码与集成任务，结构化的反馈循环正成为保障可靠性的核心工程问题。这篇文章及其讨论反映了行业正将智能体设计视为一门软件工程学科，而非单纯的提示词技巧。 该框架以反馈驱动的迭代为核心，将其与测试驱动开发（TDD）以及改善（Kaizen）等持续改进实践相类比。评论者指出，像 Opus 4.5 这样的前沿模型在长周期任务上能力越来越强，这引发了关于还需要多少工程脚手架的疑问。

hackernews · goatley · Dec 15, 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50903585)

**背景**: AI 智能体中的反馈循环是指对智能体输出进行评估（通过测试、第二个智能体或人工审查），并将结果反馈以指导下一轮迭代的循环过程。测试驱动开发是一种先写测试再实现功能的软件方法论，正越来越多地应用于 AI 智能体以提升准确性和可靠性。Hoare 逻辑和最弱前置条件演算等形式化验证方法旨在用数学方式证明代码正确性，一些评论者认为它们可作为 AI 生成代码的潜在兜底手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://realpython.com/tdd-ai-agents/">TDD With AI Agents : Design the Tests First, Let the Agent Implement...</a></li>
<li><a href="https://www.linkedin.com/pulse/test-driven-development-tdd-ai-agents-dan-o-riordan-w6gme">Test - Driven Development ( TDD ) for AI Agents</a></li>
<li><a href="https://seanfrohman.com/ai-driven-feedback-loops-fuel-agentic-product-growth/">AI - Driven Feedback Loops Fuel Agentic Product... - Sean Frohman</a></li>

</ul>
</details>

**社区讨论**: 评论者总体参与度高但观点分歧：一些人认为软件开发正在重新发现制造业早已使用的反馈循环，另一些人则认为前沿模型在长周期任务上已足够出色，复杂的工程框架已无必要。有几位提醒现在为时过早、不宜固守僵化框架，还有人提出形式化验证可作为 AI 生成代码的兜底手段。

**标签**: `#AI agents`, `#software engineering`, `#feedback loops`, `#TDD`, `#LLM`

---

<a id="item-12"></a>
## [Fibmalloc：基于斐波那契的新型通用内存分配器](https://github.com/rfgplk/fibmalloc) ⭐️ 7.0/10

一个名为 Fibmalloc 的新开源项目已发布，声称是最快的通用内存分配器，相比 TCMalloc 和 mimalloc 等成熟分配器性能提升 50–90%。它针对小对象使用每工作线程的大小类运行区，并对页大小的分配采用斐波那契伙伴分配器。 内存分配是系统编程中的关键瓶颈，更快的通用分配器可能使游戏引擎、服务器和具有可预测内存需求的计算工作节点受益。然而，这些声明是自行报告的，未经独立验证，且项目仍处于早期阶段。 该分配器专为具有可预测内存需求的工作负载设计，但正如评论者指出的，其速度可能以增加内存碎片为代价。该项目尚未经过独立基准测试，并且有人建议与 rpmalloc 等其他分配器进行比较。

hackernews · rfgplk · Dec 15, 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50907779)

**背景**: 像 malloc 和 free 这样的内存分配器负责管理程序的堆内存，其性能显著影响应用程序的速度。TCMalloc（来自 Google）和 mimalloc（来自 Microsoft）等通用分配器被广泛用作标准系统分配器的直接替代品，提供更好的可扩展性和更低的延迟。Fibmalloc 以新颖的基于斐波那契的设计进入这一领域，旨在超越这些成熟解决方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/rfgplk/fibmalloc">rfgplk/ fibmalloc : an ultra low-latency, Fibonacci Forest memory ...</a></li>
<li><a href="https://github.com/microsoft/mimalloc">microsoft/ mimalloc : mimalloc is a compact general purpose allocator ...</a></li>

</ul>
</details>

**社区讨论**: 评论者提出了对基准测试方法的担忧，要求澄清“快 50–90%”的说法，并指出 TCMalloc 在 18 项基准测试中有 13 项更快。其他人强调了速度与碎片化之间的权衡，建议与 rpmalloc 进行比较，并分享了 mimalloc 在长期运行服务中的积极经验。

**标签**: `#memory-allocator`, `#performance`, `#C/C++`, `#systems-programming`, `#benchmarking`

---

<a id="item-13"></a>
## [Anthropic 和 OpenAI 的 Go SDK 使二进制文件膨胀 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

一位开发者的博客文章指出，导入 Anthropic 和 OpenAI 的 Go SDK 会使 Go 二进制文件增大 75 MB；OpenAI API 维护者随后确认了该问题，并立即提交了一个将 SDK 二进制体积缩减 20% 的修复。 这揭示了 Go 依赖生态中一个普遍但常被忽视的问题：SDK 可能悄无声息地阻止编译器裁剪未使用的方法，从而影响所有发布基于 Go 的 AI 代理或桌面应用的开发者。维护者的快速响应表明厂商的关注能有效减小体积，但该问题很可能不限于这两个 SDK。 根本原因是包级别的 go-cmp 比较器调用了 reflect.Type.Method，迫使链接器保留 OpenAI 和 Anthropic SDK 中大部分未使用的方法；在移除这些阻碍后，一位开发者的二进制文件从超过 120 MB 降至 80 MB。其他常见元凶包括 html/template 和 gRPC 的 x/net 依赖，OpenAI 维护者还提到正在研究更多修复方案，并讨论仅提供 Responses API 端点的可能性。

hackernews · jo3_l · Dec 15, 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**背景**: Go 编译为单个静态二进制文件，其链接器通常会执行死代码消除以剔除未引用的函数和方法。然而，当代码使用反射（例如调用 reflect.Type.Method）时，编译器无法证明哪些方法未被使用，因此必须保留它们，导致体积显著膨胀。Anthropic 和 OpenAI 的 Go SDK 是用于从 Go 应用访问 Claude 和 OpenAI API 的官方客户端库，常被打包进 AI 代理工具和桌面应用中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906767">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>
<li><a href="https://github.com/anthropics/anthropic-sdk-go">GitHub - anthropics/ anthropic - sdk - go : Access to...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同该分析：Juggler Go 桌面应用的开发者表示自己也遇到了同样的问题，并通过禁用 html/template 和 gRPC 的 x/net 等方法裁剪阻碍将下载体积控制在约 30 MB；另一位开发者则建议完全不用 SDK，直接调用 API（七个提供商仅约 0.2 MB）。OpenAI API 维护者确认了问题并附上了缩减 20% 体积的提交，其他人也指出 .NET SDK 和浏览器标签页存在类似膨胀，并将其归因于忽视资源占用的“vibecoding”文化。

**标签**: `#Go`, `#SDK`, `#binary-size`, `#OpenAI`, `#Anthropic`

---

<a id="item-14"></a>
## [Aaron Patterson 发布用 Zig 编写的 Ruby 实现 ZRuby](https://github.com/tenderlove/zruby) ⭐️ 7.0/10

知名 Ruby 核心贡献者 Aaron Patterson（tenderlove）在 GitHub 上发布了 ZRuby，这是一个用 Zig 编写的业余 Ruby 实现。该项目因其混合语言架构以及可能带来更快的 Ruby 运行时，在 Hacker News 上引发了关注。 由于 Patterson 是知名的 Ruby 核心与 Rails 开发者，他的实验性实现为探索将 Zig 作为 Ruby 运行时的系统级语言提供了可信度。这也契合社区对替代性 Ruby 实现和面向性能的重新设计的广泛兴趣。 该项目明确是一个业余项目，其架构混合了多种语言：解析器用 C 编写，垃圾回收器使用 Rust 的 MMTk，而核心实现则用 Zig 编写。Patterson 表示计划在假期期间更深入地撰写关于该项目的文章，并已在 Zig 论坛上发布了路线图。

hackernews · ksec · Dec 15, 15:31 · [社区讨论](https://news.ycombinator.com/item?id=50906148)

**背景**: Ruby 是一种解释型、面向对象的编程语言，广泛用于 Web 开发，其主要实现是由 Ruby 核心团队维护的 CRuby。Zig 是一种通用系统编程语言和工具链，注重健壮性和性能。MMTk 是一个内存管理工具包，提供可供语言运行时使用的垃圾回收组件。Aaron Patterson 网名 tenderlove，是长期的 Ruby 和 Rails 贡献者，曾参与 Ruby 的 JIT 编译器和核心开发工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ziglang.org/">Home Zig Programming Language</a></li>
<li><a href="https://github.com/ruby/ruby">GitHub - ruby / ruby : The Ruby Programming Language · GitHub</a></li>
<li><a href="https://www.rubyevents.org/profiles/tenderlove">Aaron Patterson | RubyEvents.org</a></li>

</ul>
</details>

**社区讨论**: 评论者对 Zig、C 解析器和 Rust 垃圾回收器的不同寻常组合很感兴趣，其中有人询问在 Zig 中使用 MMTk 的体验。其他人讨论了纯 Rust 的 mruby/edge 虚拟机等替代实现，并提出了将现有 Ruby 代码移植到 ZRuby 的策略。Patterson 本人也加入了讨论，回答问题并指向他的路线图。

**标签**: `#Ruby`, `#Zig`, `#programming languages`, `#runtime implementation`, `#open source`

---

<a id="item-15"></a>
## [Fly.io 推出 Sprites 2，专为 AI 编程代理打造](https://docs.fly.io/sprites/sprites-2/overview) ⭐️ 7.0/10

Fly.io 推出了 Sprites 2，这是一个用于在预配置、可分支的环境中运行编程代理的平台。该版本新增了环境分支、自定义镜像、SSH 支持、Sprites 之间的内部网络以及基于 cron 的自动化任务。 这为团队提供了一个托管后端，用于针对真实项目运行多个 AI 编程代理，每个代理都需要自己独立的应用程序及其依赖副本。这表明代理基础设施正成为与 E2B、Daytona 和 Modal 等沙箱并列的独立云产品类别。 Sprites 是硬件隔离的微虚拟机，可以持久化或一次性使用，支持对整个环境进行检查点保存与恢复，并可从持久检查点分支到临时磁盘。它们还支持通过 SSH 进行 git push、scp 和 rsync，支持带 TCP 唤醒的 TCP 服务，以及细粒度连接到 Fly 组织。

hackernews · tosh · Dec 15, 16:32 · [社区讨论](https://news.ycombinator.com/item?id=50906969)

**背景**: AI 编程代理需要运行应用程序及其依赖服务的副本，以测试它们构建的内容，而同时运行多个代理意味着要运行整个技术栈的多个副本。Sprites 是 Fly.io 为代理提供的 Linux 计算机，基于 Firecracker 微虚拟机构建，可提供虚拟机级别的隔离和快速启动。环境分支让代理可以从已知良好的状态分支，而不必从头重建。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fly.io/sprites/">Sprites by Fly . io | Linux computers for agents</a></li>
<li><a href="https://dev.to/thedailyagent/top-5-code-sandboxes-for-ai-agents-in-2026-58id">Top 5 Code Sandboxes for AI Agents in 2026 - DEV Community</a></li>
<li><a href="https://northflank.com/blog/top-blaxel-alternatives-for-ai-sandbox-and-agent-infrastructure">Top Blaxel alternatives for AI sandbox and agent ... — Northflank</a></li>

</ul>
</details>

**社区讨论**: 一位设计合作伙伴表示，Sprites 2 作为即插即用的后端，可在真实客户项目上运行编程代理，一位 Fly 团队成员也在讨论中回答了架构问题。其他人则对定价表示担忧，一位用户估算运行 8 小时的 sprite 约需 115 美元，而 comparable 的 EC2 实例仅需约 6 美元；另一位用户则回顾了 Fly 过去的可靠性和免费套餐问题。

**标签**: `#AI agents`, `#infrastructure`, `#Fly.io`, `#developer tools`, `#cloud computing`

---

<a id="item-16"></a>
## [Perplexity 在 Agent API 中推出浏览器功能](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api) ⭐️ 7.0/10

Perplexity 在 Agent API 中推出了浏览器功能，为 AI 智能体提供搜索和浏览能力，以便检索并综合网络信息。该发布通过官方博客文章宣布，并在讨论帖中获得了 91 分和 55 条评论的强烈社区参与。 此次发布将 Perplexity 定位为智能体 AI 的基础设施提供商，而为智能体提供可靠的网络访问正成为核心构建模块。它加剧了与 Vercel 的 agent-browser、Browser Use 等开源及商业智能体浏览器工具的竞争，并影响需要实时网络数据的自主智能体开发者。 Perplexity 的 Agent API 文档列出了多个按 token 计价的模型和速率限制，其中包括针对 perplexity/glm-5.3-flash 的 $0.00 Orchestrator API 促销层级，每个组织上限为 1,000,000 TPM 和 5,000,000 TPH。讨论中反复提到的一个注意事项是，找到正确的页面并不总能呈现智能体真正需要的信息，而且第三方搜索 API 可能被弃用，迫使团队更换供应商。

hackernews · gmays · Dec 15, 15:13 · [社区讨论](https://news.ycombinator.com/item?id=50905922)

**背景**: AI 智能体越来越需要浏览实时网络来完成任务，因此涌现出不断壮大的智能体浏览器工具生态，包括 Vercel 用 Rust 构建的开源 agent-browser 命令行工具、Browser Use 的隐身浏览器基础设施，以及 Browserbase、Steel 等云浏览器平台。这些工具通常用会话隔离、代理支持和反机器人处理来封装 Chromium，并通过 API、命令行或模型上下文协议（MCP）向智能体暴露控制能力。Perplexity 的 Agent API 是其面向开发者、用于基于其模型构建智能体的接口，而加入浏览器能力使智能体能够搜索和阅读页面，而不仅仅依赖模型自身知识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.perplexity.ai/docs/agent-api/models">Agent API Models - Perplexity</a></li>
<li><a href="https://o-mega.ai/articles/top-10-anchor-browser-alternatives-2026">Top 10 Anchor Browser Alternatives (2026) | o-mega</a></li>
<li><a href="https://brightdata.com/blog/ai/best-agent-browsers">10 Best Agentic Browsers in 2026 (Ranked)</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持积极态度，但指出该能力并非全新，多人提到了现有替代方案：一位开发者正在构建 REL，这是一个本地运行的 macOS 智能体浏览器，采用 Rust 后端、打过补丁的 Chromium、带独立代理和指纹防护的隔离会话，并支持 MCP、命令行和 Python 连接；另一位则提到了 Vercel 的开源 agent-browser。一位质疑者认为 Claude、OpenAI 以及其他智能体框架已经能做到同样的事，还有一位从业者分享了教训：他曾基于 browserless、Azure Durable Functions 和 Google Search API 构建类似系统，随后 Google 弃用了该 API。

**标签**: `#AI agents`, `#browser automation`, `#Perplexity`, `#agent infrastructure`, `#web search`

---

<a id="item-17"></a>
## [Windows 测试 NtBasic 与 TrustedApp 隔离子系统](https://blog.himanshuanand.com/2026/12/windows-basic-process-trustedapp/) ⭐️ 7.0/10

微软正在测试两个新的应用程序隔离子系统 NtBasic 和 TrustedApp，这是 Windows 向基于能力的安全模型推进的一部分。此举表明 Windows 正转向类似苹果和谷歌的平台加固方式，即应用程序必须显式请求资源访问权限，而非默认继承广泛的系统权限。 这一架构变化可能从根本上改变 Windows 应用程序访问文件、设备和硬件的方式，影响开发者和最终用户。它使 Windows 与现代移动端安全模型保持一致，并可能减少利用过度宽松的应用权限进行攻击的恶意软件的攻击面。 这些子系统被描述为基于能力的隔离模型的一部分，但关于 NtBasic 程序如何与非文件资源（如单个 USB 设备、当前活动的麦克风或传感器）交互的实际问题仍然存在。一些文件读取器和渲染器可能还需要 GPU 访问权限，这使严格隔离变得更加复杂。

hackernews · unknownhad · Dec 15, 17:11 · [社区讨论](https://news.ycombinator.com/item?id=50907564)

**背景**: 基于能力的安全是一种计算模型，其中访问权限由引用特定对象的不可伪造令牌表示，而不是由广泛的用户或进程权限表示。微软已公开表示将更加关注应用安全和平台加固，类似于 iOS 和 Android 使用的沙箱与权限模型。NtBasic 和 TrustedApp 子系统似乎是朝 Windows 桌面引入这一模型迈出的早期步骤。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Capability-based_security">Capability - based security - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对转向基于能力的安全表示鼓舞，有人称这表明 Windows 正在加入基于能力的操作系统潮流。然而，多人提出了实际担忧，涉及细粒度设备访问、文件读取器和渲染器对 GPU 的需求，以及文章带有大语言模型风格的措辞。一位评论者认为这是优先级错位，主张微软应先修复基本的更新缺陷。

**标签**: `#Windows`, `#security architecture`, `#capability-based security`, `#application isolation`, `#platform security`

---

<a id="item-18"></a>
## [Kyber：面向 Postgres 实时查询的开源数据库内响应式引擎](https://kybersql.com/whitepaper) ⭐️ 7.0/10

Kyber 是一个面向 PostgreSQL 的开源 C 扩展，它通过挂钩查询执行器来跟踪 SELECT 执行期间访问的索引范围，从而在后续写入时实现智能失效。创建者指出，这种与 Convex 类似的索引范围失效方法可以完全在数据库内实现，并且包含一条专用的快速路径。 实时查询对于需要实时响应数据库变化的响应式应用和 AI 智能体基础设施越来越重要。原生数据库内方案相比外部流式系统可能提供更低的延迟和更紧密的集成，同时作为开源扩展可供任何 Postgres 用户使用。 该扩展依赖 PostgreSQL 的执行器钩子机制，这使其与 Postgres 内部实现和版本兼容性紧密绑定。社区提出的关于保证送达（LISTEN/NOTIFY 的已知弱点）以及按订阅者设置批处理窗口以控制 UI 更新频率的问题尚未得到解答。

hackernews · colinmcd · Dec 15, 16:42 · [社区讨论](https://news.ycombinator.com/item?id=50907117)

**背景**: PostgreSQL 扩展是加载到服务器中的共享库，可以通过注册钩子函数来改变数据库行为，例如在查询规划和执行期间触发的执行器钩子。实时查询让应用可以订阅任意 SELECT 语句的结果，并在底层数据变化时收到更新，但要高效实现这一点，需要知道查询依赖哪些行或索引范围。现有方案包括基于 LISTEN/NOTIFY 的通知，以及像 Materialize 这样在数据库之外维护物化视图的外部流式系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/taminomara/psql-hooks/blob/master/Detailed.md">psql- hooks /Detailed.md at master · taminomara/psql- hooks · GitHub</a></li>
<li><a href="https://pgxn.org/dist/citus/src/backend/distributed/README.html">README / PostgreSQL Extension Network</a></li>
<li><a href="https://medium.com/@theopinionatedev/we-tried-running-postgres-extensions-in-rust-heres-why-it-s-a-minefield-566f00f6fade">We Tried Running Postgres Extensions in Rust... | Medium</a></li>

</ul>
</details>

**社区讨论**: 评论者询问 Kyber 是否提供保证送达、与长期存在的 Materialize 相比如何，以及能否按订阅者配置批处理窗口，以限制拥有数千个实时单元格的仪表板的更新频率。还有评论者指出其名称与无关的 Kyber 实时流式/控制项目存在冲突。

**标签**: `#Postgres`, `#databases`, `#live-queries`, `#open-source`, `#C-extension`

---

<a id="item-19"></a>
## [CISA 将两个在野利用漏洞加入 KEV 目录](https://www.cisa.gov/news-events/alerts/2026/12/15/cisa-adds-two-known-exploited-vulnerabilities-catalog) ⭐️ 7.0/10

2026 年 12 月 15 日，CISA 基于在野利用证据，将 Broadcom VMware vCenter Server 的认证不当漏洞 CVE-2026-123903 和 ONLYOFFICE Workspace 的数据真实性验证不足漏洞 CVE-2026-142119 加入已知被利用漏洞（KEV）目录。 此次 KEV 收录确认这两个漏洞正被真实攻击利用，并根据具有约束力的操作指令 BOD 26-04 要求美国联邦民用机构优先快速修复，同时提醒所有防御者应尽快为相关产品打补丁。 CISA 指出此类漏洞是常见的攻击向量，对联邦企业构成重大风险；BOD 26-04 特别优先处理公开暴露资产上、利用后可获得完全控制权的 KEV 所列 CVE，并要求机构检查补丁应用前是否已被入侵；该公告本身除 CVE 编号外提供的技术细节有限。

rss · CISA Cybersecurity Advisories · Dec 15, 12:00

**背景**: CISA 的已知被利用漏洞（KEV）目录是一份公开清单，收录该机构有可靠证据表明已在真实攻击中被利用的软件漏洞，每个条目都带有美国联邦民用机构必须完成修复的截止日期。VMware vCenter Server 是 VMware 虚拟基础设施的集中管理平台，因此其中的认证漏洞尤其危险，因为一旦被利用可能获得管理员级访问权限。ONLYOFFICE Workspace 是一套自托管的文档、邮件和团队协作套件，数据真实性验证缺陷可能破坏对其内容完整性的信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://audiotale.net/articles/what-is-the-cisa-kev-catalogue-bod-26-04-due-dates-forensic-triage-and-how-to-us">What is the CISA KEV catalogue ? BOD 26-04 due dates, forensic...</a></li>
<li><a href="https://fieldeffect.com/blog/vmware-vcenter-zero-day-fixed">VMware vCenter authentication bypass zero-day fixed</a></li>
<li><a href="https://www.onlyoffice.com/workspace">Your virtual digital workspace | ONLYOFFICE</a></li>

</ul>
</details>

**标签**: `#CISA KEV`, `#VMware vCenter`, `#ONLYOFFICE`, `#active exploitation`, `#vulnerability management`

---

<a id="item-20"></a>
## [CERT/CC 警告 SmartOS 路由器存在多个漏洞](https://kb.cert.org/vuls/id/690630) ⭐️ 7.0/10

CERT/CC 发布公告 VU#690630，披露 SmartOS 中存在多个影响 ADTRAN 和 SmartRG 路由器的漏洞，包括未认证的 root 命令执行、任意文件读写、内存耗尽型拒绝服务、无线拒绝服务以及可预测的默认 Wi-Fi PSK 破解。ADTRAN 建议升级至 SmartOS 26.11.4.1，但部分不兼容的已停产 SmartRG SRG 系列设备可能无法获得补丁。 这些漏洞使能够访问管理界面的攻击者可以完全控制受影响的路由器，可能使家庭和小型企业网络面临远程代码执行、数据窃取和 Wi-Fi 密钥恢复的风险。由于 SmartOS 广泛用于 ISP 管理的住宅网关，其影响会波及依赖这些设备进行宽带连接的订阅用户和支持人员。 公告列出了十个 CVE，包括 CVE-2026-132152（SmartOS 26.6.7.1 及更早版本中 orangerpcd 的 login JSON-RPC 方法存在未认证 OS 命令注入）、CVE-2026-132188（默认 Wi-Fi PSK 由 MAC 地址和序列号的非加密线性变换生成，可在 WPA2 网络上离线破解）以及 CVE-2026-132189/132190（SSH clish 的 tcl 命令执行和路径遍历）。修复版本为 SmartOS 26.11.4.1，但已停产的 SmartRG SRG 系列设备可能无法获得更新。

rss · CERT CC Vulnerability Notes · Dec 15, 15:13

**背景**: SmartOS 是一种宽带客户终端设备（CPE）操作系统和管理平台，用于 ADTRAN 和 SmartRG 的住宅网关、路由器及网络设备。它为管理员、支持人员和 ISP 订阅用户提供基于 Web 的管理界面、远程管理及诊断功能。这些漏洞源于暴露的 JSON-RPC 端点、CGI 脚本和 SSH 命令行界面未能充分验证输入或身份认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://convergedigest.com/adtrans-smartos-gateways-leverage-super/">ADTRAN 's SmartOS gateways leverage... - Converge Digest</a></li>
<li><a href="https://gentek.com/vendors/smartrg/">gentek.com/vendors/ smartrg</a></li>

</ul>
</details>

**标签**: `#vulnerability`, `#CERT advisory`, `#routers`, `#SmartOS`, `#embedded security`

---

<a id="item-21"></a>
## [CERT/CC 警告 SmartOS CPE 固件存在 root 命令注入漏洞](https://kb.cert.org/vuls/id/368168) ⭐️ 7.0/10

CERT/CC 发布了漏洞公告 VU#368168（CVE-2026-132192），披露 SmartOS 10.8.4.1 至 26.6.10.1 版本的 /juci/diagnostics Web 界面存在操作系统命令注入漏洞。任何已认证用户（包括低权限的 Support 和 ISP 订阅者账户）均可利用该漏洞以 root 身份执行任意命令。 该漏洞影响大量 SmartRG 和 SDG 系列住宅网关及 ISP 管理的路由器，攻击者可能借此完全控制设备、植入持久后门并访问敏感数据。由于管理界面可能在 80/443 端口暴露于 WAN，配置不当的部署存在远程利用风险。 该漏洞源于 juci.shell() 辅助函数中基于正则表达式拒绝列表的过滤不完整，未能中和通过 JSON-RPC 方法（包括所有 /juci/diagnostics 方法和 setpassword）传入的所有 shell 元字符。官方建议升级至 SmartOS 26.11.4.1，但旧款 SRG 系列设备（SR400ac、SR905ac、SE80ac）因最后支持版本为 10.8.12.1 而无法获得补丁。

rss · CERT CC Vulnerability Notes · Dec 15, 15:05

**背景**: 此处的 SmartOS 指一种宽带客户终端设备（CPE）操作系统和管理平台，用于住宅网关、路由器和网络设备，为管理员、支持人员和 ISP 订阅者提供基于 Web 的管理界面和诊断功能。操作系统命令注入（CWE-78）是指未受信任的输入未经适当净化即被传入 shell，从而使攻击者能够执行任意系统命令。/juci/diagnostics 端点是 JUCI Web GUI 框架的一部分，其 JSON-RPC 方法会将用户控制的参数传递给 juci.shell() 辅助函数以执行命令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Customer-premises_equipment">Customer - premises equipment - Wikipedia</a></li>
<li><a href="https://security-resilience.ai/cve/CVE-2024-2448.html">CVE -2024-2448 | Security Resilience</a></li>

</ul>
</details>

**标签**: `#vulnerability`, `#command-injection`, `#CVE-2026-132192`, `#SmartOS`, `#CERT-CC`, `#IoT-security`

---

<a id="item-22"></a>
## [Netflix 采用框架无关的隔离方案沙箱化 AI 代理](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7?source=rss----2615bd06b42e---4) ⭐️ 7.0/10

Netflix 工程团队详细介绍了一种隔离封装方案：在 Linux 上使用 bubblewrap、在 macOS 上使用 seatbelt 将 AI 代理运行于操作系统原生沙箱中，同时由中间人代理和管理服务器执行网络策略并实现全舰队可观测性。该方案与具体代理框架无关，因此适用于开发者选择的任何代理框架或模型，而无需针对每个框架单独集成安全机制。 代表开发者行事的 AI 代理会继承开发者的信任，却不具备开发者的判断力，随着代理式工具在企业中普及，这构成了严重的安全缺口。Netflix 的分层、按风险分级的方案为在代理现有运行环境中保障其安全提供了实用蓝图，而无需强制迁移到新平台。 默认层级采用操作系统原生隔离（bubblewrap/seatbelt），使代理可直接在用户机器上运行并访问宿主环境，同时配合检测与监控；对于更高风险场景，仍可选用完全独立的虚拟机等更强隔离方式。沙箱之外运行着两个进程：一个控制 L4/L7、TLS 和 DNS 流量的中间人代理，以及一个协调沙箱、代理与策略传播的管理服务器。

rss · Netflix Technology Blog · Dec 15, 18:05

**背景**: 代理框架（agentic harness）是围绕 AI 模型的执行框架，负责管理工具调用、上下文、审批策略和可观测性，企业越来越多地允许开发者自行选择框架和模型。沙箱化通过隔离代理代码执行来限制影响范围，但标准容器与宿主共享内核，通常被认为不足以应对 AI 生成的代码，因此操作系统原生沙箱和微虚拟机是常见替代方案。Netflix 的设计灵感来自 Anthropic 开源的 Claude Sandbox 运行时。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gradial.com/guides/agent-harness">What Is an Agentic Harness ? Agent Harness Guide | Gradial</a></li>
<li><a href="https://northflank.com/blog/how-to-sandbox-ai-agents">How to sandbox AI agents in 2026: MicroVMs, gVisor & isolation ...</a></li>
<li><a href="https://drel.ai/blog/agent-sandboxing-isolation">Agent sandboxing — what isolation means for AI agents | Drel</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#sandboxing`, `#security architecture`, `#agentic AI`, `#Netflix engineering`

---

<a id="item-23"></a>
## [Netflix 在服务网格层捕获 GenAI 请求负载](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a?source=rss----2615bd06b42e---4) ⭐️ 7.0/10

Netflix 工程师详细介绍了其 GenAI 请求与响应体捕获管道：在服务网格代理层（基于 Envoy 的 proxyd）上，对 Model Gateway 和 MCP Gateway 的流量进行统一采集。在最初的宿主机内方案被证明不够用之后，他们将负载级别的处理迁移到了专门的数据日志集群，以确保采集不会与请求服务争抢资源。 延迟、状态码和错误率等常规网格遥测无法揭示实际发送给模型的提示词、工具定义或媒体内容，因此负载捕获对于诊断 GenAI 工作负载的质量与效率问题至关重要。Netflix 的做法表明，大型组织可以在不要求每个应用团队采用统一日志库或模式的前提下，对多模态、流式的 AI 流量获得深度可观测性。 该管道必须处理差异极大的负载规模——纯文本对话仅几 KB，长对话或大型工具模式可达数百 KB 甚至数 MB，而图像编码后可能增加约 20 MB——同时还要应对长时流式响应和不同厂商的格式差异。其首要约束是服务可用性：即使采集变慢、不可用或超出资源预算，模型请求仍必须正常完成。

rss · Netflix Technology Blog · Dec 15, 18:05

**背景**: Netflix 已广泛采用基于 proxyd（其开源 Envoy 代理的部署版本）的服务网格，该网格位于面向模型和工具等 GenAI 平台原语的集中式网关之前。由于代理将每个请求都视为头部、消息体字节和线上事件，它能在不同 API 和厂商之间提供统一的观测点，而无需网关应用再次解析或序列化消息体。不过，大多数网络代理会有意避免读取请求体，因为缓冲它们会带来与体积成正比的内存和时间开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/ai/playbook/solutions/genai-gateway/key-considerations">Key considerations for designing a GenAI gateway ... | Microsoft Learn</a></li>
<li><a href="https://lmversity.com/learn/genai-app-dev/observability-for-genai">Observability for GenAI Features · GenAI App Dev · LMVersity</a></li>
<li><a href="https://embargo.splunk.com/en_us/blog/artificial-intelligence/splunking-llm-gateways.html">Enhance AI observability and security with LLM Gateways . | Splunk</a></li>

</ul>
</details>

**标签**: `#GenAI`, `#observability`, `#AI infrastructure`, `#streaming`, `#Netflix engineering`

---

<a id="item-24"></a>
## [Anthropic 内部平台同时运行 4.3 万个 Agent，服务 5300 名员工](https://www.huxiu.com/article/4913829.html) ⭐️ 7.0/10

Anthropic 披露，截至 2026 年 10 月，其使用最广泛的内部 Agent 平台在任何时刻都同时运行着约 4.3 万个 Agent，而公司员工约为 5300 人。该公司将这一数据作为内部 Agent 规模化实践的实证公开发布，显示 Agent 数量已大幅超过员工人数。 这是企业级真实生产环境中 Agent 集群规模的罕见一手证据，为基础设施与平台团队在并发、编排和治理方面提供了具体参照。它也表明，Agent 与员工比例远高于 1:1 正在成为一种可落地的运营模式，而不再是思想实验。 Anthropic 随附的分析指出，每增加一个 Agent 仍有帮助，但通常不如前一个带来的增益大，这意味着随着 Agent 集群扩大存在边际收益递减。该数字指的是单一最常用内部平台上同时运行的 Agent 数量，而非历史上创建过的 Agent 总数。

rss · BALA AI News · Dec 15, 23:30

**背景**: AI Agent 是能够规划并执行多步骤任务的自主软件工作者，通常被并行调用来同时处理大量请求。同时运行数万个 Agent 需要编排层来管理并发、路由、记忆和安全护栏，MuleSoft 以及多种多 Agent 框架正在这一领域展开竞争。Claude 模型开发商 Anthropic 一直在发布关于 Agent 集群在其自身运营中规模化表现的研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/institute/scaling-agents">Evidence from scaling agents at Anthropic \ Anthropic</a></li>
<li><a href="https://cellcog.ai/blog/anthropic-agent-teams-scaling/">Anthropic Has 43 , 000 Agents for 5,300 Employees | CellCog</a></li>
<li><a href="https://www.prowesssoft.com/understanding-mulesoft-agent-fabric/">MuleSoft Agent Fabric: Orchestrate & Govern AI Agents</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Anthropic`, `#enterprise AI`, `#agent infrastructure`, `#AI operations`

---