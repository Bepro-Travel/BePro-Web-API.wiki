# Authentication & Setup

Start with [`GetAPIBearer`](GetAPIBearer) to exchange your Basic Auth credentials for a Bearer JWT — every other endpoint in this API requires that token.

## Required headers on every request

| Header | Value |
|---|---|
| `Authorization` | `Bearer <token>` — required on every endpoint **except** `GetAPIBearer` itself |
| `User-Agent` | A real browser-like User-Agent string. Requests with a non-browser User-Agent can be blocked by the WAF. |
| `Content-Type` | `application/json` for all `POST` endpoints that take a JSON body |

## Swagger / OpenAPI reference

The backend publishes two Swagger documents:

| Document | Swagger JSON | Swagger UI | Contents |
|---|---|---|---|
| Client API | `/swagger/client/swagger.json` | **`/client-swagger`** | Exactly the endpoints described in this wiki |
| Full internal API | `/swagger/v1/swagger.json` | `/swagger` | The entire internal surface — not relevant to external partners |

Point your team at `{BASE_URL}/client-swagger` for an interactive, always-up-to-date view of request/response shapes alongside this wiki. Security scheme there is HTTP Bearer, matching this guide.

## Next step

Once you have a Bearer token, continue with [`GetGooglePrediction`](GetGooglePrediction) to resolve a free-text destination into the coordinates `BeginHotelSearch` needs — or skip straight to [`BeginHotelSearch`](BeginHotelSearch) if you already have `city`/`id`/`lat`/`lon` for the destination.

Before making your first real call, also read [Conventions & Error Handling](Conventions-and-Error-Handling) — every endpoint in this API follows the same response envelope and error/session conventions described there.
