# Postman

A ready-to-import collection is attached to this wiki.

[![Download Postman Collection](https://img.shields.io/badge/Download-Postman_Collection-FF6C37?style=for-the-badge&logo=postman&logoColor=white)](ClientAPI.postman_collection.json.zip)

(Packaged as a `.zip` so the browser downloads it directly instead of opening the raw JSON in a new tab — unzip it before importing into Postman. The raw file is also available directly: [ClientAPI.postman_collection.json](ClientAPI.postman_collection.json).)

Runs the full flow described in [Home](Hotel-Search-&-Booking-API-step‐by‐step-guide) — steps 1–10 (everything up to, but not including, `BookComplete`, which is left for you to call deliberately once you've reviewed [BookComplete](BookComplete)). It creates a **held, unpaid** booking and captures its `orderId`, without ever calling `BookComplete` automatically.

## Prerequisites

| Setting | Meaning |
|---|---|
| `baseUrl` | Base URL of the API for your account, e.g. `https://your_company.beprotravel.com` (no trailing slash) |
| `clientBasicUser` / `clientBasicPass` | Basic Auth credentials for [`GetAPIBearer`](GetAPIBearer), issued to you separately |

Never hard-code these values into anything you commit anywhere — fill them in as collection variables, as shown below.

## Setup

1. Postman → **Import** → select the file (or paste its raw URL).
2. Open the collection → **Variables** tab → fill in `baseUrl`, `clientBasicUser`, `clientBasicPass`. Leave everything else blank — it's captured automatically.
3. Run requests **top to bottom**, in the numbered order (1. GetAPIBearer → … → 10. Book). Each request's *Tests* script captures the tokens/ids it returns (`bearerToken`, `searchToken`, `sysToken`, `oneHotelSearchToken`, `orderId`, …) into the collection's variables automatically, so the next request in the list already has what it needs.
4. Four fields must be copied in **by hand** after step 5 (GetHotels), since picking a hotel/room is a business decision the collection can't automate: `hotelUkey`, `roomBToken`, `roomId`, `hotelItemCode` — see [GetHotels](GetHotels).
5. Request **11. BookComplete** is included but should only be run deliberately — it confirms a real, chargeable booking. Fill in real guest `paxes` details first.

The collection's own description (visible in Postman) repeats this same walkthrough.

## Full API documentation

See the rest of this wiki, starting from [Home](Hotel-Search-&-Booking-API-step‐by‐step-guide), for the full endpoint reference, request/response shapes, and conventions.
