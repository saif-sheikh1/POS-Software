# POS Software (artifact app) — Vercel port

A Vercel-deployable form of the **actual POS Software artifact app**, ported
from the saved Version 1 copy at
`workspace/pos-backups/pos-software-version-1-20261031/` (2026-10-31).
It is the same React client and the same server actions — not the standalone
v2 rebuild that was deployed earlier and rejected.

**Nothing here touches the live Muse artifact or the backup.** The backup was
copied once, read-only; all work happened in this directory. No business data
was copied: the backup's `app.db` was deliberately excluded, so this port
starts with **fresh empty data** on first deploy.

## What was preserved exactly

- The whole client: `client/src/App.tsx` (all screens/flows), `api.ts`,
  `main.tsx`, `theme.css` — only the three `@hatch/space-sdk/client` import
  lines were swapped to the local `./space-client` shim.
- All **43** server actions in `server/src/actions.ts` (39 from the backup —
  the brief said 40; the code defines 39, see "Count note" below — plus 3
  added 2026-11-08: `requestPasswordReset`, `resetPasswordWithCode`,
  `adminResetAllData`; see `FORGOT-PASSWORD-WIPE-NOTES.md` — plus 1 added
  2026-11-09: `restockProduct`; see `RESTOCK-NOTES.md`) with identical zod
  request/response schemas, handler logic, plan rules (trial/basic/standard/
  pro, prices 0/1999/3999/6999), PBKDF2 password hashing (`s2$` format),
  30-day DB sessions, credit guards, money/P&L computations, and the
  one-time Super Admin setup semantics (setup card only while no *usable*
  Super Admin exists, including reclaiming a disabled legacy pilot row).
- The drizzle schema (`server/src/schema.ts`, 15 tables) and all 6 drizzle
  migrations (0001–0006) verbatim, embedded into `server/src/migrations.ts`.

## Added afterwards: the two post-backup 2026-10-31 build features

The Version 1 backup predates the 2026-10-31 main-artifact build, so these
two features were re-implemented faithfully in the port (same behavior
spec, same messages where known) rather than copied from the backup:

- **Package dates control** (migration `drizzle/0007_package_dates.sql`,
  embedded like the rest): `businesses.package_start` / `package_end`
  (Pakistan calendar dates, YYYY-MM-DD). Super Admin sets them via
  `adminUpdateBusiness` (`packageStartDate`/`packageEndDate`) or
  `updateSettings` (Super Admin only); the admin panel has a First day /
  Last day + "Set dates" / "Clear dates" control per business, and the
  shop's Plan tab shows a Starts row (plus Ends and the window status).
  Outside the window the shop can view but cannot change anything that
  `assertUsable` already gates (orders, stock-in, due collections,
  supplier payments, expenses, products, etc.), with a starts/expired
  notice in the banner and on the Plan tab. Empty start clears the whole
  window; end before start is rejected; owners setting their own dates
  are refused ("Package dates are set by Super Admin." / "Super Admin
  only"). Renew (+30 days), suspend and reactivate work alongside.
  Scope note: the reference standalone v2 implementation gated only
  money/stock actions (orders, stock-in, payments, expenses); this port
  gates through the existing `assertUsable`, which is the stricter
  view-only reading — catalog edits are also blocked while the window
  is closed. Staff/profile/settings actions were already ungated for
  suspension/expiry and stay ungated, as before.
- **Bold palette** (`client/src/theme.css`, Muhammad's own palette,
  2026-12-01, supersedes navy palette 2): white `#FFFFFF` background,
  black `#000000` ink and header band, orange `#FF5722` action color
  (primary buttons, prices, totals, active tabs — black buttons turn
  orange on hover), amber `#FFC107` highlight (stat-card top bars,
  package banners, badges, the dues figure on the black header),
  grey `#9E9E9E` borders and secondary labels. Amber and orange sit
  on black or carry black text wherever they are fills; amber text on
  white uses a deepened `#7A5B00` (`--amber-ink`) so nothing goes low
  contrast. Black header band with white business name, amber
  Today's-sales, orange dues, and an orange→amber→orange stripe;
  orange login tabs and submit buttons; thick orange/amber/black/grey
  top bars on dashboard and money cards; solid amber package banners
  with black text. Archivo display font, system-ui body, 14px radius.
  The same palette is used in both system modes. Red `#D32F2F` stays
  for suspended/errors. No navy, cyan, indigo, emerald, blue or gold
  token — and no bold green, burnt orange, yellow, mauve or peach
  token — remains in the theme or the built CSS. Design source:
  Muhammad's palette image (2026-12-01); see `RESTOCK-NOTES.md`
  (2026-12-01 update).
- **Receipt** (`ReceiptModal` in `client/src/App.tsx`, 2026-11-09):
  the printed receipt now shows the signed-in business's own name
  large and bold at the top (from `state.settings.businessName` —
  never hard-coded), then a contact line with whatever the business
  profile has on file (phone / email / address, blanks omitted),
  then Order #, date + time, customer (or "Walk-in customer"),
  items with qty × rate and line totals (with product pictures),
  subtotal, discount if any, TOTAL, payment method with the cash /
  online / card split, paid, change, balance due if credit, RETURNED
  marking if returned, and a "Thank you for shopping with us!"
  footer. Printing is receipt-only: the print stylesheet hides the
  rest of the app, prints black-on-white (no dark backgrounds),
  centred at 80mm so it fits a thermal roll and A4. On screen the
  receipt uses the app palette. See `NAVY-PALETTE-2-NOTES.md`
  (incl. the virtual-printer print check). Print fix 2026-11-09:
  the receipt lives inside the modal overlay (`position: fixed`),
  and fixed boxes repeat on every printed page in Chromium — the
  virtual-printer check caught the receipt printing twice on an
  80mm roll. The print stylesheet now forces every ancestor of
  the receipt to `position: static` and removes every top-level
  section that does not contain the receipt, so the print is
  exactly one page; money amounts never split across lines
  (`white-space: nowrap` on the totals rows).

## What changed, and why

| Original (space daemon) | This port | Why |
|---|---|---|
| `@hatch/space-sdk` server runtime | `server/src/space-shim.ts` (minimal `defineAction`/`Ctx`/`z`) | The daemon (stdin/stdout worker, `app.db`, daemon blob dir) does not exist on Vercel. The shim keeps action definitions byte-identical in behavior; only the import line in `actions.ts` changed (plus one type-only annotation: `ensureSeed(_db: Db)` so the project's own `tsc` passes — the original had a dead `Db` alias). |
| bun:sqlite file `app.db` | libSQL via `drizzle-orm/libsql` (`server/src/store.ts`) | Same SQLite dialect as the schema and migrations, so no SQL or schema changes. HTTP-based, so it works from serverless functions. A local SQLite file would be ephemeral on Vercel (the exact lesson from the first v2 deployment). |
| Daemon blob directory | Vercel Blob (private store) with a filesystem fallback (`BLOB_DIR`) for local runs | Product pictures need durable storage. Reads always use `useCache:false` — the Blob SDK caches private GETs by default, which previously served stale shop data for minutes. |
| Daemon `/actions` endpoint | `api/actions.ts` (Vercel Node function) | Dispatch mirrors the daemon: slugified action names (lowercase, separators → `_`), request validated (`invalid args: …`), handler errors surfaced, response validated (`response validation failed: …`), all as HTTP 200 `{error}` envelopes; unknown action → `action '…' is not defined`. Only transport failures (wrong method, bad JSON, DB down) use non-200 statuses. |
| Daemon `./blobs/<key>` serving | `api/blobs.ts` + `vercel.json` rewrites | `getUrl` still returns `./blobs/<base64url(key)>`; the route decodes, validates with the daemon's key rules, and streams bytes with the stored content type. Keys embed timestamps, so immutable caching is safe. |
| SDK `buildClient()` | `client/build.mjs` (own Bun.build, same config) | The SDK builder refuses to run outside the builder interface. Config replicated exactly (entry `client/index.html` → `client/dist`, minify, `NODE_ENV=production`, asset/chunk/entry naming, tailwind plugin, bare-asset-URL re-prefixing). PDF.js assets skipped — this client does not reference them. |
| SDK client (`createActionClient`, `spaceQueryClient`, `SafeAreaTopScrim`, `fileToBase64`) | `client/src/space-client.tsx` | Same POST `{action, args, actionCallId}` to `./actions`, same `{data}`/`{error}` handling, same retry policy (permanent statuses never retried; 5xx/429 retryable), same 30 s staleTime, no refetch on focus, same scrim rendering and chunked base64. Host-only behaviors (space-availability latching, viewer-auth replay, host theme postMessage) have no Vercel equivalent and are absent; theming already follows the browser's `prefers-color-scheme` without a host. |
| drizzle `migrate()` | Embedded migration runner (`server/src/migrations.ts` + `store.ts`) | `drizzle/meta/` holds only `_journal.json`, no snapshots, so the stock migrator cannot run. The runner splits the same `--> statement-breakpoint` files, applies one transaction per migration, tracks names in `__migrations`, and tolerates concurrent cold starts. Re-run `bun run embed:migrations` after any migration change. |

## File layout

```text
client/src/            App.tsx, api.ts, main.tsx, theme.css (unchanged except imports)
client/src/space-client.tsx   browser-side SDK replacement (new)
client/build.mjs       own client build (replaces SDK buildClient)
client/dist/           built client (regenerated by build:client)
server/src/actions.ts  all 43 actions (39 original + forgot-password x2 + wipe x1 + restock x1; import line + 1 type annotation only)
server/src/schema.ts   drizzle schema (unchanged)
server/src/space-shim.ts      server-side SDK replacement (new)
server/src/store.ts    libSQL + migrations + blob backends + Ctx (new)
server/src/migrations.ts      embedded drizzle SQL (generated, do not edit)
api/actions.ts         Vercel function: /actions (new)
api/blobs.ts           Vercel function: /blobs/<token> (new)
vercel.json            rewrites /actions → /api/actions, /blobs/:key → /api/blobs
scripts/embed-migrations.mjs  regenerates server/src/migrations.ts
scripts/prepare-vercel.mjs    builds client + assembles dist-vercel/
scripts/verify-local.ts       full local end-to-end verification (274 assertions)
dist-vercel/           deploy directory (regenerated; this is what ships)
```

`dist-vercel/` contains ONLY: `index.html`, `assets/`, `api/`, `server/`,
`package.json`, `bun.lock`, `vercel.json`. No `client/src`, no `drizzle/*.sql`,
no database, no blobs, no `space.json`.

## Deploy (do NOT run without the user's approval cards)

Prerequisites (deploy-time requirements, **not created by this task**):

1. **Turso account + database** (libSQL). Free tier is enough for testing;
   confirm the current allowance at deploy time. Create one database and note
   its URL and auth token.
2. **Private Vercel Blob store** connected to the Vercel project (supplies
   `BLOB_STORE_ID` + `VERCEL_OIDC_TOKEN`, or set `BLOB_READ_WRITE_TOKEN`).
   Metered; confirm the Hobby allowance at deploy time.
3. A Vercel project (the existing `pos-software` project can be reused, or a
   new one — the user's call at deploy time).

Steps:

1. `bun run prepare:vercel` (rebuilds the client, assembles `dist-vercel/`).
2. Deploy the **contents of `dist-vercel/`** as the project root
   (`vercel --prod` from inside it, or push to the project's repo).
3. Project settings: framework preset **none** (static + functions); **no
   build command** (the client is prebuilt); no output-directory override
   (root serves `index.html`). If the link is for partner testing, turn
   **Vercel SSO protection OFF** (it login-walls the site by default).
4. Environment variables on the project:
   - `TURSO_DATABASE_URL` — e.g. `https://<db>-<org>.turso.io`
   - `TURSO_AUTH_TOKEN` — Turso auth token for that database
   - Blob store connected (see above); no variable to set by hand when the
     store is connected through the Vercel dashboard.
5. First visit runs the 6 migrations automatically (fresh empty database),
   then shows the one-time Super Admin setup card. **Muhammad must do that
   setup himself with his own password** — nobody else may create it.

Costs: Vercel Hobby (free tier) + Turso free tier + Blob metered usage are
enough for partner testing; exact free allowances were not verified and must
be confirmed in the dashboards at deploy time. No other service is required.

## Local verification (done, all passing)

```sh
bun run typecheck    # client + server tsconfigs, clean
bun run verify:local # 274 assertions, fresh file: DB + filesystem blobs
bun run prepare:vercel
```

`verify:local` covers, end to end with hand-checked math: Super Admin setup
(incl. second-setup refusal), business signup, username checks, product add
with picture (serve via the blob route, mime/size refusals, replace, remove),
supplier/customer/stock-in, credit/split/cash guards (no-customer credit
refused, over-stock refused, split-mismatch refused), cash order with change
(200 total, 250 paid, 50 change), credit order (300), split order (80 cash +
120 online = 200), due collection (100), supplier payment (400), expense
(50), return, then full `getState` assertions — stock A 16 / B 8, supplier
purchased 1500 / paid 900 / due 600, customer due 200, money cashReceived
180 / onlineReceived 120 / cashPaidOut 900 / cashInHand −770 / bank 120 /
creditGiven 200 / creditTaken 600, P&L gross 500 / cogs 300 / gross profit
200 / net profit 150 / returns 200, inventory sell 2000 / cost 1200, today
sales 500 / orders 2 — plus staff lifecycle (cashier POS-only, self-disable/
self-delete refused, disable → login refused, delete → session invalid),
admin panel (overview, suspend/reactivate, expiry enforcement via
`updateSettings`, extendDays renewal, record payment → plan basic / 1999,
password reset, soft-delete), profile/settings guards, logout, wrong
password, and API-route parity (slug-insensitive dispatch, error envelopes,
405 on GET, blob 404) — plus package dates (future window blocks orders /
stock-in / collections / supplier payments while view still works,
today-covering window allows, ended window blocks, single-day today
window allows, end-before-start and bad dates rejected, owner
date-setting refused, window clear restores selling, suspend still works
alongside) and theme tokens (bold palette — white / black / orange #FF5722 / amber #FFC107 / grey #9E9E9E, no navy, cyan, indigo, emerald, blue or gold left)
— plus forgot password (no-key request errors with no code row, generic
message for unknown usernames, Super Admin / no-email errors, wrong /
cross-user / used / expired codes refused, 5 wrong attempts void the code,
stubbed-fetch send path: email to the business address, new request
invalidates the old code, emailed code resets the password, 6th request in
an hour refused) and wipe-all-data (non-admin and wrong confirm phrase
refused with nothing deleted; wipe empties all 16 tables, deletes the
product picture blob, `getSetupStatus` false, admin session dead, Super
Admin setup works again) — plus restock (500 → +500 → 1000 with the
stock-in row checked: no supplier, notes "Restock", cost 0, paid 0;
low-stock lift 3 → +10 → 13; supplier restock +100 @ 60 cash 2000:
purchased 7500, paid 2900, due 4600; refusals for 0 / negative,
missing product, missing supplier, hidden product,
and cashier restock refused) — plus restock prices + units
(2026-12-01: Stock In and the Products-tab Restock dialog ask for the
updated buy price and sell price on every restock; quantities can be
entered in pieces, packs, grams, kg, litres, ml and more and are
auto-converted to the product's stock unit — 25,000 g adds exactly
25 kg, 4 cartons × 24 pieces adds 96 pcs; fractional restock is now
accepted where a conversion lands on one; the history records how the
goods arrived and which sell price was set). Full detail in `FORGOT-PASSWORD-WIPE-NOTES.md` and `RESTOCK-NOTES.md`.

## What could NOT be preserved exactly — read before deploying

1. **Package dates + dark-blue theme are re-implementations, not copies.**
   Both post-date the Version 1 backup, so they were built from the
   2026-10-31 build's behavior spec (see "Added afterwards" above) and
   the standalone v2 reference, not from artifact source. They are
   locally verified (see below), but the exact wording/layout of the
   real artifact build's admin control could differ in details; the
   live deployed copy is where that gets compared.
2. **Action count: 39, not 40.** The brief lists 40 names; the backup's
   `actions.ts` defines 39 `defineAction` entries (the brief's own name list
   also counts 39 unique names — `adminGetOverview` appears twice, once as
   `admngetoverview`). Nothing is missing from the code; the brief's count
   was off by one.
3. **Two original behaviors preserved verbatim, worth knowing:**
   - A product row is inserted *before* its picture is saved, so a refused
     picture (bad mime, oversize) still leaves the product at stock 0.
   - `adminDeleteBusiness` does not delete anything — it only suspends the
     business. The owner can still log in afterwards but cannot use the shop.

## Still needs live verification after deployment (not done here)

- Turso connectivity from the Vercel function (cold start runs migrations;
  watch the first-visit latency — `getState` issues ~15 sequential Turso HTTP
  round trips, estimated 1–3 s, under the 10 s Hobby function limit, but
  unmeasured on a real deployment).
- Vercel Blob put/getUrl/serve round trip for a product picture (the Blob
  code path is the same SDK usage as the previously live-verified standalone
  deployment, but this port's Blob integration itself has only been verified
  against the filesystem backend locally).
- Vercel function bundling of `@libsql/client` (the https/Turso path is pure
  JS and loads no native binding, but the bundler's handling of the package's
  optional native module is unproven until the first deploy; if bundling
  chokes on it, the fallback is to externalize or alias the native entry).
- Browser UI click-through (API + static serving verified locally; partner
  use is the UI test, as before) — including clicking a package-date save
  in the live Super Admin panel and eyeballing the light professional tech theme on a
  phone screen (theme verified from tokens + built CSS, not a screenshot).
- Super Admin setup on the live link by Muhammad himself, and the partner
  signing up for his OWN business (never Muhammad's logins).
- Exact 23:59/00:00 PKT window edges: verified by date-string logic at
  day granularity locally, not by a faked clock (see the verify section
  note); the 10th–15th example from the artifact build was not re-run
  live.

## 2026-12-23 update (GST, Sales Tax Invoice, deletes, customer search)

Ported the current artifact build to this Vercel form and deployed it:
two slips (receipt + Sales Tax Invoice with supplier/buyer STRN/NTN, PO No,
HS code), GST 18% added / shown-only / off at punching, Invoices tab,
owner Delete-all-data (DELETE + password, profile/login kept), Super Admin
delete single profile (name + DELETE + admin password), fast login with no
black guiding border, and customer search with Walk-in customer pinned at
the top of a scrollable list. Live-only forgot-password, restock and
package-date data were preserved; migration
`0010_gst_sales_tax_invoice_and_access_start.sql` adds the GST/invoice
columns and backfills `starts_at`/`expires_at` from the legacy
`package_start`/`package_end`. Verified locally by
`scripts/verify-gst-delete-20261223.ts` (27 checks, scratch DB).

## 2026-12-23 update (premium employee profiles)

Employees tab (premium/Pro feature; trial keeps full access): the owner
adds employee profiles (name, phone, role, notes), edits/deactivates them,
and sees a per-employee report (orders, sales, today, last order, order
list). At order punching, when active employees exist, selecting the
employee the order came from is required; the order is stored against that
employee (id + name snapshot, migration `0011_employees`). Orders and
Invoices can be filtered by employee; the slip shows the employee.
Employees with tracked orders cannot be deleted (deactivate instead).
Verified locally by `scripts/verify-employees-20261223.ts` (36 checks,
scratch DB) plus the GST/delete regression (27 checks).

## 2026-12-23 update (discount show/hide, bonus/free qty, product report)

Discount show/hide: when a discount is entered at punching, buttons ask
"Show discount on invoice" / "Do not show on invoice" (migration
`0012_discount_show_on_invoice`, `orders.show_discount`, default show).
Hidden discounts still apply to totals/GST and stay in owner records/P&L,
but no discount line/note prints on the receipt slip or Sales Tax Invoice
(slip subtotal then shows the after-discount figure). Verified by
`scripts/verify-discount-invoice-20261223.ts` (9 checks) + live test shop.

Bonus/free quantity: each cart line has a "Bonus / free qty" input
(buy 10 get 1 free; migration `0013_bonus_quantity`,
`order_items.bonus_quantity`). Bonus is charged Rs 0, deducted from stock
(paid + bonus stock-checked together), restocked on return, shown as a
BONUS/FREE Rs 0 line on the slip and Sales Tax Invoice, and costed in
COGS/P&L. Reports tab adds a Single product sales report (product picker
+ optional date range: sold qty, bonus qty, total qty out, sales amount,
date-by-date order rows) and Profit by product shows bonus qty. Verified
by `scripts/verify-bonus-product-report-20261223.ts` (14 checks).

## 2026-12-24 update (employee credit dues)

Credit dues now show in the profile of the employee who brought the
order: each employee card shows "Credit dues to collect" total and a
list (customer, phone, order, bill, paid, remaining due) with a
"Mark collected" button (cash/online/split, partial allowed).
Collecting records a normal customer ledger payment noted "Collected
by <employee> for order #<id>", so customer due, order balance and
employee dues update together. Later collections are allocated
oldest-order-first per customer, so a payment received from the
Customers tab also reduces the right employee's dues. Order
`dueAmount` is now the remaining balance after collections, not the
original credit. Guards: wrong employee, over-collect, double-collect,
returned order, cross-shop and cashier all refused. Verified by
`scripts/verify-employee-dues-20261224.ts` (31 checks, scratch DB)
plus employees/bonus/discount/GST regressions (86 checks).

## 2026-12-24 update (customer + employee ledgers)

Customer ledger (Customers tab → Ledger / customer profile) and employee
ledger (Employees tab → Ledger on each employee): date-wise entries with
Debit, Credit and running Balance, plus total debit/credit. Customer:
Debit = bill, Credit = paid at punching + later payments, Balance = due
still owed. Employee: Debit = order brought, Credit = paid at punching +
dues collected, Balance = credit dues still to collect. Later customer
payments allocate oldest-order-first, so Customers-tab payments credit the
right employee. Returned orders show reversed. Ledgers are computed
server-side from full history (no migration). Verified by
`scripts/verify-ledgers-20261224.ts` (23 checks) plus dues/employees/
bonus/discount/GST regressions (117 checks).

## 2026-12-24 update (downloadable ledgers)

Customer and employee ledgers are now downloadable from the ledger view:
"Download PDF / Print" opens a clean printable ledger page (shop name,
party name/phone/address or role, date-wise Debit/Credit/Balance,
total debit, total credit, final balance, signature line) and triggers
the print dialog for Save-as-PDF or paper; if the browser blocks the
popup, the same page downloads as an HTML file to open/share/print.
"Download CSV / Excel" saves a CSV (opens in Excel) with the same
entries oldest-first, totals and final balance. Client-only change, no
migration. Verified by typecheck, client build, and the ledger
regression script.

## 2026-12-25 update (custom order date + prominent bonus/free qty)

Bonus/free qty was already in the live bundle but only appeared as a small
grey field after a product was added to the bill, so it was easy to miss.
It is now a prominent orange/amber **Bonus / free qty** box on every bill
line (bold label, − / +1 FREE buttons, "FREE — Rs 0" hint), the Current
bill header explains where it is, the empty-bill hint mentions it, and the
product tile badge shows `qty+bonus free`. Charging/stock/slip behaviour
is unchanged (Rs 0, stock deducted, BONUS/FREE line on slip + Sales Tax
Invoice).

Custom order date at punching: the Current bill now has an **Order date
(custom date)** picker at the top, defaulting to today (Pakistan date).
Any past or future date can be picked; `punchOrder` accepts `orderDate`
(YYYY-MM-DD, validated server-side, invalid dates refused) and stores it
on `orders.created_at` at 12:00 PKT on the chosen day (07:00 UTC), so the
PKT date, UTC date and printed invoice date all agree with no timezone
shift. Picking today (or sending no date) keeps the real punch time.
Because the order date itself moves, everything follows it: orders/
invoices list, slip + Sales Tax Invoice date, customer and employee
ledgers (paid-at-punching credit is dated the custom date; later
collections keep their actual date), P&L per day/week/month, period
summaries (today / last 7 days / this month exclude backdated and
future-dated orders; all-time includes them), today's sales, employee
today/dues, and the single-product report date filter. Shop calendar
dates are now computed in Pakistan time throughout (the server runs in
UTC), and due allocation is oldest-order-date-first. No migration.
Verified by `scripts/verify-custom-date-bonus-20261225.ts` (45 checks:
backdated 2026-11-15 credit Rs 1,000 with 1 bonus, future 2027-01-04
Rs 200 with 1 bonus, today/no-date, ledgers, periods, invalid dates)
plus bonus/discount/GST/employees/dues/ledgers regressions (140 checks).

## 2026-12-25 update (bonus + order-date boxes: subtle, mobile-responsive)

Owner feedback on the prominent version above: too much highlight and not
responsive on mobile. Both boxes are now subtle — thin 1px grey border,
faint grey fill, slim orange left edge, normal-weight labels, no amber
wash or thick black border. Mobile layout (checked at 360/390/430px in a
real Chromium against a local test shop, no horizontal overflow): the
bonus box puts its label on its own row, then a fixed grid of 44px −
button, flexible qty field and +1 free button; the order-date field and
"Back to today" stack full-width under 400px and sit side by side above
it; every control is a ≥44px tap target (Chrome ignores `height` on
native date fields, so min-height carries it). Bill padding tightens on
phones. Behaviour is unchanged: bonus Rs 0 with stock deducted, custom
date stored at noon PKT — re-verified by
`scripts/verify-custom-date-bonus-20261225.ts` (45 checks) and a local
backdated punch with 3 bonus (stock 50 → 46, today sales Rs 0). Client
and CSS only, no migration.

## 2026-12-26 update (customer reset, keyboard search, low/out of stock)

After a punch the bill resets to the defaults — customer back to
Walk-in (no customer selected), employee unselected, searches cleared —
so the previous bill's customer never carries into the next invoice.
Stale customer/employee selections (deleted/deactivated mid-bill) also
fall back to the default. Every search list is keyboard-selectable:
ArrowDown/ArrowUp move the highlighted row, Enter selects it, Escape
clears — POS product search (skips out-of-stock rows), POS customer
picker, Suppliers tab and Customers tab (Enter opens the profile),
Products tab (Enter edits), Invoices search (Enter opens the slip).
Mouse/tap selection is unchanged. Stock status is now explicit
everywhere a product is picked: remaining quantity, "Low stock — only
X left (alert at Y)" at the product's own alert quantity (editable in
Products → Edit and now also in Add Items, default 5), and "Out of
stock" at zero. Out-of-stock (or fully-in-bill) products are disabled
on tiles/search and refused client- and server-side; the server also
merges duplicate product lines before the stock check and refuses
hidden products, so stock can never be driven below zero. Bill lines
show stock left after the bill with low/last-stock warnings. Verified
by `scripts/verify-stock-reset-keyboard-20261226.ts` (21 checks) plus
custom-date/bonus (45) and bonus (14) regressions; typecheck clean.
