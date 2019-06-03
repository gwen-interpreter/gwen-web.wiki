[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web FAQ
============

- [How do I target a specific web browser?](#how-do-i-target-a-specific-web-browser)
- [Do I need to develop page objects or compile any code?](#do-i-need-to-develop-page-objects-or-compile-any-code)
- [Can I change the selenium implementation?](#can-i-change-the-selenium-implementation)
- [Can I locate elements in frames or other elements?](#can-i-locate-elements-in-frames-or-other-elements)
- [Can I drive multiple browsers from a single feature?](#can-i-drive-multiple-browsers-from-a-single-feature)
- [Can I run Gwen on Sauce Labs?](#can-i-run-gwen-on-sauce-labs)
- [Can I run Gwen on BrowserStack?](#can-i-run-gwen-on-browserstack)
- [Can I integrate Gwen with Maven?](#can-i-integrate-gwen-with-maven)
- [Does Gwen work with web pages built on modern JavaScript frameworks?](#does-gwen-work-with-web-pages-built-on-modern-javascript-frameworks)
- [Does Gwen have a package manager?](#does-gwen-have-a-package-manager)
- [Can I run a headless browser?](#can-i-run-a-headless-browser)
- [Can I run Gwen on Jenkins?](#can-i-run-gwen-on-jenkins)
- [Can I do visual testing?](#can-i-do-visual-testing)
- [Can I emulate mobile devices in browser?](#can-i-emulate-mobile-devices-in-browser)

> See also:
- The [Gwen FAQ](/gwen-interpreter/gwen/wiki/FAQ)
- The [Gwen blog](https://gweninterpreter.wordpress.com/)

### How do I target a specific web browser?

By default, gwen-web will target the Firefox browser (as it requires no native 
web driver to be installed).  To target a different browser, you will need to 
[configure](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#configuration-settings) the `gwen.web.browser` setting 
and install a [native web driver](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#native-web-drivers).

### Do I need to develop page objects or compile any code?

No, gwen-web uses page scopes to emulate page objects and does away with 
development and compilation altogether through a [prescribed DSL](/gwen-interpreter/gwen-web/wiki/Supported-DSL). 
- See also: [Page Objects Begone](https://gweninterpreter.wordpress.com/2014/08/27/page-objects-begone/)

### Can I change the selenium implementation?

Yes, see [Changing the Selenium version](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#changing-the-selenium-version).

### Can I locate elements in frames or other elements?

Yes, see [Locator Chaining](Locator-Chaining)

### Can I drive multiple browsers from a single feature?
Yes, you can allocate names to browser sessions and switch between them. See [Named Browser Sessions](Named-Browser-Sessions).

### Can I run Gwen on Sauce Labs?
Yes, see [Sauce Labs Integration](Runtime-Settings#sauce-labs-integration).

### Can I run Gwen on BrowserStack?
Yes, see [Running Gwen on BrowserStack](https://gweninterpreter.wordpress.com/2018/06/16/running-gwen-on-browserstack/).

### Can I integrate Gwen with Maven?
Yes, see [Integrating Gwen with Maven](https://gweninterpreter.wordpress.com/2016/10/05/integrating-gwen-with-maven/)

### Does Gwen work with web pages built on modern JavaScript frameworks?
It works with the majority of them. We did an evaluation on 33 popular JS implementations of the publicly available [todoMVC](http://todomvc.com/) web app and had success with 28 of them. You can read more about the evaluation [here](https://gweninterpreter.wordpress.com/2017/03/30/evaluating-gwen-with-modern-javascript-web-apps/).

### Does Gwen have a package manager?
Yes, see [gwen-gpm](https://github.com/gwen-interpreter/gwen-gpm/blob/master/README.md). References are also included in the installation notes of all gwen engines (example: [gwen-web install notes](https://github.com/gwen-interpreter/gwen-web/wiki/Installation)).

### Can I run a headless browser?
Yes, set the following [headless setting](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebbrowserheadless) to true:
- `gwen.web.browser.headless=true`

### Can I run Gwen on Jenkins?
Yes, see [running Gwen workspaces on Jenkins](https://gweninterpreter.wordpress.com/2018/02/06/running-gwen-workspaces-on-jenkins/)

### Can I do visual testing?
Yes, we support [visual testing with AppliTools](/gwen-interpreter/gwen-web/wiki/Visual-Testing).

### Can I emulate mobile devices in browser?
See [mobile emulation settings for chrome](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#mobile-emulation-by-device-name).