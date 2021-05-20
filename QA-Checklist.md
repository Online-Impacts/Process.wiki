# QA Checklist #

## Look ##

* favicons are present as well as iOS and Android icons.
  * Just upload a PNG in theme customizer.
  * For more complex sites, you can use [Icon Slate](http://www.kodlian.com/apps/icon-slate) or [grunt-favicons](https://github.com/gleero/grunt-favicons)
* Visual & type elements are consistent (subjective)
* Headings, spacing and line-height are consistent (subjective)
* all links have some sort of hover state (including focus).
* Print style looks presentable.

## User Experience ##

* All phone numbers on site are accurate.
* Pretty 404's
* The Interactions
* `_print.scss` (basic looking print styles)
* Auto-complete search?

## Forms ##

* All forms submit successfully.
* Message received on other end (email, push notification, database write)
* Mandatory inputs error accordingly.
* Form validation error accordingly (type="email", pattern="[0-9]\*", etc)

## SEO ##

* Each page has title tags and meta descriptions
* Use [Structured Data Testing Tool](http://www.google.com/webmasters/tools/richsnippets?q=ryantvenge.com) to ensure rel=author is invoked.
* Ensure all data including addresses and company names are marked up with [schema.org markup](http://schema.org/LocalBusiness).
* [Open Graph](https://developers.facebook.com/docs/opengraph/) tags in `<head>`
* [Twitter Cards](https://dev.twitter.com/cards/overview) implemented.
* External links open in new windows. (Do we want to do this?)
* Google and Bing Webmaster tools setup
* Google Analytics setup under client's Google account
* XML sitemap setup
* Decide on *www* or *non-www* and ensure deep links redirects from one to the other.
* [humans.txt](http://humanstxt.org)

## Social Media ##

* Are all social media accounts correctly linked or embedded on site per project spec/stories?
* If there is auto-posting functionality within the project spec, is it working correctly?

## Browser Compatibility ##

* Check [modern.ie](http://www.modern.ie/) site for suggestions
* check favicons: http://realfavicongenerator.net/favicon_checker?site=Ryantvenge.com#.UoGjiT69KSM
* If site is javascript-heavy, Check [BrowserSwarm](http://www.browserswarm.com/)
* Check that site degrades gracefully and is useable in the following browsers
  * Internet Explorer
    * IE8 (content is readable)
    * IE9 (content is readable)
    * IE10 (content is readable)
    * IE11
  * Edge (Latest)
  * Windows
    * Chrome (Latest)
    * Firefox (Latest)
  * Mac
    * Chrome (Latest)
    * Safari (OSX)
    * Firefox (Latest)
  * Android
    * Chrome (Latest)
  * iOS
    * Safari
    * Chrome (check only UX, rendering engine is WebKit)

## Performance ##

* Check [Google Page Speed Insights](https://developers.google.com/speed/pagespeed/insights/)
  * Score should be 90+ on mobile and desktop.
* Run [Mobile Test](http://www.google.com/webmasters/tools/mobile-friendly/).
* No javascript errors
* No broken assets such as stylesheets and images.
* No broken links (using [Integrity](http://peacockmedia.co.uk/integrity/) or similar site crawler).

## Accessibility ##

* Run
* Tab order is intuitive
* Aria roles used when applicable ([source](http://a11yproject.com/posts/aria-landmark-roles/)):
  * **banner** – Typically the “header” of your page that includes the name of the site
  * **search** – For the search form
  * **form** - Group of elements that as a whole, assemble a form (please note that there isn’t a great deal of legacy support for this role)
  * **main** – This would designate the main content area on your site
  * **navigation** – Use on any navigation list, typically on the nav element
  * **contentinfo** – Typically the “footer” of your page that contains information about the parent document such as copyrights and links to privacy statements
* Alt attribute on all images
* Use of proper html tags when possible (ex: button instead of a[href=#])
* All links have visual cue they are links
  * non-button links should have underline
  * all buttons should have hover state
  * All hover styles should also be using :focus too.

## Miscellaneous ##

* Check for broken links
* Check responsiveness by squishing window down from max-width to 320px. Design should look presentable at **every width** (1200, 1199, 1198, 1197, etc).

## If Live ##

* Turn "block robots" off.

## Wordpress ##

* Check against the [Theme Unit Test](http://codex.wordpress.org/Theme_Unit_Test) or [WPtest](http://wptest.io/) or [Theme Check Plugin](https://wordpress.org/plugins/theme-check/).
* Make sure all text that should be editable is by means of Customizer, post/page meta boxes, widgets, menus)
* Remove any test posts/pages
* Remove any personal users from Hoverboard (ex: rtvenge user)
* Make admin user (but can't be named "admin, ex: sdadmin) with random password.

**Note:** This was built off the [Web Developer Checklist](http://webdevchecklist.com). Feel free to pull more from this list.