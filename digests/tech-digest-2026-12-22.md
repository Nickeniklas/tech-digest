# Daily Tech Digest — Tuesday, December 22 2026

> Anthropic released two smarter Claude models today, and early users are already arguing about what the new safety limits will and won't let them do.

---
## Anthropic launches Claude Opus 5.6 and Sonnet 5.6

**What happened**
Anthropic released two new Claude models: Opus 5.6 for complex coding, knowledge work and interactive documents, and Sonnet 5.6 for everyday reports, reviews and bug fixes. The company says both are much more capable and come with stronger safeguards in high-risk areas.

**What this means**
If you use Claude for drafting reports, reviewing documents or analysis, you should notice better quality without changing how you work. Some early users on Hacker News say the new safeguards occasionally block legitimate research, such as mathematics or family-tree questions, so expect some friction if your work touches sensitive-sounding topics.

Source: [Anthropic ↗](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

---
## Quick Hits

### 4,000 fake AI agent 'skills' spread password-stealing malware

Security firm JFrog found about 4,000 malicious add-ons, called skills, on the skills.sh directory that install software on Windows PCs to steal stored passwords and data. Skills are small add-ons that give AI assistants new abilities. Only install them from sources you trust, and check with your IT team first.

Source: [JFrog Security Research ↗](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

### How Claude helps turn handwritten Ebola counts into reports

Anthropic published a feature on the Ebola response in the eastern Democratic Republic of the Congo, where health workers text daily notes about fevers, recoveries and deaths over WhatsApp. Those notes feed the situation reports responders rely on, and the piece shows how AI helps turn scattered messages into usable data.

Source: [Anthropic ↗](https://www.anthropic.com/features/ebola-response)

### Google's Antigravity coding agent comes to phones

Google brought Antigravity, its AI tool that writes and runs code for you, to Android and iOS. You can now start or check on AI coding tasks from your phone instead of waiting until you're back at a computer.

Source: [Google Antigravity Blog ↗](https://antigravity.google/blog/antigravity-mobile/)

### OpenAI says GPT-Ada helped physicists on decades-old problems

OpenAI says its GPT-Ada model helped physicists make progress on problems that had been open for decades. It is another sign that AI is moving from answering questions to helping with original research.

Source: [OpenAI ↗](https://openai.com/index/gpt-ada-physics/)

---
## Under the Hood

### Liquid AI makes its small LFM3 models up to 4.5x faster on laptops and phones

**What happened**
Liquid AI released DFlash2 'drafter' models for LFM3-1.7B and the image-capable LFM3-VL-2B. They use speculative decoding: a tiny model quickly guesses the next few words, and the main model checks them in one pass instead of writing word by word. The drafters are tuned for the 4-bit compressed versions of LFM3, which is how most people run them on edge devices.

**Why it matters**
Running AI directly on a laptop or phone keeps your data on the device and avoids cloud costs, but it is often slow. Up to 4.5x faster generation makes local assistants far more practical for developers building private, offline apps.

Source: [Hugging Face Blog (Liquid AI) ↗](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)

---
**Fun fact:** A small AI model in today's news can speak text out loud 600 times faster than real time, and fits in 0.7 MB.

*Daily tech digest for curious professionals. AI news that affects your work.*