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

* Container spec
* Overview stuff (KD is helping)

## Code ##

* Need License embedded in all files

### Containers ###

* add/~~remove~~ app
    * need registration site open so that we can serve up apps via API
* events
    * list of symbols
* ui.Modals
    * create(option) `F2.UI.Modals.create(headerHtml, bodyHtml, footerHtml)`
        * Do we need custom dialogs? How do events get attached?

## SSO ##

* **SSO is OUT for phase 1**
* Determine means for Container to authenticate Apps (OpenID, OAuth, etc)
* Pros/Cons of SAML
* David R. to look into [OpenID Connect](http://openid.net/specs/openid-connect-basic-1_0.html)

## Legal ##

* Use the MIT license and include this our code as required. [MIT](http://opensource.org/licenses/mit-license.php)