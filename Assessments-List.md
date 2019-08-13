Returns an array of all available assessments.

`GET` [`https://theorie-examen.training/api/v1/assessments`](https://theorie-examen.training/api/v1/assessments)

## Response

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

## Models and Properties

### Assessments[]
Property | Value type | Details
-|-|-
**id** | `int`
**title** | `string`
**description** | `string\|null`
**image** | `string\|null` | An URL to a thumbnail image
**categories** | `int[]` | An array of [category](categories-list) ID's (can be empty)
**chapters** | `string[]` | An array of chapters in the assessment (can be empty)
**locale** | `string` | ISO 639-1 format language (nl, en)
**text_direction** | `string` | Left to right (ltr) or right to left (rtl)
**audio** | `boolean` | True if this assessment contains audio (user can enable audio to read out text)
**demo** | `boolean` | True if this assessment can be run by using the token `demo`
**modified_at** | `string` | String with the ISO 8601 time and date of when the assessment was last modified

## Notes
- The results of this array are in preferred order (they are manually ordered by our admins).
- There are currently only assessments supporting `nl` locale, and therefor also only `ltr` text directions.
- Categories are not embedded but a full list can be retrieved see [categories list](categories-list).
