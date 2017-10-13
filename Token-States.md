## Default
`const STATE_DEFAULT = 0`

The default state is when a token is valid, and not used in any way. However it may be assigned on your end.

## Used
`const STATE_USED = 1`

A token is flagged as used the moment our 'Web' section is loaded with the specified token. To avoid multiple at the same time uses the token is also binded to a session specific id for said user. This avoids eg. an entire classroom using the same token issue but still allows a 2 hour grace period (see [Expired](#expired)) for the same person to restart the assessment.

## Invalidated
`const STATE_INVALIDATED = 2`

A token is invalidated the moment an end user turns in his assessment in our javascript application. This occurs before the user has actually left the application. When an assessment is turned in there is time for reviewing given answers and reading additional explanations on the why an answer was good or bad.

## Expired
`const STATE_EXPIRED = 4`

If a token is not invalidated after its been used there is a 2 hour grace period before it expires, this is done so if any errors (our and user side) happens the user can still reload or whatever. Another use case is, it is used to avoid users reloading over and over just to start the assessment again.

## Removed
`const STATE_REMOVED = 8`

If for some reason the token was forcibly removed on our end, as of now this should not show up at all. However it might find some use in future updates.

---

#### [&laquo; Reference](reference.md)
