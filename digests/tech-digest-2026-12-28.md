# Daily Tech Digest — Monday, December 28 2026

> AI is eating a growing slice of the world's most advanced chipmaking: Nvidia's AI chips now use roughly 6–9% of a key manufacturing capacity, up from 1% in 2023.

---
## Nvidia's AI chips now take 6–9% of the world's most advanced chipmaking capacity

**What happened**
Research group Epoch AI estimates that Nvidia's AI chips now use 6–9% of the world's EUV capacity, up from about 1% in 2023. EUV machines are the scarce, extremely expensive tools needed to make the most advanced chips, the kind found in high-end phones, laptops and AI servers.

**What this means**
AI hardware now competes with everyday devices for some of the same production capacity. If you budget for technology or follow supply chains, AI demand is one more factor that could affect what advanced chips cost and how easy they are to get.

Source: [Epoch AI ↗](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

---
## Quick Hits

### A new stool test detects 90% of colorectal cancer cases

Researchers report a new stool-based test that detected 90% of colorectal cancer cases. Simple at-home tests like this can make screening easier to do, and a high detection rate matters because colorectal cancer is far more treatable when it is caught early.

Source: [ScienceDaily ↗](https://www.sciencedaily.com/releases/2026/12/261220230524.htm)

### Ansible Galaxy has been down for over 24 hours

Ansible Galaxy, a public library of ready-made scripts that IT teams use to set up and manage servers automatically, has been offline for more than a day, with no estimate for recovery. If your IT team relies on it, some routine setup and maintenance work may be stuck until it returns.

Source: [Ansible Community Status ↗](https://status.ansible.community)

### The Royal Society imagines AI in 2050

The UK's Royal Society, one of the world's oldest scientific academies, published an opinion piece titled 'AI in 2050: Three obsessions and a utopia'. It is a long-range look at where AI could take us, useful if you want a view beyond this month's product launches.

Source: [The Royal Society ↗](https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/)

### Why people don't use RSS readers

Writer Dynomight looks at why so few people use RSS readers, apps that collect new posts from all the websites you follow in one place, without an algorithm choosing for you. If your newsfeeds feel noisy, it is a short, practical case for reading on your own terms.

Source: [Dynomight ↗](https://dynomight.net/feed-readers/)

---
## Under the Hood

### Running DeepSeek-v4.1-Flash on a single Nvidia GB10

**What happened**
A new write-up walks through optimizing inference, the process of actually running a trained model to get answers, for DeepSeek-v4.1-Flash on a single Nvidia GB10, the chip inside Nvidia's compact desktop AI machines.

**Why it matters**
Running a capable open model on one desk-sized machine, instead of a rented cloud server, keeps data in-house and makes costs predictable. Write-ups like this show the practical tuning steps teams need to get there.

Source: [Runtime Notes ↗](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/)

### Parsing JSON on graphics chips

**What happened**
A blog post describes 'JSON Huang', an algorithm for parsing JSON, the text format most apps and websites use to exchange data, on GPUs, the graphics chips that also power AI.

**Why it matters**
Reading huge volumes of JSON is a common bottleneck in data pipelines. GPUs do many small tasks at once, so moving parsing onto them could speed up work that today waits on the main processor.

```python
import json, time

# Build ~1 million small records and time a normal CPU parse
data = json.dumps([{"id": i, "ok": True} for i in range(1_000_000)])
start = time.perf_counter()
json.loads(data)
print(f"Parsed {len(data)/1e6:.1f} MB in {time.perf_counter()-start:.2f}s")
```

Source: [chunkofcoal.com ↗](http://chunkofcoal.com/posts/gpu-json/)

---
**Fun fact:** Someone got a neural network running inside Super Mario Bros., by exploiting a bug in the 1985 game.

*Daily tech digest for curious professionals. AI news that affects your work.*