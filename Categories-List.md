Returns an array of all categories, these can be recursive (they are not at the moment). However they are sorted in a way that if you loop through it the current parent should have already been processed.

`GET` [`https://theorie-examen.training/api/v1/categories`](https://theorie-examen.training/api/v1/categories)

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
