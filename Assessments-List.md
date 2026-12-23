Returns an array of all available assessments.

`GET https://theorie-examen.training/api/v1/assessments`

## Response

Returns array of [`Assessment`](Assessment).

```js
[
    {
        "id": 2,
        "original_id": 2,
        "uuid": "5e0c1f6a-3b7d-4c52-9a41-7f2d8e6b1c03",
        "title": "Examen 1",
        "description": null,
        "image": "https://test.theorie-examen.training/assessment/2/thumbnail.jpeg",
        "categories": [
            {
                "id": 1
            }
        ],
        "chapters": [
            "Proefvraag",
            "Gevaarherkenning",
            "Verkeerskennis en -inzicht"
        ],
        "locale": "nl",
        "country": "NL",
        "text_direction": "ltr",
        "audio": false,
        "demo": false,
        "modified_at": "2019-07-03T12:06:38+00:00"
    },
    {
        "id": 4,
        "original_id": 4,
        "uuid": "10b26347-8fdb-4f48-893b-3436e616fba5",
        "title": "Examen 2",
        "description": null,
        "image": "https://test.theorie-examen.training/assessment/4/thumbnail.jpeg",
        "categories": [
            {
                "id": 1
            }
        ],
        "chapters": [
            "Gevaarherkenning",
            "Verkeerskennis en -inzicht"
        ],
        "locale": "nl",
        "country": "NL",
        "text_direction": "ltr",
        "audio": false,
        "demo": false,
        "modified_at": "2019-07-03T12:07:41+00:00"
    },

    ...
]
```

## Notes
- The results of this array are in preferred order (they are manually ordered by our admins).
- There are currently only assessments supporting `nl` and `en` locale, and therefor also only `ltr` text directions.
- Categories are not embedded but a full list can be retrieved see [categories list](categories-list).
