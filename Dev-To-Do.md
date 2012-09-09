## Project Tracking ##

Don't miss Michael's [F2 Project Tracking](http://dev2.dev.local/protos/F2/home.asp) site for more goodies. This is just technology-related to-dos and is rough around the edges.

## Sites

* Hub 3
    * July 15, 2013 -- Bloomberg 2.0, chromium, "OSS", still orange & black, 

* Marketing site
    * ~~New SVN repo for MVC site~~
    * ~~New ACC domain for openf2.com~~
    * Certificate?
    * ~~Website info...marketer is "F2"~~
    * On Demand Analytics
    * ~~CNAME docs, QA domain for docs~~
    * APIs
        * Quote, chart, etc - copy from dev.markitondemand
        * Data entitlements with DS
* DESIGN
    * F2 logo
    * F2 marketing site
    * F2 docs site

## Register ##

* Enter email address
* Web sends confirmation email to user
* User clicks link back to MOD site to generate ID
* AppId => "com_markit_hub"
* QID
    * Takes APPID and Email address, fails if ID exists
    * Table for all the fields
* Data goes in Customer
    * Make some extra tables for more data
    * We will have new CustNums for Develoer Center
    * App ID, CustNum, Developer Email (App Name, App Status, description, thumbnail)
* Does DE have an email confirmation system?

## Spec ##

* ~~Update content on How to Build an App based on Brian's work~~
* ~~Start MD conversion, auto-build~~

## Code ##

### Changes ###

* ~~In App Manifest, replace InstanceID property that's part of Apps with namespace for app~~
* ~~F2apps - class is AppId~~
* ~~changes to app API~~
    * ~~AppAssets => AppManifest~~
    * ~~App.URL => App.ManifestUrl~~
* ~~App Class~~

        F2.Apps[<AppID>] = (function(){ 
            var App_Class = function(){
            }

            return App_Class;
        });

* ~~Write script to combine third-party libs and f2.js into single download~~
* ~~Split f2.js into separate modules~~
* ~~Attempt to switch to YUIDoc as it should document the module pattern better than jsdoc~~
* ~~EventEmitter - override .OnAny() with $.noop~~

### Apps ###

* ~~utilize F2.guid to generate unique IDs for apps on page~~
* ~~pass 'instanceId' in appContext~~
* ~~'instanceId' should be placed directly on an app's outermost html element~~
* ~~update container wrapper to have chrome~~
    * ~~expand/collapse~~ **Handled by Container Provider**
    * ~~close/remove~~
    * ~~enlarge/maximize~~ **Handled by Container Provider**

### Containers ###

* add/~~remove~~ app
    * need registration site open so that we can serve up apps via API
* drag/drop, remember app locations per user - **NOT FOR PHASE 1**
* events
    * ~~expand/collapse~~
    * ~~maximize/minimize~~ **Will be handled by WIDTH_CHANGE events**
    * list of symbols
* ui
    * ~~show/hide loader `F2.UI.showLoader()` `F2.UI.hideLoader()`~~
    * modals
        * ~~alert `F2.UI.Modals.alert("Warning!")`~~
        * ~~confirm `F2.UI.Modals.confirm(okCallback, cancelCallback)`~~
        * create(option) `F2.UI.Modals.create(headerHtml, bodyHtml, footerHtml)`
    * ~~Code must pass function call up to parent window for Apps within iframe~~
        * ~~Parent window must pass confirm callbacks back down into iframe~~
    * Do we need custom dialogs?
        * How do events get attached?
* create single app Container
* create container width fixed placement/no chrome apps
* ~~enable "bundled requests" which allow for multiple apps to be loaded with a single request to the server, similar to how WidgetApi currently allows apps to be loaded~~
    * ~~App syntax might change from just allowing a single "url" property to allowing:~~

        `{ url:"", urlParameters:"", enableBundledRequests:true }`

    * ~~WidgetApi currently allows Urls of the format:~~

        `?params=[{Id:"Widget1"}, {Id:"Widget2"}]`

    * ~~F2 Url formats could be:~~

        `?params=[{params:app1.urlParameters, app:app1}, {params:app2.urlParameters, app:app2}]`
        `?n=2&app1={params:app1.urlParameters, app:app1}&app2={params.urlParameters, app:app2}]`

    * ~~WidgetApi currently outputs:~~

        `{ Scripts:[], Styles:[], InlineScripts:[], Widgets:[ { Id:"", Html:"" } ] }`

    * ~~F2 output could be:~~

        `{ Scripts:[], Styles:[], InlineScripts:[], Apps:[ { AppId:"", Html:"" } ] }`

### WidgetApi updates ###

* ~~need to rename WidgetApi or OK as is?~~ **Keep as-is for now**
* ~~currently have the /Factory output url which returns one or many widgets, we need a /Single (or /App?) url which would return a single widget in the F2 standard~~
    * ~~It'd be great to have /App so "it fits"~~ **went with /F2Apps, but we can change**

## SSO ##

* **SSO is OUT for phase 1**
* Determine means for Container to authenticate Apps (OpenID, OAuth, etc)
* Pros/Cons of SAML
* David R. to look into [OpenID Connect](http://openid.net/specs/openid-connect-basic-1_0.html)

## Legal ##

* Use the MIT license and include this our code as required. [MIT](http://opensource.org/licenses/mit-license.php)