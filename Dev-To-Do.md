## Project Tracking ##

## 10/11

* MH: ask Jon about cert on www
* ~~FM: make footer match on both sides, match proto~~
* Tickets
* ~~All - IE!!!!!~~
* ~~FM: Home page, change opacity iPad portrait and smaller~~ 
* ~~FM: Letter page needs help~~
* Example apps page
    * needs complete design review (apps have diff font sizes, links to open new windows, etc)
    * needs CSS tuneup (container.css)
    * if time, redesign page based on MR's design.
* MH: Docs
    * ~~Change docs template to use SDK version in header~~
    * ~~Add docs version to footer~~
    * ~~Container page~~
    * Links throughout
    * change "a F2 app" to "an F2 app" and update links
* BB:
    * ~~.com>.org redirect on developer site~~
    * ~~ticket to WA~~ - TT0194449
    * ~~search & replace in SDK docs for new development page URLs~~
* FM - look into ShortURL oddness

## 10/8

* FM: ~~all the header links need to be updated across www and developer~~
* FM: ~~move github to bottom on home page sections~~
* FM: ~~move launch letter link to end of paragraph, make open in same window~~
* MH: change "a F2 app" to "an F2 app" and update links
* ~~MH: Add more padding to .level3 so nested links work~~
* ~~MH: add respond.js to docs site~~
* ~~MH - get ECP for promotions~~
* All - IE!!!!!
    * FM - footer
    * FM - letter, examples
* Example apps page
    * needs CSS tuneup (container.css)
    * app titles need to be changed
    * Need text
* ~~BB: Nav within docs.openf2 site -- add subnav~~
* MH - ~~add navbarmini to Dev & Ref full time;~~ ~~shrink docs subnav, leave rest in place~~
* ~~MH - add .f2-btn to CSS, then Frank to add to buttons~~
* ~~FM - build JT's letter page~~
* ~~FM - wire in quote app on Examples~~
* MH: Docs
    * Container page
    * Links throughout
* ~~BB - fix App IDs in examples http://docs.openf2.org/sdk/classes/F2.html~~
* ~~BB - 2nd pass on SDK docs~~
* ~~FM - Add row/span to containers on Developer site~~
* ~~FM - add .f2-btn to all buttons on .NET pages~~ <--Done
* ~~FM - add same footer to developer. and /examples~~ <--Done
* ~~FM - add "Developer" to top nav and make it active (on LI) after Examples before GH link~~ <-- DONE
* ~~FM - add helper text under App ID fields~~
* FM ~~- add background noise to whole page so it repeats on shorter pages~~
* FM ~~- clean up form fields on Create/Edit app~~
* FM ~~- move create/cancel buttons into main Well not on their own~~
* MR/KD - example app text (per app)
* ~~Promote apps to PRD, point to PRD apps.~~
* FM: ~~home page marketing change to UL~~
* MH/FM: Responsive CSS for marketing site
    * image slideshow thingy
    * footer across all pages
    * home page list collapsing
* ~~MH: AppID - open developer site in new window~~
* ~~MR - new image for iPhone + hairy arm since screenshot isn't a mobile site~~
* FM - look into ShortURL oddness
* ~~Jeremy B - promote QIDs Tuesday afternoon~~
* ~~BB - move build.js, F2.json up into a build folder.~~
    * ~~export F2.min.js to root folder as F2.js~~
    * ~~update README.md to remove build instructions~~
    * ~~create README.md in build folder to have build instructions~~
* ~~BB - lowercase 'c' and 'a' for Container and Apps within SDK documentation~~
* ~~BB - remove index-temp.html for docs~~
## Sites

* Marketing site
    * ~~Certificate? (www.openf2.com - NO, developer.openf2.com - YES)~~
    * On Demand Analytics
    * APIs
        * Quote, chart, etc - copy from dev.markitondemand
        * Data entitlements with DS
* DESIGN
    * F2 logo (for twitter, github, etc)
    * F2 marketing site (www)
    * F2 docs site (docs)

## Register ##

* Choose AppID Form
    * Tidy up form validation
* QID
    * Table for all the fields (currently finalizing input and output fields)

## Spec ##

* Container spec
* Overview stuff (KD is helping)

## Code ##

### Versioning ###

* ~~Build.js to create json file~~
* ~~Frank's site DCLToHTTP to json file (either on docs* or raw*)~~
    * cache for 8 hours
* ~~For Docs and SDK, regex a field to search and replace~~

### App Tester ###
* Should the App Tester be a part of the download?  Or just a page on developer.openf2.com where a developer could enter AppConfig information and see their App in action?
* Tester Ideas:
    * Toggle css theme (similar to jqueryui.com theme switcher)
    * Display App several times on the page:
        1. no iframe, w/chrome
        1. no iframe, w/o chrome
        1. iframe w/chrome
        1. iframe w/o chrome
        1. span8
        1. span12
    * Allow user to enter App information and save it to cookie (but provide ability to edit)

### Containers ###

* add/~~remove~~ app
    * need registration site open so that we can serve up apps via API
* events
    * list of symbols
* ui.Modals
    * create(option) `F2.UI.Modals.create(headerHtml, bodyHtml, footerHtml)`
        * Do we need custom dialogs? How do events get attached?

## Legal ##

* Use the MIT license and include this our code as required. [MIT](http://opensource.org/licenses/mit-license.php)