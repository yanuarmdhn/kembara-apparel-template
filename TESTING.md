# Manual Testing — KEMBARA Supply Apparel Template

Manual cross-device QA performed by the author on his own live template:
every flow below is checked on a mobile phone and a desktop browser, as both
buyer and seller, before a version is called done. Defects found are logged
in [BUGS.md](BUGS.md). The template is a single static `index.html` with
browser-side simulated accounts, payment, and labels, so testing covers the
simulated flows end to end, including state shared between buyer and seller.

## Scope

- Buyer: homepage campaign sections, catalog with size/colour filters,
  product detail with per-size stock, cart, checkout (account and guest),
  cascading address, couriers and shipping subsidy, checkout vouchers,
  payment states, order tracking, per-item reviews, wishlist, chat/FAQ.
- Seller (Seller Centre): login gate, dashboard, product CRUD with
  colour × size stock matrix, orders by status, shipping labels,
  transactions/payout, voucher management, review replies.
- Cross-cutting: single-session rule between buyer and seller, persistence
  in the browser, responsive layout, price formatting (Rp with spaces).

Out of scope: real payment gateway, real authentication, live courier
rates — these need a backend and are simulated in the browser.

## Environments

| Environment | Notes |
| --- | --- |
| Mobile phone browser | Header/logo alignment, drawer contents, hero slides, catalog grid |
| Desktop browser | Header density, Shop the Look layout, Seller Centre tables |
| Buyer session | Demo buyer account and guest checkout |
| Seller session | Demo seller account; must not coexist with a buyer session |
| Fresh vs returning state | Cleared storage (first visit) and saved cart/orders (returning) |

## Manual test cases

| ID | Area | Steps | Expected result |
| --- | --- | --- | --- |
| TC-01 | Homepage | Load homepage on phone and desktop; scroll campaign, New Arrival, Latest Collections, featured, Top Picks, Shop the Look | Sections render in order without overlap; quick-add size works from New Arrival |
| TC-02 | Hero slides | Swipe/auto-advance hero slides on mobile; read headline text on each slide | Text stays readable against every slide image |
| TC-03 | Mobile header & drawer | Open the mobile drawer; inspect logo position and drawer items | Logo is centred; drawer holds navigation only, utility/footer items stay in their own bars |
| TC-04 | Catalog | Filter by category, size, colour, price; search with suggestions; sort; open Sale from the top menu | Results match combined filters; Sale sits at the top of the menu |
| TC-05 | Product detail | Switch colours and sizes S–XL; check per-size stock; open size guide; wishlist; share; read reviews | Out-of-stock sizes are clearly unavailable; size guide opens; wishlist persists |
| TC-06 | Cart | Add items in different sizes, change quantities, remove an item | Totals recalculate; size/colour of each line stays visible |
| TC-07 | Checkout address | Fill Province → City → District → Village as buyer and as guest | Each level filters the next; postal code fills automatically; guest checkout completes without an account |
| TC-08 | Courier & subsidy | Choose JNE, J&T, SiCepat, AnterAja, express, instant (Jabodetabek); cross the Rp 500.000 threshold | Shipping options match destination; subsidy above the threshold is shown transparently |
| TC-09 | Voucher | Apply a voucher on the checkout page; try an invalid or expired code | Discount applies at checkout only; invalid codes are rejected with a clear message |
| TC-10 | Payment states | Pay via VA, QRIS, e-wallet, and card paths; leave one unpaid past the 24-hour limit | Unpaid orders show the deadline; paid orders advance; expired payment does not leave a stuck order |
| TC-11 | Order tracking | Track with order code + email; confirm receipt; review each item with a photo | Timeline mirrors seller actions; receipt confirmation and per-item reviews work after delivery |
| TC-12 | Account | View saved addresses and order history; check recently viewed and FAQ/chat | Account data is the buyer's own; chat and FAQ respond |
| TC-13 | Single-session rule | Log in as buyer, then as seller (and the reverse) | Only one session exists at a time; the earlier session is signed out |
| TC-14 | Seller dashboard | Log in to Seller Centre; check KPI, sales chart, per-size stock notifications | Figures match transactions; low stock is flagged per size, not just per product |
| TC-15 | Seller products | Create/edit a product with the colour × size stock matrix; deactivate; delete | Buyer catalog reflects stock per colour and size immediately |
| TC-16 | Seller orders | Filter orders by status; process one: tracking number, print label, ship | Buyer tracking updates; label is a printable A6 PDF with Code128 barcode |
| TC-17 | Seller finance | Open transactions and payout; export CSV | Amounts reconcile with orders; CSV matches the screen |
| TC-18 | Seller reviews & vouchers | Reply to and hide a review; create and disable a voucher; change store settings | Buyer side reflects review and voucher state |
| TC-19 | Price formatting | Scan prices across catalog, cart, checkout, and seller pages | All prices use the same Rp format with spaces |
| TC-20 | Persistence | Add to cart, place an order, reload, return later | Cart, orders, and settings survive reload; first-visit state is clean |

## Cross-device checklist

Run on both phone and desktop after every change:

- [ ] Mobile header: logo centred, drawer contains navigation only
- [ ] Desktop header: no crowding or duplicated items
- [ ] Hero text readable on every slide, phone and desktop
- [ ] Shop the Look cards equal height and aligned
- [ ] Coupons/vouchers appear where they belong (checkout), not scattered
- [ ] Catalog filters (category, size, colour, price) agree with results
- [ ] Per-size stock respected from product page through seller matrix
- [ ] Address cascade and postal code behave; guest checkout completes
- [ ] Shipping subsidy threshold and voucher maths add up
- [ ] Payment deadline (24 hours) and expiry handled
- [ ] Buyer tracking mirrors seller shipping actions
- [ ] Single-session rule holds in both login directions
- [ ] No placeholder text or duplicated sections
- [ ] Prices formatted consistently everywhere

## How defects are reported

Each defect found during QA is recorded in [BUGS.md](BUGS.md) with:

1. **Title and ID** — one line describing the failure.
2. **Found during** — phone or desktop QA, and the month found.
3. **Steps to reproduce** — the shortest path that triggers it.
4. **Expected vs actual** — what should happen and what happened instead.
5. **Severity** — Blocker (flow unusable), Major (wrong or misleading
   result), Minor (layout/cosmetic), Trivial (wording).
6. **Status and fix verification** — after a fix, the same steps are re-run
   on the live demo on the device where it was found, plus a check of the
   neighbouring flow (for example buyer view after a seller-side fix).
