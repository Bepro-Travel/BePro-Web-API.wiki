# Hotel Search & Booking API step-by-step guide

This wiki documents the **Client API** — the public HTTP API used to search hotels, price rooms and create bookings. It is the same API surface used internally by the BePro B2B frontend and made available to external API partners.

## Environment / configuration

| Variable | Meaning |
|---|---|
| `BASE_URL` | Base URL of the API for your account, e.g. `https://your_company.beprolink.com` |
| `USER_AGENT` | Must look like a real browser User-Agent (to pass WAF protection), e.g. `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36` |
| `CLIENT_USER` | Basic Auth username used to obtain a JWT Bearer token (issued to you separately) |
| `CLIENT_PASS` | Basic Auth password used to obtain a JWT Bearer token (issued to you separately) |

All routes below are relative to `BASE_URL` and live under `/backend/...` (e.g. `POST {BASE_URL}/backend/Hotels/BeginHotelSearch`).

## Authorization

See [Authentication and Setup](Authentication-and-Setup) for how to obtain and use the Bearer token required by every endpoint below.

## Autocomplete

| Endpoint | Method | Purpose |
|---|---|---|
| [`GetGooglePrediction`](GetGooglePrediction) | POST | Free-text destination autocomplete |
| [`GetGooglePredictionDetails`](GetGooglePredictionDetails) | POST | Resolve a place to city/country/lat/lon |

## Execution Flow

| Step | Endpoint | Method | Purpose |
|---|---|---|---|
| 1 | [`GetAPIBearer`](GetAPIBearer) | GET | Exchange Basic Auth for a Bearer JWT |
| 2 | [`GetGooglePrediction`](GetGooglePrediction) | POST | Free-text destination autocomplete |
| 3 | [`GetGooglePredictionDetails`](GetGooglePredictionDetails) | POST | Resolve a place to city/country/lat/lon |
| 4 | [`BeginHotelSearch`](BeginHotelSearch) | POST | Start an async hotel search |
| 5 | [`GetHotels`](GetHotels) | POST | Poll for hotel results |
| 6 | [`HotelInfo`](HotelInfo) | POST | Get full hotel/room details |
| 7 | [`BeginOneHotelSearch`](BeginOneHotelSearch) | POST | Live re-check a room before booking |
| 8 | [`GetOneHotelSearchData`](GetOneHotelSearchData) | POST | Poll the live re-check |
| 9 | [`ChargeConditions`](ChargeConditions) | POST | Get cancellation policy for room(s) |
| 10 | [`Book`](Book) | POST | Create a held (unpaid) booking |
| 11 | [`BookComplete`](BookComplete) | POST | Confirm the booking with guest details and payment |

## Example Projects

Runnable examples of the full flow above (steps 1–10), one per language:

- [Python](https://github.com/Bepro-Travel/BePro-Web-API-Python-Example)
- [cURL](https://github.com/Bepro-Travel/BePro-Web-API-Curl-Example)
- [C#](https://github.com/Bepro-Travel/BePro-Web-API-CSharp-Example)
- [Postman](Postman)
