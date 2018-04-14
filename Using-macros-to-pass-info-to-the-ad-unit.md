Many adservers (SSPs) use macros to pass information to adverts. For example, DoubleClick for Publishers (DfP) requires macros for the advert to know such basics as what site it is on, and the height and width of the space.

Here is an example of our adunit tag with DfP macros:

<div class='goodloopad'></div>
<script src='//as.good-loop.com/unit.js?site=%%SITE%%&gl_url=%%PATTERN:url%%&width=%%WIDTH%%&height=%%HEIGHT%%&adunit=%%ADUNIT%%&cb=%%CACHEBUSTER%%'></script>

TODO
list of macros from DoubleClick for Publishers which we support. The more context information you can pass to the adunit, the better.

https://support.google.com/ds/answer/6048128?hl=en
https://support.google.com/dfp_premium/answer/2376981?hl=en