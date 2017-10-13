Return a boolean value for a specific token to indicate is this token still usuable.

[`https://api.theorie-examen.training/v1/tokens/{token}/validate`](https://api.theorie-examen.training/v1/tokens/{token}/validate)

|||
-|-
Method | `GET`
Paginated | `No`
Supports Filtering | `No`

## Response

```JavaScript
{
    "valid": true
}
```

## Models and Properties

Property | Value type
-|-
**valid** | `boolean`

## Notes

- A token with the [token state](token-states) STATE_USED also returns true as being valid. However this is only valid for the user that changed the [token state](token-states) to STATE_USED (see the page for details).

---

#### [&laquo; Reference](reference)
