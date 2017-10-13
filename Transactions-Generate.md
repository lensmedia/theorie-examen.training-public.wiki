## [`https://api.theorie-examen.training/v1/transactions/generate/{amount}`](https://api.theorie-examen.training/v1/transactions/generate/{amount})

Returns a new transaction with the specified amount of tokens. If no amount is specified ([`https://api.theorie-examen.training/v1/transactions/generate`](https://api.theorie-examen.training/v1/transactions/generate)) the default of 1 token is returned. Though this value is not set in stone so you might want to specify the amount anyways just to make it static.

|||
-|-
Method | `GET`
Paginated | `No`
Supports Filtering | `No`

### Why transactions

We chose transactions instead of loose tokens so eventually we could realize things like package deals etc.

But it can be useful even without that, you could work in batches and just track the tokens locally to limit the required amount of interactions with our API.

## Response

```JavaScript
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
    "tokens": {
        "total": 1
    },
    "_embedded": {
        "tokens": [
            [
                {
                    "_links": {
                        "self": {
                            "href": "/v1/tokens/b3263239bebfef8cba08df286bf5b8ae"
                        },
                        "validate": {
                            "href": "/v1/tokens/b3263239bebfef8cba08df286bf5b8ae/validate"
                        }
                    },
                    "token": "b3263239bebfef8cba08df286bf5b8ae",
                    "state": 0
                }
            ]
        ]
    }
}
```

## Models and Properties

### Transaction

Property | Value type | Details
-|-|-
**id** | `int`
**timestamp** | `int` | [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) of when this transaction was created, based on timezone.
**tokens.total** | `int` | The total amount of tokens in this transaction.

### Tokens[]

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9).
**state** | `int` | The [token state](token-states).
**transaction** | `int` | Associated transaction ID.

---

#### [&laquo; Reference](reference)
