# Daily Tech Digest — Thursday, December 17 2026

> Canada has passed a privacy law that is already pushing some tech companies to leave, and a database company lost customer data in a breach.

---
## Canada passes Bill C-22, and a VPN company says it is leaving

**What happened**
Canada has passed Bill C-22, a law that critics on Hacker News describe as privacy-destroying. Windscribe, a VPN provider (a service that hides your internet traffic from onlookers), says it is pulling out of Canada in response.

**What this means**
If you work with client or customer data in Canada, the privacy tools and vendors you rely on may change. Lawyers, journalists and anyone handling confidential information should check whether their providers plan to stay.

Source: [Windscribe ↗](https://windscribe.com/blog/windscribe-is-leaving-canada/)

---
## Quick Hits

### Redis confirms a breach of customer database backups

Redis, a company whose database software powers many websites and apps, says attackers took 8.4 MB of backups from 26 customer databases on its development systems. If your organisation uses Redis's hosted service, watch for a notice from them.

Source: [Redis ↗](https://redis.io/blog/security-incident-redis-development-systems-122026/)

### Tapping 'Don't Allow' didn't stop an iPhone app from using the camera

A researcher found a flaw in iOS where an app could still use your camera after you refused it permission. Keep your iPhone updated, since fixes for flaws like this arrive through software updates.

Source: [dbg.re ↗](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/)

### Google adds Gemini Live Duplex 1 and Gemini Titanium

Google announced two new Gemini models: Gemini Live 1 and Live Duplex 1 for spoken conversation, and Gemini Titanium, aimed at cyber defense. It points to AI models built for one job, like talking or protecting networks, rather than one model for everything.

Source: [Google ↗](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

### Allstate says AI tools attack it almost nonstop

Insurer Allstate posted a service update saying it has been attacked almost continuously by AI tools. It's another sign that automated attacks are now constant for big companies, which is why their emails asking you to update passwords or confirm details deserve extra caution.

Source: [Allstate ↗](https://www.allstate.com/serviceupdate)

---
## Under the Hood

### Hugging Face tokenizers reaches 1.0, up to 50x faster

**What happened**
Hugging Face released version 1.0.0 of its tokenizers library, the tool that splits text into the small pieces (tokens) an AI model actually reads. It is up to 50 times faster than version 0.23 and produces the same tokens in 99.99% of cases.

**Why it matters**
Tokenizing happens before every model call, so speed here cuts time and cost for anyone processing large amounts of text. Matching output means most projects can upgrade without retraining or changing results.

```python
from tokenizers import Tokenizer

tok = Tokenizer.from_pretrained("bert-base-uncased")
enc = tok.encode("Tech digests for busy people.")
print(enc.tokens)
```

Source: [Hugging Face ↗](https://huggingface.co/blog/tokenizers-v1-release)

### A busy day for server security patches

**What happened**
PgBouncer 1.26.2, a widely used connection manager for PostgreSQL databases, fixes 10 security flaws, including one that let someone log in with the password 'MD5'. Separately, a Linux flaw disclosed on the oss-security list lets a normal user gain full control on every kernel since version 4.20, and PHP has announced an upcoming critical security release.

**Why it matters**
These are core pieces of how many websites run. If you or your IT team manage servers, plan to patch PgBouncer, Linux and PHP soon.

Source: [PgBouncer ↗](https://www.pgbouncer.org/changelog.html#pgbouncer-126x)

---
**Fun fact:** An 80-year-old shared a 'wisdom playground' they built with AI on Hacker News today.

*Daily tech digest for curious professionals. AI news that affects your work.*