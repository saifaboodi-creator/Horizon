---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 6 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean proof claims resolution of singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [Tencent&\#x27;s Hy4 and HyProver target Lean-based math research](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind open-sources Formal Papers Lean 4 dataset](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA weighs clearance rules for AI cryptography research](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz and Labor Reach Preliminary Deal to Keep All German Plants](#item-finance-news-1) ⭐️ 7.0/10
2. [Nasdaq Launches 23-Hour, Five-Day Trading Schedule](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean proof claims resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean proof of resolution of singularities has been posted on a page hosted at Bhargav Bhatt&\#x27;s IAS site, drawing attention from mathematicians and Lean users as a possible major result in algebraic geometry and formal verification. The supplied item contains no proof text, verification report, or methodological detail, so completeness, correctness, and whether anyone has independently checked the proof remain unknown. A commenter characterizes the underlying problem as open for roughly 60 years and notes Heisuke Hironaka&\#x27;s Fields Medal for a restricted case, but that is community context rather than confirmation of the new claim.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Context: Lean and resolution of singularities」** Lean is an open-source proof assistant and functional programming language in which mathematical arguments are written as code and mechanically checked. Resolution of singularities is a family of theorems in algebraic geometry, formulated for algebraic varieties in the language of schemes and for real and complex analytic spaces; Hironaka&\#x27;s Main Theorem I is the simplest statement in that family.

**「Verification status limits use」** For mathematicians and Lean users, the practical consequence is that no downstream work should depend on this result yet: with no disclosed proof artifact, toolchain details, or independent check, there is nothing reproducible to cite or build on, so the claim remains a lead rather than an established theorem.

**「Community discussion」** Commenters treat the post as potentially major, with one citing Hironaka&\#x27;s Fields Medal for a restricted case and another arguing that an anonymous, non-lab author would itself be a notable story given the inference costs such a proof might require. Others ask which models were used and whether the result bears on singularities in quantum gravity, and a Lean Prover Zulip thread is linked for further discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant) - Wikipedia</a></li>
<li><a href="https://resolution.org/post/formalizing-resolution-of-singularities/">Formalizing Hironaka’s Resolution of Singularities | Resolution</a></li>
<li><a href="https://lean-lang.org/learn/">Learn — Lean Lang</a></li>

</ul>
</details>

**Tags**: `#Lean`, `#formal verification`, `#algebraic geometry`, `#mathematics`, `#research verification`

---

<a id="item-tech-news-2"></a>
### [Tencent&\#x27;s Hy4 and HyProver target Lean-based math research](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s HyMath project presents Hy4 and HyProver as open-source systems intended to work as research assistants for mathematicians, using Lean formalization as a feedback loop. Hacker News discussion cites a benchmark in which the systems solved 65 of 140 problems — 52 by Hy4 alone and 13 more when paired with HyProver — but those figures are vendor and community claims, not independently verified results. Commenters also focused on Hy4&\#x27;s reported size of 800B parameters with 50B active and on Lean formalization performance, including one developer&\#x27;s local AutoFormBench result placing Hy4-Flash at 32% on a 74-question subset.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** Lean is an open-source proof assistant that lets mathematicians encode claims so a machine can check the proof, which is the basis for using Lean as a feedback signal in model-driven theorem proving. Tencent launched Hy4 in November 2026; the current work extends that model into HyProver, a system that pairs Hy4 with Lean-based feedback for mathematical research tasks.

**「Impact」** The reported jump from 52 to 65 solved benchmark problems depends on pairing Hy4 with HyProver, so teams evaluating the stack need to separate standalone model accuracy from the contribution of the multi-agent harness and Lean-based checking.

**「Community discussion」** Commenters disagreed about whether the results reflect model intelligence or mainly a Lean-driven trial-and-error loop that trades tokens for proof search; one argued Lean is the real advance, while another said cheaper models such as Claude Haiku should be tried first. A separate commenter reported a local Lean formalization benchmark in which Hy4-Flash scored 32% on a 74-question subset, well behind Astra 6.2&\#x27;s 74%.

<details><summary>References</summary>
<ul>
<li>Lean Programming Language</li>
<li>Tencent Launches Hy4, Joining the Ranks of the World&#x27;s Leading Open ...</li>

</ul>
</details>

**Tags**: `#open-source models`, `#mathematical reasoning`, `#Lean theorem proving`, `#AI research assistants`, `#benchmarking`

---

<a id="item-tech-news-3"></a>
### [DeepMind open-sources Formal Papers Lean 4 dataset](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

A Telegram post reports that Google DeepMind has open-sourced Formal Papers on GitHub as 43 repositories containing Lean 4 formalizations of nearly 28,000 mathematics and computer-science papers; the formalizations were generated by AI and checked by the Lean 4 kernel. The initial release flags 1,109 papers as having key conclusions “falsified,” and DeepMind expects some of those flags to reflect errors, including theorem statements that may deviate from the original papers. The post did not provide independent verification of the corpus size or error rate, or details on licensing, metadata, or how the flags were produced.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Lean is a proof assistant whose kernel mechanically checks formal proofs; Google DeepMind previously used Lean in AlphaProof, which in 2024 produced Lean proofs at International Mathematical Olympiad silver-medal level. Formal Papers is built on PaperLib, a shared library of reusable definitions, structures, and theorems, so the released corpus is structured as shared formal infrastructure rather than isolated paper-by-paper files.

**「Impact」** For Lean users and AI-for-math researchers, the 1,109 flags are a concrete warning that a kernel check validates a formal proof against the stated theorem, not that the theorem matches the original paper’s claim; downstream use should include statement-level review before relying on a formalization.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#open source`, `#DeepMind`

---

<a id="item-tech-news-4"></a>
### [NSA weighs clearance rules for AI cryptography research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

Reuters reported on Dec. 6, citing two people familiar with the matter, that the NSA is considering restrictions on AI companies’ cryptography research, including requiring researchers to obtain security clearances and giving the agency priority access to major findings in AI-assisted codebreaking. Google, OpenAI and Anthropic have paused such work at the NSA’s request, according to the report; if security-clearance requirements are imposed, it would be the tightest U.S. cryptography restriction since the 1990s. The report describes a proposal under consideration, and no policy has been announced. OpenAI and Anthropic said Saturday that slowing legitimate research would not prevent adversaries from making similar discoveries.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Background」** AI-assisted cryptanalysis uses machine-learning models to search for weaknesses in encryption schemes. Reuters reported that Anthropic, OpenAI and, to a lesser extent, Google told the NSA they were making faster-than-expected progress on mathematics relevant to breaking encryption, after which the Trump administration asked them to pause the work; the NSA is now weighing clearance requirements and first access to significant findings. The source describes a security-clearance requirement as potentially the strictest US cryptography restriction since the 1990s.

**「Effect on AI cryptography research」** For AI-lab cryptography teams, the proposed conditions would add a security-clearance requirement and give the NSA a first look at significant code-breaking findings before wider disclosure, according to Reuters&\#x27; reporting. Google, OpenAI and Anthropic have already paused such work at the NSA&\#x27;s request, the source item says, so the practical effect is to interrupt current research and delay or restrict publication while the policy remains only under consideration.

**「Community discussion」** Commenters compared the reported move to 1990s encryption export controls and questioned the NSA’s legal authority, with one noting that earlier controls did not cover encryption shared inside the U.S. Others speculated that the agency may believe widely used cryptography has major classical weaknesses or may be reacting to AI labs’ progress, and one warned that the government could end up picking winners among frontier labs.

<details><summary>References</summary>
<ul>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-06/nsa-mulls-curbs-on-ai-powered-cryptography-work-reuters-says">NSA Weighs Limits on AI Cryptography Research, Reuters Reports</a></li>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#NSA`, `#national security`, `#security research`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz and Labor Reach Preliminary Deal to Keep All German Plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German plants and invest more than €7 billion \(about $7.6 billion\) in German vehicle assembly and components plants, the two sides said in a joint statement. Employees would give up the 35-hour week and work 2.5 additional hours per week without extra pay.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The 35-hour week was a long-standing feature of Germany&\#x27;s high-cost auto manufacturing model, and Mercedes-Benz had warned since summer 2026 that domestic production was losing competitiveness and froze new German investment in November, with management having floated closing two German plants before the tentative deal ended the standoff.

**「Who is affected」** Workers at Mercedes-Benz&\#x27;s German plants take on 2.5 unpaid hours a week in exchange for keeping their sites open, and the plant guarantees spare the local supplier network the insolvencies and layoffs the company had warned a no-deal outcome would trigger — a contrast with Volkswagen, where 100,000 job cuts are planned by 2030.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35- Hour Week , Invest € 7 Billion to Keep ...</a></li>
<li><a href="https://www.cnbc.com/2026/06/26/volkswagen-vw-job-cuts-autos-germany.html">Volkswagen to cut 100,000 jobs as part of cost-cutting drive ...</a></li>
<li><a href="https://www.theguardian.com/business/2026/sep/03/volkswagen-confirms-100000-job-cuts-by-2030">Volkswagen to cut further 50,000 jobs as it ends row with ...</a></li>

</ul>
</details>

**Tags**: `#Mercedes-Benz`, `#German auto industry`, `#labor agreement`, `#plant investment`, `#restructuring`

---

<a id="item-finance-news-2"></a>
### [Nasdaq Launches 23-Hour, Five-Day Trading Schedule](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

Nasdaq said it began a five-day, 23-hour trading schedule on December 6, 2026 \(local time\), replacing its previous session structure with overnight trading from 10:00 to 17:00 Beijing time, a pre-market window from 17:00 to 22:30, regular trading from 22:30 to 05:00 the next day, and after-hours trading from 05:00 to 09:00, with a daily maintenance pause from 09:00 to 10:00. The exchange&\#x27;s notice says the longer day creates several hours of overlap between Nasdaq and mainland Chinese \(A-share\) trading hours.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** The change extends Nasdaq beyond the U.S. stock market’s traditional daytime session and is part of a broader move by major U.S. exchanges, including NYSE Arca, toward nearly continuous trading.

**「Who is affected」** Because the extended schedule leaves several hours overlapping with A-share trading hours, investors and traders in US-listed stocks — including Asian and mainland Chinese participants — can now react to Nasdaq price moves within their own trading day, and vice versa.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html">U.S. stock exchanges begin 23 / 5 trading , moving ever closer to...</a></li>
<li><a href="https://www.dailymail.com/yourmoney/article-16345829/wall-street-overnight-stock-trading-launch.html">Wall Street launches overnight stock trading . | Daily Mail Online</a></li>
<li><a href="https://www.nasdaq.com/economic-institute/the-print/all-about-how-235-trading-will-work">All About How 23/5 Trading Will Work - Nasdaq</a></li>
<li><a href="https://sentiment-trading.com/articles/nasdaqs-23hour-trading-boosts-global-liquidity--aligns-with-chinas-market-stabilisation-drive/">Nasdaq’s 23‑Hour Trading Boosts Global Liquidity &amp; Aligns ...</a></li>

</ul>
</details>

**Tags**: `#Nasdaq`, `#market structure`, `#trading hours`, `#US equities`, `#A-shares`

---