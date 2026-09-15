# Hotel Search & Booking API step-by-step guide

This wiki documents the **Client API** — the public HTTP API used to search hotels, price rooms and create bookings. It is the same API surface used internally by the BePro B2B frontend and made available to external API partners.

## Environment / configuration

| Variable | Meaning |
|---|---|
| `BASE_URL` | Base URL of the API for your account, e.g. `https://your_company.beprotravel.com` |
| `USER_AGENT` | Must look like a real browser User-Agent (to pass WAF protection), e.g. `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36` |
| `CLIENT_USER` | Basic Auth username used to obtain a JWT Bearer token (issued to you separately) |
| `CLIENT_PASS` | Basic Auth password used to obtain a JWT Bearer token (issued to you separately) |

All routes below are relative to `BASE_URL` and live under `/backend/...` (e.g. `POST {BASE_URL}/backend/Hotels/BeginHotelSearch`).

## Execution Flow

| Step | Endpoint | Method | Purpose |
|---|---|---|---|
| 1 | [`Account/GetAPIBearer`](GetAPIBearer) | GET | Exchange Basic Auth for a Bearer JWT |
| 2 | [`Utils/GetGooglePrediction`](GetGooglePrediction) | POST | Free-text destination autocomplete |
| 3 | [`Utils/GetGooglePredictionDetails`](GetGooglePredictionDetails) | POST | Resolve a place to city/country/lat/lon |
| 4 | [`Hotels/BeginHotelSearch`](BeginHotelSearch) | POST | Start an async hotel search |
| 5 | [`Hotels/GetHotels`](GetHotels) | POST | Poll for hotel results |
| 6 | [`Hotels/HotelInfo`](HotelInfo) | POST | Get full hotel/room details |
| 7 | [`Hotels/ChargeConditions`](ChargeConditions) | POST | Get cancellation policy for room(s) |
| 8 | [`Hotels/BeginOneHotelSearch`](BeginOneHotelSearch) | POST | Live re-check a room before booking |
| 9 | [`Hotels/GetOneHotelSearchData`](GetOneHotelSearchData) | POST | Poll the live re-check |
| 10 | [`Hotels/Book`](Book) | POST | Create a held (unpaid) booking |
| 11 | [`Hotels/BookComplete`](BookComplete) | POST | Confirm the booking with guest details and payment |

## Pages in this wiki

Each endpoint has its own page — see the [Execution Flow](#execution-flow) table above for links. General/reference pages:

| Page | Covers |
|---|---|
| [Authentication & Setup](Authentication-and-Setup) | Required headers, Swagger links (obtaining a token itself is on [GetAPIBearer](GetAPIBearer)) |
| [Conventions & Error Handling](Conventions-and-Error-Handling) | Response envelope, `HasErrors`, `SessionExpired`, rate limiting |
| [Data Models](Data-Models) | Shared types referenced from multiple endpoints (`Hotel`, `RoomClass`, `Price`, guest/pax model, payment settings) |
| [Code Examples](Code-Examples) | Full runnable examples of this flow in Python, curl, Postman and .NET/C# |
