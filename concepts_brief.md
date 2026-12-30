# Gaza "Buy For Me" Errand Delivery App

> **Public edition.** Internal rules about company revenue, driver charges and compensation are left out.

* **Author:** abdalqader98
* **Date:** 2026-12-14

> **Note (2026-12-14):** The design document (`docs/designs/sarie3.md`,
> drafted from this brief) replaces this brief on these points, by author
> decision during drafting:
> 1. The mobile apps use Kotlin Multiplatform with Compose Multiplatform and
>    the GitLive Firebase SDK, not Flutter. Cloud Functions are TypeScript.
> 2. Orders nobody accepts: admin alert and customer message after 10 minutes,
>    free automatic cancel after 30 minutes (both times are admin settings), or
>    cancel at closing time if that comes first.
> 3. A custom admin web dashboard ("Sarie3 Admin", TypeScript on Firebase
>    Hosting) is built for launch, not a console or low-code tool.
> 4. English is included at launch as the second language.
>
> The product is named Sarie3 (سريع); apps `com.sarie3.customer` and
> `com.sarie3.driver`.

## Overview

A new errand delivery service that runs only in the Gaza Strip. A customer asks
a driver to buy items from any shop the customer names (food and drinks,
groceries, over-the-counter medicine, prescription medicine) and bring them to
the customer. There are no partner stores. The driver pays for the items with
their own cash, and the customer pays the driver back in cash on delivery:
the item cost shown on the receipt plus a delivery fee.

Three surfaces:

* **Customer app** (Flutter, Android and iOS): verify the phone number by SMS
  code, drop a map pin and write a landmark description for the drop-off
  (street addresses are unreliable in Gaza), list one or more shops with free
  text ("So-and-so Supermarket in Al-Rimal: I want X and Y"), follow the
  driver's GPS position on a map.
* **Driver app** (Flutter, Android and iOS): see new orders in an open pool,
  accept one (first to accept gets it, one active order per driver), buy at
  each shop, upload a receipt photo per shop before delivery, collect cash.
* **Admin web dashboard** for the owner: see orders, manage drivers, set zone
  prices, the extra fee per additional shop, working hours, the maximum item
  cost per order (default 200 ILS), and block drivers or customers.

Fixed constraints from the author: Arabic first with full right-to-left layout,
English as a second language; must keep working on weak and unstable internet;
working hours set by the admin (not 24 hours); the customer pays the driver
directly in cash or by transfer to the driver's own wallet (revised in round 2);
Android first, iOS after launch (revised in round 2); about 50
orders a day and up to 10 drivers at launch; low cost but able to grow;
developer works on Windows with Android Studio and prefers Flutter. The first
deliverable the author wants is a full specification: every screen in each app,
the order flow step by step, and the database structure.

**Pharmacy rules (author correction, added after the review ran):**

* Medicine without a prescription: the customer types what they need, like any
  other item.
* Medicine with a prescription: the customer must upload a photo of the
  prescription. The driver sees the photo only after accepting. The pharmacist
  makes the final decision when the driver shows the prescription. If the
  pharmacist refuses, the driver marks the item "refused by pharmacy" and the
  customer is notified.
* **Resolved (round 2):** the pharmacist is the only approval. There is no
  admin check of the photo before the order enters the pool. If the pharmacist
  refuses, only that item is marked "refused by pharmacy", the customer is
  notified, and the rest of the order continues.
* Still open: if the pharmacist demands the paper original, the driver first
  has to collect it from the customer (a "pick up from customer" stop).

## Round 2 Decisions (author, 2026-12-14)

**Driver money protection**

* At each shop, before paying, the driver enters the real total and takes a
  photo of the items or prices. The customer must approve in the app, or by
  phone when offline. No approval means the driver does not pay.
* Order caps: new customers 100 ILS per order for their first 3 completed
  orders, then 200 ILS. The admin can change both.
  
  
* Money flow: the customer pays the driver directly, in cash or by transfer to
  the driver's own Jawwal Pay, PalPay or Bank of Palestine account.

**Scope**

* Android first; iOS after launch.
* Test SMS codes on real Jawwal and Ooredoo SIMs; if SMS fails, send the code
  by WhatsApp instead.
* Write the full spec now; a short WhatsApp pilot may run alongside it to test
  the rules.

**Order and stop states** (built from the author's flow; *proposed* items are
defaults added during brainstorming, to be confirmed in `/egm-draft`)

Order status (one per order):

| Status | Meaning | Next |
| --- | --- | --- |
| NEW | In the open pool | ACCEPTED, NO_DRIVER_ALERT, CANCELLED_BY_CUSTOMER |
| NO_DRIVER_ALERT | Nobody accepted in 10 min; admin alerted, customer notified. *Proposed:* still in the pool, admin can assign by hand, auto-cancels after 30 more min | ACCEPTED, CANCELLED_NO_DRIVER, CANCELLED_BY_CUSTOMER |
| ACCEPTED | Server picked one driver (online only, single winner) | SHOPPING, CANCELLED_BY_CUSTOMER |
| SHOPPING | Driver is working through the stops (see stop statuses) | ON_THE_WAY, CANCELLED_BY_CUSTOMER (only while no stop is BOUGHT) |
| ON_THE_WAY | All stops finished; heading to the customer | ARRIVED |
| ARRIVED | Driver at the pin; 10-minute wait timer starts | DELIVERED, CUSTOMER_UNREACHABLE, REFUSED_BY_CUSTOMER |
| DELIVERED | Goods handed over | PAID |
| PAID | Driver confirms payment received and records the method (cash / Jawwal Pay / PalPay / bank) | CLOSED |
| CANCELLED_BY_CUSTOMER | Free; allowed only before any stop is BOUGHT | — |
| CANCELLED_NO_DRIVER | *Proposed* auto or admin cancel | — |
| CUSTOMER_UNREACHABLE | Driver waited 10 min, cancels with reason; customer blocked | — |
| REFUSED_BY_CUSTOMER | Refused after approving. | — |
| CANCELLED_BY_ADMIN | Admin override with recorded reason | — |

Stop status (one per shop; the order is SHOPPING while any stop is active):

| Status | Meaning | Next |
| --- | --- | --- |
| PENDING | Not reached yet | AT_SHOP, SKIPPED |
| AT_SHOP | Driver at the shop, collecting items | AWAITING_APPROVAL, UNAVAILABLE, REFUSED_BY_PHARMACY |
| AWAITING_APPROVAL | Driver entered the total and a photo; waiting for the customer | APPROVED, NOT_APPROVED |
| APPROVED | Customer approved in the app, or by a call made through the app's call button (*proposed*: time and amount recorded) | BOUGHT |
| BOUGHT | Paid; receipt photo taken (may upload later as "photo pending"); amount typed | — |
| NOT_APPROVED | *Proposed:* customer rejected, or no answer within 10 min; driver does not buy | — |
| UNAVAILABLE | Shop closed or items out of stock | — |
| REFUSED_BY_PHARMACY | Pharmacist refused the prescription; customer notified; order continues | — |
| SKIPPED | Customer removed this stop before it was reached | — |

*Proposed:* if every stop ends without BOUGHT, the order is cancelled with no
item cost; whether a delivery fee is charged is open.

**Round 3 Decisions (author, 2026-12-14):**

* **Closing time:** orders not yet accepted (NEW or NO_DRIVER_ALERT) are
  cancelled automatically at closing; the customer is notified and can order
  again the next day. Accepted orders are completed.
* **All stops failed** (closed, unavailable, refused by pharmacy): the
  customer pays half the delivery fee. The app shows this rule before the order
  is placed.
* **Transfer payments** (*proposed*, not contradicted): the driver confirms
  receipt.

* Driver cancelling: a fixed list of reasons in the app (for example customer unreachable after
  10 minutes, vehicle breakdown, security), with the admin able to overturn a
  reason after the fact?

## Analysis

Seven independent reviewers looked at the concept with no access to this
conversation. All seven finished. They fetched nothing from the web, so every
vendor fact below (free-tier limits, store rules, SMS prices, Apple enrollment
from Palestine) is unverified until checked.

### The weakest points

1. Many small shops in Gaza do not print receipts, so "pay per receipt" cannot
   always be applied.
2. **There is no order state machine (all 7).** Every screen, notification,
   offline sync rule and the database status column depend on one shared list
   of order states. Failure paths have no states yet: nobody accepts, customer
   cancels after purchase, customer unreachable, customer refuses, dispute,
   driver abandons, closing time arrives mid-order, pharmacy refuses.
3. **The money model is undefined.** Nobody has said who keeps the delivery
   fee, what share the owner takes, or how and when drivers hand cash to the
   owner. Without this the dashboard cannot reconcile money. 

4. **"First to accept" breaks on weak networks.** Accepting must be a single
   check-and-set on the server ("assign only if still open and unassigned"),
   and must require a live connection. Offline queued writes would let two
   drivers both believe they won. "One active order per driver" must be
   enforced by the database, not only the app.
5. **Price confirmation and the 200 ILS cap are vague.** Items are free text,
   so the real total is unknown until the driver is at the shop. Undecided: is
   the cap checked at order time or at purchase, per order or per shop, with or
   without the fee, and what does the driver do at 230 ILS? The receipt total
   must be typed as a number; a photo cannot be added up.
6. **SMS codes to Gaza numbers are unproven.** Delivery to +970 numbers (Jawwal,
   Ooredoo) through global providers is unverified and costly, and fails during
   network blackouts. If it fails, nobody can sign up. Test with real SIMs in
   Gaza before the spec is final.
7. **iOS from day one is blocked on several counts.** iOS apps cannot be built
   on Windows (a cloud Mac service is needed). Apple Developer Program
   enrollment and payment from Palestine are uncertain. Push notifications on
   iOS need that account. Google Play also reportedly makes new personal
   accounts run a 14-day closed test with 12 testers before release.
8. **A full three-app spec before any real orders.** About 50 orders a day is
   roughly 2 an hour, which one person with a phone can dispatch. Rules such as
   zone prices, the per-shop extra and the dispute flow are likely to change
   once real orders run, and a detailed spec written now would lock them in.

### Other major risks

* **Offline sync:** queued writes can arrive late, twice, or after an admin
  cancelled the order. Photo uploads are lost when the app restarts unless the
  app keeps its own upload queue. Requiring the receipt photo before delivery
  will stall deliveries when the signal is weak.
* **Notifications:** the pool depends on push notifications, which are
  unreliable on weak networks and on Huawei phones without Google services.
  The driver app must also check for new orders on a timer.
* **Orders nobody takes:** with 10 drivers, far zones, many-shop orders and
  prescription orders will be skipped. There is no escalation and no manual
  assignment.
* **Maps:** Google's map of Gaza is likely out of date after the destruction
  since 2023, and Google's terms forbid saving map tiles for offline use. The
  pin plus landmark text must be the source of truth. OpenStreetMap data
  (mapped in detail by humanitarian mappers) with an offline Gaza map file
  bundled in the app is a workable alternative.
* **Running cost comes from GPS, not orders:** 10 drivers sending a position
  every 5–10 seconds for 8 hours is about 29,000–58,000 database writes a day,
  above Firestore's free 20,000. Fix: send updates only during an active
  order, less often when the driver is still, and overwrite one "latest
  position" row per driver.
* **Free tiers still need a payment card:** Firebase phone sign-in, functions
  and storage reportedly need the paid Blaze plan. Supabase's free tier pauses
  idle projects and has no backups. It is uncertain whether a card issued in
  Palestine is accepted.
* **Talking while shopping:** substitutions and out-of-stock items happen on
  most orders. Nothing is specified yet.
* **Working hours:** time zone must be Asia/Gaza. No rule yet for orders open
  or in progress at closing time. The owner probably needs an instant "pause
  service" switch for safety.
* **Background location:** Android 14 and later need a declared foreground
  location service, both stores review background location, and battery drain
  matters where electricity is scarce.
* **Old app versions:** phones update slowly. The apps need a minimum-version
  check that forces an update, and all business rules must live on the server.
* **Prescription privacy:** "visible only after accepting" must be enforced by
  the server (storage access rules or short-lived links), not by hiding a
  button. The images are health data and need a deletion period.

### Contradictions and how to remove them

The reviewers' target outcome: the customer agrees to a price before the
driver spends anything, no driver is offered an order larger than the cash they
carry, every action survives going offline, and none of this needs a paid
third-party service.

| Trade-off accepted today | Way out |
| --- | --- |
| Live GPS vs weak signal and battery | Track only during an active order, adapt how often to speed and signal, and show "updated X min ago" instead of a dot that looks live. |
| Verify customers vs expensive SMS | Send a code only on a new phone or number change. Allow other channels (WhatsApp, Telegram, admin manual check) as settings, not code changes. |
| Free-text shops vs a known price | Customer gives "up to X ILS" per shop when ordering, so the order's maximum cost is known before a driver sees it. Each shop is its own stop row. |
| Open pool vs nobody accepting | Escalate: re-notify, then alert the admin, then admin assigns by hand or adds a bonus, then cancel. Drivers enter the cash they carry at shift start; the pool hides orders larger than that. |
| Receipt proof vs weak signal | The typed amount is required and syncs quickly. The photo is saved on the phone and uploads later. |
| Cash only vs no change | Customer says which note they will pay with. |
| Working hours vs orders in progress | Two times: when new orders stop, and a later time by which open orders must finish. |

## Goals vs. Non-Goals

* **In-Scope Goals (recommended minimum if building apps now):**
  * Android driver app first, then Android customer app.
  * One server-enforced order state machine with an event history table.
  * Online-only, single-winner accept; one active order per driver enforced in
    the database.
  * One stop row per shop, including a "pick up from customer" stop type.
  * Fee, cap and zone settings copied onto each order when it is created, so
    later admin changes do not alter open orders.
  * Customer approval of the total before the driver pays.
  * Typed amount per stop, with a "no printed receipt" flag.
  * Offline outbox on the phone: each action gets a unique ID so a repeated
    send is applied once.
  * Photo upload queue that survives restarts, with on-phone compression.
  * Lower caps for new customers.
  * Driver app checks the pool on a timer; timeout alerts the admin; admin can
    assign manually.
  * Call and WhatsApp buttons instead of in-app chat.
  * Pharmacy flow: prescription photo, server-enforced visibility after
    accept, "refused by pharmacy" item state with customer notification,
    deletion period for images.
  * Working hours checked on the server in Asia/Gaza, plus a pause switch.
  * Minimum-version check with forced update.
  * Separate test and live backends, daily backup, budget alerts.
  * Arabic right-to-left with a bundled Arabic font; digits stored as Western
    digits.
  * A payment method field, so wallets can be added later without a schema
    change.
* **Out-of-Scope Non-Goals (recommended for launch):**
  * iOS at launch (pending Apple account check). The author currently requires
    it; see Key Decisions.
  * Custom admin dashboard (use the backend's console or a low-code tool first).
  * In-app chat and number masking.
  * English (the author currently wants it; reviewers suggest Arabic only first).
  * Ratings, tips, scheduled orders.
  * E-wallet payments.
  * Address search and route planning.
  * Full GPS trail history.
  * Support for Huawei phones without Google services.
  * Shop name dictionary and autocomplete.

## Alternatives Weighed

* **Start with no code (reviewer proposal, not yet decided by the author):**
  2–4 weeks on one WhatsApp Business number for customers, a private WhatsApp
  or Telegram group for drivers (first reply wins), and a Google Sheet for
  orders, zones and blocked numbers. Cost: no GPS tracking and no app-store
  presence during that time.
* **Telegram bot for drivers instead of a driver app (reviewer proposal):** the
  Bot API is free, works on slow connections, supports accept buttons with a
  single-winner check on the server, photos and live location. It replaces the
  driver app, push notifications and most offline work. Cost: depends on
  drivers using Telegram, less control over the screens.
* **Backend: Firebase vs Supabase (reviewers split, author to decide):**
  * Firebase: offline cache built into the Flutter SDK, push and crash reports
    included, load fits free limits. Against: needs a card on the Blaze plan,
    accept must be a transaction, queued writes are "last write wins", GPS
    writes must be throttled.
  * Supabase (Postgres): the data involves money and is relational. Against:
    free tier pauses idle projects and has no backups (budget about $25/month
    once real money flows), no offline layer (the app needs its own outbox),
    SMS needs an outside provider.
  * PocketBase on a small server (about $4–6/month): no SMS sign-in, no offline
    sync, and backups and uptime depend on one person.
* **Maps:** Google Maps (billing key, likely outdated imagery, no offline use)
  vs `flutter_map` with OpenStreetMap data and a bundled offline Gaza map file.
* **Phone verification:** SMS through Firebase or Twilio, WhatsApp
  authentication messages (work over Wi-Fi, but Meta business verification
  from Palestine is uncertain), Telegram Gateway (only for Telegram users), a
  local Palestinian SMS provider, or admin manual verification as fallback.
* **Customer channel:** native Flutter app vs WhatsApp Business vs Telegram bot
  vs a web app (covers iPhone users without the App Store, weaker push and
  background location).
* **Driver app distribution:** Play Store (closed-test delay) vs a direct APK
  or Firebase App Distribution for 10 known drivers.
* **Admin dashboard:** Flutter Web (shares code, translations and right-to-left
  layout) vs Appsmith or Retool on the database vs the backend's own console.
* **Zones:** a named list the customer picks, checked against the pin
  (simplest) vs zones drawn on a map by the admin (needs map drawing and
  geometry checks).
* **Order structure:** one free-text order with a shop count (simplest) vs one
  row per shop. Most reviewers favour one row per shop: without it there is no
  receipt, fee, progress or dispute per shop, and no "refused by pharmacy" on a
  single stop.
* **Rejected by reviewers: forking ready-made delivery app templates** (such
  as 6amMart, StackFood). They assume partner stores, online payment and a
  Laravel backend, none of which fit this service.
* **Rejected by author: 24-hour service.** Replaced by admin-set working hours.
* **Rejected by author: store-staff app.** No partner stores exist.
* **Revised by author: payment method.** Replaced "cash only" with cash or a
  transfer to the driver's own wallet or bank account; the company never holds
  customer money.
* **Rejected by author: no-code start instead of a spec.** The spec is written
  now; a WhatsApp pilot may run alongside it to test the rules.
* **Rejected by author: iOS on day one.** Android first, iOS after launch.
* **Rejected by author: admin pre-check of prescriptions.** The pharmacist is
  the only approval.

## Key Decisions & Staging for Next Steps

**Decided by the author:**

* Any shop the customer names; driver buys with own cash; cash on delivery.
* Pin plus landmark text for the drop-off.
* One customer per order, several shops per order, one active order per driver.
* Open pool, first to accept wins.
* Fee = fixed price per zone + small extra per additional shop.
* SMS phone verification; 200 ILS default item cap (admin-set); receipt photo
  before delivery; admin can block customers and drivers.
* Prescription photo visible to the driver only after accepting; pharmacist
  decides; "refused by pharmacy" item state notifies the customer.
* Arabic first (right-to-left), English second; admin-set working hours.
* Flutter apps for Android and iOS, plus an admin web dashboard.
* About 50 orders a day and 10 drivers at launch.

**Round 2 status:** items 1, 2, 3, 4 (approval before paying, 10-min
approval timeout proposed), 5 (pharmacist only), 7 (100 ILS for first 3
orders, then 200), 8 (free before purchase, not allowed after), the pool
timeout in 10 and the platform question in 12 are now decided; see "Round 2
Decisions". The rest remain open for `/egm-draft`.

**Must be decided before writing the spec (ordered by impact):**

1. Validate first with a no-code or bot phase, or build Flutter apps now?
3. *(Left out of the public edition.)*
4. Does the customer approve the real total before the driver pays? How long
   do they have to approve? Is the cap checked against an estimate, the
   receipt, or both, and does it include the fee? What happens above it?
5. Prescription approval: is there an admin check before the order enters the
   pool, or is the pharmacist the only approval? What happens if the pharmacy
   wants the paper original? Are controlled medicines banned? How long are
   images kept?
6. What counts as proof when a shop gives no printed receipt?
7. Lower caps for new customers: what amount, raised after how many orders?
   Automatic block after N refusals?
8. Cancellation: who may cancel at each stage, and at what cost?
9. Zones: a named list or drawn on a map? Does only the drop-off set the fee?
   What about a pin outside every zone?
10. Pool: how long before escalation, what steps, manual assignment, bonuses,
    and what a driver sees on an order card before accepting.
11. Customer–driver contact: call or WhatsApp buttons? Default substitution
    rule?
12. Platforms: can drivers be required to use Android? Is iOS on day one still
    required once Apple enrollment from Palestine is checked? Who owns the
    store accounts?
13. Results of an SMS test with real Jawwal and Ooredoo SIMs; fallback channel;
    monthly SMS budget.
14. Backend choice (Firebase or Supabase) and a monthly budget ceiling now and
    at ten times the volume.
15. Maps: Google or OpenStreetMap with an offline Gaza map.
16. Tracking: when it starts and stops, update interval, how long positions
    are kept.
17. Closing time: what customers see outside hours, what happens to open and
    in-progress orders, holidays, pause switch.
18. Blocking: effect on open orders, by phone number or account, what the
    blocked user sees, recorded reason for unblocking.
19. Drivers: created by the admin or self sign-up with approval? What ID data
    is kept? What does the customer see about the driver?
20. Digits (Arabic-Indic or Western) and language of the dashboard and
    notifications; is English needed at launch?
21. Data deletion periods and in-app account deletion (both stores require it).

**Suggested spec layout for `/egm-draft`** (write 02, 03 and 08 before any
screens, since everything else depends on them):

00 Overview and glossary · 01 Decisions log · 02 Order state machine ·
03 Business rules and settings · 04 Roles and permissions · 05–07 Screens for
customer, driver and admin · 08 Data model · 09 Server API and offline sync
rules · 10 Notifications · 11 Arabic, English and right-to-left · 12 Security
and privacy · 13 Hosting, cost and release · 14 Risk list · 15 Test scenarios,
one per failure path · 16 Out of scope.

