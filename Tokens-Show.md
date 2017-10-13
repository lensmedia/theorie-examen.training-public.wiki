Returns a single token and its associated transaction.

[`https://api.theorie-examen.training/v1/tokens/{token}`](https://api.theorie-examen.training/v1/tokens/{token})

|||
-|-
Method | `GET`
Paginated | `No`
Supports Filtering | `No`

## Response

```JavaScript
{
    "_links": {
        "self": {
            "href": "/v1/tokens/b3263239bebfef8cba08df286bf5b8ae"
        },
        "validate": {
            "href": "/v1/tokens/b3263239bebfef8cba08df286bf5b8ae/validate"
        },
        "transaction": {
            "href": "/v1/transactions/98"
        },
        "transactions": {
            "href": "/v1/transactions"
        }
    },
    "token": "b3263239bebfef8cba08df286bf5b8ae",
    "state": 0,
    "_embedded": {
        "transaction": [
            {
                "_links": {
                    "self": {
                        "href": "/v1/transactions/98"
                    },
                    "tokens": {
                        "href": "/v1/transactions/98/tokens"
                    },
                    "transactions": {
                        "href": "/v1/transactions"
                    }
                },
                "id": 98,
                "timestamp": 1507885475,
                "billed": false,
                "tokens": {
                    "total": 1,
                    "state": [
                        1
                    ]
                }
            }
        ]
    }
}
```

## Models and Properties

### Token

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9).
**state** | `int` | The [token state](token-states).

### Transaction

Property | Value type | Details
-|-|-
**id** | `int`
**timestamp** | `int` | [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) of when this transaction was created, based on timezone.
**billed** | `boolean` | A boolean indicating if invoice has been sent on our end to account for all tokens in this transaction.
**tokens.total** | `int` | The total amount of tokens in this transaction.
**tokens.state** | `array[TOKEN_STATE:int]` | Keys are [token states](token-states) as mentioned above, the value is an integer representing the amount of tokens which have said state in the current transaction.

---

#### [&laquo; Reference](reference)
