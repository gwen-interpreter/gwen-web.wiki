[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen Settings
=============

Gwen provides several settings that you can configure to control certain runtime aspects. All settings are name value pairs. These settings can be configured in the following ways (in the order of precedence shown):

1. System properties passed to CLI
    - Java `-D` options passed directly to the Gwen launch script in addition to standard [launch options](https://github.com/gwen-interpreter/gwen/wiki/Command-Line-Interface#launch-options)
2. User properties
    - Properties stored in a file called `gwen.properties` in your local user home directory
3. Properties files passed to CLI
    - Properties files passed into Gwen through the `-p` or `--properties` [launch option](https://github.com/gwen-interpreter/gwen/wiki/Command-Line-Interface#launch-options). If a list of properties files is passed in, they are loaded in the order specified with the files at the start of the list having precedence over those at the end.
4. Workspace properties
    - `gwen.properties` file in the root Gwen working directory
5. Global properties
    - ~/.gwen/gwen.properties (global properties)

Gwen Web Runtime Settings
=========================

Driver Manager Settings
-----------------------

As of gwen-web v2.34.0, you can configure any embedded driver manager `wdm.*` configuration settings in your `gwen.properties` file. See the [WebDriverManager documentation](https://github.com/bonigarcia/webdrivermanager#webdrivermanager-api) for information about these configuration settings.

Native Web Driver Settings
--------------------------

All selenium web driver system properties are also supported and can be stored in your browser specific properties files. For example, all the [FireFox driver properties](https://code.google.com/p/selenium/wiki/FirefoxDriver#Important_System_Properties) are supported. See the native web driver documentation to find out what settings are available for your browser.

Core Settings
-------------

The following settings can be used to configure certain runtime aspects of the Gwen web engine. These can be defined in your *gwen.properties* file or in your environment properties files. 

#### Masked Settings

As of v2.48.0, [masked settings](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#masked-settings) can be used to prevent private and sensitive values from being displayed as clear text in logs, reports, traces, and output consoles.

---
#### *Since v1.0.0*
---
##### `gwen.feature.failfast`
- Enables or disables fail fast mode at the feature level. If enabled, will fail a feature as soon as the first scenario in that feature fails before resuming with the next feature (if provided).
  - `true` to enable (default)
  - `false` to disable
---
##### `gwen.feature.failfast.exit`
- If enabled, will exit execution as soon as any feature step fails.
  - `true` to enable
  - `false` to disable (default)
---
##### `gwen.report.slideshow.framespersecond`
- The default number of frames per second (speed) in generated slideshow
  - default is `4`
---
##### `gwen.report.overwrite`
- Overwrites any previously generated report if enabled or creates a timestamped backup otherwise
  - `true` to overwrite (default)
  - `false` to create backup
---
##### `gwen.web.browser`
- Configures the browser that Gwen will use.
  - Valid values include: `chrome` (default), `firefox`, `safari`, `ie`, `edge`
- **Notes:**
  - Edge support available from gwen-web v2.35.0
---
##### `gwen.web.useragent`
- Sets the user agent header in the browser to the literal string value assigned.
---
##### `gwen.web.authorize.plugins`
- Controls whether or not to allow browser plugins to run (for example: Java applets).
  - `true` to enable
  - `false` to disable (default)
---
##### `gwen.web.wait.seconds`
- Sets the maximum number of seconds that Gwen should wait for repeats and assertion conditions to be satisfied before timing out. 
  - Default is `10`
- **Note:**
  - This value will also be used as the locator timeout (implicit web driver wait time) unless [`gwen.web.wait.locator.seconds`](#gwenweblocatorwaitseconds) is set to a different value.
---
##### `gwen.web.maximize`
- Controls whether or not the web driver should maximize the browser window.
  - `true` to maximize
  - `false` to minimize (default)
---
##### `gwen.web.throttle.msecs`
- Sets the number of milliseconds to wait between web driver interactions. Also directly controls web element highlighting duration. This allows you to fine tune the execution speed to suit high or low performant websites and can help remove flakiness due to lag. The default setting of 100 msecs is sufficient for most web sites. Set this to 0 for maximum speed (no waits or element highlighting).
  - Default is `100`
---
##### `gwen.web.highlight.style`
- Sets the HTML style used by the element highlighting mechanism.
  - Default is `background: yellow; border: 2px solid gold;`
---
##### `gwen.web.capture.screenshots`
- Controls whether or not to capture screenshots and generate slideshow.
  - `true` to enable
  - `false` to disable (default)
---
##### `gwen.web.capture.screenshots.highlighting`
- Controls whether or not to capture screenshots of element highlighting (in addition to just screenshots).
  - `true` to enable
  - `false` to disable (default)
---
##### `gwen.web.remote.url`
- If set, allows gwen-web to connect to a remote selenium service at the specified URL.
  - To use selenium grid server: `http://host:port/wd/hub`
  - To use sauce labs: `http://:@ondemand.saucelabs.com:80/wd/hub`
  - To use BrowserStack: `https://username:accessKey@hub-cloud.browserstack.com/wd/hub`
---
##### `gwen.web.accept.untrusted.certs`
- Controls whether or not the web driver should accept untrusted (self signed) SSL certificates.
  - `true` to accept (default)
  - `false` to deny 
---
##### `gwen.web.suppress.images`
- Controls whether or not images are rendered in the browser (supported for firefox browser only).
  - `true` to suppress image rendering
  - `false` to include image rendering (default)
---
##### `gwen.web.chrome.extensions`
- Comma separated list of paths to chrome extensions (crx files or directories) to load.
---
##### `log4j.configuration`
- File path or local file URL to log4j configuration file. Be sure to use forward slashes instead of backslashes.
  - Example: `file:/path-to-log4j-config-file`
  - If not specified, then the log4j.properties bundled in the binary is used (default)
---
#### *Since v1.3.0*
---
##### `gwen.rampup.interval.seconds`
- Sets the ramp up interval (in seconds) for staggered parallel execution (supported for parallel execution mode only).
  - If it is not set or is set to zero, then no staggering will occur (default). 
  - See also: Add ramp up interval for [staggered parallel execution](https://github.com/gwen-interpreter/gwen/wiki/FAQ#can-i-set-a-ramp-up-interval-for-staggered-parallel-execution)
---
##### `gwen.report.suppress.meta`
- Controls whether or not meta reports should be suppressed when generating HTML reports.
  - `true` to suppress meta reporting
  - `false` enable it (default)
---
#### *Since v1.4.0*
---
##### `gwen.web.capture.screenshots.duplicates`
- Controls whether or not consecutive duplicate screenshots should be captured or discarded.
  - `true` to keep duplicates
  - `false`to discard duplicates (default)
---
#### *Since v1.8.0*
---
##### `gwen.web.chrome.args`
- Comma separated list of [chrome arguments](https://peter.sh/experiments/chromium-command-line-switches/) to pass the web driver. See also [`gwen.web.chrome.args.<uniqueSuffix>`](#gwenwebchromeargsuniquesuffix)
---
#### *Since v1.10.0*
---
##### `gwen.web.chrome.prefs`
- Comma separated list of [chrome preferences](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/pref_names.cc) (name=value pairs)
---
##### `gwen.web.chrome.pref.<name>`
- Where `<name>` is a [chrome preference name](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/pref_names.cc)
- Sets a desired chrome preference on the underlying web driver. Only preferences that accept values of type `String`, `Integer`, or `Boolean` are supported.
- Each setting is a new entry with a different `<name>` (you can configure as many as you need)
- Example: 
  - `gwen.web.chrome.pref.download.default_directory = path/to/dir`
    - Here `<name>` is `download.default_directory` and the value is a destination folder path string
---

#### *Since v2.4.0*
---
##### `gwen.auto.discover.meta`
- Controls whether or not to enable or disable automatic discovery of meta files. Disabling this will prevent Gwen from automatically discovering and loading meta files in the path of an executing feature, forcing the user to control explicitly through the `-m/--meta` command line option which meta files to load.
  - `true` to enable (default)
  - `false` to disable 
---
##### `gwen.auto.discover.data.csv`
- Controls whether or not to enable or disable automatic discovery of CSV data files. Disabling this will prevent Gwen from automatically discovering and loading CSV files in the path of an executing feature, forcing the user to control explicitly through the `-i/--import` command line option which CSV files to load.
  - `true` to enable (default)
  - `false` to disable 
---
#### *Since v2.14.0*
---
##### `gwen.web.browser.headless`
- Controls whether or not to run the browser in headless mode.
  - `true` to run headless
  - `false` otherwise (default)
- **Notes:**
  - Chrome, Edge and Firefox currently supported
    - Requires latest web browser and associated web driver
---
#### *Since v2.15.0*
---
##### `gwen.web.capability.<name>`
- Where `<name>` is a [desired capability name (or key)](https://github.com/SeleniumHQ/selenium/wiki/DesiredCapabilities)
- Sets a desired web capability on the underlying web driver. Some of these are browser specific. If you set a capability that is not support for the browser you are targeting, then it will have no effect and be ignored. Only capabilities that accept values of type `String`, `Integer`, or `Boolean` are supported.
- Each setting is a new entry with a different `<name>` (you can configure as many as you need)
- Example: 
  - `gwen.web.capability.ignoreZoomSetting = true`
    - Here `<name>` is `ignoreZoomSetting` and the value is a Boolean type
---
#### *Since v2.19.0*
---
##### `gwen.web.locator.wait.seconds`
- Sets the maximum number of seconds that Gwen should wait for web elements to become available before timing out.
  - Default is [`gwen.web.wait.seconds`](#gwenwebwaitseconds) or `10` seconds if no value is configured for that setting
---
##### `gwen.web.implicit.js.locators`
- Determines whether or not Gwen should implicitly convert all locators to JavaScript for greater reliability with web pages that dynamically display or render elements and manipulate the DOM. See [Implicit JavaScript Locators](https://github.com/gwen-interpreter/gwen-web/wiki/Implicit-JavaScript-Locators) for more info.
  - `true` to enable
  - `false` to disable (default)
---
#### *Since v2.20.0*
---
##### `gwen.web.firefox.prefs`
- Comma separated list of [firefox preferences](http://kb.mozillazine.org/About:config_entries) (name=value pairs)
---
##### `gwen.web.firefox.pref.<name>`
- Where `<name>` is a [firefox preference name](http://kb.mozillazine.org/About:config_entries)
- Sets a desired firefox preference on the underlying web driver. Only preferences that accept values of type `String`, `Integer`, or `Boolean` are supported.
- Each setting is a new entry with a different `<name>` (you can configure as many as you need)
- Example: 
  - `gwen.web.firefox.pref.browser.download.defaultFolder = path/to/dir`
    - Here `<name>` is `browser.download.defaultFolder` and the value is a destination folder path string
---
#### *Since v2.22.0*
---
##### `gwen.web.implicit.element.focus`
- Determines whether or not Gwen should put the focus on elements before performing operations on them. It may help to disable this setting (set it to `false`) in [parallel execution mode](https://github.com/gwen-interpreter/gwen/wiki/Execution-Modes#parallel-execution) where multiple browser sessions are executing at the same  time and contending for focus.
  - `true` to enable (default)
  - `false` to disable
---
#### *Since v2.23.0*
---
##### `gwen.web.chrome.args.<uniqueSuffix>`
- Sets the [arguments](https://peter.sh/experiments/chromium-command-line-switches/) to pass to the chrome driver. 
  - Where `<uniqueSuffix>` is an arbitrarily unique identifier
  - For example, the following settings.. 
    ```
    gwen.web.chrome.args.0=--ignore-certificate-errors
    gwen.web.chrome.args.1=--window-size=1920,1080
    ```
    ..will result in the following 2 arguments being passed to chrome driver:
    - `--ignore-certificate-errors`
    - `--window-size=1920,1080`
---
#### *Since v2.27.0*
---
##### `gwen.web.browser.size`
- Sets the size of the browser window. Format is `width x height`. This setting is only applicable if [`gwen.web.maximize`](#gwenwebmaximize) is `false` or not set.
  - Example: `1200x800` for height 1200 and width 200.
---
#### *Since v2.30.0*
---
##### `gwen.assertion.mode`
- Controls whether or not hard, soft or sustained assertions are enabled.
  - `hard` to halt execution on first assertion error and report failure (default)
  - `soft` to collect all assertion errors and continue execution whilst reporting them as failures
  - `sustained` to collect all assertion errors and continue execution without reporting them as failures
---
#### *Since v2.31.0*
---
##### `gwen.web.sendKeys.clearFirst`
- Controls whether or not Gwen will clear text fields before sending keys to them.
  - `true` to enable
  - `false` to disable (default)
---
#### *Since v2.32.0*
---
##### `gwen.applitools.eyes.enabled`
- Controls whether or not [visual testing with AppliTools](/gwen-interpreter/gwen-web/wiki/Visual-Testing) is enabled or not. When disabled, visual testing steps will perform no operation and will be greyed out in [Gwen reports](https://github.com/gwen-interpreter/gwen/wiki/Evaluation-Reports).
  - `true` to enable (default)
  - `false` to disable
##### `gwen.applitools.eyes.batchName`
- Sets the batch name in [AppliTools for visual testing](/gwen-interpreter/gwen-web/wiki/Visual-Testing) (default value is 'Gwen visual tests'). Each invocation of Gwen is a new batch.
##### `gwen.applitools.eyes.appName`
- Sets the application name in [AppliTools for visual testing](/gwen-interpreter/gwen-web/wiki/Visual-Testing). If not set then the name will be derived from the file path of the feature being executed. If the execution is in the [Gwen REPL](https://github.com/gwen-interpreter/gwen/wiki/REPL-Console) console, then it will default to 'Gwen REPL'.
---
#### *Since v2.33.0*
---

#### [Mobile emulation](/gwen-interpreter/gwen-web/wiki/Mobile-Emulation)

##### _Mobile emulation by device name_

##### `gwen.web.chrome.mobile.deviceName`
- Sets the [mobile device name](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-a-Known-Mobile-Device) to emulate in Chrome browser

##### _Mobile emulation by device metrics_

##### `gwen.web.chrome.mobile.width`
- Sets the [mobile device width](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Chrome browser. Cannot be used in conjunction with [`gwen.web.chrome.mobile.deviceName`](#gwenwebchromemobiledevicename).
  - integer value

##### `gwen.web.chrome.mobile.height`
- Sets the [mobile device height](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Chrome browser. Cannot be used in conjunction with [`gwen.web.chrome.mobile.deviceName`](#gwenwebchromemobiledevicename).
  - integer value

##### `gwen.web.chrome.mobile.pixelRatio`
- Sets the [mobile device pixel ratio](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Chrome browser. Cannot be used in conjunction with [`gwen.web.chrome.mobile.deviceName`](#gwenwebchromemobiledevicename).
  - floating point decimal value

##### `gwen.web.chrome.mobile.touch`
- Sets the [mobile device touch mode](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Chrome browser. Cannot be used in conjunction with [`gwen.web.chrome.mobile.deviceName`](#gwenwebchromemobiledevicename).
  - `true` to enable (default)
  - `false` to disable

##### `gwen.web.chrome.mobile.userAgent`
- Sets the [mobile device user agent](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Chrome browser. Cannot be used in conjunction with [`gwen.web.chrome.mobile.deviceName`](#gwenwebchromemobiledevicename).
  - string value

---
#### *Since v2.38.0*
---
##### `gwen.state.level`
- Controls if state is maintained at the feature or scenario [level](https://github.com/gwen-interpreter/gwen/wiki/State-Levels) during execution.
  - `feature` to give each feature a state that is shared across scenarios (default)
  - `scenario` to give each scenario a new state that is not shared across scenarios

---
#### *Since v2.39.0*
---
##### `gwen.feature.mode`
- Controls whether or not to enforce declarative or imperative features. 
  - `imperative` to permit imperative steps in features (default)
  - `declarative` to prohibit imperative steps in features and force them to meta. Consider also enabling [`gwen.associative.meta`](#gwenassociativemeta) with this option.

---
#### *Since v2.40.0*
---
##### `gwen.associative.meta`
-   If enabled, then if a meta file has the same name (excluding file extension) and is 
    in the same location as a feature, then Gwen will load that meta last for that feature only 
    and skip over all other meta in the path to the feature that is associated in same way to any 
    other features. This enables users to define meta that is bound to one feature only by defining 
    it in a meta file in the same location as the feature and naming it with the same name as the 
    feature but with the .meta extension instead (handy for cases where a meta per feature is desirable).
  - `false` to disable (default)
  - `true` to enable ([`gwen.auto.discover.meta`](#gwenautodiscovermeta) must also be enabled (which it is by default))

---
#### *Since v2.41.0*
---
##### `gwen.behavior.rules`
- Determines whether strict or lenient rules around *Given-When-Then* usage should be enforced in features. Note 
  that `gwen.behaviour.rules` is an alias for this setting.
  - `strict` : enforces the following rules and reports errors if they are violated by features:
     - Steps in scenarios and backgrounds must satisfy *Given-When-Then* order
     - *Given* steps must set context
     - *When* steps must perform actions
     - *Then* steps must perform assertions
     - *But* steps must perform assertions (and are permitted after *Then* steps)
     - `StepDefs` tagged with:
       - `@Context` : can only be called by *Givens*
       - `@Action` : can only be called by *Whens*
       - `@Assertion` : can only be called by *Thens* or *Buts*
  - `lenient` : no such rules are enforced (default)

---
#### *Since v2.42.0*
---
##### `gwen.feature.dialect`
- Sets the default [dialect](https://cucumber.io/docs/gherkin/reference/#gherkin-dialects) for Gherkin keywords in feature files and the REPL console (so you don't have to set the `# language` header in every feature file). Default is `en`. Note that dialects do not apply to meta files which must use English keywords.
---
#### *Since v2.43.0*
---
##### `gwen.web.sendKeys.clickFirst`
- Controls whether or not Gwen will click input fields before sending keys to them.
  - `true` to enable
  - `false` to disable (default)
---
#### *Since v2.44.0*
---
##### `gwen.web.chrome.path`
- Set to override path to the Chrome browser binary. If not set, chromedriver will use the default system Chrome install. On macOS, this should be the actual binary, not just the app (e.g., `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`).
---
##### `gwen.web.firefox.path`
- Set to override path to the Firefox browser binary. If not set, geckodriver will use the default system Firefox install. On macOS, this should be the actual binary, not just the app (e.g, `/Applications/Firefox.app/Contents/MacOS/firefox`).
---
##### `gwen.web.remote.localFileDetector`
- Determines whether or not the local file detector on remote webdriver will be enabled (ignored if [`gwen.web.remote.url`](#gwenwebremoteurl) is not set) - 
  - `true` to enable
  - `false` to disable (default)
---
#### *Since v2.45.0*
---
##### `gwen.parallel.maxThreads`
- Determines the maximum number of concurrent threads used for parallel execution. 
  - Number denoting the max number of threads to use (must be greater than one)
  - Defaults to the number of available processors on the host platform if not specified or if over specified
---
#### *Since v2.48.0*
---
##### `gwen.mask.char`
- Sets the masking character to use for hiding [Masked Settings](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#masked-settings) from view.
  - Default value is the `●` character.

---
#### *Since v2.53.0*
---
##### `gwen.web.edge.extensions`
- Comma separated list of paths to edge extensions (crx files or directories) to load.
---
##### `gwen.web.edge.args`
- Comma separated list of [edge arguments](https://peter.sh/experiments/chromium-command-line-switches/) to pass the web driver. See also [`gwen.web.edge.args.<uniqueSuffix>`](#gwenwebedgeargsuniquesuffix)
---
##### `gwen.web.edge.prefs`
- Comma separated list of [edge preferences](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/pref_names.cc) (name=value pairs)
---
##### `gwen.web.edge.pref.<name>`
- Where `<name>` is a [edge preference name](https://chromium.googlesource.com/chromium/src/+/master/chrome/common/pref_names.cc)
- Sets a desired edge preference on the underlying web driver. Only preferences that accept values of type `String`, `Integer`, or `Boolean` are supported.
- Each setting is a new entry with a different `<name>` (you can configure as many as you need)
- Example: 
  - `gwen.web.edge.pref.download.default_directory = path/to/dir`
    - Here `<name>` is `download.default_directory` and the value is a destination folder path string
---
##### `gwen.web.edge.args.<uniqueSuffix>`
- Sets the [arguments](https://peter.sh/experiments/chromium-command-line-switches/) to pass to the edge driver. 
  - Where `<uniqueSuffix>` is an arbitrarily unique identifier
  - For example, the following settings.. 
    ```
    gwen.web.edge.args.0=--ignore-certificate-errors
    gwen.web.edge.args.1=--window-size=1920,1080
    ```
    ..will result in the following 2 arguments being passed to edge driver:
    - `--ignore-certificate-errors`
    - `--window-size=1920,1080`
---
##### `gwen.web.edge.path`
- Set to override path to the Edge browser binary. If not set, edgedriver will use the default system Edge install. On macOS, this should be the actual binary.
---

##### _Edge mobile emulation by device name_

##### `gwen.web.edge.mobile.deviceName`
- Sets the [mobile device name](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-a-Known-Mobile-Device) to emulate in Edge browser

##### _Edge mobile emulation by device metrics_

##### `gwen.web.edge.mobile.width`
- Sets the [mobile device width](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Edge browser. Cannot be used in conjunction with [`gwen.web.edge.mobile.deviceName`](#gwenwebedgemobiledevicename).
  - integer value

##### `gwen.web.edge.mobile.height`
- Sets the [mobile device height](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Edge browser. Cannot be used in conjunction with [`gwen.web.edge.mobile.deviceName`](#gwenwebedgemobiledevicename).
  - integer value

##### `gwen.web.edge.mobile.pixelRatio`
- Sets the [mobile device pixel ratio](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Edge browser. Cannot be used in conjunction with [`gwen.web.edge.mobile.deviceName`](#gwenwebedgemobiledevicename).
  - floating point decimal value

##### `gwen.web.edge.mobile.touch`
- Sets the [mobile device touch mode](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Edge browser. Cannot be used in conjunction with [`gwen.web.edge.mobile.deviceName`](#gwenwebedgemobiledevicename).
  - `true` to enable (default)
  - `false` to disable

##### `gwen.web.edge.mobile.userAgent`
- Sets the [mobile device user agent](https://sites.google.com/a/chromium.org/chromedriver/mobile-emulation#TOC-Specifying-Individual-Device-Attributes) to emulate in Edge browser. Cannot be used in conjunction with [`gwen.web.edge.mobile.deviceName`](#gwenwebedgemobiledevicename).
  - string value


### Environment Variables

##### `JAVA_HOME`
- By default, Gwen will run on the [Java](FAQ#what-version-of-java-do-i-need) version that is set on the system `PATH` of your environment. If you want to leave that as the default on your system and run Gwen on a different version of Java, then you can set the `JAVA_HOME` environment variable to point to that version. Note that if you set this variable, it must point to the root Java installation directory and not the `bin` directory that resides in it.
---
##### `JAVA_OPTS`
- Use this to set the default Java options for every Gwen invocation.
---
##### `GWEN_CLASSPATH`
- Use this to add external Java libraries (JARs) to the Gwen classpath.  For example, if you are using [SQL data bindings](SQL-Data-Bindings), then you will need to include the JDBC driver JAR for your database in this variable. Multiple entires can be separated using the standard classpath delimiter for your platform (`;` for Windows, `:` for Unix).
---
##### `HTTPS_PROXY`
- If you are behind a firewall, you will need to set this variable to your proxy configuration in one of the following formats so that the [embedded WebDriverManager](https://github.com/gwen-interpreter/gwen-web/wiki/Web-Driver-Management) can access the internet and download web drivers for your browser.
  - `host:port`
  - `username:password@host:port`
    - Or use 1st option and set username and password in the `HTTPS_PROXY_USER` and 
     `HTTPS_PROXY_PASS` variables respectively
---

#### Changing the Selenium version

##### `SELENIUM_HOME`
- By default, gwen-web uses the latest selenium implementation bundled in its 
distributions so you do not need to download and install selenium yourself. 
If you have an older browser or for some other reason would like to use an earlier 
version of selenium, then you can download the `selenium-java` 
ZIP distribution that you desire from the [selenium downloads](http://www.seleniumhq.org/download/) 
page and unpack it to a location on your drive and then set the `SELENIUM_HOME` 
environment variable to point to that location. Gwen will then use that selenium version 
when it is next invoked.

### Sauce Labs integration

When using the RemoteWebDriver with gwen-web, by changing the user property
`gwen.web.remote.url` to something that includes saucelabs username and apikey
you are able to run tests via saucelabs.  This allows you to connect to over 700
different browser combinations. [Sauce Labs Platforms](https://saucelabs.com/platforms/)

The format of the saucelabs remote webdriver is as follows:
```
http://<saucelabsusername>:<saucelabsapikey>@ondemand.saucelabs.com:80/wd/hub
```

As an example, using a fictitious account on saucelabs:
```
gwen.web.remote.url = 
  http://thisIsMySauceUsername:35945f7d-8880-4685-ce89-c8c8c830c88f@ondemand.saucelabs.com:80/wd/hub
```

See also: [Running Gwen on BrowserStack](https://gweninterpreter.wordpress.com/2018/06/16/running-gwen-on-browserstack/)

### Logging settings

All log4j system properties are also supported. The following logging 
configuration is used by default if no `log4j.configuration` setting 
is specified. For more information about log4j, 
see [the log4j FAQ](http://logging.apache.org/log4j/1.2/faq.html).

```
# Set root logger level to INFO and append to STDOUT
log4j.rootLogger=INFO, STDOUT

# STDOUT is set to be a ConsoleAppender.
log4j.appender.STDOUT=org.apache.log4j.ConsoleAppender

# STDOUT uses PatternLayout.
log4j.appender.STDOUT.layout=org.apache.log4j.PatternLayout
log4j.appender.STDOUT.layout.ConversionPattern=%p - %m%n

# Gwen logging level
log4j.logger.gwen=INFO
```