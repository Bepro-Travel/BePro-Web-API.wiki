# Booking

Booking is a two-step process: [`Book`](#book) creates a **held, unpaid** booking and returns an `orderId`; [`BookComplete`](#bookcomplete) confirms it with guest details and a payment choice.

## Book

`POST backend/Hotels/Book`

> Step 8: creates a priced, held (not yet confirmed) booking for one room and returns an `OrderId`. Send that `OrderId` (with guest details) to `BookComplete` to finalize it.

Parameters are sent as individual values rather than a JSON body (still via `POST`).

### Parameters

| Field | Type | Required | Notes |
|---|---|---|---|
| `hotelUkey` | string | yes | Hotel's `htuKey`. From `GetHotels`/`HotelInfo` normally, or from `GetOneHotelSearchData` when `afterOneHotelSearch=true`. |
| `searchToken` | string | yes | `SearchToken` from `BeginHotelSearch`, or the **secondary** token from `BeginOneHotelSearch` when `afterOneHotelSearch=true`. |
| `roomId` | string | yes | Room's `rcUniqueKey` (despite the name, this is not the `bToken`) — from the same source as `hotelUkey`. |
| `language` | string | no | Language for the booking confirmation. Default `He`. |
| `afterOneHotelSearch` | bool | no | Set `true` to book the room that was just re-checked via [`BeginOneHotelSearch`/`GetOneHotelSearchData`](Live-Room-Recheck) (**recommended**), rather than the original search result directly. |

> **Recommended**: always go through [Live Room Re-check](Live-Room-Recheck) first and call `Book` with `afterOneHotelSearch: true`, using the secondary token and the refreshed room. Booking directly off the original search result (without re-checking) is supported but risks stale price/availability.

### Response — `HotelBookingModel`

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `sessionExpired` | bool | See notes below. |
| `orderId` | int | **Pass this into `BookComplete`.** |
| `hotel`, `roomClass` | object | Snapshot of the priced hotel/room — see [Data Models](Data-Models#hotel). |
| `cancellationPolicy` | object | `{ date, desc, error, isPriceChange, currency, oldPrice, newPrice, infoGrossRateCurrency, infoGrossRate }`. If `isPriceChange` is `true`, the price shown to the guest differs from what was originally searched — surface this before letting the guest continue (see `confirmPriceChange` in `BookComplete` below). |
| `paxes` | array | Placeholder guest list — you'll fill this in for `BookComplete`. |
| `currency`, `totalPrice` | | Held price for the room. |
| `credit2000PaymentInfo` | object | Available installment-plan options, when the account's active payment system is Credit2000 — see [Data Models](Data-Models#payment-settings). Pass the option the guest picks back into `BookComplete.paymentSettings`. |
| `revolut`, `revolutPrice*` | | Only populated when the account's active payment system is Revolut. |
| `oneHotelSearchFailed` | bool | If set, the live re-check invalidated this room (e.g. sold out between re-check and booking) — show a specific "no longer available" message rather than a generic error, and send the guest back to search. |

### Notes

- If the referenced session/re-check token can't be resolved, `sessionExpired: true` is returned.
- The held price/booking has a **limited server-side lifetime** — proceed to `BookComplete` promptly; don't let the guest sit on a review page indefinitely before confirming (see [Conventions](Conventions-and-Error-Handling#time-limited-state-between-steps)).

## BookComplete

`POST backend/Hotels/BookComplete`

> Step 9 (final): confirms the held booking created by `Book`, with the guest/passenger details and payment choice. If `creditCard` is `true`, redirect the guest to the returned `PaymentUrl` to complete payment.

### Request body

| Field | Type | Required | Notes |
|---|---|---|---|
| `orderId` | int | yes | From `Book`. |
| `paxes` | array of `Pax` | yes | Guest/passenger list — at least one required. See [Data Models](Data-Models#guestpax-orderpaxesmodel). |
| `creditCard` | bool | yes | `true` to pay online now via a hosted payment page (response includes `paymentUrl`). `false` to complete the booking without immediate card payment ("pay on account" / pay-later, if enabled for your account). **This field is never a place to send a raw card number or CVV — no such fields exist on this model**; card entry happens on the hosted `paymentUrl` page. |
| `companyId` | string | no | Optional company/agency id. Defaults to `"PRVT"` if empty. |
| `tripId` | string | no | Optional external trip/CRM reference id, echoed back to you for reconciliation. |
| `language` | string | no | Defaults to `He`. |
| `paymentSettings` | object | no | Credit2000 installment-plan selection (from `Book`'s `credit2000PaymentInfo`), only relevant when `creditCard=true` and Credit2000 is the active payment system. Defaults to a single regular payment if omitted. |
| `couponAmount` | int | no | Discount coupon amount, if your account is entitled to apply one. Silently ignored (not an error) if not entitled. |
| `specialRequestMessage` | string | no | Free-text special request from the guest. |
| `selectedRevolutCurrency` | string | no | Only relevant when Revolut is the active payment system. Defaults to `"EUR"`. |
| `confirmPriceChange` | bool | no | Set `true` to confirm proceeding when `Book`'s `cancellationPolicy.isPriceChange` indicated the price increased. |
| `searchToken` | string | no | Optional fallback, used only to resolve the guest's nationality if needed. |
| `screenshots` | array of string | no | Optional client-side screenshots (e.g. of the priced offer), kept for fraud/dispute evidence. |

### Guest/pax field requirements

Field-by-field required/optional-ness for guests is **server-driven** per account/branch (a `bookConfig`, not documented here as a fixed contract) rather than a single fixed rule — expect it to vary per account. As a safe baseline:

- `firstName`, `lastName`, `gender` are required for every guest, English letters only for names (pattern: `^[a-zA-Z\- \/_"',\s]+$`).
- `email` and `phone` are commonly required — validate as a real email / phone number before sending.
- `paxTypeCode` should be one of `ADT` (adult), `CNN` (child), `INF` (infant), `YTH` (youth), `SRC` (senior), matching how the room's occupancy was searched.
- All other `Pax` fields (`passportNumber`, `dob`, loyalty/insurance/baggage fields, etc.) can be left null/default for a plain hotel booking — see [Data Models](Data-Models#guestpax-orderpaxesmodel) for the full field list and which ones are flights/packages-only.

Confirm the exact mandatory-field set for your account with your integration contact, and consider fetching/mirroring whatever equivalent configuration your account is given, rather than hard-coding a single set of "required" fields across all accounts.

### Response — `BookCompleteResult`

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `bookingSuccess` | bool | `true` once the booking is confirmed. |
| `bookBlocked` | bool | `true` if this was a duplicate confirmation attempt for the same `orderId` and was rejected — treat as "already booked", not as a failure to retry. |
| `data` | `HotelBookingModel` | The finalized booking (same shape as `Book`'s response), populated when no card-payment redirect is needed. |
| `creditCard` | bool | Echoes whether a hosted card payment is required. |
| `paymentUrl` | string | **When `creditCard` was `true`: redirect the guest's browser to this URL** to complete payment. |
| `transactionId` | string | Companion to `paymentUrl` — used to check payment status afterwards. |

### Payment flow

If `creditCard: true` in the request:
1. Redirect the guest to `paymentUrl`.
2. After the guest completes (or abandons) payment on that hosted page, poll `Hotels/CheckPaymentStatus` with `{ transactionId }` — recommended cadence: every **5 seconds, up to ~60 tries (~5 minutes)** — until it reports a final status. (`CheckPaymentStatus` is not part of the versioned `client` endpoint group but is required to complete this flow; ask your integration contact for its response shape if you need it.)
3. Show success/failure to the guest based on that status.

If `creditCard: false`, the booking is considered complete immediately in the `BookComplete` response itself — no redirect or polling needed.

### Notes

- `orderId == 0` or a missing `orderId` is rejected outright.
- If the priced booking from `Book` has expired server-side (too much time elapsed), you'll get `errorMessage: "Search result is out of date. Please search again"` — restart from [`BeginHotelSearch`](Hotel-Search).
- Avoid calling `BookComplete` twice for the same `orderId` (e.g. on a client-side retry after a slow response) without checking `bookBlocked` first — the server does guard against it, but design your retry logic to check status rather than blindly resubmit.

## Related endpoint (not in the versioned `client` group)

| Endpoint | Purpose |
|---|---|
| `Hotels/CheckPaymentStatus` | Poll after `BookComplete` with `creditCard: true`, using `transactionId`, to learn whether the hosted payment succeeded. |

This completes the booking flow. See [Data Models](Data-Models) for the shared `Hotel`/`RoomClass`/`Pax`/payment-settings shapes referenced throughout this wiki.
