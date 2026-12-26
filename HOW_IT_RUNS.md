# How the automation runs

We run our own studio with a crew of AI models, scheduled jobs and written rules. It finds work, makes it, checks it, acts, reads back what really happened and keeps a record. The jobs run on one desktop PC.

Read from the running system on 26 December 2026.

| | |
|---:|---|
| **79** | scheduled jobs switched on |
| **60** | jobs run in one day, each with a recorded result |
| **155** | pull requests merged across five private repositories |
| **300+** | automated test files |

## One piece of work, start to finish

```mermaid
flowchart TD
    D[A model makes it] --> E{Passes the check?}
    E -- no --> D
    E -- yes --> F{Allowed by<br/>the rules?}
    F -- yes --> H[Act]
    F -- no --> G[Wait for a person]
    G -- approved --> H
    H --> I[Read back the real<br/>result and record it]
```

The step that matters most is **read back**. A job that says "done" is not believed. Something else has to look at the real page, file or ledger and find the result there.

## Every job goes to the cheapest model that can do it

A brief has to name its kind of work. The kind decides the model and the check, and a brief that names no kind fails the check.

| Kind of work | Runs on | Has to pass |
|---|---|---|
| Decide, judge, verify | Claude | It is the check for the others |
| Build code | Codex | Tests, and a review of the diff by someone else |
| Drafts and research | Gemini or ChatGPT | Fixed rules, then a second model as critic |
| Live search and trends | Grok | Treated as untrusted data |
| Sort and extract | A local model through Ollama | Fixed rules |
| Video, stills, audio | Flow, ComfyUI, Manim | A measured quality gate |
| Anything proven once by hand | Our own local agent | An artifact, or an outside observer |

## The machine can tighten its own limits. It cannot quietly loosen them.

```mermaid
flowchart TD
    S[A limit in the rules file] --> Q{Which way?}
    Q -- tighter --> T[Applied at once]
    Q -- looser --> P{Backed by an experiment<br/>that won?}
    P -- no --> X[Refused in code]
    P -- yes --> L[Applied and logged<br/>with the evidence]
```

One win buys one raise, so the same result cannot be used twice. The owner can change the file by hand, and so far every loosening has come from the owner. A short list of rules sits outside the file for the owner alone to change: tell the truth about numbers, spend nothing, and never sign anything.

## Built to be trusted

We write our lessons down, 66 so far. Five that shape the system:

- **Tests get tested.** We break the code on purpose and make sure the suite notices.
- **A winner has to be real.** The top result must beat second place by more than chance.
- **Unknown is never zero.** A reading that was not taken says so.
- **Silence is a signal.** A job's result is checked from outside the job.
- **Heavy work takes turns.** Big agent runs share one queue, so the machine stays usable.

## What is open and what is private

The studio's own code, its publishing setup and its market research stay private. These tools carry the same ideas and are free to use, read and change:

- [agent-receipts](https://github.com/Tori-TIC/agent-receipts): the record an agent leaves after every action.
- [agent-spend-cap](https://github.com/Tori-TIC/agent-spend-cap): a limit the agent cannot edit.
- [verbatim](https://github.com/Tori-TIC/verbatim): a check that refuses a wrong result.
- [supabase-rls-audit](https://github.com/Tori-TIC/supabase-rls-audit): findings proven by testing, not by matching text.

Want a system like this for your team? hello@ticassociation.com
