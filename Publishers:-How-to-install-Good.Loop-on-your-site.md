
Installing Good.Loop is quick and safe. You have to put some tags into your pages. You can put these directly into the pages. Or if you use a tag manager (e.g. Google Tag Manager), then you can install Good.Loop via this. Please contact us if you have any issues.

Put this tag on every page. It can go anywhere in the html. We recommend placing them at the bottom of the page (e.g. just before the closing /body tag):

```
<script src='//pub.good-loop.com/site.js'></script>
```

Put these tags where you want an ad to appear:

For an in-read ad:

```
<div class='good-loop-ad' format='inread'></div>
```

For a fixed overlay ad:

```
<div class='good-loop-ad' format='fixed'></div>
```

These tags can be placed in the html (recommended) - or they can be placed in the article text (which can be easier with CMS systems like WordPress).

## Ad-Unit Size: automatic

The ad-unit will take it's size from the containing div, and will automatically adapt between desktop / tablet / mobile. 

For information on the advert format, see [[Advertisers: Supported Ad Formats]]. [Advertisers: Supported Ad Formats] [foo]([Advertisers: Supported Ad Formats)

## Blocking Ads on a Page

How do you not show an ad? Easy: You decide where to place the `<div class='good-loop-ad'></div>` tags -- no tag, no ad.

However that can be cumbersome if you want an ad on most pages, but with a few exclusions. For this case, we also have an "advert blacklist" tag. If you place this tag on a page, it will disable Good.Loop adverts on that page -- they won't show at all.

```
<div class='good-loop-adblock'></div>
```

## Advanced: Tracking Only

What if you just want tracking, no adverts? Then use this tag instead:
```
<img src='//pub.good-loop.com/lg' style='width:1;height:1;opacity:0.1;'/>
```
