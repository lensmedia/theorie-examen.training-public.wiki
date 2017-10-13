Returns a [paginated](pagination) array of all previous transactions.

[`https://api.theorie-examen.training/v1/transactions`](https://api.theorie-examen.training/v1/transactions)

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
            "href": "/v1/transactions"
        },
        "first": {
            "href": "/v1/transactions"
        },
        "next": {
            "href": "/v1/transactions?page=2"
        },
        "last": {
            "href": "/v1/transactions?page=2"
        }
    },
    "limit": 25,
    "count": 25,
    "total": 31,
    "_embedded": {
        "transactions": [
            {
                "_links": {
                    "self": {
                        "href": "/v1/transactions/96"
                    },
                    "tokens": {
                        "href": "/v1/transactions/96/tokens"
                    }
                },
                "id": 96,
                "timestamp": 1507880264,
                "billed": false,
                "tokens": {
                    "total": 1,
                    "state": [
                        1
                    ]
                }
            },
            {
                "_links": {
                    "self": {
                        "href": "/v1/transactions/95"
                    },
                    "tokens": {
                        "href": "/v1/transactions/95/tokens"
                    }
                },
                "id": 95,
                "timestamp": 1507880260,
                "billed": false,
                "tokens": {
                    "total": 2,
                    "state": {
                        "0": 1,
                        "2": 1
                    }
                }
            },

            ...

        ]
    }
}
```

## Models and Properties

### Transactions[]

Property | Value type | Details
-|-|-
**id** | `int`
**timestamp** | `int` | [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) of when this transaction was created, based on timezone.
**billed** | `boolean` | A boolean indicating if invoice has been sent on our end to account for all tokens in this transaction.
**tokens.total** | `int` | The total amount of tokens in this transaction.
**tokens.state** | `array[TOKEN_STATE:int]` | Keys are [token states](token-states) as mentioned above, the value is an integer representing the amount of tokens which have said state in the current transaction.

## Notes

- tokens.state is an associative array of [token states](token-states) as key, however the serializer has some issues with just having the '0' index. Therefor when there are just valid tokens in the results it is serialized as an array, but when there is something else it turns into an object. However in PHP when using `json_decode(..., true)` to force an array result one could just use `$result[$stateKey]` to get the proper name.

---

#### [&laquo; Reference](reference)
