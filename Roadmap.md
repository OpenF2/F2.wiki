We have assembled this roadmap largely based on feedback we've received from the F2 community. There are many components of the framework under constant development and as a result this roadmap is far from set-in-stone. 

If you have anything you'd like to see added, removed or simply moved from one release to another, [let us know](https://github.com/OpenF2/F2/wiki/Roadmap#contributions-to-the-roadmap) and we'll discuss it. For the F2 release history, [review the Releases](https://github.com/OpenF2/F2/releases).

Follow us on Twitter [@OpenF2](https://twitter.com/OpenF2).

============

## F2 v2 Discussion

We've setup a page to track some of the initial thoughts and ideas for F2 version 2. This is in *DRAFT* form right now and contributions, questions, thoughts are welcome. The creation of this wiki page does not imply F2 versions 1.3+ are being abandoned. 

Go to [F2.js Version 2](https://github.com/OpenF2/F2/wiki/F2.js-Version-2).

============

## F2 1.4

* Introduce RequireJS plugin
* Add support for providing custom stylesheet and script loaders
* Update [third party dependencies](http://docs.openf2.org/f2js-sdk.html#third-party-libraries) to their respective latest versions, [#106](https://github.com/OpenF2/F2/issues/106)

## F2 1.5

* Expand support for F2 data apps
* Publish Context message translators (F2 plugin and additions to spec)

## F2 1.5a

* Using an experimental namespace (such as `F2X`):
    * Evaluate [LightningJS](http://lightningjs.com/), [Caja](http://code.google.com/p/google-caja/), [AdSafe](http://www.adsafe.org), [dojox.secure](http://dojotoolkit.org/reference-guide/1.8/dojox/secure.html) or similar for an added security layer for containers and apps through F2.js
    * Evaluate and design security model for passing Context, including targeted messaging to and from apps (beta leading up to a targeted 1.3 release) 

## F2 1.5a1

* Using an experimental namespace (such as `F2X`):
    * Evaluate structured Context message protocol based on [FIX](http://fixprotocol.org), [OFX](http://www.ofx.net/) or similar. FIX is a leading candidate.
    * Update Context message translators for FIX or similar support

## F2 1.6

* Registry schemas, Registry API suite, Developer Center out of BETA
* Add F2.js APIs for Registry web services for dynamic app integration for Container Developers
* Introduce targeted Context messaging to and from apps, and broader security model for F2 Containers
* Implement structured Context message protocol based on [FIX](http://fixprotocol.org), [OFX](http://www.ofx.net/) or similar. FIX is a leading candidate.
* To simplify developing with FIX or similar, add the most common field types to the Docs and F2.js constants.
* Remove Twitter Bootstrap _JavaScript_ dependency from F2.js and move [F2.UI.Modals](http://docs.openf2.org/sdk/classes/F2.UI.Modals.html) to a F2.js plugin.

## F2 1.6a

* Using an experimental namespace (such as `F2X`) or within a fork:
    * Evaluate container and app asset dependency management via [AMD](http://requirejs.org/docs/whyamd.html) and/or [has.js](https://github.com/phiggins42/has.js). See [#29](https://github.com/OpenF2/F2/issues/29). _This is likely to introduce compatibility issues and therefore would require a full version bump (to 2.0)._

## F2 1.7

* Add support for authentication protocols such as OAuth, OpenID or SAML. Note: This will not include _how_ to authenticate but rather define requirements. For example, if you wanted to use the [SAML](http://en.wikipedia.org/wiki/Security_Assertion_Markup_Language) protocol, the F2 specification will outline what steps you’d need to take to ensure your F2-enabled solution work with SAML.
* Expand, clarify and define boundaries and responsibilities for container & app entitlements. This means identifying who is responsible for entitling what and where at what level.


## F2 2.0

* F2 Identity
* Implement container and app asset dependency management via [AMD](http://requirejs.org/docs/whyamd.html) and/or [has.js](https://github.com/phiggins42/has.js). See [#29](https://github.com/OpenF2/F2/issues/29)
* Remove jQuery dependency in F2.js per [#39](https://github.com/OpenF2/F2/issues/39)
* Add more example apps to the project on GitHub and redesign example containers
* Evaluate building F2 adapters for proprietary frameworks
* Add simpler legacy and secure app integration methods in F2.js (replacing current manual iframe injection)


============

## Contributions to the Roadmap

This roadmap is very much a work in progress. Most of the items detailed within each release are a result of direct feedback from F2 adopters, and we'd like to keep it that way where possible.

Contributions or suggested modifications to this roadmap can be made by [submitting an Issue](https://github.com/OpenF2/F2/issues/new) here on GitHub or by emailing [info@openf2.org](mailto:info@openf2.org).