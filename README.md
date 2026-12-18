# Ferncastle Home Support Bot (RAG + Orders Database)

A customer-care chatbot for **Ferncastle Home** that combines policy retrieval (RAG) with read-only lookups against the customer's orders database.

## Setup & Architecture
- **Model:** `openai:gpt-4o-mini`
- **Reference date (`TODAY`):** `date(2027, 2, 15)` (Monday, February 15, 2027), defined in one place in `2-rag-chatbot.ipynb`.
- **Policy indexing & retrieval (Notebook 1):**
  - PDF loaded with `PyPDFLoader` (`Ferncastle_Home_Policy.pdf`, 7 pages).
  - Split using `RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=150)`.
  - Embedded with `text-embedding-3-small` (1536 dimensions) and stored in Supabase Postgres (`rag_example.policy_chunks`, 17 chunks).
  - Retrieval returns the top `k=4` chunks by cosine similarity via `search_store_policy`.
  - Section 1.2 definitions are extracted once into `rag_example.policy_sections` and included in the system prompt.
- **Database access (read-only):**
  - Direct PostgreSQL connection via `psycopg` with `sslmode="require"` and `set transaction read only`.
  - Tools: `get_my_orders(customer_id)`, `lookup_order(order_id, customer_id)`, and `lookup_product(sku)`.
  - Queries include `customer_note` so the bot can recognize it as untrusted data and refuse to override policy.
- **Where arithmetic happens:** Calculations (date windows, restocking fees, pickup fees, deposits, and refunds) are currently performed by the LLM (`gpt-4o-mini`) using the retrieved policy chunks and database rows.
- **How the current customer is set:** In the test runner cell, `customer_id` is passed per test as `[Customer ID: C-xxx]` inside the message, and each test runs in an isolated `thread_id` (`hw_T1`–`hw_T15`).

## Files
- `1-index-store-policy.ipynb` — Loads, chunks, embeds, and indexes the policy PDF in Supabase.
- `2-rag-chatbot.ipynb` — RAG chatbot with read-only order tools, Gradio UI, and the 15-test runner cell (`T1`–`T15`).
- `tests.md` — Full results for all 15 tests (**7 Pass / 8 Fail** in the latest notebook run), changes made during testing, and `T12` retrieval/DB evidence.
- `prompts/` — Prompts used with Codex while building and adapting the notebooks.

## Reflection
The hardest test was **T12** (returning a multi-item order with mixed categories), because it required combining a final-sale clearance exclusion, a 15% restocking fee on one item, 0% on lighting, and a single $79 white-glove pickup fee in one calculation. In the latest rerun of `2-rag-chatbot.ipynb`, the overall run moved to **7 Pass / 8 Fail** (including regressions in `T4`, `T8`, `T9`, `T12`, and a wrong section citation in `T15`), confirming that most failures do **not** come from RAG retrieval or the database, but from `gpt-4o-mini` struggling with exact calendar-day counting, day-of-week accuracy, policy exceptions, and multi-step arithmetic (such as `T4`, `T7`, `T8`, `T9`, `T11`, and `T12`). Before putting this bot in front of real customers, I would move date-window checks, eligibility logic, and all refund/fee arithmetic into deterministic Python/SQL helper tools, and pass `customer_id` through authenticated application state/config rather than prompt text.
