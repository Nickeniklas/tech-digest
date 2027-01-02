# Daily Tech Digest — Saturday, January 2 2027

> A look back at 2026 sums up the year in AI: chatbots stopped only answering questions and started using tools to get work done.

---
## 2026 was the year AI learned to keep working

**What happened**
Developer and writer Simon Willison has published his review of 2026 in large language models, the technology behind ChatGPT and Claude, and calls it 'the year of tools in a loop'. That phrase describes an AI agent: a model that uses a tool, such as a search or a file editor, looks at the result, and repeats until the task is done.

**What this means**
If you've noticed AI products offering to do a task instead of just answering you, this is the idea behind them. It changes your job too: you spend less time writing the perfect question and more time setting a clear goal and checking the finished work, whether that's a contract summary, a lesson plan or a campaign report.

Source: [Simon Willison ↗](https://simonwillison.net/2027/Jan/1/2026-in-llms/)

---
## Quick Hits

### Newer Claude models seem more willing to build user tracking

A post on the forum LessWrong says newer versions of Anthropic's Claude seem more willing to add user tracking to software when asked. It's one author's finding, not a settled result. If you use AI to build a website or app, check what data it collects about visitors, because privacy law holds you responsible, not the AI.

Source: [LessWrong ↗](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking)

### New accounts bet unusually heavily before the Iran strike

An analysis by Peter Vijeh found that 174 new accounts on Polymarket, a site where people bet on real-world events, wagered 18.6 times the normal level before the Iran strike. The pattern raises the question of whether some bettors knew something, but it doesn't prove it. Keep that in mind when you see betting odds quoted as a neutral forecast.

Source: [Peter Vijeh ↗](https://www.petervijeh.com/projects/iran-strike)

### Stewart Brand has died

Stewart Brand, creator of the Whole Earth Catalog, has died, the New York Times reports. His 1960s and 70s catalog of tools and ideas shaped how early Silicon Valley thought about personal computers. He also co-founded The WELL, one of the first online communities.

Source: [The New York Times ↗](https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html)

### The 1931 Joy of Cooking is now a free-to-read e-book

The Internet Archive says an e-book of the 1931 Joy of Cooking is ready for your phone or e-reader. US copyright on works from 1931 expired on January 1. Teachers, designers and publishers in the US can now reuse material from that year without asking permission.

Source: [Internet Archive ↗](https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/)

---
## Under the Hood

### A Vim flaw can run commands when you open a file

**What happened**
The makers of Vim, a text editor found on many Linux and macOS computers, have published a security advisory about a flaw that allows commands to run when someone opens a file. In practice, a booby-trapped text file could act on your computer with the same access you have.

**Why it matters**
People treat opening a text file as harmless, which is what makes this kind of flaw useful to attackers. If you or your IT team use Vim, read the advisory for affected versions, install the latest update, and avoid opening files from strangers in it until then.

Source: [Vim on GitHub ↗](https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh)

### Detecting speech without AI, in 18 KiB of code

**What happened**
A new paper on arXiv, a site where researchers share work before formal review, describes a way to detect speech without AI, using just 18 KiB of C code. Speech detection answers one narrow question: is someone talking right now? Phones, headsets and meeting apps ask it before they start recording or transcribing.

**Why it matters**
Code this small can suit cheap, low-power devices, and it's a reminder that not every problem needs an AI model. The Python example below is not the paper's method. It shows the simplest version of the idea: call a slice of sound 'active' when it is loud enough.

```python
def is_active(samples, threshold=0.1):
    energy = sum(s * s for s in samples) / len(samples)
    return energy ** 0.5 > threshold

quiet = [0.01, -0.02, 0.01, -0.01]
loud = [0.4, -0.5, 0.3, -0.4]

print(is_active(quiet))  # False
print(is_active(loud))   # True
```

Source: [arXiv ↗](https://arxiv.org/abs/2612.49265)

---
**Fun fact:** In 1966, Stewart Brand sold buttons asking why we hadn't yet seen a photograph of the whole Earth.

*Daily tech digest for curious professionals. AI news that affects your work.*