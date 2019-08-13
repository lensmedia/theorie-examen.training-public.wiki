Returns a single transaction.

`GET` [`https://theorie-examen.training/api/v1/transactions/{id}`](https://theorie-examen.training/api/v1/transactions/{id})

## Response

```js
{
    "id": 40,
    "created_at": "2019-08-13T09:50:58+00:00",
    "tokens": [
        {
            "token": "7a789977b26f403ea8177fe301cb24ef",
            "state": 0,
            "used_at": null,
            "used_for_assessment": null
        },

        ...

    ]
}
```

## Models and Properties

### Transaction

Property | Value type | Details
-|-|-
**id** | `int`
**created_at** | `int` | String with the ISO 8601 time and date of when the transaction was created.
**tokens** | `Token[]`

### Token

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9).
**state** | `int` | The [token state](token-states)
**used_at** | `string\|null` | String with the ISO 8601 time and date of when this token was used
**used_for_assessment** | `int\|null` | The assessment ID this token was used for

