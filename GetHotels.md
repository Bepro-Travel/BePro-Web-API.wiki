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
| `hotels` | array of `Hotel` | **New hotels since your previous call** — accumulate these client-side. See [Data Models](Data-Models#hotel) and the detailed field tables below. |
| `availableBoardTypes` | array | Board types (e.g. breakfast included) seen across results so far, `{ name, code }`. |
| `maxFilterPrice` | array&lt;int&gt; | Intended as `[min, max]` room-price bounds for a price filter, but **not populated by the current implementation** — always `[]`. |
| `searchLogs` | object | Per-search diagnostic stat dictionary (server-internal), only filled in once `poolingFinished` becomes `true`. Debug use only, not meant for the UI. |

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

<img alt="image" src="https://github.com/user-attachments/assets/0c51eef9-5a96-4118-986c-1a1b8facd3e1" />


### Hotel fields (in `hotels[]`)

Each entry in `hotels[]` is a `HotelCommon` object (same shape referenced from [Data Models → Hotel](Data-Models#hotel)). Full field-by-field reference for the raw payload:

| Field | Type | Notes |
|---|---|---|
| `priority` | object | Ranking metadata copied as-is from the supplier/search engine — see [`priority`](#priority) below. |
| `hotFacilities` | array&lt;string&gt; | Ordered list of "hot"/highlighted facility codes, derived from `info.hotelAttributes` and ordered per the master facility list. Drives the facility icon row on the hotel card. |
| `info` | object | Free-text description/facility fields for list display — see [`info`](#info) below. |
| `location` | string \| null | Free-text location label from the supplier. |
| `proposalPrice` | number | Agent-set proposal price override, used by proposal/quote flows elsewhere. **Always `0` from `GetHotels`.** |
| `proposalComment` | string \| null | Agent's free-text comment on a proposal. **Always `null` from `GetHotels`.** |
| `selectedRoomToken` | string | Pre-selected room's `bToken`, used by dynamic-package flows. **Always `""` from `GetHotels`.** |
| `rating` | number | Supplier star/quality rating (distinct from `item.star` / `item.consumerRating`). |
| `name` | string \| null | Hotel display name. |
| `itemCode` | string | Supplier/system hotel identifier. |
| `currency` / `currencySign` | string | Currency (and its display symbol) of the hotel's first room class — used as the hotel's headline currency. |
| `hotelDetails` | object \| null | Full hotel detail payload (images, address, etc.) used by [`HotelInfo`](HotelInfo). **Always `null` from `GetHotels`** — call `HotelInfo` to get it populated. |
| `freeCxl` | bool | `true` if at least one of this hotel's `roomClasses` still has an open free-cancellation window (`cxl.limitDate` in the future). Drives the "Free cancellation" filter. |
| `images` | array of `{ desc, imageLink }` | Up to 10 hotel images. |
| `item` | object | Supplier/system identifiers and star rating — see [`item`](#item) below. |
| `addressInfo` | object | `{ email, address, city, country, zip, phone }` — hotel contact/address, straight from the supplier. |
| `roomClasses` | array of `RoomClass` | Priced room offers for this hotel — see [`roomClasses`](#roomclasses-roomclass) below. |
| `htuKey` | string | **Unique key for this hotel result.** Required by `HotelInfo`, `ChargeConditions`, `BeginOneHotelSearch` and `Book`. |
| `position` | object | Map coordinates + distance from the search center — see [`position`](#position) below. |
| `oneHotelSearchFailed` | bool | Set when a targeted single-hotel re-search for this hotel (done during booking) came back empty/failed. **Always `false` during normal `GetHotels` polling.** |

#### `priority`

| Field | Type | Notes |
|---|---|---|
| `ppu` | int | Not currently used by the front end; no documentation in the shared library either. |
| `suppBestVal` | bool | When sorting by "recommended", the first hotel (after distance-sorting) with `suppBestVal = true` is pinned to the top of the list as the "closest/best match" and flagged `similarHotel`. |
| `internalBestVal` | int | Drives the "recommended" sort (primary sort key, ties broken by lowest price) and the recommendation badge on the hotel card. Non-zero maps to a label: `10` → system recommended, `20` → travel-agent recommended, `30`/`50` → client recommended; `0` = no recommendation. |
| `value` | int | Not currently used by the front end; no documentation in the shared library either. |

#### `info`

| Field | Type | Notes |
|---|---|---|
| `picture` | string | Main hotel photo URL. |
| `cityName` | string | City name text. |
| `description` | string | Full hotel description text. |
| `remarks` / `remCondition` | string | Supplier remark text and the condition code it applies under. |
| `hotelFacility` / `roomFacility` | string | Raw semicolon-delimited facility/amenity codes, at hotel level and room level respectively. |
| `hotelAttributes` | string | Raw attribute/facility code list — the source string parsed into `hotFacilities` above. |
| `hotelTypes` | string | Hotel type classification code(s) (e.g. resort/business/boutique). |
| `hotelTreatments` | string | Treatment/spa or special-treatment codes offered. |

#### `item`

| Field | Type | Notes |
|---|---|---|
| `sysSupp` / `sysSuppCode` | string | Supplier system name / code (used for per-supplier grouping and stats). |
| `code` | string | Hotel code within that supplier system — this is the `hotelItemCode` needed by [`BeginOneHotelSearch`](BeginOneHotelSearch). |
| `durl` | string | Direct link to the hotel on the supplier's own site. Not currently used by the front end. |
| `bpid` | string | **BePro's canonical, cross-supplier hotel ID.** Used to fetch TripAdvisor reviews, preferred-hotel info, and AI-generated hotel info for this property. |
| `name` | string | Hotel name (duplicate of the top-level `name`). |
| `numberOfReviews` | int | Review count. |
| `star` | number | Official star rating; setting it server-side also regenerates `starsHtml`. |
| `starsHtml` | string | Server-rendered HTML for the star display (filled/half/outline star icons). Not currently used by the front end (which renders stars itself from `star`). |
| `consumerRating` | number | Guest/review-based rating score, distinct from the official `star` rating. |
| `type` | string | Hotel type code. |

#### `roomClasses` (`RoomClass`)

| Field | Type | Notes |
|---|---|---|
| `suppDesc` | string | Supplier's own room-class description. |
| `remarks` / `remCondition` | string | Rate/room remark text and its condition code (e.g. `"Free self parking"`). |
| `status` | string | Availability/booking status code for this room class. |
| `desc` | string | Room-class description. |
| `checkIn` / `checkOut` | date | Stay dates for this room class. |
| `bToken` | string | Booking token for this rate — needed by `HotelInfo`, `ChargeConditions`, `BeginOneHotelSearch`. |
| `nights` | int | Number of nights in the stay. |
| `price` | object | See [`price`](#price) below. |
| `cxl` | `{ limitDate }` | Cancel-for-free deadline — normalized to midnight and shifted back one day from the raw supplier cutoff as a safety buffer. |
| `hotelRooms` | array | Individual bookable room rows within this class — see [`hotelRooms`](#hotelrooms-hotelroom) below. |
| `rcUniqueKey` | string | Unique key for this room class. Needed as `roomId` for [`Book`](Book). |
| `board.basis` | object | `{ desc, code, descHtml, localDesc }` — meal plan. `code` (e.g. `"RO"`, `"BB"`) drives meal filtering; `descHtml` is a server-built utensils icon shown for any board except Room Only (`"RO"`). |
| `hasNonRefundRoom` | bool | Computed: `true` once `cxl.limitDate` has already passed, i.e. the room is now effectively non-refundable. |


<img alt="image" src="https://github.com/user-attachments/assets/15e650a6-8910-43d4-b084-a9998ac2f535" />


#### `price`

| Field | Type | Notes |
|---|---|---|
| `currency` / `currencySymbol` | string | Rate currency and its display symbol. |
| `value` | number | Sell price shown to the guest, in `currency`. |
| `usd` / `eur` / `gbp` / `loc` | number | `value` converted into USD / EUR / GBP / the account's local currency. |
| `llv` | string | Internal "Level 2" net-rate indicator, returned only to privileged agents/branches (`User_group_id ≥ 60` or branch has `OrderNetDisplayLevelTwo`); otherwise `"0"`. Front end uses it as a price multiplier (`value *= llv`) under one pricing display mode. |
| `mv` | string | Internal "Level 1" net-rate indicator, returned only to internal-account branches with that visibility level; otherwise `"0"`. Same multiplier usage as `llv`, under the other pricing display mode. |
| `priceAvg` | number | `value / nights` — average nightly price. |
| `originalValue` / `originalCurrency` | number / string | Snapshot of `value`/`currency` taken before currency conversion — the original supplier-quoted price. |

#### `hotelRooms` (`HotelRoom`)

Most of these come straight from the external, compiled supplier library and have no source comments — codes marked *(inferred)* are a best guess from naming/typical hotel room-mapping conventions, not confirmed in code.

| Field | Type | Notes |
|---|---|---|
| `tKey` / `gKey` | string | Room-type / room-group mapping keys *(inferred — GIATA-style room type/group identifiers)*. Not used by the front end. |
| `bpHr` | string | BePro-internal room identifier, parallel to `item.bpid` at hotel level *(inferred)*. Not used by the front end. |
| `condition` | string | Booking condition text/code for the room. |
| `localDesc` | string | Localized room description. |
| `grp`, `brd`, `bdr`, `blc`, `typ`, `vew`, `bed`, `ada`, `cat`, `sgl`, `shr`, `cap` | string | Short supplier-side room attribute codes — group, board, bedrooms, balcony, type, view, bed type, accessibility, category, single/shared occupancy, capacity *(all inferred from naming; none currently used by the front end)*. |
| `pax` | string | Raw occupancy configuration code for the room *(inferred; distinct from the computed `numAdt`/`numPax`/`numCnn` below)*. |
| `sysDesc` | string | System-generated/internal room description. |
| `bToken` | string | Booking token for this specific room row. |
| `nonRefund` | int | Non-refundable flag/code for the room rate. Not currently used by the front end (which relies on `roomClasses[].hasNonRefundRoom` / `cxl.limitDate` instead). |
| `availRooms` | int | Number of rooms of this type still available. |
| `ccMust` | int | Credit card / guarantee required to hold this room *(inferred)*. |
| `code` | string | Raw supplier room-type code. |
| `desc` | string | Room type description — always returned Title-Cased server-side regardless of how the supplier sent it. |
| `numAdt` / `numPax` / `numCnn` | int | Adults / total occupants / children this room is configured for — derived server-side from `sysCode`, not simply passed through from the supplier. |
| `sysCode` | string | The raw system room code (e.g. `O2A1C`) that `numAdt`/`numPax`/`numCnn` are derived from. |
| `paxCodes` | array&lt;int&gt; | Traveler/passenger identifiers assigned to this room at booking time. |
| `suppliments` | array | Extra items attached to the room (e.g. breakfast add-on, resort fee). |
| `roomPriceBreakdown` | array | Per-component/per-night price breakdown for the room. |
| `priceChangeType` | enum \| null | Flags whether the price changed since an earlier quote. Not currently used by the front end. |

#### `position`

| Field | Type | Notes |
|---|---|---|
| `latitude` / `longitude` | number | Hotel coordinates. |
| `pip` | string | "Point-in-polygon" flag — `"1"` if the hotel falls inside the search's polygon/radius. Drives the map-radius filter and colors the distance label green (`"1"`) or red (otherwise) on the hotel card. |
| `distance` | number | Distance from the search's reference point (e.g. city center) to the hotel. |
| `distanceText` | string | Fallback distance label shown when no explicit location filter name is set. Currently hardcoded server-side to `"the center"` regardless of the actual reference point. |

### Polling recommendations

- Poll every **1–2 seconds** with the same `searchToken`/`sysToken` until `poolingFinished` is `true`.
- **Accumulate** `hotels` across calls yourself — each response only contains what's new since the last call, not the full running list.
- If a response reports `poolingCountAvailable > 0`, more results are immediately ready; you can fire a few more `GetHotels` calls back-to-back (in parallel, up to a handful) instead of waiting for the next tick, then merge and de-duplicate by `htuKey`.
- If `sessionExpired` comes back `true`, stop polling — the search itself needs to be restarted from `BeginHotelSearch`.
- No filtering, sorting or pagination parameters are sent to the server for this endpoint — apply filters (price range, star rating, board type, free-cancellation, etc.) and sorting on your own side against the accumulated hotel list.
- If you abandon a search before `poolingFinished`, call `Hotels/StopPooling` with `{ sysToken }` so the server can stop working on it (optional but recommended; not part of the versioned `client` group).

Continue to [`HotelInfo`](HotelInfo) once you have hotels to show, or [`ChargeConditions`](ChargeConditions) to check refund terms for a specific room.
