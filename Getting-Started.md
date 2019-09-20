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

The assessment playback application (itec, internet theory exam center) is completely javascript and is written with the use of jQuery. Therefore a minimum of IE9+ is required to run it. However, it is still recommended to use any of the self-updating browsers with the latest snuffs like Chrome, Firefox, etc. to run our application. But we strife and try to have the same browser support as what jQuery can run (see [jQuery browser support](https://jquery.com/browser-support/) for details). Although in some older IE versions there are a few confirmed CSS breaks.

*note: version 2 of itec is in the making and will drop jquery and make the switch to vue, the version constraint is also bumped up to ie11 (preferably at least edge - as we are using flexbox and various newer js techniques). However version 2 will have feature detection and notify people if they don't have something. DO NOTE that when they get to our system a token is already used (and possibly payed for), for a set of feature detection used by us you can download [this Modernizr](https://modernizr.com/download/?-bloburls-canvas-cookies-csspointerevents-csstransforms-flexbox-inlinesvg-localstorage-webaudio-xhrresponsetypearraybuffer-setclasses-cssclassprefix:modernizr-) build.*

Also even though eventually there will be a mobile app for this, this application is a responsive design and should adapt to any device format. Including support for retina displays (higher resolution images).
