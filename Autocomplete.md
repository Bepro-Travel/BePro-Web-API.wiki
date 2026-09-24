# Autocomplete

Before calling [`BeginHotelSearch`](BeginHotelSearch) you need a destination expressed as `city` / `id` / `lat` / `lon`. If your integration already has this (e.g. from your own city database), you can skip this section entirely and go straight to [`BeginHotelSearch`](BeginHotelSearch). Otherwise, use these two endpoints to turn free-text user input (e.g. *"Berlin, Germany"*) into that data, via a Google Places proxy.

| Endpoint | Method | Purpose |
|---|---|---|
| [`GetGooglePrediction`](GetGooglePrediction) | POST | Free-text destination autocomplete |
| [`GetGooglePredictionDetails`](GetGooglePredictionDetails) | POST | Resolve a `place_id` to city/country/lat/lon |

Both endpoints are rate-limited — see [Conventions & Error Handling](Conventions-and-Error-Handling#rate-limiting).

## Flow

1. Call [`GetGooglePrediction`](GetGooglePrediction) with the user's free-text input to get a list of Google Places candidates.
2. Take the `place_id` of the candidate the user picked (or the first one) and call [`GetGooglePredictionDetails`](GetGooglePredictionDetails) to resolve it into city, country and coordinates.
3. Continue with [`BeginHotelSearch`](BeginHotelSearch) using the resulting `city` / `id` / `lat` / `lon`.
