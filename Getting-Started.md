There are three major sections in this project called _API_, _Secured_ and _Web_.

Our _API_ and _Secured_ section are protected with a username and password. Our secured section has a login form and our _API_ uses _Basic Authentication_. Our _Web_ section requires a valid token for playback that is passed in another way (just continue reading..).

*Note: While developing our test environment can be used for any of the URL's by using the `test` subdomain, eg: `https://test.theorie-examen.training/api/v1/`. Our test environment include incomplete/duplicate assessments and therefor would not work well in production.*

## Secured
> [https://theorie-examen.training/secured](https://theorie-examen.training/secured)

Our secured section is, for the most part, a graphical representation of our API with some extra management features. One can see a list of all available assessments, see token transactions etc. It is also used for administration purposes on our end.

*note: At this current moment it is only available in Dutch. Although translations are supported (for our secured section and the playback application) there is no English translations yet for any of the assessment content.*

## API
> [https://theorie-examen.training/api/v1/](https://theorie-examen.training/api/v1/)

The API can be used to fully automate the [playback procedure](procedure).

_Details about how to use and work with our API can be found in our [API documentation](api)._

## Web
> [https://theorie-examen.training](https://theorie-examen.training)

This is what we call the section where our assessments run its course, this happens on our server. It is not possible to run/ integrate this project locally due to automatic updates/ copyright and security reasons.

The assessment playback application (itec, internet theory exam center) is completely javascript and is written with the use of VueJS. To see if a user can run an assessment you can use feature detection and notify people if they don't have something. DO NOTE that when they get to our system a token is already used (and possibly payed for), for a set of feature detection used by us you can download [this Modernizr](https://modernizr.com/download/?-atobbtoa-bloburls-canvas-csspointerevents-csstransforms-flexbox-inlinesvg-localstorage-requestanimationframe-webaudio-xhrresponsetypearraybuffer) build.
But in general, it should work using Chrome 38+, Firefox, Edge (no IE) or Safari 6+.

This application is responsive and should adapt to any device format. Including support for retina displays (higher resolution images).
