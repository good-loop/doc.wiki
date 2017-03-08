
Installing Good.Loop is quick and safe. You have to put some tags into your pages. You can put these directly into the pages. Or if you use a tag manager (e.g. Google Tag Manager), then you can install Good.Loop via this. Please contact us if you have any issues.

Put this snippet into your page wherever you want an advert:

```
<script src='//as.good-loop.com/unit.js' async></script>
<div class='goodloopad'></div>
```

Our ad-unit does not slow down your page -- it uses *asynchronous loading*, so your page load is not affected.

You can put multiple advert tags onto a page.

Now contact us to let us know which charities you want to support. We'll set that up, and switch your flow of adverts on (until then, you won't see any change on your site). You can change the charities later.

**That is all that's needed for basic setup! The rest of this page lists advanced options.**

## Coming Soon: Options

There will be options you can set:

### The Format: Automatic

Good-Loop provides several formats. By default, the adunit will automatically pick the best size for the space.

If needed, you can override this by setting the attribute `data-format` and/or `data-mobile-format` to one of:

 - `medium-rectangle` a 300 x 250px block, good for the side of the page
 - `leaderboard` a 728 x 90px banner, good for the top of the page, or across the 
 - `fixed` a full-width x 90px banner that sticks to the bottom of the page.

Medium Rectangle and Leaderboard are [IAB standard formats](https://en.wikipedia.org/wiki/Web_banner#Standard_sizes)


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
