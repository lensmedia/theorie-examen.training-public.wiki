Returns an array of all categories, these can be recursive (they are not at the moment). However they are sorted in a way that if you loop through it the current parent should have already been processed.

`GET https://theorie-examen.training/api/v1/categories`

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

Returns array of [`Categories[]`](models/category).

## Notes
- A single assessment can have multiple (or even no) categories assigned to it.
