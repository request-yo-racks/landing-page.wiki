We already reached our target score with the default setting, so there is not much to do here for now.

Only one problem identified:
1. Does not use HTTP/2 for all of its resources (_11 requests not served via HTTP/2_). HTTP/2 offers many benefits over HTTP/1.1, including binary headers, multiplexing, and server push. Learn more.

This is definitely one improvement we could make and which does not seem to require too much work. Again there are resources from the Next.js documentation:
* [Getting ready for production](https://github.com/zeit/next.js/wiki/Getting-ready-for-production)

[:house: PWA](https://github.com/request-yo-racks/landing-page/wiki/To-PWA-and-beyond) | [The Accessibility category :arrow_right:](https://github.com/request-yo-racks/landing-page/wiki/The-Accessibility-category)