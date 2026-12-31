# Daily Tech Digest — Thursday, December 31 2026

> Elon Musk's SpaceX used a rival company's AI to train its Grok chatbot, the New York Times reports.

---
## SpaceX used Anthropic's AI to train Grok, the New York Times reports

**What happened**
SpaceX used AI from Anthropic, the company behind Claude, to help train Grok, its own competing chatbot, according to the New York Times. Training is the stage where a model learns from examples, and those examples can include text written by another AI.

**What this means**
The AI tools you choose between may be less independent of each other than their branding suggests. If you compare or buy AI tools for your team, or review the contracts, it's worth asking vendors what their models were trained on.

Source: [The New York Times ↗](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)

---
## Quick Hits

### A card skimmer hid inside an invisible one-pixel image

Security researcher Scott Helme posted about a card skimmer, code that steals payment details, hidden in a website icon as an invisible one-pixel image. You can't spot this kind of trick by looking at a page. If you run an online shop, it's a good reason to ask who checks the code on your site.

Source: [Scott Helme on X ↗](https://twitter.com/Scott_Helme/status/2138230239595503641)

### The Ladybird browser arrives on Windows

Ladybird, a web browser built from scratch instead of on Google's Chrome technology, now has an early test version for Windows. Most popular browsers share the same underlying engine, so a new one adds real choice. It's an alpha, so keep your current browser for everyday work.

Source: [Ladybird ↗](https://ladybird.org/posts/windows-alpha/)

### IBM ends US visa sponsorship for most consulting jobs

IBM is ending US visa sponsorship for most positions in its consulting division, Law Commentary reports. That affects foreign professionals who need an employer's backing to work in the country. If you recruit or advise international staff, this is one to read in full.

Source: [Law Commentary ↗](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline)

### A visual guide to how AI chatbots work

A new illustrated guide by Jonathan Huang sets out to explain large language models, the technology behind tools like ChatGPT and Claude, in an intuitive way. It could be a useful starting point if you teach, train colleagues, or just want to know what's going on behind the chat box.

Source: [Jonathan Huang ↗](https://www.jonathanlhuang.com/llms/)

---
## Under the Hood

### Liquid AI makes its small models up to 4.5x faster on laptops and phones

**What happened**
Liquid AI released two 'drafter' models for its LFM3 family: one for the text model LFM3-1.7B and one for LFM3-VL-2B, which also handles images. They use speculative decoding: a small helper model guesses the next few words, and the main model checks those guesses in one go instead of writing word by word. The drafters are tuned for the 4-bit versions of LFM3, compressed copies that fit on everyday devices.

**Why it matters**
Speed is one of the main limits on running AI on your own device, where your data doesn't have to go to a cloud service. The 4.5x figure is Liquid AI's own best case, so expect smaller gains in some uses. This is for developers building apps that run AI locally.

Source: [Hugging Face / Liquid AI ↗](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)

### Nvidia shows a small robot you can direct with a prompt

**What happened**
Nvidia's robot simulator, Isaac Sim, now supports the native controls of a robot called Microduck, so you can build and test its apps in a virtual world first. A guide shows how to add an AI agent that understands the scene, navigates it and answers questions about it. The agent uses Nvidia's Cosmos and Nemotron 3.5 Bolt models on a Jetson Orin Nano, a small computer made for robots and devices.

**Why it matters**
The simulated robot and the physical one use the same application interface, so work done in simulation should carry over with fewer changes. That lets students, hobbyists and robotics teams try ideas without risking hardware.

Source: [Hugging Face / Nvidia ↗](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)

---
**Fun fact:** Someone got Windows NT, Microsoft's 1990s operating system for businesses, running on a PlayStation 2.

*Daily tech digest for curious professionals. AI news that affects your work.*