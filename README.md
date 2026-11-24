# 🚀 Claude Code CLI  — Less Toil, Faster Delivery

> **Role:** DevOps Engineer  |  **Toolkit:** 2 custom skills · 5 plugins · 1 MCP connector · 1 token-usage hook

---

## 🔁 Ticket → Deploy, End to End

```mermaid
flowchart LR
    A["🎫 Jira ticket<br/>ABC-123"] -->|rdo-jira-ticket| B["📂 Repo + branch<br/>ready"]
    B --> C["🧠 Implementation<br/>plan"]
    C -->|you approve| D["✍️ Code change"]
    D -->|/code-review<br/>/security-review| E["✅ Reviewed PR"]
    E --> F["🏗️ Jenkins build"]
    F -->|jenkins-operations| G{"Pass?"}
    G -- No --> H["🔍 Log triage<br/>+ fix suggestion"] --> D
    G -- Yes --> I["🚢 Delivered"]
    I -.->|remember| J["🧩 Context saved<br/>for next session"]

    classDef ai fill:#4f46e5,color:#fff,stroke:#312e81;
    classDef human fill:#f59e0b,color:#000,stroke:#92400e;
    class B,C,E,H,J ai;
    class D,I human;
```

---

## ⚙️ What Each Piece Automates

| 🧰 Capability | What it does for you | Manual step it replaces |
|---|---|---|
| **`rdo-jira-ticket`** (skill) | Pulls the ticket via Atlassian MCP, finds the repo, creates the branch, inspects the code, drafts a plan. Edits nothing until you approve. | Reading the ticket, cloning, naming the branch, digging through code |
| **`jenkins-operations`** + `jenkins-readonly` MCP | Read-only access to **jenkins02 / 05 / 07 / 90**: job status, build details, log search, build comparison, failure analysis | Opening Jenkins, scrolling console logs, diffing builds by eye |
| **`/code-review`** · **`/security-review`** | Finds bugs and security issues before you open a PR | First-pass self-review |
| **`remember`** (plugin) | Saves session state so the next session picks up where you stopped | Re-explaining context every morning |
| **`claude-md-management`** | Keeps each repo's `CLAUDE.md` accurate (conventions, commands, gotchas) | Writing and maintaining onboarding docs |
| **`claude-code-setup`** | Recommends hooks, skills and MCP servers per repo | Working out which automation to add |
| **`skill-creator`** | Turns a repeated runbook into a reusable skill | Running the same multi-step procedure by hand |
| **`mcp-server-dev`** | Wraps internal tools/APIs as MCP servers, e.g. a new read-only connector | Writing custom glue scripts |
| **`/loop`** | Re-checks a build or deploy on an interval | Refreshing dashboards by hand |

---

## 📉 Manual Effort: Before vs After *(illustrative estimates per ticket)*

```
Ticket triage & branch setup   Before ██████████  20m   After ██  3m
Jenkins failure log analysis   Before ████████████████  30m   After ███  5m
PR self-review / security pass Before ████████  15m   After ██  4m
Context re-ramp next day       Before █████  10m   After █  1m
```

> Estimation based on activities completed so far and does not gaurantee 100% accuracy for future use cases.

---

## 💰 Cost Visibility: Token Usage Hook

After **every response**, a `Stop` hook (`~/.claude/hooks/token-usage.sh`) reads the session transcript and prints:

```
Tokens (this turn): in 1,204 | out 862   | cache write 3,410  | cache read 18,900  | total 24,376
Tokens (session):   in 9,880 | out 6,115 | cache write 22,050 | cache read 141,300 | total 179,345
                                                                              (sample output)
```

- **Per-turn + per-session totals**: see what each request costs and what the whole session has used
- **Cache-aware**: cache reads and writes are shown separately, so you can see the savings from prompt caching
- **Accurate**: counts are de-duplicated by message ID, so streamed responses aren't counted twice
- **No external calls**: runs locally with `jq` and sends no data anywhere

---

## 🛡️ Guardrails Built In

`Read-only Jenkins` · `Approval before code edits / commits / pushes` · `No secrets or .env access` · `Feature branches only` · `Policy refusals tagged for audit`

> **Bottom line:** Claude handles the repetitive work (triage, log reading, reviews, context). You keep the decisions, and token usage is visible after every turn.
