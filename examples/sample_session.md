# Sample session — one hunter, one lead (sanitized)

```
$ ./crack init
crack ledger ready: ./crack_ledger.db

$ ./crack debate
=== open questions ===
login | does /api/session accept an expired token? | asked_by hunter-1
=== brainstorm (last 20) ===
2026-01-01T10:00:00 hunter-1 hypothesis | reset flow returns different lengths for known vs unknown emails
```

```
$ ./crack surface --host app.example.com --app "customer login" --stack "ASP.NET Core, Azure" \
    --dimensions D1 D2 D5 D10 --understanding "email + one-time code; session cookie .AspNetCore.Session"
surface 1 app.example.com

$ ./crack flow --host app.example.com --source "POST /login email field" \
    --transform "format check -> code generated -> mailed" --sink "email + server session"
flow 1

$ ./crack hypo --lead login --host app.example.com --hypothesis "response body differs for known vs unknown email" --score 6
hypothesis 1

$ ./crack claim --lead login --host app.example.com \
    --claim "POST /login returns 11.7KB 'unknown email' page vs 14.5KB code challenge for a valid address" \
    --evidence raw/login_known_vs_unknown.txt
claim 1 (depth 0 — self-critique it)

$ ./crack critique --id 1 --verdict "unproven" \
    --critique "strongest counter: all @example.com addresses get the challenge — it is a domain allow-list, not per-user membership. Missing: a non-@example.com valid account."
critique applied, depth -> 1

$ ./crack obs --host app.example.com --context "POST /login with a malformed JSON body" \
    --expected "400 validation error" --seen "500 with a .NET stack trace and internal class names" \
    --surprise "customErrors=Off" --hypothesis "verbose errors may leak path/version info elsewhere"
observation 1

$ ./crack fail --host app.example.com --what "OTP counter race (10 parallel guesses)" \
    --why "server-side counter holds; no more than 2 guesses evaluated" --evidence raw/otp_race.txt
failure 1

$ ./crack hot
=== top open hypotheses (by score) ===
{'lead': 'login', 'host': 'app.example.com', 'hypothesis': 'response body differs for known vs unknown email', 'weird': 0, 'score': 6.0}
=== recent failures (dead ends) ===
{'host': 'app.example.com', 'what': 'OTP counter race (10 parallel guesses)', 'why': '...'}
```

The next hunter starts with `crack debate` + `crack hot`, sees the retraction, skips the dead lane,
and picks up from the observation (`customErrors=Off`) instead.
