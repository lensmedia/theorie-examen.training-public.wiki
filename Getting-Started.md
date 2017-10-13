## Project sections
There are three major sections in this project called _API_, _Secured_ and _Web_.

Our _API_ and _Secured_ section are protected with a username and password. Our secured section has a login form and our _API_ uses _Basic Authentication_. Our _Web_ section requires a valid token for playback that is passed in another way (just continue reading..).

### Secured
> [https://secured.theorie-examen.training](https://secured.theorie-examen.training)

Our secured section is, for the most part, a graphical representation of our API with some extra management features. One can see a list of all available assessments, see token transactions etc. It is also used for administration purposes on our end.

*note: At this current moment it is only available in Dutch. Although translations are supported (for our secured section and the playback application) there is no English translations yet for any of the assessment content.*

### API
> [https://api.theorie-examen.training/v1/](https://api.theorie-examen.training/v1/)

A REST API used to list assessments, request tokens, etc. These tokens are access codes required for a user to successfully run an assessment. The API tries to conform to the [hal+json draft](https://tools.ietf.org/html/draft-kelly-json-hal-08) specifications.

This API can be used to fully automate the [playback procedure](procedure.md).

_Details about how to use and work with our API can be found in our [API documentation](api)._

### Web
> [https://theorie-examen.training](https://theorie-examen.training)

This is what we call the section where our assessments run its course, this happens on our server. It is not possible to run/ integrate this project locally due to automatic updates/ copyright and security reasons.

The assessment playback application is completely javascript and is written with the use of jQuery. Therefore a minimum of IE9+ is required to run it. However, it is still recommended to use any of the self-updating browsers with the latest snuffs like Chrome, Firefox, etc. to run our application. But we strife and try to have the same browser support as what jQuery can run (see [jQuery browser support](https://jquery.com/browser-support/) for details). Although in some older IE versions there are a few confirmed CSS breaks.

Also even though eventually there will be a mobile app for this, this application is a responsive design and should adapt to any device format. Including support for retina displays (higher resolution images).

---

#### [&laquo; Introduction](home) | [Procedure &raquo;](procedure)
