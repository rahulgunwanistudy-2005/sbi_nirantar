# SBI Nirantar

The agentic AI that keeps an MSME's own money moving. Built for the SBI Hackathon @ GFF 2026 (Agentic AI for Customer Acquisition, Digital Adoption & Digital Engagement).

Reads one continuous cash-flow signal per MSME customer — GST filings, UPI/POS settlement, current-account behaviour, outstanding invoices — and acts on it in two directions: proactively offering small, graduated working-capital credit before the customer applies, and auto-enrolling eligible invoices onto TReDS to chase them to cash before they go stale.

## What's real vs. simulated

This section is worded to match the pitch deck's Slide 12 exactly — no drift between what was pitched and what was built.

**What's real in the demo:**
- Live Nirantar Score computed from realistic synthetic GST/UPI/POS data
- Live proactive working-capital offer — no application form in the flow
- Live TReDS auto-enrollment, invoice upload, and simulated buyer nudge
- Live bid selection across simulated financier offers within a rate ceiling
- One unified Cash-Flow Forecast dashboard tying it all together

**What's clearly labelled as simulated:**
- Live GSTN/core-banking integration
- Real TReDS platform APIs and real financier bidding
- End-to-end live Account Aggregator consent flow

In the dashboard itself, every simulated action (TReDS enrollment, buyer nudge delivery, financier bids) carries a visible `SIMULATED` badge — hover it for a one-line explanation. Nothing simulated is styled to look indistinguishable from something real.

## Architecture

Six agents, one shared guardian, nothing more:

| # | Agent | Decides | Deterministic logic lives in |
|---|-------|---------|-------------------------------|
| 1 | Cash-Flow Signal Agent | Nirantar Score (0-100) + band | `app/services/signal_agent.py` |
| 2 | Progressive Limit Agent | Recommended limit + action | `app/services/limit_agent.py` |
| 3 | Eligibility & Auto-Enrollment Agent | TReDS eligibility | `app/services/eligibility_agent.py` |
| 4 | Invoice Upload & Buyer Nudge Agent | Nudge schedule + escalation | `app/services/invoice_agent.py` |
| 5 | Bid Optimization Agent | Selected financier bid | `app/services/bid_agent.py` |
| 6 | Cash-Flow Forecast Agent | Unified forecast sentence | `app/services/forecast_agent.py` |
| — | Human Override & Audit Guardian | Routes `requires_human_review` items to Pending Approval; writes one append-only audit record per decision | `app/services/guardian.py` |

**No credit or bid decision is ever an LLM output.** Every number above comes from a documented, auditable formula. The only place this codebase calls the Anthropic API is `app/services/llm.py`, and it only ever rephrases already-computed text — verify this yourself:

```bash
grep -rn "anthropic" app/services/*_agent.py   # returns nothing — agents never import the LLM client
```

If `ANTHROPIC_API_KEY` is unset (the default — nothing is required to run this project), every explanation, notification, and nudge message falls back to its deterministic template unchanged. This is exercised directly in `tests/services/test_llm.py`.

### Deterministic weights & thresholds

**Agent 1 — Cash-Flow Signal Agent** (weights sum to 100):
- GST filing regularity: 45 points
- UPI/POS settlement growth (QoQ, capped at 30% growth = full points): 35 points
- Current-account balance level (₹50,000 average = full points): 20 points
- Bands: `not_eligible` < 40 ≤ `emerging` < 70 ≤ `ready`
- `has_existing_credit_facility` is deliberately **not** scored — scoring it would penalize exactly the new-to-credit merchants this product targets. Agent 2 reads it only to avoid duplicate offers.

**Agent 2 — Progressive Limit Agent:**
- `emerging` band (score 40-69): ₹10,000 - ₹40,000, scaled linearly
- `ready` band (score 70-100): ₹40,000 - ₹1,00,000, scaled linearly
- `requires_human_review` is hardcoded true above ₹50,000 (configurable via `LIMIT_REVIEW_CEILING`) — never an LLM decision
- Sustained downward trend (last 3 scores strictly decreasing) shrinks an existing limit by 30% instead of growing it

**Agent 3 — Eligibility & Auto-Enrollment Agent:**
- Eligible if buyer turnover > ₹250 crore (configurable) OR buyer type is CPSE/PSU
- Deliberately does **not** check the seller's own credit history — this is the 2026 RBI rule change (removal of mandatory seller due-diligence) made concrete in code. See `tests/services/test_eligibility_agent.py::test_micro_seller_with_no_credit_history_is_eligible_under_2026_rule`.

**Agent 4 — Invoice Upload & Buyer Nudge Agent:**
- Nudges at day 30 / 40 / 44 after acceptance; idempotent per (invoice, day) — fires once ever, not once per calendar day
- Escalation at day 45, idempotent per invoice

**Agent 5 — Bid Optimization Agent:**
- Always selects the lowest-rate bid within the ceiling (default 4.5%, configurable)
- Ties/near-ties within 0.1 percentage points default to SBI's own bid
- `requires_human_review` if the selected rate exceeds the ceiling OR the invoice value exceeds ₹5,00,000 (configurable)

**Agent 6 — Cash-Flow Forecast Agent:**
- Sentence format: `"₹{amount} available now, plus ₹{pending} expected in {days} days from {n} invoice(s) in auction."`
- Zero-state: `"₹{amount} available now. No invoices currently pending."`
- This format was one of two conflicting examples between the idea doc and the pitch deck — resolved in favor of the idea doc's version (more information-dense; see `tasks/todo.md` for the full note).

## Human Override & Audit Guardian

Every agent decision is wrapped by `guardian.audited()` (or `guardian.record_decision()` directly), which writes exactly one row to `audit_log` per call — timestamp, agent name, input hash, output, decision ID. This is enforced at the **database level**: `audit_log` has triggers that raise on any `UPDATE` or `DELETE`, not just an application-level convention. See `tests/services/test_guardian.py`.

Anything flagged `requires_human_review` is never auto-executed — it's created with `status='pending'` and only shows up under the dashboard's **Pending Approval** tab, where a human explicitly approves or rejects it.

## Running it

### Backend

```bash
python3 -m venv venv
./venv/bin/pip install fastapi "uvicorn[standard]" "sqlalchemy[asyncio]" asyncpg pydantic pydantic-settings pytest pytest-asyncio httpx anthropic python-dotenv

# Postgres must be running locally (or point DATABASE_URL at Supabase)
createdb sbi_nirantar
psql -d sbi_nirantar -f migrations/0001_init.sql
psql -d sbi_nirantar -f migrations/0002_bid_selection_status.sql

cp .env.example .env   # fill in DATABASE_URL if not using the local default

PYTHONPATH=. ./venv/bin/python scripts/seed.py   # single command — seeds 41 merchants and runs the hero flow live
./venv/bin/uvicorn app.main:app --reload --port 8000
```

Tests (need a second DB, `sbi_nirantar_test`, migrated the same way):

```bash
./venv/bin/python -m pytest tests/ -v
```

### Frontend

```bash
cd web
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:5173`. The hero merchant is pre-selected on load.

## Project structure

```
app/
├── main.py            FastAPI app, thin — wires routers only
├── config.py           All env-driven settings, one place
├── deps.py              FastAPI dependencies
├── routers/             Thin HTTP layer — no business logic
├── services/            All 6 agents + guardian + LLM polishing + orchestration
├── schemas/             Pydantic contracts — one file per agent
├── db/                  Models, session, query layer
└── core/errors.py        Typed domain exceptions
migrations/               Forward-only SQL, one file per logical change
scripts/seed.py            Single-command synthetic data + hero flow
tests/                    Mirrors app/, plus tests/routers for integration tests
web/                       SvelteKit + Tailwind dashboard
tasks/todo.md              Build plan, resolved conflicts, review notes
```

## Known simplifications (said out loud, not hidden)

- No login/auth system, per scope. The frontend only ever talks to the FastAPI backend; the Supabase/Postgres service credentials live server-side only.
- The frontend fetches data client-side (`$effect`) rather than through SvelteKit `load` functions. Defensible for a no-SEO, no-auth internal dashboard, but it's a deviation from the sveltekit.md stack convention worth knowing about if this codebase grows.
- The hero merchant's working-capital offer computes to ₹34,800, not the pitch deck's illustrative ₹35,000 — it's the honest output of the documented scoring formula on hand-picked (not reverse-engineered) signal data, not a number forced to match the narrative.
