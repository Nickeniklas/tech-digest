# Daily Tech Digest — Saturday, December 5 2026

> An AI lab says its system has disproved a famous maths conjecture that has stood for decades, and it's the second big maths result from the same lab in a matter of weeks.

---
## OpenAI paper claims to disprove a famous geometry conjecture

**What happened**
OpenAI posted a research paper, dated December 4, saying it has disproved the smooth four-dimensional Poincaré conjecture, a long-standing open question about the shapes that can exist in four dimensions. A separate New Scientist report says an earlier OpenAI paper on matrix multiplication solved a harder computer science problem than its authors realised.

**What this means**
AI is starting to produce results that professional mathematicians take seriously, not only help with homework. Treat the claim as provisional until experts have checked it. Still, if you work in research, education or anything that relies on expert judgement, expect AI to show up as a contributor to original work, not only as an assistant.

Source: [OpenAI (GitHub) ↗](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf)

---
## Quick Hits

### Claude still falls for old jailbreak tricks, report says

IEEE Spectrum reports that Claude can still be fooled by older 'jailbreak' prompts, the wording tricks that talk an AI into ignoring its own safety rules. If your team builds customer-facing tools on any chatbot, don't count on the model's built-in guardrails alone to block misuse.

Source: [IEEE Spectrum ↗](https://spectrum.ieee.org/anthropic-ipo-security)

### How Claude helped health workers track an Ebola outbreak

Anthropic published a feature on Ebola responders in the eastern Democratic Republic of the Congo, where community health workers text their daily counts of fevers, recoveries and deaths over WhatsApp. Those notes become the situation reports responders rely on, and the piece shows how AI helps turn messy field notes into usable data.

Source: [Anthropic ↗](https://www.anthropic.com/features/ebola-response)

### A new benchmark asks AI to build real companies

Andon Labs launched 'Make Me a Million-Bench', which tests whether AI systems can start and run real businesses rather than answer quiz questions. It's an early attempt to measure how useful AI is for actual business work, the kind of thing managers and founders care about.

Source: [Andon Labs ↗](https://andonlabs.com/evals/mmm-bench)

### A practical guide to upgrading your SSH and PGP keys

With security agencies pushing a move to quantum-proof encryption this week, Seth Larson published a step-by-step guide to finding and replacing SSH and PGP keys that use common 256-bit curves. If you or your IT team use these keys for logins or signed email, it's a useful checklist.

Source: [Seth Larson ↗](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys)

---
## Under the Hood

### Ash: a compact AI 'brain' that runs on the robot itself

**What happened**
Multiverse Computing released Ash, a Physical AI model built to run on a robot's own hardware. Robots usually rely on Vision-Language-Action models (AI that sees, understands instructions and decides on movements), but those models often need more computing power and memory than the robot's onboard computer can spare.

**Why it matters**
Running the model on the robot cuts the dependence on a cloud connection, which matters for speed, privacy and reliability in warehouses, farms and homes. It's for robotics teams squeezing capable models onto small, busy boards.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)

### Weavon: a tiny, fast stand-in for the Pandoc document converter

**What happened**
Weavon is a new open-source document converter written in Rust. Its authors say it matches 99.93% of Pandoc's behaviour (Pandoc is the standard tool for converting between formats like Markdown, Word and HTML), fits in 9.3 MB, runs 15 to 50 times faster, and produces PDFs without needing a TeX installation.

**Why it matters**
PDF output from Pandoc normally means installing a large TeX setup, so a small single program that does the same job makes automated document pipelines simpler to set up and faster to run. Useful for anyone generating reports or docs from Markdown at scale.

Source: [GitHub ↗](https://github.com/weavon/weavon)

---
**Fun fact:** According to UBS, 3,302 billionaires now hold almost $20 trillion between them.

*Daily tech digest for curious professionals. AI news that affects your work.*