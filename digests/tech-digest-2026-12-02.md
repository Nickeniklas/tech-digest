# Daily Tech Digest — Wednesday, December 2 2026

> Amazon has released its own AI model for anyone to download and run, adding another big name to the growing pool of free-to-use AI.

---
## Amazon releases Ergo, an open AI model built to be fast and cheap

**What happened**
Amazon has launched Amazon Ergo, an open-weights AI model — meaning the model itself is published so companies can download it and run it on their own systems. Amazon pitches it as fast and cost-effective rather than as the most powerful model available.

**What this means**
More capable open models mean more choice and lower prices for the AI tools you use at work, and give organisations that handle sensitive information — law firms, schools, hospitals — another option they can run in-house instead of sending data to an outside provider.

Source: [Amazon ↗](https://www.aboutamazon.com/amazon-ergo)

---
## Quick Hits

### DR Tulu 2: an open AI research assistant anyone can inspect

AllenAI released DR Tulu 2, a 'deep research' agent — the kind of AI that searches many sources and writes up a report for you. Unlike most such tools, it is fully open, along with the framework used to build the practice environments it was trained in. That makes it easier for universities and organisations to check how it works before trusting its answers.

Source: [Hugging Face Blog (AllenAI) ↗](https://huggingface.co/blog/allenai/dr-tulu2)

### Google DeepMind's CellGemma predicts how cells respond, to speed up cancer research

Google DeepMind introduced CellGemma, an AI model that predicts how cells will respond, aimed at helping cancer researchers decide which experiments are worth running. If it holds up, it could cut time spent on dead-end lab work.

Source: [Google ↗](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

### Why taking a break can make your AI bill bigger

A cost analysis compares how long Claude and GPT keep a conversation's earlier text 'cached' — stored so it is cheaper to reuse. Claude's default cache lasts 5 minutes versus 30 for GPT, so pausing mid-task can mean paying full price again when you return. If your team pays for AI by usage, how people work affects the bill.

Source: [Requesty ↗](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

### Diagrams drawn with code beat AI-generated pictures for explaining things

Simon Willison argues that asking an AI to draw an illustration by writing code produces more useful results than asking an image model for a picture. Code-built diagrams get labels and details right and can be edited — handy if you make slides, lesson materials or reports.

Source: [Simon Willison ↗](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

---
## Under the Hood

### IBM improves an AI agent without changing the model

**What happened**
IBM Research tested CUGA, its open-source agent, on the VAKRA benchmark using the GPT-OSS-120B model. Instead of swapping in a better model, they tuned the 'harness' — the surrounding software that decides which tools the agent picks, how it runs multi-step tasks and how it writes its answers.

**Why it matters**
It's a reminder that agent quality depends heavily on configuration, not just the model. For teams building agents, harness tuning can be a cheaper lever than paying for a bigger model.

Source: [Hugging Face Blog (IBM Research) ↗](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra)

### Ty 1.0: a fast type checker for Python reaches its first stable release

**What happened**
Astral, the team behind popular Python tools, released Ty 1.0, a fast type checker and language server. A type checker reads your code and flags mistakes — like passing text where a number is expected — before you run it.

**Why it matters**
A stable 1.0 signals it's ready for everyday use in editors and build pipelines. Fast checks also matter for AI coding assistants, which can use them to catch their own errors quickly.

```python
def total_price(price: float, qty: int) -> float:
    return price * qty

# A type checker flags this line before you run it:
# "10" is text, not a number
total_price("10", 3)
```

Source: [Astral ↗](https://astral.sh/blog/ty-1.0)

---
**Fun fact:** Millions of video game players helped UC San Diego researchers identify bacteria linked to inflammatory bowel disease.

*Daily tech digest for curious professionals. AI news that affects your work.*