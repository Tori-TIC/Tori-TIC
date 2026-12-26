<img src="assets/banner.jpg" alt="AI systems built for production. Agent platforms, data security, market research and local AI. By TIC." width="100%">

We design, build and run AI systems that do real work under real limits: agent platforms, the security around them, and the products on top. One small studio, from the database to the interface.

**[Engineering deep dives](ENGINEERING.md)** · **[Live product](https://own.ticassociation.com/?via=f11)** · **[How our automation runs](HOW_IT_RUNS.md)** · **[Work with us](#work-with-us)**

## What we have built

| System | The hard problem it solves |
|---|---|
| **[EGO x REST](ENGINEERING.md#1-ego-x-rest-a-multi-tenant-agent-platform)**<br>multi-tenant agent platform, live | Publish exactly what a person approved, once, even when the network fails |
| **[Control plane](CONTROL_PLANE.md)**<br>79 scheduled jobs, several AI models | Prove an agent's work without trusting its answer |
| **[Market engine](ENGINEERING.md#3-the-market-engine-behind-layer-0)**<br>regime detection and risk | A backtest that tells the truth |
| **[Local AI](ENGINEERING.md#4-local-ai-on-one-12-gb-graphics-card)**<br>language, voice, image and video | Large models on one 12 GB graphics card |

## EGO x REST

<a href="https://own.ticassociation.com/?via=f11"><img src="assets/ego-x-rest.jpg" alt="EGO x REST: give them a goal, your minions do the work, you teach them what good looks like" width="100%"></a>

A crew of agents drafts and checks work toward your goal, and nothing goes public without your yes.

```mermaid
flowchart TD
  A[Agent drafts] --> B[Person approves]
  B --> C[Claim a unique key]
  C --> D[Check the kill switch]
  D --> E[Publish]
  E --> F[Read the post back]
  F --> G[(Receipt)]
```

- **Isolated tenants:** Row Level Security, tested by attacking it as a second user
- **Encrypted credentials:** AES-256-GCM, never sent back to the browser
- **Append-only ledgers:** even the server's own key cannot rewrite them
- **More than 450 automated tests**, with the real migrations run in PostgreSQL

**[Full design](EGO_X_REST.md)** · **[Try it](https://own.ticassociation.com/?via=f11)**

## The studio in numbers

| | |
|---:|---|
| **79** | scheduled jobs switched on |
| **60** | jobs run in one day |
| **155** | pull requests merged |
| **300+** | automated test files |

<sub>Read from the running system on 26 December 2026.</sub>

## Open source

| Tool | What it does for you |
|---|---|
| **[agent-spend-cap](https://github.com/Tori-TIC/agent-spend-cap)** | Stops an AI agent before it runs up a bill |
| **[agent-receipts](https://github.com/Tori-TIC/agent-receipts)** | Shows what an agent did and who approved it |
| **[supabase-rls-audit](https://github.com/Tori-TIC/supabase-rls-audit)** | Finds the rows in a Supabase project that strangers can reach |
| **[verbatim](https://github.com/Tori-TIC/verbatim)** | Refuses to print an image that changed your words |

**Contributing, or sending your AI?** Each tool has an `AGENTS.md` with the test command and the rules. Start with the [open tasks marked `agent-ready`](https://github.com/search?q=user%3ATori-TIC+label%3Aagent-ready+state%3Aopen&type=issues).

## Stack

| | |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL, PowerShell |
| **AI** | Claude, Codex, Gemini, Grok, Ollama, ComfyUI, tool use, evaluation |
| **Data and security** | PostgreSQL, Row Level Security, Supabase, OAuth, AES-GCM, append-only ledgers |
| **Platform** | Vercel, Stripe, GitHub Actions, FastAPI, Playwright, FFmpeg |

## Work with us

Hiring, or need a system like these? **hello@ticassociation.com**
