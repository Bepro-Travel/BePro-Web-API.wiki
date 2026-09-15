# Conventions & Error Handling

These rules apply to **every** endpoint in this API unless a page explicitly says otherwise.

## Response envelope

Almost every response includes these two fields at the top level:

| Field | Type | Meaning |
|---|---|---|
| `hasErrors` | bool | `true` if the call failed. **Always check this before using the rest of the response.** |
| `errorMessage` | string? | Human-readable error message when `hasErrors` is `true`. |

The HTTP status code stays **`200 OK`** even when `hasErrors` is `true` — errors are surfaced in the JSON body, not via HTTP status, except for the specific cases noted below (`401`, `429`). Always inspect `hasErrors` rather than relying on the status code.

## SessionExpired

Several endpoints (`GetHotels`, `HotelInfo`, `ChargeConditions`, `BeginOneHotelSearch`, `Book`) additionally return a `sessionExpired: bool` field. This is set when the `searchToken` you sent doesn't resolve to a live search on the server — for example:

- The search is older than the server-side session timeout.
- The token was mistyped or belongs to a different flow (e.g. sending the original `BeginHotelSearch` token where a `BeginOneHotelSearch` secondary token is expected, or vice versa).

When `sessionExpired` is `true`, the rest of the response is not populated — restart the flow from [`BeginHotelSearch`](BeginHotelSearch).

## Polling endpoints

`GetHotels` and `GetOneHotelSearchData` are both **polling** endpoints: the initial call (`BeginHotelSearch` / `BeginOneHotelSearch`) starts an asynchronous background search, and you call the polling endpoint repeatedly with the same token(s) until `poolingFinished` becomes `true`.

- Recommended polling interval: **every 1–2 seconds** (the backend's own XML docs recommend this; the internal frontend polls every 2 seconds).
- `GetHotels` only returns hotels that arrived **since your previous call** — you are responsible for accumulating results client-side across calls. `GetOneHotelSearchData` behaves differently: each call returns the **full current set** of re-checked rooms gathered so far, so you can simply replace your local list each time rather than merge.
- If you no longer need results from an in-flight `BeginHotelSearch` (e.g. the user navigated away or changed the search), call `Hotels/StopPooling` with the `SysToken` to let the server stop working on it. This isn't part of the documented `client` endpoint group but is safe and recommended to call.

## Rate limiting

`Utils/GetGooglePrediction` and `Utils/GetGooglePredictionDetails` are rate-limited per caller (IP + User-Agent), since each call proxies to the paid Google Places API:

- Default limit: **20 requests per 60-second window** (subject to change).
- When exceeded: HTTP **`429`**, with a `Retry-After: <seconds>` header, and a JSON body of `{ "hasErrors": true, "errorMessage": "Rate limit exceeded. Try again in {n} second(s)." }`.
- Respect `Retry-After` and back off — do not tight-loop retry.

## Validation errors

If a request fails model validation (e.g. a required field is missing or malformed), you typically get back `hasErrors: true` with a generic message such as `"Filters is not valid"`, `"Fill in all the fields"` or `"Input data is not valid"` rather than a field-level breakdown. Double-check required fields against each endpoint's page in this wiki before assuming a server-side issue.

## Time-limited state between steps

Several steps in the flow depend on short-lived server-side state:

- The booking created by [`Book`](Book) has a **limited server-side lifetime** — don't delay significantly before calling `BookComplete`, or you'll get an error like `"Search result is out of date. Please search again"`.
- The live re-check started by [`BeginOneHotelSearch`](BeginOneHotelSearch) times out after roughly **180 seconds** if suppliers haven't all responded — `poolingFinished` becomes `true` regardless once that timeout is hit.

## Language and localization

Several endpoints accept a `Language` field of type `eLanguageCode` (used for cancellation-policy text and booking confirmations). Confirmed value in production use: `He` (Hebrew). `En` is referenced as an example in the backend's own documentation. Confirm the full list of supported codes with your integration contact before relying on values other than `He`/`En`.
