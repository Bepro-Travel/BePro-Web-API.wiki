`POST backend/Hotels/GetHotels`

> Step 3: polls/collects hotel results for a search started with `BeginHotelSearch`. Call this repeatedly (e.g. every 1–2 seconds) with the same `SearchToken`/`SysToken`; each call drains newly arrived hotels since the previous call. Stop polling once `PoolingFinished` is `true`.

### Request body

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | From `BeginHotelSearch`. |
| `sysToken` | string | From `BeginHotelSearch`. |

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

**GetHotels Request Example**
```json
{
"searchToken":"2d3a6474-26c0-4568-bd70-c7c87d2d6026",
"sysToken":"138_Json_HTL-5718_102.138_4234"
}
```

**GetHotels Response example**
```json

```

### Polling recommendations

- Poll every **1–2 seconds** with the same `searchToken`/`sysToken` until `poolingFinished` is `true`.
- **Accumulate** `hotels` across calls yourself — each response only contains what's new since the last call, not the full running list.
- If a response reports `poolingCountAvailable > 0`, more results are immediately ready; you can fire a few more `GetHotels` calls back-to-back (in parallel, up to a handful) instead of waiting for the next tick, then merge and de-duplicate by `htuKey`.
- If `sessionExpired` comes back `true`, stop polling — the search itself needs to be restarted from `BeginHotelSearch`.
- No filtering, sorting or pagination parameters are sent to the server for this endpoint — apply filters (price range, star rating, board type, free-cancellation, etc.) and sorting on your own side against the accumulated hotel list.
- If you abandon a search before `poolingFinished`, call `Hotels/StopPooling` with `{ sysToken }` so the server can stop working on it (optional but recommended; not part of the versioned `client` group).

Continue to [`HotelInfo`](HotelInfo) once you have hotels to show, or [`ChargeConditions`](ChargeConditions) to check refund terms for a specific room.
