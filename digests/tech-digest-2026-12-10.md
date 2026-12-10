# Daily Tech Digest — Thursday, December 10 2026

> Claude is getting its own app store, while a US draft law could limit who gets to share AI models openly.

---
## Anthropic opens Explore, an app store for Claude artifacts

**What happened**
Anthropic announced Explore, a place to browse and use artifacts — the small apps, tools and pages people build inside Claude — made by other users.

**What this means**
Instead of building every tool yourself, you can pick up one someone else already made: a lesson planner for teachers, a campaign calculator for marketers, a checklist for a legal team. It also gives you a way to share what you've built with people outside your own team.

Source: [Claude ↗](https://claude.com/resources/articles/explore-artifacts)

---
## Quick Hits

### US draft law could restrict publishing open AI models

A draft bill from Rep. Sara Jacobs, the SAFE AI Act, could restrict the publication of 'open weights' models — AI models anyone can download and run themselves. If it advances, the free models many organisations run on their own systems for privacy or cost reasons could become harder to get.

Source: [U.S. House of Representatives ↗](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)

### UK safety institute: Kimi K3.1 Pro matches Claude Mythos 5 on hacking tests

The UK's AI Security Institute reports that Kimi K3.1 Pro performed comparably to Claude Mythos 5 on its new 'cyber ranges' — simulated networks used to test how well AI can carry out cyberattacks. It's a sign that top-tier hacking ability is no longer limited to a handful of leading labs.

Source: [AI Security Institute ↗](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)

### Backblaze tracking pixel sent customers' file names to LinkedIn

A Backblaze customer found that a tracking pixel — an invisible bit of marketing code — was sending the names of their stored files to LinkedIn, Ars Technica reports. File names alone can reveal a lot, such as client names or case numbers, so it's worth asking what tracking runs inside the tools you store work in.

Source: [Ars Technica ↗](https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/)

### Attackers are already exploiting Fortinet and Cisco security flaws

Fortinet confirmed a login-bypass flaw in FortiManager, rated 9.6 out of 10 for severity, is being used in real attacks, and Cisco warned of an actively exploited flaw that gives attackers full control of its Secure Email Gateway without logging in. If your organisation uses either product, check that IT has patched.

Source: [FortiGuard ↗](https://www.fortiguard.com/psirt/FG-IR-26-290)

---
## Under the Hood

### Meta's Universal Brain Model reads signals from five kinds of brain devices

**What happened**
Meta's research team released the Universal Brain Model: a single encoder — the part of an AI system that turns raw signals into something it can work with — trained on 113,000 hours of brain recordings from five different types of brain-sensing devices.

**Why it matters**
Brain-signal research usually needs a separate model for each device. One shared model could let researchers reuse work across devices and get useful results from smaller datasets, which matters for medical and accessibility research.

Source: [GitHub (facebookresearch) ↗](https://github.com/facebookresearch/universal-brain)

### recall-eval: testing whether an AI agent's memory finds the right answer

**What happened**
Hugging Face introduced recall-eval, a benchmark for the memory tools that let coding agents remember things between sessions. In the authors' words, coding agents are otherwise 'goldfish'; they built the test to improve their own memory tool, funes.

**Why it matters**
As agents take on longer projects, what they remember matters as much as how clever they are. A shared test lets developers compare memory tools on whether they actually retrieve the right information, not just whether they store it.

Source: [Hugging Face ↗](https://huggingface.co/blog/recall-eval)

---
**Fun fact:** Ancient islanders ferried wallabies across the open sea — long before anyone shipped software across it.

*Daily tech digest for curious professionals. AI news that affects your work.*