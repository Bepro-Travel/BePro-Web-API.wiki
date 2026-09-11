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

Every call below sends `Authorization: Bearer <token>`, obtained once from step 1.

```mermaid
flowchart TD
    A["1. GetAPIBearer\nBasic Auth -> JWT Bearer token"]
    B["2. GetGooglePrediction\nfree-text destination -> place candidates"]
    C["3. GetGooglePredictionDetails\nplace_id -> city / country / lat / lon"]
    D["4. BeginHotelSearch\ndestination, dates, occupancy, filters\n-> SearchToken + SysToken"]
    E["5. GetHotels\npoll with SearchToken + SysToken\n-> newly arrived hotels"]
    E2{"PoolingFinished?"}
    F["6. HotelInfo (optional)\nhotel + room details"]
    G["7. ChargeConditions (optional)\ncancellation policy"]
    H["8. BeginOneHotelSearch\nre-check chosen room live\n-> secondary SearchToken"]
    I["9. GetOneHotelSearchData\npoll with secondary SearchToken\n-> refreshed room / price"]
    I2{"PoolingFinished?"}
    J["10. Book\nhotelUkey, searchToken, roomId\n-> OrderId (held booking)"]
    K["11. BookComplete\nOrderId, guest Paxes, payment choice\n-> BookingSuccess / PaymentUrl"]

    A --> B --> C --> D --> E --> E2
    E2 -- "No, wait 1-2s" --> E
    E2 -- "Yes" --> F --> G --> H --> I --> I2
    I2 -- "No, wait 1-2s" --> I
    I2 -- "Yes" --> J --> K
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
