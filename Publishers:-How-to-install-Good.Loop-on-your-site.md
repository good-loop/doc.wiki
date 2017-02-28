
Installing Good.Loop is quick and safe. You have to put some tags into your pages. You can put these directly into the pages. Or if you use a tag manager (e.g. Google Tag Manager), then you can install Good.Loop via this. Please contact us if you have any issues.

Put this snippet into your page wherever you want an advert:

```
<script src='//as.good-loop.com/unit.js' async></script>
<div class='goodloopad'></div>
```

Our ad-unit does not slow down your page -- it uses *asynchronous loading*, so your page load is not affected.

You can put multiple advert tags onto a page.

**That is all that's needed for basic setup! The rest of this page lists advanced options.**

## Coming Soon: Options

There will be options you can set:

### The Format

Good-Loop provides several formats. By default, the code will pick the best for the space.
You can override this by setting `data-format` to one of:

 - `medium-rectangle` a 300 x 250px block
 - `leaderboard` a 728 x 90px banner 
 - `fixed` a full-width x 100px banner that sticks to the bottom of the page.

Medium Rectangle and Leaderboard are [IAB standard formats](https://en.wikipedia.org/wiki/Web_banner#Standard_sizes)

### The Size: Automatic by default

The ad-unit will take it's size from the containing div, and will automatically adapt between desktop / tablet / mobile. 

However you can override this and set the width and height inside a `style` property. For example:

```
<script src='//as.good-loop.com/unit.js' async></script>
<div class='goodloopad' style='width:300px;height:250px;'></div>
```

Good-Loop will adapt to any size. However you will get the best results if you stick to standard ad formats. Otherwise spacing may not be ideal. For information on the advert formats, see [[Advertisers: Supported Ad Formats]].

## Blocking Ads on a Page

How do you not show an ad? Easy: You decide where to place the `<div class='good-loop-ad'></div>` tags -- no tag, no ad.

However that can be cumbersome if you want an ad on most pages, but with a few exclusions. For this case, we also have an "advert blacklist" tag. If you place this tag on a page, it will disable Good.Loop adverts on that page -- they won't show at all.

```
<div class='good-loop-adblock'></div>
```

## Advanced: Tracking Only

What if you just want tracking, no adverts? Then use this tag instead to install the Good-Loop Tracking Pixel:
```
<img src='//lg.good-loop.com/pxl' style='width:1;height:1;opacity:0.1;'/>
```
