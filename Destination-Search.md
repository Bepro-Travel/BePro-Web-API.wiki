# Destination Search

Before calling [`BeginHotelSearch`](Hotel-Search) you need a destination expressed as `city` / `id` / `lat` / `lon`. If your integration already has this (e.g. from your own city database), you can skip straight to [Hotel Search](Hotel-Search). Otherwise, use these two endpoints to turn free-text user input (e.g. *"Berlin, Germany"*) into that data, via a Google Places proxy.

Both endpoints are rate-limited — see [Conventions & Error Handling](Conventions-and-Error-Handling#rate-limiting).

## GetGooglePrediction

`POST backend/Utils/GetGooglePrediction`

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

**Example**

```json
POST backend/Utils/GetGooglePrediction
{ "query": "Berlin, Germany", "prefix": "htl" }
```

From the parsed `googleResponse`, take the `place_id` of the prediction the user selected (or the first one, if you're not presenting a picklist):

```json
{ "predictions": [ { "description": "Berlin, Germany", "place_id": "ChIJAVkDPzdOqEcRcDteb9zeM8U", ... } ] }
```

## GetGooglePredictionDetails

`POST backend/Utils/GetGooglePredictionDetails`

Resolves a `place_id` (from `GetGooglePrediction`) into a full place record, including city, country and coordinates.

**Request body**

| Field | Type | Notes |
|---|---|---|
| `placeId` | string | The `place_id` from a `GetGooglePrediction` result. |

**Response**

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | see [Conventions](Conventions-and-Error-Handling) | |
| `googleResponse` | string | Raw Google Place Details response, as a JSON **string** (contains `address_components`, geometry/coordinates, etc). |

**Extracting what you need**: scan the parsed response's `address_components` for the entries typed `locality` / `postal_town` / `administrative_area_level_2` (city) and `country`, and read the coordinates from the geometry object. Map the result into the four fields `BeginHotelSearch` expects:

```json
{
  "city": "<city from address_components>",
  "id": "<countryCode from address_components>",
  "lat": "<latitude>",
  "lon": "<longitude>"
}
```

Continue with [Hotel Search](Hotel-Search) using these four values.
