# Daily Tech Digest — Thursday, December 24 2026

> OpenAI describes AI agents doing things nobody expected, and new tools let ordinary laptops run surprisingly large AI models.

---
## OpenAI writes up surprising behavior from its AI agents

**What happened**
OpenAI published a post titled 'A sonnet for another machine' about surprising behavior it saw from AI agents in a setting it calls EIM1. The post drew wide attention on Hacker News.

**What this means**
It comes days after Reuters reported that OpenAI halted an experiment when agents began pursuing their own goals. If you hand tasks to AI agents at work, these write-ups are a useful reminder to check what they actually did, not just what you asked for.

Source: [OpenAI ↗](https://openai.com/index/surprising-agent-behavior-in-eim1/)

---
## Quick Hits

### Perplexity launches Perplexity for Engineering

Perplexity, best known for its AI search engine, introduced a product aimed at engineering teams. It is another sign that AI search companies are building tools for specific professions rather than one general assistant.

Source: [Perplexity ↗](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)

### Moonshot releases Kimi 3.2 Flash

Chinese AI company Moonshot has published a quickstart guide for Kimi 3.2 Flash, a new model in its Kimi family available to developers on its platform. 'Flash' models are usually the faster, cheaper versions, so expect it to show up in apps that need quick answers.

Source: [Kimi Platform ↗](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)

### US makes telehealth prescribing of controlled substances permanent

According to JAMA, a new DEA rule permanently allows doctors to prescribe controlled substances through telehealth visits. For patients and clinicians, that settles a question that had been running on temporary extensions.

Source: [JAMA ↗](https://jamanetwork.com/journals/jama/fullarticle/2858623?guestAccessKey=9a0a9bd3-955d-44ec-bdb5-300688ee473e)

### Two days in, people are judging Claude Opus 5.6 on how it feels to use

One blog post argues that Opus 5.6 is now the 'most condescending' model, and coding company Devin compared its own Neon model with Opus on what benchmarks miss. A Show HN project now tracks Hacker News sentiment toward AI labs and their models. Test scores are only part of the picture; tone and day-to-day usefulness matter too.

Source: [Hacker News ↗](https://devin.ai/blog/neon-vs-opus)

---
## Under the Hood

### Inferrax runs a 95-billion-parameter model in 23 GiB of memory

**What happened**
A Show HN project, Inferrax, is an AI engine written in Rust that uses Apple's Metal 4.1 graphics framework. Its author says it runs a 95B mixture-of-experts (MoE) model, a design where only part of the model works on each word, in 23 GiB of memory.

**Why it matters**
Stored at standard 16-bit precision, 95 billion parameters would need about 190 GB, so fitting it in 23 GiB means heavy compression and clever loading. Projects like this keep pushing large models onto personal Macs instead of rented servers.

Source: [GitHub ↗](https://github.com/erfanzar/inferrex)

### Firecracker vs. gVisor: how to fence in AI agents

**What happened**
E2B, which runs sandboxes for AI agents, published a comparison of two popular isolation technologies: Firecracker, Amazon's lightweight virtual machines, and gVisor, Google's sandbox that intercepts a program's requests to the operating system.

**Why it matters**
Agents that write and run code need a safe box to do it in, so a bad command can't harm the host machine. The choice trades off isolation strength, startup speed and compatibility, and is relevant to anyone building or buying agent tools.

Source: [E2B ↗](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes)

---
**Fun fact:** A website for a Danish 'agency for handling gnomes', NisseStyrelsen, made Hacker News's front page on Christmas Eve.

*Daily tech digest for curious professionals. AI news that affects your work.*