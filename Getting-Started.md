[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Get Started with Gwen
=====================

Prerequisites
-------------

Please ensure that you have [installed](/gwen-interpreter/gwen-web/wiki/Installation) gwen-web.

Next Steps
----------
We encourage you to read our [blogs and articles](https://github.com/gwen-interpreter/gwen-web/wiki#blogs-and-articles) and follow the examples there to get a good understanding and feel for how Gwen works.
> We also provide [consulting services and support](http://www.gwenify.com) if you need it

Have a Quick Play Now
---------------------

If you are short for time, you can have a very quick play right now.

### Flood IO Challenge

We have included a feature and a meta file allowing you to see Gwen in action 
whilst it automates the [Flood IO script challenge](https://challengers.flood.io/start).
The flood io challenge will put any automation script through a series of 
tasks to determine its capabilities.  From clicking buttons, selecting 
dropdowns, calculating maximum radio option and finally to its ability to 
wait for an ajax call and copy text from one dom element to another.
Please take the time to click through the challenge manually to familiarize yourself 
with the task at hand. We have included the feature and its meta file for you in the 
Gwen-web zip distribution that you have downloaded and extracted.
  - [floodio.feature](https://github.com/gwen-interpreter/gwen-web/blob/master/features/floodio/FloodIO.feature)
  - [floodio.meta](https://github.com/gwen-interpreter/gwen-web/blob/master/features/floodio/FloodIO.meta) 

Note that the floodio challenge requires that the user agent header be set to 
"I AM ROBOT". Gwen currently supports automating the setting of this header for 
the Firefox and Chrome browsers only. 
 
Next, open a command prompt / shell and navigate to your Gwen installation directory

Issue the following command if you are using Firefox or Chrome:

Windows:
```
gwen -b features\floodio
```
Mac:
```
./gwen -b features/floodio
```

Otherwise, if you are using Safari or IE, then you will need to issue the 
following command instead to skip over the robot steps since there is no 
programmatic support for setting the user agent header in those drivers.

Windows:
```
gwen -b -t ~@Robot features\floodio
```
Mac:
```
./gwen -b -t ~@Robot features/floodio
```

Gwen will start and complete the floodio challenge.

