`POST backend/Hotels/BookComplete`

> Step 9 (final): confirms the held booking created by `Book`, with the guest/passenger details and payment choice. If `creditCard` is `true`, redirect the guest to the returned `PaymentUrl` to complete payment.

**Request Example**
```json
{
  "orderId": 202530,
  "paxes": [
    {
      "paxTypeCode": "ADT",
      "paxCode": 1,
      "tz": null,
      "title": "mr",
      "gender": "M",
      "firstName": "Vitalii",
      "lastName": "Vitalii2",
      "dob": "2001-09-14",
      "passportNumber": "",
      "passportValidTill": "2026-09-14",
      "citizenship": "IL",
      "phone": "+972037777777",
      "phone2": null,
      "address": null,
      "note": null,
      "email": "vitalii@beprolink.com",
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
      "title": "mr",
      "gender": "M",
      "firstName": "Liuda",
      "lastName": "Liuda1",
      "dob": "2001-09-14",
      "passportNumber": "",
      "passportValidTill": "2026-09-14",
      "citizenship": "IL",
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
  "creditCard": false,
  "paymentSettings": {
    "typeOfTransaction": "Normal",
    "numberOfCreditPayments": 1,
    "numberOfRegularPayments": 1,
    "listOfCreditPayments": [
      {
        "disabled": false,
        "selected": false,
        "text": "0 Payments Credit",
        "value": "0"
      }
    ],
    "listOfRegularPayments": [],
    "fullPriceInShekel": 0
  },
  "screenshots": [
    "data:image/jpeg;base64 "
  ],
  "companyId": "PRVT",
  "tripId": "0",
  "couponAmount": 0,
  "specialRequestMessage": "",
  "docket": "",
  "tourSubject": "",
  "language": 1
}
```

**Request for 1 Adult 3 children Example**
```json
{
	"orderId": 203007,
	"paxes": [
		{
			"paxTypeCode": "ADT",
			"paxCode": 1,
			"tz": null,
			"title": "mr",
			"gender": "M",
			"firstName": "Alexander",
			"lastName": "Yeroshenko",
			"dob": "2001-10-06",
			"passportNumber": "",
			"passportValidTill": "2026-10-06",
			"citizenship": "IL",
			"phone": "+972037777777",
			"phone2": null,
			"address": null,
			"note": null,
			"email": "alexandr@beprotravel.com",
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
			"title": "mr",
			"gender": "C",
			"firstName": "Bob",
			"lastName": "Yeroshenko",
			"dob": "2021-10-13",
			"passportNumber": "",
			"passportValidTill": "2026-10-06",
			"citizenship": "IL",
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
			"title": "mr",
			"gender": "C",
			"firstName": "John",
			"lastName": "Yeroshenko",
			"dob": "2018-10-11",
			"passportNumber": "",
			"passportValidTill": "2026-10-06",
			"citizenship": "IL",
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
			"title": "mr",
			"gender": "C",
			"firstName": "Olg",
			"lastName": "Yeroshenko",
			"dob": "2015-11-26",
			"passportNumber": "",
			"passportValidTill": "2026-10-06",
			"citizenship": "IL",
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
	"creditCard": false,
	"paymentSettings": {
		"typeOfTransaction": "Normal",
		"numberOfCreditPayments": 1,
		"numberOfRegularPayments": 1,
		"listOfCreditPayments": [
			{
				"disabled": false,
				"selected": false,
				"text": "0 Payments Credit",
				"value": "0"
			}
		],
		"listOfRegularPayments": [],
		"fullPriceInShekel": 0
	},
	"screenshots": [
		
	],
	"companyId": "PRVT",
	"tripId": "0",
	"couponAmount": 0,
	"specialRequestMessage": "",
	"docket": "",
	"tourSubject": "",
	"language": 1
}
```

<img alt="image" src="https://github.com/user-attachments/assets/7e63b34b-e4d1-48da-a9b4-5b462c644576" />

<img alt="image" src="https://github.com/user-attachments/assets/5a063bd6-45a5-450a-ae08-136227ba61a7" />

<img alt="image" src="https://github.com/user-attachments/assets/edd20bd5-c346-4646-857c-42da3e1cbe65" />

### Request body

| Field | Type | Required | Notes |
|---|---|---|---|
| `orderId` | int | yes | From `Book`. |
| `paxes` | array of `Pax` | yes | Guest/passenger list — at least one required. See [Data Models](Data-Models#guestpax-orderpaxesmodel). |
| `creditCard` | bool | yes | `true` to pay online now via a hosted payment page (response includes `paymentUrl`). `false` to complete the booking without immediate card payment ("pay on account" / pay-later, if enabled for your account). **This field is never a place to send a raw card number or CVV — no such fields exist on this model**; card entry happens on the hosted `paymentUrl` page. |
| `companyId` | string | no | Optional company/agency id. Defaults to `"PRVT"` if empty. |
| `tripId` | string | no | Optional external trip/CRM reference id, echoed back to you for reconciliation. |
| `language` | string | no | Defaults to `He`. |
| `paymentSettings` | object | no | Credit2000 installment-plan selection (from `Book`'s `credit2000PaymentInfo`), only relevant when `creditCard=true` and Credit2000 is the active payment system. Defaults to a single regular payment if omitted. |
| `couponAmount` | int | no | Discount coupon amount, if your account is entitled to apply one. Silently ignored (not an error) if not entitled. |
| `specialRequestMessage` | string | no | Free-text special request from the guest. |
| `selectedRevolutCurrency` | string | no | Only relevant when Revolut is the active payment system. Defaults to `"EUR"`. |
| `confirmPriceChange` | bool | no | Set `true` to confirm proceeding when `Book`'s `cancellationPolicy.isPriceChange` indicated the price increased. |
| `searchToken` | string | no | Optional fallback, used only to resolve the guest's nationality if needed. |
| `screenshots` | array of string | no | Optional client-side screenshots (e.g. of the priced offer), kept for fraud/dispute evidence. |

### Guest/pax field requirements

Field-by-field required/optional-ness for guests is **server-driven** per account/branch (a `bookConfig`, not documented here as a fixed contract) rather than a single fixed rule — expect it to vary per account. As a safe baseline:

- `firstName`, `lastName`, `gender` are required for every guest, English letters only for names (pattern: `^[a-zA-Z\- \/_"',\s]+$`).
- `email` and `phone` are commonly required — validate as a real email / phone number before sending.
- `paxTypeCode` should be one of `ADT` (adult), `CNN` (child), `INF` (infant), `YTH` (youth), `SRC` (senior), matching how the room's occupancy was searched.
- All other `Pax` fields (`passportNumber`, `dob`, loyalty/insurance/baggage fields, etc.) can be left null/default for a plain hotel booking — see [Data Models](Data-Models#guestpax-orderpaxesmodel) for the full field list and which ones are flights/packages-only.

Confirm the exact mandatory-field set for your account with your integration contact, and consider fetching/mirroring whatever equivalent configuration your account is given, rather than hard-coding a single set of "required" fields across all accounts.

**Response Example**
[BookCompleteFullResponse.json](https://github.com/user-attachments/files/32274460/BookCompleteFullResponse.json)

### Response — `BookCompleteResult`

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | | see [Conventions](Conventions-and-Error-Handling) |
| `bookingSuccess` | bool | `true` once the booking is confirmed. |
| `bookBlocked` | bool | `true` if this was a duplicate confirmation attempt for the same `orderId` and was rejected — treat as "already booked", not as a failure to retry. |
| `data` | `HotelBookingModel` | The finalized booking (same shape as `Book`'s response), populated when no card-payment redirect is needed. |
| `creditCard` | bool | Echoes whether a hosted card payment is required. |
| `paymentUrl` | string | **When `creditCard` was `true`: redirect the guest's browser to this URL** to complete payment. |
| `transactionId` | string | Companion to `paymentUrl` — used to check payment status afterwards. |

### Payment flow

If `creditCard: true` in the request:
1. Redirect the guest to `paymentUrl`.
2. After the guest completes (or abandons) payment on that hosted page, poll `Hotels/CheckPaymentStatus` with `{ transactionId }` — recommended cadence: every **5 seconds, up to ~60 tries (~5 minutes)** — until it reports a final status. (`CheckPaymentStatus` is not part of the versioned `client` endpoint group but is required to complete this flow; ask your integration contact for its response shape if you need it.)
3. Show success/failure to the guest based on that status.

If `creditCard: false`, the booking is considered complete immediately in the `BookComplete` response itself — no redirect or polling needed.

### Notes

- `orderId == 0` or a missing `orderId` is rejected outright.
- If the priced booking from `Book` has expired server-side (too much time elapsed), you'll get `errorMessage: "Search result is out of date. Please search again"` — restart from [`BeginHotelSearch`](BeginHotelSearch).
- Avoid calling `BookComplete` twice for the same `orderId` (e.g. on a client-side retry after a slow response) without checking `bookBlocked` first — the server does guard against it, but design your retry logic to check status rather than blindly resubmit.

## Related endpoint (not in the versioned `client` group)

| Endpoint | Purpose |
|---|---|
| `Hotels/CheckPaymentStatus` | Poll after `BookComplete` with `creditCard: true`, using `transactionId`, to learn whether the hosted payment succeeded. |

This completes the booking flow. See [Data Models](Data-Models) for the shared `Hotel`/`RoomClass`/`Pax`/payment-settings shapes referenced throughout this wiki.
