Returns a [paginated](pagination) array of all available assessments.

[`https://api.theorie-examen.training/v1/assessments`](https://api.theorie-examen.training/v1/assessments)

|||
-|-
Method | `GET`
Paginated | `Yes`
Supports Filtering | `Yes`

## Response

```JavaScript
{
    "_links": {
        "self": {
            "href": "/v1/assessments"
        },
        "categories": {
            "href": "/v1/assessments/categories"
        }
    },
    "limit": 25,
    "count": 4,
    "total": 4,
    "_embedded": {
        "assessments": [
            {
                "_links": {
                    "self": {
                        "href": "/v1/assessments/2"
                    }
                },
                "id": 2,
                "title": "Examen 1",
                "description": null,
                "image": "//theorie-examen.training/assessment/2/thumbnail.jpeg",
                "categories": [
                    1
                ],
                "chapters": [
                    "Proefvraag",
                    "Gevaarherkenning",
                    "Verkeerskennis en -inzicht"
                ],
                "locale": "nl",
                "audio": true,
                "demo": true
            },
            {
                "_links": {
                    "self": {
                        "href": "/v1/assessments/4"
                    }
                },
                "id": 4,
                "title": "Examen 2",
                "description": null,
                "image": null,
                "categories": [
                    2
                ],
                "chapters": [
                    "Gevaarherkenning",
                    "Verkeerskennis en -inzicht"
                ],
                "locale": "nl",
                "audio": true,
                "demo": false
            },

            ...

        ]
    }
}
```

## Models and Properties

### Assessments[]
Property | Value type | Details
-|-|-
**id** | `int`
**title** | `string`
**description** | `string\|null`
**image** | `string\|null` | An URL to a thumbnail image
**categories** | `int[]` | An array of [category](assessment-categories) ID's (can be empty)
**chapters** | `string[]` | An array of chapters in the assessment (can be empty)
**locale** | `string` | ISO 639-1 format language (nl, en)
**audio** | `boolean` | True if this assessment contains audio (user can enable audio to read out text)
**demo** | `boolean` | True if this assessment can be run by using the token `demo`

## Notes

- There are currently only assessments supporting `nl` locale.
- Categories are not embedded but a full list can be retrieved see [assessment category](assessment-categories).
