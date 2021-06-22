[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen Web FAQ
============

- [What is Gwen-Web?](#what-is-gwen-web)
- [Can I get support?](#can-i-get-support)
- [How do I target a specific web browser?](#how-do-i-target-a-specific-web-browser)
- [Do I need to develop page objects or compile any code?](#do-i-need-to-develop-page-objects-or-compile-any-code)
- [Can I change the selenium implementation?](#can-i-change-the-selenium-implementation)
- [Can I locate elements in frames or other elements?](#can-i-locate-elements-in-frames-or-other-elements)
- [Can I drive multiple browsers from a single feature?](#can-i-drive-multiple-browsers-from-a-single-feature)
- [Can I run Gwen on Sauce Labs?](#can-i-run-gwen-on-sauce-labs)
- [Can I run Gwen on BrowserStack?](#can-i-run-gwen-on-browserstack)
- [Can I integrate Gwen with Maven?](#can-i-integrate-gwen-with-maven)
- [Does Gwen work with web pages built on modern JavaScript frameworks?](#does-gwen-work-with-web-pages-built-on-modern-javascript-frameworks)
- [Can I run a headless browser?](#can-i-run-a-headless-browser)
- [Can I run Gwen on Jenkins?](#can-i-run-gwen-on-jenkins)
- [Can I do visual testing?](#can-i-do-visual-testing)
- [Can I emulate mobile devices in browser?](#can-i-emulate-mobile-devices-in-browser)
- [How do I upload files to a file input field?](#how-do-i-upload-files-to-a-file-input-field)
- [Can Gwen help me to write good Gherkin?](#can-gwen-help-me-to-write-good-gherkin)
- [Can I send my Gwen results to Report Portal?](#can-i-send-my-gwen-results-to-report-portal)

> See also:
- The [Gwen FAQ](/gwen-interpreter/gwen/wiki/FAQ)
- The [Gwen blog](https://gweninterpreter.wordpress.com/)

### What is Gwen-Web?

Gwen-Web is a [Gherkin](https://docs.cucumber.io/gherkin/reference/) interpreter that converts Given-When-Then statements into code that executes on browsers to automate web application testing and repetitive online processing. A [Gwen interpreter](https://github.com/gwen-interpreter/gwen-web/blob/master/README.md) with prebuilt and ready to use web automation capabilities built on top of Selenium.

### Can I get support?
Join our Gwen user network at [Gwenify](https://www.gwenify.com/) to get access to the user community and company level support for your workplace.

### How do I target a specific web browser?

By default, Gwen will target the Chrome browser. To target a different browser, just provide the name of the browser as your first argument to Gwen. `chrome, firefox, safari, ie, edge` are the supported browser names.

### Do I need to develop page objects or compile any code?

No, Gwen uses page scopes to emulate page objects and does away with 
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

### Can I run a headless browser?
Yes, set the following [headless setting](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebbrowserheadless) to true:
- `gwen.web.browser.headless=true`

### Can I run Gwen on Jenkins?
Yes, see [running Gwen workspaces on Jenkins](https://gweninterpreter.wordpress.com/2018/02/06/running-gwen-workspaces-on-jenkins/)

### Can I do visual testing?
Yes, we support [visual testing with AppliTools](/gwen-interpreter/gwen-web/wiki/Visual-Testing).

### Can I emulate mobile devices in browser?
Yes, see [mobile emulation](https://github.com/gwen-interpreter/gwen-web/wiki/Mobile-Emulation).

### How do I upload files to a file input field?

1. Define a locator for the file input field:

    `Given the file input field can be located by xpath "//input[@type='file']"`
2. Use the following DSL to set the path to the file you want upload: 

   `When I type "absolute/path/to/file.ex" in the file input field`

Note that you can only use absolute paths. If you wish, you can use system properties or a custom Gwen setting to reference the location of the file: 

   `When I type "${user.dir}/file.ext" in the file input field`
   - where `user.dir` is a standard system property

   `When I type "${custom.dir}/file.ext" in the file input field`
   - where `custom.dir` is a custom property defined in your Gwen settings file

### Can Gwen help me to write good Gherkin?
The [`gwen.behavior.rules`](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenbehaviorrules) setting, when set to `strict`, can help you to write [Strictly Good Gherkin](https://gweninterpreter.wordpress.com/2020/03/09/strictly-good-gherkin-with-gwen/).

### Can I send my Gwen results to Report Portal?
Yes, Gwen provides [seamless integration with report portal](https://github.com/gwen-interpreter/gwen/wiki/Report-Portal-Integration) for centralised reporting and analytics. 
