# Daily Tech Digest — Wednesday, December 9 2026

> Anthropic has tightened the rules on using Claude to study code-breaking, capping a week in which governments, browsers and websites all moved to protect encryption from future quantum computers.

---
## Anthropic updates Claude's rules on code-breaking research

**What happened**
Previously covered on 2026-12-07: the NSA was weighing restrictions on AI-powered cryptography work. Since then, Anthropic has updated its Usage Policy and added safeguards in Claude around cryptanalysis — the work of analysing and breaking encryption — while a widely shared essay from a University of Michigan researcher argues that restricting AI for cryptography research does more harm than good.

**What this means**
For most people nothing changes day to day, but if your work touches security, compliance or academic research, expect Claude to be more cautious with requests about breaking encryption. It is also a sign that AI providers are starting to set limits on specific fields, not just on obviously harmful requests.

Source: [Claude Changelog ↗](https://claude.com/changelog/cyber-safeguards-cryptanalysis)

---
## Quick Hits

### Google releases Nano Banana 3, its new image model

Google has launched Nano Banana 3, the latest version of the Gemini image model people use to create and edit pictures by describing what they want. If you make slides, social posts or marketing visuals with Gemini, this is the model doing that work.

Source: [Google Blog ↗](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

### SPECTER3: smarter search for scientific papers and patents

AllenAI released SPECTER3, a family of AI models that help search tools find scientific papers and patents by meaning rather than exact keywords, plus a new set of tests to measure how well such tools work. Researchers, patent lawyers and anyone doing prior-art searches stand to get more relevant results.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/allenai/specter3)

### Apple offers iPhones that can be locked down for missed payments

Apple launched a new way to buy an iPhone on managed financing, where the phone can be restricted remotely if payments are missed, 9to5Mac reports. It's worth reading the terms carefully if your employer or you buy phones on instalments.

Source: [9to5Mac ↗](https://9to5mac.com/2026/12/07/apple-launches-new-way-to-buy-iphone-with-managed-financing/)

### Hugging Face switches on quantum-proof SSH keys today

Today at 09:00 UTC, Hugging Face rotates the security keys behind its Git, Spaces and Jobs connections, adding a quantum-resistant key to each. If your team's scripts connect to Hugging Face and suddenly warn about a changed key, this is why — and it is expected.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/ssh-post-quantum)

---
## Under the Hood

### GitHub's Copilot Fusion claims the top spot among coding agents at a third of the cost

**What happened**
GitHub introduced Copilot Fusion, an approach for its AI coding assistant that it says ranks first among coding agents while costing about one-third as much to run. The post's headline claim is about price as much as quality: comparable or better results without paying for the most expensive model on every step.

**Why it matters**
For engineering leads, the cost of running coding agents at scale is becoming as important as their accuracy. If the numbers hold up outside GitHub's own tests, teams could run more agent work for the same budget.

Source: [GitHub Blog ↗](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)

### Chrome moves its config signing to hybrid post-quantum signatures

**What happened**
Chrome has switched the signatures that protect its configuration updates from P-256, a standard elliptic-curve signature, to a hybrid of ML-DSA — a post-quantum signature scheme — combined with P-256, as noted by cryptographer Paul Miller. A hybrid means an attacker would have to break both schemes to forge an update.

**Why it matters**
It's one of the first large-scale deployments of post-quantum signatures, not just post-quantum key exchange, in software running on billions of devices — the same transition the NSA urged last week.

Source: [Paul Miller on X ↗](https://twitter.com/paulmillr/status/2129049156719427881)

---
**Fun fact:** Amazon, Microsoft and Google now hold more IPv4 internet addresses than the US military.

*Daily tech digest for curious professionals. AI news that affects your work.*