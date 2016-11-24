
Installing Good.Loop is quick and safe. You have to put some tags into your pages. You can put these directly into the pages. Or if you use a tag manager (e.g. Google Tag Manager), then you can install Good.Loop via this. Please contact us if you have any issues.

Put these tags on every page. They can go anywhere in the body html. We recommend placing them at the bottom of the page (e.g. just before the closing </body> tag):

```
<img src='//pub.good-loop.com/lg' style='width:1;height:1;opacity:0.1;'/>
<script src='//pub.good-loop.com/site.js'></script>
```

Put these tags where you want an ad to appear:

For an in-read ad:

```
<div class='good-loop-ad' charities='' format='inread'></div>
```

The ad-unit will take it's size from the containing div, and will automatically adapt between desktop / tablet / mobile.

For a fixed overlay ad:

```
<div class='good-loop-ad' charities='' format='fixed'></div>
```

These tags can be placed in the html (recommended) - or they can be placed in the article text (which can be easier with CMS systems like WordPress).