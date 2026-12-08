---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 40 items, 17 important content pieces were selected

---

**Technology News**
1. [TeamViewer fixes CVSS 10.0 client remote code execution chain](#item-tech-news-1) ⭐️ 8.0/10
2. [Unprivileged users can hijack TCP ports on some Linux kernels](#item-tech-news-2) ⭐️ 8.0/10
3. [Researcher publishes account of zero-day RCE in Zoom&\#x27;s video codec](#item-tech-news-3) ⭐️ 8.0/10
4. [NVIDIA, Microsoft, OpenAI and Notion Form AI Agent Alliance](#item-tech-news-4) ⭐️ 8.0/10
5. [21-year-old Linux kernel IPv6 flaw reported to bypass firewalls](#item-tech-news-5) ⭐️ 7.0/10
6. [LoRa Links an Off-Grid Alpine Hut Without Internet](#item-tech-news-6) ⭐️ 7.0/10
7. [GitHub Needs Collective Moderation Primitives, Maintainer Argues](#item-tech-news-7) ⭐️ 7.0/10
8. [Cohere Releases Transcribe 2 Open-Weight Speech Recognition Model](#item-tech-news-8) ⭐️ 7.0/10
9. [Cohere&\#x27;s Apache-2.0 Transcribe 2 models get a live-transcription web app](#item-tech-news-9) ⭐️ 7.0/10
10. [GitHub rolls out Copilot Fusion model routing across all plans](#item-tech-news-10) ⭐️ 7.0/10
11. [Alibaba announces HappyWan video model with 45-second clips](#item-tech-news-11) ⭐️ 7.0/10
12. [Claude Code trial: more projects, no rise in papers](#item-tech-news-12) ⭐️ 7.0/10
13. [UK to Ban Under-16s From Major Social Media in May 2027](#item-tech-news-13) ⭐️ 7.0/10
14. [Microsoft&\#x27;s Sico-GUI: on-device Android agents built on Qwen 3.5](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Fed Expected to Raise Rates as Inflation Stays Above Target](#item-finance-news-1) ⭐️ 7.0/10
2. [Tesla ends talks on potential SpaceX business combination](#item-finance-news-2) ⭐️ 7.0/10
3. [China’s Education Ministry Orders Expansion of Master’s Admissions for 2027 Graduates](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [TeamViewer fixes CVSS 10.0 client remote code execution chain](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer has fixed a critical client vulnerability chain that could allow remote code execution over a network, assigning it a CVSS 3.1 score of 10.0. The fixed desktop version is 15.84.7, and TeamViewer released patches plus a server-side mitigation. Under that mitigation, devices running an affected version will accept connections only from partners that have successfully connected before; new connections require an update. TeamViewer says it has no indication the flaw has been exploited and is withholding technical details for now.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**「Background」** A vulnerability chain combines multiple flaws so that one stage enables the next, often escalating a limited bug into remote code execution. CVSS 3.1&\#x27;s 10.0 is the maximum base score, reflecting the vendor&\#x27;s assessment of severe, remotely reachable impact, but the score alone is not evidence that attackers have exploited the flaw.

**「Required action」** Administrators running TeamViewer Remote, Tensor, or ONE must update affected clients to version 15.84.7 or later; until then, TeamViewer’s server-side mitigation only permits connections from partners that have previously connected to the device, so new inbound support sessions will fail.

**「Community discussion」** Commenters recommended using browser-based versions of remote-access and meeting tools where possible, while acknowledging that this is not completely secure. Another commenter argued that commercial remote-desktop software should offer a client-only mode, similar to SSH, so users can provide support without allowing incoming access to their machines.

<details><summary>References</summary>
<ul>
<li><a href="https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/">TV-2026-1017 - TeamViewer</a></li>

</ul>
</details>

**Tags**: `#TeamViewer`, `#security vulnerability`, `#remote code execution`, `#patching`, `#remote access`

---

<a id="item-tech-news-2"></a>
### [Unprivileged users can hijack TCP ports on some Linux kernels](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

A published writeup reports that unprivileged local users can hijack TCP ports on Linux kernels from 4.11 onward in some configurations. The report&\#x27;s scope is not universal: commenters note that IPv6-capable legitimate services, and cases where the attacker cannot bind the port for reasons other than it already being in use—especially ports below 1024—avoid the issue. The supplied material does not give a fixed kernel version or an exhaustive list of affected configurations.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Background」** The behavior depends on how Linux handles TCP bind conflicts: a port already in use normally blocks a later bind, and ports below 1024 require privilege. The reported flaw is said to affect kernels since 4.11 and to let an unprivileged local user exploit an IPv4/IPv6 address-family mismatch to take over a port in some configurations; commenters noted that IPv6-only services and the privileged-port restriction can prevent the attack.

**「Impact」** On vulnerable kernels, an unprivileged local user can bind and listen on a TCP port already occupied by another service, allowing the attacker to intercept or disrupt that service&\#x27;s traffic. Administrators should update to 6.1.194 or a later fixed branch; hosts that permit untrusted local logins are exposed even without giving the attacker a privileged account.

**「Community discussion」** Commenters debated practical severity, with one saying it could matter on shared bastion or jump hosts after an attacker gets a shell and suggesting auditd rules, while another argued it is limited because IPv6-capable services and ports below 1024 are not vulnerable. A third commenter noted the reverse IPv6-only case, and another asked whether SELinux port labeling could mitigate the bug.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-143532">CVE-2026-143532 - Red Hat Customer Portal</a></li>
<li><a href="https://blog.ostorlab.co/linux-tcp-port-hijack-cve-2026-143532.html">Linux TCP Port Hijack Steals Service Traffic (CVE-2026-143532)</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#TCP`, `#security vulnerability`, `#networking`, `#port hijacking`

---

<a id="item-tech-news-3"></a>
### [Researcher publishes account of zero-day RCE in Zoom&\#x27;s video codec](https://mrbruh.com/zoom/) ⭐️ 8.0/10

A security researcher has published a first-person account of finding a remote code execution vulnerability in Zoom&\#x27;s custom video codec, which the write-up characterizes as a zero-day. The item circulated on Hacker News, but the material available here does not include the affected client versions, the attack vector, a CVE identifier, or any vendor confirmation or patch status, so the disclosure&\#x27;s current standing is unverified. The claim of remote code execution originates with the researcher&\#x27;s own account rather than an independent assessment.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**「Background」** A zero-day RCE is a previously unknown vulnerability that lets an attacker execute code on a target system. Video codecs are a sensitive attack surface because they parse media streams during calls, so a parsing flaw can be remotely reachable through ordinary call traffic rather than requiring local access. The item concerns a codec that Zoom built itself, making that parsing logic the specific component under examination.

**「Patch dependency on Zoom」** Because the reported buffer overflow sits in Zoom&\#x27;s own H.264 decoder \(zlt.dll\), organizations cannot rely on an upstream codec or browser patch to close it; remediation depends on a Zoom client update, and the researcher describes the flaw as unpatched, so users of affected builds remain exposed when decoding malicious video. Security teams should track Zoom&\#x27;s advisory and prioritize client updates rather than assuming existing H.264 mitigations cover the custom decoder.

**「Community discussion」** Commenters did not debate the codec vulnerability itself. One described Zoom installing an hourly update scheduled task on a shared PC that ran even when the user who had attended the call was logged out, later causing proctored-exam software to terminate an exam — a reported experience with the client&\#x27;s footprint rather than evidence about the flaw. Another objected to the write-up&\#x27;s inclusion of the author&\#x27;s ADHD and burnout, questioning why such personal remarks were part of the post.

<details><summary>References</summary>
<ul>
<li>Researcher reports unpatched Zoom RCE in custom H.264 codec</li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec — wpnews</li>

</ul>
</details>

**Tags**: `#security research`, `#vulnerability disclosure`, `#remote code execution`, `#Zoom`, `#video codecs`

---

<a id="item-tech-news-4"></a>
### [NVIDIA, Microsoft, OpenAI and Notion Form AI Agent Alliance](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

On December 7, NVIDIA, Microsoft, OpenAI, and Notion announced an industry alliance to make AI agents share data and context across platforms. Notion initiated the group and approached Microsoft, with NVIDIA and OpenAI joining afterward, aiming to address fragmented multi-step agent tools that require users to re-upload documents and instructions when switching. The alliance said it will start from existing specifications including MCP, AGENTS.md, Agent Skills, and Agent Plugins, extend them, and fill standards gaps, while inviting other vendors to join or implement compatible standard APIs. It also said users&\#x27; conversation history, long-term memory, and preferences will remain on the original platform and will not be forcibly shared; the supplied account did not include governance, timeline, or adoption details.

telegram · zaihuapd · Dec 8, 02:11

**「Background」** The alliance is not starting from a blank slate: it names MCP, AGENTS.md, Agent Skills, and Agent Plugins as existing specifications that it will extend and use to fill standards gaps. Its stated problem is that multi-step enterprise agent tools are fragmented, so users must re-upload documents and instructions when they switch between tools.

**「Impact」** Enterprise teams evaluating cross-platform agents should treat this as a standards-alignment signal, not a drop-in fix: the coalition starts from MCP, AGENTS.md, Agent Skills, and Agent Plugins, and its public letter only invites other vendors to join or implement compatible APIs. Because conversation history, long-term memory, and preferences remain on each original platform, users should still expect to manage context separately per platform until those interfaces are actually built.

<details><summary>References</summary>
<ul>
<li>Nvidia, OpenAI, and Microsoft are forming a consortium to connect AI agents</li>

</ul>
</details>

**Tags**: `#AI agents`, `#interoperability`, `#standards`, `#MCP`, `#industry alliance`

---

<a id="item-tech-news-5"></a>
### [21-year-old Linux kernel IPv6 flaw reported to bypass firewalls](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 7.0/10

A vendor security report describes a 21-year-old Linux kernel flaw in IPv6 fragment handling that can allow crafted packets to bypass firewall rules. The issue is described as involving fragment reassembly in Netfilter connection tracking, affecting administrators and networking engineers who rely on Linux firewalls to filter IPv6 traffic. The supplied material does not identify a CVE, list affected kernel versions, or confirm that a patch has shipped, so practical exposure and fixed releases remain unclear.

hackernews · talboren · Dec 7, 21:20 · [Discussion](https://news.ycombinator.com/item?id=50800830)

**「Background」** Netfilter&\#x27;s connection-tracking subsystem is the Linux kernel component that remembers network flows so stateful firewall rules can decide whether a packet belongs to an established connection. The reported flaw, tracked as CVE-2026-139281 and rated CVSS 9.1, lies in how that connection tracking handles crafted IPv6 fragments; coverage says the bug dates to 2006 and that fixed kernels are available.

**「Exposure and remediation」** Administrators of Linux edge devices and Red Hat Enterprise Linux systems should treat CVE-2026-139281 as remotely exploitable without authentication: crafted IPv6 fragments can bypass stateful Netfilter firewall rules, and Red Hat rates the issue 9.1 out of 10. The practical action is to check affected kernel versions and apply the Netfilter/kernel fixes, since routers, firewalls, and hypervisors that rely on those rules for network boundary enforcement are the exposed layer.

**「Community discussion」** Commenters treated the report as serious but did not establish how widely exploitable the flaw is. One argued that any router running an outdated kernel could have its management interface exposed over IPv6 and said it is safe to assume compromise, while another with embedded-networking experience said IPv4 and IPv6 fragments have long caused “packets-of-death” and other bugs.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21 - Year - Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>
<li><a href="https://shiftdelete.net/en/linux-kernel-netfilter-ipv6-firewall-bypass-cve-2026-139281">21 - Year - Old Linux Flaw Lets Attackers Slip Past Firewalls</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/">Critical 21 - year - old Linux flaw lets hackers bypass IPv 6 firewall rules</a></li>
<li><a href="https://cybernews.com/security/linux-kernel-netfilter-ipv6-firewall-bypass/">Linux Kernel Flaw Lets Hackers Bypass Firewalls With IPv6 ...</a></li>
<li><a href="https://www.secpod.com/learn/security-research/cve-2026-139281-21-year-old-linux-netfilter-flaw-bypasses-i-pv6-firewalls">CVE-2026-139281: Linux IPv6 Netfilter Firewall Bypass | SecPod</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#ipv6`, `#netfilter`, `#firewall-bypass`

---

<a id="item-tech-news-6"></a>
### [LoRa Links an Off-Grid Alpine Hut Without Internet](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

A project write-up documents using LoRa to provide connectivity for an off-grid alpine hut, with an ESP32-C3 Super Mini and a small OLED display forming a system that can communicate over several kilometers and send data to an MQTT broker for a dashboard. The account is a hands-on deployment report, not an announced product or an independently measured benchmark.

hackernews · quintussss · Dec 7, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50793627)

**「LoRa and LoRaWAN, briefly」** LoRa is a low-power wireless modulation that trades bandwidth for range, making it suitable for small payloads such as sensor readings over long distances. LoRaWAN is the networking protocol built on top of it, in which end devices broadcast to gateways; The Things Network is a community deployment of such gateways. The distinction matters for an off-grid hut, because a direct LoRa link between two nodes is a different setup from a LoRaWAN network that depends on gateway coverage.

**「Impact」** Developers considering a similar off-grid link can treat the ESP32-C3, LoRa, and MQTT chain as a reference for sending sensor data to a dashboard, while noting that the account does not provide independent range or reliability measurements.

**「Community discussion」** Commenters compared alternatives: a LoRaWAN/TTN user in Munich said messages sometimes arrived only through distant gateways, another asked whether line of sight to a town would also permit cellular service, and a third recommended Lacuna Space&\#x27;s satellite LoRa service for low-power data from anywhere. A separate thread reported disappointment with cheap OLED displays.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/">What are LoRa and LoRaWAN ? | The Things Network</a></li>

</ul>
</details>

**Tags**: `#LoRa`, `#off-grid connectivity`, `#wireless networking`, `#embedded systems`, `#alpine hut`

---

<a id="item-tech-news-7"></a>
### [GitHub Needs Collective Moderation Primitives, Maintainer Argues](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 7.0/10

A blog post by woodruffw argues that GitHub needs collective moderation primitives so open-source maintainers can handle unsolicited, bot-generated, and low-quality contributions. The post ties the problem to AI agents and the burden they place on maintainers, but it presents a proposal rather than a shipped GitHub capability. The supplied material does not include the specific moderation mechanisms the author proposes.

hackernews · woodruffw · Dec 7, 16:54 · [Discussion](https://news.ycombinator.com/item?id=50797440)

**「Background」** GitHub has already added some repository-level defenses against low-quality contributions: a September 2026 report described controls letting maintainers disable pull requests, restrict submissions to existing collaborators, or cap concurrent open PRs from outside contributors, and GitHub&\#x27;s AI Moderator Action flags spam in issues, comments, and pull requests. Those mechanisms operate on one repository at a time, which is the gap the article targets in arguing for moderation primitives that let maintainers act collectively across projects.

**「Maintainers patch the gap per repository」** Without platform-level moderation primitives, maintainers keep solving the problem repository by repository: the Lean project already runs a bot that auto-closes new pull requests unless the contributor was approved through an issue discussion, while existing GitHub Actions cover narrower slices such as closing stale PRs or auto-approving a listed set of owners. Any collective scheme would also need per-project codified rules, since a moderation action taken under one community&\#x27;s norms could penalize contributors operating under different ones.

**「Community discussion」** Commenters described the burden in concrete terms: deckar01 cited a gharchive analysis of one day showing that 99% of users who opened PRs touched a single repository and that the few opening five or more appeared to be bots or scripts, while marcyb5st described AI agents claiming issues and then abandoning PRs and proposed strikes for stale submissions. themaxdavitt suggested some spam may come from well-intentioned developers accepting Claude&\#x27;s offers to open PRs, wavemode pointed to the Lean project&\#x27;s bot that auto-closes PRs unless a contributor is approved after discussion, and nixpulvis warned that collective moderation needs codified community standards to avoid imposing one community&\#x27;s rules on another.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/githubnext/agentics/blob/main/docs/ai-moderator.md">agentics/docs/ai-moderator.md at main · githubnext/agentics</a></li>
<li><a href="https://cryptobriefing.com/github-restricts-pull-requests-ai-slop/">GitHub gives maintainers new controls as AI-generated pull ...</a></li>
<li><a href="https://github.com/dkhmelenko/autoapproval">GitHub - dkhmelenko/autoapproval: The bot for approving pull ... Approving workflow runs from forks - GitHub Docs Automating Dependabot with GitHub Actions Automatically Close Stale PRs with GitHub Actions: The 2026 ... Meta Brings Code Review Auto-Approval More Mainstream with ... This is How I Automated My GitHub PRs with AI Agents ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#GitHub`, `#moderation`, `#AI-agents`, `#maintainer-burden`

---

<a id="item-tech-news-8"></a>
### [Cohere Releases Transcribe 2 Open-Weight Speech Recognition Model](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere has released Transcribe 2, an open-weight automatic speech recognition model, giving developers another model to evaluate for transcription workloads. The supplied material does not include the model&\#x27;s size, license terms, language coverage, or vendor benchmark results, so its accuracy claims cannot yet be checked against published evaluations. Early user reports in the discussion range from strong dictation accuracy to weaker performance than Whisper large v3 on specialized radio audio.

hackernews · handfuloflight · Dec 7, 19:49 · [Discussion](https://news.ycombinator.com/item?id=50799662)

**「What the numbers mean」** Word error rate \(WER\) on public test sets is the standard yardstick for speech recognition releases, and Cohere reports 4.39% English WER across seven public sets and 2.45% on German FLEURS for its 2B-parameter Transcribe 2, which ships as open weights under Apache 2.0. The model also takes top places on Olewave&\#x27;s FA-Bench leaderboard for forced alignment and for timing its own transcripts. Those figures underpin Cohere&\#x27;s claim that Transcribe 2 has the lowest WER of any open model across English and multilingual benchmarks.

**「Impact」** The practical consequence is that Transcribe 2 looks promising for general dictation but not yet a clear replacement for Whisper large v3 in noisy, domain-specific audio; teams should run a labeled evaluation on their own recordings before switching.

**「Community Discussion」** Commenters disagree sharply on real-world quality: a daily dictation user praises its accuracy on fast, muttered speech, while another argues ASR models are &quot;benchmaxxed&quot; and can hallucinate catastrophically, with Whisper large v3 still winning in practice. A radio-scanner user reports about twice Whisper large v3&\#x27;s roughly 10% WER on manually labeled police and fire audio but calls Transcribe 2 the best model tried; another tester saw an improvement over Parakeet in a 10-minute trial.

<details><summary>References</summary>
<ul>
<li>Cohere Transcribe 2: Open-Weight Speech Recognition | Cohere</li>
<li>CohereLabs/cohere-transcribe-2.0 · Hugging Face</li>
<li>Cohere Transcribe 2: Open Speech Model Leads in English, Trails APIs Elsewhere</li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open-weight models`, `#Cohere`, `#ASR benchmarking`, `#Whisper comparison`

---

<a id="item-tech-news-9"></a>
### [Cohere&\#x27;s Apache-2.0 Transcribe 2 models get a live-transcription web app](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere released its Transcribe 2 speech-to-text family—a 4.32GB full model and a 933MB Nano variant, both under the Apache 2.0 license. Simon Willison built a local web app, with help from Claude Opus 5.5, that transcribes uploaded audio or microphone recordings with either model or both at once for comparison. The app adds live transcription even though the models do not support it natively: it detects short pauses, reprocesses the growing audio clip up to a 20-second cap, and occasionally corrects words already shown as more context arrives. Willison reports that the models score well on Hugging Face&\#x27;s OpenASR leaderboard.

rss · Simon Willison · Dec 7, 21:46

**「Why live transcription needs extra work」** Cohere&\#x27;s Transcribe 2 models do not natively support live transcription, so live output depends on an external chunking strategy. Willison&\#x27;s app detects short pauses in the audio, transcribes the accumulated clip, and re-processes it as it grows up to a 20-second cap, allowing earlier words to be corrected when later audio changes the interpretation.

**「Impact」** Developers who want live transcription from these models must add app-level pause detection and repeated inference rather than call a native streaming interface, with possible revisions to displayed text and a 20-second reprocessing limit as the concrete trade-offs. The demo&\#x27;s code is published at github.com/simonw/cohere-transcribe-ui.

**Tags**: `#speech-to-text`, `#Cohere`, `#open-source models`, `#live transcription`

---

<a id="item-tech-news-10"></a>
### [GitHub rolls out Copilot Fusion model routing across all plans](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub has made Copilot Fusion generally available to all Copilot plans, automatically selecting a model per task across three intensity tiers. GitHub claims the Max tier ranks first on Artificial Analysis&\#x27;s coding-agent index and costs about one-third as much per task as a Claude Code setup using Opus 5.5. Usage is billed at each selected model&\#x27;s standard rates, and paid plans receive a 30% discount through the end of 2026. These performance and cost figures are GitHub&\#x27;s claims and were not independently verified in the supplied material.

telegram · zaihuapd · Dec 8, 00:23

**「Background」** Model routing is an orchestration approach that assigns each request to one of several underlying models instead of sending every task to a single flagship model, typically to trade capability against cost. Artificial Analysis&\#x27;s coding-agent index, which GitHub cites for its ranking, compares agentic coding setups; per-task cost depends on both model prices and the tokens an agent consumes across tool calls.

**「Cost planning shifts to per-task routing」** Because Copilot Fusion bills at the standard rate of whichever model it routes each task to, teams cannot budget from a single flat price per task. Artificial Analysis measured $5.59 per task for Fusion versus $11.42 for Claude Code with Claude Opus 5.5, and GitHub cites that comparison rather than an independent audit, while paid plans carry a 30% discount only through the end of 2026, so budgets should assume list rates after it expires.

<details><summary>References</summary>
<ul>
<li>GitHub Copilot Fusion orchestrates Anthropic and OpenAI models to balance performance and cost | Artificial Analysis</li>

</ul>
</details>

**Tags**: `#GitHub Copilot`, `#model routing`, `#AI coding agents`, `#developer tools`, `#pricing`

---

<a id="item-tech-news-11"></a>
### [Alibaba announces HappyWan video model with 45-second clips](https://www.happywan.cn/) ⭐️ 7.0/10

Alibaba has announced HappyWan, a video-generation model it says can produce continuous clips of up to 45 seconds in a single generation, according to a brief post from the Telegram channel zaihuapd. The access provider cited in the post says the model accepts up to 70 reference inputs — 50 images, 10 video clips and 10 audio clips — and outputs video at 480P, 720P or 1080P. The announcement included no benchmarks, pricing, API details, regional availability or release date, and no independent testing of the 45-second or 70-input claims has been published.

telegram · zaihuapd · Dec 8, 01:11

**「Background」** Alibaba Cloud&\#x27;s Model Studio API reference and the third-party platform fal both list HappyWan with the same 70-reference limit, indicating the model is available to developers through APIs rather than only being previewed. The 45-second figure refers to a single continuous generation pass, a step beyond the shorter clips that video models have typically produced and which often require stitching multiple segments for longer outputs.

**「Impact」** If the 70-input limit works as described, a single 45-second generation could be conditioned on a large set of character, scene and audio references, reducing the need to generate and stitch shorter segments to keep continuity. Developers and creators cannot yet plan around it, however: the post names no API, cost, licensing terms or launch date, and gives no indication of how output quality holds up at 1080P across a full 45 seconds.

<details><summary>References</summary>
<ul>
<li>HappyWan Video Generation API Reference - Alibaba Cloud Model Studio - Alibaba Cloud Documentation Center</li>
<li>fal Launches Alibaba&#x27;s HappyWan AI Video Model</li>

</ul>
</details>

**Tags**: `#video generation`, `#Alibaba`, `#multimodal AI`, `#generative AI`, `#model release`

---

<a id="item-tech-news-12"></a>
### [Claude Code trial: more projects, no rise in papers](https://www.anthropic.com/research/social-science-rct) ⭐️ 7.0/10

Anthropic reported on Dec. 7 that giving 400 social scientists who had not previously used coding agents free access to Claude Code for two months led to 14% more new empirical projects than a control group after six months. The randomized trial found no significant increase in submitted or publicly released papers, and paper-quality scores were comparable to the control group. After the free period, 31% of participants paid for Claude Max versus 14% of controls, while researchers identified data availability and writing as the main bottlenecks.

telegram · zaihuapd · Dec 8, 05:07

**「Background」** Anthropic ran the study as a randomized controlled trial: 400 social scientists were assigned either to receive two months of free Claude Code or to a control group, and outcomes were measured six months later. That setup provides a comparison against ordinary research activity in the same population, which is what makes the 14% increase in newly started empirical projects interpretable; the absence of a parallel rise in submitted or posted papers points to later-stage constraints rather than to a difference in effort.

**「Impact」** For research institutions and funders, the trial suggests that subsidizing coding-agent access should be evaluated by downstream submissions and publications, not project starts alone, because data access and writing remained constraints on output.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/social-science-rct">Can coding agents accelerate social science ? \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Claude Code`, `#randomized controlled trial`, `#research productivity`, `#social science`

---

<a id="item-tech-news-13"></a>
### [UK to Ban Under-16s From Major Social Media in May 2027](https://www.gov.uk/government/news/childhood-first-government-raises-social-media-age-to-16-from-may-2027) ⭐️ 7.0/10

The UK government has announced that under-16s will be barred from major social media platforms from May 26, 2027. The named services include YouTube, X, Facebook, Instagram, TikTok and Snapchat. Ofcom will publish the final list of covered platforms on May 7, 2027; those platforms must use “highly effective” age verification and can face fines of up to 10% of global turnover. Messaging, online games and music streaming are exempt.

telegram · zaihuapd · Dec 8, 05:43

**「Earlier announcement」** The UK government first announced in June 2026 that it would block social media services for under-16s; the latest notice sets 26 May 2027 as the commencement date for that policy.

**「Impact」** Covered platforms will need age-verification systems ready before the May 2027 deadline, while the final scope will remain uncertain until Ofcom publishes its list on May 7, 2027. Under-16 users could lose access to services that are included and do not qualify for an exemption.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.uk/government/news/social-media-to-be-banned-for-under-16s-in-landmark-government-move-to-givekids-their-childhood-back">Social media to be banned for under-16s in landmark ... - GOV.UK</a></li>

</ul>
</details>

**Tags**: `#UK regulation`, `#social media`, `#age verification`, `#platform compliance`, `#tech policy`

---

<a id="item-tech-news-14"></a>
### [Microsoft&\#x27;s Sico-GUI: on-device Android agents built on Qwen 3.5](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

Microsoft released Sico-GUI on December 5, a local AI model that captures screenshots, reads the Android interface, and then clicks, swipes, or types to operate apps on the user&\#x27;s behalf. The model comes in four sizes from 0.8B to 9B parameters and is built on Alibaba&\#x27;s Qwen 3.5 rather than Microsoft&\#x27;s own Phi family. On the 116-task AndroidWorld benchmark, the largest model completed 61.5% of tasks and the smallest 29%. All four variants are published under the MIT license and are free to download from Hugging Face, but IT之家 notes that extra configuration is required to run them on a physical device.

telegram · zaihuapd · Dec 8, 06:05

**「How GUI agents work」** A GUI agent works from the screen rather than app APIs: it reads a screenshot and emits one action—tap, swipe, or typing—at a time. Microsoft built Sico-GUI by fine-tuning Alibaba&\#x27;s Qwen3.5; release coverage reports that the 9B model improved from 45.4% to 61.5% on AndroidWorld after seven rounds of data-model co-evolution.

**「Impact」** Developers and organizations building Android automation can download and modify the weights under a permissive MIT license and run them on-device instead of calling a cloud model. The 61.5% best-case AndroidWorld completion rate, and the additional setup needed for real phones, mean such agents still require supervision or fallback handling for production tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.writeble.com/2026/12/05/microsoft-sico-gui-android-agents-seven-rounds-co-evolution-61-5-androidworld-mit/">Microsoft Trained Its Sico-GUI Phone Agents on Their Own ...</a></li>

</ul>
</details>

**Tags**: `#GUI 智能体`, `#端侧 AI`, `#安卓自动化`, `#千问`, `#开源模型`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Expected to Raise Rates as Inflation Stays Above Target](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 7.0/10

Markets have fully priced a quarter-point Federal Reserve rate increase at the meeting concluding Wednesday, which would lift the benchmark rate to a range of 4%-4.25% while the Fed’s preferred inflation gauge was 3.8% in October, above its 2% target.

rss · CNBC Finance · Dec 7, 20:42

**「Background」** The Fed targets 2% inflation and full employment, and November payrolls fell by 6,000, leaving the three-month average gain at 47,000, a mix that has economists split over whether further hikes would be a mistake.

**Tags**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#labor market`, `#monetary policy`

---

<a id="item-finance-news-2"></a>
### [Tesla ends talks on potential SpaceX business combination](https://api3.cls.cn/share/article/2555265?os=ios&amp;amp;sv=8.8.5&amp;amp;app=cailianpress&amp;amp;selected=) ⭐️ 7.0/10

Tesla disclosed in a Dec. 7 SEC 8-K filing that it terminated negotiations over a potential business combination with SpaceX after the companies failed to agree on valuation and other deal terms, according to a Cailian Press report. The board&\#x27;s special committee was dissolved and its advisers stopped providing services, the report said.

telegram · zaihuapd · Dec 7, 12:22

**「Background」** Both companies are led by Elon Musk, and Tesla’s board had formed a special committee to explore deepening ties with SpaceX, including through a business combination.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm">tsla-20261207 - SEC.gov</a></li>
<li><a href="https://abcnews.com/Business/spacex-tesla-end-merger-discussions-sec-filing/story?id=138718160">SpaceX, Tesla end merger talks after failing to agree on ...</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#SpaceX`, `#M&amp;A`, `#SEC filing`, `#corporate governance`

---

<a id="item-finance-news-3"></a>
### [China’s Education Ministry Orders Expansion of Master’s Admissions for 2027 Graduates](https://m.bjnews.com.cn/detail/1796627789168006.html) ⭐️ 7.0/10

China’s Ministry of Education issued a notice on 2027 college graduate employment that requires expanding master’s admissions and arranging junior-college-to-bachelor’s and second-bachelor’s enrollments. It set master’s test scores for release by end-January, upgrade exams for completion by end-April, and second-bachelor’s admissions by end-July.

telegram · zaihuapd · Dec 7, 14:08

**「Background」** China&\#x27;s education ministry issues this kind of graduate-employment notice every year; the version for the 2023 cohort, for example, was issued as document 教学〔2022〕5号.

<details><summary>References</summary>
<ul>
<li><a href="https://pdf.gk100.com/employment/report/2023/20250412/4826c7cdc6df30c8.pdf">pdf.gk100.com/employment/report/2023/20250412/4826c7cdc6df30...</a></li>

</ul>
</details>

**Tags**: `#教育政策`, `#研究生扩招`, `#高校毕业生就业`, `#人工智能影响`, `#中国教育部`

---