Returns a single token and its associated transaction.

`GET` [`https://theorie-examen.training/api/v1/tokens/{token}`](https://theorie-examen.training/api/v1/tokens/{token})

## Response

```JavaScript
{
    "token": "7a789977b26f403ea8177fe301cb24ef",
    "transaction": {
        "id": 40
    },
    "state": 0,
    "used_at": "2019-07-03T12:07:41+00:00",
    "used_for_assessment": 4
}
```

## Models and Properties

### Token

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9).
**transaction** | [`Transaction`](#transaction)
**state** | `int` | The [token state](token-states)
**used_at** | `string\|null` | String with the ISO 8601 time and date of when this token was used
**used_for_assessment** | `int\|null` | The assessment ID this token was used for

### Transaction

Property | Value type | Details
-|-|-
**id** | `int` | Transaction ID associated with this token.