# Sarie3 (سريع) — Business Requirements Document

> **Public edition.** Internal rules about company revenue, driver charges and compensation are left out.

*   **Author:** abdalqader98
*   **Date:** 2026-12-14 (updated 2026-12-25)
*   **Status:** Proposed
*   **Related design:** [docs/designs/sarie3.md](../designs/sarie3.md)

This document says **what** Sarie3 must do for the business and its users.
The design document says **how** it is built. If the two disagree, raise it;
do not pick one silently.

--------------------------------------------------------------------------------

## 1. Project overview

Sarie3 is a "buy for me" errand delivery service in the Gaza Strip. A customer
asks a driver to buy items from any shops the customer names (food and drinks,
groceries and other goods, medicine with or without a prescription) and bring
them to the customer.

There are no partner stores. The driver pays at each shop with their own
money, but only after the customer has approved the real price in the app. The
customer pays the driver back on delivery, in cash or by transfer to the
driver's own wallet or bank account.

The service has three parts:

| Part | Name (English / Arabic) | Platform at launch | Package / ID |
| --- | --- | --- | --- |
| Customer app | Sarie3 / سريع | Android | `com.sarie3.customer` |
| Driver app | Sarie3 Driver / سريع - السائق | Android | `com.sarie3.driver` |
| Admin dashboard | Sarie3 Admin / سريع - الإدارة | Web browser | Firebase Hosting |

The customer app and the driver app are two separate apps.

## 2. Business goals

1.  **Protect drivers' money.** A driver never pays for goods the customer has
    not approved.
2.  **Give customers a clear, trackable service.** The customer always knows
    the order's step, each shop's price, and where the driver is.
4.  **Work in Gaza's conditions.** No reliance on street addresses; keep
    working on weak and dropping internet connections; Arabic first.
5.  **Keep costs low at launch.** About 50 orders a day and 10 drivers should
    cost close to nothing to run, and the service should be able to grow to
    ten times that without a rebuild.

## 3. Target users

### 3.1 Customers

People in the Gaza Strip with an Android phone who want items bought and
delivered. They sign in with their phone number. They may have weak internet,
may not know exact shop locations, and pay in cash or through Jawwal Pay,
PalPay or Bank of Palestine.

### 3.2 Drivers

Up to about 10 drivers at launch, registered by the admin. They carry cash to
buy goods, use Android phones, and work in areas with weak signal.

### 3.3 Admin (owner)

The business owner, using a web browser.

## 4. Business rules

All amounts are in Israeli shekels (₪). Every number below marked
*(setting)* can be changed by the admin.

### 4.1 Delivery fee

*   **Delivery fee** = the zone fee for the delivery location + an extra fee
    for each shop after the first. The admin sets the zones, each zone's fee,
    and the extra-shop fee *(settings)*.
*   The fee is fixed when the order is placed. Later changes to settings do not
    change orders already placed.

### 4.2 Order limits

*   The order limit covers item costs only, not the delivery fee.
*   **New customers:** 100 ₪ per order for their first 3 completed orders
    *(settings)*.
*   **Other customers:** 200 ₪ per order *(setting)*.
*   A shop price that would take the order over its limit is refused; the
    driver and customer agree what to remove.

### 4.3 Price approval before buying

*   At each shop, the driver enters the real total and takes a photo of the
    items or prices, and sends it to the customer.
*   The customer approves or rejects it in the app. If the customer has no
    internet, the driver may call the customer **through the app's call
    button** and record "approved by phone".
*   No approval means the driver does not buy. If the customer does not answer
    within 10 minutes *(setting)*, that shop counts as not approved.
*   After buying, the driver records the receipt amount (not more than the
    approved amount) and a photo of the receipt. If the shop gives no printed
    receipt, the driver photographs the goods instead.

### 4.4 Payment

*   The customer pays the driver directly: item costs per receipt + delivery
    fee + any amount owed from earlier orders.
*   Payment methods: cash, Jawwal Pay, PalPay, Bank of Palestine (to the
    driver's own account).
*   For a transfer, the app shows the customer the account details the driver
    has entered. Only methods the driver has entered are offered; otherwise the
    customer pays cash.
*   The customer is asked for a screenshot of the transfer, and the driver
    confirms the money arrived in their account. The driver can also confirm
    without a screenshot; the order is then flagged for the admin.

### 4.9 Orders that fail

*   **Every shop failed** (closed, items not available, pharmacy refused, or
    price not approved): the customer pays half the delivery fee *(setting)*.
    The app shows this rule before the order is placed. The amount is added to
    the customer's next order.
*   **Customer unreachable before any purchase:** half the delivery fee, added
    to the next order.

### 4.10 No driver accepts

*   New orders appear to all online drivers who have no active order. The server decides, so only one driver can win. Accepting needs an internet
    connection. A driver cannot accept an order they placed as a customer.
*   A driver whose app has not been in contact for 45 minutes *(setting)* is set
    offline and told.
*   **After 10 minutes** with no driver *(setting)*: the admin is alerted and
    the customer is told "We are still looking for a driver". The admin can
    assign a driver by hand.
*   **After 30 minutes** with no driver *(setting)*: the order is cancelled
    automatically at no cost, and the customer is told they can order again.

### 4.11 Working hours

*   The admin sets opening and closing times for each day of the week and
    holidays, in Gaza local time. There is no 24-hour service.
*   Outside working hours, customers cannot place orders and see when the
    service opens.
*   At closing time, orders not yet accepted are cancelled and the customer is
    told they can order again the next day. Orders already accepted are
    completed.
*   The admin can pause the service at once with one switch.

### 4.12 Prescriptions and medicine

*   **Medicine without a prescription:** ordered like any other item, by
    typing what is needed.
*   **Medicine with a prescription:** the customer must upload a photo of the
    prescription. The driver can see the photo **only after accepting** the
    order.
*   The pharmacist makes the final decision. If the pharmacist refuses, the
    driver marks that item "refused by pharmacy", the customer is notified,
    and the rest of the order continues.
*   Prescription photos are deleted 30 days after the order ends.

### 4.13 Blocking

*   A customer is blocked automatically the second time they refuse an approved
    order or are unreachable at the door after a purchase, counted together. The
    first time may not be their fault: the phone network in Gaza is often down.
    The count is not reset by an unblock: the next time blocks again.
*   The admin can block or unblock any customer with a recorded reason.
    Unblocking does not remove a debt.
*   The admin can see a customer's debts and cancel them with a recorded reason,
    except while a driver is collecting one with an order under way.
*   A blocked customer sees the reason and how to contact support.
*   Deleting the account does not remove a block: the number stays blocked until
    the admin unblocks it.
*   One phone number can be used in both apps.

### 4.14 Ratings

*   After delivery, the customer can rate the driver and the driver can rate the
    customer, from 1 to 5 stars with an optional short comment. Both are
    optional and can be skipped.
*   One rating per order from each side, only by the customer and the driver of
    that order, within 7 days after delivery. A rating cannot be changed after
    it is sent.
*   The driver sees only their average and the number of ratings, updated once a
    day, and never who rated them or the comments.
*   The customer does not see that they were rated. Only the admin sees customer
    ratings.
*   The admin sees all averages, ratings and comments. Drivers with at least 5
    ratings *(setting)* and an average below 3.5 *(setting)* are flagged. The admin decides what to do.

### 4.15 Ordering again

*   The customer can turn any past order into a new order draft with the same
    shops, shop locations, items and delivery place, and can change anything
    before sending. Shops the customer had removed are left out.
*   Prescription photos are never copied: the customer uploads a new one.
*   Old prices are never copied. The fee, order limit and any amount owed are
    those that apply on the day.
*   Outside working hours, the working hours are shown instead of the button.
*   If the customer has an unsent order, the app asks before replacing it.

### 4.16 Complaints

*   The customer and the driver can each complain about an order while it is
    active and for 7 days after it ended.
*   They choose a reason (late, rude behaviour, wrong items, price problem,
    payment problem, other), write a short description, and can add one photo.
*   Each complaint belongs to its order. The admin sees it together with the
    order's history and the ratings and comments from both sides.
*   A complaint is *open*, then *in review*, then *resolved*. The admin writes a
    short note to resolve it. The user who complained is notified and can read
    the note.
*   The other side is told neither who complained nor that there is a complaint.
*   One unresolved complaint per person and order at a time.
*   A blocked customer can still complain about an order that ended in the last
    7 days.

## 5. Functional requirements

### 5.1 Customer app (Sarie3)

| ID | Requirement |
| --- | --- |
| CR-1 | Sign in with the phone number and a code sent by SMS; if SMS fails, by WhatsApp. |
| CR-2 | Choose Arabic or English. |
| CR-3 | See whether the service is open, paused or closed, and when it opens. |
| CR-4 | Create an order with 1 to 5 shops. For each shop: type (food and drinks, shop, medicine without prescription, medicine with prescription), shop name, location pin on the map, what to buy, optional landmark, and prescription photo if needed. |
| CR-5 | Pick shops used before without setting their location again. |
| CR-6 | Set the delivery location (required): "Use my current location" by GPS, move the pin to the exact spot, write a landmark, and confirm the pin before sending. |
| CR-7 | Save delivery places (Home, Work, or own name) and pick them later. |
| CR-8 | Before sending, see the delivery fee, the order limit, any amount owed with its reason, and the rules (price approval, half fee if all shops fail, free cancel only before purchase, debt after a delivery that failed at the door, and blocking the second time). If the amount owed changes before sending, the customer is asked again. |
| CR-9 | Follow the order: its step, each shop's status and price, and the driver's position on a map with the time of the last update. |
| CR-10 | Approve or reject each shop's price, with its photo, before the driver buys. |
| CR-11 | Call or WhatsApp the driver once a driver has accepted. |
| CR-12 | Cancel for free before any item is bought; remove shops not yet visited. |
| CR-13 | See the final bill with receipt photos; choose cash or transfer; see the driver's account details for a transfer; upload a transfer screenshot (asked for, not required). |
| CR-14 | See past orders. |
| CR-15 | Edit or delete saved places; rename or delete saved shops. |
| CR-16 | Delete the account from inside the app. Removes the name, phone number, saved places and shops, and the delivery place, items text, prescription photos and transfer screenshots of past orders. Past orders, amounts and receipts stay without personal details. |
| CR-17 | Receive notifications for each important step (driver accepted, price to approve, shop unavailable or refused, on the way, arrived, completed, cancelled). |
| CR-18 | Rate the driver from 1 to 5 stars with an optional comment, once per order, within 7 days after delivery; or skip. |
| CR-19 | Order again from a past order: a new draft with the same shops, items and delivery place, without old prices or prescription photos. See the working hours instead when the service is closed. |
| CR-20 | Complain about an active order or one that ended in the last 7 days, with a reason, a description and an optional photo; follow its status, be notified when it is resolved, and read the admin's note. |

### 5.2 Driver app (Sarie3 Driver)

| ID | Requirement |
| --- | --- |
| DR-1 | Sign in with a phone code; only phone numbers registered by the admin can sign in. |
| DR-2 | Go online and offline. |
| DR-3 | See open orders (delivery zone, number of shops, shop names, fee) and accept one. Prescription photos are not shown before accepting. |
| DR-4 | Have only one active order at a time. |
| DR-5 | See all stops of the active order on one map, numbered in order, and open Google Maps navigation to each stop. |
| DR-6 | Call or WhatsApp the customer. |
| DR-7 | At each shop: send the price and a photo for approval; record "approved by phone" only after calling through the app; record the purchase with the receipt amount and photo; or mark the shop closed, items unavailable, or pharmacy refused. |
| DR-8 | Correct a shop's location pin when it is wrong. |
| DR-9 | At the customer: mark arrived; after 10 minutes with no answer, mark unreachable; mark delivered or refused. |
| DR-10 | Record how the customer paid (cash or transfer) and confirm receipt of the money. A transfer can be confirmed without a screenshot; the order is then flagged for the admin. |
| DR-11 | Cancel an accepted order before any purchase with a reason (shop closed, customer unreachable, other). |
| DR-14 | Enter, change and remove their own wallet and bank account details, which customers see during an active order. |
| DR-15 | Keep working without internet (except accepting an order, rating and sending a complaint): actions and photos are kept on the phone and sent when the connection returns; see what is still waiting to send. |
| DR-16 | Share their location with the customer only during an active order. |
| DR-18 | See their own average rating and number of ratings, without who rated them or the comments. |
| DR-19 | Rate the customer from 1 to 5 stars with an optional comment, once per order, within 7 days after delivery; or skip. |
| DR-20 | Complain about an order, as in CR-20. |

### 5.3 Admin dashboard (Sarie3 Admin)

| ID | Requirement |
| --- | --- |
| AR-1 | Sign in with email and password (admins only). |
| AR-2 | See all active orders live, with orders that have no driver highlighted and an alert sound. |
| AR-3 | See every step of an order with times, prices, approvals (app or phone), receipts and photos, and the driver's position. Find flagged orders, such as a transfer confirmed without a screenshot. |
| AR-4 | Assign a driver to an order, cancel an order (with reason), or close an order by hand. |
| AR-5 | Add drivers. |

| AR-8 | Find customers by phone; see their history and debts; block and unblock them and cancel a debt (with reason). |
| AR-9 | Draw delivery zones on a map and set each zone's fee. |
| AR-10 | Change every rule in section 4 marked *(setting)*, working hours and holidays, and pause the service. |
| AR-11 | Every admin action is recorded on the server (who, what, before, after, why). |
| AR-12 | See each driver's and customer's average rating, number of ratings and comments; see flagged drivers; change the flag's average and its minimum number of ratings in settings. |
| AR-13 | Be alerted to new complaints; see each with its photo, the order's history and both sides' ratings; move it from open to in review to resolved, with a note. |

## 6. Non-functional requirements

| ID | Requirement |
| --- | --- |
| NFR-1 | **Arabic first.** Full right-to-left Arabic interface by default; English as a second language in both apps and the dashboard. |
| NFR-2 | **Weak internet.** Both apps show the last known data and when it was updated when offline. Driver actions and photos are never lost when the connection drops or the app is closed, and are applied exactly once. Every map screen also shows stop names and landmarks as text, because the map may not load. |
| NFR-3 | **One winner.** When several drivers accept the same order, exactly one gets it. |
| NFR-4 | **Rules on the server.** Prices, limits, approvals, status changes and money are checked and recorded only by the server, never decided by the phone. |
| NFR-5 | **Money accuracy.** Amounts are stored exactly (no rounding errors). |
| NFR-6 | **Privacy.** Prescription photos are visible only to the customer, the assigned driver after accepting, and the admin; photos are never opened through public links. Phone numbers and the driver's payment account details are shown to the other party only during an active order. Before accepting, drivers see only the delivery zone and pin, the shops and items (never prescription details), the fee and the order limit. A protected fingerprint of a blocked number, which cannot be read back, is kept after account deletion. Prescription photos are deleted after 30 days, and unused uploads about a day after upload; driver positions when the order ends. Drivers can never see who rated them, and customers never see that they were rated. A complaint is visible only to its author and the admin; its photo is deleted after 180 days. When a customer deletes their account, rating comments and complaint descriptions and photos on their orders are removed, once any open complaint is resolved. |
| NFR-7 | **Security.** Only the apps can call the server (app verification). Sign-in codes are rate-limited. Every admin action is recorded. |
| NFR-8 | **Location and battery.** The driver's location is shared only during an active order, with a visible notification, and only every 15 seconds while moving and every 60 seconds while still. |
| NFR-9 | **Cost.** At about 50 orders a day the service stays within or close to the free usage limits of its cloud services. |
| NFR-10 | **Updates.** The admin can require users of old app versions to update. |
| NFR-11 | **Platforms.** Android 9 (API 28) or newer at launch. The code is shared so that iOS apps can be added later; until then the iOS parts are simple placeholders, and iOS is reported as "not verified" until it is built on a Mac. |
| NFR-12 | **Light and dark mode.** Both mobile apps support light and dark mode, following the phone's setting. |

## 7. Out of scope for launch

*   iOS apps (planned after launch, from the same shared code). Only
    placeholders exist until then.
*   Admin Reports page and Audit log page (admin actions are still recorded on
    the server from day one).
*   Partner stores, store menus, or a store-staff app.
*   Online card payment, or the company holding customer money.
*   In-app chat (phone calls and WhatsApp are used).
*   Automatic dispatch and route optimisation.
*   One driver carrying orders for several customers at once.
*   Tips, scheduled orders, promotions.
*   Ratings of shops.
*   A conversation inside a complaint (one description, one answer).
*   Street address search.
*   Paper prescription pickup from the customer.
*   Refusing only some items at the door (refusal is for the whole order).
*   Phones without Google Play services.
*   24-hour service.

## 8. Success measures

Measured during the WhatsApp pilot (if run) and the first three months:

| Measure | Why it matters |
| --- | --- |
| Orders per day and share completed | Shows demand and how often orders succeed |
| Time from order to driver accepting | Shows whether the pool works; target set after the pilot |
| Share of orders cancelled with no driver (30-minute rule) | Shows whether there are enough drivers |
| Time for customers to approve a shop price | Shows whether the 10-minute limit is right |
| Share of orders where all shops failed | Shows whether the half-fee rule is triggered often |
| Monthly running cost (database use, SMS, maps) | Checks the low-cost goal |
| Complaints of the type "where is my driver?" | Checks whether tracking is clear |
| Average driver rating, and share of orders rated | Shows service quality, and whether customers use the rating |
| Complaints per 100 orders, by reason, and time to resolve | Shows what goes wrong most and how fast it is answered |

## 9. Decisions, open tests and risks

### 9.1 Decisions and open tests

Decided for launch (the owner can change them later):

| Question | Decision |
| --- | --- |
| Location pin placed by hand without GPS? | Accepted |
| Can the driver visit shops in a different order? | Yes |
| Does the fee depend on shop locations? | No, only the delivery zone |
| Can a transfer be confirmed without a screenshot? | Yes, and the order is flagged for the admin |
| Digits in Arabic screens | Western digits (0–9) |
| When does a driver's own average change? | Once a night, so it does not show who gave a rating |
| Who can read rating comments? | The admin only |
| How many ratings before a driver can be flagged? | 5 |
| Several complaints about one order? | One unresolved at a time per person |
| When is the complaining user notified? | When it is resolved; "in review" is only shown in the app |
| Can a blocked customer complain? | Yes, about an order that ended in the last 7 days |
| Customer unreachable at the door? | Same as refusing |
| Is the count reset after an unblock? | No, the next time blocks again |

Still to be tested:

| Question | Plan |
| --- | --- |
| Do SMS codes reach Jawwal and Ooredoo numbers reliably, and at what cost? | Must be tested with real SIMs before launch; WhatsApp code as fallback |
| Which features of the GitLive Firebase library work from shared code? | Per its documentation: phone sign-in, database, server calls, photos, push messages and crash reports. App verification is not covered and uses Android-only code. Tested on Android at the start of the mobile work: sign-in, server calls and working offline all passed. iPhone still to be tested once a Mac is available |

### 9.2 Risks

| Risk | Effect | How it is reduced |
| --- | --- | --- |
| "Approved by phone" cannot be proven | An approval could be disputed | Only possible after calling through the app. |
| Customers do not see the price approval in time | Orders stall at shops | High-priority notification; 10-minute limit; measured in the pilot |
| Not enough drivers at quiet times | Orders cancelled after 30 minutes | Admin alert at 10 minutes; manual assignment |
| Weak or no internet | Late status updates, blank maps | Offline queue on the phone; "last updated" times; text next to every map |
| Google Maps out of date for Gaza | Wrong map background | Pins and landmark text are what count; drivers can correct shop pins |
| SMS codes not delivered | Customers cannot sign up | WhatsApp code fallback; test before launch |
| Photos fail to upload | Orders cannot close. | Uploads retried in the background; admin can close by hand |
| Fake transfer screenshots | Driver loses money | Driver must check their own account before confirming. |
| Cash shortage | Customers cannot pay | Transfers to drivers' wallets and bank accounts allowed |

| Apple account or Mac not available | iOS delayed; iOS problems stay hidden until the first build on a Mac | iOS is out of scope for launch; its status is always reported as "not verified" until then |
| Prescription privacy | Health data exposed | Access limited by the server; deletion after 30 days |
| A driver guesses who gave a low rating | Pressure on the customer | Average updated only once a day; no names, orders or comments shown. With one rating in a day a guess is still possible |
| The other side guesses who complained | Pressure on the person who complained | The app tells them nothing. An order has only two sides, so the admin must take care when contacting the other one |
