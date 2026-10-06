`POST backend/Hotels/Book`

Booking is a two-step process: `Book` creates a **held, unpaid** booking and returns an `orderId`; [`BookComplete`](BookComplete) confirms it with guest details and a payment choice.

> Step 8: creates a priced, held (not yet confirmed) booking for one room and returns an `OrderId`. Send that `OrderId` (with guest details) to `BookComplete` to finalize it.

Parameters are sent as individual values rather than a JSON body (still via `POST`).

**Request Example**
```json
{
  "hotelUkey": "f73c265c",
  "searchToken": "25669de3-eb3b-4527-b87e-f642bffac703",
  "roomId": "69680c5f",
  "afterOneHotelSearch": true,
  "language": "he"
}
```

### Parameters

| Field | Type | Required | Notes |
|---|---|---|---|
| `hotelUkey` | string | yes | Hotel's `htuKey`. From `GetHotels`/`HotelInfo` normally, or from `GetOneHotelSearchData` when `afterOneHotelSearch=true`. |
| `searchToken` | string | yes | `SearchToken` from `BeginHotelSearch`, or the **secondary** token from `BeginOneHotelSearch` when `afterOneHotelSearch=true`. |
| `roomId` | string | yes | Room's `rcUniqueKey` (despite the name, this is not the `bToken`) — from the same source as `hotelUkey`. |
| `language` | string | no | Language for the booking confirmation. Default `He`. |
| `afterOneHotelSearch` | bool | no | Set `true` to book the room that was just re-checked via [`BeginOneHotelSearch`](BeginOneHotelSearch)/[`GetOneHotelSearchData`](GetOneHotelSearchData) (**recommended**), rather than the original search result directly. |

> **Recommended**: always go through [`BeginOneHotelSearch`](BeginOneHotelSearch) first and call `Book` with `afterOneHotelSearch: true`, using the secondary token and the refreshed room. Booking directly off the original search result (without re-checking) is supported but risks stale price/availability.

**Response Example**
```json
{
    "revolut": false,
    "revolutPrice": 0,
    "revolutCurrency": null,
    "revolutPriceSecond": 0,
    "revolutCurrencySecond": null,
    "revolutPriceLevel2": {
        "revolutPrice": 0,
        "revolutPriceSecond": 0
    },
    "orderHasBeenPaid": false,
    "paymentError": null,
    "privilegesInfo": {
        "userGroupID": 70,
        "creditCardAllowed": true,
        "bookAllowed": true,
        "proposalAllowed": false,
        "agentType": "Default"
    },
    "credit2000PaymentInfo": null,
    "roomClass": {
        "suppDesc": "HotelBeds",
        "remarks": null,
        "remCondition": " Package Rate - This Rate is valid only as part of a package.\r\n",
        "status": "OK",
        "desc": null,
        "checkIn": "2026-10-06T12:00:00Z",
        "checkOut": "2026-10-07T12:00:00Z",
        "bToken": "",
        "nights": 1,
        "price": {
            "currency": "USD",
            "currencySymbol": null,
            "value": 13.6367,
            "usd": 13.64,
            "eur": 11.73,
            "gbp": 10.09,
            "loc": 42.68,
            "llv": "0.8264462809917356",
            "mv": "0.8264462809917356",
            "priceAvg": 13.6367,
            "originalValue": 13.6367,
            "originalCurrency": "USD"
        },
        "cxl": {
            "limitDate": "2026-10-02T00:00:00Z"
        },
        "hotelRooms": [
            {
                "tKey": "‡604‡604‡hb5‡256107‡40050f62‡IL‡TH‡",
                "gKey": null,
                "bpHr": null,
                "condition": null,
                "localDesc": null,
                "grp": null,
                "brd": null,
                "bdr": null,
                "blc": null,
                "typ": null,
                "vew": null,
                "bed": null,
                "ada": null,
                "pax": "double",
                "cat": "superior",
                "sgl": null,
                "shr": null,
                "cap": null,
                "sysDesc": null,
                "bToken": "‡604‡604‡hb5‡256107‡2026-10-06‡1‡USD‡‡DBL.SU-1‡Superior Double‡‡‡RO‡‡‡‡‡‡‡‡‡‡‡‡‡‡8CDwv5XRD7zpJ2xVbz7v2A==‡O2A0C‡‡2‡0‡0‡0‡1‡‡‡‡‡0‡0‡1‡‡Bangkok‡604‡RegionId‡13.7563309‡100.5017651‡50‡Collection O Khaosan Park‡20261006|20261007|W|321|256107|DBL.SU-1|BAR-25_RO-NOR|RO||1~2~0||P@07~A-SIC~248d~-43039786~N~~~NOR~75~0A754C39889B403178937748058005AAIL0071006500070821bb‡‡‡13.75857‡100.49782‡BEPRO‡N‡hbed.en.TH.256107‡0‡138‡IL‡TH‡2026-10-03‡",
                "nonRefund": 0,
                "availRooms": 5,
                "ccMust": 0,
                "code": null,
                "desc": "Superior Double",
                "numAdt": 2,
                "numPax": 2,
                "numCnn": 0,
                "sysCode": "O2A0C",
                "paxCodes": [
                    1,
                    2
                ],
                "suppliments": [
                    {
                        "price": 0,
                        "defaultValue": false,
                        "extraFee": false,
                        "sysCode": "DBL.SU-1Room",
                        "code": "DBL.SU-1",
                        "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_031_20260127_113209.jpg",
                        "localDesc": null,
                        "type": "I"
                    },
                    {
                        "price": 0,
                        "defaultValue": false,
                        "extraFee": false,
                        "sysCode": "DBL.SU-1Room",
                        "code": "DBL.SU-1",
                        "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_032_20260127_113210.jpg",
                        "localDesc": null,
                        "type": "I"
                    },
                    {
                        "price": 0,
                        "defaultValue": false,
                        "extraFee": false,
                        "sysCode": "DBL.SU-1Room",
                        "code": "DBL.SU-1",
                        "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_030_20260127_113209.jpg",
                        "localDesc": null,
                        "type": "I"
                    },
                    {
                        "price": 0,
                        "defaultValue": false,
                        "extraFee": false,
                        "sysCode": "DBL.SU-1Room",
                        "code": "DBL.SU-1",
                        "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_028_20260127_113209.jpg",
                        "localDesc": null,
                        "type": "I"
                    },
                    {
                        "price": 0,
                        "defaultValue": false,
                        "extraFee": false,
                        "sysCode": "DBL.SU-1Room",
                        "code": "DBL.SU-1",
                        "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_029_20260127_113209.jpg",
                        "localDesc": null,
                        "type": "I"
                    },
                    {
                        "price": 0,
                        "defaultValue": false,
                        "extraFee": false,
                        "sysCode": "DBL.SU-1Room",
                        "code": "DBL.SU-1",
                        "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_027_20260127_113208.jpg",
                        "localDesc": null,
                        "type": "I"
                    }
                ],
                "roomPriceBreakdown": [],
                "priceChangeType": null
            }
        ],
        "rcUniqueKey": "69680c5f",
        "board": {
            "basis": {
                "desc": "ROOM ONLY",
                "code": "RO",
                "descHtml": "",
                "localDesc": null
            }
        },
        "hasNonRefundRoom": false
    },
    "hotel": {
        "priority": {
            "ppu": 0,
            "suppBestVal": false,
            "internalBestVal": 0,
            "value": 9
        },
        "hotFacilities": [
            "Location.Hotel type.Methods of payment.Methods of payment.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Catering.Catering.Health.Health.Health.Health.Things to keep in mind.Things to keep in mind.Things to keep in mind.Sports"
        ],
        "info": {
            "picture": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_030.jpg",
            "cityName": "Bangkok",
            "description": "Collection O Khaosan Park",
            "remarks": null,
            "remCondition": null,
            "hotelFacility": null,
            "roomFacility": "DBT.DX;DBL.DX;DBT.SU;DBT.2B-DX;TWN.DX-1;FAM.SU;TWN.SU-1;FAM.ST;TWN.DX;SGL.DX-1;SGL.DX;DBL.DX-2;DBL.DB-SU;TWN.SU;FAM.SU-2;DBL.SU-1;FAM.QN-SU;FAM.2D;DBT.DB-SU",
            "hotelAttributes": "Location.Hotel type.Methods of payment.Methods of payment.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Facilities.Catering.Catering.Health.Health.Health.Health.Things to keep in mind.Things to keep in mind.Things to keep in mind.Sports",
            "hotelTypes": null,
            "hotelTreatments": null
        },
        "location": null,
        "proposalPrice": 0,
        "proposalComment": null,
        "selectedRoomToken": "",
        "rating": 0,
        "name": null,
        "itemCode": "256107",
        "currency": "USD",
        "currencySign": "$",
        "hotelDetails": null,
        "freeCxl": true,
        "images": [
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_030.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_031.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_032_20260127_112716.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_033_20260127_114227.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_034_20260127_114228.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_035_20260127_114228.jpg"
            },
            {
                "desc": "Lobby",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_l_001.jpg"
            },
            {
                "desc": "Lobby",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_l_002.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_027.jpg"
            },
            {
                "desc": "General view",
                "imageLink": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_a_029.jpg"
            }
        ],
        "item": {
            "sysSupp": "HotelBeds",
            "sysSuppCode": "hb5",
            "code": "256107",
            "durl": null,
            "bpid": "vrvt‡en‡TH‡15076993",
            "name": "Collection O Khaosan Park",
            "numberOfReviews": 278,
            "star": 3,
            "starsHtml": "<div class=\"review_star_all\"><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"far fa-star\"></i><i class=\"far fa-star\"></i></div>",
            "consumerRating": 3.6,
            "type": "H"
        },
        "addressInfo": {
            "email": "thailand.escalations@oyorooms.com",
            "address": "202 Phranakorn Khaosan Rdtaladyot",
            "city": "BANGKOK",
            "country": "TH",
            "zip": "10200",
            "phone": "6624304464"
        },
        "roomClasses": [
            {
                "suppDesc": "HotelBeds",
                "remarks": null,
                "remCondition": " Package Rate - This Rate is valid only as part of a package.\r\n",
                "status": "OK",
                "desc": null,
                "checkIn": "2026-10-06T12:00:00Z",
                "checkOut": "2026-10-07T12:00:00Z",
                "bToken": "",
                "nights": 1,
                "price": {
                    "currency": "USD",
                    "currencySymbol": null,
                    "value": 13.6367,
                    "usd": 13.64,
                    "eur": 11.73,
                    "gbp": 10.09,
                    "loc": 42.68,
                    "llv": "0.8264462809917356",
                    "mv": "0.8264462809917356",
                    "priceAvg": 13.6367,
                    "originalValue": 13.6367,
                    "originalCurrency": "USD"
                },
                "cxl": {
                    "limitDate": "2026-10-02T00:00:00Z"
                },
                "hotelRooms": [
                    {
                        "tKey": "‡604‡604‡hb5‡256107‡40050f62‡IL‡TH‡",
                        "gKey": null,
                        "bpHr": null,
                        "condition": null,
                        "localDesc": null,
                        "grp": null,
                        "brd": null,
                        "bdr": null,
                        "blc": null,
                        "typ": null,
                        "vew": null,
                        "bed": null,
                        "ada": null,
                        "pax": "double",
                        "cat": "superior",
                        "sgl": null,
                        "shr": null,
                        "cap": null,
                        "sysDesc": null,
                        "bToken": "‡604‡604‡hb5‡256107‡2026-10-06‡1‡USD‡‡DBL.SU-1‡Superior Double‡‡‡RO‡‡‡‡‡‡‡‡‡‡‡‡‡‡8CDwv5XRD7zpJ2xVbz7v2A==‡O2A0C‡‡2‡0‡0‡0‡1‡‡‡‡‡0‡0‡1‡‡Bangkok‡604‡RegionId‡13.7563309‡100.5017651‡50‡Collection O Khaosan Park‡20261006|20261007|W|321|256107|DBL.SU-1|BAR-25_RO-NOR|RO||1~2~0||P@07~A-SIC~248d~-43039786~N~~~NOR~75~0A754C39889B403178937748058005AAIL0071006500070821bb‡‡‡13.75857‡100.49782‡BEPRO‡N‡hbed.en.TH.256107‡0‡138‡IL‡TH‡2026-10-03‡",
                        "nonRefund": 0,
                        "availRooms": 5,
                        "ccMust": 0,
                        "code": null,
                        "desc": "Superior Double",
                        "numAdt": 2,
                        "numPax": 2,
                        "numCnn": 0,
                        "sysCode": "O2A0C",
                        "paxCodes": [],
                        "suppliments": [
                            {
                                "price": 0,
                                "defaultValue": false,
                                "extraFee": false,
                                "sysCode": "DBL.SU-1Room",
                                "code": "DBL.SU-1",
                                "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_031_20260127_113209.jpg",
                                "localDesc": null,
                                "type": "I"
                            },
                            {
                                "price": 0,
                                "defaultValue": false,
                                "extraFee": false,
                                "sysCode": "DBL.SU-1Room",
                                "code": "DBL.SU-1",
                                "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_032_20260127_113210.jpg",
                                "localDesc": null,
                                "type": "I"
                            },
                            {
                                "price": 0,
                                "defaultValue": false,
                                "extraFee": false,
                                "sysCode": "DBL.SU-1Room",
                                "code": "DBL.SU-1",
                                "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_030_20260127_113209.jpg",
                                "localDesc": null,
                                "type": "I"
                            },
                            {
                                "price": 0,
                                "defaultValue": false,
                                "extraFee": false,
                                "sysCode": "DBL.SU-1Room",
                                "code": "DBL.SU-1",
                                "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_028_20260127_113209.jpg",
                                "localDesc": null,
                                "type": "I"
                            },
                            {
                                "price": 0,
                                "defaultValue": false,
                                "extraFee": false,
                                "sysCode": "DBL.SU-1Room",
                                "code": "DBL.SU-1",
                                "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_029_20260127_113209.jpg",
                                "localDesc": null,
                                "type": "I"
                            },
                            {
                                "price": 0,
                                "defaultValue": false,
                                "extraFee": false,
                                "sysCode": "DBL.SU-1Room",
                                "code": "DBL.SU-1",
                                "desc": "https://photos.hotelbeds.com/giata/original/25/256107/256107a_hb_ro_027_20260127_113208.jpg",
                                "localDesc": null,
                                "type": "I"
                            }
                        ],
                        "roomPriceBreakdown": [],
                        "priceChangeType": null
                    }
                ],
                "rcUniqueKey": "69680c5f",
                "board": {
                    "basis": {
                        "desc": "ROOM ONLY",
                        "code": "RO",
                        "descHtml": "",
                        "localDesc": null
                    }
                },
                "hasNonRefundRoom": false
            }
        ],
        "htuKey": "f73c265c",
        "position": {
            "latitude": 13.75857,
            "longitude": 100.49782,
            "pip": "1",
            "distance": 11140.45,
            "distanceText": "the center"
        },
        "oneHotelSearchFailed": false
    },
    "cancellationPolicy": {
        "date": "2026-10-01T00:00:00+00:00",
        "desc": "From:03-Oct-2026- Penalty:11.27USD\r\n\r\nRate Comments : .  Key Collection -.Check-in hour 14:00-00:00.Car park NO.Check-out hour 10:00-11:00.Children get free accommodation, meals payable on the spot 0 6.Minimum check-in age 18.\r\n&amp;lt;br /&amp;gt;",
        "error": null,
        "isPriceChange": false,
        "currency": "USD",
        "oldPrice": 13.6367,
        "newPrice": 0,
        "infoGrossRateCurrency": null,
        "infoGrossRate": 0
    },
    "paxes": [
        {
            "paxTypeCode": "ADT",
            "paxCode": 1,
            "tz": null,
            "title": null,
            "gender": "",
            "firstName": null,
            "lastName": null,
            "dob": "2001-09-14T09:18:16.6839042+00:00",
            "passportNumber": null,
            "passportValidTill": null,
            "citizenship": null,
            "phone": null,
            "phone2": null,
            "address": null,
            "note": null,
            "email": null,
            "email2": null,
            "flightMeal": null,
            "flightFF_AirlineCode": null,
            "flightFF_Number": null,
            "param_1": null,
            "insurance": null,
            "insuranceExtensions": null,
            "idNumber": 0,
            "numberOfInsuranceDays": 0,
            "baggageOutbound": null,
            "baggageInbound": null,
            "suppliments": []
        },
        {
            "paxTypeCode": "ADT",
            "paxCode": 2,
            "tz": null,
            "title": null,
            "gender": "",
            "firstName": null,
            "lastName": null,
            "dob": "2001-09-14T09:18:16.6839394+00:00",
            "passportNumber": null,
            "passportValidTill": null,
            "citizenship": null,
            "phone": null,
            "phone2": null,
            "address": null,
            "note": null,
            "email": null,
            "email2": null,
            "flightMeal": null,
            "flightFF_AirlineCode": null,
            "flightFF_Number": null,
            "param_1": null,
            "insurance": null,
            "insuranceExtensions": null,
            "idNumber": 0,
            "numberOfInsuranceDays": 0,
            "baggageOutbound": null,
            "baggageInbound": null,
            "suppliments": []
        }
    ],
    "owner": {
        "firstName": null,
        "lastName": null,
        "email": null,
        "phone": null,
        "message": null
    },
    "currency": "USD",
    "totalPrice": 13.6367,
    "orderId": 202530,
    "orderSegmentId": 0,
    "transactionId": null,
    "multiOrderId": 0,
    "getFromOwner": false,
    "order": null,
    "sessionExpired": false,
    "statusGoToXX": false,
    "statusIsOK": false,
    "companyId": null,
    "tripId": null,
    "couponAmount": null,
    "docket": null,
    "tourSubject": null,
    "hasErrors": false,
    "errorMessage": null
}
```

**Response Example for 1 Adult + 3 child - 5,8,10 years old**
```json
{
    "revolut": false,
    "revolutPrice": 0,
    "revolutCurrency": null,
    "revolutPriceSecond": 0,
    "revolutCurrencySecond": null,
    "revolutPriceLevel2": {
        "revolutPrice": 0,
        "revolutPriceSecond": 0
    },
    "orderHasBeenPaid": false,
    "paymentError": null,
    "privilegesInfo": {
        "userGroupID": 70,
        "creditCardAllowed": true,
        "bookAllowed": true,
        "proposalAllowed": false,
        "agentType": "Default"
    },
    "credit2000PaymentInfo": null,
    "roomClass": {
        "suppDesc": "RateHawk",
        "remarks": null,
        "remCondition": null,
        "status": "OK",
        "desc": null,
        "checkIn": "2026-11-25T12:00:00Z",
        "checkOut": "2026-11-26T12:00:00Z",
        "bToken": "",
        "nights": 1,
        "price": {
            "currency": "USD",
            "currencySymbol": null,
            "value": 30.25,
            "usd": 30.25,
            "eur": 26.98,
            "gbp": 22.83,
            "loc": 94.98,
            "llv": "0.8264462809917356",
            "mv": "0.8264462809917356",
            "priceAvg": 30.25,
            "originalValue": 30.25,
            "originalCurrency": "USD"
        },
        "cxl": {
            "limitDate": "2026-11-19T00:00:00Z"
        },
        "hotelRooms": [
            {
                "tKey": "‡604‡604‡ostr‡bangkok_cozy_home_at_khaosan_road‡84ff31f0‡IL‡TH‡",
                "gKey": null,
                "bpHr": null,
                "condition": null,
                "localDesc": null,
                "grp": null,
                "brd": "breakfast",
                "bdr": null,
                "blc": null,
                "typ": null,
                "vew": null,
                "bed": null,
                "ada": null,
                "pax": null,
                "cat": "family, superior",
                "sgl": null,
                "shr": null,
                "cap": null,
                "sysDesc": null,
                "bToken": "‡604‡604‡ostr‡bangkok_cozy_home_at_khaosan_road‡2026-11-25‡1‡USD‡‡room‡‡‡‡BB‡D4Y//9bBI1cs0Spwset2Hg==‡‡‡‡‡‡‡‡‡m-d788ffc5-5e84-5d68-9eda-87b8e9292790‡‡‡‡D4Y//9bBI1cs0Spwset2Hg==‡O1A3C‡‡1‡3‡5‡8‡1‡‡‡‡‡10‡0‡1‡‡Bangkok‡604‡RegionId‡13.7563309‡100.5017651‡50‡Bangkok Cozy Home at Khaosan Road‡h-176380b1-2f9e-5cd0-8f00-7dd013b449b9‡‡en‡13.760618‡100.500824‡BEPRO‡N‡ostr.en.TH.bangkok_cozy_home_at_khaosan_road‡0‡138‡IL‡TH‡2026-11-20‡",
                "nonRefund": 0,
                "availRooms": 30,
                "ccMust": 0,
                "code": null,
                "desc": "Superior Family Room",
                "numAdt": 1,
                "numPax": 4,
                "numCnn": 3,
                "sysCode": "O1A3C",
                "paxCodes": [
                    1,
                    2,
                    3,
                    4
                ],
                "suppliments": [],
                "roomPriceBreakdown": [],
                "priceChangeType": null
            }
        ],
        "rcUniqueKey": "bbece3d1",
        "board": {
            "basis": {
                "desc": "breakfast",
                "code": "BB",
                "descHtml": "<i class=\"fas fa-utensils\"></i>",
                "localDesc": null
            }
        },
        "hasNonRefundRoom": false
    },
    "hotel": {
        "priority": {
            "ppu": 0,
            "suppBestVal": false,
            "internalBestVal": 0,
            "value": 9
        },
        "hotFacilities": [
            "Smoking areas.Ticket assistance.No elevators.Reception desk"
        ],
        "info": {
            "picture": "https://cdn.worldota.net/t/1024x768/content/06/fd/06fd44abc05d531cd8cbfb999e296e25705e0a8d.JPEG",
            "cityName": "Bangkok",
            "description": "Bangkok Cozy Home at Khaosan Road",
            "remarks": null,
            "remCondition": null,
            "hotelFacility": null,
            "roomFacility": ";;;;;;;;;;;;;;;;;;",
            "hotelAttributes": "Smoking areas.Ticket assistance.No elevators.Reception desk",
            "hotelTypes": null,
            "hotelTreatments": null
        },
        "location": null,
        "proposalPrice": 0,
        "proposalComment": null,
        "selectedRoomToken": "",
        "rating": 0,
        "name": null,
        "itemCode": "bangkok_cozy_home_at_khaosan_road",
        "currency": "USD",
        "currencySign": "$",
        "hotelDetails": null,
        "freeCxl": true,
        "images": [
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/06/fd/06fd44abc05d531cd8cbfb999e296e25705e0a8d.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/c8/98/c89837c235c092466bbac3507443283c16f7d151.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/1a/ef/1aef96abd8acef1806d2cb7cc7442813211951dc.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/ca/52/ca522fab455f760c5a27916fba20ce2623f2cd22.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/4d/77/4d77e21e98ffb151f9882b575b725c33233cdc1b.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/ce/84/ce84aec66696663cb79e6b2f11448351c18b74ff.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/5f/9b/5f9b7934d851cb004e64e8f7a915479dfefc31c0.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/69/01/69018c90d4cf7a18b5d3779cdb93c0af31bac656.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/b1/d2/b1d2b141989f089a0ca25df6a7059af597981795.JPEG"
            },
            {
                "desc": "",
                "imageLink": "https://cdn.worldota.net/t/1024x768/content/10/4e/104e91f4be1b9f2bbb2dbadd02c4ab81c4e0a5cc.JPEG"
            }
        ],
        "item": {
            "sysSupp": "RateHawk",
            "sysSuppCode": "ostr",
            "code": "bangkok_cozy_home_at_khaosan_road",
            "durl": null,
            "bpid": "ostr‡en‡TH‡bangkok_cozy_home_at_khaosan_road",
            "name": "Bangkok Cozy Home At Khaosan Road",
            "numberOfReviews": 0,
            "star": 3,
            "starsHtml": "<div class=\"review_star_all\"><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"fas fa-star gold-color\"></i><i class=\"far fa-star\"></i><i class=\"far fa-star\"></i></div>",
            "consumerRating": 0,
            "type": "H"
        },
        "addressInfo": {
            "email": null,
            "address": "311 Khwaeng Wat Bowon Niwet, Bangkok",
            "city": "Bangkok",
            "country": "TH",
            "zip": "10200",
            "phone": "66897910856"
        },
        "roomClasses": [
            {
                "suppDesc": "RateHawk",
                "remarks": null,
                "remCondition": null,
                "status": "OK",
                "desc": null,
                "checkIn": "2026-11-25T12:00:00Z",
                "checkOut": "2026-11-26T12:00:00Z",
                "bToken": "",
                "nights": 1,
                "price": {
                    "currency": "USD",
                    "currencySymbol": null,
                    "value": 30.25,
                    "usd": 30.25,
                    "eur": 26.98,
                    "gbp": 22.83,
                    "loc": 94.98,
                    "llv": "0.8264462809917356",
                    "mv": "0.8264462809917356",
                    "priceAvg": 30.25,
                    "originalValue": 30.25,
                    "originalCurrency": "USD"
                },
                "cxl": {
                    "limitDate": "2026-11-19T00:00:00Z"
                },
                "hotelRooms": [
                    {
                        "tKey": "‡604‡604‡ostr‡bangkok_cozy_home_at_khaosan_road‡84ff31f0‡IL‡TH‡",
                        "gKey": null,
                        "bpHr": null,
                        "condition": null,
                        "localDesc": null,
                        "grp": null,
                        "brd": "breakfast",
                        "bdr": null,
                        "blc": null,
                        "typ": null,
                        "vew": null,
                        "bed": null,
                        "ada": null,
                        "pax": null,
                        "cat": "family, superior",
                        "sgl": null,
                        "shr": null,
                        "cap": null,
                        "sysDesc": null,
                        "bToken": "‡604‡604‡ostr‡bangkok_cozy_home_at_khaosan_road‡2026-11-25‡1‡USD‡‡room‡‡‡‡BB‡D4Y//9bBI1cs0Spwset2Hg==‡‡‡‡‡‡‡‡‡m-d788ffc5-5e84-5d68-9eda-87b8e9292790‡‡‡‡D4Y//9bBI1cs0Spwset2Hg==‡O1A3C‡‡1‡3‡5‡8‡1‡‡‡‡‡10‡0‡1‡‡Bangkok‡604‡RegionId‡13.7563309‡100.5017651‡50‡Bangkok Cozy Home at Khaosan Road‡h-176380b1-2f9e-5cd0-8f00-7dd013b449b9‡‡en‡13.760618‡100.500824‡BEPRO‡N‡ostr.en.TH.bangkok_cozy_home_at_khaosan_road‡0‡138‡IL‡TH‡2026-11-20‡",
                        "nonRefund": 0,
                        "availRooms": 30,
                        "ccMust": 0,
                        "code": null,
                        "desc": "Superior Family Room",
                        "numAdt": 1,
                        "numPax": 4,
                        "numCnn": 3,
                        "sysCode": "O1A3C",
                        "paxCodes": [],
                        "suppliments": [],
                        "roomPriceBreakdown": [],
                        "priceChangeType": null
                    }
                ],
                "rcUniqueKey": "bbece3d1",
                "board": {
                    "basis": {
                        "desc": "breakfast",
                        "code": "BB",
                        "descHtml": "<i class=\"fas fa-utensils\"></i>",
                        "localDesc": null
                    }
                },
                "hasNonRefundRoom": false
            },
            {
                "suppDesc": "RateHawk",
                "remarks": null,
                "remCondition": null,
                "status": "OK",
                "desc": null,
                "checkIn": "2026-11-25T12:00:00Z",
                "checkOut": "2026-11-26T12:00:00Z",
                "bToken": "",
                "nights": 1,
                "price": {
                    "currency": "USD",
                    "currencySymbol": null,
                    "value": 30.25,
                    "usd": 30.25,
                    "eur": 26.98,
                    "gbp": 22.83,
                    "loc": 94.98,
                    "llv": "0.8264462809917356",
                    "mv": "0.8264462809917356",
                    "priceAvg": 30.25,
                    "originalValue": 30.25,
                    "originalCurrency": "USD"
                },
                "cxl": {
                    "limitDate": "2026-11-19T00:00:00Z"
                },
                "hotelRooms": [
                    {
                        "tKey": "‡604‡604‡ostr‡bangkok_cozy_home_at_khaosan_road‡f6aa2808‡IL‡TH‡",
                        "gKey": null,
                        "bpHr": null,
                        "condition": null,
                        "localDesc": null,
                        "grp": null,
                        "brd": "breakfast",
                        "bdr": "quadruple",
                        "blc": null,
                        "typ": null,
                        "vew": null,
                        "bed": null,
                        "ada": null,
                        "pax": null,
                        "cat": "standard",
                        "sgl": null,
                        "shr": null,
                        "cap": null,
                        "sysDesc": null,
                        "bToken": "‡604‡604‡ostr‡bangkok_cozy_home_at_khaosan_road‡2026-11-25‡1‡USD‡‡room‡‡‡‡BB‡D4Y//9bBI1cs0Spwset2Hg==‡‡‡‡‡‡‡‡‡m-dfd79b1c-bf3d-5d8a-877c-0aff75bc237d‡‡‡‡D4Y//9bBI1cs0Spwset2Hg==‡O1A3C‡‡1‡3‡5‡8‡1‡‡‡‡‡10‡0‡1‡‡Bangkok‡604‡RegionId‡13.7563309‡100.5017651‡50‡Bangkok Cozy Home at Khaosan Road‡h-7092562f-c65f-58a9-b4f5-54345c5fa045‡‡en‡13.760618‡100.500824‡BEPRO‡N‡ostr.en.TH.bangkok_cozy_home_at_khaosan_road‡0‡138‡IL‡TH‡2026-11-20‡",
                        "nonRefund": 0,
                        "availRooms": 30,
                        "ccMust": 0,
                        "code": null,
                        "desc": "Standard Quadruple Room",
                        "numAdt": 1,
                        "numPax": 4,
                        "numCnn": 3,
                        "sysCode": "O1A3C",
                        "paxCodes": [],
                        "suppliments": [],
                        "roomPriceBreakdown": [],
                        "priceChangeType": null
                    }
                ],
                "rcUniqueKey": "a0bf13c5",
                "board": {
                    "basis": {
                        "desc": "breakfast",
                        "code": "BB",
                        "descHtml": "<i class=\"fas fa-utensils\"></i>",
                        "localDesc": null
                    }
                },
                "hasNonRefundRoom": false
            }
        ],
        "htuKey": "6658acb0",
        "position": {
            "latitude": 13.760618,
            "longitude": 100.500824,
            "pip": "1",
            "distance": 11140.77,
            "distanceText": "the center"
        },
        "oneHotelSearchFailed": false
    },
    "cancellationPolicy": {
        "date": "2026-11-19T00:00:00",
        "desc": "Free cancellation before 2026-11-20\r\n&amp;lt;br /&amp;gt;End at:21/11/2026 16:59:00 UTC Amount: 0.00 USD ; \r\n&amp;lt;br /&amp;gt;Start at:21/11/2026 16:59:00 UTC Amount: 25.00 USD ; \r\n&amp;lt;br /&amp;gt;\r\nNon-included taxes:&amp;lt;br /&amp;gt;Price Change to: 30 USD",
        "error": null,
        "isPriceChange": false,
        "currency": "USD",
        "oldPrice": 30.25,
        "newPrice": 0,
        "infoGrossRateCurrency": null,
        "infoGrossRate": 0
    },
    "paxes": [
        {
            "paxTypeCode": "ADT",
            "paxCode": 1,
            "tz": null,
            "title": null,
            "gender": "",
            "firstName": null,
            "lastName": null,
            "dob": "2001-10-06T08:14:39.6410792+00:00",
            "passportNumber": null,
            "passportValidTill": null,
            "citizenship": null,
            "phone": null,
            "phone2": null,
            "address": null,
            "note": null,
            "email": null,
            "email2": null,
            "flightMeal": null,
            "flightFF_AirlineCode": null,
            "flightFF_Number": null,
            "param_1": null,
            "insurance": null,
            "insuranceExtensions": null,
            "idNumber": 0,
            "numberOfInsuranceDays": 0,
            "baggageOutbound": null,
            "baggageInbound": null,
            "suppliments": []
        },
        {
            "paxTypeCode": "CNN",
            "paxCode": 2,
            "tz": null,
            "title": null,
            "gender": "",
            "firstName": null,
            "lastName": null,
            "dob": "2021-10-06T08:14:39.6410822+00:00",
            "passportNumber": null,
            "passportValidTill": null,
            "citizenship": null,
            "phone": null,
            "phone2": null,
            "address": null,
            "note": null,
            "email": null,
            "email2": null,
            "flightMeal": null,
            "flightFF_AirlineCode": null,
            "flightFF_Number": null,
            "param_1": null,
            "insurance": null,
            "insuranceExtensions": null,
            "idNumber": 0,
            "numberOfInsuranceDays": 0,
            "baggageOutbound": null,
            "baggageInbound": null,
            "suppliments": []
        },
        {
            "paxTypeCode": "CNN",
            "paxCode": 3,
            "tz": null,
            "title": null,
            "gender": "",
            "firstName": null,
            "lastName": null,
            "dob": "2018-10-06T08:14:39.6410827+00:00",
            "passportNumber": null,
            "passportValidTill": null,
            "citizenship": null,
            "phone": null,
            "phone2": null,
            "address": null,
            "note": null,
            "email": null,
            "email2": null,
            "flightMeal": null,
            "flightFF_AirlineCode": null,
            "flightFF_Number": null,
            "param_1": null,
            "insurance": null,
            "insuranceExtensions": null,
            "idNumber": 0,
            "numberOfInsuranceDays": 0,
            "baggageOutbound": null,
            "baggageInbound": null,
            "suppliments": []
        },
        {
            "paxTypeCode": "CNN",
            "paxCode": 4,
            "tz": null,
            "title": null,
            "gender": "",
            "firstName": null,
            "lastName": null,
            "dob": "2016-10-06T08:14:39.6410831+00:00",
            "passportNumber": null,
            "passportValidTill": null,
            "citizenship": null,
            "phone": null,
            "phone2": null,
            "address": null,
            "note": null,
            "email": null,
            "email2": null,
            "flightMeal": null,
            "flightFF_AirlineCode": null,
            "flightFF_Number": null,
            "param_1": null,
            "insurance": null,
            "insuranceExtensions": null,
            "idNumber": 0,
            "numberOfInsuranceDays": 0,
            "baggageOutbound": null,
            "baggageInbound": null,
            "suppliments": []
        }
    ],
    "owner": {
        "firstName": null,
        "lastName": null,
        "email": null,
        "phone": null,
        "message": null
    },
    "currency": "USD",
    "totalPrice": 30.25,
    "orderId": 203007,
    "orderSegmentId": 0,
    "transactionId": null,
    "multiOrderId": 0,
    "getFromOwner": false,
    "order": null,
    "sessionExpired": false,
    "statusGoToXX": false,
    "statusIsOK": false,
    "companyId": null,
    "tripId": null,
    "couponAmount": null,
    "docket": null,
    "tourSubject": null,
    "hasErrors": false,
    "errorMessage": null
}
```
### Number of children placed in numCnn field to show DOB selectors

<img alt="image" src="https://github.com/user-attachments/assets/d3fe6315-75a1-4e90-ab3f-af581f22a53b" />

<img src="https://github.com/user-attachments/assets/873189c8-f686-4050-89e2-a77366abd3ca" />


<img alt="image" src="https://github.com/user-attachments/assets/3ad17dab-3ba7-44eb-a157-abd53f923d15" />

<img alt="image" src="https://github.com/user-attachments/assets/934f8981-831f-426e-b841-d507550193a7" />

### Response — `HotelBookingModel`

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `sessionExpired` | bool | See notes below. |
| `orderId` | int | **Pass this into `BookComplete`.** |
| `hotel`, `roomClass` | object | Snapshot of the priced hotel/room — see [Data Models](Data-Models#hotel). |
| `cancellationPolicy` | object | `{ date, desc, error, isPriceChange, currency, oldPrice, newPrice, infoGrossRateCurrency, infoGrossRate }`. If `isPriceChange` is `true`, the price shown to the guest differs from what was originally searched — surface this before letting the guest continue (see `confirmPriceChange` in `BookComplete` below). |
| `paxes` | array | Placeholder guest list — you'll fill this in for `BookComplete`. |
| `currency`, `totalPrice` | | Held price for the room. |
| `credit2000PaymentInfo` | object | Available installment-plan options, when the account's active payment system is Credit2000 — see [Data Models](Data-Models#payment-settings). Pass the option the guest picks back into `BookComplete.paymentSettings`. |
| `revolut`, `revolutPrice*` | | Only populated when the account's active payment system is Revolut. |
| `oneHotelSearchFailed` | bool | If set, the live re-check invalidated this room (e.g. sold out between re-check and booking) — show a specific "no longer available" message rather than a generic error, and send the guest back to search. |

### Notes

- If the referenced session/re-check token can't be resolved, `sessionExpired: true` is returned.
- The held price/booking has a **limited server-side lifetime** — proceed to `BookComplete` promptly; don't let the guest sit on a review page indefinitely before confirming (see [Conventions](Conventions-and-Error-Handling#time-limited-state-between-steps)).

Continue to [`BookComplete`](BookComplete).
