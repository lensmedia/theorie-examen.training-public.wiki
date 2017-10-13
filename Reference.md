Here is a list of the API end points that are accessible. Each of these have their own page here in the documentation with extra details. All public actions (so far) are performed using GET requests.

## End points

_note: most of these are not required, because of that the most common are marked bold._

- Assessments
	- [**/v1/assessments**](assessments-list) &mdash; Shows a list of available assessments.
	- [/v1/assessments/{id}](assessments-show) &mdash; Show a single assessment.
	- [**/v1/assessments/categories**](assessments-categories) &mdash; A list of all possible categories we have assigned to various assessments.
- Transactions
	- [/v1/transactions](transactions-list) &mdash; Shows a list of previous transactions.
	- [/v1/transactions/{id}](transactions-show) &mdash; Show a single transaction without their related tokens.
	- [/v1/transactions/{id}/tokens](transactions-tokens) &mdash; Show a single transaction with all related tokens.
	- [**/v1/transactions/generate/{amount}**](transactions-generate) &mdash; Generate a specified (or one) token transaction.
- Tokens
	- [/v1/tokens/{token}](tokens-show) &mdash; Show the details of a single token.
	- [/v1/tokens/{token}/validate](tokens-validate) &mdash; Get validation state for a specific token (is this token valid, right now).

## Notes

Each of those pages follow the following format:

A description.

`URL` _&mdash; The location for the request._

- Method _&mdash; The request method required for this end point._
- Paginated _&mdash; Is this resource divided into multiple pages (where needed) (see [pagination details](pagination) for more information)._
- Supports Filtering _&mdash; Does this end point support filtering/ searching (see [filtering details](filtering) for more information)._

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

---

#### [&laquo; API](api)
