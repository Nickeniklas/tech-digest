# Daily Tech Digest — Saturday, December 19 2026

> Anthropic lays out several possible futures for how AI could reshape jobs and the economy — and asks how we would tell which one is arriving.

---
## Anthropic maps out scenarios for an AI-shaped economy

**What happened**
Anthropic published 'Scenarios for our economic future', a piece that starts from an honest admission: nobody yet knows how AI will reshape the economy. It sets out the possibilities — unprecedented growth, widespread unemployment, neither, or something else — and asks what signs would tell us which path we're on.

**What this means**
If you're wondering what AI means for your own job or your team's plans, this is a useful framing: instead of betting on one prediction, watch for evidence. Managers, HR teams and educators planning for the next few years may find it a practical way to think about change without hype or panic.

Source: [Anthropic ↗](https://www.anthropic.com/institute/econ-scenarios)

---
## Quick Hits

### OpenAI's GPT-Live-1.2 adds full-duplex video

OpenAI introduced GPT-Live-1.2, a version of its live assistant that handles video in 'full duplex' — meaning it can see, listen and talk at the same time, rather than taking turns. That brings live AI conversations a step closer to a normal video call.

Source: [OpenAI ↗](https://openai.com/index/introducing-gpt-live-1-2/)

### Google introduces Gemini Helium

Google announced Gemini Helium, another new model in its Gemini family, days after unveiling Gemini Live Duplex 1 and Gemini Titanium. If you use Gemini at work, expect the lineup of model names to keep growing — check which one your tools are actually using.

Source: [Google ↗](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

### UK tax agency was hacked and never told 8.5 million people

The Record reports that Britain's tax agency was hacked and did not tell the roughly 8.5 million people whose data was stolen. If you've dealt with the UK tax system, it's a good moment to stay alert for convincing phishing emails and calls that use your real details.

Source: [The Record ↗](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)

### New versions of CockroachDB will be closed source

Cockroach Labs says new versions of CockroachDB, a database used by many companies to run their apps, will no longer be open source. It's the latest in a series of companies pulling back from open licences — something legal and procurement teams may want to watch if their software depends on it.

Source: [Cockroach Labs ↗](https://www.cockroachlabs.com/blog/source-code-protection/)

---
## Under the Hood

### One small add-on makes Qwen4 code just as well with fewer words

**What happened**
A Hugging Face post introduces 'harness adapters' for Qwen4: a single LoRA adapter, a small add-on that tweaks an existing model without retraining it. On the SWE-bench Pro Hard coding benchmark, the Qwen4-35B-A3B adapter at high reasoning effort solves the same 69.3% of tasks as the base model, while using 21% fewer output tokens per solved attempt than the base model does at low effort.

**Why it matters**
Output tokens are what you pay for and wait on. Getting high-effort accuracy at below low-effort cost makes open models cheaper to run as coding agents, and the same adapter works across every reasoning level.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/qwen4-harness-adapters)

### Next-token prediction in 0.76 milliseconds on one CPU core

**What happened**
A new arXiv paper reports predicting the next token — the basic step every language model repeats to write text — in 0.76 milliseconds on a single ordinary CPU core, with no graphics card.

**Why it matters**
Fast generation on a single CPU core points toward small models running cheaply on laptops, phones and embedded devices, without a GPU or a cloud connection.

```python
latency_ms = 0.76
tokens_per_second = 1000 / latency_ms
print(round(tokens_per_second))  # about 1316
```

Source: [arXiv ↗](https://arxiv.org/abs/2612.28930)

---
**Fun fact:** Once a year, millions of marine worms rise from American Samoa's reefs at the same time to spawn.

*Daily tech digest for curious professionals. AI news that affects your work.*