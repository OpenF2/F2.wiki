# F2 Roadmap

We have assembled this roadmap largely based on feedback we've received from the F2 community. There are many components of the framework under constant development and, as a result, this roadmap is far from set-in-stone. 

If you have anything you'd like to see added, removed or simply moved from one release to another, [let us know](#contributions-to-the-roadmap). For more recent developments, [review the changelog](./Changelog).

Follow us on Twitter [@OpenF2](https://twitter.com/OpenF2).

## Docs v1.0.5

* Updated Basics > Who
* Fixed [#16](https://github.com/OpenF2/F2/issues/16)
* Fixed [#18](https://github.com/OpenF2/F2/issues/18)
* Updated to copyright 2013
* Typos and other minor changes

**Released February 1, 2013**

## F2.js SDK v1.0.3

* Added extra error handling to `F2.registerApps()`
* Fixed [#17](https://github.com/OpenF2/F2/issues/17)
* Changed all references of `$` to `jQuery` (no conflict)
* Added `.gitattributes` and LF normalization
* Added baseline F2.js unit testing powered by Jasmine (more to come!)

**Released February 1, 2013**

## F2 1.1

* This release is being tracked in [pull request #36](https://github.com/OpenF2/F2/issues/36)
* Merging previously separate Specification and F2.js versions into simultaneous releases
* Support for AMD module loading, [#25](https://github.com/OpenF2/F2/issues/25)
* More unit tests for F2.js, following [#23](https://github.com/OpenF2/F2/issues/23)
* Typos and other minor changes
* Bug fixes

**Released March 7, 2013**

## F2 1.2

* Add Continuous Integration for test suite, [#43](https://github.com/OpenF2/F2/issues/43)
* Add source maps for F2.js, [#28](https://github.com/OpenF2/F2/issues/28)
* Evaluate [LightningJS](http://lightningjs.com/), [Caja](http://code.google.com/p/google-caja/), [AdSafe](http://www.adsafe.org), [dojox.secure](http://dojotoolkit.org/reference-guide/1.8/dojox/secure.html) or similar for an added security layer for containers and apps through F2.js
* Evaluate and design security model for passing Context, including targeted messaging to and from apps (targeting 1.3 release)
* Implement structured Context message protocol based on [FIX](http://fixprotocol.org) or [OFX](http://www.ofx.net/). We are currently planning on implementing FIX.
* Registry, Registry API suite, and Developer Center BETA

## F2 1.3

* Registry, Registry API suite, and Developer Center out of BETA
* By releasing the Registry, Registry API suite and Developer Center, significant changes include (but are not limited to):
	* Removals:
		* Current manual [app integration process](http://docs.openf2.org/container-development.html#app-integration). [Static AppConfigs](http://docs.openf2.org/container-development.html#static-app-configuration) will be available alongside dynamic AppConfigs... powered by the Registry.
		* Current [AppId](http://docs.openf2.org/app-development.html#f2-appid) creation process. The new Developer Center will dictate the new process. (Yes, the AppId format will remain the same.)
	* Additions:
		* Developer Center processes for Container & App Developers, notably new app registration
		* Registry APIs & docs
		* Registry schema and procedures
		* Code samples
* F2 ID web service
* Update Context message structure spec (and code samples) to use FIX Protocol. 
* Add some of the most common FIX field types to the Docs and F2.js constants.
* Refactor F2.js per [#29](https://github.com/OpenF2/F2/issues/29) for broader AMD support. F2.js will leverage a compression technique similar to the RequireJS Optimizer rather than use an internal AMD loader.
* Remove jQuery dependency in F2.js making library capable of running alongside frameworks such as jQuery, Dojo, ExtJS, PrototypeJS, etc. without any additional overhead. Tracking in [#39](https://github.com/OpenF2/F2/issues/39).
* Remove Twitter Bootstrap _JavaScript_ dependency from F2.js.
* Move [F2.UI.Modals](http://docs.openf2.org/sdk/classes/F2.UI.Modals.html) to a F2.js plugin (per the previous item).
* Add Registry web services to F2.js internals for dynamic app integration for Container Developers.
* Introduce targeted Context messaging to and from apps, and broader security model for F2 Containers
* Add versioning, upgrading and compatibility instructions.
* Add log levels within `F2.log()` (for INFO, WARN, ERROR)
* More unit tests, following [#23](https://github.com/OpenF2/F2/issues/23)

## F2 1.4

* Expand, clarify and define boundaries and responsibilities for container & app entitlements. This means identifying who is responsible for entitling what and where at what level.
* Add Container > App authentication recommendations to spec. This will not include _how_ to authenticate but rather define requirements. For example, if you wanted to use the [SAML](http://en.wikipedia.org/wiki/Security_Assertion_Markup_Language) protocol, the F2 specification will outline what steps you’d need to take to ensure your F2-enabled solution work with SAML.
* Expand searchable universe of F2 IDs beyond global equities
* Add F2 ID javascript plugin 

## F2 1.5
* Evaluate building F2 adapters for proprietary frameworks
* Add simpler legacy and secure app integration methods in F2.js (replacing current manual iframe injection)
* Add more example apps to the project on GitHub and redesign example containers

============

# Contributions to the Roadmap

This roadmap is very much a work in progress. Most of the items detailed within each release are a result of direct feedback from users of F2, and we'd like to keep it that way where possible. Our users are very important to us, and if _you_ want to contribute to this roadmap, please feel free to reach out to us.

Contributions to this roadmap can be made by [submitting an Issue](https://github.com/OpenF2/F2/issues/new) here on GitHub or by emailing [info@openf2.org](mailto:info@openf2.org) (we'll then make an Issue to track the request).