# Code Examples

Runnable examples of the full flow described in [Home](Home) — steps 1–10 (everything up to, but not including, `BookComplete`, which is left for you to call deliberately once you've reviewed [Booking](Booking)). Four flavors are provided:

- [Python](#python)
- [curl](#curl)
- [Postman](#postman)
- [.NET / C#](#net--c)

All four use the same configuration and stop at the same point: they create a **held, unpaid** booking and print its `orderId`, without ever calling `BookComplete`.

## Prerequisites (all examples)

| Setting | Meaning |
|---|---|
| `BASE_URL` | Base URL of the API for your account, e.g. `https://your_company.beprotravel.com` (no trailing slash) |
| `CLIENT_USER` / `CLIENT_PASS` | Basic Auth credentials for [`GetAPIBearer`](Authentication-and-Setup), issued to you separately |
| User-Agent | Must look like a real browser (see [Authentication & Setup](Authentication-and-Setup)) |

Never hard-code these three values into source you commit anywhere — pass them as environment variables / Postman variables, as shown below.

---

## Python

Requires `pip install requests` (`python-dotenv` optional, for loading a local `.env`).

```python
import json, os, sys, time
from datetime import datetime, timedelta
import requests

BASE_URL = os.environ["V23_BASE_URL"].rstrip("/")
CLIENT_USER = os.environ["V23_CLIENT_USER"]
CLIENT_PASS = os.environ["V23_CLIENT_PASS"]
USER_AGENT = os.environ.get(
    "V23_USER_AGENT",
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36",
)

def find_value(obj, *substrings, recursive=False):
    """First key in `obj` whose lower-cased name contains all given substrings
    (camelCase can lower-case acronym-heavy names like HTUKey unpredictably)."""
    if not isinstance(obj, dict):
        return None, None
    for k, v in obj.items():
        if all(s in k.lower() for s in substrings):
            return k, v
    if recursive:
        for v in obj.values():
            if isinstance(v, dict):
                nk, nv = find_value(v, *substrings, recursive=True)
                if nk is not None:
                    return nk, nv
    return None, None

# 1. GetAPIBearer -----------------------------------------------------------
resp = requests.get(f"{BASE_URL}/backend/Account/GetAPIBearer",
                     auth=(CLIENT_USER, CLIENT_PASS), headers={"User-Agent": USER_AGENT})
resp.raise_for_status()
bearer = resp.json() if resp.text.startswith('"') else resp.text.strip()

session = requests.Session()
session.headers.update({"Authorization": f"Bearer {bearer}", "User-Agent": USER_AGENT})

# 2-3. Destination search ----------------------------------------------------
r = session.post(f"{BASE_URL}/backend/Utils/GetGooglePrediction",
                  json={"query": "Berlin, Germany", "prefix": "htl"}).json()
place_id = json.loads(r["googleResponse"])["predictions"][0]["place_id"]

r = session.post(f"{BASE_URL}/backend/Utils/GetGooglePredictionDetails",
                  json={"placeId": place_id}).json()
place = json.loads(r["googleResponse"])["result"]
loc = place["geometry"]["location"]
country = next(c["short_name"] for c in place["address_components"] if "country" in c["types"])
destination = {"city": place.get("name") or place["formatted_address"],
               "countryCode": country.upper(), "lat": loc["lat"], "lon": loc["lng"]}

# 4. BeginHotelSearch ---------------------------------------------------------
check_in = (datetime.now() + timedelta(days=30)).strftime("%Y-%m-%d")
check_out = (datetime.now() + timedelta(days=33)).strftime("%Y-%m-%d")
r = session.post(f"{BASE_URL}/backend/Hotels/BeginHotelSearch", json={
    "checkIn": check_in, "checkOut": check_out, "starRating": 0,
    "nationality": "IL", "searchRadius": 8, "roomsString": "2;", "recaptchaToken": "",
    "city": destination["city"], "id": destination["countryCode"],
    "lat": destination["lat"], "lon": destination["lon"],
}).json()
search_token, sys_token = r["searchToken"], r["sysToken"]

# 5. GetHotels (poll) ----------------------------------------------------------
hotels = []
deadline = time.time() + 60
while time.time() < deadline:
    r = session.post(f"{BASE_URL}/backend/Hotels/GetHotels",
                      json={"searchToken": search_token, "sysToken": sys_token}).json()
    hotels.extend(r.get("hotels") or [])
    if r.get("poolingFinished"):
        break
    time.sleep(1.5)

# Pick the first hotel/room with a usable hotelUkey/roomBToken
selection = None
for hotel in hotels:
    _, hotel_ukey = find_value(hotel, "ukey")
    _, room_classes = find_value(hotel, "roomclass")
    if not hotel_ukey or not room_classes:
        continue
    _, item = find_value(hotel, "item")
    _, item_code = find_value(item or {}, "code")
    for room in room_classes:
        _, hotel_rooms = find_value(room, "hotelroom")
        if not hotel_rooms:
            continue
        _, btoken = find_value(hotel_rooms[0], "token")
        if btoken:
            selection = {"hotelUkey": hotel_ukey, "roomBToken": btoken,
                         "hotelItemCode": item_code or ""}
            break
    if selection:
        break
if not selection:
    sys.exit("No bookable hotel/room found for this search")

# 6-7. HotelInfo / ChargeConditions (optional, informational) -----------------
session.post(f"{BASE_URL}/backend/Hotels/HotelInfo", params={
    "searchToken": search_token, "hotelUkey": selection["hotelUkey"],
    "RoomBToken": selection["roomBToken"],
})
session.post(f"{BASE_URL}/backend/Hotels/ChargeConditions", json={
    "searchToken": search_token, "roomBTokenList": [selection["roomBToken"]], "language": "He",
})

# 8. BeginOneHotelSearch --------------------------------------------------------
r = session.post(f"{BASE_URL}/backend/Hotels/BeginOneHotelSearch", json={
    "searchToken": search_token,
    "hotels": [{"roomBToken": selection["roomBToken"],
                "hotelItemCode": selection["hotelItemCode"], "multiRoomsBTokens": []}],
}).json()
one_hotel_token = r["searchToken"]

# 9. GetOneHotelSearchData (poll) + refresh selection ---------------------------
refreshed = {**selection, "roomId": ""}
deadline = time.time() + 60
while time.time() < deadline:
    r = session.post(f"{BASE_URL}/backend/Hotels/GetOneHotelSearchData",
                      json={"searchToken": one_hotel_token}).json()
    pool = r.get("hotels") or []
    if pool:
        _, hotel_obj = find_value(pool[0], "hotel", recursive=True)
        hotel_obj = hotel_obj or pool[0]
        _, ukey = find_value(hotel_obj, "ukey", recursive=True)
        _, room_classes = find_value(hotel_obj, "roomclass", recursive=True)
        room = room_classes[0] if room_classes else None
        _, btoken = find_value(room, "token") if room else (None, None)
        _, room_id = find_value(room, "uniquekey") if room else (None, None)
        refreshed = {"hotelUkey": ukey or selection["hotelUkey"],
                     "roomBToken": btoken or selection["roomBToken"],
                     "roomId": room_id or ""}
    if r.get("poolingFinished"):
        break
    time.sleep(1.5)

# 10. Book (HELD, unpaid, unconfirmed) -------------------------------------------
r = session.post(f"{BASE_URL}/backend/Hotels/Book", params={
    "hotelUkey": refreshed["hotelUkey"], "searchToken": one_hotel_token,
    "roomId": refreshed["roomId"], "Language": "He", "afterOneHotelSearch": "true",
}).json()
print(f"Held OrderId: {r['orderId']}  totalPrice={r.get('totalPrice')} {r.get('currency')}")

# Step 11 (BookComplete) intentionally NOT called here - see Booking.md.
```

---

## curl

Raw sequential requests — run one, read the JSON response, copy the value you need into the matching shell variable, run the next. No JSON parsing shown here for brevity; use `jq` in a real script.

```bash
BASE_URL="$V23_BASE_URL"
CLIENT_USER="$V23_CLIENT_USER"
CLIENT_PASS="$V23_CLIENT_PASS"

# 1. GetAPIBearer
BEARER=$(curl -s -X GET "$BASE_URL/backend/Account/GetAPIBearer" -u "$CLIENT_USER:$CLIENT_PASS" | tr -d '"')

# 2. GetGooglePrediction
curl -s -X POST "$BASE_URL/backend/Utils/GetGooglePrediction" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d '{"query": "Berlin, Germany", "prefix": "htl"}'
# -> take googleResponse.predictions[0].place_id
PLACE_ID="..."

# 3. GetGooglePredictionDetails
curl -s -X POST "$BASE_URL/backend/Utils/GetGooglePredictionDetails" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d "{\"placeId\": \"$PLACE_ID\"}"
# -> take city / countryCode / lat / lon from googleResponse.result
CITY="..." ; COUNTRY_CODE="..." ; LAT="..." ; LON="..."

# 4. BeginHotelSearch
curl -s -X POST "$BASE_URL/backend/Hotels/BeginHotelSearch" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d "{\"checkIn\": \"2026-10-08\", \"checkOut\": \"2026-10-11\", \"starRating\": 0, \
       \"nationality\": \"IL\", \"searchRadius\": 8, \"roomsString\": \"2;\", \"recaptchaToken\": \"\", \
       \"city\": \"$CITY\", \"id\": \"$COUNTRY_CODE\", \"lat\": $LAT, \"lon\": $LON}"
# -> searchToken, sysToken
SEARCH_TOKEN="..." ; SYS_TOKEN="..."

# 5. GetHotels - call repeatedly (every 1-2s) until poolingFinished=true
curl -s -X POST "$BASE_URL/backend/Hotels/GetHotels" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d "{\"searchToken\": \"$SEARCH_TOKEN\", \"sysToken\": \"$SYS_TOKEN\"}"
# -> pick a hotel -> hotelUkey ; roomClasses[].hotelRooms[0].bToken ; item.hotelItemCode
HOTEL_UKEY="..." ; ROOM_BTOKEN="..." ; HOTEL_ITEM_CODE="..."

# 6. HotelInfo (query params, no body)
curl -s -X POST "$BASE_URL/backend/Hotels/HotelInfo" -G \
  -H "Authorization: Bearer $BEARER" \
  --data-urlencode "searchToken=$SEARCH_TOKEN" \
  --data-urlencode "hotelUkey=$HOTEL_UKEY" \
  --data-urlencode "RoomBToken=$ROOM_BTOKEN"

# 7. ChargeConditions
curl -s -X POST "$BASE_URL/backend/Hotels/ChargeConditions" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d "{\"searchToken\": \"$SEARCH_TOKEN\", \"roomBTokenList\": [\"$ROOM_BTOKEN\"], \"language\": \"He\"}"

# 8. BeginOneHotelSearch
curl -s -X POST "$BASE_URL/backend/Hotels/BeginOneHotelSearch" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d "{\"searchToken\": \"$SEARCH_TOKEN\", \"hotels\": [{\"roomBToken\": \"$ROOM_BTOKEN\", \
       \"hotelItemCode\": \"$HOTEL_ITEM_CODE\", \"multiRoomsBTokens\": []}]}"
# -> secondary searchToken
ONE_HOTEL_TOKEN="..."

# 9. GetOneHotelSearchData - poll until poolingFinished=true
curl -s -X POST "$BASE_URL/backend/Hotels/GetOneHotelSearchData" \
  -H "Authorization: Bearer $BEARER" -H "Content-Type: application/json" \
  -d "{\"searchToken\": \"$ONE_HOTEL_TOKEN\"}"
# -> refreshed roomId (rcUniqueKey); "" if none
ROOM_ID="..."

# 10. Book (query params, no body) - HELD, unpaid, unconfirmed
curl -s -X POST "$BASE_URL/backend/Hotels/Book" -G \
  -H "Authorization: Bearer $BEARER" \
  --data-urlencode "hotelUkey=$HOTEL_UKEY" \
  --data-urlencode "searchToken=$ONE_HOTEL_TOKEN" \
  --data-urlencode "roomId=$ROOM_ID" \
  --data-urlencode "Language=He" \
  --data-urlencode "afterOneHotelSearch=true"
# -> orderId (do NOT call BookComplete unless you mean to confirm a real booking)
```

---

## Postman

A ready-to-import collection is attached to this wiki: **[ClientAPI.postman_collection.json](ClientAPI.postman_collection.json)**.

1. Postman → **Import** → select the file (or paste its raw URL).
2. Open the collection → **Variables** tab → fill in `baseUrl`, `clientBasicUser`, `clientBasicPass`. Leave everything else blank — it's captured automatically.
3. Run requests **top to bottom**, in the numbered order (1. GetAPIBearer → … → 10. Book). Each request's *Tests* script captures the tokens/ids it returns (`bearerToken`, `searchToken`, `sysToken`, `oneHotelSearchToken`, `orderId`, …) into the collection's variables automatically, so the next request in the list already has what it needs.
4. Four fields must be copied in **by hand** after step 5 (GetHotels), since picking a hotel/room is a business decision the collection can't automate: `hotelUkey`, `roomBToken`, `roomId`, `hotelItemCode` — see the "picking a hotel" note on [Hotel Search](Hotel-Search).
5. Request **11. BookComplete** is included but should only be run deliberately — it confirms a real, chargeable booking. Fill in real guest `paxes` details first.

The collection's own description (visible in Postman) repeats this same walkthrough.

---

## .NET / C#

.NET 6+ console app using `HttpClient` and `System.Text.Json`. No third-party packages required.

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text;
using System.Text.Json;
using System.Text.Json.Nodes;

string baseUrl = (Environment.GetEnvironmentVariable("V23_BASE_URL")
    ?? throw new InvalidOperationException("Set V23_BASE_URL")).TrimEnd('/');
string clientUser = Environment.GetEnvironmentVariable("V23_CLIENT_USER")
    ?? throw new InvalidOperationException("Set V23_CLIENT_USER");
string clientPass = Environment.GetEnvironmentVariable("V23_CLIENT_PASS")
    ?? throw new InvalidOperationException("Set V23_CLIENT_PASS");
string userAgent = Environment.GetEnvironmentVariable("V23_USER_AGENT")
    ?? "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36";

using var http = new HttpClient { BaseAddress = new Uri(baseUrl) };
http.DefaultRequestHeaders.UserAgent.ParseAdd(userAgent);

// Finds the first property whose lower-cased name contains all given substrings -
// camelCase can lower-case acronym-heavy names (e.g. HTUKey) unpredictably.
static JsonNode? FindValue(JsonNode? obj, string[] substrings, out string? foundKey, bool recursive = false)
{
    foundKey = null;
    if (obj is not JsonObject o) return null;
    foreach (var (k, v) in o)
    {
        var lk = k.ToLowerInvariant();
        if (substrings.All(s => lk.Contains(s))) { foundKey = k; return v; }
    }
    if (recursive)
    {
        foreach (var (_, v) in o)
        {
            if (v is JsonObject)
            {
                var nested = FindValue(v, substrings, out var nk, true);
                if (nk != null) { foundKey = nk; return nested; }
            }
        }
    }
    return null;
}

// 1. GetAPIBearer -------------------------------------------------------------
var basicAuth = Convert.ToBase64String(Encoding.UTF8.GetBytes($"{clientUser}:{clientPass}"));
var bearerReq = new HttpRequestMessage(HttpMethod.Get, "backend/Account/GetAPIBearer");
bearerReq.Headers.Authorization = new AuthenticationHeaderValue("Basic", basicAuth);
var bearerResp = await http.SendAsync(bearerReq);
bearerResp.EnsureSuccessStatusCode();
var bearerRaw = await bearerResp.Content.ReadAsStringAsync();
string bearer = bearerRaw.StartsWith('"') ? JsonSerializer.Deserialize<string>(bearerRaw)! : bearerRaw.Trim();

http.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", bearer);

// 2-3. Destination search -------------------------------------------------------
var predResp = await http.PostAsJsonAsync("backend/Utils/GetGooglePrediction",
    new { query = "Berlin, Germany", prefix = "htl" });
var predJson = JsonNode.Parse(await predResp.Content.ReadAsStringAsync())!;
var googlePred = JsonNode.Parse(predJson["googleResponse"]!.GetValue<string>())!;
string placeId = googlePred["predictions"]![0]!["place_id"]!.GetValue<string>();

var detResp = await http.PostAsJsonAsync("backend/Utils/GetGooglePredictionDetails", new { placeId });
var detJson = JsonNode.Parse(await detResp.Content.ReadAsStringAsync())!;
var googleDet = JsonNode.Parse(detJson["googleResponse"]!.GetValue<string>())!;
var place = googleDet["result"]!;
var loc = place["geometry"]!["location"]!;
string countryCode = place["address_components"]!.AsArray()
    .First(c => c!["types"]!.AsArray().Any(t => t!.GetValue<string>() == "country"))!["short_name"]!.GetValue<string>();
string city = place["name"]?.GetValue<string>() ?? place["formatted_address"]!.GetValue<string>();
double lat = loc["lat"]!.GetValue<double>(), lon = loc["lng"]!.GetValue<double>();

// 4. BeginHotelSearch -------------------------------------------------------------
var checkIn = DateTime.Now.AddDays(30).ToString("yyyy-MM-dd");
var checkOut = DateTime.Now.AddDays(33).ToString("yyyy-MM-dd");
var beginResp = await http.PostAsJsonAsync("backend/Hotels/BeginHotelSearch", new
{
    checkIn, checkOut, starRating = 0, nationality = "IL", searchRadius = 8,
    roomsString = "2;", recaptchaToken = "", city, id = countryCode.ToUpperInvariant(), lat, lon,
});
var beginJson = JsonNode.Parse(await beginResp.Content.ReadAsStringAsync())!;
string searchToken = beginJson["searchToken"]!.GetValue<string>();
string sysToken = beginJson["sysToken"]!.GetValue<string>();

// 5. GetHotels (poll) ---------------------------------------------------------------
var hotels = new JsonArray();
var deadline = DateTime.UtcNow.AddSeconds(60);
while (DateTime.UtcNow < deadline)
{
    var r = await http.PostAsJsonAsync("backend/Hotels/GetHotels", new { searchToken, sysToken });
    var j = JsonNode.Parse(await r.Content.ReadAsStringAsync())!;
    foreach (var h in j["hotels"]?.AsArray() ?? new JsonArray())
        hotels.Add(h!.DeepClone());
    if (j["poolingFinished"]?.GetValue<bool>() == true) break;
    await Task.Delay(1500);
}

// Pick the first hotel/room with a usable hotelUkey/roomBToken
string? hotelUkey = null, roomBToken = null, hotelItemCode = null;
foreach (var hotel in hotels)
{
    var hUkey = FindValue(hotel, new[] { "ukey" }, out _);
    var roomClasses = FindValue(hotel, new[] { "roomclass" }, out _)?.AsArray();
    if (hUkey is null || roomClasses is null) continue;
    var item = FindValue(hotel, new[] { "item" }, out _);
    hotelItemCode = item is not null ? FindValue(item, new[] { "code" }, out _)?.GetValue<string>() : null;

    foreach (var room in roomClasses)
    {
        var hotelRooms = FindValue(room, new[] { "hotelroom" }, out _)?.AsArray();
        if (hotelRooms is null || hotelRooms.Count == 0) continue;
        var btoken = FindValue(hotelRooms[0], new[] { "token" }, out _);
        if (btoken is null) continue;
        hotelUkey = hUkey.GetValue<string>();
        roomBToken = btoken.GetValue<string>();
        break;
    }
    if (roomBToken is not null) break;
}
if (hotelUkey is null || roomBToken is null)
    throw new InvalidOperationException("No bookable hotel/room found for this search");

// 6-7. HotelInfo / ChargeConditions (optional, informational) ------------------------
await http.PostAsync(
    $"backend/Hotels/HotelInfo?searchToken={Uri.EscapeDataString(searchToken)}" +
    $"&hotelUkey={Uri.EscapeDataString(hotelUkey)}&RoomBToken={Uri.EscapeDataString(roomBToken)}",
    content: null);
await http.PostAsJsonAsync("backend/Hotels/ChargeConditions",
    new { searchToken, roomBTokenList = new[] { roomBToken }, language = "He" });

// 8. BeginOneHotelSearch ----------------------------------------------------------------
var oneResp = await http.PostAsJsonAsync("backend/Hotels/BeginOneHotelSearch", new
{
    searchToken,
    hotels = new[] { new { roomBToken, hotelItemCode = hotelItemCode ?? "", multiRoomsBTokens = Array.Empty<string>() } },
});
var oneJson = JsonNode.Parse(await oneResp.Content.ReadAsStringAsync())!;
string oneHotelToken = oneJson["searchToken"]!.GetValue<string>();

// 9. GetOneHotelSearchData (poll) + refresh selection ---------------------------------
string refreshedHotelUkey = hotelUkey, refreshedRoomBToken = roomBToken, refreshedRoomId = "";
deadline = DateTime.UtcNow.AddSeconds(60);
while (DateTime.UtcNow < deadline)
{
    var r = await http.PostAsJsonAsync("backend/Hotels/GetOneHotelSearchData", new { searchToken = oneHotelToken });
    var j = JsonNode.Parse(await r.Content.ReadAsStringAsync())!;
    var pool = j["hotels"]?.AsArray();
    if (pool is { Count: > 0 })
    {
        var hotelObj = FindValue(pool[0], new[] { "hotel" }, out _, recursive: true) ?? pool[0];
        var ukey = FindValue(hotelObj, new[] { "ukey" }, out _, recursive: true);
        var roomClasses = FindValue(hotelObj, new[] { "roomclass" }, out _, recursive: true)?.AsArray();
        var room = roomClasses is { Count: > 0 } ? roomClasses[0] : null;
        var btoken = room is not null ? FindValue(room, new[] { "token" }, out _) : null;
        var roomId = room is not null ? FindValue(room, new[] { "uniquekey" }, out _) : null;
        refreshedHotelUkey = ukey?.GetValue<string>() ?? refreshedHotelUkey;
        refreshedRoomBToken = btoken?.GetValue<string>() ?? refreshedRoomBToken;
        refreshedRoomId = roomId?.GetValue<string>() ?? "";
    }
    if (j["poolingFinished"]?.GetValue<bool>() == true) break;
    await Task.Delay(1500);
}

// 10. Book (HELD, unpaid, unconfirmed) --------------------------------------------------
var bookResp = await http.PostAsync(
    $"backend/Hotels/Book?hotelUkey={Uri.EscapeDataString(refreshedHotelUkey)}" +
    $"&searchToken={Uri.EscapeDataString(oneHotelToken)}&roomId={Uri.EscapeDataString(refreshedRoomId)}" +
    "&Language=He&afterOneHotelSearch=true",
    content: null);
var bookJson = JsonNode.Parse(await bookResp.Content.ReadAsStringAsync())!;
Console.WriteLine($"Held OrderId: {bookJson["orderId"]}  totalPrice={bookJson["totalPrice"]} {bookJson["currency"]}");

// Step 11 (BookComplete) intentionally NOT called here - see Booking.md.
```

### Notes for the C# example

- Targets **.NET 6+** (top-level statements, `System.Text.Json.Nodes`). For .NET Framework/older SDKs, swap in `Newtonsoft.Json.Linq.JObject` and `System.Net.Http.HttpClient` equivalents.
- `HotelInfo` and `Book` are `POST` with query-string parameters and **no body** — passed here as part of the URL, matching the raw HTTP contract (see [Hotel Details](Hotel-Details) and [Booking](Booking)).
- Add your own retry/backoff and `sessionExpired` handling per [Conventions & Error Handling](Conventions-and-Error-Handling) before using this in production.
