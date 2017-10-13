Returns a single assessment.

[`https://api.theorie-examen.training/v1/assessments/{id}`](https://api.theorie-examen.training/v1/assessments/{id})

|||
-|-
Method | `GET`
Paginated | `No`
Supports Filtering | `No`

### Response

```JavaScript
{
    "_links": {
        "self": {
            "href": "/v1/assessments/2"
        },
        "categories": {
            "href": "/v1/assessments/categories"
        }
    },
    "id": 2,
    "title": "Examen 1",
    "description": null,
    "image": "//theorie-examen.dev/assessment/2/thumbnail.jpeg",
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
    "public": true
}
```

### Models and Properties

#### Assessment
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

### Notes

- There are currently only assessments supporting `nl` locale.
- Categories are not embedded but a full list can be retrieved see [assessment category](assessment-categories).

---

#### [&laquo; Reference](reference)
