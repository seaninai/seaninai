<p align="center">
  <img src="assets/hero.svg" alt="Hi, I'm Sean — I build cloud platforms for AI agents: cloud on k3s, agent engineering, browser automation, Windows desktop apps." width="100%">
</p>

<p align="center">
  <img src="assets/capabilities.svg" alt="Four core skills: cloud engineering (k3s, queues, sandbox pods, capacity), agent engineering (context, compaction, tools), browser automation (CDP, Playwright, real sessions) and Windows desktop apps (Electron)." width="100%">
</p>

### 🧠 How one agent task runs

The same loop powers [fcloud](https://github.com/seaninai/fcloud): context is assembled per turn, model calls go through a distributed gate, tools run in a sandbox pod, the history is compacted before it overflows, and nothing ships until FinalCheck has verified it.

<p align="center">
  <img src="assets/agent-loop.svg" alt="Request → context assembly → LLM via gate ↔ tools in a sandbox pod; compaction when over threshold; FinalCheck verification; fail goes back as a fix round, pass ships a live URL." width="100%">
</p>

---

### 🚀 Featured projects

| | Project | What it shows |
|---|---|---|
| ☁️ | **[fcloud](https://github.com/seaninai/fcloud)** | A conversational AI platform in production on k3s. Describe a website, deck, document, spreadsheet or video; an agent builds it in an isolated sandbox pod, and FinalCheck verifies it before delivery. Comes with a [bilingual engineering log](https://github.com/seaninai/fcloud/blob/main/docs/OPTIMIZATION-NOTES.en.md) of 13 measured optimisations. |
| 🖥️ | **[FinalCheck](https://github.com/seaninai/finalcheck)** | A Windows desktop app (Electron) that checks AI-written code across 11 dimensions with `file:line` evidence. Built-in agent runtime, restricted-token command sandbox, 2,600+ tests. |
| 🌐 | **[agent-skill-forx](https://github.com/seaninai/agent-skill-forx)** | Lets AI agents operate X through your own logged-in Edge / Chrome over CDP. Ships as an Agent Skill and an MCP server. |
| 🤝 | **[seanswarm](https://github.com/seaninai/multiagents-workflow)** | A multi-agent workflow pack for Claude Code, Codex and Cursor: research fan-out with evidence rules, independent review, visual acceptance gates. |
| 🎬 | **[video-watch](https://github.com/seaninai/video-watch)** | Lets an AI agent "watch" Bilibili / YouTube videos: subtitles first, local GPU speech recognition as a fallback, clickable timestamps. |

---

### 📈 Production engineering, with numbers

From the [fcloud engineering log](https://github.com/seaninai/fcloud/blob/main/docs/OPTIMIZATION-NOTES.en.md). Each entry follows symptom → investigation → root cause → fix → measured result.

| Problem | What I did | Result |
|---|---|---|
| The model API capped concurrency and rejected bursts of requests | Built a Redis-backed distributed queue that mirrors the gateway's real slot accounting, including a hold after each call | Rejections in a sustained load test: **304 → 0**, at about the same throughput |
| Concurrent tasks failed under load | Profiled memory per second, added a memory-weighted token gate, then right-sized Kubernetes requests and quotas | **20/20** concurrent real tasks succeed (**11/20** without the model queue) |
| Rendering video preview frames used too much memory | Replaced per-frame rendering with one bundle and one browser session | Peak memory **1,078 → 456 MiB**, time **111 → 47 s** |
| Letting the agent see images slowed website tasks by over 50% | Ran 5 rounds of the same 14 real tasks, compared outputs pair by pair, reproduced a screenshot false positive locally | Kept one visual check at delivery. Median website task **836 → 596 s**; unnecessary image views **59 → 0** |

---

### 🛠 How I work

- **Measure before optimising.** Monitoring first, then profiling, then the change, then the same real workload again.
- **Verify, don't trust.** Every deliverable is checked by a program and, where it matters, by a model acting as a conservative reviewer.
- **Write it down.** Design decisions and incidents go into bilingual (English / Chinese) notes that someone else can pick up.

`TypeScript` · `Node.js` · `Python` · `Kubernetes (k3s)` · `RabbitMQ` · `MySQL` · `Redis` · `Docker` · `Electron` · `Playwright / CDP` · `GitHub Actions`

💬 English · 中文
