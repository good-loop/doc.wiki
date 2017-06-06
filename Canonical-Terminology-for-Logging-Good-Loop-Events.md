#Canonical Terminology for Logging Good-Loop Events:

|Current Term | Definition | New Term |
| --- | --- | --- |
| `default.pixel` | A user has visited a site on which the G-L pixel lives, and now the pixel allows G-L to track if that user interacts with the ad-unit, re-visits the site(s), and/or visits the Advertiser's click-through page. | `gl.track` |
| `goodloop.pick` | A user has clicked on a charity, indicating that they wish to use the gained ad-revenue to contribute to the charity. | `gl.charity.select` | 
| `goodloop.adview ` | A user has now watched the minimal amount of time required to contribute to a charity AS WELL AS has indicated their selected charity | `gl.donation.complete` |
| `goodloop.close` | A user has closed the lightbox | `gl.close` |
| `goodloop.click` | A user has clicked on an href item somewhere in either the lightbox or on the adunit itself. | `gl.clicked.through` |
