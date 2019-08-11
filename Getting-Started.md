[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Get Started
===========

System Requirements
-------------------

- Linux, Mac or Windows OS
- Chrome, Firefox, Safari, Edge or IE web browser
- Java JRE or JDK 8 (version 1.8) or higher
  - You can verify that you have Java installed by opening a command prompt and typing `java -version`. A version will be displayed if you have Java installed.
  - [Install Java](https://www.java.com/en/download/manual.jsp) if you do not see a version 

Install Instructions
--------------------

> Install Gwen if you have not done so already.

Ensure that your system meets the above requirements and then perform the following:

- Download and extract [gwen-workspace.zip](https://github.com/gwen-interpreter/gwen-web/releases/latest/download/gwen-workspace.zip) into to a folder on your computer

Run our Samples
---------------

Open a terminal (command prompt) into the `gwen-workspace` directory where you installed Gwen and launch the following command to run all the samples located in the `samples` sub directory.

- Linux/Mac/PowerShell:
    ```
    ./gwen samples -b
    ```
- Windows DOS:
    ```
    gwen samples -b
    ```

> The trailing `-b` switch tells Gwen to close the browser when execution completes.

An evaluation report will be generated in the `target/reports` folder of your workspace.
Open the `index.html` file in that location in a browser to view the report.

Read a Little
-------------

1. Have a closer look at our feature and meta samples inside the `samples` subfolder of your Gwen workspace.

2. Learn about how Gwen Meta can be used and get answers to some common Gwen questions.
    - [Gwen Meta = Gherkin Automation Bindings](https://gweninterpreter.wordpress.com/2018/02/11/gwen-meta-gherkin-automation-bindings/)
    - [The Gwen Interpreter FAQ](https://github.com/gwen-interpreter/gwen/wiki/FAQ)
    - [The Gwen Web FAQ](https://github.com/gwen-interpreter/gwen-web/wiki/FAQ)

3. Browse through the Gwen Web DSL to get a glimpse of all the web automation capabilities and kinds of Gherkin steps that Gwen is able interpret and execute for you out of the box.
    - [The Gwen Web DSL](https://github.com/gwen-interpreter/gwen-web/wiki/Supported-DSL)

Practice a Little
-----------------

1. Follow the examples in the following blog articles to get some practical experience with the core Gwen capabilities:
      - [Page Objects Begone](http://gweninterpreter.wordpress.com/2014/08/27/page-objects-begone/)
      - [Automation By Meta](http://gweninterpreter.wordpress.com/2015/01/12/automation-by-meta/)
      - [Automation with Scenario Outlines](https://gweninterpreter.wordpress.com/2017/03/13/gwen-gets-scenario-outlines/)
      - [Automation with Data Tables](https://gweninterpreter.wordpress.com/2017/07/10/gwen-automation-with-data-tables/)

2. After you work though all of the above, you will have a good understanding of Gwen and will be very comfortable with its command line interfaces:
      - [The Command Line Interface](https://github.com/gwen-interpreter/gwen-web/wiki/Gwen-Web-User-Guide#command-line-interface)
      - [The REPL Console](https://github.com/gwen-interpreter/gwen-web/wiki/REPL-Console)

Get Automating
--------------

You are now ready to start automating with Gwen. Begin by writing and saving your feature and meta files into the `features` sub folder of your Gwen workspace.

To execute all the features in your `features` folder, open a command prompt in your `gwen-workspace` directory and invoke Gwen on the `fearures` folder as follows:

- Linux/Mac/PowerShell:
    ```
    ./gwen features -b
    ```
- Windows DOS:
    ```
    gwen features -b
    ```

> If you omit the `-b` switch Gwen will enter the REPL mode where you can inspect the execution environment or interact with the browser where your execution ended. Type `exit` at the `gwen>` prompt at any time to exit the REPL session and return to your OS.

To execute just a single feature, invoke Gwen on the feature file as follows:

- Linux/Mac/PowerShell:
    ```
    ./gwen features/path/to/your.feature
    ```
- Windows DOS:
    ```
    gwen features/path/to/your.feature -b
    ```

`README.txt` files are included throughout subdirectories of the workspace to help you along.

If you need help invoking Gwen, run the following command to list all options:

- Linux/Mac/PowerShell:
    ```
    ./gwen help
    ```
- Windows DOS:
    ```
    gwen help
    ```

If you're a little unsure about how to best manage your meta, have a look at the currently available [Meta strategies](https://github.com/gwen-interpreter/gwen/wiki/Meta-Features#meta-strategies) and use those that suit.

Get Support
-----------

Join our [Gwen user network](https://www.gwenify.com/) to get access to news, release broadcasts, tips, discussions and support from the Gwen maintainers.