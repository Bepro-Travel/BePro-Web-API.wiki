`GET backend/Account/GetAPIBearer`

Exchanges your Basic Auth credentials for a Bearer JWT. This is the only endpoint that does **not** require a prior Bearer token — it is explicitly anonymous (`[AllowAnonymous]`), and CORS-open.

**How to call it**: send an HTTP `Authorization: Basic <base64(CLIENT_USER:CLIENT_PASS)>` header. Do **not** send a Bearer token on this call.

> The `user`/`password` query-string parameters that appear on this endpoint in Swagger are not actually used for authentication — the real check is the `Authorization: Basic ...` header, validated against a single shared credential pair configured for your account. Send the header; the query parameters can be left as-is or omitted.

**Response**: the JWT as a **plain string** (not wrapped in JSON), e.g.:
```
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```
Take this value and send `Authorization: Bearer <value>` on every other call.

**Failure**: if the Basic Auth credentials are missing or invalid, the response is HTTP `401` with an empty body and a `WWW-Authenticate: Basic` header.

**Token lifetime**: the token represents a fixed technical account configured for your integration (not a per-end-user login) and is long-lived. Request a new one only when a call starts returning `401`, not before every request — there is no need to re-authenticate per search.

See [Authentication & Setup](Authentication-and-Setup) for the headers required on every other call.

Continue with [`GetGooglePrediction`](GetGooglePrediction) to resolve a free-text destination, or skip straight to [`BeginHotelSearch`](BeginHotelSearch) if you already have `city`/`id`/`lat`/`lon` for the destination.

## Example

**Request**

```bash
curl \
  --request GET \
  --url 'https://your_company.beprotravel.com/backend/Account/GetAPIBearer' \
  --user 'CLIENT_USER:CLIENT_PASS' \
  --header 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36'
```

**Response**

```
eyJhbGciOiJ..JWT Token Body...G2pnMn4lgJhg
```

**Postman Example:**
<img width="1473" height="681" alt="image" src="https://github.com/user-attachments/assets/78125aff-a165-44a0-b31b-acc505376524" />
