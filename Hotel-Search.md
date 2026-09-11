# Hotel Search

Hotel search is asynchronous: [`BeginHotelSearch`](#beginhotelsearch) starts the search and returns immediately with tokens; [`GetHotels`](#gethotels) is then polled repeatedly to collect results as suppliers respond.

## BeginHotelSearch

`POST backend/Hotels/BeginHotelSearch`

> Step 2 of the flow: starts an asynchronous hotel search. Returns immediately with a `SearchToken`/`SysToken` while results keep arriving from suppliers in the background. Poll `GetHotels` with these tokens to collect results as they come in.

### Request body

| Field | Type | Required | Notes |
|---|---|---|---|
| `checkIn` | date (`yyyy-MM-dd`) | yes | Check-in date; time part ignored. |
| `checkOut` | date (`yyyy-MM-dd`) | yes | Check-out date; time part ignored. |
| `starRating` | int | yes | Minimum star rating filter. `0` = any rating; `3` = 3★ and above; `4` = 4★ and above; `5` = 5★ and above. |
| `nationality` | string | yes | Guest nationality, 2-letter country code (e.g. `"IL"`). Drives pricing and cancellation rules. Default `"IL"`. |
| `searchRadius` | double | yes | Search radius in km around `lat`/`lon`. Default `8`; use `12` when `id` is `"XX"` (see below). |
| `city` | string | yes | Free-text destination label shown to the guest. From [Destination Search](Destination-Search). |
| `id` | string | yes | Destination/geo id, from [Destination Search](Destination-Search). Pass `"XX"` for a free-text search with no specific geo id — the server will clear `id` and widen `searchRadius` to `12` automatically. |
| `lat` / `lon` | double | yes | Destination coordinates, from [Destination Search](Destination-Search). |
| `roomsString` | string | yes | Occupancy for one or more rooms. **See format below.** Default `"2;"` (one room, 2 adults). |
| `recaptchaToken` | string | no | Google reCAPTCHA v3 token. May be omitted if reCAPTCHA validation is disabled for your account. |
| `hotelId` | string | no | Restrict the search to a single hotel by its id. |
| `suppliers` | string | no | Comma-separated list of supplier codes to restrict the search to. |
| `freeCancellation` | bool | no | When `true`, only show hotels/rooms with free cancellation. |
| `searchTypeId` | int | no | Advanced/internal search-strategy selector — leave unset unless instructed otherwise. |

Other fields exist on the model (`selectedHotelName`, `displayExactly`, `roomTokens`, `googleAutocomplete`) but are either legacy, advanced, or purely for display hints — leave them out unless you have a specific reason to set them.

### The `roomsString` format

Every room is separated by `;`. Within a room, the first number is the adult count; any children are appended after an `_`, one age per child (use `1` for an infant). Up to 4 children per room.

| Example | Meaning |
|---|---|
| `2;` | 1 room, 2 adults |
| `2;2` | 2 rooms, 2 adults in each |
| `2;2;1` | 3 rooms: 2 adults / 2 adults / 1 adult |
| `2_5_7` | 1 room: 2 adults + 2 children aged 5 and 7 |
| `2_12` | 1 room: 2 adults + 1 child aged 12 |
| `1_5_7_3_8` | 1 room: 1 adult + 4 children aged 5, 7, 3, 8 |
| `2_1` | 1 room: 2 adults + 1 infant |

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `searchToken` | string | **Primary token.** Pass it into `GetHotels`, `HotelInfo`, `ChargeConditions`, `BeginOneHotelSearch` and `Book`. |
| `sysToken` | string | Identifies the live result queue for this search. Pass it into `GetHotels` to pull newly arrived hotels. |
| `currencyCode` | string | Display currency for this search. |
| `geoPolygons` | array | Map polygon(s) of the searched area (list of lat/lon point lists). |
| `geoCityLocations` | array | Neighborhood/city locations for the destination — useful for building a "search by neighborhood" filter UI. |
| `geoSearch` | object | Resolved geo-search metadata for the destination. |

### Notes

- Validation failure → `hasErrors: true`, `errorMessage: "Filters is not valid"`.
- The search runs against multiple suppliers in parallel in the background — this call does **not** return hotel results itself.
- The `searchToken` is what ties together every later step of this flow — hold onto it for the lifetime of the user's search session (until they start a new search or the session expires, see [Conventions](Conventions-and-Error-Handling#sessionexpired)).

## GetHotels

`POST backend/Hotels/GetHotels`

> Step 3: polls/collects hotel results for a search started with `BeginHotelSearch`. Call this repeatedly (e.g. every 1–2 seconds) with the same `SearchToken`/`SysToken`; each call drains newly arrived hotels since the previous call. Stop polling once `PoolingFinished` is `true`.

### Request body

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | From `BeginHotelSearch`. |
| `sysToken` | string | From `BeginHotelSearch`. |
| `skip` | int? | Reserved for future paging — not currently used. Leave `null`. |

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `sessionExpired` | bool | See [Conventions](Conventions-and-Error-Handling#sessionexpired). |
| `totalHotelsCount` | int | Count of hotels accumulated so far. |
| `poolingFinished` | bool | While `false`, keep polling with the same tokens. |
| `poolingCountAvailable` | int | Hint that more result pages are immediately available — see polling tip below. |
| `remainingHotelsCount` | int | Hotels still expected but not yet arrived. |
| `hotels` | array of `Hotel` | **New hotels since your previous call** — accumulate these client-side. See [Data Models](Data-Models#hotel). |
| `availableBoardTypes` | array | Board types (e.g. breakfast included) seen across results so far, `{ name, code }`. |

### Polling recommendations

- Poll every **1–2 seconds** with the same `searchToken`/`sysToken` until `poolingFinished` is `true`.
- **Accumulate** `hotels` across calls yourself — each response only contains what's new since the last call, not the full running list.
- If a response reports `poolingCountAvailable > 0`, more results are immediately ready; you can fire a few more `GetHotels` calls back-to-back (in parallel, up to a handful) instead of waiting for the next tick, then merge and de-duplicate by `htuKey`.
- If `sessionExpired` comes back `true`, stop polling — the search itself needs to be restarted from `BeginHotelSearch`.
- No filtering, sorting or pagination parameters are sent to the server for this endpoint — apply filters (price range, star rating, board type, free-cancellation, etc.) and sorting on your own side against the accumulated hotel list.
- If you abandon a search before `poolingFinished`, call `Hotels/StopPooling` with `{ sysToken }` so the server can stop working on it (optional but recommended; not part of the versioned `client` group).

Continue to [Hotel Details](Hotel-Details) once you have hotels to show, or [Cancellation Policy](Cancellation-Policy) to check refund terms for a specific room.
