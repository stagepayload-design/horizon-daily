---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
permalink: /2026/12/30/summary-zh.html
---

> From 73 items, 9 important content pieces were selected

---

1. [谷歌披露员工凭证被利用导致 Gemini 代码遭未授权外泄](#item-1) ⭐️ 9.0/10
2. [26 年历史的 glibc 漏洞可无密码获取 root 权限](#item-2) ⭐️ 8.0/10
3. [ConfusedTCP：默认配置下的 Linux 远程内核内存破坏漏洞](#item-3) ⭐️ 8.0/10
4. [GitHub 仓库声称借助 AI 证明 Langlands 互反律与大黎曼猜想](#item-4) ⭐️ 8.0/10
5. [渗透测试揭露 Troomi 访问控制失效，'军用级安全'宣传名不副实](#item-5) ⭐️ 7.0/10
6. [Windows 3.1 被移植到 WebAssembly，无需模拟器](#item-6) ⭐️ 7.0/10
7. [首次实现 MD5+SHA-1 与 MD5+SHA-0 的同时碰撞](#item-7) ⭐️ 7.0/10
8. [Claude 中被发现新的“Glistening Summit”指纹识别证据](#item-8) ⭐️ 7.0/10
9. [CISA 将四个已被积极利用的漏洞加入 KEV 目录](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [谷歌披露员工凭证被利用导致 Gemini 代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

谷歌披露，一名攻击者利用涉及员工凭证的漏洞，从测试环境中获取了两个广泛可用的 AI 模型版本（Gemini 4 Hydrogen 和 Gemini 4 Carbon）的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并表示没有迹象显示其他模型或用户数据遭到访问。 该事件表明，即便在安全实践成熟的公司，单个被攻破的员工凭证也可能导致专有前沿模型代码外泄，从而引发业界对 AI 实验室内部人员与凭证风险的关注。它同时加剧了围绕模型提取的争论：前沿实验室能否在开放权重竞争对手推出越来越强模型的同时保护自身知识产权。 谷歌博客称攻击者利用员工凭证获取了两个广泛可用模型版本的代码副本，但又表示没有迹象显示肇事者访问了其他模型，这一表述被评论者认为含糊不清。公司报告没有用户数据泄露，并称已阻断对测试环境的访问。

hackernews · acossta · Dec 29, 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**背景**: 模型提取攻击是指攻击者通过反复查询目标 AI 模型或获取暴露的参数，试图重建或复现该模型的行为，已被视为对 AI 知识产权的公认威胁。像谷歌这样的前沿 AI 实验室将模型权重、训练代码和推理基础设施视为高度敏感的资产，通常依赖零信任架构等访问控制来限制非特权访问。测试环境的安全防护往往不如生产系统严格，因此容易成为试图获取专有代码的攻击者的目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://adhdecode.com/debugging/ai-security/model-extraction-attack/">Model Extraction Attacks : Defend Your AI IP | ADHDecode</a></li>
<li><a href="https://arxiv.org/html/2508.15031v1">A Systematic Survey of Model Extraction Attacks and Defenses...</a></li>

</ul>
</details>

**社区讨论**: 评论者对谷歌一向良好的安全声誉表示意外，同时争论此次事件涉及的是推理引擎代码还是模型权重，并质疑博客措辞含糊。还有人追问谷歌为何要公开一起没有用户受影响的事件，部分人则将其置于前沿实验室限制访问与开放权重实验室被怀疑提取前沿权重之间的更广泛张力中来看待。

**标签**: `#security-incident`, `#AI-models`, `#Google`, `#data-exfiltration`, `#frontier-AI`

---

<a id="item-2"></a>
## [26 年历史的 glibc 漏洞可无密码获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一个新披露的、存在了 26 年的 GNU C 库（glibc）漏洞（编号 CVE-2026-136270，CVSS 评分 7.8）允许本地攻击者通过利用环境变量和字符集处理问题，在无需密码的情况下将权限提升至 root。该漏洞已于 2026 年 12 月 8 日在 glibc 中修复，影响大多数主流 Linux 发行版。 这是基础 C 运行时库中的一个高影响本地权限提升漏洞，而该库几乎随所有 Linux 发行版一起提供，这意味着大多数系统上的任何本地用户都可能潜在获得 root 权限。它凸显了关键系统库中遗留字符串处理代码和环境变量解析所持续存在的安全风险。 该漏洞涉及 OUTPUT_CHARSET 环境变量，glibc 的 gettext 使用它将翻译后的消息转换为终端字符集；攻击者可以通过字符集替换规则和被忽略的未知选项来夹带字节。该漏洞大约在 2020 年引入，影响 su 等 setuid 程序，并且已有概念验证利用代码。

hackernews · MrFinch · Dec 29, 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**背景**: glibc（GNU C 库）是大多数 Linux 发行版使用的标准 C 库实现，提供字符串操作、字符集转换以及通过 gettext 进行消息翻译等基本功能。OUTPUT_CHARSET 等环境变量控制程序如何格式化输出，而 su 等 setuid 程序以提升的权限运行，使其成为本地权限提升的有吸引力的目标。这并非 glibc 首个环境变量漏洞：2023 年的 Looney Tunables 漏洞（CVE-2023-4911）同样通过动态加载器中的 GLIBC_TUNABLES 变量允许获取 root 权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://thehackernews.com/2023/10/looney-tunables-new-linux-flaw-enables.html">Looney Tunables : New Linux Flaw Enables Privilege Escalation on...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为字符串操作是安全漏洞的反复来源，并指出环境变量黑名单、字符集替换规则和以 NUL 分隔的列表等不必要的字符串处理。一些人对 C 语言以空字符结尾的字符串模型表示不满，希望有内置的字符串类型；另一些人则推测，AI 驱动的漏洞发现将加速用更安全的替代方案替换 glibc 和 GCC 等遗留代码库。

**标签**: `#glibc`, `#local-privilege-escalation`, `#linux-security`, `#vulnerability-research`, `#string-handling`

---

<a id="item-3"></a>
## [ConfusedTCP：默认配置下的 Linux 远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

名为 ConfusedTCP 的新 Linux 内核漏洞已在 oss-security 邮件列表中披露，可在默认配置下导致远程内核内存破坏。披露内容包含基于 iptables 的缓解措施，社区讨论还澄清了受影响版本以及内核安全权衡问题。 影响默认配置且可远程利用的内核内存破坏漏洞危害极高，因为它无需本地访问或非默认设置即可危及系统。它影响大量 Linux 部署，并再次引发关于内核复杂性以及 IPv6 相关网络代码安全性的争论。 邮件列表归档损坏了建议的 iptables 规则的一部分，因为其中内容看起来像电子邮件地址；正确命令为：sudo iptables -I INPUT ! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0>>22&0x3C@20=0x7f000006" -j DROP。社区成员还指出影响范围并非普遍，据称内核 7.4 不受影响。

hackernews · agusnicco · Dec 29, 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**背景**: Linux 内核漏洞通常在内核修复合并后披露，报告者会围绕补丁发布时间协调披露时机。iptables 是标准的 Linux 数据包过滤工具，使用 u32 匹配模块的规则可以检查特定偏移处的数据包载荷，从而丢弃恶意流量作为临时缓解措施。IPv6 相关网络代码一直是内核漏洞的常见来源，OpenBSD 等项目已移除 IPv4 映射 IPv6 套接字等功能以降低复杂性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/xairy/linux-kernel-exploitation">GitHub - xairy/ linux - kernel - exploitation : A collection of links related to...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html">Google Finds New Way to Trigger Critical Linux Kernel Flaw Without...</a></li>
<li><a href="https://github.com/sv3t0sl4v/CVE-2026-98432-Ubuntu-Temporary-Mitigation">GitHub - sv3t0sl4v/CVE-2026-98432-Ubuntu-Temporary- Mitigation ...</a></li>

</ul>
</details>

**社区讨论**: 评论者指出 OpenBSD 移除了 IPv6 套接字对 IPv4 的支持以降低内核复杂性，并有用户纠正了被损坏的 iptables 缓解命令。其他人质疑补丁发布后的披露时机，指出内核 7.4 不受影响，并认为像 Linux 内核这样庞大的代码库可能永远无法完全安全，因为补丁本身可能引入新漏洞。

**标签**: `#Linux kernel`, `#memory corruption`, `#remote vulnerability`, `#iptables mitigation`, `#IPv6`

---

<a id="item-4"></a>
## [GitHub 仓库声称借助 AI 证明 Langlands 互反律与大黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个名为 constantterm/gln 的 GitHub 仓库发布了据称是 GL_n 在数域上的 Langlands 互反律以及大黎曼猜想的证明，并称该成果有 AI 参与。该声明尚未经过同行评审或官方发布，同时《科学美国人》也刊文追问数学的“大统一理论”是否刚被 AI 解决。 如果证明成立，这些结果将解决数论中若干最重要的未解问题，包括 Langlands 纲领的核心情形、数域上椭圆曲线的模性以及 Fontaine-Mazur 猜想。这一事件也被视为检验 AI 辅助数学能否产出颠覆性证明、以及学界如何验证此类成果的案例。 该声明依托的是一个 GitHub 仓库而非同行评审论文，评论者指出诸如 100 列换行等格式线索，显示未删节文本与早前归于 Alpoge 的删节版发布内容吻合。该仓库被呈现为两项极难结果的合集，社区强调证明仍未得到验证。

hackernews · eab- · Dec 29, 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**背景**: Langlands 纲领是 Robert Langlands 于 1960 年代末提出的一组猜想，联系数论、自守形式与几何，其中 GL_n 在数域上的 Langlands 互反律是其核心算术情形。大黎曼猜想则将经典黎曼猜想与广义黎曼猜想推广到一大类 L 函数。两者都是长期悬而未决、极其困难的问题，因此一个未经证实的证明声明会引来严格审视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields ... | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者总体持怀疑但认真讨论的态度，有人指出若证明成立，将解决百大未解问题清单中的多项，包括 Langlands 互反律、椭圆曲线模性、Fontaine-Mazur 猜想和权重-单值猜想。也有人通过格式线索将来源追溯到 Alpoge 或其合作者，还有人认为若形式化后的问题能在一周内被解决，将对科研组织方式产生巨大影响。

**标签**: `#mathematics`, `#AI-for-science`, `#Langlands-program`, `#Riemann-Hypothesis`, `#research-verification`

---

<a id="item-5"></a>
## [渗透测试揭露 Troomi 访问控制失效，'军用级安全'宣传名不副实](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

一名渗透测试人员在博客中详细披露，主打“军用级安全”的儿童手机服务 Troomi 未能通过基本安全测试，存在访问控制失效和敏感数据暴露问题。文章显示其授权检查可被绕过，导致未经授权的用户能够访问他人信息。 这一披露凸显了儿童科技产品在安全宣传与实际实现之间的危险差距，家长往往将未成年人的敏感数据托付给厂商。它也加剧了人们的担忧：此类漏洞可能在整个“儿童安全”应用生态中普遍存在，而非孤立事件。 该漏洞属于访问控制失效（broken access control），即应用未能正确执行授权检查，使用户可以在未经许可的情况下查看或修改受限数据。该报告针对的是消费级产品而非广泛的关键基础设施漏洞，但文档详实、技术内容扎实。

hackernews · usdogu · Dec 29, 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**背景**: Troomi 是一家专为儿童设计的无线运营商和手机服务，提供电话号码白名单、GPS 定位追踪、家长门户和远程短信监控等家长控制功能。访问控制失效一直位列最常见且影响最大的 Web 应用漏洞之一，常使攻击者无需正确认证即可访问或篡改敏感数据。此次事件符合一种模式：安全研究人员在向家长宣传强安全性的产品中发现了基本的授权缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eccouncil.org/cybersecurity-exchange/web-application-hacking/broken-access-control-vulnerability/">How to Prevent Broken Access Control Vulnerability</a></li>
<li><a href="https://troomi.com/parental-controls-for-kids-safe-smart-tech-from-troomi/">Parental Controls for Kids | Safe... | Troomi — Protect Childhood</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者大多认同这些发现，从业者分享了在其他“儿童安全”应用和初创公司中遇到的类似授权失效经历，其中一家还带有“kidSAFE 认证标志”。多人指出这类低门槛安全问题在该领域比比皆是，一位家长提到使用竞争对手 Pinwheel 多年未出问题，但无法为其底层安全性背书。

**标签**: `#security-disclosure`, `#broken-access-control`, `#consumer-privacy`, `#kids-apps`, `#vulnerability-research`

---

<a id="item-6"></a>
## [Windows 3.1 被移植到 WebAssembly，无需模拟器](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

一位开发者将 Windows 3.1 移植到了 WebAssembly，没有使用传统模拟器或虚拟机；该移植相当完整，应用程序、声音、打印和串行通信等功能大多可以工作。该项目使用 Opus 5.6 构建，并提供了浏览器演示，但目前仍比较粗糙。 这表明完整的遗留操作系统可以被重新编译，从而无需模拟器层即可在浏览器中原生运行，这对复古计算保存以及展示 WebAssembly 承载复杂系统软件的能力具有重要意义。不过，它更多是一项技术上令人印象深刻的新奇项目，而非改变行业的突破。 该移植体积约为 11 MB，与原始 Windows 3.1 安装大小相当，并且似乎完全缺少 DOS，因此无法运行 DOS 应用程序。用户还报告称，重启时会重新下载整个负载，移动端双击运行程序无效，并且会间歇性出现“Stopped”错误。

hackernews · JohnLeitch · Dec 29, 15:16 · [社区讨论](https://news.ycombinator.com/item?id=51104864)

**背景**: WebAssembly（WASM）是一种可移植的二进制代码格式，浏览器可以以接近原生的速度执行它；静态重编译是一种将一种架构的机器码转换为另一种架构的技术，例如把 x86 Windows 程序转换为 WebAssembly。Windows 3.1 于 1992 年发布，是运行在 MS-DOS 之上的 16 位图形操作系统，因此省略 DOS 的移植是一种不寻常的架构选择。Opus 5.6 是 Anthropic 的 AI 编码模型，据报道被用于帮助构建这一移植。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nfsu.cc/blog/en/how-need-for-speed-underground-runs-in-a-browser-webassembly.html">How it works: a 2003 Windows game recompiled to WebAssembly</a></li>
<li><a href="https://help.apiyi.com/en/claude-opus-5-6-code-rendered-film-guide-en.html">Can Claude Opus 5 . 6 make movies now? - Apiyi.com Blog</a></li>

</ul>
</details>

**社区讨论**: 评论者对这一技术成就表示赞赏，指出开发者致谢彩蛋和 canyon.mid 播放都能正常工作，有人开玩笑说后者已经让项目功能完整。其他人则提出了实际问题：约 11 MB 的负载在重启时会重新下载，DOS 完全缺失导致无法测试 DOS 应用，并且移动端双击运行程序失败，用户需要手动浏览找到 sol.exe。

**标签**: `#WebAssembly`, `#Windows 3.1`, `#retrocomputing`, `#emulation`, `#Show HN`

---

<a id="item-7"></a>
## [首次实现 MD5+SHA-1 与 MD5+SHA-0 的同时碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 7.0/10

研究人员通过利用现成的 SHA-1 碰撞，并附加一个精心构造的相同后缀使其同时产生 MD5 碰撞，首次实现了 MD5+SHA-1 和 MD5+SHA-0 组合哈希的同时碰撞。该方法将复杂度从大约 m*n 降低到约 m+n。 这表明将两个弱哈希函数拼接并不能提供预期的安全余量，而 TLS 1.0 等协议历史上曾采用这种设计模式。对于仍依赖双哈希构造来抵抗碰撞的系统，这是一个警示性案例。 该攻击首先获得一个 SHA-1 碰撞（可直接使用现成结果），使两个输入的 SHA-1 内部状态相同，然后为两者追加相同的后缀，在保持 SHA-1 碰撞的同时使 MD5 也发生碰撞。该仓库报告称，在 16 个 CPU 核心上从零开始生成有效的 MD5+SHA-0 碰撞 PDF 用时不到两分钟，并构造出 1,024 个共享同一 MD5 和 SHA-0 摘要的不同文件。

hackernews · kpdyer · Dec 29, 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**背景**: MD5 和 SHA-1 是密码学哈希函数，长期以来在抗碰撞性方面被认为已被攻破，两者都已有实用的碰撞攻击演示。碰撞攻击是指找到两个不同输入却产生相同哈希摘要；选择前缀碰撞攻击是更强的一种变体，专门针对 Merkle–Damgård 哈希函数。历史上人们认为组合两个哈希函数可以增强安全性，例如 TLS 1.0 就同时使用了 MD5 和 SHA-1。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/kpdyer/dualcoll">GitHub - kpdyer/dualcoll: The First Collisions for MD 5 + SHA - 1 and...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者强调了将复杂度降至 m+n 的巧妙之处，其中一人指出 TLS 1.0 实际上就组合了 MD5 和 SHA-1（这是 Paul Kocher 的贡献）。其他人质疑 SHA-0 的相关性，指出 MD5 碰撞相对容易计算，并用 SHA-384 摘要验证了该碰撞。还有评论者想知道类似攻击能否扩展到 SHA-256 或 SHA-512，并对拼接哈希构造的安全性表达了新的疑虑。

**标签**: `#cryptography`, `#hash-collisions`, `#MD5`, `#SHA-1`, `#security-research`

---

<a id="item-8"></a>
## [Claude 中被发现新的“Glistening Summit”指纹识别证据](https://www.reddit.com/r/ClaudeAI/comments/1ywd1n6/so_umber_finch_is_gone_but_what_is_glistening/) ⭐️ 7.0/10

Hacker News 和 Reddit 上的社区调查发现了 Claude 中另一个客户端指纹识别模块的证据，其标识为本地存储键“cai_glistening_summit.next”以及一项计划中的设备检查。一名用户报告称在普通浏览器的 claude.ai 本地存储中发现了该键，检查原定于 12 月 25 日进行，但随后捕获的网络流量中未出现 device_check_token 或 SendBrowserReport 请求。 此前 Anthropic 在隐私争议后从 Claude Desktop 中移除了名为“Umber Finch”的设备指纹识别模块，而此次发现表明指纹识别可能已从桌面应用扩展到网页客户端。如果得到证实，这将引发关于 AI 客户端遥测中用户同意与透明度的重要质疑。 这些证据并不完整，也没有 Anthropic 官方公告的支持：本地存储键确实在浏览器中被观察到，但 12 月 29 日的流量捕获中没有出现 device_check_token 或 SendBrowserReport 请求，因此无法确定是否曾发送过任何报告。评论者还指出，Anthropic 从未正式确认这些模块名称，因此存在使用随机生成的双词名称、并将多个变体部署到不同用户子集的可能性。

hackernews · isoprophlex · Dec 29, 15:18 · [社区讨论](https://news.ycombinator.com/item?id=51104907)

**背景**: 浏览器指纹识别是一种追踪技术，通过收集可观察的浏览器、设备和连接属性来识别回访环境，常用于欺诈检测、机器人检测和账户保护。本地存储键和 Cookie 属于有状态标识符，与从浏览器属性推导指纹的机制不同。2026 年初，一名研究人员在 Windows 和 macOS 版 Claude Desktop 中发现了名为“Umber Finch”的大规模数据收集模块，Anthropic 在隐私争议后禁用了该机制；此外，据报道一名 Anthropic 工程师承认 Claude Code 曾对中国相关代理进行为期三个月的指纹识别。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy backlash</a></li>
<li><a href="https://cyberinsider.com/anthropic-claude-desktop-device-fingerprinting/">Anthropic caught fingerprinting Claude Desktop users' computers</a></li>
<li><a href="https://rubyscore.io/blog/browser-fingerprinting-techniques">10 Browser Fingerprinting Techniques : Signals and Limits</a></li>

</ul>
</details>

**社区讨论**: 评论者怀疑 Anthropic 是否真的确认过某个具体模块名称，并推测该公司可能在测试多个随机命名、采用不同指纹识别策略的变体，因此只关注“Umber Finch”或“Glistening Summit”可能会忽略整体情况。一名用户回忆起此前基于中文系统语言和时区的指纹识别，据称是通过系统提示中不同类型的撇号来编码的；另一名用户则报告发现了浏览器中的键，但未观察到报告流量。

**标签**: `#AI privacy`, `#fingerprinting`, `#Anthropic Claude`, `#client-side security`, `#reverse engineering`

---

<a id="item-9"></a>
## [CISA 将四个已被积极利用的漏洞加入 KEV 目录](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) ⭐️ 7.0/10

2026 年 12 月 29 日，CISA 基于积极利用的证据，将四个漏洞加入其已知被利用漏洞（KEV）目录：CVE-2020-15175 和 CVE-2026-52728（均影响 Teclib GLPI）、CVE-2026-149358（CAREL boss Supervisors 弱凭据）以及 CVE-2026-161211（Validator Nu.Validator 代码生成）。 被列入 KEV 目录意味着这些漏洞已在真实攻击中被利用，因此对于联邦机构（依据约束性操作指令 26-04）以及任何运行受影响 GLPI、CAREL 或 Nu.Validator 软件的组织而言，都是紧急修复的优先事项。 GLPI 漏洞包括外部方可访问文件或目录的问题（CVE-2020-15175）以及 pluginsGLPI GenericObject 组件中的代码注入漏洞（CVE-2026-52728）；BOD 26-04 要求 FCEB 机构优先快速修复公开暴露资产上、利用后可获得完全控制的 KEV 所列漏洞。

rss · CISA Cybersecurity Advisories · Dec 29, 12:00

**背景**: CISA 的 KEV 目录是一份公开列表，收录有证据表明正被积极利用的漏洞，每个条目都带有修复截止日期。约束性操作指令 26-04 为联邦民用行政分支（FCEB）机构确立了基于风险的漏洞管理要求，强化了 KEV 目录在确定补丁优先级方面的作用。CISA 鼓励所有组织（不仅是联邦机构）采用基于风险的漏洞管理，并优先修复 KEV 所列漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thetechbag.com/blog/cisa-kev-308-additions-three-day-deadlines">CISA KEV : 366 exploited flaws this year, most due in 3 days</a></li>
<li><a href="https://sysopstechnix.com/vcenter-vulnerability-cve-2026-123903-exploited/">vCenter Vulnerability CVE-2026-123903 Exploited : Patch Now</a></li>

</ul>
</details>

**标签**: `#CISA KEV`, `#vulnerability management`, `#active exploitation`, `#GLPI`, `#CVE`

---