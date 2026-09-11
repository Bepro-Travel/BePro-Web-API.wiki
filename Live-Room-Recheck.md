# Live Room Re-check

Prices and availability shown during search can change by the time a guest is ready to book. Before calling [`Book`](Booking), it is **strongly recommended** to re-check the chosen room live with the supplier using these two endpoints — the same pattern as the initial search (an async "begin" call, then poll for results).

## BeginOneHotelSearch

`POST backend/Hotels/BeginOneHotelSearch`

> Step 6: re-checks a specific room live with the supplier right before booking, to confirm it is still available at the shown price. Recommended before `Book` since supplier prices/availability can change between search and booking. Returns a new secondary `SearchToken` — poll it with `GetOneHotelSearchData`.

### Request body

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | The **original** `SearchToken` from `BeginHotelSearch`. |
| `hotels` | array | Hotel(s)/room(s) to re-check live. Normally a single item. Each item: `{ roomBToken, hotelItemCode, multiRoomsBTokens }`. |

Per item:

| Field | Type | Notes |
|---|---|---|
| `roomBToken` | string | Room `bToken` (from `GetHotels`/`HotelInfo`) to re-check. |
| `hotelItemCode` | string | The hotel's item code (`hotel.item.code` from `GetHotels`). |
| `multiRoomsBTokens` | array of string | For multi-room bookings: the room `bToken`s to combine with `roomBToken` (include `roomBToken` itself as the first entry). |

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` | bool | |
| `sessionExpired` | bool | Set if the **original** `searchToken` doesn't resolve. |
| `searchToken` | string | **New, secondary token** for this live re-check. Pass it into `GetOneHotelSearchData` next — **not** the original token. |

## GetOneHotelSearchData

`POST backend/Hotels/GetOneHotelSearchData`

> Step 7: polls the live one-hotel re-check started by `BeginOneHotelSearch`. Call repeatedly with the secondary `SearchToken` returned by `BeginOneHotelSearch` until `PoolingFinished` is `true`, then use the refreshed `bToken`/`rcUniqueKey`/price from the result to call `Book`.

### Request body

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | The **secondary** token from `BeginOneHotelSearch`. |

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `poolingFinished` | bool | While `false`, keep polling. Also becomes `true` automatically after a server-side timeout (~180 seconds) even if not every supplier answered. |
| `hotels` | array of `{ hotel: Hotel, poolingFinished: bool }` | Refreshed hotel/room data — see [Data Models](Data-Models#hotel). Use the fresh `bToken`/`rcUniqueKey`/price from here, not the original search result. |
| `requestResponse` | array | Debug/internal supplier request-response logs — not needed for normal integration use. |

### Notes

- Recommended polling interval: every **1–2 seconds**, same as `GetHotels`.
- Unlike `GetHotels`, **each response contains the full current set** of re-checked rooms gathered so far — replace your local list on each poll rather than merging/accumulating.
- If no rooms are ever returned before `poolingFinished` becomes `true`, treat this the same as "the room is no longer available" and prompt the user to go back and search again — do not attempt to `Book` with stale data from the original search in that case.
- Once you have a fresh room from here, use its `hotel.htuKey` and `roomClasses[].rcUniqueKey`/`bToken` to call [`Book`](Booking) with `afterOneHotelSearch: true`, and pass the **secondary** token (from `BeginOneHotelSearch`) as `searchToken` in that call.

Continue to [Booking](Booking).
