## Project Tracking ##

Don't miss Michael's [F2 Project Tracking](http://dev2.dev.local/protos/F2/home.asp) site for more goodies. This is just technology-related to-dos and is rough around the edges.

## Sites

* Marketing site
    * New SVN repo for MVC site
    * New ACC domain for openf2.com
    * Certificate?
    * Website info...marketer is "F2"
    * InSite
    * CNAME docs, QA domain for docs
    * APIs
        * Quote, chart, etc - copy from dev.markitondemand
        * Data entitlements with DS
* Registration
    * This has to happen...Michael to send out ideas
    * App ID generation
    * SQL help for QID (charlie, jeremy b)
    * Login??
* DESIGN to finish


## Spec ##

* Update content on How to Build an App based on Brian's work
* ~~Start MD conversion, auto-build~~

## Code ##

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
    * show/hide loader
    * dialogs
        * create(option)
        * alert
        * confirm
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

* Determine means for Container to authenticate Apps (OpenID, OAuth, etc)
* Pros/Cons of SAML
    * Can we use SAML for javascript requests? **No**
* David R. to look into [OpenID Connect](http://openid.net/specs/openid-connect-basic-1_0.html)

## Legal ##

* Determine patentable items (awaiting Markit Legal)...unlikely.
* Review licenses of 3rd party software being used
* Choose open source license for F2