Returns an array of all available assessments.

`GET https://theorie-examen.training/api/v1/assessments`

## Response

Returns array of [`Assessment`](models/assessment).

```JavaScript
[
    {
        "id": 2,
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
        "text_direction": "ltr",
        "audio": false,
        "demo": false,
        "modified_at": "2019-07-03T12:06:38+00:00"
    },
    {
        "id": 4,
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
- There are currently only assessments supporting `nl` locale, and therefor also only `ltr` text directions.
- Categories are not embedded but a full list can be retrieved see [categories list](categories-list).
