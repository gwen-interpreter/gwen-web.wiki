[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web User Guide
===================

See also:
* [Supported DSL](http://htmlpreview.github.io/?https://github.com/gwen-interpreter/gwen-web/blob/master/docs/dsl/gwen-web-dsl.html) (cheat sheet)

Invoking Gwen
-------------

```
Usage: install-dir/bin/gwen.sh|gwen.bat [options] [<features>]

  [options]
  --version
        Prints the implementation version
  --help
        Prints this usage text
  -b | --batch
        Batch/server mode
  -| | --parallel
        Parallel batch execution mode)
  -p <properties files> | --properties <properties files>
        Comma separated list of properties file paths
  -r <report directory> | --report <report directory>
        Evaluation report output directory
  -f <formats> | --formats <formats>
        Comma separated list of report formats to produce
         - Supported formats include: html,junit (default is html)
  -t <tags> | --tags <tags>
        Comma separated list of @include or ~@exclude tags
  -n | --dry-run
        Do not evaluate steps on engine (validate for correctness only)
  -i <input data file> | --input-data <input data file>
        Input data (CSV file with column headers)
  -m <meta files> | --meta <meta files>
        Comma separated list of meta file paths

  [<features>]
       Space separated list of feature files and/or directory paths
```

REPL Commands
-------------

The following commands are available within the gwen REPL console (these can 
also be displayed in the REPL by typing `help`).

```
Gwen REPL commands:

help
  Displays this help text
  
env [switch] ["filter"]
  Lists attributes in the current environment
    Only lists visible attributes if no options are specified
    switch :
      -a : to list all attributes in all scopes
      -f : to list all attributes in the feature (global) scope
    filter : literal string or regex filter expression

history
  Lists all previously entered commands

!<#>
  Executes a previously entered command (history bang operator)
    # : the history command number

Given|When|Then|And|But <step>
  Evaluates a step
    step : the step expression

exit|quit|bye
  Closes the REPL session and exits

<tab>
  Press tab key at any time for tab completion
```

Changing the Selenium version
-----------------------------
By default, gwen-web uses the selenium implementation bundled in the 
distribution (see selenium JARs in the lib dir). If you would like to use a 
different version of selenium instead, then you can download the 
`selenium-java` ZIP distribution you desire from the 
[selenium downloads](http://www.seleniumhq.org/download/) page and unpack it 
to a location on your drive and then set the `SELENIUM_HOME` environment 
variable to point to that location. Gwen will then use that selenium version 
when it is next invoked.

Configuration Settings
----------------------

The following settings can be used to configure certain runtime aspects. These can be defined in 
your local `gwen.properties` file (located in your user home directory) or in a separate properties 
file provided through the `-p|--properties` command line option.

| Property/Setting                            | Default value  | Supported Values | Description |
| ------------------------------------------- | -------------- | ---------------- | ----------- |
| `gwen.feature.failfast`                     | true           | `true` to enable, `false` otherwise | Enables or disables fail fast mode at the feature level. If enabled, will fail a feature as soon as the first scenario in that feature fails before resuming with the next feature (if provided). |
| `gwen.feature.failfast.exit`                | false          | `true` to enable, `false` otherwise | If enabled, will exit execution as soon as any feature step fails. |
| `gwen.report.slideshow.framespersecond`     | 1              | Number of frames per second | The default number of frames per second (speed) in generated slideshow |
| `gwen.report.overwrite`                     | false          | `true` to enable, `false` otherwise | Overwrites any previously generated report if enabled or creates a timestamped backup otherwise |
| `gwen.web.browser`                          | firefox        | `firefox`, `chrome`, `safari`, or `ie` | Configures the target browser to use. |
| `gwen.web.useragent`                        |                | Any string literal | Set the user agent header in the browser to the literal specified. |
| `gwen.web.authorize.plugins`                | false          | `true` to allow, `false` otherwise | Controls whether or not to allow browser plugins to run (for example: Java applets). |
| `gwen.web.wait.seconds`                     | 10             | Number of seconds | Sets the maximum number of seconds the web driver should wait for web elements to become available before timing out. |
| `gwen.web.maximize`                         | false          | `true` to maximize, `false` otherwise | Controls whether or not the web driver should maximize the browser window. |
| `gwen.web.throttle.msecs`                   | 200            | Number of milliseconds | Sets the number of milliseconds to wait for the web driver and web browser to synchronize with each other between interactions. Also directly controls element highlighting duration. |
| `gwen.web.highlight.style`                  | background: yellow; border: 2px solid gold; | HTML style string | Sets the look and feel of element highlighting. |
| `gwen.web.capture.screenshots`              | false          | `true` to capture screenshots and generate slideshow, `false` otherwise | Controls whether or not to capture screenshots and generate slideshow |
| `gwen.web.capture.screenshots.highlighting` | false          | `true` to capture screenshot highlighting, `false` otherwise | Controls whether or not to capture screenshots of element highlighting |
| `gwen.web.remote.url`                       |                | http://host:port/wd/hub | If set, allows gwen-web to connect to the remote webdriver at the specified URL. |
| `gwen.web.accept.untrusted.certs`           | true           | `true` to accept untrused SSL certs, `false` otherwise | Controls whether or not the web driver should accept untrusted (self signed) SSL certificates |
| `gwen.web.suppress.images`  (firefox only)  | false          | `true` to not render images in browser, `false` otherwise | Controls whether or not images are rendered in the browser |
| `gwen.web.chrome.extensions` (chrome only)  |                | Comma separated list of paths to chrome extensions (crx files or directories) to load |
| `log4j.configuration`                       |                | URL to log4j configuration file (example: `file:/path-to-log4j-config-file`. If not specified, then the log4j.properties bundled in the binary is used by default) | 

### Web driver settings

In addition to the above settings, all selenium web driver system properties are also supported. For example, 
all the [FireFox driver properties](https://code.google.com/p/selenium/wiki/FirefoxDriver#Important_System_Properties) are supported. 

### Native Web Drivers

If you use Chrome or IE, then you will need to download the 
[chrome web driver](http://chromedriver.storage.googleapis.com/index.html) 
or [IE web driver server](http://selenium-release.storage.googleapis.com/index.html) 
respectively and install it on your system path. If you do not have permission to 
install the driver on your system path, then you can set the path to your 
downloaded driver location in your _gwen.properties_ file as shown below:
  
```
    (chrome)  webdriver.chrome.driver = /path/to/chromedriver
    (ie)      webdriver.ie.driver = c:/path/to/IEDriverServer.exe
```

If you want to use Safari, then you will need to install the latest  
[safari driver extension](http://selenium-release.storage.googleapis.com/index.html) 
in your browser.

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

