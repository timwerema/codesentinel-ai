# Learning log: CodeSentinel AI

Plain-language notes on the tools and ideas used in this project. Chats working here add to it when they use
something new (see "Teach as you go" in `CLAUDE.md`). The general log for all of Timasi's projects is in the
portfolio repo: https://github.com/timwerema/portfolio/blob/main/docs/LEARNING.md

| Term | What it is | Why it was used here | Worth saying in an interview |
|---|---|---|---|
| **Semgrep** | A tool that searches code for risky patterns using rules you write, without running the code. | 26 bundled rules across Python, JS/TS, PHP, Java and C/C++, run offline. | "I wrote the rules, so I can explain what each finding means and where it can be wrong." |
| **Gitleaks** | A scanner for passwords and keys left in code. | Finds hard-coded secrets; run with redaction so the secret itself is never stored. | "The tool that finds a leaked key must not become a second copy of it." |
| **Normalising findings** | Putting results from different tools into one common shape. | Semgrep and Gitleaks report differently; the app stores file, line, severity, category, rule, explanation, fix. | "One shape means one screen, one filter and one test for every tool." |
| **De-duplication** | Storing the same problem once when two tools both report it. | A hard-coded key is both a Semgrep and a Gitleaks hit. | "Group by file, line and kind of problem; keep the most severe verified report." |
| **Provider interface** | A small contract that hides which service does a job. | Claude and the demo mode both implement the same review interface. | "Swapping or faking the AI needs no change to the pipeline." |
| **ULID** | A long random id that still sorts by time. | Analyses use one in their address, so ids cannot be guessed or counted. | "Numeric ids leak how many records exist and invite guessing." |
| **Redis** | A fast in-memory store, used here as the job queue and cache. | The web request hands the scan to a worker and returns straight away. | "A queue keeps slow work off the request path." |
| **PostgreSQL** | A relational database. | Stores analyses, files and findings. | "Foreign keys with cascade delete keep a deleted analysis from leaving orphans." |
| **Polling** | The page asking the server "is it done yet?" every couple of seconds. | Shows queued, running and completed without a persistent connection. | "Simple and reliable; I would move to server push only if scale demanded it." |
