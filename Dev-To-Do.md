## Code ##

### Apps ###

* ~~utilize F2.guid to generate unique IDs for apps on page~~
* ~~pass 'instanceId' in appContext~~
* ~~'instanceId' should be placed directly on an app's outermost html element~~
* ~~update container wrapper to have chrome~~
    * expand/collapse
    * ~~close/remove~~
    * enlarge/maximize

### Containers ###

* add/remove app
* drag/drop, remember app locations per user
* new config options
	* toolbar on/off
		* expand/collapse on/off
		x close/remove on/off
		* drag/drop on/off
		* enlarge on/off
* events
	* expand/collapse
	* maximize/minimize
	* list of symbols
* create single*app Container
* create container width fixed*placement/no chrome apps



### WidgetApi updates ###

* need to rename WidgetApi or OK as is?
* currently have the /Factory output url which returns one or many widgets, we need a /Single (or /App?) url which would return a single widget in the OFF standard

### app store ###

* provide feed of available apps
* container reads feed to list available apps
* select/add app to page

## SSO ##

* Determine means for Container to authenticate Apps (OpenID, OAuth, etc)
* Pros/Cons of SAML
    * Can we use SAML for javascript requests?
* David R. to look into [OpenID Connect](http://openid.net/specs/openid-connect-basic-1_0.html)

## Legal ##

* Determine patentable items (awaiting Markit Legal)
* Review licenses of 3rd party software being used
* Choose open source license for F2