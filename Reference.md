Here is a list of the API end points that are accessible. Each of these have their own page here in the documentation with extra details. All public actions (so far) are performed using GET requests.

_note: most of these end points are not required, because of that the most common are marked bold._

_note: all URL's will assume a base URL of `https://theorie-examen.training/api/v1`._

## End points
Categories
- [**/categories**](categories-list) &mdash; Shows a list of available categories.

Assessments
- [**/assessments**](assessments-list) &mdash; Shows a list of available assessments.

Tokens
- [**/tokens/generate/{quantity}**](tokens-generate) &mdash; Generate a specified (or one) token transaction.
- [/tokens/{token}](tokens-show) &mdash; Show the details of a single token.

Transactions
- [/transactions](transactions-list) &mdash; Shows a list of previous transactions.
- [/transactions/{id}](transactions-show) &mdash; Shows the specified transaction details.

## Notes

Each of those pages follow the following format:

A description.

`URL` _&mdash; The location for the request._

- Method _&mdash; The request method required for this end point._

### Response

```JavaScript
{
	...

	// A full or partial (note the ...) response example.

	...
}
```

### Models and Properties

_A list of models and properties one can expect in the response._

### Notes

_Extra important information about the content of the response._
