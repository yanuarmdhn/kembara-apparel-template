# Bug Log — KEMBARA Supply Apparel Template

Real defects found by the author during manual cross-device QA (mobile phone
first, then desktop browser) of his own live template on 19 December 2026,
and verified fixed on the live demo. Test cases and reporting format are in
[TESTING.md](TESTING.md).

## BUG-01 — Flash Sale section did not belong on this storefront

- **Found during:** phone QA, 19 December 2026
- **Steps to reproduce:** Scroll the homepage on a phone.
- **Expected:** Homepage sections match the store's editorial campaign layout.
- **Actual:** A Flash Sale section sat in the homepage flow where it did not
  belong for this template.
- **Severity:** Minor — content/layout, but visible on the first scroll.
- **Status:** Fixed; Flash Sale section removed.
- **Fix verification:** Phone scroll of the full homepage; section gone, no
  gap or duplicated block left behind.

## BUG-02 — Coupons shown on homepage and cart instead of checkout only

- **Found during:** phone QA, 19 December 2026
- **Steps to reproduce:** Browse the homepage and open the cart.
- **Expected:** Vouchers are presented and applied at checkout.
- **Actual:** Coupons appeared on the homepage and in the cart, splitting the
  discount flow across three places.
- **Severity:** Major — confusing discount behaviour for buyers.
- **Status:** Fixed; vouchers now live on the checkout page.
- **Fix verification:** Checked homepage, cart, and checkout on phone;
  voucher entry exists only at checkout and still applies correctly.

## BUG-03 — Shop the Look cards unequal and asymmetric

- **Found during:** phone QA, 19 December 2026
- **Steps to reproduce:** Scroll to Shop the Look on a phone.
- **Expected:** Cards of equal height, aligned in a tidy grid.
- **Actual:** Cards had unequal heights and an asymmetric layout.
- **Severity:** Minor.
- **Status:** Fixed; card layout equalised.
- **Fix verification:** Phone and desktop check of the section; cards align
  and heights match.

## BUG-04 — Mobile header logo not centred

- **Found during:** phone QA, 19 December 2026
- **Steps to reproduce:** Open the template on a phone and look at the header.
- **Expected:** Logo centred in the mobile header.
- **Actual:** Logo sat off-centre.
- **Severity:** Minor.
- **Status:** Fixed.
- **Fix verification:** Phone reload; logo centred with menu and actions
  balanced on both sides.

## BUG-05 — Mobile drawer contained utility-bar and footer items

- **Found during:** phone QA, 19 December 2026
- **Steps to reproduce:** Open the mobile drawer menu.
- **Expected:** Drawer holds main navigation; utility and footer links stay in
  the utility bar and footer.
- **Actual:** Drawer mixed in items that belonged in the utility bar/footer,
  making navigation cluttered and duplicated.
- **Severity:** Minor.
- **Status:** Fixed; drawer trimmed to navigation.
- **Fix verification:** Opened drawer, utility bar, and footer on phone; each
  item appears in exactly one place.

## BUG-06 — Hero text contrast on slides

- **Found during:** phone QA, 19 December 2026
- **Steps to reproduce:** Watch the hero slides advance on a phone and read
  the headline on each slide.
- **Expected:** Headline text readable against every slide image.
- **Actual:** Text contrast was too low on some slides.
- **Severity:** Major for the first screen a visitor sees.
- **Status:** Fixed; contrast treatment strengthened.
- **Fix verification:** Stepped through all hero slides on phone and desktop;
  text readable on each.

## BUG-07 — Desktop header too crowded, with duplicates

- **Found during:** desktop QA, 19 December 2026
- **Steps to reproduce:** Open the template at desktop width and inspect the header.
- **Expected:** A clean header with each item once.
- **Actual:** Header was overcrowded and contained duplicated items.
- **Severity:** Minor.
- **Status:** Fixed; desktop header simplified and duplicates removed.
- **Fix verification:** Desktop reload and screenshot refresh; header is
  balanced with no duplicates, mobile header unaffected.

## BUG-08 — Seller notifications opened the wrong order tab

- **Found during:** Seller Centre QA, 19 December 2026
- **Steps to reproduce:** Open Pesanan, select the Selesai tab, then open
  Notifikasi and click Buka on a "Pesanan perlu dikirim" or
  "Menunggu pembayaran" notification.
- **Expected:** The Pesanan tab matching the order status opens with that
  order highlighted.
- **Actual:** The last-opened tab (Selesai) stayed active for both
  notification types.
- **Severity:** Major for seller order handling.
- **Status:** Fixed; notifications now carry the order code, switch to the
  matching status tab, highlight and scroll to the order card, and mark the
  notification read. Low-stock notifications open the product form directly.
- **Fix verification:** Repeated both notification clicks from the Selesai
  tab; Perlu Dikirim and Menunggu Pembayaran opened correctly with the
  order card highlighted.

## BUG-09 — Buyer wishlist visible in seller session

- **Found during:** buyer/seller session QA, 19 December 2026
- **Steps to reproduce:** Add items to the buyer wishlist, log out, then log
  in as seller.
- **Expected:** Seller session shows no buyer wishlist or cart.
- **Actual:** The buyer's wishlist carried over into the seller session.
- **Severity:** Major session isolation issue.
- **Status:** Fixed; seller session hides wishlist/cart icons, bottom nav
  entries, badges, and hearts, locks drawers and checkout, and preserves
  buyer data untouched for the next buyer login.
- **Fix verification:** Buyer wishlist and cart intact after seller session;
  seller saw no wishlist/cart entry points on mobile or desktop.
