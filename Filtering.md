Resources that support filters can be filtered (searched) to reduce the results returned. The implementation for this is fairly basic but its enough for now.

To use filters one can add query parameters to URL representing the property names and a value, some examples:

## String properties

String properties can be filtered with support for wildcards.

- `/v1/assessments?locale=nl` &mdash; returns all assessments with the locale set to `nl`
- `/v1/assessments?title=examen 1` &mdash; returns all assessments with the title set to `examen 1`
- `/v1/assessments?chapters=*proef*` &mdash; returns all assessments where a chapter matches `proef` (see [nested properties](#nested-properties)).

### Numeric properties

Numeric properties are special in because they can be prefixed with comparison operators:
- `>` &mdash; Larger than ...
- `>=` &mdash; Larger or equal to ...
- `<` &mdash; Smaller than ...
- `<=` &mdash; Smaller or equal to ...
- `<>` &mdash; Not equal to ...

One example of using this would be the timestamp:
- `/v1/transactions?timestamp=>=1483228800` &mdash; would return all transactions since 2017

### Nested properties

Filtering for nested properties/ through arrays is not possible yet. But this is not an issue yet, as there really isn't any need for it. One exception is using wildcards on chapters as described above as this is stored as a flattened array in our database and not an actual relation.

### Null and boolean properties
To match null and boolean properties one would use `null`, `true` or `false`.

---

#### [&laquo; Reference](reference)
