# Daily Tech Digest — Tuesday, December 15 2026

> AI often gets the gist of your request right but still breaks the word limit or adds up a table wrong, and IBM researchers have a fix: make it check its own work like a program would.

---
## IBM researchers teach AI to check the rules you gave it

**What happened**
IBM Research, writing on the Hugging Face blog, describes 'programmatic inference': the AI turns your request into a small program that checks things like word limits, item order, and whether totals match a table, then fixes its answer before you see it. Today, catching those slips is left to you or the app.

**What this means**
If you use AI for work with hard rules, such as a 150-word abstract, a ranked list, or a budget summary, this points to assistants that check those rules themselves instead of leaving it to you. Marketers, lawyers, and teachers who keep checking word counts would notice the difference first.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/ibm-research/programmatic-inference)

---
## Quick Hits

### Google introduces Gemini Agent

Google has published an overview page for Gemini Agent, a version of its Gemini assistant built to carry out tasks for you rather than only answer questions. It puts Google in the same race as other companies building 'agents' that act on your behalf. Before handing one your email or calendar, check what it can do and what you have to approve.

Source: [Google ↗](https://gemini.google/overview/agent/)

### France's Treasury reports unauthorized access to its systems

France's Ministry of Finance says someone gained unauthorized access to the information system of its Treasury directorate. Government finance systems hold sensitive economic and personal data, so watch for follow-up details on what was reached. If you deal with the French Treasury, be extra wary of unexpected emails that seem to come from it.

Source: [French Ministry of Finance ↗](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/)

### Microsoft 365 reports a service degradation

Microsoft's status page is reporting degraded service for Microsoft 365, the suite behind Outlook, Teams, Word, and Excel. If email or shared files are slow or failing for you this morning, the problem may be on Microsoft's side, not yours. Check the status page before restarting everything.

Source: [Microsoft 365 Status ↗](https://status.cloud.microsoft/#2026-12-14)

### Your MacBook's motion sensor can reveal what you type

A new open-source project, keytremor, shows that the motion sensor inside MacBooks picks up typing vibrations clearly enough to work out which keys were pressed. It is a research demo, but it shows that even hardware you never think about can leak what you type, including passwords.

Source: [GitHub ↗](https://github.com/ds-kimi/keytremor)

---
## Under the Hood

### A calculator for how much memory an AI model needs

**What happened**
Sebastian Raschka, a well-known AI educator, added a memory calculator to his LLM Architecture Gallery. It estimates how much computer memory a language model needs to run, based on its size and how compactly its numbers are stored ('precision').

**Why it matters**
Memory is usually what decides whether a model fits on your laptop, needs a gaming GPU, or needs a cloud server. The model's weights alone take roughly the parameter count multiplied by the bytes per number. The figures below are that rough arithmetic for a 7-billion-parameter model, not output from the calculator.

```python
params = 7e9  # a 7-billion-parameter model
bytes_per_param = {"16-bit": 2, "8-bit": 1, "4-bit": 0.5}
for name, b in bytes_per_param.items():
    gb = params * b / 1e9
    print(f"{name}: ~{gb:.1f} GB for weights alone")
```

Source: [Sebastian Raschka ↗](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/)

---
**Fun fact:** The BBC profiled a man whose working day involves tasting around 50 different cheeses.

*Daily tech digest for curious professionals. AI news that affects your work.*