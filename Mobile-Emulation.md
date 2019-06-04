[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Mobile Emulation for Chrome
===========================

As of gwen-web version 2.33.0, Gwen supports mobile emulation in Chrome browser sessions through [device name](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#mobile-emulation-by-device-name) or [device metric](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#mobile-emulation-by-device-metrics) settings.

### Device name setting

To enable mobile emulation by a known device, set the following setting to a valid device name listed in the Dev Tools emulation panel of your Chrome browser.
- [`gwen.web.chrome.mobile.deviceName`](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebchromemobiledevicename)

Example: 

To emulate the Pixel 2 device: 

```
gwen.web.chrome.mobile.deviceName = Pixel 2
```

### Device metric settings

Alternatively, to enable mobile emulation by specific device metrics, set the following settings to explicit values:
- [gwen.web.chrome.mobile.width](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebchromemobilewidth)
- [gwen.web.chrome.mobile.height](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebchromemobileheight)
- [gwen.web.chrome.mobile.pixelRatio](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebchromemobilepixelratio)
- [gwen.web.chrome.mobile.touch](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebchromemobiletouch)
- [gwen.web.chrome.mobile.userAgent](/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwenwebchromemobileuseragent)

Example:

```
gwen.web.chrome.mobile.width      = 360
gwen.web.chrome.mobile.height     = 640
gwen.web.chrome.mobile.pixelRatio = 3.0
gwen.web.chrome.mobile.touch      = true
gwen.web.chrome.mobile.userAgent  = Mozilla/5.0 (Linux; Android 4.2.1; en-us; Nexus 5 Build/JOP40D) AppleWebKit/535.19 (KHTML, like Gecko) Chrome/18.0.1025.166 Mobile Safari/535.19
```

