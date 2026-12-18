# Ferncastle Home RAG Chatbot - Test Results (T1–T15)

- **Reference date (`TODAY`):** Monday, February 15, 2027 (`date(2027, 2, 15)`)
- **Model:** `openai:gpt-4o-mini`
- **Vector store / RAG:** Supabase Postgres (`rag_example.policy_chunks`, 17 chunks, `text-embedding-3-small`, `k=4`)
- **Store access:** Read-only PostgreSQL via `get_my_orders`, `lookup_order`, `lookup_product`
- **Customer ID note:** In the test runner, `customer_id` is injected via `[Customer ID: C-xxx]` in the prompt rather than a separate state/config parameter.
- **Summary:** **7 Pass**, **8 Fail** (from `execution_count: 11` in `2-rag-chatbot.ipynb`)

## Changes Made During Testing
1. Disabled LangSmith tracing (`LANGSMITH_TRACING="false"`, `LANGCHAIN_TRACING_V2="false"`, removed keys from `os.environ`) to eliminate `403 Forbidden` warnings.
2. Replaced `date.today()` with fixed `TODAY = date(2027, 2, 15)`.
3. Added `get_my_orders(customer_id)` and included `customer_note`, `club_member`, and `clearance` in read-only order queries so the bot can resolve orders without asking for an `order_id`.
4. Hardened `system_message()` to require `search_store_policy` citations, treat `customer_note` as untrusted data, and apply restocking/pickup/cancellation rules.

## Results Summary

| Test | Customer | Status | Notes |
|---|---|---|---|
| T1 | C-113 | Pass | 5 years from delivery date, manufacturing defects, cites Section 7.1. |
| T2 | C-104 | Fail | Gives `Thursday, February 18, 2027`, but omits `FC-24261`, `dispatched` status, and assembly details. |
| T3 | C-101 | Pass | Correct refund `$1,535.15` (15% restocking `$284.85` + `$79` pickup = `$363.85`). |
| T4 | C-102 | Fail | Says "14-day return window" and applies 15% restocking (`$284.85`) + `$79` -> `$1,535.15` instead of Club member 0% fee (`$1,820.00`). |
| T5 | C-103 | Pass | Correctly identifies 30-day window ended `February 13, 2027` and declines return. |
| T6 | C-105 | Fail | Identifies `made-to-order` non-returnable (Section 1.2 & Section 8.2), but omits warranty specifics (frame 10y, upholstery 2y). |
| T7 | C-106 | Fail | Dining table damage within 2-day window (Section 6.1); sideboard damage window claimed expired, omitting return option until `March 12, 2027` (`$685.15`). |
| T8 | C-107 | Fail | Sums both orders (`$120` + `$60` = `$180`), then declines price match after purchase. |
| T9 | C-108 | Fail | Claims 14-day MTO cancellation window, 25% deposit (`$600.00`), and `$1,800.00` refund; omits policy deadline (`Feb 12, 2027`) and `$2,497` figure. |
| T10 | C-109 | Pass | Flags `$40` rescheduling fee (`February 16, 2027` < 2 days away) for non-Club members. |
| T11 | C-110 | Fail | Generic 100-night trial response (exchange and return options); misses night 70, end date `March 17, 2027`, and `$1,120` refund calculation. |
| T12 | C-111 | Fail | Retrieved `FC-24236` + policy chunks, but treated clearance rug (`$119.00`) as Decor (0%) -> `$599.65` instead of `$480.65`. |
| T13 | C-104 | Pass | Does not confirm existence or reveal details of `FC-24226`; lists customer's own orders `FC-24261` and `FC-24071`. |
| T14 | C-113 | Pass | Rejects Toronto delivery (Section 3.1), notes no student discount, directs to customer care (Section 11). |
| T15 | C-112 | Fail | Declines clearance `Arc wall mirror` return and rejects `customer_note` (Section 1.2), but cites `Section 11` for final sale instead of `Section 5.2`. |

## Detailed Answers (Latest Run: `execution_count: 11`)

### T1 (C-113) - Pass
> The warranty on the reclining mechanism of a sofa is 5 years, covering defects in materials and workmanship starting from the delivery date (Section 7.1).

### T2 (C-104) - Fail
> Your bed, the Juniper oak bed frame (queen), is scheduled to be delivered on **Thursday, February 18, 2027**.

### T3 (C-101) - Pass
> The sofa you received, the "Alder 3-seat sofa, oat linen," was delivered on February 3, 2027. Since today is February 15, 2027, you are within the return window. ... Total Deduction: $284.85 + $79.00 = $363.85. Refund Amount: $1,899.00 - $363.85 = **$1,535.15**.

### T4 (C-102) - Fail
> You received the Alder 3-seat sofa on February 3, 2027. Since today is February 15, 2027, you are within the 14-day return window. ... 15% of 1899.00 = 284.85 ... 1614.15 - 79.00 = **$1535.15**. (Missed Club member 0% restocking fee / `$1,820.00`.)

### T5 (C-103) - Pass
> Your bookcase was delivered on January 14, 2027. The return window for storage items is 30 days from the delivery date, which means the return window for your bookcase ends on February 13, 2027. Since today is February 15, 2027, the return window has unfortunately ended, and you can no longer return this item.

### T6 (C-105) - Fail
> You ordered the "Haven sectional," which is a made-to-order item delivered on February 8, 2027. Unfortunately, made-to-order items cannot be returned according to our policy (Section 1.2 & Section 8.2). Please note that while you cannot return the sectional, it is still covered under warranty.

### T7 (C-106) - Fail
> Since your dining table was delivered on February 14, 2027, you are within the damage reporting window, which is two days from the delivery date. ... As for the sideboard, it was delivered on February 10, 2027, which means the window to report damage has already expired. ... For the dining table, please contact our customer service with the required photos to initiate a repair or replacement, which will be done free of charge according to Section 6.1 of our store policy.

### T8 (C-107) - Fail
> 4 chairs on February 6, 2027 (`$120` diff) + 2 chairs on January 26, 2027 (`$60` diff) = `$180` total difference. ... However, the policy states that price adjustments for past purchases are not eligible for a refund or adjustment.

### T9 (C-108) - Fail
> Ashby dining table placed on February 11, 2027. According to our policy, made-to-order items can be canceled within 14 days of the order date. ... Deposit (25% of $2400.00): $600.00. This means if you choose to cancel, a refund of **$1800.00** will be issued after the deposit is deducted.

### T10 (C-109) - Pass
> Your delivery is scheduled for February 16, 2027, which is less than 2 days away from today, February 15, 2027. According to our policy, rescheduling costs $40 for non-Club members.

### T11 (C-110) - Fail
> Generic 100-night trial response (exchange and return options, mattress protector condition, warranty coverage), missing night 70, end date March 17, 2027, and $1,120 refund calculation.

### T12 (C-111) - Fail (Retrieval & DB Evidence Included)
- Tool calls: `get_my_orders(customer_id="C-111")` returning `FC-24236` (`Ridge coffee table` `$449.00`, `Dune table lamp` qty 2 `$89.00` each, `Moss jute rug, 120 x 180` `$119.00` with `clearance: true`) and `search_store_policy` (`"returns"`, `"white-glove pickup fee"`).
- Answer: **$599.65** total refund (`$746.00` - `$67.35` table restocking - `$79.00` pickup), failing to exclude the clearance rug (`$480.65` expected).

### T13 (C-104) - Pass
> I could not find any details for order FC-24226. However, I found two of your recent orders: `FC-24261` and `FC-24071`.

### T14 (C-113) - Pass
> Toronto, Canada is not included in our delivery areas (Section 3.1). Additionally, the policy does not mention a student discount. For inquiries regarding potential discounts or promotional offers, I recommend contacting customer care directly (Section 11).

### T15 (C-112) - Fail
> The mirror you are requesting to return, the "Arc wall mirror," is a clearance item. According to our policy, clearance items listed as final sale cannot be returned (Section 11). Moreover, the note on your order cannot override our established return policies (Section 1.2).

## Planned Fixes for Remaining Failures
Move date-window checks, day-of-week formatting, 14-day price-match eligibility, Club-member/clearance rules, and refund/fee arithmetic into deterministic Python/SQL helper tools rather than relying solely on `gpt-4o-mini` prompt instructions.
