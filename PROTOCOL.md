# CRACK PROTOCOL — collaborative, self-critiquing hunter system

Hunting is not one pass. Every surface is attacked from every dimension, every claim is attacked
by the claimer, and every hunter reads and feeds a shared brainstorm channel so the team converges
instead of duplicating.

Rules of engagement live in the program scope: test only assets the program lists as in scope, stay
within its rules (no DoS, no social engineering, no unapproved disclosure), and treat any finding
outside scope as worthless.

## 1. Dimensions checklist (run ALL on your surface; record N/A explicitly)
- D1 cookies/session — scope, HttpOnly, Secure, SameSite, rotation at login, fixation
- D2 data handling — validation, type coercion, encoding, null/empty, duplicates, huge values
- D3 input reflection — params, headers, body, error messages
- D4 auth/authz — pre-auth routes, 401→200 tricks, method override, IDOR, role checks
- D5 rate limits — brute force, lockout, oracle
- D6 file handling — upload type/size/name/traversal, download, path
- D7 client-side — JS bundles, keys, API base, endpoints, CSP
- D8 components/packages — stack versions → CVEs, admin consoles
- D9 architecture — proxy/CDN/cache, CORS, host header, method, content negotiation
- D10 business logic — state machine, step skipping, parameter tampering, client-side counters
- D11 errors/telemetry — stack traces, verbose errors, sentry, debug endpoints
- D12 secrets/exposure — keys, tokens, internal hostnames, backup files

## 2. Source → transformation → sink (mandatory understanding)
For every surface write the flow: where data enters (source), how it is transformed
(validation/encode/map), where it goes (sink: DB, email, redirect, file, log, response).
Record with `crack flow`. A claim that does not reference the flow is depth 1 (shallow).

## 3. Claim + self-critique (mandatory)
1. `crack claim --lead X --host H --claim "..." --evidence FILE` → depth 0
2. `crack critique` on your OWN claim: strongest counter, what would kill it, missing evidence → depth 1
3. One deeper pass with a DIFFERENT mechanism → depth 2 = accepted candidate
4. `depth < 2` = unproven, never a finding.

## 4. Collaboration (shared brainstorm)
- Start: `crack debate` (open questions + conclusions from other hunters).
- Append: `crack brainstorm --agent NAME --type hypothesis|counter|question|conclusion --content "..."`
- Ask 2+ questions to other hunters (`crack ask`), answer 2+ you can (`crack answer`).
- Never duplicate a lane that already has a conclusion in brainstorm.

## 5. Depth ladder
0 claim → 1 self-critique → 2 deeper mechanism → 3 red-team attack → accepted.

## 6. Diverge then converge (anti-checklist)
The checklist guarantees coverage, not creativity. Before claiming:
- generate >=10 hypotheses about the surface, of which >=3 must be "weird" (different threat model,
  different attacker, different part of the stack)
- include at least one assumption-breaker: "what if the real app is not what the headers say",
  "what if the target is the load balancer / email template / mobile API / admin vhost / the API
  behind the JS"
- then pick the 3 with best impact x plausibility / effort and probe those.

## 7. Cross-lane chains (the breakthrough lives here)
Single-dimension finds are rarely the big one. After mapping, explicitly look for COMBINATIONS:
cookie tossing x oracle x SSRF x upload x session fixation = ATO.
Record chains as claims with lead=chain:<name>.

## 8. Negative knowledge (don't repeat dead ends)
Record every dead lane in `failures` (host, what, why, evidence). Read before probing.
Never re-run a failed idea without a new angle.

## 9. Red-team agent
A separate hunter whose only job is to attack the CURRENT MODEL (the ledger's understanding),
not the target: "what does the ledger assume that is wrong?" It challenges flows, claims,
and the dimensions themselves.

## 10. Depth rule loosened
depth<2 = "unproven" but still a LEAD, not discarded. Weird ideas live in `hypotheses` even at depth 0.

## 11. Serendipity — observe everything, chase the anomaly
While probing for X, record EVERY unexpected response/difference (status, length, header, timing,
error text) as an `observation`:
`crack obs --host H --context "..." --expected "..." --seen "..." --surprise "..." --hypothesis "..."`
An anomaly is a free hypothesis: expected 404, saw 200 1.2KB JSON → log it, spawn a hypothesis, pivot.
Never discard an unexpected response because it is not what you were testing. Pivot on anomalies
before returning to the planned probe. Every hunter ends with >=1 observation logged.

## 12. Behavioural tinkering — vary one axis, watch the output change
A hypothesis is a claim about expected behaviour; an observation is what actually came back. Between
them sits tinkering: change ONE property of the request/input and diff the output (status, length,
timing, headers, body shape, error text). Record every delta as an `observation` with expected vs seen.

Behaviour matrix (run on every interesting surface):
- B1 method: GET/POST/PUT/PATCH/HEAD/OPTIONS/TRACE; X-HTTP-Method-Override; _method
- B2 content-type/parser: JSON <-> form <-> multipart <-> XML; missing CT; charset tricks
- B3 encoding: URL, double-URL, percent, unicode, HTML entity, overlong UTF-8
- B4 structure: duplicate keys, array vs scalar, null, empty, huge, deep nesting, key case, extra fields
- B5 headers: X-Forwarded-For, X-Original-URL, X-Rewrite-URL, Host, Referer, Origin
- B6 concurrency: parallel requests, replay, race (bounded, no floods)
- B7 timing/ordering: sequential vs pipelined, short sleeps
- B8 cache/CDN: conditional headers, cache-busting, Vary
- B9 response handling: Accept, content-type negotiation, Range, compression
- B10 state: cookie/session tamper, replay before/after a state change, second request same session

A delta is a hypothesis seed, not automatically a bug. Stay bounded; never flood.

## 13. Output format
FINDING: <one line or NONE>
PROOF: <paths + key lines>
WHAT'S STILL OPEN: <next 3 moves for other hunters>
