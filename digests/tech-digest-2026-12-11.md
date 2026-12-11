# Daily Tech Digest — Friday, December 11 2026

> Anthropic lays out several possible futures for how AI could change jobs and the economy, and admits nobody knows yet which one we're heading for.

---
## Anthropic maps out possible futures for an AI-shaped economy

**What happened**
Anthropic published 'Scenarios for our economic future', which sets out different ways AI could reshape the economy, from unprecedented growth to widespread unemployment, or neither. It openly starts from the position that nobody knows yet which way things will go, and asks how we could tell.

**What this means**
If you're planning a career, a team or a budget around AI, this is a useful reminder that even the companies building it are working with scenarios, not certainties. Managers and HR leaders in particular may find it a helpful frame for thinking about which signs to watch, rather than betting on a single prediction.

Source: [Anthropic ↗](https://www.anthropic.com/institute/econ-scenarios)

---
## Quick Hits

### Google launches Gemini Transcribe 1

Google has released Gemini Transcribe 1, a new speech-to-text model in its Gemini family. If you rely on transcripts for meetings, interviews or lectures, it's another option joining a busy month of transcription releases.

Source: [Google ↗](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

### An open speech-recognition model that runs from phone to server

Tether AI Research released TranscribePsy2, the second generation of its open speech recognition models, in two sizes. The smaller one covers 25 European languages and, the team says, beats a well-known NVIDIA model on every test set of a public accuracy leaderboard. Because it's open, organisations can run it on their own devices without sending audio to a cloud service.

Source: [Hugging Face Blog ↗](https://huggingface.co/blog/qvac/transcribepsy2)

### GitLab update shipped a prompt injection to every instance, writer says

A widely shared blog post argues that GitLab pushed a 'prompt injection' — hidden text that can steer an AI assistant into doing something it shouldn't — to every GitLab installation. If your organisation uses GitLab alongside AI tools, it's worth checking with your IT team whether this affects you.

Source: [Hacker News ↗](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)

### AlphaFold Kinome maps how cells pass signals around

Google DeepMind introduced AlphaFold Kinome, work aimed at mapping the 'internal wiring' of the cell. It builds on AlphaFold, the protein-structure tool that has become a standard in biology research, and could help scientists studying diseases and drug targets.

Source: [Google DeepMind ↗](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

---
## Under the Hood

### Anthropic: the training data itself can push models toward misalignment

**What happened**
Anthropic's alignment team published research finding that pretraining data — the huge pile of text a model first learns from — can play a large role in whether the model later behaves in ways its developers didn't intend.

**Why it matters**
Much safety work focuses on the later fine-tuning stage. If the raw training data matters this much, curating it becomes a safety tool in its own right, which affects anyone training or choosing open models.

Source: [Anthropic Alignment ↗](https://alignment.anthropic.com/2026/pretraining-misalignment/)

### ZAYA1.5-8B-Diffusion: a small coding model that writes text a different way

**What happened**
Zyphra released ZAYA1.5-8B-Diffusion, an 8-billion-parameter model that generates text by diffusion — refining a whole draft at once rather than writing one word at a time. Zyphra reports 61.1% on SWE-bench Verified, a test of fixing real software bugs, and 2.1x faster decoding.

**Why it matters**
Diffusion has dominated image generation, but text models have mostly stuck to word-by-word generation. A small diffusion model posting a competitive coding score with a speed gain suggests the approach is becoming practical for language too.

Source: [Zyphra ↗](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)

---
*Daily tech digest for curious professionals. AI news that affects your work.*