[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Get Started with Gwen
=====================

Install Gwen
-------------

[Install Gwen](/gwen-interpreter/gwen-web/wiki/Installation) if you have not done so already.

Run our samples
---------------

Open a terminal (command prompt) into the `gwen-workspace` directory where you installed Gwen and launch the following command to run all the samples located in the `samples` sub directory.

Linux/Mac:
```
./gwen samples -b
```

Windows:
```
gwen samples -b
```
> The trailing `-b` switch tells Gwen to close the browser when execution completes.

An evaluation report will be generated in the `target/reports` folder of your workspace.
Open the `index.html` file in that location in a browser to view the report.

Read our FAQs
-------------

- [The Gwen FAQ](https://github.com/gwen-interpreter/gwen/wiki/FAQ)
- [The Gwen Web FAQ](https://github.com/gwen-interpreter/gwen-web/wiki/FAQ)

Get some practice
-----------------

Gwen evaluates steps in Gherkin features by matching them against a prescribed DSL that is documented here:
- [The Gwen Web DSL](https://github.com/gwen-interpreter/gwen-web/wiki/Supported-DSL)

Follow the examples in the following blog posts to get some practical experience with the core Gwen capabilities:

  - [Page Objects Begone](http://gweninterpreter.wordpress.com/2014/08/27/page-objects-begone/)
  - [Automation By Meta](http://gweninterpreter.wordpress.com/2015/01/12/automation-by-meta/)
  - [Automation with Scenario Outlines](https://gweninterpreter.wordpress.com/2017/03/13/gwen-gets-scenario-outlines/)
  - [Automation with Data Tables](https://gweninterpreter.wordpress.com/2017/07/10/gwen-automation-with-data-tables/)

If you work though the above, you will have a good understanding of Gwen and will be very comfortable with its command line interfaces:
- [The Command Line Interface](https://github.com/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide#command-line-interface)
- [The REPL Console](https://github.com/gwen-interpreter/gwen-web/wiki/REPL-Console)

Start automating
----------------

You are now ready to start writing your own executable features in the `features` sub folder of your Gwen workspace. There is a `README.txt` in that location and also throughout the workspace and it's subdirectories to help you along.

Get support
-----------

Join our [Gwen user network](https://www.gwenify.com/) to get access to news, release broadcasts, tips, discussions and support from the Gwen maintainers.