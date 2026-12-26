# EGO x REST: design

One promise shapes the whole platform: **what you approved, once, with proof.**

[Engineering](ENGINEERING.md) · [Open the product](https://own.ticassociation.com/?via=f11)

```mermaid
flowchart TD
  A[Browser] --> B[API]
  B --> C[(PostgreSQL)]
  C -->|every 5 minutes| D[Dispatcher]
  D --> E[11 platform adapters]
  E --> F[Read the post back]
  F --> G[Sealed receipt]
  G --> C
```

The schedule lives in the database, next to the posts it sends. There is no second queue to keep in step.

## 1. The life of a post

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Approved: person says yes
  Approved --> Scheduled
  Scheduled --> Sending: key claimed
  Sending --> Scheduled: paused in time
  Sending --> Sealed: read back
  Sending --> Failed: reason saved
  Sealed --> [*]
```

## 2. What happens when each step fails

| Moment | What the platform does |
|---|---|
| Two runs pick up the same post | A unique key in PostgreSQL lets one claim it. The other skips |
| The person pauses before the send | The claim is released and the post goes back to the schedule |
| The pause state cannot be read | It counts as paused. Nothing is sent |
| The saved login is missing or damaged | It stops before any call and says why |
| The login is about to expire | It is renewed first and stored encrypted again |
| The platform never answers | The reason is saved and the key stays claimed, so it is not sent again |
| The server stops during the send | The key stays claimed, so nothing sends it again |
| The post cannot be read back | It never counts as confirmed, and nothing sends it again |

## 3. The decision behind it: at most once

A timeout looks the same whether a post went out or not. There are three answers:

| Option | Why |
|---|---|
| Try again | Can publish twice under a person's name. Rejected |
| Let the platform remove duplicates | Only some offer it. We use it where it exists, as a second layer |
| **Claim first, never resend blindly** | A missing post can be sent by hand. A double post cannot be unseen. **Chosen** |

The pause switch follows the same thinking. It is read twice, and the second time is right before the send, after every slow step is done.

## 4. Keeping people apart

- **Row Level Security on all 17 tables.** Tests sign in as a second person and try to read and change the first one's data.
- **Append-only ledgers.** In Supabase the server role skips Row Level Security, so a policy alone cannot protect a ledger from the server. The permission itself is removed:

```sql
REVOKE UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER
  ON public.ego_evidence_ledger FROM service_role;
```

- **Encrypted logins.** AES-256-GCM with a key derived through HKDF and a new random value for each secret. Changed data fails to open.
- **An allow list to the browser.** The API sends seven named fields of a connection. A new secret column stays private until someone adds it on purpose.
- **Progress needs evidence.** Levels are earned from the person's own records, such as sealed receipts. Tests try to fake them with another person's rows, unfinished posts and a "true" written as text.

## 5. The person's data is theirs

People can export their data and delete it. A test reads the database migrations and fails if a table is neither exported nor left out with a written reason, so a new feature cannot forget it.

## Proof

| Tested | How |
|---|---|
| Isolation, ledgers, pause, export and deletion | The real migrations running in a PostgreSQL engine |
| Publishing | Local stand-ins for the platforms, with nothing sent to the network |
| The product itself | A real browser, on desktop and phone sizes |

More than 450 automated tests. The method for the isolation tests is open source: [supabase-rls-audit](https://github.com/Tori-TIC/supabase-rls-audit).

---

Want this kind of engineering on your team? **hello@ticassociation.com**
