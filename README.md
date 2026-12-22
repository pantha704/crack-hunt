# crack-hunt — a collaborative, self-critiquing hunt framework for multi-agent bug hunting

A protocol + one-file ledger CLI (SQLite) that lets **several AI hunter agents** work the same
target together: they share a structured target model, argue with each other's claims, remember
dead ends, chase anomalies, and combine single-dimension finds into chains.

Built for the case where you fan out N agents at a program and want them to *converge* instead of
each one re-discovering the same dead ends.

```
target knowledge (surfaces / routes / flows / components / decisions)
        │
        ├── claims ──► self-critique (depth 0 → 1 → 2) ──► red-team (depth 3)
        │
        ├── hypotheses + scores ──► `crack hot` ──► next hunter picks the best
        ├── failures (negative knowledge) ──► don't repeat
        ├── observations (anomalies) ──► free hypotheses
        └── brainstorm / questions / answers ──► agents talk through the ledger
```

## What's inside

| file | what |
|---|---|
| `PROTOCOL.md` | the rules every hunter reads first: dimensions, source→sink, claim ladder, diverge, chains, serendipity, red-team |
| `crack` | single-file Python CLI (stdlib only) — all the tables + query commands |
| `examples/sample_session.md` | a sanitized walk-through of one hunter + the ledger it leaves |
| `LICENSE` | MIT |

## Quick start

```bash
mkdir my-hunt && cd my-hunt
cp /path/to/crack .            # or put it on PATH
./crack init                   # creates ./crack_ledger.db (or $CRACK_DB)

./crack surface --host app.example.com --app "login portal" --stack "ASP.NET"
./crack flow --host app.example.com --source "email POST" --transform "validated + grecaptcha" --sink "OTP email"
./crack hypo --lead login --host app.example.com --hypothesis "enumeration via response size" --score 6
./crack claim --lead login --host app.example.com --claim "..." --evidence e1.txt
./crack critique --id 1 --critique "strongest counter: ...; missing: ..." --verdict "unproven"
./crack obs --host app.example.com --context "GET /api/x" --expected 404 --seen "200 1.2KB JSON" \
            --surprise "endpoint I did not know" --hypothesis "documented API with authz gap?"
./crack brainstorm --agent hunter-2 --type question --content "does /api/x accept the same token?"
./crack hot                    # top hypotheses + recent failures
./crack debate                 # open questions + latest brainstorm
```

Environment: `CRACK_DB` overrides the DB path; `--db` also works per call.

## Commands

| command | purpose |
|---|---|
| `surface` | register a host + app + stack + dimensions touched + understanding |
| `route` | a method+path+params+auth on a host |
| `flow` | source → transform → sink (the data-flow model) |
| `component` | a stack component version + CVE + exposure |
| `decision` | a gate/mechanism/result (a test outcome) |
| `claim` → `critique` | a finding claim; must be self-critiqued up the depth ladder |
| `hypo` / `hot` | scored hypotheses; `hot` ranks them + shows dead ends |
| `fail` | negative knowledge: what died and why |
| `obs` | serendipity log: expected vs seen vs surprise → next hypothesis |
| `brainstorm` / `ask` / `answer` / `debate` | the shared conversation channel |
| `next` | surfaces lacking understanding / weakest-covered hosts |
| `dump` | everything (JSONL per table) |

## How to wire it to any agent

Give every hunter the same short brief:

1. Read `PROTOCOL.md`.
2. Run `crack debate` and `crack hot` first.
3. Do your lead; write `surface/flow/route/component/decision` as you go.
4. Every claim → `crack claim` → `crack critique` (own) → one deeper mechanism.
5. Every unexpected response → `crack obs` → maybe a `crack hypo`.
6. Ask ≥2 questions (`crack ask`), answer any you can (`crack answer`).
7. End with `FINDING / PROOF / WHAT'S STILL OPEN`.

The "collaboration" is the ledger: agents read each other's results, questions, hypotheses and
dead ends without sharing a context window. A **red-team** agent (no target probing) reads
`crack dump` and attacks the model's assumptions instead of the target.

## Design notes

- **Checklist ≠ creativity.** `D1–D12` guarantees coverage; `diverge-then-converge` (≥10 hypotheses,
  ≥3 weird, ≥1 assumption-breaker) keeps it from becoming a form-filling exercise.
- **Depth ladder.** depth 0 claim → depth 1 self-critique → depth 2 deeper mechanism → accepted
  candidate. `depth < 2` is a lead, not a finding. Weird ideas stay in `hypotheses` at depth 0.
- **Chains beat single finds.** Cross-lane combos get `lead=chain:<name>` claims.
- **Negative knowledge** (`failures`) stops wave N+1 from re-running wave N's dead ends.
- **Serendipity** (`observations`) — an unexpected response is a free hypothesis; log it, pivot.
- Only stdlib python3; sqlite file is greppable, diffable, easy to commit or hand off.
