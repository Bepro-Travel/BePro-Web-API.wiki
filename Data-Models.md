# Data Models

Shared types referenced from multiple endpoints across this wiki, to avoid repeating them on every page.

## Hotel

Returned inside `GetHotels`, `HotelInfo`, `GetOneHotelSearchData` and `Book`/`BookComplete`.

| Field | Notes |
|---|---|
| `htuKey` | Unique hotel key for this search — pass this to `HotelInfo`, `BeginOneHotelSearch`, `Book`. |
| `name` | Hotel display name. |
| `currency`, `currencySign` | Display currency for this hotel's prices. |
| `rating` | Star rating (float). |
| `location` | Free-text location label. |
| `freeCxl` | `true` if this hotel has at least one room with free cancellation. |
| `info` | `{ picture, cityName, description, remarks, facility text fields }` — summary content for list display. |
| `position` | `{ latitude, longitude, pip, distance, distanceText }` — map position + distance from the search center. |
| `item` | `{ sysSupp, sysSuppCode, code, bpId, name, numberOfReviews, star, consumerRating, type }` — `code` here is the `hotelItemCode` needed by [`BeginOneHotelSearch`](Live-Room-Recheck). |
| `addressInfo` | `{ email, address, city, country, zip, phone }`. |
| `images` | Array of `{ desc, imageLink }`. |
| `roomClasses` | Array of `RoomClass` — see below. |
| `hotFacilities` | Array of facility labels. |

### RoomClass

| Field | Notes |
|---|---|
| `bToken` | Room token — needed by `HotelInfo`, `ChargeConditions`, `BeginOneHotelSearch`. |
| `rcUniqueKey` | Needed as `roomId` for [`Book`](Booking). |
| `checkIn`, `checkOut`, `nights` | |
| `price` | `{ currency, currencySymbol, value, priceAvg, originalValue, originalCurrency, ... }` — the room's price. |
| `cxl` | `{ limitDate }` — cancel-by date. |
| `hasNonRefundRoom` | Computed: `true` when `cxl.limitDate` has already passed. |
| `board` → `basis` | `{ desc, code, descHtml, localDesc }` — meal plan (e.g. breakfast included). |
| `hotelRooms` | Array of individual bookable room offers within this class — supplier-specific codes, `desc` (room type description), `nonRefund`, `availRooms`, `numAdt`/`numPax`/`numCnn`, `paxCodes`, price breakdown, price-change-type flag. |

## Guest/pax (`OrderPaxesModel`)

Used in `BookComplete.paxes`. This model is shared with flights/packages bookings elsewhere in the system — fields marked "flights/packages only" below don't apply to a pure hotel booking and can be left null/default.

| Field | Notes |
|---|---|
| `paxTypeCode` | Passenger type: `ADT` (adult), `CNN` (child), `INF` (infant), `YTH` (youth), `SRC` (senior). |
| `paxCode` | Sequence number of this pax within the order. |
| `gender` | Required. |
| `firstName`, `lastName` | Required. English letters only (pattern `^[a-zA-Z\- \/_"',\s]+$`). |
| `title` | Optional (Mr/Mrs/...). |
| `dob` | Optional date of birth. |
| `tz` | Optional national ID number. |
| `passportNumber`, `passportValidTill` | Optional. |
| `citizenship` | Optional 2-letter code. |
| `phone`, `phone2` | Optional, validated as phone numbers if present. |
| `email`, `email2` | Optional, validated as email addresses if present. |
| `address`, `note` | Optional free text. |
| *(flights/packages only)* `flightMeal`, `flightFF_AirlineCode`, `flightFF_Number`, `insurance`, `insuranceExtensions`, `baggageOutbound`, `baggageInbound`, `suppliments` | Leave null/default for hotel bookings. |

## Payment settings (`Credit2000PaymentInfo`)

Returned in `Book.credit2000PaymentInfo`; echoed back in `BookComplete.paymentSettings` when the guest picks an installment plan. Only relevant when Credit2000 is the account's active payment system.

| Field | Notes |
|---|---|
| `typeOfTransaction` | `Normal` (single charge) or `Credit` (installments). |
| `numberOfCreditPayments` | Number of installments, when `typeOfTransaction` is `Credit`. Default `1`. |
| `numberOfRegularPayments` | Number of regular payments (usually `1`). Default `1`. |
| `listOfCreditPayments`, `listOfRegularPayments` | Selectable plan options — take these as returned from `Book` and echo the guest's choice back as-is. |
| `fullPriceInShekel` | Informational: full price in ILS. |

## Cancellation policy (as returned by `Book`/`BookComplete`)

Distinct from the richer schedule returned by [`ChargeConditions`](Cancellation-Policy) — this is a lighter summary attached to the priced booking itself.

| Field | Notes |
|---|---|
| `date` | Cancel-by date. |
| `desc` | Human-readable summary. |
| `error` | Populated if there was a problem resolving the policy — non-fatal, generally still safe to proceed. |
| `isPriceChange` | `true` if the price changed since the original search — surface this to the guest and, if they accept, send `confirmPriceChange: true` on `BookComplete`. |
| `currency`, `oldPrice`, `newPrice` | The price before/after the change. |

## Cancellation policy (as returned by `ChargeConditions`)

See [Cancellation Policy](Cancellation-Policy) for the endpoint itself.

| Field | Notes |
|---|---|
| `cancellationLimitDate` | Date/time after which cancelling incurs a charge. |
| `cancellationDesc` | Human-readable policy text. |
| `hotelRooms` | Per-room breakdown: `{ desc, roomPriceBreakdown: [ { toDate, price: { gross, tax } } ] }`. |
