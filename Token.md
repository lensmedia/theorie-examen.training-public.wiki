Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9)
**state** | `int` | The [token state](token-states)
**used_at** | `string\|null` | String with the ISO 8601 time and date of when this token was used
**used_referrer** | `string\|null` | Referrer URL used when using this token, or null if not available
**used_for_assessment** | `object\|null` | The `id` and `uuid` of the [assessment](assessment) this token was used for
**expires_at** | `string\|null` | String with the ISO 8601 time and date of when this token is going to expire/has expired, or null if it has not been used yet