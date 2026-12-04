<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=150&section=header&text=Om%20Anand&fontSize=50&fontColor=ffffff&fontAlignY=40&desc=I%20build%20AI%20systems%20and%20check%20that%20they%20work&descAlignY=64&descSize=16" width="100%"/>

<p align="center">
  <a href="https://omanand0.in">omanand0.in</a> ·
  <a href="https://linkedin.com/in/omanand10">LinkedIn</a> ·
  <a href="mailto:om.d3v.21@gmail.com">om.d3v.21@gmail.com</a> ·
  <a href="https://youtube.com/@Om-Anand">YouTube</a>
</p>

AI Engineer Intern at **BrainChain Labs**, final-year B.Tech CSE. I build agents, RAG systems and voice AI in Python, and I don't trust anything I build until it's been checked against a baseline, a reference result or a test suite.

Looking for AI / software engineering internships that turn full-time. Open to relocate.

---

### By the numbers

| | |
|:--|:--|
| **20 s → 6 s** | response time I cut in a medical RAG assistant by bounding the context window and gating retrieval |
| **2.05 → 0.91** | sedan drag error after my CI validation suite caught a wall-model bug in my GPU fluid solver |
| **0.173 vs 0.166** | my solver's Strouhal number vs the published reference for flow past a cylinder |
| **19** | end-to-end tests guarding the connector layer in Atlas (ownership, idempotency, webhook signatures) |
| **1 merged PR** | in BitChord, a YouTube Music client, shipped to every user in v1.9 |
| **~300K / ~100K** | Instagram / YouTube impressions on the AI short-form video I produce at BrainChain |

---

### Proof: things I've built

| Project | What it does | Proof |
|:--|:--|:--|
| **[Windtunnel](https://windtunnel-vis.vercel.app/)** | Real-time lattice Boltzmann CFD on the GPU, in the browser (WebGPU / WGSL). Drop in any 3D car and watch the air move. | [Live demo](https://windtunnel-vis.vercel.app/) · validated in CI against cylinder, sphere and Ahmed body references · [code](https://github.com/Om-anand-0/windtunnel_vis) |
| **[context-asr](https://pypi.org/project/context-asr/)** | Speech-to-text that notices the topic. Mention "Game of Thrones" and *Daenerys Targaryen* stops coming out as "to Ennery's". | `pip install context-asr` · Earnings-21 harness with no-context and oracle baselines, scored on term recall and WER |
| **[Analytics Q&A Agent](https://github.com/Om-anand-0/PocketToon_Assignment)** | Ask a database a question in Slack, get a table, chart or cohort grid back. | One structured LLM call + 0.75 confidence gate · SQLGlot AST guardrails (read-only, whitelisted tables) · self-correcting retry loop · 3 test suites |
| **ARIA + Atlas** | My voice-first chief of staff: speak a note, Claude files it, get a daily brief by voice. The same stack runs a client's 4-agent system. | NestJS · Vapi + ElevenLabs · GitHub (OAuth + HMAC webhooks), Calendar, YouTube and Vercel connectors · 19 e2e tests |
| **Swasth AI** | Medical RAG assistant on local models that answers only from retrieved sources and asks consent before using tools. | FastAPI · Ollama · Qdrant · streams over SSE · 20 s → 6 s |
| **[Thumbnail Brain Test](https://github.com/Om-anand-0/Thumbnail-Brain-Test)** | Predicts which YouTube thumbnail people look at first, inside a rendered home feed. | Saliency model + face detection in ~100 ms · scored against real YouTube Test & Compare winners |
| **BitChord sleep timer** | Replaced fixed presets with any duration from 5 min to 12 h. | Merged PR #1134 · live in v1.9 |

---

### Building right now

- **ARIA as my second brain.** Turning my chief-of-staff stack into one command center for my projects, content and job hunt, with capture from voice, Telegram and WhatsApp, running in Docker on AWS.
- **Lyrics styles for BitChord.** A full-screen mode where every word of a song becomes a glowing node in a graph, already synced on my phone. Eight more animated styles are next.
- **Last Bench.** GATE CS prep notes with a co-founder: payments set up, Operating Systems notes first, promoted with AI-made reels on [@lastbench.gateprep](https://instagram.com/lastbench.gateprep).
- **context-asr benchmark.** Finishing the full 11-call Earnings-21 run so this page can show real term-recall numbers.

---

### Stats

<p align="center">
  <img height="165" src="./profile-summary-card-output/tokyonight/3-stats.svg" />
  <img height="165" src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" />
</p>

<p align="center">
  <a href="https://git-wrapped.com/profiles/Om-anand-0"><img alt="My 2026 GitHub Wrapped" src="https://git-wrapped.com/api/github/wrapped-card?username=Om-anand-0&theme=0" width="600" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Om-anand-0/Om-anand-0/output/github-snake-dark.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/Om-anand-0/Om-anand-0/output/github-snake.svg" />
  </picture>
</p>

<sub>Stack I actually ship with: Python, TypeScript, FastAPI, NestJS, Next.js, PostgreSQL, Qdrant, LangGraph, Instructor, Claude / OpenAI / Gemini APIs, Ollama, Whisper, Docker, WebGPU, FFmpeg.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=110&section=footer" width="100%"/>
