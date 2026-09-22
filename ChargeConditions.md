`POST backend/Hotels/ChargeConditions`

> Returns the cancellation/charge policy for one or more rooms, before booking. Recommended before `Book` so the guest can see cancellation terms.

## Request body

**Request Example**
```json
{
    "searchToken": "677e56d9-e024-44d6-8290-ab15f8b90962",
    "roomBTokenList": ["‡536‡DE.Berlin‡ostr‡singer109_2‡d05b9553‡IL‡DE‡~~0"],
    "language": "He"
}
```

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | `SearchToken` from `BeginHotelSearch`. |
| `roomBTokenList` | array of string | One or more room `bToken` values (from `GetHotels`/`HotelInfo` results) to check. Send every room token in a multi-room booking. |
| `language` | string | Language for the returned policy text, e.g. `"He"` or `"En"`. |

**Response Example**
```json
{
    "sessionExpired": false,
    "cancellationPolicy": {
        "cancellationLimitDate": "2026-09-10T09:06:32",
        "infoGrossRate": 0,
        "infoGrossRateCurrency": "",
        "cancellationDesc": "Non Refundable.Non Refundable.",
        "nameChangeAllow": {
            "code": "",
            "sysCode": 0,
            "descLang": "",
            "key": "",
            "desc": ""
        },
        "changeAllow": {
            "code": "",
            "sysCode": 0,
            "descLang": "",
            "key": "",
            "desc": ""
        },
        "amendmentLimitDate": "2024-04-21T09:07:42.0540822+00:00",
        "nameChangeLimitDate": "2024-04-21T09:07:42.0540822+00:00",
        "cancellationRemark": "",
        "infoRate": "",
        "termsFlag": false,
        "termsNonRefundFlag": false,
        "changeToYK": false,
        "displayCriticalMessage": false,
        "approveBeforeBook": false,
        "displayTerms": false,
        "bToken": null,
        "tKey": null,
        "termsAllowChangeNameConfidence": -1,
        "termsAllowChangesFlag": false,
        "termsAllowChangesConfidence": -1,
        "termsAllowCancelFlag": false,
        "termsAllowCancelDays": -1,
        "termsAllowCancelConfidence": -1,
        "hotelRooms": null
    },
    "hasErrors": false,
    "errorMessage": null
}
```

<img alt="image" src="https://github.com/user-attachments/assets/ea556f1e-ccdf-4e1d-a479-2614f17f7373" />


## Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `sessionExpired` | bool | Set (with nothing else populated) if `searchToken` doesn't resolve. |
| `cancellationPolicy` | object | Cancellation fee schedule — see fields below. |

`cancellationPolicy` typically includes:

| Field | Notes |
|---|---|
| `cancellationLimitDate` | The date/time after which cancelling incurs a charge (or the booking becomes non-refundable). |
| `cancellationDesc` | Human-readable policy text. |
| `hotelRooms` | Per-room breakdown: `{ desc, roomPriceBreakdown: [ { toDate, price: { gross, tax } } ] }` — the fee that applies if cancelled by each date tier. |

## Notes

- No client-side validation is skipped here beyond token lookup — there's no separate "fields required" check, so make sure `roomBTokenList` isn't empty.
- A room is generally considered **non-refundable right now** if `cancellationLimitDate` is on or before the current date/time — use this to flag "non-refundable" badges in your UI ahead of time (this same check is what powers the "free cancellation" filter after [`BeginHotelSearch`](BeginHotelSearch)).
- Typical usage: call when the user opens a "cancellation policy" link/icon on a specific room, passing that room's `bToken` (or all room tokens in the room-class, for multi-room bookings).

Continue to [Book](Book) once the guest is ready to book.
