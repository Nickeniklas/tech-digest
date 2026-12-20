# Daily Tech Digest — Sunday, December 20 2026

> A security researcher found a way to break into computers through Zoom's video system, a good reminder to keep your meeting apps updated.

---
## Researcher finds a serious flaw in Zoom's video handling

**What happened**
A security researcher has published a write-up on finding a zero-day remote code execution flaw in Zoom's custom video codec, the part of the app that decodes incoming video. 'Remote code execution' means an attacker could potentially run their own software on your computer, and 'zero-day' means the flaw was unknown to Zoom when it was found.

**What this means**
Zoom is part of daily work for teachers, lawyers, consultants and almost everyone else who meets online. You don't need to read the technical details: just make sure your Zoom app is on the latest version, and let your IT team know if your organisation's copies are updated centrally.

Source: [mrbruh.com ↗](https://mrbruh.com/zoom/#exploitation)

---
## Quick Hits

### Signal Desktop keeps contact details after you delete a chat

A write-up from resident.ngo reports that the desktop version of Signal, the encrypted messaging app, still holds contact information after you delete a conversation. If you rely on Signal for sensitive work, such as journalism, legal matters or HR, remember that deleting a chat on your computer may not remove every trace of who you talked to.

Source: [resident.ngo ↗](https://resident.ngo/lab/writeups/signals-of-contact-what-signal-desktop-keeps-after-you-delete-a-chat/)

### 1Password drops Linux work computers after a fake job interview led to a breach

The Register reports that password manager 1Password will stop using Linux devices internally after a bogus job interview led to a breach of its systems. Fake interviews that trick people into running malicious files are a growing tactic, so be wary of any 'take-home task' that asks you to download and run something.

Source: [The Register ↗](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662)

### For Arabic transcription, the language of your instructions matters

NVIDIA tested its Nemotron 3.5 Transcribe speech-to-text model on Arabic and asked a simple question: if you tell the model 'use Arabic script only', does it matter whether you write that instruction in English or in Arabic? The answer is yes, which is useful to know if you transcribe interviews, lectures or meetings in more than one language.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)

### A new software licence tries to keep code away from Claude

A licence called 'MIT + NO CLAUDE' (MITNC-1.0) appeared on GitHub, adding a Claude-specific restriction to the widely used MIT open-source licence. It is one more sign of developers trying to control how AI tools use their work, a debate that also matters to writers, artists and anyone publishing content online.

Source: [GitHub ↗](https://github.com/the-shop/mitnc)

---
## Under the Hood

### Molmo 3's pointing and segmentation come to vLLM

**What happened**
The Allen Institute for AI added support for Molmo 3's segmentation and text-free pointing to vLLM, a popular open-source engine for running AI models at scale. Molmo 3, an update to the Molmo 2 vision-language model, uses dedicated attention-based 'heads' to point at objects and draw masks around them in images, rather than describing their positions in text.

**Why it matters**
Point-and-mask output is what robotics, image editing and document tools actually need. Getting it into vLLM means teams can serve these features with the same infrastructure they already use for text models, instead of custom code.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/allenai/molmo3-vllm)

---
**Fun fact:** A misspelled inscription on a 1,000-year-old sword suggests Vikings bought designer knockoffs too.

*Daily tech digest for curious professionals. AI news that affects your work.*