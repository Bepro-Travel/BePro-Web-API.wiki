`POST backend/Hotels/BeginHotelSearch`

Hotel search is asynchronous: `BeginHotelSearch` starts the search and returns immediately with tokens; [`GetHotels`](GetHotels) is then polled repeatedly to collect results as suppliers respond.

> Step 2 of the flow: starts an asynchronous hotel search. Returns immediately with a `SearchToken`/`SysToken` while results keep arriving from suppliers in the background. Poll `GetHotels` with these tokens to collect results as they come in.

### Request body

| Field | Type | Required | Notes |
|---|---|---|---|
| `checkIn` | date (`yyyy-MM-dd`) | yes | Check-in date; time part ignored. |
| `checkOut` | date (`yyyy-MM-dd`) | yes | Check-out date; time part ignored. |
| `starRating` | int | yes | Minimum star rating filter. `0` = any rating; `3` = 3★ and above; `4` = 4★ and above; `5` = 5★ and above. |
| `nationality` | string | yes | Guest nationality, 2-letter country code (e.g. `"IL"`). Drives pricing and cancellation rules. Default `"IL"`. |
| `searchRadius` | double | yes | Search radius in km around `lat`/`lon`. Default `8`; use `12` when `id` is `"XX"` (see below). |
| `city` | string | yes | Free-text destination label shown to the guest. From [`GetGooglePredictionDetails`](GetGooglePredictionDetails). |
| `id` | string | yes | Destination/geo id, from [`GetGooglePredictionDetails`](GetGooglePredictionDetails). Pass `"XX"` for a free-text search with no specific geo id — the server will clear `id` and widen `searchRadius` to `12` automatically. |
| `lat` / `lon` | double | yes | Destination coordinates, from [`GetGooglePredictionDetails`](GetGooglePredictionDetails). |
| `roomsString` | string | yes | Occupancy for one or more rooms. **See format below.** Default `"2;"` (one room, 2 adults). |
| `recaptchaToken` | string | no | Google reCAPTCHA v3 token. May be omitted if reCAPTCHA validation is disabled for your account. |
| `hotelId` | string | no | Restrict the search to a single hotel by its id. |
| `suppliers` | string | no | Comma-separated list of supplier codes to restrict the search to. |
| `freeCancellation` | bool | no | When `true`, only show hotels/rooms with free cancellation. |
| `searchTypeId` | int | no | Advanced/internal search-strategy selector — leave unset unless instructed otherwise. |

Other fields exist on the model (`selectedHotelName`, `displayExactly`, `roomTokens`, `googleAutocomplete`) but are either legacy, advanced, or purely for display hints — leave them out unless you have a specific reason to set them.

### The `roomsString` format

Every room is separated by `;`. Within a room, the first number is the adult count; any children are appended after an `_`, one age per child (use `1` for an infant). Up to 4 children per room.

| Example | Meaning |
|---|---|
| `2;` | 1 room, 2 adults |
| `2;2` | 2 rooms, 2 adults in each |
| `2;2;1` | 3 rooms: 2 adults / 2 adults / 1 adult |
| `2_5_7` | 1 room: 2 adults + 2 children aged 5 and 7 |
| `2_12` | 1 room: 2 adults + 1 child aged 12 |
| `1_5_7_3_8` | 1 room: 1 adult + 4 children aged 5, 7, 3, 8 |
| `2_1` | 1 room: 2 adults + 1 infant |

**1 Adults Example**
```json
{
  "checkIn": "2026-10-01",
  "checkOut": "2026-10-05",
  "starRating": 0,
  "nationality": "IL",
  "searchRadius": 8,
  "city": "Berlin, Germany",
  "id": "DE",
  "lat": 52.52000659999999,
  "lon": 13.404954,
  "roomsString": "1"
}
```

<img alt="image" src="https://github.com/user-attachments/assets/839a58e5-ed5b-4ba3-aa23-79c69c0edeb0" />


**1 Adult 1 Response**
```json
{
    "searchToken": "056655c3-dd1a-4a15-b205-19c3802c6399",
    "currencyCode": "EUR",  
    "sysToken": "3_Json_HTL-5823_007.3_3126",
    "geoSearch": null,
    "hasErrors": false,
    "errorMessage": null
}
``` 

<img alt="image" src="https://github.com/user-attachments/assets/1c2d799c-f7b9-4af7-b758-a9e4accd31d2" />


***

**2 Adults 1 Child Example**
```json
{
  "checkIn": "2026-10-01",
  "checkOut": "2026-10-05",
  "starRating": 0,
  "nationality": "IL",
  "searchRadius": 8,
  "city": "Berlin, Germany",
  "id": "DE",
  "lat": 52.52000659999999,
  "lon": 13.404954,
  "roomsString": "2_8"
}
```

<img alt="image" src="https://github.com/user-attachments/assets/e8743d28-b6f9-45f4-93d9-760e84e8b046" />


**2 Adults 1 Child Response**
```json
{
    "searchToken": "b66be593-fc31-4f4f-a52a-a10bf76476f3",
    "currencyCode": "EUR",  
    "sysToken": "138_Json_HTL-3836_746.138_9878",
    "geoSearch": null,
    "hasErrors": false,
    "errorMessage": null
}
```       

<img alt="image" src="https://github.com/user-attachments/assets/22006a64-4feb-4eb5-aedf-4c20004c3a17" />


***

**2 Rooms 2 Adults 1 Infant Example**
```json
{
  "checkIn": "2026-10-01",
  "checkOut": "2026-10-05",
  "starRating": 0,
  "nationality": "IL",
  "searchRadius": 8,
  "city": "Berlin, Germany",
  "id": "DE",
  "lat": 52.52000659999999,
  "lon": 13.404954,
  "roomsString": "2;2_1"
}
```

<img alt="image" src="https://github.com/user-attachments/assets/d0449b59-05f4-4e46-9275-8339451ad573" />


**2 Rooms 2 Adults 1 Infant Response**
```json
{
    "searchToken": "b66be593-fc31-4f4f-a52a-a10bf76476f3",
    "currencyCode": "EUR",  
    "sysToken": "138_Json_HTL-3836_746.138_9878",
    "geoSearch": null,
    "hasErrors": false,
    "errorMessage": null
}
```  
<img alt="image" src="https://github.com/user-attachments/assets/1b0a485d-c986-4d46-a10a-5ab2cefeebc4" />


***

Full response json with area polygon: [BeginHotelSearchFullResponse.json](https://github.com/user-attachments/files/32241619/BeginHotelSearchFullResponse.json)    

Fields searchToken, sysToken from response need to further step GetHotels in request body.

Continue with [`GetHotels`](GetHotels) using these four values.