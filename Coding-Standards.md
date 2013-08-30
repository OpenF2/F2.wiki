Separate from this document, we have [guidelines for contributing](../blob/master/CONTRIBUTING.md); please familiarize yourself with them before making changes to F2 and sending pull requests.

Coding standards promote a common vocabulary and syntax so that our fellow developers can concentrate on _what_ you're saying rather than on _how_ you're saying it. It is ultimately up to you how you write your own code, but please become familiar with the standards and use them when contributing back to the [F2 project on GitHub](https://github.com/OpenF2/F2).

Coding standards help an individual project, and also make it easier for one project to reuse components from another project. This, of course, is a core component of F2.

If you have any questions while writing code to contribute back to F2, drop us a note on our [Google Group](https://groups.google.com/forum/#!forum/OpenF2), on Twitter [@OpenF2](https://twitter.com/OpenF2) or by email at [info@openf2.org](mailto:info@openf2.org).

## HTML/CSS Style Guide

Google has done a tremendous job presenting a style guide we all can adopt (with some exceptions). CSS written for F2 should follow [Google's HTML/CSS Style Guide documentation](https://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml), except the following:

* Google recommends 2 spaces, we enforce tabs equivalent to 4 spaces.
* While HTML5 does define closing tags as optional for a number of elements, we will continue to close all tags.
* It is perfectly acceptable to use actual characters in lieu of HTML character entities so long as the data source, text editor and file format are using UTF-8.

## JavaScript Style Guide

Like their HTML/CSS guide, [Google's JavaScript Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml) is excellent. There are a couple of minor exceptions:

* For jQuery, we name all jQuery variables with a leading `$`. This notation informs developers that a variable is a jQuery object.
* Tab indention should be used instead of spaces.
* Leading underscores (`_`) should be used to indicate private or protected methods. (Google [calls for _trailing_ underscores](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml#Visibility__private_and_protected_fields_)).

## Tabs vs. Spaces

This one is easy and deserves its own call-out: **tabs!** Your F2 code should be indented with tabs.