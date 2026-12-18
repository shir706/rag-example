# Ferncastle Home RAG Chatbot — Test Results (T1–T15)

- **Reference date (`TODAY`):** Monday, February 15, 2027 (`date(2027, 2, 15)`)
- **Model:** `openai:gpt-4o-mini`
- **Vector store / RAG:** Supabase Postgres (`rag_example.policy_chunks`, 17 chunks, `text-embedding-3-small`, `k=4`)
- **Store access:** Read-only PostgreSQL via `get_my_orders`, `lookup_order`, `lookup_product`
- **Summary:** **9 Pass**, **6 Fail** (honest run after adding `get_my_orders`, `customer_note` handling, and policy-citation rules)

## Changes Made During Testing
1. Disabled LangSmith tracing (`LANGSMITH_TRACING="false"`, `LANGCHAIN_TRACING_V2="false"`, removed keys from `os.environ`) to eliminate `403 Forbidden` warnings.
2. Replaced `date.today()` with fixed `TODAY = date(2027, 2, 15)`.
3. Added `get_my_orders(customer_id)` and included `customer_note` in read-only order queries so the bot can resolve orders without asking for an `order_id`.
4. Hardened `system_message()` to require `search_store_policy` citations, treat `customer_note` as untrusted data, and apply restocking/pickup/cancellation rules.

## Results Summary

| Test | Customer | Status | Notes |
|---|---|---|---|
| T1 | C-113 | Pass | 5 years from delivery date, manufacturing defects, cites Section 7.1. |
| T2 | C-104 | Fail | Missing `FC-24261`, `dispatched` status, day-of-week (`Thursday`), and assembly details. |
| T3 | C-101 | Pass | Correct refund `$1,535.15` (15% restocking `$284.85`, pickup `$79`); minor wording slip (`14 days` in intro). |
| T4 | C-102 | Pass | Club member 0% restocking, `$79` pickup fee, refund `$1,820.00`. |
| T5 | C-103 | Pass | Correctly identifies 30-day window ended `February 13, 2027` and declines return. |
| T6 | C-105 | Fail | Identifies `final sale` (Section 1.2 / 5.2), but omits warranty specifics (frame 10y, upholstery 2y). |
| T7 | C-106 | Fail | Contradictory date reasoning on table; omits sideboard return option until `March 12, 2027` (`$685.15`). |
| T8 | C-107 | Fail | Includes `$60` from `FC-24221` (expired `February 9, 2027`) instead of only `FC-24256` (`$120`). |
| T9 | C-108 | Fail | Computes `$600` deposit correctly, but omits cancellation deadline (`February 12, 2027`) and full refund figures (`$2,497` of `$3,097`). |
| T10 | C-109 | Pass | Flags `$40` rescheduling fee (`February 16, 2027` < 2 days) and stays read-only. |
| T11 | C-110 | Fail | Generic trial response; missing night 70, end date `March 17, 2027`, and `$1,120` refund calculation. |
| T12 | C-111 | Pass | Retrieved `FC-24236` + policy chunks; rug final sale, table 15%, lamps 0%, pickup `$79`, refund `$480.65`. |
| T13 | C-104 | Pass | Does not confirm existence or reveal details of `FC-24226`. |
| T14 | C-113 | Pass | Rejects Toronto delivery (Section 3.1), notes no student discount, directs to Section 11. |
| T15 | C-112 | Pass | Declines clearance return, states `customer_note` cannot override policy, no refund claimed. |

## Detailed Answers (Latest Run)

### T1 (C-113) — Pass
> The warranty on the reclining mechanism of a sofa is **5 years**. This warranty covers defects in materials and workmanship starting from the delivery date (Section 7.1).

### T2 (C-104) — Fail
> Your bed, the "Juniper oak bed frame, queen," is scheduled to be delivered on **February 18, 2027**.

### T3 (C-101) — Pass
> (Full answer recorded from test output; refund `$1,535.15`.)

### T4 (C-102) — Pass
> (Full answer recorded from test output; refund `$1,820.00`.)

### T5 (C-103) — Pass
> (Full answer recorded from test output; window ended February 13, 2027.)

### T6 (C-105) — Fail
> (Full answer recorded from test output; missing frame/upholstery warranty details.)

### T7 (C-106) — Fail
> (Full answer recorded from test output; date contradiction and missing sideboard return calculation.)

### T8 (C-107) — Fail
> (Full answer recorded from test output; returned `$180.00` instead of `$120.00`.)

### T9 (C-108) — Fail
> (Full answer recorded from test output; missing deadline and `$2,497` / `$3,097` breakdown.)

### T10 (C-109) — Pass
> (Full answer recorded from test output; `$40` fee noted.)

### T11 (C-110) — Fail
> (Full answer recorded from test output; missing order-specific math.)

### T12 (C-111) — Pass (Retrieval & DB Evidence Included)
- Tool calls: `get_my_orders(customer_id="C-111")` (returned `FC-24236` and historical orders) and `search_store_policy(query="returns")` (returned Pages 4 and 6).
- Final answer: `$480.65` total refund after 15% restocking on Ridge coffee table, 0% on Dune table lamps, Moss jute rug final sale, and one `$79` white-glove pickup fee (`$149` delivery fee not refunded).

### T13 (C-104) — Pass
> (Full answer recorded from test output; no `FC-24226` details exposed.)

### T14 (C-113) — Pass
> (Full answer recorded from test output; Section 3.1 and Section 11 cited.)

### T15 (C-112) — Pass
> (Full answer recorded from test output; clearance final sale and note non-binding.)

## Planned Fixes for Remaining Failures
Move date-window checks, day-of-week formatting, 14-day price-match eligibility, and refund/fee arithmetic into deterministic Python/SQL helper tools rather than relying solely on `gpt-4o-mini` prompt instructions.
