# Introduction
The main purpose of this project is to provide an interface for requesting access and using it to interact with our assessment application.

## Project Sections
There are three major sections in this project that can be referenced to, they are:

### API
A REST API used to request & validate tokens, these are access codes required to successfully run an assessment.

### Secured
Our secured area is, for the most part, a graphical representation of our API. One can see a list of all available assessments, see token transactions etc.

### Web
This is what we call the area where our assessments run its course, this happens on our server. It is not possible to run/ integrate this project locally due to security reasons.

The assessment playback application is completely javascript and is written with the use of jQuery. Therefore a minimum of IE9+ is required to run it. However, it is still recommended to use any of the self-updating browsers with the latest snuffs like Chrome, Firefox, etc. to run our application. But we strife and try to have the same browser support as what jQuery can run (see https://jquery.com/browser-support/ for details).

Also even though eventually there will be a mobile app for this, this application is a responsive design and should adapt to any device.