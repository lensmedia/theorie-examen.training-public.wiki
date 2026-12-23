Property | Value type | Details
-|-|-
**id** | `int` | The assessment number
**original_id** | `int` | The assessment number
**uuid** | `string` | The assessment's UUID, use this to store and reference an assessment
**title** | `string`
**description** | `string\|null`
**image** | `string\|null` | An URL to a thumbnail image
**categories** | `int[]` | An array of [category](categories-list) ID's (can be empty)
**chapters** | `string[]` | An array of chapters in the assessment (can be empty)
**locale** | `string` | ISO 639-1 format language (nl, en)
**country** | `string` | ISO 3166-1 alpha-2 format country the assessment is for (NL)
**text_direction** | `string` | Left to right (ltr) or right to left (rtl)
**audio** | `boolean` | True if this assessment contains audio (user can enable audio to read out text)
**demo** | `boolean` | True if this assessment can be run by using the token `demo`
**modified_at** | `string` | String with the ISO 8601 time and date of when the assessment was last modified

## Notes
- From 1 February 2027 `id` is a `string` with the same value as `uuid`, and `original_id` keeps the number. Store the `uuid`, in a field that holds text, and use it wherever an assessment is referenced.
- A number that is already stored converts to its `uuid` through `original_id` in the [assessments list](assessments-list). The `uuid` of an assessment never changes.