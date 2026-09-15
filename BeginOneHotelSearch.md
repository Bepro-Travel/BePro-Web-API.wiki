# BeginOneHotelSearch

`POST backend/Hotels/BeginOneHotelSearch`

Prices and availability shown during search can change by the time a guest is ready to book. Before calling [`Book`](Book), it is **strongly recommended** to re-check the chosen room live with the supplier using this endpoint (and [`GetOneHotelSearchData`](GetOneHotelSearchData)) — the same pattern as the initial search (an async "begin" call, then poll for results).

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

Continue to [`GetOneHotelSearchData`](GetOneHotelSearchData).
