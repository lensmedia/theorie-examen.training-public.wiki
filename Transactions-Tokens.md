Returns a [paginated](pagination.md) array of all tokens belonging to a specific transaction.

[`https://api.theorie-examen.training/v1/transactions/{id}/tokens`](https://api.theorie-examen.training/v1/transactions/{id}/tokens)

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
            "href": "/v1/transactions/67/tokens"
        },
        "first": {
            "href": "/v1/transactions/67/tokens"
        },
        "next": {
            "href": "/v1/transactions/67/tokens?page=2"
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
            },
            {
                "_links": {
                    "self": {
                        "href": "/v1/tokens/705244383c4089f4df07c4d6fad63d1a"
                    },
                    "validate": {
                        "href": "/v1/tokens/705244383c4089f4df07c4d6fad63d1a/validate"
                    }
                },
                "token": "705244383c4089f4df07c4d6fad63d1a",
                "state": 0
            },

            ...
        ]
    }
}
```

## Models and Properties

### Tokens[]

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9).
**state** | `int` | The [token state](token-states).
**transaction** | `int` | Associated transaction ID.

### Transaction

Property | Value type | Details
-|-|-
**id** | `int`
**billed** | `boolean` | A boolean indicating if invoice has been sent on our end to account for all tokens in this transaction.
**timestamp** | `int` | [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) of when this transaction was created, based on timezone.
**tokens.total** | `int` | The total amount of tokens in this transaction.
**tokens.state** | `array[TOKEN_STATE:int]` | Keys are [token states](token-states) as mentioned above, the value is an integer representing the amount of tokens which have said state in the current transaction.

## Notes

- tokens.state is an associative array of [token states](token-states) as key, however the serializer has some issues with just having the '0' index. Therefor when there are just valid tokens in the results it is serialized as an array, but when there is something else it turns into an object. However in PHP when using `json_decode(..., true)` to force an array result one could just use `$result[$stateKey]` to get the proper name.

---

#### [&laquo; Reference](reference)
