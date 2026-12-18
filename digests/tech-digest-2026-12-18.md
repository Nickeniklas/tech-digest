# Daily Tech Digest — Friday, December 18 2026

> Anthropic has had Claude comb through public scientific data for patterns, and it is now handing the most promising leads to scientists, with up to $100 million in grants to test them.

---
## Anthropic opens a catalog of AI-found biology leads, backed by $100 million in grants

**What happened**
Anthropic's scientists have been working with Claude to search public scientific data for noteworthy patterns, producing tens of thousands of candidate discoveries in biology. It is now publishing the most promising ideas in an open catalog called Claude Conjectures and offering up to $100 million in grants for scientists to test them.

**What this means**
These are hypotheses, not findings: the AI points at where to look, and human researchers still do the experiments. If you work in research, healthcare, or science funding, this is a concrete example of AI being used to generate ideas worth checking rather than to replace the checking itself.

Source: [Anthropic News ↗](https://www.anthropic.com/conjectures)

---
## Quick Hits

### Mistral releases Mistral 5 Nano and Flash

French AI company Mistral has released two new models in its Mistral 5 family, Nano and Flash. The names point to smaller, faster options, the kind that tend to power quick everyday tasks and cheaper AI features inside apps you already use.

Source: [Hacker News ↗](https://mistral.ai/news/mistral-5/)

### 1Password's autofill leaked names, emails and partial card numbers

Security firm Terra Security reports that 1Password's autofill feature could leak your name, email address and part of your card number. If you rely on a password manager to fill in forms, keep it updated and watch for a fix from the company.

Source: [Hacker News ↗](https://www.terra.security/blog/1leak-1password-autofill-leak)

### Google Search reportedly asks you to log in after 30 results

Search Engine Roundtable reports that Google Search is now requiring people to sign in after viewing 30 results. If you do a lot of research without a Google account, such as checking sources or competitors, you may start hitting this wall.

Source: [Hacker News ↗](https://www.seroundtable.com/google-search-login-30-results-42783.html)

### Gmail keeps 'Send as' for outside email accounts

Google says Gmail's 'Send as' feature for third-party accounts is staying, so you can keep sending mail from another address, such as a work or personal domain, from inside Gmail. Useful news if you manage several inboxes in one place.

Source: [Hacker News ↗](https://support.google.com/mail/answer/17101213?hl=en)

---
## Under the Hood

### NVIDIA teaches a small model when a coding agent can switch to a cheaper model

**What happened**
NVIDIA fine-tuned Nemotron 3.5 Decision to predict when a coding agent can hand its work off to a different model. Compared with using the capable model alone, these guided handoffs cut API spend by 44.2% on the Terminal-Bench 2.1 benchmark with a similar solve rate, and by 39.0% on a second benchmark.

**Why it matters**
Routing each step of an agent's work to the cheapest model that can handle it is one of the main ways teams keep agent costs down. A small, dedicated 'referee' model making that call is a pattern worth watching if you build or pay for AI agents.

Source: [HuggingFace Blog ↗](https://huggingface.co/blog/nvidia/nemotron-decide-handoff)

### Researchers formally verify Signal's security down to machine code

**What happened**
A new paper on arXiv describes formally verifying Signal's security at the machine-code level, meaning the researchers used mathematical proof to check the compiled program the computer actually runs, not just the source code people write.

**Why it matters**
Bugs can creep in when code is translated into machine instructions, so proofs at this level close a gap that ordinary audits leave open. It matters for anyone who depends on Signal, or on the same encryption protocol used in other messaging apps.

Source: [Hacker News ↗](https://arxiv.org/abs/2612.26424)

---
**Fun fact:** Today's xkcd, 'Internet Friends', got popular enough on Hacker News to inspire its own reflective essay.

*Daily tech digest for curious professionals. AI news that affects your work.*