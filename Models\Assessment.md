# Assessments

Property | Value type | Details
-|-|-
**id** | `int`
**title** | `string`
**description** | `string\|null`
**image** | `string\|null` | An URL to a thumbnail image
**categories** | `int[]` | An array of [category](categories-list) ID's (can be empty)
**chapters** | `string[]` | An array of chapters in the assessment (can be empty)
**locale** | `string` | ISO 639-1 format language (nl, en)
**text_direction** | `string` | Left to right (ltr) or right to left (rtl)
**audio** | `boolean` | True if this assessment contains audio (user can enable audio to read out text)
**demo** | `boolean` | True if this assessment can be run by using the token `demo`
**modified_at** | `string` | String with the ISO 8601 time and date of when the assessment was last modified