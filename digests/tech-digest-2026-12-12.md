# Daily Tech Digest — Saturday, December 12 2026

> OpenAI's new GPT-6.3 Astra lands within a point of Anthropic's top model on one independent ranking, at roughly a quarter of the cost per task.

---
## OpenAI releases GPT-6.3 Astra, close to the top at a lower price

**What happened**
OpenAI launched GPT-6.3 Astra, its newest AI model. Independent testers at Artificial Analysis rank it second overall on their intelligence index, one point behind Claude Fable 5.2, while costing about four times less per task.

**What this means**
The gap between the very best AI and much cheaper options keeps shrinking. If your team pays for AI by usage — drafting, research, customer replies — near-top quality is getting more affordable, so it's worth checking which model your tools actually use.

Source: [Artificial Analysis ↗](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

---
## Quick Hits

### Google puts TensorFlow into maintenance mode

Google says TensorFlow, its once-dominant toolkit for building AI, is entering maintenance mode: it will be kept working, but no longer actively developed. If a vendor or in-house team built your AI tools on it, expect questions about migrating to newer frameworks.

Source: [Google Developers Blog ↗](https://developers.googleblog.com/whats-new-in-tensorflow-222/)

### A user says Claude stopped helping over suspected Kindle DRM removal

A widely shared post describes Claude suspecting the user was removing copy protection from Kindle books they own, and refusing to continue. It's one person's account, but it shows how AI assistants can halt a task when it looks close to a legal grey area — something to keep in mind if you rely on them for file conversions.

Source: [X post ↗](https://twitter.com/jcenters/status/2131159012800626885)

### PostHog explains an attack on its systems

PostHog, a popular website analytics company, published an account of an attack against it and the steps it's taking in response. If your company uses PostHog to track visitors on its site or app, it's worth reading and checking whether you need to act.

Source: [PostHog ↗](https://posthog.com/blog/posthog-attack-dec-2026)

### Portable Markdown pitches itself as a PDF alternative

Portable Markdown is a new document format proposed as a lighter alternative to PDF, built on Markdown — the simple text formatting used in many note-taking apps. Plain-text documents are easier for both people and AI tools to read, search and edit than PDFs.

Source: [Portable Markdown ↗](https://portablemarkdown.com)

---
## Under the Hood

### NVIDIA publishes the training data behind its Nemotron models

**What happened**
NVIDIA released the training data behind its Nemotron 3 and 3.5 open models on Hugging Face, along with an explanation of how the datasets were built and where to find them.

**Why it matters**
Most companies release model weights but keep their training data private. Open data lets researchers check what a model learned from, reproduce results, and build their own models on a known foundation — useful for anyone who needs to audit an AI system's origins.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)

### hf-s3ream copies petabytes from Amazon S3 to Hugging Face

**What happened**
Hugging Face introduced hf-s3ream, a tool that copies data from an Amazon S3 bucket into a Hugging Face Storage Bucket. You can start it from a terminal or a web page; the copy runs on HF Jobs, billed by the minute, with many jobs sharing the work so data moves quickly from cloud to cloud.

**Why it matters**
Moving very large datasets between cloud providers is slow and often expensive. A streaming, parallel copy that runs cloud-to-cloud makes it more practical for teams to move training data to where their models live.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/hf-s3ream)

---
**Fun fact:** TensorFlow, once the default way to build AI, is now in maintenance mode, over a decade after its 2015 launch.

*Daily tech digest for curious professionals. AI news that affects your work.*