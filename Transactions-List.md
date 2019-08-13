Returns an array of all previous transactions, this.. Should not be used.

`GET` [`https://theorie-examen.training/v1/api/transactions`](https://theorie-examen.training/v1/api/transactions)

## Response

```JavaScript
[
    {
        "id": 40,
        "created_at": "2019-08-13T09:50:58+00:00"
    },

    ...

]
```

## Models and Properties

### Transactions[]

Property | Value type | Details
-|-|-
**id** | `int`
**created_at** | `int` | String with the ISO 8601 time and date of when the transaction was created.
