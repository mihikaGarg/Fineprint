# Fineprint

**Every dollar, cleared by the clause.**

Grant money comes with conditions, and the conditions live in single sentences buried in long agreements: no alcohol, nothing outside the award dates, equipment over $10,000 needs the program officer's sign-off. Teams usually learn they broke one at the audit.

Fineprint reads the grant agreement and the company's own expense policy, turns each spending limit into a rule quoted from the document, and checks every expense against all of them before it's paid. Each decision comes with the sentence and page that caused it.

Demo video: [watch it here](https://drive.google.com/file/d/1cwJU0tr5QRikv4wb49OBuz1uzzgiX8bn/view?usp=drive_link)

## How it works

Two paths, kept apart on purpose.

```
COMPILE  (slow, a model helps)               ENFORCE  (fast, plain code, no model)

grant PDF  +  company policy                 expense + approved rules + budget so far
      │                                                       │
      ▼                                                       ▼
 read clause by clause                        every rule that applies is checked
      │                                                       │
      ▼                                                       ▼
 propose typed rules ──▶ quote checked        ALLOWED / BLOCKED / NEEDS_REVIEW
                         against the PDF      + the clause and page behind each result
                         (no match, no rule)
```

- **No quote, no rule.** Every rule carries the exact sentence, its page and character offsets. Code checks the quote against the PDF, and a rule whose quote doesn't match is thrown out.
- **A model never moves money.** Claude can help read a contract. Whether an expense is allowed is decided by deterministic code, which gives the same answer every time and explains itself. Checks run in well under a millisecond.
- **Unclear goes to a person.** If code can't tell whether an exception applies (a first-class flight over six hours, alcohol at an approved client event), the expense is held for review instead of guessed at.
- **Whole cents only.** Money is an integer number of cents from the PDF to the budget line. No floats, and no model does arithmetic.

What the app does with those pieces:

- **Grants.** Upload an agreement. You get the rules it contains, a coverage report that accounts for every clause (rule, unclear, rejected, nothing to enforce), and the approved budget read from the agreement's own budget table, each line cited.
- **Company policy.** Upload your expense policy. Most of it becomes rules directly. Anything it leaves open (a limit with no consequence, a rule with an exception, "modest" entertainment) comes back as a question, with an answer suggested from the policy's own wording and the sentence it's based on. A person approves the rulebook; nothing is enforced before that.
- **Expenses.** Each one is checked against the grant and the policy together, and the strictest answer wins. Approvals have tiers, so a CFO's sign-off covers the manager and director levels below it. Allowed spend comes off the grant's budget line.

Rule types: award period, banned category, budget line, prior-approval threshold, per-item cap, required approver, restricted merchant, receipt required.

## Run it

You need Python 3.12 with [uv](https://docs.astral.sh/uv/), and Node 20 or newer for the website.

```bash
uv sync
npm --prefix web install
```

In one terminal, start the API on port 8000:

```bash
make api
```

In another, start the website on port 3000:

```bash
make web
```

Open <http://localhost:3000> and click **Open the app**. Then:

1. **Grants** → **Load the demo grant**, then approve its rules.
2. **Company policy** → **Use the sample**, and answer the questions.
3. **Expenses** → **Run the 16 sample expenses**.

Without an API key the app reads documents with a built-in keyword reader. That's enough for the demo, but it finds fewer rules than Claude does. `make playground` serves a simpler version of the app straight from the API at <http://localhost:8000/app> and always runs offline.

### Using Claude to read documents

Put your key in the environment of the process that runs the API, never in a file:

```bash
export ANTHROPIC_API_KEY=...   # your key
make api
```

The API's `/api/health` reports whether Claude is on, and the app's sidebar says "Reading with Claude". Identical documents are cached on disk, so re-reading the same grant costs nothing. The expense checker never uses the key.

## Try your own documents

`fixtures/` has sample files to upload:

| File | What it is |
|---|---|
| `grants/demo_grant.pdf` | A 5-page award with a budget exhibit (the demo) |
| `grants/research_award.pdf` | A 10-page research award: articles, signatures, statement of work, budget table and justification |
| `policies/northwind_te_policy.pdf` | A university travel and expense policy with tiered approvals and exceptions |
| `expenses/enterprise_batch.json` | The 16 sample expenses |

All of them are fictional. The scripts that generate the PDFs sit next to them.

## Tests

```bash
make check    # ruff, pyright and 158 tests
```

## Project layout

| Directory | What it holds |
|---|---|
| `contracts/` | Shared schemas (Pydantic) for rules, expenses and verdicts |
| `compiler/` | PDF reading, sentence splitting, rule proposal, citation checking, the policy chat |
| `enforce/` | The deterministic expense checker |
| `shared/` | The one place that talks to the model: cache, retries, logging |
| `api/` | FastAPI server for the app |
| `web/` | The Next.js website and app |
| `fixtures/` | Sample grants, policies and expenses |
| `evals/` | Extraction and enforcement evals |
| `scripts/` | Demo walkthrough and the home-page data export |
| `docs/` | [Architecture](docs/ARCHITECTURE.md), [decisions log](docs/DECISIONS.md), [deploy guide](docs/DEPLOY.md) |

## Limits right now

- Data is kept in memory, so grants, policies and checked expenses reset when the API restarts.
- A limit "per person" or "per night" is checked against the whole charge, since expenses don't record headcount or nights yet.
- The keyword reader misses clauses worded unusually, such as "may not charge the award for…" Claude catches these.
- The free hosting plan in [docs/DEPLOY.md](docs/DEPLOY.md) sleeps when idle, so the first request after a quiet spell takes about a minute.

Built at the Ramp × BBS hackathon.
