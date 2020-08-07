Return one or more tokens.

`GET https://theorie-examen.training/api/v1/tokens/{token}`

To check multiple tokens at once use a comma separated list for `{token}`, eg:
`cb5aa24606c2489b8be466145f16750f,7d3b1d20b23442bbab9d886e594640cf,ba39d6b028774837b88185e023b5d3b4,b0e4d521965d428d8dded49cd8f02792`

## Response

```JavaScript
{
    "token": "7a789977b26f403ea8177fe301cb24ef",
    "state": 0,
    "used_at": "2019-07-03T12:07:41+00:00",
    "used_referrer": "http://test.theorie-examen.training/test,
    "used_for_assessment": 4,
    "expires_at": "2019-07-03T12:09:41+00:00"
}
```

Response when checking multiple:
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

## Models and Properties

### Token

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9)
**state** | `int` | The [token state](token-states)
**used_at** | `string\|null` | String with the ISO 8601 time and date of when this token was used
**used_referrer** | `string\|null` | Referrer URL used when using this token, or null if not available
**used_for_assessment** | `int\|null` | The assessment ID this token was used for
**expires_at** | `string\|null` | String with the ISO 8601 time and date of when this token is going to expire/has expired, or null if it has not been used yet
