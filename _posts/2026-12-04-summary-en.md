---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 18 important content pieces were selected

---

**Technology News**
1. [Chrome to Stop Trusting ECDSA P-256 CA Keys in 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax M4: 2.74T-parameter multimodal MoE, weights not yet released](#item-tech-news-2) ⭐️ 8.0/10
3. [Tailscale v1.106 adds post-quantum key exchange](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen open-sources Qwen4-35B-A3B multimodal MoE under Apache 2.0](#item-tech-news-4) ⭐️ 8.0/10
5. [Ethereum quantum-emergency hard-fork proposal draws debate](#item-tech-news-5) ⭐️ 7.0/10
6. [Claimed 748B DeepSeek-v4.1-Flash Run on a Single RTX 4090](#item-tech-news-6) ⭐️ 7.0/10
7. [Noema Essay Warns of &\#x27;Intellectual Debt&\#x27; From Generative AI](#item-tech-news-7) ⭐️ 7.0/10
8. [Superlogical opens its Rex terminal to general availability](#item-tech-news-8) ⭐️ 7.0/10
9. [Raschka&\#x27;s Analysis of the Open-Weight AI Model Gap](#item-tech-news-9) ⭐️ 7.0/10
10. [Cloudflare targets fully post-quantum services by 2027](#item-tech-news-10) ⭐️ 7.0/10
11. [Prelude 9B releases fully open European LLM under Apache 2.0](#item-tech-news-11) ⭐️ 7.0/10
12. [Amazon Trainium3 claims better inference performance per dollar than GB300](#item-tech-news-12) ⭐️ 7.0/10
13. [Google Search rolls out Gemini 4 Neon to AI Pro and Ultra subscribers](#item-tech-news-13) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM&\#x27;s Day-0 Qwen4-35B-A3B Serving Optimizations](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Runs on Human-Like Reasoning, Not Brute Force](#item-tech-blog-2) ⭐️ 5.0/10

**Financial News**
1. [Trump Media Borrows $450 Million From Crypto Firms to Repay Debt](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC proposes rules on prediction-market marketing and incentive programs](#item-finance-news-2) ⭐️ 7.0/10
3. [Trump signs law easing permits for power infrastructure](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome to Stop Trusting ECDSA P-256 CA Keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome’s security team announced on Dec. 3 that Chrome intends to stop trusting certification-authority keys that use ECDSA P-256 \(secp256r1\) starting March 15, 2027, so sites whose certificate chains depend on such CAs will need replacement certificates or face a full-screen warning page. Mozilla said the same day that Firefox will adjust its key-share configuration because of U.S. National Security Agency advice to migrate to post-quantum cryptography, preferring P-384 over P-256 when a hybrid post-quantum option is unavailable. The supplied source describes these as announced policy and configuration changes and does not establish that P-256 has been cryptographically broken.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is one of the most common key types on the web, and Chrome&\#x27;s change targets certificate chains whose CA key uses it \[tool-1-3\]. The distrust comes amid a broader browser migration to post-quantum cryptography: Mozilla says Firefox advertises the hybrid X25519MLKEM768 key-exchange group alongside classical P-256 and X25519 \[tool-2-1\].

**「Certificate migration deadline」** Site operators whose certificate chains anchor on a CA key using ECDSA P-256 must reissue under a CA key of another type before 15 March 2027, or Chrome intends to display a full-screen warning instead of the page. Because the change targets CA keys rather than leaf certificates, the practical work falls on certificate authorities and their subscribers to confirm which root or intermediate key type each chain depends on and to plan reissuance ahead of that date.

**「Community Discussion」** Commenters highlighted an unverified report relayed by Bruce Schneier that ECC P-256 had been “broken” and speculated it could help explain the Chrome change; the comments provide no details or confirmation. Other commenters asked why browsers are converging on hybrid X25519MLKEM768 rather than the P-384/MLKEM-1024 combination, and whether any issue with secp256r1 would extend to secp256k1; neither question is resolved in the supplied discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://blog.mozilla.org/en/mozilla/post-quantum-transition/">Accelerating Mozilla&#x27;s post-quantum cryptography transition</a></li>

</ul>
</details>

**Tags**: `#HTTPS`, `#TLS`, `#post-quantum cryptography`, `#Chrome`, `#PKI`

---

<a id="item-tech-news-2"></a>
### [MiniMax M4: 2.74T-parameter multimodal MoE, weights not yet released](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report on December 3 for M4, a natively multimodal Mixture-of-Experts model it describes as open-weight, with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million-token context window; the weights have not yet been released. MiniMax claims the model is among the top open-source models on long-horizon coding and agent tasks, and that on Huawei&\#x27;s Ascend 950DT it reaches 1,589 tokens/s single-chip decoding and 100 tokens/s per user, exceeding a smaller open-source model running on Nvidia GB300. Those performance and efficiency figures are vendor-reported and have not been independently verified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts models keep a large total parameter pool but activate only a subset per token, which is why M4&\#x27;s 2.74 trillion total parameters coexist with 66 billion active parameters. The release is also a test of serving a model billed as open-weight on Huawei&\#x27;s Ascend stack rather than Nvidia GPUs.

**「Impact」** Developers cannot yet download or independently test M4 because MiniMax has not published the weights; until it does, the coding, agent, and Huawei throughput claims remain vendor-reported. Teams considering Ascend deployment should wait for weights and independent serving benchmarks before treating the efficiency claims as reproducible.

**「Community discussion」** Commenters highlighted MiniMax&\#x27;s claim that M4 on Huawei&\#x27;s 950DT delivers about 3× the throughput of Kimi K3.1 on Nvidia GB300 at 100 tokens/s, despite the 950DT having half the GB300&\#x27;s HBM capacity and 13% of its compute, and some read it as a cost-efficiency breakthrough. A dissenting commenter warned that M2 and M3 were &quot;heavily overfit to benchmarks&quot; and underperformed in real-world coding compared with Kimi K2.7 and K3/3.1, urging caution until M4 is independently tested.

**Tags**: `#Mixture-of-Experts`, `#multimodal AI`, `#open-weight models`, `#Huawei`, `#inference efficiency`

---

<a id="item-tech-news-3"></a>
### [Tailscale v1.106 adds post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 adds post-quantum key exchange, giving users a quantum-resistant ephemeral exchange intended to mitigate harvest-now-decrypt-later attacks on tunneled traffic. The protection is narrower than full post-quantum WireGuard: it covers the ephemeral key exchange, not all security properties of the Noise handshake, and man-in-the-middle resistance is outside the harvest-now-decrypt-later threat model.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** Post-quantum key exchange is intended to counter &quot;harvest now, decrypt later&quot;: an adversary records encrypted traffic today and later tries to decrypt it with a quantum computer capable of breaking classical key agreement. In a tunnel protocol, that protection applies to the ephemeral session keys negotiated for the connection, not automatically to every security property of the underlying handshake.

**「Scope of protection」** Users who tunnel non-PQC applications through Tailscale v1.106 get protection only for the ephemeral key exchange inside the tunnel against harvest-now-decrypt-later collection; traffic outside the tunnel and data at rest still need separate protection. That makes v1.106 a targeted mitigation rather than full quantum resistance for WireGuard&\#x27;s Noise handshake.

**「Community discussion」** Commenters focused on scope: tptacek noted the design provides a quantum-resistant ephemeral key exchange rather than quantum resistance across all WireGuard Noise handshake properties, with MITM outside the HNDL threat model. gz5 argued the benefit extends beyond Tailscale itself by protecting non-PQC-ready applications and infrastructure inside the tunnel, while cautioning that segments outside the tunnel and data at rest still need separate protection.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-4"></a>
### [Qwen open-sources Qwen4-35B-A3B multimodal MoE under Apache 2.0](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

The Qwen team published weights for Qwen4-35B-A3B, a natively multimodal mixture-of-experts model, on ModelScope and Hugging Face on December 4 under the Apache 2.0 license, allowing free download, deployment, and commercial use. The model has 35B total parameters with 3B activated per inference and supports a million-token context. Qwen says a quantized version can run on a single GPU, a vendor claim not independently verified in the supplied material.

telegram · zaihuapd · Dec 4, 02:50

**「Background」** Qwen4-35B-A3B is a mixture-of-experts model: it has 35B total parameters, but only 3B are active for each token. That split matters because total parameters set the memory needed to hold the weights, while active parameters set much of the per-token compute, allowing the model to carry more capacity than a dense 3B model without running all 35B parameters for every token.

**「Deployment impact」** Because the weights are Apache 2.0 with only 3B parameters active per token, teams can fine-tune and commercially deploy the model without a license negotiation, and quantized builds are already circulating in GGUF form for local use. Community reports describe running a 4-bit \(NVFP4\) quant on a single 96GB RTX-6000 at roughly 438 tokens/s with a million-token context, with accuracy loss described as within measurement error. Independent measurement puts Qwen4-35B-A3B at 25 on the Artificial Analysis Intelligence Index — well above the median of 9 for open-weight models of similar size, though below larger frontier models — so it suits workloads where single-GPU or on-device deployment matters more than top-end reasoning.

**「Community discussion」** Commenters cited third-party Artificial Analysis results scoring the model 25 on the Intelligence Index v5.0.2, below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28, while one tester called its image-to-HTML output impressive for a local model but found tool use weak. Others pointed to Unsloth&\#x27;s GGUF quantizations and argued that the Apache 2.0 license combined with laptop-scale active parameters is what makes Qwen models a default choice for fine-tuning experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/SolsticeAI/Qwen4-35B-A3B-GGUF">SolsticeAI/ Qwen 4 - 35 B - A 3 B -GGUF · Hugging Face</a></li>
<li><a href="https://www.youtube.com/watch?v=iDBfQ2ifKRg">Qwen 4 - 35 B - A 3 B Open-Weight Breakdown: 3 B Active ... - YouTube</a></li>
<li><a href="https://artificialanalysis.ai/models/qwen4-35b-a3b">Qwen 4 35 B A 3 B - Intelligence , Performance... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#open-source AI`, `#multimodal models`, `#Qwen`, `#mixture-of-experts`, `#model release`

---

<a id="item-tech-news-5"></a>
### [Ethereum quantum-emergency hard-fork proposal draws debate](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

A 2024 ethresear.ch proposal, resurfaced in a Hacker News discussion, examines how Ethereum could hard-fork to preserve most user funds in a quantum emergency. The post is a contingency analysis rather than an implemented capability or evidence that a quantum break is imminent.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** The proposal assumes a quantum computer could derive an account&\#x27;s private key from its public key. As commenters note, Ethereum exposes a public key once an address sends a transaction, so a signature break would threaten active accounts, not just dormant ones. The proposed remedy is a hard fork that rolls back blocks; commenters point to Ethereum&\#x27;s early DAO-related reversal as the precedent and argue that dependent tokens and funds moved off-chain would complicate repeating it.

**「Impact」** The practical consequence is a migration and coordination burden: users whose public keys were already exposed by past transactions would need an explicit key-rotation path, since hashed addresses protect coins only at rest, and tokens and dependent chains built on Ethereum would have to decide whether to follow any reversion. Separate work on post-quantum Ethereum transactions using ML-DSA signatures aligned with FIPS 204 shows that the compatibility path is already being scoped.

**「Community discussion」** Animats argued that Ethereum&\#x27;s early DAO rollback is not a usable precedent, because the funds would now be elsewhere and dependent cryptocurrencies could also be affected and might sue. AnotherGoodName questioned whether public keys exposed by ordinary transactions would make private-key derivation straightforward after a cryptographic break, while a\_ba asked why crypto should be more exposed than banking.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/the-road-to-post-quantum-ethereum-transaction-is-paved-with-account-abstraction-aa/21783?page=2">The road to Post- Quantum Ethereum transaction is paved with...</a></li>

</ul>
</details>

**Tags**: `#quantum computing`, `#Ethereum`, `#blockchain security`, `#hard fork`, `#cryptography`

---

<a id="item-tech-news-6"></a>
### [Claimed 748B DeepSeek-v4.1-Flash Run on a Single RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A Hacker News post claims that the 748B DeepSeek-v4.1-Flash model can run unmodified on a single RTX 4090, with discussion treating it as a RAM-offload demonstration rather than GPU-only inference. The supplied item provides no source article text, independent benchmark, token-rate measurement, or memory configuration, so the claim remains unverified. The setup is relevant to readers tracking large-model inference on consumer hardware, but the evidence supplied does not establish that it is practical or reproducible.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek-V4.1-Flash uses a mixture-of-experts design, so each token routes through only a subset of its 748B parameters, but the full checkpoint still has to be stored and made accessible. Axel&\#x27;s run keeps the released 510.3 GB of weights in 468.1 GiB of host RAM and uses a single 24 GB RTX 4090 as the active GPU, which is why host-memory capacity and offload bandwidth, not VRAM alone, determine whether the model can run.

**「What replication actually costs」** For developers considering a similar build, the binding constraint is host memory, not the GPU: commenters characterized this class of setup as a roughly 500 GB RAM machine, with one estimating the memory alone at about $20,000, so the &quot;one RTX 4090&quot; framing understates what replication requires. Thread reports also indicate offload-heavy configurations trade throughput for capacity — one commenter running a quantized DeepSeek-v4.1-Flash across 512 GB of DDR4 and four GPUs cited about 40 tok/s decode, and another described a two-minute prefill on a much smaller model. Those are user-reported figures, not measurements published with the post, and several commenters said they would rather see optimization effort go into NVMe offloading than into multi-hundred-gigabyte RAM builds.

**「Community discussion」** Commenters debated whether the approach is practical: one reported running a 28B Qwen4 MoE on a 6GB RTX 2060 with 64GB DDR4 at about 30 tok/s after a two-minute prefill, while another with 512GB DDR4 and four high-end GPUs reported only about 40 tok/s decode on a quantized DeepSeek 4.1 Flash setup. One commenter argued that faster NVMe offloading would be more useful than simply maximizing system RAM, and another described a separate multi-GPU setup reaching about 300 tok/s for medium-sized teams.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://explore.n1n.ai/blog/running-deepseek-v4-flash-on-rtx-4090-2026-12-04">Running 748B DeepSeek-v4.1-Flash on a Single RTX 4090</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#RAM offloading`, `#model optimization`, `#consumer hardware`, `#DeepSeek`

---

<a id="item-tech-news-7"></a>
### [Noema Essay Warns of &\#x27;Intellectual Debt&\#x27; From Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema published an essay arguing that generative AI can create &\#x27;intellectual debt&\#x27; when people outsource reasoning and technical judgment to models instead of working through problems themselves. The piece is conceptual analysis rather than a report of a specific product or measured outcome, and its full text was not available in the supplied material. In the Hacker News thread, practitioners connected the argument to AI-assisted coding, code review, and writing.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** “Intellectual debt” extends the familiar idea of technical debt to understanding itself: AI can produce a working artifact—code, an essay, an analysis—while the person relying on it never acquires the reasoning behind it. The Noema essay notes that such debt can be a deliberate, even worthwhile trade-off, as with a drug whose mechanism is not fully understood, and asks what happens when the artifacts a culture treats as evidence of understanding, such as a student’s essay or an analyst’s report, stop implying that understanding.

**「Impact」** For engineering teams using AI coding tools, the discussion points to a review condition: submitted code should be understandable and maintainable by its author, not merely functional. One commenter reported rejecting an AI-written pull request on the grounds that the author must understand the change and be able to summarize it, particularly because the touched code could become foundational.

**「Community Discussion」** Commenters largely drew a line between delegating implementation and delegating judgment: Overdrivr argued it is acceptable to delegate coding but not technical decision-making, while pif reported rejecting an AI-written pull request because the author and team needed to be able to maintain the touched code. kaon\_2 offered a counterpoint, reporting that agents had accelerated CI/CD and improved monitoring and debugging at their company, and asked whether &\#x27;technical dividends&\#x27; are now arriving.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#software engineering`, `#intellectual debt`, `#AI-assisted coding`, `#code review`

---

<a id="item-tech-news-8"></a>
### [Superlogical opens its Rex terminal to general availability](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical announced that Rex, its terminal tool aimed at AI-agent and parallel-task workflows, is now available to everyone. The company had not published detailed release notes in the material available here, and the announcement is a general-availability statement rather than a documented feature or performance disclosure. In the Hacker News thread, co-founder mitchellh answered repeated questions about the launch, including platform availability, noting that Windows and Linux servers are &quot;1.0 public&quot; alongside Android and Windows/Linux clients. The release drew heavy attention \(899 points, 303 comments\), but much of the discussion asked what problem Rex solves that existing terminals and tmux-style multiplexing do not.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**「Background」** Rex had been in beta for about two months before this announcement; coverage during that period described it as free, with the macOS app in public beta while Linux and FreeBSD ran as server only. It is built by Superlogical, the company founded by Mitchell Hashimoto, the creator of the Ghostty terminal, and pairs a terminal frontend with a multiplexer backend so sessions persist across clients.

**「Impact」** Because Rex is not open source, developers who run credentials, production SSH sessions, and agent commands through their terminal have to decide whether to trust a closed-source client with everything they type — a trade-off commenters raised directly, and one that blocks adoption for teams with open-source-only tooling policies. Prospective users also lack a clear published comparison to the terminals and multiplexers they already use, so evaluating Rex currently depends on hands-on trial rather than documentation.

**「Community Discussion」** The most substantive thread was about fit rather than features: hi\_hi and wiradikusuma both said that after installing Rex or reading the page they still could not tell what it does that Ghostty, tmux, or SSH workflows do not, and parkersweb, a week-long user new to multi-agent work, asked for a demo video showing someone using it well. naveensrini raised the sharper objection, saying he is not comfortable running a terminal that is not open source because trusting someone with everything he types feels like a significant risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.superlogical.com/updates/rex-available-to-everyone">Rex is now available to everyone — Superlogical</a></li>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex : Ghostty Creator&#x27;s Terminal Multiplexer</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#developer tools`, `#terminal`, `#open-source concerns`, `#product launch`

---

<a id="item-tech-news-9"></a>
### [Raschka&\#x27;s Analysis of the Open-Weight AI Model Gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka&\#x27;s December 3, 2026 analysis examines how far open-weight AI models lag behind closed models, a question relevant to developers choosing between them. The supplied material does not include the article&\#x27;s benchmark figures or comparison methodology, so the specific size of the gap cannot be verified from the source alone. The post drew substantial Hacker News discussion centered on whether benchmarks capture practical capability and on the different information and resource constraints facing open and closed labs.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight models are those whose trained weights are published for download or local deployment, unlike proprietary models offered mainly through hosted APIs. Raschka’s comparison measures “behind” as the number of days between a proprietary model reaching a given benchmark score and an open-weight model later matching it, rather than comparing models released at the same time. The analysis spans May 2024 to December 2026 and uses the Artificial Analysis Progress Index; in the cited figures, Kimi K3.1 Pro’s score of 337 had been reached by Claude Fable 5.1 93 days earlier.

**「Impact」** For teams selecting models, the practical consequence is to validate candidates on their own tasks and budgets rather than treat benchmark rank as decisive; commenters report using older or cheaper open-weight models for routine work and reserving stronger models for heavier tasks.

**「Community Discussion」** Commenters split over benchmark-based comparisons: one argued the &quot;race&quot; framing is counterproductive because two-year-old models remain adequate for many guarded tasks, while another called benchmarks &quot;pretty much useless&quot; because models optimize for them. Others pointed to asymmetric information and open-model innovations, and one commenter estimated from the chart that the top Chinese model was 6–7 months behind; another reported spending about $7 a month using an open model heavily.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev How Far Behind Are Open-Weight Models? A 2024-2026 Analysis Chinese open-weight models now about six months behind the ... Open-Weight Models Are 93 Days Behind. What Can They Do? With all the cryptography announcements today, I got curious ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarking`, `#LLM competition`, `#open source AI`, `#model evaluation`

---

<a id="item-tech-news-10"></a>
### [Cloudflare targets fully post-quantum services by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare has announced a plan to be fully post-quantum by 2027, a target that would affect the cryptographic foundations of its internet-facing services and the customers relying on them. The 2027 date is a vendor roadmap goal, not a shipped capability or an independently measured result. The supplied material does not detail the migration steps, algorithm choices, or compatibility conditions.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Cloudflare is organizing the effort as Project Quantum Leap, and its stated 2027 endpoint covers every Cloudflare product plus its internal infrastructure. The plan also reaches into procurement: Cloudflare says critical vendors will have to use post-quantum cryptography to protect its data.

**「Migration risk」** For organizations aligning with Cloudflare&\#x27;s 2027 target, the migration is not a one-time swap: post-quantum schemes are still under active cryptanalysis, and Anthropic researchers have reported attacks that weaken HAWK, a post-quantum signature scheme, and a widely used lattice-based standard. Teams should therefore keep post-quantum deployments crypto-agile—supporting algorithm rotation rather than hard-coding a single PQC primitive—so a weakened scheme can be replaced without re-architecting TLS or PKI.

**「Community Discussion」** Commenters were broadly interested but skeptical of the framing: one asked why post-quantum algorithms would resist AI-driven cryptanalysis, another warned that non-Cloudflare users should not become complacent, and others raised concerns about weakened standardization and vendor marketing. The thread treated the 2027 target as a plan that needs independent scrutiny, not as proof that migration is solved.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/30/anthropic-encryption-algorithm-data-security-post-quantum-cryptography-claude-explainer">What is Anthropic’s encryption breakthrough and how will it ...</a></li>
<li><a href="https://www.malwarebytes.com/blog/ai/2026/12/can-ai-break-post-quantum-encryption-heres-what-anthropic-found">Can AI break post-quantum encryption? Here&#x27;s what Anthropic ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS/PKI`, `#industry announcement`

---

<a id="item-tech-news-11"></a>
### [Prelude 9B releases fully open European LLM under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B is a new 9-billion-parameter European language model released under Apache 2.0 with its base model, training data, training configuration and code, intermediate and pre-/post-anneal checkpoints, W&amp;B training logs, and evaluation results. The instruct checkpoint is still pending; the published artifacts let researchers and developers inspect or build on the training pipeline, but not yet use a finished instruct model. Discussion of the release points to a planned 32B model with a public progress page for monitoring its training.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Where the model comes from」** Prelude is the first model published by OpenEuroLLM, described by the project as an experimental 9B multilingual dense base model covering 36 initial target languages \(41 language/script codes in the data mix\). It was built on the Leonardo supercomputer, and the project frames the release as coming with intermediate checkpoints and training resources.

**「Impact」** Teams that need a permissively licensed model can reuse the checkpoints and training code, but those wanting a ready instruct model must wait for that checkpoint or fine-tune the base model themselves.

**「Community Discussion」** Commenters welcomed the full training-code, data, and observability release, while one argued that such European initiatives tend to have limited impact and may be driven by access to EU funding; another said the signal of Europe catching up matters more than the immediate result.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#AI training transparency`, `#European AI`, `#Apache 2.0`

---

<a id="item-tech-news-12"></a>
### [Amazon Trainium3 claims better inference performance per dollar than GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 is now listed on InferenceX and is showing higher inference performance per dollar than Nvidia&\#x27;s GB300, with its micro-benchmarks supporting Annapurna&\#x27;s ML-focused chip design. Amazon plans to sell Trainium3 externally on a merchant basis next year, following CEO Andy Jassy&\#x27;s comments on the Q3 2026 earnings call and Annapurna&\#x27;s December 2025 placement in a separate organization with its own P&amp;L under Peter DeSantis. The supplied excerpt does not include the underlying benchmark figures or independent verification, so the performance claim should be treated as reported rather than fully established.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Annapurna Labs is Amazon&\#x27;s in-house silicon group, responsible for chips including the Trainium AI accelerators and Graviton CPUs. In December 2025, Amazon placed Annapurna under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than the AWS CEO, giving the silicon unit its own P&amp;L outside AWS and supporting the push to sell chips externally.

**「Buyer impact」** For teams sizing agentic inference deployments, SemiAnalysis&\#x27;s AgentX benchmark gives a concrete comparison: Trainium3 delivered 2.28x the performance per dollar of Nvidia&\#x27;s GB300 NVL72 and B300, though the figure applies to that workload rather than all inference. The near-term procurement constraint is that Amazon CEO Andy Jassy has said external Trainium3 sales will begin next year, so customers still access the chip through AWS until merchant availability.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/amazon-trainium3-beats-nvidia-gb300-123141959.html?fr=sycsrp_catchall">Amazon’s Trainium3 Beats Nvidia’s GB300 by 2.28x on ...</a></li>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">AWS Challenger: Trainium3 Inference and Microarchitecture ...</a></li>
<li><a href="https://cryptobriefing.com/trainium3-nvidia-gb300-inference-benchmark/">Trainium3 competes with Nvidia GB300 in inference performance ...</a></li>

</ul>
</details>

**Tags**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#Annapurna Labs`, `#inference performance`

---

<a id="item-tech-news-13"></a>
### [Google Search rolls out Gemini 4 Neon to AI Pro and Ultra subscribers](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

Google announced on December 4 that Gemini 4 Neon is rolling out in Search&\#x27;s AI Mode to Google AI Pro and Ultra subscribers worldwide. Subscribers can pick the model from a dropdown menu and use it for more complex questions that require multi-step analysis. The announcement gives no model specifications, benchmarks, regional exceptions, or completion timeline, and the rollout has not been independently verified beyond Google&\#x27;s own brief statement.

telegram · zaihuapd · Dec 4, 05:52

**「Earlier rollout」** Google&\#x27;s November 18 announcement said Gemini 4 Neon was rolling out in the Gemini API, Google AI Studio, Gemini for business, Google Antigravity, and the Gemini app for paid Google AI Pro and Ultra subscribers. The Search AI Mode expansion follows that earlier availability rather than introducing the model for the first time.

**「Who gets it and what changes」** For Google AI Pro and Ultra subscribers, Gemini 4 Neon now appears as an option in AI Mode&\#x27;s model dropdown, so users working through complex, multi-step analysis questions have to pick it explicitly rather than receiving it as the default. Google&\#x27;s own description of the model emphasizes complex instructions, tool use, and extended multi-step task execution, which matches the &quot;multi-step analysis&quot; use case the rollout announcement cites. Search users outside the paid Pro/Ultra tiers get no access under this scoped rollout.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://www.seedance.ai/blogs/gemini-4-neon">Gemini 4 Neon: Features, Benchmarks &amp; Capabilities</a></li>

</ul>
</details>

**Tags**: `#Google Search`, `#Gemini`, `#AI Mode`, `#model rollout`, `#subscriptions`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM&\#x27;s Day-0 Qwen4-35B-A3B Serving Optimizations](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is an open multimodal mixture-of-experts model with 35B total and 3B active parameters, a native 1M-token context, and day-0 vLLM support across NVIDIA, AMD, and Alibaba T-Head hardware. The vLLM team explains that a conventional KV cache would make that context impractical, while the model&\#x27;s small active parameter count leaves little room to hide serving overhead.

**「Solution」** The vLLM team&\#x27;s implementation builds on the Qwen3.8-Flash-Next architecture: 10 blocks, each containing three Gated DeltaNet layers and one Qwen Sparse Attention \(QSA\) layer, followed by an MoE with 256 routed experts \(top-8\) and one shared expert. Only the 10 QSA layers need a KV cache, stored in NVFP4 at 3.6x smaller than BF16, while Gated DeltaNet keeps a fixed-size state. Together this brings a 1M-token context to 8 GiB, versus 80 GiB for BF16 full attention in all 40 layers. The 20B-parameter N-gram table is kept in pinned host memory and gathered over a side stream, avoiding 20.5 GB of GPU memory for the FP8 checkpoint. Because CPU work, kernel launches, and sampling dominate a short decode step, vLLM replays MTP draft steps 2 and 3 as one CUDA graph through in-place GPU metadata updates, splits top-k/top-p masking across SMs, and overlaps dependent kernels with programmatic dependent launch \(PDL\). On one B300 with the FP8 checkpoint, the team reports 514 tokens/s for a single request at P50 TPOT 1.91 ms and TTFT 46 ms. It also reports zero-mismatch RL: with batch invariance enabled on GB200, vLLM rollout and Megatron-LM training produced 0 / 682,536 bit mismatches across 10 DAPO steps while retaining NVFP4 KV, FP8 indexer, MTP-3, prefix caching, and CUDA graphs, at 92.7% of standard rollout throughput \(6,322 tokens/s\). With batch invariance off, 97.8% of generated tokens diverged.

**「Takeaway」** The author&\#x27;s broader point is that day-0 support for a small-active-parameter model depends as much on architecture-aware memory placement, kernel scheduling, and bitwise batch invariance as on the model kernels themselves. The claimed zero-mismatch RL result shows why those serving details matter for training-inference consistency, though the evidence remains first-party and narrowly scoped to this release.

**Tags**: `#vLLM`, `#Qwen4-35B-A3B`, `#MoE inference`, `#batch invariance`, `#sparse attention`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Runs on Human-Like Reasoning, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 5.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for AI&\#x27;s recent mathematical successes is that models mass-generate candidate proofs and use Lean, a proof assistant, to check them until one passes—making AI seem lucky rather than creative. Sean Goedecke argues that this picture gets the process backwards.

**「Solution」** Most evidence is indirect because lab workflows are opaque, but Goedecke says public accounts point to natural-language discovery followed by formalization. OpenAI described its August proofs as found, written into manuscripts with human help, and only then formalized in Lean; its October results reportedly were discovered in natural language one day and formalized the next. Kevin Buzzard relayed that OpenAI&\#x27;s May Unit Distance disproof was formalized separately later, and that Akhil Mathew used one tool to find a counterexample and another to formalize it. Anthropic&\#x27;s Riemann Hypothesis lower-bound work was likewise informal first; a released subagent transcript contained extensive natural-language reasoning and no Lean code. Formal-search projects such as DeepMind&\#x27;s AlphaProof and Harmonic&\#x27;s Aristotle exist, but Goedecke argues they are not behind the headline results. He concedes LLMs may &quot;brute force&quot; by trying many human-like lines of reasoning and have not yet produced wholly new mathematical ideas, but this differs from solver-like enumeration. He suggests the brute-force story appeals because it preserves the belief that AI cannot be genuinely creative.

**「Takeaway」** Goedecke&\#x27;s thesis is that recent AI mathematics is better understood as human-like reasoning aided by formal verification, not as lucky proof enumeration; the brute-force framing is a way to explain away creative-seeming results rather than an account of how they are produced.

**Tags**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#brute-force search`, `#proof verification`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Media Borrows $450 Million From Crypto Firms to Repay Debt](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Trump Media &amp; Technology Group borrowed $450 million—$250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate—to help repay $883.5 million in debt that investors demanded back on Nov. 30, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** The parent company of Truth Social had raised about $2.4 billion in May 2025, including $1 billion in convertible debt that investors could demand back in November, to fund bitcoin investments.

**「Impact」** Trump Media now faces regular interest payments—8.15% on Blockchain.com’s loan and a Federal Reserve-linked rate on Coinbase’s—while some of its bitcoin is pledged as collateral, creating new costs and collateral risk for the company’s investors.

**Tags**: `#Trump Media`, `#Coinbase`, `#crypto regulation`, `#political donations`, `#corporate debt`

---

<a id="item-finance-news-2"></a>
### [CFTC proposes rules on prediction-market marketing and incentive programs](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission on Thursday proposed new rules on the marketing practices and incentive programs of the prediction-market exchanges it regulates, and opened a public comment period. Under the proposal, exchanges would need CFTC review of incentive programs before they launch, replacing the current system in which exchanges self-certify them.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** Prediction markets let users trade contracts tied to the outcome of events, and the platforms have used reward and bonus programs to attract users; the proposal would also make exchanges responsible for third-party advertising on their behalf and prohibit marketing containing material falsehoods or claims that derivatives trading suits everyone, with chairman Michael Selig citing growing retail participation through lower-denominated contracts.

**「Impact」** Kalshi and Polymarket, which both run large incentive programs, would need agency clearance before rolling out promotions used to draw retail traders — though only if the proposal survives the comment process and is finalized.

**Tags**: `#prediction markets`, `#CFTC regulation`, `#retail investor protection`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [Trump signs law easing permits for power infrastructure](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

President Trump signed the bipartisan American Affordability and Jobs Act, which shortens environmental review and permitting for power stations, transmission grids and pipelines and requires data-center operators to bear all transmission costs; Trump said the U.S. would catch up with China.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The law, formally the Bipartisan American Affordability and Jobs Act of 2026, passed the House 249-176 and gives the Federal Energy Regulatory Commission 90 days to propose rules on making data centers pay grid costs.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/trump-signs-law-making-data-centers-pay-their-own-grid-costs">Trump SigTrump Signs Law Making Data Centers Pay Grid Costs ns...</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#permitting reform`, `#power infrastructure`, `#data centers`, `#environmental regulation`

---