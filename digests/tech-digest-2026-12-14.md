# Daily Tech Digest — Monday, December 14 2026

> Anthropic upgraded its two most capable Claude models today, and a new estimate says AI now writes as much text as the whole public internet every 15 days.

---
## Anthropic releases Claude Fable 5.2 and Claude Mythos 5.2

**What happened**
Anthropic upgraded Claude Fable and Claude Mythos, its models built for the hardest technical work. It says the 5.2 versions set a new bar in coding, finance and the sciences.

**What this means**
If your team uses Claude for heavy lifting, such as financial analysis, research or large software projects, these are the versions to try. For everyday writing and email, you likely won't notice a big difference.

Source: [Anthropic News ↗](https://www.anthropic.com/claude-fable-and-mythos-5-2)

---
## Quick Hits

### AI now writes the equivalent of the public internet every 15 days

A new analysis from sid.ai estimates that AI systems produce as much text as the entire human-written public internet roughly every 15 days. If you work with written content, such as marketing, publishing or teaching, expect more and more of what you read to be machine-written.

Source: [sid.ai ↗](https://www.sid.ai/research/llm-output-vs-human-text)

### An AI agent cracked HDMI's copy protection using keys from 303 monitors

An AI agent broke HDCP 2.x, the encryption that stops people copying video sent over HDMI cables, by using private keys pulled from 303 monitor models. It's a sign that AI agents can now do security work that used to take specialist teams, for better or worse.

Source: [MLQ.ai ↗](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)

### Developer says Claude models keep breaking rules written in 'skills'

A widely shared post argues that Anthropic's Opus and Sonnet models often ignore rules written into skills, the instruction packs that tell an AI assistant how to do a task your way. If you rely on saved instructions for consistent output, it's worth checking the results rather than assuming every rule is followed.

Source: [Ajay Chavda ↗](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)

### A free guide to civil court for people without a lawyer

Free Law Project launched a litigant portal that walks people through civil court when they show up without a lawyer. Legal aid workers, paralegals and anyone helping a friend through a dispute now have a free resource to point to.

Source: [Free Law Project ↗](https://free.law/justice-initiatives/litigant-portal/)

---
## Under the Hood

### A timing leak in Dropbear SSH can expose private keys

**What happened**
CVE-2026-146431 describes a timing leak in Dropbear, a small SSH server common on routers and embedded devices. By measuring how long certain operations take, an attacker can extract the server's ECDSA private key, the secret that proves the device is who it says it is.

**Why it matters**
Dropbear runs on many devices that rarely get updated, so this one will linger. Anyone managing routers, IoT hardware or small Linux boxes should check for a patched version and consider rotating host keys.

Source: [NVD ↗](https://nvd.nist.gov/vuln/detail/cve-2026-146431)

### Deterministic BitTorrent hashes for open-weight models

**What happened**
A new packing spec from the pirateface project defines a fixed way to bundle open-weight AI model files so that anyone packing the same model gets the exact same BitTorrent infohash, the fingerprint that identifies a torrent.

**Why it matters**
Matching fingerprints mean independent people can seed the same model without coordinating, making large model downloads more resilient and less dependent on a single hosting site.

Source: [pirateface (GitHub) ↗](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)

---
**Fun fact:** In 1994, someone ran photographic virtual reality at 30 frames per second on a 90 MHz Pentium.

*Daily tech digest for curious professionals. AI news that affects your work.*