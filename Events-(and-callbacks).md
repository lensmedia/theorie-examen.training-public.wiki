# Events (and callbacks)

A user can set up a URL for event hooks so that when said event happens they get a HTTP request call with content.

This can be done by logging in to the secured area (https://test.theorie-examen.training/secured and https://theorie-examen.training/secured) using the same credentials as you use for everything else.

In the menu you can then select the edit account details option which opens the following screen:  
![image](https://user-images.githubusercontent.com/310006/89633573-532e4980-d8a4-11ea-9168-fb31a2e5c994.png)

* `Event callback URL` This is the URL where when an event triggers the request is sent to, the event name is appended to the request for ease like `someurl?event=token.used`.
* `Secret code` This is an optional secret code that will be appended to each request to further validate its origin. Resulting in an call to eg: `someurl?event=token.used&secret=very-secret-we-are`.
* `Ignore these events` If you like you can ignore specific events from the hooks, by default everything is enabled.

The request is sent as JSON with the content-type header and JSON as request content body.

Currently requests are sent with these events:

Type | Name | Description
-|-|-
`TokenEvent` | `token.used` | A tokens state changed to used.
`TokenEvent` | `token.invalidated` | A tokens state changed to invalidated.
`TokenEvent` | `token.removed` | A tokens state changed to removed.

# Models and Properties

## TokenEvent

Property | Value type | Details
-|-|-
**event** | `string` | The event triggered name.
**token** | [`Token`](#token) | The affected token instance.

## Token

Property | Value type | Details
-|-|-
**token** | `string` | A 32 character long hex string (a-f, 0-9)
**state** | `int` | The [token state](token-states)
**used_at** | `string\|null` | String with the ISO 8601 time and date of when this token was used
**used_referrer** | `string\|null` | Referrer URL used when using this token, or null if not available
**used_for_assessment** | `int\|null` | The assessment ID this token was used for
**expires_at** | `string\|null` | String with the ISO 8601 time and date of when this token is going to expire/has expired, or null if it has not been used yet