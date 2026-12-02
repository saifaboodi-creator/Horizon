---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 42 items, 14 important content pieces were selected

---

**Technology News**
1. [Astral&\#x27;s ty 1.0 Python type checker recommends production use](#item-tech-news-1) ⭐️ 8.0/10
2. [AT Protocol Launches Spaces Public Beta for Private Group Data](#item-tech-news-2) ⭐️ 8.0/10
3. [NSA Urges Immediate Transition to Post-Quantum Cryptography](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepMind&\#x27;s CellGemma targets cellular-response prediction for cancer therapy](#item-tech-news-4) ⭐️ 7.0/10
5. [Guide to finding ISP router credentials](#item-tech-news-5) ⭐️ 7.0/10
6. [Simon Willison argues for code-driven AI illustrations over image models](#item-tech-news-6) ⭐️ 7.0/10
7. [Amazon reportedly releases 1.1T open-weight Ergo on Bedrock](#item-tech-news-7) ⭐️ 7.0/10
8. [Tencent, Alibaba, ByteDance reportedly shift Nvidia budgets to domestic chips](#item-tech-news-8) ⭐️ 7.0/10
9. [CAS institute reports 1 Tbps laser downlink in ground-station test](#item-tech-news-9) ⭐️ 7.0/10
10. [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Model](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett, Berkshire Hathaway&\#x27;s longtime chief, dies at 96](#item-finance-news-1) ⭐️ 8.0/10
2. [China to Require Export Licenses for Large Humanoid Robots From Dec. 29](#item-finance-news-2) ⭐️ 7.0/10
3. [Huang returns to Nvidia as CEO, spotlighting the AI talent race](#item-finance-news-3) ⭐️ 7.0/10
4. [U.S. Population May Decline in 2026, Think Tanks Project](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Astral&\#x27;s ty 1.0 Python type checker recommends production use](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral released ty 1.0, its fast Python type checker, and now recommends it for production use. Astral says ty is OpenAI&\#x27;s default and most widely deployed type checker, covering many millions of lines of critical Python, with a reported median 24x speedup and 73% reduction in peak memory after migration. The release also includes built-in Django support when the django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Background」** Type checkers examine Python&\#x27;s optional type annotations statically, flagging mismatched arguments and return values without executing the code, which is why their speed and memory use matter on large codebases. ty reached 1.0 as pre-1.0 software, so the version number and Astral&\#x27;s production-use recommendation are the signals that change whether teams treat it as an experiment or a candidate replacement for their existing checker.

**「Adoption impact」** Teams adopting ty 1.0 should see shorter CI type-check runs and lower memory use, but the reported 24x median speedup and 73% peak-memory reduction are OpenAI&\#x27;s internal migration results, not a general benchmark. Django projects must also install the django-types package to use ty&\#x27;s built-in Django support.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://www.explainx.ai/blog/astral-ty-1-0-python-type-checker-openai-december-2026">ty 1.0 Type Checker — 24× Faster at OpenAI | explainx.ai Blog</a></li>

</ul>
</details>

**Tags**: `#Python`, `#type checking`, `#developer tools`, `#Astral`, `#performance`

---

<a id="item-tech-news-2"></a>
### [AT Protocol Launches Spaces Public Beta for Private Group Data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has launched a public beta of Spaces, a protocol-level feature for private and group-scoped data sharing in the Bluesky ecosystem. Under the model, private data stays on a user&\#x27;s Personal Data Server—including the free Bluesky-hosted bsky.social—and is attached to a space whose members receive permission to read it. The announcement frames Spaces as a platform for developers to build on rather than an end-user feature.

rss · Simon Willison · Dec 1, 20:48

**「Why private data was hard on AT Protocol」** AT Protocol stores each account&\#x27;s records on a Personal Data Server \(PDS\) — the free Bluesky-hosted bsky.social is the most widely used — and distributes them across the network via relays, so anything published has been public by default and easy to mirror elsewhere. An earlier alpha of Spaces explored scoping data to users with access rights while keeping it on the PDS. The public beta now lets developers build and release Spaces apps that existing Atmosphere accounts can sign into with their current credentials.

**「Impact」** Developers can now design applications in which a user&\#x27;s data is readable by an intended group rather than the entire public network, while the data remains hosted on that user&\#x27;s PDS. Because this is a beta and a developer platform, practical adoption will depend on applications built on it; the supplied excerpt does not detail access-control or moderation mechanisms.

**「Community Discussion」** Commenters were broadly enthusiastic, with one reporting firsthand use of the alpha to build simple apps for a friend group and another pointing to AT Protocol&\#x27;s Spaces guide as a clear visual introduction. A separate commenter suggested client-side encryption with encrypted archives stored on ATProto or other servers, while another tied the feature to private repositories on tangled.org.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://gigazine.net/gsc_news/en/20260824-bluesky-atproto-spaces-alpha/">An alpha version of &#x27;Atproto Spaces ,&#x27; the technology that... - GIGAZIN...</a></li>

</ul>
</details>

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#protocol design`

---

<a id="item-tech-news-3"></a>
### [NSA Urges Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 7.0/10

The NSA issued a press release advising an immediate transition toward post-quantum cryptography, framing adoption as a national-security priority rather than announcing that current algorithms have been broken. The stated rationale is that adversaries are already collecting encrypted data so it can be decrypted once quantum capabilities arrive — the &quot;store now, decrypt later&quot; problem — not that RSA or ECDSA are presently compromised. The material available for this item contains no new technical detail, algorithm endorsement list, or compliance deadline. A commenter quotes a separate same-day release stating that recent advances do not present &quot;an immediate and widespread threat&quot; to current cryptography, while still calling for accelerated upgrades.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, making the migration a long-term defense rather than a response to a currently broken cipher. NIST&\#x27;s October 2026 IR 8547, &quot;Transition to Post-Quantum Cryptography Standards,&quot; outlines the standards transition that the NSA guidance is urging agencies and industry to carry out.

**「Compliance deadline for national security systems」** For operators of National Security Systems and the defense software vendors that supply them, the binding constraint is NSA&\#x27;s CNSA 2.0 suite, which mandates post-quantum algorithms by 2030 — and that timeline is separate from CMMC, so the 2026 suspension of CMMC Phase II does not extend it. The practical work is an inventory of cryptographic assets: TLS certificates, code-signing keys, encrypted data stores, VPN configurations, SSH keys, and application-layer encryption, each of which has to be located before it can be replaced.

**「Community Discussion」** Commenters read the wording closely: 6thbit argued the guidance says &quot;transition&quot; and &quot;must prioritize implementation&quot; rather than &quot;must immediately stop&quot; using non-PQC algorithms, so it is not a warning of an RSA/ECDSA break, and predicted NSA pressure will mainly pull forward enterprise and service-provider adoption timelines. RobinL highlighted a companion same-day release assessing no immediate widespread threat, while bananaquant concluded the collection-for-future-decryption rationale is the main justification given the absence of technical details, and adrian\_b noted that CNSA 2.0 still permits AES-256, SHA-384 and SHA-512 among classical algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>
<li><a href="https://www.decryptiondigest.com/blog/post-quantum-cryptography-migration-guide">Post - Quantum Cryptography Migration Checklist 2026</a></li>
<li><a href="https://staging.encryptionconsulting.com/quantum-proof-with-cnsa-2-0/">Quantum -Proof with CNSA 2 . 0 | Encryption Consulting</a></li>
<li><a href="https://corvusintell.com/blog/secure-cloud/post-quantum-cnsa-2-defence/">Post - quantum cryptography for defense: CNSA 2 . 0 guide</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NSA`, `#encryption`, `#technology policy`

---

<a id="item-tech-news-4"></a>
### [DeepMind&\#x27;s CellGemma targets cellular-response prediction for cancer therapy](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind has introduced CellGemma, a fine-tuned Gemma model aimed at accelerating cancer-therapy discovery by predicting cellular responses for researchers. The model is presented as a specialized LLM that uses biological and clinical context to predict expression-level outcomes; the supplied material does not provide model size, release date, benchmark results, or access terms.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「What CellGemma is built on」** CellGemma is an open, lightweight model that Google DeepMind built by fine-tuning the Gemma 4 E4B architecture rather than training a specialized biology model from scratch. It is designed to take a cell&\#x27;s baseline gene expression together with information about a perturbation and predict the resulting cellular response, the task DeepMind frames as a way to help researchers prioritize cancer therapy strategies.

**「Impact」** Researchers comparing CellGemma with other cellular-response models should verify baseline parity: commenter LarsDu88 says several comparison models failed to beat a mean-shift baseline, while CellGemma receives mean expression in its context window, making headline improvements hard to interpret without matched inputs.

**「Community Discussion」** Commenters split between methodological skepticism and optimism: LarsDu88 argued that weak baselines and CellGemma&\#x27;s access to mean expression make comparisons misleading, while awongh questioned whether high-level token prediction can capture cell biology. Akie nonetheless called the approach the way forward.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google/ cellgemma -e4b · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#computational biology`, `#drug discovery`, `#LLM fine-tuning`, `#DeepMind`

---

<a id="item-tech-news-5"></a>
### [Guide to finding ISP router credentials](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

A technical guide on xetera.dev explains how to find credentials for ISP-provided routers, aimed at home-network users and embedded-systems practitioners who want to inspect or replace carrier equipment. It is a practical how-to article rather than a product release or incident; the item does not identify specific router models, firmware versions, or extraction methods.

hackernews · 8organicbits · Dec 2, 00:08 · [Discussion](https://news.ycombinator.com/item?id=50723105)

**「Context」** Many DSL and fiber ISPs authenticate subscriber connections using PPPoE, with the username and password stored in the ISP-supplied router; those credentials are needed to replace that router with your own. Xetera&\#x27;s guide and router-freedom tool demonstrate one recovery method: run a fake PPPoE server and capture the PAP authentication handshake in Wireshark.

**「Impact」** Users who want to replace an ISP router may need the carrier&\#x27;s authentication credentials or certificates, so the guide is most useful as a starting point for model-specific firmware and network analysis; the supplied evidence does not show that it works across ISPs or devices.

**「Community Discussion」** Commenters shared first-hand workarounds: one recovered an AT&amp;T-provided Pace router&\#x27;s 802.1x certificate by dumping flash and rewriting firmware, another pointed to programmable ONT sticks for GPON ISPs, and a third noted Fritzbox packet capture. ISP attitudes also varied, with one commenter saying their ISP encourages customer-owned routers while another said their former ISP merely did not hide the needed information.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/finding-your-isp-router-s-credentials-jf8xsdmgf">Finding your ISP router&#x27;s credentials - daily.dev</a></li>
<li><a href="https://github.com/Xetera/router-freedom">GitHub - Xetera/router-freedom: ⛓️ Find the PPPoE username ...</a></li>

</ul>
</details>

**Tags**: `#ISP routers`, `#network security`, `#firmware reverse engineering`, `#home networking`, `#embedded systems`

---

<a id="item-tech-news-6"></a>
### [Simon Willison argues for code-driven AI illustrations over image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues in a Nov. 28 post that LLM-generated illustrations delivered as code are more useful than image-model outputs because the resulting design assets can be edited rather than only viewed. He also points to Anthropic’s decision not to offer a text-to-image model, arguing that regular Claude is good enough at producing the visual design assets business customers need despite OpenAI’s ChatGPT Images and Gemini’s Nano Banana. The piece is an opinion and workflow argument, not a new model release or an independently measured quality comparison.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Bitmap models vs. code output」** Most AI image generation tools rely on models that directly emit bitmap graphics; Stable Diffusion, DALL-E and Midjourney were early leaders in that approach. The alternative Willison discusses has the LLM write code that renders the visual asset instead, which is why the output can be edited as structured markup rather than only regenerated as pixels.

**「Impact」** For design and development teams, the practical consequence is that code-driven generation is most useful when the output can be parameterized and rerun—Blender or FreeCAD scripts, for example—while 2D illustration still needs separate quality review because editable output can remain generic.

**「Community discussion」** Commenters disputed whether editability translates into good design: jjcm, who says he left Figma to build an image-model-based UI tool, argued that LLMs need a verifiable target or they fall flat, and bambax said the results look like the generic AI imagery now common on restaurant menus. jillesvangurp reported a more positive experience using ChatGPT to drive Darktable for photo edits, while Willison stressed that his central observation was Anthropic’s lack of a text-to-image model and that it has not hurt Claude’s business use.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code - driven AI illustrations are more useful than images from...</a></li>

</ul>
</details>

**Tags**: `#AI code generation`, `#AI illustrations`, `#design tooling`, `#LLM capabilities`, `#Anthropic strategy`

---

<a id="item-tech-news-7"></a>
### [Amazon reportedly releases 1.1T open-weight Ergo on Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

A Telegram aggregator post reports that Amazon released Ergo, a 1.1-trillion-parameter open-weight mixture-of-experts model, on December 1 at re:Invent, with 55 billion parameters active per token and availability on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens. The post says Amazon claims Ergo ranks first or second among open-weight models, trailing Moonshot&\#x27;s Kimi but still behind OpenAI and Anthropic closed models, and that coding costs one-tenth of Claude Opus 5.5 and 10% less than Kimi K3.1 Pro. Those architecture, pricing, benchmark, and cost figures come from the aggregator post and were not confirmed by a linked AWS primary source or independent testing in the supplied item.

telegram · zaihuapd · Dec 2, 02:00

**「Background」** Ergo is Amazon&\#x27;s first self-developed open-weight model, meaning its weights are released rather than kept behind an API. Under the Amazon Ergo Open-Weights License, the weights are free to run, fine-tune, modify, redistribute, and embed in commercial products, subject to an acceptable-use policy \(tool-1-3\); the model can run on Bedrock or on a user&\#x27;s own hardware \(tool-1-1\). The release comes as US policymakers weigh restrictions on Chinese models, and coverage frames Ergo as a domestic alternative to open-weight Chinese systems such as Moonshot&\#x27;s Kimi.

**「Impact」** Organizations that want to avoid sending prompts and data to proprietary model providers can run Ergo on their own infrastructure or use it through Amazon Bedrock, with listed pricing of $1 per million input tokens and $3 per million output tokens. Before planning a self-hosted deployment, teams should verify the open-weight license and hardware requirements, which the supplied report does not specify.

<details><summary>References</summary>
<ul>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model">Amazon Announces Ergo , a 1 . 1 Trillion Parameter Open Model</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open-weight Ergo AI model after China crackdown ...</a></li>
<li><a href="https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/">Amazon releases its first open-weight model, Ergo, to protect ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#Amazon`, `#Mixture-of-Experts`, `#AI infrastructure`, `#model pricing`

---

<a id="item-tech-news-8"></a>
### [Tencent, Alibaba, ByteDance reportedly shift Nvidia budgets to domestic chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

Reuters reported that Tencent, Alibaba and ByteDance are reallocating part of their 2027 Nvidia chip and compute budgets to domestic suppliers after the US tightened restrictions on high-end compute rentals in overseas data centers. Tencent had planned to spend at least RMB 30 billion on Nvidia chips next year and now intends to move up to half of that budget to domestic chips, including Huawei and Enflame; Alibaba is increasing its in-house T-Head effort, while ByteDance is combining in-house work with purchases from Huawei and Cambricon. The shift is constrained by tighter advanced-node foundry access and limited domestic expansion, and Tencent&\#x27;s total spending is expected to fall next year while Alibaba may lower its 20-gigawatt long-term data-center target.

telegram · zaihuapd · Dec 2, 05:34

**「先前的采购推动」** 路透社 2026 年 10 月报道称，字节跳动、阿里巴巴和腾讯已下单超过 300 万块英伟达 RTX PRO 5500 显卡，按每块约 11,400 美元计算，价值超过 350 亿美元；这是在美国出口限制和供应紧张背景下对符合出口管制要求的芯片的一次争抢。最新这次将 2027 年预算重新分配给华为、寒武纪、燧原科技和自研芯片，发生在这次采购潮之后，起因是华盛顿进一步收紧相关限制，同时北京鼓励使用国产芯片。

**「Impact」** For Chinese cloud and AI operators, the immediate constraint is domestic supply: the report says domestic capacity cannot meet demand in the short term, so the budget reallocation may not produce an equivalent amount of available compute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bnnbloomberg.ca/business/company-news/2026/10/20/bytedance-alibaba-tencent-place-over-us35-billion-worth-of-nvidia-chip-orders-reuters-exclusive/">ByteDance , Alibaba , Tencent order Nvidia chips : Reuters</a></li>
<li><a href="https://www.globalbankingandfinance.com/exclusive-bytedance-alibaba-tencent-place-over-35-billion/">ByteDance , Alibaba , Tencent Order $35B+ Nvidia Chips Amid US ...</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#Nvidia`, `#China tech`, `#semiconductors`, `#supply chain`

---

<a id="item-tech-news-9"></a>
### [CAS institute reports 1 Tbps laser downlink in ground-station test](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Chinese Academy of Sciences&\#x27; Aerospace Information Research Institute, working with several partners, reported a laser communication experiment at the Miyun station of China&\#x27;s remote-sensing satellite ground station that reached a 1 Tbps downlink, which the team calls a domestic rate record. The test was conducted under strong atmospheric turbulence and maintained hour-level zero-error transmission with efficiency above 95%, according to the report. The team says the approach could supply Tbps-class links for remote-sensing satellites and 6G satellite networks. The result has not been independently verified in the supplied material.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Free-space laser communication sends data between a satellite and a ground station on a narrow optical beam rather than a radio link, allowing much higher throughput. The receiver must collect that beam through the atmosphere, where turbulence causes intensity fluctuations and wavefront distortion that can degrade or interrupt the link.

**「Deployment and benchmarking」** For remote-sensing and satellite-network operators, the reported 1 Tbps link is an experimental ground-station result, not an operational service capacity: turning it into a working downlink would require space-qualified laser terminals and sustained performance beyond the hour-level turbulence test. It also places the claimed domestic record alongside Starlink&\#x27;s announced V3 per-satellite design target of 1 Tbps downlink, although that figure is a designed capacity rather than independently measured customer throughput.

<details><summary>References</summary>
<ul>
<li><a href="https://starlink.com/updates/starlink-version-3-satellites">Starlink Version 3 Satellites</a></li>

</ul>
</details>

**Tags**: `#laser communications`, `#satellite networks`, `#6G`, `#optical wireless`, `#China research`

---

<a id="item-tech-news-10"></a>
### [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi released Xiaomi-Robotics-U1 on December 2, a single model that unifies multi-view generation and editing for embodied scenes and supports five operation types: transfer, replace, add, remove, and move. Xiaomi reports that on its own evaluation set the model ranked highest on overall score, instruction following, and multi-view consistency. The company also claims that training its Xiaomi-Robotics-1 policy on edited data, using only 1–8 hours of real demonstrations per task, raised the average success rate across five tasks in unseen environments from 11.1% to 82.2%. These figures are self-reported on self-built benchmarks and have not been independently verified.

telegram · zaihuapd · Dec 2, 11:42

**「Background」** Embodied robot policies must cope with scenes viewed from several camera angles and with objects rearranged; multi-view generation and instruction-based editing are intended to synthesize such consistent training scenes. Xiaomi-Robotics-U1 is a unified autoregressive model for controllable embodied multi-view synthesis that can take robot state, scene descriptions, and visual observations as inputs, according to Xiaomi&\#x27;s project page.

**「What it means for robotics teams」** If the results hold, the practical gain is data augmentation: small real demonstration sets can be expanded into varied edited multi-view scenes instead of collecting hours of new robot teleoperation per task. Teams evaluating it should reproduce the pipeline on their own robot and camera configuration and check multi-view consistency, since both the benchmark and the 11.1%→82.2% comparison come from Xiaomi&\#x27;s own setup.

<details><summary>References</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#embodied AI`, `#multi-view generation`, `#model release`, `#benchmark`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, Berkshire Hathaway&\#x27;s longtime chief, dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

Warren Buffett, Berkshire Hathaway&\#x27;s longtime chairman and CEO, died Tuesday at 96, the company announced. His personal fortune was about $160 billion, and Berkshire — now led by CEO Greg Abel, with Howard Buffett as chairman — closed Tuesday worth $1.2 trillion.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Buffett ran Berkshire for six decades with a compounded annual return of nearly 20%, almost double the S&amp;P 500&\#x27;s, and in 2006 pledged to give away 99% of his fortune. He had donated more than $60 billion, including a $5.5 billion gift this past Thanksgiving that more than quadrupled his usual annual donation.

**Tags**: `#Berkshire Hathaway`, `#Warren Buffett`, `#executive succession`, `#philanthropy`, `#investing`

---

<a id="item-finance-news-2"></a>
### [China to Require Export Licenses for Large Humanoid Robots From Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China&\#x27;s Commerce Ministry and Customs Agency said in a joint announcement late Monday that, starting Dec. 29, exporters will need a license for humanoid robots with legs or wheels that weigh at least 80 kilograms with a battery, or 65 kilograms without one, citing national-security concerns about civilian-military dual use. The rules also cover related software and technology, including data acquisition and model-training systems and operating systems for legged robots and dexterous hands.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** China&\#x27;s humanoid-robot industry has expanded quickly — authorities warned a year ago that it had more than 150 companies — and the U.S. Federal Communications Commission announced import restrictions on foreign humanoids and other &quot;advanced robotic devices&quot; in late July.

**「Impact」** Counterpoint Research analyst Shaochen Wang said the provision is not a blanket ban and compliant license applications will continue to be approved, but he expects rising compliance costs for Chinese humanoid robot makers and faster supply-chain diversification.

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#national security`, `#supply chains`

---

<a id="item-finance-news-3"></a>
### [Huang returns to Nvidia as CEO, spotlighting the AI talent race](https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html) ⭐️ 7.0/10

Jensen Huang is back as Nvidia&\#x27;s chief executive, a sequence CNBC uses to argue the U.S.-China AI rivalry now turns on engineering talent as much as on chips; Carnegie Endowment research cited by the outlet found China overtook the U.S. in its share of global AI talent within three years.

rss · CNBC Finance · Dec 2, 13:21

**「Background」** Huang resigned on Nov. 12 after reports, which the article does not substantiate, of an affair with a woman U.S. intelligence reportedly believes has links to Chinese intelligence, and returned on Nov. 23; Nvidia&\#x27;s chips are the main hardware for training frontier AI models, and Washington has restricted China&\#x27;s access to its most advanced ones for four years.

**「Impact」** U.S. AI employers face higher recruiting costs because engineers there earn two to three times their Chinese counterparts, while recruiters cited by CNBC say Chinese firms are hiring aggressively from the U.S. and offering 25% to 30% pay increases to engineers who switch jobs.

**Tags**: `#Nvidia`, `#US-China tech competition`, `#AI talent`, `#semiconductors`, `#corporate leadership`

---

<a id="item-finance-news-4"></a>
### [U.S. Population May Decline in 2026, Think Tanks Project](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

The American Enterprise Institute and Brookings Institution project that tighter immigration policy under the Trump administration will cause the U.S. population to fall in 2026—the first annual decline since record-keeping began in 1790—with net migration outflow of 615,000, exceeding natural increase \(births minus deaths\). The U.S. Census Bureau projected in 2023 that population would not begin declining until 2081.

telegram · zaihuapd · Dec 2, 11:59

**「Background」** The projected decline would be the first annual population drop since U.S. record-keeping began in 1790, contrasting with the Census Bureau’s 2023 projection that the population would not start shrinking until 2081.

**「Impact」** Compared with a baseline of about 1 million net immigrants a year, the think tanks estimate the reduction would lower 2026 U.S. GDP growth by 0.16 to 0.21 percentage points.

**Tags**: `#US population`, `#immigration policy`, `#GDP growth`, `#demographics`, `#economic forecast`

---