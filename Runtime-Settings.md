[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen Runtime Settings
=====================

Gwen Properties
---------------

The first thing that you will need to do as part of [installing Gwen](Installation) is to create a properties file for storing your desired settings.

For convenience, these settings can be stored in a `gwen.properties` file in your local user home directory. Create this file now if you don't have one. Gwen will automatically find and load the settings in this file when it is launched.

- Mac users: 
  - `/Users/<your-username>/gwen.properties`
- Windows users:
  - `C:\Users\<your-username>\gwen.properties`
- Or, see also: [What or where is my local home directory?](https://en.wikipedia.org/wiki/Home_directory)

Browser Settings
----------------

The next thing that you will need to do is configure your target browser and native web driver settings shown in this section.

### Target browser

Add one of the settings shown below for the browser that you want Gwen to use in your _gwen.properties_ file. Make sure that the browser you have chosen is installed and updated on your machine. Then proceed to install and configure the native web driver for that browser (as per the next section) also.

```
#firefox browser
gwen.web.browser=firefox

#chrome browser
gwen.web.browser=chrome

#ie browser
gwen.web.browser=IE

#safari browser
gwen.web.browser=safari
```

### Native Web Drivers

In addition to the above browser setting, Gwen also requires a native web driver configuration. 
Click the link to download the driver for your browser.
  - [Safari](https://webkit.org/blog/6900/webdriver-support-in-safari-10/)
  - [Chrome](https://sites.google.com/a/chromium.org/chromedriver/)
  - [IE](http://selenium-release.storage.googleapis.com/index.html)
  - [Firefox](https://github.com/mozilla/geckodriver/releases)

If you use Firefox, Chrome, or IE, then you will need to download and install (extract) the native driver on your system path. If you do not have permission to install the driver on 
your system path, then you can set the path to your downloaded driver location in 
your _gwen.properties_ file with one of the browser settings below:
  
```
    #firefox driver
    webdriver.gecko.driver = c:/path/to/geckodriver.exe

    #chrome driver
    webdriver.chrome.driver = /path/to/chromedriver

    #ie driver
    webdriver.ie.driver = c:/path/to/IEDriverServer.exe
```

If you want to use Safari, then you will need to install the latest [safari driver extension](http://selenium-release.storage.googleapis.com/index.html) in your browser.

You are now Ready to get Started
--------------------------------

The browser and web driver settings shown above are the minimum required configuration for Gwen. With your browser configured, you are now ready to [start using Gwen](Getting-Started). 

Advanced settings follow.

Advanced Settings
-----------------

### Configuration Settings

Various settings can be used to configure certain runtime aspects. 
All the supported Gwen settings are documented here:

- [Gwen-Web Settings](http://htmlpreview.github.io/?https://github.com/gwen-interpreter/gwen-web/blob/master/docs/conf/gwen-web-settings.html) (web engine settings)
- [Gwen Settings](/gwen-interpreter/gwen/wiki/Runtime-Settings) (core settings common to all Gwen engines)

### Web driver settings

In addition to the supported Gwen settings, all selenium web driver system properties are also supported. For example, all the [FireFox driver properties] (https://code.google.com/p/selenium/wiki/FirefoxDriver#Important_System_Properties) are supported. See the native web driver documentation to find out what settings are available for your browser.

### Changing the Selenium version

By default, gwen-web uses the latest selenium implementation bundled in its 
distribution (the gwen-web zip you downloaded). So you do not need to download 
and install selenium yourself. If your browser is up to date or very recent then 
this will suffice. But if you have an older or conflicting browser version 
or for some reason would like to use an earlier version of selenium, then you can download the `selenium-java` 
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