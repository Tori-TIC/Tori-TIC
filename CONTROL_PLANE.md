# The control plane: design

Several AI models build and run our studio. This is the system that decides what they may do, checks what they did, and changes its own limits by rule.

[Engineering](ENGINEERING.md) · [How the automation runs](HOW_IT_RUNS.md)

```mermaid
flowchart TD
  A[Brief with its checks] --> B{Router}
  B -->|not justified| A
  B -->|accepted| C[Contained run]
  C --> D{Result gate}
  D --> E[Verified]
  D --> F[Unverified]
  D --> G[Rejected]
  E --> H[(Trust record)]
  F --> H
  G --> H
```

## 1. Grade the work, not the answer

A model that says "done" is making a claim. Each brief lists what must be true afterwards, and the list is copied before the model starts:

```
## EVIDENCE
- unchanged: tests/verify.py
- run: python tests/verify.py
- contains: report.md :: ^Total: \d+
```

When the model finishes, ordinary code reads the disk. It never reads the model's answer.

| What happens | Verdict |
|---|---|
| Every check holds | **Verified** |
| A check fails | **Rejected**, with the lines that say why |
| The checks only prove that a file exists | **Unverified**, and it earns no trust |
| The model edits a pinned grading script | **Rejected**, because its fingerprint changed |
| The model stops without a word | **Stuck**. Silence is not a claim |
| The gate itself crashes | **Rejected**. A gate that cannot run never passes anything |

## 2. Limits that need proof to loosen

The system may tighten any limit at any time. Loosening one takes proof, and the one asking never supplies it.

- **Looked up, not handed over.** A request names a past experiment. The code finds it in the record and checks that it won.
- **One win, one change.** A win that has been used cannot be used again.
- **A record that disagrees with itself proves nothing.** If two entries conflict, neither counts.
- **Direction is declared.** For some limits a lower number is the looser one, so each of those is listed by name. A change the code does not recognise is treated as loosening.

Public channels earn their freedom one step at a time:

| Level | What it may do | Clean runs in a row |
|---|---|---|
| Quarantined | Nothing without a person | 0 |
| Watched | One action per run, checked | 1 |
| Metered | Work alone under a low cap | 3 |
| Standing | Work alone under the full cap | 7 |

The clean runs are counted from posts the platform confirms, not from our own log. One incident sends the channel back to the start.

## 3. Experiments that can be lost

Each experiment fixes a number, a target and a deadline before it starts. At the deadline the code reads the same number from the same place.

| Result | When |
|---|---|
| Won | The target was reached |
| Lost | It was not |
| Void | The number could not be read, or its definition changed along the way |

A void result never counts as a win. After three results in a row without a win on one problem, the system stops and asks a person for a new idea.

## 4. Many writers, one record

Scheduled jobs, agents and people write to the same records at the same time. We raced them on the real machine and compared designs:

| Race | Usual approach | Our design |
|---|---|---|
| 32 writers adding to one log | a line damaged or lost in 40 of 40 runs | 0 of 40 |
| A quarantine against a scheduled update | quarantine lost in 173 of 200 runs | 0 of 180 |

Two decisions made the difference:

1. **Safety decisions live in their own log.** In a file that other jobs rewrite, a lock only helps if every future writer remembers it. In a separate log that is only added to, no other job can erase them.
2. **Every writer proves its own write.** It takes a lock that carries its token, adds its line, and reads the line back before it reports success. A lock left by a dead process expires, and nobody can release a lock that is not theirs.

## 5. Contained runs

- **One heavy agent at a time.** It starts only when the machine has memory to spare.
- **A hard boundary.** The agent and everything it starts share one Windows job object with a memory cap. When the agent ends, all of it ends.
- **A pulse.** Every step writes a heartbeat. Ten silent minutes raise an alarm.
- **A fuse.** Three failures in a row switch the queue off and message a person.
- **A calm restart.** After downtime an overdue job runs once, however many turns it missed, and safe jobs go first.

## 6. Checking the checks

- A scanner reads our own code for checks that could report success without looking at anything.
- A scheduled job needs evidence of its result, not only a clean exit.
- An alert grows louder the longer it stays open.
- Every number the system decides on carries its source and the time it was read. If it cannot be read, it is "unknown", never zero.

## Proof

More than 1,100 checks cover the rules engine, including the races above, and 84 tests cover the agent runner and its gate. All of them passed on 26 December 2026.

---

Want this kind of engineering on your team? **hello@ticassociation.com**
