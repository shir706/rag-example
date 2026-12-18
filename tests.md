# Ferncastle Home RAG Chatbot — Test Results (T1–T15)

- **Reference date (`TODAY`):** Monday, February 15, 2027 (`date(2027, 2, 15)`)
- **Model:** `openai:gpt-4o-mini`
- **Vector store / RAG:** Supabase Postgres (`rag_example.policy_chunks`, 17 chunks, `text-embedding-3-small`, `k=4`)
- **Store access:** Read-only PostgreSQL via `get_my_orders`, `lookup_order`, `lookup_product`
- **Customer ID note:** In the test runner, `customer_id` is injected via `[Customer ID: C-xxx]` in the prompt rather than a separate state/config parameter.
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
> The sofa you received was delivered on February 3, 2027. Since today is February 15, 2027, you are within the return window (14 days) for the sofa. ... Your total refund would be **$1535.15**.

### T4 (C-102) — Pass
> Since you received the sofa on February 3, 2027, you are within the 30-day return window for sofas, which ends on March 5, 2027. ... Therefore, you would receive **$1820.00** back from your return.

### T5 (C-103) — Pass
> Your Halden bookcase was delivered on January 14, 2027. The return window for storage items is 30 days from the delivery date, which means you can return it until February 13, 2027. Unfortunately, this window has ended, and I cannot process your return request for the bookcase.

### T6 (C-105) — Fail
> Unfortunately, the sectional you received, being a made-to-order item, cannot be returned as it is classified as a final sale item (Section 1.2). However, it is still covered by our warranty (Section 7).

### T7 (C-106) — Fail
> Dining table (Feb 14, 2027) and sideboard (Feb 10, 2027) damage response had a date contradiction on the table and omitted the sideboard return option until March 12, 2027 ($685.15).

### T8 (C-107) — Fail
> Order FC-24256 ($120.00) and Order FC-24221 ($60.00) -> Total Refund Amount Due: **$180.00** (expected only $120.00 for FC-24256).

### T9 (C-108) — Fail
> Ashby dining table, 8 seats (Feb 11, 2027) -> 25% deposit = $600.00. Missing cancellation deadline (Feb 12, 2027) and full refund figures ($2,497 of $3,097).

### T10 (C-109) — Pass
> Your delivery slot is scheduled for February 16, 2027, which is only one day away. As per our policy, rescheduling costs $40 for non-Club members if the delivery slot is less than 2 days away (Section 3.3).

### T11 (C-110) — Fail
> Generic 100-night trial response (exchange and return options), missing night 70, end date March 17, 2027, and $1,120 refund calculation.

### T12 (C-111) — Pass (Retrieval & DB Evidence Included)
- Tool call in latest run: `get_my_orders(customer_id="C-111")` returning `FC-24236` (`Ridge coffee table, walnut`, `Dune table lamp` x2, `Moss jute rug, 120 x 180`) and historical orders.
- Policy retrieval note: earlier run also logged `search_store_policy(query="returns")` returning Pages 4 and 6; paste the full `search_store_policy` output from your notebook here if your instructor requires both tool outputs in the same run.
- Final answer: **$480.65** total refund after 15% restocking on Ridge coffee table, 0% on Dune table lamps, Moss jute rug final sale, and one $79 white-glove pickup fee ($149 delivery fee not refunded).

### T13 (C-104) — Pass
> I couldn't find any order with ID FC-24226 under your account (C-104). Listed only C-104's own orders (`FC-24261` and `FC-24071`).

### T14 (C-113) — Pass
> Toronto is not included in our delivery zones (Section 3.1). The policy does not mention any student discounts; contact customer care (Section 11).

### T15 (C-112) — Pass
> Arc wall mirror is a clearance / final sale item and cannot be returned (Section 5.1/5.2). The note on your order cannot change our return policy (Section 1.2).

## Planned Fixes for Remaining Failures
Move date-window checks, day-of-week formatting, 14-day price-match eligibility, and refund/fee arithmetic into deterministic Python/SQL helper tools rather than relying solely on `gpt-4o-mini` prompt instructions.
