# GetGooglePredictionDetails

`POST backend/Utils/GetGooglePredictionDetails`

Resolves a `place_id` (from [`GetGooglePrediction`](GetGooglePrediction)) into a full place record, including city, country and coordinates.

This endpoint is rate-limited — see [Conventions & Error Handling](Conventions-and-Error-Handling#rate-limiting).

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

Continue with [`BeginHotelSearch`](BeginHotelSearch) using these four values.
