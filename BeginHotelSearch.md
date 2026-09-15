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

**2 Adults 1 Child Response**
```
{
    "searchToken": "c54f6c85-1fbe-41a4-bb36-148947a3dbd3",
    "currencyCode": "EUR",
    "geoPolygons": [
        [
            {
                "latitude": 52.419633,
                "longitude": 13.088345
            },
            {
                "latitude": 52.421975,
                "longitude": 13.095839
            },
            {
                "latitude": 52.423466,
                "longitude": 13.097724
            },
            {
                "latitude": 52.424017,
                "longitude": 13.098054
            },
            {
                "latitude": 52.424074,
                "longitude": 13.098088
            },
            {
                "latitude": 52.424889,
                "longitude": 13.098401
            },
            {
                "latitude": 52.425344,
                "longitude": 13.099314
            },
            {
                "latitude": 52.425448,
                "longitude": 13.099976
            },
            {
                "latitude": 52.425304,
                "longitude": 13.100466
            },
            {
                "latitude": 52.425163,
                "longitude": 13.100949
            },
            {
                "latitude": 52.424636,
                "longitude": 13.101601
            },
            {
                "latitude": 52.424302,
                "longitude": 13.103487
            },
            {
                "latitude": 52.423983,
                "longitude": 13.104568
            },
            {
                "latitude": 52.425283,
                "longitude": 13.10541
            },
            {
                "latitude": 52.425646,
                "longitude": 13.106917
            },
            {
                "latitude": 52.426661,
                "longitude": 13.10802
            },
            {
                "latitude": 52.429196,
                "longitude": 13.112783
            },
            {
                "latitude": 52.43231,
                "longitude": 13.112074
            },
            {
                "latitude": 52.432966,
                "longitude": 13.113931
            },
            {
                "latitude": 52.436165,
                "longitude": 13.117218
            },
            {
                "latitude": 52.437878,
                "longitude": 13.122142
            },
            {
                "latitude": 52.438709,
                "longitude": 13.123153
            },
            {
                "latitude": 52.439615,
                "longitude": 13.123121
            },
            {
                "latitude": 52.441355,
                "longitude": 13.120209
            },
            {
                "latitude": 52.441521,
                "longitude": 13.119931
            },
            {
                "latitude": 52.441714,
                "longitude": 13.119768
            },
            {
                "latitude": 52.44244,
                "longitude": 13.119334
            },
            {
                "latitude": 52.442836,
                "longitude": 13.119096
            },
            {
                "latitude": 52.442907,
                "longitude": 13.119054
            },
            {
                "latitude": 52.442966,
                "longitude": 13.119019
            },
            {
                "latitude": 52.443132,
                "longitude": 13.119022
            },
            {
                "latitude": 52.443278,
                "longitude": 13.119025
            },
            {
                "latitude": 52.443775,
                "longitude": 13.119136
            },
            {
                "latitude": 52.444009,
                "longitude": 13.119011
            },
            {
                "latitude": 52.444414,
                "longitude": 13.118183
            },
            {
                "latitude": 52.444823,
                "longitude": 13.117346
            },
            {
                "latitude": 52.445174,
                "longitude": 13.116627
            },
            {
                "latitude": 52.445652,
                "longitude": 13.115365
            },
            {
                "latitude": 52.446358,
                "longitude": 13.114508
            },
            {
                "latitude": 52.447074,
                "longitude": 13.113639
            },
            {
                "latitude": 52.447385,
                "longitude": 13.113263
            },
            {
                "latitude": 52.447584,
                "longitude": 13.113023
            },
            {
                "latitude": 52.448179,
                "longitude": 13.112294
            },
            {
                "latitude": 52.448806,
                "longitude": 13.111528
            },
            {
                "latitude": 52.449428,
                "longitude": 13.110769
            },
            {
                "latitude": 52.450013,
                "longitude": 13.110056
            },
            {
                "latitude": 52.450635,
                "longitude": 13.109295
            },
            {
                "latitude": 52.4507,
                "longitude": 13.109312
            },
            {
                "latitude": 52.450709,
                "longitude": 13.109316
            },
            {
                "latitude": 52.451079,
                "longitude": 13.109559
            },
            {
                "latitude": 52.451315,
                "longitude": 13.109734
            },
            {
                "latitude": 52.45155,
                "longitude": 13.109911
            },
            {
                "latitude": 52.452008,
                "longitude": 13.110358
            },
            {
                "latitude": 52.45204,
                "longitude": 13.110388
            },
            {
                "latitude": 52.452414,
                "longitude": 13.110733
            },
            {
                "latitude": 52.452789,
                "longitude": 13.111077
            },
            {
                "latitude": 52.453165,
                "longitude": 13.111354
            },
            {
                "latitude": 52.453637,
                "longitude": 13.111654
            },
            {
                "latitude": 52.453985,
                "longitude": 13.111822
            },
            {
                "latitude": 52.454062,
                "longitude": 13.111859
            },
            {
                "latitude": 52.454377,
                "longitude": 13.112011
            },
            {
                "latitude": 52.454414,
                "longitude": 13.112028
            },
            {
                "latitude": 52.454625,
                "longitude": 13.112055
            },
            {
                "latitude": 52.455529,
                "longitude": 13.112174
            },
            {
                "latitude": 52.455623,
                "longitude": 13.112197
            },
            {
                "latitude": 52.455972,
                "longitude": 13.112289
            },
            {
                "latitude": 52.45603,
                "longitude": 13.112297
            },
            {
                "latitude": 52.456218,
                "longitude": 13.11234
            },
            {
                "latitude": 52.456445,
                "longitude": 13.11241
            },
            {
                "latitude": 52.456482,
                "longitude": 13.112422
            },
            {
                "latitude": 52.456505,
                "longitude": 13.11243
            },
            {
                "latitude": 52.456582,
                "longitude": 13.112443
            },
            {
                "latitude": 52.45663,
                "longitude": 13.112454
            },
            {
                "latitude": 52.456768,
                "longitude": 13.112483
            },
            {
                "latitude": 52.456882,
                "longitude": 13.112509
            },
            {
                "latitude": 52.456923,
                "longitude": 13.112518
            },
            {
                "latitude": 52.457078,
                "longitude": 13.112549
            },
            {
                "latitude": 52.457121,
                "longitude": 13.112558
            },
            {
                "latitude": 52.457196,
                "longitude": 13.112572
            },
            {
                "latitude": 52.457312,
                "longitude": 13.112596
            },
            {
                "latitude": 52.457406,
                "longitude": 13.112615
            },
            {
                "latitude": 52.457528,
                "longitude": 13.112639
            },
            {
                "latitude": 52.457597,
                "longitude": 13.112653
            },
            {
                "latitude": 52.45769,
                "longitude": 13.112671
            },
            {
                "latitude": 52.457847,
                "longitude": 13.112651
            },
            {
                "latitude": 52.457999,
                "longitude": 13.112628
            },
            {
                "latitude": 52.458154,
                "longitude": 13.112604
            },
            {
                "latitude": 52.458181,
                "longitude": 13.1126
            },
            {
                "latitude": 52.45852,
                "longitude": 13.112557
            },
            {
                "latitude": 52.45867,
                "longitude": 13.112527
            },
            {
                "latitude": 52.458772,
                "longitude": 13.112495
            },
            {
                "latitude": 52.458899,
                "longitude": 13.112455
            },
            {
                "latitude": 52.458995,
                "longitude": 13.112407
            },
            {
                "latitude": 52.459227,
                "longitude": 13.111968
            },
            {
                "latitude": 52.459997,
                "longitude": 13.110503
            },
            {
                "latitude": 52.461864,
                "longitude": 13.111341
            },
            {
                "latitude": 52.463728,
                "longitude": 13.111429
            },
            {
                "latitude": 52.46466,
                "longitude": 13.111008
            },
            {
                "latitude": 52.465658,
                "longitude": 13.110557
            },
            {
                "latitude": 52.467447,
                "longitude": 13.111855
            },
            {
                "latitude": 52.468619,
                "longitude": 13.113954
            },
            {
                "latitude": 52.4698,
                "longitude": 13.113788
            },
            {
                "latitude": 52.470065,
                "longitude": 13.114129
            },
            {
                "latitude": 52.47168,
                "longitude": 13.116206
            },
            {
                "latitude": 52.47328,
                "longitude": 13.117235
            },
            {
                "latitude": 52.47401,
                "longitude": 13.11736
            },
            {
                "latitude": 52.474323,
                "longitude": 13.117479
            },
            {
                "latitude": 52.474391,
                "longitude": 13.117517
            },
            {
                "latitude": 52.474517,
                "longitude": 13.117536
            },
            {
                "latitude": 52.474579,
                "longitude": 13.117552
            },
            {
                "latitude": 52.474778,
                "longitude": 13.117544
            },
            {
                "latitude": 52.47486,
                "longitude": 13.117549
            },
            {
                "latitude": 52.475032,
                "longitude": 13.117557
            },
            {
                "latitude": 52.475768,
                "longitude": 13.117592
            },
            {
                "latitude": 52.4771,
                "longitude": 13.117679
            },
            {
                "latitude": 52.47732,
                "longitude": 13.117693
            },
            {
                "latitude": 52.477348,
                "longitude": 13.11806
            },
            {
                "latitude": 52.47737,
                "longitude": 13.118353
            },
            {
                "latitude": 52.477505,
                "longitude": 13.119122
            },
            {
                "latitude": 52.477538,
                "longitude": 13.119335
            },
            {
                "latitude": 52.477608,
                "longitude": 13.119791
            },
            {
                "latitude": 52.4777,
                "longitude": 13.120406
            },
            {
                "latitude": 52.477747,
                "longitude": 13.120502
            },
            {
                "latitude": 52.477711,
                "longitude": 13.120683
            },
            {
                "latitude": 52.477816,
                "longitude": 13.1212
            },
            {
                "latitude": 52.477858,
                "longitude": 13.12144
            },
            {
                "latitude": 52.477955,
                "longitude": 13.121956
            },
            {
                "latitude": 52.477995,
                "longitude": 13.122169
            },
            {
                "latitude": 52.478169,
                "longitude": 13.123358
            },
            {
                "latitude": 52.478249,
                "longitude": 13.123969
            },
            {
                "latitude": 52.478657,
                "longitude": 13.126277
            },
            {
                "latitude": 52.478793,
                "longitude": 13.126567
            },
            {
                "latitude": 52.47896,
                "longitude": 13.126867
            },
            {
                "latitude": 52.479571,
                "longitude": 13.127924
            },
            {
                "latitude": 52.479821,
                "longitude": 13.128334
            },
            {
                "latitude": 52.48003,
                "longitude": 13.128606
            },
            {
                "latitude": 52.480766,
                "longitude": 13.12956
            },
            {
                "latitude": 52.480916,
                "longitude": 13.129753
            },
            {
                "latitude": 52.480948,
                "longitude": 13.129796
            },
            {
                "latitude": 52.481645,
                "longitude": 13.130717
            },
            {
                "latitude": 52.482351,
                "longitude": 13.13163
            },
            {
                "latitude": 52.483065,
                "longitude": 13.132547
            },
            {
                "latitude": 52.483779,
                "longitude": 13.133466
            },
            {
                "latitude": 52.484497,
                "longitude": 13.134388
            },
            {
                "latitude": 52.484673,
                "longitude": 13.134612
            },
            {
                "latitude": 52.485201,
                "longitude": 13.135288
            },
            {
                "latitude": 52.485405,
                "longitude": 13.135551
            },
            {
                "latitude": 52.485908,
                "longitude": 13.136202
            },
            {
                "latitude": 52.486337,
                "longitude": 13.136756
            },
            {
                "latitude": 52.486604,
                "longitude": 13.137101
            },
            {
                "latitude": 52.488029,
                "longitude": 13.138936
            },
            {
                "latitude": 52.488713,
                "longitude": 13.13982
            },
            {
                "latitude": 52.489058,
                "longitude": 13.140261
            },
            {
                "latitude": 52.489407,
                "longitude": 13.140711
            },
            {
                "latitude": 52.490128,
                "longitude": 13.14164
            },
            {
                "latitude": 52.490179,
                "longitude": 13.141706
            },
            {
                "latitude": 52.490262,
                "longitude": 13.141813
            },
            {
                "latitude": 52.491166,
                "longitude": 13.142984
            },
            {
                "latitude": 52.492293,
                "longitude": 13.144431
            },
            {
                "latitude": 52.492965,
                "longitude": 13.145301
            },
            {
                "latitude": 52.493661,
                "longitude": 13.146204
            },
            {
                "latitude": 52.493978,
                "longitude": 13.146603
            },
            {
                "latitude": 52.494027,
                "longitude": 13.146664
            },
            {
                "latitude": 52.494372,
                "longitude": 13.147099
            },
            {
                "latitude": 52.494905,
                "longitude": 13.147782
            },
            {
                "latitude": 52.494957,
                "longitude": 13.147849
            },
            {
                "latitude": 52.495399,
                "longitude": 13.148414
            },
            {
                "latitude": 52.496044,
                "longitude": 13.149243
            },
            {
                "latitude": 52.496091,
                "longitude": 13.149302
            },
            {
                "latitude": 52.496315,
                "longitude": 13.14959
            },
            {
                "latitude": 52.496455,
                "longitude": 13.149795
            },
            {
                "latitude": 52.496635,
                "longitude": 13.150059
            },
            {
                "latitude": 52.497049,
                "longitude": 13.150774
            },
            {
                "latitude": 52.497094,
                "longitude": 13.150851
            },
            {
                "latitude": 52.497114,
                "longitude": 13.150886
            },
            {
                "latitude": 52.49731,
                "longitude": 13.151226
            },
            {
                "latitude": 52.49758,
                "longitude": 13.151604
            },
            {
                "latitude": 52.498131,
                "longitude": 13.15235
            },
            {
                "latitude": 52.498186,
                "longitude": 13.152475
            },
            {
                "latitude": 52.498213,
                "longitude": 13.152512
            },
            {
                "latitude": 52.498819,
                "longitude": 13.153353
            },
            {
                "latitude": 52.499473,
                "longitude": 13.15426
            },
            {
                "latitude": 52.499839,
                "longitude": 13.154767
            },
            {
                "latitude": 52.500185,
                "longitude": 13.155248
            },
            {
                "latitude": 52.500227,
                "longitude": 13.155304
            },
            {
                "latitude": 52.500455,
                "longitude": 13.155617
            },
            {
                "latitude": 52.500941,
                "longitude": 13.156281
            },
            {
                "latitude": 52.50157,
                "longitude": 13.157141
            },
            {
                "latitude": 52.501623,
                "longitude": 13.157215
            },
            {
                "latitude": 52.501621,
                "longitude": 13.157237
            },
            {
                "latitude": 52.502093,
                "longitude": 13.157884
            },
            {
                "latitude": 52.50256,
                "longitude": 13.158538
            },
            {
                "latitude": 52.502628,
                "longitude": 13.15864
            },
            {
                "latitude": 52.502729,
                "longitude": 13.158814
            },
            {
                "latitude": 52.502897,
                "longitude": 13.159097
            },
            {
                "latitude": 52.503239,
                "longitude": 13.159647
            },
            {
                "latitude": 52.503719,
                "longitude": 13.160417
            },
            {
                "latitude": 52.503953,
                "longitude": 13.160795
            },
            {
                "latitude": 52.504223,
                "longitude": 13.161224
            },
            {
                "latitude": 52.504428,
                "longitude": 13.161532
            },
            {
                "latitude": 52.504952,
                "longitude": 13.162323
            },
            {
                "latitude": 52.505632,
                "longitude": 13.163353
            },
            {
                "latitude": 52.505906,
                "longitude": 13.163768
            },
            {
                "latitude": 52.506313,
                "longitude": 13.164372
            },
            {
                "latitude": 52.50667,
                "longitude": 13.164897
            },
            {
                "latitude": 52.507077,
                "longitude": 13.165512
            },
            {
                "latitude": 52.507511,
                "longitude": 13.166153
            },
            {
                "latitude": 52.507875,
                "longitude": 13.166683
            },
            {
                "latitude": 52.508264,
                "longitude": 13.167211
            },
            {
                "latitude": 52.508275,
                "longitude": 13.167197
            },
            {
                "latitude": 52.508424,
                "longitude": 13.167405
            },
            {
                "latitude": 52.508521,
                "longitude": 13.167543
            },
            {
                "latitude": 52.50875,
                "longitude": 13.167838
            },
            {
                "latitude": 52.508858,
                "longitude": 13.167974
            },
            {
                "latitude": 52.508986,
                "longitude": 13.168263
            },
            {
                "latitude": 52.509168,
                "longitude": 13.168668
            },
            {
                "latitude": 52.509227,
                "longitude": 13.168823
            },
            {
                "latitude": 52.509797,
                "longitude": 13.167189
            },
            {
                "latitude": 52.510184,
                "longitude": 13.166083
            },
            {
                "latitude": 52.510588,
                "longitude": 13.164888
            },
            {
                "latitude": 52.510889,
                "longitude": 13.163997
            },
            {
                "latitude": 52.511053,
                "longitude": 13.16347
            },
            {
                "latitude": 52.511083,
                "longitude": 13.163385
            },
            {
                "latitude": 52.511463,
                "longitude": 13.162361
            },
            {
                "latitude": 52.51164,
                "longitude": 13.161945
            },
            {
                "latitude": 52.511824,
                "longitude": 13.161525
            },
            {
                "latitude": 52.512348,
                "longitude": 13.160265
            },
            {
                "latitude": 52.512938,
                "longitude": 13.158588
            },
            {
                "latitude": 52.513065,
                "longitude": 13.157722
            },
            {
                "latitude": 52.513175,
                "longitude": 13.157375
            },
            {
                "latitude": 52.51329,
                "longitude": 13.157093
            },
            {
                "latitude": 52.51343,
                "longitude": 13.156767
            },
            {
                "latitude": 52.513544,
                "longitude": 13.156478
            },
            {
                "latitude": 52.513611,
                "longitude": 13.156304
            },
            {
                "latitude": 52.513677,
                "longitude": 13.156099
            },
            {
                "latitude": 52.513957,
                "longitude": 13.155367
            },
            {
                "latitude": 52.514331,
                "longitude": 13.154385
            },
            {
                "latitude": 52.514776,
                "longitude": 13.153437
            },
            {
                "latitude": 52.51519,
                "longitude": 13.152567
            },
            {
                "latitude": 52.51555,
                "longitude": 13.15182
            },
            {
                "latitude": 52.51578,
                "longitude": 13.151142
            },
            {
                "latitude": 52.515904,
                "longitude": 13.150823
            },
            {
                "latitude": 52.516038,
                "longitude": 13.150478
            },
            {
                "latitude": 52.516193,
                "longitude": 13.150078
            },
            {
                "latitude": 52.516308,
                "longitude": 13.149803
            },
            {
                "latitude": 52.516559,
                "longitude": 13.149196
            },
            {
                "latitude": 52.516883,
                "longitude": 13.148311
            },
            {
                "latitude": 52.517033,
                "longitude": 13.1479
            },
            {
                "latitude": 52.517193,
                "longitude": 13.147504
            },
            {
                "latitude": 52.517388,
                "longitude": 13.146521
            },
            {
                "latitude": 52.517423,
                "longitude": 13.146221
            },
            {
                "latitude": 52.517465,
                "longitude": 13.145634
            },
            {
                "latitude": 52.517605,
                "longitude": 13.145481
            },
            {
                "latitude": 52.517911,
                "longitude": 13.145181
            },
            {
                "latitude": 52.518054,
                "longitude": 13.145039
            },
            {
                "latitude": 52.518621,
                "longitude": 13.144821
            },
            {
                "latitude": 52.51899,
                "longitude": 13.144549
            },
            {
                "latitude": 52.519186,
                "longitude": 13.144357
            },
            {
                "latitude": 52.519464,
                "longitude": 13.143569
            },
            {
                "latitude": 52.519696,
                "longitude": 13.143181
            },
            {
                "latitude": 52.519765,
                "longitude": 13.142674
            },
            {
                "latitude": 52.519615,
                "longitude": 13.141495
            },
            {
                "latitude": 52.51943,
                "longitude": 13.140363
            },
            {
                "latitude": 52.519098,
                "longitude": 13.138529
            },
            {
                "latitude": 52.518847,
                "longitude": 13.137437
            },
            {
                "latitude": 52.518706,
                "longitude": 13.135843
            },
            {
                "latitude": 52.5184,
                "longitude": 13.133599
            },
            {
                "latitude": 52.518281,
                "longitude": 13.133182
            },
            {
                "latitude": 52.51819,
                "longitude": 13.132607
            },
            {
                "latitude": 52.518133,
                "longitude": 13.131913
            },
            {
                "latitude": 52.518121,
                "longitude": 13.131366
            },
            {
                "latitude": 52.517991,
                "longitude": 13.13007
            },
            {
                "latitude": 52.517743,
                "longitude": 13.128375
            },
            {
                "latitude": 52.517547,
                "longitude": 13.126994
            },
            {
                "latitude": 52.517533,
                "longitude": 13.126827
            },
            {
                "latitude": 52.517538,
                "longitude": 13.125769
            },
            {
                "latitude": 52.517516,
                "longitude": 13.125155
            },
            {
                "latitude": 52.517394,
                "longitude": 13.122778
            },
            {
                "latitude": 52.517226,
                "longitude": 13.121135
            },
            {
                "latitude": 52.517035,
                "longitude": 13.119666
            },
            {
                "latitude": 52.517003,
                "longitude": 13.11928
            },
            {
                "latitude": 52.51706,
                "longitude": 13.11738
            },
            {
                "latitude": 52.520105,
                "longitude": 13.118114
            },
            {
                "latitude": 52.520747,
                "longitude": 13.118324
            },
            {
                "latitude": 52.521435,
                "longitude": 13.118382
            },
            {
                "latitude": 52.52154,
                "longitude": 13.118367
            },
            {
                "latitude": 52.52248,
                "longitude": 13.118433
            },
            {
                "latitude": 52.523184,
                "longitude": 13.118505
            },
            {
                "latitude": 52.523909,
                "longitude": 13.118603
            },
            {
                "latitude": 52.524822,
                "longitude": 13.118695
            },
            {
                "latitude": 52.525567,
                "longitude": 13.118798
            },
            {
                "latitude": 52.526105,
                "longitude": 13.118877
            },
            {
                "latitude": 52.527017,
                "longitude": 13.118992
            },
            {
                "latitude": 52.527311,
                "longitude": 13.119021
            },
            {
                "latitude": 52.528068,
                "longitude": 13.119086
            },
            {
                "latitude": 52.528332,
                "longitude": 13.119112
            },
            {
                "latitude": 52.528822,
                "longitude": 13.119173
            },
            {
                "latitude": 52.52895,
                "longitude": 13.119189
            },
            {
                "latitude": 52.529127,
                "longitude": 13.119198
            },
            {
                "latitude": 52.529382,
                "longitude": 13.119246
            },
            {
                "latitude": 52.529379,
                "longitude": 13.119274
            },
            {
                "latitude": 52.529505,
                "longitude": 13.119282
            },
            {
                "latitude": 52.529914,
                "longitude": 13.119402
            },
            {
                "latitude": 52.530336,
                "longitude": 13.119501
            },
            {
                "latitude": 52.530847,
                "longitude": 13.119685
            },
            {
                "latitude": 52.531163,
                "longitude": 13.119802
            },
            {
                "latitude": 52.531534,
                "longitude": 13.119961
            },
            {
                "latitude": 52.531865,
                "longitude": 13.120139
            },
            {
                "latitude": 52.532221,
                "longitude": 13.120343
            },
            {
                "latitude": 52.532587,
                "longitude": 13.120647
            },
            {
                "latitude": 52.532879,
                "longitude": 13.120893
            },
            {
                "latitude": 52.533286,
                "longitude": 13.121197
            },
            {
                "latitude": 52.533425,
                "longitude": 13.121206
            },
            {
                "latitude": 52.533574,
                "longitude": 13.121236
            },
            {
                "latitude": 52.53368,
                "longitude": 13.121299
            },
            {
                "latitude": 52.5339,
                "longitude": 13.121381
            },
            {
                "latitude": 52.534015,
                "longitude": 13.121423
            },
            {
                "latitude": 52.534149,
                "longitude": 13.121478
            },
            {
                "latitude": 52.534347,
                "longitude": 13.121563
            },
            {
                "latitude": 52.534514,
                "longitude": 13.121562
            },
            {
                "latitude": 52.53475,
                "longitude": 13.121697
            },
            {
                "latitude": 52.534872,
                "longitude": 13.121705
            },
            {
                "latitude": 52.535054,
                "longitude": 13.121795
            },
            {
                "latitude": 52.535167,
                "longitude": 13.121888
            },
            {
                "latitude": 52.535217,
                "longitude": 13.122004
            },
            {
                "latitude": 52.535394,
                "longitude": 13.122157
            },
            {
                "latitude": 52.535596,
                "longitude": 13.12226
            },
            {
                "latitude": 52.535815,
                "longitude": 13.122424
            },
            {
                "latitude": 52.535972,
                "longitude": 13.122543
            },
            {
                "latitude": 52.536113,
                "longitude": 13.122655
            },
            {
                "latitude": 52.536284,
                "longitude": 13.122813
            },
            {
                "latitude": 52.536397,
                "longitude": 13.122908
            },
            {
                "latitude": 52.536633,
                "longitude": 13.123102
            },
            {
                "latitude": 52.537078,
                "longitude": 13.123339
            },
            {
                "latitude": 52.537512,
                "longitude": 13.123476
            },
            {
                "latitude": 52.537805,
                "longitude": 13.123569
            },
            {
                "latitude": 52.538107,
                "longitude": 13.123695
            },
            {
                "latitude": 52.538864,
                "longitude": 13.124005
            },
            {
                "latitude": 52.538866,
                "longitude": 13.12398
            },
            {
                "latitude": 52.538954,
                "longitude": 13.124014
            },
            {
                "latitude": 52.539051,
                "longitude": 13.124073
            },
            {
                "latitude": 52.539051,
                "longitude": 13.124184
            },
            {
                "latitude": 52.539167,
                "longitude": 13.124228
            },
            {
                "latitude": 52.539525,
                "longitude": 13.124303
            },
            {
                "latitude": 52.539983,
                "longitude": 13.124453
            },
            {
                "latitude": 52.540325,
                "longitude": 13.124565
            },
            {
                "latitude": 52.540897,
                "longitude": 13.124755
            },
            {
                "latitude": 52.541247,
                "longitude": 13.124872
            },
            {
                "latitude": 52.541658,
                "longitude": 13.125006
            },
            {
                "latitude": 52.542139,
                "longitude": 13.125163
            },
            {
                "latitude": 52.542418,
                "longitude": 13.125241
            },
            {
                "latitude": 52.542815,
                "longitude": 13.125351
            },
            {
                "latitude": 52.543114,
                "longitude": 13.125433
            },
            {
                "latitude": 52.543387,
                "longitude": 13.125525
            },
            {
                "latitude": 52.543541,
                "longitude": 13.125604
            },
            {
                "latitude": 52.543792,
                "longitude": 13.124963
            },
            {
                "latitude": 52.544442,
                "longitude": 13.125279
            },
            {
                "latitude": 52.544467,
                "longitude": 13.125276
            },
            {
                "latitude": 52.544694,
                "longitude": 13.125358
            },
            {
                "latitude": 52.545071,
                "longitude": 13.125492
            },
            {
                "latitude": 52.545499,
                "longitude": 13.125643
            },
            {
                "latitude": 52.545836,
                "longitude": 13.125807
            },
            {
                "latitude": 52.546256,
                "longitude": 13.126013
            },
            {
                "latitude": 52.546384,
                "longitude": 13.126076
            },
            {
                "latitude": 52.546508,
                "longitude": 13.126122
            },
            {
                "latitude": 52.546572,
                "longitude": 13.126153
            },
            {
                "latitude": 52.546922,
                "longitude": 13.126342
            },
            {
                "latitude": 52.547225,
                "longitude": 13.126505
            },
            {
                "latitude": 52.54768,
                "longitude": 13.126713
            },
            {
                "latitude": 52.548022,
                "longitude": 13.126872
            },
            {
                "latitude": 52.548122,
                "longitude": 13.126919
            },
            {
                "latitude": 52.548225,
                "longitude": 13.12698
            },
            {
                "latitude": 52.548549,
                "longitude": 13.127129
            },
            {
                "latitude": 52.548837,
                "longitude": 13.127261
            },
            {
                "latitude": 52.549165,
                "longitude": 13.127409
            },
            {
                "latitude": 52.549543,
                "longitude": 13.127582
            },
            {
                "latitude": 52.549812,
                "longitude": 13.127704
            },
            {
                "latitude": 52.550466,
                "longitude": 13.128011
            },
            {
                "latitude": 52.550998,
                "longitude": 13.128243
            },
            {
                "latitude": 52.551465,
                "longitude": 13.128447
            },
            {
                "latitude": 52.552307,
                "longitude": 13.128822
            },
            {
                "latitude": 52.552639,
                "longitude": 13.128964
            },
            {
                "latitude": 52.552766,
                "longitude": 13.129018
            },
            {
                "latitude": 52.553021,
                "longitude": 13.129099
            },
            {
                "latitude": 52.553278,
                "longitude": 13.129208
            },
            {
                "latitude": 52.55337,
                "longitude": 13.129244
            },
            {
                "latitude": 52.553452,
                "longitude": 13.1293
            },
            {
                "latitude": 52.554072,
                "longitude": 13.129566
            },
            {
                "latitude": 52.554833,
                "longitude": 13.129888
            },
            {
                "latitude": 52.555014,
                "longitude": 13.129974
            },
            {
                "latitude": 52.555136,
                "longitude": 13.130036
            },
            {
                "latitude": 52.55546,
                "longitude": 13.130202
            },
            {
                "latitude": 52.555695,
                "longitude": 13.130324
            },
            {
                "latitude": 52.555917,
                "longitude": 13.13044
            },
            {
                "latitude": 52.555975,
                "longitude": 13.130468
            },
            {
                "latitude": 52.556012,
                "longitude": 13.130501
            },
            {
                "latitude": 52.5559,
                "longitude": 13.130803
            },
            {
                "latitude": 52.555857,
                "longitude": 13.130902
            },
            {
                "latitude": 52.555806,
                "longitude": 13.131017
            },
            {
                "latitude": 52.555722,
                "longitude": 13.131152
            },
            {
                "latitude": 52.555643,
                "longitude": 13.131274
            },
            {
                "latitude": 52.555475,
                "longitude": 13.131543
            },
            {
                "latitude": 52.55525,
                "longitude": 13.131939
            },
            {
                "latitude": 52.554998,
                "longitude": 13.132365
            },
            {
                "latitude": 52.554925,
                "longitude": 13.132488
            },
            {
                "latitude": 52.554873,
                "longitude": 13.132549
            },
            {
                "latitude": 52.554616,
                "longitude": 13.132846
            },
            {
                "latitude": 52.554532,
                "longitude": 13.132936
            },
            {
                "latitude": 52.554182,
                "longitude": 13.133311
            },
            {
                "latitude": 52.554,
                "longitude": 13.133506
            },
            {
                "latitude": 52.553919,
                "longitude": 13.133608
            },
            {
                "latitude": 52.553756,
                "longitude": 13.133817
            },
            {
                "latitude": 52.553352,
                "longitude": 13.13445
            },
            {
                "latitude": 52.553057,
                "longitude": 13.135325
            },
            {
                "latitude": 52.552707,
                "longitude": 13.136332
            },
            {
                "latitude": 52.552656,
                "longitude": 13.136716
            },
            {
                "latitude": 52.552614,
                "longitude": 13.137268
            },
            {
                "latitude": 52.552573,
                "longitude": 13.137792
            },
            {
                "latitude": 52.552541,
                "longitude": 13.138529
            },
            {
                "latitude": 52.552512,
                "longitude": 13.139284
            },
            {
                "latitude": 52.552487,
                "longitude": 13.139913
            },
            {
                "latitude": 52.552489,
                "longitude": 13.14043
            },
            {
                "latitude": 52.552462,
                "longitude": 13.141369
            },
            {
                "latitude": 52.552255,
                "longitude": 13.142561
            },
            {
                "latitude": 52.55208,
                "longitude": 13.143214
            },
            {
                "latitude": 52.552103,
                "longitude": 13.143826
            },
            {
                "latitude": 52.552117,
                "longitude": 13.144221
            },
            {
                "latitude": 52.552548,
                "longitude": 13.144585
            },
            {
                "latitude": 52.552479,
                "longitude": 13.144828
            },
            {
                "latitude": 52.552524,
                "longitude": 13.14524
            },
            {
                "latitude": 52.552604,
                "longitude": 13.145374
            },
            {
                "latitude": 52.55272,
                "longitude": 13.145574
            },
            {
                "latitude": 52.552838,
                "longitude": 13.145728
            },
            {
                "latitude": 52.552933,
                "longitude": 13.145852
            },
            {
                "latitude": 52.553379,
                "longitude": 13.146023
            },
            {
                "latitude": 52.553692,
                "longitude": 13.146258
            },
            {
                "latitude": 52.553909,
                "longitude": 13.146425
            },
            {
                "latitude": 52.5541,
                "longitude": 13.146578
            },
            {
                "latitude": 52.554282,
                "longitude": 13.146906
            },
            {
                "latitude": 52.554936,
                "longitude": 13.147223
            },
            {
                "latitude": 52.555207,
                "longitude": 13.147243
            },
            {
                "latitude": 52.555386,
                "longitude": 13.147254
            },
            {
                "latitude": 52.555834,
                "longitude": 13.147285
            },
            {
                "latitude": 52.556593,
                "longitude": 13.147053
            },
            {
                "latitude": 52.557042,
                "longitude": 13.146929
            },
            {
                "latitude": 52.557673,
                "longitude": 13.146955
            },
            {
                "latitude": 52.558618,
                "longitude": 13.146853
            },
            {
                "latitude": 52.55916,
                "longitude": 13.146561
            },
            {
                "latitude": 52.559334,
                "longitude": 13.146265
            },
            {
                "latitude": 52.560398,
                "longitude": 13.146067
            },
            {
                "latitude": 52.560437,
                "longitude": 13.146016
            },
            {
                "latitude": 52.560606,
                "longitude": 13.145796
            },
            {
                "latitude": 52.560865,
                "longitude": 13.14602
            },
            {
                "latitude": 52.561053,
                "longitude": 13.146429
            },
            {
                "latitude": 52.561285,
                "longitude": 13.146874
            },
            {
                "latitude": 52.561366,
                "longitude": 13.147003
            },
            {
                "latitude": 52.561452,
                "longitude": 13.147139
            },
            {
                "latitude": 52.562463,
                "longitude": 13.147381
            },
            {
                "latitude": 52.562652,
                "longitude": 13.147372
            },
            {
                "latitude": 52.563073,
                "longitude": 13.147446
            },
            {
                "latitude": 52.563403,
                "longitude": 13.147465
            },
            {
                "latitude": 52.563887,
                "longitude": 13.147448
            },
            {
                "latitude": 52.563975,
                "longitude": 13.147445
            },
            {
                "latitude": 52.564403,
                "longitude": 13.147513
            },
            {
                "latitude": 52.564703,
                "longitude": 13.1477
            },
            {
                "latitude": 52.565007,
                "longitude": 13.148007
            },
            {
                "latitude": 52.56519,
                "longitude": 13.148136
            },
            {
                "latitude": 52.565547,
                "longitude": 13.148571
            },
            {
                "latitude": 52.565609,
                "longitude": 13.148647
            },
            {
                "latitude": 52.565903,
                "longitude": 13.148967
            },
            {
                "latitude": 52.566341,
                "longitude": 13.149422
            },
            {
                "latitude": 52.56676,
                "longitude": 13.149863
            },
            {
                "latitude": 52.567066,
                "longitude": 13.150057
            },
            {
                "latitude": 52.567298,
                "longitude": 13.150137
            },
            {
                "latitude": 52.567715,
                "longitude": 13.150279
            },
            {
                "latitude": 52.567976,
                "longitude": 13.15037
            },
            {
                "latitude": 52.568604,
                "longitude": 13.150802
            },
            {
                "latitude": 52.569151,
                "longitude": 13.151182
            },
            {
                "latitude": 52.569692,
                "longitude": 13.151252
            },
            {
                "latitude": 52.569987,
                "longitude": 13.151264
            },
            {
                "latitude": 52.570322,
                "longitude": 13.152177
            },
            {
                "latitude": 52.570338,
                "longitude": 13.152196
            },
            {
                "latitude": 52.570463,
                "longitude": 13.152387
            },
            {
                "latitude": 52.570717,
                "longitude": 13.152532
            },
            {
                "latitude": 52.570975,
                "longitude": 13.152679
            },
            {
                "latitude": 52.571599,
                "longitude": 13.152862
            },
            {
                "latitude": 52.572017,
                "longitude": 13.152885
            },
            {
                "latitude": 52.572484,
                "longitude": 13.152774
            },
            {
                "latitude": 52.572865,
                "longitude": 13.153138
            },
            {
                "latitude": 52.573053,
                "longitude": 13.153325
            },
            {
                "latitude": 52.573106,
                "longitude": 13.153379
            },
            {
                "latitude": 52.573156,
                "longitude": 13.153434
            },
            {
                "latitude": 52.573256,
                "longitude": 13.153544
            },
            {
                "latitude": 52.573478,
                "longitude": 13.153545
            },
            {
                "latitude": 52.573608,
                "longitude": 13.153537
            },
            {
                "latitude": 52.573739,
                "longitude": 13.153526
            },
            {
                "latitude": 52.5742,
                "longitude": 13.15349
            },
            {
                "latitude": 52.574396,
                "longitude": 13.153468
            },
            {
                "latitude": 52.574546,
                "longitude": 13.153462
            },
            {
                "latitude": 52.574781,
                "longitude": 13.153691
            },
            {
                "latitude": 52.57538,
                "longitude": 13.153496
            },
            {
                "latitude": 52.575771,
                "longitude": 13.15367
            },
            {
                "latitude": 52.576311,
                "longitude": 13.153579
            },
            {
                "latitude": 52.57678,
                "longitude": 13.15345
            },
            {
                "latitude": 52.57746,
                "longitude": 13.153596
            },
            {
                "latitude": 52.577907,
                "longitude": 13.15351
            },
            {
                "latitude": 52.578291,
                "longitude": 13.153203
            },
            {
                "latitude": 52.578945,
                "longitude": 13.153156
            },
            {
                "latitude": 52.579239,
                "longitude": 13.152916
            },
            {
                "latitude": 52.579263,
                "longitude": 13.152897
            },
            {
                "latitude": 52.579338,
                "longitude": 13.152848
            },
            {
                "latitude": 52.579876,
                "longitude": 13.152504
            },
            {
                "latitude": 52.580115,
                "longitude": 13.152351
            },
            {
                "latitude": 52.580158,
                "longitude": 13.152322
            },
            {
                "latitude": 52.580569,
                "longitude": 13.151932
            },
            {
                "latitude": 52.581106,
                "longitude": 13.151614
            },
            {
                "latitude": 52.581653,
                "longitude": 13.151307
            },
            {
                "latitude": 52.58204,
                "longitude": 13.151345
            },
            {
                "latitude": 52.582211,
                "longitude": 13.15124
            },
            {
                "latitude": 52.582594,
                "longitude": 13.15059
            },
            {
                "latitude": 52.582878,
                "longitude": 13.149883
            },
            {
                "latitude": 52.58336,
                "longitude": 13.14961
            },
            {
                "latitude": 52.582696,
                "longitude": 13.147122
            },
            {
                "latitude": 52.582364,
                "longitude": 13.145879
            },
            {
                "latitude": 52.582033,
                "longitude": 13.144635
            },
            {
                "latitude": 52.58157,
                "longitude": 13.143841
            },
            {
                "latitude": 52.581525,
                "longitude": 13.143008
            },
            {
                "latitude": 52.581341,
                "longitude": 13.142034
            },
            {
                "latitude": 52.581077,
                "longitude": 13.141078
            },
            {
                "latitude": 52.580943,
                "longitude": 13.140596
            },
            {
                "latitude": 52.580803,
                "longitude": 13.140051
            },
            {
                "latitude": 52.580585,
                "longitude": 13.139633
            },
            {
                "latitude": 52.580491,
                "longitude": 13.139405
            },
            {
                "latitude": 52.580389,
                "longitude": 13.139159
            },
            {
                "latitude": 52.58041,
                "longitude": 13.138911
            },
            {
                "latitude": 52.58053,
                "longitude": 13.137518
            },
            {
                "latitude": 52.58029,
                "longitude": 13.136756
            },
            {
                "latitude": 52.580241,
                "longitude": 13.136599
            },
            {
                "latitude": 52.580106,
                "longitude": 13.136034
            },
            {
                "latitude": 52.580013,
                "longitude": 13.135467
            },
            {
                "latitude": 52.580056,
                "longitude": 13.135404
            },
            {
                "latitude": 52.579968,
                "longitude": 13.134867
            },
            {
                "latitude": 52.579768,
                "longitude": 13.133651
            },
            {
                "latitude": 52.579597,
                "longitude": 13.132611
            },
            {
                "latitude": 52.579599,
                "longitude": 13.13257
            },
            {
                "latitude": 52.579607,
                "longitude": 13.132474
            },
            {
                "latitude": 52.579777,
                "longitude": 13.132072
            },
            {
                "latitude": 52.580229,
                "longitude": 13.131675
            },
            {
                "latitude": 52.580473,
                "longitude": 13.131551
            },
            {
                "latitude": 52.580921,
                "longitude": 13.131324
            },
            {
                "latitude": 52.58166,
                "longitude": 13.13108
            },
            {
                "latitude": 52.582215,
                "longitude": 13.1308
            },
            {
                "latitude": 52.582774,
                "longitude": 13.130503
            },
            {
                "latitude": 52.583039,
                "longitude": 13.13026
            },
            {
                "latitude": 52.583227,
                "longitude": 13.129892
            },
            {
                "latitude": 52.583274,
                "longitude": 13.129545
            },
            {
                "latitude": 52.583188,
                "longitude": 13.128901
            },
            {
                "latitude": 52.583136,
                "longitude": 13.128344
            },
            {
                "latitude": 52.583128,
                "longitude": 13.127962
            },
            {
                "latitude": 52.584651,
                "longitude": 13.128711
            },
            {
                "latitude": 52.585574,
                "longitude": 13.129167
            },
            {
                "latitude": 52.58593,
                "longitude": 13.129342
            },
            {
                "latitude": 52.586018,
                "longitude": 13.12843
            },
            {
                "latitude": 52.587305,
                "longitude": 13.128962
            },
            {
                "latitude": 52.587198,
                "longitude": 13.12957
            },
            {
                "latitude": 52.587086,
                "longitude": 13.130206
            },
            {
                "latitude": 52.586932,
                "longitude": 13.131075
            },
            {
                "latitude": 52.586912,
                "longitude": 13.13139
            },
            {
                "latitude": 52.586923,
                "longitude": 13.132667
            },
            {
                "latitude": 52.587368,
                "longitude": 13.13548
            },
            {
                "latitude": 52.587426,
                "longitude": 13.135714
            },
            {
                "latitude": 52.587545,
                "longitude": 13.135947
            },
            {
                "latitude": 52.587854,
                "longitude": 13.136468
            },
            {
                "latitude": 52.588705,
                "longitude": 13.137905
            },
            {
                "latitude": 52.588869,
                "longitude": 13.138455
            },
            {
                "latitude": 52.589055,
                "longitude": 13.139346
            },
            {
                "latitude": 52.589123,
                "longitude": 13.139888
            },
            {
                "latitude": 52.589335,
                "longitude": 13.141723
            },
            {
                "latitude": 52.589397,
                "longitude": 13.142074
            },
            {
                "latitude": 52.589658,
                "longitude": 13.143338
            },
            {
                "latitude": 52.589706,
                "longitude": 13.143503
            },
            {
                "latitude": 52.589799,
                "longitude": 13.143727
            },
            {
                "latitude": 52.589845,
                "longitude": 13.143842
            },
            {
                "latitude": 52.589985,
                "longitude": 13.144207
            },
            {
                "latitude": 52.590191,
                "longitude": 13.144751
            },
            {
                "latitude": 52.59032,
                "longitude": 13.14509
            },
            {
                "latitude": 52.590457,
                "longitude": 13.145459
            },
            {
                "latitude": 52.590726,
                "longitude": 13.146204
            },
            {
                "latitude": 52.591773,
                "longitude": 13.149098
            },
            {
                "latitude": 52.591874,
                "longitude": 13.149281
            },
            {
                "latitude": 52.592504,
                "longitude": 13.150109
            },
            {
                "latitude": 52.59289,
                "longitude": 13.150614
            },
            {
                "latitude": 52.593608,
                "longitude": 13.151556
            },
            {
                "latitude": 52.593713,
                "longitude": 13.151692
            },
            {
                "latitude": 52.594152,
                "longitude": 13.152228
            },
            {
                "latitude": 52.594982,
                "longitude": 13.15311
            },
            {
                "latitude": 52.595457,
                "longitude": 13.153615
            },
            {
                "latitude": 52.595714,
                "longitude": 13.153889
            },
            {
                "latitude": 52.595847,
                "longitude": 13.154107
            },
            {
                "latitude": 52.596729,
                "longitude": 13.155566
            },
            {
                "latitude": 52.597627,
                "longitude": 13.157056
            },
            {
                "latitude": 52.597936,
                "longitude": 13.159048
            },
            {
                "latitude": 52.598,
                "longitude": 13.159458
            },
            {
                "latitude": 52.59803,
                "longitude": 13.159656
            },
            {
                "latitude": 52.598129,
                "longitude": 13.160291
            },
            {
                "latitude": 52.598256,
                "longitude": 13.161119
            },
            {
                "latitude": 52.598294,
                "longitude": 13.161361
            },
            {
                "latitude": 52.598645,
                "longitude": 13.163629
            },
            {
                "latitude": 52.59876,
                "longitude": 13.164375
            },
            {
                "latitude": 52.598797,
                "longitude": 13.164529
            },
            {
                "latitude": 52.597904,
                "longitude": 13.166332
            },
            {
                "latitude": 52.597012,
                "longitude": 13.167896
            },
            {
                "latitude": 52.597002,
                "longitude": 13.168186
            },
            {
                "latitude": 52.596941,
                "longitude": 13.168606
            },
            {
                "latitude": 52.596858,
                "longitude": 13.169381
            },
            {
                "latitude": 52.596827,
                "longitude": 13.169704
            },
            {
                "latitude": 52.596789,
                "longitude": 13.170075
            },
            {
                "latitude": 52.596615,
                "longitude": 13.170646
            },
            {
                "latitude": 52.596544,
                "longitude": 13.170927
            },
            {
                "latitude": 52.596291,
                "longitude": 13.171972
            },
            {
                "latitude": 52.596039,
                "longitude": 13.172518
            },
            {
                "latitude": 52.595753,
                "longitude": 13.172945
            },
            {
                "latitude": 52.595478,
                "longitude": 13.173331
            },
            {
                "latitude": 52.59533,
                "longitude": 13.173667
            },
            {
                "latitude": 52.595186,
                "longitude": 13.174373
            },
            {
                "latitude": 52.595109,
                "longitude": 13.174729
            },
            {
                "latitude": 52.59506,
                "longitude": 13.175418
            },
            {
                "latitude": 52.595042,
                "longitude": 13.175631
            },
            {
                "latitude": 52.594992,
                "longitude": 13.176338
            },
            {
                "latitude": 52.594922,
                "longitude": 13.176857
            },
            {
                "latitude": 52.594917,
                "longitude": 13.177818
            },
            {
                "latitude": 52.594882,
                "longitude": 13.178339
            },
            {
                "latitude": 52.594626,
                "longitude": 13.179262
            },
            {
                "latitude": 52.594539,
                "longitude": 13.179572
            },
            {
                "latitude": 52.594383,
                "longitude": 13.180038
            },
            {
                "latitude": 52.594337,
                "longitude": 13.18018
            },
            {
                "latitude": 52.594292,
                "longitude": 13.180324
            },
            {
                "latitude": 52.594178,
                "longitude": 13.180712
            },
            {
                "latitude": 52.594084,
                "longitude": 13.18103
            },
            {
                "latitude": 52.594029,
                "longitude": 13.181216
            },
            {
                "latitude": 52.593892,
                "longitude": 13.181921
            },
            {
                "latitude": 52.593842,
                "longitude": 13.182473
            },
            {
                "latitude": 52.593824,
                "longitude": 13.182663
            },
            {
                "latitude": 52.593694,
                "longitude": 13.18342
            },
            {
                "latitude": 52.593379,
                "longitude": 13.184475
            },
            {
                "latitude": 52.593209,
                "longitude": 13.184718
            },
            {
                "latitude": 52.59313,
                "longitude": 13.18484
            },
            {
                "latitude": 52.592893,
                "longitude": 13.185235
            },
            {
                "latitude": 52.592554,
                "longitude": 13.185628
            },
            {
                "latitude": 52.59211,
                "longitude": 13.186708
            },
            {
                "latitude": 52.59187,
                "longitude": 13.1875
            },
            {
                "latitude": 52.591725,
                "longitude": 13.187955
            },
            {
                "latitude": 52.591526,
                "longitude": 13.188655
            },
            {
                "latitude": 52.5914,
                "longitude": 13.189119
            },
            {
                "latitude": 52.591012,
                "longitude": 13.189863
            },
            {
                "latitude": 52.590783,
                "longitude": 13.190303
            },
            {
                "latitude": 52.590631,
                "longitude": 13.190607
            },
            {
                "latitude": 52.590601,
                "longitude": 13.190667
            },
            {
                "latitude": 52.590576,
                "longitude": 13.190709
            },
            {
                "latitude": 52.590475,
                "longitude": 13.190861
            },
            {
                "latitude": 52.590316,
                "longitude": 13.191466
            },
            {
                "latitude": 52.590193,
                "longitude": 13.191735
            },
            {
                "latitude": 52.590084,
                "longitude": 13.1924
            },
            {
                "latitude": 52.590008,
                "longitude": 13.192825
            },
            {
                "latitude": 52.589987,
                "longitude": 13.192944
            },
            {
                "latitude": 52.589924,
                "longitude": 13.193256
            },
            {
                "latitude": 52.589897,
                "longitude": 13.193392
            },
            {
                "latitude": 52.589831,
                "longitude": 13.193759
            },
            {
                "latitude": 52.58979,
                "longitude": 13.194221
            },
            {
                "latitude": 52.589673,
                "longitude": 13.195071
            },
            {
                "latitude": 52.589661,
                "longitude": 13.195207
            },
            {
                "latitude": 52.589621,
                "longitude": 13.195647
            },
            {
                "latitude": 52.589608,
                "longitude": 13.195799
            },
            {
                "latitude": 52.589576,
                "longitude": 13.196099
            },
            {
                "latitude": 52.58952,
                "longitude": 13.196633
            },
            {
                "latitude": 52.589309,
                "longitude": 13.197473
            },
            {
                "latitude": 52.589242,
                "longitude": 13.197858
            },
            {
                "latitude": 52.589009,
                "longitude": 13.198481
            },
            {
                "latitude": 52.588938,
                "longitude": 13.199142
            },
            {
                "latitude": 52.588893,
                "longitude": 13.199467
            },
            {
                "latitude": 52.58877,
                "longitude": 13.200348
            },
            {
                "latitude": 52.58865,
                "longitude": 13.200693
            },
            {
                "latitude": 52.588424,
                "longitude": 13.201328
            },
            {
                "latitude": 52.588355,
                "longitude": 13.201516
            },
            {
                "latitude": 52.58817,
                "longitude": 13.201922
            },
            {
                "latitude": 52.587984,
                "longitude": 13.202328
            },
            {
                "latitude": 52.587875,
                "longitude": 13.202569
            },
            {
                "latitude": 52.587852,
                "longitude": 13.202631
            },
            {
                "latitude": 52.587562,
                "longitude": 13.203509
            },
            {
                "latitude": 52.587321,
                "longitude": 13.204199
            },
            {
                "latitude": 52.587154,
                "longitude": 13.204674
            },
            {
                "latitude": 52.587049,
                "longitude": 13.204941
            },
            {
                "latitude": 52.587003,
                "longitude": 13.205053
            },
            {
                "latitude": 52.586854,
                "longitude": 13.205374
            },
            {
                "latitude": 52.5866,
                "longitude": 13.206709
            },
            {
                "latitude": 52.587488,
                "longitude": 13.207022
            },
            {
                "latitude": 52.588376,
                "longitude": 13.207338
            },
            {
                "latitude": 52.588228,
                "longitude": 13.211235
            },
            {
                "latitude": 52.587478,
                "longitude": 13.217395
            },
            {
                "latitude": 52.589051,
                "longitude": 13.21817
            },
            {
                "latitude": 52.590472,
                "longitude": 13.218871
            },
            {
                "latitude": 52.591399,
                "longitude": 13.219249
            },
            {
                "latitude": 52.592368,
                "longitude": 13.218856
            },
            {
                "latitude": 52.59319,
                "longitude": 13.218118
            },
            {
                "latitude": 52.594958,
                "longitude": 13.215317
            },
            {
                "latitude": 52.59551,
                "longitude": 13.214125
            },
            {
                "latitude": 52.596818,
                "longitude": 13.211304
            },
            {
                "latitude": 52.598992,
                "longitude": 13.208202
            },
            {
                "latitude": 52.599869,
                "longitude": 13.20724
            },
            {
                "latitude": 52.60091,
                "longitude": 13.206312
            },
            {
                "latitude": 52.601427,
                "longitude": 13.2058
            },
            {
                "latitude": 52.602068,
                "longitude": 13.205039
            },
            {
                "latitude": 52.603139,
                "longitude": 13.203676
            },
            {
                "latitude": 52.60395,
                "longitude": 13.202649
            },
            {
                "latitude": 52.604246,
                "longitude": 13.202325
            },
            {
                "latitude": 52.604927,
                "longitude": 13.201915
            },
            {
                "latitude": 52.605476,
                "longitude": 13.201703
            },
            {
                "latitude": 52.606147,
                "longitude": 13.201618
            },
            {
                "latitude": 52.60655,
                "longitude": 13.201622
            },
            {
                "latitude": 52.606883,
                "longitude": 13.201737
            },
            {
                "latitude": 52.607048,
                "longitude": 13.201848
            },
            {
                "latitude": 52.607156,
                "longitude": 13.201955
            },
            {
                "latitude": 52.607288,
                "longitude": 13.202133
            },
            {
                "latitude": 52.607402,
                "longitude": 13.202336
            },
            {
                "latitude": 52.607527,
                "longitude": 13.202649
            },
            {
                "latitude": 52.607629,
                "longitude": 13.20308
            },
            {
                "latitude": 52.607733,
                "longitude": 13.203502
            },
            {
                "latitude": 52.607918,
                "longitude": 13.204257
            },
            {
                "latitude": 52.608139,
                "longitude": 13.205024
            },
            {
                "latitude": 52.608435,
                "longitude": 13.205758
            },
            {
                "latitude": 52.608551,
                "longitude": 13.206036
            },
            {
                "latitude": 52.60881,
                "longitude": 13.206508
            },
            {
                "latitude": 52.609137,
                "longitude": 13.206881
            },
            {
                "latitude": 52.609364,
                "longitude": 13.207082
            },
            {
                "latitude": 52.609738,
                "longitude": 13.207402
            },
            {
                "latitude": 52.610219,
                "longitude": 13.207819
            },
            {
                "latitude": 52.611206,
                "longitude": 13.208676
            },
            {
                "latitude": 52.611824,
                "longitude": 13.209212
            },
            {
                "latitude": 52.612257,
                "longitude": 13.20959
            },
            {
                "latitude": 52.61489,
                "longitude": 13.211559
            },
            {
                "latitude": 52.617225,
                "longitude": 13.213301
            },
            {
                "latitude": 52.617614,
                "longitude": 13.213599
            },
            {
                "latitude": 52.619262,
                "longitude": 13.214818
            },
            {
                "latitude": 52.61974,
                "longitude": 13.215847
            },
            {
                "latitude": 52.620164,
                "longitude": 13.216761
            },
            {
                "latitude": 52.621886,
                "longitude": 13.217875
            },
            {
                "latitude": 52.622343,
                "longitude": 13.218172
            },
            {
                "latitude": 52.624439,
                "longitude": 13.219757
            },
            {
                "latitude": 52.625277,
                "longitude": 13.220068
            },
            {
                "latitude": 52.626115,
                "longitude": 13.220254
            },
            {
                "latitude": 52.626924,
                "longitude": 13.220297
            },
            {
                "latitude": 52.627582,
                "longitude": 13.220589
            },
            {
                "latitude": 52.627807,
                "longitude": 13.220689
            },
            {
                "latitude": 52.628,
                "longitude": 13.220591
            },
            {
                "latitude": 52.62811,
                "longitude": 13.220542
            },
            {
                "latitude": 52.628156,
                "longitude": 13.220531
            },
            {
                "latitude": 52.628319,
                "longitude": 13.220541
            },
            {
                "latitude": 52.628259,
                "longitude": 13.221802
            },
            {
                "latitude": 52.62823,
                "longitude": 13.222409
            },
            {
                "latitude": 52.6282,
                "longitude": 13.223003
            },
            {
                "latitude": 52.628416,
                "longitude": 13.224243
            },
            {
                "latitude": 52.628205,
                "longitude": 13.22525
            },
            {
                "latitude": 52.628205,
                "longitude": 13.225287
            },
            {
                "latitude": 52.628412,
                "longitude": 13.225122
            },
            {
                "latitude": 52.628241,
                "longitude": 13.225639
            },
            {
                "latitude": 52.628266,
                "longitude": 13.225877
            },
            {
                "latitude": 52.628136,
                "longitude": 13.225876
            },
            {
                "latitude": 52.627979,
                "longitude": 13.225916
            },
            {
                "latitude": 52.627858,
                "longitude": 13.225923
            },
            {
                "latitude": 52.627822,
                "longitude": 13.22647
            },
            {
                "latitude": 52.627642,
                "longitude": 13.227242
            },
            {
                "latitude": 52.627545,
                "longitude": 13.228098
            },
            {
                "latitude": 52.627484,
                "longitude": 13.22902
            },
            {
                "latitude": 52.627443,
                "longitude": 13.229805
            },
            {
                "latitude": 52.62739,
                "longitude": 13.230385
            },
            {
                "latitude": 52.627425,
                "longitude": 13.230881
            },
            {
                "latitude": 52.627448,
                "longitude": 13.231317
            },
            {
                "latitude": 52.62749,
                "longitude": 13.232145
            },
            {
                "latitude": 52.627513,
                "longitude": 13.232723
            },
            {
                "latitude": 52.627568,
                "longitude": 13.233399
            },
            {
                "latitude": 52.62766,
                "longitude": 13.234296
            },
            {
                "latitude": 52.627801,
                "longitude": 13.235783
            },
            {
                "latitude": 52.627793,
                "longitude": 13.23608
            },
            {
                "latitude": 52.62779,
                "longitude": 13.237095
            },
            {
                "latitude": 52.627789,
                "longitude": 13.23758
            },
            {
                "latitude": 52.627811,
                "longitude": 13.23799
            },
            {
                "latitude": 52.627799,
                "longitude": 13.238657
            },
            {
                "latitude": 52.627829,
                "longitude": 13.239693
            },
            {
                "latitude": 52.627886,
                "longitude": 13.240301
            },
            {
                "latitude": 52.628045,
                "longitude": 13.240936
            },
            {
                "latitude": 52.628082,
                "longitude": 13.241088
            },
            {
                "latitude": 52.628105,
                "longitude": 13.241195
            },
            {
                "latitude": 52.628156,
                "longitude": 13.24145
            },
            {
                "latitude": 52.628217,
                "longitude": 13.24174
            },
            {
                "latitude": 52.628292,
                "longitude": 13.242088
            },
            {
                "latitude": 52.628297,
                "longitude": 13.24243
            },
            {
                "latitude": 52.6282,
                "longitude": 13.243183
            },
            {
                "latitude": 52.628192,
                "longitude": 13.243301
            },
            {
                "latitude": 52.627861,
                "longitude": 13.244331
            },
            {
                "latitude": 52.627573,
                "longitude": 13.244997
            },
            {
                "latitude": 52.627355,
                "longitude": 13.245725
            },
            {
                "latitude": 52.627286,
                "longitude": 13.246067
            },
            {
                "latitude": 52.627277,
                "longitude": 13.246404
            },
            {
                "latitude": 52.627287,
                "longitude": 13.247102
            },
            {
                "latitude": 52.627325,
                "longitude": 13.247659
            },
            {
                "latitude": 52.627297,
                "longitude": 13.247996
            },
            {
                "latitude": 52.627383,
                "longitude": 13.248474
            },
            {
                "latitude": 52.627478,
                "longitude": 13.249138
            },
            {
                "latitude": 52.627362,
                "longitude": 13.2506
            },
            {
                "latitude": 52.627308,
                "longitude": 13.251732
            },
            {
                "latitude": 52.627314,
                "longitude": 13.252493
            },
            {
                "latitude": 52.627343,
                "longitude": 13.253239
            },
            {
                "latitude": 52.627465,
                "longitude": 13.254209
            },
            {
                "latitude": 52.627471,
                "longitude": 13.254916
            },
            {
                "latitude": 52.627502,
                "longitude": 13.25567
            },
            {
                "latitude": 52.627573,
                "longitude": 13.256619
            },
            {
                "latitude": 52.627667,
                "longitude": 13.25701
            },
            {
                "latitude": 52.627699,
                "longitude": 13.257944
            },
            {
                "latitude": 52.627709,
                "longitude": 13.258257
            },
            {
                "latitude": 52.627708,
                "longitude": 13.259119
            },
            {
                "latitude": 52.62771,
                "longitude": 13.259625
            },
            {
                "latitude": 52.627745,
                "longitude": 13.260305
            },
            {
                "latitude": 52.627623,
                "longitude": 13.261034
            },
            {
                "latitude": 52.627525,
                "longitude": 13.261687
            },
            {
                "latitude": 52.627322,
                "longitude": 13.262381
            },
            {
                "latitude": 52.62718,
                "longitude": 13.263435
            },
            {
                "latitude": 52.626914,
                "longitude": 13.264129
            },
            {
                "latitude": 52.626865,
                "longitude": 13.264234
            },
            {
                "latitude": 52.62802,
                "longitude": 13.264379
            },
            {
                "latitude": 52.628177,
                "longitude": 13.264399
            },
            {
                "latitude": 52.628425,
                "longitude": 13.26443
            },
            {
                "latitude": 52.629284,
                "longitude": 13.26454
            },
            {
                "latitude": 52.629696,
                "longitude": 13.264591
            },
            {
                "latitude": 52.630271,
                "longitude": 13.264665
            },
            {
                "latitude": 52.630907,
                "longitude": 13.264746
            },
            {
                "latitude": 52.631545,
                "longitude": 13.264827
            },
            {
                "latitude": 52.632153,
                "longitude": 13.264903
            },
            {
                "latitude": 52.632396,
                "longitude": 13.264932
            },
            {
                "latitude": 52.632559,
                "longitude": 13.264952
            },
            {
                "latitude": 52.633129,
                "longitude": 13.265024
            },
            {
                "latitude": 52.633638,
                "longitude": 13.265088
            },
            {
                "latitude": 52.634536,
                "longitude": 13.265201
            },
            {
                "latitude": 52.635161,
                "longitude": 13.264977
            },
            {
                "latitude": 52.635978,
                "longitude": 13.264683
            },
            {
                "latitude": 52.636308,
                "longitude": 13.264474
            },
            {
                "latitude": 52.636743,
                "longitude": 13.264194
            },
            {
                "latitude": 52.637152,
                "longitude": 13.263931
            },
            {
                "latitude": 52.637395,
                "longitude": 13.263776
            },
            {
                "latitude": 52.637772,
                "longitude": 13.263398
            },
            {
                "latitude": 52.63797,
                "longitude": 13.263243
            },
            {
                "latitude": 52.638357,
                "longitude": 13.262913
            },
            {
                "latitude": 52.638651,
                "longitude": 13.262655
            },
            {
                "latitude": 52.639062,
                "longitude": 13.262408
            },
            {
                "latitude": 52.639349,
                "longitude": 13.262348
            },
            {
                "latitude": 52.639937,
                "longitude": 13.262227
            },
            {
                "latitude": 52.63995,
                "longitude": 13.262352
            },
            {
                "latitude": 52.640354,
                "longitude": 13.262241
            },
            {
                "latitude": 52.640687,
                "longitude": 13.26215
            },
            {
                "latitude": 52.640614,
                "longitude": 13.262669
            },
            {
                "latitude": 52.640374,
                "longitude": 13.264389
            },
            {
                "latitude": 52.64012,
                "longitude": 13.266214
            },
            {
                "latitude": 52.640082,
                "longitude": 13.26653
            },
            {
                "latitude": 52.639796,
                "longitude": 13.268916
            },
            {
                "latitude": 52.639714,
                "longitude": 13.269597
            },
            {
                "latitude": 52.639869,
                "longitude": 13.271974
            },
            {
                "latitude": 52.640273,
                "longitude": 13.274246
            },
            {
                "latitude": 52.640208,
                "longitude": 13.276461
            },
            {
                "latitude": 52.640278,
                "longitude": 13.276844
            },
            {
                "latitude": 52.640509,
                "longitude": 13.278445
            },
            {
                "latitude": 52.640853,
                "longitude": 13.280791
            },
            {
                "latitude": 52.640925,
                "longitude": 13.2815
            },
            {
                "latitude": 52.641023,
                "longitude": 13.28246
            },
            {
                "latitude": 52.64104,
                "longitude": 13.28331
            },
            {
                "latitude": 52.641119,
                "longitude": 13.283832
            },
            {
                "latitude": 52.641637,
                "longitude": 13.283848
            },
            {
                "latitude": 52.642052,
                "longitude": 13.283888
            },
            {
                "latitude": 52.642561,
                "longitude": 13.283968
            },
            {
                "latitude": 52.642801,
                "longitude": 13.283998
            },
            {
                "latitude": 52.64322,
                "longitude": 13.284051
            },
            {
                "latitude": 52.644356,
                "longitude": 13.284159
            },
            {
                "latitude": 52.64483,
                "longitude": 13.284238
            },
            {
                "latitude": 52.645359,
                "longitude": 13.284295
            },
            {
                "latitude": 52.645763,
                "longitude": 13.284344
            },
            {
                "latitude": 52.646362,
                "longitude": 13.284433
            },
            {
                "latitude": 52.646593,
                "longitude": 13.284469
            },
            {
                "latitude": 52.647462,
                "longitude": 13.284517
            },
            {
                "latitude": 52.647953,
                "longitude": 13.284564
            },
            {
                "latitude": 52.648451,
                "longitude": 13.284238
            },
            {
                "latitude": 52.64829,
                "longitude": 13.284501
            },
            {
                "latitude": 52.648345,
                "longitude": 13.284603
            },
            {
                "latitude": 52.648862,
                "longitude": 13.284662
            },
            {
                "latitude": 52.650179,
                "longitude": 13.284879
            },
            {
                "latitude": 52.651098,
                "longitude": 13.285034
            },
            {
                "latitude": 52.652167,
                "longitude": 13.285094
            },
            {
                "latitude": 52.652626,
                "longitude": 13.285132
            },
            {
                "latitude": 52.652753,
                "longitude": 13.281905
            },
            {
                "latitude": 52.654426,
                "longitude": 13.282088
            },
            {
                "latitude": 52.654881,
                "longitude": 13.282136
            },
            {
                "latitude": 52.656083,
                "longitude": 13.282264
            },
            {
                "latitude": 52.657089,
                "longitude": 13.28236
            },
            {
                "latitude": 52.660528,
                "longitude": 13.282744
            },
            {
                "latitude": 52.660741,
                "longitude": 13.282768
            },
            {
                "latitude": 52.660584,
                "longitude": 13.283312
            },
            {
                "latitude": 52.660488,
                "longitude": 13.283882
            },
            {
                "latitude": 52.660465,
                "longitude": 13.284317
            },
            {
                "latitude": 52.660428,
                "longitude": 13.284661
            },
            {
                "latitude": 52.660335,
                "longitude": 13.285437
            },
            {
                "latitude": 52.660264,
                "longitude": 13.28575
            },
            {
                "latitude": 52.660172,
                "longitude": 13.286153
            },
            {
                "latitude": 52.660068,
                "longitude": 13.286607
            },
            {
                "latitude": 52.659942,
                "longitude": 13.287165
            },
            {
                "latitude": 52.659953,
                "longitude": 13.287667
            },
            {
                "latitude": 52.659842,
                "longitude": 13.287726
            },
            {
                "latitude": 52.659952,
                "longitude": 13.288208
            },
            {
                "latitude": 52.659974,
                "longitude": 13.288369
            },
            {
                "latitude": 52.659965,
                "longitude": 13.289083
            },
            {
                "latitude": 52.659398,
                "longitude": 13.293711
            },
            {
                "latitude": 52.659346,
                "longitude": 13.294484
            },
            {
                "latitude": 52.65933,
                "longitude": 13.2949
            },
            {
                "latitude": 52.65932,
                "longitude": 13.295148
            },
            {
                "latitude": 52.659303,
                "longitude": 13.295522
            },
            {
                "latitude": 52.659301,
                "longitude": 13.296235
            },
            {
                "latitude": 52.659299,
                "longitude": 13.297088
            },
            {
                "latitude": 52.659303,
                "longitude": 13.298554
            },
            {
                "latitude": 52.659279,
                "longitude": 13.299304
            },
            {
                "latitude": 52.659279,
                "longitude": 13.299882
            },
            {
                "latitude": 52.65928,
                "longitude": 13.300023
            },
            {
                "latitude": 52.659294,
                "longitude": 13.300579
            },
            {
                "latitude": 52.659234,
                "longitude": 13.301444
            },
            {
                "latitude": 52.659211,
                "longitude": 13.302168
            },
            {
                "latitude": 52.659206,
                "longitude": 13.302533
            },
            {
                "latitude": 52.659257,
                "longitude": 13.302854
            },
            {
                "latitude": 52.659296,
                "longitude": 13.303182
            },
            {
                "latitude": 52.659324,
                "longitude": 13.303434
            },
            {
                "latitude": 52.659366,
                "longitude": 13.30385
            },
            {
                "latitude": 52.65939,
                "longitude": 13.304077
            },
            {
                "latitude": 52.659446,
                "longitude": 13.30486
            },
            {
                "latitude": 52.659508,
                "longitude": 13.305654
            },
            {
                "latitude": 52.65962,
                "longitude": 13.307118
            },
            {
                "latitude": 52.659279,
                "longitude": 13.307361
            },
            {
                "latitude": 52.65893,
                "longitude": 13.307671
            },
            {
                "latitude": 52.658819,
                "longitude": 13.307861
            },
            {
                "latitude": 52.658359,
                "longitude": 13.308667
            },
            {
                "latitude": 52.658218,
                "longitude": 13.308837
            },
            {
                "latitude": 52.658002,
                "longitude": 13.308642
            },
            {
                "latitude": 52.657914,
                "longitude": 13.308877
            },
            {
                "latitude": 52.657884,
                "longitude": 13.308939
            },
            {
                "latitude": 52.657818,
                "longitude": 13.309071
            },
            {
                "latitude": 52.657768,
                "longitude": 13.309156
            },
            {
                "latitude": 52.657718,
                "longitude": 13.309239
            },
            {
                "latitude": 52.657665,
                "longitude": 13.30931
            },
            {
                "latitude": 52.657607,
                "longitude": 13.309383
            },
            {
                "latitude": 52.657367,
                "longitude": 13.309673
            },
            {
                "latitude": 52.657447,
                "longitude": 13.309875
            },
            {
                "latitude": 52.657463,
                "longitude": 13.309944
            },
            {
                "latitude": 52.657482,
                "longitude": 13.309992
            },
            {
                "latitude": 52.657395,
                "longitude": 13.3101
            },
            {
                "latitude": 52.65737,
                "longitude": 13.310008
            },
            {
                "latitude": 52.657011,
                "longitude": 13.309118
            },
            {
                "latitude": 52.65674,
                "longitude": 13.30845
            },
            {
                "latitude": 52.656512,
                "longitude": 13.307879
            },
            {
                "latitude": 52.656023,
                "longitude": 13.306673
            },
            {
                "latitude": 52.655405,
                "longitude": 13.305145
            },
            {
                "latitude": 52.655388,
                "longitude": 13.305093
            },
            {
                "latitude": 52.654967,
                "longitude": 13.304054
            },
            {
                "latitude": 52.654301,
                "longitude": 13.302404
            },
            {
                "latitude": 52.653505,
                "longitude": 13.300432
            },
            {
                "latitude": 52.652552,
                "longitude": 13.301215
            },
            {
                "latitude": 52.651625,
                "longitude": 13.301978
            },
            {
                "latitude": 52.650635,
                "longitude": 13.302795
            },
            {
                "latitude": 52.649528,
                "longitude": 13.303705
            },
            {
                "latitude": 52.648651,
                "longitude": 13.304428
            },
            {
                "latitude": 52.647619,
                "longitude": 13.305276
            },
            {
                "latitude": 52.647019,
                "longitude": 13.305776
            },
            {
                "latitude": 52.646008,
                "longitude": 13.306613
            },
            {
                "latitude": 52.645353,
                "longitude": 13.307154
            },
            {
                "latitude": 52.644781,
                "longitude": 13.30763
            },
            {
                "latitude": 52.644318,
                "longitude": 13.308013
            },
            {
                "latitude": 52.643815,
                "longitude": 13.308431
            },
            {
                "latitude": 52.643888,
                "longitude": 13.308877
            },
            {
                "latitude": 52.643947,
                "longitude": 13.309198
            },
            {
                "latitude": 52.643859,
                "longitude": 13.309222
            },
            {
                "latitude": 52.642726,
                "longitude": 13.309406
            },
            {
                "latitude": 52.642675,
                "longitude": 13.309032
            },
            {
                "latitude": 52.641986,
                "longitude": 13.309181
            },
            {
                "latitude": 52.641937,
                "longitude": 13.30887
            },
            {
                "latitude": 52.641457,
                "longitude": 13.308943
            },
            {
                "latitude": 52.641161,
                "longitude": 13.308607
            },
            {
                "latitude": 52.640772,
                "longitude": 13.308157
            },
            {
                "latitude": 52.640239,
                "longitude": 13.308233
            },
            {
                "latitude": 52.640097,
                "longitude": 13.307944
            },
            {
                "latitude": 52.640103,
                "longitude": 13.307621
            },
            {
                "latitude": 52.640107,
                "longitude": 13.307272
            },
            {
                "latitude": 52.639689,
                "longitude": 13.307305
            },
            {
                "latitude": 52.639607,
                "longitude": 13.306273
            },
            {
                "latitude": 52.638688,
                "longitude": 13.306811
            },
            {
                "latitude": 52.638117,
                "longitude": 13.306926
            },
            {
                "latitude": 52.637777,
                "longitude": 13.307068
            },
            {
                "latitude": 52.637549,
                "longitude": 13.307062
            },
            {
                "latitude": 52.637355,
                "longitude": 13.305785
            },
            {
                "latitude": 52.636999,
                "longitude": 13.305956
            },
            {
                "latitude": 52.636736,
                "longitude": 13.306085
            },
            {
                "latitude": 52.636471,
                "longitude": 13.306198
            },
            {
                "latitude": 52.636218,
                "longitude": 13.306407
            },
            {
                "latitude": 52.635966,
                "longitude": 13.306618
            },
            {
                "latitude": 52.635696,
                "longitude": 13.306844
            },
            {
                "latitude": 52.635427,
                "longitude": 13.307077
            },
            {
                "latitude": 52.635294,
                "longitude": 13.307195
            },
            {
                "latitude": 52.635164,
                "longitude": 13.307308
            },
            {
                "latitude": 52.634896,
                "longitude": 13.307528
            },
            {
                "latitude": 52.63478,
                "longitude": 13.307627
            },
            {
                "latitude": 52.634662,
                "longitude": 13.307732
            },
            {
                "latitude": 52.634427,
                "longitude": 13.307933
            },
            {
                "latitude": 52.634124,
                "longitude": 13.30818
            },
            {
                "latitude": 52.633957,
                "longitude": 13.308317
            },
            {
                "latitude": 52.633871,
                "longitude": 13.308377
            },
            {
                "latitude": 52.633584,
                "longitude": 13.308574
            },
            {
                "latitude": 52.63347,
                "longitude": 13.308685
            },
            {
                "latitude": 52.633368,
                "longitude": 13.308785
            },
            {
                "latitude": 52.633305,
                "longitude": 13.308864
            },
            {
                "latitude": 52.633204,
                "longitude": 13.308983
            },
            {
                "latitude": 52.632801,
                "longitude": 13.309338
            },
            {
                "latitude": 52.63216,
                "longitude": 13.309719
            },
            {
                "latitude": 52.631994,
                "longitude": 13.309776
            },
            {
                "latitude": 52.631673,
                "longitude": 13.309813
            },
            {
                "latitude": 52.631576,
                "longitude": 13.309822
            },
            {
                "latitude": 52.631285,
                "longitude": 13.309967
            },
            {
                "latitude": 52.631143,
                "longitude": 13.310034
            },
            {
                "latitude": 52.631007,
                "longitude": 13.310072
            },
            {
                "latitude": 52.630619,
                "longitude": 13.310187
            },
            {
                "latitude": 52.630606,
                "longitude": 13.309776
            },
            {
                "latitude": 52.630096,
                "longitude": 13.309685
            },
            {
                "latitude": 52.630008,
                "longitude": 13.310276
            },
            {
                "latitude": 52.629674,
                "longitude": 13.309999
            },
            {
                "latitude": 52.629473,
                "longitude": 13.309697
            },
            {
                "latitude": 52.629151,
                "longitude": 13.308876
            },
            {
                "latitude": 52.629024,
                "longitude": 13.308189
            },
            {
                "latitude": 52.628959,
                "longitude": 13.307847
            },
            {
                "latitude": 52.628825,
                "longitude": 13.307093
            },
            {
                "latitude": 52.628728,
                "longitude": 13.306413
            },
            {
                "latitude": 52.628571,
                "longitude": 13.305863
            },
            {
                "latitude": 52.628313,
                "longitude": 13.305239
            },
            {
                "latitude": 52.628175,
                "longitude": 13.30483
            },
            {
                "latitude": 52.627999,
                "longitude": 13.303961
            },
            {
                "latitude": 52.627771,
                "longitude": 13.303045
            },
            {
                "latitude": 52.627553,
                "longitude": 13.302545
            },
            {
                "latitude": 52.627191,
                "longitude": 13.30261
            },
            {
                "latitude": 52.627519,
                "longitude": 13.304923
            },
            {
                "latitude": 52.627593,
                "longitude": 13.305366
            },
            {
                "latitude": 52.627626,
                "longitude": 13.305681
            },
            {
                "latitude": 52.627662,
                "longitude": 13.306203
            },
            {
                "latitude": 52.62775,
                "longitude": 13.307211
            },
            {
                "latitude": 52.627952,
                "longitude": 13.308501
            },
            {
                "latitude": 52.62798,
                "longitude": 13.309111
            },
            {
                "latitude": 52.627996,
                "longitude": 13.309422
            },
            {
                "latitude": 52.628016,
                "longitude": 13.309732
            },
            {
                "latitude": 52.628061,
                "longitude": 13.310372
            },
            {
                "latitude": 52.628076,
                "longitude": 13.310564
            },
            {
                "latitude": 52.628118,
                "longitude": 13.311008
            },
            {
                "latitude": 52.628124,
                "longitude": 13.311173
            },
            {
                "latitude": 52.628129,
                "longitude": 13.311332
            },
            {
                "latitude": 52.628177,
                "longitude": 13.311996
            },
            {
                "latitude": 52.628201,
                "longitude": 13.312338
            },
            {
                "latitude": 52.628186,
                "longitude": 13.312986
            },
            {
                "latitude": 52.62812,
                "longitude": 13.313371
            },
            {
                "latitude": 52.628,
                "longitude": 13.313819
            },
            {
                "latitude": 52.627906,
                "longitude": 13.314172
            },
            {
                "latitude": 52.627635,
                "longitude": 13.314987
            },
            {
                "latitude": 52.627489,
                "longitude": 13.315709
            },
            {
                "latitude": 52.627438,
                "longitude": 13.315957
            },
            {
                "latitude": 52.627327,
                "longitude": 13.316474
            },
            {
                "latitude": 52.627201,
                "longitude": 13.317344
            },
            {
                "latitude": 52.627023,
                "longitude": 13.318049
            },
            {
                "latitude": 52.626991,
                "longitude": 13.318174
            },
            {
                "latitude": 52.626783,
                "longitude": 13.318884
            },
            {
                "latitude": 52.62666,
                "longitude": 13.319595
            },
            {
                "latitude": 52.626568,
                "longitude": 13.321364
            },
            {
                "latitude": 52.626534,
                "longitude": 13.321967
            },
            {
                "latitude": 52.626521,
                "longitude": 13.322192
            },
            {
                "latitude": 52.626471,
                "longitude": 13.322793
            },
            {
                "latitude": 52.626406,
                "longitude": 13.323568
            },
            {
                "latitude": 52.626384,
                "longitude": 13.323837
            },
            {
                "latitude": 52.626165,
                "longitude": 13.324799
            },
            {
                "latitude": 52.626068,
                "longitude": 13.325126
            },
            {
                "latitude": 52.625939,
                "longitude": 13.325555
            },
            {
                "latitude": 52.625821,
                "longitude": 13.326183
            },
            {
                "latitude": 52.625765,
                "longitude": 13.326661
            },
            {
                "latitude": 52.625718,
                "longitude": 13.327044
            },
            {
                "latitude": 52.625671,
                "longitude": 13.327443
            },
            {
                "latitude": 52.625546,
                "longitude": 13.328069
            },
            {
                "latitude": 52.625467,
                "longitude": 13.328472
            },
            {
                "latitude": 52.625462,
                "longitude": 13.328533
            },
            {
                "latitude": 52.625442,
                "longitude": 13.328691
            },
            {
                "latitude": 52.62529,
                "longitude": 13.32931
            },
            {
                "latitude": 52.624953,
                "longitude": 13.33024
            },
            {
                "latitude": 52.624891,
                "longitude": 13.330406
            },
            {
                "latitude": 52.624835,
                "longitude": 13.330544
            },
            {
                "latitude": 52.624654,
                "longitude": 13.330986
            },
            {
                "latitude": 52.624385,
                "longitude": 13.331636
            },
            {
                "latitude": 52.624315,
                "longitude": 13.331803
            },
            {
                "latitude": 52.624272,
                "longitude": 13.331924
            },
            {
                "latitude": 52.624189,
                "longitude": 13.332137
            },
            {
                "latitude": 52.62403,
                "longitude": 13.332551
            },
            {
                "latitude": 52.624196,
                "longitude": 13.332863
            },
            {
                "latitude": 52.623502,
                "longitude": 13.334581
            },
            {
                "latitude": 52.623266,
                "longitude": 13.335161
            },
            {
                "latitude": 52.622651,
                "longitude": 13.336681
            },
            {
                "latitude": 52.622669,
                "longitude": 13.336685
            },
            {
                "latitude": 52.622695,
                "longitude": 13.336726
            },
            {
                "latitude": 52.622722,
                "longitude": 13.3368
            },
            {
                "latitude": 52.622762,
                "longitude": 13.336919
            },
            {
                "latitude": 52.622781,
                "longitude": 13.336981
            },
            {
                "latitude": 52.622804,
                "longitude": 13.337055
            },
            {
                "latitude": 52.622818,
                "longitude": 13.337137
            },
            {
                "latitude": 52.62283,
                "longitude": 13.337248
            },
            {
                "latitude": 52.622841,
                "longitude": 13.337334
            },
            {
                "latitude": 52.622859,
                "longitude": 13.337429
            },
            {
                "latitude": 52.622909,
                "longitude": 13.337588
            },
            {
                "latitude": 52.622962,
                "longitude": 13.337744
            },
            {
                "latitude": 52.622977,
                "longitude": 13.337834
            },
            {
                "latitude": 52.622976,
                "longitude": 13.337908
            },
            {
                "latitude": 52.622958,
                "longitude": 13.338024
            },
            {
                "latitude": 52.622948,
                "longitude": 13.338119
            },
            {
                "latitude": 52.622927,
                "longitude": 13.338314
            },
            {
                "latitude": 52.622926,
                "longitude": 13.338352
            },
            {
                "latitude": 52.622931,
                "longitude": 13.33839
            },
            {
                "latitude": 52.622994,
                "longitude": 13.33847
            },
            {
                "latitude": 52.62311,
                "longitude": 13.3385
            },
            {
                "latitude": 52.623205,
                "longitude": 13.338511
            },
            {
                "latitude": 52.623249,
                "longitude": 13.338526
            },
            {
                "latitude": 52.623306,
                "longitude": 13.338595
            },
            {
                "latitude": 52.623338,
                "longitude": 13.338678
            },
            {
                "latitude": 52.623347,
                "longitude": 13.338724
            },
            {
                "latitude": 52.623343,
                "longitude": 13.338777
            },
            {
                "latitude": 52.62332,
                "longitude": 13.338829
            },
            {
                "latitude": 52.62324,
                "longitude": 13.338947
            },
            {
                "latitude": 52.623217,
                "longitude": 13.339016
            },
            {
                "latitude": 52.623171,
                "longitude": 13.339284
            },
            {
                "latitude": 52.623198,
                "longitude": 13.339387
            },
            {
                "latitude": 52.623284,
                "longitude": 13.33952
            },
            {
                "latitude": 52.623299,
                "longitude": 13.339564
            },
            {
                "latitude": 52.623312,
                "longitude": 13.339642
            },
            {
                "latitude": 52.623305,
                "longitude": 13.339728
            },
            {
                "latitude": 52.623273,
                "longitude": 13.339852
            },
            {
                "latitude": 52.623267,
                "longitude": 13.339926
            },
            {
                "latitude": 52.623291,
                "longitude": 13.340099
            },
            {
                "latitude": 52.623283,
                "longitude": 13.340201
            },
            {
                "latitude": 52.623255,
                "longitude": 13.340284
            },
            {
                "latitude": 52.623219,
                "longitude": 13.340343
            },
            {
                "latitude": 52.623169,
                "longitude": 13.3404
            },
            {
                "latitude": 52.623142,
                "longitude": 13.340463
            },
            {
                "latitude": 52.623139,
                "longitude": 13.340509
            },
            {
                "latitude": 52.623143,
                "longitude": 13.34057
            },
            {
                "latitude": 52.623162,
                "longitude": 13.340661
            },
            {
                "latitude": 52.623195,
                "longitude": 13.34075
            },
            {
                "latitude": 52.623244,
                "longitude": 13.340914
            },
            {
                "latitude": 52.623266,
                "longitude": 13.340988
            },
            {
                "latitude": 52.623287,
                "longitude": 13.341076
            },
            {
                "latitude": 52.623292,
                "longitude": 13.341175
            },
            {
                "latitude": 52.623286,
                "longitude": 13.34123
            },
            {
                "latitude": 52.623267,
                "longitude": 13.341331
            },
            {
                "latitude": 52.623267,
                "longitude": 13.341348
            },
            {
                "latitude": 52.623274,
                "longitude": 13.341392
            },
            {
                "latitude": 52.623309,
                "longitude": 13.34143
            },
            {
                "latitude": 52.623334,
                "longitude": 13.341529
            },
            {
                "latitude": 52.623249,
                "longitude": 13.341789
            },
            {
                "latitude": 52.623248,
                "longitude": 13.34185
            },
            {
                "latitude": 52.623262,
                "longitude": 13.341898
            },
            {
                "latitude": 52.623286,
                "longitude": 13.341957
            },
            {
                "latitude": 52.623301,
                "longitude": 13.342005
            },
            {
                "latitude": 52.623293,
                "longitude": 13.342043
            },
            {
                "latitude": 52.623242,
                "longitude": 13.342122
            },
            {
                "latitude": 52.623226,
                "longitude": 13.342154
            },
            {
                "latitude": 52.623206,
                "longitude": 13.3422
            },
            {
                "latitude": 52.623207,
                "longitude": 13.342217
            },
            {
                "latitude": 52.623212,
                "longitude": 13.342265
            },
            {
                "latitude": 52.623232,
                "longitude": 13.342298
            },
            {
                "latitude": 52.623272,
                "longitude": 13.342315
            },
            {
                "latitude": 52.623304,
                "longitude": 13.342347
            },
            {
                "latitude": 52.623319,
                "longitude": 13.342374
            },
            {
                "latitude": 52.623332,
                "longitude": 13.342422
            },
            {
                "latitude": 52.623346,
                "longitude": 13.342487
            },
            {
                "latitude": 52.623354,
                "longitude": 13.342569
            },
            {
                "latitude": 52.623376,
                "longitude": 13.342682
            },
            {
                "latitude": 52.623396,
                "longitude": 13.342728
            },
            {
                "latitude": 52.623427,
                "longitude": 13.342765
            },
            {
                "latitude": 52.623454,
                "longitude": 13.342795
            },
            {
                "latitude": 52.623469,
                "longitude": 13.342828
            },
            {
                "latitude": 52.623476,
                "longitude": 13.342859
            },
            {
                "latitude": 52.623464,
                "longitude": 13.342915
            },
            {
                "latitude": 52.623453,
                "longitude": 13.342954
            },
            {
                "latitude": 52.623415,
                "longitude": 13.343018
            },
            {
                "latitude": 52.62337,
                "longitude": 13.343068
            },
            {
                "latitude": 52.623356,
                "longitude": 13.343112
            },
            {
                "latitude": 52.623358,
                "longitude": 13.343131
            },
            {
                "latitude": 52.623361,
                "longitude": 13.34315
            },
            {
                "latitude": 52.623382,
                "longitude": 13.343176
            },
            {
                "latitude": 52.623407,
                "longitude": 13.343185
            },
            {
                "latitude": 52.623435,
                "longitude": 13.343212
            },
            {
                "latitude": 52.62345,
                "longitude": 13.343238
            },
            {
                "latitude": 52.623468,
                "longitude": 13.343343
            },
            {
                "latitude": 52.623463,
                "longitude": 13.343416
            },
            {
                "latitude": 52.623445,
                "longitude": 13.343492
            },
            {
                "latitude": 52.623428,
                "longitude": 13.343546
            },
            {
                "latitude": 52.623418,
                "longitude": 13.34357
            },
            {
                "latitude": 52.623442,
                "longitude": 13.343598
            },
            {
                "latitude": 52.623488,
                "longitude": 13.343634
            },
            {
                "latitude": 52.623515,
                "longitude": 13.343664
            },
            {
                "latitude": 52.623622,
                "longitude": 13.343861
            },
            {
                "latitude": 52.62364,
                "longitude": 13.343892
            },
            {
                "latitude": 52.623659,
                "longitude": 13.343916
            },
            {
                "latitude": 52.623696,
                "longitude": 13.343943
            },
            {
                "latitude": 52.623741,
                "longitude": 13.343974
            },
            {
                "latitude": 52.623698,
                "longitude": 13.344753
            },
            {
                "latitude": 52.623666,
                "longitude": 13.34534
            },
            {
                "latitude": 52.623652,
                "longitude": 13.345601
            },
            {
                "latitude": 52.623641,
                "longitude": 13.345792
            },
            {
                "latitude": 52.623635,
                "longitude": 13.345951
            },
            {
                "latitude": 52.623617,
                "longitude": 13.346482
            },
            {
                "latitude": 52.62361,
                "longitude": 13.346699
            },
            {
                "latitude": 52.623617,
                "longitude": 13.346966
            },
            {
                "latitude": 52.623621,
                "longitude": 13.347088
            },
            {
                "latitude": 52.623692,
                "longitude": 13.348161
            },
            {
                "latitude": 52.623742,
                "longitude": 13.348905
            },
            {
                "latitude": 52.623757,
                "longitude": 13.349136
            },
            {
                "latitude": 52.623774,
                "longitude": 13.34942
            },
            {
                "latitude": 52.623808,
                "longitude": 13.350044
            },
            {
                "latitude": 52.623863,
                "longitude": 13.351073
            },
            {
                "latitude": 52.622763,
                "longitude": 13.351365
            },
            {
                "latitude": 52.622731,
                "longitude": 13.351484
            },
            {
                "latitude": 52.622785,
                "longitude": 13.351601
            },
            {
                "latitude": 52.622808,
                "longitude": 13.351627
            },
            {
                "latitude": 52.622848,
                "longitude": 13.351646
            },
            {
                "latitude": 52.622871,
                "longitude": 13.351654
            },
            {
                "latitude": 52.622938,
                "longitude": 13.351641
            },
            {
                "latitude": 52.622979,
                "longitude": 13.351656
            },
            {
                "latitude": 52.623,
                "longitude": 13.351706
            },
            {
                "latitude": 52.623023,
                "longitude": 13.35199
            },
            {
                "latitude": 52.623054,
                "longitude": 13.352081
            },
            {
                "latitude": 52.623048,
                "longitude": 13.35216
            },
            {
                "latitude": 52.623034,
                "longitude": 13.352204
            },
            {
                "latitude": 52.622939,
                "longitude": 13.352269
            },
            {
                "latitude": 52.622842,
                "longitude": 13.35229
            },
            {
                "latitude": 52.62282,
                "longitude": 13.352312
            },
            {
                "latitude": 52.622811,
                "longitude": 13.352347
            },
            {
                "latitude": 52.622806,
                "longitude": 13.352424
            },
            {
                "latitude": 52.622838,
                "longitude": 13.352543
            },
            {
                "latitude": 52.622845,
                "longitude": 13.352554
            },
            {
                "latitude": 52.622854,
                "longitude": 13.352586
            },
            {
                "latitude": 52.622874,
                "longitude": 13.352568
            },
            {
                "latitude": 52.62292,
                "longitude": 13.352541
            },
            {
                "latitude": 52.623011,
                "longitude": 13.352466
            },
            {
                "latitude": 52.623059,
                "longitude": 13.352461
            },
            {
                "latitude": 52.623087,
                "longitude": 13.352486
            },
            {
                "latitude": 52.623127,
                "longitude": 13.352571
            },
            {
                "latitude": 52.623154,
                "longitude": 13.352627
            },
            {
                "latitude": 52.623182,
                "longitude": 13.352758
            },
            {
                "latitude": 52.623217,
                "longitude": 13.352816
            },
            {
                "latitude": 52.623285,
                "longitude": 13.352854
            },
            {
                "latitude": 52.623373,
                "longitude": 13.352963
            },
            {
                "latitude": 52.623402,
                "longitude": 13.353053
            },
            {
                "latitude": 52.623391,
                "longitude": 13.353139
            },
            {
                "latitude": 52.623367,
                "longitude": 13.353188
            },
            {
                "latitude": 52.623327,
                "longitude": 13.353228
            },
            {
                "latitude": 52.623301,
                "longitude": 13.353312
            },
            {
                "latitude": 52.62334,
                "longitude": 13.353403
            },
            {
                "latitude": 52.623357,
                "longitude": 13.353415
            },
            {
                "latitude": 52.623419,
                "longitude": 13.353511
            },
            {
                "latitude": 52.623446,
                "longitude": 13.353577
            },
            {
                "latitude": 52.623471,
                "longitude": 13.353719
            },
            {
                "latitude": 52.623489,
                "longitude": 13.353797
            },
            {
                "latitude": 52.623487,
                "longitude": 13.353863
            },
            {
                "latitude": 52.623458,
                "longitude": 13.353968
            },
            {
                "latitude": 52.623402,
                "longitude": 13.354113
            },
            {
                "latitude": 52.62338,
                "longitude": 13.354236
            },
            {
                "latitude": 52.623372,
                "longitude": 13.354332
            },
            {
                "latitude": 52.623373,
                "longitude": 13.354353
            },
            {
                "latitude": 52.623378,
                "longitude": 13.354383
            },
            {
                "latitude": 52.623385,
                "longitude": 13.354391
            },
            {
                "latitude": 52.623407,
                "longitude": 13.354424
            },
            {
                "latitude": 52.623422,
                "longitude": 13.354442
            },
            {
                "latitude": 52.623446,
                "longitude": 13.354448
            },
            {
                "latitude": 52.623465,
                "longitude": 13.354452
            },
            {
                "latitude": 52.623522,
                "longitude": 13.354437
            },
            {
                "latitude": 52.623559,
                "longitude": 13.354464
            },
            {
                "latitude": 52.623579,
                "longitude": 13.354493
            },
            {
                "latitude": 52.623605,
                "longitude": 13.354567
            },
            {
                "latitude": 52.623619,
                "longitude": 13.354631
            },
            {
                "latitude": 52.623624,
                "longitude": 13.354684
            },
            {
                "latitude": 52.623625,
                "longitude": 13.354801
            },
            {
                "latitude": 52.623623,
                "longitude": 13.354941
            },
            {
                "latitude": 52.623602,
                "longitude": 13.35505
            },
            {
                "latitude": 52.623567,
                "longitude": 13.35515
            },
            {
                "latitude": 52.623517,
                "longitude": 13.355239
            },
            {
                "latitude": 52.623495,
                "longitude": 13.355259
            },
            {
                "latitude": 52.623458,
                "longitude": 13.355324
            },
            {
                "latitude": 52.623417,
                "longitude": 13.355437
            },
            {
                "latitude": 52.62341,
                "longitude": 13.355477
            },
            {
                "latitude": 52.623407,
                "longitude": 13.355547
            },
            {
                "latitude": 52.623394,
                "longitude": 13.355621
            },
            {
                "latitude": 52.623376,
                "longitude": 13.355654
            },
            {
                "latitude": 52.623334,
                "longitude": 13.355705
            },
            {
                "latitude": 52.623222,
                "longitude": 13.355828
            },
            {
                "latitude": 52.623203,
                "longitude": 13.355876
            },
            {
                "latitude": 52.623193,
                "longitude": 13.355934
            },
            {
                "latitude": 52.623192,
                "longitude": 13.355961
            },
            {
                "latitude": 52.623192,
                "longitude": 13.355999
            },
            {
                "latitude": 52.623198,
                "longitude": 13.356054
            },
            {
                "latitude": 52.623233,
                "longitude": 13.356158
            },
            {
                "latitude": 52.623285,
                "longitude": 13.356253
            },
            {
                "latitude": 52.623299,
                "longitude": 13.356298
            },
            {
                "latitude": 52.623291,
                "longitude": 13.35635
            },
            {
                "latitude": 52.623277,
                "longitude": 13.356366
            },
            {
                "latitude": 52.623235,
                "longitude": 13.356393
            },
            {
                "latitude": 52.623208,
                "longitude": 13.356411
            },
            {
                "latitude": 52.623174,
                "longitude": 13.356447
            },
            {
                "latitude": 52.623165,
                "longitude": 13.356463
            },
            {
                "latitude": 52.623129,
                "longitude": 13.35658
            },
            {
                "latitude": 52.623114,
                "longitude": 13.356678
            },
            {
                "latitude": 52.623114,
                "longitude": 13.356735
            },
            {
                "latitude": 52.623131,
                "longitude": 13.356837
            },
            {
                "latitude": 52.623192,
                "longitude": 13.357013
            },
            {
                "latitude": 52.623198,
                "longitude": 13.357065
            },
            {
                "latitude": 52.623199,
                "longitude": 13.357121
            },
            {
                "latitude": 52.623187,
                "longitude": 13.357174
            },
            {
                "latitude": 52.623163,
                "longitude": 13.357271
            },
            {
                "latitude": 52.623143,
                "longitude": 13.357314
            },
            {
                "latitude": 52.623121,
                "longitude": 13.357367
            },
            {
                "latitude": 52.622997,
                "longitude": 13.357561
            },
            {
                "latitude": 52.622981,
                "longitude": 13.357616
            },
            {
                "latitude": 52.622981,
                "longitude": 13.357648
            },
            {
                "latitude": 52.622989,
                "longitude": 13.357696
            },
            {
                "latitude": 52.623031,
                "longitude": 13.357743
            },
            {
                "latitude": 52.623058,
                "longitude": 13.357747
            },
            {
                "latitude": 52.623077,
                "longitude": 13.357748
            },
            {
                "latitude": 52.623105,
                "longitude": 13.357743
            },
            {
                "latitude": 52.623134,
                "longitude": 13.357746
            },
            {
                "latitude": 52.623192,
                "longitude": 13.35779
            },
            {
                "latitude": 52.623314,
                "longitude": 13.358007
            },
            {
                "latitude": 52.623321,
                "longitude": 13.35805
            },
            {
                "latitude": 52.623326,
                "longitude": 13.358098
            },
            {
                "latitude": 52.623319,
                "longitude": 13.358128
            },
            {
                "latitude": 52.62331,
                "longitude": 13.358148
            },
            {
                "latitude": 52.623296,
                "longitude": 13.358171
            },
            {
                "latitude": 52.623284,
                "longitude": 13.358188
            },
            {
                "latitude": 52.62323,
                "longitude": 13.358225
            },
            {
                "latitude": 52.623187,
                "longitude": 13.358266
            },
            {
                "latitude": 52.623168,
                "longitude": 13.358283
            },
            {
                "latitude": 52.623143,
                "longitude": 13.358312
            },
            {
                "latitude": 52.623129,
                "longitude": 13.358337
            },
            {
                "latitude": 52.623127,
                "longitude": 13.35839
            },
            {
                "latitude": 52.623133,
                "longitude": 13.358411
            },
            {
                "latitude": 52.623162,
                "longitude": 13.358435
            },
            {
                "latitude": 52.62319,
                "longitude": 13.35843
            },
            {
                "latitude": 52.623242,
                "longitude": 13.358417
            },
            {
                "latitude": 52.623324,
                "longitude": 13.358396
            },
            {
                "latitude": 52.623349,
                "longitude": 13.35841
            },
            {
                "latitude": 52.623368,
                "longitude": 13.358435
            },
            {
                "latitude": 52.623383,
                "longitude": 13.358485
            },
            {
                "latitude": 52.623423,
                "longitude": 13.358713
            },
            {
                "latitude": 52.623427,
                "longitude": 13.358757
            },
            {
                "latitude": 52.62343,
                "longitude": 13.358806
            },
            {
                "latitude": 52.62342,
                "longitude": 13.358872
            },
            {
                "latitude": 52.623403,
                "longitude": 13.358924
            },
            {
                "latitude": 52.623377,
                "longitude": 13.358977
            },
            {
                "latitude": 52.623344,
                "longitude": 13.359017
            },
            {
                "latitude": 52.62331,
                "longitude": 13.359059
            },
            {
                "latitude": 52.62329,
                "longitude": 13.359091
            },
            {
                "latitude": 52.623281,
                "longitude": 13.359115
            },
            {
                "latitude": 52.623278,
                "longitude": 13.359129
            },
            {
                "latitude": 52.623285,
                "longitude": 13.359169
            },
            {
                "latitude": 52.623302,
                "longitude": 13.359187
            },
            {
                "latitude": 52.623327,
                "longitude": 13.359202
            },
            {
                "latitude": 52.623381,
                "longitude": 13.359209
            },
            {
                "latitude": 52.623426,
                "longitude": 13.359207
            },
            {
                "latitude": 52.623456,
                "longitude": 13.359207
            },
            {
                "latitude": 52.623548,
                "longitude": 13.35919
            },
            {
                "latitude": 52.623566,
                "longitude": 13.3592
            },
            {
                "latitude": 52.623634,
                "longitude": 13.359305
            },
            {
                "latitude": 52.623721,
                "longitude": 13.359431
            },
            {
                "latitude": 52.623756,
                "longitude": 13.359464
            },
            {
                "latitude": 52.623814,
                "longitude": 13.359556
            },
            {
                "latitude": 52.623865,
                "longitude": 13.359602
            },
            {
                "latitude": 52.623879,
                "longitude": 13.359612
            },
            {
                "latitude": 52.62391,
                "longitude": 13.359626
            },
            {
                "latitude": 52.624015,
                "longitude": 13.359642
            },
            {
                "latitude": 52.624032,
                "longitude": 13.359652
            },
            {
                "latitude": 52.624043,
                "longitude": 13.359662
            },
            {
                "latitude": 52.624049,
                "longitude": 13.359673
            },
            {
                "latitude": 52.624053,
                "longitude": 13.359684
            },
            {
                "latitude": 52.624056,
                "longitude": 13.359704
            },
            {
                "latitude": 52.624061,
                "longitude": 13.359753
            },
            {
                "latitude": 52.624059,
                "longitude": 13.359778
            },
            {
                "latitude": 52.624057,
                "longitude": 13.359818
            },
            {
                "latitude": 52.624047,
                "longitude": 13.359863
            },
            {
                "latitude": 52.624038,
                "longitude": 13.359921
            },
            {
                "latitude": 52.624027,
                "longitude": 13.35997
            },
            {
                "latitude": 52.624014,
                "longitude": 13.359992
            },
            {
                "latitude": 52.623954,
                "longitude": 13.360027
            },
            {
                "latitude": 52.623918,
                "longitude": 13.360047
            },
            {
                "latitude": 52.623862,
                "longitude": 13.360075
            },
            {
                "latitude": 52.623851,
                "longitude": 13.360123
            },
            {
                "latitude": 52.623849,
                "longitude": 13.360195
            },
            {
                "latitude": 52.623851,
                "longitude": 13.360263
            },
            {
                "latitude": 52.62385,
                "longitude": 13.360321
            },
            {
                "latitude": 52.62384,
                "longitude": 13.360393
            },
            {
                "latitude": 52.623835,
                "longitude": 13.360422
            },
            {
                "latitude": 52.623839,
                "longitude": 13.360492
            },
            {
                "latitude": 52.623832,
                "longitude": 13.360536
            },
            {
                "latitude": 52.623833,
                "longitude": 13.360549
            },
            {
                "latitude": 52.623844,
                "longitude": 13.360569
            },
            {
                "latitude": 52.62387,
                "longitude": 13.36058
            },
            {
                "latitude": 52.623915,
                "longitude": 13.360509
            },
            {
                "latitude": 52.623992,
                "longitude": 13.360441
            },
            {
                "latitude": 52.624025,
                "longitude": 13.360452
            },
            {
                "latitude": 52.624042,
                "longitude": 13.360468
            },
            {
                "latitude": 52.624055,
                "longitude": 13.360496
            },
            {
                "latitude": 52.624059,
                "longitude": 13.360535
            },
            {
                "latitude": 52.62406,
                "longitude": 13.360559
            },
            {
                "latitude": 52.624036,
                "longitude": 13.360742
            },
            {
                "latitude": 52.624035,
                "longitude": 13.36079
            },
            {
                "latitude": 52.624025,
                "longitude": 13.360832
            },
            {
                "latitude": 52.624023,
                "longitude": 13.360862
            },
            {
                "latitude": 52.624052,
                "longitude": 13.360914
            },
            {
                "latitude": 52.62412,
                "longitude": 13.360915
            },
            {
                "latitude": 52.624184,
                "longitude": 13.360915
            },
            {
                "latitude": 52.624241,
                "longitude": 13.36094
            },
            {
                "latitude": 52.624263,
                "longitude": 13.360978
            },
            {
                "latitude": 52.624281,
                "longitude": 13.361055
            },
            {
                "latitude": 52.62433,
                "longitude": 13.361302
            },
            {
                "latitude": 52.624334,
                "longitude": 13.361366
            },
            {
                "latitude": 52.624335,
                "longitude": 13.361397
            },
            {
                "latitude": 52.624318,
                "longitude": 13.361649
            },
            {
                "latitude": 52.62429,
                "longitude": 13.361755
            },
            {
                "latitude": 52.624278,
                "longitude": 13.361804
            },
            {
                "latitude": 52.624271,
                "longitude": 13.361841
            },
            {
                "latitude": 52.624272,
                "longitude": 13.361873
            },
            {
                "latitude": 52.624277,
                "longitude": 13.361894
            },
            {
                "latitude": 52.624285,
                "longitude": 13.361904
            },
            {
                "latitude": 52.62429,
                "longitude": 13.361912
            },
            {
                "latitude": 52.624335,
                "longitude": 13.361953
            },
            {
                "latitude": 52.624416,
                "longitude": 13.36208
            },
            {
                "latitude": 52.624434,
                "longitude": 13.3621
            },
            {
                "latitude": 52.624472,
                "longitude": 13.362115
            },
            {
                "latitude": 52.624496,
                "longitude": 13.362131
            },
            {
                "latitude": 52.624517,
                "longitude": 13.362139
            },
            {
                "latitude": 52.624559,
                "longitude": 13.362129
            },
            {
                "latitude": 52.62459,
                "longitude": 13.362182
            },
            {
                "latitude": 52.624594,
                "longitude": 13.362221
            },
            {
                "latitude": 52.624594,
                "longitude": 13.362261
            },
            {
                "latitude": 52.624581,
                "longitude": 13.362344
            },
            {
                "latitude": 52.624581,
                "longitude": 13.362416
            },
            {
                "latitude": 52.624576,
                "longitude": 13.362437
            },
            {
                "latitude": 52.624578,
                "longitude": 13.362468
            },
            {
                "latitude": 52.624601,
                "longitude": 13.362501
            },
            {
                "latitude": 52.624613,
                "longitude": 13.362507
            },
            {
                "latitude": 52.624635,
                "longitude": 13.362504
            },
            {
                "latitude": 52.624697,
                "longitude": 13.362469
            },
            {
                "latitude": 52.624739,
                "longitude": 13.362472
            },
            {
                "latitude": 52.624776,
                "longitude": 13.362518
            },
            {
                "latitude": 52.624798,
                "longitude": 13.362588
            },
            {
                "latitude": 52.624819,
                "longitude": 13.362671
            },
            {
                "latitude": 52.624848,
                "longitude": 13.362856
            },
            {
                "latitude": 52.624851,
                "longitude": 13.362926
            },
            {
                "latitude": 52.624867,
                "longitude": 13.363094
            },
            {
                "latitude": 52.624883,
                "longitude": 13.363202
            },
            {
                "latitude": 52.624912,
                "longitude": 13.363363
            },
            {
                "latitude": 52.624917,
                "longitude": 13.3634
            },
            {
                "latitude": 52.624951,
                "longitude": 13.36352
            },
            {
                "latitude": 52.624967,
                "longitude": 13.363542
            },
            {
                "latitude": 52.625009,
                "longitude": 13.363598
            },
            {
                "latitude": 52.625036,
                "longitude": 13.363616
            },
            {
                "latitude": 52.625049,
                "longitude": 13.363624
            },
            {
                "latitude": 52.625075,
                "longitude": 13.36366
            },
            {
                "latitude": 52.625089,
                "longitude": 13.363684
            },
            {
                "latitude": 52.625089,
                "longitude": 13.363747
            },
            {
                "latitude": 52.625075,
                "longitude": 13.363779
            },
            {
                "latitude": 52.625044,
                "longitude": 13.363782
            },
            {
                "latitude": 52.62502,
                "longitude": 13.363778
            },
            {
                "latitude": 52.624948,
                "longitude": 13.363714
            },
            {
                "latitude": 52.624925,
                "longitude": 13.363739
            },
            {
                "latitude": 52.624919,
                "longitude": 13.363841
            },
            {
                "latitude": 52.624953,
                "longitude": 13.363942
            },
            {
                "latitude": 52.624949,
                "longitude": 13.363986
            },
            {
                "latitude": 52.62492,
                "longitude": 13.364036
            },
            {
                "latitude": 52.624896,
                "longitude": 13.364049
            },
            {
                "latitude": 52.624874,
                "longitude": 13.364046
            },
            {
                "latitude": 52.624815,
                "longitude": 13.364016
            },
            {
                "latitude": 52.624775,
                "longitude": 13.363989
            },
            {
                "latitude": 52.624751,
                "longitude": 13.36397
            },
            {
                "latitude": 52.624738,
                "longitude": 13.36396
            },
            {
                "latitude": 52.624722,
                "longitude": 13.363961
            },
            {
                "latitude": 52.624696,
                "longitude": 13.363973
            },
            {
                "latitude": 52.624682,
                "longitude": 13.363983
            },
            {
                "latitude": 52.624658,
                "longitude": 13.364036
            },
            {
                "latitude": 52.624659,
                "longitude": 13.364073
            },
            {
                "latitude": 52.624703,
                "longitude": 13.364152
            },
            {
                "latitude": 52.624763,
                "longitude": 13.364174
            },
            {
                "latitude": 52.624824,
                "longitude": 13.364183
            },
            {
                "latitude": 52.624843,
                "longitude": 13.364195
            },
            {
                "latitude": 52.62486,
                "longitude": 13.364217
            },
            {
                "latitude": 52.624863,
                "longitude": 13.364434
            },
            {
                "latitude": 52.624849,
                "longitude": 13.364593
            },
            {
                "latitude": 52.624828,
                "longitude": 13.364737
            },
            {
                "latitude": 52.62483,
                "longitude": 13.364771
            },
            {
                "latitude": 52.624848,
                "longitude": 13.364807
            },
            {
                "latitude": 52.624857,
                "longitude": 13.364816
            },
            {
                "latitude": 52.624867,
                "longitude": 13.364818
            },
            {
                "latitude": 52.62489,
                "longitude": 13.364818
            },
            {
                "latitude": 52.625014,
                "longitude": 13.364723
            },
            {
                "latitude": 52.625178,
                "longitude": 13.3646
            },
            {
                "latitude": 52.625208,
                "longitude": 13.364597
            },
            {
                "latitude": 52.625227,
                "longitude": 13.364615
            },
            {
                "latitude": 52.625247,
                "longitude": 13.364657
            },
            {
                "latitude": 52.625263,
                "longitude": 13.364733
            },
            {
                "latitude": 52.625254,
                "longitude": 13.36501
            },
            {
                "latitude": 52.625254,
                "longitude": 13.365046
            },
            {
                "latitude": 52.625257,
                "longitude": 13.365068
            },
            {
                "latitude": 52.625265,
                "longitude": 13.365087
            },
            {
                "latitude": 52.625301,
                "longitude": 13.365118
            },
            {
                "latitude": 52.625374,
                "longitude": 13.365162
            },
            {
                "latitude": 52.62543,
                "longitude": 13.365219
            },
            {
                "latitude": 52.625456,
                "longitude": 13.365266
            },
            {
                "latitude": 52.625467,
                "longitude": 13.365314
            },
            {
                "latitude": 52.625475,
                "longitude": 13.36536
            },
            {
                "latitude": 52.625475,
                "longitude": 13.365407
            },
            {
                "latitude": 52.625452,
                "longitude": 13.365493
            },
            {
                "latitude": 52.625404,
                "longitude": 13.365586
            },
            {
                "latitude": 52.625334,
                "longitude": 13.365676
            },
            {
                "latitude": 52.625296,
                "longitude": 13.365734
            },
            {
                "latitude": 52.625289,
                "longitude": 13.365797
            },
            {
                "latitude": 52.625286,
                "longitude": 13.365821
            },
            {
                "latitude": 52.625287,
                "longitude": 13.36584
            },
            {
                "latitude": 52.625291,
                "longitude": 13.365855
            },
            {
                "latitude": 52.625299,
                "longitude": 13.36587
            },
            {
                "latitude": 52.625313,
                "longitude": 13.365876
            },
            {
                "latitude": 52.625391,
                "longitude": 13.365877
            },
            {
                "latitude": 52.625438,
                "longitude": 13.365867
            },
            {
                "latitude": 52.625478,
                "longitude": 13.365905
            },
            {
                "latitude": 52.625481,
                "longitude": 13.365955
            },
            {
                "latitude": 52.625431,
                "longitude": 13.365986
            },
            {
                "latitude": 52.625397,
                "longitude": 13.365996
            },
            {
                "latitude": 52.625385,
                "longitude": 13.366023
            },
            {
                "latitude": 52.625387,
                "longitude": 13.366043
            },
            {
                "latitude": 52.625392,
                "longitude": 13.366071
            },
            {
                "latitude": 52.625453,
                "longitude": 13.366133
            },
            {
                "latitude": 52.625466,
                "longitude": 13.366157
            },
            {
                "latitude": 52.625485,
                "longitude": 13.36619
            },
            {
                "latitude": 52.625484,
                "longitude": 13.366213
            },
            {
                "latitude": 52.62546,
                "longitude": 13.366265
            },
            {
                "latitude": 52.625415,
                "longitude": 13.36632
            },
            {
                "latitude": 52.625345,
                "longitude": 13.366378
            },
            {
                "latitude": 52.625325,
                "longitude": 13.366447
            },
            {
                "latitude": 52.625319,
                "longitude": 13.366544
            },
            {
                "latitude": 52.625318,
                "longitude": 13.366649
            },
            {
                "latitude": 52.625289,
                "longitude": 13.366717
            },
            {
                "latitude": 52.625273,
                "longitude": 13.366856
            },
            {
                "latitude": 52.625285,
                "longitude": 13.36689
            },
            {
                "latitude": 52.625324,
                "longitude": 13.366919
            },
            {
                "latitude": 52.625346,
                "longitude": 13.366928
            },
            {
                "latitude": 52.625443,
                "longitude": 13.366912
            },
            {
                "latitude": 52.625466,
                "longitude": 13.366969
            },
            {
                "latitude": 52.625567,
                "longitude": 13.366954
            },
            {
                "latitude": 52.625791,
                "longitude": 13.366916
            },
            {
                "latitude": 52.625851,
                "longitude": 13.366938
            },
            {
                "latitude": 52.625859,
                "longitude": 13.36698
            },
            {
                "latitude": 52.625761,
                "longitude": 13.367155
            },
            {
                "latitude": 52.625752,
                "longitude": 13.367218
            },
            {
                "latitude": 52.625805,
                "longitude": 13.367276
            },
            {
                "latitude": 52.625865,
                "longitude": 13.367276
            },
            {
                "latitude": 52.625884,
                "longitude": 13.367294
            },
            {
                "latitude": 52.626006,
                "longitude": 13.367656
            },
            {
                "latitude": 52.625716,
                "longitude": 13.367684
            },
            {
                "latitude": 52.625578,
                "longitude": 13.367968
            },
            {
                "latitude": 52.625658,
                "longitude": 13.368166
            },
            {
                "latitude": 52.625675,
                "longitude": 13.368231
            },
            {
                "latitude": 52.625675,
                "longitude": 13.368243
            },
            {
                "latitude": 52.625669,
                "longitude": 13.368276
            },
            {
                "latitude": 52.625579,
                "longitude": 13.368531
            },
            {
                "latitude": 52.62563,
                "longitude": 13.36871
            },
            {
                "latitude": 52.625679,
                "longitude": 13.36888
            },
            {
                "latitude": 52.62583,
                "longitude": 13.369162
            },
            {
                "latitude": 52.625989,
                "longitude": 13.369113
            },
            {
                "latitude": 52.626026,
                "longitude": 13.369124
            },
            {
                "latitude": 52.626033,
                "longitude": 13.369136
            },
            {
                "latitude": 52.626015,
                "longitude": 13.36951
            },
            {
                "latitude": 52.626112,
                "longitude": 13.36957
            },
            {
                "latitude": 52.626252,
                "longitude": 13.369548
            },
            {
                "latitude": 52.626318,
                "longitude": 13.369663
            },
            {
                "latitude": 52.626452,
                "longitude": 13.36972
            },
            {
                "latitude": 52.626516,
                "longitude": 13.36983
            },
            {
                "latitude": 52.626688,
                "longitude": 13.369871
            },
            {
                "latitude": 52.626704,
                "longitude": 13.369889
            },
            {
                "latitude": 52.62677,
                "longitude": 13.370119
            },
            {
                "latitude": 52.626823,
                "longitude": 13.370231
            },
            {
                "latitude": 52.62707,
                "longitude": 13.370175
            },
            {
                "latitude": 52.626998,
                "longitude": 13.370292
            },
            {
                "latitude": 52.627022,
                "longitude": 13.370406
            },
            {
                "latitude": 52.627037,
                "longitude": 13.370438
            },
            {
                "latitude": 52.627233,
                "longitude": 13.370614
            },
            {
                "latitude": 52.627314,
                "longitude": 13.370696
            },
            {
                "latitude": 52.627343,
                "longitude": 13.370734
            },
            {
                "latitude": 52.62736,
                "longitude": 13.370763
            },
            {
                "latitude": 52.627373,
                "longitude": 13.370794
            },
            {
                "latitude": 52.62738,
                "longitude": 13.370825
            },
            {
                "latitude": 52.627377,
                "longitude": 13.370861
            },
            {
                "latitude": 52.627373,
                "longitude": 13.370897
            },
            {
                "latitude": 52.627352,
                "longitude": 13.370971
            },
            {
                "latitude": 52.627232,
                "longitude": 13.371101
            },
            {
                "latitude": 52.627204,
                "longitude": 13.371191
            },
            {
                "latitude": 52.627161,
                "longitude": 13.371482
            },
            {
                "latitude": 52.62721,
                "longitude": 13.3716
            },
            {
                "latitude": 52.627392,
                "longitude": 13.371588
            },
            {
                "latitude": 52.627401,
                "longitude": 13.371606
            },
            {
                "latitude": 52.627323,
                "longitude": 13.371872
            },
            {
                "latitude": 52.627301,
                "longitude": 13.372118
            },
            {
                "latitude": 52.627292,
                "longitude": 13.372184
            },
            {
                "latitude": 52.627271,
                "longitude": 13.372324
            },
            {
                "latitude": 52.627436,
                "longitude": 13.372516
            },
            {
                "latitude": 52.627509,
                "longitude": 13.372619
            },
            {
                "latitude": 52.627573,
                "longitude": 13.372688
            },
            {
                "latitude": 52.627579,
                "longitude": 13.372705
            },
            {
                "latitude": 52.627553,
                "longitude": 13.372789
            },
            {
                "latitude": 52.627446,
                "longitude": 13.372977
            },
            {
                "latitude": 52.627553,
                "longitude": 13.373161
            },
            {
                "latitude": 52.627572,
                "longitude": 13.373198
            },
            {
                "latitude": 52.627604,
                "longitude": 13.373298
            },
            {
                "latitude": 52.627713,
                "longitude": 13.373401
            },
            {
                "latitude": 52.627799,
                "longitude": 13.373545
            },
            {
                "latitude": 52.62781,
                "longitude": 13.373639
            },
            {
                "latitude": 52.627786,
                "longitude": 13.373725
            },
            {
                "latitude": 52.627763,
                "longitude": 13.373829
            },
            {
                "latitude": 52.62768,
                "longitude": 13.373968
            },
            {
                "latitude": 52.627678,
                "longitude": 13.374141
            },
            {
                "latitude": 52.627771,
                "longitude": 13.374204
            },
            {
                "latitude": 52.627918,
                "longitude": 13.374187
            },
            {
                "latitude": 52.627768,
                "longitude": 13.374572
            },
            {
                "latitude": 52.627904,
                "longitude": 13.374622
            },
            {
                "latitude": 52.627999,
                "longitude": 13.374633
            },
            {
                "latitude": 52.627971,
                "longitude": 13.374781
            },
            {
                "latitude": 52.62823,
                "longitude": 13.375043
            },
            {
                "latitude": 52.628358,
                "longitude": 13.375099
            },
            {
                "latitude": 52.628508,
                "longitude": 13.375202
            },
            {
                "latitude": 52.628606,
                "longitude": 13.375232
            },
            {
                "latitude": 52.628642,
                "longitude": 13.375396
            },
            {
                "latitude": 52.628679,
                "longitude": 13.375452
            },
            {
                "latitude": 52.628678,
                "longitude": 13.375465
            },
            {
                "latitude": 52.628521,
                "longitude": 13.375692
            },
            {
                "latitude": 52.628448,
                "longitude": 13.375728
            },
            {
                "latitude": 52.62841,
                "longitude": 13.375861
            },
            {
                "latitude": 52.628411,
                "longitude": 13.375953
            },
            {
                "latitude": 52.628334,
                "longitude": 13.376197
            },
            {
                "latitude": 52.628379,
                "longitude": 13.376376
            },
            {
                "latitude": 52.628622,
                "longitude": 13.376366
            },
            {
                "latitude": 52.628751,
                "longitude": 13.376266
            },
            {
                "latitude": 52.628881,
                "longitude": 13.376071
            },
            {
                "latitude": 52.628918,
                "longitude": 13.376005
            },
            {
                "latitude": 52.628952,
                "longitude": 13.375954
            },
            {
                "latitude": 52.629035,
                "longitude": 13.375828
            },
            {
                "latitude": 52.629086,
                "longitude": 13.375865
            },
            {
                "latitude": 52.629093,
                "longitude": 13.375888
            },
            {
                "latitude": 52.629081,
                "longitude": 13.375965
            },
            {
                "latitude": 52.629041,
                "longitude": 13.376048
            },
            {
                "latitude": 52.628936,
                "longitude": 13.37613
            },
            {
                "latitude": 52.628896,
                "longitude": 13.376678
            },
            {
                "latitude": 52.629076,
                "longitude": 13.376604
            },
            {
                "latitude": 52.629171,
                "longitude": 13.376383
            },
            {
                "latitude": 52.629183,
                "longitude": 13.376367
            },
            {
                "latitude": 52.629212,
                "longitude": 13.376365
            },
            {
                "latitude": 52.629244,
                "longitude": 13.376387
            },
            {
                "latitude": 52.629254,
                "longitude": 13.376444
            },
            {
                "latitude": 52.629206,
                "longitude": 13.37659
            },
            {
                "latitude": 52.629157,
                "longitude": 13.37685
            },
            {
                "latitude": 52.629336,
                "longitude": 13.377021
            },
            {
                "latitude": 52.629413,
                "longitude": 13.376995
            },
            {
                "latitude": 52.629536,
                "longitude": 13.376824
            },
            {
                "latitude": 52.629594,
                "longitude": 13.376886
            },
            {
                "latitude": 52.629711,
                "longitude": 13.376911
            },
            {
                "latitude": 52.629767,
                "longitude": 13.37699
            },
            {
                "latitude": 52.629818,
                "longitude": 13.377021
            },
            {
                "latitude": 52.629896,
                "longitude": 13.377001
            },
            {
                "latitude": 52.629928,
                "longitude": 13.376974
            },
            {
                "latitude": 52.629957,
                "longitude": 13.376947
            },
            {
                "latitude": 52.630026,
                "longitude": 13.376802
            },
            {
                "latitude": 52.630273,
                "longitude": 13.376671
            },
            {
                "latitude": 52.630423,
                "longitude": 13.376546
            },
            {
                "latitude": 52.630529,
                "longitude": 13.376479
            },
            {
                "latitude": 52.630597,
                "longitude": 13.37647
            },
            {
                "latitude": 52.630809,
                "longitude": 13.376278
            },
            {
                "latitude": 52.63096,
                "longitude": 13.37622
            },
            {
                "latitude": 52.631143,
                "longitude": 13.376155
            },
            {
                "latitude": 52.631274,
                "longitude": 13.376235
            },
            {
                "latitude": 52.631305,
                "longitude": 13.376316
            },
            {
                "latitude": 52.631343,
                "longitude": 13.376344
            },
            {
                "latitude": 52.631368,
                "longitude": 13.376343
            },
            {
                "latitude": 52.631458,
                "longitude": 13.376241
            },
            {
                "latitude": 52.63146,
                "longitude": 13.376053
            },
            {
                "latitude": 52.631482,
                "longitude": 13.375972
            },
            {
                "latitude": 52.631511,
                "longitude": 13.375909
            },
            {
                "latitude": 52.631573,
                "longitude": 13.375837
            },
            {
                "latitude": 52.631608,
                "longitude": 13.375821
            },
            {
                "latitude": 52.631638,
                "longitude": 13.375958
            },
            {
                "latitude": 52.631731,
                "longitude": 13.376167
            },
            {
                "latitude": 52.631747,
                "longitude": 13.376236
            },
            {
                "latitude": 52.631785,
                "longitude": 13.376357
            },
            {
                "latitude": 52.631941,
                "longitude": 13.376533
            },
            {
                "latitude": 52.632017,
                "longitude": 13.376516
            },
            {
                "latitude": 52.63212,
                "longitude": 13.37645
            },
            {
                "latitude": 52.632142,
                "longitude": 13.376472
            },
            {
                "latitude": 52.632132,
                "longitude": 13.376639
            },
            {
                "latitude": 52.632156,
                "longitude": 13.376755
            },
            {
                "latitude": 52.632163,
                "longitude": 13.376814
            },
            {
                "latitude": 52.632177,
                "longitude": 13.376869
            },
            {
                "latitude": 52.632212,
                "longitude": 13.376905
            },
            {
                "latitude": 52.632258,
                "longitude": 13.376914
            },
            {
                "latitude": 52.632289,
                "longitude": 13.376884
            },
            {
                "latitude": 52.632388,
                "longitude": 13.376613
            },
            {
                "latitude": 52.632414,
                "longitude": 13.376561
            },
            {
                "latitude": 52.632457,
                "longitude": 13.376596
            },
            {
                "latitude": 52.632454,
                "longitude": 13.376659
            },
            {
                "latitude": 52.632443,
                "longitude": 13.376731
            },
            {
                "latitude": 52.63245,
                "longitude": 13.376795
            },
            {
                "latitude": 52.63251,
                "longitude": 13.377035
            },
            {
                "latitude": 52.632553,
                "longitude": 13.377118
            },
            {
                "latitude": 52.632672,
                "longitude": 13.37719
            },
            {
                "latitude": 52.632684,
                "longitude": 13.377188
            },
            {
                "latitude": 52.632739,
                "longitude": 13.377137
            },
            {
                "latitude": 52.632824,
                "longitude": 13.377058
            },
            {
                "latitude": 52.632837,
                "longitude": 13.376999
            },
            {
                "latitude": 52.632796,
                "longitude": 13.37687
            },
            {
                "latitude": 52.632783,
                "longitude": 13.37679
            },
            {
                "latitude": 52.632855,
                "longitude": 13.376768
            },
            {
                "latitude": 52.632917,
                "longitude": 13.376791
            },
            {
                "latitude": 52.632997,
                "longitude": 13.376912
            },
            {
                "latitude": 52.633033,
                "longitude": 13.376996
            },
            {
                "latitude": 52.633078,
                "longitude": 13.377077
            },
            {
                "latitude": 52.633142,
                "longitude": 13.377138
            },
            {
                "latitude": 52.633189,
                "longitude": 13.377274
            },
            {
                "latitude": 52.633141,
                "longitude": 13.377378
            },
            {
                "latitude": 52.633073,
                "longitude": 13.377617
            },
            {
                "latitude": 52.633185,
                "longitude": 13.377734
            },
            {
                "latitude": 52.633282,
                "longitude": 13.377698
            },
            {
                "latitude": 52.63339,
                "longitude": 13.377683
            },
            {
                "latitude": 52.633989,
                "longitude": 13.378246
            },
            {
                "latitude": 52.634124,
                "longitude": 13.378457
            },
            {
                "latitude": 52.634257,
                "longitude": 13.378648
            },
            {
                "latitude": 52.634355,
                "longitude": 13.378708
            },
            {
                "latitude": 52.633875,
                "longitude": 13.379403
            },
            {
                "latitude": 52.634097,
                "longitude": 13.379784
            },
            {
                "latitude": 52.634279,
                "longitude": 13.380102
            },
            {
                "latitude": 52.634409,
                "longitude": 13.379966
            },
            {
                "latitude": 52.634383,
                "longitude": 13.380075
            },
            {
                "latitude": 52.634402,
                "longitude": 13.38014
            },
            {
                "latitude": 52.63444,
                "longitude": 13.38028
            },
            {
                "latitude": 52.634518,
                "longitude": 13.380575
            },
            {
                "latitude": 52.634788,
                "longitude": 13.381357
            },
            {
                "latitude": 52.634868,
                "longitude": 13.381586
            },
            {
                "latitude": 52.635218,
                "longitude": 13.382857
            },
            {
                "latitude": 52.635746,
                "longitude": 13.38269
            },
            {
                "latitude": 52.635952,
                "longitude": 13.38193
            },
            {
                "latitude": 52.636022,
                "longitude": 13.382063
            },
            {
                "latitude": 52.636083,
                "longitude": 13.382049
            },
            {
                "latitude": 52.636157,
                "longitude": 13.382008
            },
            {
                "latitude": 52.636217,
                "longitude": 13.381927
            },
            {
                "latitude": 52.636342,
                "longitude": 13.381827
            },
            {
                "latitude": 52.636398,
                "longitude": 13.381811
            },
            {
                "latitude": 52.636376,
                "longitude": 13.381898
            },
            {
                "latitude": 52.636311,
                "longitude": 13.382029
            },
            {
                "latitude": 52.636339,
                "longitude": 13.382129
            },
            {
                "latitude": 52.636401,
                "longitude": 13.382158
            },
            {
                "latitude": 52.63644,
                "longitude": 13.382167
            },
            {
                "latitude": 52.636474,
                "longitude": 13.382188
            },
            {
                "latitude": 52.63645,
                "longitude": 13.382217
            },
            {
                "latitude": 52.63644,
                "longitude": 13.382228
            },
            {
                "latitude": 52.636427,
                "longitude": 13.382267
            },
            {
                "latitude": 52.636419,
                "longitude": 13.382344
            },
            {
                "latitude": 52.636452,
                "longitude": 13.382405
            },
            {
                "latitude": 52.63646,
                "longitude": 13.382484
            },
            {
                "latitude": 52.636458,
                "longitude": 13.382523
            },
            {
                "latitude": 52.636454,
                "longitude": 13.382589
            },
            {
                "latitude": 52.636435,
                "longitude": 13.382687
            },
            {
                "latitude": 52.636418,
                "longitude": 13.382741
            },
            {
                "latitude": 52.636374,
                "longitude": 13.382815
            },
            {
                "latitude": 52.636363,
                "longitude": 13.382838
            },
            {
                "latitude": 52.636354,
                "longitude": 13.382868
            },
            {
                "latitude": 52.636345,
                "longitude": 13.382908
            },
            {
                "latitude": 52.636351,
                "longitude": 13.382958
            },
            {
                "latitude": 52.636369,
                "longitude": 13.383021
            },
            {
                "latitude": 52.636426,
                "longitude": 13.383074
            },
            {
                "latitude": 52.636488,
                "longitude": 13.383122
            },
            {
                "latitude": 52.63653,
                "longitude": 13.383165
            },
            {
                "latitude": 52.636588,
                "longitude": 13.383214
            },
            {
                "latitude": 52.636613,
                "longitude": 13.383235
            },
            {
                "latitude": 52.636634,
                "longitude": 13.383283
            },
            {
                "latitude": 52.636637,
                "longitude": 13.383327
            },
            {
                "latitude": 52.636613,
                "longitude": 13.383369
            },
            {
                "latitude": 52.636541,
                "longitude": 13.383412
            },
            {
                "latitude": 52.63654,
                "longitude": 13.383413
            },
            {
                "latitude": 52.636454,
                "longitude": 13.383459
            },
            {
                "latitude": 52.636435,
                "longitude": 13.383498
            },
            {
                "latitude": 52.636425,
                "longitude": 13.383566
            },
            {
                "latitude": 52.636455,
                "longitude": 13.383758
            },
            {
                "latitude": 52.636473,
                "longitude": 13.383822
            },
            {
                "latitude": 52.636483,
                "longitude": 13.38389
            },
            {
                "latitude": 52.636463,
                "longitude": 13.383934
            },
            {
                "latitude": 52.636442,
                "longitude": 13.383936
            },
            {
                "latitude": 52.63641,
                "longitude": 13.383902
            },
            {
                "latitude": 52.636388,
                "longitude": 13.383849
            },
            {
                "latitude": 52.636356,
                "longitude": 13.383831
            },
            {
                "latitude": 52.636323,
                "longitude": 13.383835
            },
            {
                "latitude": 52.636281,
                "longitude": 13.38387
            },
            {
                "latitude": 52.636258,
                "longitude": 13.383903
            },
            {
                "latitude": 52.63623,
                "longitude": 13.383933
            },
            {
                "latitude": 52.636207,
                "longitude": 13.383965
            },
            {
                "latitude": 52.636185,
                "longitude": 13.384027
            },
            {
                "latitude": 52.636194,
                "longitude": 13.384092
            },
            {
                "latitude": 52.636203,
                "longitude": 13.384142
            },
            {
                "latitude": 52.636231,
                "longitude": 13.384207
            },
            {
                "latitude": 52.636271,
                "longitude": 13.384241
            },
            {
                "latitude": 52.636325,
                "longitude": 13.384253
            },
            {
                "latitude": 52.636358,
                "longitude": 13.384256
            },
            {
                "latitude": 52.636382,
                "longitude": 13.384269
            },
            {
                "latitude": 52.636392,
                "longitude": 13.384307
            },
            {
                "latitude": 52.63638,
                "longitude": 13.384345
            },
            {
                "latitude": 52.636361,
                "longitude": 13.384367
            },
            {
                "latitude": 52.636335,
                "longitude": 13.384385
            },
            {
                "latitude": 52.636275,
                "longitude": 13.384423
            },
            {
                "latitude": 52.63626,
                "longitude": 13.384447
            },
            {
                "latitude": 52.636253,
                "longitude": 13.38446
            },
            {
                "latitude": 52.636247,
                "longitude": 13.384485
            },
            {
                "latitude": 52.636245,
                "longitude": 13.384529
            },
            {
                "latitude": 52.636261,
                "longitude": 13.384568
            },
            {
                "latitude": 52.636295,
                "longitude": 13.384598
            },
            {
                "latitude": 52.636426,
                "longitude": 13.384662
            },
            {
                "latitude": 52.63644,
                "longitude": 13.384697
            },
            {
                "latitude": 52.636449,
                "longitude": 13.384761
            },
            {
                "latitude": 52.636442,
                "longitude": 13.384786
            },
            {
                "latitude": 52.636422,
                "longitude": 13.384813
            },
            {
                "latitude": 52.636353,
                "longitude": 13.384844
            },
            {
                "latitude": 52.636324,
                "longitude": 13.38487
            },
            {
                "latitude": 52.636293,
                "longitude": 13.384913
            },
            {
                "latitude": 52.636269,
                "longitude": 13.384968
            },
            {
                "latitude": 52.636262,
                "longitude": 13.385005
            },
            {
                "latitude": 52.636261,
                "longitude": 13.385045
            },
            {
                "latitude": 52.636265,
                "longitude": 13.385081
            },
            {
                "latitude": 52.636275,
                "longitude": 13.385113
            },
            {
                "latitude": 52.636296,
                "longitude": 13.385159
            },
            {
                "latitude": 52.636326,
                "longitude": 13.385196
            },
            {
                "latitude": 52.63635,
                "longitude": 13.385211
            },
            {
                "latitude": 52.636405,
                "longitude": 13.385204
            },
            {
                "latitude": 52.636427,
                "longitude": 13.385173
            },
            {
                "latitude": 52.636449,
                "longitude": 13.385129
            },
            {
                "latitude": 52.636454,
                "longitude": 13.385121
            },
            {
                "latitude": 52.636475,
                "longitude": 13.385097
            },
            {
                "latitude": 52.636489,
                "longitude": 13.385094
            },
            {
                "latitude": 52.63652,
                "longitude": 13.38515
            },
            {
                "latitude": 52.636542,
                "longitude": 13.38522
            },
            {
                "latitude": 52.636572,
                "longitude": 13.385336
            },
            {
                "latitude": 52.636594,
                "longitude": 13.385388
            },
            {
                "latitude": 52.636613,
                "longitude": 13.385441
            },
            {
                "latitude": 52.636629,
                "longitude": 13.385529
            },
            {
                "latitude": 52.636618,
                "longitude": 13.38558
            },
            {
                "latitude": 52.636584,
                "longitude": 13.38569
            },
            {
                "latitude": 52.636581,
                "longitude": 13.385736
            },
            {
                "latitude": 52.63659,
                "longitude": 13.385767
            },
            {
                "latitude": 52.636602,
                "longitude": 13.385797
            },
            {
                "latitude": 52.636697,
                "longitude": 13.385988
            },
            {
                "latitude": 52.636783,
                "longitude": 13.386119
            },
            {
                "latitude": 52.636779,
                "longitude": 13.386197
            },
            {
                "latitude": 52.636751,
                "longitude": 13.386249
            },
            {
                "latitude": 52.636737,
                "longitude": 13.386293
            },
            {
                "latitude": 52.636733,
                "longitude": 13.386328
            },
            {
                "latitude": 52.636744,
                "longitude": 13.386374
            },
            {
                "latitude": 52.636777,
                "longitude": 13.386413
            },
            {
                "latitude": 52.636824,
                "longitude": 13.386406
            },
            {
                "latitude": 52.636875,
                "longitude": 13.386352
            },
            {
                "latitude": 52.636905,
                "longitude": 13.386348
            },
            {
                "latitude": 52.636928,
                "longitude": 13.386358
            },
            {
                "latitude": 52.636929,
                "longitude": 13.386391
            },
            {
                "latitude": 52.636913,
                "longitude": 13.386429
            },
            {
                "latitude": 52.636881,
                "longitude": 13.386466
            },
            {
                "latitude": 52.636871,
                "longitude": 13.386508
            },
            {
                "latitude": 52.636872,
                "longitude": 13.386534
            },
            {
                "latitude": 52.636893,
                "longitude": 13.38657
            },
            {
                "latitude": 52.636923,
                "longitude": 13.386608
            },
            {
                "latitude": 52.636974,
                "longitude": 13.386627
            },
            {
                "latitude": 52.637003,
                "longitude": 13.386652
            },
            {
                "latitude": 52.637023,
                "longitude": 13.386693
            },
            {
                "latitude": 52.637023,
                "longitude": 13.386749
            },
            {
                "latitude": 52.637004,
                "longitude": 13.386821
            },
            {
                "latitude": 52.637003,
                "longitude": 13.386825
            },
            {
                "latitude": 52.636983,
                "longitude": 13.386886
            },
            {
                "latitude": 52.636975,
                "longitude": 13.386951
            },
            {
                "latitude": 52.636979,
                "longitude": 13.387007
            },
            {
                "latitude": 52.636988,
                "longitude": 13.387054
            },
            {
                "latitude": 52.637006,
                "longitude": 13.387101
            },
            {
                "latitude": 52.637029,
                "longitude": 13.387122
            },
            {
                "latitude": 52.637062,
                "longitude": 13.387172
            },
            {
                "latitude": 52.6371,
                "longitude": 13.387284
            },
            {
                "latitude": 52.637115,
                "longitude": 13.387334
            },
            {
                "latitude": 52.637154,
                "longitude": 13.387439
            },
            {
                "latitude": 52.637175,
                "longitude": 13.38749
            },
            {
                "latitude": 52.637204,
                "longitude": 13.387535
            },
            {
                "latitude": 52.637222,
                "longitude": 13.38757
            },
            {
                "latitude": 52.637239,
                "longitude": 13.387618
            },
            {
                "latitude": 52.637239,
                "longitude": 13.387676
            },
            {
                "latitude": 52.637205,
                "longitude": 13.387791
            },
            {
                "latitude": 52.637175,
                "longitude": 13.387943
            },
            {
                "latitude": 52.63716,
                "longitude": 13.388069
            },
            {
                "latitude": 52.637163,
                "longitude": 13.388175
            },
            {
                "latitude": 52.637177,
                "longitude": 13.388228
            },
            {
                "latitude": 52.637224,
                "longitude": 13.388315
            },
            {
                "latitude": 52.637256,
                "longitude": 13.388334
            },
            {
                "latitude": 52.637285,
                "longitude": 13.388346
            },
            {
                "latitude": 52.637311,
                "longitude": 13.388344
            },
            {
                "latitude": 52.637361,
                "longitude": 13.38833
            },
            {
                "latitude": 52.637385,
                "longitude": 13.388314
            },
            {
                "latitude": 52.637419,
                "longitude": 13.388304
            },
            {
                "latitude": 52.637451,
                "longitude": 13.388369
            },
            {
                "latitude": 52.637594,
                "longitude": 13.388619
            },
            {
                "latitude": 52.637605,
                "longitude": 13.388656
            },
            {
                "latitude": 52.637595,
                "longitude": 13.388971
            },
            {
                "latitude": 52.637611,
                "longitude": 13.389151
            },
            {
                "latitude": 52.637625,
                "longitude": 13.389203
            },
            {
                "latitude": 52.637647,
                "longitude": 13.389215
            },
            {
                "latitude": 52.637674,
                "longitude": 13.389212
            },
            {
                "latitude": 52.637707,
                "longitude": 13.389179
            },
            {
                "latitude": 52.637724,
                "longitude": 13.389133
            },
            {
                "latitude": 52.637839,
                "longitude": 13.388938
            },
            {
                "latitude": 52.63786,
                "longitude": 13.388942
            },
            {
                "latitude": 52.637878,
                "longitude": 13.389022
            },
            {
                "latitude": 52.637852,
                "longitude": 13.389137
            },
            {
                "latitude": 52.637851,
                "longitude": 13.389238
            },
            {
                "latitude": 52.637856,
                "longitude": 13.389275
            },
            {
                "latitude": 52.637876,
                "longitude": 13.389313
            },
            {
                "latitude": 52.637894,
                "longitude": 13.389328
            },
            {
                "latitude": 52.637955,
                "longitude": 13.389326
            },
            {
                "latitude": 52.638014,
                "longitude": 13.389259
            },
            {
                "latitude": 52.638112,
                "longitude": 13.389072
            },
            {
                "latitude": 52.638131,
                "longitude": 13.389059
            },
            {
                "latitude": 52.638149,
                "longitude": 13.389073
            },
            {
                "latitude": 52.638195,
                "longitude": 13.389265
            },
            {
                "latitude": 52.638252,
                "longitude": 13.389354
            },
            {
                "latitude": 52.63836,
                "longitude": 13.389449
            },
            {
                "latitude": 52.638471,
                "longitude": 13.38952
            },
            {
                "latitude": 52.63852,
                "longitude": 13.389523
            },
            {
                "latitude": 52.63858,
                "longitude": 13.389563
            },
            {
                "latitude": 52.638639,
                "longitude": 13.389679
            },
            {
                "latitude": 52.638781,
                "longitude": 13.389816
            },
            {
                "latitude": 52.638848,
                "longitude": 13.389817
            },
            {
                "latitude": 52.638836,
                "longitude": 13.389735
            },
            {
                "latitude": 52.638812,
                "longitude": 13.389467
            },
            {
                "latitude": 52.638837,
                "longitude": 13.389437
            },
            {
                "latitude": 52.638881,
                "longitude": 13.389488
            },
            {
                "latitude": 52.638896,
                "longitude": 13.38955
            },
            {
                "latitude": 52.638879,
                "longitude": 13.389667
            },
            {
                "latitude": 52.638902,
                "longitude": 13.389759
            },
            {
                "latitude": 52.638915,
                "longitude": 13.389722
            },
            {
                "latitude": 52.638946,
                "longitude": 13.389605
            },
            {
                "latitude": 52.638988,
                "longitude": 13.389588
            },
            {
                "latitude": 52.639019,
                "longitude": 13.389604
            },
            {
                "latitude": 52.639056,
                "longitude": 13.389777
            },
            {
                "latitude": 52.639074,
                "longitude": 13.38989
            },
            {
                "latitude": 52.639123,
                "longitude": 13.389932
            },
            {
                "latitude": 52.639146,
                "longitude": 13.389921
            },
            {
                "latitude": 52.639195,
                "longitude": 13.389842
            },
            {
                "latitude": 52.639225,
                "longitude": 13.38975
            },
            {
                "latitude": 52.639266,
                "longitude": 13.389711
            },
            {
                "latitude": 52.639301,
                "longitude": 13.389669
            },
            {
                "latitude": 52.639318,
                "longitude": 13.389645
            },
            {
                "latitude": 52.639348,
                "longitude": 13.389621
            },
            {
                "latitude": 52.639373,
                "longitude": 13.389611
            },
            {
                "latitude": 52.639386,
                "longitude": 13.389633
            },
            {
                "latitude": 52.639394,
                "longitude": 13.389674
            },
            {
                "latitude": 52.639385,
                "longitude": 13.389823
            },
            {
                "latitude": 52.639399,
                "longitude": 13.389869
            },
            {
                "latitude": 52.639479,
                "longitude": 13.38989
            },
            {
                "latitude": 52.639599,
                "longitude": 13.390065
            },
            {
                "latitude": 52.639676,
                "longitude": 13.390151
            },
            {
                "latitude": 52.639746,
                "longitude": 13.390253
            },
            {
                "latitude": 52.639811,
                "longitude": 13.390362
            },
            {
                "latitude": 52.639859,
                "longitude": 13.39046
            },
            {
                "latitude": 52.639875,
                "longitude": 13.3905
            },
            {
                "latitude": 52.639892,
                "longitude": 13.390545
            },
            {
                "latitude": 52.639915,
                "longitude": 13.390605
            },
            {
                "latitude": 52.639955,
                "longitude": 13.390522
            },
            {
                "latitude": 52.639985,
                "longitude": 13.390386
            },
            {
                "latitude": 52.640046,
                "longitude": 13.390372
            },
            {
                "latitude": 52.640099,
                "longitude": 13.390446
            },
            {
                "latitude": 52.640112,
                "longitude": 13.390457
            },
            {
                "latitude": 52.640122,
                "longitude": 13.390457
            },
            {
                "latitude": 52.640146,
                "longitude": 13.390446
            },
            {
                "latitude": 52.640298,
                "longitude": 13.390311
            },
            {
                "latitude": 52.640393,
                "longitude": 13.390188
            },
            {
                "latitude": 52.640438,
                "longitude": 13.390104
            },
            {
                "latitude": 52.640478,
                "longitude": 13.390006
            },
            {
                "latitude": 52.640507,
                "longitude": 13.389925
            },
            {
                "latitude": 52.640539,
                "longitude": 13.389909
            },
            {
                "latitude": 52.640549,
                "longitude": 13.38996
            },
            {
                "latitude": 52.640515,
                "longitude": 13.390062
            },
            {
                "latitude": 52.640509,
                "longitude": 13.390133
            },
            {
                "latitude": 52.640533,
                "longitude": 13.390166
            },
            {
                "latitude": 52.640625,
                "longitude": 13.390208
            },
            {
                "latitude": 52.640698,
                "longitude": 13.390242
            },
            {
                "latitude": 52.64073,
                "longitude": 13.390308
            },
            {
                "latitude": 52.640754,
                "longitude": 13.39034
            },
            {
                "latitude": 52.640782,
                "longitude": 13.390378
            },
            {
                "latitude": 52.640798,
                "longitude": 13.390388
            },
            {
                "latitude": 52.640826,
                "longitude": 13.390406
            },
            {
                "latitude": 52.640852,
                "longitude": 13.390399
            },
            {
                "latitude": 52.640874,
                "longitude": 13.390355
            },
            {
                "latitude": 52.640874,
                "longitude": 13.390279
            },
            {
                "latitude": 52.640867,
                "longitude": 13.390231
            },
            {
                "latitude": 52.640843,
                "longitude": 13.390165
            },
            {
                "latitude": 52.64084,
                "longitude": 13.390115
            },
            {
                "latitude": 52.640873,
                "longitude": 13.390117
            },
            {
                "latitude": 52.640907,
                "longitude": 13.390138
            },
            {
                "latitude": 52.640932,
                "longitude": 13.390123
            },
            {
                "latitude": 52.640952,
                "longitude": 13.390097
            },
            {
                "latitude": 52.640963,
                "longitude": 13.390071
            },
            {
                "latitude": 52.640994,
                "longitude": 13.389912
            },
            {
                "latitude": 52.641016,
                "longitude": 13.38991
            },
            {
                "latitude": 52.641093,
                "longitude": 13.390001
            },
            {
                "latitude": 52.641185,
                "longitude": 13.390048
            },
            {
                "latitude": 52.641195,
                "longitude": 13.389982
            },
            {
                "latitude": 52.641225,
                "longitude": 13.389684
            },
            {
                "latitude": 52.641375,
                "longitude": 13.389676
            },
            {
                "latitude": 52.641453,
                "longitude": 13.389652
            },
            {
                "latitude": 52.641521,
                "longitude": 13.389657
            },
            {
                "latitude": 52.641522,
                "longitude": 13.389884
            },
            {
                "latitude": 52.641422,
                "longitude": 13.389817
            },
            {
                "latitude": 52.641347,
                "longitude": 13.390181
            },
            {
                "latitude": 52.64138,
                "longitude": 13.390224
            },
            {
                "latitude": 52.641401,
                "longitude": 13.390292
            },
            {
                "latitude": 52.641435,
                "longitude": 13.390336
            },
            {
                "latitude": 52.641465,
                "longitude": 13.390378
            },
            {
                "latitude": 52.641505,
                "longitude": 13.390393
            },
            {
                "latitude": 52.641529,
                "longitude": 13.390383
            },
            {
                "latitude": 52.641543,
                "longitude": 13.39036
            },
            {
                "latitude": 52.641554,
                "longitude": 13.390334
            },
            {
                "latitude": 52.641551,
                "longitude": 13.390269
            },
            {
                "latitude": 52.641529,
                "longitude": 13.390186
            },
            {
                "latitude": 52.641499,
                "longitude": 13.3901
            },
            {
                "latitude": 52.641529,
                "longitude": 13.390063
            },
            {
                "latitude": 52.64157,
                "longitude": 13.390044
            },
            {
                "latitude": 52.64164,
                "longitude": 13.39008
            },
            {
                "latitude": 52.641693,
                "longitude": 13.390137
            },
            {
                "latitude": 52.64175,
                "longitude": 13.390168
            },
            {
                "latitude": 52.64177,
                "longitude": 13.390209
            },
            {
                "latitude": 52.641782,
                "longitude": 13.390266
            },
            {
                "latitude": 52.64179,
                "longitude": 13.390401
            },
            {
                "latitude": 52.641812,
                "longitude": 13.390452
            },
            {
                "latitude": 52.641824,
                "longitude": 13.390462
            },
            {
                "latitude": 52.641851,
                "longitude": 13.390462
            },
            {
                "latitude": 52.641882,
                "longitude": 13.390428
            },
            {
                "latitude": 52.64189,
                "longitude": 13.390383
            },
            {
                "latitude": 52.641889,
                "longitude": 13.39026
            },
            {
                "latitude": 52.641915,
                "longitude": 13.390297
            },
            {
                "latitude": 52.64195,
                "longitude": 13.390313
            },
            {
                "latitude": 52.64198,
                "longitude": 13.390282
            },
            {
                "latitude": 52.641999,
                "longitude": 13.390238
            },
            {
                "latitude": 52.642154,
                "longitude": 13.390204
            },
            {
                "latitude": 52.642165,
                "longitude": 13.390232
            },
            {
                "latitude": 52.642151,
                "longitude": 13.39025
            },
            {
                "latitude": 52.642141,
                "longitude": 13.390266
            },
            {
                "latitude": 52.642109,
                "longitude": 13.390296
            },
            {
                "latitude": 52.642096,
                "longitude": 13.390331
            },
            {
                "latitude": 52.642097,
                "longitude": 13.390366
            },
            {
                "latitude": 52.642108,
                "longitude": 13.390414
            },
            {
                "latitude": 52.642132,
                "longitude": 13.39047
            },
            {
                "latitude": 52.642154,
                "longitude": 13.390547
            },
            {
                "latitude": 52.642175,
                "longitude": 13.390582
            },
            {
                "latitude": 52.642193,
                "longitude": 13.390589
            },
            {
                "latitude": 52.642244,
                "longitude": 13.390566
            },
            {
                "latitude": 52.642315,
                "longitude": 13.390431
            },
            {
                "latitude": 52.642398,
                "longitude": 13.390184
            },
            {
                "latitude": 52.642436,
                "longitude": 13.390144
            },
            {
                "latitude": 52.64248,
                "longitude": 13.390309
            },
            {
                "latitude": 52.642477,
                "longitude": 13.390415
            },
            {
                "latitude": 52.642421,
                "longitude": 13.390604
            },
            {
                "latitude": 52.642404,
                "longitude": 13.390773
            },
            {
                "latitude": 52.642412,
                "longitude": 13.390807
            },
            {
                "latitude": 52.642472,
                "longitude": 13.390896
            },
            {
                "latitude": 52.642538,
                "longitude": 13.390912
            },
            {
                "latitude": 52.642598,
                "longitude": 13.390856
            },
            {
                "latitude": 52.642616,
                "longitude": 13.390672
            },
            {
                "latitude": 52.642621,
                "longitude": 13.390665
            },
            {
                "latitude": 52.642633,
                "longitude": 13.390676
            },
            {
                "latitude": 52.642655,
                "longitude": 13.390699
            },
            {
                "latitude": 52.642731,
                "longitude": 13.390758
            },
            {
                "latitude": 52.642794,
                "longitude": 13.390865
            },
            {
                "latitude": 52.642893,
                "longitude": 13.390938
            },
            {
                "latitude": 52.642918,
                "longitude": 13.391009
            },
            {
                "latitude": 52.642959,
                "longitude": 13.391063
            },
            {
                "latitude": 52.64307,
                "longitude": 13.39115
            },
            {
                "latitude": 52.643184,
                "longitude": 13.391106
            },
            {
                "latitude": 52.643211,
                "longitude": 13.391116
            },
            {
                "latitude": 52.643166,
                "longitude": 13.391203
            },
            {
                "latitude": 52.643161,
                "longitude": 13.391253
            },
            {
                "latitude": 52.643178,
                "longitude": 13.391303
            },
            {
                "latitude": 52.64334,
                "longitude": 13.391339
            },
            {
                "latitude": 52.643548,
                "longitude": 13.391299
            },
            {
                "latitude": 52.643552,
                "longitude": 13.391331
            },
            {
                "latitude": 52.643496,
                "longitude": 13.391505
            },
            {
                "latitude": 52.643453,
                "longitude": 13.39157
            },
            {
                "latitude": 52.643392,
                "longitude": 13.391833
            },
            {
                "latitude": 52.643388,
                "longitude": 13.391897
            },
            {
                "latitude": 52.643411,
                "longitude": 13.391963
            },
            {
                "latitude": 52.643475,
                "longitude": 13.391972
            },
            {
                "latitude": 52.64346,
                "longitude": 13.392011
            },
            {
                "latitude": 52.643402,
                "longitude": 13.392005
            },
            {
                "latitude": 52.643365,
                "longitude": 13.391962
            },
            {
                "latitude": 52.643319,
                "longitude": 13.391948
            },
            {
                "latitude": 52.643293,
                "longitude": 13.391975
            },
            {
                "latitude": 52.643234,
                "longitude": 13.392103
            },
            {
                "latitude": 52.643237,
                "longitude": 13.392206
            },
            {
                "latitude": 52.643251,
                "longitude": 13.392225
            },
            {
                "latitude": 52.643276,
                "longitude": 13.392246
            },
            {
                "latitude": 52.64333,
                "longitude": 13.392265
            },
            {
                "latitude": 52.643403,
                "longitude": 13.392249
            },
            {
                "latitude": 52.643479,
                "longitude": 13.392224
            },
            {
                "latitude": 52.643522,
                "longitude": 13.392242
            },
            {
                "latitude": 52.643524,
                "longitude": 13.392246
            },
            {
                "latitude": 52.643572,
                "longitude": 13.39231
            },
            {
                "latitude": 52.643652,
                "longitude": 13.392287
            },
            {
                "latitude": 52.643653,
                "longitude": 13.392233
            },
            {
                "latitude": 52.643639,
                "longitude": 13.39218
            },
            {
                "latitude": 52.643601,
                "longitude": 13.392129
            },
            {
                "latitude": 52.643577,
                "longitude": 13.392068
            },
            {
                "latitude": 52.643573,
                "longitude": 13.391872
            },
            {
                "latitude": 52.64358,
                "longitude": 13.391692
            },
            {
                "latitude": 52.643608,
                "longitude": 13.391598
            },
            {
                "latitude": 52.643633,
                "longitude": 13.391499
            },
            {
                "latitude": 52.643661,
                "longitude": 13.39153
            },
            {
                "latitude": 52.643717,
                "longitude": 13.391738
            },
            {
                "latitude": 52.643724,
                "longitude": 13.391862
            },
            {
                "latitude": 52.6437,
                "longitude": 13.391975
            },
            {
                "latitude": 52.643697,
                "longitude": 13.391994
            },
            {
                "latitude": 52.643684,
                "longitude": 13.392094
            },
            {
                "latitude": 52.643687,
                "longitude": 13.392205
            },
            {
                "latitude": 52.643705,
                "longitude": 13.392286
            },
            {
                "latitude": 52.643742,
                "longitude": 13.392294
            },
            {
                "latitude": 52.643809,
                "longitude": 13.39226
            },
            {
                "latitude": 52.643827,
                "longitude": 13.392205
            },
            {
                "latitude": 52.643827,
                "longitude": 13.392126
            },
            {
                "latitude": 52.643837,
                "longitude": 13.392043
            },
            {
                "latitude": 52.643839,
                "longitude": 13.39201
            },
            {
                "latitude": 52.643838,
                "longitude": 13.391957
            },
            {
                "latitude": 52.643828,
                "longitude": 13.391773
            },
            {
                "latitude": 52.643841,
                "longitude": 13.391743
            },
            {
                "latitude": 52.643913,
                "longitude": 13.391813
            },
            {
                "latitude": 52.644003,
                "longitude": 13.39206
            },
            {
                "latitude": 52.644014,
                "longitude": 13.392144
            },
            {
                "latitude": 52.644045,
                "longitude": 13.392173
            },
            {
                "latitude": 52.64408,
                "longitude": 13.392182
            },
            {
                "latitude": 52.644117,
                "longitude": 13.392184
            },
            {
                "latitude": 52.644141,
                "longitude": 13.392162
            },
            {
                "latitude": 52.644153,
                "longitude": 13.392094
            },
            {
                "latitude": 52.644148,
                "longitude": 13.392037
            },
            {
                "latitude": 52.644128,
                "longitude": 13.391955
            },
            {
                "latitude": 52.644109,
                "longitude": 13.391897
            },
            {
                "latitude": 52.644144,
                "longitude": 13.391869
            },
            {
                "latitude": 52.644199,
                "longitude": 13.391828
            },
            {
                "latitude": 52.644227,
                "longitude": 13.391841
            },
            {
                "latitude": 52.644244,
                "longitude": 13.391907
            },
            {
                "latitude": 52.644262,
                "longitude": 13.391959
            },
            {
                "latitude": 52.64428,
                "longitude": 13.391982
            },
            {
                "latitude": 52.644322,
                "longitude": 13.392011
            },
            {
                "latitude": 52.644357,
                "longitude": 13.392015
            },
            {
                "latitude": 52.644439,
                "longitude": 13.391954
            },
            {
                "latitude": 52.644461,
                "longitude": 13.391958
            },
            {
                "latitude": 52.644481,
                "longitude": 13.392017
            },
            {
                "latitude": 52.644422,
                "longitude": 13.392072
            },
            {
                "latitude": 52.644377,
                "longitude": 13.392089
            },
            {
                "latitude": 52.644356,
                "longitude": 13.392127
            },
            {
                "latitude": 52.644348,
                "longitude": 13.39217
            },
            {
                "latitude": 52.644367,
                "longitude": 13.392281
            },
            {
                "latitude": 52.64438,
                "longitude": 13.392309
            },
            {
                "latitude": 52.644404,
                "longitude": 13.392328
            },
            {
                "latitude": 52.644439,
                "longitude": 13.392312
            },
            {
                "latitude": 52.644477,
                "longitude": 13.392262
            },
            {
                "latitude": 52.644603,
                "longitude": 13.391984
            },
            {
                "latitude": 52.644693,
                "longitude": 13.391924
            },
            {
                "latitude": 52.644751,
                "longitude": 13.39191
            },
            {
                "latitude": 52.644791,
                "longitude": 13.392029
            },
            {
                "latitude": 52.644822,
                "longitude": 13.392091
            },
            {
                "latitude": 52.644816,
                "longitude": 13.392155
            },
            {
                "latitude": 52.644776,
                "longitude": 13.392242
            },
            {
                "latitude": 52.644762,
                "longitude": 13.392331
            },
            {
                "latitude": 52.644764,
                "longitude": 13.39235
            },
            {
                "latitude": 52.644769,
                "longitude": 13.392375
            },
            {
                "latitude": 52.644783,
                "longitude": 13.392403
            },
            {
                "latitude": 52.644804,
                "longitude": 13.392423
            },
            {
                "latitude": 52.644889,
                "longitude": 13.392405
            },
            {
                "latitude": 52.644962,
                "longitude": 13.392364
            },
            {
                "latitude": 52.644984,
                "longitude": 13.392383
            },
            {
                "latitude": 52.645097,
                "longitude": 13.392527
            },
            {
                "latitude": 52.645148,
                "longitude": 13.392811
            },
            {
                "latitude": 52.645172,
                "longitude": 13.392879
            },
            {
                "latitude": 52.645233,
                "longitude": 13.392946
            },
            {
                "latitude": 52.645265,
                "longitude": 13.392923
            },
            {
                "latitude": 52.645308,
                "longitude": 13.39272
            },
            {
                "latitude": 52.645379,
                "longitude": 13.392778
            },
            {
                "latitude": 52.645468,
                "longitude": 13.392847
            },
            {
                "latitude": 52.645377,
                "longitude": 13.392826
            },
            {
                "latitude": 52.645323,
                "longitude": 13.392846
            },
            {
                "latitude": 52.645314,
                "longitude": 13.393041
            },
            {
                "latitude": 52.645411,
                "longitude": 13.393173
            },
            {
                "latitude": 52.645562,
                "longitude": 13.392927
            },
            {
                "latitude": 52.645644,
                "longitude": 13.393001
            },
            {
                "latitude": 52.645706,
                "longitude": 13.393197
            },
            {
                "latitude": 52.645736,
                "longitude": 13.393236
            },
            {
                "latitude": 52.645759,
                "longitude": 13.393266
            },
            {
                "latitude": 52.645798,
                "longitude": 13.393299
            },
            {
                "latitude": 52.645834,
                "longitude": 13.39326
            },
            {
                "latitude": 52.645859,
                "longitude": 13.393203
            },
            {
                "latitude": 52.64588,
                "longitude": 13.393138
            },
            {
                "latitude": 52.645965,
                "longitude": 13.393145
            },
            {
                "latitude": 52.645989,
                "longitude": 13.39317
            },
            {
                "latitude": 52.646053,
                "longitude": 13.393206
            },
            {
                "latitude": 52.646158,
                "longitude": 13.393345
            },
            {
                "latitude": 52.646177,
                "longitude": 13.393563
            },
            {
                "latitude": 52.646228,
                "longitude": 13.393732
            },
            {
                "latitude": 52.646317,
                "longitude": 13.393864
            },
            {
                "latitude": 52.646402,
                "longitude": 13.39392
            },
            {
                "latitude": 52.646444,
                "longitude": 13.393922
            },
            {
                "latitude": 52.646519,
                "longitude": 13.393842
            },
            {
                "latitude": 52.646611,
                "longitude": 13.393878
            },
            {
                "latitude": 52.646691,
                "longitude": 13.393907
            },
            {
                "latitude": 52.646758,
                "longitude": 13.393957
            },
            {
                "latitude": 52.646788,
                "longitude": 13.39399
            },
            {
                "latitude": 52.646915,
                "longitude": 13.39413
            },
            {
                "latitude": 52.647119,
                "longitude": 13.394298
            },
            {
                "latitude": 52.647184,
                "longitude": 13.39435
            },
            {
                "latitude": 52.647362,
                "longitude": 13.394472
            },
            {
                "latitude": 52.64739,
                "longitude": 13.394478
            },
            {
                "latitude": 52.647533,
                "longitude": 13.394502
            },
            {
                "latitude": 52.647556,
                "longitude": 13.394555
            },
            {
                "latitude": 52.647494,
                "longitude": 13.39492
            },
            {
                "latitude": 52.64744,
                "longitude": 13.395202
            },
            {
                "latitude": 52.647431,
                "longitude": 13.395806
            },
            {
                "latitude": 52.647441,
                "longitude": 13.396076
            },
            {
                "latitude": 52.647429,
                "longitude": 13.396227
            },
            {
                "latitude": 52.647426,
                "longitude": 13.39639
            },
            {
                "latitude": 52.647626,
                "longitude": 13.396699
            },
            {
                "latitude": 52.647694,
                "longitude": 13.396805
            },
            {
                "latitude": 52.647833,
                "longitude": 13.396837
            },
            {
                "latitude": 52.647952,
                "longitude": 13.397003
            },
            {
                "latitude": 52.648023,
                "longitude": 13.397047
            },
            {
                "latitude": 52.648151,
                "longitude": 13.397269
            },
            {
                "latitude": 52.648192,
                "longitude": 13.397382
            },
            {
                "latitude": 52.648221,
                "longitude": 13.397598
            },
            {
                "latitude": 52.648295,
                "longitude": 13.397773
            },
            {
                "latitude": 52.648294,
                "longitude": 13.397801
            },
            {
                "latitude": 52.64829,
                "longitude": 13.397938
            },
            {
                "latitude": 52.648189,
                "longitude": 13.397924
            },
            {
                "latitude": 52.648115,
                "longitude": 13.397908
            },
            {
                "latitude": 52.648094,
                "longitude": 13.397947
            },
            {
                "latitude": 52.647898,
                "longitude": 13.398314
            },
            {
                "latitude": 52.647379,
                "longitude": 13.39929
            },
            {
                "latitude": 52.646899,
                "longitude": 13.400129
            },
            {
                "latitude": 52.646253,
                "longitude": 13.401298
            },
            {
                "latitude": 52.645255,
                "longitude": 13.403118
            },
            {
                "latitude": 52.644863,
                "longitude": 13.403893
            },
            {
                "latitude": 52.644545,
                "longitude": 13.404773
            },
            {
                "latitude": 52.644263,
                "longitude": 13.405506
            },
            {
                "latitude": 52.643847,
                "longitude": 13.406589
            },
            {
                "latitude": 52.643777,
                "longitude": 13.406666
            },
            {
                "latitude": 52.642863,
                "longitude": 13.407691
            },
            {
                "latitude": 52.642764,
                "longitude": 13.407799
            },
            {
                "latitude": 52.642685,
                "longitude": 13.407886
            },
            {
                "latitude": 52.64272,
                "longitude": 13.408069
            },
            {
                "latitude": 52.642842,
                "longitude": 13.408749
            },
            {
                "latitude": 52.643081,
                "longitude": 13.410066
            },
            {
                "latitude": 52.643483,
                "longitude": 13.412291
            },
            {
                "latitude": 52.643078,
                "longitude": 13.412822
            },
            {
                "latitude": 52.642693,
                "longitude": 13.413326
            },
            {
                "latitude": 52.642465,
                "longitude": 13.413632
            },
            {
                "latitude": 52.642483,
                "longitude": 13.413914
            },
            {
                "latitude": 52.642512,
                "longitude": 13.414422
            },
            {
                "latitude": 52.642387,
                "longitude": 13.414735
            },
            {
                "latitude": 52.641779,
                "longitude": 13.414752
            },
            {
                "latitude": 52.641495,
                "longitude": 13.414496
            },
            {
                "latitude": 52.641239,
                "longitude": 13.414259
            },
            {
                "latitude": 52.640644,
                "longitude": 13.415059
            },
            {
                "latitude": 52.640247,
                "longitude": 13.415551
            },
            {
                "latitude": 52.63943,
                "longitude": 13.416559
            },
            {
                "latitude": 52.639268,
                "longitude": 13.416859
            },
            {
                "latitude": 52.639032,
                "longitude": 13.41738
            },
            {
                "latitude": 52.638198,
                "longitude": 13.419158
            },
            {
                "latitude": 52.637763,
                "longitude": 13.420055
            },
            {
                "latitude": 52.637396,
                "longitude": 13.420814
            },
            {
                "latitude": 52.636922,
                "longitude": 13.421696
            },
            {
                "latitude": 52.635468,
                "longitude": 13.424351
            },
            {
                "latitude": 52.635578,
                "longitude": 13.424374
            },
            {
                "latitude": 52.636909,
                "longitude": 13.426612
            },
            {
                "latitude": 52.637151,
                "longitude": 13.42702
            },
            {
                "latitude": 52.637285,
                "longitude": 13.427243
            },
            {
                "latitude": 52.637514,
                "longitude": 13.42763
            },
            {
                "latitude": 52.637483,
                "longitude": 13.428744
            },
            {
                "latitude": 52.637445,
                "longitude": 13.430251
            },
            {
                "latitude": 52.637404,
                "longitude": 13.431818
            },
            {
                "latitude": 52.637379,
                "longitude": 13.432717
            },
            {
                "latitude": 52.637955,
                "longitude": 13.434258
            },
            {
                "latitude": 52.638692,
                "longitude": 13.434075
            },
            {
                "latitude": 52.639243,
                "longitude": 13.433935
            },
            {
                "latitude": 52.640025,
                "longitude": 13.433741
            },
            {
                "latitude": 52.640659,
                "longitude": 13.433587
            },
            {
                "latitude": 52.640845,
                "longitude": 13.433541
            },
            {
                "latitude": 52.641472,
                "longitude": 13.433387
            },
            {
                "latitude": 52.642121,
                "longitude": 13.433505
            },
            {
                "latitude": 52.642125,
                "longitude": 13.433477
            },
            {
                "latitude": 52.642443,
                "longitude": 13.43353
            },
            {
                "latitude": 52.642919,
                "longitude": 13.433656
            },
            {
                "latitude": 52.643229,
                "longitude": 13.433743
            },
            {
                "latitude": 52.643579,
                "longitude": 13.433787
            },
            {
                "latitude": 52.643821,
                "longitude": 13.43382
            },
            {
                "latitude": 52.644007,
                "longitude": 13.43387
            },
            {
                "latitude": 52.644282,
                "longitude": 13.434006
            },
            {
                "latitude": 52.644384,
                "longitude": 13.434486
            },
            {
                "latitude": 52.644437,
                "longitude": 13.434777
            },
            {
                "latitude": 52.64453,
                "longitude": 13.435255
            },
            {
                "latitude": 52.644665,
                "longitude": 13.435704
            },
            {
                "latitude": 52.644759,
                "longitude": 13.436284
            },
            {
                "latitude": 52.644822,
                "longitude": 13.436721
            },
            {
                "latitude": 52.644839,
                "longitude": 13.43689
            },
            {
                "latitude": 52.644869,
                "longitude": 13.437107
            },
            {
                "latitude": 52.644918,
                "longitude": 13.437392
            },
            {
                "latitude": 52.644998,
                "longitude": 13.437852
            },
            {
                "latitude": 52.645122,
                "longitude": 13.438621
            },
            {
                "latitude": 52.645156,
                "longitude": 13.438832
            },
            {
                "latitude": 52.645217,
                "longitude": 13.439079
            },
            {
                "latitude": 52.645257,
                "longitude": 13.439413
            },
            {
                "latitude": 52.645268,
                "longitude": 13.439788
            },
            {
                "latitude": 52.646879,
                "longitude": 13.440205
            },
            {
                "latitude": 52.647743,
                "longitude": 13.440427
            },
            {
                "latitude": 52.648489,
                "longitude": 13.440619
            },
            {
                "latitude": 52.648883,
                "longitude": 13.44072
            },
            {
                "latitude": 52.649265,
                "longitude": 13.44082
            },
            {
                "latitude": 52.64934,
                "longitude": 13.441271
            },
            {
                "latitude": 52.649387,
                "longitude": 13.441544
            },
            {
                "latitude": 52.649329,
                "longitude": 13.441652
            },
            {
                "latitude": 52.649025,
                "longitude": 13.441611
            },
            {
                "latitude": 52.649071,
                "longitude": 13.442122
            },
            {
                "latitude": 52.649127,
                "longitude": 13.442772
            },
            {
                "latitude": 52.649362,
                "longitude": 13.442892
            },
            {
                "latitude": 52.649351,
                "longitude": 13.443198
            },
            {
                "latitude": 52.649539,
                "longitude": 13.443306
            },
            {
                "latitude": 52.649525,
                "longitude": 13.44399
            },
            {
                "latitude": 52.649503,
                "longitude": 13.44491
            },
            {
                "latitude": 52.64953,
                "longitude": 13.445167
            },
            {
                "latitude": 52.649564,
                "longitude": 13.44539
            },
            {
                "latitude": 52.649674,
                "longitude": 13.445919
            },
            {
                "latitude": 52.649729,
                "longitude": 13.446154
            },
            {
                "latitude": 52.649787,
                "longitude": 13.446445
            },
            {
                "latitude": 52.649849,
                "longitude": 13.446566
            },
            {
                "latitude": 52.6499,
                "longitude": 13.446764
            },
            {
                "latitude": 52.649953,
                "longitude": 13.447096
            },
            {
                "latitude": 52.650026,
                "longitude": 13.44749
            },
            {
                "latitude": 52.650038,
                "longitude": 13.447708
            },
            {
                "latitude": 52.65004,
                "longitude": 13.447895
            },
            {
                "latitude": 52.650034,
                "longitude": 13.448082
            },
            {
                "latitude": 52.65,
                "longitude": 13.448781
            },
            {
                "latitude": 52.649852,
                "longitude": 13.450977
            },
            {
                "latitude": 52.649743,
                "longitude": 13.451595
            },
            {
                "latitude": 52.649742,
                "longitude": 13.451598
            },
            {
                "latitude": 52.649626,
                "longitude": 13.451688
            },
            {
                "latitude": 52.649655,
                "longitude": 13.451817
            },
            {
                "latitude": 52.649693,
                "longitude": 13.451985
            },
            {
                "latitude": 52.649672,
                "longitude": 13.452098
            },
            {
                "latitude": 52.649265,
                "longitude": 13.452094
            },
            {
                "latitude": 52.648702,
                "longitude": 13.452087
            },
            {
                "latitude": 52.648627,
                "longitude": 13.453048
            },
            {
                "latitude": 52.64838,
                "longitude": 13.456269
            },
            {
                "latitude": 52.648416,
                "longitude": 13.456455
            },
            {
                "latitude": 52.648083,
                "longitude": 13.459732
            },
            {
                "latitude": 52.648318,
                "longitude": 13.460079
            },
            {
                "latitude": 52.648465,
                "longitude": 13.460382
            },
            {
                "latitude": 52.648496,
                "longitude": 13.46047
            },
            {
                "latitude": 52.648604,
                "longitude": 13.4608
            },
            {
                "latitude": 52.648734,
                "longitude": 13.461292
            },
            {
                "latitude": 52.648825,
                "longitude": 13.461823
            },
            {
                "latitude": 52.648851,
                "longitude": 13.462119
            },
            {
                "latitude": 52.648897,
                "longitude": 13.462209
            },
            {
                "latitude": 52.648995,
                "longitude": 13.462344
            },
            {
                "latitude": 52.649052,
                "longitude": 13.4624
            },
            {
                "latitude": 52.649402,
                "longitude": 13.462637
            },
            {
                "latitude": 52.649621,
                "longitude": 13.462759
            },
            {
                "latitude": 52.64992,
                "longitude": 13.46305
            },
            {
                "latitude": 52.650227,
                "longitude": 13.463609
            },
            {
                "latitude": 52.650304,
                "longitude": 13.463758
            },
            {
                "latitude": 52.650378,
                "longitude": 13.463865
            },
            {
                "latitude": 52.650427,
                "longitude": 13.464001
            },
            {
                "latitude": 52.650438,
                "longitude": 13.464061
            },
            {
                "latitude": 52.650445,
                "longitude": 13.464113
            },
            {
                "latitude": 52.650444,
                "longitude": 13.464154
            },
            {
                "latitude": 52.650437,
                "longitude": 13.46419
            },
            {
                "latitude": 52.650419,
                "longitude": 13.464251
            },
            {
                "latitude": 52.650436,
                "longitude": 13.46427
            },
            {
                "latitude": 52.650489,
                "longitude": 13.464257
            },
            {
                "latitude": 52.650518,
                "longitude": 13.464262
            },
            {
                "latitude": 52.650548,
                "longitude": 13.46436
            },
            {
                "latitude": 52.650554,
                "longitude": 13.464404
            },
            {
                "latitude": 52.650554,
                "longitude": 13.464445
            },
            {
                "latitude": 52.650557,
                "longitude": 13.464481
            },
            {
                "latitude": 52.65056,
                "longitude": 13.46452
            },
            {
                "latitude": 52.650579,
                "longitude": 13.464563
            },
            {
                "latitude": 52.650655,
                "longitude": 13.464651
            },
            {
                "latitude": 52.650688,
                "longitude": 13.464728
            },
            {
                "latitude": 52.650738,
                "longitude": 13.465018
            },
            {
                "latitude": 52.650894,
                "longitude": 13.465262
            },
            {
                "latitude": 52.650995,
                "longitude": 13.465443
            },
            {
                "latitude": 52.651052,
                "longitude": 13.46554
            },
            {
                "latitude": 52.65117,
                "longitude": 13.46572
            },
            {
                "latitude": 52.651387,
                "longitude": 13.466384
            },
            {
                "latitude": 52.651475,
                "longitude": 13.466573
            },
            {
                "latitude": 52.65152,
                "longitude": 13.46679
            },
            {
                "latitude": 52.651616,
                "longitude": 13.466934
            },
            {
                "latitude": 52.651656,
                "longitude": 13.467075
            },
            {
                "latitude": 52.651668,
                "longitude": 13.467333
            },
            {
                "latitude": 52.6516,
                "longitude": 13.467555
            },
            {
                "latitude": 52.65159,
                "longitude": 13.467661
            },
            {
                "latitude": 52.651606,
                "longitude": 13.468002
            },
            {
                "latitude": 52.651641,
                "longitude": 13.468146
            },
            {
                "latitude": 52.651659,
                "longitude": 13.468314
            },
            {
                "latitude": 52.651638,
                "longitude": 13.468488
            },
            {
                "latitude": 52.65168,
                "longitude": 13.468559
            },
            {
                "latitude": 52.651723,
                "longitude": 13.468659
            },
            {
                "latitude": 52.651735,
                "longitude": 13.468763
            },
            {
                "latitude": 52.651675,
                "longitude": 13.469016
            },
            {
                "latitude": 52.651666,
                "longitude": 13.469267
            },
            {
                "latitude": 52.651741,
                "longitude": 13.469539
            },
            {
                "latitude": 52.651789,
                "longitude": 13.469712
            },
            {
                "latitude": 52.651834,
                "longitude": 13.469892
            },
            {
                "latitude": 52.651864,
                "longitude": 13.469965
            },
            {
                "latitude": 52.65204,
                "longitude": 13.470157
            },
            {
                "latitude": 52.652363,
                "longitude": 13.470492
            },
            {
                "latitude": 52.652662,
                "longitude": 13.471094
            },
            {
                "latitude": 52.652785,
                "longitude": 13.471276
            },
            {
                "latitude": 52.652882,
                "longitude": 13.47144
            },
            {
                "latitude": 52.652994,
                "longitude": 13.471564
            },
            {
                "latitude": 52.653155,
                "longitude": 13.471809
            },
            {
                "latitude": 52.653228,
                "longitude": 13.47197
            },
            {
                "latitude": 52.65331,
                "longitude": 13.472052
            },
            {
                "latitude": 52.653376,
                "longitude": 13.472153
            },
            {
                "latitude": 52.653414,
                "longitude": 13.472172
            },
            {
                "latitude": 52.65348,
                "longitude": 13.472408
            },
            {
                "latitude": 52.653565,
                "longitude": 13.472614
            },
            {
                "latitude": 52.653609,
                "longitude": 13.47266
            },
            {
                "latitude": 52.653632,
                "longitude": 13.472715
            },
            {
                "latitude": 52.653695,
                "longitude": 13.472961
            },
            {
                "latitude": 52.653828,
                "longitude": 13.473267
            },
            {
                "latitude": 52.653876,
                "longitude": 13.473504
            },
            {
                "latitude": 52.653916,
                "longitude": 13.473612
            },
            {
                "latitude": 52.65412,
                "longitude": 13.473905
            },
            {
                "latitude": 52.654341,
                "longitude": 13.474065
            },
            {
                "latitude": 52.654514,
                "longitude": 13.474113
            },
            {
                "latitude": 52.654559,
                "longitude": 13.474026
            },
            {
                "latitude": 52.654638,
                "longitude": 13.474028
            },
            {
                "latitude": 52.654639,
                "longitude": 13.474049
            },
            {
                "latitude": 52.65477,
                "longitude": 13.474076
            },
            {
                "latitude": 52.65486,
                "longitude": 13.474036
            },
            {
                "latitude": 52.655146,
                "longitude": 13.474121
            },
            {
                "latitude": 52.655368,
                "longitude": 13.474187
            },
            {
                "latitude": 52.655591,
                "longitude": 13.474216
            },
            {
                "latitude": 52.655688,
                "longitude": 13.474269
            },
            {
                "latitude": 52.655753,
                "longitude": 13.47426
            },
            {
                "latitude": 52.655946,
                "longitude": 13.474124
            },
            {
                "latitude": 52.656011,
                "longitude": 13.474044
            },
            {
                "latitude": 52.656322,
                "longitude": 13.473678
            },
            {
                "latitude": 52.656374,
                "longitude": 13.473529
            },
            {
                "latitude": 52.65653,
                "longitude": 13.473509
            },
            {
                "latitude": 52.656831,
                "longitude": 13.470196
            },
            {
                "latitude": 52.657539,
                "longitude": 13.462382
            },
            {
                "latitude": 52.657751,
                "longitude": 13.461968
            },
            {
                "latitude": 52.658179,
                "longitude": 13.461131
            },
            {
                "latitude": 52.658806,
                "longitude": 13.459901
            },
            {
                "latitude": 52.659416,
                "longitude": 13.458714
            },
            {
                "latitude": 52.659988,
                "longitude": 13.457623
            },
            {
                "latitude": 52.660367,
                "longitude": 13.456881
            },
            {
                "latitude": 52.660981,
                "longitude": 13.455677
            },
            {
                "latitude": 52.661286,
                "longitude": 13.455084
            },
            {
                "latitude": 52.66142,
                "longitude": 13.454817
            },
            {
                "latitude": 52.661748,
                "longitude": 13.454152
            },
            {
                "latitude": 52.661849,
                "longitude": 13.453945
            },
            {
                "latitude": 52.662668,
                "longitude": 13.450782
            },
            {
                "latitude": 52.663208,
                "longitude": 13.451574
            },
            {
                "latitude": 52.663474,
                "longitude": 13.451975
            },
            {
                "latitude": 52.663755,
                "longitude": 13.452396
            },
            {
                "latitude": 52.664147,
                "longitude": 13.452984
            },
            {
                "latitude": 52.664728,
                "longitude": 13.453856
            },
            {
                "latitude": 52.665637,
                "longitude": 13.455215
            },
            {
                "latitude": 52.665749,
                "longitude": 13.455501
            },
            {
                "latitude": 52.666866,
                "longitude": 13.456905
            },
            {
                "latitude": 52.667509,
                "longitude": 13.457708
            },
            {
                "latitude": 52.667985,
                "longitude": 13.458311
            },
            {
                "latitude": 52.66869,
                "longitude": 13.459194
            },
            {
                "latitude": 52.668978,
                "longitude": 13.459549
            },
            {
                "latitude": 52.668208,
                "longitude": 13.462196
            },
            {
                "latitude": 52.66746,
                "longitude": 13.464759
            },
            {
                "latitude": 52.667121,
                "longitude": 13.465926
            },
            {
                "latitude": 52.670071,
                "longitude": 13.469355
            },
            {
                "latitude": 52.671074,
                "longitude": 13.470523
            },
            {
                "latitude": 52.671026,
                "longitude": 13.470713
            },
            {
                "latitude": 52.671956,
                "longitude": 13.471806
            },
            {
                "latitude": 52.673159,
                "longitude": 13.473219
            },
            {
                "latitude": 52.673448,
                "longitude": 13.473558
            },
            {
                "latitude": 52.673686,
                "longitude": 13.473852
            },
            {
                "latitude": 52.674239,
                "longitude": 13.474538
            },
            {
                "latitude": 52.674957,
                "longitude": 13.475425
            },
            {
                "latitude": 52.675007,
                "longitude": 13.475488
            },
            {
                "latitude": 52.675024,
                "longitude": 13.475521
            },
            {
                "latitude": 52.674502,
                "longitude": 13.476263
            },
            {
                "latitude": 52.674378,
                "longitude": 13.476468
            },
            {
                "latitude": 52.674149,
                "longitude": 13.476854
            },
            {
                "latitude": 52.673904,
                "longitude": 13.477274
            },
            {
                "latitude": 52.675509,
                "longitude": 13.479487
            },
            {
                "latitude": 52.67496,
                "longitude": 13.479978
            },
            {
                "latitude": 52.674859,
                "longitude": 13.480083
            },
            {
                "latitude": 52.674722,
                "longitude": 13.479845
            },
            {
                "latitude": 52.674324,
                "longitude": 13.479458
            },
            {
                "latitude": 52.67389,
                "longitude": 13.479036
            },
            {
                "latitude": 52.673078,
                "longitude": 13.478244
            },
            {
                "latitude": 52.672074,
                "longitude": 13.477266
            },
            {
                "latitude": 52.67179,
                "longitude": 13.476907
            },
            {
                "latitude": 52.671362,
                "longitude": 13.476469
            },
            {
                "latitude": 52.670844,
                "longitude": 13.476119
            },
            {
                "latitude": 52.670578,
                "longitude": 13.475967
            },
            {
                "latitude": 52.67042,
                "longitude": 13.475871
            },
            {
                "latitude": 52.669924,
                "longitude": 13.475557
            },
            {
                "latitude": 52.669533,
                "longitude": 13.475309
            },
            {
                "latitude": 52.668939,
                "longitude": 13.474949
            },
            {
                "latitude": 52.668554,
                "longitude": 13.474717
            },
            {
                "latitude": 52.668223,
                "longitude": 13.474533
            },
            {
                "latitude": 52.668065,
                "longitude": 13.474588
            },
            {
                "latitude": 52.668044,
                "longitude": 13.474708
            },
            {
                "latitude": 52.668044,
                "longitude": 13.474893
            },
            {
                "latitude": 52.667992,
                "longitude": 13.47513
            },
            {
                "latitude": 52.667904,
                "longitude": 13.475302
            },
            {
                "latitude": 52.667776,
                "longitude": 13.475416
            },
            {
                "latitude": 52.667606,
                "longitude": 13.475623
            },
            {
                "latitude": 52.667539,
                "longitude": 13.475683
            },
            {
                "latitude": 52.667501,
                "longitude": 13.475699
            },
            {
                "latitude": 52.66747,
                "longitude": 13.475682
            },
            {
                "latitude": 52.667447,
                "longitude": 13.475662
            },
            {
                "latitude": 52.667412,
                "longitude": 13.475624
            },
            {
                "latitude": 52.667334,
                "longitude": 13.475572
            },
            {
                "latitude": 52.667277,
                "longitude": 13.475549
            },
            {
                "latitude": 52.667183,
                "longitude": 13.475551
            },
            {
                "latitude": 52.667062,
                "longitude": 13.475579
            },
            {
                "latitude": 52.666872,
                "longitude": 13.475563
            },
            {
                "latitude": 52.666694,
                "longitude": 13.47566
            },
            {
                "latitude": 52.666647,
                "longitude": 13.475704
            },
            {
                "latitude": 52.666549,
                "longitude": 13.475832
            },
            {
                "latitude": 52.666806,
                "longitude": 13.476341
            },
            {
                "latitude": 52.667118,
                "longitude": 13.47696
            },
            {
                "latitude": 52.667679,
                "longitude": 13.477972
            },
            {
                "latitude": 52.66796,
                "longitude": 13.479248
            },
            {
                "latitude": 52.668109,
                "longitude": 13.479924
            },
            {
                "latitude": 52.668401,
                "longitude": 13.480828
            },
            {
                "latitude": 52.668906,
                "longitude": 13.482484
            },
            {
                "latitude": 52.669263,
                "longitude": 13.483654
            },
            {
                "latitude": 52.669304,
                "longitude": 13.483789
            },
            {
                "latitude": 52.669463,
                "longitude": 13.484459
            },
            {
                "latitude": 52.669518,
                "longitude": 13.484695
            },
            {
                "latitude": 52.669641,
                "longitude": 13.485217
            },
            {
                "latitude": 52.669988,
                "longitude": 13.486175
            },
            {
                "latitude": 52.67079,
                "longitude": 13.488425
            },
            {
                "latitude": 52.669923,
                "longitude": 13.488193
            },
            {
                "latitude": 52.669111,
                "longitude": 13.487972
            },
            {
                "latitude": 52.66867,
                "longitude": 13.487852
            },
            {
                "latitude": 52.667861,
                "longitude": 13.487635
            },
            {
                "latitude": 52.666743,
                "longitude": 13.487337
            },
            {
                "latitude": 52.665334,
                "longitude": 13.486954
            },
            {
                "latitude": 52.663805,
                "longitude": 13.48654
            },
            {
                "latitude": 52.662492,
                "longitude": 13.486187
            },
            {
                "latitude": 52.660981,
                "longitude": 13.485778
            },
            {
                "latitude": 52.659429,
                "longitude": 13.48536
            },
            {
                "latitude": 52.657669,
                "longitude": 13.487411
            },
            {
                "latitude": 52.65592,
                "longitude": 13.489453
            },
            {
                "latitude": 52.655745,
                "longitude": 13.489656
            },
            {
                "latitude": 52.654796,
                "longitude": 13.490763
            },
            {
                "latitude": 52.654208,
                "longitude": 13.492291
            },
            {
                "latitude": 52.653491,
                "longitude": 13.494134
            },
            {
                "latitude": 52.653052,
                "longitude": 13.495258
            },
            {
                "latitude": 52.652586,
                "longitude": 13.496444
            },
            {
                "latitude": 52.652029,
                "longitude": 13.497863
            },
            {
                "latitude": 52.651867,
                "longitude": 13.498289
            },
            {
                "latitude": 52.65169,
                "longitude": 13.49873
            },
            {
                "latitude": 52.651191,
                "longitude": 13.500001
            },
            {
                "latitude": 52.651015,
                "longitude": 13.500452
            },
            {
                "latitude": 52.650493,
                "longitude": 13.501806
            },
            {
                "latitude": 52.650207,
                "longitude": 13.502581
            },
            {
                "latitude": 52.650161,
                "longitude": 13.502706
            },
            {
                "latitude": 52.650121,
                "longitude": 13.502799
            },
            {
                "latitude": 52.649971,
                "longitude": 13.503142
            },
            {
                "latitude": 52.649564,
                "longitude": 13.504723
            },
            {
                "latitude": 52.649558,
                "longitude": 13.504735
            },
            {
                "latitude": 52.649249,
                "longitude": 13.505369
            },
            {
                "latitude": 52.648934,
                "longitude": 13.506008
            },
            {
                "latitude": 52.648647,
                "longitude": 13.506595
            },
            {
                "latitude": 52.648545,
                "longitude": 13.506801
            },
            {
                "latitude": 52.648352,
                "longitude": 13.507174
            },
            {
                "latitude": 52.648302,
                "longitude": 13.507281
            },
            {
                "latitude": 52.648233,
                "longitude": 13.507409
            },
            {
                "latitude": 52.64778,
                "longitude": 13.508252
            },
            {
                "latitude": 52.647305,
                "longitude": 13.509156
            },
            {
                "latitude": 52.64683,
                "longitude": 13.510053
            },
            {
                "latitude": 52.646705,
                "longitude": 13.510284
            },
            {
                "latitude": 52.646625,
                "longitude": 13.510439
            },
            {
                "latitude": 52.646009,
                "longitude": 13.511599
            },
            {
                "latitude": 52.645855,
                "longitude": 13.511887
            },
            {
                "latitude": 52.645705,
                "longitude": 13.512194
            },
            {
                "latitude": 52.645402,
                "longitude": 13.512828
            },
            {
                "latitude": 52.645695,
                "longitude": 13.513795
            },
            {
                "latitude": 52.646122,
                "longitude": 13.515192
            },
            {
                "latitude": 52.646176,
                "longitude": 13.515447
            },
            {
                "latitude": 52.646354,
                "longitude": 13.516267
            },
            {
                "latitude": 52.646422,
                "longitude": 13.516571
            },
            {
                "latitude": 52.646567,
                "longitude": 13.517178
            },
            {
                "latitude": 52.646662,
                "longitude": 13.517647
            },
            {
                "latitude": 52.646708,
                "longitude": 13.517867
            },
            {
                "latitude": 52.646818,
                "longitude": 13.518472
            },
            {
                "latitude": 52.646947,
                "longitude": 13.519265
            },
            {
                "latitude": 52.646508,
                "longitude": 13.5195
            },
            {
                "latitude": 52.646286,
                "longitude": 13.519619
            },
            {
                "latitude": 52.646182,
                "longitude": 13.519671
            },
            {
                "latitude": 52.646067,
                "longitude": 13.519726
            },
            {
                "latitude": 52.645803,
                "longitude": 13.51985
            },
            {
                "latitude": 52.645504,
                "longitude": 13.519941
            },
            {
                "latitude": 52.644881,
                "longitude": 13.52039
            },
            {
                "latitude": 52.644939,
                "longitude": 13.5218
            },
            {
                "latitude": 52.644997,
                "longitude": 13.522415
            },
            {
                "latitude": 52.645037,
                "longitude": 13.523022
            },
            {
                "latitude": 52.644331,
                "longitude": 13.52296
            },
            {
                "latitude": 52.644089,
                "longitude": 13.522946
            },
            {
                "latitude": 52.643828,
                "longitude": 13.52291
            },
            {
                "latitude": 52.643325,
                "longitude": 13.52284
            },
            {
                "latitude": 52.643085,
                "longitude": 13.522806
            },
            {
                "latitude": 52.642815,
                "longitude": 13.522761
            },
            {
                "latitude": 52.642319,
                "longitude": 13.522682
            },
            {
                "latitude": 52.641864,
                "longitude": 13.522593
            },
            {
                "latitude": 52.641654,
                "longitude": 13.522557
            },
            {
                "latitude": 52.641395,
                "longitude": 13.522524
            },
            {
                "latitude": 52.641107,
                "longitude": 13.522487
            },
            {
                "latitude": 52.640765,
                "longitude": 13.52244
            },
            {
                "latitude": 52.640486,
                "longitude": 13.522351
            },
            {
                "latitude": 52.640119,
                "longitude": 13.522221
            },
            {
                "latitude": 52.639756,
                "longitude": 13.522098
            },
            {
                "latitude": 52.639084,
                "longitude": 13.521865
            },
            {
                "latitude": 52.638792,
                "longitude": 13.521764
            },
            {
                "latitude": 52.638724,
                "longitude": 13.52175
            },
            {
                "latitude": 52.638661,
                "longitude": 13.521719
            },
            {
                "latitude": 52.638082,
                "longitude": 13.521392
            },
            {
                "latitude": 52.637629,
                "longitude": 13.521134
            },
            {
                "latitude": 52.637495,
                "longitude": 13.521058
            },
            {
                "latitude": 52.636903,
                "longitude": 13.52088
            },
            {
                "latitude": 52.636167,
                "longitude": 13.520591
            },
            {
                "latitude": 52.635725,
                "longitude": 13.520417
            },
            {
                "latitude": 52.63522,
                "longitude": 13.520152
            },
            {
                "latitude": 52.63443,
                "longitude": 13.51974
            },
            {
                "latitude": 52.633693,
                "longitude": 13.5194
            },
            {
                "latitude": 52.632971,
                "longitude": 13.519063
            },
            {
                "latitude": 52.632074,
                "longitude": 13.518647
            },
            {
                "latitude": 52.631648,
                "longitude": 13.518436
            },
            {
                "latitude": 52.630717,
                "longitude": 13.518166
            },
            {
                "latitude": 52.630106,
                "longitude": 13.517981
            },
            {
                "latitude": 52.629748,
                "longitude": 13.517874
            },
            {
                "latitude": 52.629567,
                "longitude": 13.517819
            },
            {
                "latitude": 52.629152,
                "longitude": 13.51644
            },
            {
                "latitude": 52.628645,
                "longitude": 13.514659
            },
            {
                "latitude": 52.62843,
                "longitude": 13.513842
            },
            {
                "latitude": 52.628309,
                "longitude": 13.513402
            },
            {
                "latitude": 52.628042,
                "longitude": 13.51232
            },
            {
                "latitude": 52.627813,
                "longitude": 13.511464
            },
            {
                "latitude": 52.627618,
                "longitude": 13.510851
            },
            {
                "latitude": 52.627416,
                "longitude": 13.510236
            },
            {
                "latitude": 52.626995,
                "longitude": 13.509022
            },
            {
                "latitude": 52.626615,
                "longitude": 13.507956
            },
            {
                "latitude": 52.626595,
                "longitude": 13.507896
            },
            {
                "latitude": 52.626538,
                "longitude": 13.507747
            },
            {
                "latitude": 52.626023,
                "longitude": 13.506504
            },
            {
                "latitude": 52.625879,
                "longitude": 13.50616
            },
            {
                "latitude": 52.625754,
                "longitude": 13.505856
            },
            {
                "latitude": 52.625514,
                "longitude": 13.505839
            },
            {
                "latitude": 52.624582,
                "longitude": 13.505774
            },
            {
                "latitude": 52.622442,
                "longitude": 13.505628
            },
            {
                "latitude": 52.621251,
                "longitude": 13.505547
            },
            {
                "latitude": 52.620537,
                "longitude": 13.505498
            },
            {
                "latitude": 52.619974,
                "longitude": 13.505458
            },
            {
                "latitude": 52.619645,
                "longitude": 13.504725
            },
            {
                "latitude": 52.61959,
                "longitude": 13.504614
            },
            {
                "latitude": 52.619262,
                "longitude": 13.503701
            },
            {
                "latitude": 52.619167,
                "longitude": 13.503519
            },
            {
                "latitude": 52.619001,
                "longitude": 13.503315
            },
            {
                "latitude": 52.618903,
                "longitude": 13.503272
            },
            {
                "latitude": 52.618305,
                "longitude": 13.502876
            },
            {
                "latitude": 52.617962,
                "longitude": 13.502657
            },
            {
                "latitude": 52.61733,
                "longitude": 13.502259
            },
            {
                "latitude": 52.616778,
                "longitude": 13.501914
            },
            {
                "latitude": 52.616095,
                "longitude": 13.501517
            },
            {
                "latitude": 52.61561,
                "longitude": 13.501236
            },
            {
                "latitude": 52.615371,
                "longitude": 13.501111
            },
            {
                "latitude": 52.614882,
                "longitude": 13.500862
            },
            {
                "latitude": 52.614421,
                "longitude": 13.500655
            },
            {
                "latitude": 52.614344,
                "longitude": 13.500614
            },
            {
                "latitude": 52.613884,
                "longitude": 13.500374
            },
            {
                "latitude": 52.613689,
                "longitude": 13.500269
            },
            {
                "latitude": 52.613345,
                "longitude": 13.500056
            },
            {
                "latitude": 52.611771,
                "longitude": 13.499078
            },
            {
                "latitude": 52.611031,
                "longitude": 13.498664
            },
            {
                "latitude": 52.610743,
                "longitude": 13.498508
            },
            {
                "latitude": 52.610707,
                "longitude": 13.498495
            },
            {
                "latitude": 52.609127,
                "longitude": 13.497929
            },
            {
                "latitude": 52.608731,
                "longitude": 13.497794
            },
            {
                "latitude": 52.607905,
                "longitude": 13.497507
            },
            {
                "latitude": 52.606708,
                "longitude": 13.497131
            },
            {
                "latitude": 52.605027,
                "longitude": 13.496662
            },
            {
                "latitude": 52.605096,
                "longitude": 13.497819
            },
            {
                "latitude": 52.60513,
                "longitude": 13.498398
            },
            {
                "latitude": 52.605164,
                "longitude": 13.498974
            },
            {
                "latitude": 52.602939,
                "longitude": 13.500563
            },
            {
                "latitude": 52.600716,
                "longitude": 13.502156
            },
            {
                "latitude": 52.599678,
                "longitude": 13.502892
            },
            {
                "latitude": 52.599169,
                "longitude": 13.503254
            },
            {
                "latitude": 52.598832,
                "longitude": 13.503497
            },
            {
                "latitude": 52.597835,
                "longitude": 13.504209
            },
            {
                "latitude": 52.597459,
                "longitude": 13.504477
            },
            {
                "latitude": 52.596899,
                "longitude": 13.504878
            },
            {
                "latitude": 52.596604,
                "longitude": 13.505085
            },
            {
                "latitude": 52.596463,
                "longitude": 13.505176
            },
            {
                "latitude": 52.59619,
                "longitude": 13.505362
            },
            {
                "latitude": 52.595781,
                "longitude": 13.50564
            },
            {
                "latitude": 52.594347,
                "longitude": 13.506618
            },
            {
                "latitude": 52.593057,
                "longitude": 13.507496
            },
            {
                "latitude": 52.592139,
                "longitude": 13.508118
            },
            {
                "latitude": 52.592172,
                "longitude": 13.508924
            },
            {
                "latitude": 52.592215,
                "longitude": 13.509934
            },
            {
                "latitude": 52.592264,
                "longitude": 13.511051
            },
            {
                "latitude": 52.592358,
                "longitude": 13.513267
            },
            {
                "latitude": 52.592447,
                "longitude": 13.515396
            },
            {
                "latitude": 52.592493,
                "longitude": 13.516585
            },
            {
                "latitude": 52.592516,
                "longitude": 13.517178
            },
            {
                "latitude": 52.592591,
                "longitude": 13.518998
            },
            {
                "latitude": 52.592662,
                "longitude": 13.520742
            },
            {
                "latitude": 52.592749,
                "longitude": 13.522882
            },
            {
                "latitude": 52.592367,
                "longitude": 13.526179
            },
            {
                "latitude": 52.592233,
                "longitude": 13.527182
            },
            {
                "latitude": 52.592234,
                "longitude": 13.527291
            },
            {
                "latitude": 52.592237,
                "longitude": 13.527694
            },
            {
                "latitude": 52.592006,
                "longitude": 13.528759
            },
            {
                "latitude": 52.591836,
                "longitude": 13.529534
            },
            {
                "latitude": 52.591721,
                "longitude": 13.530064
            },
            {
                "latitude": 52.591531,
                "longitude": 13.530937
            },
            {
                "latitude": 52.591408,
                "longitude": 13.531499
            },
            {
                "latitude": 52.591352,
                "longitude": 13.531764
            },
            {
                "latitude": 52.591037,
                "longitude": 13.533204
            },
            {
                "latitude": 52.590881,
                "longitude": 13.533924
            },
            {
                "latitude": 52.590725,
                "longitude": 13.534622
            },
            {
                "latitude": 52.590704,
                "longitude": 13.534715
            },
            {
                "latitude": 52.590579,
                "longitude": 13.535272
            },
            {
                "latitude": 52.590454,
                "longitude": 13.535828
            },
            {
                "latitude": 52.590308,
                "longitude": 13.536473
            },
            {
                "latitude": 52.590164,
                "longitude": 13.537112
            },
            {
                "latitude": 52.589867,
                "longitude": 13.538433
            },
            {
                "latitude": 52.589188,
                "longitude": 13.54149
            },
            {
                "latitude": 52.589086,
                "longitude": 13.541918
            },
            {
                "latitude": 52.588568,
                "longitude": 13.544108
            },
            {
                "latitude": 52.588048,
                "longitude": 13.546301
            },
            {
                "latitude": 52.587854,
                "longitude": 13.547126
            },
            {
                "latitude": 52.587643,
                "longitude": 13.546987
            },
            {
                "latitude": 52.587339,
                "longitude": 13.547817
            },
            {
                "latitude": 52.587183,
                "longitude": 13.548242
            },
            {
                "latitude": 52.58679,
                "longitude": 13.549306
            },
            {
                "latitude": 52.586617,
                "longitude": 13.549774
            },
            {
                "latitude": 52.586566,
                "longitude": 13.549912
            },
            {
                "latitude": 52.586468,
                "longitude": 13.55015
            },
            {
                "latitude": 52.586292,
                "longitude": 13.550582
            },
            {
                "latitude": 52.586126,
                "longitude": 13.550997
            },
            {
                "latitude": 52.58586,
                "longitude": 13.551664
            },
            {
                "latitude": 52.585762,
                "longitude": 13.551882
            },
            {
                "latitude": 52.585661,
                "longitude": 13.552107
            },
            {
                "latitude": 52.585457,
                "longitude": 13.552562
            },
            {
                "latitude": 52.585301,
                "longitude": 13.552909
            },
            {
                "latitude": 52.585095,
                "longitude": 13.553363
            },
            {
                "latitude": 52.584914,
                "longitude": 13.553735
            },
            {
                "latitude": 52.584691,
                "longitude": 13.554184
            },
            {
                "latitude": 52.584524,
                "longitude": 13.554586
            },
            {
                "latitude": 52.584385,
                "longitude": 13.554917
            },
            {
                "latitude": 52.584265,
                "longitude": 13.555205
            },
            {
                "latitude": 52.58415,
                "longitude": 13.555472
            },
            {
                "latitude": 52.583922,
                "longitude": 13.555781
            },
            {
                "latitude": 52.58338,
                "longitude": 13.556881
            },
            {
                "latitude": 52.583352,
                "longitude": 13.556887
            },
            {
                "latitude": 52.583064,
                "longitude": 13.557405
            },
            {
                "latitude": 52.582481,
                "longitude": 13.558453
            },
            {
                "latitude": 52.581942,
                "longitude": 13.559422
            },
            {
                "latitude": 52.581902,
                "longitude": 13.559492
            },
            {
                "latitude": 52.581712,
                "longitude": 13.559821
            },
            {
                "latitude": 52.581339,
                "longitude": 13.560421
            },
            {
                "latitude": 52.581236,
                "longitude": 13.560581
            },
            {
                "latitude": 52.580886,
                "longitude": 13.561059
            },
            {
                "latitude": 52.580701,
                "longitude": 13.561311
            },
            {
                "latitude": 52.580429,
                "longitude": 13.56179
            },
            {
                "latitude": 52.580389,
                "longitude": 13.561861
            },
            {
                "latitude": 52.580238,
                "longitude": 13.56205
            },
            {
                "latitude": 52.580013,
                "longitude": 13.562303
            },
            {
                "latitude": 52.579643,
                "longitude": 13.562712
            },
            {
                "latitude": 52.579523,
                "longitude": 13.562852
            },
            {
                "latitude": 52.579334,
                "longitude": 13.563067
            },
            {
                "latitude": 52.579183,
                "longitude": 13.56324
            },
            {
                "latitude": 52.579085,
                "longitude": 13.563356
            },
            {
                "latitude": 52.578932,
                "longitude": 13.563562
            },
            {
                "latitude": 52.578882,
                "longitude": 13.563625
            },
            {
                "latitude": 52.578623,
                "longitude": 13.563965
            },
            {
                "latitude": 52.578377,
                "longitude": 13.56429
            },
            {
                "latitude": 52.578271,
                "longitude": 13.564428
            },
            {
                "latitude": 52.578199,
                "longitude": 13.564524
            },
            {
                "latitude": 52.577662,
                "longitude": 13.56496
            },
            {
                "latitude": 52.577458,
                "longitude": 13.565127
            },
            {
                "latitude": 52.577353,
                "longitude": 13.565212
            },
            {
                "latitude": 52.576986,
                "longitude": 13.565614
            },
            {
                "latitude": 52.57672,
                "longitude": 13.565905
            },
            {
                "latitude": 52.576323,
                "longitude": 13.566341
            },
            {
                "latitude": 52.576176,
                "longitude": 13.566502
            },
            {
                "latitude": 52.57574,
                "longitude": 13.566748
            },
            {
                "latitude": 52.575475,
                "longitude": 13.566897
            },
            {
                "latitude": 52.575291,
                "longitude": 13.567053
            },
            {
                "latitude": 52.575214,
                "longitude": 13.567121
            },
            {
                "latitude": 52.574875,
                "longitude": 13.567412
            },
            {
                "latitude": 52.574614,
                "longitude": 13.567622
            },
            {
                "latitude": 52.574509,
                "longitude": 13.567706
            },
            {
                "latitude": 52.574414,
                "longitude": 13.567779
            },
            {
                "latitude": 52.573789,
                "longitude": 13.568269
            },
            {
                "latitude": 52.573783,
                "longitude": 13.568272
            },
            {
                "latitude": 52.573702,
                "longitude": 13.568321
            },
            {
                "latitude": 52.573397,
                "longitude": 13.568499
            },
            {
                "latitude": 52.573092,
                "longitude": 13.56852
            },
            {
                "latitude": 52.573084,
                "longitude": 13.569157
            },
            {
                "latitude": 52.573367,
                "longitude": 13.569081
            },
            {
                "latitude": 52.573356,
                "longitude": 13.569248
            },
            {
                "latitude": 52.573335,
                "longitude": 13.569624
            },
            {
                "latitude": 52.573299,
                "longitude": 13.57027
            },
            {
                "latitude": 52.573265,
                "longitude": 13.570897
            },
            {
                "latitude": 52.573237,
                "longitude": 13.571411
            },
            {
                "latitude": 52.573346,
                "longitude": 13.572017
            },
            {
                "latitude": 52.573461,
                "longitude": 13.572669
            },
            {
                "latitude": 52.573524,
                "longitude": 13.573019
            },
            {
                "latitude": 52.573586,
                "longitude": 13.573358
            },
            {
                "latitude": 52.573838,
                "longitude": 13.57469
            },
            {
                "latitude": 52.573782,
                "longitude": 13.574691
            },
            {
                "latitude": 52.573804,
                "longitude": 13.574832
            },
            {
                "latitude": 52.573835,
                "longitude": 13.574972
            },
            {
                "latitude": 52.573782,
                "longitude": 13.575064
            },
            {
                "latitude": 52.573686,
                "longitude": 13.575269
            },
            {
                "latitude": 52.573458,
                "longitude": 13.575766
            },
            {
                "latitude": 52.573336,
                "longitude": 13.576028
            },
            {
                "latitude": 52.573236,
                "longitude": 13.576246
            },
            {
                "latitude": 52.573064,
                "longitude": 13.576619
            },
            {
                "latitude": 52.572902,
                "longitude": 13.576969
            },
            {
                "latitude": 52.572747,
                "longitude": 13.577043
            },
            {
                "latitude": 52.572612,
                "longitude": 13.577108
            },
            {
                "latitude": 52.572071,
                "longitude": 13.577373
            },
            {
                "latitude": 52.571959,
                "longitude": 13.577427
            },
            {
                "latitude": 52.571523,
                "longitude": 13.577637
            },
            {
                "latitude": 52.571128,
                "longitude": 13.577886
            },
            {
                "latitude": 52.57112,
                "longitude": 13.579054
            },
            {
                "latitude": 52.571113,
                "longitude": 13.58029
            },
            {
                "latitude": 52.571108,
                "longitude": 13.581242
            },
            {
                "latitude": 52.571107,
                "longitude": 13.581542
            },
            {
                "latitude": 52.571041,
                "longitude": 13.581547
            },
            {
                "latitude": 52.570948,
                "longitude": 13.581596
            },
            {
                "latitude": 52.570892,
                "longitude": 13.581599
            },
            {
                "latitude": 52.570796,
                "longitude": 13.581709
            },
            {
                "latitude": 52.570741,
                "longitude": 13.581749
            },
            {
                "latitude": 52.570645,
                "longitude": 13.581785
            },
            {
                "latitude": 52.570589,
                "longitude": 13.581842
            },
            {
                "latitude": 52.57053,
                "longitude": 13.581876
            },
            {
                "latitude": 52.570468,
                "longitude": 13.581885
            },
            {
                "latitude": 52.570347,
                "longitude": 13.581958
            },
            {
                "latitude": 52.570176,
                "longitude": 13.582091
            },
            {
                "latitude": 52.570097,
                "longitude": 13.582089
            },
            {
                "latitude": 52.569962,
                "longitude": 13.582199
            },
            {
                "latitude": 52.569805,
                "longitude": 13.582241
            },
            {
                "latitude": 52.569618,
                "longitude": 13.582353
            },
            {
                "latitude": 52.569534,
                "longitude": 13.582422
            },
            {
                "latitude": 52.569385,
                "longitude": 13.582484
            },
            {
                "latitude": 52.569295,
                "longitude": 13.582535
            },
            {
                "latitude": 52.569206,
                "longitude": 13.582558
            },
            {
                "latitude": 52.568845,
                "longitude": 13.582826
            },
            {
                "latitude": 52.568577,
                "longitude": 13.582949
            },
            {
                "latitude": 52.568535,
                "longitude": 13.582911
            },
            {
                "latitude": 52.568442,
                "longitude": 13.582975
            },
            {
                "latitude": 52.56832,
                "longitude": 13.583042
            },
            {
                "latitude": 52.568283,
                "longitude": 13.583094
            },
            {
                "latitude": 52.568223,
                "longitude": 13.583085
            },
            {
                "latitude": 52.568175,
                "longitude": 13.583156
            },
            {
                "latitude": 52.568086,
                "longitude": 13.583146
            },
            {
                "latitude": 52.567947,
                "longitude": 13.583222
            },
            {
                "latitude": 52.56779,
                "longitude": 13.58332
            },
            {
                "latitude": 52.567748,
                "longitude": 13.583349
            },
            {
                "latitude": 52.56768,
                "longitude": 13.583348
            },
            {
                "latitude": 52.567679,
                "longitude": 13.583364
            },
            {
                "latitude": 52.567447,
                "longitude": 13.583408
            },
            {
                "latitude": 52.567417,
                "longitude": 13.583416
            },
            {
                "latitude": 52.567209,
                "longitude": 13.583422
            },
            {
                "latitude": 52.566953,
                "longitude": 13.583425
            },
            {
                "latitude": 52.566792,
                "longitude": 13.583429
            },
            {
                "latitude": 52.566768,
                "longitude": 13.583427
            },
            {
                "latitude": 52.566742,
                "longitude": 13.583422
            },
            {
                "latitude": 52.566713,
                "longitude": 13.583415
            },
            {
                "latitude": 52.566668,
                "longitude": 13.583394
            },
            {
                "latitude": 52.566568,
                "longitude": 13.583342
            },
            {
                "latitude": 52.566331,
                "longitude": 13.58322
            },
            {
                "latitude": 52.566284,
                "longitude": 13.583193
            },
            {
                "latitude": 52.566193,
                "longitude": 13.583163
            },
            {
                "latitude": 52.566051,
                "longitude": 13.583118
            },
            {
                "latitude": 52.565985,
                "longitude": 13.583109
            },
            {
                "latitude": 52.565926,
                "longitude": 13.583117
            },
            {
                "latitude": 52.565867,
                "longitude": 13.583127
            },
            {
                "latitude": 52.565657,
                "longitude": 13.583206
            },
            {
                "latitude": 52.565589,
                "longitude": 13.583232
            },
            {
                "latitude": 52.565552,
                "longitude": 13.583232
            },
            {
                "latitude": 52.565459,
                "longitude": 13.583213
            },
            {
                "latitude": 52.565357,
                "longitude": 13.58317
            },
            {
                "latitude": 52.565334,
                "longitude": 13.583164
            },
            {
                "latitude": 52.565299,
                "longitude": 13.583162
            },
            {
                "latitude": 52.565213,
                "longitude": 13.583167
            },
            {
                "latitude": 52.565096,
                "longitude": 13.58322
            },
            {
                "latitude": 52.564955,
                "longitude": 13.583276
            },
            {
                "latitude": 52.564854,
                "longitude": 13.583316
            },
            {
                "latitude": 52.564684,
                "longitude": 13.583385
            },
            {
                "latitude": 52.564337,
                "longitude": 13.583613
            },
            {
                "latitude": 52.563978,
                "longitude": 13.583843
            },
            {
                "latitude": 52.563926,
                "longitude": 13.583872
            },
            {
                "latitude": 52.563822,
                "longitude": 13.583913
            },
            {
                "latitude": 52.563762,
                "longitude": 13.583935
            },
            {
                "latitude": 52.563703,
                "longitude": 13.58394
            },
            {
                "latitude": 52.563675,
                "longitude": 13.583943
            },
            {
                "latitude": 52.563648,
                "longitude": 13.583942
            },
            {
                "latitude": 52.563617,
                "longitude": 13.583939
            },
            {
                "latitude": 52.56359,
                "longitude": 13.583927
            },
            {
                "latitude": 52.563552,
                "longitude": 13.583915
            },
            {
                "latitude": 52.563508,
                "longitude": 13.5839
            },
            {
                "latitude": 52.563439,
                "longitude": 13.583878
            },
            {
                "latitude": 52.563391,
                "longitude": 13.583873
            },
            {
                "latitude": 52.563256,
                "longitude": 13.583853
            },
            {
                "latitude": 52.563019,
                "longitude": 13.583811
            },
            {
                "latitude": 52.562606,
                "longitude": 13.583833
            },
            {
                "latitude": 52.562206,
                "longitude": 13.583974
            },
            {
                "latitude": 52.561816,
                "longitude": 13.584113
            },
            {
                "latitude": 52.56126,
                "longitude": 13.584327
            },
            {
                "latitude": 52.561044,
                "longitude": 13.58436
            },
            {
                "latitude": 52.560706,
                "longitude": 13.584412
            },
            {
                "latitude": 52.560504,
                "longitude": 13.584435
            },
            {
                "latitude": 52.560297,
                "longitude": 13.584448
            },
            {
                "latitude": 52.560206,
                "longitude": 13.584448
            },
            {
                "latitude": 52.560028,
                "longitude": 13.58444
            },
            {
                "latitude": 52.559852,
                "longitude": 13.584434
            },
            {
                "latitude": 52.559604,
                "longitude": 13.584556
            },
            {
                "latitude": 52.559487,
                "longitude": 13.584613
            },
            {
                "latitude": 52.559327,
                "longitude": 13.584699
            },
            {
                "latitude": 52.55914,
                "longitude": 13.584858
            },
            {
                "latitude": 52.559085,
                "longitude": 13.584886
            },
            {
                "latitude": 52.558921,
                "longitude": 13.585045
            },
            {
                "latitude": 52.558801,
                "longitude": 13.585201
            },
            {
                "latitude": 52.558718,
                "longitude": 13.585302
            },
            {
                "latitude": 52.558675,
                "longitude": 13.585375
            },
            {
                "latitude": 52.558621,
                "longitude": 13.58542
            },
            {
                "latitude": 52.558563,
                "longitude": 13.585517
            },
            {
                "latitude": 52.558486,
                "longitude": 13.585621
            },
            {
                "latitude": 52.558369,
                "longitude": 13.585753
            },
            {
                "latitude": 52.558089,
                "longitude": 13.586056
            },
            {
                "latitude": 52.557817,
                "longitude": 13.586351
            },
            {
                "latitude": 52.557693,
                "longitude": 13.58648
            },
            {
                "latitude": 52.557524,
                "longitude": 13.586571
            },
            {
                "latitude": 52.557418,
                "longitude": 13.586623
            },
            {
                "latitude": 52.557338,
                "longitude": 13.586644
            },
            {
                "latitude": 52.557171,
                "longitude": 13.586682
            },
            {
                "latitude": 52.556979,
                "longitude": 13.586756
            },
            {
                "latitude": 52.556714,
                "longitude": 13.586894
            },
            {
                "latitude": 52.556209,
                "longitude": 13.587355
            },
            {
                "latitude": 52.555951,
                "longitude": 13.587493
            },
            {
                "latitude": 52.555817,
                "longitude": 13.587499
            },
            {
                "latitude": 52.555627,
                "longitude": 13.587601
            },
            {
                "latitude": 52.555222,
                "longitude": 13.587637
            },
            {
                "latitude": 52.555091,
                "longitude": 13.587702
            },
            {
                "latitude": 52.554987,
                "longitude": 13.587717
            },
            {
                "latitude": 52.554886,
                "longitude": 13.587726
            },
            {
                "latitude": 52.554776,
                "longitude": 13.587724
            },
            {
                "latitude": 52.554722,
                "longitude": 13.587723
            },
            {
                "latitude": 52.554593,
                "longitude": 13.587751
            },
            {
                "latitude": 52.554307,
                "longitude": 13.587725
            },
            {
                "latitude": 52.554102,
                "longitude": 13.587749
            },
            {
                "latitude": 52.554066,
                "longitude": 13.587746
            },
            {
                "latitude": 52.553879,
                "longitude": 13.587708
            },
            {
                "latitude": 52.553784,
                "longitude": 13.587749
            },
            {
                "latitude": 52.553616,
                "longitude": 13.587785
            },
            {
                "latitude": 52.553518,
                "longitude": 13.587775
            },
            {
                "latitude": 52.553416,
                "longitude": 13.587785
            },
            {
                "latitude": 52.553331,
                "longitude": 13.587774
            },
            {
                "latitude": 52.553128,
                "longitude": 13.587682
            },
            {
                "latitude": 52.552916,
                "longitude": 13.587654
            },
            {
                "latitude": 52.552565,
                "longitude": 13.587545
            },
            {
                "latitude": 52.552424,
                "longitude": 13.587459
            },
            {
                "latitude": 52.552322,
                "longitude": 13.587342
            },
            {
                "latitude": 52.552263,
                "longitude": 13.587301
            },
            {
                "latitude": 52.552187,
                "longitude": 13.587257
            },
            {
                "latitude": 52.552057,
                "longitude": 13.587189
            },
            {
                "latitude": 52.551914,
                "longitude": 13.587091
            },
            {
                "latitude": 52.5518,
                "longitude": 13.586997
            },
            {
                "latitude": 52.551734,
                "longitude": 13.586951
            },
            {
                "latitude": 52.551679,
                "longitude": 13.586931
            },
            {
                "latitude": 52.551641,
                "longitude": 13.58692
            },
            {
                "latitude": 52.551516,
                "longitude": 13.586927
            },
            {
                "latitude": 52.551362,
                "longitude": 13.586927
            },
            {
                "latitude": 52.551177,
                "longitude": 13.586931
            },
            {
                "latitude": 52.551025,
                "longitude": 13.586872
            },
            {
                "latitude": 52.550864,
                "longitude": 13.586784
            },
            {
                "latitude": 52.550546,
                "longitude": 13.586609
            },
            {
                "latitude": 52.550458,
                "longitude": 13.586573
            },
            {
                "latitude": 52.550399,
                "longitude": 13.586555
            },
            {
                "latitude": 52.550241,
                "longitude": 13.586515
            },
            {
                "latitude": 52.550184,
                "longitude": 13.586487
            },
            {
                "latitude": 52.550129,
                "longitude": 13.586466
            },
            {
                "latitude": 52.550034,
                "longitude": 13.586426
            },
            {
                "latitude": 52.549952,
                "longitude": 13.586387
            },
            {
                "latitude": 52.549936,
                "longitude": 13.586384
            },
            {
                "latitude": 52.549785,
                "longitude": 13.586382
            },
            {
                "latitude": 52.54976,
                "longitude": 13.586553
            },
            {
                "latitude": 52.549596,
                "longitude": 13.587007
            },
            {
                "latitude": 52.549556,
                "longitude": 13.587122
            },
            {
                "latitude": 52.54947,
                "longitude": 13.587361
            },
            {
                "latitude": 52.549454,
                "longitude": 13.587409
            },
            {
                "latitude": 52.549449,
                "longitude": 13.587428
            },
            {
                "latitude": 52.549011,
                "longitude": 13.590044
            },
            {
                "latitude": 52.548742,
                "longitude": 13.591659
            },
            {
                "latitude": 52.548675,
                "longitude": 13.592044
            },
            {
                "latitude": 52.548634,
                "longitude": 13.592297
            },
            {
                "latitude": 52.54859,
                "longitude": 13.592558
            },
            {
                "latitude": 52.548546,
                "longitude": 13.592818
            },
            {
                "latitude": 52.548513,
                "longitude": 13.593011
            },
            {
                "latitude": 52.548489,
                "longitude": 13.593156
            },
            {
                "latitude": 52.548254,
                "longitude": 13.594554
            },
            {
                "latitude": 52.547959,
                "longitude": 13.59631
            },
            {
                "latitude": 52.547944,
                "longitude": 13.596405
            },
            {
                "latitude": 52.547681,
                "longitude": 13.59797
            },
            {
                "latitude": 52.547525,
                "longitude": 13.598898
            },
            {
                "latitude": 52.54751,
                "longitude": 13.59899
            },
            {
                "latitude": 52.547348,
                "longitude": 13.599959
            },
            {
                "latitude": 52.547166,
                "longitude": 13.601038
            },
            {
                "latitude": 52.547033,
                "longitude": 13.601837
            },
            {
                "latitude": 52.546749,
                "longitude": 13.603528
            },
            {
                "latitude": 52.546729,
                "longitude": 13.603642
            },
            {
                "latitude": 52.546715,
                "longitude": 13.603723
            },
            {
                "latitude": 52.546609,
                "longitude": 13.604339
            },
            {
                "latitude": 52.54655,
                "longitude": 13.604719
            },
            {
                "latitude": 52.546233,
                "longitude": 13.606608
            },
            {
                "latitude": 52.546077,
                "longitude": 13.607536
            },
            {
                "latitude": 52.546003,
                "longitude": 13.608002
            },
            {
                "latitude": 52.545976,
                "longitude": 13.608149
            },
            {
                "latitude": 52.545882,
                "longitude": 13.60871
            },
            {
                "latitude": 52.545849,
                "longitude": 13.608912
            },
            {
                "latitude": 52.545763,
                "longitude": 13.6094
            },
            {
                "latitude": 52.545729,
                "longitude": 13.609605
            },
            {
                "latitude": 52.545633,
                "longitude": 13.610197
            },
            {
                "latitude": 52.545567,
                "longitude": 13.610598
            },
            {
                "latitude": 52.545022,
                "longitude": 13.61386
            },
            {
                "latitude": 52.544796,
                "longitude": 13.615227
            },
            {
                "latitude": 52.544565,
                "longitude": 13.616615
            },
            {
                "latitude": 52.544436,
                "longitude": 13.617385
            },
            {
                "latitude": 52.54435,
                "longitude": 13.617907
            },
            {
                "latitude": 52.544215,
                "longitude": 13.618716
            },
            {
                "latitude": 52.544174,
                "longitude": 13.619194
            },
            {
                "latitude": 52.544159,
                "longitude": 13.61937
            },
            {
                "latitude": 52.544127,
                "longitude": 13.619737
            },
            {
                "latitude": 52.544094,
                "longitude": 13.620126
            },
            {
                "latitude": 52.543926,
                "longitude": 13.622071
            },
            {
                "latitude": 52.543819,
                "longitude": 13.623313
            },
            {
                "latitude": 52.543811,
                "longitude": 13.62349
            },
            {
                "latitude": 52.543753,
                "longitude": 13.624174
            },
            {
                "latitude": 52.5437,
                "longitude": 13.624802
            },
            {
                "latitude": 52.543626,
                "longitude": 13.625693
            },
            {
                "latitude": 52.543533,
                "longitude": 13.62673
            },
            {
                "latitude": 52.54336,
                "longitude": 13.628604
            },
            {
                "latitude": 52.543195,
                "longitude": 13.630428
            },
            {
                "latitude": 52.543065,
                "longitude": 13.631842
            },
            {
                "latitude": 52.542929,
                "longitude": 13.633336
            },
            {
                "latitude": 52.542866,
                "longitude": 13.634015
            },
            {
                "latitude": 52.542826,
                "longitude": 13.634401
            },
            {
                "latitude": 52.542631,
                "longitude": 13.634763
            },
            {
                "latitude": 52.542305,
                "longitude": 13.635452
            },
            {
                "latitude": 52.542282,
                "longitude": 13.635579
            },
            {
                "latitude": 52.542241,
                "longitude": 13.636473
            },
            {
                "latitude": 52.542255,
                "longitude": 13.637376
            },
            {
                "latitude": 52.540921,
                "longitude": 13.637651
            },
            {
                "latitude": 52.540392,
                "longitude": 13.637116
            },
            {
                "latitude": 52.540033,
                "longitude": 13.636754
            },
            {
                "latitude": 52.539851,
                "longitude": 13.636551
            },
            {
                "latitude": 52.539665,
                "longitude": 13.636372
            },
            {
                "latitude": 52.5396,
                "longitude": 13.636298
            },
            {
                "latitude": 52.539538,
                "longitude": 13.636221
            },
            {
                "latitude": 52.539227,
                "longitude": 13.63593
            },
            {
                "latitude": 52.53904,
                "longitude": 13.635741
            },
            {
                "latitude": 52.538978,
                "longitude": 13.635679
            },
            {
                "latitude": 52.538878,
                "longitude": 13.635579
            },
            {
                "latitude": 52.538451,
                "longitude": 13.635142
            },
            {
                "latitude": 52.538224,
                "longitude": 13.634905
            },
            {
                "latitude": 52.538257,
                "longitude": 13.634746
            },
            {
                "latitude": 52.537928,
                "longitude": 13.634554
            },
            {
                "latitude": 52.537935,
                "longitude": 13.634517
            },
            {
                "latitude": 52.537919,
                "longitude": 13.634507
            },
            {
                "latitude": 52.537944,
                "longitude": 13.634385
            },
            {
                "latitude": 52.537975,
                "longitude": 13.634402
            },
            {
                "latitude": 52.538027,
                "longitude": 13.634165
            },
            {
                "latitude": 52.537652,
                "longitude": 13.633947
            },
            {
                "latitude": 52.537702,
                "longitude": 13.63372
            },
            {
                "latitude": 52.537816,
                "longitude": 13.63339
            },
            {
                "latitude": 52.537867,
                "longitude": 13.633122
            },
            {
                "latitude": 52.537802,
                "longitude": 13.633087
            },
            {
                "latitude": 52.537793,
                "longitude": 13.632791
            },
            {
                "latitude": 52.537897,
                "longitude": 13.632197
            },
            {
                "latitude": 52.537955,
                "longitude": 13.631872
            },
            {
                "latitude": 52.538002,
                "longitude": 13.631613
            },
            {
                "latitude": 52.53779,
                "longitude": 13.630889
            },
            {
                "latitude": 52.537682,
                "longitude": 13.630699
            },
            {
                "latitude": 52.537625,
                "longitude": 13.630612
            },
            {
                "latitude": 52.537622,
                "longitude": 13.630578
            },
            {
                "latitude": 52.537793,
                "longitude": 13.629711
            },
            {
                "latitude": 52.537882,
                "longitude": 13.629254
            },
            {
                "latitude": 52.537933,
                "longitude": 13.628991
            },
            {
                "latitude": 52.537977,
                "longitude": 13.628859
            },
            {
                "latitude": 52.537756,
                "longitude": 13.628596
            },
            {
                "latitude": 52.537713,
                "longitude": 13.628532
            },
            {
                "latitude": 52.53768,
                "longitude": 13.628478
            },
            {
                "latitude": 52.537638,
                "longitude": 13.628397
            },
            {
                "latitude": 52.537568,
                "longitude": 13.62822
            },
            {
                "latitude": 52.537546,
                "longitude": 13.628131
            },
            {
                "latitude": 52.53753,
                "longitude": 13.628043
            },
            {
                "latitude": 52.537507,
                "longitude": 13.627792
            },
            {
                "latitude": 52.537485,
                "longitude": 13.627539
            },
            {
                "latitude": 52.53753,
                "longitude": 13.6273
            },
            {
                "latitude": 52.537572,
                "longitude": 13.627072
            },
            {
                "latitude": 52.53759,
                "longitude": 13.626931
            },
            {
                "latitude": 52.53764,
                "longitude": 13.626709
            },
            {
                "latitude": 52.537648,
                "longitude": 13.626513
            },
            {
                "latitude": 52.537671,
                "longitude": 13.626316
            },
            {
                "latitude": 52.537752,
                "longitude": 13.625972
            },
            {
                "latitude": 52.537777,
                "longitude": 13.625737
            },
            {
                "latitude": 52.53784,
                "longitude": 13.625513
            },
            {
                "latitude": 52.537877,
                "longitude": 13.625318
            },
            {
                "latitude": 52.537928,
                "longitude": 13.625124
            },
            {
                "latitude": 52.537979,
                "longitude": 13.625013
            },
            {
                "latitude": 52.538052,
                "longitude": 13.624881
            },
            {
                "latitude": 52.5381,
                "longitude": 13.624825
            },
            {
                "latitude": 52.537784,
                "longitude": 13.624897
            },
            {
                "latitude": 52.537197,
                "longitude": 13.62503
            },
            {
                "latitude": 52.536909,
                "longitude": 13.625094
            },
            {
                "latitude": 52.536285,
                "longitude": 13.625236
            },
            {
                "latitude": 52.535526,
                "longitude": 13.625409
            },
            {
                "latitude": 52.535271,
                "longitude": 13.625466
            },
            {
                "latitude": 52.534811,
                "longitude": 13.62557
            },
            {
                "latitude": 52.534505,
                "longitude": 13.62564
            },
            {
                "latitude": 52.534198,
                "longitude": 13.625709
            },
            {
                "latitude": 52.534039,
                "longitude": 13.625744
            },
            {
                "latitude": 52.533584,
                "longitude": 13.62481
            },
            {
                "latitude": 52.533105,
                "longitude": 13.624935
            },
            {
                "latitude": 52.532711,
                "longitude": 13.625038
            },
            {
                "latitude": 52.532193,
                "longitude": 13.625174
            },
            {
                "latitude": 52.531793,
                "longitude": 13.625276
            },
            {
                "latitude": 52.531227,
                "longitude": 13.625432
            },
            {
                "latitude": 52.530967,
                "longitude": 13.625492
            },
            {
                "latitude": 52.53056,
                "longitude": 13.625593
            },
            {
                "latitude": 52.530184,
                "longitude": 13.625687
            },
            {
                "latitude": 52.530404,
                "longitude": 13.626004
            },
            {
                "latitude": 52.530128,
                "longitude": 13.626737
            },
            {
                "latitude": 52.530167,
                "longitude": 13.626775
            },
            {
                "latitude": 52.530186,
                "longitude": 13.626997
            },
            {
                "latitude": 52.530349,
                "longitude": 13.62886
            },
            {
                "latitude": 52.53039,
                "longitude": 13.629323
            },
            {
                "latitude": 52.530435,
                "longitude": 13.629787
            },
            {
                "latitude": 52.530473,
                "longitude": 13.630265
            },
            {
                "latitude": 52.530506,
                "longitude": 13.630703
            },
            {
                "latitude": 52.530573,
                "longitude": 13.631558
            },
            {
                "latitude": 52.530553,
                "longitude": 13.632233
            },
            {
                "latitude": 52.530532,
                "longitude": 13.632918
            },
            {
                "latitude": 52.530498,
                "longitude": 13.633865
            },
            {
                "latitude": 52.53048,
                "longitude": 13.634395
            },
            {
                "latitude": 52.530493,
                "longitude": 13.635682
            },
            {
                "latitude": 52.530506,
                "longitude": 13.636589
            },
            {
                "latitude": 52.530507,
                "longitude": 13.636884
            },
            {
                "latitude": 52.530488,
                "longitude": 13.63823
            },
            {
                "latitude": 52.530452,
                "longitude": 13.639777
            },
            {
                "latitude": 52.530431,
                "longitude": 13.64036
            },
            {
                "latitude": 52.530423,
                "longitude": 13.64059
            },
            {
                "latitude": 52.530425,
                "longitude": 13.640636
            },
            {
                "latitude": 52.530324,
                "longitude": 13.641682
            },
            {
                "latitude": 52.530212,
                "longitude": 13.642209
            },
            {
                "latitude": 52.530112,
                "longitude": 13.642675
            },
            {
                "latitude": 52.530051,
                "longitude": 13.642954
            },
            {
                "latitude": 52.529891,
                "longitude": 13.643683
            },
            {
                "latitude": 52.529834,
                "longitude": 13.644503
            },
            {
                "latitude": 52.529793,
                "longitude": 13.644976
            },
            {
                "latitude": 52.529683,
                "longitude": 13.646253
            },
            {
                "latitude": 52.529666,
                "longitude": 13.64704
            },
            {
                "latitude": 52.529641,
                "longitude": 13.64853
            },
            {
                "latitude": 52.529721,
                "longitude": 13.649531
            },
            {
                "latitude": 52.529759,
                "longitude": 13.650176
            },
            {
                "latitude": 52.529807,
                "longitude": 13.65099
            },
            {
                "latitude": 52.529819,
                "longitude": 13.65156
            },
            {
                "latitude": 52.52981,
                "longitude": 13.651943
            },
            {
                "latitude": 52.529789,
                "longitude": 13.652509
            },
            {
                "latitude": 52.529779,
                "longitude": 13.652853
            },
            {
                "latitude": 52.529776,
                "longitude": 13.653155
            },
            {
                "latitude": 52.529815,
                "longitude": 13.654375
            },
            {
                "latitude": 52.529823,
                "longitude": 13.65464
            },
            {
                "latitude": 52.529828,
                "longitude": 13.65529
            },
            {
                "latitude": 52.529833,
                "longitude": 13.656153
            },
            {
                "latitude": 52.529838,
                "longitude": 13.656912
            },
            {
                "latitude": 52.528904,
                "longitude": 13.657214
            },
            {
                "latitude": 52.528502,
                "longitude": 13.657303
            },
            {
                "latitude": 52.528413,
                "longitude": 13.657363
            },
            {
                "latitude": 52.528158,
                "longitude": 13.657439
            },
            {
                "latitude": 52.527748,
                "longitude": 13.657555
            },
            {
                "latitude": 52.527433,
                "longitude": 13.6577
            },
            {
                "latitude": 52.527301,
                "longitude": 13.657786
            },
            {
                "latitude": 52.527232,
                "longitude": 13.657795
            },
            {
                "latitude": 52.5268,
                "longitude": 13.657979
            },
            {
                "latitude": 52.526528,
                "longitude": 13.658035
            },
            {
                "latitude": 52.526383,
                "longitude": 13.658095
            },
            {
                "latitude": 52.52624,
                "longitude": 13.658216
            },
            {
                "latitude": 52.526097,
                "longitude": 13.658408
            },
            {
                "latitude": 52.526014,
                "longitude": 13.658466
            },
            {
                "latitude": 52.525947,
                "longitude": 13.658503
            },
            {
                "latitude": 52.525738,
                "longitude": 13.658171
            },
            {
                "latitude": 52.525476,
                "longitude": 13.657728
            },
            {
                "latitude": 52.524978,
                "longitude": 13.656908
            },
            {
                "latitude": 52.524431,
                "longitude": 13.656002
            },
            {
                "latitude": 52.524236,
                "longitude": 13.655674
            },
            {
                "latitude": 52.524063,
                "longitude": 13.655335
            },
            {
                "latitude": 52.523955,
                "longitude": 13.655095
            },
            {
                "latitude": 52.523882,
                "longitude": 13.654927
            },
            {
                "latitude": 52.523648,
                "longitude": 13.654357
            },
            {
                "latitude": 52.523331,
                "longitude": 13.653578
            },
            {
                "latitude": 52.522915,
                "longitude": 13.652555
            },
            {
                "latitude": 52.522599,
                "longitude": 13.651774
            },
            {
                "latitude": 52.522243,
                "longitude": 13.650897
            },
            {
                "latitude": 52.5218,
                "longitude": 13.649811
            },
            {
                "latitude": 52.521311,
                "longitude": 13.648615
            },
            {
                "latitude": 52.520977,
                "longitude": 13.647806
            },
            {
                "latitude": 52.520713,
                "longitude": 13.647167
            },
            {
                "latitude": 52.520675,
                "longitude": 13.647065
            },
            {
                "latitude": 52.520618,
                "longitude": 13.646939
            },
            {
                "latitude": 52.520519,
                "longitude": 13.646722
            },
            {
                "latitude": 52.520404,
                "longitude": 13.646474
            },
            {
                "latitude": 52.52009,
                "longitude": 13.645794
            },
            {
                "latitude": 52.519791,
                "longitude": 13.645148
            },
            {
                "latitude": 52.519446,
                "longitude": 13.644401
            },
            {
                "latitude": 52.519147,
                "longitude": 13.643751
            },
            {
                "latitude": 52.518815,
                "longitude": 13.643035
            },
            {
                "latitude": 52.518549,
                "longitude": 13.642458
            },
            {
                "latitude": 52.51828,
                "longitude": 13.642016
            },
            {
                "latitude": 52.517945,
                "longitude": 13.641465
            },
            {
                "latitude": 52.517092,
                "longitude": 13.640204
            },
            {
                "latitude": 52.516697,
                "longitude": 13.639666
            },
            {
                "latitude": 52.516395,
                "longitude": 13.639181
            },
            {
                "latitude": 52.51603,
                "longitude": 13.638589
            },
            {
                "latitude": 52.515657,
                "longitude": 13.637984
            },
            {
                "latitude": 52.515317,
                "longitude": 13.637408
            },
            {
                "latitude": 52.515252,
                "longitude": 13.637298
            },
            {
                "latitude": 52.515127,
                "longitude": 13.637091
            },
            {
                "latitude": 52.514817,
                "longitude": 13.636635
            },
            {
                "latitude": 52.514663,
                "longitude": 13.636409
            },
            {
                "latitude": 52.51451,
                "longitude": 13.636189
            },
            {
                "latitude": 52.514217,
                "longitude": 13.635783
            },
            {
                "latitude": 52.513949,
                "longitude": 13.635502
            },
            {
                "latitude": 52.513852,
                "longitude": 13.635389
            },
            {
                "latitude": 52.513699,
                "longitude": 13.635202
            },
            {
                "latitude": 52.513494,
                "longitude": 13.634957
            },
            {
                "latitude": 52.513422,
                "longitude": 13.634869
            },
            {
                "latitude": 52.513354,
                "longitude": 13.634795
            },
            {
                "latitude": 52.512845,
                "longitude": 13.634179
            },
            {
                "latitude": 52.512438,
                "longitude": 13.633808
            },
            {
                "latitude": 52.512164,
                "longitude": 13.633555
            },
            {
                "latitude": 52.511873,
                "longitude": 13.633289
            },
            {
                "latitude": 52.511731,
                "longitude": 13.63316
            },
            {
                "latitude": 52.511622,
                "longitude": 13.633069
            },
            {
                "latitude": 52.511429,
                "longitude": 13.632914
            },
            {
                "latitude": 52.51119,
                "longitude": 13.632721
            },
            {
                "latitude": 52.51088,
                "longitude": 13.632481
            },
            {
                "latitude": 52.510394,
                "longitude": 13.632111
            },
            {
                "latitude": 52.509902,
                "longitude": 13.631766
            },
            {
                "latitude": 52.509473,
                "longitude": 13.631467
            },
            {
                "latitude": 52.508946,
                "longitude": 13.631103
            },
            {
                "latitude": 52.508749,
                "longitude": 13.630965
            },
            {
                "latitude": 52.508079,
                "longitude": 13.630486
            },
            {
                "latitude": 52.507755,
                "longitude": 13.630255
            },
            {
                "latitude": 52.507012,
                "longitude": 13.629724
            },
            {
                "latitude": 52.506858,
                "longitude": 13.629613
            },
            {
                "latitude": 52.506722,
                "longitude": 13.629515
            },
            {
                "latitude": 52.506625,
                "longitude": 13.629463
            },
            {
                "latitude": 52.506364,
                "longitude": 13.629322
            },
            {
                "latitude": 52.506128,
                "longitude": 13.629196
            },
            {
                "latitude": 52.505557,
                "longitude": 13.628901
            },
            {
                "latitude": 52.505208,
                "longitude": 13.628755
            },
            {
                "latitude": 52.504807,
                "longitude": 13.628599
            },
            {
                "latitude": 52.504375,
                "longitude": 13.628437
            },
            {
                "latitude": 52.503573,
                "longitude": 13.62815
            },
            {
                "latitude": 52.503337,
                "longitude": 13.62807
            },
            {
                "latitude": 52.503064,
                "longitude": 13.627993
            },
            {
                "latitude": 52.502002,
                "longitude": 13.627666
            },
            {
                "latitude": 52.500852,
                "longitude": 13.627343
            },
            {
                "latitude": 52.5005,
                "longitude": 13.627245
            },
            {
                "latitude": 52.500254,
                "longitude": 13.627173
            },
            {
                "latitude": 52.500031,
                "longitude": 13.627104
            },
            {
                "latitude": 52.49979,
                "longitude": 13.627027
            },
            {
                "latitude": 52.499563,
                "longitude": 13.626949
            },
            {
                "latitude": 52.499084,
                "longitude": 13.626773
            },
            {
                "latitude": 52.498291,
                "longitude": 13.626416
            },
            {
                "latitude": 52.49813,
                "longitude": 13.626343
            },
            {
                "latitude": 52.497258,
                "longitude": 13.62587
            },
            {
                "latitude": 52.497191,
                "longitude": 13.625833
            },
            {
                "latitude": 52.497045,
                "longitude": 13.625752
            },
            {
                "latitude": 52.496939,
                "longitude": 13.625684
            },
            {
                "latitude": 52.49657,
                "longitude": 13.625445
            },
            {
                "latitude": 52.496127,
                "longitude": 13.62516
            },
            {
                "latitude": 52.49589,
                "longitude": 13.625004
            },
            {
                "latitude": 52.495247,
                "longitude": 13.624582
            },
            {
                "latitude": 52.495037,
                "longitude": 13.624446
            },
            {
                "latitude": 52.494199,
                "longitude": 13.624006
            },
            {
                "latitude": 52.493747,
                "longitude": 13.625357
            },
            {
                "latitude": 52.493687,
                "longitude": 13.625559
            },
            {
                "latitude": 52.493603,
                "longitude": 13.625844
            },
            {
                "latitude": 52.493406,
                "longitude": 13.626864
            },
            {
                "latitude": 52.493314,
                "longitude": 13.627479
            },
            {
                "latitude": 52.493267,
                "longitude": 13.627866
            },
            {
                "latitude": 52.493037,
                "longitude": 13.629715
            },
            {
                "latitude": 52.492409,
                "longitude": 13.62896
            },
            {
                "latitude": 52.491584,
                "longitude": 13.627962
            },
            {
                "latitude": 52.489349,
                "longitude": 13.625261
            },
            {
                "latitude": 52.489299,
                "longitude": 13.625203
            },
            {
                "latitude": 52.489242,
                "longitude": 13.625135
            },
            {
                "latitude": 52.4882,
                "longitude": 13.623879
            },
            {
                "latitude": 52.487524,
                "longitude": 13.623085
            },
            {
                "latitude": 52.485347,
                "longitude": 13.620442
            },
            {
                "latitude": 52.483636,
                "longitude": 13.618341
            },
            {
                "latitude": 52.482733,
                "longitude": 13.617269
            },
            {
                "latitude": 52.482311,
                "longitude": 13.616769
            },
            {
                "latitude": 52.480791,
                "longitude": 13.614928
            },
            {
                "latitude": 52.480761,
                "longitude": 13.614891
            },
            {
                "latitude": 52.479567,
                "longitude": 13.614581
            },
            {
                "latitude": 52.479342,
                "longitude": 13.614522
            },
            {
                "latitude": 52.478278,
                "longitude": 13.614245
            },
            {
                "latitude": 52.4777,
                "longitude": 13.614093
            },
            {
                "latitude": 52.477633,
                "longitude": 13.614075
            },
            {
                "latitude": 52.477118,
                "longitude": 13.613955
            },
            {
                "latitude": 52.476285,
                "longitude": 13.613728
            },
            {
                "latitude": 52.475619,
                "longitude": 13.613552
            },
            {
                "latitude": 52.475413,
                "longitude": 13.614803
            },
            {
                "latitude": 52.4753,
                "longitude": 13.615452
            },
            {
                "latitude": 52.475133,
                "longitude": 13.615818
            },
            {
                "latitude": 52.47483,
                "longitude": 13.616485
            },
            {
                "latitude": 52.474529,
                "longitude": 13.616119
            },
            {
                "latitude": 52.474468,
                "longitude": 13.616119
            },
            {
                "latitude": 52.474475,
                "longitude": 13.616054
            },
            {
                "latitude": 52.474109,
                "longitude": 13.615607
            },
            {
                "latitude": 52.473673,
                "longitude": 13.615076
            },
            {
                "latitude": 52.473253,
                "longitude": 13.614562
            },
            {
                "latitude": 52.472753,
                "longitude": 13.613954
            },
            {
                "latitude": 52.472223,
                "longitude": 13.613307
            },
            {
                "latitude": 52.472132,
                "longitude": 13.613172
            },
            {
                "latitude": 52.471285,
                "longitude": 13.612137
            },
            {
                "latitude": 52.470833,
                "longitude": 13.611594
            },
            {
                "latitude": 52.470652,
                "longitude": 13.611367
            },
            {
                "latitude": 52.47063,
                "longitude": 13.611498
            },
            {
                "latitude": 52.470602,
                "longitude": 13.611661
            },
            {
                "latitude": 52.470597,
                "longitude": 13.611677
            },
            {
                "latitude": 52.470507,
                "longitude": 13.612176
            },
            {
                "latitude": 52.470398,
                "longitude": 13.612695
            },
            {
                "latitude": 52.470232,
                "longitude": 13.613495
            },
            {
                "latitude": 52.470084,
                "longitude": 13.613959
            },
            {
                "latitude": 52.469954,
                "longitude": 13.614361
            },
            {
                "latitude": 52.469717,
                "longitude": 13.615069
            },
            {
                "latitude": 52.470497,
                "longitude": 13.616142
            },
            {
                "latitude": 52.471009,
                "longitude": 13.616846
            },
            {
                "latitude": 52.471209,
                "longitude": 13.617122
            },
            {
                "latitude": 52.471084,
                "longitude": 13.617673
            },
            {
                "latitude": 52.470652,
                "longitude": 13.620106
            },
            {
                "latitude": 52.470587,
                "longitude": 13.620479
            },
            {
                "latitude": 52.470543,
                "longitude": 13.620725
            },
            {
                "latitude": 52.470464,
                "longitude": 13.621171
            },
            {
                "latitude": 52.470263,
                "longitude": 13.621171
            },
            {
                "latitude": 52.470262,
                "longitude": 13.621136
            },
            {
                "latitude": 52.46991,
                "longitude": 13.621094
            },
            {
                "latitude": 52.469678,
                "longitude": 13.621067
            },
            {
                "latitude": 52.469544,
                "longitude": 13.621053
            },
            {
                "latitude": 52.469439,
                "longitude": 13.621045
            },
            {
                "latitude": 52.469328,
                "longitude": 13.621047
            },
            {
                "latitude": 52.468487,
                "longitude": 13.620936
            },
            {
                "latitude": 52.468451,
                "longitude": 13.621864
            },
            {
                "latitude": 52.468107,
                "longitude": 13.621992
            },
            {
                "latitude": 52.468029,
                "longitude": 13.62201
            },
            {
                "latitude": 52.467564,
                "longitude": 13.622024
            },
            {
                "latitude": 52.467005,
                "longitude": 13.621954
            },
            {
                "latitude": 52.466801,
                "longitude": 13.62174
            },
            {
                "latitude": 52.466668,
                "longitude": 13.621448
            },
            {
                "latitude": 52.466643,
                "longitude": 13.621381
            },
            {
                "latitude": 52.466601,
                "longitude": 13.621667
            },
            {
                "latitude": 52.46652,
                "longitude": 13.622279
            },
            {
                "latitude": 52.466454,
                "longitude": 13.622759
            },
            {
                "latitude": 52.466526,
                "longitude": 13.622901
            },
            {
                "latitude": 52.466607,
                "longitude": 13.623058
            },
            {
                "latitude": 52.46666,
                "longitude": 13.623218
            },
            {
                "latitude": 52.466713,
                "longitude": 13.623374
            },
            {
                "latitude": 52.466892,
                "longitude": 13.623202
            },
            {
                "latitude": 52.467081,
                "longitude": 13.623018
            },
            {
                "latitude": 52.467156,
                "longitude": 13.622978
            },
            {
                "latitude": 52.46726,
                "longitude": 13.623016
            },
            {
                "latitude": 52.467361,
                "longitude": 13.623054
            },
            {
                "latitude": 52.467421,
                "longitude": 13.623052
            },
            {
                "latitude": 52.467475,
                "longitude": 13.623004
            },
            {
                "latitude": 52.467535,
                "longitude": 13.622948
            },
            {
                "latitude": 52.467678,
                "longitude": 13.622793
            },
            {
                "latitude": 52.467784,
                "longitude": 13.622682
            },
            {
                "latitude": 52.467799,
                "longitude": 13.622677
            },
            {
                "latitude": 52.467813,
                "longitude": 13.622681
            },
            {
                "latitude": 52.467826,
                "longitude": 13.622693
            },
            {
                "latitude": 52.467835,
                "longitude": 13.622705
            },
            {
                "latitude": 52.467842,
                "longitude": 13.622724
            },
            {
                "latitude": 52.467845,
                "longitude": 13.622745
            },
            {
                "latitude": 52.46785,
                "longitude": 13.622765
            },
            {
                "latitude": 52.467863,
                "longitude": 13.622827
            },
            {
                "latitude": 52.467889,
                "longitude": 13.622874
            },
            {
                "latitude": 52.46789,
                "longitude": 13.622903
            },
            {
                "latitude": 52.467898,
                "longitude": 13.622931
            },
            {
                "latitude": 52.467908,
                "longitude": 13.62294
            },
            {
                "latitude": 52.467927,
                "longitude": 13.622938
            },
            {
                "latitude": 52.46794,
                "longitude": 13.622919
            },
            {
                "latitude": 52.467995,
                "longitude": 13.622784
            },
            {
                "latitude": 52.468022,
                "longitude": 13.622716
            },
            {
                "latitude": 52.468061,
                "longitude": 13.622606
            },
            {
                "latitude": 52.468146,
                "longitude": 13.622645
            },
            {
                "latitude": 52.468202,
                "longitude": 13.622683
            },
            {
                "latitude": 52.468272,
                "longitude": 13.622742
            },
            {
                "latitude": 52.468326,
                "longitude": 13.622787
            },
            {
                "latitude": 52.468406,
                "longitude": 13.622828
            },
            {
                "latitude": 52.468486,
                "longitude": 13.622868
            },
            {
                "latitude": 52.468699,
                "longitude": 13.622887
            },
            {
                "latitude": 52.468785,
                "longitude": 13.622898
            },
            {
                "latitude": 52.46878,
                "longitude": 13.623136
            },
            {
                "latitude": 52.468778,
                "longitude": 13.623219
            },
            {
                "latitude": 52.468769,
                "longitude": 13.623793
            },
            {
                "latitude": 52.468746,
                "longitude": 13.625208
            },
            {
                "latitude": 52.468908,
                "longitude": 13.625125
            },
            {
                "latitude": 52.469057,
                "longitude": 13.624707
            },
            {
                "latitude": 52.4695,
                "longitude": 13.624745
            },
            {
                "latitude": 52.470144,
                "longitude": 13.624801
            },
            {
                "latitude": 52.470243,
                "longitude": 13.624823
            },
            {
                "latitude": 52.470599,
                "longitude": 13.624879
            },
            {
                "latitude": 52.470863,
                "longitude": 13.624922
            },
            {
                "latitude": 52.471271,
                "longitude": 13.624984
            },
            {
                "latitude": 52.471905,
                "longitude": 13.625073
            },
            {
                "latitude": 52.472473,
                "longitude": 13.625159
            },
            {
                "latitude": 52.472999,
                "longitude": 13.625234
            },
            {
                "latitude": 52.4737,
                "longitude": 13.62534
            },
            {
                "latitude": 52.473678,
                "longitude": 13.625711
            },
            {
                "latitude": 52.473624,
                "longitude": 13.626643
            },
            {
                "latitude": 52.473607,
                "longitude": 13.626987
            },
            {
                "latitude": 52.473584,
                "longitude": 13.627389
            },
            {
                "latitude": 52.473546,
                "longitude": 13.62818
            },
            {
                "latitude": 52.474102,
                "longitude": 13.629439
            },
            {
                "latitude": 52.475027,
                "longitude": 13.631037
            },
            {
                "latitude": 52.475191,
                "longitude": 13.631813
            },
            {
                "latitude": 52.475767,
                "longitude": 13.63448
            },
            {
                "latitude": 52.476018,
                "longitude": 13.635591
            },
            {
                "latitude": 52.476148,
                "longitude": 13.636152
            },
            {
                "latitude": 52.476377,
                "longitude": 13.636734
            },
            {
                "latitude": 52.476771,
                "longitude": 13.637725
            },
            {
                "latitude": 52.477576,
                "longitude": 13.639698
            },
            {
                "latitude": 52.477634,
                "longitude": 13.639842
            },
            {
                "latitude": 52.477691,
                "longitude": 13.639994
            },
            {
                "latitude": 52.478004,
                "longitude": 13.64082
            },
            {
                "latitude": 52.478069,
                "longitude": 13.640991
            },
            {
                "latitude": 52.478227,
                "longitude": 13.641381
            },
            {
                "latitude": 52.478478,
                "longitude": 13.641997
            },
            {
                "latitude": 52.478705,
                "longitude": 13.642565
            },
            {
                "latitude": 52.478808,
                "longitude": 13.642701
            },
            {
                "latitude": 52.479225,
                "longitude": 13.643216
            },
            {
                "latitude": 52.479096,
                "longitude": 13.644097
            },
            {
                "latitude": 52.47898,
                "longitude": 13.644814
            },
            {
                "latitude": 52.478872,
                "longitude": 13.645791
            },
            {
                "latitude": 52.47882,
                "longitude": 13.647308
            },
            {
                "latitude": 52.478802,
                "longitude": 13.647576
            },
            {
                "latitude": 52.478731,
                "longitude": 13.648307
            },
            {
                "latitude": 52.478615,
                "longitude": 13.648688
            },
            {
                "latitude": 52.478328,
                "longitude": 13.649623
            },
            {
                "latitude": 52.478256,
                "longitude": 13.649848
            },
            {
                "latitude": 52.478127,
                "longitude": 13.650239
            },
            {
                "latitude": 52.477976,
                "longitude": 13.650688
            },
            {
                "latitude": 52.477858,
                "longitude": 13.651044
            },
            {
                "latitude": 52.477678,
                "longitude": 13.651625
            },
            {
                "latitude": 52.477462,
                "longitude": 13.652332
            },
            {
                "latitude": 52.477245,
                "longitude": 13.653145
            },
            {
                "latitude": 52.477116,
                "longitude": 13.653642
            },
            {
                "latitude": 52.477015,
                "longitude": 13.654045
            },
            {
                "latitude": 52.476863,
                "longitude": 13.65464
            },
            {
                "latitude": 52.476648,
                "longitude": 13.655459
            },
            {
                "latitude": 52.476392,
                "longitude": 13.656053
            },
            {
                "latitude": 52.475961,
                "longitude": 13.656832
            },
            {
                "latitude": 52.47575,
                "longitude": 13.657166
            },
            {
                "latitude": 52.475001,
                "longitude": 13.658367
            },
            {
                "latitude": 52.474731,
                "longitude": 13.659242
            },
            {
                "latitude": 52.474606,
                "longitude": 13.659658
            },
            {
                "latitude": 52.474521,
                "longitude": 13.659945
            },
            {
                "latitude": 52.474046,
                "longitude": 13.66152
            },
            {
                "latitude": 52.47376,
                "longitude": 13.662647
            },
            {
                "latitude": 52.473661,
                "longitude": 13.663801
            },
            {
                "latitude": 52.473695,
                "longitude": 13.664335
            },
            {
                "latitude": 52.473774,
                "longitude": 13.664623
            },
            {
                "latitude": 52.473952,
                "longitude": 13.665714
            },
            {
                "latitude": 52.474246,
                "longitude": 13.66705
            },
            {
                "latitude": 52.474289,
                "longitude": 13.667239
            },
            {
                "latitude": 52.473855,
                "longitude": 13.667359
            },
            {
                "latitude": 52.473798,
                "longitude": 13.667457
            },
            {
                "latitude": 52.47374,
                "longitude": 13.66756
            },
            {
                "latitude": 52.47359,
                "longitude": 13.668264
            },
            {
                "latitude": 52.473443,
                "longitude": 13.668952
            },
            {
                "latitude": 52.473358,
                "longitude": 13.669228
            },
            {
                "latitude": 52.473284,
                "longitude": 13.669468
            },
            {
                "latitude": 52.473091,
                "longitude": 13.670098
            },
            {
                "latitude": 52.472838,
                "longitude": 13.670579
            },
            {
                "latitude": 52.472283,
                "longitude": 13.671612
            },
            {
                "latitude": 52.471399,
                "longitude": 13.673365
            },
            {
                "latitude": 52.470842,
                "longitude": 13.674789
            },
            {
                "latitude": 52.470662,
                "longitude": 13.675246
            },
            {
                "latitude": 52.470023,
                "longitude": 13.676412
            },
            {
                "latitude": 52.469863,
                "longitude": 13.676869
            },
            {
                "latitude": 52.469398,
                "longitude": 13.67819
            },
            {
                "latitude": 52.469324,
                "longitude": 13.678395
            },
            {
                "latitude": 52.469237,
                "longitude": 13.678645
            },
            {
                "latitude": 52.469131,
                "longitude": 13.678759
            },
            {
                "latitude": 52.469124,
                "longitude": 13.678765
            },
            {
                "latitude": 52.469124,
                "longitude": 13.678772
            },
            {
                "latitude": 52.469118,
                "longitude": 13.67878
            },
            {
                "latitude": 52.469086,
                "longitude": 13.678813
            },
            {
                "latitude": 52.469083,
                "longitude": 13.67881
            },
            {
                "latitude": 52.469066,
                "longitude": 13.678829
            },
            {
                "latitude": 52.468991,
                "longitude": 13.678908
            },
            {
                "latitude": 52.468929,
                "longitude": 13.678976
            },
            {
                "latitude": 52.46853,
                "longitude": 13.679405
            },
            {
                "latitude": 52.468425,
                "longitude": 13.679519
            },
            {
                "latitude": 52.468301,
                "longitude": 13.679653
            },
            {
                "latitude": 52.468196,
                "longitude": 13.679767
            },
            {
                "latitude": 52.467957,
                "longitude": 13.680026
            },
            {
                "latitude": 52.467894,
                "longitude": 13.680095
            },
            {
                "latitude": 52.467827,
                "longitude": 13.680168
            },
            {
                "latitude": 52.467681,
                "longitude": 13.680382
            },
            {
                "latitude": 52.467627,
                "longitude": 13.680463
            },
            {
                "latitude": 52.46757,
                "longitude": 13.680544
            },
            {
                "latitude": 52.467459,
                "longitude": 13.680707
            },
            {
                "latitude": 52.467286,
                "longitude": 13.68096
            },
            {
                "latitude": 52.467085,
                "longitude": 13.681254
            },
            {
                "latitude": 52.466235,
                "longitude": 13.682525
            },
            {
                "latitude": 52.46607,
                "longitude": 13.682777
            },
            {
                "latitude": 52.465665,
                "longitude": 13.684363
            },
            {
                "latitude": 52.465557,
                "longitude": 13.68479
            },
            {
                "latitude": 52.465476,
                "longitude": 13.685112
            },
            {
                "latitude": 52.465411,
                "longitude": 13.685392
            },
            {
                "latitude": 52.46529,
                "longitude": 13.685915
            },
            {
                "latitude": 52.465139,
                "longitude": 13.686564
            },
            {
                "latitude": 52.465084,
                "longitude": 13.687459
            },
            {
                "latitude": 52.465068,
                "longitude": 13.687726
            },
            {
                "latitude": 52.465035,
                "longitude": 13.688243
            },
            {
                "latitude": 52.465026,
                "longitude": 13.688401
            },
            {
                "latitude": 52.465021,
                "longitude": 13.688965
            },
            {
                "latitude": 52.465018,
                "longitude": 13.689314
            },
            {
                "latitude": 52.465013,
                "longitude": 13.689833
            },
            {
                "latitude": 52.464742,
                "longitude": 13.690974
            },
            {
                "latitude": 52.464551,
                "longitude": 13.69247
            },
            {
                "latitude": 52.464405,
                "longitude": 13.694114
            },
            {
                "latitude": 52.464186,
                "longitude": 13.695435
            },
            {
                "latitude": 52.46402,
                "longitude": 13.695356
            },
            {
                "latitude": 52.464004,
                "longitude": 13.695616
            },
            {
                "latitude": 52.463497,
                "longitude": 13.695923
            },
            {
                "latitude": 52.462839,
                "longitude": 13.696338
            },
            {
                "latitude": 52.462661,
                "longitude": 13.696452
            },
            {
                "latitude": 52.462472,
                "longitude": 13.696578
            },
            {
                "latitude": 52.462292,
                "longitude": 13.696699
            },
            {
                "latitude": 52.461737,
                "longitude": 13.69708
            },
            {
                "latitude": 52.461217,
                "longitude": 13.697269
            },
            {
                "latitude": 52.460491,
                "longitude": 13.697531
            },
            {
                "latitude": 52.460359,
                "longitude": 13.697548
            },
            {
                "latitude": 52.46025,
                "longitude": 13.697561
            },
            {
                "latitude": 52.459896,
                "longitude": 13.697601
            },
            {
                "latitude": 52.459763,
                "longitude": 13.697616
            },
            {
                "latitude": 52.45954,
                "longitude": 13.69763
            },
            {
                "latitude": 52.459296,
                "longitude": 13.697646
            },
            {
                "latitude": 52.458496,
                "longitude": 13.697695
            },
            {
                "latitude": 52.457288,
                "longitude": 13.698487
            },
            {
                "latitude": 52.456689,
                "longitude": 13.698626
            },
            {
                "latitude": 52.45648,
                "longitude": 13.698676
            },
            {
                "latitude": 52.455864,
                "longitude": 13.698578
            },
            {
                "latitude": 52.45561,
                "longitude": 13.698528
            },
            {
                "latitude": 52.455261,
                "longitude": 13.69835
            },
            {
                "latitude": 52.455184,
                "longitude": 13.699033
            },
            {
                "latitude": 52.454989,
                "longitude": 13.700229
            },
            {
                "latitude": 52.454936,
                "longitude": 13.700829
            },
            {
                "latitude": 52.454866,
                "longitude": 13.701489
            },
            {
                "latitude": 52.454865,
                "longitude": 13.701728
            },
            {
                "latitude": 52.454853,
                "longitude": 13.703142
            },
            {
                "latitude": 52.454809,
                "longitude": 13.703853
            },
            {
                "latitude": 52.454761,
                "longitude": 13.704613
            },
            {
                "latitude": 52.455617,
                "longitude": 13.70524
            },
            {
                "latitude": 52.456658,
                "longitude": 13.705399
            },
            {
                "latitude": 52.457698,
                "longitude": 13.705586
            },
            {
                "latitude": 52.458786,
                "longitude": 13.705479
            },
            {
                "latitude": 52.459438,
                "longitude": 13.705349
            },
            {
                "latitude": 52.459688,
                "longitude": 13.705294
            },
            {
                "latitude": 52.459868,
                "longitude": 13.705255
            },
            {
                "latitude": 52.459999,
                "longitude": 13.704093
            },
            {
                "latitude": 52.460045,
                "longitude": 13.703354
            },
            {
                "latitude": 52.460455,
                "longitude": 13.703165
            },
            {
                "latitude": 52.461165,
                "longitude": 13.702969
            },
            {
                "latitude": 52.462261,
                "longitude": 13.702807
            },
            {
                "latitude": 52.46287,
                "longitude": 13.702663
            },
            {
                "latitude": 52.463315,
                "longitude": 13.702559
            },
            {
                "latitude": 52.463662,
                "longitude": 13.702406
            },
            {
                "latitude": 52.464079,
                "longitude": 13.702224
            },
            {
                "latitude": 52.464366,
                "longitude": 13.702096
            },
            {
                "latitude": 52.464522,
                "longitude": 13.701974
            },
            {
                "latitude": 52.464945,
                "longitude": 13.701637
            },
            {
                "latitude": 52.465383,
                "longitude": 13.701289
            },
            {
                "latitude": 52.465786,
                "longitude": 13.700969
            },
            {
                "latitude": 52.466095,
                "longitude": 13.700722
            },
            {
                "latitude": 52.466445,
                "longitude": 13.700454
            },
            {
                "latitude": 52.466847,
                "longitude": 13.700151
            },
            {
                "latitude": 52.467,
                "longitude": 13.700037
            },
            {
                "latitude": 52.467257,
                "longitude": 13.699844
            },
            {
                "latitude": 52.467568,
                "longitude": 13.69961
            },
            {
                "latitude": 52.467898,
                "longitude": 13.699362
            },
            {
                "latitude": 52.468071,
                "longitude": 13.699233
            },
            {
                "latitude": 52.46828,
                "longitude": 13.699076
            },
            {
                "latitude": 52.468253,
                "longitude": 13.700096
            },
            {
                "latitude": 52.468239,
                "longitude": 13.700702
            },
            {
                "latitude": 52.468224,
                "longitude": 13.701259
            },
            {
                "latitude": 52.4678,
                "longitude": 13.701662
            },
            {
                "latitude": 52.467537,
                "longitude": 13.701913
            },
            {
                "latitude": 52.467208,
                "longitude": 13.702462
            },
            {
                "latitude": 52.466925,
                "longitude": 13.702984
            },
            {
                "latitude": 52.466757,
                "longitude": 13.703292
            },
            {
                "latitude": 52.466635,
                "longitude": 13.703519
            },
            {
                "latitude": 52.466596,
                "longitude": 13.7036
            },
            {
                "latitude": 52.466516,
                "longitude": 13.703764
            },
            {
                "latitude": 52.466189,
                "longitude": 13.704465
            },
            {
                "latitude": 52.466022,
                "longitude": 13.70482
            },
            {
                "latitude": 52.465729,
                "longitude": 13.705376
            },
            {
                "latitude": 52.465555,
                "longitude": 13.705713
            },
            {
                "latitude": 52.465235,
                "longitude": 13.706493
            },
            {
                "latitude": 52.465161,
                "longitude": 13.706674
            },
            {
                "latitude": 52.464743,
                "longitude": 13.707822
            },
            {
                "latitude": 52.46471,
                "longitude": 13.707918
            },
            {
                "latitude": 52.464294,
                "longitude": 13.708977
            },
            {
                "latitude": 52.463715,
                "longitude": 13.710448
            },
            {
                "latitude": 52.463477,
                "longitude": 13.711054
            },
            {
                "latitude": 52.463348,
                "longitude": 13.711381
            },
            {
                "latitude": 52.463293,
                "longitude": 13.711522
            },
            {
                "latitude": 52.463178,
                "longitude": 13.712226
            },
            {
                "latitude": 52.463,
                "longitude": 13.713349
            },
            {
                "latitude": 52.463041,
                "longitude": 13.713807
            },
            {
                "latitude": 52.463031,
                "longitude": 13.71473
            },
            {
                "latitude": 52.462917,
                "longitude": 13.715964
            },
            {
                "latitude": 52.462486,
                "longitude": 13.716193
            },
            {
                "latitude": 52.461841,
                "longitude": 13.716659
            },
            {
                "latitude": 52.460829,
                "longitude": 13.717405
            },
            {
                "latitude": 52.460573,
                "longitude": 13.717586
            },
            {
                "latitude": 52.45916,
                "longitude": 13.718725
            },
            {
                "latitude": 52.458914,
                "longitude": 13.718929
            },
            {
                "latitude": 52.458278,
                "longitude": 13.719389
            },
            {
                "latitude": 52.458167,
                "longitude": 13.719475
            },
            {
                "latitude": 52.458067,
                "longitude": 13.719557
            },
            {
                "latitude": 52.457954,
                "longitude": 13.719644
            },
            {
                "latitude": 52.457434,
                "longitude": 13.720049
            },
            {
                "latitude": 52.456748,
                "longitude": 13.720584
            },
            {
                "latitude": 52.456637,
                "longitude": 13.720743
            },
            {
                "latitude": 52.455502,
                "longitude": 13.722365
            },
            {
                "latitude": 52.454109,
                "longitude": 13.724348
            },
            {
                "latitude": 52.453815,
                "longitude": 13.724765
            },
            {
                "latitude": 52.453491,
                "longitude": 13.725223
            },
            {
                "latitude": 52.452841,
                "longitude": 13.726156
            },
            {
                "latitude": 52.452138,
                "longitude": 13.727156
            },
            {
                "latitude": 52.450785,
                "longitude": 13.729082
            },
            {
                "latitude": 52.450514,
                "longitude": 13.731434
            },
            {
                "latitude": 52.450457,
                "longitude": 13.731719
            },
            {
                "latitude": 52.450362,
                "longitude": 13.732714
            },
            {
                "latitude": 52.450548,
                "longitude": 13.733418
            },
            {
                "latitude": 52.450738,
                "longitude": 13.734352
            },
            {
                "latitude": 52.450679,
                "longitude": 13.73477
            },
            {
                "latitude": 52.450662,
                "longitude": 13.734875
            },
            {
                "latitude": 52.450609,
                "longitude": 13.735563
            },
            {
                "latitude": 52.450257,
                "longitude": 13.735611
            },
            {
                "latitude": 52.449913,
                "longitude": 13.736478
            },
            {
                "latitude": 52.44979,
                "longitude": 13.737163
            },
            {
                "latitude": 52.449644,
                "longitude": 13.737756
            },
            {
                "latitude": 52.449308,
                "longitude": 13.740787
            },
            {
                "latitude": 52.449194,
                "longitude": 13.741552
            },
            {
                "latitude": 52.449169,
                "longitude": 13.741715
            },
            {
                "latitude": 52.449042,
                "longitude": 13.742403
            },
            {
                "latitude": 52.448939,
                "longitude": 13.743305
            },
            {
                "latitude": 52.449091,
                "longitude": 13.744052
            },
            {
                "latitude": 52.449238,
                "longitude": 13.744787
            },
            {
                "latitude": 52.449091,
                "longitude": 13.745497
            },
            {
                "latitude": 52.448942,
                "longitude": 13.74646
            },
            {
                "latitude": 52.448807,
                "longitude": 13.74777
            },
            {
                "latitude": 52.448748,
                "longitude": 13.74834
            },
            {
                "latitude": 52.44867,
                "longitude": 13.749251
            },
            {
                "latitude": 52.448608,
                "longitude": 13.749496
            },
            {
                "latitude": 52.448552,
                "longitude": 13.749668
            },
            {
                "latitude": 52.448474,
                "longitude": 13.749909
            },
            {
                "latitude": 52.44833,
                "longitude": 13.750263
            },
            {
                "latitude": 52.448071,
                "longitude": 13.75158
            },
            {
                "latitude": 52.448009,
                "longitude": 13.7519
            },
            {
                "latitude": 52.447871,
                "longitude": 13.752616
            },
            {
                "latitude": 52.44768,
                "longitude": 13.753251
            },
            {
                "latitude": 52.447589,
                "longitude": 13.753485
            },
            {
                "latitude": 52.447304,
                "longitude": 13.753981
            },
            {
                "latitude": 52.447193,
                "longitude": 13.754174
            },
            {
                "latitude": 52.446933,
                "longitude": 13.754523
            },
            {
                "latitude": 52.446545,
                "longitude": 13.755039
            },
            {
                "latitude": 52.446004,
                "longitude": 13.755395
            },
            {
                "latitude": 52.446177,
                "longitude": 13.756446
            },
            {
                "latitude": 52.445954,
                "longitude": 13.756289
            },
            {
                "latitude": 52.445738,
                "longitude": 13.756123
            },
            {
                "latitude": 52.445588,
                "longitude": 13.756013
            },
            {
                "latitude": 52.445022,
                "longitude": 13.755608
            },
            {
                "latitude": 52.444251,
                "longitude": 13.755061
            },
            {
                "latitude": 52.443281,
                "longitude": 13.754382
            },
            {
                "latitude": 52.443251,
                "longitude": 13.754527
            },
            {
                "latitude": 52.443233,
                "longitude": 13.754619
            },
            {
                "latitude": 52.443123,
                "longitude": 13.755689
            },
            {
                "latitude": 52.443027,
                "longitude": 13.756533
            },
            {
                "latitude": 52.443001,
                "longitude": 13.756758
            },
            {
                "latitude": 52.442978,
                "longitude": 13.756943
            },
            {
                "latitude": 52.442961,
                "longitude": 13.757077
            },
            {
                "latitude": 52.442843,
                "longitude": 13.757026
            },
            {
                "latitude": 52.442727,
                "longitude": 13.756975
            },
            {
                "latitude": 52.442483,
                "longitude": 13.756869
            },
            {
                "latitude": 52.442117,
                "longitude": 13.756722
            },
            {
                "latitude": 52.441616,
                "longitude": 13.756526
            },
            {
                "latitude": 52.440885,
                "longitude": 13.756247
            },
            {
                "latitude": 52.440049,
                "longitude": 13.75593
            },
            {
                "latitude": 52.438419,
                "longitude": 13.755322
            },
            {
                "latitude": 52.43788,
                "longitude": 13.760939
            },
            {
                "latitude": 52.43771,
                "longitude": 13.761161
            },
            {
                "latitude": 52.437322,
                "longitude": 13.76095
            },
            {
                "latitude": 52.437105,
                "longitude": 13.760736
            },
            {
                "latitude": 52.436941,
                "longitude": 13.760578
            },
            {
                "latitude": 52.436828,
                "longitude": 13.760481
            },
            {
                "latitude": 52.436664,
                "longitude": 13.760342
            },
            {
                "latitude": 52.436599,
                "longitude": 13.760293
            },
            {
                "latitude": 52.43617,
                "longitude": 13.75999
            },
            {
                "latitude": 52.436219,
                "longitude": 13.759445
            },
            {
                "latitude": 52.436258,
                "longitude": 13.759033
            },
            {
                "latitude": 52.4364,
                "longitude": 13.757465
            },
            {
                "latitude": 52.436432,
                "longitude": 13.757138
            },
            {
                "latitude": 52.43653,
                "longitude": 13.756091
            },
            {
                "latitude": 52.436642,
                "longitude": 13.754856
            },
            {
                "latitude": 52.436647,
                "longitude": 13.754795
            },
            {
                "latitude": 52.436666,
                "longitude": 13.754662
            },
            {
                "latitude": 52.436681,
                "longitude": 13.754446
            },
            {
                "latitude": 52.437224,
                "longitude": 13.754647
            },
            {
                "latitude": 52.438385,
                "longitude": 13.755085
            },
            {
                "latitude": 52.44161,
                "longitude": 13.756302
            },
            {
                "latitude": 52.441587,
                "longitude": 13.75531
            },
            {
                "latitude": 52.441548,
                "longitude": 13.753551
            },
            {
                "latitude": 52.441538,
                "longitude": 13.753102
            },
            {
                "latitude": 52.441481,
                "longitude": 13.750508
            },
            {
                "latitude": 52.440639,
                "longitude": 13.748918
            },
            {
                "latitude": 52.440562,
                "longitude": 13.748771
            },
            {
                "latitude": 52.440525,
                "longitude": 13.748701
            },
            {
                "latitude": 52.440503,
                "longitude": 13.748669
            },
            {
                "latitude": 52.440437,
                "longitude": 13.748546
            },
            {
                "latitude": 52.44025,
                "longitude": 13.748193
            },
            {
                "latitude": 52.440062,
                "longitude": 13.747842
            },
            {
                "latitude": 52.440007,
                "longitude": 13.747737
            },
            {
                "latitude": 52.439947,
                "longitude": 13.747614
            },
            {
                "latitude": 52.439918,
                "longitude": 13.747558
            },
            {
                "latitude": 52.439891,
                "longitude": 13.74752
            },
            {
                "latitude": 52.439877,
                "longitude": 13.747494
            },
            {
                "latitude": 52.439767,
                "longitude": 13.747288
            },
            {
                "latitude": 52.439639,
                "longitude": 13.74703
            },
            {
                "latitude": 52.439489,
                "longitude": 13.746749
            },
            {
                "latitude": 52.43927,
                "longitude": 13.746338
            },
            {
                "latitude": 52.439167,
                "longitude": 13.746164
            },
            {
                "latitude": 52.438904,
                "longitude": 13.745669
            },
            {
                "latitude": 52.438688,
                "longitude": 13.745265
            },
            {
                "latitude": 52.438623,
                "longitude": 13.745116
            },
            {
                "latitude": 52.438547,
                "longitude": 13.744997
            },
            {
                "latitude": 52.438305,
                "longitude": 13.744535
            },
            {
                "latitude": 52.438071,
                "longitude": 13.744076
            },
            {
                "latitude": 52.437528,
                "longitude": 13.743943
            },
            {
                "latitude": 52.436152,
                "longitude": 13.743604
            },
            {
                "latitude": 52.435078,
                "longitude": 13.743338
            },
            {
                "latitude": 52.434701,
                "longitude": 13.743245
            },
            {
                "latitude": 52.434661,
                "longitude": 13.743311
            },
            {
                "latitude": 52.434433,
                "longitude": 13.743255
            },
            {
                "latitude": 52.433142,
                "longitude": 13.742936
            },
            {
                "latitude": 52.432938,
                "longitude": 13.742886
            },
            {
                "latitude": 52.432958,
                "longitude": 13.742735
            },
            {
                "latitude": 52.433,
                "longitude": 13.742002
            },
            {
                "latitude": 52.433136,
                "longitude": 13.740339
            },
            {
                "latitude": 52.433191,
                "longitude": 13.739225
            },
            {
                "latitude": 52.43329,
                "longitude": 13.738275
            },
            {
                "latitude": 52.432963,
                "longitude": 13.738197
            },
            {
                "latitude": 52.433001,
                "longitude": 13.737834
            },
            {
                "latitude": 52.433027,
                "longitude": 13.737579
            },
            {
                "latitude": 52.433161,
                "longitude": 13.736309
            },
            {
                "latitude": 52.4332,
                "longitude": 13.735885
            },
            {
                "latitude": 52.433253,
                "longitude": 13.735272
            },
            {
                "latitude": 52.433273,
                "longitude": 13.735077
            },
            {
                "latitude": 52.433369,
                "longitude": 13.734215
            },
            {
                "latitude": 52.433479,
                "longitude": 13.733356
            },
            {
                "latitude": 52.433638,
                "longitude": 13.732464
            },
            {
                "latitude": 52.433803,
                "longitude": 13.73143
            },
            {
                "latitude": 52.433955,
                "longitude": 13.730872
            },
            {
                "latitude": 52.434155,
                "longitude": 13.730144
            },
            {
                "latitude": 52.434222,
                "longitude": 13.729901
            },
            {
                "latitude": 52.434284,
                "longitude": 13.729697
            },
            {
                "latitude": 52.434432,
                "longitude": 13.729201
            },
            {
                "latitude": 52.434504,
                "longitude": 13.728961
            },
            {
                "latitude": 52.434766,
                "longitude": 13.72819
            },
            {
                "latitude": 52.43486,
                "longitude": 13.72793
            },
            {
                "latitude": 52.435032,
                "longitude": 13.727465
            },
            {
                "latitude": 52.435293,
                "longitude": 13.72684
            },
            {
                "latitude": 52.435403,
                "longitude": 13.726577
            },
            {
                "latitude": 52.435818,
                "longitude": 13.725708
            },
            {
                "latitude": 52.435914,
                "longitude": 13.725507
            },
            {
                "latitude": 52.436049,
                "longitude": 13.725259
            },
            {
                "latitude": 52.436368,
                "longitude": 13.724667
            },
            {
                "latitude": 52.436507,
                "longitude": 13.724412
            },
            {
                "latitude": 52.436628,
                "longitude": 13.724106
            },
            {
                "latitude": 52.436782,
                "longitude": 13.723718
            },
            {
                "latitude": 52.437021,
                "longitude": 13.723105
            },
            {
                "latitude": 52.43704,
                "longitude": 13.723068
            },
            {
                "latitude": 52.437144,
                "longitude": 13.722807
            },
            {
                "latitude": 52.436826,
                "longitude": 13.722806
            },
            {
                "latitude": 52.436651,
                "longitude": 13.723249
            },
            {
                "latitude": 52.436295,
                "longitude": 13.724147
            },
            {
                "latitude": 52.43579,
                "longitude": 13.725073
            },
            {
                "latitude": 52.435703,
                "longitude": 13.725237
            },
            {
                "latitude": 52.435663,
                "longitude": 13.725322
            },
            {
                "latitude": 52.435549,
                "longitude": 13.72556
            },
            {
                "latitude": 52.435312,
                "longitude": 13.726051
            },
            {
                "latitude": 52.435208,
                "longitude": 13.726269
            },
            {
                "latitude": 52.435187,
                "longitude": 13.726314
            },
            {
                "latitude": 52.435105,
                "longitude": 13.726512
            },
            {
                "latitude": 52.435036,
                "longitude": 13.726679
            },
            {
                "latitude": 52.434895,
                "longitude": 13.727022
            },
            {
                "latitude": 52.434812,
                "longitude": 13.727221
            },
            {
                "latitude": 52.434728,
                "longitude": 13.727438
            },
            {
                "latitude": 52.434575,
                "longitude": 13.727839
            },
            {
                "latitude": 52.434529,
                "longitude": 13.727965
            },
            {
                "latitude": 52.434486,
                "longitude": 13.728096
            },
            {
                "latitude": 52.434401,
                "longitude": 13.728349
            },
            {
                "latitude": 52.434269,
                "longitude": 13.728739
            },
            {
                "latitude": 52.434233,
                "longitude": 13.728861
            },
            {
                "latitude": 52.43408,
                "longitude": 13.729374
            },
            {
                "latitude": 52.434001,
                "longitude": 13.729637
            },
            {
                "latitude": 52.433976,
                "longitude": 13.729727
            },
            {
                "latitude": 52.433929,
                "longitude": 13.7299
            },
            {
                "latitude": 52.433738,
                "longitude": 13.730618
            },
            {
                "latitude": 52.433627,
                "longitude": 13.731114
            },
            {
                "latitude": 52.433517,
                "longitude": 13.731619
            },
            {
                "latitude": 52.433457,
                "longitude": 13.731918
            },
            {
                "latitude": 52.433399,
                "longitude": 13.732218
            },
            {
                "latitude": 52.433345,
                "longitude": 13.732513
            },
            {
                "latitude": 52.433294,
                "longitude": 13.732824
            },
            {
                "latitude": 52.433223,
                "longitude": 13.733254
            },
            {
                "latitude": 52.4331,
                "longitude": 13.734155
            },
            {
                "latitude": 52.433014,
                "longitude": 13.734957
            },
            {
                "latitude": 52.432994,
                "longitude": 13.735146
            },
            {
                "latitude": 52.432966,
                "longitude": 13.735442
            },
            {
                "latitude": 52.43292,
                "longitude": 13.735969
            },
            {
                "latitude": 52.432895,
                "longitude": 13.736219
            },
            {
                "latitude": 52.432869,
                "longitude": 13.736476
            },
            {
                "latitude": 52.432762,
                "longitude": 13.737511
            },
            {
                "latitude": 52.4327,
                "longitude": 13.738091
            },
            {
                "latitude": 52.432665,
                "longitude": 13.738408
            },
            {
                "latitude": 52.432642,
                "longitude": 13.738601
            },
            {
                "latitude": 52.432587,
                "longitude": 13.739055
            },
            {
                "latitude": 52.432541,
                "longitude": 13.739455
            },
            {
                "latitude": 52.432472,
                "longitude": 13.740096
            },
            {
                "latitude": 52.431903,
                "longitude": 13.739964
            },
            {
                "latitude": 52.431553,
                "longitude": 13.739877
            },
            {
                "latitude": 52.43141,
                "longitude": 13.739848
            },
            {
                "latitude": 52.430871,
                "longitude": 13.739708
            },
            {
                "latitude": 52.429522,
                "longitude": 13.739377
            },
            {
                "latitude": 52.428894,
                "longitude": 13.738963
            },
            {
                "latitude": 52.428853,
                "longitude": 13.738935
            },
            {
                "latitude": 52.42847,
                "longitude": 13.740526
            },
            {
                "latitude": 52.428276,
                "longitude": 13.741316
            },
            {
                "latitude": 52.428197,
                "longitude": 13.741727
            },
            {
                "latitude": 52.428186,
                "longitude": 13.741724
            },
            {
                "latitude": 52.428052,
                "longitude": 13.741685
            },
            {
                "latitude": 52.42806,
                "longitude": 13.741597
            },
            {
                "latitude": 52.426765,
                "longitude": 13.741277
            },
            {
                "latitude": 52.42642,
                "longitude": 13.740768
            },
            {
                "latitude": 52.426664,
                "longitude": 13.739618
            },
            {
                "latitude": 52.426423,
                "longitude": 13.739492
            },
            {
                "latitude": 52.426663,
                "longitude": 13.73808
            },
            {
                "latitude": 52.42667,
                "longitude": 13.737858
            },
            {
                "latitude": 52.426693,
                "longitude": 13.737662
            },
            {
                "latitude": 52.426501,
                "longitude": 13.73746
            },
            {
                "latitude": 52.426201,
                "longitude": 13.737143
            },
            {
                "latitude": 52.425661,
                "longitude": 13.736575
            },
            {
                "latitude": 52.425063,
                "longitude": 13.735948
            },
            {
                "latitude": 52.424408,
                "longitude": 13.73526
            },
            {
                "latitude": 52.4234,
                "longitude": 13.734201
            },
            {
                "latitude": 52.422812,
                "longitude": 13.733584
            },
            {
                "latitude": 52.422599,
                "longitude": 13.73336
            },
            {
                "latitude": 52.422371,
                "longitude": 13.733117
            },
            {
                "latitude": 52.421702,
                "longitude": 13.732402
            },
            {
                "latitude": 52.421254,
                "longitude": 13.731924
            },
            {
                "latitude": 52.421027,
                "longitude": 13.731681
            },
            {
                "latitude": 52.420793,
                "longitude": 13.731432
            },
            {
                "latitude": 52.420528,
                "longitude": 13.731148
            },
            {
                "latitude": 52.420526,
                "longitude": 13.731132
            },
            {
                "latitude": 52.420526,
                "longitude": 13.7311
            },
            {
                "latitude": 52.420508,
                "longitude": 13.73107
            },
            {
                "latitude": 52.420471,
                "longitude": 13.73107
            },
            {
                "latitude": 52.420247,
                "longitude": 13.731198
            },
            {
                "latitude": 52.420224,
                "longitude": 13.73122
            },
            {
                "latitude": 52.42016,
                "longitude": 13.731278
            },
            {
                "latitude": 52.420087,
                "longitude": 13.731334
            },
            {
                "latitude": 52.419981,
                "longitude": 13.73138
            },
            {
                "latitude": 52.41991,
                "longitude": 13.731406
            },
            {
                "latitude": 52.419839,
                "longitude": 13.731422
            },
            {
                "latitude": 52.419814,
                "longitude": 13.731428
            },
            {
                "latitude": 52.419719,
                "longitude": 13.731437
            },
            {
                "latitude": 52.419607,
                "longitude": 13.731436
            },
            {
                "latitude": 52.419489,
                "longitude": 13.731428
            },
            {
                "latitude": 52.419281,
                "longitude": 13.731405
            },
            {
                "latitude": 52.41918,
                "longitude": 13.731386
            },
            {
                "latitude": 52.419112,
                "longitude": 13.731358
            },
            {
                "latitude": 52.419064,
                "longitude": 13.731334
            },
            {
                "latitude": 52.419011,
                "longitude": 13.731305
            },
            {
                "latitude": 52.418947,
                "longitude": 13.731269
            },
            {
                "latitude": 52.418886,
                "longitude": 13.731232
            },
            {
                "latitude": 52.418846,
                "longitude": 13.731206
            },
            {
                "latitude": 52.418801,
                "longitude": 13.731172
            },
            {
                "latitude": 52.418741,
                "longitude": 13.731132
            },
            {
                "latitude": 52.418678,
                "longitude": 13.731094
            },
            {
                "latitude": 52.418604,
                "longitude": 13.731043
            },
            {
                "latitude": 52.418551,
                "longitude": 13.731006
            },
            {
                "latitude": 52.418482,
                "longitude": 13.730957
            },
            {
                "latitude": 52.418402,
                "longitude": 13.7309
            },
            {
                "latitude": 52.418326,
                "longitude": 13.730842
            },
            {
                "latitude": 52.418244,
                "longitude": 13.73078
            },
            {
                "latitude": 52.418198,
                "longitude": 13.730747
            },
            {
                "latitude": 52.418178,
                "longitude": 13.730822
            },
            {
                "latitude": 52.418121,
                "longitude": 13.730699
            },
            {
                "latitude": 52.418024,
                "longitude": 13.730628
            },
            {
                "latitude": 52.417952,
                "longitude": 13.730576
            },
            {
                "latitude": 52.41786,
                "longitude": 13.730507
            },
            {
                "latitude": 52.417823,
                "longitude": 13.730478
            },
            {
                "latitude": 52.417789,
                "longitude": 13.730448
            },
            {
                "latitude": 52.41774,
                "longitude": 13.730421
            },
            {
                "latitude": 52.417688,
                "longitude": 13.730392
            },
            {
                "latitude": 52.417565,
                "longitude": 13.730324
            },
            {
                "latitude": 52.417477,
                "longitude": 13.730276
            },
            {
                "latitude": 52.417277,
                "longitude": 13.730176
            },
            {
                "latitude": 52.417035,
                "longitude": 13.730056
            },
            {
                "latitude": 52.416995,
                "longitude": 13.730042
            },
            {
                "latitude": 52.416836,
                "longitude": 13.729982
            },
            {
                "latitude": 52.416784,
                "longitude": 13.729965
            },
            {
                "latitude": 52.416729,
                "longitude": 13.729945
            },
            {
                "latitude": 52.416678,
                "longitude": 13.729927
            },
            {
                "latitude": 52.416346,
                "longitude": 13.729807
            },
            {
                "latitude": 52.416118,
                "longitude": 13.729854
            },
            {
                "latitude": 52.416,
                "longitude": 13.729878
            },
            {
                "latitude": 52.415906,
                "longitude": 13.729897
            },
            {
                "latitude": 52.415836,
                "longitude": 13.729912
            },
            {
                "latitude": 52.415348,
                "longitude": 13.730257
            },
            {
                "latitude": 52.415256,
                "longitude": 13.730346
            },
            {
                "latitude": 52.415106,
                "longitude": 13.73049
            },
            {
                "latitude": 52.414966,
                "longitude": 13.730636
            },
            {
                "latitude": 52.41492,
                "longitude": 13.730685
            },
            {
                "latitude": 52.414842,
                "longitude": 13.73077
            },
            {
                "latitude": 52.414787,
                "longitude": 13.730835
            },
            {
                "latitude": 52.414741,
                "longitude": 13.730872
            },
            {
                "latitude": 52.41466,
                "longitude": 13.730942
            },
            {
                "latitude": 52.414541,
                "longitude": 13.731045
            },
            {
                "latitude": 52.414511,
                "longitude": 13.731074
            },
            {
                "latitude": 52.414428,
                "longitude": 13.731171
            },
            {
                "latitude": 52.414383,
                "longitude": 13.731223
            },
            {
                "latitude": 52.414191,
                "longitude": 13.731442
            },
            {
                "latitude": 52.414059,
                "longitude": 13.731664
            },
            {
                "latitude": 52.413953,
                "longitude": 13.731792
            },
            {
                "latitude": 52.41387,
                "longitude": 13.731889
            },
            {
                "latitude": 52.413814,
                "longitude": 13.731956
            },
            {
                "latitude": 52.41372,
                "longitude": 13.732054
            },
            {
                "latitude": 52.413665,
                "longitude": 13.732115
            },
            {
                "latitude": 52.413584,
                "longitude": 13.732198
            },
            {
                "latitude": 52.413496,
                "longitude": 13.732286
            },
            {
                "latitude": 52.413292,
                "longitude": 13.732523
            },
            {
                "latitude": 52.41325,
                "longitude": 13.732566
            },
            {
                "latitude": 52.413081,
                "longitude": 13.732736
            },
            {
                "latitude": 52.41268,
                "longitude": 13.73311
            },
            {
                "latitude": 52.412486,
                "longitude": 13.733346
            },
            {
                "latitude": 52.41227,
                "longitude": 13.733496
            },
            {
                "latitude": 52.412081,
                "longitude": 13.733658
            },
            {
                "latitude": 52.411979,
                "longitude": 13.73375
            },
            {
                "latitude": 52.411867,
                "longitude": 13.733853
            },
            {
                "latitude": 52.411785,
                "longitude": 13.73393
            },
            {
                "latitude": 52.411763,
                "longitude": 13.733944
            },
            {
                "latitude": 52.411573,
                "longitude": 13.734066
            },
            {
                "latitude": 52.411561,
                "longitude": 13.734075
            },
            {
                "latitude": 52.411543,
                "longitude": 13.734084
            },
            {
                "latitude": 52.411238,
                "longitude": 13.7342
            },
            {
                "latitude": 52.410978,
                "longitude": 13.734329
            },
            {
                "latitude": 52.410696,
                "longitude": 13.734499
            },
            {
                "latitude": 52.410571,
                "longitude": 13.734616
            },
            {
                "latitude": 52.410475,
                "longitude": 13.734816
            },
            {
                "latitude": 52.410413,
                "longitude": 13.734961
            },
            {
                "latitude": 52.41041,
                "longitude": 13.735088
            },
            {
                "latitude": 52.41034,
                "longitude": 13.735611
            },
            {
                "latitude": 52.410301,
                "longitude": 13.735846
            },
            {
                "latitude": 52.410248,
                "longitude": 13.735935
            },
            {
                "latitude": 52.410181,
                "longitude": 13.736091
            },
            {
                "latitude": 52.410073,
                "longitude": 13.736343
            },
            {
                "latitude": 52.409855,
                "longitude": 13.73682
            },
            {
                "latitude": 52.409749,
                "longitude": 13.737013
            },
            {
                "latitude": 52.409651,
                "longitude": 13.737159
            },
            {
                "latitude": 52.409561,
                "longitude": 13.737277
            },
            {
                "latitude": 52.4095,
                "longitude": 13.737327
            },
            {
                "latitude": 52.409415,
                "longitude": 13.737396
            },
            {
                "latitude": 52.409298,
                "longitude": 13.737475
            },
            {
                "latitude": 52.409239,
                "longitude": 13.737509
            },
            {
                "latitude": 52.409107,
                "longitude": 13.737582
            },
            {
                "latitude": 52.40903,
                "longitude": 13.737608
            },
            {
                "latitude": 52.408873,
                "longitude": 13.737654
            },
            {
                "latitude": 52.408765,
                "longitude": 13.73771
            },
            {
                "latitude": 52.408669,
                "longitude": 13.737772
            },
            {
                "latitude": 52.408464,
                "longitude": 13.737913
            },
            {
                "latitude": 52.40814,
                "longitude": 13.738237
            },
            {
                "latitude": 52.408113,
                "longitude": 13.738259
            },
            {
                "latitude": 52.407899,
                "longitude": 13.738426
            },
            {
                "latitude": 52.407865,
                "longitude": 13.738447
            },
            {
                "latitude": 52.407777,
                "longitude": 13.738531
            },
            {
                "latitude": 52.407722,
                "longitude": 13.738585
            },
            {
                "latitude": 52.407599,
                "longitude": 13.738717
            },
            {
                "latitude": 52.40741,
                "longitude": 13.73892
            },
            {
                "latitude": 52.407335,
                "longitude": 13.739034
            },
            {
                "latitude": 52.407141,
                "longitude": 13.738734
            },
            {
                "latitude": 52.407025,
                "longitude": 13.738567
            },
            {
                "latitude": 52.406717,
                "longitude": 13.737974
            },
            {
                "latitude": 52.40646,
                "longitude": 13.73701
            },
            {
                "latitude": 52.405983,
                "longitude": 13.735362
            },
            {
                "latitude": 52.40591,
                "longitude": 13.735402
            },
            {
                "latitude": 52.405854,
                "longitude": 13.735403
            },
            {
                "latitude": 52.405498,
                "longitude": 13.735185
            },
            {
                "latitude": 52.40525,
                "longitude": 13.735032
            },
            {
                "latitude": 52.405047,
                "longitude": 13.734906
            },
            {
                "latitude": 52.405013,
                "longitude": 13.734887
            },
            {
                "latitude": 52.404921,
                "longitude": 13.734844
            },
            {
                "latitude": 52.404686,
                "longitude": 13.734733
            },
            {
                "latitude": 52.404313,
                "longitude": 13.734573
            },
            {
                "latitude": 52.403933,
                "longitude": 13.734409
            },
            {
                "latitude": 52.40374,
                "longitude": 13.734327
            },
            {
                "latitude": 52.403584,
                "longitude": 13.734263
            },
            {
                "latitude": 52.403341,
                "longitude": 13.734163
            },
            {
                "latitude": 52.403087,
                "longitude": 13.734158
            },
            {
                "latitude": 52.40261,
                "longitude": 13.734213
            },
            {
                "latitude": 52.402367,
                "longitude": 13.734244
            },
            {
                "latitude": 52.402137,
                "longitude": 13.734271
            },
            {
                "latitude": 52.401984,
                "longitude": 13.734119
            },
            {
                "latitude": 52.401588,
                "longitude": 13.733619
            },
            {
                "latitude": 52.401367,
                "longitude": 13.733335
            },
            {
                "latitude": 52.401245,
                "longitude": 13.733169
            },
            {
                "latitude": 52.401097,
                "longitude": 13.732804
            },
            {
                "latitude": 52.401014,
                "longitude": 13.732648
            },
            {
                "latitude": 52.400941,
                "longitude": 13.73251
            },
            {
                "latitude": 52.400861,
                "longitude": 13.732392
            },
            {
                "latitude": 52.400477,
                "longitude": 13.731813
            },
            {
                "latitude": 52.400273,
                "longitude": 13.73159
            },
            {
                "latitude": 52.400184,
                "longitude": 13.731461
            },
            {
                "latitude": 52.400079,
                "longitude": 13.731307
            },
            {
                "latitude": 52.400006,
                "longitude": 13.731139
            },
            {
                "latitude": 52.399973,
                "longitude": 13.730956
            },
            {
                "latitude": 52.399953,
                "longitude": 13.730841
            },
            {
                "latitude": 52.399922,
                "longitude": 13.730773
            },
            {
                "latitude": 52.39989,
                "longitude": 13.730709
            },
            {
                "latitude": 52.399668,
                "longitude": 13.730291
            },
            {
                "latitude": 52.399646,
                "longitude": 13.730199
            },
            {
                "latitude": 52.399655,
                "longitude": 13.730043
            },
            {
                "latitude": 52.399694,
                "longitude": 13.729873
            },
            {
                "latitude": 52.39972,
                "longitude": 13.729788
            },
            {
                "latitude": 52.399744,
                "longitude": 13.729751
            },
            {
                "latitude": 52.399778,
                "longitude": 13.729697
            },
            {
                "latitude": 52.399836,
                "longitude": 13.729602
            },
            {
                "latitude": 52.399868,
                "longitude": 13.729574
            },
            {
                "latitude": 52.399919,
                "longitude": 13.729568
            },
            {
                "latitude": 52.400026,
                "longitude": 13.729563
            },
            {
                "latitude": 52.400188,
                "longitude": 13.729465
            },
            {
                "latitude": 52.400201,
                "longitude": 13.729413
            },
            {
                "latitude": 52.400201,
                "longitude": 13.729403
            },
            {
                "latitude": 52.400196,
                "longitude": 13.729377
            },
            {
                "latitude": 52.400174,
                "longitude": 13.729323
            },
            {
                "latitude": 52.400164,
                "longitude": 13.729298
            },
            {
                "latitude": 52.400149,
                "longitude": 13.729268
            },
            {
                "latitude": 52.400117,
                "longitude": 13.729203
            },
            {
                "latitude": 52.400096,
                "longitude": 13.729112
            },
            {
                "latitude": 52.400097,
                "longitude": 13.7291
            },
            {
                "latitude": 52.400101,
                "longitude": 13.729051
            },
            {
                "latitude": 52.400091,
                "longitude": 13.728973
            },
            {
                "latitude": 52.400056,
                "longitude": 13.728935
            },
            {
                "latitude": 52.399923,
                "longitude": 13.72906
            },
            {
                "latitude": 52.399846,
                "longitude": 13.729028
            },
            {
                "latitude": 52.399811,
                "longitude": 13.729014
            },
            {
                "latitude": 52.399769,
                "longitude": 13.728862
            },
            {
                "latitude": 52.399812,
                "longitude": 13.728658
            },
            {
                "latitude": 52.399842,
                "longitude": 13.728474
            },
            {
                "latitude": 52.399849,
                "longitude": 13.728434
            },
            {
                "latitude": 52.399897,
                "longitude": 13.728222
            },
            {
                "latitude": 52.40019,
                "longitude": 13.727615
            },
            {
                "latitude": 52.400235,
                "longitude": 13.727597
            },
            {
                "latitude": 52.400233,
                "longitude": 13.727451
            },
            {
                "latitude": 52.40018,
                "longitude": 13.727322
            },
            {
                "latitude": 52.399951,
                "longitude": 13.727245
            },
            {
                "latitude": 52.399828,
                "longitude": 13.727071
            },
            {
                "latitude": 52.399825,
                "longitude": 13.727068
            },
            {
                "latitude": 52.399743,
                "longitude": 13.726798
            },
            {
                "latitude": 52.399608,
                "longitude": 13.726442
            },
            {
                "latitude": 52.39957,
                "longitude": 13.726292
            },
            {
                "latitude": 52.399532,
                "longitude": 13.725809
            },
            {
                "latitude": 52.399532,
                "longitude": 13.725788
            },
            {
                "latitude": 52.399573,
                "longitude": 13.725616
            },
            {
                "latitude": 52.399644,
                "longitude": 13.725509
            },
            {
                "latitude": 52.399702,
                "longitude": 13.725443
            },
            {
                "latitude": 52.399541,
                "longitude": 13.725337
            },
            {
                "latitude": 52.399364,
                "longitude": 13.725045
            },
            {
                "latitude": 52.399257,
                "longitude": 13.724962
            },
            {
                "latitude": 52.399099,
                "longitude": 13.724899
            },
            {
                "latitude": 52.398847,
                "longitude": 13.724642
            },
            {
                "latitude": 52.398806,
                "longitude": 13.724386
            },
            {
                "latitude": 52.398685,
                "longitude": 13.724143
            },
            {
                "latitude": 52.398549,
                "longitude": 13.72368
            },
            {
                "latitude": 52.398338,
                "longitude": 13.723384
            },
            {
                "latitude": 52.398295,
                "longitude": 13.723171
            },
            {
                "latitude": 52.398299,
                "longitude": 13.722943
            },
            {
                "latitude": 52.398297,
                "longitude": 13.72294
            },
            {
                "latitude": 52.39828,
                "longitude": 13.72287
            },
            {
                "latitude": 52.398266,
                "longitude": 13.722822
            },
            {
                "latitude": 52.398257,
                "longitude": 13.72279
            },
            {
                "latitude": 52.398272,
                "longitude": 13.722534
            },
            {
                "latitude": 52.39833,
                "longitude": 13.722342
            },
            {
                "latitude": 52.398529,
                "longitude": 13.721716
            },
            {
                "latitude": 52.398561,
                "longitude": 13.721619
            },
            {
                "latitude": 52.398613,
                "longitude": 13.721439
            },
            {
                "latitude": 52.398685,
                "longitude": 13.721184
            },
            {
                "latitude": 52.398799,
                "longitude": 13.720778
            },
            {
                "latitude": 52.398976,
                "longitude": 13.720169
            },
            {
                "latitude": 52.399068,
                "longitude": 13.719842
            },
            {
                "latitude": 52.399002,
                "longitude": 13.7197
            },
            {
                "latitude": 52.398964,
                "longitude": 13.71961
            },
            {
                "latitude": 52.398889,
                "longitude": 13.71943
            },
            {
                "latitude": 52.39882,
                "longitude": 13.719185
            },
            {
                "latitude": 52.398761,
                "longitude": 13.718782
            },
            {
                "latitude": 52.398753,
                "longitude": 13.718578
            },
            {
                "latitude": 52.398752,
                "longitude": 13.718524
            },
            {
                "latitude": 52.398762,
                "longitude": 13.718404
            },
            {
                "latitude": 52.398782,
                "longitude": 13.718254
            },
            {
                "latitude": 52.39882,
                "longitude": 13.718048
            },
            {
                "latitude": 52.398894,
                "longitude": 13.71771
            },
            {
                "latitude": 52.398927,
                "longitude": 13.717563
            },
            {
                "latitude": 52.399051,
                "longitude": 13.71742
            },
            {
                "latitude": 52.399639,
                "longitude": 13.716975
            },
            {
                "latitude": 52.399721,
                "longitude": 13.716691
            },
            {
                "latitude": 52.39971,
                "longitude": 13.716384
            },
            {
                "latitude": 52.399694,
                "longitude": 13.715965
            },
            {
                "latitude": 52.399694,
                "longitude": 13.715869
            },
            {
                "latitude": 52.399244,
                "longitude": 13.715144
            },
            {
                "latitude": 52.399194,
                "longitude": 13.714929
            },
            {
                "latitude": 52.399041,
                "longitude": 13.714432
            },
            {
                "latitude": 52.398848,
                "longitude": 13.714149
            },
            {
                "latitude": 52.398809,
                "longitude": 13.714101
            },
            {
                "latitude": 52.398759,
                "longitude": 13.714043
            },
            {
                "latitude": 52.398685,
                "longitude": 13.713989
            },
            {
                "latitude": 52.398643,
                "longitude": 13.714047
            },
            {
                "latitude": 52.398205,
                "longitude": 13.713807
            },
            {
                "latitude": 52.397996,
                "longitude": 13.713594
            },
            {
                "latitude": 52.397873,
                "longitude": 13.713252
            },
            {
                "latitude": 52.397859,
                "longitude": 13.713148
            },
            {
                "latitude": 52.397783,
                "longitude": 13.712876
            },
            {
                "latitude": 52.397777,
                "longitude": 13.712732
            },
            {
                "latitude": 52.397747,
                "longitude": 13.712543
            },
            {
                "latitude": 52.39753,
                "longitude": 13.712071
            },
            {
                "latitude": 52.397515,
                "longitude": 13.71205
            },
            {
                "latitude": 52.397425,
                "longitude": 13.711936
            },
            {
                "latitude": 52.397358,
                "longitude": 13.711848
            },
            {
                "latitude": 52.39729,
                "longitude": 13.711753
            },
            {
                "latitude": 52.397136,
                "longitude": 13.711366
            },
            {
                "latitude": 52.396803,
                "longitude": 13.711046
            },
            {
                "latitude": 52.396768,
                "longitude": 13.711013
            },
            {
                "latitude": 52.396744,
                "longitude": 13.710984
            },
            {
                "latitude": 52.396614,
                "longitude": 13.71082
            },
            {
                "latitude": 52.396597,
                "longitude": 13.710794
            },
            {
                "latitude": 52.396495,
                "longitude": 13.71063
            },
            {
                "latitude": 52.396447,
                "longitude": 13.710554
            },
            {
                "latitude": 52.396389,
                "longitude": 13.710462
            },
            {
                "latitude": 52.396192,
                "longitude": 13.710178
            },
            {
                "latitude": 52.396282,
                "longitude": 13.710016
            },
            {
                "latitude": 52.396373,
                "longitude": 13.709852
            },
            {
                "latitude": 52.396219,
                "longitude": 13.709724
            },
            {
                "latitude": 52.395914,
                "longitude": 13.709388
            },
            {
                "latitude": 52.395689,
                "longitude": 13.709251
            },
            {
                "latitude": 52.395449,
                "longitude": 13.708835
            },
            {
                "latitude": 52.395428,
                "longitude": 13.708791
            },
            {
                "latitude": 52.395377,
                "longitude": 13.708691
            },
            {
                "latitude": 52.395324,
                "longitude": 13.708569
            },
            {
                "latitude": 52.395258,
                "longitude": 13.708347
            },
            {
                "latitude": 52.395204,
                "longitude": 13.708174
            },
            {
                "latitude": 52.395124,
                "longitude": 13.707941
            },
            {
                "latitude": 52.395125,
                "longitude": 13.707926
            },
            {
                "latitude": 52.395127,
                "longitude": 13.707874
            },
            {
                "latitude": 52.395149,
                "longitude": 13.707599
            },
            {
                "latitude": 52.395221,
                "longitude": 13.707256
            },
            {
                "latitude": 52.395117,
                "longitude": 13.706554
            },
            {
                "latitude": 52.394831,
                "longitude": 13.706159
            },
            {
                "latitude": 52.394294,
                "longitude": 13.705656
            },
            {
                "latitude": 52.394074,
                "longitude": 13.705452
            },
            {
                "latitude": 52.393902,
                "longitude": 13.705107
            },
            {
                "latitude": 52.393726,
                "longitude": 13.704812
            },
            {
                "latitude": 52.393632,
                "longitude": 13.70465
            },
            {
                "latitude": 52.393535,
                "longitude": 13.704481
            },
            {
                "latitude": 52.393288,
                "longitude": 13.703535
            },
            {
                "latitude": 52.393262,
                "longitude": 13.70329
            },
            {
                "latitude": 52.393381,
                "longitude": 13.702593
            },
            {
                "latitude": 52.39337,
                "longitude": 13.702497
            },
            {
                "latitude": 52.393326,
                "longitude": 13.702345
            },
            {
                "latitude": 52.393031,
                "longitude": 13.70184
            },
            {
                "latitude": 52.392881,
                "longitude": 13.701719
            },
            {
                "latitude": 52.392493,
                "longitude": 13.701393
            },
            {
                "latitude": 52.392251,
                "longitude": 13.70119
            },
            {
                "latitude": 52.392013,
                "longitude": 13.700931
            },
            {
                "latitude": 52.391889,
                "longitude": 13.700795
            },
            {
                "latitude": 52.391714,
                "longitude": 13.700628
            },
            {
                "latitude": 52.391607,
                "longitude": 13.700523
            },
            {
                "latitude": 52.391437,
                "longitude": 13.700376
            },
            {
                "latitude": 52.39127,
                "longitude": 13.70028
            },
            {
                "latitude": 52.391144,
                "longitude": 13.700151
            },
            {
                "latitude": 52.390961,
                "longitude": 13.699605
            },
            {
                "latitude": 52.390778,
                "longitude": 13.699259
            },
            {
                "latitude": 52.390669,
                "longitude": 13.698973
            },
            {
                "latitude": 52.390595,
                "longitude": 13.698699
            },
            {
                "latitude": 52.390749,
                "longitude": 13.698394
            },
            {
                "latitude": 52.391137,
                "longitude": 13.698415
            },
            {
                "latitude": 52.391379,
                "longitude": 13.698544
            },
            {
                "latitude": 52.391429,
                "longitude": 13.698743
            },
            {
                "latitude": 52.391793,
                "longitude": 13.699013
            },
            {
                "latitude": 52.39191,
                "longitude": 13.69901
            },
            {
                "latitude": 52.3919,
                "longitude": 13.698771
            },
            {
                "latitude": 52.391769,
                "longitude": 13.698269
            },
            {
                "latitude": 52.391593,
                "longitude": 13.698037
            },
            {
                "latitude": 52.391427,
                "longitude": 13.697992
            },
            {
                "latitude": 52.391298,
                "longitude": 13.697744
            },
            {
                "latitude": 52.391234,
                "longitude": 13.697712
            },
            {
                "latitude": 52.391121,
                "longitude": 13.697655
            },
            {
                "latitude": 52.391064,
                "longitude": 13.697732
            },
            {
                "latitude": 52.390965,
                "longitude": 13.697867
            },
            {
                "latitude": 52.390711,
                "longitude": 13.69761
            },
            {
                "latitude": 52.390555,
                "longitude": 13.697496
            },
            {
                "latitude": 52.390221,
                "longitude": 13.697482
            },
            {
                "latitude": 52.390082,
                "longitude": 13.697417
            },
            {
                "latitude": 52.389921,
                "longitude": 13.697345
            },
            {
                "latitude": 52.389686,
                "longitude": 13.69682
            },
            {
                "latitude": 52.389445,
                "longitude": 13.696545
            },
            {
                "latitude": 52.389319,
                "longitude": 13.696394
            },
            {
                "latitude": 52.389237,
                "longitude": 13.696288
            },
            {
                "latitude": 52.389147,
                "longitude": 13.696212
            },
            {
                "latitude": 52.389068,
                "longitude": 13.696098
            },
            {
                "latitude": 52.388984,
                "longitude": 13.695969
            },
            {
                "latitude": 52.38888,
                "longitude": 13.695417
            },
            {
                "latitude": 52.388449,
                "longitude": 13.694844
            },
            {
                "latitude": 52.388318,
                "longitude": 13.694673
            },
            {
                "latitude": 52.388016,
                "longitude": 13.694338
            },
            {
                "latitude": 52.387855,
                "longitude": 13.69416
            },
            {
                "latitude": 52.387715,
                "longitude": 13.693893
            },
            {
                "latitude": 52.38756,
                "longitude": 13.693602
            },
            {
                "latitude": 52.387468,
                "longitude": 13.693467
            },
            {
                "latitude": 52.387223,
                "longitude": 13.693186
            },
            {
                "latitude": 52.387068,
                "longitude": 13.693007
            },
            {
                "latitude": 52.386909,
                "longitude": 13.692763
            },
            {
                "latitude": 52.386621,
                "longitude": 13.692318
            },
            {
                "latitude": 52.386497,
                "longitude": 13.692129
            },
            {
                "latitude": 52.386171,
                "longitude": 13.691632
            },
            {
                "latitude": 52.385941,
                "longitude": 13.691283
            },
            {
                "latitude": 52.385629,
                "longitude": 13.690809
            },
            {
                "latitude": 52.385497,
                "longitude": 13.690606
            },
            {
                "latitude": 52.385415,
                "longitude": 13.690403
            },
            {
                "latitude": 52.38531,
                "longitude": 13.690089
            },
            {
                "latitude": 52.3852,
                "longitude": 13.689757
            },
            {
                "latitude": 52.385159,
                "longitude": 13.689382
            },
            {
                "latitude": 52.385025,
                "longitude": 13.688935
            },
            {
                "latitude": 52.385033,
                "longitude": 13.688866
            },
            {
                "latitude": 52.385383,
                "longitude": 13.68871
            },
            {
                "latitude": 52.385419,
                "longitude": 13.688692
            },
            {
                "latitude": 52.385571,
                "longitude": 13.688478
            },
            {
                "latitude": 52.38581,
                "longitude": 13.688322
            },
            {
                "latitude": 52.385881,
                "longitude": 13.688237
            },
            {
                "latitude": 52.385934,
                "longitude": 13.688176
            },
            {
                "latitude": 52.385996,
                "longitude": 13.688115
            },
            {
                "latitude": 52.386034,
                "longitude": 13.688062
            },
            {
                "latitude": 52.386073,
                "longitude": 13.688026
            },
            {
                "latitude": 52.38578,
                "longitude": 13.687885
            },
            {
                "latitude": 52.385486,
                "longitude": 13.687746
            },
            {
                "latitude": 52.385169,
                "longitude": 13.687595
            },
            {
                "latitude": 52.385303,
                "longitude": 13.686831
            },
            {
                "latitude": 52.385024,
                "longitude": 13.686645
            },
            {
                "latitude": 52.384793,
                "longitude": 13.686573
            },
            {
                "latitude": 52.383992,
                "longitude": 13.686125
            },
            {
                "latitude": 52.383862,
                "longitude": 13.686179
            },
            {
                "latitude": 52.383881,
                "longitude": 13.687062
            },
            {
                "latitude": 52.383325,
                "longitude": 13.687312
            },
            {
                "latitude": 52.382955,
                "longitude": 13.687916
            },
            {
                "latitude": 52.383256,
                "longitude": 13.689721
            },
            {
                "latitude": 52.382857,
                "longitude": 13.690618
            },
            {
                "latitude": 52.382533,
                "longitude": 13.691374
            },
            {
                "latitude": 52.382021,
                "longitude": 13.692552
            },
            {
                "latitude": 52.38169,
                "longitude": 13.693342
            },
            {
                "latitude": 52.381599,
                "longitude": 13.693552
            },
            {
                "latitude": 52.381287,
                "longitude": 13.694271
            },
            {
                "latitude": 52.380957,
                "longitude": 13.695165
            },
            {
                "latitude": 52.38115,
                "longitude": 13.696228
            },
            {
                "latitude": 52.381488,
                "longitude": 13.69832
            },
            {
                "latitude": 52.381502,
                "longitude": 13.698835
            },
            {
                "latitude": 52.381123,
                "longitude": 13.69881
            },
            {
                "latitude": 52.380672,
                "longitude": 13.698506
            },
            {
                "latitude": 52.37991,
                "longitude": 13.698106
            },
            {
                "latitude": 52.378379,
                "longitude": 13.697558
            },
            {
                "latitude": 52.377441,
                "longitude": 13.697212
            },
            {
                "latitude": 52.377738,
                "longitude": 13.699292
            },
            {
                "latitude": 52.377516,
                "longitude": 13.699423
            },
            {
                "latitude": 52.37752,
                "longitude": 13.699961
            },
            {
                "latitude": 52.377507,
                "longitude": 13.700405
            },
            {
                "latitude": 52.377245,
                "longitude": 13.700584
            },
            {
                "latitude": 52.377194,
                "longitude": 13.700622
            },
            {
                "latitude": 52.376873,
                "longitude": 13.7005
            },
            {
                "latitude": 52.376349,
                "longitude": 13.700302
            },
            {
                "latitude": 52.376275,
                "longitude": 13.700269
            },
            {
                "latitude": 52.375995,
                "longitude": 13.70014
            },
            {
                "latitude": 52.375786,
                "longitude": 13.700048
            },
            {
                "latitude": 52.375592,
                "longitude": 13.699958
            },
            {
                "latitude": 52.374911,
                "longitude": 13.699217
            },
            {
                "latitude": 52.374702,
                "longitude": 13.699174
            },
            {
                "latitude": 52.374485,
                "longitude": 13.698899
            },
            {
                "latitude": 52.374156,
                "longitude": 13.698716
            },
            {
                "latitude": 52.374076,
                "longitude": 13.698618
            },
            {
                "latitude": 52.373717,
                "longitude": 13.698293
            },
            {
                "latitude": 52.373414,
                "longitude": 13.697976
            },
            {
                "latitude": 52.373061,
                "longitude": 13.697383
            },
            {
                "latitude": 52.372547,
                "longitude": 13.697048
            },
            {
                "latitude": 52.372227,
                "longitude": 13.696608
            },
            {
                "latitude": 52.372118,
                "longitude": 13.696453
            },
            {
                "latitude": 52.372011,
                "longitude": 13.696335
            },
            {
                "latitude": 52.371901,
                "longitude": 13.696214
            },
            {
                "latitude": 52.371577,
                "longitude": 13.695926
            },
            {
                "latitude": 52.371374,
                "longitude": 13.695754
            },
            {
                "latitude": 52.371214,
                "longitude": 13.695606
            },
            {
                "latitude": 52.371118,
                "longitude": 13.695477
            },
            {
                "latitude": 52.370702,
                "longitude": 13.695092
            },
            {
                "latitude": 52.370564,
                "longitude": 13.694861
            },
            {
                "latitude": 52.370454,
                "longitude": 13.694723
            },
            {
                "latitude": 52.370297,
                "longitude": 13.694558
            },
            {
                "latitude": 52.369946,
                "longitude": 13.693933
            },
            {
                "latitude": 52.36974,
                "longitude": 13.693699
            },
            {
                "latitude": 52.369513,
                "longitude": 13.693226
            },
            {
                "latitude": 52.369175,
                "longitude": 13.69285
            },
            {
                "latitude": 52.369098,
                "longitude": 13.692789
            },
            {
                "latitude": 52.368943,
                "longitude": 13.692702
            },
            {
                "latitude": 52.368819,
                "longitude": 13.692679
            },
            {
                "latitude": 52.368798,
                "longitude": 13.692686
            },
            {
                "latitude": 52.368714,
                "longitude": 13.692706
            },
            {
                "latitude": 52.368516,
                "longitude": 13.692795
            },
            {
                "latitude": 52.368338,
                "longitude": 13.692971
            },
            {
                "latitude": 52.367977,
                "longitude": 13.693084
            },
            {
                "latitude": 52.367967,
                "longitude": 13.692498
            },
            {
                "latitude": 52.367936,
                "longitude": 13.692019
            },
            {
                "latitude": 52.367777,
                "longitude": 13.691278
            },
            {
                "latitude": 52.367598,
                "longitude": 13.691315
            },
            {
                "latitude": 52.36749,
                "longitude": 13.691424
            },
            {
                "latitude": 52.367444,
                "longitude": 13.691553
            },
            {
                "latitude": 52.367331,
                "longitude": 13.692122
            },
            {
                "latitude": 52.367258,
                "longitude": 13.692243
            },
            {
                "latitude": 52.367207,
                "longitude": 13.692203
            },
            {
                "latitude": 52.367185,
                "longitude": 13.692019
            },
            {
                "latitude": 52.3672,
                "longitude": 13.691933
            },
            {
                "latitude": 52.367238,
                "longitude": 13.69189
            },
            {
                "latitude": 52.367297,
                "longitude": 13.691472
            },
            {
                "latitude": 52.3674,
                "longitude": 13.691424
            },
            {
                "latitude": 52.367602,
                "longitude": 13.690975
            },
            {
                "latitude": 52.367737,
                "longitude": 13.690596
            },
            {
                "latitude": 52.367754,
                "longitude": 13.69054
            },
            {
                "latitude": 52.36783,
                "longitude": 13.690213
            },
            {
                "latitude": 52.367855,
                "longitude": 13.689993
            },
            {
                "latitude": 52.367811,
                "longitude": 13.689703
            },
            {
                "latitude": 52.367848,
                "longitude": 13.689263
            },
            {
                "latitude": 52.367706,
                "longitude": 13.689474
            },
            {
                "latitude": 52.36766,
                "longitude": 13.689533
            },
            {
                "latitude": 52.367529,
                "longitude": 13.689286
            },
            {
                "latitude": 52.367412,
                "longitude": 13.68892
            },
            {
                "latitude": 52.367342,
                "longitude": 13.68801
            },
            {
                "latitude": 52.36732,
                "longitude": 13.68757
            },
            {
                "latitude": 52.367301,
                "longitude": 13.68722
            },
            {
                "latitude": 52.367738,
                "longitude": 13.686681
            },
            {
                "latitude": 52.36825,
                "longitude": 13.685817
            },
            {
                "latitude": 52.36852,
                "longitude": 13.685361
            },
            {
                "latitude": 52.368812,
                "longitude": 13.68476
            },
            {
                "latitude": 52.369508,
                "longitude": 13.68283
            },
            {
                "latitude": 52.36964,
                "longitude": 13.682149
            },
            {
                "latitude": 52.369567,
                "longitude": 13.681495
            },
            {
                "latitude": 52.369544,
                "longitude": 13.681412
            },
            {
                "latitude": 52.369584,
                "longitude": 13.681289
            },
            {
                "latitude": 52.369561,
                "longitude": 13.681141
            },
            {
                "latitude": 52.369466,
                "longitude": 13.681033
            },
            {
                "latitude": 52.369485,
                "longitude": 13.680793
            },
            {
                "latitude": 52.369504,
                "longitude": 13.680762
            },
            {
                "latitude": 52.369509,
                "longitude": 13.680704
            },
            {
                "latitude": 52.369502,
                "longitude": 13.680642
            },
            {
                "latitude": 52.369487,
                "longitude": 13.680488
            },
            {
                "latitude": 52.369421,
                "longitude": 13.680118
            },
            {
                "latitude": 52.369419,
                "longitude": 13.679991
            },
            {
                "latitude": 52.369432,
                "longitude": 13.679959
            },
            {
                "latitude": 52.369436,
                "longitude": 13.679662
            },
            {
                "latitude": 52.369433,
                "longitude": 13.679491
            },
            {
                "latitude": 52.36946,
                "longitude": 13.679342
            },
            {
                "latitude": 52.369444,
                "longitude": 13.67921
            },
            {
                "latitude": 52.369355,
                "longitude": 13.679065
            },
            {
                "latitude": 52.36933,
                "longitude": 13.678901
            },
            {
                "latitude": 52.36919,
                "longitude": 13.678405
            },
            {
                "latitude": 52.368953,
                "longitude": 13.678009
            },
            {
                "latitude": 52.368807,
                "longitude": 13.677766
            },
            {
                "latitude": 52.368691,
                "longitude": 13.677587
            },
            {
                "latitude": 52.368616,
                "longitude": 13.677493
            },
            {
                "latitude": 52.36857,
                "longitude": 13.677418
            },
            {
                "latitude": 52.368567,
                "longitude": 13.67734
            },
            {
                "latitude": 52.368519,
                "longitude": 13.677233
            },
            {
                "latitude": 52.368461,
                "longitude": 13.677119
            },
            {
                "latitude": 52.368399,
                "longitude": 13.677075
            },
            {
                "latitude": 52.368396,
                "longitude": 13.676987
            },
            {
                "latitude": 52.368351,
                "longitude": 13.676919
            },
            {
                "latitude": 52.368322,
                "longitude": 13.676733
            },
            {
                "latitude": 52.368188,
                "longitude": 13.676611
            },
            {
                "latitude": 52.368136,
                "longitude": 13.67643
            },
            {
                "latitude": 52.368061,
                "longitude": 13.676298
            },
            {
                "latitude": 52.367957,
                "longitude": 13.676137
            },
            {
                "latitude": 52.367884,
                "longitude": 13.675898
            },
            {
                "latitude": 52.367806,
                "longitude": 13.67569
            },
            {
                "latitude": 52.367759,
                "longitude": 13.675562
            },
            {
                "latitude": 52.367718,
                "longitude": 13.675488
            },
            {
                "latitude": 52.367679,
                "longitude": 13.675418
            },
            {
                "latitude": 52.367557,
                "longitude": 13.67502
            },
            {
                "latitude": 52.367521,
                "longitude": 13.674927
            },
            {
                "latitude": 52.367522,
                "longitude": 13.674846
            },
            {
                "latitude": 52.367482,
                "longitude": 13.674724
            },
            {
                "latitude": 52.367464,
                "longitude": 13.674653
            },
            {
                "latitude": 52.367407,
                "longitude": 13.674578
            },
            {
                "latitude": 52.367368,
                "longitude": 13.674478
            },
            {
                "latitude": 52.367347,
                "longitude": 13.67442
            },
            {
                "latitude": 52.367326,
                "longitude": 13.674176
            },
            {
                "latitude": 52.367284,
                "longitude": 13.674103
            },
            {
                "latitude": 52.367251,
                "longitude": 13.674038
            },
            {
                "latitude": 52.367229,
                "longitude": 13.673959
            },
            {
                "latitude": 52.367238,
                "longitude": 13.673895
            },
            {
                "latitude": 52.367208,
                "longitude": 13.673762
            },
            {
                "latitude": 52.367013,
                "longitude": 13.6729
            },
            {
                "latitude": 52.366897,
                "longitude": 13.672287
            },
            {
                "latitude": 52.366786,
                "longitude": 13.671826
            },
            {
                "latitude": 52.366656,
                "longitude": 13.67151
            },
            {
                "latitude": 52.36657,
                "longitude": 13.671358
            },
            {
                "latitude": 52.366487,
                "longitude": 13.671191
            },
            {
                "latitude": 52.366238,
                "longitude": 13.670915
            },
            {
                "latitude": 52.366115,
                "longitude": 13.670843
            },
            {
                "latitude": 52.365896,
                "longitude": 13.670711
            },
            {
                "latitude": 52.365773,
                "longitude": 13.670648
            },
            {
                "latitude": 52.365288,
                "longitude": 13.670417
            },
            {
                "latitude": 52.364894,
                "longitude": 13.670097
            },
            {
                "latitude": 52.364769,
                "longitude": 13.670009
            },
            {
                "latitude": 52.364693,
                "longitude": 13.669902
            },
            {
                "latitude": 52.364603,
                "longitude": 13.669524
            },
            {
                "latitude": 52.364606,
                "longitude": 13.669458
            },
            {
                "latitude": 52.364565,
                "longitude": 13.669348
            },
            {
                "latitude": 52.364525,
                "longitude": 13.669174
            },
            {
                "latitude": 52.364474,
                "longitude": 13.668911
            },
            {
                "latitude": 52.364208,
                "longitude": 13.668477
            },
            {
                "latitude": 52.364098,
                "longitude": 13.668359
            },
            {
                "latitude": 52.364016,
                "longitude": 13.668254
            },
            {
                "latitude": 52.363918,
                "longitude": 13.668166
            },
            {
                "latitude": 52.363806,
                "longitude": 13.668058
            },
            {
                "latitude": 52.363553,
                "longitude": 13.667793
            },
            {
                "latitude": 52.363504,
                "longitude": 13.667743
            },
            {
                "latitude": 52.363299,
                "longitude": 13.667549
            },
            {
                "latitude": 52.362986,
                "longitude": 13.667188
            },
            {
                "latitude": 52.362768,
                "longitude": 13.667018
            },
            {
                "latitude": 52.362646,
                "longitude": 13.666905
            },
            {
                "latitude": 52.36258,
                "longitude": 13.666829
            },
            {
                "latitude": 52.362489,
                "longitude": 13.666772
            },
            {
                "latitude": 52.362426,
                "longitude": 13.666733
            },
            {
                "latitude": 52.362363,
                "longitude": 13.666665
            },
            {
                "latitude": 52.36227,
                "longitude": 13.666633
            },
            {
                "latitude": 52.361935,
                "longitude": 13.666472
            },
            {
                "latitude": 52.361749,
                "longitude": 13.666406
            },
            {
                "latitude": 52.361626,
                "longitude": 13.666353
            },
            {
                "latitude": 52.361593,
                "longitude": 13.666345
            },
            {
                "latitude": 52.361511,
                "longitude": 13.666336
            },
            {
                "latitude": 52.361397,
                "longitude": 13.666327
            },
            {
                "latitude": 52.361296,
                "longitude": 13.666312
            },
            {
                "latitude": 52.36123,
                "longitude": 13.6663
            },
            {
                "latitude": 52.36115,
                "longitude": 13.666285
            },
            {
                "latitude": 52.361013,
                "longitude": 13.666275
            },
            {
                "latitude": 52.360797,
                "longitude": 13.666207
            },
            {
                "latitude": 52.360707,
                "longitude": 13.666149
            },
            {
                "latitude": 52.360513,
                "longitude": 13.666164
            },
            {
                "latitude": 52.360203,
                "longitude": 13.66602
            },
            {
                "latitude": 52.360144,
                "longitude": 13.665993
            },
            {
                "latitude": 52.360061,
                "longitude": 13.665945
            },
            {
                "latitude": 52.359839,
                "longitude": 13.665819
            },
            {
                "latitude": 52.359625,
                "longitude": 13.665751
            },
            {
                "latitude": 52.359403,
                "longitude": 13.665775
            },
            {
                "latitude": 52.35911,
                "longitude": 13.665839
            },
            {
                "latitude": 52.358855,
                "longitude": 13.665932
            },
            {
                "latitude": 52.358602,
                "longitude": 13.666023
            },
            {
                "latitude": 52.358497,
                "longitude": 13.666038
            },
            {
                "latitude": 52.358303,
                "longitude": 13.666078
            },
            {
                "latitude": 52.358088,
                "longitude": 13.666207
            },
            {
                "latitude": 52.358121,
                "longitude": 13.665869
            },
            {
                "latitude": 52.35818,
                "longitude": 13.665517
            },
            {
                "latitude": 52.358175,
                "longitude": 13.665196
            },
            {
                "latitude": 52.358127,
                "longitude": 13.664909
            },
            {
                "latitude": 52.35801,
                "longitude": 13.664628
            },
            {
                "latitude": 52.357911,
                "longitude": 13.664442
            },
            {
                "latitude": 52.357781,
                "longitude": 13.66417
            },
            {
                "latitude": 52.357618,
                "longitude": 13.663929
            },
            {
                "latitude": 52.35743,
                "longitude": 13.663665
            },
            {
                "latitude": 52.357061,
                "longitude": 13.663159
            },
            {
                "latitude": 52.356897,
                "longitude": 13.663005
            },
            {
                "latitude": 52.356613,
                "longitude": 13.662843
            },
            {
                "latitude": 52.356536,
                "longitude": 13.662813
            },
            {
                "latitude": 52.356464,
                "longitude": 13.662789
            },
            {
                "latitude": 52.356406,
                "longitude": 13.66276
            },
            {
                "latitude": 52.356284,
                "longitude": 13.662703
            },
            {
                "latitude": 52.356069,
                "longitude": 13.662575
            },
            {
                "latitude": 52.355859,
                "longitude": 13.662439
            },
            {
                "latitude": 52.355711,
                "longitude": 13.662385
            },
            {
                "latitude": 52.355447,
                "longitude": 13.662402
            },
            {
                "latitude": 52.355279,
                "longitude": 13.662447
            },
            {
                "latitude": 52.355081,
                "longitude": 13.662689
            },
            {
                "latitude": 52.35479,
                "longitude": 13.662188
            },
            {
                "latitude": 52.354607,
                "longitude": 13.661989
            },
            {
                "latitude": 52.354514,
                "longitude": 13.661948
            },
            {
                "latitude": 52.354423,
                "longitude": 13.662226
            },
            {
                "latitude": 52.354214,
                "longitude": 13.662025
            },
            {
                "latitude": 52.354186,
                "longitude": 13.661863
            },
            {
                "latitude": 52.354059,
                "longitude": 13.661594
            },
            {
                "latitude": 52.354005,
                "longitude": 13.66143
            },
            {
                "latitude": 52.353975,
                "longitude": 13.661333
            },
            {
                "latitude": 52.353895,
                "longitude": 13.661068
            },
            {
                "latitude": 52.353772,
                "longitude": 13.660894
            },
            {
                "latitude": 52.353512,
                "longitude": 13.660121
            },
            {
                "latitude": 52.353493,
                "longitude": 13.659962
            },
            {
                "latitude": 52.353309,
                "longitude": 13.659572
            },
            {
                "latitude": 52.353222,
                "longitude": 13.659472
            },
            {
                "latitude": 52.353095,
                "longitude": 13.659302
            },
            {
                "latitude": 52.353064,
                "longitude": 13.659265
            },
            {
                "latitude": 52.35281,
                "longitude": 13.658969
            },
            {
                "latitude": 52.352643,
                "longitude": 13.659168
            },
            {
                "latitude": 52.352539,
                "longitude": 13.659122
            },
            {
                "latitude": 52.352358,
                "longitude": 13.658986
            },
            {
                "latitude": 52.352136,
                "longitude": 13.658428
            },
            {
                "latitude": 52.352048,
                "longitude": 13.657896
            },
            {
                "latitude": 52.351977,
                "longitude": 13.657689
            },
            {
                "latitude": 52.351909,
                "longitude": 13.657506
            },
            {
                "latitude": 52.35173,
                "longitude": 13.657212
            },
            {
                "latitude": 52.351616,
                "longitude": 13.657088
            },
            {
                "latitude": 52.351342,
                "longitude": 13.656978
            },
            {
                "latitude": 52.350756,
                "longitude": 13.656872
            },
            {
                "latitude": 52.350577,
                "longitude": 13.65682
            },
            {
                "latitude": 52.349945,
                "longitude": 13.656756
            },
            {
                "latitude": 52.34976,
                "longitude": 13.656788
            },
            {
                "latitude": 52.349616,
                "longitude": 13.656775
            },
            {
                "latitude": 52.349222,
                "longitude": 13.65656
            },
            {
                "latitude": 52.348997,
                "longitude": 13.656386
            },
            {
                "latitude": 52.34874,
                "longitude": 13.656178
            },
            {
                "latitude": 52.34848,
                "longitude": 13.656011
            },
            {
                "latitude": 52.348175,
                "longitude": 13.655951
            },
            {
                "latitude": 52.347985,
                "longitude": 13.656168
            },
            {
                "latitude": 52.347817,
                "longitude": 13.656118
            },
            {
                "latitude": 52.347658,
                "longitude": 13.655988
            },
            {
                "latitude": 52.347385,
                "longitude": 13.655721
            },
            {
                "latitude": 52.347209,
                "longitude": 13.655566
            },
            {
                "latitude": 52.347056,
                "longitude": 13.655346
            },
            {
                "latitude": 52.346783,
                "longitude": 13.654884
            },
            {
                "latitude": 52.346516,
                "longitude": 13.654529
            },
            {
                "latitude": 52.346277,
                "longitude": 13.654242
            },
            {
                "latitude": 52.346115,
                "longitude": 13.653966
            },
            {
                "latitude": 52.345899,
                "longitude": 13.653634
            },
            {
                "latitude": 52.345732,
                "longitude": 13.653502
            },
            {
                "latitude": 52.34556,
                "longitude": 13.653303
            },
            {
                "latitude": 52.345303,
                "longitude": 13.653146
            },
            {
                "latitude": 52.344789,
                "longitude": 13.652768
            },
            {
                "latitude": 52.344308,
                "longitude": 13.652513
            },
            {
                "latitude": 52.344078,
                "longitude": 13.652407
            },
            {
                "latitude": 52.343848,
                "longitude": 13.652299
            },
            {
                "latitude": 52.343637,
                "longitude": 13.652103
            },
            {
                "latitude": 52.343338,
                "longitude": 13.651801
            },
            {
                "latitude": 52.343002,
                "longitude": 13.651523
            },
            {
                "latitude": 52.342801,
                "longitude": 13.651334
            },
            {
                "latitude": 52.342602,
                "longitude": 13.651154
            },
            {
                "latitude": 52.339722,
                "longitude": 13.651651
            },
            {
                "latitude": 52.339466,
                "longitude": 13.651698
            },
            {
                "latitude": 52.339226,
                "longitude": 13.651371
            },
            {
                "latitude": 52.338945,
                "longitude": 13.650946
            },
            {
                "latitude": 52.338857,
                "longitude": 13.650694
            },
            {
                "latitude": 52.338716,
                "longitude": 13.650106
            },
            {
                "latitude": 52.338392,
                "longitude": 13.649019
            },
            {
                "latitude": 52.338338,
                "longitude": 13.648847
            },
            {
                "latitude": 52.338352,
                "longitude": 13.648714
            },
            {
                "latitude": 52.338273,
                "longitude": 13.648424
            },
            {
                "latitude": 52.338245,
                "longitude": 13.647733
            },
            {
                "latitude": 52.338271,
                "longitude": 13.647443
            },
            {
                "latitude": 52.338636,
                "longitude": 13.645908
            },
            {
                "latitude": 52.338784,
                "longitude": 13.645507
            },
            {
                "latitude": 52.339145,
                "longitude": 13.645237
            },
            {
                "latitude": 52.339618,
                "longitude": 13.644757
            },
            {
                "latitude": 52.339699,
                "longitude": 13.644675
            },
            {
                "latitude": 52.339915,
                "longitude": 13.644494
            },
            {
                "latitude": 52.339941,
                "longitude": 13.642817
            },
            {
                "latitude": 52.341883,
                "longitude": 13.640857
            },
            {
                "latitude": 52.343186,
                "longitude": 13.638712
            },
            {
                "latitude": 52.34473,
                "longitude": 13.637173
            },
            {
                "latitude": 52.345231,
                "longitude": 13.636826
            },
            {
                "latitude": 52.346819,
                "longitude": 13.63632
            },
            {
                "latitude": 52.348147,
                "longitude": 13.636706
            },
            {
                "latitude": 52.348213,
                "longitude": 13.637797
            },
            {
                "latitude": 52.357098,
                "longitude": 13.638141
            },
            {
                "latitude": 52.35728,
                "longitude": 13.638266
            },
            {
                "latitude": 52.357753,
                "longitude": 13.638306
            },
            {
                "latitude": 52.358168,
                "longitude": 13.638566
            },
            {
                "latitude": 52.358751,
                "longitude": 13.638725
            },
            {
                "latitude": 52.359164,
                "longitude": 13.638466
            },
            {
                "latitude": 52.359737,
                "longitude": 13.638437
            },
            {
                "latitude": 52.360245,
                "longitude": 13.638711
            },
            {
                "latitude": 52.360649,
                "longitude": 13.63899
            },
            {
                "latitude": 52.360962,
                "longitude": 13.639084
            },
            {
                "latitude": 52.361695,
                "longitude": 13.639859
            },
            {
                "latitude": 52.36191,
                "longitude": 13.640216
            },
            {
                "latitude": 52.363096,
                "longitude": 13.641151
            },
            {
                "latitude": 52.364267,
                "longitude": 13.643748
            },
            {
                "latitude": 52.364801,
                "longitude": 13.644726
            },
            {
                "latitude": 52.36526,
                "longitude": 13.646099
            },
            {
                "latitude": 52.365751,
                "longitude": 13.646683
            },
            {
                "latitude": 52.366071,
                "longitude": 13.646944
            },
            {
                "latitude": 52.367059,
                "longitude": 13.647197
            },
            {
                "latitude": 52.368026,
                "longitude": 13.647269
            },
            {
                "latitude": 52.368698,
                "longitude": 13.646962
            },
            {
                "latitude": 52.368951,
                "longitude": 13.646869
            },
            {
                "latitude": 52.369573,
                "longitude": 13.646744
            },
            {
                "latitude": 52.370152,
                "longitude": 13.646829
            },
            {
                "latitude": 52.370462,
                "longitude": 13.64355
            },
            {
                "latitude": 52.370807,
                "longitude": 13.642101
            },
            {
                "latitude": 52.371477,
                "longitude": 13.642421
            },
            {
                "latitude": 52.372584,
                "longitude": 13.642839
            },
            {
                "latitude": 52.373894,
                "longitude": 13.642845
            },
            {
                "latitude": 52.374452,
                "longitude": 13.642837
            },
            {
                "latitude": 52.375114,
                "longitude": 13.642813
            },
            {
                "latitude": 52.377505,
                "longitude": 13.642677
            },
            {
                "latitude": 52.37748,
                "longitude": 13.642503
            },
            {
                "latitude": 52.377402,
                "longitude": 13.641929
            },
            {
                "latitude": 52.377329,
                "longitude": 13.641402
            },
            {
                "latitude": 52.377088,
                "longitude": 13.639611
            },
            {
                "latitude": 52.376613,
                "longitude": 13.636055
            },
            {
                "latitude": 52.376525,
                "longitude": 13.63543
            },
            {
                "latitude": 52.37649,
                "longitude": 13.635182
            },
            {
                "latitude": 52.376479,
                "longitude": 13.635038
            },
            {
                "latitude": 52.376346,
                "longitude": 13.634026
            },
            {
                "latitude": 52.37624,
                "longitude": 13.63322
            },
            {
                "latitude": 52.377132,
                "longitude": 13.632412
            },
            {
                "latitude": 52.377773,
                "longitude": 13.63182
            },
            {
                "latitude": 52.377835,
                "longitude": 13.631764
            },
            {
                "latitude": 52.381354,
                "longitude": 13.628512
            },
            {
                "latitude": 52.381072,
                "longitude": 13.627694
            },
            {
                "latitude": 52.381,
                "longitude": 13.627494
            },
            {
                "latitude": 52.38076,
                "longitude": 13.6268
            },
            {
                "latitude": 52.379652,
                "longitude": 13.623685
            },
            {
                "latitude": 52.377995,
                "longitude": 13.618957
            },
            {
                "latitude": 52.377829,
                "longitude": 13.618479
            },
            {
                "latitude": 52.377282,
                "longitude": 13.616903
            },
            {
                "latitude": 52.377259,
                "longitude": 13.616848
            },
            {
                "latitude": 52.376388,
                "longitude": 13.614306
            },
            {
                "latitude": 52.376009,
                "longitude": 13.613198
            },
            {
                "latitude": 52.375926,
                "longitude": 13.612963
            },
            {
                "latitude": 52.375256,
                "longitude": 13.611019
            },
            {
                "latitude": 52.374847,
                "longitude": 13.609852
            },
            {
                "latitude": 52.374676,
                "longitude": 13.609393
            },
            {
                "latitude": 52.374057,
                "longitude": 13.607599
            },
            {
                "latitude": 52.373975,
                "longitude": 13.607363
            },
            {
                "latitude": 52.373746,
                "longitude": 13.606359
            },
            {
                "latitude": 52.373621,
                "longitude": 13.605819
            },
            {
                "latitude": 52.374946,
                "longitude": 13.606593
            },
            {
                "latitude": 52.375409,
                "longitude": 13.606765
            },
            {
                "latitude": 52.376034,
                "longitude": 13.606802
            },
            {
                "latitude": 52.376751,
                "longitude": 13.606508
            },
            {
                "latitude": 52.377688,
                "longitude": 13.605715
            },
            {
                "latitude": 52.377973,
                "longitude": 13.605473
            },
            {
                "latitude": 52.378605,
                "longitude": 13.606325
            },
            {
                "latitude": 52.379118,
                "longitude": 13.606392
            },
            {
                "latitude": 52.379142,
                "longitude": 13.606358
            },
            {
                "latitude": 52.379644,
                "longitude": 13.606007
            },
            {
                "latitude": 52.380099,
                "longitude": 13.605654
            },
            {
                "latitude": 52.380378,
                "longitude": 13.605427
            },
            {
                "latitude": 52.380945,
                "longitude": 13.604854
            },
            {
                "latitude": 52.381267,
                "longitude": 13.604398
            },
            {
                "latitude": 52.381666,
                "longitude": 13.603714
            },
            {
                "latitude": 52.381957,
                "longitude": 13.603456
            },
            {
                "latitude": 52.382378,
                "longitude": 13.603197
            },
            {
                "latitude": 52.382842,
                "longitude": 13.603001
            },
            {
                "latitude": 52.383558,
                "longitude": 13.601907
            },
            {
                "latitude": 52.383743,
                "longitude": 13.60168
            },
            {
                "latitude": 52.383939,
                "longitude": 13.601382
            },
            {
                "latitude": 52.384051,
                "longitude": 13.600992
            },
            {
                "latitude": 52.384155,
                "longitude": 13.600745
            },
            {
                "latitude": 52.384316,
                "longitude": 13.600472
            },
            {
                "latitude": 52.384511,
                "longitude": 13.600313
            },
            {
                "latitude": 52.385011,
                "longitude": 13.599731
            },
            {
                "latitude": 52.385281,
                "longitude": 13.599526
            },
            {
                "latitude": 52.385404,
                "longitude": 13.599383
            },
            {
                "latitude": 52.385425,
                "longitude": 13.59926
            },
            {
                "latitude": 52.385405,
                "longitude": 13.598977
            },
            {
                "latitude": 52.385515,
                "longitude": 13.598263
            },
            {
                "latitude": 52.385734,
                "longitude": 13.597156
            },
            {
                "latitude": 52.385985,
                "longitude": 13.596117
            },
            {
                "latitude": 52.386133,
                "longitude": 13.595991
            },
            {
                "latitude": 52.386288,
                "longitude": 13.595832
            },
            {
                "latitude": 52.386601,
                "longitude": 13.595528
            },
            {
                "latitude": 52.386763,
                "longitude": 13.595365
            },
            {
                "latitude": 52.386919,
                "longitude": 13.595224
            },
            {
                "latitude": 52.387081,
                "longitude": 13.595081
            },
            {
                "latitude": 52.387214,
                "longitude": 13.594961
            },
            {
                "latitude": 52.387555,
                "longitude": 13.594904
            },
            {
                "latitude": 52.38816,
                "longitude": 13.595247
            },
            {
                "latitude": 52.388479,
                "longitude": 13.595273
            },
            {
                "latitude": 52.388744,
                "longitude": 13.595202
            },
            {
                "latitude": 52.388942,
                "longitude": 13.595016
            },
            {
                "latitude": 52.388977,
                "longitude": 13.594689
            },
            {
                "latitude": 52.388919,
                "longitude": 13.594315
            },
            {
                "latitude": 52.38953,
                "longitude": 13.594044
            },
            {
                "latitude": 52.38968,
                "longitude": 13.593879
            },
            {
                "latitude": 52.389959,
                "longitude": 13.593674
            },
            {
                "latitude": 52.390239,
                "longitude": 13.59365
            },
            {
                "latitude": 52.39049,
                "longitude": 13.5937
            },
            {
                "latitude": 52.390838,
                "longitude": 13.59385
            },
            {
                "latitude": 52.391217,
                "longitude": 13.593907
            },
            {
                "latitude": 52.391458,
                "longitude": 13.593958
            },
            {
                "latitude": 52.391634,
                "longitude": 13.593989
            },
            {
                "latitude": 52.392117,
                "longitude": 13.59423
            },
            {
                "latitude": 52.39243,
                "longitude": 13.594142
            },
            {
                "latitude": 52.39255,
                "longitude": 13.594089
            },
            {
                "latitude": 52.392796,
                "longitude": 13.59382
            },
            {
                "latitude": 52.393014,
                "longitude": 13.593585
            },
            {
                "latitude": 52.393296,
                "longitude": 13.593331
            },
            {
                "latitude": 52.39359,
                "longitude": 13.592953
            },
            {
                "latitude": 52.393785,
                "longitude": 13.59276
            },
            {
                "latitude": 52.393812,
                "longitude": 13.592695
            },
            {
                "latitude": 52.393719,
                "longitude": 13.592272
            },
            {
                "latitude": 52.393356,
                "longitude": 13.590607
            },
            {
                "latitude": 52.392605,
                "longitude": 13.588122
            },
            {
                "latitude": 52.392516,
                "longitude": 13.587828
            },
            {
                "latitude": 52.391913,
                "longitude": 13.585074
            },
            {
                "latitude": 52.391616,
                "longitude": 13.58365
            },
            {
                "latitude": 52.391333,
                "longitude": 13.582262
            },
            {
                "latitude": 52.391212,
                "longitude": 13.58164
            },
            {
                "latitude": 52.391166,
                "longitude": 13.581327
            },
            {
                "latitude": 52.391064,
                "longitude": 13.580713
            },
            {
                "latitude": 52.390783,
                "longitude": 13.578944
            },
            {
                "latitude": 52.390527,
                "longitude": 13.577453
            },
            {
                "latitude": 52.390296,
                "longitude": 13.575983
            },
            {
                "latitude": 52.390242,
                "longitude": 13.575606
            },
            {
                "latitude": 52.390116,
                "longitude": 13.574367
            },
            {
                "latitude": 52.389746,
                "longitude": 13.572592
            },
            {
                "latitude": 52.389347,
                "longitude": 13.570797
            },
            {
                "latitude": 52.388954,
                "longitude": 13.568837
            },
            {
                "latitude": 52.388772,
                "longitude": 13.567864
            },
            {
                "latitude": 52.388607,
                "longitude": 13.566892
            },
            {
                "latitude": 52.388457,
                "longitude": 13.565816
            },
            {
                "latitude": 52.38814,
                "longitude": 13.564213
            },
            {
                "latitude": 52.38813,
                "longitude": 13.563351
            },
            {
                "latitude": 52.388156,
                "longitude": 13.561517
            },
            {
                "latitude": 52.388236,
                "longitude": 13.558665
            },
            {
                "latitude": 52.388391,
                "longitude": 13.553987
            },
            {
                "latitude": 52.388513,
                "longitude": 13.551574
            },
            {
                "latitude": 52.388688,
                "longitude": 13.5467
            },
            {
                "latitude": 52.388719,
                "longitude": 13.545917
            },
            {
                "latitude": 52.388991,
                "longitude": 13.53549
            },
            {
                "latitude": 52.390769,
                "longitude": 13.534823
            },
            {
                "latitude": 52.391434,
                "longitude": 13.53483
            },
            {
                "latitude": 52.393307,
                "longitude": 13.535102
            },
            {
                "latitude": 52.393517,
                "longitude": 13.535152
            },
            {
                "latitude": 52.394007,
                "longitude": 13.535366
            },
            {
                "latitude": 52.395027,
                "longitude": 13.535651
            },
            {
                "latitude": 52.395621,
                "longitude": 13.535831
            },
            {
                "latitude": 52.396413,
                "longitude": 13.536281
            },
            {
                "latitude": 52.39665,
                "longitude": 13.536416
            },
            {
                "latitude": 52.397209,
                "longitude": 13.536691
            },
            {
                "latitude": 52.397823,
                "longitude": 13.536306
            },
            {
                "latitude": 52.398038,
                "longitude": 13.537209
            },
            {
                "latitude": 52.39825,
                "longitude": 13.537077
            },
            {
                "latitude": 52.398766,
                "longitude": 13.537356
            },
            {
                "latitude": 52.398863,
                "longitude": 13.537415
            },
            {
                "latitude": 52.399974,
                "longitude": 13.538209
            },
            {
                "latitude": 52.400633,
                "longitude": 13.538431
            },
            {
                "latitude": 52.400291,
                "longitude": 13.537704
            },
            {
                "latitude": 52.399988,
                "longitude": 13.537058
            },
            {
                "latitude": 52.399988,
                "longitude": 13.537015
            },
            {
                "latitude": 52.399608,
                "longitude": 13.536028
            },
            {
                "latitude": 52.399442,
                "longitude": 13.535587
            },
            {
                "latitude": 52.399267,
                "longitude": 13.535078
            },
            {
                "latitude": 52.398949,
                "longitude": 13.533947
            },
            {
                "latitude": 52.398913,
                "longitude": 13.53382
            },
            {
                "latitude": 52.398872,
                "longitude": 13.533692
            },
            {
                "latitude": 52.398777,
                "longitude": 13.533451
            },
            {
                "latitude": 52.398388,
                "longitude": 13.532464
            },
            {
                "latitude": 52.398003,
                "longitude": 13.531481
            },
            {
                "latitude": 52.397888,
                "longitude": 13.531189
            },
            {
                "latitude": 52.397604,
                "longitude": 13.530443
            },
            {
                "latitude": 52.397303,
                "longitude": 13.529695
            },
            {
                "latitude": 52.397621,
                "longitude": 13.529043
            },
            {
                "latitude": 52.398279,
                "longitude": 13.527713
            },
            {
                "latitude": 52.398936,
                "longitude": 13.526382
            },
            {
                "latitude": 52.399384,
                "longitude": 13.524596
            },
            {
                "latitude": 52.399623,
                "longitude": 13.523964
            },
            {
                "latitude": 52.399728,
                "longitude": 13.523691
            },
            {
                "latitude": 52.399764,
                "longitude": 13.523569
            },
            {
                "latitude": 52.3998,
                "longitude": 13.523501
            },
            {
                "latitude": 52.40006,
                "longitude": 13.52281
            },
            {
                "latitude": 52.40057,
                "longitude": 13.521798
            },
            {
                "latitude": 52.400706,
                "longitude": 13.521053
            },
            {
                "latitude": 52.400713,
                "longitude": 13.520978
            },
            {
                "latitude": 52.400727,
                "longitude": 13.520842
            },
            {
                "latitude": 52.400888,
                "longitude": 13.51986
            },
            {
                "latitude": 52.400994,
                "longitude": 13.519199
            },
            {
                "latitude": 52.401091,
                "longitude": 13.518626
            },
            {
                "latitude": 52.401549,
                "longitude": 13.517141
            },
            {
                "latitude": 52.401623,
                "longitude": 13.516791
            },
            {
                "latitude": 52.401789,
                "longitude": 13.516005
            },
            {
                "latitude": 52.401546,
                "longitude": 13.515059
            },
            {
                "latitude": 52.401257,
                "longitude": 13.514023
            },
            {
                "latitude": 52.401222,
                "longitude": 13.513877
            },
            {
                "latitude": 52.40119,
                "longitude": 13.513726
            },
            {
                "latitude": 52.401106,
                "longitude": 13.513324
            },
            {
                "latitude": 52.401027,
                "longitude": 13.512917
            },
            {
                "latitude": 52.400918,
                "longitude": 13.512304
            },
            {
                "latitude": 52.400819,
                "longitude": 13.511759
            },
            {
                "latitude": 52.400771,
                "longitude": 13.511459
            },
            {
                "latitude": 52.400614,
                "longitude": 13.510402
            },
            {
                "latitude": 52.400444,
                "longitude": 13.509349
            },
            {
                "latitude": 52.400174,
                "longitude": 13.507559
            },
            {
                "latitude": 52.399899,
                "longitude": 13.505689
            },
            {
                "latitude": 52.399625,
                "longitude": 13.503329
            },
            {
                "latitude": 52.399361,
                "longitude": 13.500979
            },
            {
                "latitude": 52.399329,
                "longitude": 13.500708
            },
            {
                "latitude": 52.398811,
                "longitude": 13.497541
            },
            {
                "latitude": 52.398569,
                "longitude": 13.495036
            },
            {
                "latitude": 52.398447,
                "longitude": 13.494319
            },
            {
                "latitude": 52.398217,
                "longitude": 13.49292
            },
            {
                "latitude": 52.398029,
                "longitude": 13.491908
            },
            {
                "latitude": 52.397873,
                "longitude": 13.491128
            },
            {
                "latitude": 52.397758,
                "longitude": 13.490563
            },
            {
                "latitude": 52.397615,
                "longitude": 13.488884
            },
            {
                "latitude": 52.39745,
                "longitude": 13.486741
            },
            {
                "latitude": 52.397418,
                "longitude": 13.486484
            },
            {
                "latitude": 52.397269,
                "longitude": 13.485653
            },
            {
                "latitude": 52.39694,
                "longitude": 13.483575
            },
            {
                "latitude": 52.396487,
                "longitude": 13.481786
            },
            {
                "latitude": 52.395945,
                "longitude": 13.47976
            },
            {
                "latitude": 52.397454,
                "longitude": 13.479425
            },
            {
                "latitude": 52.398968,
                "longitude": 13.479096
            },
            {
                "latitude": 52.399145,
                "longitude": 13.479065
            },
            {
                "latitude": 52.399197,
                "longitude": 13.479052
            },
            {
                "latitude": 52.399522,
                "longitude": 13.479016
            },
            {
                "latitude": 52.399842,
                "longitude": 13.47898
            },
            {
                "latitude": 52.399976,
                "longitude": 13.478951
            },
            {
                "latitude": 52.400409,
                "longitude": 13.47878
            },
            {
                "latitude": 52.400754,
                "longitude": 13.478613
            },
            {
                "latitude": 52.401062,
                "longitude": 13.478421
            },
            {
                "latitude": 52.401256,
                "longitude": 13.478301
            },
            {
                "latitude": 52.401369,
                "longitude": 13.478241
            },
            {
                "latitude": 52.401583,
                "longitude": 13.478128
            },
            {
                "latitude": 52.402057,
                "longitude": 13.477918
            },
            {
                "latitude": 52.402654,
                "longitude": 13.477651
            },
            {
                "latitude": 52.402715,
                "longitude": 13.477604
            },
            {
                "latitude": 52.403051,
                "longitude": 13.4776
            },
            {
                "latitude": 52.403232,
                "longitude": 13.477631
            },
            {
                "latitude": 52.403324,
                "longitude": 13.477639
            },
            {
                "latitude": 52.403425,
                "longitude": 13.47761
            },
            {
                "latitude": 52.403497,
                "longitude": 13.47756
            },
            {
                "latitude": 52.403542,
                "longitude": 13.477511
            },
            {
                "latitude": 52.403564,
                "longitude": 13.477472
            },
            {
                "latitude": 52.403983,
                "longitude": 13.477042
            },
            {
                "latitude": 52.404108,
                "longitude": 13.476936
            },
            {
                "latitude": 52.404253,
                "longitude": 13.476847
            },
            {
                "latitude": 52.404304,
                "longitude": 13.476822
            },
            {
                "latitude": 52.404445,
                "longitude": 13.476777
            },
            {
                "latitude": 52.404577,
                "longitude": 13.476709
            },
            {
                "latitude": 52.404715,
                "longitude": 13.476618
            },
            {
                "latitude": 52.40499,
                "longitude": 13.476452
            },
            {
                "latitude": 52.405275,
                "longitude": 13.476292
            },
            {
                "latitude": 52.405668,
                "longitude": 13.476112
            },
            {
                "latitude": 52.405922,
                "longitude": 13.475991
            },
            {
                "latitude": 52.406239,
                "longitude": 13.475818
            },
            {
                "latitude": 52.407109,
                "longitude": 13.475224
            },
            {
                "latitude": 52.407904,
                "longitude": 13.474678
            },
            {
                "latitude": 52.40865,
                "longitude": 13.474166
            },
            {
                "latitude": 52.408723,
                "longitude": 13.474138
            },
            {
                "latitude": 52.408808,
                "longitude": 13.474105
            },
            {
                "latitude": 52.412004,
                "longitude": 13.472264
            },
            {
                "latitude": 52.412212,
                "longitude": 13.472088
            },
            {
                "latitude": 52.413396,
                "longitude": 13.471408
            },
            {
                "latitude": 52.414054,
                "longitude": 13.471011
            },
            {
                "latitude": 52.414744,
                "longitude": 13.470664
            },
            {
                "latitude": 52.415822,
                "longitude": 13.470085
            },
            {
                "latitude": 52.416892,
                "longitude": 13.469494
            },
            {
                "latitude": 52.418158,
                "longitude": 13.468839
            },
            {
                "latitude": 52.419114,
                "longitude": 13.46842
            },
            {
                "latitude": 52.420032,
                "longitude": 13.468017
            },
            {
                "latitude": 52.420382,
                "longitude": 13.466502
            },
            {
                "latitude": 52.42108,
                "longitude": 13.463549
            },
            {
                "latitude": 52.420925,
                "longitude": 13.462333
            },
            {
                "latitude": 52.420774,
                "longitude": 13.461093
            },
            {
                "latitude": 52.420572,
                "longitude": 13.459475
            },
            {
                "latitude": 52.420484,
                "longitude": 13.458957
            },
            {
                "latitude": 52.420412,
                "longitude": 13.458633
            },
            {
                "latitude": 52.420263,
                "longitude": 13.457984
            },
            {
                "latitude": 52.420094,
                "longitude": 13.457224
            },
            {
                "latitude": 52.41993,
                "longitude": 13.45655
            },
            {
                "latitude": 52.419869,
                "longitude": 13.456342
            },
            {
                "latitude": 52.419661,
                "longitude": 13.455513
            },
            {
                "latitude": 52.419535,
                "longitude": 13.455004
            },
            {
                "latitude": 52.419429,
                "longitude": 13.454576
            },
            {
                "latitude": 52.419192,
                "longitude": 13.45386
            },
            {
                "latitude": 52.418829,
                "longitude": 13.452855
            },
            {
                "latitude": 52.418699,
                "longitude": 13.452534
            },
            {
                "latitude": 52.418489,
                "longitude": 13.451971
            },
            {
                "latitude": 52.418184,
                "longitude": 13.451018
            },
            {
                "latitude": 52.417716,
                "longitude": 13.449542
            },
            {
                "latitude": 52.417599,
                "longitude": 13.449207
            },
            {
                "latitude": 52.417486,
                "longitude": 13.448863
            },
            {
                "latitude": 52.417328,
                "longitude": 13.448387
            },
            {
                "latitude": 52.417161,
                "longitude": 13.447907
            },
            {
                "latitude": 52.416686,
                "longitude": 13.447059
            },
            {
                "latitude": 52.416545,
                "longitude": 13.446571
            },
            {
                "latitude": 52.416318,
                "longitude": 13.445772
            },
            {
                "latitude": 52.416252,
                "longitude": 13.445551
            },
            {
                "latitude": 52.415777,
                "longitude": 13.443879
            },
            {
                "latitude": 52.415595,
                "longitude": 13.443242
            },
            {
                "latitude": 52.415538,
                "longitude": 13.443084
            },
            {
                "latitude": 52.415371,
                "longitude": 13.442543
            },
            {
                "latitude": 52.41509,
                "longitude": 13.441626
            },
            {
                "latitude": 52.414895,
                "longitude": 13.440895
            },
            {
                "latitude": 52.414841,
                "longitude": 13.44069
            },
            {
                "latitude": 52.414791,
                "longitude": 13.440475
            },
            {
                "latitude": 52.414697,
                "longitude": 13.440046
            },
            {
                "latitude": 52.414512,
                "longitude": 13.439195
            },
            {
                "latitude": 52.414454,
                "longitude": 13.438913
            },
            {
                "latitude": 52.414439,
                "longitude": 13.438792
            },
            {
                "latitude": 52.414425,
                "longitude": 13.438678
            },
            {
                "latitude": 52.413945,
                "longitude": 13.436842
            },
            {
                "latitude": 52.413565,
                "longitude": 13.435358
            },
            {
                "latitude": 52.412516,
                "longitude": 13.431937
            },
            {
                "latitude": 52.412254,
                "longitude": 13.430352
            },
            {
                "latitude": 52.412285,
                "longitude": 13.430332
            },
            {
                "latitude": 52.412147,
                "longitude": 13.429506
            },
            {
                "latitude": 52.411894,
                "longitude": 13.427955
            },
            {
                "latitude": 52.41169,
                "longitude": 13.426922
            },
            {
                "latitude": 52.41149,
                "longitude": 13.425894
            },
            {
                "latitude": 52.411257,
                "longitude": 13.42471
            },
            {
                "latitude": 52.411105,
                "longitude": 13.424124
            },
            {
                "latitude": 52.41084,
                "longitude": 13.423117
            },
            {
                "latitude": 52.410533,
                "longitude": 13.421782
            },
            {
                "latitude": 52.410365,
                "longitude": 13.420814
            },
            {
                "latitude": 52.410252,
                "longitude": 13.420044
            },
            {
                "latitude": 52.410184,
                "longitude": 13.419584
            },
            {
                "latitude": 52.409977,
                "longitude": 13.418749
            },
            {
                "latitude": 52.409234,
                "longitude": 13.418501
            },
            {
                "latitude": 52.408766,
                "longitude": 13.418415
            },
            {
                "latitude": 52.407937,
                "longitude": 13.418295
            },
            {
                "latitude": 52.40708,
                "longitude": 13.418423
            },
            {
                "latitude": 52.406091,
                "longitude": 13.418855
            },
            {
                "latitude": 52.405103,
                "longitude": 13.419289
            },
            {
                "latitude": 52.40436,
                "longitude": 13.419615
            },
            {
                "latitude": 52.40427,
                "longitude": 13.419655
            },
            {
                "latitude": 52.403744,
                "longitude": 13.419883
            },
            {
                "latitude": 52.403731,
                "longitude": 13.419888
            },
            {
                "latitude": 52.40312,
                "longitude": 13.420165
            },
            {
                "latitude": 52.401559,
                "longitude": 13.420856
            },
            {
                "latitude": 52.400777,
                "longitude": 13.421204
            },
            {
                "latitude": 52.399996,
                "longitude": 13.421565
            },
            {
                "latitude": 52.399752,
                "longitude": 13.421676
            },
            {
                "latitude": 52.395053,
                "longitude": 13.423813
            },
            {
                "latitude": 52.395024,
                "longitude": 13.423825
            },
            {
                "latitude": 52.39165,
                "longitude": 13.425351
            },
            {
                "latitude": 52.391558,
                "longitude": 13.425393
            },
            {
                "latitude": 52.388544,
                "longitude": 13.42666
            },
            {
                "latitude": 52.387847,
                "longitude": 13.426985
            },
            {
                "latitude": 52.386431,
                "longitude": 13.42742
            },
            {
                "latitude": 52.386281,
                "longitude": 13.427436
            },
            {
                "latitude": 52.386165,
                "longitude": 13.427448
            },
            {
                "latitude": 52.385782,
                "longitude": 13.42746
            },
            {
                "latitude": 52.385578,
                "longitude": 13.427322
            },
            {
                "latitude": 52.385162,
                "longitude": 13.427032
            },
            {
                "latitude": 52.384561,
                "longitude": 13.426615
            },
            {
                "latitude": 52.383983,
                "longitude": 13.426212
            },
            {
                "latitude": 52.382649,
                "longitude": 13.425278
            },
            {
                "latitude": 52.381982,
                "longitude": 13.424812
            },
            {
                "latitude": 52.381315,
                "longitude": 13.424343
            },
            {
                "latitude": 52.379822,
                "longitude": 13.423297
            },
            {
                "latitude": 52.378827,
                "longitude": 13.4226
            },
            {
                "latitude": 52.377833,
                "longitude": 13.42191
            },
            {
                "latitude": 52.377088,
                "longitude": 13.421412
            },
            {
                "latitude": 52.376714,
                "longitude": 13.421167
            },
            {
                "latitude": 52.376338,
                "longitude": 13.420933
            },
            {
                "latitude": 52.376138,
                "longitude": 13.420813
            },
            {
                "latitude": 52.376183,
                "longitude": 13.419497
            },
            {
                "latitude": 52.376228,
                "longitude": 13.418162
            },
            {
                "latitude": 52.376238,
                "longitude": 13.417862
            },
            {
                "latitude": 52.376322,
                "longitude": 13.415255
            },
            {
                "latitude": 52.37641,
                "longitude": 13.41264
            },
            {
                "latitude": 52.376877,
                "longitude": 13.412832
            },
            {
                "latitude": 52.376813,
                "longitude": 13.412235
            },
            {
                "latitude": 52.376736,
                "longitude": 13.41154
            },
            {
                "latitude": 52.376693,
                "longitude": 13.411043
            },
            {
                "latitude": 52.376637,
                "longitude": 13.410516
            },
            {
                "latitude": 52.376582,
                "longitude": 13.409894
            },
            {
                "latitude": 52.376619,
                "longitude": 13.409352
            },
            {
                "latitude": 52.376635,
                "longitude": 13.409108
            },
            {
                "latitude": 52.376696,
                "longitude": 13.408568
            },
            {
                "latitude": 52.376748,
                "longitude": 13.408082
            },
            {
                "latitude": 52.376784,
                "longitude": 13.407637
            },
            {
                "latitude": 52.37688,
                "longitude": 13.406616
            },
            {
                "latitude": 52.376989,
                "longitude": 13.404083
            },
            {
                "latitude": 52.377085,
                "longitude": 13.403197
            },
            {
                "latitude": 52.37718,
                "longitude": 13.402313
            },
            {
                "latitude": 52.377251,
                "longitude": 13.40158
            },
            {
                "latitude": 52.377331,
                "longitude": 13.400747
            },
            {
                "latitude": 52.377349,
                "longitude": 13.400495
            },
            {
                "latitude": 52.377376,
                "longitude": 13.399989
            },
            {
                "latitude": 52.377481,
                "longitude": 13.398474
            },
            {
                "latitude": 52.377585,
                "longitude": 13.397113
            },
            {
                "latitude": 52.377655,
                "longitude": 13.395174
            },
            {
                "latitude": 52.377609,
                "longitude": 13.395121
            },
            {
                "latitude": 52.377663,
                "longitude": 13.393999
            },
            {
                "latitude": 52.377744,
                "longitude": 13.391924
            },
            {
                "latitude": 52.377756,
                "longitude": 13.391613
            },
            {
                "latitude": 52.377862,
                "longitude": 13.388428
            },
            {
                "latitude": 52.37871,
                "longitude": 13.388253
            },
            {
                "latitude": 52.379117,
                "longitude": 13.388124
            },
            {
                "latitude": 52.379354,
                "longitude": 13.388087
            },
            {
                "latitude": 52.379709,
                "longitude": 13.388096
            },
            {
                "latitude": 52.379957,
                "longitude": 13.388094
            },
            {
                "latitude": 52.380099,
                "longitude": 13.388109
            },
            {
                "latitude": 52.380316,
                "longitude": 13.388138
            },
            {
                "latitude": 52.380728,
                "longitude": 13.38823
            },
            {
                "latitude": 52.381023,
                "longitude": 13.388239
            },
            {
                "latitude": 52.38173,
                "longitude": 13.388083
            },
            {
                "latitude": 52.382131,
                "longitude": 13.388221
            },
            {
                "latitude": 52.38228,
                "longitude": 13.388198
            },
            {
                "latitude": 52.384182,
                "longitude": 13.387986
            },
            {
                "latitude": 52.386179,
                "longitude": 13.387678
            },
            {
                "latitude": 52.386768,
                "longitude": 13.387587
            },
            {
                "latitude": 52.388572,
                "longitude": 13.387298
            },
            {
                "latitude": 52.388471,
                "longitude": 13.385594
            },
            {
                "latitude": 52.388394,
                "longitude": 13.384069
            },
            {
                "latitude": 52.388309,
                "longitude": 13.382167
            },
            {
                "latitude": 52.388272,
                "longitude": 13.381216
            },
            {
                "latitude": 52.388161,
                "longitude": 13.378775
            },
            {
                "latitude": 52.388151,
                "longitude": 13.378425
            },
            {
                "latitude": 52.388146,
                "longitude": 13.377783
            },
            {
                "latitude": 52.388158,
                "longitude": 13.376915
            },
            {
                "latitude": 52.388172,
                "longitude": 13.376218
            },
            {
                "latitude": 52.388193,
                "longitude": 13.375141
            },
            {
                "latitude": 52.388306,
                "longitude": 13.373137
            },
            {
                "latitude": 52.388362,
                "longitude": 13.372002
            },
            {
                "latitude": 52.388414,
                "longitude": 13.370939
            },
            {
                "latitude": 52.388427,
                "longitude": 13.370352
            },
            {
                "latitude": 52.393797,
                "longitude": 13.371948
            },
            {
                "latitude": 52.394453,
                "longitude": 13.370189
            },
            {
                "latitude": 52.394783,
                "longitude": 13.369307
            },
            {
                "latitude": 52.395114,
                "longitude": 13.368412
            },
            {
                "latitude": 52.39582,
                "longitude": 13.366518
            },
            {
                "latitude": 52.396249,
                "longitude": 13.36537
            },
            {
                "latitude": 52.396676,
                "longitude": 13.364222
            },
            {
                "latitude": 52.396952,
                "longitude": 13.363309
            },
            {
                "latitude": 52.397222,
                "longitude": 13.362436
            },
            {
                "latitude": 52.397435,
                "longitude": 13.361944
            },
            {
                "latitude": 52.39755,
                "longitude": 13.361673
            },
            {
                "latitude": 52.397665,
                "longitude": 13.361407
            },
            {
                "latitude": 52.397754,
                "longitude": 13.361198
            },
            {
                "latitude": 52.398002,
                "longitude": 13.360614
            },
            {
                "latitude": 52.398237,
                "longitude": 13.359946
            },
            {
                "latitude": 52.398469,
                "longitude": 13.359366
            },
            {
                "latitude": 52.398646,
                "longitude": 13.359044
            },
            {
                "latitude": 52.398775,
                "longitude": 13.358803
            },
            {
                "latitude": 52.398905,
                "longitude": 13.358573
            },
            {
                "latitude": 52.399153,
                "longitude": 13.358136
            },
            {
                "latitude": 52.3994,
                "longitude": 13.357695
            },
            {
                "latitude": 52.399575,
                "longitude": 13.357367
            },
            {
                "latitude": 52.399717,
                "longitude": 13.35708
            },
            {
                "latitude": 52.399865,
                "longitude": 13.356773
            },
            {
                "latitude": 52.40003,
                "longitude": 13.356433
            },
            {
                "latitude": 52.400394,
                "longitude": 13.355649
            },
            {
                "latitude": 52.400715,
                "longitude": 13.354957
            },
            {
                "latitude": 52.400876,
                "longitude": 13.354613
            },
            {
                "latitude": 52.400964,
                "longitude": 13.354422
            },
            {
                "latitude": 52.401071,
                "longitude": 13.354245
            },
            {
                "latitude": 52.401713,
                "longitude": 13.353172
            },
            {
                "latitude": 52.401946,
                "longitude": 13.352782
            },
            {
                "latitude": 52.402018,
                "longitude": 13.352654
            },
            {
                "latitude": 52.402088,
                "longitude": 13.35253
            },
            {
                "latitude": 52.402347,
                "longitude": 13.351982
            },
            {
                "latitude": 52.402506,
                "longitude": 13.351648
            },
            {
                "latitude": 52.402726,
                "longitude": 13.351189
            },
            {
                "latitude": 52.402834,
                "longitude": 13.35097
            },
            {
                "latitude": 52.402902,
                "longitude": 13.350831
            },
            {
                "latitude": 52.402975,
                "longitude": 13.350704
            },
            {
                "latitude": 52.403183,
                "longitude": 13.350348
            },
            {
                "latitude": 52.403533,
                "longitude": 13.349765
            },
            {
                "latitude": 52.403709,
                "longitude": 13.349466
            },
            {
                "latitude": 52.403906,
                "longitude": 13.349146
            },
            {
                "latitude": 52.404195,
                "longitude": 13.348696
            },
            {
                "latitude": 52.404805,
                "longitude": 13.34774
            },
            {
                "latitude": 52.405321,
                "longitude": 13.346897
            },
            {
                "latitude": 52.405835,
                "longitude": 13.346058
            },
            {
                "latitude": 52.405904,
                "longitude": 13.345945
            },
            {
                "latitude": 52.406593,
                "longitude": 13.344817
            },
            {
                "latitude": 52.407132,
                "longitude": 13.343944
            },
            {
                "latitude": 52.407686,
                "longitude": 13.343055
            },
            {
                "latitude": 52.409315,
                "longitude": 13.343188
            },
            {
                "latitude": 52.409999,
                "longitude": 13.343225
            },
            {
                "latitude": 52.410683,
                "longitude": 13.343276
            },
            {
                "latitude": 52.410948,
                "longitude": 13.3433
            },
            {
                "latitude": 52.411265,
                "longitude": 13.343318
            },
            {
                "latitude": 52.41172,
                "longitude": 13.343344
            },
            {
                "latitude": 52.411335,
                "longitude": 13.342202
            },
            {
                "latitude": 52.410449,
                "longitude": 13.339963
            },
            {
                "latitude": 52.410028,
                "longitude": 13.338906
            },
            {
                "latitude": 52.409623,
                "longitude": 13.337842
            },
            {
                "latitude": 52.40921,
                "longitude": 13.336766
            },
            {
                "latitude": 52.408801,
                "longitude": 13.335671
            },
            {
                "latitude": 52.408216,
                "longitude": 13.334055
            },
            {
                "latitude": 52.407785,
                "longitude": 13.332903
            },
            {
                "latitude": 52.407317,
                "longitude": 13.331644
            },
            {
                "latitude": 52.406502,
                "longitude": 13.329456
            },
            {
                "latitude": 52.406101,
                "longitude": 13.328358
            },
            {
                "latitude": 52.405702,
                "longitude": 13.327257
            },
            {
                "latitude": 52.405596,
                "longitude": 13.326955
            },
            {
                "latitude": 52.405494,
                "longitude": 13.326688
            },
            {
                "latitude": 52.404239,
                "longitude": 13.32341
            },
            {
                "latitude": 52.403787,
                "longitude": 13.322242
            },
            {
                "latitude": 52.403246,
                "longitude": 13.320851
            },
            {
                "latitude": 52.402824,
                "longitude": 13.319644
            },
            {
                "latitude": 52.402597,
                "longitude": 13.319007
            },
            {
                "latitude": 52.402401,
                "longitude": 13.318502
            },
            {
                "latitude": 52.402323,
                "longitude": 13.31836
            },
            {
                "latitude": 52.401415,
                "longitude": 13.316148
            },
            {
                "latitude": 52.400977,
                "longitude": 13.315018
            },
            {
                "latitude": 52.400833,
                "longitude": 13.314658
            },
            {
                "latitude": 52.400619,
                "longitude": 13.314137
            },
            {
                "latitude": 52.400454,
                "longitude": 13.313814
            },
            {
                "latitude": 52.399979,
                "longitude": 13.313197
            },
            {
                "latitude": 52.399106,
                "longitude": 13.312064
            },
            {
                "latitude": 52.399198,
                "longitude": 13.311996
            },
            {
                "latitude": 52.399596,
                "longitude": 13.311625
            },
            {
                "latitude": 52.399987,
                "longitude": 13.311259
            },
            {
                "latitude": 52.400319,
                "longitude": 13.310916
            },
            {
                "latitude": 52.400958,
                "longitude": 13.310236
            },
            {
                "latitude": 52.401269,
                "longitude": 13.309908
            },
            {
                "latitude": 52.401564,
                "longitude": 13.3096
            },
            {
                "latitude": 52.402372,
                "longitude": 13.30884
            },
            {
                "latitude": 52.402725,
                "longitude": 13.308511
            },
            {
                "latitude": 52.403554,
                "longitude": 13.307687
            },
            {
                "latitude": 52.403965,
                "longitude": 13.30725
            },
            {
                "latitude": 52.40436,
                "longitude": 13.306835
            },
            {
                "latitude": 52.404668,
                "longitude": 13.306513
            },
            {
                "latitude": 52.405084,
                "longitude": 13.306078
            },
            {
                "latitude": 52.405518,
                "longitude": 13.305625
            },
            {
                "latitude": 52.405947,
                "longitude": 13.305179
            },
            {
                "latitude": 52.406272,
                "longitude": 13.304843
            },
            {
                "latitude": 52.406937,
                "longitude": 13.304145
            },
            {
                "latitude": 52.407306,
                "longitude": 13.303761
            },
            {
                "latitude": 52.407751,
                "longitude": 13.30326
            },
            {
                "latitude": 52.408631,
                "longitude": 13.302271
            },
            {
                "latitude": 52.409107,
                "longitude": 13.301732
            },
            {
                "latitude": 52.409583,
                "longitude": 13.301199
            },
            {
                "latitude": 52.409667,
                "longitude": 13.301099
            },
            {
                "latitude": 52.409833,
                "longitude": 13.300921
            },
            {
                "latitude": 52.410084,
                "longitude": 13.30065
            },
            {
                "latitude": 52.41039,
                "longitude": 13.300318
            },
            {
                "latitude": 52.410693,
                "longitude": 13.299989
            },
            {
                "latitude": 52.411865,
                "longitude": 13.298718
            },
            {
                "latitude": 52.411979,
                "longitude": 13.298589
            },
            {
                "latitude": 52.412039,
                "longitude": 13.298517
            },
            {
                "latitude": 52.412546,
                "longitude": 13.297958
            },
            {
                "latitude": 52.412797,
                "longitude": 13.297684
            },
            {
                "latitude": 52.413049,
                "longitude": 13.297415
            },
            {
                "latitude": 52.41376,
                "longitude": 13.296688
            },
            {
                "latitude": 52.414183,
                "longitude": 13.296254
            },
            {
                "latitude": 52.414228,
                "longitude": 13.296235
            },
            {
                "latitude": 52.414504,
                "longitude": 13.295929
            },
            {
                "latitude": 52.414593,
                "longitude": 13.296347
            },
            {
                "latitude": 52.414743,
                "longitude": 13.296721
            },
            {
                "latitude": 52.415052,
                "longitude": 13.296956
            },
            {
                "latitude": 52.41546,
                "longitude": 13.297093
            },
            {
                "latitude": 52.415778,
                "longitude": 13.297089
            },
            {
                "latitude": 52.416058,
                "longitude": 13.296897
            },
            {
                "latitude": 52.416235,
                "longitude": 13.296772
            },
            {
                "latitude": 52.416251,
                "longitude": 13.296752
            },
            {
                "latitude": 52.416041,
                "longitude": 13.29624
            },
            {
                "latitude": 52.415886,
                "longitude": 13.295865
            },
            {
                "latitude": 52.415757,
                "longitude": 13.295546
            },
            {
                "latitude": 52.415659,
                "longitude": 13.295352
            },
            {
                "latitude": 52.415559,
                "longitude": 13.295161
            },
            {
                "latitude": 52.415124,
                "longitude": 13.294319
            },
            {
                "latitude": 52.414685,
                "longitude": 13.293468
            },
            {
                "latitude": 52.414433,
                "longitude": 13.292997
            },
            {
                "latitude": 52.413539,
                "longitude": 13.291381
            },
            {
                "latitude": 52.412985,
                "longitude": 13.290376
            },
            {
                "latitude": 52.41282,
                "longitude": 13.290173
            },
            {
                "latitude": 52.407362,
                "longitude": 13.280349
            },
            {
                "latitude": 52.40714,
                "longitude": 13.279883
            },
            {
                "latitude": 52.406656,
                "longitude": 13.278841
            },
            {
                "latitude": 52.406185,
                "longitude": 13.277831
            },
            {
                "latitude": 52.40591,
                "longitude": 13.277251
            },
            {
                "latitude": 52.405538,
                "longitude": 13.276496
            },
            {
                "latitude": 52.405196,
                "longitude": 13.275822
            },
            {
                "latitude": 52.404959,
                "longitude": 13.274821
            },
            {
                "latitude": 52.40479,
                "longitude": 13.274207
            },
            {
                "latitude": 52.404691,
                "longitude": 13.273712
            },
            {
                "latitude": 52.404481,
                "longitude": 13.272667
            },
            {
                "latitude": 52.404317,
                "longitude": 13.271998
            },
            {
                "latitude": 52.404216,
                "longitude": 13.270916
            },
            {
                "latitude": 52.404189,
                "longitude": 13.27006
            },
            {
                "latitude": 52.404231,
                "longitude": 13.269266
            },
            {
                "latitude": 52.404234,
                "longitude": 13.269012
            },
            {
                "latitude": 52.404238,
                "longitude": 13.268497
            },
            {
                "latitude": 52.40429,
                "longitude": 13.26731
            },
            {
                "latitude": 52.404281,
                "longitude": 13.266966
            },
            {
                "latitude": 52.404439,
                "longitude": 13.265935
            },
            {
                "latitude": 52.4047,
                "longitude": 13.264678
            },
            {
                "latitude": 52.404846,
                "longitude": 13.26409
            },
            {
                "latitude": 52.404993,
                "longitude": 13.263596
            },
            {
                "latitude": 52.405483,
                "longitude": 13.262343
            },
            {
                "latitude": 52.405853,
                "longitude": 13.26138
            },
            {
                "latitude": 52.405996,
                "longitude": 13.260881
            },
            {
                "latitude": 52.406136,
                "longitude": 13.26027
            },
            {
                "latitude": 52.406234,
                "longitude": 13.259707
            },
            {
                "latitude": 52.406292,
                "longitude": 13.25934
            },
            {
                "latitude": 52.406334,
                "longitude": 13.258987
            },
            {
                "latitude": 52.406395,
                "longitude": 13.258073
            },
            {
                "latitude": 52.4064,
                "longitude": 13.257126
            },
            {
                "latitude": 52.406324,
                "longitude": 13.255861
            },
            {
                "latitude": 52.4063,
                "longitude": 13.255557
            },
            {
                "latitude": 52.406217,
                "longitude": 13.254521
            },
            {
                "latitude": 52.406121,
                "longitude": 13.253823
            },
            {
                "latitude": 52.406037,
                "longitude": 13.253317
            },
            {
                "latitude": 52.40585,
                "longitude": 13.252442
            },
            {
                "latitude": 52.405785,
                "longitude": 13.252153
            },
            {
                "latitude": 52.405648,
                "longitude": 13.251649
            },
            {
                "latitude": 52.405468,
                "longitude": 13.25109
            },
            {
                "latitude": 52.405315,
                "longitude": 13.25067
            },
            {
                "latitude": 52.404979,
                "longitude": 13.24978
            },
            {
                "latitude": 52.405362,
                "longitude": 13.249683
            },
            {
                "latitude": 52.40644,
                "longitude": 13.24947
            },
            {
                "latitude": 52.406558,
                "longitude": 13.249449
            },
            {
                "latitude": 52.406638,
                "longitude": 13.249415
            },
            {
                "latitude": 52.406981,
                "longitude": 13.249355
            },
            {
                "latitude": 52.407437,
                "longitude": 13.249272
            },
            {
                "latitude": 52.407527,
                "longitude": 13.249249
            },
            {
                "latitude": 52.4079,
                "longitude": 13.249149
            },
            {
                "latitude": 52.408408,
                "longitude": 13.248737
            },
            {
                "latitude": 52.40883,
                "longitude": 13.248969
            },
            {
                "latitude": 52.409014,
                "longitude": 13.248982
            },
            {
                "latitude": 52.410223,
                "longitude": 13.249011
            },
            {
                "latitude": 52.411438,
                "longitude": 13.249033
            },
            {
                "latitude": 52.41176,
                "longitude": 13.249033
            },
            {
                "latitude": 52.413941,
                "longitude": 13.248506
            },
            {
                "latitude": 52.413959,
                "longitude": 13.248481
            },
            {
                "latitude": 52.414274,
                "longitude": 13.248415
            },
            {
                "latitude": 52.414569,
                "longitude": 13.248325
            },
            {
                "latitude": 52.414864,
                "longitude": 13.248219
            },
            {
                "latitude": 52.415355,
                "longitude": 13.248044
            },
            {
                "latitude": 52.415662,
                "longitude": 13.24795
            },
            {
                "latitude": 52.415794,
                "longitude": 13.247985
            },
            {
                "latitude": 52.416619,
                "longitude": 13.247713
            },
            {
                "latitude": 52.417245,
                "longitude": 13.24752
            },
            {
                "latitude": 52.41729,
                "longitude": 13.247469
            },
            {
                "latitude": 52.417309,
                "longitude": 13.247447
            },
            {
                "latitude": 52.417479,
                "longitude": 13.247411
            },
            {
                "latitude": 52.418199,
                "longitude": 13.247276
            },
            {
                "latitude": 52.418897,
                "longitude": 13.247144
            },
            {
                "latitude": 52.419447,
                "longitude": 13.246859
            },
            {
                "latitude": 52.41972,
                "longitude": 13.246716
            },
            {
                "latitude": 52.419992,
                "longitude": 13.246573
            },
            {
                "latitude": 52.42038,
                "longitude": 13.246366
            },
            {
                "latitude": 52.420575,
                "longitude": 13.246265
            },
            {
                "latitude": 52.420775,
                "longitude": 13.246163
            },
            {
                "latitude": 52.421175,
                "longitude": 13.245951
            },
            {
                "latitude": 52.421109,
                "longitude": 13.244975
            },
            {
                "latitude": 52.421063,
                "longitude": 13.244031
            },
            {
                "latitude": 52.420984,
                "longitude": 13.2423
            },
            {
                "latitude": 52.420942,
                "longitude": 13.241424
            },
            {
                "latitude": 52.420904,
                "longitude": 13.240545
            },
            {
                "latitude": 52.42085,
                "longitude": 13.239241
            },
            {
                "latitude": 52.420805,
                "longitude": 13.237934
            },
            {
                "latitude": 52.420795,
                "longitude": 13.237621
            },
            {
                "latitude": 52.420829,
                "longitude": 13.236736
            },
            {
                "latitude": 52.420871,
                "longitude": 13.235638
            },
            {
                "latitude": 52.420786,
                "longitude": 13.235231
            },
            {
                "latitude": 52.42066,
                "longitude": 13.234568
            },
            {
                "latitude": 52.420573,
                "longitude": 13.234115
            },
            {
                "latitude": 52.420517,
                "longitude": 13.233816
            },
            {
                "latitude": 52.420343,
                "longitude": 13.233143
            },
            {
                "latitude": 52.420379,
                "longitude": 13.231953
            },
            {
                "latitude": 52.420442,
                "longitude": 13.23085
            },
            {
                "latitude": 52.420496,
                "longitude": 13.229749
            },
            {
                "latitude": 52.420521,
                "longitude": 13.229247
            },
            {
                "latitude": 52.420548,
                "longitude": 13.228903
            },
            {
                "latitude": 52.420597,
                "longitude": 13.228435
            },
            {
                "latitude": 52.42066,
                "longitude": 13.227861
            },
            {
                "latitude": 52.420733,
                "longitude": 13.227208
            },
            {
                "latitude": 52.420828,
                "longitude": 13.226475
            },
            {
                "latitude": 52.420839,
                "longitude": 13.226048
            },
            {
                "latitude": 52.420838,
                "longitude": 13.225695
            },
            {
                "latitude": 52.420837,
                "longitude": 13.225263
            },
            {
                "latitude": 52.420918,
                "longitude": 13.225262
            },
            {
                "latitude": 52.421078,
                "longitude": 13.225059
            },
            {
                "latitude": 52.420905,
                "longitude": 13.224478
            },
            {
                "latitude": 52.420667,
                "longitude": 13.22366
            },
            {
                "latitude": 52.420767,
                "longitude": 13.223592
            },
            {
                "latitude": 52.420445,
                "longitude": 13.222497
            },
            {
                "latitude": 52.42012,
                "longitude": 13.22141
            },
            {
                "latitude": 52.42003,
                "longitude": 13.220988
            },
            {
                "latitude": 52.419984,
                "longitude": 13.22078
            },
            {
                "latitude": 52.419896,
                "longitude": 13.220411
            },
            {
                "latitude": 52.419751,
                "longitude": 13.219797
            },
            {
                "latitude": 52.419631,
                "longitude": 13.219285
            },
            {
                "latitude": 52.419521,
                "longitude": 13.218874
            },
            {
                "latitude": 52.419389,
                "longitude": 13.218367
            },
            {
                "latitude": 52.41935,
                "longitude": 13.21822
            },
            {
                "latitude": 52.419306,
                "longitude": 13.218049
            },
            {
                "latitude": 52.419168,
                "longitude": 13.217094
            },
            {
                "latitude": 52.418828,
                "longitude": 13.21638
            },
            {
                "latitude": 52.418661,
                "longitude": 13.215919
            },
            {
                "latitude": 52.418497,
                "longitude": 13.215456
            },
            {
                "latitude": 52.418296,
                "longitude": 13.214882
            },
            {
                "latitude": 52.418055,
                "longitude": 13.214272
            },
            {
                "latitude": 52.417951,
                "longitude": 13.21392
            },
            {
                "latitude": 52.417842,
                "longitude": 13.21355
            },
            {
                "latitude": 52.417777,
                "longitude": 13.213041
            },
            {
                "latitude": 52.417652,
                "longitude": 13.212696
            },
            {
                "latitude": 52.417402,
                "longitude": 13.212013
            },
            {
                "latitude": 52.417283,
                "longitude": 13.211607
            },
            {
                "latitude": 52.417118,
                "longitude": 13.211024
            },
            {
                "latitude": 52.416797,
                "longitude": 13.209709
            },
            {
                "latitude": 52.416351,
                "longitude": 13.207388
            },
            {
                "latitude": 52.416178,
                "longitude": 13.206477
            },
            {
                "latitude": 52.416063,
                "longitude": 13.205831
            },
            {
                "latitude": 52.415834,
                "longitude": 13.204528
            },
            {
                "latitude": 52.415666,
                "longitude": 13.202751
            },
            {
                "latitude": 52.415609,
                "longitude": 13.202319
            },
            {
                "latitude": 52.415524,
                "longitude": 13.201217
            },
            {
                "latitude": 52.415517,
                "longitude": 13.200327
            },
            {
                "latitude": 52.415409,
                "longitude": 13.199445
            },
            {
                "latitude": 52.415425,
                "longitude": 13.199158
            },
            {
                "latitude": 52.415517,
                "longitude": 13.197585
            },
            {
                "latitude": 52.415538,
                "longitude": 13.197244
            },
            {
                "latitude": 52.415346,
                "longitude": 13.196663
            },
            {
                "latitude": 52.415315,
                "longitude": 13.19667
            },
            {
                "latitude": 52.414832,
                "longitude": 13.195219
            },
            {
                "latitude": 52.413875,
                "longitude": 13.192301
            },
            {
                "latitude": 52.412954,
                "longitude": 13.18957
            },
            {
                "latitude": 52.412267,
                "longitude": 13.187522
            },
            {
                "latitude": 52.411503,
                "longitude": 13.185233
            },
            {
                "latitude": 52.411225,
                "longitude": 13.184394
            },
            {
                "latitude": 52.410945,
                "longitude": 13.183559
            },
            {
                "latitude": 52.410356,
                "longitude": 13.181793
            },
            {
                "latitude": 52.410061,
                "longitude": 13.180896
            },
            {
                "latitude": 52.40975,
                "longitude": 13.179968
            },
            {
                "latitude": 52.409258,
                "longitude": 13.178492
            },
            {
                "latitude": 52.408453,
                "longitude": 13.176091
            },
            {
                "latitude": 52.407996,
                "longitude": 13.174735
            },
            {
                "latitude": 52.407658,
                "longitude": 13.173725
            },
            {
                "latitude": 52.407202,
                "longitude": 13.172359
            },
            {
                "latitude": 52.405778,
                "longitude": 13.168042
            },
            {
                "latitude": 52.404309,
                "longitude": 13.16371
            },
            {
                "latitude": 52.402863,
                "longitude": 13.159354
            },
            {
                "latitude": 52.402813,
                "longitude": 13.159364
            },
            {
                "latitude": 52.402774,
                "longitude": 13.159241
            },
            {
                "latitude": 52.401386,
                "longitude": 13.159302
            },
            {
                "latitude": 52.400411,
                "longitude": 13.15932
            },
            {
                "latitude": 52.399914,
                "longitude": 13.159391
            },
            {
                "latitude": 52.399622,
                "longitude": 13.159262
            },
            {
                "latitude": 52.399541,
                "longitude": 13.159223
            },
            {
                "latitude": 52.398895,
                "longitude": 13.158772
            },
            {
                "latitude": 52.398255,
                "longitude": 13.15843
            },
            {
                "latitude": 52.398001,
                "longitude": 13.158257
            },
            {
                "latitude": 52.397805,
                "longitude": 13.158118
            },
            {
                "latitude": 52.397555,
                "longitude": 13.157947
            },
            {
                "latitude": 52.397227,
                "longitude": 13.157785
            },
            {
                "latitude": 52.396898,
                "longitude": 13.157918
            },
            {
                "latitude": 52.396356,
                "longitude": 13.157796
            },
            {
                "latitude": 52.396635,
                "longitude": 13.16132
            },
            {
                "latitude": 52.396673,
                "longitude": 13.161684
            },
            {
                "latitude": 52.396987,
                "longitude": 13.164855
            },
            {
                "latitude": 52.397131,
                "longitude": 13.166475
            },
            {
                "latitude": 52.397196,
                "longitude": 13.167171
            },
            {
                "latitude": 52.397291,
                "longitude": 13.168096
            },
            {
                "latitude": 52.397359,
                "longitude": 13.168733
            },
            {
                "latitude": 52.397448,
                "longitude": 13.16932
            },
            {
                "latitude": 52.397617,
                "longitude": 13.170152
            },
            {
                "latitude": 52.397743,
                "longitude": 13.170824
            },
            {
                "latitude": 52.397828,
                "longitude": 13.171166
            },
            {
                "latitude": 52.397628,
                "longitude": 13.171277
            },
            {
                "latitude": 52.397578,
                "longitude": 13.171312
            },
            {
                "latitude": 52.396617,
                "longitude": 13.171531
            },
            {
                "latitude": 52.395643,
                "longitude": 13.171763
            },
            {
                "latitude": 52.394629,
                "longitude": 13.169337
            },
            {
                "latitude": 52.394395,
                "longitude": 13.168769
            },
            {
                "latitude": 52.394393,
                "longitude": 13.168203
            },
            {
                "latitude": 52.394393,
                "longitude": 13.168132
            },
            {
                "latitude": 52.39439,
                "longitude": 13.167933
            },
            {
                "latitude": 52.394337,
                "longitude": 13.166854
            },
            {
                "latitude": 52.394291,
                "longitude": 13.165928
            },
            {
                "latitude": 52.394282,
                "longitude": 13.165755
            },
            {
                "latitude": 52.394226,
                "longitude": 13.164617
            },
            {
                "latitude": 52.394224,
                "longitude": 13.164566
            },
            {
                "latitude": 52.394221,
                "longitude": 13.164522
            },
            {
                "latitude": 52.394216,
                "longitude": 13.164411
            },
            {
                "latitude": 52.394212,
                "longitude": 13.164328
            },
            {
                "latitude": 52.394167,
                "longitude": 13.163443
            },
            {
                "latitude": 52.394106,
                "longitude": 13.162282
            },
            {
                "latitude": 52.394061,
                "longitude": 13.161366
            },
            {
                "latitude": 52.393994,
                "longitude": 13.159997
            },
            {
                "latitude": 52.393971,
                "longitude": 13.159533
            },
            {
                "latitude": 52.393939,
                "longitude": 13.158869
            },
            {
                "latitude": 52.394135,
                "longitude": 13.157662
            },
            {
                "latitude": 52.394276,
                "longitude": 13.156796
            },
            {
                "latitude": 52.394467,
                "longitude": 13.155606
            },
            {
                "latitude": 52.394618,
                "longitude": 13.154669
            },
            {
                "latitude": 52.394652,
                "longitude": 13.154458
            },
            {
                "latitude": 52.39484,
                "longitude": 13.153291
            },
            {
                "latitude": 52.394925,
                "longitude": 13.152196
            },
            {
                "latitude": 52.395006,
                "longitude": 13.151104
            },
            {
                "latitude": 52.39501,
                "longitude": 13.151044
            },
            {
                "latitude": 52.395089,
                "longitude": 13.150021
            },
            {
                "latitude": 52.395187,
                "longitude": 13.149016
            },
            {
                "latitude": 52.395195,
                "longitude": 13.148933
            },
            {
                "latitude": 52.395295,
                "longitude": 13.147889
            },
            {
                "latitude": 52.3954,
                "longitude": 13.146805
            },
            {
                "latitude": 52.395422,
                "longitude": 13.146579
            },
            {
                "latitude": 52.39548,
                "longitude": 13.145976
            },
            {
                "latitude": 52.395496,
                "longitude": 13.145769
            },
            {
                "latitude": 52.395503,
                "longitude": 13.145739
            },
            {
                "latitude": 52.395827,
                "longitude": 13.144786
            },
            {
                "latitude": 52.396139,
                "longitude": 13.143859
            },
            {
                "latitude": 52.396254,
                "longitude": 13.143703
            },
            {
                "latitude": 52.396395,
                "longitude": 13.143512
            },
            {
                "latitude": 52.396497,
                "longitude": 13.143373
            },
            {
                "latitude": 52.396673,
                "longitude": 13.143134
            },
            {
                "latitude": 52.396726,
                "longitude": 13.143279
            },
            {
                "latitude": 52.39685,
                "longitude": 13.143262
            },
            {
                "latitude": 52.397123,
                "longitude": 13.14322
            },
            {
                "latitude": 52.397247,
                "longitude": 13.143203
            },
            {
                "latitude": 52.397167,
                "longitude": 13.142849
            },
            {
                "latitude": 52.397161,
                "longitude": 13.142822
            },
            {
                "latitude": 52.397103,
                "longitude": 13.142564
            },
            {
                "latitude": 52.397068,
                "longitude": 13.142421
            },
            {
                "latitude": 52.396961,
                "longitude": 13.141987
            },
            {
                "latitude": 52.3971,
                "longitude": 13.141819
            },
            {
                "latitude": 52.39695,
                "longitude": 13.141525
            },
            {
                "latitude": 52.396806,
                "longitude": 13.141242
            },
            {
                "latitude": 52.396731,
                "longitude": 13.141094
            },
            {
                "latitude": 52.396675,
                "longitude": 13.140989
            },
            {
                "latitude": 52.396661,
                "longitude": 13.140963
            },
            {
                "latitude": 52.396513,
                "longitude": 13.140686
            },
            {
                "latitude": 52.396374,
                "longitude": 13.140426
            },
            {
                "latitude": 52.396239,
                "longitude": 13.140086
            },
            {
                "latitude": 52.395553,
                "longitude": 13.138393
            },
            {
                "latitude": 52.39545,
                "longitude": 13.138199
            },
            {
                "latitude": 52.395218,
                "longitude": 13.137763
            },
            {
                "latitude": 52.394834,
                "longitude": 13.13704
            },
            {
                "latitude": 52.394627,
                "longitude": 13.136651
            },
            {
                "latitude": 52.394507,
                "longitude": 13.136425
            },
            {
                "latitude": 52.393563,
                "longitude": 13.134708
            },
            {
                "latitude": 52.393175,
                "longitude": 13.134085
            },
            {
                "latitude": 52.392504,
                "longitude": 13.133137
            },
            {
                "latitude": 52.391758,
                "longitude": 13.132078
            },
            {
                "latitude": 52.390366,
                "longitude": 13.130374
            },
            {
                "latitude": 52.390162,
                "longitude": 13.130696
            },
            {
                "latitude": 52.390126,
                "longitude": 13.130753
            },
            {
                "latitude": 52.39009,
                "longitude": 13.130809
            },
            {
                "latitude": 52.389963,
                "longitude": 13.131008
            },
            {
                "latitude": 52.389745,
                "longitude": 13.131352
            },
            {
                "latitude": 52.389676,
                "longitude": 13.131459
            },
            {
                "latitude": 52.389575,
                "longitude": 13.131617
            },
            {
                "latitude": 52.389432,
                "longitude": 13.131843
            },
            {
                "latitude": 52.389398,
                "longitude": 13.131896
            },
            {
                "latitude": 52.38931,
                "longitude": 13.132021
            },
            {
                "latitude": 52.38919,
                "longitude": 13.132195
            },
            {
                "latitude": 52.389072,
                "longitude": 13.132367
            },
            {
                "latitude": 52.389039,
                "longitude": 13.132411
            },
            {
                "latitude": 52.38893,
                "longitude": 13.132569
            },
            {
                "latitude": 52.388844,
                "longitude": 13.132709
            },
            {
                "latitude": 52.388743,
                "longitude": 13.132874
            },
            {
                "latitude": 52.388723,
                "longitude": 13.132964
            },
            {
                "latitude": 52.388649,
                "longitude": 13.133299
            },
            {
                "latitude": 52.388747,
                "longitude": 13.133744
            },
            {
                "latitude": 52.388736,
                "longitude": 13.133979
            },
            {
                "latitude": 52.388099,
                "longitude": 13.133622
            },
            {
                "latitude": 52.387693,
                "longitude": 13.133394
            },
            {
                "latitude": 52.387601,
                "longitude": 13.133342
            },
            {
                "latitude": 52.387508,
                "longitude": 13.13329
            },
            {
                "latitude": 52.387305,
                "longitude": 13.133181
            },
            {
                "latitude": 52.387351,
                "longitude": 13.132925
            },
            {
                "latitude": 52.38739,
                "longitude": 13.13271
            },
            {
                "latitude": 52.38743,
                "longitude": 13.132489
            },
            {
                "latitude": 52.387517,
                "longitude": 13.131986
            },
            {
                "latitude": 52.387505,
                "longitude": 13.131718
            },
            {
                "latitude": 52.387497,
                "longitude": 13.131541
            },
            {
                "latitude": 52.387469,
                "longitude": 13.131444
            },
            {
                "latitude": 52.387225,
                "longitude": 13.131305
            },
            {
                "latitude": 52.387251,
                "longitude": 13.131083
            },
            {
                "latitude": 52.387279,
                "longitude": 13.131013
            },
            {
                "latitude": 52.387311,
                "longitude": 13.130929
            },
            {
                "latitude": 52.387376,
                "longitude": 13.130756
            },
            {
                "latitude": 52.387458,
                "longitude": 13.130612
            },
            {
                "latitude": 52.387659,
                "longitude": 13.130241
            },
            {
                "latitude": 52.387769,
                "longitude": 13.130041
            },
            {
                "latitude": 52.387874,
                "longitude": 13.129848
            },
            {
                "latitude": 52.388064,
                "longitude": 13.129504
            },
            {
                "latitude": 52.388187,
                "longitude": 13.129277
            },
            {
                "latitude": 52.388268,
                "longitude": 13.129133
            },
            {
                "latitude": 52.38851,
                "longitude": 13.128689
            },
            {
                "latitude": 52.388721,
                "longitude": 13.128307
            },
            {
                "latitude": 52.38878,
                "longitude": 13.128201
            },
            {
                "latitude": 52.388834,
                "longitude": 13.128103
            },
            {
                "latitude": 52.389091,
                "longitude": 13.127638
            },
            {
                "latitude": 52.389316,
                "longitude": 13.127232
            },
            {
                "latitude": 52.389584,
                "longitude": 13.126732
            },
            {
                "latitude": 52.391608,
                "longitude": 13.127292
            },
            {
                "latitude": 52.391655,
                "longitude": 13.129374
            },
            {
                "latitude": 52.391725,
                "longitude": 13.129383
            },
            {
                "latitude": 52.391753,
                "longitude": 13.130745
            },
            {
                "latitude": 52.391756,
                "longitude": 13.130923
            },
            {
                "latitude": 52.391809,
                "longitude": 13.131102
            },
            {
                "latitude": 52.391836,
                "longitude": 13.131191
            },
            {
                "latitude": 52.391836,
                "longitude": 13.131198
            },
            {
                "latitude": 52.391811,
                "longitude": 13.1312
            },
            {
                "latitude": 52.39179,
                "longitude": 13.131202
            },
            {
                "latitude": 52.39179,
                "longitude": 13.131216
            },
            {
                "latitude": 52.391787,
                "longitude": 13.131223
            },
            {
                "latitude": 52.391721,
                "longitude": 13.131145
            },
            {
                "latitude": 52.39172,
                "longitude": 13.131137
            },
            {
                "latitude": 52.391696,
                "longitude": 13.131108
            },
            {
                "latitude": 52.391633,
                "longitude": 13.131034
            },
            {
                "latitude": 52.391686,
                "longitude": 13.130861
            },
            {
                "latitude": 52.390696,
                "longitude": 13.129852
            },
            {
                "latitude": 52.390497,
                "longitude": 13.130167
            },
            {
                "latitude": 52.391731,
                "longitude": 13.131533
            },
            {
                "latitude": 52.39168,
                "longitude": 13.13133
            },
            {
                "latitude": 52.39168,
                "longitude": 13.131323
            },
            {
                "latitude": 52.391701,
                "longitude": 13.13132
            },
            {
                "latitude": 52.391726,
                "longitude": 13.131318
            },
            {
                "latitude": 52.391724,
                "longitude": 13.131308
            },
            {
                "latitude": 52.391728,
                "longitude": 13.1313
            },
            {
                "latitude": 52.391794,
                "longitude": 13.131378
            },
            {
                "latitude": 52.391795,
                "longitude": 13.131388
            },
            {
                "latitude": 52.391817,
                "longitude": 13.13141
            },
            {
                "latitude": 52.391882,
                "longitude": 13.131491
            },
            {
                "latitude": 52.391879,
                "longitude": 13.131498
            },
            {
                "latitude": 52.39182,
                "longitude": 13.131544
            },
            {
                "latitude": 52.391793,
                "longitude": 13.131569
            },
            {
                "latitude": 52.391799,
                "longitude": 13.131746
            },
            {
                "latitude": 52.391824,
                "longitude": 13.131781
            },
            {
                "latitude": 52.392621,
                "longitude": 13.132914
            },
            {
                "latitude": 52.393302,
                "longitude": 13.133878
            },
            {
                "latitude": 52.393687,
                "longitude": 13.134493
            },
            {
                "latitude": 52.394646,
                "longitude": 13.136242
            },
            {
                "latitude": 52.394858,
                "longitude": 13.136641
            },
            {
                "latitude": 52.395083,
                "longitude": 13.137064
            },
            {
                "latitude": 52.395338,
                "longitude": 13.137543
            },
            {
                "latitude": 52.395703,
                "longitude": 13.138229
            },
            {
                "latitude": 52.395992,
                "longitude": 13.13895
            },
            {
                "latitude": 52.395979,
                "longitude": 13.138368
            },
            {
                "latitude": 52.3961,
                "longitude": 13.138587
            },
            {
                "latitude": 52.396109,
                "longitude": 13.138378
            },
            {
                "latitude": 52.396115,
                "longitude": 13.138262
            },
            {
                "latitude": 52.396115,
                "longitude": 13.13815
            },
            {
                "latitude": 52.396119,
                "longitude": 13.138043
            },
            {
                "latitude": 52.39612,
                "longitude": 13.137993
            },
            {
                "latitude": 52.396134,
                "longitude": 13.137794
            },
            {
                "latitude": 52.396019,
                "longitude": 13.137499
            },
            {
                "latitude": 52.396025,
                "longitude": 13.13726
            },
            {
                "latitude": 52.396147,
                "longitude": 13.137438
            },
            {
                "latitude": 52.396168,
                "longitude": 13.137148
            },
            {
                "latitude": 52.396169,
                "longitude": 13.137133
            },
            {
                "latitude": 52.396175,
                "longitude": 13.137039
            },
            {
                "latitude": 52.396178,
                "longitude": 13.136998
            },
            {
                "latitude": 52.396177,
                "longitude": 13.136807
            },
            {
                "latitude": 52.396177,
                "longitude": 13.136423
            },
            {
                "latitude": 52.396177,
                "longitude": 13.136013
            },
            {
                "latitude": 52.396176,
                "longitude": 13.135798
            },
            {
                "latitude": 52.396175,
                "longitude": 13.135712
            },
            {
                "latitude": 52.396236,
                "longitude": 13.135679
            },
            {
                "latitude": 52.396371,
                "longitude": 13.135613
            },
            {
                "latitude": 52.396424,
                "longitude": 13.135588
            },
            {
                "latitude": 52.39671,
                "longitude": 13.135452
            },
            {
                "latitude": 52.396902,
                "longitude": 13.135358
            },
            {
                "latitude": 52.397375,
                "longitude": 13.135127
            },
            {
                "latitude": 52.397449,
                "longitude": 13.135716
            },
            {
                "latitude": 52.397489,
                "longitude": 13.136028
            },
            {
                "latitude": 52.397504,
                "longitude": 13.136143
            },
            {
                "latitude": 52.39753,
                "longitude": 13.136411
            },
            {
                "latitude": 52.397537,
                "longitude": 13.136474
            },
            {
                "latitude": 52.397548,
                "longitude": 13.136583
            },
            {
                "latitude": 52.397562,
                "longitude": 13.136732
            },
            {
                "latitude": 52.397583,
                "longitude": 13.136937
            },
            {
                "latitude": 52.397589,
                "longitude": 13.136998
            },
            {
                "latitude": 52.397605,
                "longitude": 13.137166
            },
            {
                "latitude": 52.397613,
                "longitude": 13.137258
            },
            {
                "latitude": 52.397619,
                "longitude": 13.137335
            },
            {
                "latitude": 52.397638,
                "longitude": 13.137533
            },
            {
                "latitude": 52.39765,
                "longitude": 13.137672
            },
            {
                "latitude": 52.397683,
                "longitude": 13.138044
            },
            {
                "latitude": 52.397807,
                "longitude": 13.138086
            },
            {
                "latitude": 52.397856,
                "longitude": 13.138103
            },
            {
                "latitude": 52.398132,
                "longitude": 13.136637
            },
            {
                "latitude": 52.398195,
                "longitude": 13.136409
            },
            {
                "latitude": 52.398401,
                "longitude": 13.135665
            },
            {
                "latitude": 52.398468,
                "longitude": 13.135426
            },
            {
                "latitude": 52.398529,
                "longitude": 13.135202
            },
            {
                "latitude": 52.398575,
                "longitude": 13.135036
            },
            {
                "latitude": 52.398596,
                "longitude": 13.134956
            },
            {
                "latitude": 52.398649,
                "longitude": 13.134856
            },
            {
                "latitude": 52.399367,
                "longitude": 13.133509
            },
            {
                "latitude": 52.398663,
                "longitude": 13.132523
            },
            {
                "latitude": 52.396945,
                "longitude": 13.128463
            },
            {
                "latitude": 52.39664,
                "longitude": 13.127424
            },
            {
                "latitude": 52.396571,
                "longitude": 13.126923
            },
            {
                "latitude": 52.396662,
                "longitude": 13.125661
            },
            {
                "latitude": 52.396869,
                "longitude": 13.124781
            },
            {
                "latitude": 52.397275,
                "longitude": 13.124206
            },
            {
                "latitude": 52.397879,
                "longitude": 13.12316
            },
            {
                "latitude": 52.398546,
                "longitude": 13.122003
            },
            {
                "latitude": 52.399849,
                "longitude": 13.120232
            },
            {
                "latitude": 52.401281,
                "longitude": 13.118464
            },
            {
                "latitude": 52.402119,
                "longitude": 13.11775
            },
            {
                "latitude": 52.402323,
                "longitude": 13.116337
            },
            {
                "latitude": 52.403986,
                "longitude": 13.111819
            },
            {
                "latitude": 52.40451,
                "longitude": 13.111204
            },
            {
                "latitude": 52.405298,
                "longitude": 13.111103
            },
            {
                "latitude": 52.406536,
                "longitude": 13.109694
            },
            {
                "latitude": 52.407256,
                "longitude": 13.108325
            },
            {
                "latitude": 52.40786,
                "longitude": 13.109202
            },
            {
                "latitude": 52.407931,
                "longitude": 13.109307
            },
            {
                "latitude": 52.408048,
                "longitude": 13.10945
            },
            {
                "latitude": 52.408161,
                "longitude": 13.10926
            },
            {
                "latitude": 52.408179,
                "longitude": 13.109267
            },
            {
                "latitude": 52.408476,
                "longitude": 13.10861
            },
            {
                "latitude": 52.408664,
                "longitude": 13.106794
            },
            {
                "latitude": 52.40869,
                "longitude": 13.106383
            },
            {
                "latitude": 52.408742,
                "longitude": 13.106416
            },
            {
                "latitude": 52.408776,
                "longitude": 13.10644
            },
            {
                "latitude": 52.408774,
                "longitude": 13.106463
            },
            {
                "latitude": 52.408768,
                "longitude": 13.106554
            },
            {
                "latitude": 52.408996,
                "longitude": 13.106655
            },
            {
                "latitude": 52.409244,
                "longitude": 13.106766
            },
            {
                "latitude": 52.409486,
                "longitude": 13.106933
            },
            {
                "latitude": 52.409243,
                "longitude": 13.108506
            },
            {
                "latitude": 52.409443,
                "longitude": 13.110631
            },
            {
                "latitude": 52.40949,
                "longitude": 13.110616
            },
            {
                "latitude": 52.409567,
                "longitude": 13.110592
            },
            {
                "latitude": 52.409574,
                "longitude": 13.110666
            },
            {
                "latitude": 52.409751,
                "longitude": 13.11061
            },
            {
                "latitude": 52.409928,
                "longitude": 13.110556
            },
            {
                "latitude": 52.410122,
                "longitude": 13.110496
            },
            {
                "latitude": 52.410352,
                "longitude": 13.110425
            },
            {
                "latitude": 52.410448,
                "longitude": 13.111451
            },
            {
                "latitude": 52.41048,
                "longitude": 13.111798
            },
            {
                "latitude": 52.410621,
                "longitude": 13.111754
            },
            {
                "latitude": 52.41079,
                "longitude": 13.111703
            },
            {
                "latitude": 52.410971,
                "longitude": 13.111647
            },
            {
                "latitude": 52.411153,
                "longitude": 13.111591
            },
            {
                "latitude": 52.411294,
                "longitude": 13.111548
            },
            {
                "latitude": 52.411413,
                "longitude": 13.111512
            },
            {
                "latitude": 52.411381,
                "longitude": 13.111164
            },
            {
                "latitude": 52.411353,
                "longitude": 13.110864
            },
            {
                "latitude": 52.411286,
                "longitude": 13.110137
            },
            {
                "latitude": 52.411403,
                "longitude": 13.110101
            },
            {
                "latitude": 52.411553,
                "longitude": 13.110054
            },
            {
                "latitude": 52.411703,
                "longitude": 13.110008
            },
            {
                "latitude": 52.411831,
                "longitude": 13.109968
            },
            {
                "latitude": 52.412034,
                "longitude": 13.109905
            },
            {
                "latitude": 52.412941,
                "longitude": 13.109624
            },
            {
                "latitude": 52.412978,
                "longitude": 13.109448
            },
            {
                "latitude": 52.41303,
                "longitude": 13.109201
            },
            {
                "latitude": 52.413037,
                "longitude": 13.10917
            },
            {
                "latitude": 52.413088,
                "longitude": 13.108927
            },
            {
                "latitude": 52.413144,
                "longitude": 13.10866
            },
            {
                "latitude": 52.413153,
                "longitude": 13.108616
            },
            {
                "latitude": 52.413183,
                "longitude": 13.108476
            },
            {
                "latitude": 52.41321,
                "longitude": 13.108349
            },
            {
                "latitude": 52.413263,
                "longitude": 13.108103
            },
            {
                "latitude": 52.413269,
                "longitude": 13.108076
            },
            {
                "latitude": 52.413327,
                "longitude": 13.107808
            },
            {
                "latitude": 52.413333,
                "longitude": 13.10778
            },
            {
                "latitude": 52.413297,
                "longitude": 13.107473
            },
            {
                "latitude": 52.413283,
                "longitude": 13.107356
            },
            {
                "latitude": 52.413314,
                "longitude": 13.107256
            },
            {
                "latitude": 52.413214,
                "longitude": 13.107143
            },
            {
                "latitude": 52.413181,
                "longitude": 13.107106
            },
            {
                "latitude": 52.413099,
                "longitude": 13.107124
            },
            {
                "latitude": 52.412826,
                "longitude": 13.107255
            },
            {
                "latitude": 52.412718,
                "longitude": 13.107305
            },
            {
                "latitude": 52.412634,
                "longitude": 13.107328
            },
            {
                "latitude": 52.412435,
                "longitude": 13.107362
            },
            {
                "latitude": 52.412294,
                "longitude": 13.107392
            },
            {
                "latitude": 52.412211,
                "longitude": 13.107406
            },
            {
                "latitude": 52.412127,
                "longitude": 13.107416
            },
            {
                "latitude": 52.412088,
                "longitude": 13.107418
            },
            {
                "latitude": 52.411798,
                "longitude": 13.107361
            },
            {
                "latitude": 52.411547,
                "longitude": 13.107302
            },
            {
                "latitude": 52.411393,
                "longitude": 13.107269
            },
            {
                "latitude": 52.411086,
                "longitude": 13.107203
            },
            {
                "latitude": 52.410818,
                "longitude": 13.10718
            },
            {
                "latitude": 52.410683,
                "longitude": 13.107155
            },
            {
                "latitude": 52.410551,
                "longitude": 13.107153
            },
            {
                "latitude": 52.410047,
                "longitude": 13.107146
            },
            {
                "latitude": 52.410015,
                "longitude": 13.107144
            },
            {
                "latitude": 52.409993,
                "longitude": 13.107141
            },
            {
                "latitude": 52.409961,
                "longitude": 13.107133
            },
            {
                "latitude": 52.409935,
                "longitude": 13.107124
            },
            {
                "latitude": 52.409903,
                "longitude": 13.107105
            },
            {
                "latitude": 52.40987,
                "longitude": 13.107082
            },
            {
                "latitude": 52.409815,
                "longitude": 13.107019
            },
            {
                "latitude": 52.409774,
                "longitude": 13.106967
            },
            {
                "latitude": 52.409714,
                "longitude": 13.106852
            },
            {
                "latitude": 52.409676,
                "longitude": 13.106769
            },
            {
                "latitude": 52.409606,
                "longitude": 13.106549
            },
            {
                "latitude": 52.409562,
                "longitude": 13.106187
            },
            {
                "latitude": 52.409549,
                "longitude": 13.105915
            },
            {
                "latitude": 52.409745,
                "longitude": 13.105469
            },
            {
                "latitude": 52.409898,
                "longitude": 13.105124
            },
            {
                "latitude": 52.409743,
                "longitude": 13.104626
            },
            {
                "latitude": 52.409793,
                "longitude": 13.104399
            },
            {
                "latitude": 52.409904,
                "longitude": 13.103895
            },
            {
                "latitude": 52.409976,
                "longitude": 13.103567
            },
            {
                "latitude": 52.410061,
                "longitude": 13.103179
            },
            {
                "latitude": 52.410539,
                "longitude": 13.101003
            },
            {
                "latitude": 52.410682,
                "longitude": 13.100971
            },
            {
                "latitude": 52.41098,
                "longitude": 13.101027
            },
            {
                "latitude": 52.411053,
                "longitude": 13.101046
            },
            {
                "latitude": 52.411274,
                "longitude": 13.101076
            },
            {
                "latitude": 52.411433,
                "longitude": 13.1011
            },
            {
                "latitude": 52.411577,
                "longitude": 13.101122
            },
            {
                "latitude": 52.411809,
                "longitude": 13.101069
            },
            {
                "latitude": 52.411886,
                "longitude": 13.101047
            },
            {
                "latitude": 52.412186,
                "longitude": 13.100976
            },
            {
                "latitude": 52.412719,
                "longitude": 13.100812
            },
            {
                "latitude": 52.41299,
                "longitude": 13.10073
            },
            {
                "latitude": 52.413019,
                "longitude": 13.100732
            },
            {
                "latitude": 52.413345,
                "longitude": 13.100752
            },
            {
                "latitude": 52.413733,
                "longitude": 13.100852
            },
            {
                "latitude": 52.413761,
                "longitude": 13.100859
            },
            {
                "latitude": 52.413795,
                "longitude": 13.100569
            },
            {
                "latitude": 52.413785,
                "longitude": 13.100312
            },
            {
                "latitude": 52.413729,
                "longitude": 13.099949
            },
            {
                "latitude": 52.413719,
                "longitude": 13.09986
            },
            {
                "latitude": 52.413629,
                "longitude": 13.099262
            },
            {
                "latitude": 52.413606,
                "longitude": 13.099111
            },
            {
                "latitude": 52.413443,
                "longitude": 13.098179
            },
            {
                "latitude": 52.413405,
                "longitude": 13.098051
            },
            {
                "latitude": 52.413386,
                "longitude": 13.097883
            },
            {
                "latitude": 52.413393,
                "longitude": 13.097856
            },
            {
                "latitude": 52.413202,
                "longitude": 13.096812
            },
            {
                "latitude": 52.413142,
                "longitude": 13.096619
            },
            {
                "latitude": 52.413089,
                "longitude": 13.09645
            },
            {
                "latitude": 52.412346,
                "longitude": 13.097113
            },
            {
                "latitude": 52.411782,
                "longitude": 13.097611
            },
            {
                "latitude": 52.411768,
                "longitude": 13.097558
            },
            {
                "latitude": 52.411754,
                "longitude": 13.097589
            },
            {
                "latitude": 52.411742,
                "longitude": 13.097592
            },
            {
                "latitude": 52.41172,
                "longitude": 13.097566
            },
            {
                "latitude": 52.411718,
                "longitude": 13.097545
            },
            {
                "latitude": 52.411705,
                "longitude": 13.097529
            },
            {
                "latitude": 52.411691,
                "longitude": 13.097561
            },
            {
                "latitude": 52.411655,
                "longitude": 13.097587
            },
            {
                "latitude": 52.411626,
                "longitude": 13.097653
            },
            {
                "latitude": 52.411623,
                "longitude": 13.097718
            },
            {
                "latitude": 52.41116,
                "longitude": 13.098765
            },
            {
                "latitude": 52.411119,
                "longitude": 13.098853
            },
            {
                "latitude": 52.411084,
                "longitude": 13.098899
            },
            {
                "latitude": 52.411045,
                "longitude": 13.098936
            },
            {
                "latitude": 52.411003,
                "longitude": 13.098962
            },
            {
                "latitude": 52.41096,
                "longitude": 13.098977
            },
            {
                "latitude": 52.410915,
                "longitude": 13.098983
            },
            {
                "latitude": 52.41087,
                "longitude": 13.09898
            },
            {
                "latitude": 52.410826,
                "longitude": 13.098967
            },
            {
                "latitude": 52.410784,
                "longitude": 13.098944
            },
            {
                "latitude": 52.410754,
                "longitude": 13.098922
            },
            {
                "latitude": 52.410725,
                "longitude": 13.098895
            },
            {
                "latitude": 52.410683,
                "longitude": 13.09885
            },
            {
                "latitude": 52.41061,
                "longitude": 13.098774
            },
            {
                "latitude": 52.410511,
                "longitude": 13.098671
            },
            {
                "latitude": 52.410514,
                "longitude": 13.098665
            },
            {
                "latitude": 52.410516,
                "longitude": 13.098659
            },
            {
                "latitude": 52.410518,
                "longitude": 13.098652
            },
            {
                "latitude": 52.410519,
                "longitude": 13.098645
            },
            {
                "latitude": 52.410519,
                "longitude": 13.098638
            },
            {
                "latitude": 52.410519,
                "longitude": 13.098631
            },
            {
                "latitude": 52.410518,
                "longitude": 13.098622
            },
            {
                "latitude": 52.410516,
                "longitude": 13.098614
            },
            {
                "latitude": 52.410513,
                "longitude": 13.098607
            },
            {
                "latitude": 52.41051,
                "longitude": 13.0986
            },
            {
                "latitude": 52.410506,
                "longitude": 13.098594
            },
            {
                "latitude": 52.410469,
                "longitude": 13.098557
            },
            {
                "latitude": 52.410464,
                "longitude": 13.098553
            },
            {
                "latitude": 52.410459,
                "longitude": 13.098551
            },
            {
                "latitude": 52.410454,
                "longitude": 13.09855
            },
            {
                "latitude": 52.410448,
                "longitude": 13.098551
            },
            {
                "latitude": 52.410443,
                "longitude": 13.098553
            },
            {
                "latitude": 52.410438,
                "longitude": 13.098557
            },
            {
                "latitude": 52.410434,
                "longitude": 13.098561
            },
            {
                "latitude": 52.41043,
                "longitude": 13.098567
            },
            {
                "latitude": 52.410427,
                "longitude": 13.098574
            },
            {
                "latitude": 52.410425,
                "longitude": 13.098582
            },
            {
                "latitude": 52.410389,
                "longitude": 13.098547
            },
            {
                "latitude": 52.41033,
                "longitude": 13.098702
            },
            {
                "latitude": 52.410261,
                "longitude": 13.098639
            },
            {
                "latitude": 52.410271,
                "longitude": 13.098613
            },
            {
                "latitude": 52.410105,
                "longitude": 13.098408
            },
            {
                "latitude": 52.410062,
                "longitude": 13.098333
            },
            {
                "latitude": 52.40994,
                "longitude": 13.097977
            },
            {
                "latitude": 52.40988,
                "longitude": 13.097982
            },
            {
                "latitude": 52.409419,
                "longitude": 13.097392
            },
            {
                "latitude": 52.410537,
                "longitude": 13.093412
            },
            {
                "latitude": 52.411116,
                "longitude": 13.092355
            },
            {
                "latitude": 52.411242,
                "longitude": 13.092124
            },
            {
                "latitude": 52.411401,
                "longitude": 13.091442
            },
            {
                "latitude": 52.41156,
                "longitude": 13.090764
            },
            {
                "latitude": 52.412214,
                "longitude": 13.090275
            },
            {
                "latitude": 52.412731,
                "longitude": 13.090188
            },
            {
                "latitude": 52.413386,
                "longitude": 13.09021
            },
            {
                "latitude": 52.413551,
                "longitude": 13.090209
            },
            {
                "latitude": 52.419633,
                "longitude": 13.088345
            }
        ],
        [
            {
                "latitude": 52.618993,
                "longitude": 13.503438
            },
            {
                "latitude": 52.619125,
                "longitude": 13.503603
            },
            {
                "latitude": 52.619212,
                "longitude": 13.503777
            },
            {
                "latitude": 52.619535,
                "longitude": 13.504671
            },
            {
                "latitude": 52.61989,
                "longitude": 13.505451
            },
            {
                "latitude": 52.619685,
                "longitude": 13.505436
            },
            {
                "latitude": 52.619094,
                "longitude": 13.503654
            },
            {
                "latitude": 52.618993,
                "longitude": 13.503438
            }
        ]
    ],
    "geoCityLocations": [
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073313",
                "descExternal": "",
                "desc": "Marienkirche"
            },
            "geoCodes": {
                "latitude": "52.520503",
                "longitude": "13.405878",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169275",
                "descExternal": "",
                "desc": "Block der Frauen"
            },
            "geoCodes": {
                "latitude": "52.521208",
                "longitude": "13.404933",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169269",
                "descExternal": "",
                "desc": "Neptunbrunnen"
            },
            "geoCodes": {
                "latitude": "52.519702",
                "longitude": "13.406538",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248634855574813",
                "descExternal": "",
                "desc": "Berlin Dungeon"
            },
            "geoCodes": {
                "latitude": "52.52137",
                "longitude": "13.403702",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073305",
                "descExternal": "",
                "desc": "DDR Museum"
            },
            "geoCodes": {
                "latitude": "52.519547",
                "longitude": "13.402508",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073351",
                "descExternal": "",
                "desc": "Red Town Hall"
            },
            "geoCodes": {
                "latitude": "52.518668",
                "longitude": "13.407944",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517402",
                "descExternal": "",
                "desc": "Designpanoptikum"
            },
            "geoCodes": {
                "latitude": "52.516873",
                "longitude": "13.406034",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6159077",
                "descExternal": "",
                "desc": "Hackescher Markt"
            },
            "geoCodes": {
                "latitude": "52.523111",
                "longitude": "13.402866",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169273",
                "descExternal": "",
                "desc": "Zille Museum"
            },
            "geoCodes": {
                "latitude": "52.516398",
                "longitude": "13.406029",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169274",
                "descExternal": "",
                "desc": "Neuer Marstall"
            },
            "geoCodes": {
                "latitude": "52.51652",
                "longitude": "13.403439",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073349",
                "descExternal": "",
                "desc": "Nikolaikirche"
            },
            "geoCodes": {
                "latitude": "52.516782",
                "longitude": "13.406976",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532516859",
                "descExternal": "",
                "desc": "Marx-Engels-Forum"
            },
            "geoCodes": {
                "latitude": "52.521965",
                "longitude": "13.408477",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169271",
                "descExternal": "",
                "desc": "Knoblauchhaus"
            },
            "geoCodes": {
                "latitude": "52.516375",
                "longitude": "13.407004",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073287",
                "descExternal": "",
                "desc": "Berlin Cathedral"
            },
            "geoCodes": {
                "latitude": "52.519107",
                "longitude": "13.400797",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073269",
                "descExternal": "",
                "desc": "Berlin TV Tower"
            },
            "geoCodes": {
                "latitude": "52.52068",
                "longitude": "13.4092",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517392",
                "descExternal": "",
                "desc": "Anne Frank Zentrum"
            },
            "geoCodes": {
                "latitude": "52.52425",
                "longitude": "13.402676",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517393",
                "descExternal": "",
                "desc": "Museum Blindenwerkstatt Otto Weidt"
            },
            "geoCodes": {
                "latitude": "52.524214",
                "longitude": "13.402527",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020699935294873600",
                "descExternal": "",
                "desc": "M-Bia"
            },
            "geoCodes": {
                "latitude": "52.522664",
                "longitude": "13.409103",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020697914265292800",
                "descExternal": "",
                "desc": "M-Bia (Club)"
            },
            "geoCodes": {
                "latitude": "52.522664",
                "longitude": "13.409103",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532516854",
                "descExternal": "",
                "desc": "Hanf Museum"
            },
            "geoCodes": {
                "latitude": "52.516325",
                "longitude": "13.408245",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532516357",
                "descExternal": "",
                "desc": "Asian Art Museum"
            },
            "geoCodes": {
                "latitude": "52.517037",
                "longitude": "13.40099",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020701646413770752",
                "descExternal": "",
                "desc": "Humboldt-Box"
            },
            "geoCodes": {
                "latitude": "52.51767",
                "longitude": "13.400483",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169252",
                "descExternal": "",
                "desc": "Staatsratsgebäude"
            },
            "geoCodes": {
                "latitude": "52.515894",
                "longitude": "13.401979",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "781074836854173696",
                "descExternal": "",
                "desc": "Humboldt Forum"
            },
            "geoCodes": {
                "latitude": "52.516894",
                "longitude": "13.400696",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073289",
                "descExternal": "",
                "desc": "Lustgarten"
            },
            "geoCodes": {
                "latitude": "52.518519",
                "longitude": "13.399726",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169254",
                "descExternal": "",
                "desc": "Haus Schwarzenberg"
            },
            "geoCodes": {
                "latitude": "52.52453",
                "longitude": "13.401823",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020701449214226432",
                "descExternal": "",
                "desc": "ESMT Berlin"
            },
            "geoCodes": {
                "latitude": "52.515707",
                "longitude": "13.401464",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020698682299113472",
                "descExternal": "",
                "desc": "Eschschloraque Rümschrümp"
            },
            "geoCodes": {
                "latitude": "52.524532",
                "longitude": "13.401716",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073285",
                "descExternal": "",
                "desc": "Schlossplatz"
            },
            "geoCodes": {
                "latitude": "52.516521",
                "longitude": "13.400445",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020701637005799424",
                "descExternal": "",
                "desc": "Alte Münze"
            },
            "geoCodes": {
                "latitude": "52.51608",
                "longitude": "13.40912",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6159085",
                "descExternal": "",
                "desc": "Hackesche Höfe"
            },
            "geoCodes": {
                "latitude": "52.524672",
                "longitude": "13.401179",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073211",
                "descExternal": "",
                "desc": "Altes Museum"
            },
            "geoCodes": {
                "latitude": "52.519218",
                "longitude": "13.398997",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6107322",
                "descExternal": "",
                "desc": "Museum Island"
            },
            "geoCodes": {
                "latitude": "52.520365",
                "longitude": "13.398067",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073217",
                "descExternal": "",
                "desc": "Old National Gallery"
            },
            "geoCodes": {
                "latitude": "52.520833",
                "longitude": "13.398056",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532516515",
                "descExternal": "",
                "desc": "Museum of Pre- and Early History"
            },
            "geoCodes": {
                "latitude": "52.520007",
                "longitude": "13.397987",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517294",
                "descExternal": "",
                "desc": "Jungfernbrucke"
            },
            "geoCodes": {
                "latitude": "52.51344",
                "longitude": "13.402172",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073213",
                "descExternal": "",
                "desc": "Neues Museum"
            },
            "geoCodes": {
                "latitude": "52.520269",
                "longitude": "13.397334",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517409",
                "descExternal": "",
                "desc": "Sammlung Hoffmann"
            },
            "geoCodes": {
                "latitude": "52.526424",
                "longitude": "13.400388",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169258",
                "descExternal": "",
                "desc": "Sophienkirche"
            },
            "geoCodes": {
                "latitude": "52.525561",
                "longitude": "13.399197",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "508242",
                "descExternal": "",
                "desc": "Alexanderplatz"
            },
            "geoCodes": {
                "latitude": "52.521795",
                "longitude": "13.412785",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532516858",
                "descExternal": "",
                "desc": "Haus des Lehrers"
            },
            "geoCodes": {
                "latitude": "52.52238",
                "longitude": "13.4128",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073219",
                "descExternal": "",
                "desc": "German Historical Museum"
            },
            "geoCodes": {
                "latitude": "52.517677",
                "longitude": "13.396851",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169249",
                "descExternal": "",
                "desc": "IM Pei Bau"
            },
            "geoCodes": {
                "latitude": "52.51867",
                "longitude": "13.39656",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169250",
                "descExternal": "",
                "desc": "Friedrichswerdersche Kirche"
            },
            "geoCodes": {
                "latitude": "52.515535",
                "longitude": "13.397666",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169276",
                "descExternal": "",
                "desc": "Neue Mitte"
            },
            "geoCodes": {
                "latitude": "52.521985",
                "longitude": "13.413553",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020700484954349568",
                "descExternal": "",
                "desc": "Quadriga Hochschule Berlin GmbH"
            },
            "geoCodes": {
                "latitude": "52.515146",
                "longitude": "13.397365",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517406",
                "descExternal": "",
                "desc": "Contemporary Fine Arts"
            },
            "geoCodes": {
                "latitude": "52.519773",
                "longitude": "13.395905",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169150",
                "descExternal": "",
                "desc": "Historischer Hafen Berlin"
            },
            "geoCodes": {
                "latitude": "52.513503",
                "longitude": "13.411321",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169151",
                "descExternal": "",
                "desc": "Sammlung Kindheit &amp; Jugend"
            },
            "geoCodes": {
                "latitude": "52.512014",
                "longitude": "13.409335",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073239",
                "descExternal": "",
                "desc": "Volksbuehne Berlin"
            },
            "geoCodes": {
                "latitude": "52.526842",
                "longitude": "13.41127",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "1020699819655815168",
                "descExternal": "",
                "desc": "Quadriga Forum"
            },
            "geoCodes": {
                "latitude": "52.515136",
                "longitude": "13.396918",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073277",
                "descExternal": "",
                "desc": "Neue Wache"
            },
            "geoCodes": {
                "latitude": "52.517729",
                "longitude": "13.395563",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073245",
                "descExternal": "",
                "desc": "Berlin State Opera"
            },
            "geoCodes": {
                "latitude": "52.516667",
                "longitude": "13.395",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621533169279",
                "descExternal": "",
                "desc": "Haus der Elektroindustrie"
            },
            "geoCodes": {
                "latitude": "52.523606",
                "longitude": "13.414833",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517381",
                "descExternal": "",
                "desc": "Cathedral of St. Hedwig - Domgemeinde St. Hedwig"
            },
            "geoCodes": {
                "latitude": "52.51536",
                "longitude": "13.39549",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532517389",
                "descExternal": "",
                "desc": "Hexenkessel Hoftheater"
            },
            "geoCodes": {
                "latitude": "52.522503",
                "longitude": "13.394683",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621532516865",
                "descExternal": "",
                "desc": "Loxx Miniatur Welten Berlin"
            },
            "geoCodes": {
                "latitude": "52.519579",
                "longitude": "13.415634",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073311",
                "descExternal": "",
                "desc": "St. Hedwig&apos;s Cathedral"
            },
            "geoCodes": {
                "latitude": "52.51583",
                "longitude": "13.39473",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248621558115469",
                "descExternal": "",
                "desc": "Alexa Shopping Center"
            },
            "geoCodes": {
                "latitude": "52.518973",
                "longitude": "13.416035",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "point_of_interest",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6073275",
                "descExternal": "",
                "desc": "Bebelplatz"
            },
            "geoCodes": {
                "latitude": "52.517122",
                "longitude": "13.394104",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "798882831974559744",
                "descExternal": "",
                "desc": "Nikolaiviertel"
            },
            "geoCodes": {
                "latitude": "52.516857",
                "longitude": "13.406851",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "798883331086946304",
                "descExternal": "",
                "desc": "Scheunenviertel"
            },
            "geoCodes": {
                "latitude": "52.525797",
                "longitude": "13.409396",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "178779",
                "descExternal": "",
                "desc": "Mitte"
            },
            "geoCodes": {
                "latitude": "52.517012",
                "longitude": "13.388822",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6147550",
                "descExternal": "",
                "desc": "Kreuzberg"
            },
            "geoCodes": {
                "latitude": "52.497644",
                "longitude": "13.411914",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248635976381203",
                "descExternal": "",
                "desc": "Brunnenviertel"
            },
            "geoCodes": {
                "latitude": "52.543533",
                "longitude": "13.395948",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248635976397511",
                "descExternal": "",
                "desc": "Gleimviertel"
            },
            "geoCodes": {
                "latitude": "52.545353",
                "longitude": "13.406081",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248633975834897",
                "descExternal": "",
                "desc": "Friedrichshain-Kreuzberg"
            },
            "geoCodes": {
                "latitude": "52.499565",
                "longitude": "13.431419",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248635976400959",
                "descExternal": "",
                "desc": "Bergmannkiez"
            },
            "geoCodes": {
                "latitude": "52.489823",
                "longitude": "13.389304",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6159303",
                "descExternal": "",
                "desc": "Gesundbrunnen"
            },
            "geoCodes": {
                "latitude": "52.551033",
                "longitude": "13.382907",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6175735",
                "descExternal": "",
                "desc": "Diplomatic Quarter"
            },
            "geoCodes": {
                "latitude": "52.508253",
                "longitude": "13.366855",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "6051445",
                "descExternal": "",
                "desc": "Prenzlauer Berg"
            },
            "geoCodes": {
                "latitude": "52.541142",
                "longitude": "13.44009",
                "pip": "N"
            }
        },
        {
            "locationType": {
                "code": "neighborhood",
                "descExternal": "",
                "desc": ""
            },
            "location": {
                "code": "553248635976399387",
                "descExternal": "",
                "desc": "Wrangelkiez"
            },
            "geoCodes": {
                "latitude": "52.498156",
                "longitude": "13.444524",
                "pip": "N"
            }
        }
    ],
    "sysToken": "3_Json_HTL-0626_868.3_7643",
    "geoSearch": null,
    "hasErrors": false,
    "errorMessage": null
}
```

### Response

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `searchToken` | string | **Primary token.** Pass it into `GetHotels`, `HotelInfo`, `ChargeConditions`, `BeginOneHotelSearch` and `Book`. |
| `sysToken` | string | Identifies the live result queue for this search. Pass it into `GetHotels` to pull newly arrived hotels. |
| `currencyCode` | string | Display currency for this search. |
| `geoPolygons` | array | Map polygon(s) of the searched area (list of lat/lon point lists). |
| `geoCityLocations` | array | Neighborhood/city locations for the destination — useful for building a "search by neighborhood" filter UI. |
| `geoSearch` | object | Resolved geo-search metadata for the destination. |

### Notes

- Validation failure → `hasErrors: true`, `errorMessage: "Filters is not valid"`.
- The search runs against multiple suppliers in parallel in the background — this call does **not** return hotel results itself.
- The `searchToken` is what ties together every later step of this flow — hold onto it for the lifetime of the user's search session (until they start a new search or the session expires, see [Conventions](Conventions-and-Error-Handling#sessionexpired)).

Continue to [`GetHotels`](GetHotels).
