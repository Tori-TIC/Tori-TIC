# Engineering

Four systems we designed and built, and the hardest problem in each one.

1. [EGO x REST: a multi-tenant agent platform](#1-ego-x-rest-a-multi-tenant-agent-platform)
2. [The control plane: many AI agents, one set of limits](#2-the-control-plane-many-ai-agents-one-set-of-limits)
3. [The market engine behind Layer 0](#3-the-market-engine-behind-layer-0)
4. [Local AI on one 12 GB graphics card](#4-local-ai-on-one-12-gb-graphics-card)

## 1. EGO x REST: a multi-tenant agent platform

**[Live](https://own.ticassociation.com/?via=f11)** · `Node.js` `PostgreSQL` `Row Level Security` `Vercel` `Stripe` `OAuth`

Agents draft and check work, a person approves it, and the platform publishes it under that person's name. It holds other people's credentials and speaks for them in public, so a mistake cannot be taken back.

```mermaid
flowchart TD
  A[Agent drafts] --> B{Person approves?}
  B -->|no| A
  B -->|yes| C[Claim a unique key]
  C --> D{Paused?}
  D -->|yes| E[Release the claim]
  D -->|no| F[Publish]
  F --> G[Read the post back]
  G --> H[(Receipt)]
```

**Hard problem: publish once, even when the network fails.** A timeout does not say whether a post went out. Each send first claims a unique key in PostgreSQL, and only the process that wins the claim may publish. If the answer is lost, the claim stays, so the post is never blindly sent again.

| Concern | How it is handled |
|---|---|
| Tenant isolation | Row Level Security on all 17 tables, tested by signing in as a second user and trying to read and change the first user's rows |
| Credentials | AES-256-GCM with a key derived through HKDF, a fresh nonce per secret, and column permissions that keep even the ciphertext from the browser |
| Audit trail | Evidence and money ledgers are append-only, for the server's own key as well |
| Kill switch | Read again right before every send. If its state cannot be read, the answer is "paused" |
| Payments | Webhooks are verified in constant time against a five minute window, and each event is bound to the customer who paid |
| Data rights | Full export and deletion. A test fails when someone adds a table and forgets to cover it |

**Proof:** more than 450 automated tests, with the real migrations running in a PostgreSQL engine.

**[Read the full design](EGO_X_REST.md)**: the life of a post, what happens when each step fails, and why we chose at most once.

## 2. The control plane: many AI agents, one set of limits

`Python` `Node.js` `Windows Job Objects` `Claude` `Codex` `Gemini` `Grok` `Ollama`

Several models build and run the studio side by side, with 79 scheduled jobs.

**Hard problem: an agent that says "done" may be wrong.** So its answer is never the evidence.

- **The exam is set before the work.** Each brief lists what must be true afterwards: a file changed, a pattern present, a command that passes. The checks are saved before the run and graded without a model.
- **Three verdicts.** Pass, fail and unverified. A result nobody could check is never counted as a success.
- **Limits only move one way.** The system may tighten its own limits at any time. Loosening one takes an experiment that won, and code refuses anything else.
- **A winner has to beat chance.** Options are compared with a permutation test before one is chosen.
- **Contained runs.** Heavy agents take turns, and each runs in a job object with a memory cap that also ends every process it started.

**Proof:** more than 1,100 checks on the rules engine and 84 tests on the agent runner.

**[Read the full design](CONTROL_PLANE.md)**: how work is graded, how limits loosen, and how many writers share one record safely. For the daily picture, see [How the automation runs](HOW_IT_RUNS.md).

## 3. The market engine behind Layer 0

**[Layer 0](https://layer0.ticassociation.com)** · `TypeScript` `Python` `FastAPI` `hidden Markov model` `Monte Carlo`

A research and risk engine for grid trading. It decides when a market is calm enough to run a grid, and refuses the rest.

```mermaid
flowchart TD
  A[Market data] --> B[Rules on the 1 hour chart]
  A --> C[4 hour check]
  A --> D[Hidden Markov model]
  B --> E{Most cautious view}
  C --> E
  D --> E
  E --> F{Risk gate}
  F -->|refuse| G[(Decision log)]
  F -->|allow| G
```

**Hard problem: a backtest that tells the truth.** A simple grid simulator books a profit on every bounce and forgets the position it still holds, so it can hardly lose. Ours carries the inventory, charges maker and taker fees, and models liquidation. Its results are pinned to numbers worked out by hand.

A set of parameters has to survive three separate tests:

1. **Data it has not seen:** a held-out window the search never touched.
2. **Another period:** older prices from outside the training window.
3. **Other histories:** 200 synthetic price paths, built by resampling blocks of real candles so short-term patterns survive.

The risk gate checks the regime, volatility, leverage, funding, sentiment and breaking news. Every verdict is logged with its reasons, then compared with what the market did next.

## 4. Local AI on one 12 GB graphics card

`Ollama` `GGUF` `ComfyUI` `Wan 2.2` `diffusion` `speech`

Private AI is only useful if it runs on hardware people own. We run language, image, voice and video models on a single desktop card.

**Hard problem: know if a model fits before it takes the machine down.** The weights are the easy part. The context cache grows with every token, and its size depends on the design of the model. We read that design from the model file and work it out first:

```text
cache bytes = tokens x layers x KV heads x (key length + value length) x bytes per value
```

| Measured on the same machine | Result |
|---|---|
| 27B model with a 64k context | runs on the 12 GB card with part of it in system memory, 5.8 tokens per second |
| 14B model as an agent | correct tool calls at about 2 seconds a step |
| Painting to video, 1280x704 | 121 frames in under 9 minutes, with the camera locked still |

Finished video goes through a measured gate before a person sees it: camera jumps between frames, empty areas, cut-off speech, loudness and encoding.

---

Want this kind of engineering on your team? **hello@ticassociation.com**
