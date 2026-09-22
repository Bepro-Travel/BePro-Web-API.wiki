`POST backend/Hotels/GetOneHotelSearchData`

> Step 7: polls the live one-hotel re-check started by `BeginOneHotelSearch`. Call repeatedly with the secondary `SearchToken` returned by `BeginOneHotelSearch` until `PoolingFinished` is `true`, then use the refreshed `bToken`/`rcUniqueKey`/price from the result to call `Book`.

### Request body

| Field | Type | Notes |
|---|---|---|
| `searchToken` | string | The **secondary** token from `BeginOneHotelSearch`. |

**Request Example**
```json
{"searchToken":"7441c5a3-02d6-4de6-ad96-158d7adc4497"}
```

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `poolingFinished` | bool | While `false`, keep polling. Also becomes `true` automatically after a server-side timeout (~180 seconds) even if not every supplier answered. |
| `hotels` | array of `{ hotel: Hotel, poolingFinished: bool }` | Refreshed hotel/room data — see [Data Models](Data-Models#hotel). Use the fresh `bToken`/`rcUniqueKey`/price from here, not the original search result. |
| `requestResponse` | array | Debug/internal supplier request-response logs — not needed for normal integration use. |

**Response Example**
```json
{
    "hotels": [
        {
            "hotel": {
                "priority": {
                    "ppu": 0,
                    "suppBestVal": false,
                    "internalBestVal": 0,
                    "value": 9
                },
                "hotFacilities": [],
                "info": {
                    "picture": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/e1.jpg",
                    "cityName": "New York",
                    "description": "Doubletree By Hilton New York Downtown",
                    "remarks": null,
                    "remCondition": null,
                    "hotelFacility": null,
                    "roomFacility": "00001;00002;00003;00004;01001;01002",
                    "hotelAttributes": null,
                    "hotelTypes": null,
                    "hotelTreatments": null
                },
                "location": null,
                "proposalPrice": 0,
                "proposalComment": null,
                "selectedRoomToken": "",
                "rating": 0,
                "name": null,
                "itemCode": "CAT663100",
                "currency": "EUR",
                "currencySign": "€",
                "hotelDetails": null,
                "freeCxl": true,
                "images": [
                    {
                        "desc": "Exterior view",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/e1.jpg"
                    },
                    {
                        "desc": "Lobby",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/l1.jpg"
                    },
                    {
                        "desc": "Bedroom",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/b1.jpg"
                    },
                    {
                        "desc": "Bedroom",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/b2.jpg"
                    },
                    {
                        "desc": "Restaurant",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/r1.jpg"
                    },
                    {
                        "desc": "Conference room",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/c1.jpg"
                    },
                    {
                        "desc": "Gym",
                        "imageLink": "https://www.miki.co.uk/live/hotel/mikiNet/image/v1.0/US/15001/405/lr/g1.jpg"
                    }
                ],
                "item": {
                    "sysSupp": "Miki Travel",
                    "sysSuppCode": "miki",
                    "code": "CAT663100",
                    "durl": null,
                    "bpid": "vrvt‡en‡US‡39518671",
                    "name": "Doubletree By Hilton New York Downtown",
                    "numberOfReviews": 0,
                    "star": 4,
                    "starsHtml": "<div class=\"review_star_all\"><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"far fa-star\"></i></div>",
                    "consumerRating": 0,
                    "type": "H"
                },
                "addressInfo": {
                    "email": null,
                    "address": "8 Stone Street New York, New York",
                    "city": "New York",
                    "country": "US",
                    "zip": "10004",
                    "phone": "12124809100"
                },
                "roomClasses": [
                    {
                        "suppDesc": "Miki Travel",
                        "remarks": null,
                        "remCondition": null,
                        "status": "OK",
                        "desc": null,
                        "checkIn": "2026-10-06T12:00:00Z",
                        "checkOut": "2026-10-07T12:00:00Z",
                        "bToken": "",
                        "nights": 1,
                        "price": {
                            "currency": "EUR",
                            "currencySymbol": null,
                            "value": 386.6555,
                            "usd": 449.66,
                            "eur": 386.66,
                            "gbp": 332.72,
                            "loc": 1407.43,
                            "llv": "0.8264462809917356",
                            "mv": "0.8264462809917356",
                            "priceAvg": 386.6555,
                            "originalValue": 386.6555,
                            "originalCurrency": "EUR"
                        },
                        "cxl": {
                            "limitDate": "2026-09-28T00:00:00Z"
                        },
                        "hotelRooms": [
                            {
                                "tKey": "‡2621‡US.New York‡miki‡CAT663100‡6c12a031‡IL‡US‡",
                                "gKey": null,
                                "bpHr": null,
                                "condition": "No Modification allowed",
                                "localDesc": null,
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
                                "sysDesc": null,
                                "bToken": "‡2621‡US.New York‡miki‡CAT663100‡2026-10-06‡1‡EUR‡01001‡‡TWO DOUBLE BEDS NO DESTINATION FEE‡‡‡‡‡‡‡‡‡‡‡‡‡CAT663100‡01001‡2‡‡xSjl4j7Hi5PF0x7lPOaLHg==‡OC‡‡2‡0‡0‡0‡1‡‡‡‡‡0‡0‡1‡New York‡New York‡2621‡RegionId‡40.7127753‡-74.0059728‡50‡Doubletree By Hilton New York Downtown‡0f692dd2-b01c-11f1-b7d4-dda740e4fcb0|t-_zERKK87Fz4WqsEf8RY4uVyNdnAxx1swZRUafEnEal0RW4l9C2wzCasqGRhzZXs30cNkyURL7x7eIxTle1KQv8nFO-Qg8zeKHZvPnNC8IENRCDN4TtRaWekOvJL1PDLd_Xd2nnGhaYn9NkC2B5rNwgB632vYOJInwe0JduW_Rh4akoD-G-P-GjT7nKg8y9REwm_i1gmcQlLxK9ODaLPgnuYJYbxvEtosXrk3Hzqf7shSx7dDOBv-YNWftQ5aggweYCnCEOaRP-1dh6zAkJmdXizbxTYMNKGKWvRIYoa97WtPoZx34PlQazGNy-8MnEHNpc5T56PPk‡‡‡40.703959‡-74.012352‡BEPRO‡N‡miki.en.US.CAT663100‡0‡138‡IL‡US‡2026-09-29‡",
                                "nonRefund": 0,
                                "availRooms": 1,
                                "ccMust": 1,
                                "code": null,
                                "desc": "Two Double Beds No Destination Fee",
                                "numAdt": 1,
                                "numPax": 1,
                                "numCnn": 0,
                                "sysCode": "OC",
                                "paxCodes": [],
                                "suppliments": [],
                                "roomPriceBreakdown": [],
                                "priceChangeType": null
                            }
                        ],
                        "rcUniqueKey": "11243bd8",
                        "board": {
                            "basis": {
                                "desc": "No Breakfast service",
                                "code": "RO",
                                "descHtml": "",
                                "localDesc": null
                            }
                        },
                        "hasNonRefundRoom": false
                    }
                ],
                "htuKey": "e8301ab3",
                "position": {
                    "latitude": 40.703959,
                    "longitude": -74.012352,
                    "pip": "1",
                    "distance": 8667,
                    "distanceText": "the center"
                },
                "oneHotelSearchFailed": false
            }
        }
    ],
    "poolingFinished": true,
    "sessionExpired": false,
    "requestResponse": [],
    "hasErrors": false,
    "errorMessage": null
}
```

<img alt="image" src="https://github.com/user-attachments/assets/0ecaf0b3-9eea-4ef7-b789-c436553ed46e" />


### Notes

- Recommended polling interval: every **1–2 seconds**, same as `GetHotels`.
- Unlike `GetHotels`, **each response contains the full current set** of re-checked rooms gathered so far — replace your local list on each poll rather than merging/accumulating.
- If no rooms are ever returned before `poolingFinished` becomes `true`, treat this the same as "the room is no longer available" and prompt the user to go back and search again — do not attempt to `Book` with stale data from the original search in that case.
- Once you have a fresh room from here, use its `hotel.htuKey` and `roomClasses[].rcUniqueKey`/`bToken` to call [`Book`](Book) with `afterOneHotelSearch: true`, and pass the **secondary** token (from `BeginOneHotelSearch`) as `searchToken` in that call.

Continue to [`Book`](Book).
