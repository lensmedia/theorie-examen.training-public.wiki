Returns a single transaction.

[`https://api.theorie-examen.training/v1/transactions/{id}`](https://api.theorie-examen.training/v1/transactions/{id})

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
            "href": "/v1/transactions/75"
        },
        "tokens": {
            "href": "/v1/transactions/75/tokens"
        },
        "transactions": {
            "href": "/v1/transactions"
        }
    },
    "id": 75,
    "timestamp": 1507880189,
    "billed": false,
    "tokens": {
        "total": 1,
        "state": [
            1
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
**billed** | `boolean` | A boolean indicating if invoice has been sent on our end to account for all tokens in this transaction.
**tokens.total** | `int` | The total amount of tokens in this transaction.
**tokens.state** | `array[TOKEN_STATE:int]` | Keys are [token states](token-states) as mentioned above, the value is an integer representing the amount of tokens which have said state in the current transaction.

## Notes

- tokens.state is an associative array of [token states](token-states) as key, however the serializer has some issues with just having the '0' index. Therefor when there are just valid tokens in the results it is serialized as an array, but when there is something else it turns into an object. However in PHP when using `json_decode(..., true)` to force an array result one could just use `$result[$stateKey]` to get the proper name.

---

#### [&laquo; Reference](reference)
