`POST backend/Utils/GetGooglePrediction`

Before calling [`BeginHotelSearch`](BeginHotelSearch) you need a destination expressed as `city` / `id` / `lat` / `lon`. If your integration already has this (e.g. from your own city database), you can skip straight to [`BeginHotelSearch`](BeginHotelSearch). Otherwise, use this endpoint (and [`GetGooglePredictionDetails`](GetGooglePredictionDetails)) to turn free-text user input (e.g. *"Berlin, Germany"*) into that data, via a Google Places proxy.

This endpoint is rate-limited — see [Conventions & Error Handling](Conventions-and-Error-Handling#rate-limiting).

Turns free-text destination input into a list of Google Places autocomplete candidates.

**Request body**

| Field | Type | Notes |
|---|---|---|
| `query` | string | The free-text the user typed, e.g. `"Berlin, Germany"`. |
| `prefix` | string | Scoping hint for the prediction type. The internal frontend always sends `"htl"` for hotel searches. |

**Response**

| Field | Type | Notes |
|---|---|---|
| `hasErrors` / `errorMessage` | see [Conventions](Conventions-and-Error-Handling) | |
| `googleResponse` | string | The raw Google Places Autocomplete response, as a JSON **string** — parse it client-side. Its `predictions` array is what you need next. |

**Example request**

```json
POST backend/Utils/GetGooglePrediction
{ "query": "Berlin", "prefix": "htl" }
```

**Example response**
```json
{
	"googleResponse": {
		"predictions": [
			{
				"description": "Berlin, Germany",
				"matched_substrings": [
					{
						"length": 3,
						"offset": 0
					}
				],
				"place_id": "ChIJAVkDPzdOqEcRcDteW0YgIQQ",
				"reference": "ChIJAVkDPzdOqEcRcDteW0YgIQQ",
				"structured_formatting": {
					"main_text": "Berlin",
					"main_text_matched_substrings": [
						{
							"length": 3,
							"offset": 0
						}
					],
					"secondary_text": "Germany"
				},
				"terms": [
					{
						"offset": 0,
						"value": "Berlin"
					},
					{
						"offset": 8,
						"value": "Germany"
					}
				],
				"types": [
					"geocode",
					"locality",
					"political"
				]
			},
			{
				"description": "Bermuda",
				"matched_substrings": [
					{
						"length": 3,
						"offset": 0
					}
				],
				"place_id": "ChIJpbBohp4TLYoRvLiZLMf93zw",
				"reference": "ChIJpbBohp4TLYoRvLiZLMf93zw",
				"structured_formatting": {
					"main_text": "Bermuda",
					"main_text_matched_substrings": [
						{
							"length": 3,
							"offset": 0
						}
					]
				},
				"terms": [
					{
						"offset": 0,
						"value": "Bermuda"
					}
				],
				"types": [
					"country",
					"geocode",
					"political"
				]
			},
			{
				"description": "Bergamo, Province of Bergamo, Italy",
				"matched_substrings": [
					{
						"length": 3,
						"offset": 0
					}
				],
				"place_id": "ChIJc65ivBFRgUcR0aTlC4_LL9M",
				"reference": "ChIJc65ivBFRgUcR0aTlC4_LL9M",
				"structured_formatting": {
					"main_text": "Bergamo",
					"main_text_matched_substrings": [
						{
							"length": 3,
							"offset": 0
						}
					],
					"secondary_text": "Province of Bergamo, Italy"
				},
				"terms": [
					{
						"offset": 0,
						"value": "Bergamo"
					},
					{
						"offset": 9,
						"value": "Province of Bergamo"
					},
					{
						"offset": 30,
						"value": "Italy"
					}
				],
				"types": [
					"geocode",
					"locality",
					"political"
				]
			},
			{
				"description": "Bergen, Norway",
				"matched_substrings": [
					{
						"length": 3,
						"offset": 0
					}
				],
				"place_id": "ChIJd312ZkkNOUYRCAretD6gQp4",
				"reference": "ChIJd312ZkkNOUYRCAretD6gQp4",
				"structured_formatting": {
					"main_text": "Bergen",
					"main_text_matched_substrings": [
						{
							"length": 3,
							"offset": 0
						}
					],
					"secondary_text": "Norway"
				},
				"terms": [
					{
						"offset": 0,
						"value": "Bergen"
					},
					{
						"offset": 8,
						"value": "Norway"
					}
				],
				"types": [
					"geocode",
					"locality",
					"political"
				]
			},
			{
				"description": "Bern, Switzerland",
				"matched_substrings": [
					{
						"length": 3,
						"offset": 0
					}
				],
				"place_id": "ChIJdxs61MA5jkcRmmVXBP5fVcs",
				"reference": "ChIJdxs61MA5jkcRmmVXBP5fVcs",
				"structured_formatting": {
					"main_text": "Bern",
					"main_text_matched_substrings": [
						{
							"length": 3,
							"offset": 0
						}
					],
					"secondary_text": "Switzerland"
				},
				"terms": [
					{
						"offset": 0,
						"value": "Bern"
					},
					{
						"offset": 6,
						"value": "Switzerland"
					}
				],
				"types": [
					"geocode",
					"locality",
					"political"
				]
			}
		],
		"status": "OK"
	},
	"hasErrors": false,
	"errorMessage": null
}
```

From the parsed `googleResponse`, take the `place_id` of the prediction the user selected (or the first one, if you're not presenting a picklist):

```json
{ "predictions": [ { "description": "Berlin, Germany", "place_id": "ChIJAVkDPzdOqEcRcDteb9zeM8U", ... } ] }
```

**Screenshot Example**

<img alt="image" src="https://github.com/user-attachments/assets/fbb38819-a862-4749-9c72-31aea852dbd8" />


***


Continue with [`GetGooglePredictionDetails`](GetGooglePredictionDetails).
