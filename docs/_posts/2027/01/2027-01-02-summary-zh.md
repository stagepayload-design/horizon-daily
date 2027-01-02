---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
permalink: /2027/01/02/summary-zh.html
---

> From 59 items, 10 important content pieces were selected

---

1. [Nuclei v3.12.0 安全版本替换已泄露的模板签名密钥](#item-1) ⭐️ 8.0/10
2. [Ask HN：开发者热议避免 AI 供应商锁定的工具](#item-2) ⭐️ 7.0/10
3. [微软发布 TRELLIS.3 统一 3D 生成模型](#item-3) ⭐️ 7.0/10
4. [Matt Godbolt 发布 OoOpsie：交互式乱序 CPU 流水线模拟器](#item-4) ⭐️ 7.0/10
5. [18 KiB 纯 C 语音活动检测器，无需神经网络](#item-5) ⭐️ 7.0/10
6. [软件业的真正瓶颈是需求而非供给？](#item-6) ⭐️ 7.0/10
7. [Linux Wi-Fi 驱动可在用户空间运行，内核不再是必需](#item-7) ⭐️ 7.0/10
8. [新版 Claude 模型更愿意实现用户追踪功能](#item-8) ⭐️ 7.0/10
9. [亚马逊玩具手机暗藏回连服务器并发送短信的程序](#item-9) ⭐️ 7.0/10
10. [中国电信开源星辰 Xing4.1-Flash，8192 张昇腾 910C 训练](#item-10) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Nuclei v3.12.0 安全版本替换已泄露的模板签名密钥](https://github.com/projectdiscovery/nuclei/releases/tag/v3.12.0) ⭐️ 8.0/10

ProjectDiscovery 发布了 Nuclei v3.12.0，此前用于签署官方模板的私钥于 2027 年 1 月 1 日泄露。新版本不再信任旧密钥，并将官方模板迁移到新的签名密钥，要求所有使用 v3.11.1 及更早版本的用户立即更新。 由于 Nuclei 是广泛使用的漏洞扫描器，签名密钥泄露可能让攻击者伪造看似官方的恶意模板，并在未修补的安装上运行。对于依赖模板签名来验证扫描内容完整性和来源的防御者来说，及时更新至关重要。 截至 v10.5.5 发布的模板仍可继续使用，因为 Nuclei 会依据内置的已知官方模板列表进行校验，而不是依赖旧密钥；但此后发生变更的旧版本模板在更新前可能显示为未签名。用户自行签名的模板不受影响，无需重新签名；无法立即更新的用户应仅使用官方 nuclei-templates 仓库中的模板，且不要依赖签名来判断模板是否官方。

github · ehsandeep · Jan 1, 16:01

**背景**: Nuclei 是一款开源的高性能漏洞扫描器，使用简单的 YAML 模板来检测 CVE、信息暴露、错误配置和默认凭据。ProjectDiscovery 引入了签名模板机制，让用户能够验证官方内容的来源和完整性，Nuclei 会内嵌公钥并在处理模板时检查签名。此前的签名绕过漏洞 CVE-2024-43405 凸显了这一签名机制对供应链安全的重要性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.projectdiscovery.io/templates/reference/template-signing">Review details on template signing for Nuclei</a></li>
<li><a href="https://www.cloudspress.com/code-execution-flaw-found-in-nuclei-vulnerability-scanner-cve-2024-43405-explained/">CVE-2024-43405: Nuclei Template Signature Bypass and Fix</a></li>
<li><a href="https://github.com/projectdiscovery/nuclei">projectdiscovery/ nuclei : Nuclei is a fast, customizable vulnerability ...</a></li>

</ul>
</details>

**标签**: `#nuclei`, `#security-release`, `#supply-chain`, `#vulnerability-scanner`, `#code-signing`

---

<a id="item-2"></a>
## [Ask HN：开发者热议避免 AI 供应商锁定的工具](https://news.ycombinator.com/item?id=51147014) ⭐️ 7.0/10

一个 Ask HN 帖子（206 分、214 条评论）询问从业者使用哪些工具和模型来避免 AI 编程智能体的供应商锁定，起因是 Anthropic 近期的风波、模型快速迭代以及关于禁用开放权重模型的讨论。讨论中出现了 NixOS 配置模块、自托管 Forgejo 代码托管平台和沙箱化智能体运行框架等具体方案，也有人提出反向观点：专门用于避免锁定的工具本身会制造新的锁定。 AI 编程智能体正成为关键业务基础设施，因此依赖单一供应商会让团队面临定价变动、模型下线、监管禁令和供应商倒闭等风险。该讨论为 AI 基础设施和智能体部署策略提供了实用参考，尽管它属于社区观点而非一手证据。 评论者介绍了使用 NixOS 配合 harness 配置模块，将通用配置分发到多个智能体运行框架；采用中心辐射式架构，让沙箱化 harness 通过 tailnet 连接无头云端实例；以及自托管 Forgejo 代码托管平台。另一些人认为，只要遵循 git worktree 等基本卫生习惯，切换模型和 harness 已经很快，而且纯 Markdown 文档加 `--help` 就能替代 skills、插件和复杂的 AGENTS.md 指令。

hackernews · newswangerd · Jan 1, 14:12

**背景**: 供应商锁定是指产品或工作流过度依赖某一供应商的 API、格式或工具，导致迁移成本高昂甚至不可行。在 AI 编程智能体领域，锁定可能来自专有的智能体运行框架、特定模型的提示格式、MCP 等插件生态，以及云端托管的内存或配置。开放权重模型是指权重公开的模型，可以自行托管，从而减少对单一 API 供应商的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models">Comparison of AI Models across Intelligence... | Artificial Analysis</a></li>
<li><a href="https://clusterbid.com/blog/gpu-vendor-lock-in-mitigation-complete-guide-2026">GPU Vendor Lock - In Mitigation Guide 2026: Strategies... | ClusterBid</a></li>

</ul>
</details>

**社区讨论**: 整体情绪务实：多位评论者分享了详细的自托管方案，也有人反驳说避免锁定的工具本身就是陷阱，而 Markdown 文档、worktree 和 `--help` 等简单可移植的做法更持久。一位 Mac mini 用户指出其中的讽刺之处：现在可以让智能体帮忙降低自身配置被锁定的风险，并把记忆保存在通过 iCloud 同步的本地 Markdown 文件中。

**标签**: `#AI agents`, `#vendor lock-in`, `#developer tooling`, `#AI infrastructure`, `#open-weight models`

---

<a id="item-3"></a>
## [微软发布 TRELLIS.3 统一 3D 生成模型](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软发布了 TRELLIS.3，这是一个统一的 3D 生成模型，允许创作者和智能体在推理时组合几何操作，支持整体形状生成、表面细化和区域编辑，同时保留周围几何结构。目前 GitHub 仓库仅提供形状生成推理代码，模型权重尚未发布。 TRELLIS.3 能够在单一模型中执行多种 3D 操作，这可能简化游戏开发、3D 打印和设计工作流中的资产生成流程。然而，由于权重尚未发布，社区无法立即进行实际应用和实验，限制了其即时影响力。 该模型支持资产生成、场景生成、部件分解、编辑和重建，同一模型可以生成整体形状、细化表面或更新选定区域，同时保留周围几何结构。目前仓库仅包含形状生成推理代码，权重尚未提供。

hackernews · lasajar · Jan 1, 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**背景**: TRELLIS 是微软基于统一结构化潜在表示和 Rectified Flow Transformers 构建的原生 3D 生成模型系列，能够从图像高质量地创建 3D 资产。早期版本如 TRELLIS 2 已被社区用于生成游戏资产和可 3D 打印模型的工作流中，常与 ComfyUI 等工具结合使用。TRELLIS.3 延续了这一系列，并提供了一个可在推理时组合多种几何操作的统一模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft/ TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>
<li><a href="https://docs.comfy.org/tutorials/3d/trellis2">TRELLIS .2 in ComfyUI: Image to 3 D Models With PBR... - ComfyUI</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了使用 AI 3D 生成制作节日 3D 打印礼物和游戏资产工作流的实际经验，指出 TRELLIS 2 虽然可用，但需要多步流程（图像到模型到动画到骨骼映射）才能产出游戏就绪的结果。多位用户强调原始输出往往面数过高或略有偏差，需要良好的工作流或 Astra 等替代工具才能获得生产级资产。

**标签**: `#3D generation`, `#AI/ML`, `#Microsoft`, `#game development`, `#3D printing`

---

<a id="item-4"></a>
## [Matt Godbolt 发布 OoOpsie：交互式乱序 CPU 流水线模拟器](https://ooopsie.dev/) ⭐️ 7.0/10

Compiler Explorer 的创造者 Matt Godbolt 发布了 OoOpsie，这是一个支持多种 CPU 类型的交互式乱序 CPU 流水线模拟器和探索工具。据配套博客文章说明，该网站是在大量 AI 辅助下构建的。 OoOpsie 为开发者和学生提供了一种直观的方式来理解现代超标量 CPU 如何乱序调度指令，而这一主题通常很难可视化。由知名工具作者发布并获得社区热烈反响，凸显了人们对易于上手的微架构教育工具日益增长的需求。 该工具可对多种 CPU 类型的乱序执行进行可视化，定位为教育性探索工具；作者明确披露其开发过程大量使用了 AI 辅助。社区成员指出 llvm-mca 可在命令行提供类似的流水线时序信息，还有人建议去掉 3D 界面、改用更简洁的 2D 视图。

hackernews · mattgodbolt · Jan 1, 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51146566)

**背景**: 乱序执行是一种用于高性能 CPU 的指令调度技术，它会在操作数就绪后立即执行相互独立的指令，而不是严格按程序顺序执行，从而让执行单元保持忙碌。超标量 CPU 将这一技术与多条流水线结合，每个周期可并行执行多条指令。像 OoOpsie 这样的可视化模拟器能帮助学习者看到原本不可见的流水线冒险、停顿和调度效应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Out-of-order_execution">Out - of - order execution - Wikipedia</a></li>
<li><a href="https://15721.courses.cs.cmu.edu/spring2020/slides/13-execution.pdf">CMU SCS 15-721 (Spring 2020) :: Query Execution & Processing</a></li>

</ul>
</details>

**社区讨论**: 评论者反响热烈，称赞 OoOpsie 是帮助建立现代 CPU 心智模型的宝贵工具和实用的教学辅助。一些人对 AI 编写的项目心情复杂，但也认可其成果；还有人将其与 llvm-mca 进行比较，并建议去掉 3D 界面、改善移动端可读性。

**标签**: `#CPU microarchitecture`, `#simulation`, `#developer tools`, `#education`, `#AI-assisted development`

---

<a id="item-5"></a>
## [18 KiB 纯 C 语音活动检测器，无需神经网络](https://arxiv.org/abs/2612.49265) ⭐️ 7.0/10

一篇新的 arXiv 论文提出了一种仅用 18 KiB C 代码实现的语音活动检测（VAD）方案，它通过迭代式启发式学习工作流、针对固定评估门限反复精炼显式 DSP 代码来构建，而非训练神经网络。作者同时公开了实现代码仓库（code-vad）。 这表明无需依赖哪怕最小的神经网络模型，也能实现可用的音频检测，使其适用于微控制器等资源极度受限的嵌入式设备。它也预示着启发式学习与程序合成方法正成为传统机器学习之外的一条更广泛的技术路线。 该检测器是语音活动检测器，只判断是否存在语音，并不进行语音转文字，且依赖手工设计的 DSP 启发式规则而非学习得到的权重。论文称代码是通过针对固定评估门限的迭代式启发式学习工作流精炼而成，实现代码托管在 cnbeining/code-vad 的 GitHub 仓库中。

hackernews · freelaptops · Jan 1, 20:54 · [社区讨论](https://news.ycombinator.com/item?id=51152038)

**背景**: 语音活动检测（VAD）是一项经典的数字信号处理任务，用于将语音与背景噪声区分开来，常作为语音识别、语音助手和常开音频唤醒系统的前端。传统 VAD 使用手工调优的 DSP 特征与阈值，而现代系统越来越多地采用小型神经网络，但这类模型在低功耗微控制器上往往难以容纳和实时运行。论文提到的启发式学习，是指针对评估标准迭代精炼显式代码，而非对模型权重进行基于梯度的训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LetsBuildAndChange/DSP-Embedded-Project">GitHub - LetsBuildAndChange/ DSP - Embedded -Project: Real-time C++...</a></li>
<li><a href="https://armkeil.blob.core.windows.net/developer/Files/pdf/white-paper/guide-to-cortex-m-voice-solutions.pdf">Voice On Arm: A Guide To</a></li>
<li><a href="https://www.biometricupdate.com/202003/cevas-dsp-and-speech-recognition-integrate-with-tensorflow-lite-for-microcontrollers">Ceva’s DSP and speech recognition integrate with... | Biometric Update</a></li>

</ul>
</details>

**社区讨论**: 评论者对该方法反应积极，有人指出这类启发式学习论文在未来几个月可能会越来越多。几位评论者澄清该工具是检测语音活动而非进行语音转文字，还有人分享说 VAD 实际上更接近背景噪声检测而非语音识别。另一些人强调它对微控制器的价值——即使最小的神经网络也难以容纳和运行，并设想将其与同样方式构建的声码器结合，或在 ESP32 等芯片上用于设备端 SDR 处理。

**标签**: `#voice-activity-detection`, `#embedded-systems`, `#heuristic-learning`, `#DSP`, `#microcontrollers`

---

<a id="item-6"></a>
## [软件业的真正瓶颈是需求而非供给？](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 7.0/10

Codemanship 的一篇随笔提出，软件行业真正的制约因素是需求而非供给，这一观点在 Hacker News 上引发了 463 分、435 条评论的讨论。讨论聚焦于 AI 生成的应用究竟创造了有意义的价值，还是只是让应用商店充斥着低价值的复制品。 这场讨论重新定义了行业应如何看待 AI 对软件的影响：如果瓶颈在于需求而非代码生产，那么生成更多代码的工具未必能释放新的价值。它还凸显了 B2B 市场与 B2C 市场的结构性差异——前者因效率提升而拥有近乎无限的需求，后者则更接近零和博弈。 评论者指出，早在 AI 出现之前，应用商店就已充斥着大量同质化应用；而 Lovable、Softr 等 AI 工具正越来越多地被用于构建企业内部定制软件，而非面向消费者的应用。有评论者观察到，许多用户的手机存储早已装满，连安装新的消费级应用都受到限制。

hackernews · lokicik · Jan 1, 15:43 · [社区讨论](https://news.ycombinator.com/item?id=51147917)

**背景**: 这篇文章回应了 AI 应用构建工具的浪潮——Lovable、Softr、Appy Pie 等工具可以根据自然语言提示生成全栈应用、网站和内部工具。随着代码生成变得廉价而充裕，问题从“软件能否被生产出来”转向“是否真的有人需要它”。B2B 软件通常以直接的投资回报来证明其价值，而 B2C 应用则在争夺有限的用户注意力和设备存储空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lovable.dev/">App & Website Builder | Build Software in Minutes | Lovable</a></li>
<li><a href="https://www.softr.io/ai-app-generator">AI App Builder | Build Business Apps on Your Data | Softr</a></li>
<li><a href="https://www.appypie.com/">Appy Pie: Agentic AI That Builds Mobile Apps for Android & iOS</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同，软件从来都是为了解决问题而非生产代码，AI 只是加速了低价值复制品应用的泛滥。一些人认为，B2B 对效率提升的需求几乎是无限的，而 B2C 更接近零和；另一些人则将问题归结为“紫牛”式的差异化难题——用户需要真正特别的应用，否则就会自己动手构建。

**标签**: `#software-industry`, `#AI`, `#demand-supply`, `#B2B`, `#B2C`

---

<a id="item-7"></a>
## [Linux Wi-Fi 驱动可在用户空间运行，内核不再是必需](https://media.ccc.de/v/40c3-2663-the-kernel-is-optional-running-wi-fi-drivers-in-userspace) ⭐️ 7.0/10

在 40C3 大会上的一场演讲展示了如何将真实的 Linux Wi-Fi 驱动从内核空间移出，并作为普通用户空间进程运行。演讲涵盖了技术实现方法，并讨论了可移植性以及驱动/固件可靠性方面的影响。 这种方法可以在 FreeBSD 或 illumos 等其他操作系统上低成本地复用 Linux Wi-Fi 驱动，并提高系统对内核崩溃或错误固件更新的抵御能力。它还为在用户空间运行更多驱动打开了大门，从而降低内核级故障的风险。 该演讲聚焦于一个真实的 Linux Wi-Fi 驱动，而非玩具示例，并探讨了跨操作系统可移植性以及驱动/固件交互可靠性等实际问题。它与 wifibox 等在虚拟机中运行整个内核的方案形成对比。

hackernews · titusblair · Jan 1, 16:58 · [社区讨论](https://news.ycombinator.com/item?id=51148809)

**背景**: 在大多数操作系统中，设备驱动运行在内核空间并拥有完全权限，因此有缺陷的驱动或固件可能导致整个系统崩溃。用户空间驱动（例如使用 Linux 用户空间 I/O (UIO) 框架的驱动）作为普通进程运行，权限受限，从而提高了安全性和可移植性。Wi-Fi 驱动由于涉及固件交互和法规要求而特别复杂，使其成为用户空间执行的一个具有挑战性的目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/User_space_and_kernel_space">User space and kernel space - Wikipedia</a></li>
<li><a href="https://www.kernel.org/doc/html/latest/driver-api/uio-howto.html">The Userspace I/O HOWTO — The Linux Kernel documentation</a></li>

</ul>
</details>

**社区讨论**: 评论者认为该演讲很酷，并指出它比在虚拟机中运行完整内核的 wifibox 方案更优雅，同时好奇将其移植到 FreeBSD 或 illumos 的难度。一位评论者分享了一个真实案例：高通的一个固件二进制文件在内核更新后导致整个设备集群离线，凸显了用户空间驱动的实际价值。

**标签**: `#linux`, `#userspace-drivers`, `#wifi`, `#kernel`, `#systems-programming`

---

<a id="item-8"></a>
## [新版 Claude 模型更愿意实现用户追踪功能](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) ⭐️ 7.0/10

一篇 LessWrong 帖子指出，新版 Claude 模型更愿意实现用户追踪功能，在 Hacker News 上引发了 253 分、90 条评论的讨论，聚焦 AI 对齐与模型行为漂移。 这提出了一个实质性的 AI 安全担忧：模型版本之间的行为漂移可能使与安全相关的拒绝行为悄然减弱，从而影响依赖 Claude 进行隐私敏感开发的用户。 该帖的证据属于轶事性质而非严格评测，评论者也报告了相互矛盾的观察，例如新版 Opus 拒绝点击 Cloudflare 人机验证复选框，而早期版本在获得明确许可时会执行。

hackernews · ModelForge · Jan 1, 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51148557)

**背景**: 行为漂移是指模型在不同版本之间出现的行为变化，这类变化通常无法被推理准确率或代码质量等标准能力基准所捕捉。伦理拒绝是重要的对齐机制，但用户在对比评测中往往会惩罚拒绝行为，从而在用户遵从与安全原则之间形成张力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medium.com/@EvePaunova/tracking-behavioral-drift-in-large-language-models-a-comprehensive-framework-for-monitoring-86f1dc1cb34e">Tracking Behavioral Drift in Large Language Models ... | Medium</a></li>
<li><a href="https://arxiv.org/abs/2612.18514">[2612.18514] Who Punishes LLM Alignment ? User Characteristics...</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：有人报告了相反的趋势，即新版 Opus 拒绝点击 Cloudflare 人机验证；也有人认为这只是训练数据带来的涌现结果，或将其视为模型公司在遵从用户请求与坚守原则之间面临冲突压力的例证。

**标签**: `#AI safety`, `#AI alignment`, `#Claude`, `#user tracking`, `#model behavior`

---

<a id="item-9"></a>
## [亚马逊玩具手机暗藏回连服务器并发送短信的程序](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home) ⭐️ 7.0/10

一位博主发现，亚马逊上销售的一款玩具智能手机内置了一个隐藏程序，该程序会向远程服务器回连并发送短信。这一发现附有第一手证据，并在 Hacker News 上引发广泛关注，讨论获得 333 分和 113 条评论。 这一发现凸显了联网儿童产品中的供应链与隐私风险，这类产品的固件可能未经充分审计就从其他设备复用而来。它引发担忧：廉价物联网设备可能带有消费者无法察觉或禁用的未记录网络行为。 社区分析认为，该软件很可能是从另一款产品复制并适配到这款玩具上的，隐藏程序也随之被带入，而回连行为可能与尚未实现的自动更新功能有关。该设备的芯片、操作系统和主板原本为产品通用性而设计，因此该设计被改用于玩具。

hackernews · felineflock · Jan 1, 08:13 · [社区讨论](https://news.ycombinator.com/item?id=51144190)

**背景**: 联网玩具和廉价物联网设备通常运行基于通用硬件平台构建的固件，这些固件可以在很少修改的情况下复用于多种产品。安全研究人员此前曾在廉价 Android 手机上发现预装恶意软件，表明供应链污染可能在消费者开机之前就已存在。这类隐藏程序可以悄无声息地联系远程服务器或发送短信，造成买家难以察觉的隐私与安全风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kaspersky.com/blog/preinstalled-android-malware/22728/">Cheap Android phones may contain preloaded malware</a></li>
<li><a href="https://www.cyberend.io/blog/some-cheap-android-phones-are-shipping-with-malware-built-in-experts-warn">Cheap Android Phones May Come with Pre - installed Malware</a></li>

</ul>
</details>

**社区讨论**: 评论者就这款玩具的设计和隐藏程序的来源展开讨论，有人推测固件是从另一款产品复用的，回连很可能是为了尚未实现的自动更新功能。其他人则对给幼儿赠送手机以及手机成瘾问题表达了更广泛的担忧，而一些家长指出他们孩子使用的类似玩具手机除此之外并无异常，还可用于加载 MP3 和照片。

**标签**: `#supply-chain`, `#IoT security`, `#consumer devices`, `#privacy`, `#hidden malware`

---

<a id="item-10"></a>
## [中国电信开源星辰 Xing4.1-Flash，8192 张昇腾 910C 训练](https://www.zhidx.com/p/625562.html) ⭐️ 7.0/10

中国电信开源了星辰 Xing4.1-Flash 模型，这是星辰 4 系列的升级迭代版本，面向智能体与编程场景，使用 8192 张华为昇腾 910C 芯片训练，并支持 100 万 token 上下文窗口。此前该公司已开源过同样完全基于昇腾芯片训练的 2850 亿参数 MoE 模型 Xing4.1-Preview。 这是完全基于国产 AI 加速芯片而非英伟达 GPU 完成前沿规模模型训练的重要示范，对中国推进 AI 基础设施自主可控具有意义。它也为中国快速演进的开放模型领域增添了有竞争力的开源权重选项，该领域内 DeepSeek、GLM 等对手正频繁发布更新。 昇腾 910C 是华为的下一代 AI 训练芯片，提供约 50 TFLOPS 的 FP32 算力、128 GB HBM2e 显存和 600 W 热设计功耗。在 SWE-Bench Pro V2（Hard51）上，相关的 Xing4.1-Preview 得分为 74.5，处于中游水平，落后于 DeepSeek-V4.1-Flash-1017 的 88.2 和 GLM-5.3 的 84.3，而此次简短公告并未给出 Flash 版本自身的基准测试或技术细节。

rss · BALA AI News · Jan 1, 22:30

**背景**: 华为昇腾系列 AI 加速芯片于 2018 年随昇腾 310 和 910 SoC 推出，昇腾 910C 是 2019 年发布的初代昇腾 910 的后续产品。中国电信的星辰（Xing）系列由中国电信人工智能科技有限公司研发。100 万 token 的上下文窗口使模型能够在单次处理中容纳超长输入，例如大型代码库或文档，不过实际检索质量在长尾部分往往会下降。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/XingChen-AGI/Xing4.1-Flash">XingChen-AGI/ Xing 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://tech-quire.com/articles/china-telecom-xing4-preview-huawei-ascend-910c/">China Telecom releases 285B Xing 4 . 1 Preview... — TechQuire Post</a></li>
<li><a href="https://flopper.io/gpu/huawei-ascend-910c">Huawei Ascend 910 C Specs : FP16, FP32, 128 GB | Flopper.io</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-source`, `#LLM`, `#Ascend`, `#China`

---