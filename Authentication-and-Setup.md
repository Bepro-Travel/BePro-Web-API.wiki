# Authentication & Setup

## Required headers on every request

| Header | Value |
|---|---|
| `Authorization` | `Bearer <token>` — required on every endpoint **except** `GetAPIBearer` itself |
| `User-Agent` | A real browser-like User-Agent string. Requests with a non-browser User-Agent can be blocked by the WAF. |
| `Content-Type` | `application/json` for all `POST` endpoints that take a JSON body |

## Step 1 — GetAPIBearer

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

## Swagger / OpenAPI reference

The backend publishes two Swagger documents:

| Document | Swagger JSON | Swagger UI | Contents |
|---|---|---|---|
| Client API | `/swagger/client/swagger.json` | **`/client-swagger`** | Exactly the endpoints described in this wiki |
| Full internal API | `/swagger/v1/swagger.json` | `/swagger` | The entire internal surface — not relevant to external partners |

Point your team at `{BASE_URL}/client-swagger` for an interactive, always-up-to-date view of request/response shapes alongside this wiki. Security scheme there is HTTP Bearer, matching this guide.

## Next step

Once you have a Bearer token, continue with [Destination Search](Destination-Search) to resolve a free-text destination into the coordinates `BeginHotelSearch` needs — or skip straight to [Hotel Search](Hotel-Search) if you already have `city`/`id`/`lat`/`lon` for the destination.

Before making your first real call, also read [Conventions & Error Handling](Conventions-and-Error-Handling) — every endpoint in this API follows the same response envelope and error/session conventions described there.
