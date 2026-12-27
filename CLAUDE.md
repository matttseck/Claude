# Matt & Vienna expense tracker

Single-file web app (`index.html`, no build step) for Matt and Vienna's shared expenses, hosted on
GitHub Pages from branch `claude/shared-expense-tracker-abvect` at https://matttseck.github.io/Claude/.
Develop and push on that branch only. Do not open a PR unless asked.

## Where the data lives
Firebase Realtime Database, node `expenses-data` = `{ sessions: [], expenses: [], lastUpdated }`.
The app syncs to it live on both phones. **The database URL is not stored in this repo** (rules are open,
so the URL is effectively a password). Read it from `$FIREBASE_DB_URL`; if unset, ask the user for it (they can find it in the app's Cloud Sync dialog or the Firebase console). Never write it to any file in the repo.
The session's network policy must allow the database host, or requests get a 403 from the proxy.

`python3 tools/fb.py show` prints counts and the HKD settlement; `python3 tools/fb.py add new.json [--apply]`
merges new expenses/sessions by id (dry run by default, backs up first, aborts if the app changed the data meanwhile).
Never delete or edit existing expenses unless the user asks. Show a table of what you will add and the
resulting settlement, get the user's OK, then `--apply`.

## Data model
- Session: `{id, name, note, defaultCurrency, settled, createdAt}`. Current: `japan2610` (Japan Oct 2026, settled), `korea2609` (Korea Sep 2026, settled), `mix2612` (Oct-Dec 2026 HK & trips, HKD, open), `vn2612` (Vietnam Dec 2026 Da Nang, open, NOT charged to Vienna yet). The tracker covers all shared spending, not just trips.
- Expense: `{id, sessionId, amount, currency, description, date (YYYY-MM-DD), paidBy: matt|vienna, forWhom: matt|vienna|both, splitRatio (Matt %, default 50), category, createdAt, hkd?}`.
- `hkd` = the HKD actually charged on a card statement for that expense. It is the settlement value. Without it the app
  converts at the average rate (sum hkd / sum amount per currency across all statement-backed expenses). Expenses in HKD need no `hkd`.
- Categories: groceries, dining, transport, utilities, housing, entertainment, health, shopping, subscriptions, travel, gifts, other.
- Firebase rejects `undefined`; omit absent keys.

## Conventions agreed with the user
- Do NOT record an expense when the payer and the person it is for are the same (Matt paid for Matt, Vienna for Vienna): no settlement effect.
- Record receipts item by item when who-it's-for differs; prices after coupons/discounts (spread a bill-wide coupon proportionally).
- Tax-free (refund) purchases: cost = price - 0.85 x tax (15% handling fee kept). For a 10%-tax-inclusive price that is price x (1 - 0.85/11). Korea VAT 10%, Japan 10% (8% food).
- Card slips often show only totals; ask who paid and who each item is for. Unmarked items default to "payer only" and are skipped.
- Cards: identify the payer by issuer or cardholder name on the statement. Never store card numbers (not even last 4 digits) in this public repo.
- PayPay history times are Hong Kong time (JST minus 1 hour).
- Statement HKD for one charge covering several entries: split in proportion to the foreign amounts.
- Final answer to the user is always a single HKD figure ("Vienna pays Matt HK$...") per session and overall.

## Open items (as of 2026-12-27)
- Everything on the user's cards is paid by Matt (the user), including cards in other names. Only ask who each line is for: split / Vienna only / Matt only. Unmarked lines are skipped (Matt only).
- Placeholder dates (statement month) on: HK Express HKD 6,694, Trip.com HKD 2,613.13 (net of 3,904.87 refund, Vienna only), Citysuper Southside 330, Skyliner JPY 4,620, MoneyHero x2, Mister Keen Sports, Wayfoong Fleur.
- Categories guessed "other": Centurion Hotel JPY 600, Shinseijidoshiya JPY 14,720, Pictlink JPY 550, six APIER charges (HK).
- Not added (unmarked, so skipped): The Temptation Hanoi VND 1,000,000, eVisa Vietnam VND 671,876. Unclear whether Trip.com HKD 3,052.24 and 2,613.13 belong in `vn2612`.
- Possible duplicate car park HKD 470 (BOC statement line vs Mox 30 Nov): only the Mox one was added.
- Older: Bic Camera statement JPY 46,189 vs receipt 47,189 (receipt kept); Korea 12-13 Sep lines on Matt's card may be incomplete.
- Hotels/flights in `japan2610` and `korea2609` were assumed paid by Matt with placeholder dates.

## Dev notes
- `index.html` has a Breakdown tab (`renderBreakdown`, `ledgerRows`): reconciliation checks, bars by category/session/place(currency)/month/payer, sortable ledger with CSV export. Session pages have a sort menu and a per-line "Vienna owes Matt" figure.
- Test the app with Playwright (`/opt/pw-browsers/chromium`): load `file:///.../index.html`, import JSON via `#file-input`.
- After pushing, Pages rebuilds in about a minute; browsers cache it, so use a `?v=N` query to bypass.
- Sync code lives at the bottom of `index.html` (`initSync`, `pushToRemote`); a `?sync=<db url>` link configures a new device.

## Batch workflow (agreed 2026-12-26)
1. User sends screenshots of transactions. List the transactions one by one in a numbered table (date, description, amount, card/payer).
2. The user replies per line with "split" or "Vienna only" (or "Matt only"). Payer = card owner unless told otherwise. Do not guess; ask on unclear lines.
3. Show the resulting additions and the HKD settlement, get OK, then `tools/fb.py add --apply`.
4. After every `--apply`, append an entry to `LOG.md` (date, what was added, counts, settlement) and commit + push on the dev branch,
   so the repo always shows when the data was last updated. Never put the database URL or itemised data in the log (the repo is public).
5. At the start of a session, read `LOG.md` to say when we last updated.
