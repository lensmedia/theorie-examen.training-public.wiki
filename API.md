Our API tries to be a full REST API and it is based on the [hal+json draft](https://tools.ietf.org/html/draft-kelly-json-hal-08) specifications. Because of that it has links that should make it easy to navigate (in fact large parts of our secured area is runs on the same data and links to generate their pages and relations).

For example in our index ([https://api.theorie-examen.training/v1/](https://api.theorie-examen.training/v1/)) you would get a response like:
```JavaScript
{
    "_links": {
        "assessments": {
            "href": "/v1/assessments"
        },
        "transactions": {
            "href": "/v1/transactions"
        }
    }
}
```

The first thing anyone would probably want is to see a list of all available assessments so the user or you can pick which one he would like to use.

For that we can simply run a GET request to [`https://api.theorie-examen.training/v1/assessments`](https://api.theorie-examen.training/v1/assessments). And to see previous transactions, you guessed it [`https://api.theorie-examen.training/v1/transactions`](https://api.theorie-examen.training/v1/transactions).

Both will return a paginated response with the available assessments.

---

#### [&laquo; Procedure](procedure) |  [API Reference &raquo;](reference)
