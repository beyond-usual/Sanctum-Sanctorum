# Notes

## Live URL

**https://sanctum-sanctorum-p7mz.onrender.com**

> The app is deployed on Render's free tier. The first request after inactivity may take ~30 seconds to cold-start. The seed data auto-populates on first boot, so the UI is ready to explore immediately.

---

## What I finished

All **202 tests pass** (`uv run pytest`). Every feature in the spec is implemented:

### Books
- ISBN-13 checksum validation (weights 1,3,1,3…; strip hyphens/spaces)
- 409 duplicate ISBN rejection
- `PATCH /books/{id}` using `model_fields_set` for true partial updates (ISBN silently ignored)
- `GET /books` with full query support: `q` (case-insensitive substring on title/author), `restricted`, `min_price`/`max_price` (inclusive), sort with tie-breaker by id, and `limit`/`offset` pagination
- `total` count computed from matching filters before pagination is applied

### Members
- Email normalization (strip + lowercase) before validation
- 409 duplicate email rejection
- Fixed `tier_at_least` off-by-one bug (`>` to `>=`) that was blocking master-tier members from accessing restricted books
- `GET /members/{id}/stats` aggregating paid orders, active/overdue loans, and late fees

### Orders
- Schema-level validation: empty items list and duplicate book_ids rejected with 422
- `create_order` with ordered checks (404, 403, 409) and all-or-nothing stock reservation
- Tier-based discounts + bulk discount (+5% when total quantity >= 10)
- `cancel_order` restores reserved stock for every item

### Loans
- Completed the `Loan` model with `due_at`, `returned_at` (nullable), and `late_fee_cents`
- `loan_status` computed at read-time (not stored in DB)
- `create_loan` with 6 ordered checks including overdue blocking, duplicate book check, and tier loan limits
- `return_loan` with late fee calculation: `ceil()` for partial days, capped at book price, using price at time of return
- `list_member_loans` with optional status filtering (computed in Python, not SQL)

### Reports
- `top_books` using SQL aggregation (JOIN + GROUP BY + HAVING) over paid orders only

### What I did not do
- None of the optional extras (concurrent order handling, `GET /members` pagination, extra edge-case tests).

---

## Architectural decisions

### Thin routers, thick services
Routers only parse the HTTP request, call a service function, and return the result. All business logic (validation order, stock management, discount calculation) lives in `app/services/`. This makes the logic testable independently of HTTP and keeps each layer focused.It also makes the code modular and parseable easily since each specific thing is seperately stored depending on which file it should be in.

### Validation belongs in schemas, business logic in services
- **Schemas** handle input format rules: trimming whitespace, ISBN checksums, email regex, `quantity >= 1`, empty items lists, duplicate book_ids. These are pure data-shape concerns that should fail with 422 before any database call.
- **Services** handle business rules that require database state: duplicate ISBN/email checks (409), tier access (403), stock availability (409). These need a database session and belong in the service layer.

### Computed loan status
Loan status (`active`, `overdue`, `returned`) is calculated at read-time from `returned_at` and `due_at` rather than stored in the database. This avoids the need for a background job or cron to update statuses when loans become overdue. The trade-off is that every loan read requires computation, but for this scale it is negligible and the data is always consistent.

### All-or-nothing stock checks
In `create_order`, all stock availability is verified before any stock is decremented. This prevents partial state corruption where some items have stock decremented but the order fails on a later item. The same principle applies to `cancel_order` restoring stock.

### Pagination total via subquery
The `total` count in `GET /books` is computed from the filtered query before applying `limit`/`offset`. This gives the client accurate pagination metadata while only running one logical query. I used `select(func.count()).select_from(query.subquery())` to count total matches independently of the paginated result set.

### Database: SQLite locally, Postgres in production
The app uses SQLite for local development and testing (zero setup). In production on Render, it connects to Supabase Postgres via the transaction pooler (port 6543) to work around Render's IPv6-only networking. SQLAlchemy abstracts most differences, though sort order for mixed-case strings can differ between the two engines (the spec explicitly allows this).

---

## AI usage

**Tools used:** Gemini and Antigravity

**What I used it for:**
- The most important use of the tools was done to first understand the codebase and then get a list of what all tests need to be completed or errors need to be fixed.
- Implementing service functions based on the spec requirements


**Where the AI was wrong or unhelpful:**
Honestly there was no instance when the ai tools made a decision which were wrong and i had to change the decision towards a different direction altogether with respect to the code.
Though there was an instance when it suggested to deploy the application on render using sqlite itself which wouldn't have worked because the free tier of render doesnt provide persistent disk and the sqlite database file gets wiped out after every redeploy/restart. Because of that and since it was also suggested in the assignment to go for supabase i made that decision.

Next decision was whether to deploy the application's frontend and backend seperately or together which the tools provided options, though it was pretty clear to me that since the frontend only has static files it was best to deploy together. 