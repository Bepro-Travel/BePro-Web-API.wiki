`POST backend/Hotels/GetHotels`

> Step 3: polls/collects hotel results for a search started with `BeginHotelSearch`. Call this repeatedly (e.g. every 1–2 seconds) with the same `SearchToken`/`SysToken`; each call drains newly arrived hotels since the previous call. Stop polling once `PoolingFinished` is `true`.

### Request body

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | From `BeginHotelSearch`. |
| `sysToken` | string | From `BeginHotelSearch`. |

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `sessionExpired` | bool | See [Conventions](Conventions-and-Error-Handling#sessionexpired). |
| `totalHotelsCount` | int | Count of hotels accumulated so far. |
| `poolingFinished` | bool | While `false`, keep polling with the same tokens. |
| `poolingCountAvailable` | int | Hint that more result pages are immediately available — see polling tip below. |
| `remainingHotelsCount` | int | Hotels still expected but not yet arrived. |
| `hotels` | array of `Hotel` | **New hotels since your previous call** — accumulate these client-side. See [Data Models](Data-Models#hotel). |
| `availableBoardTypes` | array | Board types (e.g. breakfast included) seen across results so far, `{ name, code }`. |

**GetHotels Request Example**
```json
{
"searchToken":"2d3a6474-26c0-4568-bd70-c7c87d2d6026",
"sysToken":"138_Json_HTL-5718_102.138_4234"
}
```

**GetHotels Response example**
```json
{
    "hasErrors": false,
    "errorMessage": null,
    "totalHotelsCount": 18,
    "poolingFinished": false,
    "sessionExpired": false,
    "hotels": [
        {
            "priority": {
                "ppu": 0,
                "suppBestVal": false,
                "internalBestVal": 0,
                "value": 9
            },
            "hotFacilities": [],
            "info": {
                "picture": "images/noimage.jpg",
                "cityName": "",
                "description": "HeadLine : In Schoeneiche bei BerlinLocation : With a stay at Waldhotel Schöneiche - Self-Check-in in Schoeneiche bei Berlin, you ll be within a 10-minute drive of Mueggelsee and Multicenter Vogelsdorf.  This hotel is 14.1 mi (22.7 km) from East Side Gallery and 14.5 mi (23.3 km) from Uber Arena.Rooms : Make yourself at home in one of the 39 guestrooms. Complimentary wireless internet access keeps you connected, and satellite programming is available for your entertainment. Bathrooms with showers are provided. Conveniences include desks, and housekeeping is provided weekly.Dining : Self-serve breakfasts are served on weekdays from 6:00 AM to 9:30 AM and on weekends from 6:30 AM to 10:30 AM for a fee.CheckIn Instructions :   Extra-person charges may apply and vary depending on property policyGovernment-issued photo identification and a credit card, debit card, or cash deposit may be required at check-in for incidental chargesSpecial requests are subject to availability upon check-in and may incur additional charges; special requests cannot be guaranteedThis property accepts credit cards and debit cards; cash is not accepted  Special Instructions : There is no front desk at this property. This property doesn t offer after-hours check-in. Guests can access their accommodation through a private entrance. A virtual front desk provides assistance to guests. Information provided by the property may be translated using automated translation tools.Disclaimer notification: Amenities are subject to availability and may be chargeable as per the hotel policy.",
                "remarks": "",
                "remCondition": "",
                "hotelFacility": "",
                "roomFacility": "",
                "hotelAttributes": "",
                "hotelTypes": "",
                "hotelTreatments": ""
            },
            "location": null,
            "proposalPrice": 0,
            "proposalComment": null,
            "selectedRoomToken": "",
            "rating": 0,
            "name": null,
            "itemCode": "1116476",
            "currency": "USD",
            "currencySign": "$",
            "hotelDetails": null,
            "freeCxl": false,
            "images": [],
            "item": {
                "sysSupp": "Tbo",
                "sysSuppCode": "tboh",
                "code": "1116476",
                "durl": "",
                "bpid": "vrvt‡en‡DE‡15376715",
                "name": "Waldhotel Schoneiche -Self Check-In",
                "numberOfReviews": 0,
                "star": 3,
                "starsHtml": "<div class=\"review_star_all\"><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"far fa-star\"></i><i class=\"far fa-star\"></i></div>",
                "consumerRating": 0,
                "type": "H"
            },
            "addressInfo": {
                "email": "ham-schoeneiche@snafu.de",
                "address": "Brandenburgische Str. 122, 15566 Schöneiche",
                "city": "Schoeneiche",
                "country": "DE",
                "zip": "15566",
                "phone": "49306430550"
            },
            "roomClasses": [
                {
                    "suppDesc": "",
                    "remarks": "",
                    "remCondition": "Free self parking",
                    "status": "OK",
                    "desc": "",
                    "checkIn": "2026-09-16T12:00:00Z",
                    "checkOut": "2026-09-20T12:00:00Z",
                    "bToken": "",
                    "nights": 4,
                    "price": {
                        "currency": "USD",
                        "currencySymbol": null,
                        "value": 1109.6988,
                        "usd": 1109.7,
                        "eur": 959.9,
                        "gbp": 827.66,
                        "loc": 3484.45,
                        "llv": "0.8403361344537815",
                        "mv": "0.8403361344537815",
                        "priceAvg": 277.4247,
                        "originalValue": 1109.6988,
                        "originalCurrency": "USD"
                    },
                    "cxl": {
                        "limitDate": "2026-09-12T00:00:00Z"
                    },
                    "hotelRooms": [
                        {
                            "tKey": "",
                            "gKey": "",
                            "bpHr": null,
                            "condition": "",
                            "localDesc": "",
                            "grp": null,
                            "brd": null,
                            "bdr": null,
                            "blc": null,
                            "typ": null,
                            "vew": null,
                            "bed": null,
                            "ada": null,
                            "pax": null,
                            "cat": null,
                            "sgl": null,
                            "shr": null,
                            "cap": null,
                            "sysDesc": "",
                            "bToken": "‡536‡DE.Schoeneiche‡tboh‡1116476‡b8fa5ca7‡IL‡DE‡~~0",
                            "nonRefund": 1,
                            "availRooms": 1,
                            "ccMust": 1,
                            "code": null,
                            "desc": "Double Room, 1 Queen Bed With Sofa Bed,1 Queen Bed And 1 Double Sofa Bed",
                            "numAdt": 2,
                            "numPax": 2,
                            "numCnn": 0,
                            "sysCode": "O2A0C",
                            "paxCodes": [],
                            "suppliments": [],
                            "roomPriceBreakdown": [],
                            "priceChangeType": null
                        },
                        {
                            "tKey": "",
                            "gKey": "",
                            "bpHr": null,
                            "condition": "",
                            "localDesc": "",
                            "grp": null,
                            "brd": null,
                            "bdr": null,
                            "blc": null,
                            "typ": null,
                            "vew": null,
                            "bed": null,
                            "ada": null,
                            "pax": null,
                            "cat": null,
                            "sgl": null,
                            "shr": null,
                            "cap": null,
                            "sysDesc": "",
                            "bToken": "‡536‡DE.Schoeneiche‡tboh‡1116476‡b8fa5ca7‡IL‡DE‡~~1",
                            "nonRefund": 1,
                            "availRooms": 1,
                            "ccMust": 1,
                            "code": null,
                            "desc": "Double Room, 1 Queen Bed With Sofa Bed,1 Queen Bed And 1 Double Sofa Bed",
                            "numAdt": 2,
                            "numPax": 3,
                            "numCnn": 1,
                            "sysCode": "O2A1C",
                            "paxCodes": [],
                            "suppliments": [],
                            "roomPriceBreakdown": [],
                            "priceChangeType": null
                        }
                    ],
                    "rcUniqueKey": "438d651b",
                    "board": {
                        "basis": {
                            "desc": "Free self parking, Room Only",
                            "code": "RO",
                            "descHtml": "",
                            "localDesc": ""
                        }
                    },
                    "hasNonRefundRoom": true
                },
                {
                    "suppDesc": "",
                    "remarks": "",
                    "remCondition": "Breakfast buffet,Free self parking",
                    "status": "OK",
                    "desc": "",
                    "checkIn": "2026-09-16T12:00:00Z",
                    "checkOut": "2026-09-20T12:00:00Z",
                    "bToken": "",
                    "nights": 4,
                    "price": {
                        "currency": "USD",
                        "currencySymbol": null,
                        "value": 1323.8631,
                        "usd": 1323.86,
                        "eur": 1145.16,
                        "gbp": 987.39,
                        "loc": 4156.93,
                        "llv": "0.8403361344537815",
                        "mv": "0.8403361344537815",
                        "priceAvg": 330.965775,
                        "originalValue": 1323.8631,
                        "originalCurrency": "USD"
                    },
                    "cxl": {
                        "limitDate": "2026-09-12T00:00:00Z"
                    },
                    "hotelRooms": [
                        {
                            "tKey": "",
                            "gKey": "",
                            "bpHr": null,
                            "condition": "",
                            "localDesc": "",
                            "grp": null,
                            "brd": null,
                            "bdr": null,
                            "blc": null,
                            "typ": null,
                            "vew": null,
                            "bed": null,
                            "ada": null,
                            "pax": null,
                            "cat": null,
                            "sgl": null,
                            "shr": null,
                            "cap": null,
                            "sysDesc": "",
                            "bToken": "‡536‡DE.Schoeneiche‡tboh‡1116476‡b8fa5ca7‡IL‡DE‡~~2",
                            "nonRefund": 1,
                            "availRooms": 1,
                            "ccMust": 1,
                            "code": null,
                            "desc": "Double Room, 1 Queen Bed With Sofa Bed,1 Queen Bed And 1 Double Sofa Bed",
                            "numAdt": 2,
                            "numPax": 2,
                            "numCnn": 0,
                            "sysCode": "O2A0C",
                            "paxCodes": [],
                            "suppliments": [],
                            "roomPriceBreakdown": [],
                            "priceChangeType": null
                        },
                        {
                            "tKey": "",
                            "gKey": "",
                            "bpHr": null,
                            "condition": "",
                            "localDesc": "",
                            "grp": null,
                            "brd": null,
                            "bdr": null,
                            "blc": null,
                            "typ": null,
                            "vew": null,
                            "bed": null,
                            "ada": null,
                            "pax": null,
                            "cat": null,
                            "sgl": null,
                            "shr": null,
                            "cap": null,
                            "sysDesc": "",
                            "bToken": "‡536‡DE.Schoeneiche‡tboh‡1116476‡b8fa5ca7‡IL‡DE‡~~3",
                            "nonRefund": 1,
                            "availRooms": 1,
                            "ccMust": 1,
                            "code": null,
                            "desc": "Double Room, 1 Queen Bed With Sofa Bed,1 Queen Bed And 1 Double Sofa Bed",
                            "numAdt": 2,
                            "numPax": 3,
                            "numCnn": 1,
                            "sysCode": "O2A1C",
                            "paxCodes": [],
                            "suppliments": [],
                            "roomPriceBreakdown": [],
                            "priceChangeType": null
                        }
                    ],
                    "rcUniqueKey": "f419b547",
                    "board": {
                        "basis": {
                            "desc": "Breakfast buffet,Free self parking, BB",
                            "code": "BB",
                            "descHtml": "<i class=\"fas fa-utensils\"></i>",
                            "localDesc": ""
                        }
                    },
                    "hasNonRefundRoom": true
                }
            ],
            "htuKey": "7c3a976d",
            "position": {
                "latitude": 52.471228,
                "longitude": 13.697192,
                "pip": "1",
                "distance": 20.51,
                "distanceText": "the center"
            },
            "oneHotelSearchFailed": false
        }
    ],
    "availableBoardTypes": [
        {
            "name": "Free self parking, Room Only",
            "code": "RO"
        },
        {
            "name": "Breakfast buffet,Free self parking, BB",
            "code": "BB"
        },
        {
            "name": "Half board, HB",
            "code": "HB"
        }
    ],
    "maxFilterPrice": [],
    "searchLogs": {},
    "poolingCountAvailable": 0,
    "remainingHotelsCount": 0
}
```

### Polling recommendations

- Poll every **1–2 seconds** with the same `searchToken`/`sysToken` until `poolingFinished` is `true`.
- **Accumulate** `hotels` across calls yourself — each response only contains what's new since the last call, not the full running list.
- If a response reports `poolingCountAvailable > 0`, more results are immediately ready; you can fire a few more `GetHotels` calls back-to-back (in parallel, up to a handful) instead of waiting for the next tick, then merge and de-duplicate by `htuKey`.
- If `sessionExpired` comes back `true`, stop polling — the search itself needs to be restarted from `BeginHotelSearch`.
- No filtering, sorting or pagination parameters are sent to the server for this endpoint — apply filters (price range, star rating, board type, free-cancellation, etc.) and sorting on your own side against the accumulated hotel list.
- If you abandon a search before `poolingFinished`, call `Hotels/StopPooling` with `{ sysToken }` so the server can stop working on it (optional but recommended; not part of the versioned `client` group).

Continue to [`HotelInfo`](HotelInfo) once you have hotels to show, or [`ChargeConditions`](ChargeConditions) to check refund terms for a specific room.
