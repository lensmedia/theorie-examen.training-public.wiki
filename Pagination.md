Some resources are paginated (when exceeding the limit) when they are returned. An example of this is:

```JavaScript
{
    "_links": {
        "self": {
            "href": "/v1/transactions/67/tokens?page=2"
        },
        "first": {
            "href": "/v1/transactions/67/tokens"
        },
        "previous": {
            "href": "/v1/transactions/67/tokens"
        },
        "next": {
            "href": "/v1/transactions/67/tokens?page=3"
        },
        "last": {
            "href": "/v1/transactions/67/tokens?page=3"
        },
        "transaction": {
            "href": "/v1/transactions/67"
        }
    },
    "limit": 100,
    "count": 100,
    "total": 250,
    "_embedded": {
        "transaction": {
            "_links": {
                "self": {
                    "href": "/v1/transactions/67"
                },
                "tokens": {
                    "href": "/v1/transactions/67/tokens"
                },
                "transactions": {
                    "href": "/v1/transactions"
                }
            },
            "id": 67,
            "timestamp": 1507553932,
            "billed": false,
            "tokens": {
                "total": 250,
                "state": [
                    250
                ]
            }
        },
        "tokens": [
            {
                "_links": {
                    "self": {
                        "href": "/v1/tokens/059eabda8937df4a7ec576bea3569a6e"
                    },
                    "validate": {
                        "href": "/v1/tokens/059eabda8937df4a7ec576bea3569a6e/validate"
                    }
                },
                "token": "059eabda8937df4a7ec576bea3569a6e",
                "state": 0
            }

            ...
        ]
    }
}
```
In this case the tokens are the paginated resource. When pagination is supported there is only one resource embedded for which the pagination is assigned. However there can be multiple other resources embedded as well, however the paginated one should be pretty obvious as its usually related to URL that has been requested.

## Links

A paginated resource also has some extra links to guide you through the pages.

- `first` &mdash; A link to the first page in the collection.
- `previous` &mdash; A link to the previous page (when available, otherwise it is omitted).
- `next` &mdash; A link to the next page (when available, otherwise it is omitted).
- `last` &mdash; A link to the last page for this collection.

_note: if there is only **one** page (not enough items in the collection to exceed the limit) none of these links are shown._

## Properties

All paginated resources have the following properties:

Property | Value type | Details
-|-|-
**limit** | `int` | The maximum amount of results on each page.
**count** | `int` | The actual amount of results.
**total** | `int` | The total count of results (across all pages).

---

#### [&laquo; Reference](reference.md)
