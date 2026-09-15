`POST backend/Utils/GetGooglePrediction`

Before calling [`BeginHotelSearch`](BeginHotelSearch) you need a destination expressed as `city` / `id` / `lat` / `lon`. If your integration already has this (e.g. from your own city database), you can skip straight to [`BeginHotelSearch`](BeginHotelSearch). Otherwise, use this endpoint (and [`GetGooglePredictionDetails`](GetGooglePredictionDetails)) to turn free-text user input (e.g. *"Berlin, Germany"*) into that data, via a Google Places proxy.

This endpoint is rate-limited — see [Conventions & Error Handling](Conventions-and-Error-Handling#rate-limiting).

Turns free-text destination input into a list of Google Places autocomplete candidates.

**Request body**

| Field | Type | Notes |
|---|---|---|
| `query` | string | The free-text the user typed, e.g. `"Berlin, Germany"`. |
| `prefix` | string | Scoping hint for the prediction type. The internal frontend always sends `"htl"` for hotel searches. |

**Response**

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | see [Conventions](Conventions-and-Error-Handling) | |
| `googleResponse` | string | The raw Google Places Autocomplete response, as a JSON **string** — parse it client-side. Its `predictions` array is what you need next. |

**Example request**

```json
POST backend/Utils/GetGooglePrediction
{ "query": "Berlin, Germany", "prefix": "htl" }
```

**Example response**
```json

```

From the parsed `googleResponse`, take the `place_id` of the prediction the user selected (or the first one, if you're not presenting a picklist):

```json
{ "predictions": [ { "description": "Berlin, Germany", "place_id": "ChIJAVkDPzdOqEcRcDteb9zeM8U", ... } ] }
```

Continue with [`GetGooglePredictionDetails`](GetGooglePredictionDetails).
