## Project Tracking ##

Don't miss the [F2 Project Tracking](http://dev2.dev.local/protos/F2/home.asp) site for more goodies.

## Sites

* Marketing site
    * Certificate? (www.openf2.com - NO, developer.openf2.com - YES)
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

* Build.js to create json file
* Frank's site DCLToHTTP to json file (either on docs* or raw*)
    * cache for 8 hours
* For Docs and SDK, regex a field to search and replace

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