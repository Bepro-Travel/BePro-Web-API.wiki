`POST backend/Hotels/Book`

Booking is a two-step process: `Book` creates a **held, unpaid** booking and returns an `orderId`; [`BookComplete`](BookComplete) confirms it with guest details and a payment choice.

> Step 8: creates a priced, held (not yet confirmed) booking for one room and returns an `OrderId`. Send that `OrderId` (with guest details) to `BookComplete` to finalize it.

Parameters are sent as individual values rather than a JSON body (still via `POST`).

**Request Example**
```json
{
  "hotelUkey": "f73c265c",
  "searchToken": "25669de3-eb3b-4527-b87e-f642bffac703",
  "roomId": "69680c5f",
  "afterOneHotelSearch": true,
  "language": "he"
}
```

### Parameters

| Field | Type | Required | Notes |
|---|---|---|---|
| `hotelUkey` | string | yes | Hotel's `htuKey`. From `GetHotels`/`HotelInfo` normally, or from `GetOneHotelSearchData` when `afterOneHotelSearch=true`. |
| `searchToken` | string | yes | `SearchToken` from `BeginHotelSearch`, or the **secondary** token from `BeginOneHotelSearch` when `afterOneHotelSearch=true`. |
| `roomId` | string | yes | Room's `rcUniqueKey` (despite the name, this is not the `bToken`) — from the same source as `hotelUkey`. |
| `language` | string | no | Language for the booking confirmation. Default `He`. |
| `afterOneHotelSearch` | bool | no | Set `true` to book the room that was just re-checked via [`BeginOneHotelSearch`](BeginOneHotelSearch)/[`GetOneHotelSearchData`](GetOneHotelSearchData) (**recommended**), rather than the original search result directly. |

> **Recommended**: always go through [`BeginOneHotelSearch`](BeginOneHotelSearch) first and call `Book` with `afterOneHotelSearch: true`, using the secondary token and the refreshed room. Booking directly off the original search result (without re-checking) is supported but risks stale price/availability.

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

Continue to [`BookComplete`](BookComplete).
