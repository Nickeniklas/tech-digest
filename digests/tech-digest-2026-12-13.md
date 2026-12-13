# Daily Tech Digest — Sunday, December 13 2026

> OpenAI says a computer has now checked its AI-assisted proof of a famous maths problem line by line, and it holds up.

---
## OpenAI's proof of the Extended Riemann Hypothesis passes machine checks

**What happened**
A page hosted at MIT reports that OpenAI's proof of the Extended Riemann Hypothesis, a long-standing problem in number theory, passes checks in Lean, a language that lets a computer verify a proof step by step. OpenAI also posted preprints on the abc conjecture and on odd zeta values the same week.

**What this means**
Machine checking matters because it moves an AI-produced result from 'sounds convincing' to 'verified by software', which is the bar experts care about. If you rely on AI for analysis, this is the pattern to watch: AI output paired with an independent way to check it.

Source: [MIT Mathematics ↗](https://math.mit.edu/~drew/erh/)

---
## Quick Hits

### How AI helps track an Ebola outbreak in Congo

Anthropic published 'The Situation Report', a feature on the Ebola response in eastern Democratic Republic of the Congo, where health workers' handwritten notes and WhatsApp messages become the daily reports responders depend on. It shows the unglamorous part of AI work: turning messy field notes into data people can act on.

Source: [Anthropic ↗](https://www.anthropic.com/features/ebola-response)

### Seagate has sold out next year's hard drives

Seagate has sold all of its 2027 hard-drive supply and keeps raising prices, with margins reportedly climbing from 20% to 60% during a 14-quarter shortage, Tom's Hardware reports. Demand for data storage, much of it for AI, means storage costs for your organisation are unlikely to fall soon.

Source: [Tom's Hardware ↗](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage)

### Researcher flags re-used images in Alzheimer's papers

Casey Handmer reports finding the same images re-used across published Alzheimer's research papers. It's a reminder that published research can contain errors or misconduct, so findings you cite are worth checking.

Source: [Casey Handmer ↗](https://science.caseyhandmer.com/alzheimers/)

### Home Assistant ships a critical security update

Home Assistant, the popular open-source smart-home hub, released version 2026.12.2 as a critical security update. If you or your office runs it, update now.

Source: [Home Assistant ↗](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)

---
## Under the Hood

### Serious Wi-Fi flaws found in MediaTek router software

**What happened**
A disclosure on the oss-security mailing list details several flaws in MediaTek's access-point driver, the software inside many Wi-Fi routers, including ways to bypass WPA2/WPA3 authentication, recover SAE keys, and crash devices before anyone logs in.

**Why it matters**
MediaTek chips sit inside a lot of consumer and small-office routers. Authentication bypasses undermine the Wi-Fi password itself, so router firmware updates are worth watching for and installing.

Source: [oss-security ↗](https://www.openwall.com/lists/oss-security/2026/12/12/5)

### When does it help to let a swarm of AI agents talk?

**What happened**
Part 2 of a Hugging Face series trains small AI agents to collaborate locally and cheaply. In Part 1, four small agents each received one number and learned to share them and return a sorted list; this part compares setups such as solo agents, swarms and shared messageboards.

**Why it matters**
Multi-agent systems are popular, but it's often unclear when coordination actually helps. Small, reproducible experiments like this are useful for anyone deciding whether to build one.

Source: [HuggingFace Blog ↗](https://huggingface.co/blog/training-swarms-part-2)

---
**Fun fact:** Someone has written an operating system for the 1987 Macintosh SE that does nothing but SSH.

*Daily tech digest for curious professionals. AI news that affects your work.*