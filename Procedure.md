The general procedure about what is required for eventually an end user to successfully run an assessment is detailed here.

### 1. Get a token

The first thing we need is to get a token. A token is a 32 character long hex (a-f, 0-9) code that grants access to play an assessment. These can be generated using our [Secured](https://secured.theorie-examen.training/transactions) page or automated with our API see the [Transactions generate documentation](api-transactions-generate).

### 2. Launch

We need to know what token will be used (and other options). For this we accept requests on our Web url (https://theorie-examen.training). If the proper values are given the assessment is launched. If for some reason access is denied the user is either sent back to a specific URL or to the referrer URL. Or if neither than an error is displayed.

For details on how to implement this and what is possible read our [launching](launching) page that explains the technical details.

### 3. End user has started

Once a user has started (successfully loaded up the javascript application) the token state is set to used. From this point on the token is valid for another 2 hours. This is done so that if something does fail (or the user accidentally refreshes) the token still works and they can start again.

### 4. End user finishes the assessment

The token stops working the moment a user finishes the assessment. There is a page/dialog in the assessment that asks the user to submit their answers. This is the point where the user completes the assessment and the token is invalidated, any reloads after this result in an 'invalid token' state. The user has not left the application at this moment and can review his/her answers that are then also explanation in further detail.

### 5. End user presses the close button

When a user decides to close the application (there is a specific exit button in the application) the user is returned to page as set in our launch options (as defined by the [options at launch](launching)).

## Technical Implementations

It would be great if this process was fully automated. Which is why our API exists, the following pages are mostly technical instructions and references on how to make this possible.

---

#### [&laquo; Getting started](getting-started) |  [API &raquo;](api)