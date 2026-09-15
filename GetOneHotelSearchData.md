# GetOneHotelSearchData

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
- Once you have a fresh room from here, use its `hotel.htuKey` and `roomClasses[].rcUniqueKey`/`bToken` to call [`Book`](Book) with `afterOneHotelSearch: true`, and pass the **secondary** token (from `BeginOneHotelSearch`) as `searchToken` in that call.

Continue to [`Book`](Book).
