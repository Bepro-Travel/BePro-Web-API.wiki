`POST backend/Hotels/HotelInfo`

> Returns detailed hotel information (description, images, fees, check-in policy, rooms) for a hotel found in `GetHotels` (or in `GetOneHotelSearchData` when `afterOneHotelSearch=true`).

Unlike most other endpoints, the parameters are sent as individual values rather than a single JSON body (still via `POST`).

## Parameters

| Field | Type | Required | Notes |
|---|---|---|---|
| `searchToken` | string | yes | `SearchToken` from `BeginHotelSearch`, **or** the secondary token from `BeginOneHotelSearch` when `afterOneHotelSearch=true`. |
| `hotelUkey` | string | yes | The hotel's `htuKey`, from `GetHotels`/`GetOneHotelSearchData` results. |
| `roomBToken` | string | yes | `bToken` of the selected room, from the same hotel's `roomClasses`. |
| `afterOneHotelSearch` | bool | no | Set `true` when `searchToken`/`hotelUkey`/`roomBToken` come from `BeginOneHotelSearch`/`GetOneHotelSearchData` rather than the original search. |
| `aiStoreKey` | string | no | Advanced/optional — leave empty unless instructed otherwise. |

**Request Example**
```json
{
  "hotelUkey": "73b42116",
  "searchToken": "613f7044-5f8a-439e-ae42-f33459b23e6a",
  "roomBToken": "‡536‡DE.Berlin‡tboh‡1011787‡600229d0‡IL‡DE‡~~0"
}
```

**Response Example**

[HotelInfoFullResponse.json](https://github.com/user-attachments/files/32273493/HotelInfoFullResponse.json)

## Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `sessionExpired` | bool | Only checked when `afterOneHotelSearch` is not `true` — see notes below. |
| `hotelDetails` | object | Full hotel description — see fields below. |

`hotelDetails` fields:

| Field | Type | Notes |
|---|---|---|
| `hotel` | `Hotel` | Same shape as in `GetHotels` — see [Data Models](Data-Models#hotel). |
| `name`, `hotelId`, `sysSupp`, `address` | string | Basic identity fields. |
| `addressInfo` | object | Structured address (city/country/zip/phone/email). |
| `consumerRating`, `numberOfReviews`, `stars`, `recommended` | number/bool | Review/rating summary. |
| `shortDescription`, `description` | string | Free-text hotel description. |
| `cancellationPolicy` | string | Plain-text cancellation summary (for the room-specific fee schedule, use [`ChargeConditions`](ChargeConditions) instead). |
| `feesDescription` | string | Free-text mandatory-fees description (e.g. resort/city fees). |
| `roomInfo`, `areaInfo`, `travelInfo` | string | Free-text supplementary content. |
| `checkIn`, `checkOut` | string | Check-in/check-out policy text. |
| `roomCount`, `floorCount` | int | |
| `listOfRoomInfo` | array | Per-room-type descriptions: `{ id, sysCode, typeCode, code, shortDesc, desc, listOfAmenity, imageURL, listOfImageURL }`. |
| `locations` | array of string | |
| `images` | array | `{ desc, imageLink }` (or similar) hotel gallery images. |
| `roomFacilities`, `hotelFacilities`, `areaDetails` | array of string | Facility lists for display. |

<img alt="image" src="https://github.com/user-attachments/assets/6c57442a-6ebc-48cf-baf3-b4c62c260de2" />


## Notes

- **Two lookup paths**, based on `afterOneHotelSearch`:
  - `true`: looks up hotel info directly using the secondary token — no session/expiry check.
  - `false`/omitted (default): first validates the `searchToken` against the original search session; if it's not found, `sessionExpired: true` is returned and nothing else is populated.
- If the hotel/room can't be found, `hasErrors: true`, `errorMessage: "HotelDetails is empty"`.
- Typical usage: call once when the user opens a hotel's details page (using the hotel from `GetHotels`), and again per room the user expands/selects (with `afterOneHotelSearch: true` once you have a re-check token from [`BeginOneHotelSearch`](BeginOneHotelSearch)) to get that room's specific amenity list.

Continue to [ChargeConditions](ChargeConditions) to show refund terms, or [BeginOneHotelSearch](BeginOneHotelSearch) once the guest has picked a room to book.
