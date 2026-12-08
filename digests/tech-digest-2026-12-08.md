# Daily Tech Digest — Tuesday, December 8 2026

> Open AI models are getting small add-ons that help them work better inside the tools you already use, and two programs found on many work computers, Zoom and TeamViewer, have serious security flaws.

---
## Small add-ons help open AI models work better in everyday tools

**What happened**
Hugging Face describes 'harness adapters': small add-on trainings that help open AI models (ones anyone can download) work well inside a specific app or assistant. The community trained adapters for the Inkling 2 Mini model for six different tools and published the recipe so others can make their own.

**What this means**
Open models often do worse inside a particular app than in tests, because each app expects things to be done its own way. If you use an AI assistant at work, adapters like these could let your organisation pick a cheaper or self-hosted model without losing quality in the tools your team already relies on.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/harness-adapters-for-all)

---
## Quick Hits

### Researcher finds a serious, unknown flaw in Zoom's video handling

A security researcher published how they found a 'zero-day' flaw in the custom video format Zoom uses, which could let an attacker run their own code on someone else's computer. Zero-day means it was unknown to the maker when found. Keep Zoom updated and install patches as soon as they arrive.

Source: [mrbruh.com via Hacker News ↗](https://mrbruh.com/zoom/)

### TeamViewer warns of a critical chain of flaws in its apps

TeamViewer, the remote-access tool IT teams use to take over your screen for support, published a security bulletin about a critical chain of vulnerabilities in its client apps. If your workplace uses it, check with IT that your copy is up to date.

Source: [TeamViewer ↗](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)

### Old GPT model names on OpenRouter quietly lead to newer models

Ethan Mollick points out that OpenRouter, a service that gives access to many AI models in one place, still lists GPT-4 and GPT-3.5, but requests to them go to GPT-4.1 mini and GPT-4o instead. The label on an AI service doesn't always tell you which model you are really using.

Source: [Ethan Mollick on Bluesky ↗](https://bsky.app/profile/emollick.bsky.social/post/3n3wtotp3ps2d)

### Cohere releases Transcribe 2, an open speech-to-text model

Cohere released Transcribe 2, a speech recognition model with open weights, meaning organisations can download it and run it on their own systems. That matters if you transcribe interviews, meetings or client calls and would rather the audio never leave your organisation.

Source: [Cohere ↗](https://cohere.com/blog/transcribe-2)

---
## Under the Hood

### Two long-hidden Linux flaws surface on the same day

**What happened**
Two Linux kernel bugs were disclosed together. On the oss-security mailing list, researchers showed that ordinary users without admin rights can hijack network ports (the numbered 'doors' a server listens on) on kernels since version 4.11. Separately, Orca Security described a 21-year-old flaw where specially crafted IPv6 packets can slip past the firewall.

**Why it matters**
Linux runs most servers, cloud machines and many network devices. A port hijack lets a low-privilege program pose as a trusted service, and a firewall bypass weakens a basic line of defence. Admins should watch for kernel updates from their distribution and apply them promptly.

Source: [Openwall oss-security ↗](https://www.openwall.com/lists/oss-security/2026/12/07/3)

---
**Fun fact:** Dried-out tardigrades might survive a thousand years on Mars, according to Penn State researchers.

*Daily tech digest for curious professionals. AI news that affects your work.*