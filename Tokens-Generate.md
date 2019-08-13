Returns a new transaction with the specified amount of tokens. If no amount is specified ([`https://theorie-examen.training/api/v1/tokens/generate`](https://theorie-examen.training/api/v1/tokens/generate)) the default of 1 token is returned. Though this value is not set in stone so you might want to specify the amount anyways just to make it static.

`GET` [`https://theorie-examen.training/api/v1/tokens/generate/{amount}`](https://theorie-examen.training/api/v1/tokens/generate/{amount})

## Response

```JavaScript
{
    "id": 40,
    "tokens": [
        {
            "id": 636,
            "token": "7a789977b26f403ea8177fe301cb24ef"
        },
        {
            "id": 637,
            "token": "adc06c5d0a26429c81c3061a472bfee4"
        },
        {
            "id": 638,
            "token": "35e5402c3279475db828b05ecf1334fd"
        },

        ...

    ]
}
```

## Models and Properties

### Transaction

Property | Value type | Details
-|-|-
**id** | `int` | Transaction ID.
**tokens** | [`Token[]`](#token)

### Token

Property | Value type | Details
-|-|-
**token** | `string` | A UUID V4, 32 character long hex string (a-f, 0-9).
