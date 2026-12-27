# Daily Tech Digest — Sunday, December 27 2026

> The kind of AI that only big companies could run a year ago now fits on an ordinary laptop, roughly 11 months later.

---
## Today's top AI reaches laptop-sized open models in about 11 months

**What happened**
Research group Epoch AI looked at how long it takes for the abilities of the best AI models to show up in open models small enough to run on a laptop. Its answer: about 11 months.

**What this means**
If you're waiting to use AI on sensitive material without sending it to an outside company, the wait is short: within about a year, similar ability can run privately on your own machine. That matters for lawyers, HR teams and anyone handling confidential client data.

Source: [Epoch AI ↗](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

---
## Quick Hits

### Anthropic sketches possible futures for an AI economy

Anthropic published 'Scenarios for our economic future', which sets out the open questions instead of a single forecast: will AI bring unusually fast growth, widespread unemployment, neither, or something else? It also asks how we would be able to tell which one is happening. Useful reading if you plan careers or budgets.

Source: [Anthropic ↗](https://www.anthropic.com/institute/econ-scenarios)

### A Proxmox flaw lets console users take over the host

A flaw in Proxmox VE, software many organisations use to run many virtual servers on one machine, lets someone with access to a container's console run commands with full control of the host. If your IT team uses Proxmox, it's worth checking they have applied the fix.

Source: [StepSecurity ↗](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)

### Toyota says solid-state EV batteries arrive in 2027 or 2028

Toyota says its all-solid-state batteries for electric cars, a long-promised design that replaces the liquid inside today's batteries with a solid material, are coming in 2027 or 2028. If you're weighing an EV purchase or a company fleet, that's the timeline to watch.

Source: [Electrek ↗](https://electrek.co/2026/12/22/toyota-says-all-solid-state-ev-batteries-coming-2027-2028/)

---
## Under the Hood

### One small add-on makes Qwen4 think hard while spending less

**What happened**
Hugging Face released 'harness adapters' for Qwen4-35B-A3B: a single LoRA adapter, a small add-on file that adjusts a model without retraining it, tuned for agentic coding. On SWE-bench Pro Hard, a set of difficult real-world coding tasks, the adapter at high reasoning effort uses 21% fewer output tokens per solved attempt than the base model at low effort. At high effort, both solve 69.3% of tasks (averaged over three attempts).

**Why it matters**
Output tokens are what you pay for and wait on. Getting high-effort quality at a lower cost than low-effort mode is useful for teams running coding agents at scale on open models.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/qwen4-harness-adapters)

### Parrot finds tests that pass without testing anything

**What happened**
Parrot is a new open-source tool, shared on Hacker News, that looks for automated tests that always pass because they don't actually check anything.

**Why it matters**
As AI assistants write more code and more of its tests, a test suite that's green but hollow gives false confidence. A tool like this helps reviewers spot those tests before they hide real bugs.

Source: [GitHub ↗](https://github.com/ghassan-gaidi/parrot)

---
*Daily tech digest for curious professionals. AI news that affects your work.*