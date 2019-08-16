[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Screenshot Capture and Slideshows
=================================
Gwen can capture screenshots and generate slideshows in reports to create the illusion of video capture.

To get the slideshow in your report, you must first enable screen capture by setting the following property in your [`gwen.properties`](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwen-properties) file:

```
gwen.web.capture.screenshots=true
```

If you want to also capture element highlighting, then set the following property too:

```
gwen.web.capture.screenshots.highlighting=true
```

> Note that there will be some performance degradation when turning on screenshots due to capture overhead.

When you run Gwen, screenshots will then appear next to each step in the feature detail report (through an attachments dropdown), and a Slideshow button will be rendered at the top. When the slideshow button is clicked, a modal dialog will pop up allowing you to play, pause, forward, rewind, and jump to screenshots.  You can also drag your mouse (left or right) over the image to navigate screenshots.

![slideshow-1](https://user-images.githubusercontent.com/1369994/42011637-9fc1ede2-7ad7-11e8-874f-74cea2b96156.png)

Clicking the "Full Screen" link will render the slideshow in its own HTML page. In this mode, each screenshot frame will be displayed in its original size.

![slideshow-2](https://user-images.githubusercontent.com/1369994/42011692-f196a46e-7ad7-11e8-83fb-b76170bc54c4.png)
