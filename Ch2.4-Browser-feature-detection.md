### Ch2.4 Browser feature detection

* mobile devices;
* browser detection;
* feature detection;

***

1. browser feature detection (**modernizr** is a JavaScript library that detects HTML5 and CSS3 features in the user's browser);
2. userAgent header. Pure javascript (`navigator` is part of `window` object): navigator.userAgent.indexOf("MSIE");
* < meta name="viewport" >;
* 
* **DisplayModeProvider evaluates incoming requests** and routes them based on the values in the **user agent**;
* @media query;
* mobile detection (jQuery Mobile).
* vendor extensions: -moz-, -o-, -ie-

CRUD is turned off on mobile version of some websites. Read only access is available.