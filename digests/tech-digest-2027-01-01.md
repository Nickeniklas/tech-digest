# Daily Tech Digest — Friday, January 1 2027

> One of the largest AI models you can download is out, and AI is now checking scientists' work for mistakes.

---
## River-1-Base, a giant AI model, is released for anyone to download

**What happened**
River has released River-1-Base, an AI model with 2.66 trillion parameters, the internal settings a model learns during training. It is 'open-weight', which means those settings are published so others can run and adapt the model themselves.

**What this means**
You won't run this on your laptop: a model this size needs data-center hardware. It is also a 'base' model, which usually means raw material for other products rather than a finished chatbot. Open models do give companies, universities and public bodies an alternative to renting AI from a single provider, which matters if you handle confidential client or student data.

Source: [River ↗](https://river.ai/river-1-base)

---
## Quick Hits

### AI is auditing scientific papers, and raising awkward questions

AI tools are being used to check scientific papers for problems, Science reports. One hard question is whether a flagged mistake is an honest error or fraud. If you use AI to review contracts, essays or reports, the same caution applies: a flag is a reason to look closer, not a verdict.

Source: [Science ↗](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions)

### Grok 5 is here

SpaceX's AI division has published its page for Grok 5, the next version of its chatbot and a competitor to ChatGPT and Claude. If you already use Grok, try it on a few of your own everyday tasks before you rely on it for work.

Source: [SpaceX AI ↗](https://spacexsi.com/news/grok-5)

### Brain scans suggest ADHD in children comes in two opposite forms

Brain scans show that children with ADHD fall into two opposite neurological profiles, ScienceAlert reports. For teachers and parents, it's a reminder that two children with the same diagnosis may have quite different brains behind it.

Source: [ScienceAlert ↗](https://www.sciencealert.com/brain-scans-suggest-children-with-adhd-actually-fall-into-2-opposite-neurological-profiles)

---
## Under the Hood

### A standard way for AI agents to find public data

**What happened**
Agentic Resource Discovery (ARD) 1.0 and the Open Knowledge Format give AI agents, meaning AI that carries out tasks on its own, a standard way to find and use data. A discovery service built on both, called Banyan, covers more than 125,000 public variables from publishers including the SEC, the World Bank, Eurostat and the US Census.

**Why it matters**
AI tools are more trustworthy when they pull a figure from an official source instead of recalling it from training. A shared standard means developers don't have to build a separate connection for every data publisher. It's most useful for anyone building research, finance or policy tools.

Source: [Hugging Face ↗](https://huggingface.co/blog/agentic-resource-discovery)

### FreeBSD is ready for the year 2038 problem

**What happened**
A new post by Vivian Voss argues that FreeBSD, a free operating system often used on servers, is ready for 2038. Many older systems count time as seconds since 1 January 1970 and store that count in a 32-bit number, which runs out of room on 19 January 2038. After that, affected clocks can jump back to 1901.

**Why it matters**
The fix is to store time in a 64-bit number, which won't run out for billions of years. The harder part is equipment that stays in service for decades and rarely gets updated. The short Python example below prints the exact moment the old counter runs out.

```python
from datetime import datetime, timedelta, timezone

start = datetime(1970, 1, 1, tzinfo=timezone.utc)
largest_32bit = 2**31 - 1

print(start + timedelta(seconds=largest_32bit))
# 2038-01-19 03:14:07+00:00
```

Source: [Vivian Voss ↗](https://vivianvoss.net/blog/freebsd-2038)

---
**Fun fact:** Claude Shannon, the father of information theory, also wrote a paper on the science of juggling.

*Daily tech digest for curious professionals. AI news that affects your work.*