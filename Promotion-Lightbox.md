# Promotion Lightbox[&para;](#Promotion-Lightbox)

Useful when you want to display a small grid of promotions that pop-up a lightbox when the user clicks for more details (see [working example](http://www.refreshcache.com/Arena/Default.aspx?page=3378)). This module is definitely different from the usual "promotion module" in that the other promotion modules will normally create a details link to the event details page (if the promotion is tied to an event).  This module is really **only intended for use with non-event promotions** – where the details are actually in the promotion.

![](http://codersforchrist.com/images/20110510_PromoLightbox1.png)

_Figure 1 - the module displays your promotions in a grid with N columns_

![](http://codersforchrist.com/images/20110510_PromoLightbox2.png)

_Figure 2 - upon click an AJAXy popup appears with the promotion's details with prev-next nav arrows._

This module requires jQuery and the jquery.colorbox.js (included in this package).

**A Note About a Conflict with Google Analytics**: We've seen a conflict with Arena's default implementation of Google analytics whereby the popup does not load properly when the Google analytics tracking code is defined in the web.config.  Therefore until we figure out why this is happening we cannot support this module if you're using Arena's built in GA script injection system.  We recommend you remove the GA code from your web.config and add the GA script manually in only the templates you want them in.  The page template that is being used for the promotion details popup page should be a very simple, blank page and should **not** use the GA script.

## Installation[&para;](#Installation)

1.  This package comes in the form of a set of two example pages which include the actual module.  Therefore under Administration->Pages, choose an existing page and select the "Child Pages" tab.  Then use the **Import Page (XML)** feature to import the XML file.  _Note: This package comes in the form of a set of sample pages and is also referencing several standard modules (such as the AdvHtmlText module) -- so simply uncheck them when you're performing the import so you don't mess up your environment. I recommend you set the 'read only' bit on your standard Arena modules so they cannot be over-written inadvertently._
2.  Configure the module settings on the example page to suite your needs.  Again, you can see a working example here: [http://www.refreshcache.com/Arena/Default.aspx?page=3378](http://www.refreshcache.com/Arena/Default.aspx?page=3378)

**Note**: THE CURRENT PACKAGE IS MISSING STUFF.  Until I have a chance to update it you will need to harvest these things off the refreshcache website: promotion_lightbox.js, the needed images in the UserControl\Custom\Cccev\Web2\images, etc.