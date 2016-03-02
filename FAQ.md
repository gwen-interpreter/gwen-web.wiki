[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web FAQ
============

- [How do I target a specific web browser?](#how-do-i-target-a-specific-web-browser)
- [Do I need to develop page objects or compile any code?](#do-i-need-to-develop-page-objects-or-compile-any-code)
- [Can I change the selenium implementation?](#can-i-change-the-selenium-implementation)
- [Can I locate elements in frames or other elements?](#can-i-locate-elements-in-frames-or-other-elements)
- [Can I drive multiple browsers from a single feature?](#can-i-drive-multiple-browsers-from-a-single-feature)
- [Can I run Gwen on Sauce Labs?](#can-i-run-gwen-on-sauce-labs)

> See also:
- The [Gwen FAQ](/gwen-interpreter/gwen/wiki/FAQ)
- The [Gwen blog](https://gweninterpreter.wordpress.com/)

### How do I target a specific web browser?

By default, gwen-web will target the Firefox browser (as it requires no native 
web driver to be installed).  To target a different browser, you will need to 
[configure](/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide#configuration-settings) the `gwen.web.browser` setting 
and install a [native web driver](/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide#native-web-drivers).

### Do I need to develop page objects or compile any code?

No, gwen-web uses page scopes to emulate page objects and does away with 
development and compilation altogether through a [prescribed DSL](http://htmlpreview.github.io/?https://github.com/gwen-interpreter/gwen-web/blob/master/docs/dsl/gwen-web-dsl.html). 
- See also: [Page Objects Begone](https://warpedjavaguy.wordpress.com/2014/08/27/page-objects-begone/)

### Can I change the selenium implementation?

Yes, see [Changing the Selenium version](/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide#changing-the-selenium-version).

### Can I locate elements in frames or other elements?

Yes, see [Locator Chaining](Locator-Chaining)

### Can I drive multiple browsers from a single feature?
Yes, you can allocate names to browser sessions and switch between them. See [Named Browser Sessions](Named-Browser-Sessions).

### Can I run Gwen on Sauce Labs?
Yes, see [Sauce Labs Integration](Gwen-Web-User-Guide#sauce-labs-integration).
