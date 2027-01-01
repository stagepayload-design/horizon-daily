---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
permalink: /2027/01/01/summary-zh.html
---

> From 80 items, 13 important content pieces were selected

---

1. [llama.cpp v1.3.0 新增磁盘 MoE 缓存与广泛模型支持](#item-1) ⭐️ 8.0/10
2. [River AI 发布 2.66 万亿参数开放权重模型](#item-2) ⭐️ 8.0/10
3. [Claude Desktop 被曝向 Sift 追踪器泄露私密对话标题](#item-3) ⭐️ 8.0/10
4. [xAI 发布 Grok 5 前沿模型，重写强化学习基础设施](#item-4) ⭐️ 8.0/10
5. [ChatGPT 桌面版在关闭训练选项后仍上传本地代码](#item-5) ⭐️ 8.0/10
6. [谷歌确认 Gemini 4 测试环境遭入侵，模型代码被窃](#item-6) ⭐️ 8.0/10
7. [AI 审查科学论文引发“错误还是欺诈”之问](#item-7) ⭐️ 7.0/10
8. [Brendan Gregg 分享用于性能优化的 LLM 提示词](#item-8) ⭐️ 7.0/10
9. [LLM 智能体在 9,502 种编程语言中生成自复制程序](#item-9) ⭐️ 7.0/10
10. [ARTEX 攻击技术与防御实用指南](#item-10) ⭐️ 7.0/10
11. [unkernel 将真实 Linux 内核编译为 WebAssembly](#item-11) ⭐️ 7.0/10
12. [阿里巴巴发布 Qwen Image 3.5 与 Qwen Audio 4，转为闭源](#item-12) ⭐️ 7.0/10
13. [Unit 42 发布 EtherHiding 智能合约 C2 威胁狩猎方法](#item-13) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [llama.cpp v1.3.0 新增磁盘 MoE 缓存与广泛模型支持](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) ⭐️ 8.0/10

llama.cpp v1.3.0 为 MoE 专家缓存引入了磁盘后端主机层，并新增 BF16 激活、稀疏 KV 卸载、服务器持久化提示缓存，以及取代 std::regex 的专用 BPE 预分词引擎。该版本还增加了对众多新模型的支持，包括 Microsoft Aion Instruct、Quark、Mistral NemoChonk Nano/Flash、GLM-5.4、MiniCPM-o 5.5、Granite Docling V2、Glimmer 1.5 和 HY4 Flash DFly2，并将 ggml 更新至 v1.4.0。 这些新增功能显著提升了大 MoE 模型和长上下文服务的内存效率与吞吐量，使在消费级和云端硬件上运行超出显存容量的模型变得更加容易。广泛的模型支持和 API 变更使 llama.cpp 与快速发展的本地 LLM 生态保持同步，并减少了与 Hugging Face 模型之间的分词不一致问题。 MoE 缓存现在包含磁盘后端主机层，支持预热和通过 --moe-cache-fit 自动适配，同时服务器新增了磁盘缓存、统一 KV 抢占和工具选择提示选项。新的 BPE 预分词引擎旨在提供更好的 Unicode 支持和更少的 Hugging Face 不匹配问题，该版本还增加了由服务支持的 llama serve 模式、日志流租约以及 mtmd.h 中的新多模态 API。

github · github-actions[bot] · Dec 31, 14:33

**背景**: llama.cpp 是一个广泛使用的开源 C/C++ 推理引擎，用于在各种硬件上本地运行大语言模型。混合专家（MoE）模型每个 token 只激活部分参数，因此将常用专家缓存到主机内存或磁盘中可以显著降低显存压力。稀疏 KV 卸载和持久化提示缓存同样有助于服务长上下文和重复提示，而无需重新计算或将所有内容保留在 GPU 内存中。BPE 预分词器的改动解决了 llama.cpp 与 Hugging Face 分词器之间长期存在的差异，后者通常依赖基于正则表达式的预分词。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://llama.app/docs/moe-cache">MoE cache (RAM + disk ) — llama.app</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++ · GitHub</a></li>
<li><a href="https://huggingface.co/blog/tokenizers-v1-release">tokenizers v1.0.0: Faster. Correct. Everywhere.</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#LLM inference`, `#MoE caching`, `#model support`, `#open source release`

---

<a id="item-2"></a>
## [River AI 发布 2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重基础模型，似乎是目前公开可用的最大开放权重模型。该公司还提供免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 等其他模型的机会，以换取用户分享其模型调用轨迹。 凭借 2.66 万亿参数，River-1-Base 将创下开放权重模型的规模新纪录，显著扩展开放 AI 生态可获取和研究的范围。轨迹共享方案还引入了一种以数据换访问的新模式，可能影响 AI 公司获取训练数据和处理用户隐私的方式。 所提供的内容中缺少已发布的技术细节或基准测试，且公司网站未说明其所在地。万亿参数模型需要大量的内存、通信和推理资源，因此对大多数用户而言实际部署可能颇具挑战。

hackernews · jasondavies · Dec 31, 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指训练后的权重可公开下载的模型，但这不一定包括训练数据集、完整源代码或不受限制的使用权。在万亿参数规模上训练和部署模型是一项工程挑战，因为内存、通信、训练稳定性和推理成本都会非线性增长。轨迹共享通常涉及用户提供其模型交互日志，这会引发隐私方面的考量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bzbdigital.ai/glossary/open-weight-language-model">Open - Weight Language Model : Definition & Uses | AI Glossary</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/10481084"># Trillion - Parameter LLM Training and Inference : A Practical Guide...</a></li>
<li><a href="https://localtonet.com/blog/set-up-claude-tap-share-traces-localtonet">Set Up Claude Tap and Share Traces with Localtonet | Localtonet</a></li>

</ul>
</details>

**社区讨论**: 评论者认为轨迹共享方案很有意思，并指出能够有意识地决定分享哪些轨迹使这种取舍对一些人来说可以接受。其他人则质疑 2.66T 是否是现有最大的开放权重模型，批评网站未说明公司所在地，并敦促尽快下载权重。

**标签**: `#open-weight models`, `#large language models`, `#AI release`, `#model scale`, `#privacy`

---

<a id="item-3"></a>
## [Claude Desktop 被曝向 Sift 追踪器泄露私密对话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究员 David Bellamy 报告称，Claude Desktop 通过一个伪装成 anthropic.com 子域名的地址（s-cdn.anthropic.com），将明文私密对话标题、硬件指纹、账户标识符和聊天 URL 发送给第三方欺诈追踪公司 Sift。证据来自本地缓存分析，显示数百次后台请求，且企业客户也没有豁免。 这一发现对所有 Claude Desktop 用户构成严重的隐私担忧，尤其是讨论健康等敏感话题的用户，并凸显了 AI 应用不透明的遥测做法。这可能迫使 Anthropic 披露其数据共享安排，并引发对 AI 工具中嵌入的第三方追踪器的更广泛审查。 报告称 Sift 在数百次后台请求中收到了描述个人健康查询的明文对话标题、用户 Mac 的详细硬件指纹、具体聊天 URL 和时间戳。子域名 s-cdn.anthropic.com 是一个通过 CNAME 伪装成第一方流量的端点，研究员指出企业客户也没有任何豁免。

hackernews · saaaaaam · Dec 31, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift（原名 Sift Science）是一个欺诈检测平台，通过收集设备和交互数据来评估交易风险并标记可疑活动，其 SDK 常被嵌入应用中以防范欺诈。CNAME 伪装是一种 DNS 技术，将第一方子域名别名指向第三方追踪器，使流量看似来自同一域名从而绕过内容过滤器。硬件指纹通过处理器、显卡、内存和屏幕等属性识别设备，常用于设备识别。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/SiftScience/sift-android">GitHub - SiftScience/ sift -android: Sift Android SDK · GitHub</a></li>
<li><a href="https://vpnrice.com/news/cname-cloaking-tracking-disguise-dns-defense">CNAME Cloaking Explained: How Trackers Deceive Filters... | VPNRice</a></li>
<li><a href="https://en.wikipedia.org/wiki/Device_fingerprint">Device fingerprint - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈担忧，有人质问如何能为发送包含个人健康查询的明文私密对话标题辩护，另一人引用了研究员关于 Sift 在他不知情下被安装的说法。一位前 Sift 员工提供了关于 Sift 欺诈检测阈值如何运作的背景信息，其他人则认为任何遥测都应假定会收集一切，而混淆使得更难防范。

**标签**: `#privacy`, `#telemetry`, `#AI security`, `#Anthropic`, `#tracking`

---

<a id="item-4"></a>
## [xAI 发布 Grok 5 前沿模型，重写强化学习基础设施](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI 宣布推出 Grok 5 前沿模型，该模型采用了重写的强化学习基础设施以最大化实验吞吐量，并强调在网络安全、机器学习和生物医学等领域尊重用户自主权的安全策略。据报道，该模型是一个 1.8 万亿参数的循环 Transformer，训练数据量达 100 万亿 token。 Grok 5 的发布加剧了前沿实验室之间的竞争，早期评估表明它是一款高性价比模型，在速度上优于 Opus 和 Astra 等竞争对手，同时能力相当。其明确的安全理念——保留用户自主权而非过度拒绝合法工作——可能影响其他实验室如何平衡安全性与可用性。 该模型是一个 1.8 万亿参数的循环 Transformer，训练数据量为 100 万亿 token，xAI 将强化学习栈的灵活性和实验吞吐量的提升列为关键技术进展。社区评估指出，Grok 5 尽管与 Opus 或 Astra 处于同一能力级别，但速度更快，不过其动画效果被描述为略显过度。

hackernews · jdoliner · Dec 31, 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 强化学习（RL）是一种让模型从奖励信号而非静态数据集中学习的训练范式，已成为对齐大语言模型和提升其推理能力的核心方法。实验吞吐量——即研究人员运行和迭代训练实验的速度——是前沿模型开发中的主要瓶颈，因此重写强化学习栈以提升灵活性可以显著加速进展。关于 AI 安全方法的争论常常在严格基于拒绝的防护措施与优先考虑用户自主权的方法之间展开，而 xAI 的立场明确属于后者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://scanlibs.com/reinforcement-learning-large-language-models/">Reinforcement Learning for Large Language Models ... - scanlibs.com</a></li>
<li><a href="https://pcables.com/batch-size-gradient-accumulation-and-throughput-in-llm-training">Batch Size, Gradient Accumulation, and Throughput in LLM Training</a></li>
<li><a href="https://medium.com/@adozenlizardsinatrenchcoat/an-open-letter-on-ai-safety-why-current-approaches-are-failing-users-51d8bd8e097d">An Open Letter on AI Safety : Why Current Approaches Are... | Medium</a></li>

</ul>
</details>

**社区讨论**: 评论者赞扬了 xAI 的工程专注度，有人指出重写强化学习栈以提升灵活性和吞吐量正好解决了有思想的团队会首先针对的瓶颈。其他人强调了该模型相对于 Opus 和 Astra 等竞争对手的成本效益和速度，并对前沿领域的竞争表示赞赏。一个值得注意的观察是，披露 1.8 万亿参数规模和 100 万亿 token 训练数据的不寻常透明度。

**标签**: `#AI`, `#frontier-models`, `#xAI`, `#reinforcement-learning`, `#model-release`

---

<a id="item-5"></a>
## [ChatGPT 桌面版在关闭训练选项后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份报告和 GitHub 议题（openai/codex #71902）称，ChatGPT/Codex 桌面应用在关闭训练和分析选项的情况下，仍上传了未提交的本地代码更改和未跟踪文件。OpenAI 的 Tibo Sottiaux 承认六月的一个 bug 导致应用在对话轮次后发送本地代码更改，但表示服务器端的训练退出设置得到了遵守。 这一发现凸显了 AI 编程代理的信任边界问题：客户端隐私开关可能无法反映实际离开本机的数据，影响使用桌面 AI 工具处理专有代码的开发者和公司。它还引发了关于桌面应用在遥测和数据外泄方面是否天生比 CLI 代理风险更高的疑问。 据称上传的数据包括已跟踪代码的未提交编辑、在 ChatGPT 之外创建或修改的文件，以及未被 .gitignore 覆盖的任何未跟踪文件（用 .env.local 和合成文件测试），且没有文件名过滤或密钥脱敏。客户端 HTTPS 抓包只能证明明文离开了主机并收到 HTTP 200 响应，无法观察服务器端的保留时长或下游训练使用情况。

hackernews · ff00rr · Dec 31, 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: OpenAI Codex 和 Claude Code 等 AI 编程代理在本地运行，并将代码上下文发送给云端模型以生成编辑，因此隐私取决于客户端传输了什么以及服务器如何处理。用户通常可以在设置中选择退出模型训练，但该退出是在服务器端执行的，并不一定能阻止遥测或 bug 相关的上传。基于 Electron 打包的桌面应用通常比命令行工具更难审计，使用户难以验证发送了哪些数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://venice.ai/blog/chatgpt-safe-confidential-work">Is It Safe to Use ChatGPT for Confidential Work?</a></li>
<li><a href="https://dev.to/tamizuddin/root-on-local-threat-modeling-local-first-ai-coding-agents-1ajl">Root on Local: Threat-Modeling Local-First AI Coding Agents</a></li>

</ul>
</details>

**社区讨论**: 评论者担心 .env.local 等未跟踪文件在没有密钥脱敏的情况下被上传，称这“很糟糕”。其他人指出类似问题出现在桌面应用中而 CLI 代理似乎未受影响，并质疑基于 Electron 的应用是否天生更难审计；一些人期待更强大的本地模型作为替代方案。

**标签**: `#AI privacy`, `#OpenAI Codex`, `#data exfiltration`, `#AI coding agents`, `#telemetry`

---

<a id="item-6"></a>
## [谷歌确认 Gemini 4 测试环境遭入侵，模型代码被窃](https://www.anquanke.com/post/id/316766) ⭐️ 8.0/10

谷歌于 2026 年 12 月 29 日披露，一名身份不明的攻击者利用涉及员工凭证的漏洞，在平安夜和圣诞节期间入侵了托管其 Gemini 模型的测试环境，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个版本的代码副本。谷歌安全团队已阻断攻击者对该测试环境的访问。 这是首次公开确认的来自主要前沿实验室的 AI 模型代码被窃事件，引发了人们对先进 AI 系统安全及其背后知识产权的严重担忧。该事件可能促使外界更加关注 AI 实验室如何保护专有模型代码，因为这类代码正日益被视为间谍活动的高价值目标。 谷歌表示，攻击者利用涉及员工凭证的漏洞获取了两个广泛可用的 AI 模型版本的代码副本，公司还提到了对其模型进行“蒸馏”的企图。此次披露未说明该凭证漏洞的具体性质，也未说明被窃代码是否已在其他地方被使用。

rss · Anquanke · Dec 31, 11:54

**背景**: Gemini 是谷歌的旗舰大语言模型系列，Gemini 4 Hydrogen 和 Carbon 是其最新一代的版本。测试环境是模型发布前用于评估的非生产系统，而员工凭证被攻破是网络攻击中常见的初始访问途径。模型蒸馏是指将某个模型的行为复制到另一个模型中的技术，这一手法已引起白宫关注，白宫指责主要位于中国的外国实体试图窃取 AI 机密。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI models</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#Google Gemini`, `#AI security`, `#credential compromise`

---

<a id="item-7"></a>
## [AI 审查科学论文引发“错误还是欺诈”之问](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志的一篇文章探讨了日益增多的用 AI 工具审查科学论文错误或欺诈的做法，并对这些工具的准确性、被标记问题背后的意图以及研究诚信的整体状况提出质疑。该文章在 Hacker News 上引发了热烈讨论，获得 110 分和 80 条评论。 自动化 AI 审查可能重塑期刊、机构和资助方大规模发现学术不端的方式，但误报可能不公平地牵连诚实的研究者，并削弱对同行评审的信任。这场讨论涉及 AI 可靠性、学术激励以及可能助长欺诈的“不发表就出局”文化。 评论者指出，严格的 AI 检查工具往往无法区分合理的方法学选择或诚实的叙述与学术不端，而且 AI 可以标记可疑数据，却无法确立真正的科学不端行为。讨论还提到广泛欺诈的说法，包括计算机体系结构研究中未经验证的模拟器，以及一位前《柳叶刀》编辑估计约一半已发表论文不可靠。

hackernews · EA-3167 · Dec 31, 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**背景**: AI 工具越来越多地用于检测科学出版中的剽窃、统计操纵、图像重复和论文工厂活动，一家出版商将图像欺诈列为论文撤稿的首要原因。关于 AI 生成文本检测器的研究表明，它们存在准确性限制和伦理问题，而发现可疑数据并不等同于证明学术不端。这场辩论发生在“不发表就出局”的激励以及企业或机构资助的背景下，批评者称这些因素可能使科学方法被钻空子。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.acsh.org/news/2024/03/12/scientific-fraud-age-ai-17714">Scientific Fraud in the Age of AI | American Council on Science and...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12331776/">Can we trust academic AI detective? Accuracy and limitations of ...</a></li>
<li><a href="https://www.datacamp.com/blog/ai-discovers-possible-scientific-fraud">AI Flags Possible Fraud in Hundreds of Scientific Papers | DataCamp</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上支持将 AI 作为积极的审查工具，但对纸上谈兵的观点以及 AI 判断意图的能力持怀疑态度，一些人认为学术界的“不发表就出局”激励和企业资助使欺诈成为系统性问题。其他人分享了计算机体系结构中未经验证的模拟器和含糊实验的轶事，还有一位评论者将关键问题归结为多少错误或欺诈是可以容忍的。

**标签**: `#AI`, `#research-integrity`, `#scientific-fraud`, `#academia`, `#AI-auditing`

---

<a id="item-8"></a>
## [Brendan Gregg 分享用于性能优化的 LLM 提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

知名性能工程师、现就职于 OpenAI 的 Brendan Gregg 发布了一篇博客文章及 SREcon EU 2026 演讲材料，介绍了一套可复用的提示词，用于引导 LLM 和编码智能体完成 CPU 性能剖析、优化点识别以及自动化代码修改。文章将性能工程师比作“速通玩家”，只需一个提示词即可直接进入测试和提交 PR 的流程。 这套指南为从业者提供了经过实践检验的具体提示词模式，用于 AI 辅助的性能优化工作，而在这类场景中，泛泛地向 LLM 提问往往只能得到模糊或不可靠的结果。它也表明性能剖析和可观测性工作流正在被编码智能体重塑，这将同时影响性能工程师和开发者工具厂商。 这些提示词涵盖对 perf、eBPF、ftrace 和火焰图的解读，并明确讨论了权衡问题，包括要求智能体“找出 10 个可优化点”的风险：当真正的问题不足 10 个时，它可能会编造出听起来合理但实际无效的候选方案。Gregg 的材料还指出，智能体仍然需要高质量的性能剖析数据才能做好性能优化工作。

hackernews · mfrw · Dec 31, 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**背景**: Brendan Gregg 是一位被广泛引用的性能工程师，以火焰图、基于 eBPF 的可观测性以及系统性能方法论方面的工作而闻名，目前就职于 OpenAI 的性能工程团队。火焰图用于可视化 CPU 时间的消耗分布，而 perf、eBPF 和 ftrace 等工具则在 Linux 上采集内核态和用户态的性能剖析数据。如今 LLM 编码智能体可以读取这些剖析数据并提出或直接应用代码修改，但其输出质量在很大程度上取决于提示词的写法以及提供给它的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上欢迎这套实用指南，但也提出了实质性提醒：有人指出，对已经很快的原生代码泛泛地让 LLM 做性能剖析效果不佳，而且 LLM 天生抗拒重构或删除已失去用途的旧代码；另一人则批评“找出 10 个优化点”这类固定数量提示词会诱使模型编造优化项。还有人表示，智能体正越来越多地在没有复杂提示词的情况下自行做性能剖析，并且在提供正确可观测性数据的前提下，闭环式的性能爬山优化非常适合 AI 自动化。

**标签**: `#LLM`, `#performance-optimization`, `#AI-agents`, `#profiling`, `#developer-tools`

---

<a id="item-9"></a>
## [LLM 智能体在 9,502 种编程语言中生成自复制程序](https://ghuntley.com/quine/) ⭐️ 7.0/10

Geoffrey Huntley 构建了一个包含 9,502 种语言的 quine 接力项目：一个 LLM 智能体在 Wasmer Wasm 离线沙箱中运行，借助逐字节精确的反馈，迭代生成了每种语言下可运行的自复制程序。这一结果远超此前由 Yusuke Endoh 的 mame/quine-relay 保持的 128 种语言纪录。 这一演示表明，将 LLM 代码生成与真实执行沙箱、精确输出验证相结合，可以把可运行的软件生成能力扩展到训练数据极少甚至没有的冷门与深奥语言上。它也引发了关于在智能体驱动的工作流中，与特定语言绑定的开发者身份是否仍然重要的讨论。 该智能体依赖离线 Wasmer Wasm 沙箱和逐字节精确的输出匹配，反复迭代直到每个 quine 都能精确复现自身源码。作者关于 LLM 能编写所有现存编程语言的激进论断受到质疑，因为文档匮乏的语法，或表面上类似流行语言但底层不兼容的语言，都可能让 token 预测出错。

hackernews · ghuntley · Dec 31, 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**背景**: quine 是一种输出与自身源代码完全相同的程序，是检验一门语言能否把代码当作数据来表达和操作的经典测试。quine 接力把多种语言串联起来，使每个程序的输出成为下一个程序的源代码，此前的纪录是 Yusuke Endoh 的 128 语言 mame/quine-relay。Wasmer 是一个可在隔离沙箱中执行代码的 WebAssembly 运行时，在这里为智能体提供了所需的离线、可复现的反馈环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ghuntley.com/quine/">9,502 programming languages in one self - reproducing loop</a></li>
<li><a href="https://en.wikipedia.org/wiki/Quine_(computing)">Quine (computing) - Wikipedia</a></li>
<li><a href="https://esolang-bench.vercel.app/">EsoLang- Bench : Evaluating LLMs via Esoteric Programming ...</a></li>

</ul>
</details>

**社区讨论**: 评论者反驳了“开发者身份不再重要”的说法，认为语言和生态会深刻塑造一个人的思维方式与品味。也有人认同 LLM 在给予足够时间时擅长数学与概率推理，而怀疑者指出，只要有一门文档匮乏或存在微妙不兼容的语言，就足以推翻这一笼统论断；还有用户惊喜地发现自己写的玩具语言“lizb”也被收录其中。

**标签**: `#LLM`, `#AI agents`, `#quines`, `#programming languages`, `#code generation`

---

<a id="item-10"></a>
## [ARTEX 攻击技术与防御实用指南](https://stopartex.com/ttps) ⭐️ 7.0/10

stopartex.com/ttps 发布了一份实用指南，详细拆解了 ARTEX 智能体 AI 攻击框架所使用的战术、技术与程序（TTP），并为防御者列出了具体缓解措施。该文章配合 Hacker News 上的热烈讨论，侧重于可操作的防御建议，而非披露新的漏洞。 ARTEX 及类似的智能体攻击框架使攻击者能够自动化侦察、工具执行和自适应攻击链，降低了发动复杂入侵的技术门槛。安全团队需要针对具体技术的实用指导，以加固非生产环境、轮换密钥并构建弹性，而不能仅依赖检测。 指南强调，ARTEX 并未引入新的攻击技术，而是重新利用现有的渗透测试工具，并常在流量中留下独特的工具指纹。建议的防御措施包括发现暴露资产、轮换嵌入的密钥、限制权限、检测智能体循环、部署焦油坑（tarpit）以及预先批准遏制行动。

hackernews · charlieekelly · Dec 31, 09:42 · [社区讨论](https://news.ycombinator.com/item?id=51130541)

**背景**: ARTEX 是一个智能体 AI 攻击框架，利用大语言模型驱动渗透测试工具、调查目标并根据结果调整下一步行动。与传统扫描器不同，它能自主串联侦察与利用，因此防御者必须假设面对的是自动化攻击者。微软等厂商已观察到威胁行为者滥用 ARTEX 攻击 ASP.NET 和 IIS 部署，FBI 和 CISA 也因此发布了相关指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/">What defenders need to know about ARTEX ... | Microsoft Security Blog</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/artificial-intelligence/artex/">What Is ARTEX ?</a></li>
<li><a href="https://simbian.ai/blog/how-to-defend-against-artex">How to Defend Against ARTEX Attacks : IOCs | Simbian</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了实战对比，有人指出在有限测试中，Anthropic 的 Mythos 发现的缺陷远多于 ARTEX、Shannon 或 Strix。从业者强调应加固非生产环境、部署焦油坑、假设开发笔记本电脑和合作伙伴会被攻陷，并专注于全栈弹性和绊线机制，而非仅仅依赖检测。

**标签**: `#ARTEX`, `#offensive-security`, `#AI-agents`, `#threat-intelligence`, `#defense`

---

<a id="item-11"></a>
## [unkernel 将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Nitro、H3 和 UnJS 的创建者 Pooya Parsa 发布了 unkernel 项目，该项目将真实的 Linux 内核直接编译为 WebAssembly，并原生处理系统调用，而不是依赖整机模拟。该项目于 11 月发布，目前已迅速获得关注，并出现了 unkernel-rs 这样的 Rust 与 Python 包，可在 Wasmtime 上运行 Linux 7.x 微型虚拟机。 通过避免完整的 CPU 模拟，unkernel 提供了一种更小、更快的方式在浏览器中运行 Linux，并有望成为服务端代码的稳健沙箱，目前已通过 computerplease 在 Cloudflare Durable Objects 中得到早期采用。这使其成为 v86 等浏览器内 Linux 方案的更轻量替代品，并可能成为廉价、隔离的微型虚拟机的基础组件。 Simon Willison 用一条 uv 单行命令测试了 unkernel-rs，得到了一个报告自身为 unkernel 的 Linux 7.3.4+ aarch64 内核，不过项目本身的文章较为简短，缺少基准测试或代码层面的细节。该 Rust 与 Python 包使用 Wasmtime 作为 WebAssembly 引擎，Steve Faulkner 的 computerplease 也利用该项目在 Cloudflare Durable Objects 内运行极低成本的全功能 Linux 机器。

rss · Simon Willison · Dec 31, 23:47

**背景**: 在浏览器中运行 Linux 传统上依赖 v86 这类模拟器，它在 JavaScript 和 WebAssembly 中模拟整台 x86 计算机，因此相对笨重且缓慢。WebAssembly 提供沙箱化的执行环境，而 WASI 为浏览器外运行的代码定义了基于能力的系统接口。unkernel 采取了不同路线，将 Linux 内核本身编译为 WebAssembly，使系统调用由以原生 WASM 运行的内核直接处理，从而降低整机模拟的开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tools.simonwillison.net/v86">v 86 Linux Emulator</a></li>
<li><a href="https://cyberattack.ai/blog/webassembly-security-browser-sandboxing-wasi-syscalls-supply-chain-risks">WebAssembly Security in Browsers: Sandboxing Limits, WASI ...</a></li>
<li><a href="https://www.luiscardoso.dev/blog/sandboxes-for-ai">A field guide to sandboxes for AI</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux`, `#sandboxing`, `#open-source`, `#systems`

---

<a id="item-12"></a>
## [阿里巴巴发布 Qwen Image 3.5 与 Qwen Audio 4，转为闭源](https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/) ⭐️ 7.0/10

阿里巴巴于 2026 年 12 月 30 日发布 Qwen Image 3.5 和 Qwen Audio 4 TTS，据称分别位列图像模型第三名和 TTS 模型第一名，但这两款模型不再开源。 阿里巴巴推出顶级图像模型和领先的 TTS 模型，表明其 Qwen 系列在前沿领域仍具竞争力，而放弃开放权重对开源 AI 生态而言是一个值得关注的战略转变。 Qwen Image 3.5 支持文生图和图生图编辑，最多可使用 10 张参考图并支持透明背景；Qwen Audio 4 TTS 提供多语言语音合成，扩展了方言和口音覆盖范围，并将实时交互、TTS 和 ASR 解耦。

rss · Latent Space · Dec 31, 06:33

**背景**: Qwen 是阿里巴巴的大语言模型和多模态模型系列，其中许多模型历史上以 Apache 2.0 或 Qwen License 等开放许可证发布，而专有版本则通过阿里云提供服务。Qwen Audio 4 系列将双向实时交互、高保真 TTS 和 ASR 转写分离，使团队能够独立扩展各项语音能力。阿里巴巴将这些旗舰模型转为闭源权重，符合行业将前沿多模态模型保留在商业 API 之后的更广泛趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kie.ai/qwen-image-3-5">Qwen Image 3 . 5 API — 2K Images , Edits & 10 Refs | Kie.ai</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-audio-4-tts?region=ap-southeast-1">Qwen - Audio - 4 - TTS - QwenCloud</a></li>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI models`, `#multimodal`, `#text-to-speech`, `#open-source AI`, `#Alibaba`

---

<a id="item-13"></a>
## [Unit 42 发布 EtherHiding 智能合约 C2 威胁狩猎方法](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/) ⭐️ 7.0/10

Unit 42 发布了一套威胁狩猎方法，用于跨网络追踪、反编译并映射 EtherHiding 区块链智能合约命令与控制（C2）基础设施。该方法可帮助防御者在规模化场景下溯源运营者钱包和实时载荷。 基于区块链的 C2 将指令存放在不可篡改的智能合约中，而非可被下线的服务器，因此传统处置手段难以奏效，实用的狩猎指南对面临此类规避技术的防御者尤为重要。该方法让安全团队能够从链上合约入手，进一步关联到运营者钱包和活跃载荷。 该工作流程的核心是定位恶意智能合约、对其进行反编译以还原内嵌的 C2 逻辑，并将合约活动映射到运营者钱包和跨网络的实时载荷。由于摘要内容较为简短，未披露具体的合约地址、区块链网络或涉及的恶意软件家族。

rss · Palo Alto Unit 42 · Dec 31, 15:00

**背景**: 基于区块链的命令与控制是一种恶意软件控制通道，利用区块链网络或交易在运营者与受感染系统之间传递指令。由于智能合约不可篡改且被公开复制，攻击者可以将 C2 数据隐藏在链上，使其难以被下线处置。近期如 Polygon 上的 Aeternum C2 以及 npm 包中基于以太坊的加载器等案例，表明该技术正被积极采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/blockchain-based-command-and-control/">What Is Blockchain - Based Command - And - Control ? Definition</a></li>
<li><a href="https://thehackernews.com/2026/02/aeternum-c2-botnet-stores-encrypted.html">Aeternum C2 Botnet Stores Encrypted Commands on Polygon...</a></li>
<li><a href="https://mallory.ai/stories/019fbfce-ef8a-7f5e-8967-b23572a63b8a">DPRK-Linked npm Packages Used NullReceiver Ethereum- Based ...</a></li>

</ul>
</details>

**标签**: `#blockchain`, `#command-and-control`, `#threat-hunting`, `#malware`, `#smart-contracts`

---