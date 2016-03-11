[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web
========

Gwen-Web is a web automation engine that runs inside the [Gwen](https://github.com/gwen-interpreter/gwen) interpreter. It allows teams to automate front end web tests by writing 
[Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin) feature specifications instead of code.
A [prescribed DSL](http://htmlpreview.github.io/?https://github.com/gwen-interpreter/gwen-web/blob/master/docs/dsl/gwen-web-dsl.html) delegates to [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver) under the covers for you to free you from development concerns. You can also declaratively compose your own custom DSL with annotated 
[@StepDef](/gwen-interpreter/gwen/wiki/Meta-Features#compostable-steps) Scenarios that can accept parameters and call other steps. [Meta features](/gwen-interpreter/gwen/wiki/Meta-Features) can help eliminate redundancies and give you the flexibility to be as imperative or as declarative as you like in your approach to writing features.

See also:
- The [Gwen Blog](https://gweninterpreter.wordpress.com)

## Key Features

* Tests are plain text specifications
* Tests can be run in batch mode or interactively
* Tests can be run sequentially or in parallel
* Tests can be data driven (using csv data feeds)
* REPL console allows verifying before running
* Cross browser support
* Remote web driver support
* Screenshot capture and slideshow playback
* [Interchangeable Selenium](/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide#changing-the-selenium-version) implementation
* [Locator Chaining](/gwen-interpreter/gwen-web/wiki/Locator-Chaining)
* See also: [CHANGELOG](https://github.com/gwen-interpreter/gwen-web/blob/master/CHANGELOG)

## Resources

* [Why Gwen-Web?](/gwen-interpreter/gwen-web/wiki/Why-Gwen-Web)
* [REPL Console](/gwen-interpreter/gwen-web/wiki/REPL-Console)
* [Installation](/gwen-interpreter/gwen-web/wiki/Installation)
* [Getting Started](/gwen-interpreter/gwen-web/wiki/Getting-Started)
* [Gwen-Web User Guide](/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide)
* [Gwen-Web DSL](http://htmlpreview.github.io/?https://github.com/gwen-interpreter/gwen-web/blob/master/docs/dsl/gwen-web-dsl.html)
* [The Gwen Platform](/gwen-interpreter/gwen/wiki/Home)
* [Development Guide](/gwen-interpreter/gwen-web/wiki/Development-Guide)

## Blogs and Articles
- [Page Objects Begone](http://gweninterpreter.wordpress.com/2014/08/27/page-objects-begone/) - 
    See how gwen-web does away with page objects and why coding them is no longer 
    necessary (using a bottom-up approach)
- [Automation By Meta](http://gweninterpreter.wordpress.com/2015/01/12/automation-by-meta/) - 
    How to write a feature file and make it executable (using a top-down approach)
- [gwen-web and Remote Webdriver](https://quietachievingtester.wordpress.com/2015/04/23/remote-webdriver-feature-now-available-in-gwen-web/) 
    - How to enable remote webdriver in gwen-web

## Additional Reading
- Introduction to gwen
  - [Keynote](gwen-web-intro.key?raw=true)
  - [Powerpoint](gwen-web-intro.pptx?raw=true)