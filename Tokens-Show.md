Return the current state of one or more tokens.

`GET https://theorie-examen.training/api/v1/tokens/{token}`

To check multiple tokens at once use a comma separated list for `{token}`, eg:
`cb5aa24606c2489b8be466145f16750f,7d3b1d20b23442bbab9d886e594640cf,ba39d6b028774837b88185e023b5d3b4`

## Response

Returns a [`Token`](token) object (or null if not found).

```JavaScript
{
    "token": "7a789977b26f403ea8177fe301cb24ef",
    "state": 0,
    "used_at": "2019-07-03T12:07:41+00:00",
    "used_referrer": "http://test.theorie-examen.training/test,
    "used_for_assessment": {
        "id": 4,
        "uuid": "10b26347-8fdb-4f48-893b-3436e616fba5"
    },
    "expires_at": "2019-07-03T12:09:41+00:00"
}
```

## Response when checking multiple:

Returns a root object with quantity and an array of [`Token`](token).

```JavaScript
{
    "quantity": 5,
    "tokens": [
        {
            "token": "7d3b1d20b23442bbab9d886e594640cf",
            "state": 0,
            "used_at": null,
            "used_referrer": null,
            "used_for_assessment": null,
            "expires_at": null
        },
        {
            "token": "b0e4d521965d428d8dded49cd8f02792",
            "state": 0,
            "used_at": null,
            "used_referrer": null,
            "used_for_assessment": null,
            "expires_at": null
        },
        {
            "token": "ba39d6b028774837b88185e023b5d3b4",
            "state": 0,
            "used_at": null,
            "used_referrer": null,
            "used_for_assessment": null,
            "expires_at": null
        },
        ...
```
