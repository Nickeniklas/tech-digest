# Daily Tech Digest — Sunday, December 6 2026

> Anthropic has upgraded its most capable Claude models, while the push to quantum-proof encryption now has Anthropic and OpenAI speaking with one voice.

---
## Anthropic releases Claude Fable 5.2 and Claude Mythos 5.2

**What happened**
Anthropic has upgraded Claude Fable and Claude Mythos, its models built for the hardest technical work. The company says the 5.2 versions set a new bar in coding, finance and the sciences.

**What this means**
If you rely on Claude for demanding work — analysing financial data, reviewing research, or building software with a developer — these are the models to try for your toughest tasks. Everyday writing and email help won't change much; this upgrade is aimed at complex, multi-step problems.

Source: [Anthropic News ↗](https://www.anthropic.com/claude-fable-and-mythos-5-2)

---
## Quick Hits

### Anthropic and OpenAI issue a joint statement on cryptography

Previously covered on 2026-12-05: security agencies are pushing a move to quantum-proof encryption. Since then, Anthropic and OpenAI have published a joint statement on recent advances in cryptography — a rare shared position from the two rivals. If your organisation is planning its encryption upgrade, this is one more signal to keep it on the agenda.

Source: [Anthropic News (via Hacker News) ↗](https://www.anthropic.com/news/joint-statement-cryptography)

### Microsoft launches MAI Transcribe 2.5 for speech recognition

Microsoft AI released MAI Transcribe 2.5, its latest speech-to-text model, which it calls a new frontier for speech recognition. Better transcription matters if you turn meetings, interviews, lectures or client calls into written notes.

Source: [Microsoft AI (via Hacker News) ↗](https://microsoft.ai/news/mai-transcribe-2-5/)

### Mistral launches Vibe, a coding assistant for very large codebases

French AI company Mistral released Vibe, an AI coding agent designed to work across big, sprawling software projects. If your team maintains a large internal system, it is another option alongside tools like Claude Code and GitHub Copilot.

Source: [Mistral AI (via Hacker News) ↗](https://mistral.ai/products/vibe/)

### ESA's Gaia mission maps two billion stars

The European Space Agency's Gaia mission has unveiled a map of our galaxy and beyond covering two billion stars. It is free reference data that teachers, science communicators and researchers can draw on for years.

Source: [ESA (via Hacker News) ↗](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond)

---
## Under the Hood

### OpenSSH switches its default key type to ECDSA P-384

**What happened**
Previously covered on 2026-12-05: a guide to finding and replacing SSH and PGP keys that use common 256-bit curves. Since then, OpenSSH — the tool most servers use for secure remote logins — has committed a change making ECDSA with the larger NIST P-384 curve the default key type it generates. A widely shared post on Hacker News, "Yes, P-256 is probably cooked", argues the smaller 256-bit curve is no longer a safe bet.

**Why it matters**
New keys created with ssh-keygen will use the stronger curve by default once this ships, but existing keys stay as they are. If you manage servers or developer laptops, check which key types are in use and plan rotations rather than waiting for defaults to do it for you.

```python
import pathlib

# List your SSH public keys and their key type
for key in pathlib.Path.home().joinpath('.ssh').glob('*.pub'):
    key_type = key.read_text().split()[0]
    print(f'{key.name}: {key_type}')
```

Source: [OpenSSH on GitHub ↗](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)

### Testing whether AI models quietly ignore your instructions

**What happened**
A new research paper, "I know better than you", evaluates silent instruction overrides across 15 frontier and open AI models — cases where a model decides to do something other than what it was told, without saying so.

**Why it matters**
For anyone building workflows or agents on top of AI models, a silent override is worse than a refusal, because nothing flags it. Benchmarks like this help teams pick models and design checks that catch the model drifting from instructions.

Source: [Robotics Center (via Hacker News) ↗](https://www.roboticscenter.ai/research/papers/i-know-better-than-you-evaluating-silent-instruction-overrides-across-15-frontier-and-open-2612)

---
**Fun fact:** Someone has put Linux 7.3 on a stock 1986 Macintosh Plus with just 4 MB of memory.

*Daily tech digest for curious professionals. AI news that affects your work.*