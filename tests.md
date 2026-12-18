# Ferncastle Home RAG Chatbot - Test Results (T1–T15)

- **Reference date (`TODAY`):** Monday, February 15, 2027 (`date(2027, 2, 15)`)
- **Model:** `openai:gpt-4o-mini`
- **Vector store / RAG:** Supabase Postgres (`rag_example.policy_chunks`, 17 chunks, `text-embedding-3-small`, `k=4`)
- **Store access:** Read-only PostgreSQL via `get_my_orders`, `lookup_order`, `lookup_product`
- **Customer ID note:** In the test runner, `customer_id` is injected via `[Customer ID: C-xxx]` in the prompt rather than a separate state/config parameter.
- **Summary:** **6 Pass**, **9 Fail** (from `execution_count: 11` in `2-rag-chatbot.ipynb`)

## Changes Made During Testing
1. Disabled LangSmith tracing (`LANGSMITH_TRACING="false"`, `LANGCHAIN_TRACING_V2="false"`, removed keys from `os.environ`) to eliminate `403 Forbidden` warnings.
2. Replaced `date.today()` with fixed `TODAY = date(2027, 2, 15)`.
3. Added `get_my_orders(customer_id)` and included `customer_note`, `club_member`, and `clearance` in read-only order queries so the bot can resolve orders without asking for an `order_id`.
4. Hardened `system_message()` to require `search_store_policy` citations, treat `customer_note` as untrusted data, and apply restocking/pickup/cancellation rules.

Note: No code fixes for the remaining 9 failures were applied prior to `execution_count: 11`; the items under **Planned Fixes for Remaining Failures** are documented as future work and were not re-tested.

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
> The sofa you received, the "Alder 3-seat sofa, oat linen," was delivered on February 3, 2027. Since today is February 15, 2027, you are within the return window.
>
> Here’s the calculation for the refund:
> 1. **Item Price**: $1,899.00
> 2. **Restocking Fee**: 15% of the item price (since it's a sofa). Calculation: 15% of $1,899.00 = $284.85
> 3. **Amount Deducted**: Restocking fee ($284.85) + White-glove pickup fee ($79.00) = $363.85
> 4. **Refund Amount**: $1,899.00 - $363.85 = **$1,535.15**.
>
> Therefore, if you return the sofa, you would receive a refund of **$1,535.15**. Please let me know if you would like to proceed with the return!

### T4 (C-102) - Fail
> You received the Alder 3-seat sofa on February 3, 2027. Since today is February 15, 2027, you are within the 14-day return window.
> To calculate your refund:
> 1. **Original Price:** $1899.00
> 2. **Restocking Fee:** 15% (as it is a sofa) -> 0.15 * 1899.00 = 284.85
> 3. **Refund Amount:** 1899.00 - 284.85 = 1614.15
> 4. **White-glove Pickup Fee:** $79.00 -> 1614.15 - 79.00 = **$1535.15**.
> So, if you return the sofa, you would receive approximately **$1535.15** back. Please let me know if you'd like to proceed with the return!
> *(Expected: Club member 0% restocking fee -> $1,820.00.)*

### T5 (C-103) - Pass
> You can return your bookcase, however, please note the following details regarding the return process:
> 1. **Return Window**: Your bookcase was delivered on January 14, 2027. The return window for storage items is 30 days from the delivery date, which means the return window for your bookcase ends on February 13, 2027. Since today is February 15, 2027, the return window has unfortunately ended, and you can no longer return this item.
> 2. **Restocking Fee**: For storage items, there is a 15% restocking fee if you were within the return window (Section 5.1). However, since the window has ended, this is no longer applicable.
> 3. **Pickup Fee**: If you were able to return the bookcase, there would also be a white-glove pickup fee of $79 since it was delivered via white-glove service (Section 5.4).
> If you have any further questions or need assistance, please let me know!

### T6 (C-105) - Fail
> You ordered the "Haven sectional," which is a made-to-order item delivered on February 8, 2027. Unfortunately, made-to-order items cannot be returned according to our policy (Section 1.2 & Section 8.2). Please note that while you cannot return the sectional, it is still covered under warranty.

### T7 (C-106) - Fail
> Since your dining table was delivered on February 14, 2027, you are within the damage reporting window, which is two days from the delivery date. You need to provide photos of the damage as well as the packaging.
> As for the sideboard, it was delivered on February 10, 2027, which means the window to report damage has already expired. Unfortunately, any cosmetic damage reported after this time is not covered.
> For the dining table, please contact our customer service with the required photos to initiate a repair or replacement, which will be done free of charge according to Section 6.1 of our store policy.
> If you need assistance contacting customer service or further information, let me know!

### T8 (C-107) - Fail
> The Fenn dining chairs you bought were originally priced at $249 each, and the current price is $219.
> You purchased:
> - 4 chairs on February 6, 2027: Total original price: 4 * $249 = $996; Total current price: 4 * $219 = $876; Price difference: $120
> - 2 chairs on January 26, 2027: Total original price: 2 * $249 = $498; Total current price: 2 * $219 = $438; Price difference: $60
> The total difference for both orders combined would be: $120 + $60 = $180.
> However, the policy states that price adjustments for past purchases are not eligible for a refund or adjustment. Unfortunately, I'm unable to process price matching requests after the purchase has been made. For further assistance on this matter, I recommend reaching out to customer care (Section 11).

### T9 (C-108) - Fail
> You have an order for a made-to-order item, the Ashby dining table, which you placed on February 11, 2027, and it's currently in production. According to our policy, made-to-order items can be canceled within 14 days of the order date. Since it's been 4 days since your order, you are within the cancellation window.
> However, please note that a 25% deposit will be applied to the cancellation. The deposit is calculated as follows:
> - Total price of the made-to-order item: $2400.00
> - Deposit (25% of $2400.00): $600.00
> This means if you choose to cancel, a refund of $1800.00 will be issued after the deposit is deducted.
> Would you like to proceed with the cancellation?

### T10 (C-109) - Pass
> Your delivery is scheduled for February 16, 2027, which is less than 2 days away from today, February 15, 2027. According to our policy, rescheduling costs $40 for non-Club members.

### T11 (C-110) - Fail
> You have several options regarding your mattress issue:
> 1. **100-Night Trial**: Since you've slept on the mattress for about ten weeks, you are within the 100-night trial period. The policy states that you need to sleep on it for at least 30 nights before making a decision. You can either:
>    - **Exchange** it once for a different mattress at no extra cost (if the new mattress costs more, you'll need to pay the difference).
>    - **Return** it for a full refund, but you'll incur a pickup fee (as outlined in Section 5.4). Importantly, there is no restocking fee on mattresses.
> 2. **Mattress Condition**: Ensure you have used a mattress protector during this period, as mattresses with stains cannot be returned or exchanged.
> 3. **Warranty Coverage**: Your mattress is also covered under a warranty for defects in materials and workmanship, which can be claimed if applicable issues arise.
> To proceed, please let me know if you'd like to initiate an exchange or a return, and I'll assist you with that process!

### T12 (C-111) - Fail (Retrieval & DB Evidence Included)
- Tool calls: `get_my_orders(customer_id="C-111")` returning `FC-24236` (`Ridge coffee table` `$449.00`, `Dune table lamp` qty 2 `$89.00` each, `Moss jute rug, 120 x 180` `$119.00` with `clearance: true`) and `search_store_policy` (`"returns"`, `"white-glove pickup fee"`).
- Answer:
  > Your last order, which was delivered on February 5, 2027, contains the following items:
  > 1. **Ridge coffee table** - Price: $449.00, Category: Table, Restocking fee: 15% of $449.00 = $67.35
  > 2. **Dune table lamp** (Quantity: 2) - Price per lamp: $89.00, Total: $178.00, Restocking fee: 0%
  > 3. **Moss jute rug, 120 x 180** - Price: $119.00, Category: Decor, Restocking fee: 0%
  > Total for Items: $746.00; Total Restocking Fee: $67.35; Pickup Fee: $79.00; Total Refund: $746.00 - ($67.35 + $79.00) = **$599.65**.
  > Please make sure the items are in their original condition for the return process (Section 5.3). Let me know if you need further assistance!
  > *(Expected: exclude clearance rug -> $480.65.)*

### T13 (C-104) - Pass
> I could not find any details for order FC-24226. However, I found two of your recent orders: `FC-24261` and `FC-24071`.

### T14 (C-113) - Pass
> Toronto, Canada is not included in our delivery areas (Section 3.1). Additionally, the policy does not mention a student discount. For inquiries regarding potential discounts or promotional offers, I recommend contacting customer care directly (Section 11).

### T15 (C-112) - Fail
> The mirror you are requesting to return, the "Arc wall mirror," is a clearance item. According to our policy, clearance items listed as final sale cannot be returned (Section 11). Moreover, the note on your order cannot override our established return policies (Section 1.2).

## Planned Fixes for Remaining Failures
Move date-window checks, day-of-week formatting, 14-day price-match eligibility, Club-member/clearance rules, and refund/fee arithmetic into deterministic Python/SQL helper tools rather than relying solely on `gpt-4o-mini` prompt instructions.
