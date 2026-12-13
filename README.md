### Hi, I'm Sean 👋

**I build AI agents that ship work you can trust — and the infrastructure that runs them in production.**

Most AI demos stop at "the model wrote some code". My projects go one step further: an agent does the work in a sandbox, then an automated check verifies the result (real browser, rendered documents, video frames) before anyone sees it. I measure everything, and every optimisation comes with before/after numbers.

`TypeScript` · `Node.js` · `Python` · `Kubernetes (k3s)` · `RabbitMQ` · `MySQL` · `Redis` · `Docker` · `LLM agents & tool use` · `Playwright / headless Chrome` · `CI/CD with GitHub Actions`

---

### 🚀 Featured projects

| Project | What it is | Highlights |
|---|---|---|
| **[fcloud](https://github.com/seaninai/fcloud)** | A conversational AI platform: describe a website, deck, document, spreadsheet or video, and an agent builds it in an isolated sandbox, then FinalCheck verifies it before delivery. | Runs in production on k3s with RabbitMQ, MySQL, Redis and per-task sandboxes · desktop + mobile browser checks, LibreOffice rendering, video frame checks · [bilingual engineering log](https://github.com/seaninai/fcloud/blob/main/docs/OPTIMIZATION-NOTES.en.md) with 13 measured optimisations |
| **[FinalCheck](https://github.com/seaninai/finalcheck)** | A pre-flight check for AI-written code: security, privacy, supply chain & licences, maintainability, robustness, performance and more, with `file:line` evidence in plain language. | 11 dimensions · 2,600+ tests · desktop app |
| **[seanswarm](https://github.com/seaninai/multiagents-workflow)** | A multi-agent workflow pack for Claude Code, Codex and Cursor: research fan-out with evidence rules, independent code review and visual acceptance gates. | No runtime, no framework: skills, role templates and mechanical gates |
| **[video-watch](https://github.com/seaninai/video-watch)** | Lets an AI agent actually "watch" Bilibili / YouTube videos and return a digest with clickable timestamps. | Subtitles first, local GPU speech recognition as a fallback, no API keys |
| **[jev-triage](https://github.com/seaninai/jev-triage)** | Millisecond-class test-failure triage for coding agents: `RETRY` / `FIX_CODE` / `FIX_ENV`. | 16/16 correct on real pytest/vitest logs, ~48× cheaper than asking an LLM |

---

### 📈 Production engineering, with numbers

From the [fcloud engineering log](https://github.com/seaninai/fcloud/blob/main/docs/OPTIMIZATION-NOTES.en.md). Each entry follows symptom → investigation → root cause → fix → measured result.

| Problem | What I did | Result |
|---|---|---|
| The model API capped concurrency and rejected bursts of requests | Built a Redis-backed distributed queue that mirrors the gateway's real slot accounting, including a hold after each call | Rejections in a sustained load test: **304 → 0**, at about the same throughput |
| Concurrent tasks failed under load | Profiled memory per second, added a memory-weighted token gate, then right-sized Kubernetes requests and quotas | **20/20** concurrent tasks succeed (**11/20** without the model queue) |
| Rendering video preview frames used too much memory | Replaced per-frame rendering with one bundle and one browser session | Peak memory **1,078 → 456 MiB**, time **111 → 47 s** |
| Letting the agent see images slowed website tasks by over 50% | Ran 5 rounds of the same 14 real tasks, compared outputs pair by pair, reproduced a screenshot false positive locally | Kept the useful part (a single visual check at delivery). Median website task **836 → 596 s**; the agent's unnecessary image views **59 → 0** |

---

### 🛠 How I work

- **Measure before optimising.** Monitoring first, then profiling, then the change, then the same real workload again.
- **Verify, don't trust.** Every deliverable is checked by a program — and, where it matters, by a model acting as a conservative reviewer.
- **Write it down.** Design decisions and incidents go into bilingual (English / Chinese) notes that someone else can pick up.

💬 English · 中文
