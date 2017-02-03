This is really easy.

The *tracking pixel* is a tiny transparent image (you can't actually see it on the page). When people visit the page, we store that information with a cookie. Then, when they see a Good-Loop adunit, we know they're interested in your charity, so we can include it as one of the options.

If you're using a template editor, just insert an image with the url: `//lg.good-loop.com/pxl`

Or if you can edit the page html, just put the following in:

```
<img src='//lg.good-loop.com/pxl' 
   style='z-index:-1;position:absolute;bottom:0px;left:0px;width:1;height:1;'/>
```

Want to test your setup? Just email us an example url from your site and we'll check it's all working.

Legal details: Within the UK and the EU, your page should let the user know that it uses cookies. You probably already do this, as pretty much every web-page uses cookies. 

We believe in user-rights, including the right to privacy. We respect the do-not-track browser setting (whereby users can request that we don't set a cookie), and we also allow users to later delete any data about themselves if they so wish.