# 🚀 Claude Code for DevOps — Less Toil, Efficient Traiges, Faster Delivery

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

> These estimations are based on the data available for current use case actual might differ if the use case data differs.

---

## 💰 Cost Visibility: Token Usage Hook

After **every response**, a `Stop` hook (`~/.claude/hooks/token-usage.sh`) reads the session transcript and prints token counts and an approximate cost:

```
Tokens (this turn): in 14 | out 5,701 | cache write 9,034  | cache read 461,549 | total 476,298 | ≈ $0.2516
Tokens (session):   in 18 | out 6,741 | cache write 59,954 | cache read 494,644 | total 561,357 | ≈ $0.5336
                                                                              (real output, Opus 5.5 session)
```

- **Per-turn + per-session totals**: see what each request costs and what the whole session has used
- **Approximate $ cost**: each message is priced at the rate for the model that produced it (Bedrock `us.anthropic.*` IDs included). Unknown models are flagged as `unpriced` rather than guessed
- **Cache-aware**: cache reads and writes are shown and priced separately (writes at 1.25× input for the 5-minute TTL and 2× for the 1-hour TTL; reads at the discounted rate), so you can see the savings from prompt caching
- **Accurate**: counts are de-duplicated by message ID, so streamed responses aren't counted twice
- **No external calls**: runs locally with `jq` and sends no data anywhere

### 🏷️ Token Pricing Reference *(Anthropic API list prices, cached 2026-10-06)*

| Model | Input / 1K | Output / 1K | Input / 1M | Output / 1M |
|---|---|---|---|---|
| Claude Fable 5.1 / Fable 5 | $0.010 | $0.050 | $10.00 | $50.00 |
| **Claude Opus 5.5** *(default)* | **$0.004** | **$0.020** | **$4.00** | **$20.00** |
| Claude Opus 5 / 4.8 / 4.7 / 4.6 | $0.005 | $0.025 | $5.00 | $25.00 |
| Claude Sonnet 5.5 / Sonnet 5 | $0.002 | $0.010 | $2.00 | $10.00 |
| Claude Sonnet 4.6 | $0.003 | $0.015 | $3.00 | $15.00 |
| Claude Haiku 5.5 *(prompts ≤100K)* | $0.0001 | $0.0005 | $0.10 | $0.50 |
| Claude Haiku 4.5 | $0.001 | $0.005 | $1.00 | $5.00 |

- **Rule of thumb:** 1K tokens ≈ 750 English words. On Opus 5.5, 1K in + 1K out ≈ **$0.024**
- **Cheaper levers:** cached input on Opus 5.5 is $0.0002 per 1K tokens; the Batch API is 50% off
- **Hidden input:** every Claude Code request resends the system prompt, tools and history, so a short message can still use thousands of input tokens
- ⚠️ **Bedrock / Vertex** set their own prices. Treat the hook's `≈ $` as an estimate and check AWS Bedrock pricing for the actual bill

---

## 🛡️ Guardrails Built In

`Read-only Jenkins` · `Approval before code edits / commits / pushes` · `No secrets or .env access` · `Feature branches only` · `Policy refusals tagged for audit`

> **Bottom line:** Claude handles the repetitive work (triage, log reading, reviews, context). You keep the decisions, and token usage and approximate cost are visible after every turn.
