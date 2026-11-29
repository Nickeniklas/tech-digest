# Daily Tech Digest — Sunday, November 29 2026

> AI model files on Hugging Face turned out to hide malware that reached about 2,400 people, a reminder that "download a model" can carry the same risks as "download a program."

---
## AI model files with hidden malware on Hugging Face reached 2,400 victims

**What happened**
A security write-up reports that GGUF files — a common format for AI models you run on your own computer — were uploaded to Hugging Face, the biggest public library of AI models, with malware hidden inside. According to the report, they reached about 2,400 victims.

**What this means**
If you or your team download open models to run locally, treat them like any other software from the internet: stick to well-known publishers and check before you install. IT and security teams should add model files to the list of things they vet.

Source: [Malspark ↗](https://malspark.com/blog/malicious-gguf-models-hugging-face/)

---
## Quick Hits

### Gmail's "Send as" feature ends in January 2027

Gmail's "Send as" option, which lets you send mail from another address (such as a custom domain) inside your Gmail inbox, is ending in January 2027, according to a new write-up. If you run a small business or side project email through Gmail this way, now is the time to plan a replacement.

Source: [emailfa.st ↗](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing)

### Audible removes the download option for audiobooks you bought

Audible has removed the option to download audiobooks you have purchased, according to a consumer rights wiki entry. It is another example of how "buying" digital media often means renting access on the seller's terms.

Source: [Consumer Rights Wiki ↗](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks)

### More than half of WordPress sites will run outdated PHP by January

An analysis finds that over 50% of WordPress sites run a version of PHP, the language WordPress is built on, that will be out of support by January. Unsupported versions stop getting security fixes — if your company or client site runs on WordPress, ask whoever hosts it which version you're on.

Source: [Adam Greenough ↗](https://adamgreenough.net/blog/wordpress-php-versions/)

### Does how you frame a task change how Claude Code behaves?

A preliminary study looks at whether the way a task is described changes how Claude Code, Anthropic's AI coding assistant, goes about the work. It's an early look, but a useful reminder that how you phrase a request to an AI tool can shape what you get back.

Source: [Xinya Du ↗](https://xinyadu.github.io/blog/claude-code-sabotage.html)

---
## Under the Hood

### Running a 180-billion-parameter model on 32 GB of RAM

**What happened**
Hugging Face shows how to run a 180-billion-parameter mixture-of-experts (MoE) model — a design where only a few specialist sub-networks are active for each word — on a machine with 32 GB of RAM, by streaming the needed experts in from storage instead of holding them all in memory, using the Transformers library.

**Why it matters**
Models this size normally need far more memory than a typical workstation has. Expert streaming trades speed for reach, letting developers and researchers experiment with very large open models on ordinary hardware.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/moe-expert-streaming)

### Choosing the next safe step when modernizing old software

**What happened**
GitHub published a method for assessing a legacy application, picking one bounded modernization step at a time, and packaging that method as a GitHub Copilot agent skill so the AI assistant can repeat it.

**Why it matters**
Big-bang rewrites of old systems often fail. Breaking modernization into small, checkable steps — and encoding the process so an agent follows it consistently — is a practical pattern for teams maintaining older codebases.

Source: [GitHub Blog ↗](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/)

---
**Fun fact:** Someone built a tiny, live replica of San Francisco's airport you can watch in your browser.

*Daily tech digest for curious professionals. AI news that affects your work.*