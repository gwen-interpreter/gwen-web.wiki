[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web
========

Gwen-Web is a web automation engine that runs inside the [Gwen](https://github.com/gwen-interpreter/gwen) interpreter. It allows teams to automate front end web tests by writing 
[Gherkin](https://docs.cucumber.io/gherkin/reference/) feature specifications instead of code.
A [prescribed DSL](/gwen-interpreter/gwen-web/wiki/Supported-DSL) delegates to [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver) under the covers for you and frees you from development concerns. You can also declaratively compose your own custom DSL with annotated 
[@StepDef](/gwen-interpreter/gwen/wiki/Meta-Features#compostable-steps) Scenarios that can accept parameters and call other steps. [Meta features](/gwen-interpreter/gwen/wiki/Meta-Features) can help eliminate redundancies and give you the flexibility to be as imperative or as declarative as you like in your approach to writing features.

## Key Features

* Tests are plain text [Gherkin](https://docs.cucumber.io/gherkin/reference/) specifications
  * See [Gwen-Web DSL](/gwen-interpreter/gwen-web/wiki/Supported-DSL)
* Tests can be run in [batch mode](/gwen-interpreter/gwen/wiki/Execution-Modes#batch-execution) or [interactively](/gwen-interpreter/gwen/wiki/Execution-Modes#interactive-repl-execution)
* Tests can be run [sequentially](/gwen-interpreter/gwen/wiki/Execution-Modes#serial-execution) or in [parallel](/gwen-interpreter/gwen/wiki/Execution-Modes#parallel-execution)
* Tests can be [data driven](/gwen-interpreter/gwen/wiki/Execution-Modes#csv-data-feeds) (using csv data feeds)
* [Runtime settings](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings)
* [REPL console](/gwen-interpreter/gwen/wiki/REPL-Console) allows verifying before running
* Cross browser support for Chrome, Firefox, Safari, Edge, and IE
* Remote web driver support
* [Screenshot capture and slideshow playback](https://github.com/gwen-interpreter/gwen-web/wiki/Screenshot-Capture-and-Slideshows)
* [Interchangeable Selenium](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#changing-the-selenium-version) implementation
* [Locator Chaining](/gwen-interpreter/gwen-web/wiki/Locator-Chaining)
* [Headless Browser Execution](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebbrowserheadless)
* [Gwen Workspaces](https://gweninterpreter.wordpress.com/2017/12/18/gwen-workspaces/) for easy and consistent Gwen installation, configuration and execution on any workstation or build server.
* [Locator level timeouts](https://github.com/gwen-interpreter/gwen-web/wiki/Locator-Level-Timeouts)
* [Implicit JavaScript Locators](https://github.com/gwen-interpreter/gwen-web/wiki/Implicit-JavaScript-Locators)
* [Synchronized StepDef execution](https://github.com/gwen-interpreter/gwen/wiki/Synchronized-StepDefs)
* [Visual Testing with AppliTools](/gwen-interpreter/gwen-web/wiki/Visual-Testing)
* [Mobile Emulation](/gwen-interpreter/gwen-web/wiki/Mobile-Emulation)

## Resources

* [Getting Started](/gwen-interpreter/gwen-web/wiki/Getting-Started)
* [Why Gwen-Web?](/gwen-interpreter/gwen-web#why-gwen-web)
* [REPL Console](/gwen-interpreter/gwen-web/wiki/REPL-Console)
* [Installation](/gwen-interpreter/gwen-web/wiki/Installation)
* [Gwen-Web User Guide](/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide)
* [Gwen-Web DSL](/gwen-interpreter/gwen-web/wiki/Supported-DSL)
* [The Gwen Platform](/gwen-interpreter/gwen/wiki/Home)
* [Development Guide](/gwen-interpreter/gwen-web/wiki/Development-Guide)

## Blogs and Articles
- The [Gwen Blog](https://gweninterpreter.wordpress.com)
  - [Page Objects Begone](http://gweninterpreter.wordpress.com/2014/08/27/page-objects-begone/) - 
    See how gwen-web does away with page objects and why coding them is no longer 
    necessary (using a bottom-up approach)
  - [Automation By Meta](http://gweninterpreter.wordpress.com/2015/01/12/automation-by-meta/) - 
    How to write a feature file and make it executable (using a top-down approach)
  - [gwen-web and Remote Webdriver](https://quietachievingtester.wordpress.com/2015/04/23/remote-webdriver-feature-now-available-in-gwen-web/) - How to enable remote webdriver in gwen-web

## Additional Reading
- Introduction to gwen
  - [Keynote](gwen-web-intro.key?raw=true)
  - [Powerpoint](gwen-web-intro.pptx?raw=true)