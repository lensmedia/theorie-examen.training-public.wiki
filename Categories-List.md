Returns an array of all categories, these can be recursive (they are not at the moment). However they are sorted in a way that if you loop through it the current parent should have already been processed.

`GET` [`https://theorie-examen.training/api/v1/categories`](https://theorie-examen.training/api/v1/categories)

## Response

```JavaScript
[
    {
        "id": 1,
        "title": "B",
        "description": "Personenauto",
        "image": null,
        "parent": null,
        "priority": 1
    },
    {
        "id": 2,
        "title": "A",
        "description": "Motorfiets",
        "image": null,
        "parent": null,
        "priority": 2
    },
    {
        "id": 3,
        "title": "AM",
        "description": "Bromfiets",
        "image": null,
        "parent": null,
        "priority": 3
    }
]
```

## Models and Properties

### Categories[]
Property | Value type | Details
-|-|-
**id** | `int`
**title** | `string`
**description** | `string\|null`
**image** | `string\|null` | Thumbnail image for this category.
**parent** | `int\|null` | The ID of the parent category.
**priority** | `int` | Sorting priority.


## Notes
- A single assessment can have multiple (or even no) categories assigned to it.
