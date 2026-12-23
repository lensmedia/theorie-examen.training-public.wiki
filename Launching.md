For reference and testing I have left one of my development [test pages](https://theorie-examen.training/test) online.

This can be used with a valid token (2nd input) to launch a specific assessment. The page source is also how you as an affiliate would send a user from the affiliate side to our assessment playback page with all the data we need.

In this document the possibilities are outlined (this is also noted with comments in the source).

## Launching an assessment

To view our JS application you need a valid token these can be generated using our API.

The assessment is by `uuid` or ID, if you just want to test use the default value of 2 this one will always be available (even on developer/ test accounts). For now all assessments are also available to test accounts but this will be limited in the future.

### Options

#### Action and method

The form action is the assessment playback location and should be `https://theorie-examen.training`

The form method can be both POST and GET however POST is preferred as it avoids tinkering with values in the address bar.

#### 1. Assessment

The assessment argument has the value of the `uuid` of the assessment you wish to play, these [can be found using our API](assessments-list). The assessment ID is accepted as well.

#### 2. Token

The token argument represents a valid token to be used.

#### 3. Affiliate
##### 3.1. Callbacks

For affiliate we implemented callback urls, these URL's are used to guide the user back and log data.

###### 3.1.1. Analytics

Once a user successfully completes his assessment analytics data (and [custom data](#32-data)) is sent back to this url. Note that [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) has to be enabled as it is posted from our domain (should always be `test.theorie-examen.training` or `theorie-examen.training`) back to yours.

***note** if this url is provided and the request fails the user is thrown out of the application and sent towards the [error](#313-error) page.*

An example of what is returned (sent as post request) in JSON is:
```JavaScript
{
    "mapped_score": "65",
    "achieved_score": "27",
    "passed": "false",
    "subject_errors": {
        "JG": "15",
        "KG": "4",
        "Q": "1",
        "A": "1",
        "Z": "1",
        "G": "1",
        "U": "2",
        "X": "1",
        "O": "1",
        "K": "2",
        "W": "1",
        "Y": "1",
        "C": "1",
        "M": "4",
        "T": "1",
        "N": "1",
        "J": "1"
    },
    "data": {
        "custom_analytics_callback_userid": "this_is_a_bad_user_id"
    }
}
```

###### 3.1.2. Success

When a user successfully finishes and closes an assessment he is redirected to this URL.

###### 3.1.3. Error

If anything fails (authentication, error in our JS application, etc.) or the users closes the assessment before completing it, the user is redirected to this URL. This URL is also triggered when the analytics data POST on our side gets an error response code.

##### 3.2. Data

Additional data can be specified in this as array format. This data will be sent back along side with the [analytics data](#311-analytics) POST. This can be used to eg. track what analytics data belongs to what user, etc.

##### 3.3 Stylesheets

Additional stylesheets can be loaded during the playback of our assessment. These can be used to override our styles. However note that the sheets are not developed with this in mind and some changes can be very tedious to do properly. But if there is a real need for this contact us and maybe we can work something out for sharing the original [Sass](http://sass-lang.com/) source files, or at least none minified versions of our css files.

###### 3.3.1 Theming

To create your own color theme you can fork https://github.com/lensmedia/itec-theme and use our webpack/sass setup to quickly change the colors.

##### 3.4 GTM

You can also send along a Google Tag Manager id if you would like to do some cross domain tracking.

### Example

All in all an example of something you as an affiliate would use could look like:

```HTML
<html>
	<form action="https://theorie-examen.training" method="POST">
		<input type="hidden" name="assessment"
			value="5e0c1f6a-3b7d-4c52-9a41-7f2d8e6b1c03" />

		<input type="hidden" name="token"
			value="a23a873f8547141bc7b0247b2c3ff448" />

		<input type="hidden" name="affiliate[callback][analytics]"
			value="https://my-affiliate-website.com/log-analytics" />

		<input type="hidden" name="affiliate[callback][success]"
			value="https://my-affiliate-website.com/assessment_success.html" />

		<input type="hidden" name="affiliate[callback][error]"
			value="https://my-affiliate-website.com/assessment_error.html" />

		<input type="hidden" name="affiliate[data][user_id]"
			value="42" />

		<input type="hidden" name="affiliate[data][some_extra_custom_data]"
			value="Life, the universe and everything." />

		<input type="hidden" name="affiliate[stylesheets][]"
			value="https://my-affiliate-website.com/assets/assessment-style.css" />

		<input type="hidden" name="affiliate[gtm]"
			value="GTM-HELLOWD" />

		<button>Begin</button>
	</form>
</html>
```

### Debugging
Since the (example) exams are quite long, we added some "cheat codes" so you don't have to fill out everything. You can type one of these at any moment when the exam UI is loaded:
* `ik heb geen zin meer` This fills in any unanswered questions as correct.
* `doe maar wat` This fills in any unanswered questions with a random answer.
* `het is wel goed zo` This just submits the exam with the current answers without having to go through all of the questions.

If at some point your missing a feature/ find a bug please use the GitHub issue tracker for this repository.