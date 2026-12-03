# Daily Tech Digest — Thursday, December 3 2026

> The NSA now says the switch to encryption built to withstand future quantum computers should start immediately — and big names in tech are lining up behind it.

---
## NSA urges an immediate move to quantum-proof encryption

**What happened**
Previously covered on 2026-12-01: an Anthropic paper probed the maths behind 'quantum-proof' encryption, and experts said it still holds. Since then, the US National Security Agency has advised an immediate transition to post-quantum cryptography — encryption designed to stay secure even against future quantum computers — and OpenAI published a joint statement backing the same shift.

**What this means**
The data you send today could be stored now and cracked later, which is why the timeline is moving up. If your organisation handles long-lived sensitive records — legal files, health data, client contracts — it is a good moment to ask your IT team or vendors when their tools will make the switch.

Source: [NSA ↗](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

---
## Quick Hits

### MolmoWeb 2: open AI agents that browse the web for you

AllenAI released MolmoWeb 2, a family of AI agents that look at web pages and work through long, multi-step browsing tasks on their own. Because they are open, developers can use them as a starting point for building their own agents rather than relying on a closed product.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/allenai/molmoweb2)

### Anthropic maps out possible economic futures with AI

Anthropic published a set of scenarios for how AI could reshape the economy — from unprecedented growth to widespread unemployment, or neither. It starts from an honest admission: nobody knows yet, so the piece focuses on what signs would tell us which path we are on.

Source: [Anthropic ↗](https://www.anthropic.com/institute/econ-scenarios)

### Nvidia and SpaceX plan to put data centres in space

Nvidia is partnering with SpaceX to launch data centres into orbit, according to The Next Platform. It is a sign of how hard AI companies are searching for new places to get computing power and electricity.

Source: [The Next Platform ↗](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)

### GameMaker adopts Godot's rules for AI-written contributions

GameMaker, a popular tool for making video games, has adopted the same policy on AI-generated contributions as Godot, another game engine. The aim is consistency, so people contributing to both projects face one set of rules rather than two.

Source: [GameMaker ↗](https://gamemaker.io/en/blog/gamemaker-ai-contributions)

---
## Under the Hood

### Voice Code Bench: testing whether speech AI gets the details exactly right

**What happened**
Hugging Face added Voice Code Bench to its Open ASR Leaderboard, which ranks speech-to-text systems. The usual score, Word Error Rate, treats every word as equal — but for email addresses, account numbers, URLs, dates, dollar amounts and file paths, one wrong character breaks whatever system uses the transcript next.

**Why it matters**
If you build voice agents or dictation tools, a model with a good overall error rate can still mangle the exact details your workflow depends on. This benchmark measures that directly, so you can choose models on the errors that actually cost you.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/voice-code-bench)

### DeepMind uses AI agents and formal proofs to find faster quantum algorithms

**What happened**
Google DeepMind described a system where AI agents search for faster quantum algorithms, and formal verification — machine-checked mathematical proof — confirms that each result is actually correct.

**Why it matters**
Pairing an AI that proposes ideas with a checker that proves them is a pattern that removes the need to trust the AI's word. It is the same pairing showing up across maths and science research, and it lands in a week when quantum computing's threat to encryption is front-page news.

Source: [Google DeepMind ↗](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)

---
**Fun fact:** npm, the main library of JavaScript code, passed one trillion downloads in a single month this September.

*Daily tech digest for curious professionals. AI news that affects your work.*