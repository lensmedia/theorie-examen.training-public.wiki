Returns an array of all categories, these can be recursive. However they are sorted in a way that if you loop through it the current parent should have already been processed.

[`https://api.theorie-examen.training/v1/assessments/categories`](https://api.theorie-examen.training/v1/assessments/categories)

|||
-|-
Method | `GET`
Paginated | `No`
Supports Filtering | `No`

## Response

```JavaScript
{
    "_links": {
        "assessments": {
            "href": "/v1/assessments"
        }
    },
    "_embedded": {
        "categories": [
            {
                "id": 4,
                "title": "Theorie",
                "description": null,
                "parent": null
            },
            {
                "id": 2,
                "title": "A",
                "description": null,
                "parent": 4
            },
            {
                "id": 3,
                "title": "AM",
                "description": null,
                "parent": 4
            },
            {
                "id": 1,
                "title": "B",
                "description": null,
                "parent": 4
            }
        ]
    }
}
```

## Models and Properties

### Categories[]
Property | Value type | Details
-|-|-
**id** | `int`
**title** | `string`
**description** | `string\|null`
**parent** | `int\|null` | The ID of the parent category.

## Notes

- A single assessment can have multiple (or even no) categories assigned to it.

---

#### [&laquo; Reference](reference)
