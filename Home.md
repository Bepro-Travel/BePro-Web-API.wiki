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

## The end-to-end flow

Every call below sends `Authorization: Bearer <token>`, obtained once from step 1.

The order is: `GetAPIBearer` → `GetGooglePrediction` → `GetGooglePredictionDetails` → `BeginHotelSearch` → `GetHotels` (poll until finished) → `HotelInfo` (optional) → `ChargeConditions` (optional) → `BeginOneHotelSearch` → `GetOneHotelSearchData` (poll until finished) → `Book` → `BookComplete`.

This is also the exact order documented in the backend's own Swagger description: *"Call GetAPIBearer first to obtain a Bearer token, then follow the hotel search flow in order: BeginHotelSearch -> GetHotels -> HotelInfo -> ChargeConditions -> BeginOneHotelSearch -> GetOneHotelSearchData -> Book -> BookComplete."*

## Pages in this wiki

| Page | Covers |
|---|---|
| [Authentication & Setup](Authentication-and-Setup) | Getting a Bearer token, headers, Swagger links |
| [Conventions & Error Handling](Conventions-and-Error-Handling) | Response envelope, `HasErrors`, `SessionExpired`, rate limiting |
| [Destination Search](Destination-Search) | `GetGooglePrediction`, `GetGooglePredictionDetails` |
| [Hotel Search](Hotel-Search) | `BeginHotelSearch`, `GetHotels`, the room-occupancy string format |
| [Hotel Details](Hotel-Details) | `HotelInfo` |
| [Cancellation Policy](Cancellation-Policy) | `ChargeConditions` |
| [Live Room Re-check](Live-Room-Recheck) | `BeginOneHotelSearch`, `GetOneHotelSearchData` |
| [Booking](Booking) | `Book`, `BookComplete`, payment redirect flow |
| [Data Models](Data-Models) | Shared types referenced from multiple endpoints (`Hotel`, `RoomClass`, `Price`, guest/pax model, payment settings) |
| [Code Examples](Code-Examples) | Full runnable examples of this flow in Python, curl, Postman and .NET/C# |

## Quick reference: all endpoints

| Step | Endpoint | Method | Purpose |
|---|---|---|---|
| 1 | `Account/GetAPIBearer` | GET | Exchange Basic Auth for a Bearer JWT |
| 2 | `Utils/GetGooglePrediction` | POST | Free-text destination autocomplete |
| 3 | `Utils/GetGooglePredictionDetails` | POST | Resolve a place to city/country/lat/lon |
| 4 | `Hotels/BeginHotelSearch` | POST | Start an async hotel search |
| 5 | `Hotels/GetHotels` | POST | Poll for hotel results |
| 6 | `Hotels/HotelInfo` | POST | Get full hotel/room details |
| 7 | `Hotels/ChargeConditions` | POST | Get cancellation policy for room(s) |
| 8 | `Hotels/BeginOneHotelSearch` | POST | Live re-check a room before booking |
| 9 | `Hotels/GetOneHotelSearchData` | POST | Poll the live re-check |
| 10 | `Hotels/Book` | POST | Create a held (unpaid) booking |
| 11 | `Hotels/BookComplete` | POST | Confirm the booking with guest details and payment |
