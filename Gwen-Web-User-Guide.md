[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web User Guide
===================

See also:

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

Configuration Settings
----------------------

Settings can be used to configure certain runtime aspects. These can be defined in 
your local `gwen.properties` file or in a separate properties file passed in to Gwen through the `-p|--properties` command line option.

Available settings are defined here:

- [Gwen-Web Settings](http://htmlpreview.github.io/?https://github.com/gwen-interpreter/gwen-web/blob/master/docs/conf/gwen-web-settings.html)

### Web driver settings

In addition to the supported Gwen-Web settings, all selenium web driver system properties are also supported. For example, all the [FireFox driver properties] (https://code.google.com/p/selenium/wiki/FirefoxDriver#Important_System_Properties) are supported. 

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

### Changing the Selenium version

By default, gwen-web uses the selenium implementation bundled in the 
distribution (see selenium JARs in the lib dir). If you would like to use a 
different version of selenium instead, then you can download the 
`selenium-java` ZIP distribution you desire from the 
[selenium downloads](http://www.seleniumhq.org/download/) page and unpack it 
to a location on your drive and then set the `SELENIUM_HOME` environment 
variable to point to that location. Gwen will then use that selenium version 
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