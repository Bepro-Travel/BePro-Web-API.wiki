# Hotel Search & Booking API

This wiki documents the **Client API** — the public HTTP API used to search hotels, price rooms and create bookings. It is the same API surface used internally by the BePro B2B frontend and made available to external API partners.

All endpoints described here are tagged with the OpenAPI group `client` in the backend, and are exposed as a dedicated Swagger document (see [Authentication & Setup](Authentication-and-Setup)).

## Who this is for

External systems that want to:
1. Let a user search for hotels by destination, dates and occupancy.
2. Show live-arriving search results, hotel details and room-level cancellation policies.
3. Re-check price/availability for a specific room right before booking.
4. Create a held booking and confirm it with guest details and payment.

## Environment / configuration

| Variable | Meaning |
|---|---|
| `BASE_URL` | Base URL of the API for your account, e.g. `https://your_company.beprotravel.com` |
| `USER_AGENT` | Must look like a real browser User-Agent (to pass WAF protection), e.g. `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36` |
| `CLIENT_USER` | Basic Auth username used to obtain a JWT Bearer token (issued to you separately) |
| `CLIENT_PASS` | Basic Auth password used to obtain a JWT Bearer token (issued to you separately) |

All routes below are relative to `BASE_URL` and live under `/backend/...` (e.g. `POST {BASE_URL}/backend/Hotels/BeginHotelSearch`).

## The end-to-end flow

```mermaid
sequenceDiagram
    participant C as Client (your system)
    participant A as Hotel API

    C->>A: GetAPIBearer (Basic Auth)
    A-->>C: JWT Bearer token

    Note over C,A: Every call below sends Authorization: Bearer <token>

    C->>A: GetGooglePrediction (free-text destination)
    A-->>C: place candidates
    C->>A: GetGooglePredictionDetails (place_id)
    A-->>C: city / country / lat / lon

    C->>A: BeginHotelSearch (destination, dates, occupancy, filters)
    A-->>C: SearchToken + SysToken

    loop until PoolingFinished = true
        C->>A: GetHotels (SearchToken, SysToken)
        A-->>C: newly arrived hotels
    end

    C->>A: HotelInfo (optional: hotel + room details)
    A-->>C: description, images, room info

    C->>A: ChargeConditions (optional: cancellation policy)
    A-->>C: cancellation fee schedule

    C->>A: BeginOneHotelSearch (re-check chosen room live)
    A-->>C: secondary SearchToken

    loop until PoolingFinished = true
        C->>A: GetOneHotelSearchData (secondary SearchToken)
        A-->>C: refreshed room / price
    end

    C->>A: Book (hotelUkey, searchToken, roomId)
    A-->>C: OrderId (held booking)

    C->>A: BookComplete (OrderId, guest Paxes, payment choice)
    A-->>C: BookingSuccess / PaymentUrl
```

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
