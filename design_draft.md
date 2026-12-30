# Sarie3 (سريع): "Buy For Me" Errand Delivery for Gaza

> **Public edition.** Internal rules about company revenue, driver charges and compensation are left out.

*   **Author:** abdalqader98
*   **Status:** Draft
*   **Date:** 2026-12-14

--------------------------------------------------------------------------------

## Overview

An errand delivery service for the Gaza Strip. A customer asks a driver to buy
items from any shops the customer names and bring them to the customer's
location. The driver pays at each shop with their own money, only after the
customer has approved the real total in the app. The customer pays the driver
back on delivery, in cash or by transfer to the driver's own wallet or bank
account.

The system has three parts:

*   **Customer app** (Kotlin Multiplatform + Compose Multiplatform, Android at
    launch, iOS later from the same shared code): sign in with a
    phone code, place an order with one or more shop stops (each with a name,
    a map pin, what to buy and an optional landmark) and a required drop-off
    pin plus landmark text, reuse saved shops and saved places (Home, Work),
    approve the price at each shop, follow the driver on a map, see the final
    bill.
*   **Driver app** (Kotlin Multiplatform + Compose Multiplatform, Android at
    launch, iOS later).
*   **Admin web dashboard** (small TypeScript web app on Firebase Hosting): watch orders live and manage the service.

**Names and identifiers** (used everywhere: store listings, launcher labels,
notification titles, browser tab, Firebase app registrations):

| Part | English name | Arabic name | Package / ID |
| --- | --- | --- | --- |
| Customer app | Sarie3 | سريع | `com.sarie3.customer` |
| Driver app | Sarie3 Driver | سريع - السائق | `com.sarie3.driver` |
| Admin dashboard | Sarie3 Admin | سريع - الإدارة | Firebase Hosting site `sarie3-admin` (proposed) |

The launcher label follows the phone's language. The iOS bundle IDs later use
the same values.

The customer app and the driver app are **two separate apps**: separate
installs, separate store listings, separate sign-in. In the source code they
share one Kotlin `shared` module (data models, offline queue, Firebase access)
but no screens.

All three talk to one backend that holds every business rule. The phones never
decide prices, caps, who won an order or whether a transition is allowed; they
ask the server.

## The Problem

People in Gaza need food, groceries and medicine brought from shops that have
no delivery service of their own. Street addresses are unreliable, internet
connections drop often, and many people pay in cash or through local wallet
apps. A driver who buys goods for a customer puts their own money at risk: if
the customer disappears or refuses, the driver loses it.

The app replaces that with a fixed sequence of steps, each recorded on the server, so that:

*   the driver never pays for goods the customer has not approved,
*   the customer can see where the driver is and what each shop cost,

## Goals

*   **G1. Driver money is protected.** A driver can only mark a stop as bought
    after the server has recorded the customer's approval of that stop's total
    (in the app, or by a call placed through the app's call button).
*   **G2. One clear order life cycle.** Every order and every shop stop is
    always in exactly one status from a fixed list, and only the transitions
    listed in the spec are allowed. The server rejects any other change.
*   **G3. Exactly one driver per order.** When several drivers tap Accept, the
    server assigns the order to one of them and tells the others it is taken.
    Accepting requires a live connection. A driver has at most one active order.
*   **G4. Works on a weak connection.** Except for accepting an order, a driver
    can keep working when the signal drops. Status changes, amounts and photos
    wait on the phone and are sent when the connection returns, and a repeated
    send is applied only once. Screens show when data was last updated.
*   **G5. Customer sees where the driver is.** During an active order the
    customer sees the driver's last known position on a map, with the time it
    was recorded.
*   **G6. Every stop has a map pin, and no street address is needed.**
    *   **Drop-off (required):** an order cannot be sent without a confirmed
        drop-off pin. The customer can tap "Use my current location" (GPS) and
        then drag the pin to the exact spot, or pick a saved place. They must
        confirm the pin and write a landmark description ("next to X mosque,
        2nd floor") before sending.
    *   **Each shop stop:** the customer enters the shop name ("Al-Amal
        Supermarket"), drops a pin on the shop's location, writes what to buy
        ("household supplies: dish soap, tissues") and may add a landmark
        ("next to X mosque").
*   **G7. Saved locations.** The customer can save drop-off places under a
    label (Home, Work, or their own name) and pick them in later orders. Shops
    used in earlier orders are saved automatically (name, pin, landmark) and
    can be picked again without setting the pin again. Saved places and shops
    belong to that customer only.
*   **G8. The driver sees the route and can navigate.** The driver app shows
    all stops on one map, numbered in the order the customer listed them, with
    the customer's drop-off last. Each stop has a "Navigate" button that opens
    Google Maps with turn-by-turn directions to that stop's exact pin (or
    another installed map app if Google Maps is missing), and the order has a
    "Call customer" button.
*   **G9. Pharmacy orders follow the pharmacist's decision.** Prescription
    photos are visible only to the assigned driver and the admin. A refusal by
    the pharmacist marks only that item, the customer is notified, and the rest
    of the order continues.
*   **G12. Arabic first.** Full right-to-left Arabic interface, English
    available as a second language.
*   **G13. Low running cost at launch.** About 50 orders a day and 10 drivers
    should cost close to nothing to run, and the design should carry ten times
    that volume without a rewrite.

## Non-Goals

*   iOS apps at launch (planned after launch; the code stays cross-platform).
*   Partner stores, store menus, or a store-staff app. Shops never use the
    system.
*   Online card payment, or the company holding customer money. Customers pay
    the driver directly.
*   In-app chat. Customer and driver talk by phone call or WhatsApp through
    buttons in the app.
*   Automatic dispatch or route optimisation. Drivers choose orders from a
    pool, and stops are shown in the order the customer listed them.
*   Turn-by-turn navigation inside the app. The "Navigate" button hands off
    to Google Maps or another installed map app.
*   One driver carrying orders for several customers at once.
*   Ratings, tips, scheduled orders, promotions.
*   Address search or street address entry.
*   Storing a full history of every GPS point a driver passes.
*   Support for phones without Google Play services (for example newer Huawei
    phones).
*   24-hour operation. The admin sets working hours.
*   Admin Reports page (A10) and Audit log page (A11) at launch. Admin actions
    are still recorded on the server from day one.

## Open Questions

*   **Q1. Valid cancellation reasons.** *Resolved:* three reasons (shop
    closed, customer unreachable, other), each routed to an existing rule.
*   **Q24. Fee when the customer is unreachable before any purchase.** The
    driver travelled but bought nothing. Is the customer charged (for example
    the half fee, added to the next order), or nothing?
*   **Q25. Transfer screenshot without signal.** If the customer cannot upload
    the screenshot at the door, may the driver confirm the transfer without
    it?
*   **Q6. Paper prescriptions.** If a pharmacist requires the paper original,
    does the driver go to the customer first to collect it, as an extra stop?
*   **Q12. Wrong shop pins.** Customers often do not know exactly where a
    shop is, and a chain may have several branches. Can the driver correct a
    shop's pin on arrival? If so, does the corrected pin update the
    customer's saved shop?
*   **Q13. Stop order.** May the driver visit shops in a different order from
    the one the customer listed (for example when the second shop is closer)?
*   **Q14. Fee and shop pins.** Now that every shop has a pin, does the
    delivery fee still depend only on the drop-off zone plus the extra-shop
    fee, or also on how far the shops are from the drop-off? Is a shop pin
    outside Gaza's zones allowed?
*   **Q15. Pin with no GPS fix.** If the phone cannot get a GPS position
    (indoors, GPS interference), the customer must place the pin by hand on
    the map. Is a pin placed by hand without GPS accepted as is?
*   **Q7. Backend platform.** *Resolved:* Firebase, used from Kotlin
    Multiplatform through the GitLive SDK, with Cloud Functions in TypeScript.
*   **Q8. Maps.** *Resolved:* Google Maps inside the apps; "Navigate" opens the
    Google Maps app.
*   **Q9. SMS delivery.** Results of tests with real Jawwal and Ooredoo SIMs,
    and which WhatsApp code service is the fallback.
*   **Q10. Driver accounts.** Does the admin create driver accounts, or do
    drivers sign up and wait for approval? Which identity details are stored?
*   **Q11. Data retention.** How long are prescription photos, receipt photos
    and location records kept? How does a user delete their account from inside
    the app (required by Google Play)?

## Critical User Journeys (CUJs)

### CUJ 1: Customer places a two-shop order and receives it

*   **Given**: A verified customer with 2 completed orders (cap 100 ILS),
    during working hours, with drivers online.
*   **When**: The customer adds a supermarket stop ("Al-Amal Supermarket", pin
    on the map, "dish soap, tissues") and picks a pharmacy from their saved
    shops (over-the-counter item). For the drop-off they tap "Use my current
    location", drag the pin to the right building, write "next to X mosque,
    2nd floor", confirm the pin and save it as "Home". They see the fee (zone
    fee plus one extra-shop fee) and the half-fee rule, and confirm.
*   **Then**: The order appears in the pool. A driver accepts it and sees the
    supermarket, the pharmacy and the drop-off numbered 1–3 on one map, and
    taps "Navigate" to open Google Maps to stop 1. At each shop the driver
    enters the total and a photo, the customer approves in the app, the driver
    buys and photographs the receipt. The customer sees the driver on the map
    with the time of the last update. At the door the customer pays the item
    totals plus the fee.

### CUJ 2: Two drivers tap Accept at the same moment

*   **Given**: An order in the pool and two online drivers.
*   **When**: Both tap Accept within the same second.
*   **Then**: The server assigns the order to one driver. The other sees "taken
    by another driver" and the order leaves their list. A driver with no
    connection sees "connection needed to accept" and nothing is queued.

### CUJ 3: Customer does not approve the total at a shop

*   **Given**: A driver at a shop has entered a total of 85 ILS and a photo.
*   **When**: The customer rejects it, or does not answer within the approval
    time limit.
*   **Then**: The stop is marked not approved, the driver does not pay, and
    moves to the next stop or ends the order. If no stop was bought, the
    customer owes half the delivery fee.

### CUJ 4: Customer approved, driver bought, customer cannot be reached

*   **Given**: All stops bought with the customer's approval; the driver is at
    the pin.
*   **When**: The customer does not answer for 10 minutes.
*   **Then**: The customer is blocked. The driver tries to return the goods to the shop.

### CUJ 5: Pharmacist refuses a prescription

*   **Given**: An order with a prescription stop (photo uploaded) and a
    supermarket stop; the driver has accepted and can now see the photo.
*   **When**: The pharmacist refuses to dispense.
*   **Then**: The driver marks the item "refused by pharmacy". The customer is
    notified. The supermarket stop continues as normal.

### CUJ 6: Nobody accepts, then closing time

*   **Given**: An order in the pool for 10 minutes with no driver.
*   **When**: The 10-minute limit passes, and later closing time arrives.
*   **Then**: At 10 minutes the admin gets an alert and the customer is told
    "We are still looking for a driver"; the admin can assign a driver by hand.
    At 30 minutes with still no driver, the order is cancelled automatically at
    no cost and the customer is told they can order again. Both times are
    settings. If closing time comes first, any order still not accepted is
    cancelled and the customer is told they can order again the next day.
    Accepted orders continue.

### CUJ 7: Driver loses signal while shopping

*   **Given**: A driver who has accepted an order and is at a shop.
*   **When**: The connection drops while the driver photographs the receipt and
    marks the stop bought.
*   **Then**: The app shows "waiting to send" and keeps the action and photo
    on the phone. When the connection returns, the action is sent once and the
    photo uploads.

## Technical Plan (Architecture)

This section covers, in order: the system layout, the order state machine,
business rules and settings, the data model, the server functions, offline
behaviour, location tracking, security, the screens of each app and the
dashboard, and notifications.

Items marked **(proposed default)** fill a gap the author has not decided yet.
Each is either a setting the admin can change or is listed in Open Questions.

### 1. System layout

```text
 Sarie3 (customer, KMP + Compose MP)   Sarie3 Driver (KMP + Compose MP)
   Android now, iOS later                 Android now, iOS later
   - reads its own orders (live)          - reads pool + its active order (live)
   - calls server functions               - calls server functions via OUTBOX
   - uploads prescription photos          - uploads quote/receipt photos (queued)
                                          - writes its live location doc
            |                                         |
            v                                         v
 +-----------------------------------------------------------------+
 | Firebase                                                        |
 |  Auth ........ phone sign-in (SMS; WhatsApp code fallback via   |
 |                custom token)                                    |
 |  Cloud Functions (2nd gen, TypeScript / Node.js)                |
 |    - callable functions: every status change, quote, approval,  |
 |    - scheduled jobs (every minute): pool alert, approval        |
 |      timeout, door-wait timeout, closing-time cancellation      |
 |    - Firestore triggers: send push notifications on events      |
 |  Storage ..... photos (prescriptions, quotes, receipts)         |
 |  Cloud Messaging (FCM) ... push to phones                       |
 |  Crashlytics ... crash reports                                  |
 +-----------------------------------------------------------------+
            ^
            |
 Sarie3 Admin (TypeScript + Firebase JS SDK, Firebase Hosting)
   - reads everything (admin role)
   - changes things only through admin server functions
```

#### 1.1 Technology choices

| Part | Choice | Why |
| --- | --- | --- |
| Mobile shared logic | Kotlin Multiplatform (`shared` module, `commonMain`) | Author decision. Holds data models, input checks (for quick feedback only; the server checks again), amount formatting, the offline action queue, and repositories that talk to Firebase |
| Mobile UI | Compose Multiplatform | Author decision. One UI codebase for Android now and iOS later |
| Firebase access from shared code | GitLive Firebase Kotlin SDK (`dev.gitlive:firebase-auth`, `-firestore`, `-functions`, `-storage`) | Author decision. Wraps the native Android and iOS Firebase SDKs, so Firestore's offline cache works as on native Android |
| Features outside GitLive's coverage | Platform code in `androidMain` (later `iosMain`) behind `expect`/`actual` interfaces | Phone sign-in needs an Android `Activity` for verification; push token and notification display (FCM), Crashlytics and App Check are set up with the native Android Firebase SDK. Each needs an iOS version later. Exact GitLive coverage to be checked against its current docs before implementation |
| Server rules | Cloud Functions in TypeScript | Firebase Cloud Functions run Node.js or Python, not Kotlin. All money rules and the single-winner accept live here, in Firestore transactions |
| Shared contract | One `contract` folder: TypeScript types for function requests/responses and status names, mirrored by Kotlin `@Serializable` classes in `commonMain` | Keeps phone and server agreeing on field names; a contract test checks both sides use the same status names |
| Offline action queue | SQLDelight (KMP) database in `shared` | Survives app restarts; works on Android and iOS |
| Background photo upload | Android WorkManager (`androidMain`), iOS background task later | Retries uploads after the app is closed |
| Maps on screen | Google Maps for Compose (`maps-compose`) in `androidMain`, behind a shared `MapView` `expect` composable; Google Maps SDK for iOS later | Author decision (Q8). Compose Multiplatform has no shared map component. Needs a Maps API key with billing enabled, restricted to the app's package and signing certificate. No offline map: screens never depend on the map alone (see section 9) |
| Navigation hand-off | Android `Intent` with a `google.navigation:q=lat,lng` link, fallback `geo:lat,lng` for any map app | |
| Location | Android fused location provider in a foreground service (`androidMain`) | |
| Languages and RTL | Compose Multiplatform resources (`strings.xml` for `ar` and `en`); layout direction follows the language; bundled Arabic font | |
| Admin dashboard | TypeScript web app (Vite + a small component library with RTL support), Firebase JS SDK, hosted on Firebase Hosting | Author decision. Same language as the Cloud Functions, so it imports the shared contract types directly |
| Building iOS later | A Mac or a cloud Mac build service | iOS apps cannot be built on Windows, with KMP as with any other tool |

The rule the whole design depends on: **phones may read, but only server
functions may change orders, stops, money or settings.** Firestore security
rules deny client writes to those collections. The only client writes allowed
are: a user's own profile fields (name, language, push token), saved places,
and the assigned driver's live location document.

### 2. Order state machine

There are two levels: one status for the order, and one status for each stop.
Every change is made by a server function that checks the current status, the
caller's role, and the conditions below inside one Firestore transaction. Any
other change is rejected with an error the app shows in plain words.

Each order carries a `statusVersion` number that goes up by one on every
change. The phone sends the version it last saw. If it does not match, the
server rejects the action and returns the current order so the app can refresh
(this stops a late offline action from overwriting a newer state).

#### 2.1 Order statuses

| Status | Who moves it here | Conditions checked by the server | Side effects |
| --- | --- | --- | --- |
| `NEW` | Customer (`createOrder`) | Service open (working hours, pause switch off); customer verified and not blocked; drop-off pin confirmed + landmark; 1–5 shop stops (proposed max), each with name, pin and items text; prescription stops have a photo | Fee and cap copied onto the order from current settings; pushed to all online, free drivers |
| `NO_DRIVER_ALERT` | Scheduler | Still `NEW` after `poolAlertMinutes` (10) | Admin alert; customer told "We are still looking for a driver"; order stays in the pool until `poolAutoCancelMinutes` (30, counted from creation) |
| `ACCEPTED` | Driver (`acceptOrder`) or admin (`adminAssign`) | Order is `NEW`/`NO_DRIVER_ALERT` and unassigned; driver online, has no active order. Online only | `driverId` set; driver's `activeOrderId` set in the same transaction; other drivers' lists drop it; customer notified |
| `SHOPPING` | Driver (`arriveAtStop` on the first stop) | Status `ACCEPTED` | Stop statuses take over (2.2) |
| `ON_THE_WAY` | Driver (`startDelivery`) | Every stop is in a final stop status, and at least one is `BOUGHT` | Customer notified with the item total so far |
| `ARRIVED` | Driver (`arriveAtDropoff`) | Status `ON_THE_WAY` | Door-wait timer starts (`doorWaitMinutes`, 10); customer notified |
| `DELIVERED` | Driver (`markDelivered`) | Status `ARRIVED` | — |
| `PAID` | Driver (`confirmPayment`) | Status `DELIVERED`; payment method given (cash, Jawwal Pay, PalPay, Bank of Palestine). For a transfer, the customer's transfer screenshot is uploaded (`uploadTransferProof`) and the driver confirms the money arrived in their account | Amount due recorded as paid. |
| `CLOSED` | Server, automatically | `PAID` and every receipt photo uploaded (or admin override) | Customer's completed-order count +1; driver's `activeOrderId` cleared |
| `CLOSED_NO_PURCHASE` | Server, automatically | All stops ended without `BOUGHT` | Customer owes `allFailedFeePercent` (50%) of the fee; **(proposed default)** added as a debt to the customer's next order, so the driver does not travel just to collect it; driver freed |
| `CANCELLED_BY_CUSTOMER` | Customer (`cancelOrder`) | No stop is `BOUGHT` | Free; a stop in `AWAITING_APPROVAL` becomes `NOT_APPROVED` (the driver has not paid); driver (if any) freed and told not to buy |
| `CANCELLED_UNREACHABLE` | Driver (`driverCancel`, reason "customer unreachable") | No stop is `BOUGHT`; the driver tapped "Call customer" for this order and at least `approvalTimeoutMinutes` (10) passed with no answer **(proposed default)** | Order ends (not returned to the pool); customer not blocked (no money was lost); fee charged: see Q24 |
| `CANCELLED_NO_DRIVER` | Scheduler or admin | `NEW`/`NO_DRIVER_ALERT` and either `poolAutoCancelMinutes` (30) have passed since creation, or closing time arrived, or the admin cancels | Free. After the 30-minute cancel the customer is told "No driver was available; you can order again". After a closing-time cancel: "you can order again next working day" |
| `CUSTOMER_UNREACHABLE` | Driver (`reportUnreachable`) | Status `ARRIVED` and door-wait time has passed (server time) | Customer blocked. |
| `REFUSED_BY_CUSTOMER` | Driver (`reportRefused`) | Status `ARRIVED` or `DELIVERED` | Customer blocked. |
| `CANCELLED_BY_ADMIN` | Admin (`adminCancel`) | Any non-final status; reason required | Recorded in admin audit log |

**Driver cancels an accepted order** (D6, allowed only while no stop is
`BOUGHT`). The driver picks one of three reasons, and each one goes to an
existing rule (author decision):

| Reason | What happens |
| --- | --- |
| Shop closed | Not an order cancel. The app opens D7 for that shop and marks the stop `UNAVAILABLE`. The order continues with the other shops; if every shop fails, `CLOSED_NO_PURCHASE` and the half-fee rule apply. |
| Customer unreachable | Order moves to `CANCELLED_UNREACHABLE` (conditions in the table above). Not returned to the pool. |
| Other (text required) | Order goes back to `NEW` in the pool; the driver's `activeOrderId` is cleared. |

After a stop is bought, the driver cannot cancel; only the door paths
(`CUSTOMER_UNREACHABLE`, `REFUSED_BY_CUSTOMER`) or the admin can end the order.

Final statuses: `CLOSED`, `CLOSED_NO_PURCHASE`, and all `CANCELLED_*`,
`CUSTOMER_UNREACHABLE`, `REFUSED_BY_CUSTOMER`.

```text
NEW ──10 min──> NO_DRIVER_ALERT ──30 min / closing──> CANCELLED_NO_DRIVER
 │                   │
 └──── accept ───────┴──> ACCEPTED ──first stop──> SHOPPING ──all stops done──> ON_THE_WAY
                              │  ^                     │                            │
          driverCancel ───────┘  └── back to NEW       │ nothing bought             v
                                                       └──> CLOSED_NO_PURCHASE    ARRIVED
                                                                                  │  │   │
                                          CUSTOMER_UNREACHABLE <── 10 min ────────┘  │   └─> REFUSED_BY_CUSTOMER
                                                                                     v
                                                         DELIVERED ──> PAID ──photos──> CLOSED
```

#### 2.2 Stop statuses (one per shop)

| Status | Who | Conditions | Side effects |
| --- | --- | --- | --- |
| `PENDING` | Created with the order | — | — |
| `AT_SHOP` | Driver (`arriveAtStop`) | Order `ACCEPTED`/`SHOPPING`; no other stop of this order is `AT_SHOP` or `AWAITING_APPROVAL`. Driver may pick any pending stop **(proposed default, Q13)** | Prescription photo access already granted at accept |
| `AWAITING_APPROVAL` | Driver (`submitQuote`) | `AT_SHOP`; quote amount > 0; quote photo attached or queued; (approved totals of earlier stops + this quote) ≤ order cap | Customer gets push + in-app approval screen; approval timer starts (`approvalTimeoutMinutes`, **proposed default 10**) |
| `APPROVED` | Customer (`approveQuote`) **or** driver (`recordCallApproval`) | `AWAITING_APPROVAL`; amount equals the current quote. Call approval allowed only after the driver tapped "Call customer" in the app for this order within the last 15 min | Approval method, time and amount stored. |
| `BOUGHT` | Driver (`markBought`) | `APPROVED`; receipt amount ≤ approved amount (+ `receiptToleranceAgorot`, **proposed default 0**); receipt photo attached or queued, or "no printed receipt" ticked (then a photo of the goods is required) | Order item total updated |
| `NOT_APPROVED` | Customer (`rejectQuote`) or scheduler (timeout) | `AWAITING_APPROVAL` | Driver told not to buy |
| `UNAVAILABLE` | Driver (`markUnavailable`) | `AT_SHOP`; reason: shop closed / items not available | Customer notified |
| `REFUSED_BY_PHARMACY` | Driver (`markRefusedByPharmacy`) | Prescription stop, `AT_SHOP` or `AWAITING_APPROVAL` | Customer notified; order continues with other stops |
| `SKIPPED` | Customer (`removeStop`) | Stop is `PENDING` | Fee recalculated if it still has more than one shop stop |

Final stop statuses: `BOUGHT`, `NOT_APPROVED`, `UNAVAILABLE`,
`REFUSED_BY_PHARMACY`, `SKIPPED`.

A quote over the cap is rejected by the server. The driver then asks the
customer (by call) which items to drop and submits a smaller quote.

#### 2.3 Money rules

All amounts are whole agorot (1 ILS = 100 agorot), stored as integers.

*   **Delivery fee** = zone fee of the drop-off zone + `extraShopFee` × (number
    of shop stops − 1). Fixed when the order is created. Shop pins do not
    change the fee **(proposed default, Q14)**. Fees are set in whole shekels.
*   **Order cap** (items only, not the fee) = `capNewCustomer` (100 ILS) until
    the customer has `newCustomerOrderCount` (3) `CLOSED` orders, then
    `capRegular` (200 ILS). Copied onto the order at creation.
*   **Amount the customer pays** = sum of `BOUGHT` receipt amounts + delivery
    fee + any debt from earlier orders.
*   **All stops failed** (`CLOSED_NO_PURCHASE`): customer owes
    `allFailedFeePercent` (50) % of the fee, shown before ordering.
    *   `ADJUSTMENT` ± any admin correction, with a reason.
*   **Customer blocking:** automatic on `CUSTOMER_UNREACHABLE` and
    `REFUSED_BY_CUSTOMER`; admin can unblock with a recorded reason.

### 3. Business rules and settings

One Firestore document `settings/current`, editable only through the admin
function `updateSettings`. Each save creates a new version in
`settingsVersions/{n}`; every order stores the version it was created under.

| Setting | Default | Notes |
| --- | --- | --- |
| `serviceEnabled` | true | Pause switch: blocks new orders at once |
| `timezone` | `Asia/Gaza` | Fixed |
| `workingHours` | admin sets per weekday (open, close) | New orders refused outside hours |
| `holidays` | empty list | Dates when service is closed |
| `zones` | in `zones` collection | Name (Ar/En), fee, area (see Q16) |
| `extraShopFee` | admin sets | Per shop after the first |
| `capNewCustomer` / `capRegular` | 100 / 200 ILS | Items only |
| `newCustomerOrderCount` | 3 | Closed orders before the regular cap |
| `maxStopsPerOrder` | 5 (proposed) | Shop stops |
| `poolAlertMinutes` | 10 | Admin alert + customer message |
| `poolAutoCancelMinutes` | 30 | Free automatic cancel if still not accepted; must be greater than `poolAlertMinutes` |
| `approvalTimeoutMinutes` | 10 (proposed) | |
| `doorWaitMinutes` | 10 | |
| `allFailedFeePercent` | 50 | |
| Driver cancel reasons | fixed: shop closed, customer unreachable, other | Not a setting; routing in 2.1. |
| `receiptToleranceAgorot` | 0 (proposed) | Receipt may exceed approved quote by this much |
| `locationIntervalMovingSec` / `StillSec` | 15 / 60 (proposed) | |
| `otpChannels` | [SMS, WhatsApp] | Order to try |
| `minAppVersion` | per app | Older apps must update |
| `prescriptionRetentionDays` / `receiptRetentionDays` | open (Q11) | Scheduled deletion |

### 4. Data model (Firestore)

```text
users/{uid}
  role: customer | driver | admin
  pushTokens[], createdAt, lastSeenAt

customers/{uid}
  closedOrderCount, refusedCount, debtAgorot,
  blockedAt, blockedReason

customers/{uid}/savedPlaces/{id}          (client may write own)
  label ("Home", "Work", custom), lat, lng, landmark, createdAt

customers/{uid}/savedShops/{id}           (server writes after an order)
  name, lat, lng, landmark, useCount, lastUsedAt

drivers/{uid}
  fullName, idNumber, vehicleType, vehiclePlate,   (see Q10)
  online: bool, lastHeartbeatAt,
  activeOrderId: string | null,

zones/{id}
  nameAr, nameEn, feeAgorot, active, area (see Q16)

settings/current, settingsVersions/{n}

orders/{orderId}
  customerId, driverId | null, status, statusVersion,
  createdAt, statusTimes { NEW: ts, ACCEPTED: ts, ... },
  dropoff { lat, lng, landmark, accuracyM, placedBy: gps | manual, savedPlaceId? },
  zoneId, settingsVersion,
  feeAgorot, zoneFeeAgorot, extraShopFeeAgorot, capAgorot,
  itemsTotalAgorot, debtAddedAgorot, amountDueAgorot,
  payment { method: cash | jawwal_pay | palpay | bank_of_palestine,
            transferProofPath?, proofUploadedAt?, confirmedAt } | null,
  cancel { by, reasonCode, reasonText, valid: bool } | null,
  hasPrescription: bool,
  allPhotosUploaded: bool

orders/{orderId}/stops/{stopId}
  seq, type: food | shop | pharmacy_otc | prescription,
  shopName, lat, lng, landmark, itemsText, savedShopId?,
  status, quote { amountAgorot, photoPath, at } | null,
  approval { method: app | call, amountAgorot, at, callTappedAt? } | null,
  receipt { amountAgorot, photoPath, noPrintedReceipt, at } | null,
  photoState: none | pending | uploaded,
  prescriptionPhotoPath?, failReason?

orders/{orderId}/events/{clientEventId}    (doc ID = idempotency key)
  type, actorUid, actorRole, fromStatus, toStatus, stopId?,
  payload, clientTime, serverTime

orders/{orderId}/live/location             (assigned driver writes)
  lat, lng, accuracyM, speed, recordedAt

  createdBy, createdAt

  approvedByCall: bool, status: pending | approved | rejected,
  dueAt, decidedBy, decidedAt, decisionNote

adminAudit/{id}
  adminUid, action, targetType, targetId, before, after, reason, at

otpRequests/{id}                           (WhatsApp fallback only)
  phoneHash, codeHash, attempts, expiresAt
```

Indexes needed: orders by (status, createdAt) for the pool; orders by
(customerId, createdAt) and (driverId, createdAt) for histories.

Photos are compressed on the phone to about 150–400 KB before
upload.

### 5. Server functions

Callable functions (each checks role, current status, `statusVersion` and the
idempotency key `clientEventId`; repeats of the same key return the earlier
result without changing anything):

*   **Customer:** `createOrder`, `cancelOrder`, `removeStop`, `approveQuote`,
    `rejectQuote`, `uploadTransferProof`, `requestWhatsAppCode`, `verifyWhatsAppCode`,
    `deleteMyAccount`.

Scheduled jobs (every minute): pool alert at 10 min; pool auto-cancel at 30
min; approval timeout; closing-time cancellation of `NEW`/`NO_DRIVER_ALERT`
orders; close `PAID` orders whose photos have arrived.

Firestore triggers: on every new `events` document, send the push
notifications listed in the notification table (written with the screens).

### 6. Offline behaviour

*   **Reads:** both apps use Firestore's built-in offline cache, so the last
    known order, stops and map stay visible with no signal. Each screen shows
    "last updated HH:MM" from the server time of the data.
*   **Driver actions:** every driver action goes into a local queue on the
    phone (an SQLDelight table `outbox` in the shared KMP module) with a new
    `clientEventId`, the
    order's last seen `statusVersion` and its payload. The queue sends actions
    one at a time, in order, whenever a connection exists, and keeps them
    across app restarts. Outcomes:
    *   accepted → removed from the queue;
    *   same key already applied → removed (it was a repeat);
    *   version mismatch or status not allowed → queue stops, the app shows
        the current server state and what was not applied (for example "order was cancelled by admin while you were offline").
*   **Photos** upload separately with Firebase Storage resumable uploads,
    retried in the background by an Android WorkManager job (an iOS background
    task later). The action that refers to a
    photo is accepted with `photoState: pending`; the order cannot reach
    `CLOSED` until every photo is uploaded.
*   **Online only:** `acceptOrder` (never queued), and customer `approveQuote`
    (when the customer is offline, the driver uses the call approval instead).
*   **Customer app:** creating an order needs a connection; the form keeps its
    contents on the phone if sending fails.

### 7. Location tracking

*   Runs only while the driver has an active order (from `ACCEPTED` until
    `DELIVERED` or any final status),
    as an Android foreground service with a visible notification.
*   Sends a position every 15 s while moving and every 60 s while still
    (proposed defaults), and only if it moved more than 20 m. Each send
    overwrites `orders/{orderId}/live/location`.
*   Estimated writes: 50 orders × about 45 min × up to 4 per minute ≈ 9,000 a
    day at most, inside Firestore's free 20,000 writes a day (to be confirmed
    against current pricing).
*   The customer map shows the driver's last position and "updated N min
    ago". After 2 minutes with no update it shows "driver's position not
    updated since HH:MM".
*   Online drivers with no order send only a heartbeat every 5 minutes, not
    positions.

### 8. Security and privacy

*   Firestore rules: a customer reads only their own orders, stops, saved
    places and the live location of their own active order. A driver reads
    the pool (orders in `NEW`/`NO_DRIVER_ALERT`, limited fields: zone,
    number of stops, stop types, shop names and pins, fee) and full details
    only of the order assigned to them. Admins read everything. No client
    writes except those listed in section 1.
*   Prescription photos: Storage rules allow reading only by the order's
    customer, the order's assigned driver (checked against the order document)
    and admins. Before accepting, the driver sees only "prescription item".
*   Customer phone number is shown to the assigned driver only while the order
    is active; the driver's phone number is shown to the customer likewise.
*   Every admin action writes an `adminAudit` entry.
*   App Check (Play Integrity on Android, set up in `androidMain` with the
    native SDK) enabled on functions to block calls from outside the apps.
*   Every callable function validates its input against the shared contract
    types; checks in the Kotlin shared code exist only to give quick feedback
    and are never trusted by the server.
*   Rate limits on OTP requests per phone number and per device.

### 9. Screens

#### 9.0 Screen index

| Code | Screen | What it does |
| --- | --- | --- |
| C1 | Language & welcome | Lets a new user choose Arabic or English. |
| C2 | Phone sign-in | Signs the customer in with a code sent by SMS or WhatsApp. |
| C3 | Profile setup | Asks for the customer's name the first time. |
| C4 | Home | Shows if the service is open and the current order, and starts a new order. |
| C5 | New order — stops | Lists the shops in the order and lets the customer add, edit, remove or reorder them. |
| C6 | Add / edit shop stop | Sets one shop: its type, name, map location, landmark, what to buy, and prescription photo if needed. |
| C7 | New order — drop-off | Sets where the order is delivered, with a pin and a landmark, and can save the place. |
| C8 | Pin picker | A map for placing a pin exactly, using GPS or by moving the map. |
| C9 | Review & send | Shows the shops, delivery place, fee, limit and rules, then sends the order. |
| C10 | Order tracking | Shows the order's progress, the driver on the map, and each shop's status and price. |
| C11 | Approve price | Lets the customer approve or reject the price the driver found at a shop. |
| C12 | Delivery & bill | Shows what to pay the driver and how (cash or the driver's wallet or bank account). |
| C13 | My orders | Lists the customer's past orders. |
| C14 | Saved places | Lets the customer edit or delete saved delivery places and saved shops. |
| C15 | Settings | Changes language and name, signs out, or deletes the account. |
| C16 | Blocked | Tells a blocked customer why, and how to contact support. |
| D1 | Sign-in | Signs the driver in with a phone code (only numbers the admin added). |
| D2 | Permissions | Asks for location, notification and camera access before the driver can work. |
| D3 | Home / Go online | Lets the driver go online or offline. |
| D4 | Order pool | Lists open orders the driver can take. |
| D5 | Order preview | Shows one open order's stops and fee, with an Accept button. |
| D6 | Active order | Shows all stops on a map in order, with Navigate, Call and status for each. |
| D7 | At shop | Shows what to buy at this shop, or lets the driver report the shop is closed or the pharmacy refused. |
| D8 | Price quote | Sends the shop's price and a photo to the customer and waits for approval. |
| D9 | Buy & receipt | Records what the driver paid and a photo of the receipt. |
| D10 | Delivery | Guides the driver to the customer and records delivered, unreachable or refused. |
| D11 | Payment | Shows the amount to collect and records how the customer paid. |
| D14 | Payment accounts & settings | Stores the driver's wallet and bank details shown to customers, and language. |
| D15 | Sync status | Shows actions and photos still waiting to be sent because of a weak connection. |
| A1 | Sign-in | Signs the admin into the dashboard. |
| A2 | Live orders | Shows all active orders and highlights ones no driver has taken. |
| A3 | Order detail | Shows everything that happened in one order, and lets the admin assign, cancel or close it. |
| A4 | Drivers | Adds and manages drivers. |
| A7 | Customers | Finds a customer, shows their history, and blocks or unblocks them. |
| A8 | Zones & fees | Sets delivery zones, zone fees and the extra-shop fee. |
| A9 | Settings | Changes limits, timeouts and working hours, and pauses the service. |
| A10 | Reports | After launch. Shows daily and weekly totals. |
| A11 | Audit log | After launch (the server records admin actions from day one). Lists every change an admin made. |

Rules that apply to every mobile screen:

*   Arabic by default, right-to-left; English from Settings. Amounts shown as
    "85.50 ₪" with Western digits (assumed; see Q22).
*   A thin banner at the top shows "No connection — showing data from HH:MM"
    when offline, and "N actions waiting to send" in the driver app when the
    outbox is not empty.
*   Any screen with a map also shows the stop's name and landmark text as
    plain text, because map tiles may not load on a weak connection. Pins
    are stored as coordinates and can be set from GPS even when the map is
    blank.
*   A forced-update screen replaces everything when the app version is below
    `minAppVersion`.
*   Errors returned by server functions are shown as plain sentences from a
    fixed list (for example "This order was already taken by another driver"),
    never raw error codes.

#### 9.1 Customer app: Sarie3 / سريع (`com.sarie3.customer`)

| # | Screen | Contents and actions |
| --- | --- | --- |
| C1 | Language & welcome | Choose Arabic / English (first launch only). |
| C2 | Phone sign-in | Phone number field with +970 / +972 prefix; "Send code". Code entry (6 digits), resend after 60 s, "Send by WhatsApp instead" after 2 failed SMS attempts. Errors: too many attempts, wrong code. |
| C3 | Profile setup | Name (required). Shown once after first sign-in. |
| C4 | Home | Service status card (open / closed until HH:MM / paused). "New order" button (disabled when closed, with reason). Active order card (status, driver name, last update time) if any. Links to My orders, Saved places, Settings. |
| C5 | New order — stops | List of shop stops (1 to `maxStopsPerOrder`). "Add shop" opens C6. Each card shows shop name, items text, type icon; edit / remove; drag to reorder. |
| C6 | Add / edit shop stop | Type: Food & drinks / Shop / Medicine without prescription / Medicine with prescription. "Pick from my shops" list (saved shops) **or** shop name + pin on map (C8) + optional landmark. "What to buy" text (required). Prescription type: "Upload prescription photo" (camera or gallery, required). |
| C7 | New order — drop-off | Pick a saved place, or "Use my current location" then drag the pin (C8). Landmark text (required). Checkbox "Save this place" + label (Home / Work / custom). "Confirm location" button must be tapped before continuing. |
| C8 | Pin picker (shared) | Full-screen Google Map with a fixed centre pin; "Use my current location" button; satellite toggle; shows GPS accuracy ("± 25 m"). If GPS fails: message and manual placement. If the map does not load: GPS-only placement with a note. |
| C9 | Review & send | Each stop (name, items, landmark); drop-off and landmark; delivery fee (zone fee + extra shops); your order limit ("items up to 100 ₪"); any debt from earlier orders; rules shown in plain words: you approve each shop's price before the driver pays; if every shop fails you pay half the fee; cancelling is free until the first purchase; refusing after approval blocks your account. "Send order". |
| C10 | Order tracking | Status timeline (order statuses in plain words). Map with driver's last position, all stops numbered and drop-off; "updated N min ago". List of stops with each stop's status and approved / bought amount. Buttons: **Call driver** (always visible once a driver accepted, opens the phone dialler), WhatsApp driver, **Cancel order** (free; shown only until the first item is bought, then replaced by the note "Cancelling is not possible after a purchase"), Remove a stop (pending stops only). |
| C11 | Approve price | Opens from push or from C10 when a stop is `AWAITING_APPROVAL`. Shop name, amount, photo of items/prices (tap to zoom), remaining limit, countdown to timeout. "Approve 85 ₪" / "Reject" / "Call driver". |
| C12 | Delivery & bill | At `ARRIVED`/`DELIVERED`: items total per shop with receipt photos, delivery fee, debt, total to pay. Choose how to pay: Cash, or Jawwal Pay / PalPay / Bank of Palestine (shows the driver's account details). For a transfer: "Upload transfer screenshot" (camera or gallery, required), then "Waiting for driver to confirm". |
| C13 | My orders | List with date, status, total; tap for C10 in read-only mode. |
| C14 | Saved places | List; rename, move pin, delete. Saved shops listed in a second tab (rename / delete). |
| C15 | Settings | Language, name, notification permission status, "Delete my account" (confirmation; refused while an order is active), sign out, app version. |
| C16 | Blocked | Shown instead of C4 if blocked: reason and a "Call support" button. |

#### 9.2 Driver app: Sarie3 Driver / سريع - السائق (`com.sarie3.driver`)

| # | Screen | Contents and actions |
| --- | --- | --- |
| D1 | Sign-in | Same as C2, but only for phone numbers the admin registered as drivers (Q10). |
| D2 | Permissions | Location (including "allow all the time" explanation for the foreground service), notifications, camera. Cannot go online without location and notifications. |
| D3 | Home / Go online | Online / offline switch; working-hours notice. |
| D4 | Order pool | List of open orders, newest first: zone of drop-off, number of shops, stop types (prescription shows only "prescription item"), shop names, distance from driver to first shop, fee. Auto-refreshes live and polls every 30 s as backup. Tap → D5. |
| D5 | Order preview | Map with numbered stops and drop-off; items text for non-prescription stops; fee; order limit. Prescription stops show only "Prescription item"; **the prescription photo is never shown here** (the server does not give access until accept). "Accept" (online only; shows "Confirming…" then "Accepted" or "Taken by another driver"). |
| D6 | Active order | Map of all stops numbered (shop 1 → shop 2 → customer) and driver position; list of stops with status; per stop "Navigate" (opens Google Maps) and "I'm here"; "Call customer", "WhatsApp customer"; prescription photos viewable from here and D7. **"Cancel order"** (hidden after a purchase) asks for a reason: *Shop closed* (opens D7 to mark that shop unavailable; the order continues), *Customer unreachable* (enabled only after calling the customer and waiting 10 min; order returns to the pool. |
| D7 | At shop | Stop name, items text, landmark, prescription photo (prescription stops only, after accept). Buttons: "Enter price" → D8; "Shop closed / items not available" (reason); "Pharmacy refused" (prescription stops). Option "Correct shop location" (Q12). |
| D8 | Price quote | Amount field (₪), photo of items or price (camera), remaining order limit; "Send to customer". Shows "Waiting for customer… (timer)". When the customer is offline: "Call customer" then "Customer approved by phone" (enabled only after the call button was tapped). Result: Approved → D9; Rejected / timed out → back to D6. |
| D9 | Buy & receipt | Approved amount; receipt amount field (must not exceed approved); receipt photo; "No printed receipt" switch (requires a photo of the goods). "Mark bought". |
| D10 | Delivery | Drop-off pin, landmark text, Navigate, Call. "I've arrived" → shows door-wait timer; after 10 min "Customer not reachable" becomes active. "Delivered". "Customer refused". |
| D11 | Payment | Total to collect broken down (items per shop, fee, debt). Cash: "Cash received". Transfer: shows the customer's screenshot when uploaded. |
| D14 | Payment accounts & settings | Driver's own Jawwal Pay / PalPay / bank details shown to customers; language; sign out. |
| D15 | Sync status | Outbox list (action, order, waiting / failed / conflict) and photo uploads with progress; "Retry now". |

#### 9.3 Admin web dashboard: Sarie3 Admin

| # | Page | Contents and actions |
| --- | --- | --- |
| A1 | Sign-in | Email + password (admin accounts only; role checked on the server). |
| A2 | Live orders | Table of active orders (status, age, customer, driver, zone, amount); orders in `NO_DRIVER_ALERT` highlighted with sound; filters. Row → A3. |
| A3 | Order detail | Full timeline of events with times and actors; stops with quotes, approvals (app / call), receipts and photos; driver's last position on a map. Actions: assign driver, cancel (reason), override close. |
| A4 | Drivers | Add driver (name, phone, ID, vehicle). |
| A7 | Customers | Search by phone; order history; refused / unreachable counts; debt; block / unblock (reason). |
| A8 | Zones & fees | Zones list (name Ar / En, fee, active); extra shop fee. |
| A9 | Settings | All settings from section 3 with current value, edit and change history; working hours per weekday; holidays; pause switch at the top of every page. |
| A10 | Reports | **After launch.** Per day / week: orders by final status, average time to accept. |
| A11 | Audit log | **After launch (screen only).** Every admin action with before / after values. The server writes `adminAudit` entries from day one. |

### 10. Notifications

Sent by the Firestore trigger on new order events. Text in the recipient's
language. Each also appears in the app's status timeline, so a missed push
loses nothing.

| Event | Customer | Driver | Admin (dashboard + push) |
| --- | --- | --- | --- |
| Order created | — | All online free drivers: "New order: N shops, zone X" | — |
| No driver after 10 min | "We are still looking for a driver" | Re-sent to online free drivers | Alert |
| No driver after 30 min (auto-cancel) | "No driver was available. Your order was cancelled at no cost; you can order again" | Order removed from the pool | Shown in the live orders list |
| Accepted | "Driver NAME accepted your order" | — | — |
| Quote submitted | "Approve price at SHOP: 85 ₪" (high priority) | — | — |
| Quote approved / rejected / timed out | — | "Customer approved / rejected / did not answer" | — |
| Stop unavailable / refused by pharmacy | "SHOP: not available / pharmacy refused" | — | — |
| On the way / arrived | "Driver is on the way / at your location" | — | — |
| Customer unreachable / refused | "Order cancelled; your account is blocked" | — | — |
| Closed | "Order complete. Total paid: X ₪" | — | — |
| Closing-time cancellation | "Cancelled at closing time; order again tomorrow" | — | — |
| Admin assign / cancel | Message | Message | — |

### Decisions still needed for this section

*   **Q16. Zones.** Admin draws each zone's area on a map (server finds the
    zone from the drop-off pin), or the customer picks the zone name from a
    list (server checks the pin is roughly inside it)?
*   **Q17. Server region.** Which Google Cloud region hosts the functions and
    database: a European region (lower delay from Gaza) or a US region (where
    some free storage quotas apply)?
*   **Q18. Debt from a failed order.** Is the half fee added to the customer's
    next order (proposed), or must the driver collect it at the door?
*   **Q19. Customer rejects every quote.** Does the half-fee rule also apply
    when every stop ended because the customer rejected the price, or only
    when shops were closed, out of stock or refused?
*   **Q20. Partial refusal at the door.** Can a customer refuse some items and
    accept the rest?
*   **Q21. GitLive coverage.** Confirm against the current GitLive Firebase
    Kotlin SDK docs which of these work from shared code: phone sign-in,
    custom-token sign-in (WhatsApp fallback), callable functions with
    timeouts, Storage resumable upload, Firestore offline persistence
    settings. Anything not covered moves to `androidMain` platform code.
*   **Q22. Digits.** Western digits (0–9) or Arabic-Indic digits (٠–٩) in the
    Arabic interface? Amounts are always stored as numbers; this affects
    display only.
*   **Q23. Admin sign-in.** Email and password for admins (assumed in A1), or
    phone code like the apps?

## Alternatives Considered

### Alternative A: Start with no code (WhatsApp + Google Sheet)

*   **Pros**: Zero build cost; customers use WhatsApp's own location sharing;
    drivers claim jobs in a group chat; rules can change daily.
*   **Cons**: The owner does all dispatch and bookkeeping by hand; does not
    scale past a few dozen orders a day.
*   **Reason for Rejection**: Rejected by author: the full app spec is wanted
    now. A short WhatsApp pilot may run alongside it to test the rules (time
    limits, fees, approval behaviour), not to replace the app.

### Alternative B: Telegram bot for drivers instead of a driver app

*   **Pros**: Free API; works on slow connections and queues messages itself;
    inline Accept buttons can do a single-winner claim on the server; photos
    and live location built in; removes the driver app, its offline queue and
    push setup.
*   **Cons**: Depends on every driver using Telegram; little control over the
    screens (quote → approval → receipt flow becomes a chat script).
*   **Reason for Rejection**: Rejected by author: a native driver app (Sarie3
    Driver) gives a controlled step-by-step flow and is part of the requested
    product.

### Alternative C: Flutter for the mobile apps

*   **Pros**: One codebase for Android and iOS; mature Firebase plugins
    (FlutterFire) covering phone sign-in, push, Crashlytics and App Check from
    shared code; built-in offline Firestore cache.
*   **Cons**: Dart instead of Kotlin; the author works in Android Studio with
    Kotlin.
*   **Reason for Rejection**: Rejected by author: Kotlin Multiplatform with
    Compose Multiplatform was chosen. Cost of this choice: phone sign-in, push,
    Crashlytics and App Check need Android-specific code now and an iOS
    version later (Q21).

### Alternative D: Supabase (PostgreSQL) as the backend

*   **Pros**: Row-level rules for prescription photos.
*   **Cons**: No offline layer (the app needs its own queue, which this design
    needs anyway for function calls); free tier pauses idle projects and has
    no backups (about $25 a month once live); SMS sign-in needs an outside
    provider; no first-party Kotlin Multiplatform SDK comparable to GitLive's.
*   **Reason for Rejection**: Rejected by author: Firebase chosen. Money and
    accept rules are enforced in Cloud Functions transactions instead of
    database constraints.

### Alternative E: Own server (rented VPS with PostgreSQL)

*   **Pros**: Lowest monthly cost (about $5); full control; no free-tier
    limits or card rules.
*   **Cons**: Sign-in, file access rules, backups, monitoring and uptime are all
    the owner's job; a night-time outage has nobody to fix it.
*   **Reason for Rejection**: Rejected by author: Firebase chosen to avoid
    running a server.

### Alternative F: OpenStreetMap with MapLibre and an offline Gaza map file

*   **Pros**: Map shows with no connection; no per-view cost or billing key;
    OSM data of Gaza maintained by humanitarian mappers.
*   **Cons**: More setup (building and shipping the map file, attribution);
    no satellite view for placing pins; plainer style; the file goes out of
    date unless rebuilt.
*   **Reason for Rejection**: Rejected by author: Google Maps chosen for the
    on-screen map. Consequence: map areas not seen before stay blank offline,
    so every map screen also shows the stop name and landmark text, and pins
    can be set from GPS without the map.

### Alternative G: Admin dashboard in Compose for Web or a low-code tool

*   **Pros**: Compose for Web (Kotlin/Wasm) would reuse the shared Kotlin code
    and Arabic strings; a low-code tool (Appsmith, Retool) would give tables
    and forms almost without code.
*   **Cons**: Compose for Web is a newer target, GitLive's Wasm support is
    uncertain and Arabic right-to-left text rendering in its canvas UI is
    unproven; low-code tools have weak right-to-left support, free-tier limits,
    and may need a Firebase service-account key held by a third party.
*   **Reason for Rejection**: Rejected by author: Sarie3 Admin is a TypeScript
    web app on Firebase Hosting, in the same language as the Cloud Functions,
    sharing their request and response types.

### Alternative H: Open order pool with no price approval (driver buys, customer pays whatever the receipt says)

*   **Pros**: Fastest flow at the shop; no waiting for the customer.
*   **Cons**: The driver carries the full risk of refusal or dispute;
    customers can deny agreeing to the amount.
*   **Reason for Rejection**: Rejected by author: the customer must approve
    each shop's total in the app (or by a call placed through the app) before
    the driver pays.

### Alternative I: Driver cancel as a plain cancel for every reason

*   **Pros**: One simple rule: any cancel returns the order to the pool.
*   **Cons**: "Shop closed" would bypass the half-fee rule and send the next
    driver to the same closed shop; "customer unreachable" would duplicate the
    approval timeout and door-wait rules.
*   **Reason for Rejection**: Rejected by author.

### Alternative J: Store-staff app and partner stores

*   **Pros**: Prices and stock known in advance; stores confirm orders.
*   **Cons**: Requires signing up shops in Gaza, which the service does not
    plan to do; customers want any shop.
*   **Reason for Rejection**: Rejected by author: customers name any shop; no
    partner stores, no store-staff app.

### Alternative K: Ready-made delivery app templates (for example 6amMart, StackFood)

*   **Pros**: Many screens already built.
*   **Cons**: They assume partner stores with menus, online payment and a
    Laravel backend, none of which fit this service; they would have to be
    taken apart rather than extended.
*   **Reason for Rejection**: Not chosen: suggested against by the brainstorm
    reviewers for the reasons above.

### Alternative L: iOS at launch

*   **Pros**: Reaches iPhone users from day one.
*   **Cons**: Needs a Mac or cloud Mac build, an Apple Developer account that
    may be hard to enrol in and pay for from Palestine, and iOS versions of the
    platform-specific code (sign-in, push, maps, location).
*   **Reason for Rejection**: Rejected by author: Android first; iOS later from
    the same shared Kotlin code.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Starting point

The working folder already holds a Kotlin Multiplatform template from the
IDE wizard: `:androidApp` (package `com.example.sarie3`), `:shared` (Compose
Multiplatform, Android + iOS targets) and `iosApp/` (Xcode project). Kotlin
2.5.0, Compose Multiplatform 1.13.0, AGP 9.3.1, min SDK 28, target SDK 37,
versions kept in `gradle/libs.versions.toml`. The plan below turns this into
two Android apps, shared Kotlin modules, a Firebase backend and an admin web
app. iOS folders stay but are not built until after launch.

Library versions: the latest stable release at implementation time, pinned
once in `gradle/libs.versions.toml` (Kotlin side) and `package.json` (TypeScript
side). No version ranges.

### Blocking decisions with the defaults this plan uses

The plan is written so it can be implemented as is. Where an open question is
still unanswered, the plan uses the default below. Changing a default later
touches only the files named.

| Q | Default used | Files affected if changed |
| --- | --- | --- |
| Q6 paper prescriptions | Not supported at launch; pharmacist refusal path used | none now |
| Q9 SMS | Firebase phone auth first; WhatsApp code fallback through a custom-token function using the WhatsApp Cloud API | `backend/functions/src/auth/whatsappOtp.ts` |
| Q10 driver accounts | Admin creates driver accounts (A4); only registered numbers can sign in to Sarie3 Driver | `backend/functions/src/admin/drivers.ts` |
| Q11 retention | Prescription photos 30 days after order end; receipts, quotes, transfer screenshots 180 days; driver locations deleted at order end | `backend/functions/src/scheduled/retention.ts`, settings |
| Q12 shop pin correction | Driver can correct; correction updates the customer's saved shop | `backend/functions/src/orders/stops.ts` |
| Q13 stop order | Driver may visit pending stops in any order | `backend/functions/src/orders/stops.ts` |
| Q14 fee and shop pins | Fee from drop-off zone only; shop pins must be inside the Gaza Strip boundary | `backend/functions/src/pricing/pricing.ts` |
| Q15 pin without GPS | Manual pins accepted and marked `placedBy: manual` | none |
| Q16 zones | Admin draws zone areas as polygons; server finds the zone from the drop-off pin; pin outside every zone is refused with a message | `backend/functions/src/pricing/zones.ts`, `admin/src/pages/ZonesPage.ts` |
| Q17 region | `europe-west1` for Functions and Firestore | `backend/firebase.json`, function options |
| Q18 failed-order half fee | Added to the customer's next order as debt | `backend/functions/src/orders/finish.ts` |
| Q19 all quotes rejected | Half fee also applies | `backend/functions/src/orders/finish.ts` |
| Q20 partial refusal | Not supported: refusal is for the whole order | none now |
| Q22 digits | Western digits | `shared-ui/.../Formatting.kt` |
| Q23 admin sign-in | Email + password (Firebase Auth), admin role in a custom claim | `backend/functions/src/admin/admins.ts`, `admin/src/auth.ts` |
| Q24 unreachable before purchase | Half fee as debt on the next order | `backend/functions/src/orders/driverCancel.ts` |
| Q25 transfer without screenshot | Driver may confirm without it; the order is flagged for the admin | `backend/functions/src/orders/payment.ts` |
| Q21 GitLive coverage | Phone sign-in, FCM, Crashlytics, App Check in `androidMain`; Auth (custom token), Firestore, Functions, Storage through GitLive | `shared/src/androidMain/...` |

### Target Files to Create/Modify

Paths are relative to the project root. `…` in Kotlin paths stands for the
package folder `com/sarie3/<module>`.

#### Build and project files

##### 1. `settings.gradle.kts` (Modify)

*   **Type / Scope**: Gradle settings
*   **Proposed Changes**: Include the modules `:shared`, `:shared-ui`,
    `:customer-ui`, `:driver-ui`, `:androidCustomerApp`, `:androidDriverApp`.
    Remove `:androidApp`. Add the Google Services and Crashlytics Gradle
    plugin repositories (already covered by `google()`).

##### 2. `build.gradle.kts` (Modify)

*   **Type / Scope**: Root build
*   **Proposed Changes**: Declare (apply false) the plugins: Kotlin
    serialization, SQLDelight, Google Services, Firebase Crashlytics, Secrets
    Gradle plugin (for the Maps API key).

##### 3. `gradle/libs.versions.toml` (Modify)

*   **Type / Scope**: Version catalog
*   **Proposed Changes**: Add GitLive `firebase-auth`, `firebase-firestore`,
    `firebase-functions`, `firebase-storage`; `kotlinx-serialization-json`,
    `kotlinx-coroutines-core`, `kotlinx-datetime`; SQLDelight runtime, coroutines
    extensions and Android driver; Compose Multiplatform navigation; Coil 3
    (image loading, KMP); Android: Firebase BoM with `firebase-messaging`,
    `firebase-crashlytics`, `firebase-appcheck-playintegrity`, `firebase-auth`
    (phone verification UI), `play-services-location`, `maps-compose`,
    `androidx-work-runtime`, `androidx-camera` (or activity-result camera
    contract). Plugins listed in file 2.

##### 4. `gradle.properties` (Modify)

*   **Type / Scope**: Gradle properties
*   **Proposed Changes**: No functional change; add `kotlin.mpp.androidSourceSetLayoutVersion`
    only if the new modules need it. Kept here so every touched build file is
    listed.

##### 5. `.gitignore` (Modify)

*   **Type / Scope**: Git ignore
*   **Proposed Changes**: Ignore `local.properties` (Maps key lives there),
    `backend/functions/lib/`, `backend/**/node_modules/`, `admin/dist/`,
    `admin/node_modules/`, Firebase emulator data, `*.keystore`.

##### 6. `README.md` (Modify)

*   **Type / Scope**: Project documentation
*   **Proposed Changes**: Replace the template text with: what Sarie3 is; module
    map; how to run each Android app, the Firebase emulators, the functions
    tests and the admin app on Windows; where the Maps API key and the
    `google-services.json` files go; link to `docs/designs/sarie3.md`.

#### `:shared` — Kotlin logic and data (KMP, no screens)

##### 7. `shared/build.gradle.kts` (Modify)

*   **Type / Scope**: KMP library build
*   **Proposed Changes**: Namespace `com.sarie3.shared`. Remove Compose
    dependencies (UI moves to `:shared-ui`). Add serialization, coroutines,
    datetime, GitLive Firebase, SQLDelight (database `Sarie3Db`, package
    `com.sarie3.shared.db`). Keep iOS targets declared; iOS frameworks are not
    built in CI until after launch.

##### 8. Delete template files (Delete)

*   **Type / Scope**: Cleanup
*   **Proposed Changes**: Delete `shared/src/commonMain/kotlin/com/example/sarie3/App.kt`,
    `Greeting.kt`, `GreetingUtil.kt`, `Platform.kt`,
    `shared/src/androidMain/kotlin/com/example/sarie3/Platform.android.kt`,
    `shared/src/iosMain/kotlin/com/example/sarie3/Platform.ios.kt`,
    `shared/src/iosMain/kotlin/com/example/sarie3/MainViewController.kt`,
    `shared/src/commonMain/composeResources/drawable/compose-multiplatform.xml`,
    and the template tests `SharedCommonTest.kt`,
    `SharedLogicAndroidHostTest.kt`, `SharedLogicIOSTest.kt`. They are the
    wizard's sample and are replaced by the files below.

##### 9. `shared/src/commonMain/kotlin/…/model/Statuses.kt` (Create)

*   **Type / Scope**: Shared enums
*   **Proposed Changes**: `OrderStatus` (15 values from 2.1 plus
    `CANCELLED_UNREACHABLE`), `StopStatus` (9 values), `StopType`,
    `PaymentMethod`, `DriverCancelReason`, `ApprovalMethod`, `Role`. Each has
    a `wireName` string equal to the TypeScript contract; a test (file 60)
    checks both sides match. Helper `OrderStatus.isFinal`.

##### 11. `shared/src/commonMain/kotlin/…/contract/Requests.kt`, `Responses.kt`, `ErrorCodes.kt` (Create)

*   **Type / Scope**: Function contract (Kotlin side)
*   **Proposed Changes**: One request and response class per callable function
    in section 5. Every mutating request has `clientEventId: String` and
    `expectedStatusVersion: Int`. `ErrorCode` enum (for example
    `ORDER_TAKEN`, `VERSION_MISMATCH`, `OVER_CAP`, `SERVICE_CLOSED`,
    `NOT_ALLOWED_IN_STATUS`, `BLOCKED`, `OUTSIDE_ZONES`), each mapped to a
    string resource key for the user message.

##### 12. `shared/src/commonMain/kotlin/…/data/FunctionsApi.kt` (Create)

*   **Type / Scope**: Repository over GitLive `Firebase.functions`
*   **Proposed Changes**: Converts Firebase errors to `ErrorCode`. Contains no
    business rules.

##### 14. `shared/src/commonMain/sqldelight/com/sarie3/shared/db/Outbox.sq` (Create)

*   **Type / Scope**: SQLDelight schema
*   **Proposed Changes**: Table `outbox(id INTEGER PK, client_event_id TEXT
    UNIQUE, order_id TEXT, function_name TEXT, payload_json TEXT,
    expected_version INTEGER, state TEXT /* waiting|sending|done|conflict|failed */,
    attempts INTEGER, last_error TEXT, created_at INTEGER)`. Table
    `photo_uploads(id, local_path, storage_path, order_id, stop_id, kind,
    state, bytes_sent, attempts)`. Queries for next waiting item per order,
    mark states, list for D15.

##### 15. `shared/src/commonMain/kotlin/…/sync/OutboxProcessor.kt` (Create)

*   **Type / Scope**: Offline action queue
*   **Proposed Changes**: `enqueue(functionName, request)` writes a row and
    wakes the processor. The processor sends rows for one order strictly in
    order, retries with backoff (5 s, 15 s, 60 s, then every 2 min) on network
    errors, marks `done` on success or `ALREADY_APPLIED`, and marks `conflict`
    and stops that order's queue on `VERSION_MISMATCH` /
    `NOT_ALLOWED_IN_STATUS`, exposing the server's current order for the UI.
    `acceptOrder` and `approveQuote` never go through the outbox.

##### 16. `shared/src/commonMain/kotlin/…/sync/PhotoUploader.kt` (Create, `expect` class)

*   **Type / Scope**: Photo upload queue
*   **Proposed Changes**: `expect` interface for compressing a local photo and
    scheduling a resumable Storage upload; shared code records rows in
    `photo_uploads`. Android `actual` in file 23.

##### 17. `shared/src/commonMain/kotlin/…/platform/Platform.kt` (Create)

*   **Type / Scope**: `expect` declarations
*   **Proposed Changes**: `expect` interfaces: `PhoneAuth` (send code, verify
    code), `PushTokens` (current FCM token), `LocationTracker` (start/stop
    foreground tracking for an order), `Dialer` (call / WhatsApp), `Navigator`
    (open navigation to a pin), `CrashReporter`, `AppInfo` (version code),
    `NetworkStatus` (online flag).

##### 18. `shared/src/commonMain/kotlin/…/AppContainer.kt` (Create)

*   **Type / Scope**: Manual dependency wiring
*   **Proposed Changes**: Builds repositories, outbox and platform services
    once per app from a `PlatformServices` object passed in by the Android
    app. Chosen over a DI library to keep dependencies small.

##### 19. `shared/src/androidMain/kotlin/…/platform/AndroidPhoneAuth.kt` (Create)

*   **Type / Scope**: Android platform code
*   **Proposed Changes**: Firebase Android `PhoneAuthProvider` verification
    (needs the `Activity`); on success signs in; GitLive `Firebase.auth` then
    sees the same user. WhatsApp fallback: calls `requestWhatsAppCode` /
    `verifyWhatsAppCode` and signs in with the returned custom token.

##### 20. `shared/src/androidMain/kotlin/…/platform/AndroidPush.kt` (Create)

*   **Type / Scope**: Android platform code
*   **Proposed Changes**: `FirebaseMessagingService` subclass: saves the token
    to the user profile, shows notifications in channels `orders` (high
    importance for price approval) and `general`, with Arabic/English text from
    the message data; tapping opens the right screen through a deep link
    (`sarie3://order/{id}` or `sarie3://approve/{orderId}/{stopId}`).

##### 21. `shared/src/androidMain/kotlin/…/platform/LocationService.kt` (Create)

*   **Type / Scope**: Android foreground service, type `location`
*   **Proposed Changes**: Fused location provider; interval 15 s moving / 60 s
    still (from settings); sends only after 20 m movement; writes through
    `LocationRepository`; stops when the order reaches `DELIVERED` or any
    final status. Persistent notification "Sarie3 Driver is sharing
    your location for order #N".

##### 22. `shared/src/androidMain/kotlin/…/platform/AndroidDialer.kt`, `AndroidNavigator.kt`, `AndroidCrashReporter.kt`, `AndroidNetworkStatus.kt`, `AndroidAppInfo.kt` (Create)

*   **Type / Scope**: Android `actual` implementations
*   **Proposed Changes**: Dialer: `ACTION_DIAL tel:` and `https://wa.me/<number>`.
    Navigator: `google.navigation:q=lat,lng`, fallback `geo:lat,lng?q=lat,lng`.
    Crash reporter: Crashlytics. Network: `ConnectivityManager` callback plus
    a check that Firestore's last read was from the server.

##### 23. `shared/src/androidMain/kotlin/…/sync/AndroidPhotoUploader.kt`, `PhotoUploadWorker.kt` (Create)

*   **Type / Scope**: WorkManager upload
*   **Proposed Changes**: Compress to longest side 1600 px, JPEG quality 70
    (target 150–400 KB); enqueue unique work per photo with network constraint;
    Storage resumable upload; update `photo_uploads` and call `photoUploaded`
    function so the server can set `photoState: uploaded`.

##### 24. `shared/src/androidMain/kotlin/…/sync/OutboxWorker.kt` (Create)

*   **Type / Scope**: WorkManager job
*   **Proposed Changes**: Runs `OutboxProcessor` when the app is in the
    background and the network returns, so actions are sent even after the app
    was closed.

##### 25. `shared/src/commonTest/kotlin/…/MoneyTest.kt`, `OutboxProcessorTest.kt`, `StatusContractTest.kt` (Create)

*   **Type / Scope**: Unit tests
*   **Proposed Changes**: Money formatting and parsing (agorot ↔ "85.50 ₪",
    Western digits); outbox order, retry, repeat-is-done, conflict stops the
    queue (with a fake `FunctionsApi`); every enum `wireName` matches the list
    in `backend/contract/statuses.json` (file 60).

#### `:shared-ui` — common Compose pieces

##### 26. `shared-ui/build.gradle.kts` (Create)

*   **Type / Scope**: KMP Compose library, namespace `com.sarie3.ui`
*   **Proposed Changes**: Compose Multiplatform, resources, navigation, Coil 3;
    depends on `:shared`. Android: `maps-compose`.

##### 27. `shared-ui/src/commonMain/composeResources/values/strings.xml`, `values-ar/strings.xml` (Create)

*   **Type / Scope**: Strings
*   **Proposed Changes**: Every user-facing string used by both apps (status
    names, error messages for each `ErrorCode`, banners, buttons). Arabic is
    the default locale shown first; English second.

##### 28. `shared-ui/src/commonMain/composeResources/font/` (Create)

*   **Type / Scope**: Bundled Arabic font
*   **Proposed Changes**: An Arabic + Latin font with an open licence (for
    example Noto Sans Arabic / Noto Sans), regular and bold, so text looks the
    same on all phones.

##### 29. `shared-ui/src/commonMain/kotlin/…/theme/Theme.kt`, `Formatting.kt`, `Locale.kt` (Create)

*   **Type / Scope**: Theme, formatting, language
*   **Proposed Changes**: Material 3 theme with the bundled font; layout
    direction set from the chosen language (RTL for Arabic); money and time
    formatting (Asia/Gaza time zone, Western digits); language choice stored in
    preferences and applied at start.

##### 30. `shared-ui/src/commonMain/kotlin/…/components/` — `OfflineBanner.kt`, `LastUpdated.kt`, `StatusTimeline.kt`, `StopCard.kt`, `MoneyField.kt`, `PhotoPicker.kt`, `ErrorText.kt`, `ConfirmDialog.kt`, `ForcedUpdateScreen.kt`, `PhoneSignInScreen.kt` (Create)

*   **Type / Scope**: Shared composables
*   **Proposed Changes**: Pieces used by both apps: offline / waiting-to-send
    banner; "updated N min ago"; order timeline; stop card with status and
    amounts; money input that accepts Arabic-Indic or Western digits and stores
    agorot; camera/gallery picker (`expect`); error message from `ErrorCode`;
    confirm dialog; forced-update screen; phone sign-in screens (C2/D1 share
    them, the driver app passes "registered drivers only").

##### 31. `shared-ui/src/commonMain/kotlin/…/map/MapView.kt` (Create, `expect`) and `shared-ui/src/androidMain/kotlin/…/map/MapView.android.kt` (Create)

*   **Type / Scope**: Map wrapper
*   **Proposed Changes**: `expect @Composable fun SarieMap(pins, driverPin,
    route order, onPinMoved?, satellite)` and `PinPicker`. Android `actual` uses
    `maps-compose`. Shows a text list of stops under the map when tiles fail to
    load. iOS `actual` added after launch.

#### `:customer-ui` — Sarie3 customer screens (KMP)

##### 32. `customer-ui/build.gradle.kts` (Create)

*   **Type / Scope**: KMP Compose library, namespace `com.sarie3.customer.ui`
*   **Proposed Changes**: Depends on `:shared` and `:shared-ui`.

##### 33. `customer-ui/src/commonMain/kotlin/…/CustomerApp.kt`, `CustomerNavGraph.kt` (Create)

*   **Type / Scope**: App root and navigation
*   **Proposed Changes**: Root composable: forced-update check, sign-in state,
    blocked state, then the navigation graph for C1–C16 and the deep links
    from file 20.

##### 34. `customer-ui/src/commonMain/kotlin/…/screens/` — one file per screen (Create)

*   **Type / Scope**: Screens and their view models
*   **Proposed Changes**: `WelcomeScreen` (C1), `ProfileSetupScreen` (C3),
    `HomeScreen` (C4), `NewOrderStopsScreen` (C5), `EditStopScreen` (C6),
    `DropoffScreen` (C7), `PinPickerScreen` (C8), `ReviewOrderScreen` (C9, calls
    `quoteOrder` to show the server's fee, cap and debt before sending),
    `TrackingScreen` (C10), `ApprovePriceScreen` (C11), `BillScreen` (C12),
    `MyOrdersScreen` (C13), `SavedPlacesScreen` (C14), `SettingsScreen` (C15),
    `BlockedScreen` (C16). Each screen has a `…ViewModel` in the same file or a
    sibling file holding UI state; the draft order (C5–C9) is kept in a
    `NewOrderDraft` saved locally so a failed send does not lose it.

##### 35. `customer-ui/src/commonMain/composeResources/values/strings.xml`, `values-ar/strings.xml` (Create)

*   **Type / Scope**: Customer-only strings
*   **Proposed Changes**: Texts of C1–C16, including the rule texts shown on C9.

#### `:driver-ui` — Sarie3 Driver screens (KMP)

##### 36. `driver-ui/build.gradle.kts` (Create)

*   **Type / Scope**: KMP Compose library, namespace `com.sarie3.driver.ui`
*   **Proposed Changes**: Depends on `:shared` and `:shared-ui`.

##### 37. `driver-ui/src/commonMain/kotlin/…/DriverApp.kt`, `DriverNavGraph.kt` (Create)

*   **Type / Scope**: App root and navigation
*   **Proposed Changes**: Starts the outbox processor and restores an active
    order after app restart.

##### 38. `driver-ui/src/commonMain/kotlin/…/screens/` — one file per screen (Create)

*   **Type / Scope**: Screens and view models

##### 39. `driver-ui/src/commonMain/composeResources/values/strings.xml`, `values-ar/strings.xml` (Create)

*   **Type / Scope**: Driver-only strings

#### Android apps

##### 40. `androidApp/` → `androidCustomerApp/` (Rename and Modify)

*   **Type / Scope**: Android application `com.sarie3.customer`
*   **Proposed Changes**: Rename the folder and module. In
    `androidCustomerApp/build.gradle.kts`: `namespace` and `applicationId`
    `com.sarie3.customer`; apply Google Services, Crashlytics, Secrets plugins;
    depend on `:customer-ui`. `MainActivity.kt` moves to
    `androidCustomerApp/src/main/kotlin/com/sarie3/customer/MainActivity.kt`,
    builds `AppContainer` and shows `CustomerApp()`. `AndroidManifest.xml`:
    permissions (internet, fine location, camera, post notifications), the
    messaging service, deep-link intent filter, Maps API key meta-data from
    the Secrets plugin. `res/values/strings.xml` and `res/values-ar/strings.xml`:
    `app_name` "Sarie3" / "سريع". New launcher icons replace the template ones.
    `proguard-rules.pro`: keep rules for kotlinx-serialization models.

##### 41. `androidCustomerApp/google-services.json` (Create, from the Firebase console)

*   **Type / Scope**: Firebase config for `com.sarie3.customer`
*   **Proposed Changes**: Downloaded after registering the Android app in
    Firebase. Separate files for the `sarie3-dev` and `sarie3-prod` projects via
    `src/debug/` and `src/release/` folders.

##### 42. `androidDriverApp/` (Create)

*   **Type / Scope**: Android application `com.sarie3.driver`
*   **Proposed Changes**: Same structure as file 40 with `applicationId`
    `com.sarie3.driver`, `app_name` "Sarie3 Driver" / "سريع - السائق", depends
    on `:driver-ui`. The manifest does **not** request
    `ACCESS_BACKGROUND_LOCATION` (tracking runs only as a foreground service);
    it adds `FOREGROUND_SERVICE`,
    `FOREGROUND_SERVICE_LOCATION` and declares `LocationService` with
    `foregroundServiceType="location"`. Own `google-services.json` files.

##### 43. `iosApp/` (No change now)

*   **Type / Scope**: iOS entry point
*   **Proposed Changes**: Left as is until after launch; it will become the
    customer iOS app, and a second Xcode project will be added for the driver
    app. Listed so the plan accounts for every existing folder.

#### Backend (`backend/`)

##### 44. `backend/firebase.json`, `backend/.firebaserc` (Create)

*   **Type / Scope**: Firebase project config
*   **Proposed Changes**: Projects `sarie3-dev` and `sarie3-prod`; Functions
    source `functions/`, region `europe-west1`; Firestore rules and indexes;
    Storage rules; Hosting for `admin/dist` on site `sarie3-admin`; emulator
    ports for Auth, Firestore, Functions, Storage.

##### 45. `backend/firestore.rules` (Create)

*   **Type / Scope**: Firestore security rules
*   **Proposed Changes**: As section 8. Client writes allowed only to: own
    `users/{uid}` fields `displayName`, `language`, `pushTokens`; own
    `customers/{uid}/savedPlaces/*`; `orders/{id}/live/location` by the
    assigned driver while the order is active. Pool reads limited to drivers
    and to orders in `NEW`/`NO_DRIVER_ALERT`. Admin role from a custom claim.

##### 46. `backend/storage.rules` (Create)

*   **Type / Scope**: Storage security rules
*   **Proposed Changes**: Prescriptions readable by the order's customer, the
    assigned driver (checked with `firestore.get` on the order) and admins;
    customer may write only to their own order's prescription paths before the
    order is accepted. Quotes and receipts written only by the assigned driver;
    transfer screenshots only by the order's customer. Size limit 2 MB, images
    only.

##### 47. `backend/firestore.indexes.json` (Create)

*   **Type / Scope**: Composite indexes
*   **Proposed Changes**: The four indexes listed at the end of section 4.

##### 48. `backend/contract/` — `statuses.json`, `types.ts` (Create)

*   **Type / Scope**: Shared contract (TypeScript side)
*   **Proposed Changes**: `statuses.json` lists every status, stop status,
    payment method, cancel reason and error code (single source checked by
    both sides). `types.ts`: request/response types for every callable
    function, imported by the functions and the admin app.

##### 49. `backend/functions/package.json`, `tsconfig.json`, `.eslintrc.cjs` (Create)

*   **Type / Scope**: Node project
*   **Proposed Changes**: Node LTS supported by Cloud Functions, TypeScript,
    `firebase-functions` (2nd gen), `firebase-admin`, `zod` (input checks),
    test runner Vitest, `@firebase/rules-unit-testing`. Scripts: `build`,
    `lint`, `test` (runs against the emulators).

##### 50. `backend/functions/src/index.ts` (Create)

*   **Type / Scope**: Function exports
*   **Proposed Changes**: Exports every callable, scheduled and trigger
    function below with region `europe-west1`, App Check enforcement on
    callables, and memory/timeout options.

##### 51. `backend/functions/src/core/` — `transition.ts`, `idempotency.ts`, `auth.ts`, `settings.ts`, `time.ts`, `errors.ts`, `audit.ts` (Create)

*   **Type / Scope**: Common server helpers
*   **Proposed Changes**: `transition.ts`: one function that, inside a
    Firestore transaction, loads the order and stops, checks role, status and
    `expectedStatusVersion`, runs the step's checks, writes the new status,
    increments `statusVersion`, stamps `statusTimes`, writes the `events/{clientEventId}`
    document, and returns the updated order. `idempotency.ts`: if
    `events/{clientEventId}` exists, return its stored result. `settings.ts`:
    cached read of `settings/current`. `time.ts`: Asia/Gaza working-hours and
    month-key helpers. `errors.ts`: `ErrorCode` → `HttpsError`. `audit.ts`:
    writes `adminAudit` entries.

##### 52. `backend/functions/src/orders/` — `createOrder.ts`, `quoteOrder.ts`, `accept.ts`, `stops.ts`, `delivery.ts`, `payment.ts`, `customerCancel.ts`, `driverCancel.ts`, `finish.ts` (Create)

*   **Type / Scope**: Order callables
*   **Proposed Changes**:
    *   `quoteOrder`: returns zone, fee, cap, debt and open/closed state for a
        draft order (used by C9; writes nothing).
    *   `createOrder`: checks from the `NEW` row in 2.1; copies fee, cap and
        settings version; adds debt; updates saved shops.
    *   `acceptOrder` / `adminAssign` (in admin file): transaction reads the
        order and the driver; succeeds only if the order is unassigned in
        `NEW`/`NO_DRIVER_ALERT` and `drivers/{uid}.activeOrderId` is null;
        sets both in the same transaction. Firestore retries the transaction on
        contention, so the second caller sees the order taken and gets
        `ORDER_TAKEN`.
    *   `stops.ts`: `arriveAtStop`, `submitQuote` (cap check), `approveQuote`,
        `rejectQuote`, `recordCallTapped`, `recordCallApproval` (15-minute
        window), `markBought` (receipt ≤ approved + tolerance),
        `markUnavailable`, `markRefusedByPharmacy`, `removeStop`,
        `correctShopPin`, `photoUploaded`.
    *   `delivery.ts`: `startDelivery`, `arriveAtDropoff`, `markDelivered`,
        `reportUnreachable` (server-time door wait), `reportRefused` (blocks
        the customer).
    *   `payment.ts`: `uploadTransferProof`, `confirmPayment`.
    *   `customerCancel.ts`, `driverCancel.ts`.

##### 54. `backend/functions/src/pricing/pricing.ts`, `zones.ts` (Create)

*   **Type / Scope**: Fee and zone lookup
*   **Proposed Changes**: Point-in-polygon zone lookup for the drop-off pin;
    Gaza Strip boundary check for shop pins; fee = zone fee + extra-shop fee ×
    (shops − 1); cap by customer's closed-order count.

##### 56. `backend/functions/src/auth/whatsappOtp.ts`, `onUserCreate.ts` (Create)

*   **Type / Scope**: Sign-in support
*   **Proposed Changes**: WhatsApp code request / verify (hashed code, 5-minute
    expiry, 5 attempts, rate limit per phone and per IP), returns a custom
    token. `onUserCreate`: creates `users` and `customers` documents; refuses
    driver role unless the phone was registered by an admin.

##### 57. `backend/functions/src/scheduled/` — `everyMinute.ts`, `nightly.ts`, `retention.ts` (Create)

*   **Type / Scope**: Scheduled jobs
*   **Proposed Changes**: Jobs that run every minute and every night.

##### 58. `backend/functions/src/notifications/onEvent.ts`, `texts.ts` (Create)

*   **Type / Scope**: Push notifications
*   **Proposed Changes**: Trigger on `orders/{id}/events/{eventId}` creation;
    looks up recipients per the table in section 10; sends FCM messages with
    Arabic and English text from `texts.ts`; removes invalid tokens.

##### 60. `backend/contract/statuses.test.ts` (Create)

*   **Type / Scope**: Contract test (TypeScript side)
*   **Proposed Changes**: Checks that `types.ts` enums equal `statuses.json`.
    The Kotlin side checks the same file (file 25).

#### Admin web app (`admin/`)

##### 61. `admin/package.json`, `tsconfig.json`, `vite.config.ts`, `index.html` (Create)

*   **Type / Scope**: Web project
*   **Proposed Changes**: Vite + TypeScript, Firebase JS SDK, a small component
    library with right-to-left support, a router. `index.html` sets
    `<html lang="ar" dir="rtl">`, title "Sarie3 Admin". Imports types from
    `../backend/contract/types.ts`.

##### 62. `admin/src/main.ts`, `firebase.ts`, `auth.ts`, `router.ts`, `i18n/ar.json`, `i18n/en.json` (Create)

*   **Type / Scope**: App setup
*   **Proposed Changes**: Firebase init (dev/prod from env), App Check (reCAPTCHA
    Enterprise), email/password sign-in with admin-claim check, routes for A1–A9,
    Arabic default with English switch.

#### Documentation and tooling

##### 64. `docs/designs/sarie3.md` (Create at finalization)

*   **Type / Scope**: Design document
*   **Proposed Changes**: The final version of this draft.

##### 65. `.github/workflows/ci.yml` (Create, only if the project is pushed to GitHub)

*   **Type / Scope**: CI
*   **Proposed Changes**: On push: `./gradlew :shared:allTests
    :androidCustomerApp:assembleDebug :androidDriverApp:assembleDebug lint`;
    `npm ci && npm run lint && npm test` in `backend/functions` with the
    Firebase emulators; `npm run build` in `admin/`.

### Build order

1.  Server rules and their tests. Nothing else is useful until these pass.
2.  `:shared` models, functions API, repositories, outbox (files 7–25).
3.  `:shared-ui` (files 26–31).
4.  `:driver-ui` + `androidDriverApp` (files 36–39, 42), tested against the
    emulators with two phones.
5.  `:customer-ui` + `androidCustomerApp` (files 32–35, 40–41).
6.  Admin app (files 61–63).
7.  Production Firebase project, Play Console closed testing for both apps.

### Verification Plan

*   **Compilation/Build**: `./gradlew :androidCustomerApp:assembleDebug
    :androidDriverApp:assembleDebug`; `npm run build` in `backend/functions`
    and `admin`.
*   **Unit Tests**: `./gradlew :shared:allTests` (Kotlin);
    `npm test` in `backend/functions` (runs on the Firebase emulators).
*   **Static Analysis & Linting**: `./gradlew lint`; `npm run lint` in
    `backend/functions` and `admin`.
*   **Test Coverage Requirement**: every transition row in sections 2.1 and
    2.2 has at least one passing test and one refused-case test; all money
    functions 100 % line coverage.
*   **E2E/Integration (manual, on two Android phones + dashboard, against the
    emulators, then the dev project)**: run CUJ 1–8. In addition:
    *   accept race: two drivers tap Accept together 10 times; always one
        winner;
    *   airplane mode during D8–D10: actions and photos send once when back
        online; D15 shows them while waiting;
    *   admin cancels while the driver is offline: driver sees the conflict
        message on reconnect;
    *   driver cannot see a prescription photo before accepting (check with a
        direct Storage URL too);
    *   Arabic right-to-left on every screen; English switch;
    *   location writes per order stay within the estimate in section 7
        (check Firestore usage in the console after a test day).
*   **Pilot measures** (from the WhatsApp pilot and the first month).

--------------------------------------------------------------------------------

*Drafted with EGM*
